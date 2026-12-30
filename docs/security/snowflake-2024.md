# Snowflake customer data thefts (UNC5537)

In 2024 a financially motivated group logged into about 165 companies' Snowflake data warehouses with usernames and passwords stolen by infostealer malware, some years old. No MFA, no network allow lists: they copied the data out and extorted the owners.

## Affected

Snowflake customer accounts that allowed password-only sign-in, including AT&T, Ticketmaster and Santander. Snowflake's own platform was not breached, according to Mandiant.

## Story

Snowflake is a cloud data warehouse: companies load large volumes of customer and business data into it for analysis. Each customer runs its own account, with its own users and sign-in settings.

In April 2024 Mandiant, Google's incident response unit, received threat intelligence about database records that turned out to come from a victim's Snowflake instance. Investigating, it found the intruder had simply logged in with credentials stolen earlier by infostealer malware, and that the account had no multi-factor authentication (MFA). On 22 May 2024, with intelligence pointing to a wider campaign, Mandiant contacted Snowflake and began notifying potential victims. Mandiant and Snowflake notified about 165 potentially exposed organisations. Mandiant tracks the actor as UNC5537 and, in its 10 June report, found no evidence that the access stemmed from a breach of Snowflake's enterprise environment: every incident it handled traced back to compromised customer credentials.

The victims made the case famous. AT&T disclosed in July 2024 that call and text records for roughly 110 million people, nearly all its customers, were taken from its Snowflake workspace, protected, Krebs reported, by only a username and password. Ticketmaster and Santander were among the others. In August 2026 the US Department of Justice announced that Connor Moucka, a Canadian, had pleaded guilty to the conspiracy, which court documents say compromised at least 165 customers of a US software-as-a-service company between February and October 2024. The DOJ release does not name the provider; Moucka had been arrested in Canada on 30 October 2024 over the Snowflake extortions, KrebsOnSecurity reported.

## How it worked

There was no software vulnerability. Mandiant describes the campaign as "not the result of any particularly novel or sophisticated tool, technique, or procedure". It names three factors that made it work:

1. **No MFA.** The affected accounts did not require multi-factor authentication, so a valid username and password was enough to sign in.
2. **Credentials that never expired.** The passwords came mostly from historical infostealer infections, the earliest dating to November 2020. Infostealers are malware that harvest saved passwords and session data from a browser and upload them; the logs are sold or shared in bulk. Many credentials were still valid years later because they had never been rotated. Mandiant and Snowflake found at least 79.7% of the accounts the actor used had prior credential exposure.
3. **No network allow lists.** The instances accepted sign-ins from anywhere, rather than only from the customer's own networks.

Mandiant highlights contractors. In several cases the infostealer infection was on a contractor's machine also used for personal activity such as gaming and pirated software. A contractor who manages Snowflake for several clients can expose all of them at once. One hacker told Wired that credentials taken from a contractor's employee led to Ticketmaster's account; the contractor denied any role, and Wired could not confirm the claim.

Once signed in, the actor used Snowflake's own web interface and command-line client, plus a reconnaissance utility Mandiant calls FROSTBITE, to list databases and tables, stage selected tables in temporary storage, compress them and download them. Then came extortion and sale on criminal forums.

## Timeline

- 2020-11: Earliest infostealer infection Mandiant links to a credential later used in the campaign.
- 2024-02: Start of the intrusions, according to the DOJ, which says they ran from February to October 2024.
- 2024-04: Mandiant receives intelligence on stolen records traced to a victim's Snowflake instance. AT&T later says its workspace was accessed in April.
- 2024-05-22: Mandiant contacts Snowflake about a broader campaign and starts notifying potential victims.
- 2024-05-30: Snowflake publishes detection and hardening guidance for customers.
- 2024-06-03: CISA urges Snowflake users to hunt for malicious activity and follow Snowflake's guidance.
- 2024-06-10: Mandiant publishes its UNC5537 report: stolen credentials, no MFA, no network allow lists; about 165 organisations notified.
- 2024-07-12: AT&T discloses that call and text records for about 110 million people were stolen from its Snowflake workspace (KrebsOnSecurity).
- 2025-07: Connor Moucka is extradited from Canada to the United States, according to the DOJ.
- 2026-08-05: The DOJ announces Moucka's guilty plea to computer fraud, wire fraud, aggravated identity theft and conspiracy.

