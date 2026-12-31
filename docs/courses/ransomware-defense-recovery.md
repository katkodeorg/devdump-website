# Ransomware: how the business works, and how to resist and recover

Follow the ransomware economy from access brokers to leak sites. Trace the path from one login to domain admin and the hypervisor. Then build defences, backups and a recovery plan that hold.

Security · Core · 12 lessons · about 165 minutes · https://devdump.katkode.com/courses/ransomware-defense-recovery

Why it matters: The top threat in every IR and insurance report; IR postings (47%); the existing track spreads it over one IR lesson and one malware-economy lesson. Colonial Pipeline dropped as a case (already in soc-alert-triage).

Prerequisites: [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md), [Active Directory and Kerberos attacks](https://devdump.katkode.com/courses/active-directory-attacks.md)

## What you will learn

- Explain how RaaS cores, affiliates and access brokers split the money, and why payment rates drive attack volume
- Map each extortion lever (encryption, leak, DDoS, customer contact) to the defence that neutralises it
- Trace a ransomware intrusion from an edge device or stolen login to AD, backups and ESXi, with the evidence that each step leaves
- Choose controls that break real attack paths, including MFA gaps, Citrix Bleed sessions and the ESX Admins flaw
- Design backups that survive an attacker who holds Domain Admin, with separate credentials and immutable storage
- Weigh a ransom decision: decryptor failures, proof-of-life tests, deletion that nobody can verify, and sanctions
- Plan the order of recovery: a clean network, independent backups, identity restored in isolation, tooling, then business priorities

## Lesson 1: A crime with a supply chain: the roles and the money

**Ransomware** (ransom plus software) is malware that makes data or systems unusable until the victim pays. The malware course showed that loaders, access brokers and ransomware-as-a-service (RaaS) split one attack between several businesses. This course follows that business from the first stolen login to the last restored server. At every step, the course asks two questions: what does the attacker need, and where can a defender take it away?

Here is a small example with round, illustrative numbers. A broker sells a VPN login to an affiliate (a criminal who rents the ransomware and does the break-in). The affiliate spends a week inside the network. Then the affiliate steals data, encrypts the servers and demands USD 2 million. After negotiation, the victim pays USD 1 million.

Inside the crime group, most of that money goes to the affiliate who did the intrusion. A smaller cut goes to the people who wrote the ransomware and run the leak site. The group spends some of the money on laundering. Every one of those people does the work for the money, so the business only works while enough victims pay.

The roles you will meet in advisories:

- **RaaS operator** (the core): writes and updates the encryptor, and runs the payment and chat portal and the leak site. CISA is the US Cybersecurity and Infrastructure Security Agency. CISA describes the model as selling access to the ransomware "in exchange for upfront payment, subscription fees, a cut of profits, or a combination".
- **Affiliate**: breaks in, moves through the network, steals data and deploys the encryptor.
- **Initial access broker** (IAB): sells a way in, such as stolen VPN logins or a foothold from a loader infection.
- **Negotiator on the criminal side**: talks to victims through a chat portal on Tor, through Tox or by email, per CISA's ALPHV advisory. Tor is an anonymity network that hides where a server is. Tox is an encrypted messenger.
- **Launderers**: turn cryptocurrency into usable money. US court documents describe how the REvil affiliate Yaroslav Vasinskyi laundered proceeds through crypto exchanges and mixing services.

**How the money is split.** Brian Krebs is an investigative security journalist. Krebs reported that BlackCat (also called ALPHV) affiliates earned commissions from 60 to 90 percent of each ransom. Law enforcement disrupted BlackCat in December 2023. After that disruption, Krebs reported, BlackCat raised the affiliate share to as much as 90 percent. Affiliates are the scarce skill, so the core competes for them.

Trust is the weak point. The affiliate does the risky work and must believe that the core will pay. CISA's LockBit advisory lists how LockBit attracted affiliates. One method was "allowing affiliates to receive ransom payments before sending a cut to the core group". Other groups pay themselves first.

Not every crew used commissions. CISA's 2021 Conti advisory says Conti developers likely paid deployers **a wage** rather than a percentage. A Conti member leaked Conti's playbook. According to Cisco Talos (Cisco's threat intelligence team), that member said a Conti "pentester" earned about USD 1,500.

**Animation: Where one ransom payment goes (illustrative split)**
1. The broker sells a way in and is paid whether or not anyone later pays a ransom. That makes stolen logins a steady product.
2. The core supplies the encryptor, the negotiation portal and the leak site. The affiliate does the hands-on intrusion and extortion.
3. Only a paying victim puts money into the system. Krebs reported BlackCat affiliates kept 60 to 90 percent; the core keeps the rest.
4. Cashing out needs exchanges and mixers, which is where sanctions and seizures bite. Every arrow is a dependency a defender or police force can break.

Why does the defender care about the split? The split shows what drives attack volume: the expected income of an affiliate per intrusion.

The script below uses illustrative prices and two sourced rates. The first rate is an affiliate share inside Krebs's 60 to 90 percent range. The second rate is a payment rate of 28 percent. Coveware reported this record low for the first quarter of 2024. Coveware is an incident response firm that negotiates and tracks ransom cases, and it is now part of Veeam. Coveware's numbers come only from its own cases.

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
*The prices are illustrative and the rates are sourced. The broker earns a fee on every attack. The affiliate earns money only from paying victims.*

> **key:** Ransomware is a business, and its only income is victims who pay. Every victim who can restore without paying lowers the expected value of the next intrusion. Every payment funds the next intrusion.

**Quiz:** Why did LockBit advertise that its affiliates receive the ransom first and then send the core its cut?
A. It lowered the risk that the core cheats the affiliate, which helped recruit affiliates
B. It let LockBit avoid sanctions because the core never touched the money
C. It was required by the cryptocurrency exchanges the group used
D. It made the payment untraceable for law enforcement

*Answer:* A. It lowered the risk that the core cheats the affiliate, which helped recruit affiliates. CISA lists this method among LockBit's ways to attract affiliates. Other groups pay themselves first. Affiliates carry the risk of the intrusion and fear that nobody will pay them. Whoever holds the money first decides who can cheat whom. The order of payment does not affect sanctions or traceability.

**Quiz:** In the script, the payment rate falls from 28% to 5% and prices stay the same. What happens to the access broker's income per sale?
A. It falls by the same proportion as the affiliate's
B. It rises, because affiliates must buy more accesses
C. It does not change, because the broker is paid per access sold, not per ransom
D. It drops to zero

*Answer:* C. It does not change, because the broker is paid per access sold, not per ransom. The broker gets a fee up front for each access, whatever happens later. So access selling stays attractive even when payment rates fall. For the same reason, cutting off stolen logins (MFA, patched edge devices) matters independently of ransom policy. More purchases could raise total broker revenue. But the price per sale in the model does not change.

## Lesson 2: Trust between criminals: exit scams, takedowns and a fragmented market

A criminal business cannot sue a partner who cheats. So trust is its most fragile asset, and the last few years show that trust breaking.

Here is a small example from March 2024. Krebs reported that a cryptocurrency address received about USD 22 million on 1 March. Researchers had linked that address to BlackCat. Two days later, a BlackCat affiliate who called themselves "Notchy" complained on RAMP, a Russian-language ransomware forum. Notchy said that the core had kept the payment and suspended their account. Notchy added that the victim's data was "still with us".

BlackCat then shut down and posted a seizure notice. Researchers said BlackCat had copied the notice from the FBI's December notice. Fabian Wosar of the security firm Emsisoft called the shutdown an **exit scam**: the operators disappear with money that they owe to affiliates. The victim was Change Healthcare, the case in lesson 6.

Coveware's [report for the first quarter of 2024](https://coveware.com/2024/04/raas-devs-hurt-their-credibility-by-cheating-affiliates-in-q1-2024/) lists the damage. LockBit let a payment dispute with an affiliate (estimated in the low seven figures) become public on the forums. BlackCat vanished. Coveware wrote that both events "caused a mass diaspora of ransomware affiliates". The report also recalled that REvil had cheated its affiliates in 2021.

Law enforcement added pressure. The malware course covered Operation Cronos, the February 2024 takeover of LockBit's infrastructure. On 7 May 2024 the US Treasury **sanctioned** Dmitry Khoroshev and named Khoroshev as a leader of LockBit. Sanctions make a payment to a designated person a legal problem for the payer (lesson 11).

By [May 2025](https://coveware.com/2025/05/the-organizational-structure-of-ransomware-threat-actor-groups-is-evolving-before-our-eyes/) Coveware described the RaaS model as "irreversibly tarnished". Coveware also described a market where lone operators, newer brands and a few survivors dominate. Coveware added that decryption tools "are worse than they've ever been". Coveware also said that sanctions and loss of anonymity weigh on criminals' decisions.

**Animation: Share of Coveware cases held by the top five groups**
1. Q1 2024: Akira 21%, Black Basta 9%, LockBit 3.0 9%, Medusa 6%, Phobos 6% (BlackCat tied at 6%). One brand still held a fifth of Coveware's cases.
2. Q3 2026: The Gentlemen 6%, Lone Wolf (unaffiliated actors) 6%, Inc Ransom 5%, FulcrumSec 4%, Qilin 4% (ShinyHunters tied). No group dominates; Coveware calls name-tracking "a losing strategy".

The market also changed what it sells. Coveware's report for the third quarter of 2026 says ransomware is "increasingly shedding the ware" in favour of **pure data extortion**. In pure data extortion, criminals steal data from cloud and SaaS (software as a service) apps and threaten to publish it. There is no encryption at all.

In Coveware's cases that quarter, data exfiltration (copying data out of the victim's network) appeared in 71 percent. Operational impact (encryption or service interruption) appeared in 50 percent. Nearly 80 percent of data-only extortions ended without payment. Coveware's [report for the second quarter of 2026](https://coveware.com/2026/07/adverse-cyber-extortions-are-more-common-than-commonly-advised/) put the data-only payment rate at a historically low 15 percent.

Two lessons for defenders follow:

- **Target techniques, not names.** Brands come and go, but the people and their methods move with them. So detections should target techniques, not brand names.
- **Make encryption irrelevant and theft hard.** Stolen data cannot be un-stolen. So the realistic goal has two parts. First, make the encryption threat irrelevant (backups, recovery). Second, make the theft hard and noisy (egress controls, which limit data leaving the network, and detection).

**Predict:** An affiliate who worked for BlackCat moves to a new brand after the exit scam. What changes for the defenders who will meet them next?

*Answer:* Very little that matters. The person brings the same entry methods, tools and habits. Only the encryptor, the ransom note and the leak site change. Detections built on behaviours still fire: remote access tools appearing, AD (Active Directory) enumeration, bulk uploads to cloud storage, backup tampering. Detections built on the file hashes of one brand do not fire.

There is a second effect: data stolen under the old brand can appear again. Coveware reported that Hive victims who had paid later saw their data on the leak site of Hunters International (a rebrand of Hive). Also, criminals extorted Change Healthcare again in April 2024 (lesson 6).

> **warn:** "The group promised to delete the data" is not evidence. LockBit kept data of victims who paid, and investigators found that data in Operation Cronos. BlackCat cheated its own affiliate. Leaked chats from other groups named victims who had paid for silence. Plan as if the attacker will eventually publish stolen data.

**Quiz:** Coveware reports that by Q3 2026 no group held more than 6% of its cases. What is the best practical response for a detection team?
A. Write rules for the top six group names each quarter
B. Focus detections on techniques that recur across groups, such as remote access tools, AD enumeration and bulk exfiltration
C. Stop monitoring for ransomware, since the market is collapsing
D. Rely on file hashes of each new encryptor

*Answer:* B. Focus detections on techniques that recur across groups, such as remote access tools, AD enumeration and bulk exfiltration. Affiliates move between brands, and many work alone. So names and hashes change faster than rules can follow. Techniques recur because the job does not change: get in, get admin, steal, encrypt. A fragmented market does not mean that attacks stopped.

**Quiz:** In March 2024, days after a USD 22 million payment arrived, BlackCat posted a law enforcement seizure notice. Researchers said BlackCat copied it from the FBI's December notice. What was the most likely purpose?
A. To comply with a court order after a second FBI raid
B. To disappear with the affiliate's share while blaming the police: an exit scam
C. To warn victims that payments were no longer safe
D. To raise the affiliate share to 90 percent

*Answer:* B. To disappear with the affiliate's share while blaming the police: an exit scam. Krebs reported that the affiliate Notchy complained that BlackCat kept the payment and suspended their account. Fabian Wosar of Emsisoft called the shutdown an exit scam. The FBI did not claim a new seizure. The affiliate kept the data. So a collapse of trust between criminals is also a risk for victims.

## Lesson 3: Extortion layers: encryption, theft, leak sites and pressure

Each extra pressure lever exists because victims learned to resist the previous one. Early ransomware had one lever: encrypted files. Companies with good backups restored their data and refused to pay. So crews added a second lever: steal the data first and threaten to publish it. CISA's #StopRansomware Guide calls the combination **double extortion**. The guide notes that some actors skip encryption entirely and extort with stolen data alone.

Here is a small example. A law firm restores every server from backup in two days. Encryption has failed as a lever. But the attacker posts a sample of client files on a leak site with a countdown timer. The firm's problem is now confidentiality, regulation and client trust, and no backup can fix those problems.

[Trend Micro researchers](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/ransomware-double-extortion-and-beyond-revil-clop-and-conti) describe further levels. The labels are not standardised.

- **Triple extortion**: add a DDoS (distributed denial of service: flooding a site with traffic so it goes offline) during negotiation. Trend Micro says SunCrypt and RagnarLocker operators used DDoS first, in the second half of 2020. Avaddon followed.
- **Quadruple extortion** in Trend Micro's terms: contact the victim's customers, partners and journalists directly. Trend Micro reported that DarkSide combined DDoS with calls to customers from designated call centres.
- Some sources call customer contact the third lever. Ask what the lever is, not what number it has.

CISA's ALPHV advisory adds a softer pressure. Affiliates offer victims "vulnerability reports" and "security recommendations" on how they broke in, as an incentive to pay.

**Data leak sites (DLS).** A leak site is a website where a group lists victims and publishes stolen files. The site is usually reachable only through Tor (an anonymity network that hides where a server is). A leak site serves as advertising and as a threat.

CISA's LockBit advisory warns analysts how to read leak sites:

- LockBit named only victims who refused to pay, so a leak site shows a **portion** of victims.
- Publication can come **months** after the attack, so the date is not the attack date.
- Up to the first quarter of 2023, 1,653 alleged victims had appeared on LockBit's leak sites.

A leak site listing is also an alarm for third parties. Suppliers and customers of a listed company check whether their data was in the leak.

**Animation: Which defence neutralises which lever (1 = neutralises)**
1. Rows are levers, columns defences: tested backups, egress control, DDoS protection, a comms plan. Each lever attacks a different property (availability, confidentiality, reachability, reputation).
2. Backups only answer encryption. A company that can restore everything still faces the theft, which is why crews steal first.
3. Stolen data can only be prevented, not recovered: egress control and detection must catch it before it leaves. Afterwards only legal and communication work remains.
4. Pressure on customers and the press is answered by telling them first, from a prepared plan, so the attacker's message is not the first they hear.

In practice, the matrix means four separate workstreams in an incident. Each workstream has an owner:

1. **Restore** (IT): backups and rebuild, lessons 10 and 12.
2. **Scope the theft** (forensics): find what left and from which systems, with egress logs and the attacker's tools. The scope also drives breach notification, which the incident response course covered.
3. **Keep services reachable** (network team): have a DDoS protection provider on contract before you need one.
4. **Communicate** (legal and communications): tell customers, regulators and staff, with facts that the investigation has checked.

> **key:** Backups defeat encryption only. Stolen data is lost the moment it leaves. So treat exfiltration detection as part of ransomware defence. Also prepare the communication that answers a leak-site post before one appears.

**Quiz:** A company restores everything from immutable backups within a day and refuses to pay. Which extortion lever is still fully in the attacker's hands?
A. Encryption
B. None: restoring ends the extortion
C. Publishing the stolen data
D. Deleting the backups

*Answer:* C. Publishing the stolen data. Restoring answers availability only. The data that the attacker copied out before encryption is still with the attacker. Backups do nothing for confidentiality. Deleting the backups is not possible here, because they were immutable (nobody could change or delete them). The restore has already neutralised encryption.

**Quiz:** An analyst counts victims on a group's leak site to estimate how many organisations it attacked last month. Why is this estimate unreliable?
A. Groups like LockBit list only victims who refused to pay, and publication can lag the attack by months
B. Leak sites list victims only after payment
C. Leak sites are always fake
D. Leak sites only list victims outside the US

*Answer:* A. Groups like LockBit list only victims who refused to pay, and publication can lag the attack by months. CISA's LockBit advisory says leak sites show only the portion of victims who did not pay. The advisory also says publication dates can be months after the attack. Leak sites are real evidence, but they are incomplete and delayed.

## Lesson 4: The way in: brokers, stolen logins and edge devices

Most ransomware intrusions start with something that looks like a normal login. Coveware's Q3 2026 report ranks the entry routes it saw:

- phishing and social engineering: about 29 percent
- remote access compromise: 22 to 23 percent
- compromised credentials: 14 to 15 percent
- exploited software appliances and edge devices: 11 to 12 percent

Here is a small example. Months ago, infostealer malware on a home PC captured a contractor's VPN password, and the password was sold. Today someone logs in with the password from a rented server. The VPN asks for nothing else. To the firewall, the login is a contractor who starts work. To the attacker, the login is a foothold bought for a small fee.

The malware course introduced **initial access brokers**. This lesson is about the doors they sell.

**Edge devices** are the systems at the boundary between the internet and the internal network. Examples are VPN (virtual private network) gateways, remote desktop portals such as Citrix gateways, and firewalls. Edge devices are attractive to attackers for three reasons:

- They must be reachable from the internet.
- They handle logins, so they see credentials and sessions.
- They often run vendor firmware where defenders cannot install EDR (endpoint detection and response) agents.

Real routes from CISA advisories:

- **Akira** (AA24-109A, updated November 2025): access through VPNs without MFA (multi-factor authentication). Most of this access came through known flaws in Cisco devices, such as CVE-2020-3259, and through SonicWall CVE-2024-40766. Sometimes access came through compromised VPN credentials, "potentially by using initial access brokers", or through brute force.
- **Change Healthcare** (lesson 6): a stolen password on a Citrix remote access portal that had no MFA.
- **ALPHV affiliates** (AA23-353A): posing as IT or help desk staff on the phone or by SMS to get credentials. The authentication course showed this help-desk trick with Scattered Spider.

**Citrix Bleed: when MFA is not enough.** CVE-2023-4966 is a flaw in Citrix NetScaler ADC and Gateway appliances. The flaw let an attacker read memory that contained valid session cookies. CISA wrote advisory AA23-325A with input from Boeing. The advisory says LockBit 3.0 affiliates used the flaw to "bypass password requirements and multifactor authentication". The affiliates took over legitimate sessions.

The lesson is about what a patch does. A patch stops **new** leaks. A patch does not invalidate cookies that attackers **already** stole. [Tenable's write-up](https://www.tenable.com/blog/cve-2023-4966-citrixbleed-invalidate-sessions-to-prevent-compromise) quotes Citrix's own instruction to remove "any active or persistent sessions" after patching, with commands such as `kill aaa session -all`. CISA's advisory suggests rotating credentials for identities that used the appliance.

**Animation: Four doors into one network**
1. Percentages are the share of Coveware cases in Q3 2026 by entry route. Three of the four doors are identity problems, not software bugs.
2. Stolen password, no MFA: the Change Healthcare and Akira pattern. MFA on every remote access path closes this door.
3. Edge exploit: an unpatched appliance or a leaked session cookie (Citrix Bleed) skips both password and MFA. Patching plus killing sessions closes it.
4. Help desk social engineering: the caller gets a new MFA factor registered. Strong caller verification closes it; MFA alone does not.

Which controls close which door? The script below encodes the routes and the controls that each route needs, then checks combinations. A route stays open until **all** the controls it requires are present. For example, Citrix Bleed needs both the patch and the session kill.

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
*A simplified model of four real routes. Each control closes some doors, but no control closes all of them alone.*

**Patch first the doors that criminals already use.** CISA's [KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) has a field `knownRansomwareCampaignUse`. KEV means Known Exploited Vulnerabilities: flaws that attackers exploit in the wild, according to evidence that CISA has. In the copy we downloaded on 13 November 2026, the field was "Known" for 361 of 1,781 entries. Match your internet-facing inventory against the catalogue to get an evidence-based first patch list. The script below reads the real feed.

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

**Predict:** Look at the last line of the output. An internet-reachable ESXi host goes to the normal patch queue because its CVE is not in KEV. Is that the right decision?

*Answer:* No. KEV lists what CISA has confirmed, not everything that attackers exploit. CISA's ESXiArgs advisory (February 2023) says actors compromised over 3,800 ESXi servers. The actors likely used known vulnerabilities in unpatched or out-of-date ESXi. CISA told owners to patch, to disable the SLP service (Service Location Protocol) and to make sure the hypervisor is **not exposed to the internet**.

The real finding is the exposure itself: a hypervisor management interface should never be reachable from the internet. KEV is the minimum list for prioritising, not the full list.

> **warn:** MFA is necessary, but it is not enough. Session theft (Citrix Bleed), help desk resets and unpatched appliances all bypass a login with a password and a code. Close each door with the control that fits it. Verify by testing, not by policy.

**Quiz:** You patch your NetScaler gateway for Citrix Bleed on the day the fix ships. Why might an attacker still log in tomorrow without a password or MFA?
A. The patch takes 24 hours to activate
B. Session cookies stolen before the patch remain valid until the sessions are killed
C. Patching resets MFA enrolments
D. The gateway falls back to NTLM after patching

*Answer:* B. Session cookies stolen before the patch remain valid until the sessions are killed. The flaw leaked session cookies from memory. Patching stops new leaks, but it does not end sessions created before the patch. Citrix told customers to remove all active and persistent sessions after updating. CISA suggests rotating credentials of users who came through the appliance.

**Quiz:** A help desk agent resets MFA for a caller who knows the employee's name, ID and manager. Which control from the script closes this route?
A. MFA everywhere
B. Patching KEV vulnerabilities
C. Killing VPN sessions
D. Strong caller verification at the help desk

*Answer:* D. Strong caller verification at the help desk. The route does not attack the login technology. It asks a person to issue a new factor. Only a verification process that an attacker cannot pass with public or stolen facts closes this route. Examples are a call-back to a number on file, or approval by the manager.

## Lesson 5: Inside: from one login to Domain Admin to the hypervisor

Getting in is only the start. Before an affiliate can demand a ransom, they need four things:

- control of identity (usually domain admin in Active Directory, or AD)
- a copy of valuable data
- a way to stop recovery (the backups)
- a way to encrypt a lot very quickly

The time these steps take is the defender's window. At Change Healthcare, nine days passed between the stolen login and the ransomware. The window can be far shorter. CISA reports Akira affiliates who exfiltrated data just over two hours after they got in.

Here is a tiny example of the pattern that CISA's advisories describe:

1. Day 1: a VPN login.
2. Day 2: AD enumeration, and a remote access tool installed for persistence.
3. Day 4: the credentials of a domain admin.
4. Day 6: data copied to cloud storage.
5. Day 8: the backup consoles and the virtualisation platform.
6. Day 9: encryption of the hypervisors at night.

Here are the stages, with their ATT&CK technique IDs. MITRE ATT&CK (Adversarial Tactics, Techniques and Common Knowledge) comes from the logging course.

- **Discovery**: the attacker maps AD and finds admins with `net` commands, AdFind (an AD query tool) and BloodHound. Sources: the Conti playbook per Talos, and the LockBit tool list per CISA.
- **Credential access**: Kerberoasting (Conti, per CISA). Copying NTDS.dit (the AD database) and the SYSTEM registry hive to extract every hash (Akira). Dumping LSASS memory with ProcDump, a Sysinternals dump tool (LockBit). The AD course covered these techniques.

- **Persistence**: legitimate remote access tools such as AnyDesk, ScreenConnect or LogMeIn (T1219 Remote Access Tools). These tools blend in with IT support.
- **Exfiltration**: Rclone, "a command-line program to manage files on cloud storage" (its own description), or MEGA sync, to upload to cloud storage (T1567.002).
- **Backups**: Akira exploited Veeam Backup & Replication (CVE-2024-40711). Akira also used scripts to pull stored credentials from Veeam.
- **Impact**: the attacker stops recovery (T1490 Inhibit System Recovery), then encrypts (T1486 Data Encrypted for Impact).

**Animation: A composite intrusion, day by day (simplified, from CISA advisories)**
1. Day 0 to 1: a VPN login with a bought password. Nothing has been broken yet; this looks like a user.
2. Days 1 to 4: AD discovery and a remote access tool for persistence, then credential theft up to domain admin. Detection here costs the least.
3. Days 5 to 7: data is uploaded to cloud storage. Once this finishes, the second extortion lever exists whatever happens next.
4. Days 7 to 9: backup console and hypervisor admin. With both, one night of encryption takes down every virtual machine and the means to restore them.

**Why hypervisors.** ESXi (VMware Elastic Sky X Integrated, as CISA's advisories expand it) is a **bare-metal hypervisor**. It is installed directly on a physical server and runs many virtual machines (VMs). Microsoft explains the appeal: encryption of the ESXi file system gives "one-click mass encryption" of every hosted VM. Microsoft Incident Response engagements that involved ESXi had more than doubled in three years. CISA dates LockBit's Linux-ESXi encryptor to October 2021.

**CVE-2024-37085, ESX Admins.** Microsoft saw ransomware operators create a domain group named "ESX Admins" and add their own account to it. AD-joined ESXi hosts gave full admin rights to the members of a domain group with that **name**. A host did not check that the group existed when the host joined the domain. The host also matched the group by name, not by SID. A SID is the unique security identifier that Windows really checks, as the Windows course showed.

So any domain user who could create a group could become hypervisor admin. VMware fixed the flaw in ESXi 8.0 Update 3. Broadcom planned no patch for ESXi 7.0 (VMSA-2024-0013), so on ESXi 7.0 the setting below is the fix. Microsoft also advised two steps: change the setting `Config.HostAgent.plugins.hostsvc.esxAdminsGroupAutoAdd`, and alert on the group name.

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
*Read-only checks for a domain with ESXi hosts. A new or unexpected ESX Admins group is an alert, not a curiosity. Microsoft Defender also raises 'Suspicious modifications to ESX Admins group'. If no such group exists, the second command fails with an error, which is the good outcome.*

> **key:** Three systems decide whether an affiliate can hold you to ransom: identity (AD), backups and the virtualisation platform. Treat all three as Tier 0, the top tier from the AD course. Tier 0 means separate admin accounts, separate authentication, and no path from ordinary domain accounts.

**Quiz:** Why did CVE-2024-37085 let any domain user who could create groups become an ESXi administrator?
A. ESXi stored the root password in AD
B. Domain users are local admins on ESXi by default
C. ESXi trusted a group by its name, so a new group called ESX Admins got full admin rights
D. The group's SID was hard-coded in ESXi

*Answer:* C. ESXi trusted a group by its name, so a new group called ESX Admins got full admin rights. Microsoft found that domain-joined ESXi gave full admin to members of a group named ESX Admins. ESXi did not check that the group existed beforehand, and it matched the group by name, not SID. So a new group with that name was enough.

**Quiz:** In the composite timeline, which stage gives the attacker the second extortion lever, even if the defenders stop everything after it?
A. The VPN login
B. The upload of data to cloud storage
C. AD discovery
D. Hypervisor encryption

*Answer:* B. The upload of data to cloud storage. After the data leaves, the threat to publish it exists, whether or not encryption ever happens. For this reason, exfiltration detection (unusual uploads, tools like Rclone) belongs in ransomware defence.

## Lesson 6: Case: Change Healthcare and ALPHV, February 2024

**Change Healthcare** is part of Optum, a UnitedHealth Group business. In the words of UnitedHealth's CEO, Andrew Witty, Change Healthcare lets "information, claims and payments" flow between doctors, pharmacists, health plans and governments. Witty said that when Change Healthcare stopped, pharmacists had to submit claims manually, and some rural practices struggled to make payroll.

Witty's written testimony to the US Senate Finance Committee on 1 May 2024 gives the company's account. On 12 February 2024, "criminals used compromised credentials to remotely access a Change Healthcare Citrix portal, an application used to enable remote access to desktops. The portal did not have multi-factor authentication." The attackers moved laterally (from system to system inside the network) and exfiltrated data. They deployed ransomware nine days later, on the morning of 21 February. The group that calls itself ALPHV or BlackCat claimed the attack.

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

**Containment first, entry point unknown.** Witty testified that the company "immediately severed connectivity with Change's data centers". The company did so while "not knowing the entry point of the attack at the time". It accepted severe disruption to stop the spread, and it contacted the FBI within hours. These are the containment trade-offs from the incident response course, at national scale.

**Rebuild, not clean.** Teams from Mandiant, Palo Alto Networks, Google, Microsoft, Cisco, Amazon and others rebuilt the environment "from the ground up". They "replaced thousands of laptops, rotated credentials, rebuilt Change Healthcare's data center network and core services, and added new server capacity". They delivered a new environment "in just weeks".

**Restore by patient impact.** The company gave restoration priority to "pharmacy, provider payments and claims". By 7 March, 99 percent of pre-incident pharmacies could process claims. At the hearing, payment processing was at about 86 percent. By 26 April, UnitedHealth had advanced over USD 6.5 billion to providers in accelerated payments and interest-free loans.

**Animation: Change Healthcare, days from the stolen login**
1. Days 0 to 9: inside through a Citrix portal without MFA, lateral movement and exfiltration. Nobody noticed in time.
2. Day 9: ransomware runs. Change cuts its data centres off and calls the FBI. Then a rebuild from the ground up, pharmacy first.
3. Day 18: about USD 22 million reaches an ALPHV wallet (Krebs). Day 20: the affiliate says ALPHV kept it all, and still holds the data.
4. Day 56: a second group, RansomHub, claims 4 TB of the same data and demands payment. Restoration continues; payments near 86% by day 79.

**The payment did not buy the data back.** Witty testified that "the decision to pay a ransom was mine". Krebs reported the payment of roughly USD 22 million. ALPHV kept the money from its affiliate, and the affiliate kept the data (lesson 2).

On 8 April 2024, The Register reported a claim by a newer group, **RansomHub**. RansomHub claimed 4 TB of Change Healthcare data, probably from the February attack. The group demanded payment within 12 days, or it would sell the data. [UnitedHealth said](https://www.unitedhealthgroup.com/newsroom/2024/2024-04-22-uhg-updates-on-change-healthcare-cyberattack.html) that 22 screenshots, allegedly from the files, were posted for about a week.

**The scale.** In January 2025, UnitedHealth put the number of people affected at about 190 million. UnitedHealth had spent USD 3.1 billion in 2024 to respond to the attack (Healthcare Dive). On 31 July 2025, Change Healthcare gave a final count to the Office for Civil Rights of HHS (the US health department). The final count was about 192.7 million (as [reported by CyberInsider](https://cyberinsider.com/change-healthcare-revises-breach-impact-to-192-7-million-individuals/)).

> **warn:** One remote access portal without MFA, at one subsidiary, gave a criminal nine quiet days. Make an inventory of every remote access path: VPNs, Citrix, RDP gateways, vendor portals and the systems of acquired companies. Enforce MFA on all of them. Then test that MFA is enforced.

**Predict:** Change Healthcare paid about USD 22 million. Name two reasons the payment did not end the data threat.

*Answer:* 1. **The payment went to the wrong party.** The core kept the money, and the affiliate who held the data was not paid. So the affiliate had every reason to sell or reuse the data. The April demand from RansomHub matches that outcome.
2. **Nobody can verify deletion.** Even when criminals honour a deal, a copy can survive with another member or partner. Operation Cronos found that LockBit kept data of victims who paid.

The notification duty also remained. The data had left, so about 190 million people had to be told, payment or not.

**Quiz:** Witty testified that the company cut connectivity to its data centres before it knew how the attackers got in. What is the main justification?
A. The entry point and spread were unknown, so isolating everything was the surest way to stop the malware reaching other parts of the health system
B. It preserved evidence on the encrypted servers
C. It forced the attackers to lower the ransom
D. It is required by HIPAA (the US Health Insurance Portability and Accountability Act)

*Answer:* A. The entry point and spread were unknown, so isolating everything was the surest way to stop the malware reaching other parts of the health system. Witty said the company made the cut to eliminate the potential for further infection. Witty also said that no spread beyond Change was found. Broad isolation costs availability, but it buys certainty when the scope is unknown. Colonial Pipeline used the same reasoning. The cut was not mainly about evidence or price.

**Quiz:** Which single control would most directly have blocked the initial access Witty described?
A. Immutable backups
B. A data leak site monitoring service
C. Faster pharmacy restoration
D. MFA on the Citrix remote access portal

*Answer:* D. MFA on the Citrix remote access portal. The entry was a stolen password on a portal that did not require MFA. Backups and monitoring matter for impact and response, but they do not stop the login.

## Lesson 7: Case: Kaseya VSA and REvil, July 2021: one tool, many victims

A **managed service provider** (MSP) runs IT for other companies: patching, backups and monitoring. To do this work at scale, MSPs use **RMM** software (remote monitoring and management). RMM puts an agent on every customer machine. One server controls all the agents and can run any script as administrator. That is exactly what an attacker wants: one console that commands thousands of machines across hundreds of companies, through a channel everyone trusts.

Kaseya **VSA** is such a product. CISA's KEV (Known Exploited Vulnerabilities catalog) lists it as Virtual System/Server Administrator. Customers ran VSA either as Kaseya's cloud service or on their own servers ("on-premises").

**What happened.** On Friday 2 July 2021, affiliates of REvil (also called Sodinokibi) attacked internet-facing on-premises VSA servers. Truesec, a security firm whose responders examined victims, published the attack chain on 6 July:

1. **Authentication bypass** in the page `/dl.asp`. The bug class is CWE-304, a missing critical step in authentication. CWE (Common Weakness Enumeration) is MITRE's catalogue of bug types.
2. **Unrestricted file upload** (CWE-434) to place files on the server. This step also bypassed request forgery protection (CWE-352).
3. **Code injection** (CWE-94) to run one of those files on the server.
4. New Kaseya **procedures** (VSA's scripted jobs) that copied the ransomware to managed machines and ran it. Then the attackers removed logs.

One of the bugs, CVE-2021-30116, is a credential disclosure in VSA before version 9.5.7. The Dutch Institute for Vulnerability Disclosure (DIVD), a volunteer group, had already reported these flaws to Kaseya. Kaseya was working on a patch. DIVD wrote: "we were beaten by REvil in the final sprint".

The authentication flaw is a classic logic bug that is worth study. Truesec's pseudocode shows `dl.asp` comparing the submitted password against several stored values:

- If one specific comparison matched, login failed.
- If **none** matched, the final `else` set login to OK.

So a request that named a valid agent GUID but carried **no password at all** fell through every check into "allowed". This pattern is **failing open**: the default outcome is permission. Below is a simplified Python model of that shape (not Kaseya's code) and the fail-closed fix.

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
*A simplified model of the logic that Truesec described. The fix works because the only path to True is a positive match against an expected value. The function denies everything else, including no input.*

**Scale and response.** Kaseya told customers to shut down on-premises VSA servers immediately. The reason was that "one of the first things the attacker does is shut off administrative access to the VSA". Kaseya also took its cloud service offline as a precaution.

Kaseya later counted fewer than 60 directly compromised customers, all on-premises, and fewer than 1,500 downstream businesses. DIVD scanned the internet and notified owners. Reachable VSA servers fell from over 2,200 to under 140 in 48 hours. Kaseya released the on-premises patch on 11 July (CISA).

On 22 July, Kaseya announced that it had obtained a **universal decryptor** from "a third party". Emsisoft confirmed that the decryptor worked. Kaseya stated that it "did not pay a ransom" directly or indirectly. Yaroslav Vasinskyi, accused of the Kaseya attack, was arrested in Poland in October 2021. In May 2024, a US court sentenced Vasinskyi to 13 years and 7 months ([SecurityWeek](https://www.securityweek.com/ukrainian-revil-ransomware-affiliate-gets-13-years-in-us-prison/)).

> **key:** Any tool that can run code on many machines is Tier 0. Examples are RMM, patch management, EDR consoles and software deployment. Keep such a tool off the internet, behind MFA and a dedicated admin network. Watch the tool as closely as a domain controller. CISA's MSP guidance adds three points:
> 
> - Keep MSP accounts out of admin groups.
> - Use a dedicated VPN for MSP traffic.
> - Log the MSP's activity into the customer's own monitoring.

**Quiz:** Why did attacking roughly 60 VSA servers affect around 1,500 businesses?
A. REvil used a worm that spread between companies over the internet
B. Many VSA customers were MSPs, and VSA procedures pushed the ransomware to every machine they managed
C. Kaseya's cloud service was compromised
D. The ransomware spread through shared Wi-Fi

*Answer:* B. Many VSA customers were MSPs, and VSA procedures pushed the ransomware to every machine they managed. VSA is a remote management tool, and its scripted procedures run as admin on managed machines. So a compromise of the VSA server of an MSP reached all of that MSP's customers. Kaseya found no evidence that its SaaS service was compromised.

**Quiz:** Which change would fix the fail-open pattern in the model?
A. Add another elif comparing against a third hash
B. Hash the empty password before comparing
C. Make the final else return False and require a positive match to return True
D. Log failed logins

*Answer:* C. Make the final else return False and require a positive match to return True. Fail-closed means that the only way to succeed is to pass a check. The code denies everything else, including missing input. More comparisons keep the permissive default. Logging detects the bypass but does not prevent it.

## Lesson 8: Inside a crew: what the Conti playbook taught defenders

The malware course read Conti's leaked **chat logs** (2022) to see how the organisation worked. A year earlier, a smaller leak showed the **work instructions**. In 2021, a disgruntled Conti affiliate posted the group's training material: a playbook for affiliates and the tools it referenced. Cisco Talos had native speakers translate the playbook in full. Talos published the translation on 2 September 2021.

Talos's main finding is uncomfortable. The instructions were "meticulous and easy to follow", so "some adversaries who are very new to the malware scene could follow this playbook to compromise a major, enterprise network with relatively little experience". Ransomware at scale does not need elite hackers. It needs a manual and access. For a defender, the same manual is a test plan. Every step the manual teaches is a behaviour you can rehearse detecting.

The playbook and a joint advisory describe the steps below. The advisory is AA21-265A from CISA, the FBI and the NSA (US National Security Agency), published in September 2021. It counted over 400 Conti attacks by then.

- **Way in**: spearphishing with attachments that drop loader malware (TrickBot, IcedID) or Cobalt Strike. Stolen or weak RDP (Remote Desktop Protocol) credentials. Phone calls. Fake software that the attackers promote through search engine optimisation. Other malware networks. Vulnerable external assets.


- **Find the admins**: `net` commands and **AdFind** (a free AD query tool) list users and groups. The playbook even used LinkedIn to find people with privileged roles. Talos notes that US and EU networks were easier, because AD comments described the roles.
- **Get privileges**: Kerberoasting, the 2017 SMB bugs, PrintNightmare (CVE-2021-34527) and Zerologon (CVE-2020-1472). The playbook explained Zerologon inside Cobalt Strike.
- **Stay and spread**: Cobalt Strike, legitimate RMM and remote desktop software as backdoors, Sysinternals tools and Mimikatz. Cobalt Strike is a commercial red-team framework. Talos found a cracked version 4.3 in the leak.
- **Blind the defenders**: GMER, marketed as an "anti-rootkit" tool, to find and stop antivirus.
- **Steal**: Rclone for exfiltration, then encryption and double extortion.

**Animation: Playbook step against where defenders can see it (1 = good signal)**
1. Each step of the manual leaves evidence somewhere. Rows are playbook steps; columns are telemetry: EDR process events, domain controller logs, egress proxy logs, the mail gateway.
2. Domain controller logs catch the identity steps: 4769 with RC4 for Kerberoasting, Netlogon events for Zerologon, the events the AD course mapped.
3. EDR process telemetry (Sysmon event 1, Windows 4688) sees the tools: AdFind, GMER, AnyDesk, Rclone. Talos: GMER is old, so hash matching works.
4. Rclone and RMM tools also show up at the egress: large uploads to cloud storage, new remote-access destinations. Two independent sources for the same step.

Turn the list into a hunt. The script below scans process creation events for tools that the playbook names. The script allows the one host where IT legitimately runs AnyDesk. It escalates a host that shows **several different stages**. One tool alone may come from an administrator. But discovery plus persistence plus exfiltration on the same server at night is an intrusion.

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
*Synthetic events. Attackers can evade a match on file names by renaming the file. Production rules also use hashes, signatures and command-line patterns, as the logging course showed with Sigma.*

> **tip:** Use leaked playbooks and CISA's #StopRansomware advisories as purple-team scripts. Purple team is the logging course's term for attack and defence teams that test together. In a lab, run the benign equivalent of each step, such as an AdFind query or an upload to a test bucket. Then confirm that an alert fires and that someone responds.

**Predict:** The leaker said Conti paid its 'pentesters' about USD 1,500. CISA thought Conti paid deployers a wage, not a share. What does a wage model suggest about the people who run the intrusion?

*Answer:* They are workers who follow instructions, and they are not necessarily experts. That explains why the manual is so detailed. It also explains why the same tools and steps appear again and again across victims. For defenders, that is good news: predictable behaviour is detectable behaviour. A control that breaks one step of the manual breaks it for every operator who follows the manual. Examples are no AdFind on servers, no unapproved RMM, and no Rclone through the proxy.

**Quiz:** Talos suggested monitoring for GMER. Why is GMER a strong signal?
A. The playbook used it to stop antivirus, it is rarely used legitimately, and its hashes were stable because it had not been updated for years
B. GMER is malware that encrypts files
C. GMER is only available on Linux
D. Every Windows update removes GMER

*Answer:* A. The playbook used it to stop antivirus, it is rarely used legitimately, and its hashes were stable because it had not been updated for years. Talos wrote that attackers used GMER, marketed as an anti-rootkit tool, to identify and stop security software. GMER had not been updated in years, so hash-based tracking was easy and effective. GMER on a server is a precursor to ransomware.

**Quiz:** Why does the hunt escalate SRV-FILE-1 but only review SRV-APP-4?
A. SRV-FILE-1 is a file server and those are always critical
B. SRV-FILE-1 shows three different stages of the playbook in a few hours, and SRV-APP-4 shows one tool
C. GMER is less dangerous than AdFind
D. SRV-APP-4 is on the allowlist

*Answer:* B. SRV-FILE-1 shows three different stages of the playbook in a few hours, and SRV-APP-4 shows one tool. Several stages together raise confidence, as the correlation rules in the logging course did. Discovery, persistence and exfiltration together form the attack chain. A single tool may have an innocent explanation. The hunt still reviews that host and does not ignore it.

## Lesson 9: Hardening that blocks each step of the ransomware path

Hardening lists are long, but ransomware paths are short. So ask a more useful question about the path from lessons 4 to 8. Which control breaks which step? What does the attacker need that we can deny?

Here is a tiny example. The path has four steps:

1. The attacker logs in with a stolen VPN password.
2. They use AdFind and Kerberoasting to become domain admin.
3. They use the ESX Admins trick on domain-joined hypervisors.
4. They encrypt the systems.

MFA on the VPN breaks step 1. Strong service account passwords (or gMSAs from the AD course) break step 2. ESXi hosts that do not take admin rights from AD break step 3. An attacker can bypass each control alone. Together, the controls force the attacker to find several independent new tricks. Each attempt is a chance for defenders to see them.

**Entry** (CISA's Akira advisory puts the first two items at the top of its list):

- Patch **known exploited vulnerabilities** first, starting with internet-facing systems. After token-leak bugs, kill sessions and rotate credentials.
- Enforce **phishing-resistant MFA** (FIDO2 security keys and passkeys from the authentication course) on every remote access path, including webmail and VPN.
- Make sure that no RDP, hypervisor or backup console is reachable from the internet.
- Use help desk identity checks that a caller with stolen personal facts cannot pass (Mandiant's guidance, below).

**Privilege** (from the AD course and CISA's guide): use tiered admin accounts, and put privileged accounts in Protected Users. Use LAPS, and give no service account a human password. Review accounts every quarter, especially RMM and third-party accounts.

**Spread and theft**: segment the network so that servers cannot reach each other freely. Allow only approved remote access tools. Monitor outbound traffic against a baseline (CISA's MSP guidance). Block direct uploads from servers to consumer cloud storage.

**Hypervisors and management planes.** In 2025, Mandiant published hardening guidance against UNC3944, its name for the Scattered Spider cluster. The guidance says to:

- isolate ESXi hosts and vCenter (VMware's central management server), and restrict access to them;
- **unbind** administrative authentication for virtualisation platforms from the central identity provider, and use local accounts with randomised per-host root passwords;
- disable or restrict SSH;
- enable **lockdown mode** on all ESXi hosts;
- make VM backups isolated and immutable, and monitor authentication to these platforms.

Broadcom's knowledge base explains lockdown mode (Broadcom has owned VMware since November 2023). Lockdown mode limits direct access, so administrators manage the host through vCenter. In strict mode, the host even stops the local console service.

Microsoft's advice for CVE-2024-37085 adds two points. First, patch. Second, if you do not want AD-based admin, turn off the ESX Admins auto-add setting and alert on that group name. Also send ESXi logs to the SIEM (security information and event management: the central platform that collects and searches logs).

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
*Synthetic inventory. In a real environment, the values come from vCenter or from a configuration management export.*

**Animation: Controls against path steps (1 = breaks that step)**
1. Columns: entry, domain admin, persistence, exfiltration, hypervisor, stopping recovery. Rows: phishing-resistant MFA, patch KEV plus kill sessions, help desk checks, tiering, approved RMM, egress baseline, ESXi off AD, immutable backups.
2. Entry needs three controls for the four doors of lesson 4: patching (with session kills) covers both the appliance bug and Citrix Bleed. Missing any one leaves a door open. No row covers more than two steps.
3. Even if entry and domain admin fall, separating the hypervisor and the backups from AD keeps the last two steps closed: the attack becomes a data theft, not a shutdown.

> **warn:** Joining hypervisors, backup servers and RMM consoles to the production domain feels tidy. But it gives whoever owns AD control of everything at once. Separate authentication for these systems is the single design choice that most often decides one thing: whether a domain compromise becomes a business-ending outage.

**Quiz:** An organisation enforces MFA on its VPN, but its ESXi hosts take admin rights from AD. An attacker phishes a help desk into resetting an employee's MFA. Later, the attacker becomes domain admin. Which control from the matrix would still stop mass VM encryption?
A. Phishing-resistant MFA on the VPN
B. Egress baselining
C. Approved RMM only
D. ESXi admin authentication separated from AD, with lockdown mode

*Answer:* D. ESXi admin authentication separated from AD, with lockdown mode. Once the attacker owns AD, any system that trusts AD for admin rights falls with AD. ESXi hosts with local, per-host credentials and lockdown mode do not fall. The other controls address earlier steps, and the attacker already passed those steps.

**Quiz:** Which esx-07 finding should you fix first?
A. SSH enabled
B. Lockdown mode off
C. Reachable from the internet
D. All three equally

*Answer:* C. Reachable from the internet. Internet exposure lets anyone try known bugs and logins. CISA's ESXiArgs advisory counted over 3,800 compromised ESXi servers. The advisory told owners to take hypervisors off the internet. SSH and lockdown mode matter, but they reduce risk from inside the network. Exposure invites the whole internet.

## Lesson 10: Backups that survive an attacker with Domain Admin

A backup only helps if it survives the attacker. CISA's guide warns that "many ransomware variants attempt to find and subsequently delete or encrypt accessible backups". Lesson 5 showed Akira exploiting Veeam Backup & Replication and extracting credentials from it. Crews attack backups before encryption, because a victim who can restore will not pay.

Here is a tiny example. A company backs up every night to a domain-joined backup server. The server writes to a NAS (network-attached storage) share that domain admins can reach. The company also keeps VM snapshots on the same ESXi hosts. An attacker with domain admin and ESXi admin rights deletes the snapshots, wipes the backup jobs and encrypts the NAS. The company had three copies but one failure domain (a set of systems that fail together), because all three copies trusted the same identity.

Four things make a copy survive, from CISA's guide and Mandiant's guidance:

- **Separate credentials**: use unique accounts for backup infrastructure, with MFA, that are not integrated with the identity provider (Mandiant). Domain admin should mean nothing to the backup system.
- **Separate network**: put backup servers in a dedicated network, and restrict inbound access to admin interfaces (Mandiant).
- **Offline or immutable**: CISA asks for "offline, encrypted backups" that you test regularly. Nobody can change or delete **immutable** storage before a retention date, not even an administrator.
- **Tested**: regularly test "the availability and integrity of backups in a disaster recovery scenario" (CISA). Validate protection by simulating an attacker (Mandiant).

The classic baseline is CISA's **3-2-1 rule**: 3 copies (the original and 2 backups), on 2 media types, with 1 offsite. Against ransomware, at least one copy must also be offline or immutable. Replication is not backup, as the incident response course showed with Maersk's domain controllers.

**How immutability works in one real product.** Amazon S3 Object Lock stores objects in a WORM model (write once, read many). Object Lock has two retention modes:

- **Governance mode**: most users cannot delete or overwrite a locked version. But anyone with the `s3:BypassGovernanceRetention` permission can do so if they send a special header.
- **Compliance mode**: no user can delete or overwrite a locked version before its retention date, "including the root user". Nobody can shorten the retention period. AWS notes "the only way to delete an object under the compliance mode before its retention date expires is to delete the associated AWS account".

So put immutable backups in a separate account, and keep the credentials of that account away from production. CISA adds a caution: use immutable storage carefully. Immutable storage may not meet some regulations, and misconfiguration "can impose significant cost". You also keep paying for data that you cannot delete.

**Animation: Which copies survive? (from the script below)**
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
*Simplified model: a copy does not survive if the attacker holds any access that can delete or encrypt it. The design goal is copies whose killers are disjoint from everything that production identity can reach.*

**Back up the ability to rebuild, not only data.** CISA's guide asks for these items:

- golden images (pre-configured operating system templates);
- infrastructure-as-code templates, kept offline;
- network diagrams and asset lists, stored offline and on paper;
- copies of source code or executables, with escrow and license agreements.

Microsoft's forest recovery guide asks for regular backups of at least two writable domain controllers per domain. The guide also asks you to keep the Administrator and DSRM (Directory Services Restore Mode) passwords for as long as those backups are valid. The tombstone lifetime (how long AD keeps deleted objects) limits how long the backups stay valid.

**Prove it** against two targets from NIST SP 800-34:

- the **RPO** (recovery point objective): the point in time to which you must recover data;
- the **RTO** (recovery time objective): how long a system can be down before the mission suffers.

A restore test should answer three questions. How long did the restore take? Did the restore come from the copy that would survive scenario B? Could the people doing it work without the production domain?

> **key:** A backup survives only if the credentials, network and storage that protect it are independent of production identity. Keep at least one copy immutable in a separate account, or offline. Back up AD and the rebuild tooling too, and time real restores.

**Quiz:** Your backups go to an S3 bucket with Object Lock in governance mode. The backup server's IAM role has s3:BypassGovernanceRetention. An attacker owns the backup server. Are the backups safe?
A. No: with that permission the role can override governance retention and delete the objects
B. Yes: Object Lock always prevents deletion
C. Yes, because only the root user can delete objects
D. No, because Object Lock does not work with backups

*Answer:* A. No: with that permission the role can override governance retention and delete the objects. AWS documents that principals with s3:BypassGovernanceRetention can override governance mode if they send the bypass header. The fix is compliance mode. At the least, remove that permission from anything production can reach, ideally in a separate account.

**Quiz:** Why does the model say VM snapshots on the same ESXi hosts are lost in scenario A?
A. Snapshots are always encrypted by ransomware first
B. They live on the platform the attacker controls, so the same access that encrypts the VMs deletes the snapshots
C. Snapshots expire after 24 hours
D. AD stores the snapshot keys

*Answer:* B. They live on the platform the attacker controls, so the same access that encrypts the VMs deletes the snapshots. A copy inside the failure domain shares the fate of that domain. Snapshots are useful for quick rollbacks, but not as a ransomware recovery copy.

## Lesson 11: The ransom decision: negotiation, proof of life and sanctions

The incident response course covered three topics: who decides on payment, the strict-liability sanctions rule of OFAC, and law enforcement reporting. OFAC is the US Treasury's Office of Foreign Assets Control. This lesson looks at what a payment buys, because both things on offer can fail.

A ransom buys two different products:

- **A decryptor** restores availability, if it works.
- **A promise** to delete stolen data addresses confidentiality, if the criminals keep it.

You can test the decryptor a little. You cannot test the promise at all.

Here is a tiny example. A company tests the criminals' decryptor on three small files, and all three decrypt. The company pays. Then the decryptor fails on every database file over 1 GB. Nothing in the test would have shown that failure.

**What a decryptor holds.** Ransomware such as Akira uses **hybrid encryption** (CISA: ChaCha20 for file contents, RSA for keys).

Each file gets a fresh symmetric key. The ransomware encrypts that key with the attacker's public key and stores it with the file, often in a footer. The decryptor holds the matching private key. If the footer is missing, or the public key is corrupt, nobody can recover the file.

**Decryptors break.** Coveware analysed two families:

- **Obscura** (November 2025): when Obscura encrypts large files, it fails to write the per-file key into the file's footer. For files over 1 GB, it never creates the footer. So those files are "permanently unrecoverable", even with a paid decryptor.
- [**Nitrogen**](https://coveware.com/2026/02/nitrogen-ransomware-esxi-malware-has-a-bug/) (February 2026): a coding mistake in the ESXi encryptor overwrote 4 bytes of the public key on the stack. So Nitrogen encrypted files to a key that nobody holds. "The threat actor themselves will be unable to decrypt the files".

Coveware notes that "proof of life" tests "usually involve sending a small encrypted file". In these tests, the actor decrypts sample files to show that it can. But "large files are the most likely to be damaged". Coveware's 2025 report adds that decryption tools are worse than ever, as skilled developers leave the ransomware scene.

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
*Choose test files by size class and business priority, so that the test covers the files you need. If an actor refuses to decrypt a large file, you have learned something important.*

**Animation: A ransom negotiation, from the victim's side**
1. The note points to a chat portal. Counsel reports to law enforcement early and asks about known decryptors and the group's sanctions status.
2. The negotiator buys time and asks for proof of life across size classes, including a file over 1 GB. The actor returns only the two small files: the refusal is itself a warning.
3. Sanctions screening: in the US, paying a designated person (for example LockBit's leader, designated in May 2024) can breach OFAC rules.
4. Restore estimate from IR: if surviving backups can restore the critical systems, the decryptor's value drops to the data that cannot be restored.

**Criminals do not keep promises reliably.** Operation Cronos found that LockBit held data of victims who had paid. Coveware reported that Hive victims who had paid later appeared on the leak site of Hunters International. Criminals re-extorted Change Healthcare (lesson 6).

Coveware's Q3 2026 report says that paying "rarely alleviates regulatory or legal notification obligations". The report says that deletion promises "cannot be verified". It recommends treating data-only extortion "primarily as legal, governance, and communications crises".

**Free alternatives exist.** Kaseya got a universal decryptor without paying (lesson 7). The [No More Ransom](https://www.nomoreransom.org/en/about-the-project.html) project publishes free decryptors for families with known flaws or seized keys. Four partners set up the project: the Dutch police's National High Tech Crime Unit, Europol's European Cybercrime Centre, Kaspersky and McAfee. Check No More Ransom, and ask law enforcement, before any decision.

**The law is tightening.** On 7 May 2024, the US Treasury designated Dmitry Khoroshev, a leader of LockBit, for sanctions. After a designation, the OFAC regime prohibits payments that reach that person. The incident response course explained that regime.

On 22 July 2025, the UK government announced that it would take forward three measures:

- a ban on ransom payments by public sector bodies and operators of critical national infrastructure (including the NHS, local councils and schools);
- a requirement for other businesses to notify the government before they pay;
- a mandatory reporting regime, which the government is still developing.

Announcements are not law. Check the current status in your jurisdiction with counsel.

> **warn:** A passed proof-of-life test proves only that the actor can decrypt the files tested. Test every size class you need, especially the largest databases and virtual disks. Weigh the price of the decryptor against what your surviving backups can already restore.

**Quiz:** A decryptor passes proof of life on three small files. Which risk does this test NOT cover?
A. That the actor has the private key at all
B. That the actor is reachable by chat
C. That large files were encrypted correctly, as Obscura's missing footer for files over 1 GB showed
D. That the files were encrypted

*Answer:* C. That large files were encrypted correctly, as Obscura's missing footer for files over 1 GB showed. Coveware's Obscura and Nitrogen analyses show encryption bugs that hit large files or whole platforms. A small-file test shows that the actor holds a working key for those files only.

**Quiz:** Since 7 May 2024, why is a payment to a LockBit affiliate a much larger legal risk for a US company?
A. Cryptocurrency payments became illegal in the US
B. The UK ban applies to US companies
C. The FBI must approve every ransom payment
D. The US Treasury designated LockBit's leader, and payments that reach a designated person can violate OFAC rules on a strict liability basis

*Answer:* D. The US Treasury designated LockBit's leader, and payments that reach a designated person can violate OFAC rules on a strict liability basis. Under LockBit's model, the affiliate receives the ransom and sends the core its cut (lesson 1). So part of any payment reaches the designated leader. OFAC rules prohibit dealings with designated persons on a strict liability basis. Cooperation with law enforcement is a mitigating factor. US law does not ban cryptocurrency or require FBI approval. The UK announcement does not bind US firms.

## Lesson 12: Recovery sequencing: identity first, then the business

A restore in the wrong order rebuilds the attacker's access. Suppose that you bring back file servers while the attacker still holds a domain admin password. The attacker encrypts the file servers again. Or suppose that you restore a domain controller from a backup taken after the attacker added a backdoor account. The backdoor comes back with the restore.

CISA's guide states the core rules. Restore systems:

- "on a clean network";
- by a **predefined critical asset list** (systems for health and safety, revenue and other critical services);
- from offline backups;
- without reinfecting clean systems. For example, put only clean systems on a new recovery VLAN (a virtual LAN that separates traffic on shared switches).

Before you rebuild, look for **precursor malware** (Bumblebee, Emotet, QakBot and others in CISA's list). CISA explains why: "a ransomware event may be evidence of a previous, unresolved network compromise".

**Identity first.** Every other system authenticates against AD. So you restore AD first, and with the most care. Microsoft's forest recovery guide outlines the steps:

1. **Identify** the problem. Total forest recovery should be the last option.
2. **Decide how**. Pick backups "taken a few days before" the failure. The choice trades recency against the risk of "reintroducing dangerous data". Shut down all writable DCs (domain controllers) so that nothing replicates back.
3. **Initial recovery in isolation**. Restore one DC per domain and clean it. Reconnect the domains and reset privileged accounts (the AD course covered the double krbtgt reset).
4. **Redeploy** the remaining DCs. Then **clean up** name resolution and line-of-business apps.

If attackers compromised the AD database itself, Microsoft adds two steps. Create a new KDS root key (the Key Distribution Service key behind gMSA passwords). Then recreate the gMSAs (group managed service accounts).

Maersk's recovery depended on one surviving DC, as the incident response course told. A rehearsed plan and an isolated, tested AD backup remove the need for luck.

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
*graphlib (Python standard library) orders services so that each one comes after the services it depends on. Within a wave, business priority decides the order. The backup server comes first: it has its own credentials, and you restore AD from it.*

**Animation: Recovery waves (simplified, from the script)**
1. Wave 1: a clean, isolated recovery network. Nothing from the old network joins it unchecked.
2. Waves 2 and 3: the backup system, which never trusted AD, comes up first; then one DC per domain is restored from it in isolation and privileged accounts are reset.
3. Wave 4: EDR and logging before any business system, so reinfection is visible. Simplified: real recoveries overlap waves.
4. Waves 5 and 6: business systems by the critical asset list, as Change Healthcare did with pharmacy first, then claims and payments.

**Before anything rejoins**, apply the checks from the incident response course:

- Scan restored data for the attacker's tools.
- Compare files against known-good hashes.
- Rotate credentials after the environment is clean (CISA lists password resets and customer-managed encryption keys).
- Close the entry path from lesson 4.

Coveware's Q3 2026 report names what decides an outcome: "clear isolation authority, verified identity systems during containment, and recovery operations coordinated across the organization". The report also names "secure administrative access to backups and strict rebuild priorities".

**Practise legally.** Run CISA's free [Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages) with your real decision makers. The packages include ransomware scenarios. Rehearse AD recovery in a lab you own, such as Orange Cyberdefense's [GOAD](https://github.com/Orange-Cyberdefense/GOAD) from the AD course. Never expose the lab to the internet.

Practise the investigation side on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/). Both sites host defensive investigation challenges. Bookmark [No More Ransom](https://www.nomoreransom.org/en/index.html) for real incidents. Only test systems you own or have written permission to test.

> **key:** Recover in dependency order:
> 
> 1. a clean network;
> 2. the independent backup system;
> 3. identity, restored in isolation from a pre-attack backup, with privileged secrets reset;
> 4. security tooling;
> 5. business services, by a critical asset list agreed before the incident.

**Quiz:** Why can the script bring up the backup server right after the clean network, before AD?
A. Backups are less important than AD, so they go early to clear them from the list
B. It has its own credentials and network, so it does not need AD, and AD itself is restored from it
C. The backup server is restored first because it is the largest system
D. AD cannot be restored at all without the EDR console

*Answer:* B. It has its own credentials and network, so it does not need AD, and AD itself is restored from it. Lesson 10's design (separate credentials) helps twice. The backups survive, and the backup system can come up without waiting for identity. Then the backup system serves the DC restore. If the backup system depended on AD, recovery would deadlock: AD needs the backups, and the backups need AD.

**Quiz:** Microsoft recommends restoring AD from a backup taken a few days before the failure, not from the latest one. Why?
A. The most recent backup may contain the attacker's changes, so a slightly older one trades some lost data for a lower risk of reintroducing them
B. Older backups are smaller
C. Recent backups cannot be restored on new hardware
D. Tombstone lifetime forbids recent backups

*Answer:* A. The most recent backup may contain the attacker's changes, so a slightly older one trades some lost data for a lower risk of reintroducing them. The guide calls the choice a trade-off between recency and safety. You lose the changes made after the backup. But a backup from inside the compromise window can bring back backdoor accounts and permissions.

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
