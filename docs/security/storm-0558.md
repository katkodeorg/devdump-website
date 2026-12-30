# Storm-0558: forged tokens from a stolen Microsoft signing key

An espionage group signed its own login tokens with a Microsoft consumer key from 2016, and a token-validation flaw let them open enterprise Exchange Online mailboxes too: 22 organisations and over 500 people, senior US officials among them, in mid-2023.

## Affected

Exchange Online (Outlook Web Access) and Outlook.com mailboxes: 22 organisations and over 500 people (CSRB). Wiz showed the key could also sign tokens for other Azure AD apps.

## Story

Microsoft runs two identity systems: the consumer Microsoft account (MSA) behind Outlook.com, and the enterprise system, then called Azure Active Directory (now Entra ID), behind Microsoft 365. Each signs the tokens that prove who a user is with its own private keys, and each key is supposed to be trusted only by its own system.

On 15 June 2023 the US State Department's security operations centre saw anomalies in access to its mail. A custom alert built on the MailItemsAccessed audit log flagged mailbox access by an application that did not normally read mail there, and on 16 June State contacted Microsoft. Ten days later Microsoft realised the intruder was not using stolen passwords: they were presenting tokens signed with an MSA consumer key created in 2016, which should never have worked for enterprise mail and was not supposed to be signing anything new.

Microsoft disclosed the intrusion on 11 July 2023, calling the actor Storm-0558, a China-based threat actor. The US Cyber Safety Review Board (CSRB), whose review the Secretary of Homeland Security announced in August 2023, published its report on 20 March 2024. The Board describes Storm-0558 as assessed to be affiliated with the People's Republic of China and pursuing espionage, finds that the intrusion "was preventable and should never have occurred", and concludes that Microsoft's security culture "was inadequate and requires an overhaul". It also notes that Microsoft still did not know how or when the key was stolen.

## How it worked

A signed access token is a bearer credential: the service that receives it checks the signature against a list of trusted public keys and, if it verifies, trusts the claims inside (who the user is, which tenant they belong to). Two failures lined up.

**A key that should have been dead.** The CSRB found that the consumer MSA system had no automated key rotation. Microsoft rotated those keys manually and infrequently, then stopped rotating them entirely in 2021 after a major cloud outage linked to the manual process, and had no alert on the age of active keys. The 2016 key was meant to be retired in March 2021. Somehow, by means still unknown, Storm-0558 had its private half.

**A validator that trusted the wrong key.** Customers had asked for a common OpenID Connect (OIDC) endpoint listing signing keys for both consumer and enterprise identities. Microsoft had not updated the software development kits (SDKs) it and its partners used to tell those keys apart within that list, so some applications, mail among them, accepted a token signed by any listed key. That is how a consumer key could sign tokens that Exchange Online accepted for enterprise users. The CSRB says the combination gave the actor full access to essentially any Exchange Online account in the world.

Wiz, examining Microsoft's published key lists, found the same key in lists trusted by Azure AD multi-tenant and personal-account v2.0 applications, and noted that Microsoft's fix for third-party apps relied on each app validating the token's issuer claim.

## Timeline

- 2016: Microsoft creates the MSA consumer signing key later used in the intrusion (CSRB).
- 2021: Microsoft stops rotating consumer MSA keys after an outage linked to manual rotation; the 2016 key, due to retire in March 2021, stays in place (CSRB).
- 2023-05-15: Storm-0558 begins accessing email accounts with forged tokens, according to Microsoft.
- 2023-06-15: The State Department's security operations centre detects anomalies in access to its mail systems.
- 2023-06-16: State contacts Microsoft after its MailItemsAccessed alerts fire.
- 2023-06-26: Microsoft discovers the actor is using tokens signed with the 2016 consumer key to reach enterprise mail.
- 2023-07-11: Microsoft discloses the intrusion and names the actor Storm-0558.
- 2023-07-12: CISA and the FBI publish joint advisory AA23-193A on detecting the activity through Microsoft 365 audit logs.
- 2023-07-14: Microsoft publishes its technical analysis of the forged tokens and the validation error.
- 2023-09-06: Microsoft publishes a crash-dump hypothesis for how the key leaked; it later says no crash dump containing the key was found.
- 2024-03-20: The Cyber Safety Review Board publishes its review, finding the intrusion preventable.

