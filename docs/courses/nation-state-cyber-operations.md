# Nation-state cyber operations and cyber conflict

A defender's view of state cyber operations: why states run them, who runs them, public doctrine, law and UN norms, government attribution, sanctions and indictments, Ukraine since 2022, North Korean revenue operations.

Security · Core · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/nation-state-cyber-operations

Why it matters: Government and TI roles; CyBOK Adversarial Behaviours; draft kept, Stuxnet removed as a duplicate.

Prerequisites: [Cyber threat intelligence](https://devdump.katkode.com/courses/threat-intelligence.md)

## What you will learn

- Classify a state operation by purpose (espionage, disruption, influence, pre-positioning, revenue) and predict what it targets
- Explain how intelligence services, military commands, contractors and front companies run operations
- Explain the debate on sovereignty, intervention and use of force, and the 2015 UN norms, including due diligence
- Read a government attribution statement for its level, exact likelihood words, confidence and evidence
- Describe what indictments, sanctions and disruption operations achieve and fail to achieve, with real cases
- Build an incident timeline in UTC and run competing hypotheses on attribution evidence
- Turn joint advisories and ATT&CK group entries into a prioritised coverage check and a brief with a named owner

## Lesson 1: Why states hack: five purposes behind state operations

Read three government notices from 2024 and 2025. The FBI says North Korea stole about USD 1.5 billion in cryptocurrency from the exchange Bybit. US agencies say Chinese state-sponsored actors sat inside water and energy networks for years without stealing much. A joint advisory says other Chinese actors took data from telecom backbone routers around the world. All three are **state cyber operations**: operations that a government runs, directs or pays for. Yet they want completely different things: money, a future option to switch something off, and secrets.

This course takes the defender's and analyst's view of such operations and of cyber conflict between states. In *Cyber threat intelligence* you learned to grade sources, run competing hypotheses and climb the attribution ladder. Here we ask five questions:

- What do states use cyber operations for?
- Who inside a state runs them?
- What rules and agreements apply?
- How do governments attribute and respond?
- How does a defender turn all of that into work?

**Five purposes.** Almost every public state operation serves one or more of these:

1. **Espionage**: steal information for the state. The 2025 joint advisory [AA25-239A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a) says stolen telecom data can let Chinese intelligence services "identify and track their targets' communications and movements around the world".
2. **Disruption and destruction**: make systems or services stop working, often with a **wiper** (malware that destroys data instead of stealing it). NotPetya (2017) and the attack on US satellite firm Viasat (2022) are examples.
3. **Influence**: change what people believe or do. For example, an operator publishes stolen private documents before an election.
4. **Pre-positioning**: gain access now and keep it, to be able to disrupt systems later in a crisis (Volt Typhoon).
5. **Revenue**: steal money for the state. The US Treasury says North Korea's Bluenoroff group was "formed by the North Korean government to earn revenue illicitly in response to increased global sanctions".

**Animation: Five purposes and a public case for each**
1. Five purposes of state operations. Each one wants something different from the victim, so each one looks different from inside the victim's network.
2. Espionage: Chinese state-sponsored actors (Salt Typhoon in industry naming), per a 2025 joint advisory, took data from telecom routers. Success means staying unseen while copying data out.
3. Disruption: the attack that knocked Viasat's satellite modems offline began, per the UK NCSC, about an hour before Russia's invasion of Ukraine. Success means something visibly stops.
4. Influence: documents stolen from US political committees in 2016 were published through fake personas. The theft is only the first half.
5. Pre-positioning: Volt Typhoon held access to critical infrastructure for years, assessed as preparation for disruption in a crisis.
6. Revenue: North Korea's operators stole about USD 1.5 billion from Bybit in 2025. Success means money leaves and is laundered fast.

**Purposes overlap and change.** The same access can serve several ends. In 2016, according to a 2018 US indictment, Russian military intelligence officers first stole documents (espionage). Then they published them (influence). NotPetya showed a ransom note, yet its makers built it to destroy (*A history of hacking: landmark incidents and what they changed* tells that story).

Analysts can also misread purpose at first. In May 2023 Microsoft described Volt Typhoon as an actor that "typically focuses on espionage". Microsoft also assessed "with moderate confidence" that the campaign was developing capabilities that could disrupt communications between the US and Asia "during future crises". By February 2024 US agencies assessed with high confidence that Volt Typhoon was pre-positioning.

**Why a defender cares.** Purpose predicts what the operator will touch and how long they will stay. It also predicts what a successful attack looks like. The script below turns these predictions into a first list of which assets each purpose puts at risk.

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
*A first threat map for a synthetic water utility: which purposes go after which of its assets. Note that admin accounts serve three purposes. For this reason, identity hardening appears in almost every state-threat advisory.*

> **warn:** "It was a nation state, nothing could have stopped it" is a common excuse. Volt Typhoon relayed its traffic through old home and small-office routers that no longer received security updates. Many state intrusions start with known, unpatched flaws or stolen passwords. State backing buys patience and resources, not magic.

> **key:** Ask what the operation is *for* before you ask who did it. Espionage, disruption, influence, pre-positioning and revenue each predict different targets, dwell times and signs of success. So each one needs different defences.

**Quiz:** A group quietly keeps valid admin accounts and remote access at a water utility for two years. It takes almost no data and tests default passwords on control-system devices. Which purpose fits the evidence best?
A. Espionage: the main goal is copying data
B. Revenue: the group will sell the access for ransom
C. Pre-positioning: keeping access to be able to disrupt later
D. Influence: the goal is to publish documents

*Answer:* C. Pre-positioning: keeping access to be able to disrupt later. Little data taken, long-lived access and interest in control systems point to holding an option to disrupt later. US agencies described this pattern for Volt Typhoon. Espionage would show sustained data collection. Revenue and influence need something to sell or publish.

**Quiz:** In 2016, documents stolen from US political committees were later published online. Which description of purpose is most accurate?
A. Espionage that turned into influence once the operators released the documents
B. Pure revenue generation, because someone can sell documents
C. Pre-positioning, because the operators kept the access for later
D. Disruption, because the networks stopped working

*Answer:* A. Espionage that turned into influence once the operators released the documents. The theft itself is espionage. Publishing the material to affect an election is influence. Nothing in the public charges describes selling the data or disabling the networks. One operation can serve two purposes in sequence.

## Lesson 2: Who runs them: services, commands, contractors and fronts

Three US charging documents show three different ways a state organises hacking:

- In 2018, US prosecutors charged twelve officers of Russia's **GRU** (the Main Intelligence Directorate of the General Staff, Russia's military intelligence). They were serving officers in two numbered military units.
- In 2018, prosecutors also charged a North Korean programmer. The complaint says the programmer worked for over a decade for **Chosun Expo Joint Venture**. Chosun Expo is a front company with offices in China and North Korea, affiliated with Lab 110 of North Korean military intelligence. It did paid programming for clients while its staff also hacked.
- In 2025, one case charged ten people: eight employees of a Chinese company called **i-Soon** and two officers of China's police ministry. A separate case charged two other contract hackers.

Same activity, three structures: a military unit, a front company, and a private contractor that government agencies pay.

