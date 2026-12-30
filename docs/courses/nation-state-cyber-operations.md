# Nation-state cyber operations and cyber conflict

A defender's view of state cyber operations: purposes, who runs them, published doctrine, law and UN norms, government attribution, sanctions and indictments, Ukraine in 2022, North Korean revenue ops.

Security · Core · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/nation-state-cyber-operations

Why it matters: Government and TI roles; CyBOK Adversarial Behaviours; draft kept, Stuxnet removed as a duplicate.

Prerequisites: [Cyber threat intelligence](https://devdump.katkode.com/courses/threat-intelligence.md)

## What you will learn

- Classify a state operation by purpose (espionage, disruption, influence, pre-positioning, revenue) and predict what it targets
- Explain how intelligence services, military commands, contractors and front companies run operations
- Explain the sovereignty, intervention and use-of-force debate and the 2015 UN norms, including due diligence
- Read a government attribution statement for its level, exact likelihood words, confidence and evidence
- Describe what indictments, sanctions and disruption operations do and do not achieve, with real cases
- Build a UTC incident timeline and run competing hypotheses on attribution evidence
- Turn joint advisories and ATT&CK group entries into a prioritised coverage check and an owned brief

## Lesson 1: Why states hack: five purposes behind state operations

Read three government notices from 2024 and 2025. The FBI says North Korea stole about USD 1.5 billion in cryptocurrency from the exchange Bybit. US agencies say Chinese state-sponsored actors sat inside water and energy networks for years without stealing much. A joint advisory says other Chinese actors took data from telecom backbone routers around the world. All three are **state cyber operations**: operations run, directed or paid for by a government. Yet they want completely different things: money, a future option to switch something off, and secrets.

This course takes the defender's and analyst's view of such operations and of cyber conflict between states. In *Cyber threat intelligence* you learned to grade sources, run competing hypotheses and climb the attribution ladder. Here we ask what states use cyber operations for, who inside a state runs them, what rules and agreements apply, how governments attribute and respond, and how a defender turns all of that into work.

**Five purposes.** Almost every public state operation serves one or more of these:

1. **Espionage**: steal information for the state. The 2025 joint advisory [AA25-239A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a) says data taken from telecom providers can let Chinese intelligence services "identify and track their targets' communications and movements around the world".
2. **Disruption and destruction**: make systems or services stop working, often with a **wiper** (malware that destroys data rather than stealing it). NotPetya (2017) and the attack on US satellite firm Viasat (2022) are examples.
3. **Influence**: change what people believe or do, for example by stealing private documents and publishing them before an election.
4. **Pre-positioning**: gain access now and keep it, so that systems can be disrupted later in a crisis (Volt Typhoon).
5. **Revenue**: steal money for the state. The US Treasury says North Korea's Bluenoroff group was "formed by the North Korean government to earn revenue illicitly in response to increased global sanctions".

**Animation: Five purposes and a public case for each**
1. Five purposes of state operations. Each one wants something different from the victim, so each one looks different from inside the victim's network.
2. Espionage: Chinese state-sponsored actors (Salt Typhoon in industry naming), per a 2025 joint advisory, took data from telecom routers. Success means staying unseen while copying data out.
3. Disruption: the attack that knocked Viasat's satellite modems offline began, per the UK NCSC, about an hour before Russia's invasion of Ukraine. Success means something visibly stops.
4. Influence: documents stolen from US political committees in 2016 were published through fake personas. The theft is only the first half.
5. Pre-positioning: Volt Typhoon held access to critical infrastructure for years, assessed as preparation for disruption in a crisis.
6. Revenue: North Korea's operators stole about USD 1.5 billion from Bybit in 2025. Success means money leaves and is laundered fast.

**Purposes overlap and change.** The same access can serve several ends. In 2016, according to a 2018 US indictment, Russian military intelligence officers first stole documents (espionage) and then published them (influence). NotPetya showed a ransom note, yet it was built to destroy (*A history of hacking: landmark incidents and what they changed* tells that story). Purpose can also be misread at first: in May 2023 Microsoft described Volt Typhoon as an actor that "typically focuses on espionage", while assessing "with moderate confidence" that the campaign was developing capabilities that could disrupt communications between the US and Asia "during future crises". By February 2024 US agencies assessed with high confidence that it was pre-positioning.

**Why a defender cares.** Purpose predicts what the operator will touch, how long they will stay, and what a successful attack looks like. The script below turns that into a first list of which assets each purpose puts at risk.

```
# Five purposes of state operations, and what each one goes after.
targets = {
    "espionage":       {"email", "documents", "admin accounts"},
    "disruption":      {"admin accounts", "OT control", "backups"},
    "influence":       {"email", "documents", "social accounts"},
    "pre-positioning": {"edge devices", "OT control", "admin accounts"},
    "revenue":         {"payment systems", "crypto keys", "payroll"},
}
# A small water utility's assets (SYNTHETIC)
assets = ["email", "edge devices", "OT control", "admin accounts",
          "payment systems", "backups", "payroll"]

for a in assets:
    who = [p for p, t in targets.items() if a in t]
    print(f"{a:16} wanted for: {', '.join(who)}")

# Output:
# email            wanted for: espionage, influence
# edge devices     wanted for: pre-positioning
# OT control       wanted for: disruption, pre-positioning
# admin accounts   wanted for: espionage, disruption, pre-positioning
# payment systems  wanted for: revenue
# backups          wanted for: disruption
# payroll          wanted for: revenue
```
*A first threat map for a synthetic water utility: which purposes go after which of its assets. Note that admin accounts serve three purposes, which is why identity hardening appears in almost every state-threat advisory.*

> **warn:** "It was a nation state, nothing could have stopped it" is a common excuse. Volt Typhoon relayed its traffic through old home and small-office routers that no longer received security updates, and many state intrusions start with known, unpatched flaws or stolen passwords. State backing buys patience and resources, not magic.

> **key:** Ask what the operation is *for* before asking who did it. Espionage, disruption, influence, pre-positioning and revenue each predict different targets, dwell times and signs of success, and so different defences.

**Quiz:** A group quietly keeps valid admin accounts and remote access at a water utility for two years, takes almost no data, and tests default passwords on control-system devices. Which purpose fits the evidence best?
A. Espionage: the main goal is copying data
B. Revenue: the access will be sold for ransom
C. Pre-positioning: keeping access to be able to disrupt later
D. Influence: the goal is to publish documents

*Answer:* C. Pre-positioning: keeping access to be able to disrupt later. Little data taken, long-lived access and interest in control systems point to holding an option to disrupt later. That is the pattern US agencies described for Volt Typhoon. Espionage would show sustained data collection; revenue and influence need something to sell or publish.

**Quiz:** In 2016, documents stolen from US political committees were later published online. Which description of purpose is most accurate?
A. Espionage that turned into influence once the documents were released
B. Pure revenue generation, because documents can be sold
C. Pre-positioning, because the access was kept for later
D. Disruption, because the networks stopped working

*Answer:* A. Espionage that turned into influence once the documents were released. The theft itself is espionage; publishing the material to affect an election is influence. Nothing in the public charges describes selling the data or disabling the networks. One operation can serve two purposes in sequence.

## Lesson 2: Who runs them: services, commands, contractors and fronts

Three US charging documents show three different ways a state organises hacking:

- In 2018, twelve officers of Russia's **GRU** (the Main Intelligence Directorate of the General Staff, Russia's military intelligence) were charged. They were serving officers in two numbered military units.
- In 2018, a North Korean programmer was charged who, the complaint says, worked for **Chosun Expo Joint Venture**, a front company with offices in China and North Korea, affiliated with Lab 110 of North Korean military intelligence. It did paid programming for clients while its staff also hacked.
- In 2025, ten people were charged in one case, eight employees of a Chinese company called **i-Soon** and two officers of China's police ministry; two other contract hackers were charged separately.

Same activity, three structures: a military unit, a front company, and a private contractor paid by government agencies.