## Impact

According to the DOJ, court documents describe at least 165 victim organisations, billions of customer records and terabytes of data: call and text history, banking and financial data, payroll records, driver's licence, passport and social security numbers. The conspirators received over 2.5 million US dollars in ransom, re-extorted at least one victim, and sold data on criminal forums. The DOJ puts victim companies' actual losses at over 9.5 million US dollars, not counting harm to their customers, who total at least 100 million individuals.

AT&T's loss alone covered call and text records for about 110 million people, with some records including the nearest cell tower. Wired reported that Santander's stolen data included details for 30 million customers, and hackers advertised data on 560 million Ticketmaster customers.

For the industry, it was a lesson in shared responsibility: the provider was not breached, yet a platform that allowed password-only sign-in left each customer one stolen password away from losing everything.

## Fix

For customers, the fixes were the three missing controls: enforce MFA for every human user, rotate credentials that may have been exposed, and apply network policies so that sign-ins come only from trusted locations. Mandiant also urged credential monitoring and alerting on abnormal access, and Snowflake published a hardening guide.

For the platform, Snowflake moved MFA towards the default. Snowflake's CISO told Wired in June 2024 that the company was working on letting customers mandate MFA and would look at making it the default. Its 2024_08 behaviour change bundle added a built-in policy that requires users who sign in with a password to enroll in MFA on newly created accounts; trial and reader accounts were exempt, and the change applied only to newly created accounts.

For organisations using contractors: make access to data platforms go through managed, monitored devices and per-person accounts, not credentials kept on personal laptops.

## Detection

Snowflake and Mandiant published hunting guidance, which CISA amplified. Mandiant's report describes what to look for in a Snowflake account's login and query history:

- Sign-ins from VPN services (Mandiant saw Mullvad and Private Internet Access) and from unfamiliar client applications, including the FROSTBITE utility and the DBeaver database tool, by accounts that do not normally use them.
- A pattern of listing all tables, creating temporary stages, copying data into them with compression, and downloading the results.
- Successful password-only logins for accounts whose credentials appear in infostealer logs.

Mandiant notes that Snowflake's default retention for the relevant views allowed hunting back one year. Outside the platform, credential monitoring of infostealer dumps for corporate accounts would have flagged many of these passwords long before they were used.

## Lessons

- A password alone is not authentication for a system holding customer data. Enforce MFA, especially on SaaS platforms outside your own identity provider.
- Credentials do not expire by themselves. Rotate them, remove unused accounts, and watch infostealer dumps for your domains.
- Restrict where sign-ins can come from. A network allow list would have blocked most of this campaign even with valid passwords.
- Contractors' laptops are part of your attack surface; one infected machine can unlock many clients.
- Shared responsibility cuts both ways: providers should make the secure setting the default, because many customers never change it.

## Sources

- [Mandiant: UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion (June 2024)](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
- [CISA: Snowflake Recommends Customers Take Steps to Prevent Unauthorized Access](https://www.cisa.gov/news-events/alerts/2024/06/03/snowflake-recommends-customers-take-steps-prevent-unauthorized-access)
- [US DOJ: Canadian Man Pleads Guilty to Hacking U.S. Cloud Storage Provider and Extorting its Customers](https://www.justice.gov/opa/pr/canadian-man-pleads-guilty-hacking-us-cloud-storage-provider-and-extorting-its-customers)
- [Snowflake Documentation: MFA enrollment enforced by default for new Snowflake accounts (2024_08 bundle)](https://docs.snowflake.com/en/release-notes/bcr-bundles/2024_08/bcr-1784)
- [Wired (Kim Zetter): Hackers Detail How They Allegedly Stole Ticketmaster Data From Snowflake](https://www.wired.com/story/epam-snowflake-ticketmaster-breach-shinyhunters/)
- [KrebsOnSecurity: Crooks Steal Phone, SMS Records for Nearly All AT&T Customers](https://krebsonsecurity.com/2024/07/hackers-steal-phone-sms-records-for-nearly-all-att-customers/)
- [KrebsOnSecurity: Canadian Man Arrested in Snowflake Data Extortions (November 2024)](https://krebsonsecurity.com/2024/11/canadian-man-arrested-in-snowflake-data-extortions/)
