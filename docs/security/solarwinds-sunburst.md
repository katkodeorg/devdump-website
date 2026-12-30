# SolarWinds SUNBURST

Intruders inside SolarWinds' build system slipped a backdoor into signed updates of the Orion IT monitoring platform, which perhaps 18,000 customers downloaded in 2020, then hand-picked victims including US government agencies for quiet, long-term espionage.

## Affected

SolarWinds Orion Platform 2019.4 HF5, 2020.2 RC1, 2020.2 RC2, 2020.2 and 2020.2 HF1 (CISA's list of versions with the backdoor), released from March 2020; follow-on intrusions hit agencies and companies worldwide.

## Story

Orion is SolarWinds' platform for monitoring networks and servers. To do its job it runs with broad access inside the networks of thousands of companies and government agencies.

In late 2020 the security company FireEye was investigating an intrusion into its own network. NPR reports that the first clue was a security team member noticing an employee who appeared to have a second phone registered, and calling to ask; it was not the employee's phone. Following the trail, FireEye decompiled SolarWinds Orion and found malicious code in a digitally signed component. On 13 December 2020 FireEye (now Mandiant) published its analysis of the backdoor, which it called **SUNBURST**, and the same day CISA ordered federal agencies to disconnect or power down affected Orion servers.

SolarWinds' own investigation, with CrowdStrike and KPMG, found suspicious activity in its systems from September 2019, a test modification in an October 2019 Orion release, and a tool on the build server that inserted SUNBURST into Orion builds from 20 February 2020. CrowdStrike named that tool **SUNSPOT**. The trojanised updates were signed and published between March and May 2020; SolarWinds' CEO told NPR that about 18,000 customers may have downloaded the code between March and June 2020.

Most of those customers were never touched again. The attackers chose a much smaller set of targets for hands-on intrusion: the CEO's estimate to NPR was about 100 companies and about a dozen government agencies, including the Treasury, Justice and Energy departments and the Pentagon. On 15 April 2021 the US government formally named Russia's Foreign Intelligence Service (SVR) as the perpetrator, with high confidence.

SUNBURST changed how the industry thinks about software supply chains. The question was no longer only whether code had bugs, but whether the build that produced a signed binary could be trusted.

## How it worked

SUNBURST was not a vulnerability. It was a trusted product made to carry an intruder, in three stages.

**Into the build.** CrowdStrike's analysis of a SolarWinds build server describes SUNSPOT, a program that watched for the Microsoft build engine (`MsBuild.exe`) compiling the Orion solution. When it saw that build start, it swapped one source file, `InventoryManager.cs`, for a version containing the backdoor, and put the original back afterwards. The source repository stayed clean; only the compiled output changed, and the normal process signed it.

**Into customers.** Per Mandiant, the result was a signed Orion plug-in, `SolarWinds.Orion.Core.BusinessLayer.dll`, delivered in ordinary Orion updates and loaded by the legitimate Orion service. It slept for up to two weeks after installation. It then used DNS lookups of generated subdomains to reach its command server, and Mandiant assessed that the attacker varied the DNS answers to choose which victims to activate. Its web traffic imitated Orion's own Orion Improvement Program protocol, it stored results in legitimate plug-in configuration files, and it checked for security and forensic tools and stayed quiet when it found them.

**Into the victim.** For selected victims the backdoor fetched further tools, such as a memory-only dropper Mandiant called TEARDROP that loaded Cobalt Strike BEACON. From there the actor preferred legitimate credentials and remote access to malware. CISA's alert AA20-352A describes how, with high Active Directory privileges, the actor compromised the SAML token-signing certificate of identity systems, then forged valid tokens to access cloud services such as email without passwords or multi-factor prompts.

CISA also warned that SolarWinds was only one initial access path for this actor.

## Timeline

- 2019-08: Unit 42 finds the earliest attacker command infrastructure set up this month.
- 2019-09: Earliest suspicious activity on SolarWinds' internal systems identified by its investigators.
- 2019-10: An Orion release contains modifications that SolarWinds says were designed to test whether code could be inserted into its builds.
- 2020-02-20: SUNBURST begins to be inserted into Orion builds; CrowdStrike dates the SUNSPOT build tool to the same day.
- 2020-03: Trojanised, digitally signed Orion updates start being published (Mandiant: March to May 2020); CISA says compromises began at least as early as March.
- 2020-06: The intruders remove SUNBURST from SolarWinds' build environment (SolarWinds).
- 2020-12-12: SolarWinds is informed of the attack.
- 2020-12-13: FireEye (Mandiant) publishes its SUNBURST analysis; CISA issues Emergency Directive 21-01 ordering agencies to disconnect or power down affected Orion products.
- 2020-12-17: CISA alert AA20-352A describes the wider campaign, other access vectors and abuse of identity systems.
- 2020-12-18: CISA supplemental guidance lists the specific Orion versions that contained the backdoor.
- 2021-01-11: SolarWinds and CrowdStrike publish findings on SUNSPOT, the build-hijacking tool.
- 2021-04-15: The US government formally names Russia's Foreign Intelligence Service (SVR) as the perpetrator.

## Impact

The reach and the damage were very different numbers. SolarWinds estimated that about 18,000 customers may have downloaded the trojanised updates; the White House said the compromise gave the SVR the ability to spy on or potentially disrupt more than 16,000 computer systems worldwide. But the actor used that access selectively. SolarWinds' CEO estimated to NPR that about 100 companies and about a dozen government agencies were compromised; NPR names Microsoft, Intel and Cisco, and the Treasury, Justice and Energy departments and the Pentagon among them.

Mandiant saw victims in government, consulting, technology, telecom and extractive industries across North America, Europe, Asia and the Middle East. NPR reports the intruders were inside American networks for about nine months.

The cost of response was large because trust in the whole environment was lost: CISA warned that removing the actor would be highly complex, and its directive barred agencies from rejoining affected hosts to their domains until told how to rebuild them.

## Fix

There was no patch for customers to apply, only removal and recovery. **CISA ED 21-01** ordered federal agencies to immediately disconnect or power down Orion versions 2019.4 through 2020.2.1 HF1, forensically image affected hosts, and not rejoin them to the enterprise domain until CISA said how to rebuild them. Later guidance narrowed the list to the versions with the backdoor and required updating and hardening any Orion kept in service.

Recovery went well beyond Orion. Because the actor stole credentials and identity keys, CISA's directive and alert covered hunting for new user and service accounts, and its alert explained how to look for forged SAML tokens, since replacing Orion did nothing about stolen credentials or identity keys.

SolarWinds said it was strengthening its systems and development processes and shared what it learned about the build tool so other companies could check their own build environments. Unit 42 notes that industry partners seized the command domain in December 2020.

## Detection

Nobody found SUNBURST by scanning Orion. FireEye found the *later stage* in its own network, an unexpected device registered to an employee's account, and traced it back to Orion.

After disclosure, defenders used several layers. Mandiant released detection signatures on GitHub. DNS logs showed whether an Orion server had ever looked up the backdoor's command domain: In Unit 42's DNS data, lookups of the domain began in April 2020 and peaked in July, perhaps as customers slowly installed the update. Mandiant listed behaviour-based opportunities: remote access from addresses whose hostnames mimic internal ones, logins showing impossible travel, lateral movement with different credentials from those used for remote access, and scheduled tasks briefly modified then restored.

For identity abuse, CISA pointed to signs of forged SAML tokens, such as unusual validity periods and tokens used at the exact moment they were issued. SolarWinds later identified two earlier customer support incidents that, in hindsight, may have been related, a reminder that the clues were there.

## Lessons

- A signature proves which pipeline made a binary, not that the pipeline was honest. Protect build servers like production.
- Verify build output against source: reproducible builds or independent rebuilds catch a file swapped during compilation.
- Monitoring and management tools hold broad privileges. Limit their network reach and watch their outbound traffic.
- Identity keys are crown jewels. Protect token-signing certificates and monitor for forged tokens.
- Mass distribution can hide a targeted operation. Check whether you were selected, not just whether you installed it.

## Sources

- [Mandiant: Highly evasive attacker leverages SolarWinds supply chain to compromise multiple global victims with SUNBURST backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)
- [CISA Emergency Directive 21-01: Mitigate SolarWinds Orion code compromise](https://www.cisa.gov/news-events/directives/ed-21-01-mitigate-solarwinds-orion-code-compromise)
- [CISA AA20-352A: Advanced persistent threat compromise of government agencies, critical infrastructure, and private sector organizations](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
- [CrowdStrike: SUNSPOT malware, a technical analysis](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)
- [SolarWinds: New findings from our investigation of SUNBURST](https://orangematter.solarwinds.com/2021/01/11/new-findings-from-our-investigation-of-sunburst/)
- [White House fact sheet: Imposing costs for harmful foreign activities by the Russian government (15 April 2021)](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2021/04/15/fact-sheet-imposing-costs-for-harmful-foreign-activities-by-the-russian-government/)
- [Unit 42: SolarStorm supply chain attack timeline](https://unit42.paloaltonetworks.com/solarstorm-supply-chain-attack-timeline/)
- [NPR: A 'worst nightmare' cyberattack, the untold story of the SolarWinds hack](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack)
