# Ransomware: how the business works, and how to resist and recover

Follow the ransomware economy from access brokers to leak sites, trace the path from one login to domain admin and the hypervisor, then build defences, backups and a recovery plan that hold.

Security · Core · 12 lessons · about 165 minutes · https://devdump.katkode.com/courses/ransomware-defense-recovery

Why it matters: The top threat in every IR and insurance report; IR postings (47%); the existing track spreads it over one IR lesson and one malware-economy lesson. Colonial Pipeline dropped as a case (already in soc-alert-triage).

Prerequisites: [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md), [Active Directory and Kerberos attacks](https://devdump.katkode.com/courses/active-directory-attacks.md)

## What you will learn

- Explain how RaaS cores, affiliates and access brokers split the money, and why payment rates drive attack volume
- Map each extortion lever (encryption, leak, DDoS, customer contact) to the defence that neutralises it
- Trace a ransomware intrusion from edge device or stolen login to AD, backups and ESXi, with the evidence each step leaves
- Choose controls that break real paths, including MFA gaps, Citrix Bleed sessions and the ESX Admins flaw
- Design backups that survive an attacker holding Domain Admin, using separate credentials and immutable storage
- Weigh a ransom decision: decryptor failures, proof-of-life tests, unverifiable deletion and sanctions
- Sequence a recovery: clean network, independent backups, identity restored in isolation, tooling, then business priorities

## Lesson 1: A crime with a supply chain: the roles and the money

**Ransomware** (ransom plus software) is malware that makes data or systems unusable until the victim pays. The malware course showed that loaders, access brokers and ransomware-as-a-service (RaaS) split one attack between several businesses. This course follows that business from the first stolen login to the last restored server, and asks at every step: what does the attacker need, and where can a defender take it away?

A tiny example with round, illustrative numbers. A broker sells a VPN login to an affiliate. The affiliate spends a week inside, steals data, encrypts the servers and demands USD 2 million. The victim pays USD 1 million after negotiation. Inside the crime group, most of that money goes to the affiliate who did the intrusion, a smaller cut to the people who wrote the ransomware and run the leak site, and some is spent on laundering. Every one of those people is in it for the money, so the business only works while enough victims pay.

The roles you will meet in advisories:

- **RaaS operator** (the core): writes and updates the encryptor, runs the payment and chat portal and the leak site. CISA (the US Cybersecurity and Infrastructure Security Agency) describes the model as selling access to the ransomware "in exchange for upfront payment, subscription fees, a cut of profits, or a combination".
- **Affiliate**: breaks in, moves through the network, steals data, deploys the encryptor.
- **Initial access broker** (IAB): sells a way in (stolen VPN logins, a foothold from a loader infection).
- **Negotiator on the criminal side**: talks to victims through a chat portal on Tor (an anonymity network that hides where a server is), Tox (an encrypted messenger) or email, per CISA's ALPHV advisory.
- **Launderers**: turn cryptocurrency into usable money. US court documents describe the REvil affiliate Yaroslav Vasinskyi laundering proceeds through crypto exchanges and mixing services.

**How the money is split.** Brian Krebs, an investigative security journalist, reported that BlackCat (also called ALPHV) affiliates earned commissions from 60 to 90 percent of each ransom, and that after a law enforcement disruption in December 2023 BlackCat raised the affiliate share to as much as 90 percent. Affiliates are the scarce skill; the core competes for them.

Trust is the weak point: the affiliate does the risky work and must believe it will be paid. CISA's LockBit advisory lists how LockBit attracted affiliates, including "allowing affiliates to receive ransom payments before sending a cut to the core group", in contrast to groups that pay themselves first.

Not every crew used commissions. CISA's 2021 Conti advisory says Conti developers likely paid deployers **a wage** rather than a percentage, and the member who leaked Conti's playbook said a Conti "pentester" earned about USD 1,500, according to Cisco Talos (Cisco's threat intelligence team).

**Animation: Where one ransom payment goes (illustrative split)**
1. The broker sells a way in and is paid whether or not anyone later pays a ransom. That makes stolen logins a steady product.
2. The core supplies the encryptor, the negotiation portal and the leak site. The affiliate does the hands-on intrusion and extortion.
3. Only a paying victim puts money into the system. Krebs reported BlackCat affiliates kept 60 to 90 percent; the core keeps the rest.
4. Cashing out needs exchanges and mixers, which is where sanctions and seizures bite. Every arrow is a dependency a defender or police force can break.

Why does the defender care about the split? Because it shows what drives volume: the expected income of an affiliate per intrusion. The script below uses illustrative prices and two sourced rates: an affiliate share inside Krebs's 60 to 90 percent range, and a payment rate of 28 percent, then a record low, which Coveware (an incident response firm that negotiates and tracks ransom cases, now part of Veeam) reported for the first quarter of 2024. Coveware's numbers come only from its own cases.

```
# One affiliate's month, with illustrative numbers.
# Commission range 60-90% for the affiliate (Krebs on BlackCat, 2024);
# payment rate 28% (Coveware, Q1 2024 record low at the time).
attacks = 10
pay_rate = 0.28
avg_payment = 400_000          # illustrative, USD
affiliate_share = 0.80         # inside the 60-90% range
iab_price = 5_000              # illustrative price per bought access, USD

paid = attacks * pay_rate
revenue = paid * avg_payment
affiliate = revenue * affiliate_share
core = revenue - affiliate
costs = attacks * iab_price
print(f"expected paying victims: {paid:.1f}")
print(f"ransom revenue:  USD {revenue:>12,.0f}")
print(f"RaaS core cut:   USD {core:>12,.0f}")
print(f"affiliate gross: USD {affiliate:>12,.0f}")
print(f"affiliate net:   USD {affiliate - costs:>12,.0f}")
for rate in (0.28, 0.15, 0.05):
    net = attacks * rate * avg_payment * affiliate_share - costs
    print(f"pay rate {rate:4.0%}: affiliate net USD {net:>12,.0f}")

# output:
# expected paying victims: 2.8
# ransom revenue:  USD    1,120,000
# RaaS core cut:   USD      224,000
# affiliate gross: USD      896,000
# affiliate net:   USD      846,000
# pay rate  28%: affiliate net USD      846,000
# pay rate  15%: affiliate net USD      430,000
# pay rate   5%: affiliate net USD      110,000
```
*Illustrative prices, sourced rates. The broker is paid on every attack; the affiliate only on paying victims.*

> **key:** Ransomware is a business whose only income is victims who pay. Every victim who can restore without paying lowers the expected value of the next intrusion, and every payment funds it.

**Quiz:** Why did LockBit advertise that its affiliates receive the ransom first and then send the core its cut?
A. It reduced the affiliate's risk of being cheated by the core, which helped recruit affiliates
B. It let LockBit avoid sanctions because the core never touched the money
C. It was required by the cryptocurrency exchanges the group used
D. It made the payment untraceable for law enforcement

*Answer:* A. It reduced the affiliate's risk of being cheated by the core, which helped recruit affiliates. CISA lists it among LockBit's ways to attract affiliates, in contrast to groups that pay themselves first. Affiliates carry the risk of the intrusion and fear not being paid; who holds the money first decides who can cheat whom. It does not affect sanctions or traceability.

**Quiz:** In the script, the payment rate falls from 28% to 5% while prices stay the same. What happens to the access broker's income per sale?
A. It falls by the same proportion as the affiliate's
B. It rises, because affiliates must buy more accesses
C. It does not change, because the broker is paid per access sold, not per ransom
D. It drops to zero

*Answer:* C. It does not change, because the broker is paid per access sold, not per ransom. The broker's fee is paid up front for each access, whatever happens later. That is why access selling stays attractive even when payment rates fall, and why cutting off stolen logins (MFA, patched edge devices) matters independently of ransom policy. More purchases could raise total broker revenue, but the price per sale in the model is unchanged.

## Lesson 2: Trust among thieves: exit scams, takedowns and a fragmented market

A criminal business cannot sue a partner who cheats. That makes trust its most fragile asset, and the last few years show it breaking.

A tiny example from March 2024. Krebs reported that on 1 March a cryptocurrency address researchers had linked to BlackCat received about USD 22 million. Two days later a BlackCat affiliate calling themselves "Notchy" complained on RAMP, a Russian-language ransomware forum, that the core had kept the payment and suspended their account, and added that the victim's data was "still with us". BlackCat then shut down and posted a seizure notice that researchers said was copied from the FBI's December notice. Fabian Wosar of the security firm Emsisoft called it an **exit scam**: the operators disappear with money owed to affiliates. The victim was Change Healthcare, the case in lesson 6.

Coveware's [report for the first quarter of 2024](https://coveware.com/2024/04/raas-devs-hurt-their-credibility-by-cheating-affiliates-in-q1-2024/) lists the damage. LockBit let a payment dispute with an affiliate (estimated in the low seven figures) spill onto the forums; BlackCat vanished; Coveware wrote that both "caused a mass diaspora of ransomware affiliates". It also recalled that REvil had cheated its affiliates in 2021.

Law enforcement added pressure. The malware course covered Operation Cronos, the February 2024 takeover of LockBit's infrastructure. On 7 May 2024 the US Treasury named and **sanctioned** Dmitry Khoroshev as a leader of LockBit; sanctions make paying a designated person a legal problem for the payer (lesson 11).

By [May 2025](https://coveware.com/2025/05/the-organizational-structure-of-ransomware-threat-actor-groups-is-evolving-before-our-eyes/) Coveware described the RaaS model as "irreversibly tarnished" and the market as dominated by lone operators, newer brands and a few survivors. It added that decryption tools "are worse than they've ever been" and that sanctions and loss of anonymity weigh on criminals' decisions.

**Animation: Share of Coveware cases held by the top five groups**
1. Q1 2024: Akira 21%, Black Basta 9%, LockBit 3.0 9%, Medusa 6%, Phobos 6% (BlackCat tied at 6%). One brand still held a fifth of Coveware's cases.
2. Q3 2026: The Gentlemen 6%, Lone Wolf (unaffiliated actors) 6%, Inc Ransom 5%, FulcrumSec 4%, Qilin 4% (ShinyHunters tied). No group dominates; Coveware calls name-tracking "a losing strategy".

The market also changed what it sells. Coveware's report for the third quarter of 2026 says ransomware is "increasingly shedding the ware" in favour of **pure data extortion**: steal data from cloud and SaaS (software as a service) apps and threaten to publish it, with no encryption at all. In its cases that quarter, data exfiltration appeared in 71 percent and operational impact (encryption or service interruption) in 50 percent. Nearly 80 percent of data-only extortions ended without payment, and Coveware's [report for the second quarter of 2026](https://coveware.com/2026/07/adverse-cyber-extortions-are-more-common-than-commonly-advised/) put the data-only payment rate at a historically low 15 percent.

Two lessons for defenders follow. Brands come and go, but the people and their methods move with them, so detections should target techniques, not names. And because stolen data cannot be un-stolen, the realistic goal is to make the encryption threat irrelevant (backups, recovery) and the theft hard and noisy (egress controls, detection).

**Predict:** An affiliate who worked for BlackCat moves to a new brand after the exit scam. What changes for the defenders who will meet them next?

*Answer:* Very little that matters. The person brings the same entry methods, tools and habits; only the encryptor, ransom note and leak site change. Detections built on behaviours (remote access tools appearing, AD enumeration, bulk uploads to cloud storage, backup tampering) still fire; detections built on one brand's file hashes do not.

There is a second effect: data stolen under the old brand can resurface. Coveware reported Hive victims who had paid later saw their data on the leak site of Hunters International (a rebrand of Hive), and Change Healthcare was extorted again in April 2024 (lesson 6).

> **warn:** "The group promised to delete the data" is not evidence. LockBit kept data of victims who paid (found in Operation Cronos), BlackCat cheated its own affiliate, and leaked chats from other groups named victims who had paid for silence. Plan as if stolen data will eventually be published.

**Quiz:** Coveware reports that by Q3 2026 no group held more than 6% of its cases. What is the best practical response for a detection team?
A. Write rules for the top six group names each quarter
B. Focus detections on techniques that recur across groups, such as remote access tools, AD enumeration and bulk exfiltration
C. Stop monitoring for ransomware, since the market is collapsing
D. Rely on file hashes of each new encryptor

*Answer:* B. Focus detections on techniques that recur across groups, such as remote access tools, AD enumeration and bulk exfiltration. Affiliates move between brands and many work alone, so names and hashes churn faster than rules can follow. Techniques recur because the job (get in, get admin, steal, encrypt) does not change. The market fragmenting does not mean attacks stopped.

**Quiz:** In March 2024 BlackCat posted a law enforcement seizure notice that researchers said was copied from the FBI's December notice, days after a USD 22 million payment arrived. What was the most likely purpose?
A. To comply with a court order after a second FBI raid
B. To disappear with the affiliate's share while blaming the police: an exit scam
C. To warn victims that payments were no longer safe
D. To raise the affiliate share to 90 percent

*Answer:* B. To disappear with the affiliate's share while blaming the police: an exit scam. Krebs reported the affiliate Notchy complaining that BlackCat kept the payment and suspended their account, and Fabian Wosar of Emsisoft called it an exit scam. The FBI did not claim a new seizure. The affiliate kept the data, which is why trust collapsing among criminals is also a risk for victims.

## Lesson 3: Extortion layers: encryption, theft, leak sites and pressure

Each extra pressure lever exists because victims learned to resist the previous one. Early ransomware had one lever: encrypted files. Companies with good backups restored and refused, so crews added a second lever: steal the data first and threaten to publish it. CISA's #StopRansomware Guide calls the combination **double extortion** and notes that some actors skip encryption entirely and extort with stolen data alone.

Tiny example: a law firm restores every server from backup in two days. Encryption has failed as a lever. But the attacker posts a sample of client files on a leak site with a countdown timer. The firm's problem is now confidentiality, regulation and client trust, which no backup can fix.

[Trend Micro researchers](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/ransomware-double-extortion-and-beyond-revil-clop-and-conti) describe further levels, and the labels are not standardised:

- **Triple extortion**: add a DDoS (distributed denial of service: flooding a site with traffic so it goes offline) during negotiation. Trend Micro says SunCrypt and RagnarLocker operators did this first, in the second half of 2020, and Avaddon followed.
- **Quadruple extortion** in Trend Micro's terms: contact the victim's customers, partners and journalists directly. Trend Micro reported DarkSide combining DDoS with calls to customers from designated call centres.
- Some sources call customer contact the third lever. Ask what the lever is, not what number it has.

CISA's ALPHV advisory adds a softer pressure: affiliates offering victims "vulnerability reports" and "security recommendations" on how they broke in, as an incentive to pay.

**Data leak sites (DLS).** A leak site is a website, usually reachable only through Tor (an anonymity network that hides where a server is), where a group lists victims and publishes stolen files. It serves as advertising and as a threat.

CISA's LockBit advisory warns analysts how to read them:

- LockBit named only victims who refused to pay, so a leak site shows a **portion** of victims.
- Publication can come **months** after the attack, so the date is not the attack date.
- Up to the first quarter of 2023, 1,653 alleged victims had appeared on LockBit's leak sites.

A leak site listing is also an alarm for third parties: suppliers and customers of a listed company check whether their data was in it.

**Animation: Which defence neutralises which lever (1 = neutralises)**
1. Rows are levers, columns defences: tested backups, egress control, DDoS protection, a comms plan. Each lever attacks a different property (availability, confidentiality, reachability, reputation).
2. Backups only answer encryption. A company that can restore everything still faces the theft, which is why crews steal first.
3. Stolen data can only be prevented, not recovered: egress control and detection must catch it before it leaves. Afterwards only legal and communication work remains.
4. Pressure on customers and the press is answered by telling them first, from a prepared plan, so the attacker's message is not the first they hear.

In practice the matrix means four separate workstreams in an incident, each with an owner:

1. **Restore** (IT): backups and rebuild, lessons 10 and 12.
2. **Scope the theft** (forensics): what left, from which systems, using egress logs and the attacker's tools. This also drives breach notification, which the incident response course covered.
3. **Keep services reachable** (network team): a DDoS protection provider on contract before it is needed.
4. **Communicate** (legal and communications): customers, regulators, staff, with facts checked by the investigation.

> **key:** Backups defeat encryption only. Stolen data is lost the moment it leaves, so treat exfiltration detection as part of ransomware defence, and prepare the communication that answers a leak-site post before one appears.

**Quiz:** A company restores everything from immutable backups within a day and refuses to pay. Which extortion lever is still fully in the attacker's hands?
A. Encryption
B. None: restoring ends the extortion
C. Publishing the stolen data
D. Deleting the backups

*Answer:* C. Publishing the stolen data. Restoring answers availability only. The data copied out before encryption is still with the attacker, and backups do nothing for confidentiality. Deleting the backups is not possible here (they were immutable), and encryption has already been neutralised.

**Quiz:** An analyst counts victims on a group's leak site to estimate how many organisations it attacked last month. Why is this estimate unreliable?
A. Groups like LockBit list only victims who refused to pay, and publication can lag the attack by months
B. Leak sites list victims only after payment
C. Leak sites are always fake
D. Leak sites only list victims outside the US

*Answer:* A. Groups like LockBit list only victims who refused to pay, and publication can lag the attack by months. CISA's LockBit advisory says leak sites show only the portion of victims who did not pay, and that publication dates can be months after the attack. Leak sites are real evidence, just incomplete and delayed.

## Lesson 4: The way in: brokers, stolen logins and edge devices

Most ransomware intrusions start with something that looks like a normal login. Coveware's Q3 2026 report ranks the entry routes it saw: phishing and social engineering about 29 percent, remote access compromise 22 to 23 percent, compromised credentials 14 to 15 percent, and exploited software appliances and edge devices 11 to 12 percent.

Tiny example: a contractor's VPN password was captured months ago by infostealer malware on a home PC and sold. Today someone logs in with it from a rented server. The VPN asks for nothing else. To the firewall this is a contractor starting work; to the attacker it is a foothold bought for a small fee. The malware course introduced **initial access brokers**; this lesson is about the doors they sell.

**Edge devices** are the systems at the boundary between the internet and the internal network: VPN (virtual private network) gateways, remote desktop portals such as Citrix gateways, firewalls. They are attractive for three reasons: they must be reachable from the internet, they handle logins so they see credentials and sessions, and they often run vendor firmware where defenders cannot install EDR (endpoint detection and response) agents.

Real routes from CISA advisories:

- **Akira** (AA24-109A, updated November 2025): access through VPNs without MFA (multi-factor authentication), mostly via known flaws in Cisco devices such as CVE-2020-3259, and SonicWall CVE-2024-40766; sometimes through compromised VPN credentials, "potentially by using initial access brokers", or brute force.
- **Change Healthcare** (lesson 6): a stolen password on a Citrix remote access portal that had no MFA.
- **ALPHV affiliates** (AA23-353A): posing as IT or help desk staff on the phone or by SMS to obtain credentials, the help-desk trick the authentication course showed with Scattered Spider.

**Citrix Bleed: when MFA is not enough.** CVE-2023-4966 in Citrix NetScaler ADC and Gateway appliances let an attacker read memory that contained valid session cookies. CISA's advisory AA23-325A, written with input from Boeing, says LockBit 3.0 affiliates used it to "bypass password requirements and multifactor authentication" by taking over legitimate sessions.

The lesson is about what a patch does. A patch stops **new** leaks; it does not invalidate cookies **already** stolen. [Tenable's write-up](https://www.tenable.com/blog/cve-2023-4966-citrixbleed-invalidate-sessions-to-prevent-compromise) quotes Citrix's own instruction to remove "any active or persistent sessions" after patching, with commands such as `kill aaa session -all`, and CISA's advisory suggests rotating credentials for identities that used the appliance.

**Animation: Four doors into one network**
1. Percentages are the share of Coveware cases in Q3 2026 by entry route. Three of the four doors are identity problems, not software bugs.
2. Stolen password, no MFA: the Change Healthcare and Akira pattern. MFA on every remote access path closes this door.
3. Edge exploit: an unpatched appliance or a leaked session cookie (Citrix Bleed) skips both password and MFA. Patching plus killing sessions closes it.
4. Help desk social engineering: the caller gets a new MFA factor registered. Strong caller verification closes it; MFA alone does not.

Which controls close which door? Encode the routes and the controls each needs, then check combinations. A route is closed only when **all** the controls it requires are present: Citrix Bleed needs both the patch and the session kill.

```
# Which controls break which real entry route? (from CISA advisories)
routes = {
    "stolen password, VPN/Citrix without MFA": {"mfa"},
    "Citrix Bleed: stolen session cookie":     {"patch_kev", "kill_sessions"},
    "help desk resets MFA for caller":         {"helpdesk_verify"},
    "unpatched VPN appliance (Akira, Cisco)":  {"patch_kev"},
}
def breaks(route_needs, controls):
    # a route is closed only if ALL of the controls it needs are in place
    return route_needs <= controls

for deployed in [{"mfa"}, {"mfa", "patch_kev"},
                 {"mfa", "patch_kev", "kill_sessions", "helpdesk_verify"}]:
    still_open = [r for r, need in routes.items() if not breaks(need, deployed)]
    print(sorted(deployed))
    for r in still_open or ["(none of these four)"]:
        print("   open:", r)

# output:
# ['mfa']
#    open: Citrix Bleed: stolen session cookie
#    open: help desk resets MFA for caller
#    open: unpatched VPN appliance (Akira, Cisco)
# ['mfa', 'patch_kev']
#    open: Citrix Bleed: stolen session cookie
#    open: help desk resets MFA for caller
# ['helpdesk_verify', 'kill_sessions', 'mfa', 'patch_kev']
#    open: (none of these four)
```
*A simplified model of four real routes. Each control closes some doors; none closes all of them alone.*

**Patch the doors the criminals already use first.** CISA's [KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (Known Exploited Vulnerabilities: flaws CISA has evidence are exploited in the wild) has a field `knownRansomwareCampaignUse`. In the copy downloaded on 13 November 2026 it was "Known" for 361 of 1,781 entries. Matching your internet-facing inventory against it gives an evidence-based first patch list. The script below reads the real feed.

```
import json

# CISA KEV feed, saved from cisa.gov (fields as published)
kev = json.load(open("known_exploited_vulnerabilities.json"))["vulnerabilities"]
by_cve = {v["cveID"]: v for v in kev}

# Our edge and Tier 0 inventory and the CVEs the scanner says are unpatched
edge = {
    "vpn-gw-1 (Cisco ASA)":         ["CVE-2020-3259"],
    "citrix-portal (NetScaler)":    ["CVE-2023-4966"],
    "fw-branch (SonicWall)":        ["CVE-2024-40766"],
    "backup-srv (Veeam B&R)":       ["CVE-2024-40711"],
    "esxi-07 (ESXi 7.0, SLP on)":  ["CVE-2021-21974"],
}
for host, cves in edge.items():
    for c in cves:
        v = by_cve.get(c)
        if not v:
            print(f"{host:28} {c}  not in KEV: normal patch queue")
            continue
        flag = "RANSOMWARE" if v["knownRansomwareCampaignUse"] == "Known" else "kev"
        print(f"{host:28} {c}  {flag:10} added {v['dateAdded']}")

# output:
# vpn-gw-1 (Cisco ASA)         CVE-2020-3259  RANSOMWARE added 2024-02-15
# citrix-portal (NetScaler)    CVE-2023-4966  RANSOMWARE added 2023-10-18
# fw-branch (SonicWall)        CVE-2024-40766  RANSOMWARE added 2024-09-09
# backup-srv (Veeam B&R)       CVE-2024-40711  RANSOMWARE added 2024-10-17
# esxi-07 (ESXi 7.0, SLP on)   CVE-2021-21974  not in KEV: normal patch queue
```
*The feed is cisa.gov's known_exploited_vulnerabilities.json. The inventory is synthetic.*

**Predict:** Look at the last line of the output: an internet-reachable ESXi host is sent to the normal patch queue because its CVE is not in KEV. Is that the right decision?

*Answer:* No. KEV lists what CISA has confirmed, not everything that is exploited. CISA's ESXiArgs advisory (February 2023) says actors compromised over 3,800 ESXi servers, likely through known vulnerabilities in unpatched or out-of-date ESXi, and told owners to patch, disable the SLP service (Service Location Protocol) and make sure the hypervisor is **not exposed to the internet**.

The real finding is the exposure itself: a hypervisor management interface should never be reachable from the internet. KEV is a floor for prioritising, not a ceiling.

> **warn:** MFA is necessary and not sufficient. Session theft (Citrix Bleed), help desk resets and unpatched appliances all walk past a password-plus-code login. Close each door with the control that fits it, and verify by testing, not by policy.

**Quiz:** You patch your NetScaler gateway for Citrix Bleed on the day the fix ships. Why might an attacker still log in tomorrow without a password or MFA?
A. The patch takes 24 hours to activate
B. Session cookies stolen before the patch remain valid until the sessions are killed
C. Patching resets MFA enrolments
D. The gateway falls back to NTLM after patching

*Answer:* B. Session cookies stolen before the patch remain valid until the sessions are killed. The flaw leaked session cookies from memory. Patching stops new leaks but does not end sessions created before it. Citrix told customers to remove all active and persistent sessions after updating, and CISA suggests rotating credentials of users who came through the appliance.

**Quiz:** A help desk agent resets MFA for a caller who knows the employee's name, ID and manager. Which control from the script closes this route?
A. MFA everywhere
B. Patching KEV vulnerabilities
C. Killing VPN sessions
D. Strong caller verification at the help desk

*Answer:* D. Strong caller verification at the help desk. The route does not attack the login technology; it asks a person to issue a new factor. Only a verification process that an attacker with public or stolen facts cannot pass (for example a call-back to a number on file, or approval by the manager) closes it.

## Lesson 5: Inside: from one login to Domain Admin to the hypervisor

Getting in is the start. Before an affiliate can demand a ransom, they need four things: control of identity (usually Active Directory domain admin), a copy of valuable data, a way to stop recovery (backups), and a way to encrypt a lot very quickly. The time this takes is the defender's window: at Change Healthcare it was nine days between the stolen login and the ransomware. It can be far shorter: CISA reports Akira affiliates who exfiltrated data just over two hours after getting in.

Tiny example, as CISA's advisories describe the pattern: day 1, a VPN login; day 2, AD enumeration and a remote access tool installed for persistence; day 4, a domain admin's credentials; day 6, data copied to cloud storage; day 8, backup consoles and the virtualisation platform; day 9, encryption of the hypervisors at night.

The stages, with ATT&CK technique IDs (MITRE ATT&CK: Adversarial Tactics, Techniques and Common Knowledge, from the logging course):

- **Discovery**: `net` commands, AdFind (an AD query tool) and BloodHound to map AD and find admins (Conti playbook per Talos; LockBit tool list per CISA).
- **Credential access**: Kerberoasting (Conti, per CISA), copying NTDS.dit (the AD database) and the SYSTEM registry hive to extract every hash (Akira), dumping LSASS memory with ProcDump, a Sysinternals dump tool (LockBit). The AD course covered these.
- **Persistence**: legitimate remote access tools such as AnyDesk, ScreenConnect or LogMeIn (T1219 Remote Access Tools), which blend in with IT support.
- **Exfiltration**: Rclone, "a command-line program to manage files on cloud storage" (its own description), or MEGA sync, uploading to cloud storage (T1567.002).
- **Backups**: Akira exploited Veeam Backup & Replication (CVE-2024-40711) and used scripts to pull stored credentials from it.
- **Impact**: stop recovery (T1490 Inhibit System Recovery), then encrypt (T1486 Data Encrypted for Impact).

**Animation: A composite intrusion, day by day (simplified, from CISA advisories)**
1. Day 0 to 1: a VPN login with a bought password. Nothing has been broken yet; this looks like a user.
2. Days 1 to 4: AD discovery and a remote access tool for persistence, then credential theft up to domain admin. Detection here costs the least.
3. Days 5 to 7: data is uploaded to cloud storage. Once this finishes, the second extortion lever exists whatever happens next.
4. Days 7 to 9: backup console and hypervisor admin. With both, one night of encryption takes down every virtual machine and the means to restore them.

**Why hypervisors.** ESXi (VMware Elastic Sky X Integrated, as CISA's advisories expand it) is a **bare-metal hypervisor**: installed directly on a physical server, it runs many virtual machines (VMs). Microsoft explains the appeal: encrypting the ESXi file system gives "one-click mass encryption" of every hosted VM. Microsoft Incident Response engagements involving ESXi had more than doubled in three years, and CISA dates LockBit's Linux-ESXi encryptor to October 2021.

**CVE-2024-37085, ESX Admins.** Microsoft saw ransomware operators create a domain group named "ESX Admins" and add their own account to it. AD-joined ESXi hosts gave full admin rights to members of a domain group with that **name**, did not check the group existed when the host joined, and matched it by name rather than by SID (the unique security identifier the Windows course showed Windows really checks). Any domain user who could create a group could become hypervisor admin. VMware fixed it in ESXi 8.0 Update 3, but Broadcom planned no patch for ESXi 7.0 (VMSA-2024-0013), so there the setting below is the fix. Microsoft also advised changing the setting `Config.HostAgent.plugins.hostsvc.esxAdminsGroupAutoAdd` and alerting on the group name.

```
Import-Module ActiveDirectory

# Does a group named 'ESX Admins' exist, when was it made, who is in it?
Get-ADGroup -Filter "Name -eq 'ESX Admins'" -Properties whenCreated, whenChanged |
  Select-Object Name, SID, whenCreated, whenChanged

Get-ADGroupMember -Identity 'ESX Admins' -Recursive |
  Select-Object SamAccountName, objectClass

# Groups created in the last 14 days (intruders add groups and accounts)
Get-ADGroup -Filter * -Properties whenCreated |
  Where-Object whenCreated -gt (Get-Date).AddDays(-14) |
  Select-Object Name, whenCreated
```
*Read-only checks for a domain with ESXi hosts. A new or unexpected ESX Admins group is an alert, not a curiosity. Microsoft Defender also raises 'Suspicious modifications to ESX Admins group'. No such group means the second command errors, which is the good outcome.*

> **key:** Three systems decide whether an affiliate can hold you to ransom: identity (AD), backups and the virtualisation platform. Treat all three as Tier 0, the top tier from the AD course: separate admin accounts, separate authentication, no path from ordinary domain accounts.

**Quiz:** Why did CVE-2024-37085 let any domain user who could create groups become an ESXi administrator?
A. ESXi stored the root password in AD
B. Domain users are local admins on ESXi by default
C. ESXi trusted a group by its name, so a newly created group called ESX Admins was given full admin rights
D. The group's SID was hard-coded in ESXi

*Answer:* C. ESXi trusted a group by its name, so a newly created group called ESX Admins was given full admin rights. Microsoft found that domain-joined ESXi granted full admin to members of a group named ESX Admins, without checking that the group existed beforehand and matching it by name, not SID. Creating the group with that name was enough.

**Quiz:** In the composite timeline, which stage gives the attacker the second extortion lever even if the defenders stop everything after it?
A. The VPN login
B. The upload of data to cloud storage
C. AD discovery
D. Hypervisor encryption

*Answer:* B. The upload of data to cloud storage. Once data has left, the threat to publish exists regardless of whether encryption ever happens. That is why exfiltration detection (unusual uploads, tools like Rclone) belongs in ransomware defence.

## Lesson 6: Case: Change Healthcare and ALPHV, February 2024

**Change Healthcare** is part of Optum, a UnitedHealth Group business, and in the words of UnitedHealth's CEO, Andrew Witty, it lets "information, claims and payments" flow between doctors, pharmacists, health plans and governments. When it stopped, Witty said, pharmacists had to submit claims manually and some rural practices struggled to make payroll.

Witty's written testimony to the US Senate Finance Committee on 1 May 2024 gives the company's account. On 12 February 2024, "criminals used compromised credentials to remotely access a Change Healthcare Citrix portal, an application used to enable remote access to desktops. The portal did not have multi-factor authentication." The attackers moved laterally, exfiltrated data, and deployed ransomware nine days later, on the morning of 21 February. The group calling itself ALPHV or BlackCat claimed it.

```
from datetime import date
d0 = date(2024, 2, 12)                      # Citrix login, no MFA
events = {
    "ransomware deployed":            date(2024, 2, 21),
    "USD 22M to ALPHV wallet":        date(2024, 3, 1),
    "affiliate complains on RAMP":    date(2024, 3, 3),
    "99% of pharmacies processing":   date(2024, 3, 7),
    "RansomHub extortion reported":   date(2024, 4, 8),
    "payments at about 86%":          date(2024, 5, 1),
}
for what, d in events.items():
    print(f"day {(d - d0).days:3}  {d}  {what}")

# output:
# day   9  2024-02-21  ransomware deployed
# day  18  2024-03-01  USD 22M to ALPHV wallet
# day  20  2024-03-03  affiliate complains on RAMP
# day  24  2024-03-07  99% of pharmacies processing
# day  56  2024-04-08  RansomHub extortion reported
# day  79  2024-05-01  payments at about 86%
```
*Dates from Witty's testimony, Krebs (1 and 3 March) and The Register (8 April).*

**Containment first, entry point unknown.** Witty testified that, "not knowing the entry point of the attack at the time", the company "immediately severed connectivity with Change's data centers", accepting severe disruption to stop spread, and contacted the FBI within hours. The containment trade-offs from the incident response course, at national scale.

**Rebuild, not clean.** Teams from Mandiant, Palo Alto Networks, Google, Microsoft, Cisco, Amazon and others rebuilt the environment "from the ground up": they "replaced thousands of laptops, rotated credentials, rebuilt Change Healthcare's data center network and core services, and added new server capacity", delivering a new environment "in just weeks".

**Restore by patient impact.** Restoration was prioritised on "pharmacy, provider payments and claims". By 7 March, 99 percent of pre-incident pharmacies could process claims; at the hearing, payment processing was at about 86 percent. UnitedHealth had advanced over USD 6.5 billion in accelerated payments and interest-free loans to providers by 26 April.

**Animation: Change Healthcare, days from the stolen login**
1. Days 0 to 9: inside through a Citrix portal without MFA, lateral movement and exfiltration. Nobody noticed in time.
2. Day 9: ransomware runs. Change cuts its data centres off and calls the FBI. Then a rebuild from the ground up, pharmacy first.
3. Day 18: about USD 22 million reaches an ALPHV wallet (Krebs). Day 20: the affiliate says ALPHV kept it all, and still holds the data.
4. Day 56: a second group, RansomHub, claims 4 TB of the same data and demands payment. Restoration continues; payments near 86% by day 79.

**The payment did not buy the data back.** Witty testified that "the decision to pay a ransom was mine". Krebs reported the roughly USD 22 million payment, which ALPHV kept from its affiliate while the affiliate kept the data (lesson 2). On 8 April 2024 The Register reported that a newer group, **RansomHub**, claimed 4 TB of Change Healthcare data, probably from the February attack, and demanded payment within 12 days or it would sell it. [UnitedHealth said](https://www.unitedhealthgroup.com/newsroom/2024/2024-04-22-uhg-updates-on-change-healthcare-cyberattack.html) 22 screenshots allegedly from the files were posted for about a week.

**The scale.** In January 2025 UnitedHealth put the number of people affected at about 190 million, and it had spent USD 3.1 billion responding to the attack in 2024 (Healthcare Dive). On 31 July 2025 Change Healthcare told the Office for Civil Rights of HHS (the US health department) the final count was about 192.7 million (as [reported by CyberInsider](https://cyberinsider.com/change-healthcare-revises-breach-impact-to-192-7-million-individuals/)).

> **warn:** One remote access portal without MFA, at one subsidiary, gave a criminal nine quiet days. Inventory every remote access path (VPNs, Citrix, RDP gateways, vendor portals, acquired companies' systems) and enforce MFA on all of them, then test that it is enforced.

**Predict:** Change Healthcare paid about USD 22 million. Name two reasons the payment did not end the data threat.

*Answer:* 1. **The payment went to the wrong party.** The core kept the money and the affiliate who held the data was not paid, so the affiliate had every reason to sell or reuse it, which matches RansomHub's April demand.
2. **Deletion cannot be verified.** Even when criminals honour a deal, a copy can survive with another member or partner. Operation Cronos found LockBit kept data of victims who paid.

The notification duty also remained: the data had left, so about 190 million people had to be told, payment or not.

**Quiz:** Witty testified the company cut connectivity to its data centres before knowing how the attackers got in. What is the main justification?
A. Without knowing the entry point or spread, isolating everything was the surest way to stop the malware reaching other parts of the health system
B. It preserved evidence on the encrypted servers
C. It forced the attackers to lower the ransom
D. It is required by HIPAA (the US Health Insurance Portability and Accountability Act)

*Answer:* A. Without knowing the entry point or spread, isolating everything was the surest way to stop the malware reaching other parts of the health system. Witty said the cut was made to eliminate the potential for further infection, and that no spread beyond Change was found. Broad isolation costs availability but buys certainty when scope is unknown, the same reasoning Colonial Pipeline used. It is not mainly about evidence or price.

**Quiz:** Which single control would most directly have blocked the initial access Witty described?
A. Immutable backups
B. A data leak site monitoring service
C. Faster pharmacy restoration
D. MFA on the Citrix remote access portal

*Answer:* D. MFA on the Citrix remote access portal. The entry was a stolen password on a portal that did not require MFA. Backups and monitoring matter for impact and response, but they do not stop the login.

## Lesson 7: Case: Kaseya VSA and REvil, July 2021: one tool, many victims

A **managed service provider** (MSP) runs IT for other companies: patching, backups, monitoring. To do that at scale MSPs use **RMM** software (remote monitoring and management): an agent on every customer machine, controlled from one server, that can run any script as administrator. That is exactly what an attacker wants: one console that commands thousands of machines across hundreds of companies, through a channel everyone trusts.

Kaseya **VSA** (listed in CISA's KEV as Virtual System/Server Administrator) is such a product. Customers ran it either as Kaseya's cloud service or on their own servers ("on-premises").

**What happened.** On Friday 2 July 2021, affiliates of REvil (also called Sodinokibi) attacked internet-facing on-premises VSA servers. Truesec, a security firm whose responders examined victims, published the chain on 6 July:

1. **Authentication bypass** in the page `/dl.asp` (CWE-304, a missing critical step in authentication; CWE, Common Weakness Enumeration, is MITRE's catalogue of bug types).
2. **Unrestricted file upload** (CWE-434), also bypassing request forgery protection (CWE-352), to place files on the server.
3. **Code injection** (CWE-94) to run one of those files on the server.
4. Creating Kaseya **procedures** (VSA's scripted jobs) that copied the ransomware to managed machines and ran it, then removing logs.

One of the bugs, CVE-2021-30116, is a credential disclosure in VSA before version 9.5.7. The Dutch Institute for Vulnerability Disclosure (DIVD), a volunteer group, had already reported these flaws to Kaseya, which was working on a patch. DIVD wrote: "we were beaten by REvil in the final sprint".

The authentication flaw is a classic logic bug worth studying. Truesec's pseudocode shows `dl.asp` comparing the submitted password against several stored values; if one specific comparison matched, login failed, and if **none** matched, the final `else` set login to OK. A request that named a valid agent GUID but carried **no password at all** fell through every check into "allowed". This is **failing open**: the default outcome is permission. Below is a simplified Python model of that shape (not Kaseya's code) and the fail-closed fix.

**Animation: Fail-open: a request with no password**
1. The request carries no password, so password is None.
2. None is not equal to the first expected hash.
3. Nor the second.
4. Nor the stored value, the only branch that denies.
5. Every check failed, so the else branch runs and grants access. The default was 'allow'.
6. Fail-closed version: a missing password is rejected first, and access requires a positive match.

```
import hashlib
h = lambda s: hashlib.sha256(s.encode()).hexdigest()

ROW = {"guid": "840997", "cur": "s3cret", "nxt": "n3xt", "stored": "legacy"}

def login_fail_open(password):          # shape of the flaw Truesec described
    if password == h(ROW["nxt"] + ROW["guid"]):  return True
    elif password == h(ROW["cur"] + ROW["guid"]): return True
    elif password == ROW["stored"]:               return False
    else:                                         return True   # default: allow

def login_fail_closed(password):        # the fix: deny unless a check passes
    if password is None:
        return False
    return password in (h(ROW["nxt"] + ROW["guid"]), h(ROW["cur"] + ROW["guid"]))

for pw in [h("s3cret840997"), "wrong", None]:
    label = "correct" if pw and pw.startswith(h("s3cret840997")[:6]) else repr(pw)
    print(f"{label:9} fail-open={login_fail_open(pw)!s:5} fail-closed={login_fail_closed(pw)}")

# output:
# correct   fail-open=True  fail-closed=True
# 'wrong'   fail-open=True  fail-closed=False
# None      fail-open=True  fail-closed=False
```
*Simplified model of the logic Truesec described. The fix works because the only path to True is a positive match against an expected value; everything else, including no input, is denied.*

**Scale and response.** Kaseya told customers to shut down on-premises VSA servers immediately, because "one of the first things the attacker does is shut off administrative access to the VSA", and took its cloud service offline as a precaution. Kaseya later counted fewer than 60 directly compromised customers, all on-premises, and fewer than 1,500 downstream businesses. DIVD scanned the internet and notified owners: reachable VSA servers fell from over 2,200 to under 140 in 48 hours. Kaseya released the on-premises patch on 11 July (CISA).

On 22 July Kaseya announced it had obtained a **universal decryptor** from "a third party"; Emsisoft confirmed it worked, and Kaseya stated it "did not pay a ransom" directly or indirectly. Yaroslav Vasinskyi, accused of the Kaseya attack, was arrested in Poland in October 2021; in May 2024 a US court sentenced Vasinskyi to 13 years and 7 months ([SecurityWeek](https://www.securityweek.com/ukrainian-revil-ransomware-affiliate-gets-13-years-in-us-prison/)).

> **key:** Any tool that can run code on many machines (RMM, patch management, EDR consoles, software deployment) is Tier 0. Keep it off the internet, behind MFA and a dedicated admin network, and watch it as closely as a domain controller. CISA's MSP guidance adds: MSP accounts out of admin groups, a dedicated VPN for MSP traffic, and the MSP's activity logged into the customer's own monitoring.

**Quiz:** Why did attacking roughly 60 VSA servers affect around 1,500 businesses?
A. REvil used a worm that spread between companies over the internet
B. Many VSA customers were MSPs, and VSA's procedures pushed the ransomware to every machine they managed
C. Kaseya's cloud service was compromised
D. The ransomware spread through shared Wi-Fi

*Answer:* B. Many VSA customers were MSPs, and VSA's procedures pushed the ransomware to every machine they managed. VSA is a remote management tool; its scripted procedures run as admin on managed machines. Compromising an MSP's VSA server reached all of that MSP's customers. Kaseya found no evidence its SaaS service was compromised.

**Quiz:** Which change would fix the fail-open pattern in the model?
A. Add another elif comparing against a third hash
B. Hash the empty password before comparing
C. Make the final else return False and require a positive match to return True
D. Log failed logins

*Answer:* C. Make the final else return False and require a positive match to return True. Fail-closed means that the only way to succeed is to pass a check; everything else, including missing input, is denied. Adding comparisons keeps the permissive default; logging detects but does not prevent.

## Lesson 8: Inside a crew: what the Conti playbook taught defenders

The malware course read Conti's leaked **chat logs** (2022) to see the organisation. A year earlier, a smaller leak showed the **work instructions**. In 2021 a disgruntled Conti affiliate posted the group's training material: a playbook for affiliates and the tools it referenced. Cisco Talos had native speakers translate it in full and published the translation on 2 September 2021.

Talos's main finding is uncomfortable: the instructions were "meticulous and easy to follow", so "some adversaries who are very new to the malware scene could follow this playbook to compromise a major, enterprise network with relatively little experience". Ransomware at scale does not need elite hackers; it needs a manual and access. For a defender, the same manual is a test plan: every step it teaches is a behaviour you can rehearse detecting.

What the playbook and the joint CISA, FBI and NSA (US National Security Agency) advisory AA21-265A (September 2021, over 400 Conti attacks by then) describe:

- **Way in**: spearphishing with attachments that drop loader malware (TrickBot, IcedID) or Cobalt Strike; stolen or weak RDP (Remote Desktop Protocol) credentials; phone calls; fake software promoted through search engine optimisation; other malware networks; vulnerable external assets.


- **Find the admins**: `net` commands and **AdFind** (a free AD query tool) to list users and groups, and even LinkedIn to find people with privileged roles. Talos notes US and EU networks were easier because roles were described in AD comments.
- **Get privileges**: Kerberoasting; the 2017 SMB bugs; PrintNightmare (CVE-2021-34527); Zerologon (CVE-2020-1472), which the playbook explained inside Cobalt Strike.
- **Stay and spread**: Cobalt Strike (a commercial red-team framework; Talos found a cracked version 4.3 in the leak), legitimate RMM and remote desktop software as backdoors, Sysinternals tools and Mimikatz.
- **Blind the defenders**: GMER, marketed as an "anti-rootkit" tool, used to find and stop antivirus.
- **Steal**: Rclone for exfiltration, then encryption and double extortion.

**Animation: Playbook step against where defenders can see it (1 = good signal)**
1. Each step of the manual leaves evidence somewhere. Rows are playbook steps; columns are telemetry: EDR process events, domain controller logs, egress proxy logs, the mail gateway.
2. Domain controller logs catch the identity steps: 4769 with RC4 for Kerberoasting, Netlogon events for Zerologon, the events the AD course mapped.
3. Process creation telemetry (EDR, Sysmon event 1 or Windows event 4688) sees the tools: AdFind, GMER, AnyDesk, Rclone. Talos: GMER is old, so hash matching works.
4. Rclone and RMM tools also show up at the egress: large uploads to cloud storage, new remote-access destinations. Two independent sources for the same step.

Turn the list into a hunt. The script below scans process creation events for tools the playbook names, allows the one host where IT legitimately runs AnyDesk, and escalates a host that shows **several different stages**. One tool alone may be an administrator; discovery plus persistence plus exfiltration on the same server at night is an intrusion.

```
# Hunt process-creation events (Sysmon 1 / 4688) for tools named in
# the Conti playbook and advisory. Events are synthetic.
RULES = {
    "adfind.exe":  ("discovery", "AD enumeration (Talos)"),
    "gmer.exe":    ("defense",   "stops AV (Talos)"),
    "rclone.exe":  ("exfil",     "upload to cloud (CISA)"),
    "anydesk.exe": ("persist",   "RMM as backdoor (CISA)"),
}
events = [
    ("2026-11-02 09:14", "WKS-HR-07",  "outlook.exe"),
    ("2026-11-02 23:41", "SRV-FILE-1", "adfind.exe"),
    ("2026-11-03 00:02", "SRV-FILE-1", "anydesk.exe"),
    ("2026-11-03 02:17", "SRV-FILE-1", "rclone.exe"),
    ("2026-11-03 02:55", "SRV-APP-4",  "gmer.exe"),
    ("2026-11-03 08:30", "WKS-IT-02",  "anydesk.exe"),
]
approved_rmm = {"WKS-IT-02"}       # IT support host allowed to run AnyDesk
hits = {}
for ts, host, image in events:
    if image in RULES and not (image == "anydesk.exe" and host in approved_rmm):
        stage, why = RULES[image]
        hits.setdefault(host, set()).add(stage)
        print(f"{ts}  {host:10} {image:11} {stage:9} {why}")
for host, stages in hits.items():
    verdict = "ESCALATE" if len(stages) >= 2 else "review"
    print(f"{host}: {len(stages)} stage(s), {verdict}")

# output:
# 2026-11-02 23:41  SRV-FILE-1 adfind.exe  discovery AD enumeration (Talos)
# 2026-11-03 00:02  SRV-FILE-1 anydesk.exe persist   RMM as backdoor (CISA)
# 2026-11-03 02:17  SRV-FILE-1 rclone.exe  exfil     upload to cloud (CISA)
# 2026-11-03 02:55  SRV-APP-4  gmer.exe    defense   stops AV (Talos)
# SRV-FILE-1: 3 stage(s), ESCALATE
# SRV-APP-4: 1 stage(s), review
```
*Synthetic events. Matching on file names is easy to evade by renaming; production rules also use hashes, signatures and command-line patterns, as the logging course showed with Sigma.*

> **tip:** Use leaked playbooks and CISA's #StopRansomware advisories as purple-team scripts (the logging course's term for attack and defence teams testing together): in a lab, run the benign equivalent of each step (an AdFind query, an upload to a test bucket) and confirm an alert fires and someone responds.

**Predict:** The leaker said Conti paid its 'pentesters' about USD 1,500, and CISA thought Conti paid deployers a wage rather than a share. What does a wage model suggest about the people running the intrusion?

*Answer:* They are workers following instructions, not necessarily experts. That is why the manual is so detailed, and why the same tools and steps appear again and again across victims. For defenders that is good news: predictable behaviour is detectable behaviour, and a control that breaks one step of the manual (no AdFind on servers, no unapproved RMM, no Rclone through the proxy) breaks it for every operator who follows it.

**Quiz:** Talos suggested monitoring for GMER. Why is this a strong signal?
A. The playbook used it to stop antivirus, it is rarely used legitimately, and since it had not been updated for years its hashes were stable
B. GMER is malware that encrypts files
C. GMER is only available on Linux
D. Every Windows update removes GMER

*Answer:* A. The playbook used it to stop antivirus, it is rarely used legitimately, and since it had not been updated for years its hashes were stable. Talos wrote that GMER, marketed as an anti-rootkit tool, was used to identify and stop security software, and that because it had not been updated in years, hash-based tracking was easy and effective. Its presence on a server is a precursor to ransomware.

**Quiz:** Why does the hunt escalate SRV-FILE-1 but only review SRV-APP-4?
A. SRV-FILE-1 is a file server and those are always critical
B. SRV-FILE-1 shows three different stages of the playbook in a few hours; SRV-APP-4 shows one tool
C. GMER is less dangerous than AdFind
D. SRV-APP-4 is on the allowlist

*Answer:* B. SRV-FILE-1 shows three different stages of the playbook in a few hours; SRV-APP-4 shows one tool. Combining stages raises confidence, as correlation rules in the logging course did: discovery, persistence and exfiltration together form the attack chain. A single tool may be explainable; it is still reviewed, not ignored.

## Lesson 9: Hardening that actually blocks the path

Hardening lists are long; ransomware paths are short. The useful question is: for the path lessons 4 to 8 described, which control breaks which step, and what does the attacker need that we can deny?

A tiny example. Path: stolen VPN password, then AdFind and Kerberoasting to domain admin, then the ESX Admins trick on domain-joined hypervisors, then encryption. MFA on the VPN breaks step 1. Strong service account passwords (or gMSAs from the AD course) break the Kerberoasting step. ESXi hosts that do not take admin rights from AD break step 3. Each one alone is bypassable; together the attacker needs several independent new tricks, and each attempt is a chance to be seen.

**Entry** (CISA's Akira advisory puts the first two at the top of its list):

- Prioritise patching **known exploited vulnerabilities**, starting with internet-facing systems; after token-leak bugs, kill sessions and rotate credentials.
- Enforce **phishing-resistant MFA** (FIDO2 security keys and passkeys from the authentication course) on every remote access path, webmail and VPN included.
- No RDP, hypervisor or backup console reachable from the internet.
- Help desk identity checks that a caller with stolen personal facts cannot pass (Mandiant's guidance, below).

**Privilege** (from the AD course, and CISA's guide): tiered admin accounts, Protected Users for privileged accounts, LAPS, no service accounts with human passwords, quarterly review of accounts, especially RMM and third-party accounts.

**Spread and theft**: segment the network so servers cannot reach each other freely; allow only approved remote access tools; monitor outbound traffic against a baseline (CISA's MSP guidance) and block direct uploads to consumer cloud storage from servers.

**Hypervisors and management planes.** Mandiant's 2025 hardening guidance against UNC3944 (its name for the Scattered Spider cluster) says to:

- isolate and restrict access to ESXi hosts and vCenter (VMware's central management server);
- **unbind** administrative authentication for virtualisation platforms from the central identity provider, using local accounts with randomised per-host root passwords;
- disable or restrict SSH;
- enable **lockdown mode** on all ESXi hosts. Broadcom's knowledge base (Broadcom has owned VMware since November 2023) explains that lockdown mode limits direct access so the host is managed through vCenter; in strict mode even the local console service is stopped, so define exception users or a break-glass procedure first and rehearse managing a host with vCenter down;
- Mandiant's list continues: make VM backups isolated and immutable, and monitor authentication to these platforms.

Microsoft's advice for CVE-2024-37085 adds: patch, and if AD-based admin is not wanted, turn off the ESX Admins auto-add setting and alert on that group name. Send ESXi logs to the SIEM.

```
# Audit hypervisor settings from an inventory export (synthetic hosts).
# Checks follow Mandiant's UNC3944 hardening guidance and Microsoft's
# advice for CVE-2024-37085.
hosts = [
    {"name": "esx-01", "ad_admin_auth": True,  "ssh": True,  "lockdown": "disabled",
     "esxadmins_autoadd": True,  "patched_37085": False, "internet": False},
    {"name": "esx-02", "ad_admin_auth": False, "ssh": False, "lockdown": "normal",
     "esxadmins_autoadd": False, "patched_37085": True,  "internet": False},
    {"name": "esx-07", "ad_admin_auth": False, "ssh": True,  "lockdown": "disabled",
     "esxadmins_autoadd": False, "patched_37085": True,  "internet": True},
]
checks = [
    ("admin login bound to AD",   lambda h: h["ad_admin_auth"]),
    ("SSH enabled",               lambda h: h["ssh"]),
    ("lockdown mode off",         lambda h: h["lockdown"] == "disabled"),
    ("ESX Admins auto-add on",    lambda h: h["esxadmins_autoadd"]),
    ("CVE-2024-37085 unpatched",  lambda h: not h["patched_37085"]),
    ("reachable from internet",   lambda h: h["internet"]),
]
for h in hosts:
    bad = [name for name, test in checks if test(h)]
    print(f"{h['name']}: {len(bad)} finding(s)" + "".join(f"\n    - {b}" for b in bad))

# output:
# esx-01: 5 finding(s)
#     - admin login bound to AD
#     - SSH enabled
#     - lockdown mode off
#     - ESX Admins auto-add on
#     - CVE-2024-37085 unpatched
# esx-02: 0 finding(s)
# esx-07: 3 finding(s)
#     - SSH enabled
#     - lockdown mode off
#     - reachable from internet
```
*Synthetic inventory. In a real estate the values come from vCenter or a configuration management export.*

**Animation: Controls against path steps (1 = breaks that step)**
1. Columns: entry, domain admin, persistence, exfiltration, hypervisor, stopping recovery. Rows: phishing-resistant MFA, patch KEV plus kill sessions, help desk checks, tiering, approved RMM, egress baseline, ESXi off AD, immutable backups.
2. Entry needs three controls for the four doors of lesson 4: patching (with session kills) covers both the appliance bug and Citrix Bleed. Missing any one leaves a door open. No row covers more than two steps.
3. Even if entry and domain admin fall, separating the hypervisor and the backups from AD keeps the last two steps closed: the attack becomes a data theft, not a shutdown.

> **warn:** Joining hypervisors, backup servers and RMM consoles to the production domain feels tidy, but it gives whoever owns AD the keys to everything at once. Separate authentication for these systems is the single design choice that most often decides whether a domain compromise becomes a business-ending outage.

**Quiz:** An organisation enforces MFA on its VPN, but its ESXi hosts take admin rights from AD. An attacker phishes a help desk into resetting an employee's MFA and later becomes domain admin. Which control from the matrix would still stop mass VM encryption?
A. Phishing-resistant MFA on the VPN
B. Egress baselining
C. Approved RMM only
D. ESXi admin authentication separated from AD, with lockdown mode

*Answer:* D. ESXi admin authentication separated from AD, with lockdown mode. Once AD is owned, any system that trusts AD for admin rights falls with it. ESXi hosts with local, per-host credentials and lockdown mode do not. The other controls address earlier steps the attacker already passed.

**Quiz:** Which esx-07 finding should be fixed first?
A. SSH enabled
B. Lockdown mode off
C. Reachable from the internet
D. All three equally

*Answer:* C. Reachable from the internet. Internet exposure lets anyone attempt known bugs and logins; CISA's ESXiArgs advisory counted over 3,800 compromised ESXi servers and told owners to take hypervisors off the internet. SSH and lockdown matter, but they reduce risk from inside; exposure invites the whole internet.

## Lesson 10: Backups that survive an attacker with Domain Admin

A backup only helps if it survives the attacker. CISA's guide warns that "many ransomware variants attempt to find and subsequently delete or encrypt accessible backups", and lesson 5 showed Akira exploiting Veeam Backup & Replication and pulling credentials from it. Crews go for backups before encryption because a victim who can restore will not pay.

Tiny example: a company backs up nightly to a backup server joined to the domain, writing to a NAS (network-attached storage) share that domain admins can reach, plus VM snapshots on the same ESXi hosts. An attacker with domain admin and ESXi admin deletes the snapshots, wipes the backup jobs and encrypts the NAS. Three copies, one failure domain: all of them trusted the same identity.

What makes a copy survive, from CISA's guide and Mandiant's guidance:

- **Separate credentials**: unique accounts for backup infrastructure that are not integrated with the identity provider, with MFA (Mandiant). Domain admin should mean nothing to the backup system.
- **Separate network**: backup servers in a dedicated network, with inbound access to admin interfaces restricted (Mandiant).
- **Offline or immutable**: CISA asks for "offline, encrypted backups" tested regularly. In its strict form, **immutable** storage cannot be changed or deleted until a retention date, even by an administrator.
- **Tested**: regularly test "the availability and integrity of backups in a disaster recovery scenario" (CISA), and validate protection by simulating an attacker (Mandiant).

The classic baseline is the **3-2-1 rule**, which CISA recommends: 3 copies (the original and 2 backups), on 2 media types, 1 offsite. Against ransomware, at least one copy must also be offline or immutable. Replication is not backup, as the incident response course showed with Maersk's domain controllers.

**How immutability works in one real product.** Amazon S3 Object Lock stores objects in a WORM model (write once, read many). It has two retention modes:

- **Governance mode**: most users cannot delete or overwrite a locked version, but anyone with the `s3:BypassGovernanceRetention` permission who sends a special header can.
- **Compliance mode**: no user can delete or overwrite a locked version before its retention date, "including the root user", and the retention period cannot be shortened. AWS notes "the only way to delete an object under the compliance mode before its retention date expires is to delete the associated AWS account".

So put immutable backups in a separate account whose credentials are kept away from production. Immutability protects the bytes, not the means to read them: keep the backup encryption password, any keys in a cloud key management service and an export of the backup configuration with the immutable copy, outside production, and prove it by restoring onto a freshly installed backup server. CISA adds a caution: use immutable storage carefully, because it may not meet some regulations and misconfiguration "can impose significant cost" (data you cannot delete, you also keep paying for).

**Animation: Which copies survive?**
1. Seven copies: VM snapshots, a domain-joined backup server, an AD-authenticated NAS, a cloud bucket with keys on the backup host, Object Lock governance, Object Lock compliance, offsite tape.
2. Scenario A, attacker holds Domain Admin and ESXi admin: everything that trusts AD or lives on the hypervisor is lost. Three copies survive.
3. Scenario B, the attacker also controls the backup cloud account: governance can be bypassed and even compliance falls if the account is deleted. Only the offline tape survives.

```
# Which backup copies survive? (simplified model: a copy is lost when the
# attacker holds any credential or access that can delete or encrypt it)
copies = [
    ("VM snapshots on same ESXi",        {"esxi_admin"}),
    ("Backup server, domain-joined",     {"domain_admin"}),
    ("NAS share, AD login",              {"domain_admin"}),
    ("Cloud bucket, key on backup host", {"domain_admin"}),
    ("Object Lock governance mode",      {"bypass_governance"}),
    ("Object Lock compliance mode",      {"delete_cloud_account"}),
    ("Tape in an offsite safe",          {"physical_access"}),
]
scenarios = {
    "A: Domain Admin + ESXi admin": {"domain_admin", "esxi_admin"},
    "B: A + the backup cloud account":{"domain_admin", "esxi_admin",
                                     "bypass_governance", "delete_cloud_account"},
}
for label, held in scenarios.items():
    alive = [n for n, k in copies if not k & held]
    print(f"{label}: {len(alive)} of {len(copies)} survive")
    for n in alive:
        print("   ", n)

# output:
# A: Domain Admin + ESXi admin: 3 of 7 survive
#     Object Lock governance mode
#     Object Lock compliance mode
#     Tape in an offsite safe
# B: A + the backup cloud account: 1 of 7 survive
#     Tape in an offsite safe
```
*Simplified model: a copy is lost if the attacker holds any access that can delete or encrypt it. The design goal is copies whose killers are disjoint from everything production identity can reach.*

**Back up the ability to rebuild, not just data.** CISA's guide asks for golden images (pre-configured operating system templates), infrastructure-as-code templates kept offline, network diagrams and asset lists stored offline and on paper, and copies of source code or executables with escrow and license agreements. Microsoft's forest recovery guide asks for regular backups of at least two writable domain controllers per domain, and keeping the Administrator and DSRM (Directory Services Restore Mode) passwords for as long as those backups are valid, which is limited by the tombstone lifetime (how long AD keeps deleted objects).

**Prove it** against two targets from NIST SP 800-34: the **RPO** (recovery point objective: the point in time data must be recovered to) and the **RTO** (recovery time objective: how long a system can be down before the mission suffers). A restore test should answer: how long did it take, did it come from the copy that would survive scenario B, and could the people doing it work without the production domain?

> **key:** A backup survives only if the credentials, network and storage that protect it are independent of production identity. Keep at least one copy immutable in a separate account or offline, back up AD and the rebuild tooling too, and time real restores.

**Quiz:** Your backups go to an S3 bucket with Object Lock in governance mode. The backup server's IAM role has s3:BypassGovernanceRetention. An attacker owns the backup server. Are the backups safe?
A. No: with that permission the role can override governance retention and delete the objects
B. Yes: Object Lock always prevents deletion
C. Yes, because only the root user can delete objects
D. No, because Object Lock does not work with backups

*Answer:* A. No: with that permission the role can override governance retention and delete the objects. AWS documents that governance mode can be overridden by principals with s3:BypassGovernanceRetention sending the bypass header. The fix is compliance mode, or at least removing that permission from anything production can reach, ideally in a separate account.

**Quiz:** Why does the model say VM snapshots on the same ESXi hosts are lost in scenario A?
A. Snapshots are always encrypted by ransomware first
B. They live on the platform the attacker controls, so the same access that encrypts the VMs deletes the snapshots
C. Snapshots expire after 24 hours
D. AD stores the snapshot keys

*Answer:* B. They live on the platform the attacker controls, so the same access that encrypts the VMs deletes the snapshots. A copy inside the failure domain shares its fate. Snapshots are useful for quick rollbacks, not as a ransomware recovery copy.

## Lesson 11: The ransom decision: negotiation, proof of life and sanctions

The incident response course covered who decides on payment, the strict-liability sanctions rule of OFAC (the US Treasury's Office of Foreign Assets Control) and law enforcement reporting. This lesson looks at what a payment actually buys, because both things on offer can fail.

A ransom buys two different products. **A decryptor** restores availability, if it works. **A promise** to delete stolen data addresses confidentiality, if it is kept. The first can be tested a little; the second cannot be tested at all.

Tiny example: a company tests the criminals' decryptor on three small files and all three decrypt. It pays. The decryptor then fails on every database file over 1 GB. Nothing in the test would have shown it.

**What a decryptor holds.** Ransomware such as Akira uses **hybrid encryption** (CISA: ChaCha20 for file contents, RSA for keys). Each file gets a fresh symmetric key, encrypted with the attacker's public key and stored with the file, often in a footer. The decryptor holds the matching private key. Lose the footer, or corrupt the public key, and the file is lost.

**Decryptors break.** Coveware analysed two families:

- **Obscura** (November 2025): when encrypting large files it fails to write the per-file key into the file's footer; for files over 1 GB the footer is never created, so those files are "permanently unrecoverable", even with a paid decryptor.
- **[Nitrogen](https://coveware.com/2026/02/nitrogen-ransomware-esxi-malware-has-a-bug/)** (February 2026): a coding mistake in the ESXi encryptor overwrote 4 bytes of the public key on the stack, so files were encrypted to a key nobody holds. "The threat actor themselves will be unable to decrypt the files".

Coveware notes that "proof of life" tests, where the actor decrypts sample files to show it can, "usually involve sending a small encrypted file", while "large files are the most likely to be damaged". Its 2025 report adds that decryption tools are worse than ever as skilled developers leave the scene.

```
# Pick test files for a decryption test so every size class is covered.
# Coveware: Obscura never writes the key footer for files over 1 GB, so a
# test with only small files says nothing about the large ones.
GB = 1024**3
files = [  # (path, size in bytes, business owner's priority)
    ("hr/policy.docx",            48_000,     "low"),
    ("fin/ledger-2026.xlsx",      9_500_000,  "high"),
    ("sql/erp.mdf",               210 * GB,   "critical"),
    ("vm/app01-flat.vmdk",        80 * GB,    "critical"),
    ("scan/invoice-0412.pdf",     310_000,    "low"),
    ("eng/build-cache.tar",       1.4 * GB,   "medium"),
]
def size_class(n):
    return "<1MB" if n < 2**20 else "<1GB" if n < GB else ">=1GB"

rank = {"critical": 0, "high": 1, "medium": 2, "low": 3}
picked = {}
for path, size, prio in sorted(files, key=lambda f: rank[f[2]]):
    picked.setdefault(size_class(size), (path, size, prio))
for cls in ("<1MB", "<1GB", ">=1GB"):
    path, size, prio = picked[cls]
    human = f"{size/GB:.0f} GB" if size >= GB else f"{size/2**20:.2f} MB"
    print(f"{cls:6} {path:22} {human:>9}  {prio}")

# output:
# <1MB   hr/policy.docx           0.05 MB  low
# <1GB   fin/ledger-2026.xlsx     9.06 MB  high
# >=1GB  sql/erp.mdf               210 GB  critical
```
*Choose test files by size class and business priority, so the test covers the files you actually need. If an actor refuses to decrypt a large file, you have learned something important.*

**Animation: A ransom negotiation, from the victim's side**
1. The note points to a chat portal. Counsel reports to law enforcement early and asks about known decryptors and the group's sanctions status.
2. The negotiator buys time and asks for proof of life across size classes, including a file over 1 GB. The actor returns only the two small files: the refusal is itself a warning.
3. Sanctions screening: in the US, paying a designated person (for example LockBit's leader, designated in May 2024) can breach OFAC rules.
4. Restore estimate from IR: if surviving backups can restore the critical systems, the decryptor's value drops to the data that cannot be restored.

**Promises are not kept reliably.** Operation Cronos found LockBit holding data of victims who had paid; Coveware reported Hive victims who had paid later appeared on Hunters International's leak site; Change Healthcare was re-extorted (lesson 6). Coveware's Q3 2026 report says paying "rarely alleviates regulatory or legal notification obligations" and that deletion promises "cannot be verified", and it recommends treating data-only extortion "primarily as legal, governance, and communications crises".

**Free alternatives exist.** Kaseya obtained a universal decryptor without paying (lesson 7). The [No More Ransom](https://www.nomoreransom.org/en/about-the-project.html) project, set up by the Dutch police's National High Tech Crime Unit, Europol's European Cybercrime Centre, Kaspersky and McAfee, publishes free decryptors for families with known flaws or seized keys. Check it, and ask law enforcement, before any decision.

**The law is tightening.** On 7 May 2024 the US Treasury designated Dmitry Khoroshev, a leader of LockBit, for sanctions; after a designation, payments that reach that person are prohibited under the OFAC regime the incident response course explained. On 22 July 2025 the UK government announced it would take forward a ban on ransom payments by public sector bodies and operators of critical national infrastructure (including the NHS, local councils and schools), a requirement for other businesses to notify the government before paying, and a mandatory reporting regime still being developed. Announcements are not law; check the current status in your jurisdiction with counsel.

> **warn:** A passed proof-of-life test proves only that the actor can decrypt the files tested. Test every size class you need, especially the largest databases and virtual disks, and price the decryptor against what your surviving backups can already restore.

**Quiz:** A decryptor passes proof of life on three small files. Which risk does this test NOT cover?
A. That the actor has the private key at all
B. That the actor is reachable by chat
C. That large files were encrypted correctly, as Obscura's missing footer for files over 1 GB showed
D. That the files were encrypted

*Answer:* C. That large files were encrypted correctly, as Obscura's missing footer for files over 1 GB showed. Coveware's Obscura and Nitrogen analyses show encryption bugs that hit large files or whole platforms. A small-file test shows the actor holds a working key for those files only.

**Quiz:** Since 7 May 2024, why is a payment to a LockBit affiliate a much larger legal risk for a US company?
A. Cryptocurrency payments became illegal in the US
B. The UK ban applies to US companies
C. The FBI must approve every ransom payment
D. LockBit's leader is designated by the US Treasury, and payments reaching a designated person can violate OFAC rules on a strict liability basis

*Answer:* D. LockBit's leader is designated by the US Treasury, and payments reaching a designated person can violate OFAC rules on a strict liability basis. Under LockBit's model the affiliate receives the ransom and sends the core its cut (lesson 1), so part of any payment reaches the designated leader. OFAC rules prohibit dealings with designated persons on a strict liability basis; cooperation with law enforcement is a mitigating factor. US law does not ban cryptocurrency or require FBI approval, and the UK announcement does not bind US firms.

## Lesson 12: Recovery sequencing: identity first, then the business

Restoring in the wrong order rebuilds the attacker's access. If you bring back file servers while the attacker still holds a domain admin password, they are encrypted again; if you restore a domain controller from a backup taken after the attacker added a backdoor account, the backdoor comes back with it.

CISA's guide states the core rules: restore "on a clean network", by a **predefined critical asset list** (systems for health and safety, revenue and other critical services), from offline backups, without reinfecting clean systems (for example, only clean systems go on a new recovery VLAN, a virtual LAN that separates traffic on shared switches). Before rebuilding, look for **precursor malware** (Bumblebee, Emotet, QakBot and others in CISA's list) because "a ransomware event may be evidence of a previous, unresolved network compromise".

**Identity first.** Every other system authenticates against AD, so it is restored first and with the most care. Microsoft's forest recovery guide outlines the steps:

1. **Identify** the problem; total forest recovery should be the last option.
2. **Decide how**: pick backups "taken a few days before" the failure, trading recency against the risk of "reintroducing dangerous data"; shut down all writable DCs so nothing replicates back.
3. **Initial recovery in isolation**: restore one DC per domain, clean it, reconnect the domains, and reset privileged accounts (the AD course covered the double krbtgt reset).
4. **Redeploy** the remaining DCs; then **clean up** name resolution and line-of-business apps.

If the AD database itself was compromised, Microsoft adds: create a new KDS root key (the Key Distribution Service key behind gMSA passwords) and recreate the gMSAs (group managed service accounts). Maersk's recovery hinged on one surviving DC, as the incident response course told; a rehearsed plan and an isolated, tested AD backup remove the need for luck.

```
from graphlib import TopologicalSorter

# service: services it needs first (simplified estate)
needs = {
    "clean network":   [],
    "backup server":   ["clean network"],     # own local credentials, not AD
    "AD / DNS":        ["clean network", "backup server"],  # DC restored from it
    "EDR console":     ["AD / DNS"],
    "file servers":    ["AD / DNS", "backup server", "EDR console"],
    "ERP database":    ["AD / DNS", "backup server", "EDR console"],
    "pharmacy claims": ["ERP database"],
    "email":           ["AD / DNS", "EDR console"],
    "HR portal":       ["AD / DNS", "file servers"],
}
priority = {"pharmacy claims": 1, "ERP database": 1, "email": 2,
            "file servers": 3, "HR portal": 4}

ts = TopologicalSorter(needs)
ts.prepare()
wave = 1
while ts.is_active():
    ready = sorted(ts.get_ready(), key=lambda s: priority.get(s, 0))
    print(f"wave {wave}: " + ", ".join(ready))
    ts.done(*ready)
    wave += 1

# output:
# wave 1: clean network
# wave 2: backup server
# wave 3: AD / DNS
# wave 4: EDR console
# wave 5: ERP database, email, file servers
# wave 6: pharmacy claims, HR portal
```
*graphlib (Python standard library) orders services so each comes after what it depends on; within a wave, business priority decides. The backup server comes right after the clean network: it has its own credentials, and AD is restored from it.*

**Animation: Recovery waves (simplified, from the script)**
1. Wave 1: a clean, isolated recovery network. Nothing from the old network joins it unchecked.
2. Waves 2 and 3: the backup system, which never trusted AD, comes up first; then one DC per domain is restored from it in isolation and privileged accounts are reset.
3. Wave 4: EDR and logging before any business system, so reinfection is visible. Simplified: real recoveries overlap waves.
4. Waves 5 and 6: business systems by the critical asset list, each after what it depends on. Change Healthcare, for comparison, restored pharmacy first, then claims and payments.

**Before anything rejoins**, the incident response course's checks apply: scan restored data for the attacker's tools, compare against known-good hashes, rotate credentials after the environment is clean (CISA lists password resets and customer-managed encryption keys), and close the entry path from lesson 4. Coveware's Q3 2026 report sums up what decides an outcome: "clear isolation authority, verified identity systems during containment, and recovery operations coordinated across the organization", including "secure administrative access to backups and strict rebuild priorities".

**Practise legally.** Run CISA's free [Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages), which include ransomware scenarios, with your real decision makers. Rehearse AD recovery in a lab you own, such as Orange Cyberdefense's [GOAD](https://github.com/Orange-Cyberdefense/GOAD) from the AD course, never exposed to the internet. Practise the investigation side on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/) (both host defensive investigation challenges), and bookmark [No More Ransom](https://www.nomoreransom.org/en/index.html) for real incidents. Only test systems you own or have written permission to test.

> **key:** Recover in dependency order: a clean network, then the independent backup system, then identity restored in isolation from a pre-attack backup with privileged secrets reset, then security tooling, then business services by a critical asset list agreed before the incident.

**Quiz:** Why can the script bring up the backup server right after the clean network, before AD?
A. Backups are less important than AD, so they go early to get them out of the way
B. It was designed with its own credentials and network, so it does not need AD, and AD itself is restored from it
C. The backup server is restored first because it is the largest system
D. AD cannot be restored at all without the EDR console

*Answer:* B. It was designed with its own credentials and network, so it does not need AD, and AD itself is restored from it. Lesson 10's design (separate credentials) pays off twice: the backups survive, and the backup system can come up without waiting for identity, then serve the DC restore. If it depended on AD, recovery would deadlock: AD needs the backups, and the backups need AD.

**Quiz:** Microsoft recommends restoring AD from a backup taken a few days before the failure rather than the latest one. Why?
A. The most recent backup may contain the attacker's changes, so a slightly older one trades some lost data for a lower risk of reintroducing them
B. Older backups are smaller
C. Recent backups cannot be restored on new hardware
D. Tombstone lifetime forbids recent backups

*Answer:* A. The most recent backup may contain the attacker's changes, so a slightly older one trades some lost data for a lower risk of reintroducing them. The guide calls it a trade-off between recency and safety. Changes after the backup are lost, but a backup from inside the compromise window can bring back backdoor accounts and permissions.

## Sources

- [CISA and partners: #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [CISA AA24-109A: #StopRansomware: Akira Ransomware (updated Nov 2025)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-109a)
- [CISA AA23-353A: #StopRansomware: ALPHV Blackcat](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-353a)
- [CISA AA23-165A: Understanding Ransomware Threat Actors: LockBit](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-165a)
- [CISA AA23-325A: LockBit 3.0 affiliates exploit Citrix Bleed](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-325a)
- [CISA, FBI, NSA AA21-265A: Conti Ransomware (PDF)](https://www.cisa.gov/sites/default/files/publications/AA21-265A-Conti_Ransomware_TLP_WHITE.pdf)
- [CISA AA23-039A: ESXiArgs Ransomware Virtual Machine Recovery Guidance](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-039a)
- [Andrew Witty, testimony to the US Senate Finance Committee, 1 May 2024 (PDF)](https://www.finance.senate.gov/imo/media/doc/0501_witty_testimony.pdf)
- [Krebs on Security: BlackCat implodes after apparent USD 22M payment by Change Healthcare](https://krebsonsecurity.com/2024/03/blackcat-ransomware-group-implodes-after-apparent-22m-ransom-payment-by-change-healthcare/)
- [The Register: Change Healthcare faces second ransomware dilemma (RansomHub)](https://www.theregister.com/2024/04/08/change_healthcare_ransomware/)
- [Healthcare Dive: Change cyberattack breach victims rise to 190 million](https://www.healthcaredive.com/news/change-healthcare-cyberattack-affects-190-million-unitedhealth/738351/)
- [Kaseya: Important Notice, VSA incident updates (July 2021)](https://helpdesk.kaseya.com/hc/en-gb/articles/4403440684689-Important-Notice-July-2nd-2021)
- [DIVD CSIRT: Kaseya Case Update 2](https://csirt.divd.nl/2021/07/04/Kaseya-Case-Update-2/)
- [Truesec: How the Kaseya VSA zero-day exploit worked](https://www.truesec.com/hub/blog/kaseya-vsa-zero-day-exploit)
- [Cisco Talos: Translated: Talos' insights from the leaked Conti ransomware playbook](https://blog.talosintelligence.com/conti-leak-translation)
- [Microsoft Threat Intelligence: Ransomware operators exploit ESXi hypervisor vulnerability (CVE-2024-37085)](https://www.microsoft.com/en-us/security/blog/2024/07/29/ransomware-operators-exploit-esxi-hypervisor-vulnerability-for-mass-encryption/)
- [Mandiant: Defending against UNC3944, hardening guidance (2025)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/)
- [AWS: Locking objects with S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Microsoft: AD Forest Recovery, determine how to recover the forest](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-determine-how-to-recover)
- [Microsoft: AD Forest Recovery, steps for restoring the forest](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-steps-for-restoring-the-forest)
- [Coveware: Q3 2026 quarterly report (Silent Ransom Group leak)](https://coveware.com/2026/10/the-silent-ransom-group-leak-shows-why-paying-for-silence-fails/)
- [Coveware: Obscura ransomware and data loss validation](https://coveware.com/2025/11/obscura-ransomware-data-loss-validation/)
- [US Treasury: sanctions on a senior leader of LockBit (7 May 2024)](https://home.treasury.gov/news/press-releases/jy2326)
- [UK Government: UK to lead crackdown on cyber criminals with ransomware measures (22 July 2025)](https://www.gov.uk/government/news/uk-to-lead-crackdown-on-cyber-criminals-with-ransomware-measures)
