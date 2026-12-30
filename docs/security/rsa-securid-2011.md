# RSA SecurID breach (2011)

A spreadsheet called "2011 Recruitment plan" carried a Flash zero-day into RSA. The intruders reached the secret seeds behind SecurID two-factor tokens, and RSA later confirmed that stolen information was used in an attempted attack on Lockheed Martin.

## Affected

RSA, the security division of EMC, and SecurID token customers. The entry point, CVE-2011-0609, hit Flash Player 10.2.154.13 and earlier, AIR and the Flash part of Reader and Acrobat, sent as Flash in Excel.

## Story

SecurID tokens were small fobs that showed a six-digit code changing about every minute. Logging in required a password plus the current code, so a stolen password alone was not enough. The code depends on a secret **seed** value inside each token, which RSA also held. Wired's 2021 reconstruction describes a well-protected server RSA called the "seed warehouse".

In March 2011 RSA's incident response team found intruders in its network. On 17 March, per Wired, CEO Art Coviello published an open letter saying RSA had identified "an extremely sophisticated cyberattack in progress" and that the information extracted could "potentially be used to reduce the effectiveness of a current two-factor authentication implementation".

On 1 April Uri Rivner of RSA published *Anatomy of an Attack*, an unusually candid account of the intrusion. It began with phishing emails, which a SANS Internet Storm Center handler summarised the next day as "very little in this attack that is particularly sophisticated."

The consequences came later. Wired reports that in early June 2011 Coviello wrote to customers: "We were able to confirm that information taken from RSA in March had been used as an element of an attempted broader attack on Lockheed Martin, a major US government defense contractor." Wired also reports that NSA director Keith Alexander later said the Department of Defense had replaced every RSA token it used.

## How it worked

Rivner's account lays out three phases, and none of them is exotic.

**1. Spear phishing.** Two different phishing emails went to two small groups of employees over two days. The subject was "2011 Recruitment Plan". One employee pulled the message out of the Junk folder and opened the attachment, a spreadsheet named `2011 Recruitment plan.xls`.

**2. A zero-day in an embedded plug-in.** The spreadsheet carried Flash content that exploited CVE-2011-0609. NVD describes it as an unspecified vulnerability that let remote attackers execute arbitrary code "via crafted Flash content, as demonstrated by a .swf file embedded in an Excel spreadsheet, and as exploited in the wild in March 2011." It installed a variant of the **Poison Ivy** remote administration tool set up to connect outward to its controller, which Rivner notes is harder to spot than inbound connections. Wired reports that F-Secure's analysis found the exploit would not have worked on a newer Windows or Office, or for a user without rights to install programs.

**3. Escalation, staging and exfiltration.** The attackers harvested credentials (user, domain admin and service accounts), escalated privileges and moved to higher-value people and servers. They staged data on internal servers, compressed and encrypted it, and sent password-protected RAR archives by FTP to a compromised machine at a hosting provider, then deleted them there.

The **supply-chain** part is what made this matter. A second factor is only as strong as the secrecy of its seeds. Wired reports that although RSA described the manufacturing side as air-gapped, one Internet-connected server was linked through a firewall to the seed warehouse so seeds could be pulled for customers.

## Timeline

- 2011-03: Two phishing waves deliver the "2011 Recruitment plan.xls" attachment; one employee opens it.
- 2011-03-15: NVD publishes CVE-2011-0609, the Flash zero-day, noting exploitation in the wild in March 2011.
- 2011-03-17: Art Coviello's open letter discloses an attack in progress that could reduce the effectiveness of SecurID.
- 2011-04-01: Uri Rivner publishes RSA's "Anatomy of an Attack" with the phishing, Poison Ivy and exfiltration details.
- 2011-04-02: SANS Internet Storm Center summarises the account and the defensive lessons.
- 2011-06: Coviello confirms information taken from RSA was used in an attempted attack on Lockheed Martin.
- 2021-05-20: Wired publishes former RSA staff accounts, including the seed warehouse link and token replacement.

## Impact

RSA's own statements set the boundaries: in March, that the stolen information did not enable a successful direct attack on SecurID customers but could reduce the effectiveness of their deployments; in June, that it had been used in an attempted attack on Lockheed Martin.

The cost for RSA was large. Wired reports that EMC's CEO suggested replacing all 40 million-plus SecurID tokens, that RSA did not have nearly that many, and that the breach forced it to shut down manufacturing and then run production at reduced capacity for weeks. Customers in government, defence and finance had to decide whether to keep trusting tokens whose seeds might be in someone else's hands. Wired adds that former RSA staff say it was never confirmed the intruders took the full seed list in usable form.

The broader impact was conceptual. A widely used security vendor became the route into its customers, an early, prominent example of what is now called a supply-chain attack.

## Fix

At the entry point: Adobe released a patch for CVE-2011-0609, which Rivner notes stopped the exploit working on patched machines.

At RSA: when the team learned the seed warehouse had been reached, Wired reports, veteran engineer Bill Duane had network connections physically cut, severing links to manufacturing, order processing and even the website, to stop any further theft. For customers, the response was replacing tokens: a defence contractor described in a 2011 post on Robert X. Cringely's site, as recounted by Wired, had everyone's tokens replaced, and the Department of Defense replaced all of its RSA tokens according to Wired.

The general fixes are about where secrets live. Keep authentication seeds and signing keys in systems with no network path from ordinary corporate machines, limit who and what can pull them, and design so a vendor compromise can be contained by rotating secrets quickly.

## Detection

Wired reports the first clue was an administrator who noticed a user reaching a server from a PC they did not normally use, with unusual account permissions, and insisted it was wrong. RSA's incident response team then tracked the intrusion while it was in progress, which Rivner contrasts with organisations that found such attacks months later or heard about them from the government. The SANS handler's recommendations are the concepts that apply:

- Segregate servers from the desktop LAN and control access to those enclaves as tightly as the perimeter.
- Classify data and put detection close to the most sensitive stores.
- Use data loss prevention to spot sensitive data leaving.
- Baseline network traffic so deviations, such as FTP uploads of large encrypted archives from internal servers, stand out.

Outbound connections from a desktop to an unfamiliar controller, the Poison Ivy pattern, are another early signal.

## Lessons

- Ordinary employees are the target, not executives. Phishing defence has to cover everyone, and Junk folders are not a safety net.
- Disable or sandbox embedded active content in documents; this attack needed Flash inside Excel to run.
- A second factor is only as strong as the secrecy of its seeds or keys. Treat them like signing keys, with no path from the corporate network.
- Your security vendors are part of your attack surface. Plan how you would rotate or replace a vendor-held secret quickly.
- Detecting an intrusion in progress limits damage; invest in visibility around the most sensitive data, not just the perimeter.

## Sources

- [Uri Rivner (RSA): Anatomy of an Attack, with appendix (archived)](https://web.archive.org/web/2011/http://blogs.rsa.com/rivner/anatomy-of-an-attack/)
- [NVD: CVE-2011-0609 (Adobe Flash Player, exploited in an Excel spreadsheet)](https://nvd.nist.gov/vuln/detail/CVE-2011-0609)
- [SANS Internet Storm Center: RSA/EMC: Anatomy of a compromise](https://isc.sans.edu/diary/x/10645)
- [Andy Greenberg (Wired): The Full Story of the Stunning RSA Hack Can Finally Be Told](https://www.wired.com/story/the-full-story-of-the-stunning-rsa-hack-can-finally-be-told/)
