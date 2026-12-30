# Facebook View As access token theft

Three small bugs around Facebook's View As preview combined to put a full access token for the person being previewed into the page. Attackers chained it from friend to friend in September 2018 and stole tokens for about 30 million people.

## Affected

Facebook accounts, through the View As feature, while the bug existed from July 2017 to September 2018. Facebook reset tokens for about 90 million accounts; about 30 million had tokens stolen.

## Story

View As was a Facebook privacy feature: it let you see your own profile the way someone else would, to check what you were sharing. It was meant to be a read-only preview.

On 14 September 2018 Facebook saw an unusual spike of activity. The Irish Data Protection Commission (DPC) later recorded that security staff were alerted by an anomalous increase in video upload activity. On 25 September Facebook determined it was an attack and identified the vulnerability, and within two days it had closed the hole and reset access tokens. On 28 September Facebook's Guy Rosen disclosed it: almost 50 million accounts affected, View As turned off, and about 90 million people logged out as a precaution, including from apps that used Facebook Login.

A follow-up on 12 October gave a smaller but more detailed picture: about 30 million people had their tokens stolen. Facebook said it was cooperating with the FBI, which had asked it not to discuss who might be behind the attack.

The case is a standard example of how features that are each fine alone can combine into an authorisation failure. In December 2024 the DPC fined Meta 251 million euros over the breach, mostly for failing to build data protection into the design of its systems.

## How it worked

An **access token** is the credential that keeps you signed in: Facebook calls it the equivalent of a digital key, so the app does not ask for your password each time. Whoever holds a token can act as that account. Facebook's technical note says the vulnerability was the interaction of three distinct bugs:

1. **View As was not fully read-only.** For one type of composer, the box that lets friends post a happy-birthday message, View As wrongly offered the option to post a video.
2. **The video uploader over-issued tokens.** A new version of the uploader, introduced in July 2017, generated an access token with the permissions of the Facebook mobile app: effectively a full sign-in.
3. **The token was for the wrong person.** Inside View As, the uploader generated the token not for the viewer but for the user being looked up.

Put together: when you viewed your profile as a friend, the page included the birthday composer, the composer brought in the video uploader, and the uploader generated a full token for your friend. That token was present in the page's HTML, where the attackers extracted it and used it to log in as the friend.

The chain repeated. Signed in as the friend, the attackers could run View As as *that* person's friends, collecting more tokens. Facebook says they began from a set of accounts they already controlled and used an automated technique to move from account to account, reaching about 400,000 people, then used part of those people's friend lists to steal tokens for about 30 million.

## Timeline

- 2017-07: Facebook introduces a new version of its video uploader; the vulnerability exists from this change until September 2018.
- 2018-09-14: Facebook sees an unusual spike of activity. The DPC says scripts exploited the bug between 14 and 28 September.
- 2018-09-25: Facebook determines the activity is an attack and identifies the vulnerability.
- 2018-09-28: Facebook discloses the issue: almost 50 million accounts affected, about 90 million logged out, View As turned off.
- 2018-10-12: Facebook's update: about 30 million people had tokens stolen, and details of what was accessed for each group.
- 2019-05-14: Facebook re-enables the public version of View As, which the incident did not affect.
- 2024-12-17: The Irish DPC fines Meta 251 million euros under GDPR over the breach.

## Impact

Facebook's October update breaks down the roughly 30 million people whose tokens were stolen:

- For about 400,000 people in the first hops of the chain, the attackers loaded their profile views: timeline posts, friend lists, Groups, and the names of recent Messenger conversations. Message content was exposed only for Page admins whose Page had received a message.
- For 15 million, the attackers accessed name and contact details (phone, email or both).
- For 14 million, the same plus profile details such as gender, relationship status, religion, hometown, birthdate, education, work, recent check-ins and the 15 most recent searches.
- For 1 million, no information was accessed.

Facebook said Messenger, Instagram, WhatsApp, payments, third-party apps and advertising or developer accounts were not part of the attack. Because the stolen tokens were full sign-ins, the initial reset also logged about 90 million people out of apps that use Facebook Login.

The DPC put the figure at about 29 million accounts, about 3 million in the EU and EEA, and fined Meta 251 million euros in 2024.

## Fix

Within two days of identifying the attack, Facebook fixed the vulnerability and reset the access tokens of the almost 50 million accounts it believed affected, plus about 40 million more that had been subject to a View As look-up in the previous year. It turned off View As for a security review, and in May 2019 brought back only the version that shows your profile to non-friends, which the incident had not affected and which Facebook says was far more popular than View As Specific Person.

The DPC's December 2024 decisions show what regulators expected: 130 million euros for failing to build data protection into the design of processing systems (GDPR Article 25(1)), 110 million euros for not limiting processing by default to what is necessary (Article 25(2)), and smaller fines for an incomplete breach notification and inadequate breach documentation.

## Detection

This attack was caught by volume. Facebook noticed an unusual spike of activity starting on 14 September 2018, and the DPC records that the alert was an anomalous increase in video upload activity. An automated attacker running the same flow across many accounts creates patterns that a human user does not.

Useful signals for similar flaws:

- Spikes in a feature's use, especially a feature reached through an unusual path (video uploads from a preview page).
- Tokens issued in one context and used from another, such as a token minted for one user while a different user's session was active.
- Many logins to different accounts from the same client or infrastructure in a short time.

Resetting tokens is also the containment tool, which is why it matters that every token type can be revoked in bulk.

## Lessons

- Bugs compose. Review how features interact, especially when one runs inside another's context, such as a preview or impersonation mode.
- A preview or 'view as' mode must not be able to take actions or mint credentials for the person being impersonated.
- Issue tokens with the narrowest scope the feature needs; an uploader did not need full app permissions.
- Never put credentials in rendered HTML where any script or viewer of the page can read them.
- Make every token revocable at scale, and monitor feature-usage anomalies; both contained this attack.

## Sources

- [Facebook (Guy Rosen): Security Update, with technical details (28 September 2018)](https://about.fb.com/news/2018/09/security-update/)
- [Facebook (Guy Rosen): An Update on the Security Issue (12 October 2018)](https://about.fb.com/news/2018/10/update-on-security-issue/)
- [Irish Data Protection Commission: fines Meta EUR 251 million (December 2024)](https://www.dataprotection.ie/en/news-media/press-releases/irish-data-protection-commission-fines-meta-eu251-million)
- [Wired (Louise Matsakis): Facebook's Massive Security Breach, Everything We Know](https://www.wired.com/story/facebook-security-breach-50-million-accounts/)
