# Twitter account takeover via phone phishing (2020)

In July 2020 young hackers phoned Twitter staff posing as IT support, replayed logins from a lookalike VPN site so staff approved real MFA prompts, and used internal admin tools to hijack 130 accounts, including Obama, Musk and Apple, for a bitcoin scam.

## Affected

Twitter's internal account management tools, which over 1,000 employees could use; 130 user accounts were compromised, among them verified accounts of politicians, celebrities and companies.

## Story

On 15 July 2020 the world watched, for hours, as some of the most followed accounts on Twitter posted the same "double your bitcoin" scam. Accounts belonging to Barack Obama, Joe Biden, Elon Musk, Bill Gates, Jeff Bezos, Kim Kardashian West, Apple and Uber all told followers to send bitcoin to an address and get twice as much back. Twitter seemed unable to stop it.

The New York State Department of Financial Services (DFS), which regulates several of the cryptocurrency companies whose accounts were hijacked, investigated and published its report in October 2020. Its most quotable finding is what the attack lacked: no malware, no exploits and no backdoors. Instead, a 17-year-old hacker and accomplices used phone calls in which they pretended to be from Twitter's IT department.

The context mattered. Twitter had moved to remote working in March 2020 because of the pandemic, VPN problems were common, and the company had not had a chief information security officer since December 2019. A call from "the help desk" about a VPN problem was entirely believable. Three people were arrested in July and August 2020 and charged by the US Department of Justice, according to the DFS report, which notes at least one other person was involved.

## How it worked

The DFS report reconstructs the attack in three phases over roughly 24 hours.

**Phase one: vishing.** Vishing is phishing by voice. On the afternoon of 14 July the hackers called several employees, claimed to be the IT help desk responding to a reported VPN problem, and directed them to a phishing site that looked identical to Twitter's VPN login page, on a similarly named domain. As each employee typed their credentials, the hackers entered them on the real site at the same moment. That real login triggered an MFA notification, and some employees approved it. This is a **real-time relay**: app-based MFA confirms that someone approved, not where the login came from.

The first compromised employee had no access to the powerful tools, so the hackers used that account to read Twitter's intranet and learn how internal applications were reached. On 15 July they targeted employees who did have access to the **internal account management tools**, which support staff use to handle account issues, including changing a user's email address and disabling MFA.

**Phase two: OG usernames.** With those tools, they first hijacked and sold short, early "OG" usernames. A victim told Krebs on Security that the admin tools apparently let staff change an account's email address without notifying the user, which made takeovers quiet.

**Phase three: the scam.** From about 2:16 PM they used cryptocurrency accounts, then from 4:17 PM the high-profile verified accounts, to post the bitcoin scam.

## Timeline

- 2019-12: Twitter's last chief information security officer leaves; the post stays empty until after the attack.
- 2020-03: Twitter moves to remote working because of the COVID-19 pandemic; VPN problems become common.
- 2020-07-14: In the afternoon, callers posing as the IT help desk phish employees through a lookalike VPN login site.
- 2020-07-15: From about 3 AM the hackers discuss selling OG usernames; just before 2 PM they hijack OG accounts and post screenshots of an internal tool.
- 2020-07-15: From 2:16 PM cryptocurrency accounts post the scam; 4:17 to 6:05 PM high-profile verified accounts follow. Twitter acknowledges an incident at about 5:45 PM.
- 2020-07-31: The US Department of Justice announces charges, per the DFS report; three people are arrested in July and August.
- 2020-09: Twitter announces the hire of a new CISO in late September.
- 2020-10-14: NY DFS publishes its investigation report and calls for cybersecurity regulation of large social media companies.

## Impact

DFS counts 130 compromised accounts: 45 were used to send tweets, up to 36 had their direct message inboxes accessed, including that of a Dutch elected official, and for 7 the hackers downloaded the full "Your Twitter Data" archive. The scam took over USD 118,000 worth of bitcoin.

The response hurt too. To stop the takeovers, Twitter prevented many verified accounts from tweeting and locked accounts whose passwords had recently changed, so multiple public institutions could not use their accounts; the National Weather Service could not tweet a tornado advisory. Cryptocurrency companies limited the damage: of those DFS surveyed, 15 blocked transfers to the scam addresses and 7 did not.

DFS's bigger point was the risk. Twitter had over 186 million daily active users, and DFS found it "jarringly easy for a teenager and his young associates" to take over its accounts, which matters for markets and election security.

## Fix

DFS's recommendations read as a checklist for any company with powerful internal tools:

- **Leadership**: have a CISO with enough independence to push security through.
- **Least privilege**: give tool access only as needed and recertify it regularly. Over 1,000 Twitter employees could use the internal tools; Twitter cut that number right after the attack.
- **Risk-based authentication**: require stronger authentication for high-risk tools and actions, and consider a second employee's approval before they take effect.
- **Phishing-resistant MFA**: Twitter used app-based push MFA, which the hackers got past. DFS says a hardware security key would have stopped them, and Twitter began replacing app MFA with keys.
- **Training and clear rules**: run vishing exercises, and tell staff plainly how IT will and will not contact them, for example never asking for credentials by phone.

## Detection

Employees did notice: several reported the suspicious calls and logins to Twitter's internal fraud team on the morning of 15 July, and the incident response team was already investigating when the cryptocurrency takeovers began at 3:18 PM. The gap was speed.

DFS recommends a security information and event management (SIEM) system that correlates logs across systems and flags anomalies in near real time, such as an employee account that has never used the admin tools suddenly changing email addresses on many high-value accounts. Admin tool actions that affect account recovery, like email changes and MFA removal, deserve their own alerts and, per Krebs's reporting, user notification. Monitoring for lookalike domains of your own login pages is another early warning.

## Lessons

- No exploit was needed. Phone-based social engineering against support staff is a primary threat to plan for.
- App-based MFA can be relayed in real time. Use hardware security keys or other phishing-resistant MFA for staff with powerful access.
- Internal admin tools are production attack surface. Limit who can use them and require a second approver for risky actions.
- Tell employees exactly how IT will contact them, so a call asking for credentials is obviously wrong.
- Alert on unusual admin tool use, such as bulk email changes on high-value accounts, and act within minutes.

## Sources

- [NY DFS: Twitter Investigation Report (October 2020)](https://www.dfs.ny.gov/system/files/documents/2026/07/Twitter-Investigation-Report.pdf)
- [NY DFS: press release on the Twitter investigation (14 October 2020)](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202010141)
- [Krebs on Security: Who's Behind Wednesday's Epic Twitter Hack?](https://krebsonsecurity.com/2020/07/whos-behind-wednesdays-epic-twitter-hack/)
