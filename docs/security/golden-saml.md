# Golden SAML

Whoever holds an identity provider's SAML token-signing key can sign a login for any user, with any role, to every app that trusts it, skipping passwords and MFA. CyberArk named it in 2017; the SolarWinds intruders used it in 2020.

## Affected

Any SAML 2.0 federation: identity providers such as AD FS, and every service provider that trusts their signing certificate (CyberArk's examples: AWS, Azure, vSphere). It is a technique, not a product bug.

## Story

Single sign-on (SSO) lets one identity provider (IdP), such as Microsoft's Active Directory Federation Services (AD FS) or Okta, vouch for users to many applications. With SAML 2.0, the IdP authenticates the user and hands the browser a signed XML document, the SAML response, which the application (the service provider, SP) checks against the IdP's public certificate.

On 21 November 2017 Shaked Reiner of CyberArk Labs published "Golden SAML", named after the Kerberos golden ticket. The observation was simple and uncomfortable: the signature is the only thing an SP checks, so anyone holding the IdP's token-signing private key can create a valid SAML response for any user, with any permissions and any lifetime, from anywhere. CyberArk stressed that this is not a vulnerability in SAML, AD FS or AWS; it is what the trust model allows once the key is stolen.

In December 2020 the technique moved from theory to headline. CISA's alert AA20-352A on the SolarWinds campaign described the adversary using escalated Active Directory privileges to compromise the SAML signing certificate, then creating "unauthorized but valid tokens" to read hosted email and other cloud data. Microsoft listed it among the hallmarks of the same actor, and in April 2021 CISA's alert recorded that the US government attributes the activity to Russia's Foreign Intelligence Service (SVR). CyberArk called it one of the most innovative techniques in the attack.

## How it worked

In a normal SAML login (CyberArk's walkthrough):

1. The user opens the application, which redirects them to the IdP with an authentication request.
2. The IdP authenticates the user, including any MFA, and builds a SAML response: who the user is, their attributes and roles, and a validity window.
3. The IdP signs the assertion with its **token-signing private key** and the browser posts it to the SP.
4. The SP verifies the signature against the IdP certificate it was configured to trust, and logs the user in.

Nothing in step 4 asks the IdP whether it really issued that response. So the signing key is equivalent to the IdP itself. CyberArk put it as "an IdP forging attack": with the key, an attacker controls every field (username, role, lifetime) and needs no network path to the IdP at all.

The hard part is getting the key, which needs privileged access to the IdP server or the account it runs as. On AD FS, CyberArk notes, the key can be taken by whoever controls the AD FS service account; domain admin rights are not required. That is why defenders treat the IdP and its keys as tier-0 assets, alongside domain controllers.

MFA does not help if it happens at the IdP, because the forged token claims MFA already happened. CyberArk notes that MFA enforced at the SP, after the token arrives, still applies.

## Timeline

- 2014: Roger Grimes describes the Kerberos golden ticket as a KDC forging attack, the analogy Golden SAML builds on (cited by CyberArk).
- 2017-11-21: CyberArk Labs publishes Golden SAML, showing forged SAML responses accepted by federated cloud apps.
- 2020-12-17: CISA's alert AA20-352A on the SolarWinds campaign describes the adversary forging SAML tokens with a compromised signing certificate to reach hosted email.
- 2020-12-21: Microsoft publishes advice on recovering from systemic identity compromise, including rotating the AD FS token-signing certificate twice.
- 2021-01-06: CISA updates AA20-352A, adding detection guidance on impossible tokens.
- 2021-04-15: CISA updates AA20-352A: the US government attributes the activity to Russia's Foreign Intelligence Service (SVR).

## Impact

A stolen signing key is a master key to the federation. Microsoft's guidance says forged tokens can be used against any on-premises resource or any cloud environment configured to trust the certificate, regardless of vendor, and that "an organization may miss the use of illegitimate SAML tokens because they are signed with a legitimate certificate."

In the SolarWinds campaign CISA saw the adversary use such tokens to reach email and other data through authorised APIs, and listed the kinds of systems that commonly accept SAML: hosted email, business intelligence, travel, timecard and file storage services such as SharePoint and OneDrive.

CyberArk lists why the technique suits a patient intruder: they can act as whichever user normally performs an action, bypass IdP-side MFA, leave little trace, and keep access for a long time because signing certificates are rarely changed. Resetting passwords does nothing against it.

## Fix

There is no patch; the fixes are about protecting and rotating the key.

- **Protect the IdP as tier 0.** Limit and monitor access to federation servers and their service account, use privileged access workstations, and where the IdP supports it, keep the signing key in a hardware security module (HSM) (CyberArk, MITRE ATT&CK).
- **Rotate the key, twice, after a suspected theft.** Microsoft explains that AD FS keeps the previous certificate valid during a rollover, so rotating once leaves the stolen key working; rotating in rapid succession twice invalidates tokens made with it. Then update every relying party.
- **Recover the whole identity plane.** CISA advises that if SAML abuse is found, organisations should consider the entire identity trust store compromised, and in the worst case rebuild identity and trust services.
- **Put MFA at the SP for sensitive apps** where the design allows, since a forged token cannot satisfy a check made after it arrives.

## Detection

A forged token never touches the IdP, and that gap is the main signal. Sygnia's write-up notes that a real AD FS login leaves AD FS events (token issued, credential validated) and a Kerberos service ticket request on the domain controller, while a Golden SAML login leaves only the sign-in at the service provider. Correlating SP sign-ins with IdP issuance logs, and alerting on sign-ins with no matching issuance, is the core detection; MITRE ATT&CK describes the same approach.

CISA added an "impossible tokens" list: unusually long validity (most organisations use one hour), validity periods set to exact values in precise seconds, and a token whose issue and use times are identical. Watch also for changes to federation trust settings, such as a new token issuer, which Sygnia describes as a related way to mint trusted tokens.

## Lessons

- A signing key is the identity provider. Protect it like the most privileged credential you have, ideally in an HSM.
- Signatures prove who holds the key, not that the issuer meant to issue this token. Correlate use with issuance where you can.
- Plan key rotation before you need it, including the rollover overlap that keeps an old key valid.
- MFA only protects the step where it runs. Know whether yours is enforced before or after the token is minted.
- Federation concentrates trust: one compromised IdP reaches every connected app, cloud or on-premises.

## Sources

- [CyberArk: Golden SAML, newly discovered attack technique forges authentication to cloud apps (2017, archived)](https://web.archive.org/web/2024/https://www.cyberark.com/resources/threat-research-blog/golden-saml-newly-discovered-attack-technique-forges-authentication-to-cloud-apps)
- [CyberArk: Golden SAML Revisited, the Solorigate connection (archived)](https://web.archive.org/web/2024/https://www.cyberark.com/resources/threat-research-blog/golden-saml-revisited-the-solorigate-connection)
- [CISA AA20-352A: Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
- [Microsoft: Advice for incident responders on recovery from systemic identity compromises](https://www.microsoft.com/en-us/security/blog/2020/12/21/advice-for-incident-responders-on-recovery-from-systemic-identity-compromises/)
- [Sygnia: Detection and Hunting of Golden SAML Attack](https://www.sygnia.co/blog/detection-and-hunting-of-golden-saml-attack/)
- [MITRE ATT&CK T1606.002: Forge Web Credentials, SAML Tokens](https://attack.mitre.org/techniques/T1606/002/)
