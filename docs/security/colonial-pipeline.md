# Colonial Pipeline ransomware attack

In May 2021 DarkSide ransomware encrypted Colonial Pipeline's IT network. The company shut down all 5,500 miles of the largest US refined-products pipeline as a precaution, and its CEO later testified the way in was a legacy VPN profile.

## Affected

Colonial Pipeline Company's IT network; its operational technology was shut down as a precaution. The pipeline carries nearly half of the fuel consumed on the US East Coast.

## Story

Colonial Pipeline moves gasoline, diesel, jet fuel and heating oil from 29 Gulf Coast refineries to New York Harbor. Its CEO, Joseph Blount, told the US Senate that it is the largest refined-products pipeline in the country by volume and carries nearly half of the fuel consumed on the East Coast.

Just before 5:00 AM EDT on Friday 7 May 2021, an employee found a ransom note on a system in the IT network. The Control Center's operations supervisor issued a stop-work order, and by 6:10 AM all 5,500 miles of pipeline were shut down, about fifteen minutes after the shutdown began. Blount explained the reason: the company did not yet know where the attack came from or how far it reached, and wanted to be sure the malware could not spread to the **operational technology** (OT) network that controls the pipeline, "if it had not already".

Colonial contacted the FBI that morning and hired Mandiant. The CISA and FBI advisory published on 11 May said DarkSide ransomware had been deployed against the IT network and that there was no indication the attackers had moved laterally to OT systems. Blount testified that the decision to pay the ransom was theirs, taken so the company had every tool available, and that the pipeline began returning to service on the evening of 12 May. Panic-buying and shortages followed on the East Coast.

On the way in, Blount testified: "we believe the attacker exploited a legacy virtual private network (VPN) profile that was not intended to be in use", and the company was still working out how the attackers obtained its credentials.

## How it worked

Two mechanisms explain this incident, and neither is a software bug.

**Ransomware as a service.** DarkSide surfaced in August 2020 as a ransomware-as-a-service (RaaS) operation. CISA describes the model: developers build the ransomware and take a share of the proceeds from **affiliates**, the criminals who break into victims and deploy it. Mandiant tracked several affiliate clusters. In cases where evidence was available, one of them got in through corporate VPN infrastructure using legitimate credentials, sometimes right after authentication attempts consistent with password spraying. CISA lists the group's usual entry points as phishing and exploiting remotely accessible accounts and systems, including Virtual Desktop Infrastructure, and notes RDP use to keep access; affiliates then steal data and encrypt it, and threaten to publish the data if the victim does not pay.

**IT and OT dependency.** Ransomware that only reaches the IT network can still stop physical operations. OT is the network of industrial control systems that run equipment; IT runs business systems such as email and billing. Colonial's OT was not reported encrypted, but on the morning of the attack nobody could be sure the two were isolated, so the safe option was to stop the pipeline until systems had been scanned. That is why CISA's advisory focuses on separating IT from OT and on being able to run critical functions manually.

At Colonial the remote access path was, per its CEO, a VPN profile that should not have been usable at all. An unused account is easy to forget and rarely watched, which makes it an ideal entry point once its credentials leak.

## Timeline

- 2020-08: DarkSide first surfaces as a ransomware-as-a-service operation on Russian-language forums.
- 2021-05-07: Just before 5:00 AM EDT an employee finds a ransom note; by 6:10 AM the whole pipeline is shut down. Colonial contacts the FBI that morning.
- 2021-05-10: CISA and FBI share indicators of compromise with critical infrastructure partners.
- 2021-05-11: CISA and FBI publish advisory AA21-131A on DarkSide and IT/OT separation; Mandiant publishes its DarkSide analysis.
- 2021-05-12: Colonial begins returning all pipelines to service in the evening.
- 2021-05-13: DarkSide's operators tell affiliates they have lost their infrastructure and are closing the service, per Mandiant.
- 2021-06-08: CEO Joseph Blount testifies to the Senate homeland security committee: entry was through a legacy VPN profile.
- 2023-05-07: CISA marks two years since the attack, citing TSA pipeline security directives and new joint ransomware efforts.

## Impact

Colonial shut down a pipeline with about 260 delivery points across 13 states and Washington, D.C., carrying fuel that serves more than 50 million Americans. Its CEO acknowledged panic-buying and shortages on the East Coast, and CISA's retrospective recalls lines of cars at gas stations along the eastern seaboard. The company paid the ransom; Blount called it one of the toughest decisions of their life.

The policy impact was large. CISA lists the changes that followed: TSA security directives for pipelines, the stopransomware.gov site, a Joint Ransomware Task Force with the FBI, and work through the Joint Cyber Defense Collaborative with more than 25 pipeline and industrial control system partners on securing OT networks.

## Fix

Colonial shut down the legacy VPN profile and added further layers of protection across the company, bringing in outside specialists in OT security.

CISA and FBI's advisory is the general fix list:

- restrict remote access, and where RDP or similar access is needed, limit where it can come from and require multi-factor authentication;
- implement robust segmentation between IT and OT, with a demilitarised zone that stops unregulated traffic between them;
- regularly test manual controls so critical functions keep running if OT must be taken offline;
- keep backups isolated from the network, plus up-to-date gold images to rebuild systems quickly;
- manage privileged accounts with least privilege and separation of duties.

## Detection

Remote access is where to look first. Inventory every VPN profile, remote desktop gateway and service account, and remove the ones nobody uses; an account that should never log in is a cheap, high-signal alarm when it does. Mandiant saw authentication patterns consistent with password spraying against corporate VPNs right before some DarkSide intrusions, so failed-login bursts on remote access deserve attention.

CISA's advisory adds network signals: inbound connections from Tor exit nodes to ports that should not get external traffic, and signatures for Cobalt Strike and similar post-exploitation tools, which DarkSide affiliates used for command and control. CISA and FBI also shared indicators of compromise, noting that some listed tools have legitimate uses and should be removed if not needed.

## Lessons

- Ransomware in IT can stop physical operations when you cannot prove OT is isolated. Design and test that boundary before you need it.
- Unused remote access is attack surface. Delete legacy VPN profiles and accounts instead of leaving them dormant.
- Require MFA on every remote access path, including the old ones.
- Practise running critical processes manually; Colonial restored some lines under manual operation within hours.
- Ransomware is a business model. Affiliates buy or guess credentials, so credential hygiene stops many of them.

## Sources

- [Testimony of Joseph Blount, CEO, Colonial Pipeline (US Senate HSGAC, 8 June 2021)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [CISA and FBI AA21-131A: DarkSide Ransomware, Best Practices for Preventing Business Disruption](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a)
- [Mandiant: Shining a Light on DARKSIDE Ransomware Operations](https://cloud.google.com/blog/topics/threat-intelligence/shining-a-light-on-darkside-ransomware-operations/)
- [Krebs on Security: A Closer Look at the DarkSide Ransomware Gang](https://krebsonsecurity.com/2021/05/a-closer-look-at-the-darkside-ransomware-gang/)
- [CISA: The Attack on Colonial Pipeline, What We've Learned and What We've Done Over the Past Two Years](https://www.cisa.gov/news-events/news/attack-colonial-pipeline-what-weve-learned-what-weve-done-over-past-two-years)