**Russia.** MITRE ATT&CK records that the group called **APT28** is attributed to GRU military unit 26165 (the 85th Main Special Service Center, GTsSS), and **Sandworm Team** to GRU unit 74455 (the Main Center for Special Technologies, GTsST). The SVR (Russia's Foreign Intelligence Service), which you met in *Cyber threat intelligence* as the sponsor tied to APT29, is a separate, civilian service.

**North Korea.** OFAC (the US Treasury's Office of Foreign Assets Control) says the groups known as Lazarus, Bluenoroff and Andariel are controlled by the **RGB** (Reconnaissance General Bureau), "North Korea's primary intelligence bureau", and that Lazarus is subordinate to the 110th Research Center of the RGB's 3rd Bureau.

**China.** The [March 2025 DOJ release](https://www.justice.gov/opa/pr/justice-department-charges-12-chinese-contract-hackers-and-law-enforcement-officers-global) says the **MSS** (Ministry of State Security, civilian intelligence) and **MPS** (Ministry of Public Security, the police) "employed an extensive network of private companies and contractors in China to hack and steal information in a manner that obscured the PRC government's involvement".

**How the contractor market works, per the charges.** i-Soon sometimes hacked on request, and sometimes hacked "on its own initiative" and then sold or tried to sell the data to "at least 43 different bureaus of the MSS or MPS in at least 31 separate provinces and municipalities", charging "between approximately USD 10,000 and USD 75,000 for each email inbox". Because the contractors were "motivated by profit", they "cast a wide net", which DOJ says produced more victims and "more systems worldwide left vulnerable". The 2025 advisory AA25-239A likewise names three Chinese companies that provide "cyber-related products and services to China's intelligence services, including multiple units in the People's Liberation Army and Ministry of State Security".

**Western structures.** US Cyber Command (USCYBERCOM), created in 2010 and made a full combatant command in 2018, shares its headquarters and its commander with the NSA (National Security Agency). The UK's **National Cyber Force** (NCF), established in 2020, puts staff from GCHQ (Government Communications Headquarters, the signals intelligence agency), the Ministry of Defence, including Dstl (the Defence Science and Technology Laboratory), and SIS (the Secret Intelligence Service) under one command.

**Animation: Three ways a state can organise an operation**
1. Every model starts with a government that wants something done. What differs is who does the work, and how visible the state's hand is.
2. Military unit: the GRU tasks its own units, staffed by serving officers. The state's hand is direct, but hidden behind code names and personas.
3. Front company: per the 2018 complaint, Chosun Expo did paid programming for clients while its staff also hacked for the state. Cover and income in one.
4. Contractor market: ministries pay companies such as i-Soon per result. Contractors also hack speculatively and sell what they find back to many bureaus.
5. For attribution this adds rungs: intrusion to cluster, cluster to company, company to agency. Each link needs its own evidence, and contractors may serve several masters.

**Why structure matters.** First, law and norms: the 2015 UN expert report you will meet in lesson 5 says "States must not use proxies to commit internationally wrongful acts using ICTs" (ICTs: information and communications technologies). Contractors and fronts are exactly how a state keeps deniability, although in law a state answers for a group that acts on its instructions or under its direction or control (Article 8 of the International Law Commission's 2001 articles on state responsibility). Second, attribution: a claim that "state S did it" is a chain of links, and the chain is only as strong as its weakest link. Third, defence: profit-driven contractors scan widely and leave more doors open behind them, so organisations that are nobody's strategic target still get hit.

The script below makes the weakest-link rule concrete on a synthetic chain.

```
# An attribution claim is a chain of links; each link has its own evidence.
# SYNTHETIC example. Confidence levels are ordered low < moderate < high.
LEVEL = {"low": 0, "moderate": 1, "high": 2}
chain = [
    ("intrusion at victim", "cluster UNC-X", "high",
     "same custom implant and C2 servers"),
    ("cluster UNC-X", "group APT-Y", "moderate",
     "vendor overlap in tooling and targets"),
    ("group APT-Y", "contractor Z Ltd", "low",
     "leaked staff chat logs, unverified"),
    ("contractor Z Ltd", "ministry M", "moderate",
     "government statement, evidence not published"),
]
weakest = "high"
for src, dst, conf, basis in chain:
    weakest = min(weakest, conf, key=LEVEL.get)
    print(f"{src:20} -> {dst:17} {conf:8} ({basis})")
    print(f"{'':20}    claim up to here: {weakest}")

# Output:
# intrusion at victim  -> cluster UNC-X     high     (same custom implant and C2 servers)
#                         claim up to here: high
# cluster UNC-X        -> group APT-Y       moderate (vendor overlap in tooling and targets)
#                         claim up to here: moderate
# group APT-Y          -> contractor Z Ltd  low      (leaked staff chat logs, unverified)
#                         claim up to here: low
# contractor Z Ltd     -> ministry M        moderate (government statement, evidence not published)
#                         claim up to here: low
```
*A synthetic attribution chain. The headline 'ministry M did it' can be no stronger than the weakest link below it, here the unverified leak tying the group to the contractor.*

> **warn:** A company named in an indictment is not proof that all of its work is state-directed, nor that a state ordered a particular intrusion. DOJ itself says i-Soon worked both on request and "on its own initiative", and that charges are allegations until proven in court.

**Quiz:** DOJ says the Chinese contractor ecosystem produced 'more worldwide computer intrusion victims'. According to the charges, why?
A. Contractors were less skilled, so they were caught more often
B. Each ministry hired a different contractor for the same target
C. Contractors only targeted victims outside China, unlike state units
D. Profit-driven contractors hacked speculatively and sold whatever they found, so they targeted far more broadly than a single tasking would

*Answer:* D. Profit-driven contractors hacked speculatively and sold whatever they found, so they targeted far more broadly than a single tasking would. The release says contractors 'targeted victims speculatively', 'cast a wide net' and sold data, often of no interest to the government, to third parties. Skill and duplicate tasking are not what DOJ describes.

**Quiz:** An analyst has high confidence that an intrusion belongs to cluster X and that X matches group Y, but only an unverified leak connects Y to a ministry. How should the brief state the ministry link?
A. As high confidence, because most links are strong
B. As low confidence, because the claim inherits its weakest link
C. As moderate confidence, the average of the links
D. Not at all, because leaks can never be used

*Answer:* B. As low confidence, because the claim inherits its weakest link. Confidence in a chained claim cannot exceed the weakest step. Averaging hides the weak step. An unverified leak can still be reported, labelled as such and with its confidence stated.

## Lesson 3: Doctrine in public: persistent engagement and responsible cyber power

**Doctrine** is the set of principles a military or agency uses to decide how to act. Some states publish theirs: to signal to adversaries, to reassure allies, and to show that their operations have rules. Others publish little in English or nothing at all, and what we know comes from other governments and analysts. This lesson reads the published documents first, then the reported ones, and keeps the two apart.

**United States: defend forward and persistent engagement.** USCYBERCOM's history page says that since 2018 its operations below the level of armed conflict have been "guided by the 'persistent engagement' operational approach", an element of the Department of Defense Cyber Strategy's **Defend Forward** concept. It quotes the command's 2018 Vision: "Defending forward as close as possible to the origin of adversary activity extends our reach to expose adversaries' weaknesses, learn their intentions and capabilities, and counter attacks close to their origins."

The idea behind the words: rather than waiting at its own network border for an attack and responding afterwards, the command operates continuously in the space where adversaries prepare, so that it can see tools early and impose "tactical friction and strategic costs", compelling adversaries "to shift resources to defense". The same page describes a "Russia Small Group" with the NSA to defend the 2018 midterm elections and a larger Election Security Group in 2020.

Some of it is visible to defenders. When Treasury sanctioned three North Korean groups in September 2019, it noted that CISA and USCYBERCOM had been disclosing malware samples to the private security industry, calling that "one more step in the persistent engagement vision set forth by USCYBERCOM". Samples published by the government end up in your antivirus and detection rules.

**Animation: Waiting at the border versus persistent engagement (simplified)**
1. Older model: the adversary builds tools and infrastructure undisturbed, attacks, and the victim responds only after the damage. Simplified: real defence always had many layers.
2. Persistent engagement: the command operates continuously near the origin of activity, watching the adversary's preparation rather than only its arrival.
3. What it learns becomes defence elsewhere: for example, malware samples disclosed to industry so that products detect the tools before they are used widely.
4. The intended effect is cost and friction: the adversary must rebuild tools and infrastructure, and some attacks fail before they start.

**United Kingdom: responsible cyber power.** In April 2023 the NCF published *Responsible cyber power in practice*. It says the NCF designs operations around three principles. **Accountable**: "Operations are conducted in a legal and ethical manner, in line with domestic and international law and our national values." **Precise**: "designed to be timed and targeted with precision." **Calibrated**: "The impact of operations is carefully assessed, taking into account the wider context."

It also names a **doctrine of cognitive effect**: affecting adversaries' "perception of the operating environment and weakening their ability to plan and conduct activities effectively", for example by undermining their confidence in their own data. The document is frank about limits: "As a general rule we cannot and do not avow cyber operations"; operations with "destructive effect remain an option"; and "Measuring the effect of covert operations ... is often very hard."

**China, Russia and others: as reported.** Chinese and Russian military writings exist, but this course does not quote them, because we have not read them in a primary translation; the views below are other parties' assessments, labelled as such.

- [CISA's China page](https://www.cisa.gov/topics/cyber-threats-and-advisories/nation-state-cyber-actors/china), citing the 2026 US Annual Threat Assessment, says actors such as Volt Typhoon and Salt Typhoon "exhibit tactics and target selection that extend beyond traditional cyber espionage"; CISA, NSA and FBI assess they position in IT networks to reach control systems and "disrupt critical functions at a time of their choosing".
- Microsoft's June 2022 report described Russia's cyber strategy in the Ukraine war as "at least three distinct and sometimes coordinated efforts": destructive attacks in Ukraine, espionage outside Ukraine, and influence operations worldwide.
- The [IISS](https://www.iiss.org/globalassets/media-library---content--migration/files/research-papers/cyber-capabilities-and-national-power---executive-summary.pdf) (International Institute for Strategic Studies) 2021 net assessment rated 15 states on seven categories, starting with "strategy and doctrine", placed only the US in its first tier, and put China and Russia in the second.

```
# Tag each doctrine claim in a draft by where it comes from, and
# label anything about another state's intent that is not its own text.
claims = [
    ("US", "defend forward as close as possible to the origin",
     "own published text", "USCYBERCOM Vision, 2018"),
    ("UK", "operations are accountable, precise and calibrated",
     "own published text", "NCF, 2023"),
    ("China", "positions in IT networks to disrupt OT in a crisis",
     "other government's assessment", "CISA, NSA, FBI"),
    ("Russia", "three distinct, sometimes coordinated efforts",
     "company analysis", "Microsoft, June 2022"),
    ("Russia", "cyber had little military impact in Ukraine",
     "think-tank analysis", "Carnegie, Dec 2022"),
]
for state, claim, kind, src in claims:
    if kind == "own published text":
        line = f"{state} states: {claim} ({src})."
    else:
        line = f"{state}, as reported by {src} [{kind}]: {claim}."
    print(line)

# Output:
# US states: defend forward as close as possible to the origin (USCYBERCOM Vision, 2018).
# UK states: operations are accountable, precise and calibrated (NCF, 2023).
# China, as reported by CISA, NSA, FBI [other government's assessment]: positions in IT networks to disrupt OT in a crisis.
# Russia, as reported by Microsoft, June 2022 [company analysis]: three distinct, sometimes coordinated efforts.
# Russia, as reported by Carnegie, Dec 2022 [think-tank analysis]: cyber had little military impact in Ukraine.
```
*Keeping provenance visible: a state's own published text is quoted as its statement; anything about another state's intent is written as 'as reported by', with the kind of source.*

> **warn:** Published doctrine tells you what a state wants to be seen to do, not what it does. The NCF says it does not avow operations, and no state publishes its target list. Treat doctrine as one input to an assessment, alongside observed behaviour, and never as proof of a specific operation.

**Quiz:** Which statement best captures 'persistent engagement' as USCYBERCOM describes it?
A. Waiting for an attack and then retaliating with an equal cyber attack
B. Operating continuously, close to where adversaries prepare, to expose and counter their activity before it reaches US networks
C. Publishing doctrine to deter adversaries without conducting operations
D. Defending only US military networks from inside their perimeter

*Answer:* B. Operating continuously, close to where adversaries prepare, to expose and counter their activity before it reaches US networks. The quoted Vision speaks of defending forward 'as close as possible to the origin of adversary activity' and of continuous engagement that imposes friction and costs. It is not a tit-for-tat retaliation doctrine, nor purely declaratory, nor limited to perimeter defence.

**Quiz:** A blog post says 'China's military doctrine requires pre-positioning in US water utilities'. What should a careful analyst do with this sentence?
A. Repeat it as fact, since US agencies have said similar things
B. Drop it, since doctrine is never relevant to defence
C. Replace 'requires' with 'may require' and keep it unsourced
D. Check whether it quotes a primary Chinese text or another government's assessment, and label it accordingly in any brief

*Answer:* D. Check whether it quotes a primary Chinese text or another government's assessment, and label it accordingly in any brief. The US assessment about Chinese actors' behaviour is real and citable, but it is an assessment by another government, not Chinese doctrine. Keep provenance visible; hedging words do not fix a missing source.

## Lesson 4: International law in cyberspace: force, intervention and sovereignty

Imagine four operations by one state against another: copying a ministry's email; wiping 300 ministry laptops so they need reinstalling; changing an election's vote tally; and opening a dam's gates so that people downstream die. Which of these break international law, and which rule? States agree on some answers and openly disagree on others.

**International law** is the law between states. Its main sources are **treaties** (written agreements such as the UN Charter) and **customary international law** (what states consistently do because they believe they are legally required to). States have agreed that it applies online: the 2015 UN expert report recalls that international law, "and in particular the Charter of the United Nations, is applicable". In a 2018 speech at Chatham House, the UK Attorney General, Jeremy Wright, said cyberspace is not, and must never be, "a lawless world".

**The rungs that everyone accepts**, from the most serious down, as summarised by the [Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Main_Page) of the CCDCOE (the NATO Cooperative Cyber Defence Centre of Excellence, in Tallinn):

- **Armed attack** (UN Charter Article 51): only "the most grave" uses of force, judged by "scale and effects", give the victim a right of self-defence, which can include military force. A cyber operation that kills or injures people or causes significant destruction would qualify.
- **Use of force** (Article 2(4)): operations whose "scale and effects are comparable to the use of armed force" are prohibited.
- **Prohibited intervention**: coercion in matters a state is entitled to decide freely (its *domaine réservé*), as the International Court of Justice defined it in the 1986 Nicaragua case. Wright gave examples: manipulating "the electoral system to alter the results of an election", or interfering in the "fundamental operation of Parliament".

Most state cyber operations sit far below these lines. That is where the disagreement starts.

**Animation: Where four operations land on the legal ladder (simplified)**
1. The ladder from the most serious rung down. Most state operations fall in the bottom two boxes, where states disagree about which rule, if any, applies.
2. Opening dam gates so that people die: scale and effects like an armed attack. Every position agrees, and Article 51 self-defence becomes available.
3. Changing a vote tally: coercion in a matter the state decides freely. Wright's speech, the Toolkit and the Tallinn Manual all treat this as prohibited intervention.
4. Wiping 300 ministry laptops: no deaths, no coercion. Rule supporters mostly call it a violation (Tallinn experts split on whether a reinstall is enough); under the UK position there is no such rule to break.
5. Copying ministry email: the most common operation and the least settled. France treats any unauthorised penetration as a breach; others disagree.

**The sovereignty debate.** The **Tallinn Manual 2.0** (2017, named after Estonia's capital; written by nineteen international law experts convened by the NATO Cooperative Cyber Defence Centre of Excellence, CCDCOE) is "a non-legally-binding scholarly work". The Toolkit records that its experts unanimously treated respect for sovereignty as a **rule** whose breach is unlawful, and that Austria, Canada, France, Germany, Japan, the Netherlands and others agree. France goes furthest: "any unauthorised penetration" of its systems "may constitute, at the least, a breach of sovereignty", and the African Union sees no lower threshold either. A revision, the Tallinn Manual 3.0, has been under way at the CCDCOE since 2021.

The UK takes the opposite view. Wright: "there is no such rule as a matter of current international law"; sovereignty is a principle, and operations are unlawful only if they cross another line such as intervention. The Toolkit says the US Department of Defense General Counsel has "partially endorsed" this. Even among rule supporters, the threshold for remote operations is unsettled: the Tallinn experts could not agree whether operations without physical effects or loss of functionality violate sovereignty.

```
# TEACHING MODEL, not legal advice: three published positions
# sort the same operations. Real analysis is case by case.
ops = {  # loss of function, gov function hit, coercive, harm level
    "copy ministry email": (False, False, False, 0),
    "wipe 300 ministry laptops": (True, True, False, 1),
    "alter a vote tally": (False, True, True, 1),
    "open dam gates, deaths": (True, False, True, 3),
}
def common(loss, gov, coerce, harm):   # rungs all accept
    if harm >= 3: return "armed attack"
    if harm >= 2: return "use of force"
    if coerce: return "intervention"

def tallinn(*o):   # sovereignty is a rule
    return common(*o) or ("sovereignty breach"
                          if o[0] or o[1] else "unsettled")
def france(*o):    # any unauthorised penetration breaches
    return common(*o) or "sovereignty breach"
def uk_2018(*o):   # no standalone sovereignty rule
    return common(*o) or "no rule to break"

print(f"{'operation':26}{'Tallinn 2.0':20}{'France':20}UK 2018")
for name, o in ops.items():
    print(f"{name:26}{tallinn(*o):20}{france(*o):20}{uk_2018(*o)}")

# Output:
# operation                 Tallinn 2.0         France              UK 2018
# copy ministry email       unsettled           sovereignty breach  no rule to break
# wipe 300 ministry laptops sovereignty breach  sovereignty breach  no rule to break
# alter a vote tally        intervention        intervention        intervention
# open dam gates, deaths    armed attack        armed attack        armed attack
```
*A teaching model, not legal advice: the same four operations under three published positions. Real assessments are case by case and weigh facts these booleans leave out.*

**Predict:** Under the UK's 2018 position, is wiping 300 ministry laptops therefore lawful?

*Answer:* Not necessarily. The UK position only says there is no standalone **sovereignty** rule to break. The wipe could still be a prohibited intervention if it coerces the state on a protected matter, or break other obligations, for example a treaty. Under France's view it is a violation of sovereignty in any case. Under the Tallinn Manual view it very likely is: the experts agreed that loss of functionality is damage that breaches sovereignty, though they did not agree whether needing to reinstall an operating system reaches that threshold. The model's 'no rule to break' means 'no sovereignty rule', not 'lawful'.

**Responses and evidence.** A state wronged by another may take **countermeasures**: acts that would otherwise be unlawful, used to make the wrongdoing state stop. Wright: "A countermeasure can only be taken in response to a prior internationally wrongful act committed by a state." That makes attribution a legal question, not only a technical one. Yet, Wright added, "There is no legal obligation requiring a state to publicly disclose the underlying information" behind its attribution. The 2015 UN report pulls the other way: an operation coming from a state's territory "may be insufficient in itself to attribute the activity to that State", and accusations "should be substantiated". Governments mostly name names without publishing their full evidence, and the following lessons show how analysts read such statements.

> **warn:** Do not equate "unlawful" with "will be punished", or "legally unclear" with "allowed". Most state operations sit in the contested zone below the use of force, which is exactly why states keep arguing about sovereignty and why norms (next lesson) matter.

**Quiz:** Which operation do the UK Attorney General's 2018 speech, the Cyber Law Toolkit and Tallinn-based positions all treat as prohibited intervention?
A. Manipulating another state's electoral system to alter an election result
B. Copying emails from a foreign ministry for intelligence
C. Scanning another state's internet address space
D. Wiping laptops in a ministry without any coercive aim

*Answer:* A. Manipulating another state's electoral system to alter an election result. Wright gave election manipulation as a clear example of intervention, and the Toolkit lists the conduct of elections among protected matters. Espionage and scanning are the least settled cases; a non-coercive wipe is argued under sovereignty, not intervention.

**Quiz:** Why does the sovereignty debate matter so much in practice?
A. Because it decides whether self-defence with military force is allowed
B. Because the Tallinn Manual is binding on NATO members
C. Because most state cyber operations fall below the use of force, so whether sovereignty is a rule decides whether many of them are unlawful at all
D. Because it only matters for operations that kill people

*Answer:* C. Because most state cyber operations fall below the use of force, so whether sovereignty is a rule decides whether many of them are unlawful at all. Armed attack and use of force are agreed rungs; the open question is the large zone below them. The Tallinn Manual is scholarly and non-binding, and lethal operations are covered by the agreed rungs regardless.

## Lesson 5: Norms and due diligence: what states agreed at the UN

Law says what states *must* not do. **Norms** of responsible state behaviour say what states *should* do, by agreement, without a court to enforce it. They matter because most state operations fall in the legally contested zone of the last lesson, and because governments cite norms when they publicly name another state.

The best-known set comes from a UN **Group of Governmental Experts** (GGE): a small group of national experts working under a UN General Assembly mandate. Its [2015 report, A/70/174](https://documents.un.org/doc/undoc/gen/n15/228/35/pdf/n1522835.pdf), dated 22 July 2015, was written by experts from 20 states, including China, Russia and the United States, and recommends eleven "voluntary, non-binding norms, rules or principles of responsible behaviour of States", labelled (a) to (k) in its paragraph 13.

**The norms defenders meet most often** (paraphrased, key words quoted):

- **(c)** States "should not knowingly allow their territory to be used for internationally wrongful acts using ICTs".
- **(f)** A state should not conduct or knowingly support ICT activity, contrary to its obligations, "that intentionally damages critical infrastructure or otherwise impairs the use and operation of critical infrastructure to provide services to the public".
- **(h)** Respond to appropriate requests for help, including to mitigate malicious activity aimed at another state's critical infrastructure "emanating from their territory".
- **(i)** Protect supply chain integrity and "prevent the proliferation of malicious ICT tools and techniques and the use of harmful hidden functions".
- **(j)** Encourage responsible reporting of vulnerabilities.
- **(k)** Do not harm another state's emergency response teams (**CERTs** or **CSIRTs**: computer emergency or security incident response teams), and do not use your own for malicious activity.

**Animation: Public cases against five of the 2015 norms (this course's reading)**
1. 1 means the behaviour, as official sources describe it, plainly touches the norm; 0.5 means arguable or contested; 0 means not relevant. This is an analytic reading, not a legal finding.
2. NotPetya: a destructive attack that hit Ukraine's financial, energy and government sectors (norm f), delivered through a backdoored software update (norm i).
3. Viasat: modems knocked offline across Europe, including wind farms. Norm (f) is plainly relevant; the spillover beyond Ukraine is what alarmed governments.
4. Volt Typhoon: access held, but no damage yet. Whether pre-positioning already breaches (f), which speaks of activity that damages or impairs, is contested.
5. A ransomware crew operating openly from a state that ignores requests: norms (c) and (h), which is where due diligence lives.

**Due diligence.** Norm (c) echoes an old legal idea. In the Corfu Channel case, the International Court of Justice said every state is under an "obligation not to allow knowingly its territory to be used for acts contrary to the rights of other States". Whether that is a binding legal duty in cyberspace is disputed. The [Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Due_diligence) lists the UK, Israel, New Zealand and Canada as treating it as a voluntary norm, and Australia, France, Germany, Japan, the Netherlands and others as treating it as an obligation. Where it is an obligation, it is an obligation of **conduct** (take reasonable steps once you know), not a guarantee that nothing bad ever leaves your territory.

For defenders this is the legal background to a familiar complaint: ransomware crews and contract hackers operating from states that do not act on requests.

**From GGE to a permanent UN body.** Alongside the small GGEs, the General Assembly convened **open-ended working groups** (OEWGs), open to all member states; the 2021 to 2025 one was set up by resolution 75/240. Its [final report](https://documents.un.org/doc/undoc/gen/n25/201/61/pdf/n2520161.pdf) (A/80/257, transmitted 24 July 2025) was adopted on 11 July 2025 and set out how a permanent **Global Mechanism** on ICT security would be established, with an organisational session "no later than March 2026". Its first substantive session ran from 20 to 24 July 2026 in New York, according to an [EU statement](https://www.eeas.europa.eu/delegations/un-new-york/eu-statement-un-global-mechanism-icts-international-security-first-substantive-session-key-eu_en) to it.

Agreement has limits. On international law, the report says states "expressed views, without prejudice to their positions, on, inter alia, sovereignty, State responsibility, due diligence, and international humanitarian law". In diplomatic language that means: discussed, not agreed.

```
# Which 2015 UN GGE norms (para 13) does a described behaviour touch?
# A checklist for analysts, not a legal finding. Incidents are SYNTHETIC.
NORMS = {
    "damages_ci":    "(f) no ICT activity that intentionally damages critical infrastructure",
    "hits_cert":     "(k) no harm to another state's emergency response teams",
    "safe_haven":    "(c) do not knowingly allow territory to be used",
    "supply_chain":  "(i) protect supply chain integrity, no harmful hidden functions",
    "ignores_help":  "(h) answer requests for help with attacks from your territory",
}
incidents = {
    "wiper via accounting-software update": ["damages_ci", "supply_chain"],
    "ransomware crew hosted, requests ignored": ["safe_haven", "ignores_help"],
    "phishing aimed at a national CSIRT": ["hits_cert"],
}
for name, feats in incidents.items():
    print(name)
    for f in feats:
        print("   ", NORMS[f])

# Output:
# wiper via accounting-software update
#     (f) no ICT activity that intentionally damages critical infrastructure
#     (i) protect supply chain integrity, no harmful hidden functions
# ransomware crew hosted, requests ignored
#     (c) do not knowingly allow territory to be used
#     (h) answer requests for help with attacks from your territory
# phishing aimed at a national CSIRT
#     (k) no harm to another state's emergency response teams
```
*A checklist that turns an incident description into the 2015 norms it touches. Useful for reading attribution statements, which often cite norms; it is not a legal finding.*

> **key:** Norms are the yardstick governments use when they publicly name another state. DOJ called the North Korean campaign offensive to "the cyber norms accepted by responsible nations"; the UK's 2018 statement on the GRU spoke of acting "without regard to international law or established norms". When you read such a statement, ask which norm is being invoked, and whether the evidence shown supports it.

**Quiz:** Which statement about the 2015 UN GGE norms is accurate?
A. They are a treaty that binds all UN member states
B. They were written by NATO and apply only to its members
C. They are voluntary and non-binding, and were agreed by experts from 20 states including China, Russia and the US
D. They ban all cyber espionage between states

*Answer:* C. They are voluntary and non-binding, and were agreed by experts from 20 states including China, Russia and the US. Paragraph 13 calls them 'voluntary, non-binding norms', and the report lists the 20 participating states. They are not a treaty, not a NATO product, and say nothing banning espionage.

**Quiz:** A state's actors hold access inside another state's power companies but have caused no outage. Does that already breach norm (f)?
A. Yes, clearly: any access to critical infrastructure breaches (f)
B. It is contested: (f) speaks of activity that intentionally damages or impairs critical infrastructure, and access alone has not done that yet
C. No, never: norms only apply during armed conflict
D. No: (f) only covers attacks on emergency response teams

*Answer:* B. It is contested: (f) speaks of activity that intentionally damages or impairs critical infrastructure, and access alone has not done that yet. The text of (f) is about intentional damage or impairment of services. Governments argue pre-positioning threatens exactly that, but the norm's wording leaves room for dispute. Norms apply in peacetime, and (k), not (f), covers response teams.

## Lesson 6: Attribution by governments: levels, confidence and evidence

In *Cyber threat intelligence* you climbed the attribution ladder: same activity, known group, sponsor, individuals. Governments add a final step that companies cannot take: a **political decision** to say so in public, and to act on it. Read this sequence from the UK's 4 October 2018 statement on Russia's GRU:

1. The NCSC (National Cyber Security Centre, part of GCHQ) assessed that "the GRU was almost certainly responsible" for a list of operations, with "high confidence".
2. Then: "Given the high confidence assessment and the broader context", the government made the judgement that the Russian government, the Kremlin, "was responsible".

This course uses three levels for that journey (levels of an attribution claim, not the four product levels of the prerequisite). **Technical**: what happened, with which tools and infrastructure. **Operational**: which group or unit ran it, and how. **Strategic**: which state is responsible and why, and what to do about it. Evidence rises from logs to intelligence to policy; at each step it becomes less public.

**Animation: The UK probability yardstick: words and the ranges they mean**
1. Each cell is 5 percentage points, from 0 to 100. The UK's probability yardstick gives seven terms; grey cells fall between terms, so no term covers them.
2. 'Almost certain' covers about 95 percent up to but not including 100. 'Almost certainly responsible' is a strong judgement, and still not a claim of proof.
3. 'Highly likely' is about 80 to 90 percent. In April 2021 the NCSC judged it highly likely that Russia's SVR was behind SolarWinds, while the US said 'high confidence'.
4. 'Realistic possibility' sits just under 50 percent. Use it when something is plausible but you would not bet on it.

**Likelihood words and confidence are different things.** The UK's PHIA (Professional Head of Intelligence Assessment) [yardstick](https://www.gov.uk/government/publications/explaining-uncertainty-in-uk-intelligence-assessment/explaining-uncertainty-in-uk-intelligence-assessment) maps seven terms to ranges: remote chance (up to about 5 percent), highly unlikely (about 10 to 20), unlikely (25 to 35), realistic possibility (40 to under 50), likely or probable (55 to 75), highly likely (80 to 90) and almost certain (95 to under 100). Separately, an **analytical confidence rating** of high, moderate or low says how sound the foundations are: the information base, the rigour of analysis, and how volatile the subject is. You met NATO's version of the same split in *Cyber threat intelligence*. Beware: the same words map to different ranges. NATO's "highly likely" means more than 90 percent; the UK's means 80 to 90. UK statements also combine both in one sentence, which FIRST's guidance in the prerequisite advises against; read the two parts separately.

Watch confidence change over time. For Volt Typhoon, Microsoft wrote in May 2023 that it assessed "with moderate confidence" that the campaign was developing capabilities to disrupt communications "during future crises". In February 2024 US agencies assessed "with high confidence" that the actors were pre-positioning to disrupt. More evidence, from incident response at victims, raised the confidence and sharpened the claim.

**Collective attribution.** States increasingly name an adversary together, which adds weight and shares the political cost. OFAC records that the US, Australia, Canada, New Zealand and the UK publicly attributed WannaCry to North Korea in December 2017. The UK's October 2018 GRU statement came the same day as a Dutch one exposing a GRU operation against the OPCW. In July 2021 the [White House](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2021/07/19/the-united-states-joined-by-allies-and-partners-attributes-malicious-cyber-activity-and-irresponsible-state-behavior-to-the-peoples-republic-of-china/) said, "with a high degree of confidence", that actors affiliated with China's MSS had exploited Microsoft Exchange zero-days, joined by the EU, the UK and NATO.

**Indictments as evidence.** Criminal charges are the one place where governments publish detailed reasons, and they are useful to analysts. But they are allegations: DOJ releases say defendants are "presumed innocent", and officers who stay in their own country are never tried, so the evidence is rarely tested in court.

**Contested claims.** Attributions can be disputed, and an analyst should report the dispute rather than pick a side silently. In July 2024 China's **CVERC** (National Computer Virus Emergency Response Center) claimed, as [The Record reported](https://therecord.media/china-cyber-agency-claims-us-interference-volt-typhoon-research), that Volt Typhoon was an invention of Western intelligence agencies and that real attacks were by a ransomware gang. The two US-based security companies it cited rejected this: ThreatMon called its claims about them "entirely false and baseless", and Trellix said the report "uses our blog to support a false conclusion". Weigh the two sides by their evidence: multiple governments' joint advisories, court-authorised search warrants and vendor research on one side; an anonymous source and disputed readings of vendor reports on the other.

The script below applies the competing hypotheses method from the prerequisite course with one addition: it reruns the analysis using only evidence that is hard to fake.

```
# ACH on MADE-UP evidence about a destructive attack on a ministry.
# Score = weighted inconsistencies (Heuer: fewest inconsistencies wins).
H = ["H1 state S service", "H2 criminal gang", "H3 state T false flag",
     "H4 hacktivists, as claimed"]
# (evidence, weight 0-1 for source quality, easy to fake?, C/I/N per H)
E = [
    ("persona claims hacktivist motive",      0.5, True,  "ICIC"),
    ("no ransom demand, no payment channel",  0.9, False, "CICC"),
    ("code strings in state S's language",    0.6, True,  "CICC"),
    ("C2 leased via account used in 2019 op", 0.9, False, "CIII"),
    ("timed to state S diplomatic crisis",    0.7, False, "CICC"),
    ("tooling shares rare loader with S ops", 0.8, False, "CIII"),
]
def rank(items):
    score = [0.0] * len(H)
    for _, w, _, marks in items:
        for i, m in enumerate(marks):
            if m == "I":
                score[i] += w
    return sorted(zip(score, H))

print("all evidence:")
for s, h in rank(E):
    print(f"  {s:.1f}  {h}")
print("only evidence that is hard to fake:")
for s, h in rank([e for e in E if not e[2]]):
    print(f"  {s:.1f}  {h}")

# Output:
# all evidence:
#   0.5  H1 state S service
#   1.7  H4 hacktivists, as claimed
#   2.2  H3 state T false flag
#   3.9  H2 criminal gang
# only evidence that is hard to fake:
#   0.0  H1 state S service
#   1.7  H3 state T false flag
#   1.7  H4 hacktivists, as claimed
#   3.3  H2 criminal gang
```
*Analysis of competing hypotheses on made-up evidence. Each inconsistency costs its source-quality weight. Dropping easily faked items (the persona's claim, language strings) leaves H1 with no inconsistencies, so the result does not rest on planted clues.*

> **warn:** Copy attribution wording exactly. "Almost certainly responsible" is not "proven"; "high confidence" in a group is not "high confidence" in the state behind it; a company's cluster name is not a government's finding. Upgrading a claim by paraphrase is the most common attribution error in briefs.

**Quiz:** The NCSC said Russia was 'almost certainly responsible' for an attack. Which rewrite for your board keeps the meaning?
A. The UK NCSC assessed that Russia was almost certainly responsible, roughly 95 percent or more on the UK scale; the evidence was not published
B. The UK proved that Russia carried out the attack
C. The UK thinks Russia may have been involved
D. Security researchers have confirmed it was Russia

*Answer:* A. The UK NCSC assessed that Russia was almost certainly responsible, roughly 95 percent or more on the UK scale; the evidence was not published. Keep the source, the exact term and its meaning, and say what is not public. 'Proved' overstates; 'may' understates; 'researchers confirmed' changes who made the claim.

**Quiz:** In the ACH script, why rerun the scoring with only hard-to-fake evidence?
A. Because fakeable evidence is always false and must be deleted
B. Because ACH requires removing half of the evidence
C. To make the scores smaller and easier to read
D. To check that the leading hypothesis does not depend on clues an adversary could plant, such as a persona's claim or language strings

*Answer:* D. To check that the leading hypothesis does not depend on clues an adversary could plant, such as a persona's claim or language strings. Fakeable items are not necessarily false; they are fragile. If the conclusion survives without them, it is robust to a false flag of the kind Olympic Destroyer used. If it collapses, say so in the brief.

## Lesson 7: Case: hack-and-leak and the 2016 GRU indictment

**Hack-and-leak** means stealing private documents and then publishing them, usually through a fake identity, to shape what the public thinks. The theft is ordinary intrusion work; the leak is an influence operation.

On 13 July 2018 a US grand jury indicted twelve officers of the GRU. The DOJ summary says officers of **Unit 26165** spearphished volunteers and employees of Hillary Clinton's presidential campaign, including its chairman, stole credentials, and broke into the networks of the **DCCC** (Democratic Congressional Campaign Committee) and **DNC** (Democratic National Committee). There they could "covertly monitor the computer activity of dozens of employees" and "implant hundreds of files of malicious computer code". Unit 26165 "coordinated with officials in Unit 74455 to plan the release of the stolen documents".

**Animation: The 2016 operation as the indictment describes it**
1. Unit 26165 sends spearphishing emails to campaign staff and volunteers and collects their usernames and passwords.
2. With stolen access, the unit enters the DCCC and DNC networks, watches employees and plants malware to keep access and steal more passwords.
3. Unit 26165 coordinates with Unit 74455 on releasing the material: the espionage half hands over to the influence half.
4. The documents appear through DCLeaks.com, which claimed to be run by 'American hacktivists', and later through the persona Guccifer 2.0.
5. Separately, the indictment says Unit 74455 officers conspired to hack state election boards and election-software suppliers to steal voter data.

**How the persona was tied back.** After public accusations that Russia was behind the hacks, the defendants created **Guccifer 2.0**, whose first blog post claimed to be a lone Romanian hacker. The indictment alleges that on 15 June 2016, between 4:19 PM and 4:56 PM Moscow time, the defendants used a Moscow-based server to search for English words and phrases that later appeared in that first post.

**How the infrastructure was tied together.** The defendants paid with cryptocurrency, partly from mining bitcoin, to hide where the money came from. But the same mining operation that paid to register DCLeaks.com "also funded the servers and domains used in the spearphishing campaign". One wallet joined the influence operation to the intrusion. The charges include laundering "the equivalent of more than USD 95,000" through cryptocurrencies.

Note what the indictment does *not* say: "There is no allegation in the indictment that the charged conduct altered the vote count or changed the outcome of the 2016 election."

```
# Link infrastructure by shared payment sources (SYNTHETIC records).
# The 2018 GRU indictment used this kind of link: one bitcoin mining
# operation paid for the leak site and the spearphishing servers.
payments = [  # (paid from, bought)
    ("wallet-A", "domain leak-site.example"),
    ("wallet-A", "VPS 203.0.113.10 (phishing kit)"),
    ("wallet-B", "VPS 198.51.100.7 (mail relay)"),
    ("wallet-B", "wallet-A"),            # B topped up A
    ("wallet-C", "domain unrelated-shop.example"),
]
parent = {}
def find(x):
    parent.setdefault(x, x)
    while parent[x] != x:
        parent[x] = parent[parent[x]]
        x = parent[x]
    return x
def union(a, b):
    parent[find(a)] = find(b)

for src, item in payments:
    union(src, item)
groups = {}
for x in list(parent):
    groups.setdefault(find(x), []).append(x)
for i, members in enumerate(groups.values(), 1):
    print(f"cluster {i}:", ", ".join(sorted(members)))

# Output:
# cluster 1: VPS 198.51.100.7 (mail relay), VPS 203.0.113.10 (phishing kit), domain leak-site.example, wallet-A, wallet-B
# cluster 2: domain unrelated-shop.example, wallet-C
```
*The infrastructure link in miniature: union-find (merge groups whenever a record links them) clusters synthetic purchases by shared payment sources. Wallet-B topped up wallet-A, so the mail relay joins the leak site and the phishing server in one cluster.*

**The pattern repeated.** The October 2020 indictment of six Unit 74455 officers lists "spearphishing campaigns and related hack-and-leak efforts" against Emmanuel Macron's En Marche! party before the 2017 French election. The UK's 2018 statement added the DNC hack to its list of GRU operations, "almost certainly", with high confidence.

**Defender's view.** Prevent: phishing-resistant multi-factor authentication for email and cloud accounts closes the credential-theft step (see *Phishing, social engineering and email security*). Detect: mailbox access from new devices or locations, new mail-forwarding rules, and bulk downloads by accounts that never do them. Respond: assume that anything taken may be published, and prepare a communications plan before it is, including a way to check whether leaked material has been altered.

> **key:** A claim of responsibility is part of the operation. Personas such as "hacktivists" or "a lone hacker" are designed to absorb blame; treat them as evidence to test (who registered, who paid, who searched for what), never as an answer.

**Quiz:** Which allegation in the 2018 indictment most directly ties the Guccifer 2.0 persona to the GRU?
A. Guccifer 2.0 said in its first post that it was Romanian
B. A Moscow-based server used by the defendants searched for English phrases that later appeared in Guccifer 2.0's first blog post
C. The documents were about a US election
D. DCLeaks.com described its operators as American hacktivists

*Answer:* B. A Moscow-based server used by the defendants searched for English phrases that later appeared in Guccifer 2.0's first blog post. The search history links the persona's text to infrastructure the indictment attributes to the defendants before the post appeared. The persona's own claims and the documents' subject say nothing about who wrote them.

**Quiz:** In the clustering script, why does the mail relay end up in the same cluster as the leak site?
A. Because wallet-B paid for the relay and also topped up wallet-A, which paid for the leak site
B. Because both are hosted at the same address
C. Because the script merges every item that costs money
D. Because the relay and the leak site have similar domain names

*Answer:* A. Because wallet-B paid for the relay and also topped up wallet-A, which paid for the leak site. Union-find merges items connected by any chain of payments: relay to wallet-B, wallet-B to wallet-A, wallet-A to the leak site. The unrelated shop paid by wallet-C stays separate, so the script does not merge everything.

## Lesson 8: Responses: naming, indictments, sanctions and disruption

When a government concludes that another state attacked it, what can it actually do? Its options, from words to deeds:

- **Public attribution**, alone or with allies.
- **Indictments**: criminal charges against named officers or contractors, with arrest warrants and travel risk.
- **Sanctions**: freezing assets and banning dealings. In the US, OFAC designates people and entities under presidential executive orders (EOs). The EU adopted a legal framework for cyber sanctions in May 2019 and first used it on 30 July 2020, against six individuals and three entities linked to the attempted attack on the OPCW (Organisation for the Prohibition of Chemical Weapons), WannaCry, NotPetya and "Operation Cloud Hopper". The Council notes that such sanctions "should be distinguished from attribution of responsibility to a third state".
- **Disruption**: court-authorised or military operations against the infrastructure used.
- **Diplomatic measures**: in September 2022 Albania cut diplomatic ties with Iran after a destructive attack on its government systems.

**Animation: Sandworm's operations and the responses to them**
1. Months from December 2015. Operations the 2020 US indictment charges to Unit 74455: Ukraine's grid (Dec 2015), Industroyer grid malware (Dec 2016), NotPetya (Jun 2017), Olympic Destroyer (Feb 2018).
2. February 2018: the UK names the Russian military for NotPetya, about eight months on. October 2018: the UK lists GRU operations with allies.
3. July 2020: first EU cyber sanctions, including for NotPetya. October 2020: DOJ charges six Unit 74455 officers for the whole series. Legal responses take years.

**Indictments and sanctions in practice.** On the day DOJ unsealed the complaint against North Korean programmer Park Jin Hyok (6 September 2018), Treasury designated Park and the front company under EO 13722. A year later OFAC designated Lazarus, Bluenoroff and Andariel as controlled by the RGB, after which OFAC's regulations generally prohibit US persons from dealing with them. In March 2025 the State Department offered rewards of up to USD 10 million for information on the i-Soon defendants, who "remain at large".

What indictments achieve: they publish evidence, restrict defendants' travel to countries that extradite, give companies details to hunt with, and signal that the operators are known by name. What they rarely achieve: a trial. DOJ's own wording is that the charges "are merely accusations".

```
from datetime import date
# Public dates: FBI complaint (Sony), Treasury, UK government, EU Council, DOJ, NCSC.
cases = {
    "Sony Pictures wiper": (date(2014, 11, 24), [
        ("US Treasury sanctions", date(2015, 1, 2)),
        ("DOJ complaint unsealed", date(2018, 9, 6))]),
    "NotPetya": (date(2017, 6, 27), [
        ("UK attribution", date(2018, 2, 15)),
        ("EU sanctions", date(2020, 7, 30)),
        ("DOJ indictment announced", date(2020, 10, 19))]),
    "Viasat KA-SAT": (date(2022, 2, 24), [
        ("UK NCSC attribution", date(2022, 5, 10))]),
}
for name, (start, responses) in cases.items():
    print(name, start)
    for what, when in responses:
        d = (when - start).days
        print(f"   {what:26} +{d:5} days  ({d / 365.25:.1f} years)")

# Output:
# Sony Pictures wiper 2014-11-24
#    US Treasury sanctions      +   39 days  (0.1 years)
#    DOJ complaint unsealed     + 1382 days  (3.8 years)
# NotPetya 2017-06-27
#    UK attribution             +  233 days  (0.6 years)
#    EU sanctions               + 1129 days  (3.1 years)
#    DOJ indictment announced   + 1210 days  (3.3 years)
# Viasat KA-SAT 2022-02-24
#    UK NCSC attribution        +   75 days  (0.2 years)
```
*Response lags from public dates. Attribution statements can come within weeks; criminal charges and sanctions usually take years, because they need evidence that can be used in court or in a legal designation.*

**Disruption.** In December 2023 a court-authorised FBI operation removed the **KV Botnet** malware from hundreds of US **SOHO** (small office/home office) routers that Volt Typhoon used to hide its origin, and blocked their communications with the botnet's controllers. DOJ notes the limits: the steps "are temporary in nature", a restart reverses them, and unpatched routers stay vulnerable, so it urged owners to replace end-of-life devices.

**Albania.** CISA's advisory [AA22-264A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-264a) says Iranian state cyber actors, calling themselves "HomeLand Justice", gained access about 14 months before a July 2022 destructive attack on Albania's government. On 7 September 2022 Albania ordered Iran's embassy staff to leave within 24 hours, [Al Jazeera reported](https://www.aljazeera.com/news/2022/9/7/albania-cuts-diplomatic-ties-with-iran-over-cyberattack); Iran called the accusations "baseless claims".

> **warn:** Do not assume a response worked because it happened. Indicted officers keep working from home; sanctioned groups keep stealing; botnets are rebuilt from new unpatched devices. Measured effects are rarely public, and even the UK's NCF says measuring the effect of covert operations "is often very hard". Report what was done, and what is known about what changed.

**Quiz:** What did the December 2023 KV Botnet operation do, according to DOJ?
A. Permanently patched every infected router
B. Arrested the Volt Typhoon operators in China
C. Deleted the malware from infected US routers and blocked their links to the botnet; the blocking steps were temporary, and a restart would undo them
D. Took control of the routers' owners' networks to monitor them

*Answer:* C. Deleted the malware from infected US routers and blocked their links to the botnet; the blocking steps were temporary, and a restart would undo them. DOJ says the court-authorised steps deleted the malware and severed connections, did not collect content, and are temporary; owners were told to replace end-of-life routers. No arrests or patches are described.

**Quiz:** Officers indicted by the US are very unlikely ever to stand trial. Why do governments still indict them?
A. Because an indictment automatically triggers UN sanctions
B. Because foreign governments must then extradite their officers
C. Because indictments are needed before any public attribution
D. Indictments publish detailed evidence, restrict the defendants' travel, give defenders details to hunt with, and show the operators are known by name

*Answer:* D. Indictments publish detailed evidence, restrict the defendants' travel, give defenders details to hunt with, and show the operators are known by name. The benefits are evidence, travel risk, defensive value and signalling. Indictments do not trigger UN sanctions or force extradition, and governments often attribute publicly long before any charges.

## Lesson 9: Pre-positioning: Volt Typhoon and access held for a crisis

**Pre-positioning** means gaining and keeping access to systems now, so that they can be disrupted later, in a crisis or a war. It inverts espionage: the spy wants data out; the pre-positioned operator wants nothing out yet, only to stay unseen and keep the door open.

You read the main Volt Typhoon advisory, AA24-038A, in *Cyber threat intelligence*: high confidence of pre-positioning in communications, energy, transportation and water, access "for at least five years" in some victims, and living-off-the-land techniques with few indicators. This lesson looks at the strategy around it: how the judgement grew, how the actor hid, what the government did, and how it differs from Salt Typhoon's espionage. The OT side, from IT networks into control systems, is in *Industrial control system and OT security*.

**How the judgement grew.** May 2023: Microsoft reports an actor active since mid-2021, targeting critical infrastructure in Guam and elsewhere in the US, and assesses "with moderate confidence" that it is developing capabilities to disrupt US to Asia communications "during future crises". 31 January 2024: DOJ announces the KV Botnet disruption, and FBI Director Christopher Wray says the hackers were "pre-positioning to cause real-world harm to American citizens and communities in the event of conflict". 7 February 2024: AA24-038A states the assessment "with high confidence". On CISA's China page, CISA, NSA and FBI assess that such actors position themselves to "disrupt critical functions at a time of their choosing".

Notice that none of these documents names a specific crisis. They speak of disruption "during future crises" or "in the event of conflict", and a careful brief keeps it that way rather than adding a scenario the sources do not state.

**Animation: How Volt Typhoon hid its origin, and what the takedown removed**
1. The operator does not connect from China directly. Traffic passes through hijacked routers in US homes and small offices, so it arrives from local-looking addresses.
2. Inside, the operator uses valid accounts and built-in tools to move from the edge device to the IT domain, and works towards systems that reach OT.
3. DOJ: most KV Botnet routers were end-of-life Cisco and NetGear models with no more security patches. Old edge devices are free infrastructure for an attacker.
4. December 2023: the court-authorised operation deletes the malware and cuts the routers from the botnet. The relay layer goes dark, until new unpatched devices are found.
5. Defenders' view points: unusual sessions on their own edge devices, logins with valid accounts from residential addresses, admin tools run on domain controllers.

```
from datetime import date
# Edge and SOHO devices at a small utility (SYNTHETIC inventory).
# eol = vendor's end of support; peers = distinct external IPs this
# device opened sessions TO last week (from flow logs).
today = date(2026, 11, 23)
devices = [
    ("branch-router-1", "SOHO router", date(2019, 1, 31),  True,  212),
    ("branch-router-2", "SOHO router", date(2028, 6, 30),  True,    3),
    ("hq-vpn",          "VPN gateway", date(2027, 3, 31),  True,    9),
    ("plant-modem",     "cell modem",  date(2021, 12, 31), False,   1),
]
for name, kind, eol, exposed, peers in devices:
    flags = []
    if eol < today:
        flags.append("past end of support")
    if eol < today and exposed:
        flags.append("REPLACE: unpatchable and internet-facing")
    if peers > 50:
        flags.append(f"HUNT: talks to {peers} external hosts (relay?)")
    print(f"{name:16} {kind:12} " + ("; ".join(flags) or "ok"))

# Output:
# branch-router-1  SOHO router  past end of support; REPLACE: unpatchable and internet-facing; HUNT: talks to 212 external hosts (relay?)
# branch-router-2  SOHO router  ok
# hq-vpn           VPN gateway  ok
# plant-modem      cell modem   past end of support
```
*A defender-side check on a synthetic inventory: devices past end of support and exposed to the internet go on the replacement list; one also shows relay-like traffic and goes to the hunt team.*

**Contrast: Salt Typhoon's espionage.** The 2025 joint advisory AA25-239A describes Chinese state-sponsored actors, overlapping with industry names such as Salt Typhoon, targeting "large backbone routers of major telecommunications providers" since at least 2021. Its purpose statement is about intelligence: the stolen data can let Chinese services track their targets' communications and movements. It also names three Chinese companies that supply such services to PLA and MSS units.

Both campaigns go after network devices. The purposes differ, so the defensive plans differ: for espionage, find and evict the actor and protect sensitive traffic, for example with end-to-end encryption; for pre-positioning, also plan to keep operating while the actor is still inside, with manual operation of physical processes, offline backups and tested restoration.

For the contested Chinese counter-claims about Volt Typhoon, see lesson 6's handling: report them, label them, and weigh their evidence.

> **key:** Pre-positioning turns "detect and evict" into "detect, evict, and be ready to run without the network". If an advisory says an actor is positioned to disrupt, the response plan has to include continuity of the physical service, not only incident response on computers.

**Quiz:** How did the public judgement about Volt Typhoon's purpose change between May 2023 and February 2024?
A. From a high-confidence espionage finding to a low-confidence disruption guess
B. It did not change; both said the actor was stealing data for profit
C. From a government finding to a vendor retraction
D. From Microsoft's moderate-confidence assessment of capability development for future crises to a high-confidence US government assessment of pre-positioning to disrupt

*Answer:* D. From Microsoft's moderate-confidence assessment of capability development for future crises to a high-confidence US government assessment of pre-positioning to disrupt. Microsoft said 'moderate confidence' about developing disruptive capability; AA24-038A said 'high confidence' about pre-positioning. Neither described profit, and no retraction occurred; the vendor disputes concerned the Chinese CVERC claims.

**Quiz:** Your inventory script flags an end-of-life SOHO router that is internet-facing and talks to 212 external hosts a week. What is the right next step?
A. Reboot it, since a restart removes botnet malware permanently
B. Treat it as possibly compromised: preserve its logs and configuration for the hunt team, then replace it rather than just reboot it
C. Ignore it, since SOHO routers cannot affect corporate networks
D. Leave it running to watch the attacker indefinitely without telling anyone

*Answer:* B. Treat it as possibly compromised: preserve its logs and configuration for the hunt team, then replace it rather than just reboot it. DOJ notes a restart undoes only the temporary steps and leaves the device vulnerable; end-of-life devices cannot be patched. Collect evidence first, then remove the device. Quiet indefinite monitoring without an owner or plan is not a response.

## Lesson 10: Wartime cyber in Ukraine, 2022: wipers, a satellite network, the grid

Russia's full-scale invasion of Ukraine on 24 February 2022 put cyber operations to their largest public test yet in a war between states. Cyber operations against Ukraine were not new: according to a 2020 US indictment of six officers of GRU Unit 74455 and to UK government attributions, Russia's GRU had already cut power in 2015 and 2016 (taught in *Industrial control system and OT security*) and released NotPetya in 2017 (in *A history of hacking: landmark incidents and what they changed*). This lesson tells the 2022 operations through the reports that documented them: what happened, who attributed it and how confidently, and what defenders saw.

A reminder of one term: a **wiper** destroys data or makes disks unbootable; several 2022 wipers posed as ransomware.

**Animation: Days from 1 January 2022: cyber operations alongside the war**
1. 13 January: WhisperGate wipes Ukrainian systems behind a fake ransom note, alongside defacements of government websites.
2. 23 February, the eve of the invasion: HermeticWiper hits Ukrainian organisations. 24 February: IsaacWiper, and the attack on Viasat's modems, which the NCSC says began about an hour before the invasion.
3. 8 April: Industroyer2 is set to run at 16:10 UTC against high-voltage substations, with wipers to erase traces. ESET and CERT-UA worked to protect the network.
4. 10 October: an OT attack trips substation breakers as missile strikes begin across Ukraine; 12 October: CaddyWiper. Whether the timing was coordinated is not established.

**January and February: wipers.** Microsoft reported on 15 January 2022 that destructive malware "first appeared on victim systems in Ukraine on January 13". It overwrote the **MBR** (master boot record, the first sector of a disk that starts the boot process) with a ransom note, but had no recovery mechanism: "the ransomware note is a ruse". Microsoft tracked the actor as DEV-0586, now Cadet Blizzard. In May 2022 the UK NCSC said Russian military intelligence was "almost certainly involved" in the 13 January defacements and WhisperGate.

ESET, a Slovak security company, reported [HermeticWiper](https://www.welivesecurity.com/2022/03/01/isaacwiper-hermeticwizard-wiper-worm-targeting-ukraine/) from about 14:52 UTC on 23 February, spread inside networks by a worm ESET named HermeticWizard using SMB and WMI (Windows file sharing and management), and signed with a code-signing certificate issued to "Hermetica Digital Ltd". At the time ESET had "not yet been able to attribute these attacks to a known threat actor". A second wiper, IsaacWiper, hit a government network on 24 February.

**24 February: Viasat.** Viasat's own account says malicious traffic from modems in Ukraine was first seen around 03:02 UTC, and that "tens of thousands" of modems dropped off its KA-SAT satellite broadband network over about 45 minutes from 04:15 UTC. The attacker exploited a misconfigured VPN appliance to reach the network's management segment, then sent "legitimate, targeted management commands" to many modems at once, overwriting key data in their flash memory with a wiper that SentinelLabs researchers named AcidRain. Several thousand customers in Ukraine and tens of thousands elsewhere in Europe were cut off; Viasat shipped nearly 30,000 replacement modems.

Viasat did not name an attacker. On 10 May 2022 the [NCSC](https://www.ncsc.gov.uk/news/russia-behind-cyber-attack-with-europe-wide-impact-hour-before-ukraine-invasion) said Russia was "almost certainly" responsible, that the primary target was believed to be the Ukrainian military, and that wind farms in central Europe and other internet users were also affected. The same day an EU declaration condemned "the malicious cyber activity conducted by the Russian Federation" against the KA-SAT network, noting that it also affected several EU member states.

**April: Industroyer2.** [ESET](https://www.welivesecurity.com/2022/04/12/industroyer2-industroyer-reloaded/), working with **CERT-UA** (Ukraine's government computer emergency response team), found that Sandworm "made an attempt to deploy" a new grid tool, Industroyer2, against high-voltage substations, scheduled for 8 April 2022 at 16:10 UTC. Unlike its 2016 predecessor it spoke only one protocol, IEC 60870-5-104 (IEC-104, an international standard that grid control systems use to command substation equipment such as protection relays), and came with wipers for Windows (CaddyWiper), Linux and Solaris. ESET assessed "with high confidence" that Sandworm was responsible.

**October: a grid attack with built-in tools.** Mandiant later reported that Sandworm was inside a Ukrainian utility from June 2022 or earlier. On 10 October it mounted a disk image that ran the operator's own SCADA (supervisory control and data acquisition) software utility to, in Mandiant's words, "likely trip" substation breakers, causing a power cut that "coincided with mass missile strikes" across Ukraine. Two days later it spread CaddyWiper through the IT network using group policy. Mandiant was careful: "While we lack sufficient evidence to assess a possible link, we note that the timing of the attack overlaps with Russian kinetic operations."

```
from datetime import datetime, timedelta, timezone
# Merge events from three sources into one UTC timeline (SYNTHETIC).
# The SCADA historian logs local time (UTC+3); the rest log UTC.
UTC, LOCAL = timezone.utc, timezone(timedelta(hours=3))
raw = [
    ("webserver", "2022-06-14 09:12", UTC,   "web shell file created"),
    ("edr",       "2022-08-02 22:40", UTC,   "new admin account on hypervisor"),
    ("historian", "2022-10-10 17:31", LOCAL, "breaker OPEN commands, 3 substations"),
    ("edr",       "2022-10-10 14:25", UTC,   "ISO image mounted on SCADA server"),
    ("edr",       "2022-10-12 06:02", UTC,   "wiper spread by group policy"),
]
events = sorted(
    (datetime.strptime(t, "%Y-%m-%d %H:%M").replace(tzinfo=tz)
       .astimezone(UTC), src, what)
    for src, t, tz, what in raw)
first = events[0][0]
for when, src, what in events:
    day = (when - first).days
    print(f"{when:%Y-%m-%d %H:%M}Z  day {day:3}  {src:9} {what}")

# Output:
# 2022-06-14 09:12Z  day   0  webserver web shell file created
# 2022-08-02 22:40Z  day  49  edr       new admin account on hypervisor
# 2022-10-10 14:25Z  day 118  edr       ISO image mounted on SCADA server
# 2022-10-10 14:31Z  day 118  historian breaker OPEN commands, 3 substations
# 2022-10-12 06:02Z  day 119  edr       wiper spread by group policy
```
*Building one UTC timeline from three synthetic log sources shaped like a published grid intrusion. The historian logs local time (UTC+3), so it is converted before sorting.*

**Predict:** Suppose you had forgotten to convert the historian's local timestamps to UTC. What would the timeline have suggested about the disk image and the breaker commands?

*Answer:* The breaker commands would appear at 17:31, about three hours after the disk image was mounted at 14:25, instead of six minutes after it. The tight causal link between "image mounted on the SCADA server" and "breakers opened" would vanish, and an analyst might look for a second, later intrusion step that never happened. Mixed time zones are one of the most common timeline errors; normalise everything to UTC first and record the original zone.

> **warn:** A coincidence in time is not proof of coordination. Mandiant noted the overlap with missile strikes and explicitly declined to claim a link. When you build a timeline, keep "happened at the same time" and "was planned together" as separate statements, with separate evidence.

**Quiz:** Why did wind farms in central Europe lose connectivity during an attack aimed at Ukraine?
A. They depended on the same commercial satellite broadband service, whose modems were knocked offline across Europe by commands sent through its management network
B. Their own control systems were directly targeted by a separate wiper
C. Russia attacked the European power grid at the same time
D. The wind farms used Ukrainian accounting software with a poisoned update

*Answer:* A. They depended on the same commercial satellite broadband service, whose modems were knocked offline across Europe by commands sent through its management network. Viasat says the attacker reached the management segment and sent commands that wiped key data on tens of thousands of modems; the NCSC lists wind farms among those affected. Neither source describes a separate attack on the farms or the grid. The poisoned update is NotPetya, 2017.

**Quiz:** ESET said in March 2022 that it had not yet attributed HermeticWiper, while in April it attributed Industroyer2 to Sandworm with high confidence. What best explains the difference?
A. ESET only attributes malware that targets power grids
B. The government told ESET who wrote Industroyer2
C. ESET identified Industroyer2 as a new variant of Industroyer, already tied to Sandworm, sharing code with its IEC 104 payload; the new wipers had no such overlap
D. HermeticWiper was signed, and signed malware cannot be attributed

*Answer:* C. ESET identified Industroyer2 as a new variant of Industroyer, already tied to Sandworm, sharing code with its IEC 104 payload; the new wipers had no such overlap. ESET wrote that the Hermetic families shared no significant code with samples in its collection, while Industroyer2 'shares number of code similarities' with the 2016 tool's IEC 104 payload. Attribution follows evidence, not target type or a signature.

## Lesson 11: What the war showed, and what is still argued about

Before 2022 many people expected a war between cyber powers to open with crippling cyber attacks. The operations in the last lesson were real and some were serious, yet Ukraine's networks, power and government kept working. What do the published analyses conclude, and how firmly?

**Microsoft, June 2022.** In [Defending Ukraine: Early Lessons from the Cyber War](https://blogs.microsoft.com/on-the-issues/2022/06/22/defending-ukraine-early-lessons-from-the-cyber-war/), Microsoft described Russia's strategy as three efforts: destructive attacks in Ukraine, network penetration and espionage outside Ukraine, and influence operations worldwide. It reported intrusion efforts against 128 organisations in 42 countries outside Ukraine, and that "the Russian targeting we've identified has been successful 29 percent of the time". It credited Ukraine's rapid move of government data into the public cloud, hosted in data centres across Europe (Russia had hit a government data centre with a cruise missile), and endpoint protection that could be updated quickly.

**Carnegie, December 2022.** In a paper for the Carnegie Endowment for International Peace, analyst Jon Bateman concluded that "Russia's cyber operations in Ukraine have apparently not had much military impact", that intelligence collection, not fires, was likely their main focus, and that "perhaps the most important" constraints were "inadequate Russian cyber capacity, weaknesses in Russia's non-cyber institutions, and exceptional defensive efforts by Ukraine and its partners". It also notes that "Most Western observers agree" on the limited strategic impact, "but there is less consensus on why", and calls its findings "tentative insights" representing "one reasonable interpretation of fragmentary, conflicting, and evolving data".

**Mandiant, November 2023.** Russia's 2022 grid attack shows an OT capability that, Mandiant warned, could be developed "against other SCADA systems" too, and it might have been developed in as little as two months. Limited impact so far is not limited capability.

**Animation: Claims about the cyber war, and how well each is supported**
1. Four common claims about cyber in the war. The tone shows support in the sources read here: green well documented, grey contested or unknown.
2. Destructive operations against Ukraine were frequent: documented by Microsoft, ESET, Mandiant and governments, with named malware and dates.
3. Spillover beyond Ukraine: the Viasat attack cut users across Europe, documented by Viasat and the NCSC. Microsoft also reports espionage outside Ukraine.
4. Cyber had little strategic impact: the majority view, per Carnegie, yet built on what its author calls fragmentary, conflicting and evolving data. Hold it as a tentative finding.
5. Cyber timed with strikes: Microsoft reported Russia coupling some cyberattacks with conventional weapons; for the October 2022 grid attack Mandiant saw an overlap but lacked evidence of a link. Keep it open.

**Spillover and norms.** The Viasat attack reached far beyond its believed military target: personal and commercial users and wind farms in central Europe lost connectivity. That is the kind of effect norm (f) and international humanitarian law worry about (in war, attacks must be aimed at military objectives, and expected harm to civilians must not be excessive for the military advantage sought), and part of why the UK and the EU named Russia for it on the same day. The NCF's 2023 document adds another worry from the same war: cyber criminals and hacktivists "explicitly aligning themselves with each side's political objectives", showing "the potential growth of ideologically driven cyber-attacks outside of any state influence or control at all".

**Practices the sources credit**, which transfer to any organisation:

- Keep critical data and services out of a single physical location: cloud hosting and tested offline backups.
- Keep endpoint protection connected and updatable, so new wiper detections arrive in hours.
- Share fast across companies and national CERTs, as ESET and CERT-UA did with Industroyer2.
- For physical services, practise running without the network.

> **warn:** Both "cyber war turned out to be hype" and "cyber decided the war" overclaim. The public record is partial: most operations and most defensive successes are classified or unpublished. State which source a conclusion comes from, what data it rests on, and whether its author calls it a finding or a hypothesis.

**Quiz:** What does Microsoft's figure 'successful 29 percent of the time' refer to?
A. The share of all Ukrainian organisations that were breached
B. The share of Russian targeting that Microsoft itself identified which succeeded, in Microsoft's own data
C. The share of Russian wipers that destroyed data
D. The share of NATO governments compromised during the war

*Answer:* B. The share of Russian targeting that Microsoft itself identified which succeeded, in Microsoft's own data. The sentence is about 'the Russian targeting we've identified'. It is a statistic over Microsoft's visibility, not over all of Ukraine, all wipers or all NATO governments. Always ask what population a percentage is computed over.

**Quiz:** Which statement is best supported by the sources in this lesson?
A. Russia's cyber operations were coordinated with every missile strike
B. Cyber operations played no role at all in the war
C. Russian cyber operations in Ukraine were frequent and real, but their military impact appears limited, and the reasons are still debated
D. Ukraine's defence succeeded only because Russia chose not to attack

*Answer:* C. Russian cyber operations in Ukraine were frequent and real, but their military impact appears limited, and the reasons are still debated. Microsoft, ESET and Mandiant document many operations; Carnegie reports a majority view of limited strategic impact with 'less consensus on why'. Mandiant declined to link the October attack to missile strikes, and nobody claims cyber played no role.

## Lesson 12: North Korea's revenue operations: banks, crypto and IT workers

Most states hack to learn or to break things. North Korea also hacks to get paid. Treasury says its Bluenoroff group was formed "to earn revenue illicitly in response to increased global sanctions", partly for "its growing nuclear weapons and ballistic missile programs".

**Bangladesh Bank, February 2016.** After spearphishing into the bank's network, the operators reached the computers connected to **SWIFT** (Society for Worldwide Interbank Financial Telecommunication, the bank-to-bank payment messaging network) and, in DOJ's words, "sent fraudulently authenticated SWIFT messages directing the Federal Reserve Bank of NY to transfer funds". The theft netted USD 81 million. Treasury adds that the operators made over 36 large transfer requests, attempting USD 851 million in total, "before a typographical error alerted personnel to prevent the additional funds from being stolen". The 2018 complaint ties the same team to Sony Pictures and WannaCry (both in *A history of hacking*).

**From banks to crypto.** A February 2021 [indictment](https://www.justice.gov/archives/opa/pr/three-north-korean-military-hackers-indicted-wide-ranging-scheme-commit-cyberattacks-and) charged three programmers of the RGB with a conspiracy to steal and extort more than USD 1.3 billion: attempted bank thefts of more than USD 1.2 billion from 2015 to 2019, ATM "cash-out" schemes the US calls FASTCash, fake cryptocurrency trading apps that installed a backdoor (the AppleJeus family), and thefts from cryptocurrency companies. On 26 February 2025 the [FBI](https://www.ic3.gov/PSA/2025/PSA250226) said North Korea was responsible for the theft of about USD 1.5 billion in virtual assets from the exchange Bybit, activity it calls "TraderTraitor", and asked exchanges and other services to block the laundering addresses. How that theft worked is taught in *Smart contract and blockchain security*.

**Animation: How the remote IT worker scheme works, and where it can be caught**
1. North Korean IT workers abroad apply for remote jobs at foreign companies using stolen or fake identities, sometimes with help from people in other countries.
2. The company ships a laptop to a US address. A paid facilitator hosts it in a 'laptop farm' and connects remote-control hardware, so the worker abroad appears to be in the US.
3. Salary flows to accounts of shell companies set up by facilitators, then onward. DOJ says such schemes fund the regime, including its weapons programmes.
4. Some workers also steal: export-controlled data from a defence contractor, and cryptocurrency from a blockchain firm in one indicted case.
5. Catch points: identity proofing at hiring, where the laptop really is, remote-control hardware on it, logins from hosting networks, and who receives the salary.

**Remote IT workers.** A [May 2022 State Department, Treasury and FBI advisory](https://ofac.treasury.gov/media/923126/download?inline) said such workers can individually earn "more than USD 300,000 a year in some cases", and teams "more than USD 3 million annually", much of it supporting regime priorities including weapons programmes. On 30 June 2025 [DOJ announced](https://www.justice.gov/opa/pr/justice-department-announces-coordinated-nationwide-actions-combat-north-korean-remote) searches of 29 suspected laptop farms in 16 states and seizures of 29 accounts, 21 websites and about 200 computers.

In one indicted scheme, from about 2021 to October 2024, the defendants used the identities of more than 80 US persons to get jobs at more than 100 US companies, hosted company laptops with **KVM** ("keyboard-video-mouse") switches for remote control, and ran shell companies to receive pay. One worker took data controlled under ITAR (International Traffic in Arms Regulations, US export rules for defence technology). In another case, four North Koreans were charged after two of them, hired by blockchain firms under false identities, stole cryptocurrency worth over USD 900,000, one by modifying smart contracts, and laundered it through the Tornado Cash mixer.

```
# Verification signals for remote hires (SYNTHETIC records).
# No single signal proves fraud; several together mean "verify in person".
SIGNALS = {
    "ship_mismatch":  (2, "laptop shipped to an address that is not the hire's home"),
    "kvm_seen":       (3, "KVM or remote-control hardware on the laptop's USB bus"),
    "hosting_logins": (2, "logins from VPN or hosting networks, not home broadband"),
    "new_llc_payee":  (2, "salary paid to a recently formed company, not the person"),
    "id_reused":      (3, "identity details match another employee or applicant"),
}
hires = {
    "dev-0412": ["ship_mismatch"],
    "dev-0419": ["ship_mismatch", "kvm_seen", "hosting_logins", "new_llc_payee"],
    "ops-0177": ["hosting_logins"],
}
for who, seen in hires.items():
    score = sum(SIGNALS[s][0] for s in seen)
    action = "escalate: verify identity in person" if score >= 5 else "no action"
    print(f"{who}: score {score:2} -> {action}")
    for s in seen:
        print("    -", SIGNALS[s][1])

# Output:
# dev-0412: score  2 -> no action
#     - laptop shipped to an address that is not the hire's home
# dev-0419: score  9 -> escalate: verify identity in person
#     - laptop shipped to an address that is not the hire's home
#     - KVM or remote-control hardware on the laptop's USB bus
#     - logins from VPN or hosting networks, not home broadband
#     - salary paid to a recently formed company, not the person
# ops-0177: score  2 -> no action
#     - logins from VPN or hosting networks, not home broadband
```
*Verification signals for remote hires, scored on synthetic records. The signals come from the scheme DOJ describes: shipping addresses, KVM hardware, hosting-network logins, shell-company payees and reused identities.*

**Defender's view.** Prevent: verify identity at hiring with documents checked against a live person, ship equipment only to a verified home address, and pay only accounts in the employee's own name. Detect: device inventory that flags remote-control hardware, logins from VPN or hosting networks instead of home broadband, and one identity's details appearing on several applications. Respond: restrict access first, preserve evidence, involve legal counsel and report to law enforcement; paying a sanctioned entity can itself create legal exposure.

For crypto firms the controls are those of *Smart contract and blockchain security*: protect signing keys, check what is really being signed, and monitor for abnormal withdrawals, because stolen funds are converted fast.

> **warn:** Base checks on verification signals, never on nationality, accent or ethnicity. The schemes used stolen identities of real people, often US citizens, so profiling would both miss them and discriminate against genuine applicants. The question is always "is this person who they say they are, where they say they are?"

**Quiz:** In the laptop-farm schemes DOJ describes, what job did the KVM switches do?
A. They let workers abroad control company laptops remotely, so the laptops appeared to be used from inside the US
B. They encrypted the stolen data before exfiltration
C. They mined cryptocurrency on the company's hardware
D. They hid the laptops from the company's asset inventory

*Answer:* A. They let workers abroad control company laptops remotely, so the laptops appeared to be used from inside the US. DOJ says facilitators hosted company laptops and connected them to KVM hardware 'designed to allow for remote access'. The laptop's location is real; the person at the keyboard is not where the company thinks. Nothing describes encryption, mining or hiding from inventory.

**Quiz:** The Bangladesh Bank operators attempted to move USD 851 million but stole USD 81 million. According to Treasury, what stopped the rest?
A. SWIFT's software rejected messages over a fixed limit
B. The bank's antivirus detected the malware during the transfers
C. The Federal Reserve required two-factor approval for every transfer
D. A typographical error alerted personnel, who then prevented the additional transfers

*Answer:* D. A typographical error alerted personnel, who then prevented the additional transfers. Treasury: the operators made over 36 large transfer requests 'before a typographical error alerted personnel'. The sources describe no automatic limit, antivirus detection or extra approval step stopping the transfers.

## Lesson 13: Threat-informed defence: from a state threat to your detections

You now know what states want, how they organise, how governments name them and how they respond. The defender's question is narrower: *which of their behaviours could we see and stop tomorrow?* **Threat-informed defence** is the practice of answering that systematically; MITRE's [Center for Threat-Informed Defense](https://ctid.mitre.org/) (CTID) describes its work as building on MITRE ATT&CK, "an important foundation for threat-informed defense".

A workable loop for a state threat:

1. **Pick relevant groups** by sector and purpose: a water utility starts with actors assessed to pre-position in water; a crypto firm with North Korean revenue groups.
2. **Read the joint advisories** about them, from CISA, the NCSC and partners (such as AA24-038A and AA25-239A), and their ATT&CK group entries.
3. **Map behaviours to techniques**, noting the ATT&CK version used.
4. **Compare with tested detections and mitigations**; rank gaps by how many relevant groups use each technique.
5. **Hunt, fix and re-test**, then repeat when the next advisory appears.

**ATT&CK group entries.** Each group page summarises attribution and lists techniques with references. For example, [G1017 Volt Typhoon](https://attack.mitre.org/groups/G1017/) is "a People's Republic of China (PRC) state-sponsored actor that has been active since at least 2021"; [G0034 Sandworm Team](https://attack.mitre.org/groups/G0034/) "has been attributed to Russia's General Staff Main Intelligence Directorate (GRU) Main Center for Special Technologies (GTsST) military unit 74455"; [G0032 Lazarus Group](https://attack.mitre.org/groups/G0032/) is "attributed to the Reconnaissance General Bureau (RGB)".

Two cautions. Names do not line up perfectly: AA25-239A warns that vendor names "may not be a 1:1 correlation to the authoring agencies' understanding". And technique IDs move between versions: as you saw in *Cyber threat intelligence*, a 2024 advisory's T1070.001 (Clear Windows Event Logs) is T1685.005 in today's ATT&CK.

**Animation: A synthetic advisory against our detections: where the gaps are**
1. Rows: techniques from a synthetic joint advisory. Columns: whether group A or B is said to use each, and whether we have a tested detection (1 yes, 0 no).
2. Gaps are rows with 0 in the detection column. T1190, exploiting public-facing applications, is used by both groups and is undetected: the first priority.
3. T1070.001 looks undetected under its old id, but our rule is tagged T1685.005, the same technique today. After remapping it counts as covered.
4. Coverage is 3 of 6 techniques, but 5 of 9 group-technique uses. Weighting by relevance shows what matters to this organisation, not just to the list.

```
# Coverage check: SYNTHETIC advisory for groups A and B, toy detections.
advisory = {   # technique (ATT&CK v14 id): groups said to use it
    "T1190":     ["A", "B"],   # Exploit Public-Facing Application
    "T1078":     ["A", "B"],   # Valid Accounts
    "T1003.003": ["A"],         # OS Credential Dumping: NTDS
    "T1070.001": ["A", "B"],   # Clear Windows Event Logs (old id)
    "T1484.001": ["B"],         # Group Policy Modification
    "T1090":     ["A"],         # Proxy
}
moved = {"T1070.001": "T1685.005"}       # id moved after v14
detections = {"T1078", "T1685.005", "T1003.003"}  # our tested rules (v19)

rows = []
for t, groups in advisory.items():
    now = moved.get(t, t)
    covered = now in detections
    rows.append((len(groups), t, now, covered))
rows.sort(key=lambda r: (r[3], -r[0]))   # gaps, then most used
for n, t, now, ok in rows:
    tag = "covered" if ok else "GAP"
    alias = f"(now {now})" if now != t else ""
    print(f"{tag:8} {t:10} {alias:16} used by {n} group(s)")
done = sum(r[3] for r in rows)
print(f"coverage: {done}/{len(rows)}; weighted by groups: "
      f"{sum(r[0] for r in rows if r[3])}/{sum(r[0] for r in rows)}")

# Output:
# GAP      T1190                       used by 2 group(s)
# GAP      T1484.001                   used by 1 group(s)
# GAP      T1090                       used by 1 group(s)
# covered  T1078                       used by 2 group(s)
# covered  T1070.001  (now T1685.005)  used by 2 group(s)
# covered  T1003.003                   used by 1 group(s)
# coverage: 3/6; weighted by groups: 5/9
```
*Coverage of a synthetic advisory against a toy detection set, after remapping moved technique ids. Gaps are sorted first, and by how many relevant groups use them.*

**Beyond detections.** Advisories also list mitigations, and many of the most valuable ones are not alerts: replace end-of-life edge devices, require phishing-resistant multi-factor authentication, segment IT from OT, keep offline backups of identity systems, and, for revenue threats, harden hiring and payment processes. Track these in the same coverage table as "mitigated" rather than "detected".

**Test, do not assume.** A rule tagged with a technique is not coverage until it has fired on a realistic test. Emulating a relevant group's published behaviours in your own environment, under an agreed plan, is how you find out; *Adversary emulation, red teaming and purple teaming* teaches how.

> **key:** A state threat becomes useful to a defender at the level of techniques and processes: which behaviours of which relevant groups can we prevent, detect or recover from, tested, today? Everything else in this course (purpose, attribution, law, responses) helps choose the groups and set priorities.

**Quiz:** Your coverage table shows four gaps. Which should normally go first?
A. The technique used by every relevant group that you can neither detect nor mitigate
B. The technique with the highest ATT&CK id number
C. The technique most recently added to ATT&CK
D. Whichever technique is easiest to write a rule for, regardless of use

*Answer:* A. The technique used by every relevant group that you can neither detect nor mitigate. Prioritise by relevance and exposure: a behaviour shared by all the groups you care about and currently invisible is the biggest risk. ID numbers and recency say nothing about risk; easy rules are fine to do too, but not first by default.

**Quiz:** AA25-239A says vendor names 'may not be a 1:1 correlation' to the agencies' understanding. What does that mean for your coverage work?
A. Ignore vendor reports and use only government advisories
B. Keep techniques from each source labelled with that source, rather than merging every vendor report under one actor name
C. Assume every vendor name for the actor describes exactly the same operators
D. Stop mapping techniques until the names are reconciled

*Answer:* B. Keep techniques from each source labelled with that source, rather than merging every vendor report under one actor name. Names cover overlapping but not identical activity. Labelling by source keeps you honest about what was seen by whom, while still using all the reports. Discarding vendor data, assuming equality, or stopping work are all worse.

## Lesson 14: Putting it together: a state-threat brief, and practice

A headline lands on Monday: *"Foreign state hackers found in water systems."* Your manager asks two questions: is it true, and what do we do? Everything in this course turns into five questions you can answer in an hour:

1. **Purpose**: espionage, disruption, influence, pre-positioning or revenue? This predicts what is at risk.
2. **Claim**: who said it (government, vendor, journalist), at which level (technical, operational, strategic), in which exact words and with what confidence? Is anything contested?
3. **Context**: does it touch a norm or legal line that governments cite, and has there been a response (advisory, indictment, sanctions, disruption)?
4. **Relevance**: do we run the targeted technology or sector? Which ATT&CK techniques does the advisory map, and which do we cover?
5. **Action**: what do we hunt, fix and prepare this week, and who owns it?

**Animation: From headline to actions in five questions**
1. A headline is a claim about someone else's claim. Start by finding the primary source it rests on.
2. From the source, answer purpose and claim: what was the operation for, who says so, at which level and how confidently.
3. Next, context: does it touch a norm or legal line that governments cite, and has there been a response?
4. Then relevance: compare the advisory's technologies and techniques with your own inventory and coverage.
5. End with owned actions: hunt, fix, prepare. The brief's value is measured by these, not by naming a country.

```
# Check each attribution sentence in a draft brief: who said it, which
# rung of the ladder it is on, and how sure they were. (SYNTHETIC draft)
import re
draft = [
    "Russia hacked the satellite network.",
    "The UK NCSC assessed Russia was almost certainly responsible (May 2022).",
    "Vendor X links the wiper to cluster UNC-0000 with moderate confidence.",
    "The group is a front for a contractor.",
]
WORDS = r"almost certainly|highly likely|likely|realistic possibility|unlikely"
CONF = r"(high|moderate|low) confidence"
WHO = r"\b(NCSC|CISA|FBI|DOJ|vendor|Mandiant|Microsoft|ESET|government)\b"
for s in draft:
    missing = []
    if not re.search(WHO, s, re.I):
        missing.append("who says so")
    if not (re.search(WORDS, s, re.I) or re.search(CONF, s, re.I)):
        missing.append("likelihood or confidence")
    print(("OK    " if not missing else "FIX   ") + s)
    if missing:
        print("      missing:", ", ".join(missing))

# Output:
# FIX   Russia hacked the satellite network.
#       missing: who says so, likelihood or confidence
# OK    The UK NCSC assessed Russia was almost certainly responsible (May 2022).
# OK    Vendor X links the wiper to cluster UNC-0000 with moderate confidence.
# FIX   The group is a front for a contractor.
#       missing: who says so, likelihood or confidence
```
*A draft-checking aid: every attribution sentence should say who makes the claim and how likely or how confident they are. Real review is done by people; this catches the habit.*

**A one-paragraph brief that passes the checks** (synthetic organisation, real sources):

*Bottom line: replace our two end-of-life branch routers this month and hunt for admin-tool use on domain controllers.* *Basis: in February 2024 US agencies assessed "with high confidence" that PRC state-sponsored actors known as Volt Typhoon were pre-positioning in water and other sectors to disrupt them in a crisis (AA24-038A); a December 2023 court-authorised operation removed their malware from hundreds of US routers, most of them end-of-life (DOJ).* *China's CVERC disputes the attribution; the vendors it cited reject its claims.* *We run the same router class; we have detections for 3 of the 6 techniques in our test set.* *Owner: infrastructure lead, review in 30 days.*

Every claim carries its source, its words and its date; the contested claim is reported, not hidden; the actions are owned.

**Practise legally.** Work only with public material, your own lab, or platforms that invite you.

- [MITRE ATT&CK CTI training](https://attack.mitre.org/resources/learn-more-about-attack/training/cti/): free modules on mapping reports to ATT&CK and comparing groups.
- [CCDCOE Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Main_Page): hypothetical scenarios inspired by real incidents, each with a full legal analysis; try your own answer before reading theirs.
- Read [AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) and [AA25-239A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a) end to end, and write the five-question brief for an imaginary utility and an imaginary telecom provider.
- [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/) and [Blue Team Labs Online](https://blueteamlabs.online/): defensive investigations, including threat intelligence and timeline challenges.

> **key:** State cyber operations are strategy carried out through ordinary intrusion steps. Read the purpose, keep every attribution claim tied to its source and exact words, know which legal and diplomatic lines are being argued about, and turn it all into tested defences against the behaviours of the groups that matter to you.

**Quiz:** A vendor blog says 'Country X is behind the attack'; no government has commented. How should your brief state it?
A. Country X attacked the company
B. Governments have confirmed Country X is responsible
C. It is impossible to say anything until a court rules
D. Vendor V attributes the activity to a group it links to Country X, with the confidence V states; no government attribution so far

*Answer:* D. Vendor V attributes the activity to a group it links to Country X, with the confidence V states; no government attribution so far. Name who made the claim, at what level and with what confidence, and say what is missing. The first two options strip or invent the source; waiting for a court would mean saying nothing useful for years.

**Quiz:** Which part of a state-threat brief is most directly measured by whether the brief was worth writing?
A. The name of the country responsible
B. The number of sources cited
C. The owned actions: what will be hunted, fixed or prepared, by whom and by when
D. The length of the background section

*Answer:* C. The owned actions: what will be hunted, fixed or prepared, by whom and by when. As the prerequisite course stressed, intelligence is judged by the decisions it enables. A country name or a long source list may be accurate and still change nothing.

## Sources

- [US DOJ: Grand jury indicts 12 Russian intelligence officers (13 July 2018)](https://www.justice.gov/archives/opa/pr/grand-jury-indicts-12-russian-intelligence-officers-hacking-offenses-related-2016-election)
- [US DOJ: Six Russian GRU officers charged (Sandworm, 19 October 2020)](https://www.justice.gov/archives/opa/pr/six-russian-gru-officers-charged-connection-worldwide-deployment-destructive-malware-and)
- [US DOJ: North Korean regime-backed programmer charged (Park Jin Hyok, 2018)](https://www.justice.gov/archives/opa/pr/north-korean-regime-backed-programmer-charged-conspiracy-conduct-multiple-cyber-attacks-and)
- [US DOJ: 12 Chinese contract hackers and law enforcement officers charged (i-Soon, 2025)](https://www.justice.gov/opa/pr/justice-department-charges-12-chinese-contract-hackers-and-law-enforcement-officers-global)
- [US DOJ: Court-authorised disruption of the KV Botnet (31 January 2024)](https://www.justice.gov/archives/opa/pr/us-government-disrupts-botnet-peoples-republic-china-used-conceal-hacking-critical)
- [US Treasury: Sanctions on Lazarus, Bluenoroff and Andariel (13 September 2019)](https://home.treasury.gov/news/press-releases/sm774)
- [Council of the EU: First ever sanctions against cyber-attacks (30 July 2020)](https://www.consilium.europa.eu/en/press/press-releases/2020/07/30/eu-imposes-the-first-ever-sanctions-against-cyber-attacks/)
- [UK government: UK exposes Russian cyber attacks (GRU, 4 October 2018)](https://www.gov.uk/government/news/uk-exposes-russian-cyber-attacks)
- [UK government: Explaining uncertainty in UK intelligence assessment (PHIA yardstick)](https://www.gov.uk/government/publications/explaining-uncertainty-in-uk-intelligence-assessment/explaining-uncertainty-in-uk-intelligence-assessment)
- [UK Attorney General Jeremy Wright: Cyber and international law in the 21st century (2018)](https://www.gov.uk/government/speeches/cyber-and-international-law-in-the-21st-century)
- [UK National Cyber Force: Responsible cyber power in practice (2023)](https://www.gov.uk/government/publications/responsible-cyber-power-in-practice/responsible-cyber-power-in-practice-html)
- [US Cyber Command: Command history (persistent engagement, defend forward)](https://www.cybercom.mil/About/History/)
- [UN General Assembly A/70/174: Report of the Group of Governmental Experts (2015)](https://documents.un.org/doc/undoc/gen/n15/228/35/pdf/n1522835.pdf)
- [UN General Assembly A/80/257: Final report of the OEWG on ICT security 2021-2025](https://documents.un.org/doc/undoc/gen/n25/201/61/pdf/n2520161.pdf)
- [CCDCOE Cyber Law Toolkit: Sovereignty](https://cyberlaw.ccdcoe.org/wiki/Sovereignty)
- [CCDCOE: The Tallinn Manual](https://ccdcoe.org/research/tallinn-manual/)
- [Viasat: KA-SAT network cyber attack overview (30 March 2022)](https://www.viasat.com/perspectives/corporate/2022/ka-sat-network-cyber-attack-overview/)
- [UK NCSC: Russia behind cyber attack with Europe-wide impact (10 May 2022)](https://www.ncsc.gov.uk/news/russia-behind-cyber-attack-with-europe-wide-impact-hour-before-ukraine-invasion)
- [ESET: Industroyer2, Industroyer reloaded (2022)](https://www.welivesecurity.com/2022/04/12/industroyer2-industroyer-reloaded/)
- [Mandiant: Sandworm disrupts power in Ukraine using a novel attack against OT (2023)](https://cloud.google.com/blog/topics/threat-intelligence/sandworm-disrupts-power-ukraine-operational-technology)
- [Microsoft: Defending Ukraine, early lessons from the cyber war (2022)](https://blogs.microsoft.com/on-the-issues/2022/06/22/defending-ukraine-early-lessons-from-the-cyber-war/)
- [Carnegie (Jon Bateman): Russia's wartime cyber operations in Ukraine (2022)](https://carnegieendowment.org/research/2022/12/russias-wartime-cyber-operations-in-ukraine-military-impacts-influences-and-implications?lang=en)
- [US DOJ: Coordinated actions against North Korean remote IT worker schemes (30 June 2025)](https://www.justice.gov/opa/pr/justice-department-announces-coordinated-nationwide-actions-combat-north-korean-remote)
- [Microsoft: Volt Typhoon targets US critical infrastructure (24 May 2023)](https://www.microsoft.com/en-us/security/blog/2023/05/24/volt-typhoon-targets-us-critical-infrastructure-with-living-off-the-land-techniques/)
