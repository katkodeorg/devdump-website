# Target point-of-sale breach (2013)

Attackers phished a small HVAC contractor, used its Target network credentials to get inside, and put memory-scraping malware on registers. 40 million payment cards and data on up to 70 million customers were stolen while alerts went unanswered.

## Affected

Target's US stores: cards swiped between 27 November and 15 December 2013 (Target's statement), plus names, addresses, phone numbers and emails of up to 70 million customers.

## Story

On 18 December 2013 Brian Krebs reported that Target was investigating a breach that seemed to have begun around Black Friday, the busiest shopping day of the year. Target confirmed it the next morning: about 40 million credit and debit card accounts may have been affected. Target told Congress it had not known until the Department of Justice contacted it on 12 December. On 10 January 2014 it added that names, addresses, phone numbers and email addresses of up to 70 million customers had also been stolen.

The way in surprised people. In February 2014 Krebs reported that investigators had traced the intrusion to network credentials stolen from **Fazio Mechanical Services**, a refrigeration and HVAC contractor in Pennsylvania. Fazio said its connection to Target was used only for electronic billing, contract submission and project management. Sources told Krebs the credentials were stolen through an email malware attack on Fazio, possibly with the password-stealing Citadel trojan, though that was never confirmed.

In March 2014 the majority staff of the US Senate Commerce Committee published a "kill chain" analysis of the breach. A **kill chain** breaks an intrusion into stages (reconnaissance, delivery, installation, command and control, actions on objectives); a defender who stops any one stage stops the attack. The report's conclusion was that Target missed several such chances, including automated warnings from its own security tools. Target's payment network had been certified compliant with the payment card industry standard (PCI DSS) shortly before.

## How it worked

The Senate report, relying on public reporting and the Dell SecureWorks analysis, describes these stages.

1. **Vendor compromise.** Phishing emails infected Fazio at least two months before the breach. Fazio's main anti-malware tool was the free consumer version of Malwarebytes, which has no real-time protection. Malware there likely captured the credentials Fazio used for Target's external vendor systems, which a former Target employee said would have included the Ariba billing portal.
2. **From the edge to the core.** It is still not public exactly how the attackers moved from that vendor-facing system into Target's internal network. The report says the outside portal was likely not fully isolated, and Krebs and SecureWorks suggest the attackers abused a default account name in a BMC Software IT management product.
3. **RAM scraping on registers.** The attackers installed malware on point-of-sale (POS) terminals, the checkout registers. **RAM-scraping** malware reads the card's magnetic stripe data in plain text from the register's memory in the instant after a swipe, before it is sent on to the payment processor. Krebs's sources said the malware was nearly identical to BlackPOS, crimeware sold on forums, customised so that no antivirus engine on VirusTotal detected it at the time.
4. **Staging and exfiltration.** Card data was collected on compromised internal servers and then sent out over FTP, in plain text, to drop servers including one in Russia: 11 GB over about two weeks, during business hours to blend in.

Later, an assessment Target commissioned from Verizon, reported by Krebs, found that once inside the network there were "no controls limiting their access to any system, including devices within stores such as point of sale (POS) registers and servers."

## Timeline

- 2013-09: Target's payment card network is certified compliant with PCI DSS by an independent assessor, per the Senate timeline.
- 2013-11-12: Attackers first gain access to Target's network, per The New York Times as cited by the Senate report (Krebs's sources said 15 November).
- 2013-11-15: Attackers begin testing malware on a small number of POS terminals, through 28 November.
- 2013-11-30: Most POS terminals are infected and exfiltration malware is installed; FireEye alerts fire.
- 2013-12-02: Data exfiltration begins after the malware is updated; more FireEye alerts fire.
- 2013-12-12: The Department of Justice notifies Target of the breach.
- 2013-12-15: Target removes most of the malware, according to the Senate timeline.
- 2013-12-18: Brian Krebs reports that Target is investigating a breach.
- 2013-12-19: Target confirms that about 40 million card accounts may have been affected.
- 2014-01-10: Target discloses that personal data of up to 70 million customers was also stolen.
- 2014-02-05: Krebs reports the entry point: credentials stolen from HVAC contractor Fazio Mechanical.
- 2014-03-26: Senate Commerce Committee majority staff publish their kill chain analysis.
- 2015-09-21: Krebs publishes findings from Verizon's confidential post-breach assessment of Target.

## Impact

The Senate report counts as many as 110 million affected customers: about 40 million payment cards and up to 70 million records of personal information. Stolen cards were sold in bulk on underground card shops, where buyers could make counterfeit cards from the magnetic stripe data; encrypted PINs were also taken.

The Verizon assessment Target commissioned after the breach, in anticipation of litigation from banks, showed how exposed the network was. Consultants reached cash registers from the core network, once after compromising a deli scale in a different store. They found weak and default passwords, credentials stored in files on servers, and missing patches, and cracked 472,308 of 547,470 Target passwords (86 percent) within one week.

## Fix

The Senate report maps a control to each stage of the kill chain:

- require two-factor authentication for vendors, as PCI DSS already did for remote access to payment networks;
- isolate vendor-facing systems from the internal network, and the cardholder environment from everything else;
- remove or change unneeded default accounts (PCI DSS 2.1);
- use application allowlisting and file integrity monitoring on POS systems so only approved programs run;
- allowlist approved outbound FTP destinations and filter command-and-control traffic;
- let detection tools block what they detect, or staff them to follow up.

Verizon's recommendations to Target point the same way: segment the network, restrict access by job function, enforce the password policy, and remediate vulnerability scanner findings promptly.

## Detection

This breach was detected, just not acted on. According to Bloomberg Businessweek, as the Senate report cites, Target's FireEye system raised alerts each time the exfiltration malware was installed, including a generic "malware.binary" alert, and Symantec flagged the same server around 28 November. The report suggests staff may have treated the alerts as false positives on a noisy system. Alert triage and tuning are part of the control, not an afterthought.

Other signals the report lists: a vendor's credential being used far from the vendor systems it was issued for, and uploads to unfamiliar external servers such as one in Russia. Visa had warned retailers about RAM-scraping malware in April and August 2013, and the FBI had seen it since 2011, so threat intelligence pointed at the right place too.

## Lessons

- Third-party access is your attack surface. Give vendors MFA and access only to what they need, isolated from everything else.
- Segment the payment card environment so a foothold in the corporate network cannot reach the registers.
- Detection without response is not detection. Triage and tune alerts so real ones are not lost as noise.
- Compliance is a snapshot. Target's card network was assessed as PCI DSS compliant shortly before the breach.
- Default and weak passwords turn one foothold into domain-wide access. Remove defaults and enforce the policy you have.
- Watch egress: large uploads to unknown external hosts are one of the last chances to stop a breach.

## Sources

- [US Senate Commerce Committee (majority staff): A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [Krebs on Security: Sources, Target Investigating Data Breach](https://krebsonsecurity.com/2013/12/sources-target-investigating-data-breach/)
- [Krebs on Security: A First Look at the Target Intrusion, Malware](https://krebsonsecurity.com/2014/01/a-first-look-at-the-target-intrusion-malware/)
- [Krebs on Security: Target Hackers Broke in Via HVAC Company](https://krebsonsecurity.com/2014/02/target-hackers-broke-in-via-hvac-company/)
- [Krebs on Security: Email Attack on Vendor Set Up Breach at Target](https://krebsonsecurity.com/2014/02/email-attack-on-vendor-set-up-breach-at-target/)
- [Krebs on Security: Inside Target Corp., Days After 2013 Breach](https://krebsonsecurity.com/2015/09/inside-target-corp-days-after-2013-breach/)
