# Microsoft Entra ID and Microsoft 365 security

How a Microsoft cloud tenant is attacked and defended: apps and consent, device code phishing, PRTs and token theft, Conditional Access gaps, hybrid Tier 0, logs and response.

Security · Advanced · 14 lessons · about 168 minutes · https://devdump.katkode.com/courses/entra-id-m365-security

Why it matters: Most enterprises run Entra/M365; SC-200/AZ-500 and SOC/IR postings name it; the existing track stops at on-prem AD. Prereq changed from api-oauth-jwt to identity-federation-sso (which itself needs api-oauth-jwt).

Prerequisites: [Active Directory and Kerberos attacks](https://devdump.katkode.com/courses/active-directory-attacks.md), [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md), [SSO and federation: SAML, OIDC, SCIM and Golden SAML](https://devdump.katkode.com/courses/identity-federation-sso.md)

## What you will learn

- Explain how a tenant, its tokens, app registrations and service principals fit together, and where Global Administrator power hides
- Distinguish delegated from application permissions and judge the risk of a consent grant
- Trace Midnight Blizzard, Storm-2372 and Octo Tempest intrusions step by step and name the control that breaks each
- Explain refresh tokens, PRTs, CAE and Token Protection, and how long a stolen token keeps working
- Find the gaps in a Conditional Access policy set: service principals, exclusions, device code and legacy auth
- Treat Entra Connect, PTA agents, the Seamless SSO key and AD FS as Tier 0 and harden them
- Investigate with sign-in, audit, Graph activity and MailItemsAccessed logs, and run a containment runbook

## Lesson 1: A tenant: the cloud directory behind every Microsoft 365 login

Ravi works at a company of 3,000 people. At 08:55 Ravi opens Outlook, Teams and a OneDrive folder, and never types a password after the first one. Behind those apps sits one thing: the company's **Microsoft Entra ID tenant**, the cloud directory that knows Ravi, Ravi's groups, Ravi's laptop and every app allowed to act for Ravi.

The Active Directory attacks course ended at the edge of the on-premises domain. This course crosses that edge. Most companies that run Windows also run Microsoft 365, and Microsoft's documentation says every Microsoft 365, Azure or Dynamics CRM Online subscriber is already using Entra ID: every tenant is automatically an Entra tenant. Win the tenant and you win mail, files, chat and often the Azure subscriptions too.

The words, used through the whole course:

- **Microsoft Entra ID**: Microsoft's cloud identity and access management service, called Azure Active Directory (Azure AD) until Microsoft renamed it in 2023. It authenticates users, devices and apps, enforces policy and issues tokens.
- **Tenant**: one organisation's own instance of Entra ID, with its own users, groups, apps and policies. It has an immutable GUID (globally unique identifier), the **tenant ID**, and an initial domain such as `contoso.onmicrosoft.com`; the company adds its own domains later.
- **Microsoft 365** (M365): Microsoft's suite of cloud services. The parts that hold data are **Exchange Online** (hosted mail), **SharePoint Online** and **OneDrive** (files) and **Teams** (chat and meetings).
- **Microsoft Graph**: one web API at `graph.microsoft.com` through which apps read and change directory objects, mail, files and chats.
- **Conditional Access**: Entra's policy engine. At each sign-in it checks who, from where, on what device and to which app, then allows, blocks or asks for more, such as MFA.

**How this differs from Active Directory.** An on-premises domain speaks Kerberos, NTLM and LDAP inside a network, and a domain controller holds the keys. A tenant speaks HTTPS and the protocols of the API, OAuth and JWT course and the federation course: OAuth 2.0, OpenID Connect and SAML. There is no network to be inside of. Any device on the internet can reach `login.microsoftonline.com`, the sign-in endpoint, and every service behind it trusts one thing: a token signed by Entra ID.

So the security questions change shape. Not "who can reach the DC?" but "who can get a token, for which app, with which permissions, and how long does it last?" (For legacy software that still needs Kerberos or LDAP in the cloud, Microsoft sells a separate managed domain, Entra Domain Services; it is not the tenant itself.)

**Animation: One tenant, one token issuer, many services that trust it**
1. Ravi signs in once to the tenant. The tenant is the only party that checks a password or an MFA prompt.
2. Each Microsoft 365 service accepts a token signed by Entra ID for that service. None of them checks Ravi's password.
3. Apps are identities too. A third-party app gets its own tokens and calls Microsoft Graph, which reaches the same mail and files.
4. In most companies the users come from on-premises AD through a sync server. That link makes the on-premises domain part of the cloud's attack surface (lesson 11).
5. Everything converges on the tenant: whoever controls it, or can mint its tokens, controls every service on the right.

**What is inside a token.** Recall the JWT anatomy from the API, OAuth and JWT course. Entra ID's access tokens carry claims you will see in every investigation (from Microsoft's access token claims reference):

- `aud`: the resource the token is for (for example Microsoft Graph).
- `tid`: the tenant the user signed in to. `oid`: the immutable object ID of the user or service principal.
- `azp` (v2.0 tokens) or `appid` (v1.0): the client app using the token.
- `scp`: delegated permissions (scopes), present only in user tokens. `roles`: application permissions in app-only tokens, or the app roles assigned to a user.
- `amr`: how the subject authenticated, such as password plus MFA.
- `wids`: the tenant-wide admin roles of the user, when the app asks for them.

```
import base64, json

def b64url_json(segment):
    pad = "=" * (-len(segment) % 4)
    return json.loads(base64.urlsafe_b64decode(segment + pad))

def make(claims):  # toy: build an unsigned payload segment for the demo
    raw = json.dumps(claims).encode()
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

user_token = make({"aud": "https://graph.microsoft.com",
                   "tid": "6f1c0d2e-tenant-guid", "oid": "a91b-user-ana",
                   "azp": "1b73-mail-client", "scp": "Mail.Read User.Read",
                   "amr": ["pwd", "mfa"]})
app_token = make({"aud": "https://graph.microsoft.com",
                  "tid": "6f1c0d2e-tenant-guid", "oid": "c04e-sp-backup",
                  "azp": "77d2-backup-app", "roles": ["Mail.Read"]})

for name, seg in [("user token", user_token), ("app-only token", app_token)]:
    c = b64url_json(seg)
    who = "user + app" if "scp" in c else "app alone"
    perms = c.get("scp") or " ".join(c.get("roles", []))
    print(f"{name:15} tenant={c['tid'][:8]} subject={c['oid']:15} acts as {who:10} perms={perms}")

# Output:
# user token      tenant=6f1c0d2e subject=a91b-user-ana   acts as user + app perms=Mail.Read User.Read
# app-only token  tenant=6f1c0d2e subject=c04e-sp-backup  acts as app alone  perms=Mail.Read
```
*Decoding two toy token payloads (unsigned, for illustration; IDs shortened). The same permission name means different things: in `scp` the app acts for one user, in `roles` it acts alone (lesson 4).*

> **warn:** Misconception: Entra ID is just Active Directory hosted by Microsoft. It has no domain controllers you can reach, no Group Policy and no Kerberos for cloud apps. Its trust runs on signed tokens over HTTPS, so its attacks are token, consent and policy attacks, not the ticket attacks of the AD course.

> **key:** A tenant is a token issuer that many services trust. The questions that decide its security are: who can get a token, for which app, with which permissions, from where, and for how long.

**Quiz:** An attacker has Ravi's Exchange Online access token. Which claim tells a defender which application obtained it?
A. `azp` (or `appid` in v1.0 tokens), the client application ID
B. `tid`, because it names the tenant
C. `aud`, because it names the application
D. `amr`, because it records the app's sign-in method

*Answer:* A. `azp` (or `appid` in v1.0 tokens), the client application ID. `azp` (v2.0) or `appid` (v1.0) identify the client using the token. `aud` names the resource the token is for (Exchange Online here), `tid` the tenant and `amr` how the user authenticated. Investigations use `azp` or `appid` to spot an unexpected client.

**Quiz:** Why do Microsoft 365 services not need to see a user's password?
A. They store a copy of each password hash
B. They use Kerberos tickets from the on-premises domain
C. They trust tokens signed by the tenant's Entra ID, which did the authentication
D. They ask the user's device for a certificate on every request

*Answer:* C. They trust tokens signed by the tenant's Entra ID, which did the authentication. Exchange, SharePoint and Teams are relying parties: they validate a token Entra ID signed for them. That is why a stolen or forged token is as good as a login, the theme of lessons 6 to 9.

## Lesson 2: Who runs the tenant: Entra roles, Global Administrator and PIM

In AD the prize was Domain Admins. In a tenant it is **Global Administrator**, which Microsoft's built-in roles reference describes as able to manage all aspects of Entra ID and of Microsoft services that use Entra identities. The cloud IAM course showed two more facts: the person who creates a tenant becomes its first Global Administrator, and a Global Administrator can give themselves control of every Azure subscription in the tenant.

Recall the split from that course. **Entra roles** govern the directory (users, apps, policies). **Azure roles** govern Azure resources such as VMs. This lesson is about Entra roles, because they decide who can change identities, and identities reach everything else.

Global Administrator is not the only door. Microsoft marks a set of roles as **privileged** because each can lead to elevation of privilege. The ones attackers aim for:

- **Privileged Role Administrator**: manages role assignments and all of PIM (below), so it can make anyone a Global Administrator.
- **Privileged Authentication Administrator**: can view, set and reset authentication methods, including passwords, for any user, administrators included.
- **Application Administrator** and **Cloud Application Administrator**: manage app registrations and enterprise apps. Microsoft warns that holders can add credentials to an application and then act as that application's identity, which is an elevation of privilege if the app holds powerful permissions.
- **Hybrid Identity Administrator**: configures sync and federation with on-premises AD (lesson 11).
- **Helpdesk Administrator**: resets passwords and invalidates refresh tokens, but only for non-administrators and some roles. That limit is deliberate (lesson 12).

**Animation: Which role can reach Global Administrator power? (1 = directly)**
1. Global Administrator holds every column. It is the tenant's Domain Admins.
2. Privileged Role Administrator can assign roles, so it can create a new Global Administrator.
3. Privileged Authentication Administrator can reset a Global Administrator's password and MFA, then sign in as them.
4. Application Administrator can add a secret to an app that holds high application permissions and use them. The app is the escalation path.
5. Hybrid Identity Administrator changes sync and federation, the bridge to on-premises AD. Helpdesk Administrator, limited to non-admins, has no direct path.

**Fewer, shorter, harder to use.** Microsoft's guidance on privileged roles gives concrete numbers: keep **fewer than 5** Global Administrators and **fewer than 10** privileged role assignments, require MFA for every admin, review assignments regularly and use just-in-time access.

