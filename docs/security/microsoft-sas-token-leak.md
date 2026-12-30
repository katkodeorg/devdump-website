# Microsoft AI research 38 TB SAS token exposure

A download link in a Microsoft AI research GitHub repository carried an Azure SAS token that gave full control of an entire storage account until 2051. Wiz found 38 TB of private data behind it, including workstation backups and Teams messages.

## Affected

One internal Azure Storage account used by Microsoft AI researchers, linked from the public robust-models-transfer repository from July 2020 until Microsoft revoked the token in June 2023. Not a flaw in Azure itself.

## Story

Microsoft's AI research division published a GitHub repository called `robust-models-transfer` with open-source code and image recognition models. Readers were told to download the models from an Azure Storage URL. That URL contained a Shared Access Signature (SAS) token: a signed string that grants access to storage data without any other login.

Wiz Research found it in June 2023 while scanning the internet for misconfigured storage. The token was meant to share some model files. Instead, Wiz writes, it was scoped to the entire storage account, carried "full control" permissions rather than read-only, and had been extended to expire in 2051. The account held 38 TB of additional private data, including disk backups of two employees' workstations with secrets, private keys, passwords and over 30,000 internal Microsoft Teams messages from 359 Microsoft employees.

Wiz reported it to the Microsoft Security Response Center (MSRC) on 22 June 2023 and Microsoft revoked the token two days later. Both companies published on 18 September 2023. Microsoft's account stresses that no customer data was exposed, that no other internal services were put at risk, and that "there was no security issue or vulnerability within Azure Storage or the SAS token feature": the token was simply created with far too much access. Microsoft also disclosed that its own secret scanning had detected this URL, but the finding had been wrongly marked as a false positive.

## How it worked

A SAS token is a bearer credential embedded in a URL. Whoever has the link has the access it describes, with no identity check. When creating an **account SAS**, the most common kind, the user picks three things, and Wiz notes each can be set to its most permissive value:

- **Scope**: a single file, a container, or the whole storage account. Here: the whole account.
- **Permissions**: from read-only to full control (read, list, write, delete). Here: full control.
- **Expiry**: any date, with no upper limit for account SAS. Here: first October 2021, then extended to October 2051.

Wiz explains why such a token is hard to govern. An account SAS is signed with the storage account key on the client side; creating it is not an Azure event and the token is not an Azure object. Administrators cannot list the tokens that exist, see where they circulate, or revoke one alone. The only revocation is rotating the account key that signed it, which breaks every other token signed with the same key. The storage account itself still looks private.

Full control added a second risk. The repository told users to download a model checkpoint and load it. Wiz points out that the format is built on Python's pickle serialisation, which can execute code when loaded, so anyone with the token could have replaced the models with malicious files and compromised every researcher who trusted the repository.

## Timeline

- 2020-07-20: The SAS token is first committed to the GitHub repository, with an expiry of 5 October 2021 (Wiz).
- 2021-10-06: The token's expiry is updated to 6 October 2051 (Wiz).
- 2023-06-22: Wiz Research finds the token while scanning for exposed storage and reports it to MSRC.
- 2023-06-24: Microsoft revokes the SAS token and blocks all external access to the storage account.
- 2023-07-07: The token is replaced in the GitHub repository (Wiz).
- 2023-08-16: Microsoft completes its internal investigation of potential impact.
- 2023-09-18: Wiz and Microsoft publish their accounts of the exposure.

## Impact

Wiz counted 38 TB of private data reachable through the token, including disk backups of two employees' workstations. Those backups held secrets, private keys, passwords to Microsoft services and over 30,000 internal Teams messages from 359 Microsoft employees. Microsoft describes the exposed data as backups of two former employees' workstation profiles and their internal Teams messages with colleagues, and says no customer data was exposed, no other internal services were put at risk, and customers need take no action.

The write permission was the latent supply-chain risk: for nearly three years, anyone who found the link could have tampered with model files that other researchers downloaded and loaded. Neither company reports that this happened.

The case became a reference point for AI teams, which move large datasets around quickly and often share them by link.

## Fix

Microsoft revoked the token on 24 June 2023 and blocked external access to the account. It fixed the cause of the false positive in its historical rescans of Microsoft-owned repositories, and expanded the SAS detection it provides to GitHub secret scanning to flag tokens with overly permissive expirations or privileges.

Microsoft's and Wiz's guidance for anyone sharing storage by link:

- Prefer a **user delegation SAS**, secured with Microsoft Entra credentials instead of the account key; Wiz notes its expiry is capped at seven days.
- For external sharing, use a service SAS tied to a **stored access policy**, which can be revoked centrally; avoid account SAS.
- Scope to the smallest resource and permission needed, for example read-only on one blob. Microsoft recommends one hour or less of validity.
- Set a **SAS expiration policy** on each storage account and put public data in a dedicated account.
- Where SAS is not needed, disable it, or block listing account keys and rotate them to invalidate existing tokens.

## Detection

This leak was found from outside, by Wiz scanning the internet for exposed storage, and Microsoft's own scanner had flagged it but the alert was dismissed as a false positive. Triage of secret-scanning alerts matters as much as the scanning.

Other detection points from the two write-ups:

- **Secret scanning** of repositories, mobile apps and websites for SAS URLs, including checks on their permissions and expiry, not only their presence.
- **Storage logs**: Azure Storage logs record SAS-authenticated requests, including the signing key and permissions, but must be enabled per account, cost money at volume, and only show tokens that are actually used.
- **Azure Metrics** can show which storage accounts receive SAS-authenticated requests.
- An expiration policy warns when someone creates a SAS valid for longer than the recommended interval and, with Azure Monitor logging on, writes an entry to the storage logs.

## Lessons

- A signed URL is a password. Treat every SAS token, presigned URL or share link as a secret with a scope, a lifetime and an owner.
- Grant the narrowest scope that works: one container or file, read-only, short expiry. Defaults and convenience settings tend to the opposite.
- If you cannot list or revoke a credential individually, you cannot govern it; prefer identity-bound, centrally revocable mechanisms.
- Keep public data in its own account, so a mistaken link cannot reach anything private.
- Write access to model files is code execution on whoever loads them. Protect and verify model artifacts like any other dependency.
- A scanner alert marked as false positive is an unresolved finding until someone has checked it.

## Sources

- [Wiz Research: 38TB of data accidentally exposed by Microsoft AI researchers (with timeline)](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers)
- [Microsoft MSRC: Microsoft mitigated exposure of internal information in a storage account due to overly-permissive SAS token](https://www.microsoft.com/en-us/msrc/blog/2023/09/microsoft-mitigated-exposure-of-internal-information-in-a-storage-account-due-to-overly-permissive-sas-token)
- [Microsoft Learn: Grant limited access to data with shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
