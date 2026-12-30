# HSE Ireland Conti ransomware attack (2021)

One phishing spreadsheet opened in March 2021 led, eight weeks later, to Conti ransomware across Ireland's national health service. PwC's public review shows alerts that were raised and not acted on, and what it took to recover.

## Affected

Ireland's Health Service Executive (HSE): its national IT network, hospitals and community health organisations on the National Healthcare Network, about 4,000 locations, 54 acute hospitals and over 70,000 devices.

## Story

The Health Service Executive (HSE) runs Ireland's public health services and, with over 130,000 staff, is the largest employer in the state. In the early hours of Friday 14 May 2021, during the COVID-19 pandemic, Conti ransomware detonated across its systems. Hospitals reported encrypted systems from about 02:50. The HSE shut down all of its IT systems and disconnected the National Healthcare Network from the Internet to contain the attack.

The HSE board commissioned PwC to review the incident, and the HSE published the report in December 2021. It is one of the most detailed public accounts of a ransomware intrusion. It traces everything back to a single workstation, "Patient Zero": on 18 March 2021 its user opened a malicious Microsoft Excel file attached to a phishing email received two days earlier. For the next eight weeks the attacker operated inside the environment, compromising highly privileged accounts and many servers, moving into hospitals and taking data, without the HSE starting an incident response.

On 20 May the HSE obtained a High Court injunction against sharing the stolen data. The same day the attacker posted a link to a decryption key, which the HSE's incident response provider validated on 21 May. Recovery still took months. Brian Krebs summarised the report as showing how alerts were seen but not acted on.

## How it worked

The attack used no novel vulnerability. PwC says the attacker "was able to use well-known and simple attack techniques". The report's timeline reads as a sequence of ordinary steps and missed alerts.

**Initial access.** A phishing email with a malicious Excel attachment. Opening it infected the workstation. On 23 March the attacker made its access survive reboots.

**Tools seen, not stopped.** On 31 March the HSE's antivirus detected two tools commonly used by ransomware groups, **Cobalt Strike** (a commercial remote-control framework often abused by criminals) and **Mimikatz** (a credential-dumping tool), on Patient Zero. The antivirus was set to **monitor mode**, so it did not block them. PwC also found that workstation's antivirus signatures had not been updated for over a year.

**Quiet period, then escalation.** The responders saw no significant activity from 1 April to 6 May. From 7 May the attacker installed more persistent malware, ran Active Directory reconnaissance and used highly privileged accounts for the first time, then compromised systems in several hospitals between 8 and 12 May. At one, PwC says, the attacker likely exploited an unpatched known vulnerability to reach the domain.

**Exfiltration and detonation.** On 13 May the attacker was browsing folders, creating archives and accessing a file-sharing website. On 14 May it executed Conti across the HSE and six hospitals.

The structural reason it worked, PwC concluded, was a frail estate and low security maturity: no Chief Information Security Officer (CISO), no security operations centre, over 30,000 end-of-life Windows 7 workstations, and reliance on a single unmonitored antivirus product.

## Timeline

- 2021-03-16: A phishing email with a malicious Excel attachment is sent to the Patient Zero user.
- 2021-03-18: The attachment is opened and the workstation is infected.
- 2021-03-31: Antivirus in monitor mode detects Cobalt Strike and Mimikatz but does not block them.
- 2021-05-07: The attacker installs more malware, runs domain reconnaissance and first uses highly privileged accounts.
- 2021-05-13: The security provider escalates unhandled threats on at least 16 systems; the Department of Health deploys EDR and blocks the attack on most of its estate.
- 2021-05-14: Conti ransomware detonates; the HSE shuts down all IT and disconnects the National Healthcare Network.
- 2021-05-20: The HSE obtains a High Court injunction; the attacker posts a link to a decryption key.
- 2021-05-21: The incident response provider validates the decryption key.
- 2021-06-14: About 47 percent of servers are considered decrypted and about 51 percent of applications restored.
- 2021-09-21: 100 percent of servers are considered decrypted, with about 99 percent of applications restored.
- 2021-12-03: PwC's independent post incident review is dated; the HSE publishes it that month.

## Impact

HSE management reported that 80 percent of the IT environment across corporate services, hospitals, community health organisations and electronic health records was encrypted. PwC describes "a severe and long lasting disruption to healthcare services": many hospitals cancelled outpatient appointments completely, others ran with significant delays, and staff reverted to pen and paper.

Data was taken as well as encrypted, which is why the HSE sought a court order restraining its use. PwC notes it could have been worse, for example if the attacker had spread to medical devices or encrypted cloud systems such as the COVID-19 vaccination system. Without the decryption key, it says, recovery from backups would very likely have taken considerably longer.

## Fix

Recovery combined the decryption key the attacker posted with months of rebuilding: by 21 September all servers were considered decrypted. PwC's recommendations go to the causes:

- Appoint a **CISO** and build a properly resourced security function; the HSE had no single owner for cybersecurity.
- Stand up **security monitoring** able to detect, investigate and respond to alerts across the estate.
- **Patch** systematically and replace end-of-life systems, including over 30,000 Windows 7 workstations.
- Move beyond a single unmaintained antivirus product to monitored, up-to-date endpoint protection.
- Map critical clinical services to the IT they depend on and prepare for a wide IT outage, which earlier crisis planning had not covered.

## Detection

The striking finding is that the attack *was* detected, several times, and nobody turned detections into an incident. PwC lists:

- 31 March: antivirus flagged Cobalt Strike and Mimikatz on Patient Zero, in monitor mode.
- 10 May: a hospital asked its provider about Cobalt Strike alerts and was told the risk was low because antivirus had remediated them.
- 13 May: the HSE's provider escalated unhandled threats on at least 16 systems.

Two organisations did act. The Department of Health deployed endpoint detection and response (EDR) tooling on 13 May, which blocked Conti on most of its infrastructure, and a hospital that engaged an incident responder reset 4,500 account passwords. PwC concludes that had the HSE responded in a similar way, "it is likely that the widespread encryption of the HSE environment would have been prevented."

## Lessons

- An alert nobody owns is not detection. Someone must be accountable for turning Cobalt Strike or Mimikatz sightings into an incident.
- Antivirus in monitor mode with year-old signatures is security theatre. Block mode, current signatures and EDR matter.
- Ransomware operators often wait weeks between entry and detonation. That dwell time is the defender's window.
- Credential-dumping tools and new privileged account use are high-signal events; alert and respond to them immediately.
- Plan for losing all IT at once: know which clinical services depend on which systems, and practise running without them.

## Sources

- [PwC for the HSE: Conti cyber attack on the HSE, Independent Post Incident Review (full report, December 2021)](https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf)
- [HSE: Conti cyber attack on the HSE, independent post incident review (publication page)](https://about.hse.ie/publications/conti-cyber-attack-on-the-hse-independent-post-incident-review/)
- [Krebs on Security: Inside Ireland's Public Healthcare Ransomware Scare](https://krebsonsecurity.com/2021/12/inside-irelands-public-healthcare-ransomware-scare/)
