# US Office of Personnel Management breach (2014 to 2015)

With a contractor's stolen login, attackers spent much of 2014 in the US Office of Personnel Management and took background-check files on 21.5 million people, personnel files on 4.2 million and 5.6 million fingerprints. Missing multi-factor login was the gap.

## Affected

OPM systems holding security clearance background investigations, federal personnel records and fingerprint data, covering current, former and prospective federal employees and contractors.

## Story

The Office of Personnel Management (OPM) is the US government's human resources agency. It also ran background investigations for security clearances, which start with Standard Form 86 (SF-86), a long questionnaire about an applicant's finances, contacts, past drug use and mental health. Wired reports OPM's archives held roughly 18 million copies.

The House Oversight Committee's September 2016 report reconstructs two intrusions. On 20 March 2014 US-CERT told OPM a third party had reported data exfiltration from its network. OPM watched this first attacker, which the report calls **Hacker X1**, for about two months while it took manuals and other material that the report calls "a roadmap to the OPM IT environment". On 7 May 2014 a second attacker, **Hacker X2**, logged in with OPM credentials belonging to an employee of KeyPoint, a contractor that performed background investigations, installed malware and created a backdoor. A planned clean-up on 27 May, "the Big Bang", removed X1. X2 stayed.

On 15 April 2015, Wired recounts, a security engineer decrypting outbound encrypted traffic noticed a beacon to `opmsecurity.org`, a domain OPM did not own, and traced it to malware hidden behind a file named like a McAfee component, at an agency that did not use McAfee. Incident responders from US-CERT and contractors found that the attackers had reached the administrative "jumpbox" used to log in to other servers.

OPM's inspector general had warned for years. In June 2015 Assistant Inspector General Michael Esser testified that none of OPM's 47 major applications required PIV (smart card) authentication. Director Katherine Archuleta resigned under pressure, Wired reports.

## How it worked

No software exploit sits at the centre of this case. The access path was **valid credentials**.

**Step one, a password was enough.** The House report says the agency failed to implement OMB's "longstanding requirement to use multi-factor authentication for employees and contractors who log on to the network," and that at the end of fiscal 2014 only one percent of OPM user accounts required personal identity verification (PIV) cards. The KeyPoint credential, as OPM's Director of IT Security Operations Jeff Wagner explained to the committee, was the initial attack vector; the attacker then obtained **domain administrator** credentials and used them to run operations and keep malware in place.

**Step two, quiet persistence.** Wired describes the malware as a variant of PlugX, a remote access tool, found on fewer than 10 machines, including the jumpbox. Data was gathered, moved and split into compressed archives so it would not cause suspicious traffic spikes.

**Step three, staged theft.** The House report gives the order: background investigation files from July through August 2014, personnel records in December 2014, fingerprint data in early 2015.

**Why encryption alone would not have helped.** At-rest encryption protects a stolen disk, not a database queried by someone logged in as an administrator. With valid admin credentials the attacker saw what OPM's own staff saw. The House report quotes DHS testimony that the two-factor authentication OPM rolled out for remote logons in early 2015 would have "precluded continued access by the intruder into the OPM network."

## Timeline

- 2014-03-20: US-CERT notifies OPM of data exfiltration reported by a third party (Hacker X1).
- 2014-05-07: Hacker X2 logs in with a KeyPoint contractor's OPM credentials, installs malware and creates a backdoor.
- 2014-05-27: OPM's "Big Bang" remediation removes X1; X2 remains.
- 2014-07: X2 exfiltrates security clearance background investigation files through August 2014.
- 2014-12: Personnel records are exfiltrated.
- 2015: Fingerprint data is exfiltrated in early 2015, per the House report.
- 2015-04-15: OPM identifies the first indicator of X2, a beacon to opmsecurity.org found by decrypting outbound traffic.
- 2015-06-16: Assistant Inspector General Michael Esser testifies on years of OPM security audit findings.
- 2016-09-07: The House Oversight Committee publishes its report on the OPM data breach.

## Impact

The House report gives the totals: personnel files of 4.2 million current and former government employees and background investigation information on 21.5 million individuals, with fingerprint data of 5.6 million of them. The groups overlap; the report puts the combined number of people affected at 22.1 million.

The report argues that the loss of background investigation and fingerprint data "will harm counterintelligence efforts for at least a generation to come." SF-86 forms describe the people who hold the country's most sensitive positions, along with their relatives, contacts and vulnerabilities. Unlike a card number, none of that can be reissued. Fingerprints cannot be changed either.

## Fix

The fixes were mostly controls OPM had been told to adopt for years:

- **Multi-factor authentication** for every user and contractor, on the network and in the applications. Esser testified that PIV was required on over 95 percent of workstations by the end of fiscal 2014 but on none of the 47 major applications.
- **An accurate inventory** of servers and databases; Esser said OPM did not have one.
- **Valid security authorizations** for every system; 11 of 47 systems were operating without one, including systems supporting background investigations.
- **Preventive endpoint tools** deployed in blocking mode. The House report notes Wagner had recommended deploying Cylance's preventive technology after the 2014 intrusion.

OPM began an infrastructure overhaul after the March 2014 breach. Inspector General Patrick McFarland's June 2015 testimony agreed the urgent tactical phase was critical but raised two significant concerns about how the rest of the project was planned, in a Flash Audit Alert.

## Detection

The breach was finally caught by **inspecting outbound encrypted traffic**. Wired reports OPM had started decrypting SSL traffic in December 2014; that is how a beacon to an unknown look-alike domain stood out. Signals worth monitoring, at the concept level:

- Logins with contractor or partner credentials from unusual places or at unusual times.
- New domain admin activity and new software on administrative jump servers.
- Executables posing as security products that the organisation does not use.
- Domains that imitate the organisation's own name, especially recently registered ones.

Esser also testified that OPM's security event management tool received data from only 80 percent of major systems and that some vulnerability scans failed for lack of credentials. Monitoring with gaps leaves exactly the gaps an intruder lives in.

## Lessons

- A password alone is not authentication for privileged or sensitive access. Require phishing-resistant MFA for staff and contractors alike.
- When you find one intruder, assume there may be another. The clean-up that removed X1 missed X2.
- Contractor accounts are your accounts. Scope them tightly, monitor them and require the same MFA.
- Encryption at rest does not stop an attacker using valid admin credentials; limit what any single admin path can read.
- Some data cannot be reissued. Fingerprints and life histories need protection proportional to a lifetime of exposure.

## Sources

- [House Oversight Committee: The OPM Data Breach: How the Government Jeopardized Our National Security for More than a Generation (2016)](https://oversight.house.gov/wp-content/uploads/2016/09/The-OPM-Data-Breach-How-the-Government-Jeopardized-Our-National-Security-for-More-than-a-Generation.pdf)
- [Statement of Michael R. Esser, OPM Assistant Inspector General for Audits (16 June 2015)](https://docs.house.gov/meetings/GO/GO00/20150616/103617/HHRG-114-GO00-Wstate-EsserM-20150616.pdf)
- [Testimony of Patrick E. McFarland, OPM Inspector General (25 June 2015)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-McFarland-2015-06-25.pdf)
- [Brendan I. Koerner (Wired): Inside the Cyberattack That Shocked the US Government](https://www.wired.com/2016/10/inside-cyberattack-shocked-us-government/)