## Impact

The CSRB counts 22 organisations and more than 500 individuals whose Exchange Online mailboxes were compromised, in the US, the UK and elsewhere. Victims included the State Department, the Commerce Department and the House of Representatives, with the official and personal mailboxes of senior officials responsible for US relations with China. The actor had access to some mailboxes for at least six weeks.

Beyond the victims, the Board's findings were about the provider. It lists a cascade of avoidable errors, Microsoft's failure to detect the theft of its own signing key (a customer found it), security controls that other cloud providers had and Microsoft did not, and public statements about the root cause that Microsoft took months to correct. Wiz's analysis widened the concern: a single identity provider key can reach far beyond the services where misuse was seen.

## Fix

Microsoft's July 2023 posts list the immediate steps: block tokens signed with the acquired key in OWA, replace the key, invalidate all MSA keys that had been active before the incident, correct the validation issue, and move consumer key issuance onto the hardened key store used for enterprise systems with more isolation and monitoring. It also added issuer validation to its Azure SDK on 12 July, per Wiz, so that third-party apps could reject consumer-signed tokens for enterprise tenants.

The CSRB's recommended baseline for every cloud provider follows from the failures:

- Automated, regular key rotation (the Board notes Microsoft had no alert on the age of active consumer keys).
- Keys stored in segmented, isolated key systems such as hardware security modules (HSMs).
- Limiting the scope of each key, in some cases to a single customer.
- Stateful token validation, and tokens bound to particular sessions or operations rather than broad bearer tokens.
- Default audit logging that customers do not have to pay extra for.

## Detection

The intrusion was found by a customer, not by Microsoft. CISA's AA23-193A explains how: the agency saw MailItemsAccessed events with a ClientAppID and AppID that did not normally access mailbox items in its environment, and it could spot that because it had an established baseline of normal Outlook activity.

That log was only available with a premium audit licence, which the CSRB singles out: State could build its "Big Yellow Taxi" rule only because it paid for enhanced logging. Hence the Board's recommendation that cloud providers ship a minimum standard of audit logging by default, at no extra charge.

For application owners, Wiz warns that forged tokens are hard to spot because the fields needed to check token validation are often not logged. Log the token issuer, signing key ID and tenant for every authentication, and alert when a key or issuer appears where it should not.

## Lessons

- Rotate signing keys automatically and alert on key age. A key that cannot be rotated safely is an outage and a breach waiting to happen.
- Validate the issuer and audience of every token, not only its signature. A shared key list is not a shared trust domain.
- Scope keys narrowly so that one stolen key cannot reach every tenant or service.
- Audit logs are a security control. If customers must pay for them, most will not have them on the day they need them.
- Baseline normal application behaviour; an unexpected app ID reading mail was the clue that caught a nation-state actor.

## Sources

- [Cyber Safety Review Board: Review of the Summer 2023 Microsoft Exchange Online Intrusion (March 2024)](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [Microsoft MSRC: Microsoft mitigates China-based threat actor Storm-0558 targeting of customer email](https://www.microsoft.com/en-us/msrc/blog/2023/07/microsoft-mitigates-china-based-threat-actor-storm-0558-targeting-of-customer-email)
- [Microsoft Threat Intelligence: Analysis of Storm-0558 techniques for unauthorized email access](https://www.microsoft.com/en-us/security/blog/2023/07/14/analysis-of-storm-0558-techniques-for-unauthorized-email-access/)
- [Microsoft MSRC: Results of major technical investigations for Storm-0558 key acquisition (with 2024 correction)](https://www.microsoft.com/en-us/msrc/blog/2023/09/results-of-major-technical-investigations-for-storm-0558-key-acquisition)
- [CISA and FBI AA23-193A: Enhanced Monitoring to Detect APT Activity Targeting Outlook Online](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-193a)
- [Wiz: Compromised Microsoft Key, More Impactful Than We Thought](https://www.wiz.io/blog/storm-0558-compromised-microsoft-key-enables-authentication-of-countless-micr)