**PIM** (Privileged Identity Management, Entra's service for managing and monitoring privileged access) provides that just-in-time access. A role can be assigned as **eligible** instead of **active**. An eligible admin holds no power until they **activate** the role, for a limited time, with MFA, a justification and optionally an approver. Microsoft notes there is no difference in the access an eligible or permanent assignment gives once active; the difference is that the power is absent most of the time, so a stolen admin session at 03:00 usually finds nothing to use.

**Emergency access accounts.** If MFA, federation or PIM approvals break, administrators can lock themselves out. Microsoft's guidance is to keep **two or more** emergency ("break glass") accounts: cloud-only accounts on the `*.onmicrosoft.com` domain, never federated or synced from on-premises, protected by a phishing-resistant method such as a FIDO2 passkey or certificate-based authentication, with the Global Administrator role permanently active. They are excluded from Conditional Access policies that could block them, because their strong credential is their protection, and their use should be rare and alerted on.

**The control plane.** Microsoft's enterprise access model renames Tier 0 as the **control plane**, and its guidance says any system that can manage or broker access to privileged roles is part of it: privileged access tools, jump hosts, automation runbooks and service principals that hold high privileges.

```
# Read-only review with Microsoft Graph PowerShell (run from an admin workstation).
Connect-MgGraph -Scopes "RoleManagement.Read.Directory"

# Global Administrator's role template ID (from Microsoft's built-in roles reference)
$ga = "62e90394-69f5-4237-9190-012177145e10"

# Who holds it permanently (active) ...
Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$ga'" |
  Select-Object PrincipalId

# ... and who can activate it through PIM (eligible)
Get-MgRoleManagementDirectoryRoleEligibilitySchedule -Filter "roleDefinitionId eq '$ga'" |
  Select-Object PrincipalId

# Expect: 2+ emergency accounts active, a handful of humans eligible, and
# no service principal or synced (on-premises) account in either list.
```
*A role review (not run here; it needs a tenant). The last comment is the target state from Microsoft's guidance.*

> **warn:** A service principal can hold an Entra admin role, and Microsoft names those that do as control plane assets. An app with Global Administrator, or with permission to assign roles, is a Global Administrator that has no MFA prompt to bypass. Review apps in role assignments with the same care as people.

> **key:** Count who can become Global Administrator, not only who is one: role assigners, admin credential resetters, app credential managers and hybrid identity admins. Keep the count small, make it eligible rather than active, and keep two tested emergency accounts outside it.

**Quiz:** A tenant has 3 Global Administrators, all eligible through PIM, but 14 users hold Application Administrator permanently, and one app they manage has the Graph permission RoleManagement.ReadWrite.Directory. What is the real number of paths to Global Administrator power?
A. 3: only the Global Administrators
B. 0: PIM eligibility blocks all paths
C. 14: but only if those users also hold Helpdesk Administrator
D. At least 17: any Application Administrator can add a credential to that app and use its permission to assign roles

*Answer:* D. At least 17: any Application Administrator can add a credential to that app and use its permission to assign roles. Microsoft's role reference warns that Application Administrators can add credentials to an app and act as it. An app with RoleManagement.ReadWrite.Directory can assign roles, so each of the 14 is a path, plus the 3 eligible admins.

**Quiz:** Why should emergency access accounts be cloud-only and not synced from on-premises AD?
A. Synced accounts cannot hold the Global Administrator role
B. So that an outage or compromise of on-premises AD or federation cannot block or take over the last way into the tenant
C. Because cloud-only accounts do not need MFA
D. Because PIM only works for cloud-only accounts

*Answer:* B. So that an outage or compromise of on-premises AD or federation cannot block or take over the last way into the tenant. Microsoft's guidance keeps emergency access for cloud and for on-premises separate, with no dependency between them. If they were synced or federated, the failure they exist for (federation down, AD compromised) would take them down too.

## Lesson 3: App registrations vs service principals: how an app gets an identity

A company buys an HR app from a vendor called Adatum and lets it read staff profiles. Where does "the HR app" live in the company's tenant? Entra ID answers with two objects, and confusing them is behind many cloud intrusions.

- The **application object** (what the portal calls an **app registration**) lives in exactly one tenant, the app's **home tenant**, here Adatum's. Microsoft compares it to a class in object-oriented programming: a template with the app's name, its **client ID** (also called app ID, globally unique), its redirect URIs, the permissions it asks for, and its **credentials** (client secrets and certificates).
- A **service principal** (the portal's **enterprise application**) is the app's local instance in each tenant that uses it. Microsoft says it defines what the app can actually do in that tenant, who can access it, and which resources it may reach. A multitenant app gets a service principal in every tenant where someone consents to it.

Two more kinds of service principal matter:

- **Managed identity** service principals, the Azure workload identities from the cloud IAM course. They have no application object and no credential anyone can read.
- **Legacy** service principals, created before app registrations existed; they can hold credentials and work only in their own tenant.

Microsoft's own services, such as Exchange Online and Microsoft Graph, also appear in every customer tenant as service principals. Microsoft calls its own apps **first-party** apps; everything else is third-party.

**Animation: One application object, a service principal in each tenant using it**
1. Adatum registers the HR app once. The application object, its client ID and its credentials live only in Adatum's tenant.
2. Contoso's admin consents, so Contoso gets its own service principal, with the permissions Contoso granted.
3. Fabrikam's users consent for themselves, so Fabrikam's service principal holds different, user-level grants. Same app, different power per tenant.
4. The app proves who it is with a credential on the application object. Whoever can add a credential there can act as the app in every tenant that trusts it.
5. Defender's split: the home tenant guards the app's credentials and owners; each customer tenant guards what its service principal was granted.

```
# One application object (home tenant), one service principal per tenant using it.
app = {"appId": "hr-app", "home": "adatum", "credentials": ["cert-2026"]}
service_principals = {
    "adatum":   {"granted": ["User.Read"]},
    "contoso":  {"granted": ["User.Read.All (application)"]},
    "fabrikam": {"granted": ["Mail.Read (delegated)"]},
}

def token_for(tenant, credential):
    # The app proves itself with a credential on the APPLICATION object;
    # what it may do comes from the SERVICE PRINCIPAL in the target tenant.
    if credential not in app["credentials"]:
        return f"{tenant}: rejected, unknown credential"
    sp = service_principals.get(tenant)
    if sp is None:
        return f"{tenant}: no service principal, nothing consented"
    return f"{tenant}: token with {sp['granted']}"

for t in ["contoso", "fabrikam", "northwind"]:
    print(token_for(t, "cert-2026"))

# Someone who controls the home tenant's app object adds a credential:
app["credentials"].append("secret-added-by-owner")
print(token_for("contoso", "secret-added-by-owner"))

# Output:
# contoso: token with ['User.Read.All (application)']
# fabrikam: token with ['Mail.Read (delegated)']
# northwind: no service principal, nothing consented
# contoso: token with ['User.Read.All (application)']
```
*A toy model of the split (simplified: real service principals can also hold their own credentials). Authentication comes from the application object; authorization comes from the service principal in the target tenant.*

**Why attackers love apps.** An app's credential is a secret or certificate, not a human password: no MFA prompt, no user risk score, often a long expiry. Apps that hold **application permissions** (lesson 4) can read every mailbox or change the directory without any user present. And Conditional Access policies scoped to users do not apply to service principals (lesson 10).

The attack patterns that follow are all forms of one move: **get a credential onto an app that already holds power**, or **give power to an app you already control**. MITRE ATT&CK (the MITRE Corporation's public catalogue of attacker techniques) lists adding credentials to a cloud app as T1098.001, Additional Cloud Credentials.

**Defender view.** Each step leaves an Entra audit log entry (lesson 13). The activities to alert on, with names from Microsoft's audit activity reference: *Add service principal credentials*, *Update application - Certificates and secrets management*, *Add owner to application*, *Add application* and *Add service principal* by unusual actors, and *Add app role assignment to service principal* for high-risk permissions.

**Prevention.** Keep owners and Application Administrators few. Prefer certificates or federated credentials (workload identity federation, from the keyless pipelines lesson of the cloud course) over client secrets. Remove unused apps and expired credentials. And in an incident Microsoft advises **disabling** a malicious app rather than deleting it: a deleted service principal can return the next time someone consents, a disabled one cannot get tokens.

> **warn:** Misconception: deleting a malicious app from Enterprise applications removes it for good. Deleting the service principal removes this tenant's instance; the application object lives in the attacker's tenant, and any user who consents again recreates the service principal. Disable it so it cannot obtain tokens or be consented to.

> **key:** An app is defined once (application object, home tenant) and instantiated per tenant (service principal). Credentials live with the definition, permissions with the instance. Anyone who can add a credential to a powerful app becomes that app.

**Quiz:** A SaaS vendor's own tenant is breached, and the attacker adds a new client secret to the vendor's multitenant application object. Your tenant granted that app's service principal Mail.Read (application). What is your exposure?
A. None: the secret was added in another tenant
B. Only mailboxes of users who signed in to the app
C. The attacker can get app-only tokens for your tenant and read every mailbox the permission covers, until you disable the service principal or remove the grant
D. None, because application permissions need MFA

*Answer:* C. The attacker can get app-only tokens for your tenant and read every mailbox the permission covers, until you disable the service principal or remove the grant. The app authenticates with credentials on its application object, wherever that lives, and is authorized by your service principal's grants. Your controls are on your side: the grant, and disabling the service principal.

**Quiz:** Which audit activity best catches someone quietly taking over an existing powerful app in your tenant?
A. Update application - Certificates and secrets management (or Add service principal credentials)
B. Add user
C. Consent to application
D. Register device

*Answer:* A. Update application - Certificates and secrets management (or Add service principal credentials). Taking over an existing app means adding a credential to it, which logs as a certificates and secrets update on the application or added service principal credentials. Consent and new users are other steps of other patterns.

## Lesson 4: Delegated vs application permissions, and who may consent

The API, OAuth and JWT course taught scopes and consent phishing. Entra ID adds a distinction that decides how bad a grant is. Microsoft's permissions overview defines two kinds of access:

- **Delegated access**: the app acts *on behalf of a signed-in user*, with **delegated permissions** (scopes). Both the app and the user must be authorized, so the app can never reach anything the user could not. An app granted `Files.Read.All` delegated reads only the files that user can read.
- **App-only access**: the app acts *as itself*, with no user, using **application permissions** (Microsoft also calls them app roles). An app granted `Files.Read.All` as an application permission can read every file in the tenant through Microsoft Graph.

**Animation: Same permission name, two very different reaches**
1. Four mailboxes exist. Ana can read only Ana's own; Raj, the CEO's delegate, can also read the CEO's.
2. Delegated Mail.Read for Ana: the result is the intersection of what the app was granted and what Ana may read.
3. Delegated Mail.Read.Shared for Raj: the app inherits Raj's access, including the CEO's mailbox (plain Mail.Read stops at Raj's own). A consent phish against a delegate reaches further than one against an intern.
4. Application Mail.Read: no user, no intersection. Every mailbox the permission covers.

**Who may consent.** Consent is the act of granting those permissions, and Entra records it as a grant on the service principal.

- **User consent**: a user grants delegated permissions for themselves. Microsoft's documentation says that **by default** all users can consent to permissions that do not require an administrator, for example letting an app read their own mailbox.
- **Admin consent**: an administrator grants for the whole organisation. Application permissions, and many high-privilege delegated ones, can only be granted by an administrator. In consent exports, a delegated grant for everyone shows the consent type **AllPrincipals**.

Microsoft's incident response playbook for illicit consent lists the delegated permissions seen in consent phishing: `Mail.*`, `Contacts.*`, `MailboxSettings.*`, `People.*`, `Files.*`, `Notes.*`, `Directory.AccessAsUser.All` and Azure's `user_impersonation`. It reports that attackers used a combination of the first six in 99% of consent phishing attacks. Its highest-impact list adds `Application.ReadWrite.All`, `Directory.ReadWrite.All`, `RoleManagement.ReadWrite.Directory` and every application permission with write access.

**Predict:** Your tenant still uses the default user consent setting. A user clicks a link and is asked to let 'Invoice Viewer' read their mail and keep access (offline_access). Will Entra require an admin before the app gets tokens?

*Answer:* Usually **no**. `Mail.Read` delegated does not require admin consent, so under the default setting the user can grant it, and `offline_access` gives the app a refresh token that keeps working without the user present.

Two exceptions can intervene: Microsoft's **risk-based step-up consent**, on by default when user consent is allowed, turns a request Microsoft detects as risky into one that needs admin approval; and your own consent policy can be stricter. That is why the recommended setting is to restrict user consent rather than rely on detection.

**Settings that shrink the risk**, from Microsoft's consent guidance:

1. Allow user consent only for apps from **verified publishers** (publishers Microsoft has verified through a partner programme) or registered in your own tenant, and only for permissions you classify as **low impact** (such as `User.Read`, `openid`, `profile`, `email`). Microsoft's built-in policy for this is `microsoft-user-default-low`.
2. Turn on the **admin consent workflow**, so a blocked user can request an app and an admin reviews it instead of the user shopping for workarounds.
3. Review existing grants regularly; Microsoft's playbook says to look hardest at non-Microsoft apps with AllPrincipals grants and read-write or `.All` permissions.

**Detection.** The Entra audit activity *Consent to application* (with *IsAdminConsent* in its details), *Add delegated permission grant*, and *Add app role assignment to service principal* for application permissions. The playbook notes audit entries can take 30 minutes to 24 hours to appear in search, and that without auditing enabled beforehand there is nothing to investigate.

> **warn:** Misconception: an attacker needs an admin to consent before an app can steal mail. Delegated mail and file permissions are user-consentable by default, and the user's own mailbox is often the prize. Admin consent is needed for the tenant-wide versions, which is why attackers who compromise an admin go straight for application permissions.

> **key:** Delegated means the app is capped by the user; application means the app is capped only by the permission. Restrict who may consent to what, and treat every application permission, especially any with write access, as an admin role held by software.

**Quiz:** An app holds `Mail.Read.Shared` as a delegated permission, consented by Raj, who is a delegate on the CEO's mailbox. What can the app read with Raj's token?
A. Only Raj's mailbox, because delegated permissions are per-user
B. Raj's mailbox and the CEO's, because delegated access is the intersection of the app's grant and Raj's own rights
C. Nothing until an admin consents
D. Every mailbox, because `Mail.Read.Shared` covers all mail

*Answer:* B. Raj's mailbox and the CEO's, because delegated access is the intersection of the app's grant and Raj's own rights. Delegated access can never exceed the user's rights, but it equals them where the grant covers it. Raj can read the CEO's mail, so an app acting for Raj can too. Plain `Mail.Read` would reach only Raj's own mailbox; the `.Shared` variant is what extends delegated access to mailboxes Raj can open. This is why consent phishing targets assistants and delegates.

**Quiz:** Which grant should an investigator treat as the most dangerous in a review of consent grants?
A. User.Read delegated, consented by one user
B. Mail.ReadWrite as an application permission on a non-Microsoft app nobody recognises
C. openid and profile for a verified Microsoft app
D. Files.Read delegated, consented by one user

*Answer:* B. Mail.ReadWrite as an application permission on a non-Microsoft app nobody recognises. Application permissions work without any user and cover the whole tenant, and write access lets the app change or send mail. Microsoft's playbook places app-only versions of the Mail permissions, and all write-capable app-only permissions, at the top of the review list.

## Lesson 5: Case: Midnight Blizzard inside Microsoft's own tenant (2024)

On 12 January 2024 Microsoft's security team detected a nation-state attack on its corporate systems. The actor was **Midnight Blizzard**, Microsoft's name for the Russian state-sponsored group that the US and UK governments attribute to Russia's Foreign Intelligence Service (SVR); other vendors call it APT29, UNC2452 or Cozy Bear, and it is the group behind the SolarWinds campaign retold in the federation course.

The name follows Microsoft's weather-based taxonomy for threat actors: the family name marks the origin (**Blizzard** means Russia; **Typhoon** means China), the adjective tells groups apart, **Tempest** marks financially motivated groups, and **Storm** plus a number is a temporary name for a group still being tracked.

This case uses everything from lessons 1 to 4: a tenant nobody watched, an app with more power than anyone remembered, and an application permission that opens every mailbox.

What Microsoft published (its MSRC post of 19 January and its Threat Intelligence guidance of 25 January 2024):

1. **Password spray**, beginning in late November 2023, against a *legacy, non-production test tenant*. The actor tried a few likely passwords against a limited number of accounts, with few attempts, from a **residential proxy** network (traffic routed through many home IP addresses also used by real people). One account fell: it had **no MFA**.
2. From there the actor found a **legacy test OAuth application that had elevated access to the Microsoft corporate environment**.
3. It **created additional malicious OAuth applications**, and **created a new user account** to grant consent to them in the corporate environment.
4. It used the legacy test app to grant its apps the Office 365 Exchange Online **`full_access_as_app`** role, which allows access to mailboxes through **EWS** (Exchange Web Services, Exchange's older web API).

**The result.** With those apps it read a very small percentage of Microsoft corporate mailboxes, including senior leadership, cybersecurity and legal staff, and exfiltrated some emails and attachments. Microsoft said it was initially looking for information about Midnight Blizzard itself.

**Animation: From a forgotten test account to leadership mailboxes**
1. Low-and-slow password spray through residential proxies: few attempts per account, so no lockouts and no single bad IP to block.
2. The compromised test account leads to a legacy test OAuth app that, Microsoft said, had elevated access to the corporate environment.
3. The actor creates its own OAuth apps and a new user account in the corporate environment, which consents to those apps.
4. The legacy app grants the actor's apps full_access_as_app on Exchange Online: an application permission, so no user and no MFA are involved.
5. The apps authenticate as themselves and read targeted mailboxes over EWS, still through residential proxies.
6. Microsoft detected the attack on 12 January 2024, weeks after the spray began, and traced it by reviewing EWS activity in its audit logs.

**Why each step worked.**

- *Non-production is still production for identity.* The test tenant was outside the controls of the corporate tenant. Microsoft wrote that if the same team deployed that tenant today, mandatory policy would ensure MFA and its active protections were enabled.
- *Apps outlive the people who made them.* A test app with corporate privileges gave the actor a non-human identity that could grant permissions.
- *Application permissions have no user to protect.* `full_access_as_app` covers mailboxes without anyone signing in, and Conditional Access scoped to users never runs for an app (lesson 10).
- *Residential proxies defeat IP blocklists.* Microsoft noted their high changeover rate makes IOC-based detection (indicators of compromise, such as known-bad IP addresses) infeasible, so detection had to be behavioural.

**Aftermath.** In March 2024 Microsoft reported that the actor was using information from the stolen email to gain, or try to gain, further access, which included access to some source code repositories and internal systems, and that its password sprays had increased by as much as 10-fold in February compared with January. Microsoft found no evidence that customer-facing systems were compromised, and stated the attack was not the result of a vulnerability in its products.

```
# Hunt over Entra audit log entries (simplified fields) for the Midnight
# Blizzard pattern: new users, new apps, and powerful grants made by an app.
HIGH_RISK = {"full_access_as_app", "Mail.ReadWrite", "RoleManagement.ReadWrite.Directory",
             "Application.ReadWrite.All", "Directory.ReadWrite.All"}
audit = [
  {"t": "11-29 02:14", "activity": "Add user", "actor": "app:legacy-test-app", "target": "svc-sync7"},
  {"t": "11-29 02:20", "activity": "Add application", "actor": "user:svc-sync7", "target": "app:mail-sync"},
  {"t": "11-29 02:31", "activity": "Consent to application", "actor": "user:svc-sync7", "target": "app:mail-sync"},
  {"t": "11-29 02:40", "activity": "Add app role assignment to service principal",
   "actor": "app:legacy-test-app", "target": "app:mail-sync", "role": "full_access_as_app"},
  {"t": "12-02 09:05", "activity": "Add app role assignment to service principal",
   "actor": "user:it-admin", "target": "app:hr-portal", "role": "User.Read.All"},
]

for e in audit:
    reasons = []
    if e.get("role") in HIGH_RISK:
        reasons.append(f"high-risk role {e['role']}")
    if e["actor"].startswith("app:"):
        reasons.append("change made by an app, not a person")
    if reasons:
        print(e["t"], e["activity"] + ":", e["target"], "|", "; ".join(reasons))

# Output:
# 11-29 02:14 Add user: svc-sync7 | change made by an app, not a person
# 11-29 02:40 Add app role assignment to service principal: app:mail-sync | high-risk role full_access_as_app; change made by an app, not a person
```
*Hunting the pattern in Entra audit entries. The events are an invented sample shaped like Microsoft's description, not Microsoft's data; activity names are real ones from Microsoft's audit activity reference.*

**Microsoft's guidance for defenders**, from the same post:

- Audit the privilege of every identity, especially **service principals with app-only permissions**, unknown or unused ones, and identities holding more than they need.
- Review every app holding **`EWS.AccessAsUser.All`** or **`full_access_as_app`**, and remove what is not needed. If an app must reach mailboxes, use **RBAC for applications in Exchange Online** to limit it to specific mailboxes.
- Audit who holds Exchange's **ApplicationImpersonation** role. (Microsoft has since removed that role from Exchange Online, in early 2025, and EWS has been off by default since October 2026 and shuts down for good on 1 April 2027, so today the review means finding which apps still use EWS.)
- Detection rules Microsoft listed for Sentinel (Microsoft's cloud SIEM) include *OAuth application being granted full_access_as_app permission* and *Addition of services principal/user with elevated permissions*; Defender for Cloud Apps (Microsoft's service that monitors cloud app use) alerts include *Increase in app API calls to EWS after a credential update*.

> **warn:** Misconception: the breach needed an exotic exploit. Microsoft stated it was not the result of a product vulnerability. A password spray, a missing MFA setting on a test tenant and an over-privileged legacy app were enough. Inventories of tenants and apps are security controls.

> **key:** Midnight Blizzard turned one unprotected account into mailbox access through apps: find an app with power, create apps of your own, grant them an application permission. Defend by inventorying every tenant and app, enforcing MFA everywhere, and alerting on grants of high-risk application permissions.

**Quiz:** Why did Conditional Access requiring MFA for corporate users not stop the mailbox reads, even if it had been configured in the corporate tenant?
A. Because the reads were done by apps with an application permission, and user-scoped Conditional Access does not apply to service principals
B. Because EWS does not support tokens
C. Because residential proxies bypass all policy
D. Because full_access_as_app disables Conditional Access tenant-wide

*Answer:* A. Because the reads were done by apps with an application permission, and user-scoped Conditional Access does not apply to service principals. App-only tokens are issued to the service principal through the client credentials grant; there is no user sign-in for a user policy to evaluate. Microsoft documents that user-scoped policies do not block service principals.

**Quiz:** Which single control from Microsoft's guidance would most directly have limited the damage of step 4?
A. Blocking all residential IP addresses
B. Requiring users to change passwords every 30 days
C. Scoping mailbox access for apps with RBAC for applications in Exchange Online, and removing unneeded full_access_as_app grants
D. Disabling Teams

*Answer:* C. Scoping mailbox access for apps with RBAC for applications in Exchange Online, and removing unneeded full_access_as_app grants. full_access_as_app opens every mailbox through EWS. Removing it where unneeded, and using RBAC for applications to restrict an app to the mailboxes it really needs, caps what a hijacked or malicious app can read. IP blocking fails against residential proxies.

## Lesson 6: Entra tokens: lifetimes, refresh tokens and revocation

Ana signs in to Outlook at 09:00 with password and MFA, and is never asked again for weeks. That is not one long session: it is a chain of short tokens renewed silently by a long one. Knowing the chain's lengths tells you how long a thief keeps access, and what "revoke" actually does.

From Microsoft's identity platform documentation:

- **Access token**: sent to an API. Its default lifetime is a random value between **60 and 90 minutes** (75 on average), spread to avoid hourly traffic spikes. It cannot be recalled once issued, except by services that support CAE (below).
- **Refresh token**: sent only to Entra ID to get new tokens. Default lifetime **90 days**, except 24 hours for single-page apps. Each use returns a fresh refresh token, and Microsoft notes it does **not** revoke the old one when it is used.
- **ID token**: tells the app who signed in (the OpenID Connect token from the prereqs).

**The property that surprises people.** Microsoft states that refresh tokens are bound to a combination of **user and client**, but **not to a resource or tenant**. A client can use one refresh token to get access tokens for any resource where it has permission. A stolen Outlook refresh token is therefore not "access to mail": it is access to whatever that client app was granted for that user.

**What ends a refresh token early.** Entra ID can revoke refresh tokens because of a change in credentials, a user action or an admin action. The admin action is **revokeSignInSessions** (PowerShell: `Revoke-MgUserSignInSession`), which invalidates the user's refresh tokens and session cookies. A password change or reset revokes only refresh tokens obtained with the password (Microsoft's revocation table), so revokeSignInSessions is the step that ends them all; disabling or deleting the account stops new tokens. One caveat from the same page: for guest (B2B, business-to-business) users, refresh tokens must be revoked in their home tenant, not in yours.

```
# Toy token service: a refresh token is bound to (user, client), not to one resource.
CONSENTED = {("ana", "mail-client"): {"graph": "Mail.Read", "sharepoint": "Sites.Read"}}
REVOKED_AT = {}          # user -> time of revokeSignInSessions
issued = {}              # refresh token -> (user, client, issue time)

def redeem(rt, resource, now):
    user, client, t0 = issued[rt]
    if REVOKED_AT.get(user, -1) >= t0:
        return f"t={now:>3} min {resource:10}: invalid_grant (revoked)"
    scope = CONSENTED[(user, client)].get(resource)
    if scope is None:
        return f"t={now:>3} min {resource:10}: no consent for this resource"
    new_rt = f"rt{len(issued)}"; issued[new_rt] = (user, client, t0)
    return f"t={now:>3} min {resource:10}: access token ({scope}), new refresh token {new_rt}"

issued["rt0"] = ("ana", "mail-client", 0)        # Ana signs in at t=0 with MFA
print(redeem("rt0", "graph", 70))                # silent renewal
print(redeem("rt0", "sharepoint", 75))           # same RT, different resource
print(redeem("rt0", "azure-mgmt", 80))           # never consented
REVOKED_AT["ana"] = 90                           # admin revokes sessions
print(redeem("rt1", "graph", 95))

# Output:
# t= 70 min graph     : access token (Mail.Read), new refresh token rt1
# t= 75 min sharepoint: access token (Sites.Read), new refresh token rt2
# t= 80 min azure-mgmt: no consent for this resource
# t= 95 min graph     : invalid_grant (revoked)
```
*A toy token service (simplified). One refresh token yields tokens for every resource the client was granted, the old token keeps working after use, and revocation kills the whole chain.*

**Animation: Ana's tokens over five hours, and what revocation changes**
1. 09:00 (t=0): one interactive sign-in with MFA issues an access token (here 75 minutes) and a refresh token valid for 90 days.
2. Each time an access token expires, the client silently redeems the refresh token. Ana sees nothing; the sign-in log records non-interactive sign-ins.
3. At t=100 malware copies the refresh token. The thief can now mint access tokens from anywhere, with Ana's MFA claim, until the token is revoked.
4. At t=180 an admin revokes Ana's sessions. Every refresh token dies at once, the thief's included. An access token the thief already holds lives until it expires, unless the service supports CAE.

**Continuous access evaluation (CAE).** Waiting up to 90 minutes after a revocation is too slow for an incident, and Microsoft says shorter lifetimes degraded reliability without removing the risk. CAE instead lets a resource subscribe to critical events from Entra ID and reject a token that has not expired. Microsoft lists the events: account deleted or disabled, password changed or reset, MFA enabled for the user, an admin revoking all refresh tokens, and high user risk detected by Entra ID Protection (Microsoft's risk engine). The resource answers with a **claims challenge** (HTTP 401 with a request for a new token) and a CAE-capable client goes back to Entra ID, where the user must reauthenticate.

CAE started with Exchange Online, SharePoint Online and Teams, and Microsoft Graph can also enforce location policies. Because revocation no longer depends on expiry, tokens in CAE sessions are **long-lived, up to 28 hours**. Without a CAE-capable client and resource, the default stays at about an hour.

> **warn:** Misconception: resetting a compromised user's password ends the attacker's access immediately. It revokes only refresh tokens obtained with the password (revoke sessions for the rest), and an access token already issued keeps working until it expires (up to 90 minutes) at any service that does not support CAE, and app sessions with their own cookies (the federation course's offboarding gap) are untouched.

> **key:** Entra access is a chain: a 60 to 90 minute access token renewed by a 90-day refresh token that is bound to user and client, not to a resource. Revocation cuts the chain; CAE cuts the current link at Exchange, SharePoint, Teams and Graph.

**Quiz:** A thief steals a refresh token issued to a mail client that Ana consented to for Mail.Read and Files.Read. What can the thief obtain?
A. Only mail access tokens, because the token was issued for Exchange
B. Nothing without Ana's MFA
C. Only an ID token
D. Access tokens for any resource the client was granted for Ana, including files

*Answer:* D. Access tokens for any resource the client was granted for Ana, including files. Microsoft documents refresh tokens as bound to user and client, not to a resource. The client can redeem it for access tokens to any resource where it holds permission, and the MFA claim from Ana's original sign-in carries over.

**Quiz:** An admin revokes a compromised user's sessions at 14:00. The attacker holds an access token for a third-party API (no CAE) issued at 13:50 with an 80-minute lifetime. Until when can the attacker call that API?
A. 15:10, when the access token expires
B. 14:00
C. Indefinitely, because revocation only affects passwords
D. 16:20

*Answer:* A. 15:10, when the access token expires. Revocation invalidates refresh tokens and sessions at once, but an already-issued access token is checked only by the resource. Without CAE, the resource accepts it until expiry: 13:50 plus 80 minutes is 15:10.

## Lesson 7: Device code phishing: Storm-2372 and signing in for someone else

A meeting-room TV cannot show a password form. The **device authorization grant** (RFC 8628, which the API, OAuth and JWT course mentioned) solves that: the device shows a short code, you type it into a browser on your phone or laptop, sign in there, and the TV receives tokens.

Read that again from an attacker's side. The party that *starts* the flow receives the tokens; the party that *signs in* is whoever types the code. Nothing ties the two together except a code that can be sent in an email. That is **device code phishing**: the victim signs in on the genuine Microsoft page, with real MFA, and hands the tokens to the person who generated the code.

**The flow in Entra ID**, from Microsoft's documentation of the grant:

1. The client POSTs to `https://login.microsoftonline.com/{tenant}/oauth2/v2.0/devicecode` with a client ID and scopes. The answer holds a long `device_code` (kept by the client), a short `user_code` (shown to the user), a `verification_uri` and `expires_in`. By default the user has **15 minutes** to sign in.
2. The user opens the verification page, enters the code and signs in.
3. Meanwhile the client polls the `/token` endpoint with the `device_code`, getting "authorization pending" until the user finishes, then an access token, an ID token (if `openid` was requested) and, if `offline_access` was requested, a **refresh token**.

For work and school accounts, Microsoft notes the user is not asked to sign in again to transfer the session to the device. The tokens belong to the client that started step 1, wherever it is.

**Animation: Device code phishing: victim signs in, attacker gets the tokens**
1. The attacker starts a device code flow, using the client ID of a legitimate app. Entra ID returns a user code valid for 15 minutes.
2. Storm-2372's lure: a fake Teams meeting invitation, after rapport built on WhatsApp or Signal, with the code presented as the meeting ID.
3. The victim enters the code on the real Microsoft page and completes MFA. Every check the victim was trained on passes: right URL, right logo, real MFA.
4. The attacker has been polling the token endpoint. Now it receives access and refresh tokens for the victim.
5. With the tokens, Storm-2372 searched mail through Graph for words like password, admin and credentials, exfiltrated results and sent new lures from the victim's mailbox.

**Storm-2372, February 2025.** Microsoft Threat Intelligence reported an active device code phishing campaign by Storm-2372 (a temporary name; Microsoft first assessed with moderate confidence that it aligns with Russian interests), running **since August 2024** against governments, NGOs (non-governmental organisations), IT services, defence, telecommunications, health, higher education and energy in Europe, North America, Africa and the Middle East. Microsoft stressed that the tokens are an industry standard and that it found no vulnerability in its code.

On 14 February 2025 Microsoft updated the post: the actor had switched to the client ID of the **Microsoft Authentication Broker**. That refresh token could be exchanged for a token for the **Device Registration Service**, letting the actor **register a device it controlled** in Entra ID, then obtain a **Primary Refresh Token** for it (next lesson) and collect email through that device. A device identity is a more durable foothold than one stolen refresh token.

The same month [Volexity](https://www.volexity.com/blog/2025/02/13/multiple-russian-threat-actors-targeting-microsoft-device-code-authentication/), a security firm, reported several Russian groups using the same technique from mid-January 2025, with at least one assessed (medium confidence) as overlapping APT29. In a July 2026 update Microsoft went further: it now assesses Storm-2372 as an initial access sub-cluster of **Midnight Blizzard**, the actor of lesson 5. So this device code campaign was one of that group's ways in.

**Prevention.** Microsoft's recommendation is to **block device code flow wherever possible**. Conditional Access has an **authentication flows** condition for this. Where some devices need it (for example Android meeting-room devices), block it everywhere except those devices in a specific network location. Test with a report-only policy first, and find current use by filtering the sign-in logs on the authentication protocol.

A useful detail: Entra applies **protocol tracking**. A session that began with device code flow stays marked, even through later refreshes, so a block policy also catches tokens descended from a device code sign-in. Since September 2024 Microsoft also enforces these policies on the Device Registration Service when a policy targets all resources, which matters for the Storm-2372 variant. To limit that variant further, restrict which users may register or join devices.

**Response.** Revoke the user's refresh tokens (revokeSignInSessions), delete any device registered during the window, and review what mail and files were touched.

```
# KQL (Kusto Query Language, for Sentinel and Azure Log Analytics):
# device code sign-ins in the last 14 days, by user and app.
KQL = """SigninLogs
| where TimeGenerated > ago(14d)
| where AuthenticationProtocol == "deviceCode"
| summarize Count = count(), IPs = make_set(IPAddress) by UserPrincipalName, AppDisplayName"""

# The same hunt in Python on sign-in and audit rows (simplified).
signins = [
  {"min": 600, "user": "room-12@corp", "AuthenticationProtocol": "deviceCode", "app": "Teams Rooms"},
  {"min": 615, "user": "lena@corp", "AuthenticationProtocol": "oAuth2", "app": "Outlook"},
  {"min": 640, "user": "omar@corp", "AuthenticationProtocol": "deviceCode", "app": "Microsoft Authentication Broker"},
]
audit = [{"min": 646, "activity": "Register device", "initiator": "omar@corp"}]
EXPECTED_DEVICE_CODE_USERS = {"room-12@corp"}      # the meeting-room devices

for s in signins:
    if s["AuthenticationProtocol"] != "deviceCode":
        continue
    if s["user"] in EXPECTED_DEVICE_CODE_USERS:
        print(f"{s['user']}: device code, expected (room device)")
        continue
    follow = [a for a in audit if a["initiator"] == s["user"]
              and 0 <= a["min"] - s["min"] <= 30]
    extra = f"; then '{follow[0]['activity']}' {follow[0]['min'] - s['min']} min later" if follow else ""
    print(f"{s['user']}: ALERT unexpected device code sign-in to {s['app']}{extra}")

# Output:
# room-12@corp: device code, expected (room device)
# omar@corp: ALERT unexpected device code sign-in to Microsoft Authentication Broker; then 'Register device' 6 min later
```
*Hunting device code use. The KQL (kept as a string so the block runs as Python) uses the real SigninLogs columns (AuthenticationProtocol takes the value deviceCode); the Python applies the same logic to an invented sample and adds Microsoft's suggested signal: a device registration soon after.*

> **warn:** Misconception: phishing-resistant MFA stops device code phishing. The victim authenticates on the genuine Entra page, so FIDO2 or passkeys work exactly as designed and the tokens still go to whoever started the flow. The fix is to block the flow, not to strengthen the login.

> **key:** In device code flow, the tokens go to whoever started the flow, not to whoever signed in. Block it with a Conditional Access authentication flows policy except where a known device needs it, and hunt for deviceCode in sign-in logs followed by device registrations.

**Quiz:** An email asks a user to enter a 'Teams meeting ID' at microsoft.com/devicelogin. The user does so and signs in with a FIDO2 key. What happened?
A. Nothing: FIDO2 binds the sign-in to the correct origin, so the attacker gets no tokens
B. Only an ID token was issued, which cannot read mail
C. The attacker, who started the device code flow, received tokens for the user; FIDO2 protected the login page but not the flow
D. The sign-in failed because FIDO2 is not supported for device code flow

*Answer:* C. The attacker, who started the device code flow, received tokens for the user; FIDO2 protected the login page but not the flow. The user signed in on the real Microsoft origin, so the passkey worked. The device authorization grant then issued tokens to the client that requested the code: the attacker. Blocking the flow is the control.

**Quiz:** A tenant blocks device code flow everywhere except for the SharePoint resource. A user's session began with a device code sign-in to SharePoint. They then try to open Exchange Online in the same session. What does Microsoft document?
A. Exchange is blocked, because the session is protocol tracked and the device code policy applies to later requests from it
B. Exchange is allowed because the user signed in normally
C. Exchange prompts for a new device code
D. The policy is ignored for refresh tokens

*Answer:* A. Exchange is blocked, because the session is protocol tracked and the device code policy applies to later requests from it. Microsoft's example is exactly this: protocol tracking keeps the session marked as device code through later refreshes, so a sign-in to Exchange in that session is blocked by the authentication flows policy.

## Lesson 8: Devices and the Primary Refresh Token: SSO bound to hardware

Ana signs in to a company laptop once in the morning, and Outlook, Teams and Edge are signed in without a prompt. On Windows that single sign-on rides on one artifact: the **Primary Refresh Token** (PRT). Microsoft describes it as a key artifact of Entra authentication, issued to Microsoft's own token brokers, used to request access and refresh tokens for apps on that device. Microsoft notes that the WAM token broker uses the PRT to get refresh and access tokens for the apps on the device.

First, the device states it depends on (from Microsoft's PRT documentation):

- **Entra registered**: a personal device where the user added a work account (for example by letting Outlook manage the device). The account is secondary; Windows sign-in is not through Entra.
- **Entra joined**: a company device whose Windows sign-in is the Entra account.
- **Entra hybrid joined**: joined to on-premises AD and registered in Entra ID; AD remains the primary authority for sign-in.

**How a PRT is protected.** During device registration, Windows creates two key pairs: a **device key** and a **transport key**. On a device with a **TPM** (Trusted Platform Module, a hardware chip that stores keys so software cannot export them), the private halves stay in the TPM; the public halves go to Entra ID.

At first sign-in, the request is signed with the device key. Entra ID returns the PRT (an opaque blob only Entra can read) and a **session key**, encrypted to the transport key so only that TPM can decrypt it. From then on every PRT use is signed with the session key: Microsoft calls it the **proof-of-possession** key. Holding the PRT blob without the session key is not enough.

Components you will see in logs and research: **CloudAP** (Windows' cloud authentication provider, which gets the PRT at sign-in), **WAM** (Web Account Manager, the token broker apps ask for tokens) and, for browsers, a signed **PRT cookie** sent in the `x-ms-RefreshTokenCredential` header.

**Animation: How a PRT is issued and used on an Entra joined laptop**
1. Windows sign-in: CloudAP asks Entra ID for a PRT, signing the request with the TPM-held device key. Entra checks the device is valid in the tenant.
2. Entra returns the PRT and a session key encrypted to the transport key. Only this TPM can decrypt it, and CloudAP re-protects it with the TPM.
3. Outlook asks WAM for a token. WAM signs a request containing the PRT with the session key; Entra verifies the signature against the key embedded in the PRT.
4. Edge gets SSO through a PRT cookie, signed with the session key over a nonce from Entra, in the x-ms-RefreshTokenCredential header.
5. A copy of the PRT blob alone fails: every use must be signed by a key that never leaves the TPM. That binding is what token theft (next lesson) tries to get around.

```
import hmac, hashlib, secrets

# Toy model of PRT proof of possession (real systems use TPM-held keys and JWTs).
session_key = secrets.token_bytes(32)          # stays inside the TPM on a real device
prt = {"blob": "opaque-PRT", "embedded_key": session_key}   # Entra can read its own blob

def sign(request, key):
    return hmac.new(key, request.encode(), hashlib.sha256).hexdigest()

def entra_accepts(prt_blob, request, signature):
    expected = sign(request, prt_blob["embedded_key"])
    return hmac.compare_digest(expected, signature)

nonce = secrets.token_hex(8)                    # fresh nonce from Entra ID
req = f"token for Outlook, nonce={nonce}"

print("device signs with TPM key:   ", entra_accepts(prt, req, sign(req, session_key)))
print("thief has PRT, guesses a key:", entra_accepts(prt, req, sign(req, secrets.token_bytes(32))))
print("thief replays old signature: ", entra_accepts(prt, f"token for Outlook, nonce={secrets.token_hex(8)}", sign(req, session_key)))

# Output:
# device signs with TPM key:    True
# thief has PRT, guesses a key: False
# thief replays old signature:  False
```
*A toy model of proof of possession (HMAC stands in for TPM signing; real PRT requests are signed JWTs). The PRT is useless without the session key, and a fresh nonce defeats replay of an old signature.*

**Facts that matter for defenders**, from the same documentation:

- A PRT is valid for **90 days** and is renewed continuously while the device is used; CloudAP renews it every **4 hours** during Windows sign-in.
- **Conditional Access is not evaluated when a PRT is issued or renewed.** It is evaluated when the PRT is used to get tokens for apps.
- A PRT can carry an **MFA claim**: Windows Hello for Business sign-in counts as MFA and keeps extending it, and MFA done during a WAM prompt is imprinted on the renewed PRT. App tokens obtained with it inherit the claim.
- Invalidation: disabling or deleting the **user** or the **device** in Entra ID invalidates PRTs; a password change invalidates a PRT that was obtained with the password.
- Without a working TPM the keys are software-protected and much easier to steal.

**Where attacks come in.** A PRT is the most valuable token on a device, which is why Storm-2372 registered its own device to obtain one (previous lesson), and why Microsoft Defender for Endpoint (Microsoft's endpoint detection and response agent) has a detection, *Attempted access of Primary Refresh Token*, that feeds the user's risk in Entra ID Protection.

> **warn:** Misconception: a device-based Conditional Access rule means only company laptops get in. It means the token request came with a valid device identity. A device an attacker registers is a real device object, which is why device registration and join rights should be restricted and new registrations reviewed.

> **key:** The PRT is the device's master refresh token. Its strength is the TPM-held session key that signs every use; its weak points are devices without TPMs, attacker-registered devices, and the fact that Conditional Access runs when it is used, not when it is issued.

**Quiz:** An attacker copies the PRT blob from a laptop's memory but cannot extract keys from the TPM. Can they use it from their own machine?
A. No: requests using the PRT must be signed with the session key, which only that TPM can use
B. Yes: the PRT is a bearer token like any refresh token
C. Yes, but only for 4 hours
D. Only for browser sign-in

*Answer:* A. No: requests using the PRT must be signed with the session key, which only that TPM can use. Microsoft documents that the session key is the proof-of-possession key for every PRT request and is protected by the TPM. The blob alone is insufficient; the attacker would need to act on the device itself.

**Quiz:** Storm-2372 obtained a PRT through a device it registered. Which response removes that foothold most directly?
A. Resetting the user's password only
B. Disabling or deleting the attacker-registered device in Entra ID and revoking the user's sessions
C. Enabling security defaults
D. Blocking the user's home IP address

*Answer:* B. Disabling or deleting the attacker-registered device in Entra ID and revoking the user's sessions. Microsoft lists disabling or deleting the device as invalidating its PRT. A password reset invalidates PRTs obtained with the password, but the device remains registered; revoking sessions clears the refresh tokens as well.

## Lesson 9: Token theft and replay, and binding tokens to devices

Microsoft's token theft playbook defines the attack in one sentence: threat actors compromise and replay tokens issued to a user, **even if that user has satisfied multifactor authentication**. Because the authentication requirements were met, the stolen token is granted access.

You have met the ways tokens get stolen in earlier courses: an **adversary-in-the-middle** (AiTM) phishing proxy that relays the real login and keeps the session cookie (authentication course), **infostealer** malware that copies browser cookies and token caches from a laptop, and lures like device code phishing (lesson 7). In Entra the stolen item is usually one of three things: the browser session cookie for `login.microsoftonline.com`, an app's refresh token, or, on a weakly protected device, PRT material.

**Why passkeys are not the end of the story.** Phishing-resistant MFA, such as FIDO2 passkeys or Windows Hello for Business, stops AiTM proxies, because the credential is bound to the real origin and will not sign for the proxy's domain. It does nothing about a cookie or refresh token stolen *after* a genuine sign-in, by malware on the user's own machine. Defence therefore has two halves:

1. Make sign-in **unphishable**: phishing-resistant methods, and blocked flows like device code where unneeded.
2. Make tokens **useless elsewhere**: bind them to the device that obtained them, require a compliant device, and revoke fast when something looks wrong.

**Animation: Where each control breaks a token theft**
1. Two routes to the same loot: a phishing proxy or lure during sign-in, or malware reading tokens after a genuine sign-in.
2. The attacker replays the token from their own machine. Entra sees a valid token with an MFA claim and issues new access tokens.
3. Phishing-resistant MFA and blocking device code flow remove the first route, but not the malware route.
4. Token Protection accepts only device-bound sign-in tokens, so a copied token fails from another machine. A compliant-device requirement does the same for unmanaged machines.
5. If replay succeeds anyway, risk detections and revocation, enforced near real time by CAE at Microsoft 365 services, limit how long it lasts.

**Token Protection** is a Conditional Access session control that, in Microsoft's words, ensures only device-bound sign-in session tokens, like PRTs, are accepted when applications request access. A token copied off the device cannot be used because the copy has no TPM-held key. Its limits, as documented now: it is enforced only for **native applications** reaching Exchange Online, SharePoint Online and Teams, on Windows 10 or newer devices that are Entra joined, hybrid joined or registered, and on macOS 14+ and iOS 16+ devices managed through MDM (mobile device management) with Microsoft's Enterprise SSO plug-in; browser support is a **preview** limited to selected web apps reaching Azure Resource Manager. Microsoft advises starting in report-only mode.

**Requiring a compliant device** (managed by Intune, Microsoft's device management service, and meeting its policy) is the broader control: a token request from the attacker's own unmanaged machine does not satisfy it.

**Revoke fast.** Lesson 6 showed the numbers. The script below compares them.

```
# A thief replays a stolen access token. The admin revokes sessions 20 minutes
# after the token was issued. How long does the stolen token keep working?
REVOKE_AT = 20                       # minutes after issue

for lifetime in (60, 75, 90):        # Entra's default: random 60-90 minutes
    print(f"no CAE, {lifetime}-min token: works {lifetime - REVOKE_AT} more minutes "
          f"(refresh token fails at once)")

# CAE-capable client and resource (Exchange, SharePoint, Teams, Graph):
# the resource subscribes to the revocation event and rejects the token with
# a claims challenge, even though it is valid for up to 28 hours.
print("CAE: rejected within minutes, despite a lifetime of up to 28 hours")

# Output:
# no CAE, 60-min token: works 40 more minutes (refresh token fails at once)
# no CAE, 75-min token: works 55 more minutes (refresh token fails at once)
# no CAE, 90-min token: works 70 more minutes (refresh token fails at once)
# CAE: rejected within minutes, despite a lifetime of up to 28 hours
```
*How long a stolen access token survives a revocation 20 minutes after issue, using Microsoft's documented lifetimes. 'Within minutes' is Microsoft's description of CAE critical events, not a measured number.*

**Detection**, from Microsoft's playbook: Entra ID Protection detections such as *Anomalous token* (atypical token characteristics or use from an unfamiliar location), *Unfamiliar sign-in properties*, and *Attempted access of Primary Refresh Token* from Defender for Endpoint. Microsoft tells analysts to give immediate attention to **non-interactive** sign-ins with unfamiliar properties: a replayed refresh token shows up there, not as an interactive login. Then look for persistence the attacker added: new MFA methods, newly registered devices, mailbox forwarding and inbox rules.

**Remediation list** from the same playbook: disable affected users and devices, revoke current tokens, reset passwords (twice in AD for hybrid accounts, as Microsoft's revoke-access guide says), remove added MFA methods and devices, clean the infected device, delete suspicious mail rules, and roll back changes made by compromised privileged accounts.

> **warn:** Misconception: if the sign-in log shows MFA, the session is the user's. A replayed token carries the MFA claim from the original sign-in. Judge sessions by where and how tokens are used afterwards, especially in non-interactive sign-ins, not by the MFA flag alone.

> **key:** Passkeys protect the login; device binding protects what the login produces. Use both, plus a compliant-device requirement, and keep revocation and CAE ready for the replay that gets through.

**Quiz:** A user with a FIDO2 passkey has an infostealer on a work laptop that copies the browser's Entra session cookie. Which control would stop the attacker reusing it from their own computer?
A. A Conditional Access policy requiring a compliant device (or Token Protection where supported), so the attacker's machine fails the device check
B. Requiring a stronger passkey
C. Shorter passwords
D. Blocking device code flow

*Answer:* A. A Conditional Access policy requiring a compliant device (or Token Protection where supported), so the attacker's machine fails the device check. The passkey already did its job at sign-in; the theft happened after. Only a control evaluated at token use, such as a device compliance requirement or device-bound tokens, rejects the replay from another machine.

**Quiz:** Which log should an analyst check first for silent use of a stolen refresh token?
A. Interactive sign-ins, filtered on failed MFA
B. The Windows Security log on the domain controller
C. Non-interactive user sign-ins from IPs or devices the user never used interactively
D. Exchange message trace

*Answer:* C. Non-interactive user sign-ins from IPs or devices the user never used interactively. Redeeming a refresh token is a non-interactive sign-in. Microsoft's playbook calls out unfamiliar non-interactive sign-ins for immediate attention.

## Lesson 10: Conditional Access in Entra: baselines and the gaps attackers use

Conditional Access is an if-then decision at sign-in (if this user, app, device or location, then require MFA, require a compliant device, or block), with every applicable policy enforced. This lesson is about what a real Entra tenant gets wrong: what it starts with, what it forgets to cover, and which sign-ins never meet a policy at all.

**Two starting points.**

- **Security defaults**: preconfigured settings for tenants without Conditional Access licences (Entra ID Free). They require every user to register for MFA, require MFA for administrators and when needed for others, block legacy authentication and device code flow, and protect privileged activities such as Azure portal access. Microsoft rolls them out to new tenants at creation (tenants created since 22 October 2019 may already have them), with a 24-hour grace period before they are enforced.
- **Conditional Access**: custom policies, needing Entra ID P1 or P2. Microsoft says organisations with those licences should use Conditional Access rather than security defaults.

**Block legacy authentication first.** Legacy protocols (older mail protocols and clients using basic authentication) cannot do MFA. Microsoft's analysis: more than **97%** of credential stuffing attacks and more than **99%** of password spray attacks use legacy authentication. Microsoft did not say which protocol Midnight Blizzard's spray (lesson 5) used; it needed only an account without MFA, which is why blocking legacy authentication and requiring MFA go together. Exchange Online itself switched off Basic authentication for most protocols from 1 October 2022, with SMTP AUTH announced next, so the block now mostly catches what is left.

**The gaps.** Each item below is from Microsoft's documentation:

1. **Service principals are not users.** Calls made by service principals are not blocked by policies scoped to users. [Conditional Access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity) can target them, but it needs Workload ID Premium licences, covers only single-tenant service principals registered in your tenant (not multitenant or third-party SaaS apps, not managed identities) and is not enforced through group membership.
2. **Exclusions.** Microsoft itself recommends excluding emergency accounts and service accounts such as the Entra Connect Sync account. Every exclusion is an account no policy protects, so each needs its own compensating control and monitoring.
3. **Flows you did not target.** Device code flow is allowed unless security defaults or an authentication flows policy blocks it (lesson 7).
4. **Issuance is not use.** Conditional Access is not evaluated when a PRT is issued or renewed, and a token stolen after a compliant sign-in may never meet a policy again (lessons 8 and 9).

**Animation: A toy policy engine, and four sign-ins it treats differently**
1. Three policies: MFA for all users, block legacy auth, block device code. Each has exclusions; the MFA policy also excludes a scanner service account.
2. Ana signs in with only a password. No block applies; the MFA policy adds a requirement Ana has not met.
3. The same user through device code flow: the third policy matches the flow and blocks it outright.
4. The excluded service account signs in with a password alone and gets in: nothing applies to it. A sprayed password on this account is a full compromise.
5. A service principal with a client secret never reaches the user policies at all. This is the Midnight Blizzard path.

**Testing before enforcing.** Conditional Access policies can lock out a whole company, so Microsoft provides **report-only** mode (evaluate and log, enforce nothing) and the **What If** tool (show which policies would apply to a given sign-in). Every new policy should spend time in report-only, and the sign-in log's Conditional Access tab shows what each policy decided.

**What a policy set needs to cover**, distilled from Microsoft's common policies and the gaps above:

- MFA for all users, phishing-resistant MFA for administrators.
- Block legacy authentication; block device code flow except named devices.
- Require a compliant or hybrid joined device for sensitive apps and for admin portals.
- Sign-in risk and user risk policies (Entra ID Protection) to force MFA, a password change or a block.
- Workload identity policies (or strict app reviews where unlicensed) for service principals.
- A short, reviewed exclusion list, with alerts on every excluded account's sign-in.

> **warn:** Misconception: 'We have Conditional Access requiring MFA, so password spraying is solved.' Only for accounts and flows the policies cover. Excluded service accounts, legacy protocols if not blocked, and service principals with secrets all sit outside it, and attackers spray exactly those.

> **key:** A Conditional Access policy set is only as strong as what it does not cover. Inventory the exclusions, the service principals and the allowed flows, block legacy authentication and device code, and test every change in report-only mode first.

**Quiz:** A tenant's only Conditional Access policy requires MFA for 'All users' and excludes the group 'Service Accounts'. An attacker sprays passwords. Which account is the most valuable target?
A. A regular user, because MFA is optional for them
B. The emergency access account, because it has no MFA
C. A guest user
D. An account in 'Service Accounts': a correct password is enough, because no policy applies to it

*Answer:* D. An account in 'Service Accounts': a correct password is enough, because no policy applies to it. Excluded accounts are evaluated by no policy, so a sprayed password suffices. Emergency accounts should be protected by a phishing-resistant credential, not by Conditional Access; service accounts need managed identities or workload policies instead.

**Quiz:** Your company buys a multitenant SaaS app and grants it an application permission. You license Workload ID Premium. Can a workload identity Conditional Access policy restrict where that app signs in from?
A. Yes, all service principals are covered
B. Only if the app is added to a group
C. No: Microsoft documents that these policies cover only single-tenant service principals registered in your tenant, not multitenant or third-party SaaS apps
D. Only for managed identities

*Answer:* C. No: Microsoft documents that these policies cover only single-tenant service principals registered in your tenant, not multitenant or third-party SaaS apps. The documented scope is single-tenant service principals registered in your tenant. Multitenant SaaS apps and managed identities are excluded, and group-based assignment is not enforced, so control those apps through their grants and reviews.

## Lesson 11: Hybrid identity: Entra Connect, PTA, Seamless SSO and Tier 0

Most tenants are not born in the cloud. Their users come from an on-premises Active Directory, copied up by a sync engine, and some of them still log in against AD. Microsoft's guidance on protecting Microsoft 365 from on-premises attacks names the two threat vectors that result: **federation trust relationships** and **account synchronization**. Both can give an attacker administrative access to the cloud.

The federation vector you know from the federation course: whoever holds the AD FS token-signing key can impersonate any user (Golden SAML). This lesson covers the other bridges, and why each one is Tier 0 in the sense of the AD course: if it can control identities, it belongs to the control plane.

**Microsoft Entra Connect Sync** (formerly Azure AD Connect) is a Windows server application that reads AD and writes to Entra ID. Microsoft documents the accounts it uses:

- The **AD DS Connector account** reads and writes AD. Express setup creates it with a name starting `MSOL_` and grants it **Replicate Directory Changes** and **Replicate Directory Changes All**, which password hash sync needs. These are exactly the rights behind DCSync in the AD course.
- The **Entra Connector account** writes to Entra ID: a user with the **Directory Synchronization Accounts** role or, from version 2.6.84.0 (required by April 2027), an app with a certificate.
- The **ADSync service account** runs the sync service and its database.

Microsoft states that the Entra Connect server **must be treated as a Tier 0 component** and hardened as a control plane asset: admin access only for domain admins or tightly controlled groups, privileged access workstations, NTLM denied on the server, LAPS for its local admin password. It also warns that whoever controls the server can manipulate users in Entra ID.

**Three ways users authenticate in a hybrid tenant.**

1. **Password hash synchronization (PHS).** Every **2 minutes** the sync agent requests users' NT hashes (the MD4 hash from the AD course) from a DC over the replication protocol. It never sees plaintext. It adds a 10-byte per-user salt and runs the hash through PBKDF2 with **1,000 iterations of HMAC-SHA256**, and sends only that result to Entra ID. Microsoft notes the cloud value cannot be used for pass-the-hash on premises. Entra ID checks passwords itself, so sign-ins keep working if AD is down.
2. **Pass-through authentication (PTA).** Entra ID sends the password, encrypted, to **authentication agents** on premises, which check it against AD. The agents make only outbound connections. Microsoft says to treat their servers as Tier 0, like a domain controller.
3. **Federation** with AD FS (federation course). Microsoft's recommendation is to disable federation for Microsoft 365 authentication where possible.

PHS has a security bonus: Microsoft's token theft playbook recommends managed authentication with PHS rather than federation because it gives Entra ID access to additional signals.

**Animation: The bridges between AD and Entra ID, and why each is Tier 0**
1. Sync: the Entra Connect server uses its connector account's replication rights to pull hashes from DCs every two minutes, then writes to Entra ID.
2. Pass-through authentication: Entra ID asks on-premises agents to check passwords against AD. An attacker on an agent server sits in every sign-in.
3. Seamless SSO: a computer account whose Kerberos key Entra ID holds, so domain-joined PCs can sign in to the cloud with a Kerberos ticket.
4. Federation adds a fourth bridge: AD FS's signing key, the Golden SAML case from the federation course.
5. Each red box can create or impersonate cloud identities. All of them belong in Tier 0, with the domain controllers.

**Seamless SSO and its computer account.** Seamless SSO lets a domain-joined PC on the corporate network sign in to Entra ID without a password. Enabling it creates a computer account, **AZUREADSSOACC** (the computer account that, in Microsoft's words, represents Entra ID), in each synced forest, with Kerberos SPNs, and shares that account's **Kerberos decryption key** with Entra ID. At sign-in the browser asks AD for a service ticket for that account, and Entra ID decrypts the ticket to learn who the user is.

Recall the silver ticket from the AD course: a service ticket forged with the service account's key, which the service accepts without asking a DC. The same logic applies here. Anyone holding a copy of the AZUREADSSOACC key (for example after a DCSync) can build a ticket for a synced user that Entra ID will decrypt and trust; the offensive security firm Malcrove documented this route in its SeamlessPass research. Seamless SSO does not skip MFA or Conditional Access, Malcrove noted, so accounts excluded from MFA are the real exposure.

Microsoft's instructions: only Domain Admins should manage the account, Kerberos delegation on it must be off, its key must be treated as sensitive and **rolled over at least every 30 days**, and it should use AES rather than RC4. Microsoft also says the July 2026 Windows Server update changes the default Kerberos encryption type in AD DS from RC4 to AES-256, so accounts still on RC4 may break: roll the key first, then switch encryption.

```
# Read-only checks on premises (ActiveDirectory module; not run here).
Get-ADComputer AZUREADSSOACC -Properties PasswordLastSet, msDS-SupportedEncryptionTypes |
  Select-Object Name, PasswordLastSet, msDS-SupportedEncryptionTypes

# In Entra ID (Microsoft Graph PowerShell): which accounts hold the sync role?
$role = Get-MgDirectoryRole | Where-Object DisplayName -eq "Directory Synchronization Accounts"
Get-MgDirectoryRoleMember -DirectoryRoleId $role.Id
```
*PowerShell to gather the facts (not run here), using the Graph commands Microsoft documents for listing sync service accounts. With app-based authentication the connector is an app, and Microsoft warns an Application Administrator could add a credential to it and act as it (lesson 3).*

```
from datetime import date

TODAY = date(2026, 11, 13)
# Exported from AD (simplified): who holds "Replicate Directory Changes All"
# on the domain, and when the Seamless SSO account's key last changed.
replication_all = ["Domain Controllers", "Enterprise Domain Controllers",
                   "MSOL_3f9a1c2b7e4d", "helpdesk-tools"]
expected = {"Domain Controllers", "Enterprise Domain Controllers"}
sso_account = {"name": "AZUREADSSOACC$", "pwdLastSet": date(2026, 3, 2),
               "encryption": "RC4_HMAC_MD5"}

for holder in replication_all:
    if holder in expected:
        continue
    kind = "sync connector: Tier 0, can read every hash" if holder.startswith("MSOL_") \
        else "UNEXPECTED: investigate"
    print(f"replication right: {holder:18} {kind}")

age = (TODAY - sso_account["pwdLastSet"]).days
print(f"{sso_account['name']} key age: {age} days "
      f"({'overdue' if age > 30 else 'ok'}, Microsoft advises rolling at least every 30)")
if sso_account["encryption"].startswith("RC4"):
    print("Seamless SSO still uses RC4: roll the key, then move it to AES-256")

# Output:
# replication right: MSOL_3f9a1c2b7e4d  sync connector: Tier 0, can read every hash
# replication right: helpdesk-tools     UNEXPECTED: investigate
# AZUREADSSOACC$ key age: 256 days (overdue, Microsoft advises rolling at least every 30)
# Seamless SSO still uses RC4: roll the key, then move it to AES-256
```
*A Python check on an invented export of those facts, dated to this course's November 2026 timeframe.*

**Account synchronization as an attack path.** Because sync writes cloud objects from AD, control of AD or of the sync server can change cloud users. Microsoft's hardening list for the server adds two settings: disable **soft matching** (linking an AD user to an existing cloud user by matching attributes) and disable **hard match takeover** (letting sync take over a cloud-managed object), since an attacker could use either to take control of a cloud account, including its password hash when PHS is on.

Microsoft's architectural rule closes the loop: **no on-premises account should hold administrative privileges in Microsoft 365**. Cloud admins should be cloud-only accounts, with phishing-resistant credentials, protected by Conditional Access and used from cloud-managed privileged access workstations. Then a fallen AD forest is a bad day, not a lost tenant.

**Recovery link.** The AD course's recovery plan resets signing material such as AD CS and AD FS keys. Add these: reset the AD DS Connector account and Entra Connector account credentials, roll the AZUREADSSOACC key (Microsoft's FAQ warns to run the rollover cmdlet only once per forest), re-register PTA agents from clean servers, and rotate AD FS signing certificates twice if federation is used.

> **warn:** Misconception: the Entra Connect server is 'just a sync box' that a server team can patch and manage like any other. Its connector account can replicate every password hash from AD and its cloud account can write users to the tenant. Microsoft requires treating it as Tier 0.

> **key:** Every component that bridges AD to Entra ID (the sync server and its accounts, PTA agents, the AZUREADSSOACC key, AD FS) can create or impersonate cloud identities. Treat each as Tier 0, roll the Seamless SSO key at least every 30 days, and keep cloud admins cloud-only.

**Quiz:** An attacker has Domain Admin on premises. The tenant uses PHS and Seamless SSO, and all Global Administrators are synced accounts. Which change removes the most direct path to Global Administrator?
A. Switching from PHS to PTA
B. Disabling Teams
C. Making Global Administrators cloud-only accounts with phishing-resistant MFA, so no on-premises object holds cloud admin rights
D. Enabling the AD recycle bin

*Answer:* C. Making Global Administrators cloud-only accounts with phishing-resistant MFA, so no on-premises object holds cloud admin rights. With synced admins, control of AD or the sync server can change those accounts (passwords, soft or hard matching). Microsoft's rule is that no on-premises account should hold Microsoft 365 admin rights. Switching to PTA moves the bridge to new Tier 0 agents; it does not remove it.

**Quiz:** Why does Microsoft recommend rolling the AZUREADSSOACC Kerberos decryption key at least every 30 days?
A. Because anyone holding a copy of that key can create tickets Entra ID trusts for synced users, so a regular rollover limits how long a stolen copy stays useful
B. Because Kerberos tickets expire after 30 days
C. To change the encryption from AES to RC4
D. Because the key is needed to sync passwords

*Answer:* A. Because anyone holding a copy of that key can create tickets Entra ID trusts for synced users, so a regular rollover limits how long a stolen copy stays useful. Entra ID decrypts Seamless SSO tickets with that key, so a stolen copy works like a silver ticket key for the cloud sign-in. Rolling it regularly, and after any AD compromise, retires old copies.

## Lesson 12: Taking over admins: help desks, MFA resets and rogue federation

The authentication course told the help-desk story: a caller impersonates an employee, convinces IT to reset the password and move MFA to a new phone, and from then on every log looks legitimate. In an Entra tenant that story has specific mechanics and specific controls, and the most damaging version targets administrators.

Microsoft tracks the group behind many of these intrusions as **Octo Tempest** (Tempest: financially motivated), which overlaps with what others call Scattered Spider, 0ktapus and UNC3944. Microsoft describes a native English-speaking collective, first seen in early 2022 selling SIM swaps, that by mid-2023 had become an affiliate of the ALPHV/BlackCat ransomware operation and was encrypting VMware ESXi servers (hypervisors that host many virtual machines). CISA and the FBI's advisory AA23-320A describes the same pattern, and the authentication course covered the 2023 MGM Resorts intrusion, where reporting (not an official account) said a help-desk call was the likely start.

**The Entra mechanics**, from Microsoft's Octo Tempest analysis:

1. **Research and impersonation.** The actor studies the target, mimics the employee's speech and uses personal details to persuade technical administrators, such as support and help desk staff, to **reset passwords and MFA methods**. In some cases it used a compromised manager's account to approve its own requests.
2. **Self-service reset after a SIM swap.** With control of the employee's phone number, it starts a **self-service password reset** (SSPR).
3. **Persistence through federation.** With admin rights, it targets federated identity providers, using tools such as **AADInternals** (a PowerShell module for administering Azure AD and Office 365, widely used in security research) to **federate existing domains**, or adds and federates **new domains** that spoof legitimate ones. Then it can forge SAML tokens for any user, with MFA claims satisfied: Golden SAML with a key it created itself. Microsoft saw the same move with Okta's Org2Org feature (which links two Okta orgs) where Okta is the IdP.

Recall the federation course's Okta case (August 2023): the same idea, a second identity provider added after a help-desk reset of a super administrator.

**Animation: From a phone call to a federated domain the attacker controls**
1. The caller poses as an IT admin who lost their phone, using personal details found online.
2. The help desk resets the admin's password and deletes the old MFA methods. Both are audit events: Reset password (by admin), Admin deleted security info.
3. The caller signs in and registers a new MFA method: User registered security info, minutes after the reset.
4. With admin rights, the attacker makes a domain federated to an identity provider it controls (Set domain authentication).
5. Now the attacker's IdP signs tokens for any user in that domain, MFA claim included. Resetting the admin's password does not end this.

**Controls that break the chain.**

- **Positive identification at the help desk.** Mandiant's 2025 [hardening guidance](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/) against UNC3944 says to verify identity before changing any security information, at least for privileged accounts: out-of-band confirmation such as a call back to a registered number, no reliance on publicly available personal data, and requiring strong authentication before a user changes their own MFA methods. In elevated-threat periods, temporarily disable self-service MFA resets.
- **Limit who can reset whom.** Entra already scopes this: Helpdesk Administrators can reset passwords only for non-administrators and some roles; resetting an admin's methods needs Privileged Authentication Administrator. Microsoft's Octo Tempest guidance adds: scope help desk privilege to exclude operations over Global Administrators, and use Administrative Units (sub-scopes of the directory) to segment admin power.

- **Restrict where MFA can be registered.** Mandiant recommends Conditional Access that allows MFA registration and changes only from trusted locations or compliant devices.
- **Admins on phishing-resistant MFA and PIM.** A reset does not grant a passkey; PIM activation can require MFA and approval.
- **Watch federation.** Review all custom domains and their federation settings; alert on *Set domain authentication* and *Set federation settings on domain*.

```
# Entra audit rows (simplified). Pattern from Octo Tempest / Scattered Spider:
# help desk resets an admin, a new MFA method appears, then a domain is federated.
audit = [
  {"min": 0,  "activity": "Reset password (by admin)", "by": "helpdesk-07", "target": "it-admin-2"},
  {"min": 4,  "activity": "Admin deleted security info", "by": "helpdesk-07", "target": "it-admin-2"},
  {"min": 9,  "activity": "User registered security info", "by": "it-admin-2", "target": "it-admin-2"},
  {"min": 31, "activity": "Set domain authentication", "by": "it-admin-2", "target": "corp-sso.example"},
]
PRIVILEGED = {"it-admin-2"}
RISKY = {"Set domain authentication", "Set federation settings on domain"}

reset_at = {}
for e in audit:
    if e["target"] in PRIVILEGED and e["by"].startswith("helpdesk"):
        reset_at[e["target"]] = e["min"]
        print(f"t+{e['min']:>2}: {e['activity']} on privileged {e['target']} by {e['by']}")
    elif e["activity"] == "User registered security info" and e["by"] in reset_at:
        print(f"t+{e['min']:>2}: new MFA method {e['min'] - reset_at[e['by']]} min after a help desk reset")
    elif e["activity"] in RISKY:
        print(f"t+{e['min']:>2}: ALERT {e['activity']} by {e['by']} on {e['target']}")

# Output:
# t+ 0: Reset password (by admin) on privileged it-admin-2 by helpdesk-07
# t+ 4: Admin deleted security info on privileged it-admin-2 by helpdesk-07
# t+ 9: new MFA method 5 min after a help desk reset
# t+31: ALERT Set domain authentication by it-admin-2 on corp-sso.example
```
*Correlating the chain in audit data. Invented sample (helpdesk-07 is imagined as a help desk lead holding Privileged Authentication Administrator); the activity names are real entries in Microsoft's audit activity reference.*

> **warn:** Misconception: after a help-desk takeover, resetting the victim's password and MFA again evicts the attacker. If the attacker federated a domain or added an app credential, they can mint access without that account. Check federation settings, app credentials, role assignments and registered devices before calling it contained.

> **key:** Help-desk takeovers turn a phone call into admin credentials, and admin credentials into persistence (federated domains, app secrets, devices). Verify callers out of band, keep admin resets in a small privileged role, require phishing-resistant MFA for admins, and alert on any federation change.

**Quiz:** A Helpdesk Administrator is phoned by someone claiming to be a Global Administrator and asks to reset their password. What does Entra's role design do?
A. Allows the reset, since Helpdesk Administrators reset any password
B. Prevents it: Helpdesk Administrators can reset only non-administrators and some roles; an admin's credentials need Privileged Authentication Administrator
C. Sends the request to the user's manager automatically
D. Allows it only during business hours

*Answer:* B. Prevents it: Helpdesk Administrators can reset only non-administrators and some roles; an admin's credentials need Privileged Authentication Administrator. Microsoft's role reference limits Helpdesk Administrator to non-administrators and a few roles. That limit is deliberate: the social engineer then has to reach the smaller set of people who can reset admins, which is where verification must be strongest.

**Quiz:** After containing an Octo Tempest-style intrusion, which audit activity indicates persistence that survives resetting every compromised user?
A. User registered security info
B. Set domain authentication (a domain switched to federated)
C. Reset password (self-service)
D. Update user

*Answer:* B. Set domain authentication (a domain switched to federated). Federating a domain to an attacker's identity provider lets them sign tokens for any user in that domain, independent of user passwords. It must be found and reverted, and the federation settings of every domain reviewed.

## Lesson 13: The logs: sign-ins, audit, Graph activity and MailItemsAccessed

Every lesson so far ended with a log entry. This lesson puts them together, because in an Entra or Microsoft 365 incident the first questions are always the same: *which identities were used, from where, what did they change, and what data did they touch?* Four log families answer them.

**1. Entra sign-in logs.** Every sign-in to the tenant, in four categories: **interactive user** (a person entered credentials), **non-interactive user** (a client silently redeemed a refresh token or PRT), **service principal** (an app using its own credential) and **managed identity**. Key fields: user, app, resource, IP, location, device, the authentication protocol (for example `deviceCode`), Conditional Access results, risk level and the original transfer method used for protocol tracking.

**2. Entra audit logs.** Every change to the directory: users, groups, roles, apps, consents, credentials, devices, domains. Entries are system generated and cannot be changed or deleted.

**3. Microsoft Graph activity logs.** An audit trail of every HTTP request Microsoft Graph receives for the tenant: which app, which user or service principal, which URI. This is how you see *what an app did with* its token, such as searching mailboxes. They require Entra ID P1 or P2, and they are not retained unless you send them to Log Analytics, storage or an event hub.

**4. Microsoft 365 Unified Audit Log (UAL)**, managed in Microsoft Purview (Microsoft's compliance suite). It holds workload activity such as Exchange, SharePoint and Teams events. The key Exchange record is **MailItemsAccessed**: it covers all mail protocols (POP, IMAP, MAPI, EWS, Exchange ActiveSync, REST). A **Bind** record names each message accessed (by Internet message ID, aggregated over 2-minute windows); a **Sync** record, written when desktop Outlook downloads a folder, covers the whole folder. Microsoft's forensic guidance: if a sync happened in the attacker's context (same IP and protocol), assume the whole mailbox was copied.

**Retention decides what you can investigate.** From Microsoft's [retention table](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention): Entra audit and sign-in logs are kept **7 days** on Entra ID Free and **30 days** on P1 or P2. Graph activity logs are kept only if exported. Upgrading a licence is not retroactive. So the first step of any Entra programme, before the incident, is a diagnostic setting that streams these logs to a SIEM or Log Analytics workspace.

In Log Analytics and Sentinel the tables are `SigninLogs`, `AADNonInteractiveUserSignInLogs`, `AADServicePrincipalSignInLogs`, `AuditLogs` and `MicrosoftGraphActivityLogs`; queries are written in **KQL** (Kusto Query Language, Microsoft's query language for these stores, which appears in SC-200, the Security Operations Analyst certification).

**Animation: Joining three logs: a replayed token and the mail it read**
1. One interactive sign-in with MFA from the user's usual IP. Then non-interactive sign-ins: token renewals.
2. Two renewals come from an IP the user never signed in from interactively: the signature of a replayed refresh token.
3. Join to MailItemsAccessed on the same IP: 412 messages bound one by one, plus a Sync event.
4. Report. Following Microsoft's guidance, the Sync in the attacker's context means treating the whole mailbox as copied, not just the 412 messages.

```
// New credentials added to apps or service principals in the last 7 days
AuditLogs
| where TimeGenerated > ago(7d)
| where OperationName in ("Add service principal credentials",
    "Update application - Certificates and secrets management")
| project TimeGenerated, OperationName, InitiatedBy, TargetResources

// Non-interactive sign-ins from IPs the user never used interactively (14 days)
let interactive = SigninLogs | where TimeGenerated > ago(14d)
    | summarize by UserPrincipalName, IPAddress;
AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(14d)
| join kind=leftanti interactive on UserPrincipalName, IPAddress
| summarize Renewals = count(), Apps = make_set(AppDisplayName)
    by UserPrincipalName, IPAddress
```
*Two KQL hunts over the Log Analytics tables (not run here; they need a workspace). The second is the KQL form of the Python trace above; expect noise from mobile networks and VPNs, so enrich before alerting.*

**What logs cannot show.** In September 2025 Dirk-jan Mollema, a security researcher and author of the ROADtools toolkit, disclosed **CVE-2025-55241**. Microsoft services used undocumented **actor tokens** for service-to-service calls, and the legacy **Azure AD Graph API** (the predecessor of Microsoft Graph) failed to check that an actor token came from the target tenant. With a token from a lab tenant of Mollema's own, the researcher could impersonate any user, including Global Administrators, in other tenants. Requesting actor tokens generated no logs, Conditional Access did not apply, and Azure AD Graph had no API-level logging, so reads left no trace; changes made would still show in audit logs.

Mollema reported it on 14 July 2025; Microsoft deployed a fix globally on 17 July and issued the CVE on 4 September. Microsoft's telemetry found no abuse. Like Storm-0558 (the cloud IAM course), it shows that some risk sits inside the provider: keep audit logs for *changes*, and treat a provider advisory like this as a prompt to hunt for unexplained admin changes.

> **warn:** Misconception: the sign-in log is the record of everything a stolen account did. It records authentication. What the token was used for lives in Graph activity logs, the Unified Audit Log and each service's own logs, and some of those are off or short-lived by default.

> **key:** Sign-in logs say who got tokens, audit logs say what changed, Graph activity logs say what apps asked for, and MailItemsAccessed says which mail was touched. Export all four before you need them: default retention is 7 or 30 days.

**Quiz:** An investigator on Entra ID P1 learns of a compromise that began 45 days ago. No diagnostic settings were configured. What sign-in data is available for the first two weeks of the intrusion?
A. None: P1 keeps sign-in and audit logs for 30 days, and data not exported before it aged out cannot be recovered
B. All of it: sign-in logs are kept for 90 days
C. Only interactive sign-ins
D. All of it, after upgrading to P2

*Answer:* A. None: P1 keeps sign-in and audit logs for 30 days, and data not exported before it aged out cannot be recovered. Microsoft's retention table gives 30 days for P1 and P2. Upgrades are not retroactive, and expired data is gone unless it was archived. This is why exporting logs is a day-one task.

**Quiz:** MailItemsAccessed shows a Sync record from the attacker's IP for the Inbox folder. How should the investigator scope the exposure?
A. Only messages listed in Bind records are exposed
B. Nothing, because Sync is a background Outlook process
C. Assume all items in the synced scope were downloaded; Microsoft's guidance treats a sync in the attacker's context as the whole mailbox being compromised
D. Only messages read in the last 2 minutes

*Answer:* C. Assume all items in the synced scope were downloaded; Microsoft's guidance treats a sync in the attacker's context as the whole mailbox being compromised. Sync records are per folder, not per message, because a client downloads sets of items. Microsoft's forensic steps say that if a sync occurred in the attacker's context, assume they synced everything and the whole mailbox is compromised.

## Lesson 14: A hardening baseline, an incident runbook, and where to practise

Thirteen lessons, one tenant. This last lesson turns them into two things you can use at work: a **baseline** that closes the paths you studied, and a **runbook** for the day one of them is used anyway.

**Public baselines.** CISA's [SCuBA](https://www.cisa.gov/resources-tools/services/secure-cloud-business-applications-scuba-project) project (Secure Cloud Business Applications), started in 2022 after SaaS intrusions exposed visibility gaps, publishes secure configuration baselines for Microsoft 365. Its tool **ScubaGear** queries the tenant's settings through Microsoft 365 APIs, compares them with the baseline using Open Policy Agent (a general policy engine) and reports in HTML, JSON and CSV. Binding Operational Directive [BOD 25-01](https://www.cisa.gov/news-events/directives/bod-25-01-implementing-secure-practices-cloud-services) made the baselines' mandatory ("shall") policies required for US federal civilian agencies, with deployment of the assessment tools by 25 April 2025 and the mandatory policies in place by 20 June 2025. **Maester**, an open-source PowerShell test framework, checks Entra, Exchange, Teams and Azure settings against CIS (Center for Internet Security), CISA and Microsoft recommendations and can run daily. Both read configuration; neither changes it.

**Animation: A sample tenant's baseline before and after hardening (illustrative)**
1. Illustrative starting point (made-up numbers): MFA exists, but admins use phone methods, legacy auth works and users can consent to anything.
2. Week 1: block legacy authentication and device code flow (report-only first), and restrict user consent to verified publishers and low-impact permissions.
3. Week 2: stream sign-in, audit and Graph activity logs to the SIEM. From now on, incidents can be investigated beyond 30 days.
4. Weeks 3 to 6: move every admin to a cloud-only account with a passkey, eligible through PIM. The hardest step, and the one that protects the control plane.

**The baseline, lesson by lesson.**

1. **Admins** (lessons 2, 11, 12): fewer than 5 Global Administrators; all privileged roles eligible through PIM with MFA to activate; admin accounts cloud-only with phishing-resistant MFA; two monitored emergency accounts; help desks unable to reset admins without out-of-band verification.
2. **Apps** (3 to 5): user consent only for verified publishers and low-impact permissions, with the admin consent workflow; quarterly review of application permissions, app owners and credentials; no unneeded `full_access_as_app` or `EWS.AccessAsUser.All`; RBAC for applications in Exchange Online.
3. **Sign-in** (7, 9, 10): MFA for all users; block legacy authentication and device code flow; compliant devices for sensitive apps; Token Protection where supported; risk policies; workload identity policies for your own service principals; restricted device registration.
4. **Hybrid** (11): Entra Connect, PTA agents and AD FS as Tier 0; Seamless SSO key rolled every 30 days and on AES; soft and hard match takeover disabled; consider PHS over federation.

And **visibility** (lesson 13): every log family exported, MailItemsAccessed available, and alerts on the audit activities named in this course.

**Tools a defender will meet.** Each reads the tenant through its APIs, and each shows up in your logs as sign-ins by its client and a burst of directory reads.

- **ROADtools** (Dirk-jan Mollema): *ROADrecon* dumps everything a signed-in identity can read from the Azure AD Graph into a local database and browses it; *roadtx* exchanges and uses the different kinds of tokens Entra ID issues. Red teams use it for reconnaissance, blue teams to see their tenant as an attacker would.
- **AzureHound** (SpecterOps): collects Entra ID and Azure relationships through Microsoft Graph and Azure APIs for **BloodHound**, which you met in the AD course, so attack paths through roles, groups, apps and owners appear as a graph.
- **AADInternals** (lesson 12): a PowerShell administration module; in an incident, its appearance next to federation changes is a strong signal.

Run them only against tenants you own or are authorised in writing to test.

```
# Containing one compromised account (Microsoft Graph PowerShell; from
# Microsoft's "Revoke user access in an emergency" guide). Not run here.
Connect-MgGraph -Scopes "User.ReadWrite.All","Directory.AccessAsUser.All"
$User = Get-MgUser -Search UserPrincipalName:'omar@corp.example' -ConsistencyLevel eventual

Update-MgUser -UserId $User.Id -AccountEnabled:$false     # 1. block new sign-ins
Revoke-MgUserSignInSession -UserId $User.Id               # 2. kill refresh tokens

# 3. disable the user's registered devices (removes their PRTs)
Get-MgUserRegisteredDevice -UserId $User.Id -All | ForEach-Object {
    Update-MgDevice -DeviceId $_.Id -AccountEnabled:$false
}
# Hybrid user: also disable in AD and reset the AD password twice first,
# or sync and Seamless SSO can bring the account back.
```
*The first ten minutes for one account. Then: remove MFA methods and devices the attacker added, inbox and forwarding rules, app consents and credentials, and anything the account changed (audit logs).*

**The runbook for a tenant-level incident**, combining Microsoft's token theft and consent playbooks with the cases in this course:

1. **Contain identities**: disable accounts, revoke sessions, disable devices (code above). For a malicious app, **disable** the service principal; do not just delete it.
2. **Find persistence**: new users and role assignments; credentials added to apps and service principals; consent grants and app role assignments; registered devices and MFA methods; federation settings on every domain; mailbox forwarding, inbox rules and Exchange permissions.
3. **Scope data access**: Graph activity logs and MailItemsAccessed for each identity and app used.
4. **Evict at the root**: rotate app secrets and certificates, the sync and connector accounts, the Seamless SSO key, AD FS signing certificates twice; if on-premises AD fell, follow the AD course's recovery first, or the tenant will be re-compromised through sync.
5. **Harden and watch**: apply the baseline gap that let them in, and hunt for re-entry with the queries from lesson 13.

**Practise legally.** Only test tenants you own or have written permission to test.

- Build your own tenant on an [Azure free account](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) (Entra ID Free comes with it) and run [ScubaGear](https://github.com/cisagov/ScubaGear) or [Maester](https://maester.dev/) against it, then fix what they report.
- Explore it the way an attacker would with [ROADtools](https://github.com/dirkjanm/ROADtools) and [AzureHound](https://bloodhound.specterops.io/collect-data/ce-collection/azurehound), and watch your own sign-in and audit logs while you do.
- Microsoft Learn's free path [Implement an identity management solution](https://learn.microsoft.com/en-us/training/paths/implement-identity-management-solution/) prepares for [SC-300 (Identity and Access Administrator)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/); [SC-200 (Security Operations Analyst)](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) covers the KQL side.

- Investigate Microsoft 365 and Entra incident scenarios on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/); check each platform's free tier.

> **key:** Baseline: few cloud-only admins on passkeys through PIM, restricted consent and reviewed apps, legacy auth and device code blocked, device-bound tokens where possible, hybrid bridges as Tier 0, and every log exported. Runbook: contain identities, hunt persistence in apps, devices and federation, scope data, evict at the root.

**Quiz:** During an incident you find a malicious multitenant app with Mail.Read (application) in your tenant. What is the right first action on the app?
A. Delete the app's service principal
B. Reset the passwords of all users
C. Ask the app's publisher to delete the application object
D. Disable the service principal so it cannot obtain tokens or be consented to again, then remove its grants and investigate what it read

*Answer:* D. Disable the service principal so it cannot obtain tokens or be consented to again, then remove its grants and investigate what it read. Microsoft's consent playbook says to disable rather than delete: a deleted service principal can return when someone consents again, while a disabled one cannot get tokens. Then remove its grants and scope its access in the logs.

**Quiz:** After a full on-premises AD compromise, an organisation rebuilds Entra ID security (new admins, revoked sessions) but leaves Entra Connect, PTA agents and the AZUREADSSOACC key as they were. What is the risk?
A. None: the cloud was rebuilt
B. Only that sync will slow down
C. Only guest users are affected
D. Re-compromise: whoever still controls the Tier 0 bridges can change synced users, sit in password checks or forge Seamless SSO tickets

*Answer:* D. Re-compromise: whoever still controls the Tier 0 bridges can change synced users, sit in password checks or forge Seamless SSO tickets. Lesson 11's bridges create or impersonate cloud identities. Until the sync accounts, agents and Seamless SSO key are reset from a clean AD, the attacker keeps a path back into the tenant.

## Sources

- [Microsoft Threat Intelligence: Midnight Blizzard, guidance for responders on nation-state attack (Jan 2024)](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/)
- [MSRC: Microsoft actions following attack by nation state actor Midnight Blizzard (Jan 2024)](https://www.microsoft.com/en-us/msrc/blog/2024/01/microsoft-actions-following-attack-by-nation-state-actor-midnight-blizzard)
- [MSRC: Update on Microsoft actions following attack by Midnight Blizzard (Mar 2024)](https://www.microsoft.com/en-us/msrc/blog/2024/03/update-on-microsoft-actions-following-attack-by-nation-state-actor-midnight-blizzard)
- [Microsoft Threat Intelligence: Storm-2372 conducts device code phishing campaign (Feb 2025)](https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/)
- [Microsoft Threat Intelligence: Octo Tempest crosses boundaries (Oct 2023)](https://www.microsoft.com/en-us/security/blog/2023/10/25/octo-tempest-crosses-boundaries-to-facilitate-extortion-encryption-and-destruction/)
- [Dirk-jan Mollema: One token to rule them all, Entra ID actor tokens (CVE-2025-55241)](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/)
- [Malcrove: SeamlessPass, leveraging Kerberos tickets to access the cloud](https://malcrove.com/seamlesspass-leveraging-kerberos-tickets-to-access-the-cloud/)
- [Microsoft Learn: Apps and service principals in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
- [Microsoft Learn: Overview of permissions and consent](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview)
- [Microsoft Learn: App consent grant investigation playbook](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-app-consent)
- [Microsoft Learn: Privileged roles and permissions in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/privileged-roles-permissions)
- [Microsoft Learn: Manage emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Microsoft Learn: OAuth 2.0 device authorization grant in the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-device-code)
- [Microsoft Learn: Authentication flows as a Conditional Access condition](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-authentication-flows)
- [Microsoft Learn: Understanding the Primary Refresh Token](https://learn.microsoft.com/en-us/entra/identity/devices/concept-primary-refresh-token)
- [Microsoft Learn: Token Protection in Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
- [Microsoft Learn: Continuous access evaluation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- [Microsoft Learn: Refresh tokens in the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens)
- [Microsoft Learn: Entra Connect prerequisites and server hardening (Tier 0)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites)
- [Microsoft Learn: Seamless single sign-on technical deep dive](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-how-it-works)
- [Microsoft Learn: Password hash synchronization](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization)
- [Microsoft Learn: Protecting Microsoft 365 from on-premises attacks](https://learn.microsoft.com/en-us/entra/architecture/protect-m365-from-on-premises-attacks)
- [Microsoft Learn: Token theft playbook](https://learn.microsoft.com/en-us/security/operations/token-theft-playbook)
- [Microsoft Learn: Use MailItemsAccessed to investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts)