**Russia.** MITRE ATT&CK records that the group called **APT28** is attributed to GRU military unit 26165 (the 85th Main Special Service Center, GTsSS). It records that **Sandworm Team** is attributed to GRU unit 74455 (the Main Center for Special Technologies, GTsST). The SVR (Russia's Foreign Intelligence Service) is a separate, civilian service. You met the SVR in *Cyber threat intelligence* as the sponsor tied to APT29.

**North Korea.** OFAC (the US Treasury's Office of Foreign Assets Control) names three groups: Lazarus, Bluenoroff and Andariel. OFAC says the **RGB** (Reconnaissance General Bureau), "North Korea's primary intelligence bureau", controls all three. It also says Lazarus is subordinate to the 110th Research Center of the RGB's 3rd Bureau.

**China.** The [March 2025 DOJ release](https://www.justice.gov/opa/pr/justice-department-charges-12-chinese-contract-hackers-and-law-enforcement-officers-global) names two ministries. The **MSS** (Ministry of State Security) is the civilian intelligence service. The **MPS** (Ministry of Public Security) is the police. The release says they "employed an extensive network of private companies and contractors in China to hack and steal information". They did so "in a manner that obscured the PRC government's involvement".

**How the contractor market works, per the charges.** Sometimes i-Soon hacked on request. At other times it hacked "on its own initiative" and then sold or tried to sell the data. The buyers were "at least 43 different bureaus of the MSS or MPS in at least 31 separate provinces and municipalities". The company charged "between approximately USD 10,000 and USD 75,000 for each email inbox".

The contractors were "motivated by profit", so they "cast a wide net". DOJ says this wide net produced more victims and "more systems worldwide left vulnerable". The 2025 advisory AA25-239A also names three Chinese companies that supply the state. They provide "cyber-related products and services to China's intelligence services, including multiple units in the People's Liberation Army and Ministry of State Security".

**Western structures.** The US created US Cyber Command (USCYBERCOM) in 2010 and made it a full combatant command in 2018. USCYBERCOM shares its headquarters and its commander with the NSA (National Security Agency).

The UK established its **National Cyber Force** (NCF) in 2020. The NCF puts staff from several bodies under one command:

- GCHQ (Government Communications Headquarters, the signals intelligence agency)
- the Ministry of Defence, including Dstl (the Defence Science and Technology Laboratory)
- SIS (the Secret Intelligence Service)

**Animation: Three ways a state can organise an operation**
1. Every model starts with a government that wants something done. What differs is who does the work, and how visible the state's hand is.
2. Military unit: the GRU tasks its own units, staffed by serving officers. The state's hand is direct, but hidden behind code names and personas.
3. Front company: per the 2018 complaint, Chosun Expo did paid programming for clients while its staff also hacked for the state. Cover and income in one.
4. Contractor market: ministries pay companies such as i-Soon per result. Contractors also hack speculatively and sell what they find back to many bureaus.
5. For attribution this adds rungs: intrusion to cluster, cluster to company, company to agency. Each link needs its own evidence, and contractors may serve several masters.

**Why structure matters.** Structure matters in three ways.

1. **Law and norms.** You will meet the 2015 UN expert report in lesson 5. It says "States must not use proxies to commit internationally wrongful acts using ICTs" (ICTs: information and communications technologies). Contractors and fronts are exactly how a state keeps deniability.
2. **Attribution.** A claim that "state S did it" is a chain of links. The chain is only as strong as its weakest link.
3. **Defence.** Profit-driven contractors scan widely and leave more doors open behind them. So organisations that are nobody's strategic target still get hit.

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
*A synthetic attribution chain. The headline 'ministry M did it' can be no stronger than the weakest link below it. Here the weakest link is the unverified leak that ties the group to the contractor.*

> **warn:** An indictment can name a company. That is not proof that all of the company's work is state-directed. Nor does it prove that a state ordered a particular intrusion. DOJ itself says i-Soon worked both on request and "on its own initiative". DOJ also says that charges are allegations until proven in court.

**Quiz:** DOJ says the Chinese contractor ecosystem produced 'more worldwide computer intrusion victims'. According to the charges, why?
A. Contractors were less skilled, so defenders caught them more often
B. Each ministry hired a different contractor for the same target
C. Contractors only targeted victims outside China, unlike state units
D. Profit-driven contractors hacked speculatively and sold whatever they found, so they targeted far more broadly than a single tasking would

*Answer:* D. Profit-driven contractors hacked speculatively and sold whatever they found, so they targeted far more broadly than a single tasking would. The release says contractors 'targeted victims speculatively', 'cast a wide net' and sold data, often of no interest to the government, to third parties. Skill and duplicate tasking are not what DOJ describes.

**Quiz:** An analyst has high confidence that an intrusion belongs to cluster X and that X matches group Y. Only an unverified leak connects Y to a ministry. How should the brief state the ministry link?
A. As high confidence, because most links are strong
B. As low confidence, because the claim inherits its weakest link
C. As moderate confidence, the average of the links
D. Not at all, because leaks can never be used

*Answer:* B. As low confidence, because the claim inherits its weakest link. Confidence in a chained claim cannot exceed the weakest step. Averaging hides the weak step. The brief can still report an unverified leak, if it labels the leak as unverified and states its confidence.

## Lesson 3: Doctrine in public: persistent engagement and responsible cyber power

**Doctrine** is the set of principles a military or agency uses to decide how to act. Some states publish their doctrine. They do so to signal to adversaries, to reassure allies, and to show that their operations have rules. Other states publish little in English or nothing at all. For those states, what we know comes from other governments and analysts. This lesson reads the published documents first, then the reported ones, and keeps the two apart.

**United States: defend forward and persistent engagement.** USCYBERCOM's history page describes its operations below the level of armed conflict since 2018. It says they have been "guided by the 'persistent engagement' operational approach". This approach is an element of the **Defend Forward** concept in the Department of Defense Cyber Strategy. The page quotes the command's 2018 Vision:

> "Defending forward as close as possible to the origin of adversary activity extends our reach to expose adversaries' weaknesses, learn their intentions and capabilities, and counter attacks close to their origins."

**The idea behind the words.** The command does not wait at its own network border for an attack and respond afterwards. Instead it operates continuously in the space where adversaries prepare. There it can see tools early and impose "tactical friction and strategic costs". The goal is to compel adversaries "to shift resources to defense".

The same page describes a "Russia Small Group" with the NSA to defend the 2018 midterm elections. It also describes a larger Election Security Group in 2020.

Defenders can see some of this work. Treasury sanctioned three North Korean groups in September 2019. In that notice it said CISA and USCYBERCOM had been disclosing malware samples to the private security industry. Treasury called that disclosure "one more step in the persistent engagement vision set forth by USCYBERCOM". Samples that the government publishes go into your antivirus and detection rules.

**Animation: Waiting at the border versus persistent engagement (simplified)**
1. Older model: the adversary builds tools and infrastructure undisturbed, attacks, and the victim responds only after the damage. Simplified: real defence always had many layers.
2. Persistent engagement: the command operates continuously near the origin of activity, watching the adversary's preparation rather than only its arrival.
3. What it learns becomes defence elsewhere: for example, malware samples disclosed to industry so that products detect the tools before they are used widely.
4. The intended effect is cost and friction: the adversary must rebuild tools and infrastructure, and some attacks fail before they start.

**United Kingdom: responsible cyber power.** In April 2023 the NCF published *Responsible cyber power in practice*. It says the NCF designs operations around three principles:

- **Accountable**: "Operations are conducted in a legal and ethical manner, in line with domestic and international law and our national values."
- **Precise**: "designed to be timed and targeted with precision."
- **Calibrated**: "The impact of operations is carefully assessed, taking into account the wider context."

The document also names a **doctrine of cognitive effect**. The aim is to affect adversaries' "perception of the operating environment and weakening their ability to plan and conduct activities effectively". One example is to undermine their confidence in their own data.

The document is frank about limits:

- "As a general rule we cannot and do not avow cyber operations".
- Operations with "destructive effect remain an option".
- "Measuring the effect of covert operations ... is often very hard."

**China, Russia and others: as reported.** Chinese and Russian military writings exist, but this course does not quote them. We have not read them in a primary translation. The views below are other parties' assessments, and we label them as such.

- [CISA's China page](https://www.cisa.gov/topics/cyber-threats-and-advisories/nation-state-cyber-actors/china) cites the 2026 US Annual Threat Assessment. It says actors such as Volt Typhoon and Salt Typhoon "exhibit tactics and target selection that extend beyond traditional cyber espionage". CISA, NSA and FBI assess the actors position in IT networks to reach control systems and "disrupt critical functions at a time of their choosing".
- Microsoft's June 2022 report described Russia's cyber strategy in the Ukraine war as "at least three distinct and sometimes coordinated efforts". They were destructive attacks in Ukraine, espionage outside Ukraine, and influence operations worldwide.
- The [IISS](https://www.iiss.org/globalassets/media-library---content--migration/files/research-papers/cyber-capabilities-and-national-power---executive-summary.pdf) (International Institute for Strategic Studies) made a net assessment in 2021. It rated 15 states on seven categories, starting with "strategy and doctrine". It placed only the US in its first tier and put China and Russia in the second.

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
*Keep provenance visible. Quote a state's own published text as its statement. Write anything about another state's intent as 'as reported by', with the kind of source.*

> **warn:** Published doctrine tells you what a state wants others to see it do. It does not tell you what the state does. The NCF says it does not avow operations, and no state publishes its target list. Treat doctrine as one input to an assessment, alongside observed behaviour. Never treat doctrine as proof of a specific operation.

**Quiz:** Which statement best captures 'persistent engagement' as USCYBERCOM describes it?
A. Waiting for an attack and then retaliating with an equal cyber attack
B. Operating continuously, close to where adversaries prepare, to expose and counter their activity before it reaches US networks
C. Publishing doctrine to deter adversaries without conducting operations
D. Defending only US military networks from inside their perimeter

*Answer:* B. Operating continuously, close to where adversaries prepare, to expose and counter their activity before it reaches US networks. The quoted Vision speaks of defending forward 'as close as possible to the origin of adversary activity'. It also speaks of continuous engagement that imposes friction and costs. It is not a tit-for-tat retaliation doctrine, nor purely declaratory, nor limited to perimeter defence.

**Quiz:** A blog post says 'China's military doctrine requires pre-positioning in US water utilities'. What should a careful analyst do with this sentence?
A. Repeat it as fact, since US agencies have said similar things
B. Drop it, since doctrine is never relevant to defence
C. Replace 'requires' with 'may require' and keep it unsourced
D. Check whether it quotes a primary Chinese text or another government's assessment, and label it accordingly in any brief

*Answer:* D. Check whether it quotes a primary Chinese text or another government's assessment, and label it accordingly in any brief. The US assessment about Chinese actors' behaviour is real and citable, but it is an assessment by another government, not Chinese doctrine. Keep provenance visible; hedging words do not fix a missing source.

## Lesson 4: International law in cyberspace: force, intervention and sovereignty

Imagine four operations by one state against another:

1. copying a ministry's email
2. wiping 300 ministry laptops so they need reinstalling
3. changing an election's vote tally
4. opening a dam's gates so that people downstream die

Which of these break international law, and which rule? States agree on some answers and openly disagree on others.

**International law** is the law between states. It has two main sources. **Treaties** are agreements in writing, such as the UN Charter. **Customary international law** is what states consistently do because they believe the law requires it.

States have agreed that international law applies online. The 2015 UN expert report recalls that international law, "and in particular the Charter of the United Nations, is applicable". In a 2018 speech at Chatham House, the UK Attorney General, Jeremy Wright, said cyberspace is not, and must never be, "a lawless world".

**The rungs that everyone accepts.** The [Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Main_Page) summarises them, from the most serious down. The Toolkit comes from the CCDCOE (the NATO Cooperative Cyber Defence Centre of Excellence, in Tallinn).

- **Armed attack** (UN Charter Article 51): only "the most grave" uses of force, judged by "scale and effects", give the victim a right of self-defence. This right can include military force. A cyber operation that kills or injures people or causes significant destruction would qualify.
- **Use of force** (Article 2(4)): the Charter prohibits operations whose "scale and effects are comparable to the use of armed force".
- **Prohibited intervention**: coercion in matters a state is entitled to decide freely (its *domaine réservé*). The International Court of Justice defined it in the 1986 Nicaragua case. Wright gave examples: manipulating "the electoral system to alter the results of an election", or interfering in the "fundamental operation of Parliament".

Most state cyber operations sit far below these lines. That is where the disagreement starts.

**Animation: Where four operations land on the legal ladder (simplified)**
1. The ladder from the most serious rung down. Most state operations fall in the bottom two boxes, where states disagree about which rule, if any, applies.
2. Opening dam gates so that people die: scale and effects like an armed attack. Every position agrees, and Article 51 self-defence becomes available.
3. Changing a vote tally: coercion in a matter the state decides freely. Wright's speech, the Toolkit and the Tallinn Manual all treat this as prohibited intervention.
4. Wiping 300 ministry laptops: no deaths, no coercion. Rule supporters mostly call it a violation (Tallinn experts split on whether a reinstall is enough); under the UK position there is no such rule to break.
5. Copying ministry email: the most common operation and the least settled. France treats any unauthorised penetration as a breach; others disagree.

**The sovereignty debate.** The **Tallinn Manual 2.0** (2017) takes its name from Estonia's capital. Nineteen international law experts wrote it, and the CCDCOE convened them. It is "a non-legally-binding scholarly work". The Toolkit records that its experts unanimously treated respect for sovereignty as a **rule**: a breach of the rule is unlawful. The Toolkit adds that Austria, Canada, France, Germany, Japan, the Netherlands and others agree.

France goes furthest. It says "any unauthorised penetration" of its systems "may constitute, at the least, a breach of sovereignty". The African Union sees no lower threshold either. Since 2021 the CCDCOE has worked on a revision, the Tallinn Manual 3.0.

The UK takes the opposite view. Wright said "there is no such rule as a matter of current international law". For the UK, sovereignty is a principle. An operation is unlawful only if it crosses another line, such as intervention. The Toolkit says the US Department of Defense General Counsel has "partially endorsed" this view.

Even rule supporters do not agree on the threshold for remote operations. Some operations have no physical effects and cause no loss of functionality. The Tallinn experts could not agree whether such operations violate sovereignty.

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
*A teaching model, not legal advice: the same four operations under three published positions. Real assessments are case by case. They weigh facts that these booleans leave out.*

**Predict:** Under the UK's 2018 position, is wiping 300 ministry laptops therefore lawful?

*Answer:* Not necessarily. The UK position only says there is no standalone **sovereignty** rule to break. The wipe could still be a prohibited intervention if it coerces the state on a protected matter. It could also break other obligations, for example a treaty.

Under France's view it is a violation of sovereignty in any case. Under the Tallinn Manual view it very likely is a violation. The experts agreed that loss of functionality is damage that breaches sovereignty. But they did not agree whether the need to reinstall an operating system reaches that threshold. The model's 'no rule to break' means 'no sovereignty rule', not 'lawful'.

**Responses and evidence.** A state that another state wrongs may take **countermeasures**. These are acts that would otherwise be unlawful, used to make the wrongdoing state stop. Wright said: "A countermeasure can only be taken in response to a prior internationally wrongful act committed by a state."

So attribution is a legal question, not only a technical one. Yet, Wright added, "There is no legal obligation requiring a state to publicly disclose the underlying information" behind its attribution. The 2015 UN report pulls the other way. It says an operation coming from a state's territory "may be insufficient in itself to attribute the activity to that State". It also says accusations "should be substantiated".

Governments mostly name names without publishing their full evidence. The following lessons show how analysts read such statements.

> **warn:** "Unlawful" does not mean "will be punished". "Legally unclear" does not mean "allowed". Most state operations sit in the contested zone below the use of force. That is exactly why states keep arguing about sovereignty, and why norms (next lesson) matter.

**Quiz:** Which operation do the UK Attorney General's 2018 speech, the Cyber Law Toolkit and Tallinn-based positions all treat as prohibited intervention?
A. Manipulating another state's electoral system to alter an election result
B. Copying emails from a foreign ministry for intelligence
C. Scanning another state's internet address space
D. Wiping laptops in a ministry without any coercive aim

*Answer:* A. Manipulating another state's electoral system to alter an election result. Wright gave election manipulation as a clear example of intervention. The Toolkit lists the conduct of elections among protected matters. Espionage and scanning are the least settled cases. The debate about a non-coercive wipe is about sovereignty, not intervention.

**Quiz:** Why does the sovereignty debate matter so much in practice?
A. Because it decides whether a state may use military force in self-defence
B. Because the Tallinn Manual is binding on NATO members
C. Because most state cyber operations fall below the use of force, so whether sovereignty is a rule decides whether many of them are unlawful at all
D. Because it only matters for operations that kill people

*Answer:* C. Because most state cyber operations fall below the use of force, so whether sovereignty is a rule decides whether many of them are unlawful at all. Armed attack and use of force are rungs that everyone accepts. The open question is the large zone below them. The Tallinn Manual is scholarly and non-binding. The accepted rungs cover lethal operations in any case.

## Lesson 5: Norms and due diligence: what states agreed at the UN

Law says what states *must* not do. **Norms** of responsible state behaviour say what states *should* do, by agreement, without a court to enforce them. Norms matter for two reasons. Most state operations fall in the legally contested zone of the last lesson. And governments cite norms when they publicly name another state.

The best-known set comes from a UN **Group of Governmental Experts** (GGE). A GGE is a small group of national experts that works under a UN General Assembly mandate. Its [2015 report, A/70/174](https://documents.un.org/doc/undoc/gen/n15/228/35/pdf/n1522835.pdf) carries the date 22 July 2015. Experts from 20 states wrote it, including China, Russia and the United States. The report recommends eleven "voluntary, non-binding norms, rules or principles of responsible behaviour of States". Its paragraph 13 labels them (a) to (k).

**The norms defenders meet most often** (paraphrased, key words quoted):

- **(c)** States "should not knowingly allow their territory to be used for internationally wrongful acts using ICTs".
- **(f)** A state should not conduct or knowingly support certain ICT activity, contrary to its obligations. The norm covers activity "that intentionally damages critical infrastructure or otherwise impairs the use and operation of critical infrastructure to provide services to the public".
- **(h)** Respond to appropriate requests for help. This includes help to mitigate malicious activity aimed at another state's critical infrastructure "emanating from their territory".
- **(i)** Protect supply chain integrity and "prevent the proliferation of malicious ICT tools and techniques and the use of harmful hidden functions".
- **(j)** Encourage responsible reporting of vulnerabilities.
- **(k)** Do not harm another state's emergency response teams. These are **CERTs** or **CSIRTs** (computer emergency or security incident response teams). Also, do not use your own teams for malicious activity.

**Animation: Public cases against five of the 2015 norms (this course's reading)**
1. 1 means the behaviour, as official sources describe it, plainly touches the norm; 0.5 means arguable or contested; 0 means not relevant. This is an analytic reading, not a legal finding.
2. NotPetya: a destructive attack that hit Ukraine's financial, energy and government sectors (norm f), delivered through a backdoored software update (norm i).
3. Viasat: modems knocked offline across Europe, including wind farms. Norm (f) is plainly relevant; the spillover beyond Ukraine is what alarmed governments.
4. Volt Typhoon: access held, but no damage yet. Whether pre-positioning already breaches (f), which speaks of activity that damages or impairs, is contested.
5. A ransomware crew operating openly from a state that ignores requests: norms (c) and (h), which is where due diligence lives.

**Due diligence.** Norm (c) echoes an old legal idea. In the Corfu Channel case, the International Court of Justice spoke of an obligation for every state. It is the "obligation not to allow knowingly its territory to be used for acts contrary to the rights of other States".

States dispute whether due diligence is a binding legal duty in cyberspace. The [Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Due_diligence) lists the UK, Israel, New Zealand and Canada as treating it as a voluntary norm. It lists Australia, France, Germany, Japan, the Netherlands and others as treating it as an obligation.

Where due diligence is an obligation, it is an obligation of **conduct**: take reasonable steps once you know. It is not a guarantee that nothing bad ever leaves your territory.

For defenders, due diligence is the legal background to a familiar complaint: ransomware crews and contract hackers operate from states that do not act on requests.

**From GGE to a permanent UN body.** Alongside the small GGEs, the General Assembly convened **open-ended working groups** (OEWGs). Any member state can join an OEWG. Resolution 75/240 set up the 2021 to 2025 OEWG.

The OEWG adopted its [final report](https://documents.un.org/doc/undoc/gen/n25/201/61/pdf/n2520161.pdf) (A/80/257, transmitted 24 July 2025) on 11 July 2025. The report set out how the UN would establish a permanent **Global Mechanism** on ICT security. The plan included an organisational session "no later than March 2026". The first substantive session ran from 20 to 24 July 2026 in New York. An [EU statement](https://www.eeas.europa.eu/delegations/un-new-york/eu-statement-un-global-mechanism-icts-international-security-first-substantive-session-key-eu_en) to the Global Mechanism gives these dates.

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
*A checklist that turns an incident description into the 2015 norms it touches. The checklist helps you read attribution statements, which often cite norms. It is not a legal finding.*

> **key:** Norms are the yardstick governments use when they publicly name another state. DOJ said the North Korean campaign offended "the cyber norms accepted by responsible nations". The UK's 2018 statement on the GRU said the GRU acted "without regard to international law or established norms". When you read such a statement, ask which norm it invokes. Then ask whether the evidence shown supports it.

**Quiz:** Which statement about the 2015 UN GGE norms is accurate?
A. They are a treaty that binds all UN member states
B. NATO wrote them, and they apply only to its members
C. They are voluntary and non-binding, and experts from 20 states including China, Russia and the US agreed them
D. They ban all cyber espionage between states

*Answer:* C. They are voluntary and non-binding, and experts from 20 states including China, Russia and the US agreed them. Paragraph 13 calls them 'voluntary, non-binding norms', and the report lists the 20 participating states. They are not a treaty and not a NATO product. They say nothing that bans espionage.

**Quiz:** A state's actors hold access inside another state's power companies but have caused no outage. Does that already breach norm (f)?
A. Yes, without doubt: any access to critical infrastructure breaches (f)
B. It is contested: (f) speaks of activity that intentionally damages or impairs critical infrastructure, and access alone has not done that yet
C. No, never: norms only apply during armed conflict
D. No: (f) only covers attacks on emergency response teams

*Answer:* B. It is contested: (f) speaks of activity that intentionally damages or impairs critical infrastructure, and access alone has not done that yet. The text of (f) is about intentional damage or impairment of services. Governments argue that pre-positioning threatens exactly that. But the wording of the norm leaves room for dispute. Norms apply in peacetime, and (k), not (f), covers response teams.

## Lesson 6: Attribution by governments: levels, confidence and evidence

In *Cyber threat intelligence* you climbed the attribution ladder: same activity, known group, sponsor, individuals. Governments add a final step that companies cannot take. They make a **political decision** to say so in public, and to act on it. Read this sequence from the UK's 4 October 2018 statement on Russia's GRU:

1. The NCSC (National Cyber Security Centre, part of GCHQ) assessed with "high confidence" that "the GRU was almost certainly responsible" for a list of operations.
2. Then the government made its judgement, "Given the high confidence assessment and the broader context". The judgement was that the Russian government, the Kremlin, "was responsible".

This course uses three levels for that journey. They are levels of an attribution claim, not the four product levels of the prerequisite course.

- **Technical**: what happened, with which tools and infrastructure.
- **Operational**: which group or unit ran it, and how.
- **Strategic**: which state is responsible and why, and what to do about it.

The evidence rises from logs to intelligence to policy. At each step, less of the evidence is public.

**Animation: The UK probability yardstick: words and the ranges they mean**
1. Each cell is 5 percentage points, from 0 to 100. The UK's probability yardstick gives seven terms; grey cells fall between terms, so no term covers them.
2. 'Almost certain' covers about 95 percent up to but not including 100. 'Almost certainly responsible' is a strong judgement, and still not a claim of proof.
3. 'Highly likely' is about 80 to 90 percent. In April 2021 the NCSC judged it highly likely that Russia's SVR was behind SolarWinds, while the US said 'high confidence'.
4. 'Realistic possibility' sits just under 50 percent. Use it when something is plausible but you would not bet on it.

**Likelihood words and confidence are different things.** The UK's PHIA (Professional Head of Intelligence Assessment) [yardstick](https://www.gov.uk/government/publications/explaining-uncertainty-in-uk-intelligence-assessment/explaining-uncertainty-in-uk-intelligence-assessment) maps seven terms to ranges:

- remote chance: up to about 5 percent
- highly unlikely: about 10 to 20 percent
- unlikely: 25 to 35 percent
- realistic possibility: 40 to under 50 percent
- likely or probable: 55 to 75 percent
- highly likely: 80 to 90 percent
- almost certain: 95 to under 100 percent

Separately, an **analytical confidence rating** of high, moderate or low says how sound the foundations are. The foundations are the information base, the rigour of the analysis, and how volatile the subject is. You met NATO's version of the same split in *Cyber threat intelligence*.

Be careful: the same words map to different ranges. NATO's "highly likely" means more than 90 percent. The UK's "highly likely" means 80 to 90 percent. UK statements also combine likelihood and confidence in one sentence. FIRST's guidance in the prerequisite course advises against that, so read the two parts separately.

Watch confidence change over time. Microsoft wrote about Volt Typhoon in May 2023. It assessed "with moderate confidence" that the campaign was developing capabilities to disrupt communications "during future crises". In February 2024, US agencies assessed "with high confidence" that the actors were pre-positioning to disrupt. More evidence, from incident response at victims, raised the confidence. The new evidence also made the claim sharper.

**Collective attribution.** States more and more often name an adversary together. A joint statement adds weight and shares the political cost. OFAC records that the US, Australia, Canada, New Zealand and the UK publicly attributed WannaCry to North Korea in December 2017. The UK's October 2018 GRU statement followed one by the Netherlands.

In July 2021 the [White House](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2021/07/19/the-united-states-joined-by-allies-and-partners-attributes-malicious-cyber-activity-and-irresponsible-state-behavior-to-the-peoples-republic-of-china/) made a statement "with a high degree of confidence". It said that actors affiliated with China's MSS had exploited Microsoft Exchange zero-days (flaws that had no patch yet). The EU, the UK and NATO joined the statement.

**Indictments as evidence.** Criminal charges are the one place where governments publish detailed reasons. Analysts find them useful. But indictments are allegations: DOJ releases say defendants are "presumed innocent". Officers who stay in their own country are never tried, so a court rarely tests the evidence.

**Contested claims.** Attributions can be disputed. An analyst should report the dispute, and not pick a side silently.

In July 2024 China's **CVERC** (National Computer Virus Emergency Response Center) made a claim, as [The Record reported](https://therecord.media/china-cyber-agency-claims-us-interference-volt-typhoon-research). CVERC said Volt Typhoon was an invention of Western intelligence agencies, and that a ransomware gang made the real attacks. The CVERC report cited two US-based security companies, and both rejected it. ThreatMon called its claims about them "entirely false and baseless". Trellix said the report "uses our blog to support a false conclusion".

Weigh the two sides by their evidence. One side has joint advisories from multiple governments, court-authorised search warrants and vendor research. The other side has an anonymous source and disputed readings of vendor reports.

The script below applies the competing hypotheses method (ACH) from the prerequisite course, with one addition. It runs the analysis again with only the evidence that is hard to fake.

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
*Analysis of competing hypotheses (ACH) on made-up evidence. Each inconsistency costs its source-quality weight. Without the easily faked items (the persona's claim, the language strings), H1 has no inconsistencies. So the result does not rest on planted clues.*

> **warn:** Copy attribution wording exactly. "Almost certainly responsible" is not "proven". "High confidence" in a group is not "high confidence" in the state behind it. A company's cluster name is not a government's finding. The most common attribution error in briefs is a paraphrase that makes a claim stronger.

**Quiz:** The NCSC said Russia was 'almost certainly responsible' for an attack. Which rewrite for your board keeps the meaning?
A. The UK NCSC assessed that Russia was almost certainly responsible, about 95 percent or more on the UK scale; the evidence was not published
B. The UK proved that Russia carried out the attack
C. The UK thinks Russia may have been involved
D. Security researchers have confirmed it was Russia

*Answer:* A. The UK NCSC assessed that Russia was almost certainly responsible, about 95 percent or more on the UK scale; the evidence was not published. Keep the source, the exact term and its meaning, and say what is not public. 'Proved' makes the claim too strong. 'May' makes it too weak. 'Researchers confirmed' changes who made the claim.

**Quiz:** In the ACH script, why run the scoring again with only hard-to-fake evidence?
A. Because fakeable evidence is always false and must be deleted
B. Because ACH requires removing half of the evidence
C. To make the scores smaller and easier to read
D. To check that the leading hypothesis does not depend on clues an adversary could plant, such as a persona's claim or language strings

*Answer:* D. To check that the leading hypothesis does not depend on clues an adversary could plant, such as a persona's claim or language strings. Fakeable items are not necessarily false, but they are fragile. If the conclusion survives without them, it resists a false flag (clues planted to blame someone else) of the kind Olympic Destroyer used. If the conclusion collapses, say so in the brief.

## Lesson 7: Case: hack-and-leak and the 2016 GRU indictment

**Hack-and-leak** means stealing private documents and then publishing them to shape what the public thinks. The attackers usually publish through a fake identity. The theft is ordinary intrusion work. The leak is an influence operation.

On 13 July 2018 a US grand jury indicted twelve officers of the GRU. The DOJ summary says that officers of **Unit 26165** did these things:

- They spearphished (sent targeted phishing emails to) volunteers and employees of Hillary Clinton's presidential campaign, including its chairman.
- They stole credentials.
- They broke into the networks of the **DCCC** (Democratic Congressional Campaign Committee) and **DNC** (Democratic National Committee).

There they could "covertly monitor the computer activity of dozens of employees" and "implant hundreds of files of malicious computer code". Unit 26165 "coordinated with officials in Unit 74455 to plan the release of the stolen documents".

**Animation: The 2016 operation as the indictment describes it**
1. Unit 26165 sends spearphishing emails to campaign staff and volunteers and collects their usernames and passwords.
2. With stolen access, the unit enters the DCCC and DNC networks, watches employees and plants malware to keep access and steal more passwords.
3. Unit 26165 coordinates with Unit 74455 on releasing the material: the espionage half hands over to the influence half.
4. The documents appear through DCLeaks.com, which claimed to be run by 'American hacktivists', and later through the persona Guccifer 2.0.
5. Separately, the indictment says Unit 74455 officers conspired to hack state election boards and election-software suppliers to steal voter data.

**How the indictment ties the persona to the defendants.** Russia faced public accusations that it was behind the hacks. After that, the defendants created **Guccifer 2.0**. Its first blog post claimed to be a lone Romanian hacker.

The indictment alleges a search on 15 June 2016, between 4:19 PM and 4:56 PM Moscow time. The defendants used a Moscow-based server to search for English words and phrases. Those words and phrases later appeared in that first post.

**How payments tied the infrastructure together.** The defendants paid with cryptocurrency to hide where the money came from. Part of the money came from mining bitcoin. But the same mining operation that paid to register DCLeaks.com "also funded the servers and domains used in the spearphishing campaign". One wallet joined the influence operation to the intrusion. The charges include laundering "the equivalent of more than USD 95,000" through cryptocurrencies.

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
*The infrastructure link in miniature. Union-find (merge two groups whenever a record links them) clusters synthetic purchases by shared payment sources. Wallet-B topped up (added funds to) wallet-A, so the mail relay joins the leak site and the phishing server in one cluster.*

**The pattern repeated.** The October 2020 indictment of six Unit 74455 officers lists "spearphishing campaigns and related hack-and-leak efforts". These efforts targeted Emmanuel Macron's En Marche! party before the 2017 French election. The UK's 2018 statement added the DNC hack to its list of GRU operations. The statement said "almost certainly", with high confidence.

**Defender's view.**

- Prevent: phishing-resistant multi-factor authentication for email and cloud accounts closes the credential-theft step (see *Phishing, social engineering and email security*).
- Detect: watch for mailbox access from new devices or locations, new mail-forwarding rules, and bulk downloads by accounts that never do them.
- Respond: assume that the attackers may publish anything they took. Prepare a communications plan before they do. Include a way to check whether someone altered the leaked material.

> **key:** A claim of responsibility is part of the operation. Operators design personas such as "hacktivists" or "a lone hacker" to absorb blame. Treat personas as evidence to test (who registered, who paid, who searched for what), never as an answer.

**Quiz:** Which allegation in the 2018 indictment most directly ties the Guccifer 2.0 persona to the GRU?
A. Guccifer 2.0 said in its first post that it was Romanian
B. A Moscow-based server used by the defendants searched for English phrases that later appeared in Guccifer 2.0's first blog post
C. The documents were about a US election
D. DCLeaks.com described its operators as American hacktivists

*Answer:* B. A Moscow-based server used by the defendants searched for English phrases that later appeared in Guccifer 2.0's first blog post. The search history links the persona's text to infrastructure that the indictment attributes to the defendants. The searches came before the post appeared. The persona's own claims and the subject of the documents say nothing about who wrote them.

**Quiz:** In the clustering script, why is the mail relay in the same cluster as the leak site?
A. Because wallet-B paid for the relay and also topped up wallet-A, which paid for the leak site
B. Because both are hosted at the same address
C. Because the script merges every item that costs money
D. Because the relay and the leak site have similar domain names

*Answer:* A. Because wallet-B paid for the relay and also topped up wallet-A, which paid for the leak site. Union-find merges items that any chain of payments connects: relay to wallet-B, wallet-B to wallet-A, wallet-A to the leak site. Wallet-C paid for the unrelated shop, and that shop stays separate. So the script does not merge everything.

## Lesson 8: Responses: naming, indictments, sanctions and disruption

When a government concludes that another state attacked it, what can the government do? Its options range from words to actions:

- **Public attribution**, alone or with allies.
- **Indictments**: criminal charges against named officers or contractors, with arrest warrants and travel risk.
- **Sanctions**: freezing assets and banning dealings. In the US, OFAC designates people and entities under presidential executive orders (EOs). The EU adopted a legal framework for cyber sanctions in May 2019. The EU first used it on 30 July 2020, against six individuals and three entities. They were linked to the attempted attack on the OPCW (Organisation for the Prohibition of Chemical Weapons), WannaCry, NotPetya and "Operation Cloud Hopper". The Council notes that such sanctions "should be distinguished from attribution of responsibility to a third state".
- **Disruption**: court-authorised or military operations against the attackers' infrastructure.
- **Diplomatic measures**: in September 2022 Albania cut diplomatic ties with Iran after a destructive attack on its government systems.

**Animation: Sandworm's operations and the responses to them**
1. Months from December 2015. Operations the 2020 US indictment charges to Unit 74455: Ukraine's grid (Dec 2015), Industroyer grid malware (Dec 2016), NotPetya (Jun 2017), Olympic Destroyer (Feb 2018).
2. February 2018: the UK names the Russian military for NotPetya, about eight months on. October 2018: the UK lists GRU operations with allies.
3. July 2020: first EU cyber sanctions, including for NotPetya. October 2020: DOJ charges six Unit 74455 officers for the whole series. Legal responses take years.

**Indictments and sanctions in practice.** DOJ unsealed the complaint against North Korean programmer Park Jin Hyok on 6 September 2018. The same day, Treasury designated Park and the front company under EO 13722. A year later OFAC designated Lazarus, Bluenoroff and Andariel as controlled by the RGB. After that, OFAC's regulations generally prohibit US persons from dealing with them. In March 2025 the State Department offered rewards of up to USD 10 million for information on the i-Soon defendants, who "remain at large".

Indictments achieve several things:

- They publish evidence.
- They restrict the defendants' travel to countries that extradite.
- They give companies details to hunt with.
- They signal that the operators are known by name.

What indictments rarely achieve is a trial. DOJ's own wording is that the charges "are merely accusations".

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
*Response lags from public dates. Attribution statements can come within weeks. Criminal charges and sanctions usually take years, because they need evidence that a court or a legal designation can use.*

**Disruption.** In December 2023 a court-authorised FBI operation removed the **KV Botnet** malware from hundreds of US **SOHO** (small office/home office) routers. Volt Typhoon used those routers to hide its origin. The operation also blocked their communications with the botnet's controllers. DOJ notes the limits: the steps "are temporary in nature", and a restart reverses them. Unpatched routers stay vulnerable, so DOJ urged owners to replace end-of-life devices.

**Albania.** CISA's advisory [AA22-264A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-264a) describes Iranian state cyber actors who called themselves "HomeLand Justice". They gained access about 14 months before a July 2022 destructive attack on Albania's government. On 7 September 2022 Albania ordered Iran's embassy staff to leave within 24 hours, [Al Jazeera reported](https://www.aljazeera.com/news/2022/9/7/albania-cuts-diplomatic-ties-with-iran-over-cyberattack). Iran called the accusations "baseless claims".

> **warn:** Do not assume a response worked because it happened. Indicted officers keep working from home. Sanctioned groups keep stealing. Attackers rebuild botnets from new unpatched devices.
> 
> Measured effects are rarely public. Even the UK's NCF says that measuring the effect of covert operations "is often very hard". Report what was done, and what is known about what changed.

**Quiz:** What did the December 2023 KV Botnet operation do, according to DOJ?
A. Permanently patched every infected router
B. Arrested the Volt Typhoon operators in China
C. Deleted the malware from infected US routers and blocked their links to the botnet; the blocking steps were temporary, and a restart would undo them
D. Took control of the routers' owners' networks to monitor them

*Answer:* C. Deleted the malware from infected US routers and blocked their links to the botnet; the blocking steps were temporary, and a restart would undo them. DOJ says the court-authorised steps deleted the malware and cut the connections. The steps did not collect content, and they are temporary. DOJ told owners to replace end-of-life routers. DOJ describes no arrests or patches.

**Quiz:** Officers indicted by the US are very unlikely ever to stand trial. Why do governments still indict them?
A. Because an indictment automatically triggers UN sanctions
B. Because foreign governments must then extradite their officers
C. Because indictments are needed before any public attribution
D. Indictments publish detailed evidence, restrict the defendants' travel, give defenders details to hunt with, and show the operators are known by name

*Answer:* D. Indictments publish detailed evidence, restrict the defendants' travel, give defenders details to hunt with, and show the operators are known by name. The benefits are evidence, travel risk, value for defenders and signalling. Indictments do not trigger UN sanctions or force extradition. Governments often attribute publicly long before any charges.

## Lesson 9: Pre-positioning: Volt Typhoon and access held for a crisis

**Pre-positioning** means gaining and keeping access to systems now, so that the attacker can disrupt them later, in a crisis or a war. Pre-positioning reverses espionage. The spy wants data out. The pre-positioned operator wants nothing out yet. That operator only wants to stay unseen and keep the access open.

You read the main Volt Typhoon advisory, AA24-038A, in *Cyber threat intelligence*. The advisory states high confidence of pre-positioning in communications, energy, transportation and water. It reports access "for at least five years" in some victims. It also reports living-off-the-land techniques (attacks with the victim's own built-in tools) that leave few indicators.

This lesson looks at the strategy around the advisory:

- how the judgement grew
- how the actor hid
- what the government did
- how Volt Typhoon differs from Salt Typhoon's espionage

The OT (operational technology) side, from IT networks into control systems, is in *Industrial control system and OT security*.

**How the judgement grew.**

- May 2023: Microsoft reports an actor active since mid-2021 that targets critical infrastructure in Guam and elsewhere in the US. Microsoft assesses "with moderate confidence" that the actor is developing capabilities to disrupt US to Asia communications "during future crises".
- 31 January 2024: DOJ announces the KV Botnet disruption. FBI Director Christopher Wray says the hackers were "pre-positioning to cause real-world harm to American citizens and communities in the event of conflict".
- 7 February 2024: AA24-038A states the assessment "with high confidence".

On CISA's China page, CISA, NSA and FBI assess that such actors position themselves to "disrupt critical functions at a time of their choosing".

Notice that none of these documents names a specific crisis. They speak of disruption "during future crises" or "in the event of conflict". A careful brief keeps that wording. It does not add a scenario that the sources do not state.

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
*A defender-side check on a synthetic inventory. Devices that are past end of support and exposed to the internet go on the replacement list. One device also shows relay-like traffic, so it goes to the hunt team.*

**Contrast: Salt Typhoon's espionage.** The 2025 joint advisory AA25-239A describes Chinese state-sponsored actors that overlap with industry names such as Salt Typhoon. Since at least 2021, these actors have targeted "large backbone routers of major telecommunications providers".

The advisory's purpose statement is about intelligence. The stolen data can let Chinese services track their targets' communications and movements. The advisory also names three Chinese companies that supply such services to PLA (People's Liberation Army, China's military) and MSS units.

Both campaigns go after network devices. The purposes differ, so the defensive plans differ:

- For espionage, find and evict the actor. Protect sensitive traffic, for example with end-to-end encryption.
- For pre-positioning, also plan to keep operating while the actor is still inside. Plan for manual operation of physical processes, offline backups and tested restoration.

For the contested Chinese counter-claims about Volt Typhoon, use the method from the earlier lesson on government attribution. Report the claims, label them, and weigh their evidence.

> **key:** Pre-positioning turns "detect and evict" into "detect, evict, and be ready to run without the network". If an advisory says an actor is positioned to disrupt, the response plan has to include continuity of the physical service. Incident response on computers alone is not enough.

**Quiz:** How did the public judgement about Volt Typhoon's purpose change between May 2023 and February 2024?
A. From a high-confidence espionage finding to a low-confidence disruption guess
B. It did not change; both said the actor was stealing data for profit
C. From a government finding to a vendor retraction
D. From Microsoft's moderate-confidence assessment of capability development for future crises to a high-confidence US government assessment of pre-positioning to disrupt

*Answer:* D. From Microsoft's moderate-confidence assessment of capability development for future crises to a high-confidence US government assessment of pre-positioning to disrupt. Microsoft said 'moderate confidence' about the development of disruptive capability. AA24-038A said 'high confidence' about pre-positioning. Neither described profit, and no retraction occurred. The vendor disputes concerned the Chinese CVERC claims.

**Quiz:** Your inventory script flags an end-of-life SOHO router. The router is internet-facing and talks to 212 external hosts a week. What is the right next step?
A. Reboot it, since a restart removes botnet malware permanently
B. Treat it as possibly compromised: preserve its logs and configuration for the hunt team, then replace it rather than only reboot it
C. Ignore it, since SOHO routers cannot affect corporate networks
D. Leave it running to watch the attacker indefinitely without telling anyone

*Answer:* B. Treat it as possibly compromised: preserve its logs and configuration for the hunt team, then replace it rather than only reboot it. DOJ notes that a restart undoes only the temporary steps and leaves the device vulnerable. End-of-life devices cannot be patched. Collect evidence first, then remove the device. Quiet monitoring with no end date, no owner and no plan is not a response.

## Lesson 10: Wartime cyber in Ukraine, 2022: wipers, a satellite network, the grid

Russia's full-scale invasion of Ukraine on 24 February 2022 was the largest public test yet of cyber operations in a war between states. Cyber operations against Ukraine were not new. Russia's GRU had already cut power in 2015 and 2016, and released NotPetya in 2017. These attributions come from a 2020 US indictment of six officers of GRU Unit 74455 and from UK government attributions. *Industrial control system and OT security* teaches the power cuts. *A history of hacking: landmark incidents and what they changed* covers NotPetya.

This lesson tells the 2022 operations through the reports that documented them. For each operation, it shows what happened, who attributed it and how confidently, and what defenders saw.

A reminder of one term: a **wiper** destroys data or makes disks unbootable. Several 2022 wipers posed as ransomware.

**Animation: Days from 1 January 2022: cyber operations alongside the war**
1. 13 January: WhisperGate wipes Ukrainian systems behind a fake ransom note, alongside defacements of government websites.
2. 23 February, the eve of the invasion: HermeticWiper hits Ukrainian organisations. 24 February: IsaacWiper, and the attack on Viasat's modems, which the NCSC says began about an hour before the invasion.
3. 8 April: Industroyer2 is set to run at 16:10 UTC against high-voltage substations, with wipers to erase traces. ESET and CERT-UA worked to protect the network.
4. 10 October: an OT attack trips substation breakers as missile strikes begin across Ukraine; 12 October: CaddyWiper. Whether the timing was coordinated is not established.

**January and February: wipers.** Microsoft reported on 15 January 2022 that destructive malware "first appeared on victim systems in Ukraine on January 13". The malware overwrote the **MBR** (master boot record, the first sector of a disk, which starts the boot process) with a ransom note. But the malware had no recovery mechanism: "the ransomware note is a ruse". Microsoft tracked the actor as DEV-0586, now Cadet Blizzard.

In May 2022 the UK NCSC said Russian military intelligence was "almost certainly involved" in the 13 January defacements and WhisperGate.

ESET, a Slovak security company, reported [HermeticWiper](https://www.welivesecurity.com/2022/03/01/isaacwiper-hermeticwizard-wiper-worm-targeting-ukraine/) from about 14:52 UTC on 23 February. A worm that ESET named HermeticWizard spread the wiper inside networks with SMB and WMI (Windows file sharing and management). The wiper was signed with a code-signing certificate issued to "Hermetica Digital Ltd". At the time ESET had "not yet been able to attribute these attacks to a known threat actor". A second wiper, IsaacWiper, hit a government network on 24 February.

**24 February: Viasat.** Viasat's own account says that it first saw malicious traffic from modems in Ukraine around 03:02 UTC. The account also says that "tens of thousands" of modems dropped off its KA-SAT satellite broadband network over about 45 minutes from 04:15 UTC.

The attacker exploited a misconfigured VPN appliance to reach the network's management segment. Then the attacker sent "legitimate, targeted management commands" to many modems at once. The commands overwrote key data in the flash memory of the modems.

The attack cut off several thousand customers in Ukraine and tens of thousands elsewhere in Europe. Viasat shipped nearly 30,000 replacement modems.

Viasat did not name an attacker. On 10 May 2022 the [NCSC](https://www.ncsc.gov.uk/news/russia-behind-cyber-attack-with-europe-wide-impact-hour-before-ukraine-invasion) said Russia was "almost certainly" responsible. The NCSC said the primary target was believed to be the Ukrainian military. It added that wind farms in central Europe and other internet users were also affected. The same day, an EU declaration condemned "the malicious cyber activity conducted by the Russian Federation" against the KA-SAT network. The declaration noted that the activity also affected several EU member states.

**April: Industroyer2.** [ESET](https://www.welivesecurity.com/2022/04/12/industroyer2-industroyer-reloaded/) worked with **CERT-UA** (Ukraine's government computer emergency response team). ESET found that Sandworm "made an attempt to deploy" a new grid tool, Industroyer2, against high-voltage substations. The attack was scheduled for 8 April 2022 at 16:10 UTC.

Unlike its 2016 predecessor, Industroyer2 spoke only one protocol: IEC 60870-5-104 (IEC-104). IEC-104 is an international standard that grid control systems use to command substation equipment such as protection relays. Industroyer2 came with wipers for Windows (CaddyWiper), Linux and Solaris. ESET assessed "with high confidence" that Sandworm was responsible.

**October: a grid attack with built-in tools.** Mandiant later reported that Sandworm was inside a Ukrainian utility from June 2022 or earlier. On 10 October, Sandworm mounted a disk image. The image ran the operator's own SCADA (supervisory control and data acquisition) software utility.

Mandiant reported that the aim was to "likely trip" substation breakers. The result was a power cut that "coincided with mass missile strikes" across Ukraine. Two days later, Sandworm spread CaddyWiper through the IT network with group policy.

Mandiant was careful: "While we lack sufficient evidence to assess a possible link, we note that the timing of the attack overlaps with Russian kinetic operations."

```
from datetime import datetime, timedelta, timezone
# Merge events from four sources into one UTC timeline (SYNTHETIC).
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
*One UTC timeline built from four synthetic log sources, shaped like a published grid intrusion. The historian (the database that stores SCADA process data) records local time (UTC+3), so the script converts it before sorting.*

**Predict:** Suppose you forgot to convert the historian's local timestamps to UTC. What would the timeline suggest about the disk image and the breaker commands?

*Answer:* The breaker commands would appear at 17:31, about three hours after the disk image was mounted at 14:25. The real gap is six minutes. The tight causal link between "image mounted on the SCADA server" and "breakers opened" would disappear. An analyst might then look for a second, later intrusion step that never happened. Mixed time zones are one of the most common timeline errors. Normalise everything to UTC first, and record the original zone.

> **warn:** A coincidence in time is not proof of coordination. Mandiant noted the overlap with missile strikes and explicitly declined to claim a link. When you build a timeline, keep "happened at the same time" and "was planned together" as separate statements. Give each statement its own evidence.

**Quiz:** Why did wind farms in central Europe lose connectivity during an attack aimed at Ukraine?
A. They depended on the same commercial satellite broadband service, whose modems were taken offline across Europe by commands sent through its management network
B. Their own control systems were directly targeted by a separate wiper
C. Russia attacked the European power grid at the same time
D. The wind farms used Ukrainian accounting software with a poisoned update

*Answer:* A. They depended on the same commercial satellite broadband service, whose modems were taken offline across Europe by commands sent through its management network. Viasat says the attacker reached the management segment and sent commands that wiped key data on tens of thousands of modems. The NCSC lists wind farms among those affected. Neither source describes a separate attack on the farms or the grid. The poisoned update is NotPetya, 2017.

**Quiz:** In March 2022, ESET said it had not yet attributed HermeticWiper. In April it attributed Industroyer2 to Sandworm with high confidence. What best explains the difference?
A. ESET only attributes malware that targets power grids
B. The government told ESET who wrote Industroyer2
C. ESET found that Industroyer2 is a new variant of Industroyer, which was already tied to Sandworm, and shares code with its IEC 104 payload; the new wipers had no such overlap
D. HermeticWiper was signed, and signed malware cannot be attributed

*Answer:* C. ESET found that Industroyer2 is a new variant of Industroyer, which was already tied to Sandworm, and shares code with its IEC 104 payload; the new wipers had no such overlap. ESET wrote that the Hermetic families shared no significant code with samples in its collection. In contrast, Industroyer2 'shares number of code similarities' with the IEC 104 payload of the 2016 tool. Attribution follows evidence, not target type or a signature.

## Lesson 11: What the war showed, and what is still argued about

Before 2022, many people expected a war between cyber powers to open with crippling cyber attacks. The operations in the last lesson were real, and some were serious. Yet Ukraine's networks, power and government kept working. What do the published analyses conclude, and how firmly?

**Microsoft, June 2022.** In [Defending Ukraine: Early Lessons from the Cyber War](https://blogs.microsoft.com/on-the-issues/2022/06/22/defending-ukraine-early-lessons-from-the-cyber-war/), Microsoft described Russia's strategy as three efforts:

- destructive attacks in Ukraine
- network penetration and espionage outside Ukraine
- influence operations worldwide

Microsoft reported intrusion efforts against 128 organisations in 42 countries outside Ukraine. It also said that "the Russian targeting we've identified has been successful 29 percent of the time".

Microsoft credited two Ukrainian defences. First, Ukraine moved government data rapidly into the public cloud, hosted in data centres across Europe. Russia had hit a government data centre with a cruise missile. Second, Ukraine used endpoint protection (security software on each computer) that could receive updates quickly.

**Carnegie, December 2022.** Jon Bateman, an analyst, wrote a paper for the Carnegie Endowment for International Peace. The paper concluded that "Russia's cyber operations in Ukraine have apparently not had much military impact". It said that intelligence collection, not fires (military attacks on targets), was likely their main focus. It named the "perhaps the most important" constraints: "inadequate Russian cyber capacity, weaknesses in Russia's non-cyber institutions, and exceptional defensive efforts by Ukraine and its partners".

The paper also notes that "Most Western observers agree" on the limited strategic impact, "but there is less consensus on why". It calls its findings "tentative insights". It says they represent "one reasonable interpretation of fragmentary, conflicting, and evolving data".

**Mandiant, November 2023.** Russia's 2022 grid attack shows an OT (operational technology: the systems that control physical equipment) capability. Mandiant warned that this capability could be developed "against other SCADA systems" too. Russia might have developed the 2022 capability in as little as two months. Limited impact so far does not mean limited capability.

**Animation: Claims about the cyber war, and how well each is supported**
1. Four common claims about cyber in the war. The tone shows support in the sources read here: green well documented, grey contested or unknown.
2. Destructive operations against Ukraine were frequent: documented by Microsoft, ESET, Mandiant and governments, with named malware and dates.
3. Spillover beyond Ukraine: the Viasat attack cut users across Europe, documented by Viasat and the NCSC. Microsoft also reports espionage outside Ukraine.
4. Cyber had little military impact: the majority view, per Carnegie, yet built on what its author calls fragmentary, conflicting and evolving data. Hold it as a tentative finding.
5. Cyber timed with strikes: Microsoft reported Russia coupling some cyberattacks with conventional weapons; for the October 2022 grid attack Mandiant saw an overlap but lacked evidence of a link. Keep it open.

**Spillover and norms.** The Viasat attack reached far beyond its believed military target. Personal and commercial users and wind farms in central Europe lost connectivity. Norm (f) and international humanitarian law worry about this kind of effect. The effect is part of why the UK and the EU named Russia for the attack on the same day.

The NCF's 2023 document adds another worry from the same war. Cyber criminals and hacktivists were "explicitly aligning themselves with each side's political objectives". The NCF says this alignment shows "the potential growth of ideologically driven cyber-attacks outside of any state influence or control at all".

**Practices the sources credit.** These practices transfer to any organisation:

- Keep critical data and services out of a single physical location. Use cloud hosting and tested offline backups.
- Keep endpoint protection connected and able to receive updates, so new wiper detections arrive in hours.
- Share information fast across companies and national CERTs, as ESET and CERT-UA did with Industroyer2.
- For physical services, practise running without the network.

> **warn:** Both of these claims go too far: "cyber war turned out to be hype" and "cyber decided the war". The public record is partial. Most operations and most defensive successes are classified or unpublished. For each conclusion, state which source it comes from and what data it rests on. Also state whether its author calls it a finding or a hypothesis.

**Quiz:** What does Microsoft's figure 'successful 29 percent of the time' refer to?
A. The share of all Ukrainian organisations that were breached
B. The share of Russian targeting that Microsoft itself identified which succeeded, in Microsoft's own data
C. The share of Russian wipers that destroyed data
D. The share of NATO governments compromised during the war

*Answer:* B. The share of Russian targeting that Microsoft itself identified which succeeded, in Microsoft's own data. The sentence is about 'the Russian targeting we've identified'. The figure is a statistic over what Microsoft could see. It is not a statistic over all of Ukraine, all wipers or all NATO governments. Always ask which population a percentage covers.

**Quiz:** Which statement do the sources in this lesson support best?
A. Russia's cyber operations were coordinated with every missile strike
B. Cyber operations played no role at all in the war
C. Russian cyber operations in Ukraine were frequent and real, but their military impact appears limited, and the reasons are still debated
D. Ukraine's defence succeeded only because Russia chose not to attack

*Answer:* C. Russian cyber operations in Ukraine were frequent and real, but their military impact appears limited, and the reasons are still debated. Microsoft, ESET and Mandiant document many operations. Carnegie reports a majority view of limited military impact, with 'less consensus on why'. Mandiant declined to link the October attack to missile strikes. Nobody claims that cyber played no role.

## Lesson 12: North Korea's revenue operations: banks, crypto and IT workers

Most states hack to learn or to break things. North Korea also hacks to get paid. Treasury says North Korea formed its Bluenoroff group "to earn revenue illicitly in response to increased global sanctions". The revenue is partly for "its growing nuclear weapons and ballistic missile programs".

**Bangladesh Bank, February 2016.** The operators first used spearphishing to get into the bank's network. They then reached the computers connected to **SWIFT** (Society for Worldwide Interbank Financial Telecommunication, the bank-to-bank payment messaging network). In DOJ's words, they "sent fraudulently authenticated SWIFT messages directing the Federal Reserve Bank of NY to transfer funds". The operators stole USD 81 million.

Treasury adds that the operators made over 36 large transfer requests, attempting USD 851 million in total. They made these requests "before a typographical error alerted personnel to prevent the additional funds from being stolen". The 2018 complaint ties the same team to Sony Pictures and WannaCry (both in *A history of hacking*).

**From banks to crypto.** A February 2021 [indictment](https://www.justice.gov/archives/opa/pr/three-north-korean-military-hackers-indicted-wide-ranging-scheme-commit-cyberattacks-and) charged three programmers of the RGB with a conspiracy to steal and extort more than USD 1.3 billion. The conspiracy included:

- attempted bank thefts of more than USD 1.2 billion from 2015 to 2019
- ATM "cash-out" schemes, which the US calls FASTCash
- fake cryptocurrency trading apps that installed a backdoor (the AppleJeus family)
- thefts from cryptocurrency companies

On 26 February 2025, the [FBI](https://www.ic3.gov/PSA/2025/PSA250226) said North Korea stole about USD 1.5 billion in virtual assets from the exchange Bybit. The FBI calls this activity "TraderTraitor". It asked exchanges and other services to block the laundering addresses. *Smart contract and blockchain security* teaches how that theft worked.

**Animation: How the remote IT worker scheme works, and where it can be caught**
1. North Korean IT workers abroad apply for remote jobs at foreign companies using stolen or fake identities, sometimes with help from people in other countries.
2. The company ships a laptop to a US address. A paid facilitator hosts it in a 'laptop farm' and connects remote-control hardware, so the worker abroad appears to be in the US.
3. Salary flows to accounts of shell companies set up by facilitators, then onward. DOJ says such schemes fund the regime, including its weapons programmes.
4. Some workers also steal: export-controlled data from a defence contractor, and cryptocurrency from a blockchain firm in one indicted case.
5. Catch points: identity proofing at hiring, where the laptop really is, remote-control hardware on it, logins from hosting networks, and who receives the salary.

**Remote IT workers.** A [May 2022 State Department, Treasury and FBI advisory](https://ofac.treasury.gov/media/923126/download?inline) described what such workers earn. One worker can earn "more than USD 300,000 a year in some cases". A team can earn "more than USD 3 million annually". Much of the money supports regime priorities, including weapons programmes.

On 30 June 2025, [DOJ announced](https://www.justice.gov/opa/pr/justice-department-announces-coordinated-nationwide-actions-combat-north-korean-remote) searches of 29 suspected laptop farms in 16 states. The same actions seized 29 accounts, 21 websites and about 200 computers.

One indicted scheme ran from about 2021 to October 2024. The defendants used the identities of more than 80 US persons to get jobs at more than 100 US companies. They hosted company laptops with **KVM** ("keyboard-video-mouse") switches for remote control. They also ran shell companies to receive pay. One worker took data controlled under ITAR (International Traffic in Arms Regulations, US export rules for defence technology).

In another case, prosecutors charged four North Koreans. Two of them got jobs at blockchain firms under false identities. These two stole cryptocurrency worth over USD 900,000, one of them by modifying smart contracts. They laundered the cryptocurrency through the Tornado Cash mixer (a service that pools many users' coins to hide where the coins came from).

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
*Verification signals for remote hires, scored on synthetic records. The signals come from the scheme that DOJ describes: shipping addresses, KVM hardware, hosting-network logins, shell-company payees and reused identities.*

**Defender's view.** Each stage has its own controls:

- **Prevent.** Verify identity at hiring: check documents against a live person. Ship equipment only to a verified home address. Pay only accounts in the employee's own name.
- **Detect.** Use a device inventory that flags remote-control hardware. Watch for logins from VPN or hosting networks instead of home broadband. Watch for one identity's details on several applications.
- **Respond.** Restrict access first. Then preserve evidence, involve legal counsel and report to law enforcement. Paying a sanctioned entity can itself create legal exposure.

For crypto firms, the controls are the ones in *Smart contract and blockchain security*. Protect signing keys, and check what you really sign. Monitor for abnormal withdrawals, because attackers convert stolen funds fast.

> **warn:** Base checks on verification signals, never on nationality, accent or ethnicity. The schemes used stolen identities of real people, often US citizens. So profiling would miss the schemes, and it would also discriminate against genuine applicants. The question is always "is this person who they say they are, where they say they are?"

**Quiz:** In the laptop-farm schemes DOJ describes, what job did the KVM switches do?
A. They let workers abroad control company laptops remotely, so the laptops appeared to be used from inside the US
B. They encrypted the stolen data before exfiltration
C. They mined cryptocurrency on the company's hardware
D. They hid the laptops from the company's asset inventory

*Answer:* A. They let workers abroad control company laptops remotely, so the laptops appeared to be used from inside the US. DOJ says facilitators hosted company laptops and connected them to KVM hardware 'designed to allow for remote access'. The laptop's location is real. The person at the keyboard is not where the company thinks. Nothing in the sources describes encryption, mining or hiding from inventory.

**Quiz:** The Bangladesh Bank operators attempted to move USD 851 million but stole USD 81 million. According to Treasury, what stopped the rest?
A. SWIFT's software rejected messages over a fixed limit
B. The bank's antivirus detected the malware during the transfers
C. The Federal Reserve required two-factor approval for every transfer
D. A typographical error alerted personnel, who then prevented the additional transfers

*Answer:* D. A typographical error alerted personnel, who then prevented the additional transfers. Treasury says the operators made over 36 large transfer requests 'before a typographical error alerted personnel'. The sources describe no automatic limit, antivirus detection or extra approval step that stopped the transfers.

## Lesson 13: Threat-informed defence: from a state threat to your detections

You now know what states want, how they organise, how governments name them and how they respond. The defender's question is narrower: *which of their behaviours could we see and stop tomorrow?* **Threat-informed defence** is the practice of answering that question systematically. MITRE's [Center for Threat-Informed Defense](https://ctid.mitre.org/) (CTID) describes its work as building on MITRE ATT&CK, "an important foundation for threat-informed defense".

A workable loop for a state threat:

1. **Pick relevant groups** by sector and purpose. A water utility starts with actors assessed to pre-position in water. A crypto firm starts with North Korean revenue groups.
2. **Read the joint advisories** about them, from CISA, the NCSC and partners (such as AA24-038A and AA25-239A). Also read their ATT&CK group entries.
3. **Map behaviours to techniques.** Note the ATT&CK version you used.
4. **Compare with tested detections and mitigations.** Rank gaps by how many relevant groups use each technique.
5. **Hunt, fix and re-test.** Repeat when the next advisory appears.

**ATT&CK group entries.** Each group page summarises attribution and lists techniques with references. Three examples:

- [G1017 Volt Typhoon](https://attack.mitre.org/groups/G1017/) is "a People's Republic of China (PRC) state-sponsored actor that has been active since at least 2021".
- [G0034 Sandworm Team](https://attack.mitre.org/groups/G0034/) "has been attributed to Russia's General Staff Main Intelligence Directorate (GRU) Main Center for Special Technologies (GTsST) military unit 74455".
- [G0032 Lazarus Group](https://attack.mitre.org/groups/G0032/) is "attributed to the Reconnaissance General Bureau (RGB)".

Two cautions apply. First, names do not line up perfectly. AA25-239A warns that vendor names "may not be a 1:1 correlation to the authoring agencies' understanding". Second, technique IDs move between versions. You saw an example in *Cyber threat intelligence*: a 2024 advisory's T1070.001 (Clear Windows Event Logs) is T1685.005 in today's ATT&CK.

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
moved = {"T1070.001": "T1685.005"}       # id moves since v14
detections = {"T1078", "T1685.005", "T1003.003"}  # our tested rules (v20)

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
*Coverage of a synthetic advisory against a toy detection set, after remapping moved technique ids. The output lists gaps first, then sorts by how many relevant groups use each technique.*

**Beyond detections.** Advisories also list mitigations. Many of the most valuable mitigations are not alerts:

- Replace end-of-life edge devices.
- Require phishing-resistant multi-factor authentication.
- Segment IT from OT.
- Keep offline backups of identity systems.
- For revenue threats, harden hiring and payment processes.

Track these mitigations in the same coverage table, as "mitigated" rather than "detected".

**Test, do not assume.** A rule tagged with a technique is not coverage until the rule has fired on a realistic test. To find out, emulate a relevant group's published behaviours in your own environment, under an agreed plan. *Adversary emulation, red teaming and purple teaming* teaches how.

> **key:** A state threat becomes useful to a defender at the level of techniques and processes. Ask: which behaviours of which relevant groups can we prevent, detect or recover from today, and have we tested that? Everything else in this course (purpose, attribution, law, responses) helps you choose the groups and set priorities.

**Quiz:** Your coverage table shows four gaps. Which gap should normally go first?
A. The technique used by every relevant group that you can neither detect nor mitigate
B. The technique with the highest ATT&CK id number
C. The technique most recently added to ATT&CK
D. Whichever technique is easiest to write a rule for, regardless of use

*Answer:* A. The technique used by every relevant group that you can neither detect nor mitigate. Prioritise by relevance and exposure. The biggest risk is a behaviour that all the groups you care about share, and that you cannot see today. ID numbers and recency say nothing about risk. Easy rules are fine to do too, but not first by default.

**Quiz:** AA25-239A says vendor names 'may not be a 1:1 correlation' to the agencies' understanding. What does that mean for your coverage work?
A. Ignore vendor reports and use only government advisories
B. Keep techniques from each source labelled with that source, rather than merging every vendor report under one actor name
C. Assume every vendor name for the actor describes exactly the same operators
D. Stop mapping techniques until the names are reconciled

*Answer:* B. Keep techniques from each source labelled with that source, rather than merging every vendor report under one actor name. The names cover overlapping but not identical activity. Labels by source keep you honest about who saw what, and you still use all the reports. Discarding vendor data, assuming equality, or stopping work are all worse.

## Lesson 14: Putting it together: a state-threat brief, and practice

A headline appears on Monday: *"Foreign state hackers found in water systems."* Your manager asks two questions: is it true, and what do we do? Everything in this course turns into five questions that you can answer in an hour:

1. **Purpose**: espionage, disruption, influence, pre-positioning or revenue? The purpose predicts what is at risk.
2. **Claim**: who said it (government, vendor, journalist)? At which level (technical, operational, strategic)? In which exact words, and with what confidence? Is anything contested?
3. **Context**: does it touch a norm or legal line that governments cite? Has there been a response (advisory, indictment, sanctions, disruption)?
4. **Relevance**: do we run the targeted technology or sector? Which ATT&CK techniques does the advisory map, and which do we cover?
5. **Action**: what do we hunt, fix and prepare this week, and who owns each action?

**Animation: From headline to actions in five questions**
1. A headline is a claim about someone else's claim. Start by finding the primary source it rests on.
2. From the source, answer purpose and claim: what was the operation for, who says so, at which level and how confidently.
3. Then relevance: compare the advisory's technologies and techniques with your own inventory and coverage.
4. End with owned actions: hunt, fix, prepare. The brief's value is measured by these, not by naming a country.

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
*A draft-checking aid: every attribution sentence should say who makes the claim and how likely or how confident they are. People do the real review. The script only catches the habit.*

**A one-paragraph brief that passes the checks** (synthetic organisation, real sources):

*Bottom line: replace our two end-of-life branch routers this month, and hunt for admin-tool use on domain controllers. Basis: in February 2024, US agencies assessed "with high confidence" that PRC state-sponsored actors known as Volt Typhoon were pre-positioning in water and other sectors to disrupt them in a crisis (AA24-038A). In December 2023, a court-authorised operation removed their malware from hundreds of US routers, most of them end-of-life (DOJ). China's CVERC disputes the attribution; the vendors it cited reject its claims. We run the same router class; we have detections for 3 of the 6 techniques in our test set. Owner: infrastructure lead, review in 30 days.*

Every claim carries its source, its words and its date. The brief reports the contested claim and does not hide it. Each action has an owner.

**Practise legally.** Work only with public material, your own lab, or platforms that invite you.

- [MITRE ATT&CK CTI training](https://attack.mitre.org/resources/learn-more-about-attack/training/cti/): free modules on mapping reports to ATT&CK and comparing groups.
- [CCDCOE Cyber Law Toolkit](https://cyberlaw.ccdcoe.org/wiki/Main_Page): hypothetical scenarios inspired by real incidents, each with a full legal analysis. Try your own answer before you read theirs.
- Read [AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) and [AA25-239A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a) in full. Then write the five-question brief for an imaginary utility and an imaginary telecom provider.
- [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/) and [Blue Team Labs Online](https://blueteamlabs.online/): defensive investigations, including threat intelligence and timeline challenges.

> **key:** State cyber operations are strategy carried out through ordinary intrusion steps. Read the purpose. Keep every attribution claim tied to its source and exact words. Know which legal and diplomatic lines people are arguing about. Then turn all of this into tested defences against the behaviours of the groups that matter to you.

**Quiz:** A vendor blog says 'Country X is behind the attack'. No government has commented. How should your brief state the claim?
A. Country X attacked the company
B. Governments have confirmed Country X is responsible
C. It is impossible to say anything until a court rules
D. Vendor V attributes the activity to a group it links to Country X, with the confidence V states; no government attribution so far

*Answer:* D. Vendor V attributes the activity to a group it links to Country X, with the confidence V states; no government attribution so far. Name who made the claim, at what level and with what confidence, and say what is missing. The first two options remove the source or invent one. Waiting for a court would mean saying nothing useful for years.

**Quiz:** Which part of a state-threat brief most directly shows whether the brief was worth writing?
A. The name of the country responsible
B. The number of sources cited
C. The owned actions: what will be hunted, fixed or prepared, by whom and by when
D. The length of the background section

*Answer:* C. The owned actions: what will be hunted, fixed or prepared, by whom and by when. As the prerequisite course stressed, people judge intelligence by the decisions it enables. A country name or a long source list may be accurate and still change nothing.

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
