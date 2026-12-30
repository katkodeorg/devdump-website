# Cyber threat intelligence

Turn threat data into decisions: requirements and the intelligence cycle, grading sources, the Diamond Model, kill chain and ATT&CK, STIX, TAXII and MISP, bias and ACH, attribution, and writing products.

Security · Core · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/threat-intelligence

Why it matters: Malware/TI roles 8% plus TI in most SOC ads; GCTI, CTIA; Diamond Model and STIX have 0-1 hits in the existing 38.

Prerequisites: [Security operations: alert triage and investigation](https://devdump.katkode.com/courses/soc-alert-triage.md)

## What you will learn

- Explain how threat intelligence differs from threat data, and write priority intelligence requirements tied to decisions
- Grade sources and information with the Admiralty code and judge feeds by relevance, timeliness and unique contribution
- Analyse intrusions with the Diamond Model, kill chain course-of-action matrix and ATT&CK, accounting for version changes
- Represent and share intelligence with STIX 2.1, TAXII 2.1 and MISP, including confidence, markings, sightings and decay
- Apply Analysis of Competing Hypotheses and recognise confirmation bias, anchoring, mirror-imaging and false flags
- Judge attribution claims rung by rung, using APT1, the SolarWinds UNC2452 path and Olympic Destroyer
- Read an advisory such as AA24-038A critically and write products with standard probability and confidence language

## Lesson 1: What threat intelligence is, and what it is for

Two messages land on a Monday. The first is a file of 40,000 IP addresses from a feed, each labelled "malicious". The second is three sentences from a colleague: *a ransomware group is exploiting the VPN appliance model we run; it hit two firms in our sector last week; patch by Friday and watch VPN logins from these three addresses.*

Both are about threats. Only the second tells anyone what to do, by when, and why. **Cyber threat intelligence** (CTI) is the discipline that turns the first kind of material into the second. This course teaches how: setting the questions, collecting and grading sources, analysing with structured models, sharing in machine-readable formats, judging attribution claims, and writing a product someone acts on.

You already met intel from the consumer's side: enrichment lookups in *Python for security work: parsing, automating and calling APIs*, the Pyramid of Pain in *Logging and detection engineering*, and enrichment pitfalls in *Security operations: alert triage and investigation*. Now you sit on the producing side.

**The standard definitions.** NIST (the US National Institute of Standards and Technology) SP 800-150, its *Guide to Cyber Threat Information Sharing*, separates two things:

- **Threat information**: "any information related to a threat that might help an organization protect itself against a threat or detect the activities of an actor". It includes **indicators** ("technical artifacts or observables that suggest an attack is imminent or is currently underway or that a compromise may have already occurred", such as the IP address of a command-and-control (C2) server, a domain, a file hash or an email subject line), **TTPs** (tactics, techniques and procedures: the behaviour of an actor), advisories, reports and tool configurations. An **observable** is any event, benign or malicious, on a network or system.
- **Threat intelligence**: "threat information that has been aggregated, transformed, analyzed, interpreted, or enriched to provide the necessary context for decision-making processes".

The phrase that matters is the last: intelligence supports decisions.

**Data, information, knowledge, intelligence.** The FIRST CTI curriculum (FIRST is the Forum of Incident Response and Security Teams; its CTI Special Interest Group publishes a free curriculum) borrows a ladder from the Bank of England's CBEST (intelligence-led testing) guide and maps it onto the indicator types of the Lockheed Martin kill chain paper:

- **Data**: elementary facts. An IP address or email address. The kill chain paper calls these *atomic* indicators.
- **Information**: data in context, "that which reduces uncertainty". A hash or a regular expression derived from an incident: *computed* indicators.
- **Knowledge**: information applied to a problem, often as an if-then rule. *Behavioural* indicators, such as: the intruder first used a backdoor whose traffic matched a pattern at a set rate to one address, then replaced it with a file of a known MD5 hash once access was established.
- **Intelligence**: in the Cold War Hoover Commission's words quoted by FIRST, "all the things which should be known in advance of initiating a course of action".

**Animation: From a feed entry to a decision**
1. A raw feed entry is data: one address, no context. On its own it tells nobody what to do.
2. Processing adds context: when it was last seen and what it was tagged with. Now it reduces uncertainty a little.
3. Matching it against our own VPN logs turns it into knowledge about us, not about the internet in general.
4. An analyst adds the judgement and the recommendation: what it means, how sure we are, what to do and by when. That is intelligence.
5. The product succeeds only if someone decides something with it. A report that changes no decision was information, however well written.

```
from datetime import date

# A raw feed (SYNTHETIC): indicator, type, last_seen, tag
feed = [
    ("198.51.100.7", "ip",     "2026-11-11", "vpn-exploit"),
    ("203.0.113.9",  "ip",     "2024-02-01", "spam"),
    ("bad.example",  "domain", "2026-11-09", "phishing"),
    ("198.51.100.7", "ip",     "2026-11-10", "vpn-exploit"),
]
vpn_log_sources = {"198.51.100.7", "192.0.2.10"}  # who hit our VPN this week
today = date(2026, 11, 13)

latest = {}                                   # 1. deduplicate
for value, kind, seen, tag in feed:
    d = date.fromisoformat(seen)
    if value not in latest or d > latest[value][1]:
        latest[value] = (kind, d, tag)

for value, (kind, d, tag) in sorted(latest.items()):
    age = (today - d).days                    # 2. add context
    ours = value in vpn_log_sources
    note = "IN OUR VPN LOGS" if ours else "not seen here"
    print(f"{value:<13} {tag:<11} {age:>4} days old  {note}")

# Output:
# 198.51.100.7  vpn-exploit    2 days old  IN OUR VPN LOGS
# 203.0.113.9   spam        1016 days old  not seen here
# bad.example   phishing       4 days old  not seen here
```
*Steps 1 and 2 of the ladder in code: deduplicate the feed and add context (age, and whether the address touched us). The remaining step, judgement, is the analyst's. All data is synthetic, from documentation address ranges.*

**Who uses CTI.** Almost every security function consumes it: the SOC (security operations centre) for triage, incident responders for scoping, detection engineers for new rules, vulnerability management for patch priority, and leaders for budget and risk decisions. FIRST's working definition captures the goal: "information about threats and threat actors [and their behaviours] that provides relevant and sufficient understanding for mitigating a potentially harmful event" in the cyber domain.

A CTI team therefore works backwards from its consumers. The next lesson shows how: by writing down the questions first.

> **warn:** A feed is not intelligence. 40,000 addresses with no dates, sources, context or relevance to you are data, and a lot of it is stale or shared infrastructure (recall the shared-IP and reputation-lag traps from the alert triage course). Buying more data does not produce more intelligence; analysis against a question does.

> **key:** Threat intelligence is threat information that has been analysed and put in context **for a decision**. If you cannot name the decision a product supports, you are not yet producing intelligence.

**Quiz:** By NIST SP 800-150's definitions, which of these is threat *intelligence* rather than threat information?
A. A list of 500 SHA-256 hashes from a malware repository
B. The subject line of a phishing email
C. An assessment that a ransomware group is exploiting the VPN model your firm runs, with a recommended patch deadline
D. A firewall log line showing a blocked connection

*Answer:* C. An assessment that a ransomware group is exploiting the VPN model your firm runs, with a recommended patch deadline. NIST defines threat intelligence as threat information that has been aggregated, analysed, interpreted or enriched to give context for decision-making. Hashes, subject lines and log lines are indicators or observables: useful inputs, but nobody has yet said what they mean for you or what to do.

**Quiz:** In the FIRST ladder, a rule such as: the intruder first used a backdoor beaconing to one address, then swapped it for a file with a known hash once access was established. Which level is it?
A. Knowledge (behavioural indicator)
B. Data (atomic indicator)
C. Information (computed indicator)
D. Not an indicator at all

*Answer:* A. Knowledge (behavioural indicator). It combines atomic and computed indicators with sequence and logic, which is what the kill chain paper calls a behavioural indicator and FIRST maps to knowledge. It is still not intelligence until someone attaches a judgement and a recommendation for a decision.

## Lesson 2: The intelligence cycle and intelligence requirements

A chief information security officer (CISO) asks the new CTI analyst: "What are the threats to us?" The analyst could spend a month reading vendor reports and still not answer, because the question supports no particular decision. Compare: "Is any ransomware group exploiting the VPN appliance model we run, and how soon after a patch is released?" That question decides something concrete: whether VPN patches get an emergency change window.

Intelligence work starts from questions like the second one, and runs in a loop called the **intelligence cycle**. FIRST's curriculum describes it as the process behind government agencies such as the US Central Intelligence Agency (CIA) and National Security Agency (NSA), which "very broadly outlines the stages of developing raw information into finished intelligence for policy makers to use in decision making".

The phases, as the FIRST curriculum lays them out:

1. **Planning and direction**: receive, identify and prioritise intelligence requirements; task collection.
2. **Collection**: acquire the data needed to satisfy those requirements, choosing the most appropriate sources.
3. **Processing and exploitation**: convert raw collection into something analysts can use (parse, decode, translate, normalise, deduplicate).
4. **Analysis and production**: integrate, evaluate, analyse and interpret the processed information into products that satisfy the requester.
5. **Dissemination and feedback**: deliver to the right consumers and learn whether the product answered the question. Feedback becomes new direction.

It is drawn as a circle because the last step feeds the first.

**Animation: The intelligence cycle, one requirement at a time**
1. Direction: leadership and the CTI team agree the question. PIR-1: is any ransomware group exploiting the VPN model we run?
2. Collection: the vendor feed, the sector sharing group and our own VPN logs are tasked against PIR-1. Collecting everything is not a plan.
3. Processing: deduplicate indicators, parse advisories, map vendor names for the same group onto one entry, normalise timestamps to UTC.
4. Analysis (a made-up example): two sector peers were hit through that VPN model within 4 days of a patch. Judgement: likely relevant to us, moderate confidence.
5. Dissemination: one paragraph to the CISO, a hunt request to the SOC. Feedback: the CISO now asks about our other edge devices, a new requirement.

**Priority intelligence requirements.** A **PIR** (priority intelligence requirement) is a question leadership needs answered to make a decision. FIRST's curriculum gives three tests for a good one, taken from military practice:

- it asks **only one question**;
- it focuses on a **specific fact, event or activity**;
- it provides intelligence required to support a **single decision**.

FIRST adds that PIRs must be few ("less is more"), must change as the situation changes ("If PIRs don't change, you're fighting the plan and not the enemy"), and should not be written by the intelligence team alone: executive, legal, HR, finance, marketing, internal security and product security should all have a say, because together they represent the organisation's risk.

**From vague to usable.**

- Vague: "What are the threats to us?" (no decision, no scope).
- Better: "Which ransomware groups target companies like us?" (still no decision).
- Good: "Is any ransomware group exploiting the VPN appliance model we run, and how soon after patches?" Decision: whether VPN patches skip the normal monthly window.

Each PIR is then broken into concrete **information needs** that a source can actually answer, and every source you collect from should map to at least one requirement. Writing this down as a table makes gaps visible, as the script below shows.

```
# Intelligence requirements and the sources meant to answer them (SYNTHETIC)
pirs = {
    "PIR-1": "Is any ransomware group exploiting the VPN model we run?",
    "PIR-2": "Are our customers' passwords being sold?",
    "PIR-3": "Who is targeting payment systems in our sector this quarter?",
}
sources = {
    "Vendor feed A":       {"PIR-1"},
    "Sector ISAC":         {"PIR-1", "PIR-3"},
    "Internal VPN logs":   {"PIR-1"},
    "Free IP blocklist":   set(),          # collected, but for which question?
}

for pir, question in pirs.items():
    feeding = [s for s, answers in sources.items() if pir in answers]
    status = ", ".join(feeding) if feeding else "COLLECTION GAP"
    print(f"{pir}: {len(feeding)} source(s): {status}")

for s, answers in sources.items():
    if not answers:
        print(f"Review: '{s}' answers no requirement")

# Output:
# PIR-1: 3 source(s): Vendor feed A, Sector ISAC, Internal VPN logs
# PIR-2: 0 source(s): COLLECTION GAP
# PIR-3: 1 source(s): Sector ISAC
# Review: 'Free IP blocklist' answers no requirement
```
*A collection plan as data. PIR-2 has no source at all (a collection gap to fix or to report honestly), and one feed answers no question (a cost to justify or drop). Synthetic example.*

**Predict:** The free IP blocklist answers no PIR, but it costs nothing. Should the team keep ingesting it?

*Answer:* Not by default. "Free" data still costs analyst time, storage, and false positives in the SIEM. Either find the requirement it serves (for example a PIR about commodity scanning against your perimeter), or stop collecting it. NIST SP 800-150 makes the same point about indicators: "the unnecessary processing of extraneous indicators creates additional work for analysts and slows down prioritization". Requirements decide collection, not the other way round.

**Dissemination is part of the job, not an afterthought.** FIRST lists four checks: the right **format** (summarise for decision makers), the right **hands** (map products to team responsibilities, not just job titles), the right **time** (relevant intelligence that arrives late is useless) and the right **medium** (the channel that reaches that stakeholder fastest).

Then ask for **feedback**: did the product answer the PIR, did anyone act, what new question does it raise? Without feedback, a CTI team cannot tell useful products from ignored ones. In practice the cycle is an ideal, not a strict sequence: phases overlap, analysts go back to collection mid-analysis, and some teams driven by incident response use F3EAD (find, fix, finish, exploit, analyse, disseminate) instead.

> **warn:** The most common failure is a collection-driven programme: buy feeds, read everything, publish a weekly "threat landscape" digest that supports no decision. FIRST warns that a meeting with leadership that is "informational only" will not go well. Start from requirements and work backwards.

**Quiz:** Which is the best-formed priority intelligence requirement?
A. What are all the cyber threats facing our company this year?
B. Tell us about ransomware.
C. Collect every indicator published about our sector.
D. Is any ransomware group exploiting the VPN appliance model we run, so we can decide whether VPN patches skip the monthly window?

*Answer:* D. Is any ransomware group exploiting the VPN appliance model we run, so we can decide whether VPN patches skip the monthly window?. FIRST's three tests: one question, a specific fact or activity, one decision supported. Only the VPN question names a specific activity (exploitation of our VPN model) and the decision (emergency patching). 'All threats' and 'ransomware' are unbounded topics, and 'collect every indicator' is a collection task, not a question.

**Quiz:** Two weeks after a briefing, the CISO says it was 'interesting' but nobody changed anything. In the cycle, which step most clearly failed or was skipped?
A. Collection
B. Planning and direction
C. Processing and exploitation
D. Encryption of the report

*Answer:* B. Planning and direction. A product that changes no decision usually answered a question nobody needed answered: the requirement was never agreed in planning and direction. Feedback (step 5) is how you discover this, but the fix is upstream: agree the PIR and the decision it serves before collecting.

## Lesson 3: Strategic, operational, tactical and technical intelligence

The same threat needs different products for different readers. A board member deciding next year's budget needs one page on who is likely to target the company and why. A SOC analyst needs a list of domains to block before lunch. Sending the board the domain list, or the SOC the one-pager, wastes both.

CTI practice therefore sorts products into **levels** by audience, cadence and shelf life. FIRST's curriculum summarises the four levels set out in a 2015 report by MWR InfoSecurity (a UK security consultancy) with the UK government (then CPNI and CERT-UK, now the National Cyber Security Centre, NCSC):

- **Strategic**: "high level information, produced at a slower cadence, consumed by those that control the strategy of an organisation, typically executive teams or management", focused on threats that may affect business decisions.
- **Operational**: specific to the organisation and its business operations, produced faster, used "to warn defenders of an impending attack".
- **Tactical**: the TTPs (tactics, techniques and procedures) an actor uses.
- **Technical**: indicators of compromise, forensic evidence and technical descriptions, which may update firewalls and detection tools in near real time.

Naming varies between authors: many vendors fold *technical* into *tactical* and speak of three levels. When you read or write a product, check which convention the audience expects.

**Worked example: one report, four levels.** In February 2013 Mandiant, an incident response firm (later part of FireEye, now of Google), published *APT1: Exposing One of China's Cyber Espionage Units*. **APT** stands for advanced persistent threat, a label for well-resourced intruders running long campaigns; APT1 was the most prolific of the 20-plus China-based groups Mandiant tracked. The report serves every level at once:

- **Strategic**: the group is "likely government-sponsored", and the industries it targeted "match industries that China has identified as strategic to their growth", including four of seven strategic emerging industries in China's 12th Five-Year Plan.
- **Operational**: 141 victims in 20 industries since 2006, 87% headquartered in English-speaking countries; access lasted 356 days on average, 1,764 at most.
- **Tactical**: spear phishing for entry, periodic revisits to steal data, and two mail-theft tools (GETMAIL, MAPIGET) unseen elsewhere.
- **Technical**: "more than 3,000 indicators" (domains, IPs, malware MD5s) plus 13 X.509 certificates.

**Animation: One report, four products, four readers (APT1, 2013)**
1. One piece of analysis can feed four products. The art is cutting it so each reader gets only what they act on.
2. Strategic: who is behind it and why, framed as business risk. It changes slowly and informs budgets, partnerships and risk acceptance.
3. Operational: is this campaign relevant to us, now? Targeting, timing and how long intruders stay tell the CISO whether to start a hunt.
4. Tactical: how they operate. Behaviours like mail-theft tooling become detections that survive new infrastructure.
5. Technical: machine-readable indicators go straight into blocklists and SIEM lookups. Fastest to use, fastest to go stale.

```
# Findings from one analysis, tagged by level (figures from the APT1 report)
findings = [
    ("strategic",   "Likely state-sponsored; targets match national priority industries"),
    ("operational", "141 victims since 2006; 356-day average access"),
    ("tactical",    "Spear phishing first; GETMAIL and MAPIGET steal mail"),
    ("technical",   "3,000+ indicators: domains, IPs, MD5s, 13 certificates"),
]
readers = {"strategic": ("Board", "yearly, one page"),
           "operational": ("CISO, incident lead", "weekly brief"),
           "tactical": ("Detection engineering", "per campaign"),
           "technical": ("SOC tools", "machine feed, minutes")}

for level, (who, how) in readers.items():
    items = [text for lvl, text in findings if lvl == level]
    print(f"{who} ({how}): {len(items)} item(s)")
    for text in items:
        print("   -", text)

# Output:
# Board (yearly, one page): 1 item(s)
#    - Likely state-sponsored; targets match national priority industries
# CISO, incident lead (weekly brief): 1 item(s)
#    - 141 victims since 2006; 356-day average access
# Detection engineering (per campaign): 1 item(s)
#    - Spear phishing first; GETMAIL and MAPIGET steal mail
# SOC tools (machine feed, minutes): 1 item(s)
#    - 3,000+ indicators: domains, IPs, MD5s, 13 certificates
```
*Routing one analysis into four products: each finding is tagged with a level, and each level has its own reader and cadence. The figures are from the APT1 report; the routing table is an example.*

**Cadence and shelf life differ by level.** The strategic judgement in the APT1 report (a state-backed group stealing intellectual property at scale) stayed true for years. The technical annex started ageing the day it was published, and Mandiant said so itself: "publishing certain kinds of indicators dramatically shortens their lifespan", and when the unit "changes their techniques after reading this report", tracking it would get harder. The authors judged that warning many defenders at once was worth that cost.

This is the Pyramid of Pain from *Logging and detection engineering* seen from the producer's side: the cheap-to-share bottom levels are exactly the ones an exposed adversary changes first.

> **tip:** Write each level for its reader. Strategic: no jargon, no indicators, one recommendation per page. Operational: what, who, when, how sure, what to check. Tactical: behaviours mapped to ATT&CK with detection ideas, often shared as Sigma rules (log detections that convert to many SIEMs) or YARA rules (patterns in files). Technical: machine-readable files (STIX or MISP, later in this course), with dates and confidence.

**Quiz:** Which product is *operational* intelligence in the MWR and NCSC sense that FIRST summarises?
A. A warning to the CISO that a group hitting two sector peers this week uses the same VPN model you run
B. A list of 2,000 malicious domains for the web proxy
C. A ten-year forecast of state-sponsored espionage trends for the board
D. A YARA rule for a malware family

*Answer:* A. A warning to the CISO that a group hitting two sector peers this week uses the same VPN model you run. Operational intelligence is specific to the organisation and warns defenders of an impending attack. The domain list and the YARA rule are technical (or tactical, depending on convention), and the ten-year forecast is strategic.

**Quiz:** Why did Mandiant expect the APT1 indicators to lose value faster than the report's strategic conclusions?
A. Because MD5 hashes expire after a year
B. Because strategic intelligence is classified and indicators are not
C. Because publishing indicators tells the adversary exactly what to change, and infrastructure and files are cheap to change
D. Because indicators are always wrong

*Answer:* C. Because publishing indicators tells the adversary exactly what to change, and infrastructure and files are cheap to change. The report says publishing indicators 'dramatically shortens their lifespan' and expected the unit to change techniques. Domains, IPs and hashes sit low on the Pyramid of Pain, so they are cheap to replace; the organisation's mission and sponsor do not change because a report was published.

## Lesson 4: Collection: where intelligence comes from, and what it is worth

Once the requirements are written, the next question is where answers can come from. To answer PIR-1 (is anyone exploiting our VPN model?) you could read a vendor's paid feed, ask peers in a sector sharing group, read government advisories, and search your own VPN logs. Each source differs in cost, speed, coverage and how far you can trust it.

The common source types:

- **Internal telemetry and incidents**: your own logs, alerts and investigations. The most relevant source you have, because it is about you, and the only one nobody else can sell you.
- **Government advisories**: national agencies such as CISA (the US Cybersecurity and Infrastructure Security Agency) and the UK NCSC publish advisories with techniques, indicators and mitigations.
- **Sharing communities**: an **ISAC** (Information Sharing and Analysis Center) serves one sector, such as finance or health. NIST SP 800-150 defines the broader **ISAO** (Information Sharing and Analysis Organization) as "any entity or collaboration" set up by public or private organisations to gather and analyse cyber information.

- **Vendor reports and commercial feeds**: free research plus paid feeds and reports. Coverage reflects each vendor's customers and sensors.
- **OSINT** (open-source intelligence, meaning intelligence drawn from publicly available material, not from open-source software): researcher blogs, code repositories, certificate logs, domain registration data, paste sites, news.
- **Closed forums and criminal marketplaces**: sometimes the only place a stolen-credential sale appears. FIRST's curriculum advises discussing any interaction with these communities with your company's lawyers first; mature teams have written rules that protect the analyst and the company.

**What makes an indicator worth having.** NIST SP 800-150 lists five qualities. Ideally indicators are **timely** (delivered with minimal delay), **relevant** (applicable to your environment), **accurate** (correct, complete, unambiguous, with caveats stated), **specific** (describe observable events clearly enough to limit false positives) and **actionable** (enough context to decide a response).

**Measuring a source.** You cannot judge a feed by its size. A practical test is to compare each feed against indicators your own investigations confirmed as malicious, over a fixed period: how many of those did the feed contain (hits), what fraction of the feed ever touched you (hit rate), and how many hits *only* that feed had (unique contribution). The script below does this on a tiny synthetic example where each character stands for one indicator.

```
# Which feed earns its cost? (SYNTHETIC: each character is one indicator)
feeds = {
    "A (paid)": set("abcdefghijklmnopqrst"),                  # 20
    "B (ISAC)": set("abcdwxyz"),                              # 8
    "C (free)": set("abcdefghij0123456789KLMNOPQRSTUVWXYZ"),  # 36
}
# Indicators seen in OUR logs and confirmed malicious by investigation
confirmed_here = set("abcwxy")

for name, f in feeds.items():
    hits = f & confirmed_here
    others = set().union(*(g for n, g in feeds.items() if n != name))
    unique = hits - others
    print(f"{name}  size {len(f):>2}  hits {len(hits)}  "
          f"hit rate {len(hits)/len(f):.0%}  unique {sorted(unique)}")

# Output:
# A (paid)  size 20  hits 3  hit rate 15%  unique []
# B (ISAC)  size  8  hits 6  hit rate 75%  unique ['w', 'x', 'y']
# C (free)  size 36  hits 3  hit rate 8%  unique []
```
*Three synthetic feeds scored against six indicators our investigations confirmed. Feed B is the smallest, yet holds every confirmed indicator the others have plus three that only it has.*

**Animation: What each feed contributed (synthetic example)**
1. Hit rate: the share of each feed that matched confirmed malicious activity in our logs. Bigger feeds are not better feeds.
2. Unique hits as a share of our 6 confirmed indicators: only B saw w, x and y (3 of 6 = 50%). Dropping A or C would lose nothing we have seen.
3. Caution: 6 confirmed indicators is a tiny sample, and a feed may cover threats that simply have not reached us yet. Measure over months, against the PIRs each feed was bought for.

**Predict:** Feed A is paid and contributed nothing unique this quarter. Before cancelling it, what else should you check?

*Answer:* Whether A answers a requirement the others do not, even if it has not fired yet. A feed bought for PIR-3 (threats to payment systems) may be valuable precisely because nothing has hit you. Also check timeliness: if A delivered the shared indicators days before B, it may have bought you time. Hit counts are evidence, not the whole decision; tie the review to requirements.

> **key:** Collect against requirements, prefer sources about you (internal telemetry, sector peers), and measure every external source by what it contributes: relevance, timeliness and unique hits, not volume. For a question like PIR-1, first check CISA's Known Exploited Vulnerabilities (KEV) catalogue, which you met in *Security from zero*. Beside it, FIRST's EPSS (Exploit Prediction Scoring System) gives a daily estimate of how likely each published vulnerability is to be exploited in the next 30 days.

**Quiz:** Your SOC confirmed 40 malicious domains last quarter. A paid feed of 2 million domains contained 12 of them, all also present in your free ISAC feed. What does this measurement show?
A. The paid feed is the most valuable because it is the largest
B. The paid feed added no unique detections against what you saw last quarter; check whether it serves another requirement before renewing
C. The ISAC feed must be wrong because it is smaller
D. Both feeds should be dropped because neither had all 40

*Answer:* B. The paid feed added no unique detections against what you saw last quarter; check whether it serves another requirement before renewing. Unique contribution was zero against confirmed activity, so the feed's value, if any, lies elsewhere (another PIR, earlier delivery, or threats you have not yet seen). Size says nothing about relevance, and no feed will contain everything, so missing some confirmed domains is expected.

## Lesson 5: Grading sources and information: the Admiralty code

Two reports arrive saying the same thing: "a new phishing kit is targeting our customers". One comes from a vendor whose feeds have been accurate for years. The other comes from an account on a criminal forum that has been right before, but this claim does not quite add up and nothing else confirms it. Should they carry the same weight? And if the trusted vendor's claim comes from a brand-new experimental feed, how much does its reputation help?

Intelligence services answer with a two-part grade. FIRST's curriculum recommends the model "widely used in government and some of commercial entities", usually called the **Admiralty code** or **NATO system** (NATO is the North Atlantic Treaty Organization). FIRST calls it the NID model: the scale is usually traced to the British Admiralty's Naval Intelligence Division (NID) in the Second World War. FIRST and the STIX specification both cite the US Army field manual FM 2-22.3 for its definitions.

**Two separate scales.** The **source** gets a letter for reliability, judged from its track record:

- **A** Reliable: no doubt about authenticity, trustworthiness or competency; history of complete reliability.
- **B** Usually reliable: minor doubts; history of mostly valid information.
- **C** Fairly reliable: doubts; has provided valid information in the past.
- **D** Not usually reliable: significant doubts.
- **E** Unreliable: history of invalid information.
- **F** Cannot be judged: not enough information to evaluate.

The **information** gets a number for credibility, judged from the content itself:

1. Confirmed: logical, consistent, confirmed by independent sources.
2. Probably true: logical and consistent, not confirmed.
3. Possibly true: reasonably logical, agrees with some information, not confirmed.
4. Doubtfully true: not logical but possible, no other information, not confirmed.
5. Improbable: not logical, contradicted by other information.
6. Cannot be judged.

**Animation: Grading two reports on two independent scales**
1. Every report gets one letter for the source and one number for the information. The letter describes who said it; the number describes what was said.
2. FIRST's first example: a trusted vendor's new experimental feed. The vendor is reliable (A), but the untuned feed's data is only possibly true (3): A3.
3. Second example: a forum actor who is usually right (B) makes a claim that does not quite add up, with nothing else to confirm or contradict it: doubtfully true (4). B4.
4. An unknown first-time source (F) can still send information that two independent sources confirm (1): F1. Ignoring it because the source is new would be a mistake.

**Why keep the scales separate?** Because a good source can be wrong this time, and a poor or unknown source can be right. If the source's reputation is allowed to set the credibility grade, a reliable vendor's untested claim gets waved through and a newcomer's confirmed warning gets ignored. Grade the source on its history and the information on its own logic and corroboration.

**Independent means independent.** Credibility 1 requires confirmation "by independent sources". Three vendor blogs that all repeat one original report are one source, not three. This trap is called **circular reporting**. Tools can make it worse: MISP's documentation warns that when its correlation engine finds the same value in several events, "a match is a lead: it does not by itself establish maliciousness, common ownership, causality, or independent confirmation". Always trace a claim back to who actually observed it.

**Carrying grades into machine-readable formats.** STIX 2.1 (the structured threat intelligence language covered later in this course) has a single `confidence` property from 0 to 100, and its Appendix A defines a normative mapping from the Admiralty credibility scale: 1 maps to 90, 2 to 70, 3 to 50, 4 to 30, 5 to 10, and 6 to "not specified" (leave the property out). The source letter has no slot of its own in that mapping, so record the source's reliability separately, for example in the object's creator identity and your own notes.

```
RELIABILITY = {"A": "Reliable", "B": "Usually reliable", "C": "Fairly reliable",
               "D": "Not usually reliable", "E": "Unreliable", "F": "Cannot be judged"}
CREDIBILITY = {1: "Confirmed", 2: "Probably true", 3: "Possibly true",
               4: "Doubtfully true", 5: "Improbable", 6: "Cannot be judged"}
# STIX 2.1 Appendix A: Admiralty credibility to STIX confidence (0-100)
TO_STIX = {1: 90, 2: 70, 3: 50, 4: 30, 5: 10, 6: None}

def grade(source, info):
    """Rate the source and the information separately, then combine."""
    return f"{source}{info}", RELIABILITY[source], CREDIBILITY[info], TO_STIX[info]

reports = [
    ("Trusted vendor, new experimental feed", "A", 3),
    ("Forum actor, usually right, claim unconfirmed and odd", "B", 4),
    ("Our own sensor saw it, and the IR team confirmed it", "A", 1),
]
for what, s, i in reports:
    code, rel, cred, conf = grade(s, i)
    print(f"{code}  {rel} / {cred:<16} STIX confidence {conf}  ({what})")

# Output:
# A3  Reliable / Possibly true    STIX confidence 50  (Trusted vendor, new experimental feed)
# B4  Usually reliable / Doubtfully true  STIX confidence 30  (Forum actor, usually right, claim unconfirmed and odd)
# A1  Reliable / Confirmed        STIX confidence 90  (Our own sensor saw it, and the IR team confirmed it)
```
*Grading three reports and converting the credibility digit to STIX confidence with the spec's Appendix A table. The letter and the digit are chosen independently.*

> **warn:** Do not average the two grades into one number, and do not let the letter drive the digit. "A5" (a reliable source passing on something improbable) is a perfectly valid and useful grade: it tells the reader to check before acting, whoever sent it.

**Quiz:** A partner CERT (computer emergency response team) with a long record of completely reliable reporting shares a claim that no one else has reported and that fits what you already know. What grade fits best?
A. A1
B. F2
C. B5
D. A2

*Answer:* D. A2. The source has a history of complete reliability (A). The claim is logical and consistent but not independently confirmed, which is 2 (probably true), not 1. F would ignore the track record, and 5 would mean the claim is contradicted.

**Quiz:** Four vendor reports state that a domain belongs to the same actor. You find that all four cite one researcher's blog post. How should the credibility grade treat them?
A. As four independent confirmations: grade 1
B. As grade 5, because repeated claims are improbable
C. As one source: the four reports add reach, not independent confirmation
D. Grades only apply to human sources, not reports

*Answer:* C. As one source: the four reports add reach, not independent confirmation. Credibility 1 needs independent confirmation. Four reports repeating one original observation are circular reporting: the evidence base is still one blog post, so grade the original claim on its own merits.

## Lesson 6: Indicators: types, life cycle and decay

An IP address used by a phishing kit last Tuesday is a strong lead today. In a month the attacker has moved on and the address belongs to a hosting customer selling shoes. Blocking it then hurts you. Indicators have a life cycle, and a CTI team that never retires them ends up with blocklists full of noise.

**What an indicator is.** Eric Hutchins, Michael Cloppert and Rohan Amin's 2011 Lockheed Martin paper, the one that introduced the intrusion kill chain you met in *Security from zero: assets, threats, vulnerabilities and exploits*, defines an indicator as "any piece of information that objectively describes an intrusion", in three types:

- **Atomic**: cannot be broken down further and keeps its meaning: IP addresses, email addresses, vulnerability identifiers.
- **Computed**: derived from incident data: hash values, regular expressions.
- **Behavioural**: combinations of atomic and computed indicators "often subject to qualification by quantity and possibly combinatorial logic".

Behavioural indicators sit near the top of the Pyramid of Pain; atomic and computed ones (addresses, domains, hashes) near the bottom.

**The indicator life cycle.** The same paper describes three states. Analysts **reveal** indicators through analysis or collaboration; they **mature** them by loading them into their tools; the indicators are **utilized** when matching activity is found. Investigating that activity reveals new indicators, and the loop continues.

The paper adds a warning that still applies to every feed: the cycle runs "regardless of their accuracy or applicability", so a wrong indicator also gets matured and utilized, and the noise it generates spreads. That is why every indicator needs a source, a date and a confidence attached.

**Animation: The indicator life cycle (Hutchins, Cloppert and Amin, 2011)**
1. A partner shares a C2 domain: the indicator is revealed. Record who said it, when, and how confident they were.
2. You load it into the proxy blocklist and a SIEM lookup: it matures. From now on it costs something every time it matches.
3. A laptop resolves the domain: utilized. Investigating the laptop reveals a new hash and a second domain, and the loop turns again.
4. Not in the 2011 paper's figure, but essential: indicators that stop being useful must leave your tools, by age, by false-positive reports, or by an expiry date.

**Decay.** The Diamond Model paper (next lesson) notes that timestamps allow "a reduced confidence in knowledge over time (i.e., a decay function) as the likelihood of adversary changes increase over time". MISP, the open-source sharing platform covered later in the course, implements this as **decaying models**. Its shipped *Polynomial* model computes, within an indicator's lifetime:

$$
\text{score}(t) = \text{base} \times \left(1 - \left(\frac{t}{\text{lifetime}}\right)^{1/\text{speed}}\right)
$$
*t is the time since the indicator was last seen or updated. The score is clamped at zero and reaches zero at the end of the lifetime; below a threshold the indicator is flagged as decayed. Base comes from taxonomy tags or a default.*

**Animation: MISP Polynomial decay: score against age**
1. Speed 0.5: the score stays high for most of the lifetime, then drops fast. The indicator is flagged decayed when the curve crosses the threshold, here a little after day 23.
2. Speed 2: a larger decay speed makes the score fall sooner. With the same 30-day lifetime it crosses 30 around day 12. Phishing infrastructure behaves like this.
3. A longer lifetime for slow-changing indicators, such as a custom malware family's hash: 60 days at speed 0.5 keeps it above the threshold for about 47 days.

```
def decay(base, age_days, lifetime, speed, threshold):
    """MISP's Polynomial model: base x (1 - (age/lifetime)^(1/speed))."""
    if age_days >= lifetime:
        return 0.0, True
    score = base * (1 - (age_days / lifetime) ** (1 / speed))
    return round(max(score, 0.0), 1), score < threshold

# An IP from a phishing kit: base score 80, lifetime 30 days, cutoff 30
for speed in (0.5, 2):
    row = []
    for age in (0, 5, 10, 20, 29):
        s, dead = decay(80, age, lifetime=30, speed=speed, threshold=30)
        row.append(f"day {age:>2}: {s:>4}{' X' if dead else '  '}")
    print(f"speed {speed}: " + " | ".join(row))

# Output:
# speed 0.5: day  0: 80.0   | day  5: 77.8   | day 10: 71.1   | day 20: 44.4   | day 29:  5.2 X
# speed 2: day  0: 80.0   | day  5: 47.3   | day 10: 33.8   | day 20: 14.7 X | day 29:  1.3 X
```
*The same formula in Python, at two decay speeds. X marks scores below the threshold of 30, where MISP would flag the indicator as decayed.*

**Sightings and warning lists.** MISP records **sightings** of each attribute: type 0 means "seen", type 1 means seen and "confirmed as false-positive", type 2 means it "will be expired" at the time of the sighting. Sightings feed decay scores and tell producers which of their indicators are actually firing. MISP also ships **warning lists**: "lists of well-known indicators that can be associated to potential false positives, errors or mistakes", such as public DNS resolvers and popular domains, so a well-meaning analyst does not share 8.8.8.8 as a C2 server.

MISP's documentation adds two cautions: a decay score "does not automatically remove the attribute", and "a missing score does not mean the indicator is fresh or benign". Decay informs your review; it does not replace it.

> **key:** Every indicator needs a source, a first-seen and last-seen date, and a confidence. Load it, watch what it matches, and retire it on a schedule that fits its type: days for phishing domains, longer for behaviours.

**Quiz:** In MISP's Polynomial model, what happens if you raise the decay speed while keeping the same lifetime?
A. The score falls sooner within the lifetime
B. The indicator never decays
C. The lifetime doubles
D. The base score increases

*Answer:* A. The score falls sooner within the lifetime. The exponent is 1/speed. A larger speed makes (t/lifetime) raised to that power approach 1 sooner, so the score drops earlier. MISP's documentation says a larger positive value 'makes the score fall sooner within the same lifetime'.

**Quiz:** A colleague wants to share every IP address a sandboxed malware sample contacted, including 8.8.8.8 and a CDN address, with to_ids set to true. What is the risk, and what helps?
A. No risk: more indicators is always better
B. 8.8.8.8 is a valid C2 indicator because the malware contacted it
C. Risk only if the sample is ransomware
D. Shared infrastructure will trigger false positives everywhere; check values against warning lists and mark context-only values as not for detection

*Answer:* D. Shared infrastructure will trigger false positives everywhere; check values against warning lists and mark context-only values as not for detection. A public resolver or CDN address is contacted by benign software constantly, so blocking or alerting on it floods recipients with false positives. MISP warning lists exist to catch exactly these values, and its to_ids flag separates actionable attributes from context.

## Lesson 7: The Diamond Model: one event, four corners

A laptop in Finance runs an unknown loader. That one fact already implies three more: someone (an adversary) used that loader (a capability) over some server or domain (infrastructure) against this laptop and its user (a victim). You know one corner; the other three are questions.

That observation is the core of the **Diamond Model of Intrusion Analysis**, published in 2013 by intrusion analysts Sergio Caltagirone, Andrew Pendergast and Christopher Betz. Its first axiom: "For every intrusion event there exists an adversary taking a step towards an intended goal by using a capability over infrastructure against a victim to produce a result." The four features are drawn at the corners of a diamond, connected by edges, which gives the model its name.

**The four core features.**

- **Adversary**: the actor responsible. The paper separates the **operator** (the person at the keyboard) from the **customer** (who benefits), which matters for intent and persistence. Usually unknown at discovery.
- **Capability**: tools and techniques, from manual password guessing to custom malware. What one capability can exploit is its *capacity*; all of them together, the *arsenal*.
- **Infrastructure**: what delivers the capability and carries command and control: IP addresses, domains, email addresses, even USB sticks. **Type 1** is owned by the adversary; **Type 2** is controlled by an intermediary, witting or not (compromised servers, hop points), and "typically, this is the infrastructure that a victim will see as the adversary".
- **Victim**: the target, split into **persona** (people, organisations) and **assets** (hosts, accounts). A victim asset can become infrastructure in a later event.

Events also have **meta-features** (timestamps, phase, result, direction, methodology, resources), and every feature has its own **confidence**.

**Animation: Pivoting around the diamond (after the paper's Figure 5)**
1. An event has four corners and six edges: four sides and two axes. Each edge is a relationship you can exploit to find something you do not yet know.
2. Pivot 1: a victim discovers malware on its network. We know the victim and the capability.
3. Pivot 2: reversing the malware exposes its command-and-control domain. Capability leads to infrastructure.
4. Pivot 3: resolving the domain gives the IP address hosting the controller. We are still on the infrastructure corner, growing it.
5. Pivot 4: firewall logs show other internal hosts talking to that IP. Infrastructure leads back to more victims.
6. Pivot 5: registration details of the IP may reveal something about the adversary. Possible, never guaranteed: the paper stresses the model shows what is possible, not what is certain.

**Pivoting** is the paper's name for "extracting a data element and exploiting that element, in conjunction with data sources, to discover other related elements", where the data sources are things like passive DNS history, certificate transparency logs (searchable at crt.sh), internet scanners (Shodan, Censys) and file-reputation services (VirusTotal). It is hypothesis testing: each pivot finds evidence that strengthens, weakens or changes a hypothesis and raises new ones. A useful side effect: once an event is written down with all four features, every empty feature is an explicit **knowledge gap** to work on.

```
# Diamond events (SYNTHETIC). None = a feature we do not know yet.
events = [
    {"id": "E1", "adversary": None, "capability": "loader-X",
     "infrastructure": "update-check.example", "victim": "finance-laptop-7"},
    {"id": "E2", "adversary": None, "capability": "loader-X",
     "infrastructure": "203.0.113.80", "victim": "hr-laptop-2"},
    {"id": "E3", "adversary": None, "capability": "web-shell-Y",
     "infrastructure": "203.0.113.80", "victim": "web-server-1"},
    {"id": "E4", "adversary": None, "capability": "phish-kit-Z",
     "infrastructure": "login-portal.example", "victim": "sales-mail"},
]

def pivot(feature, value):
    return [e["id"] for e in events if e[feature] == value]

# Start from what the victim found: loader-X on finance-laptop-7
print("capability loader-X     :", pivot("capability", "loader-X"))
print("infrastructure 203...80 :", pivot("infrastructure", "203.0.113.80"))
gaps = [f for f in ("adversary", "capability", "infrastructure", "victim")
        if events[0][f] is None]
print("E1 knowledge gaps       :", gaps)

# Output:
# capability loader-X     : ['E1', 'E2']
# infrastructure 203...80 : ['E2', 'E3']
# E1 knowledge gaps       : ['adversary']
```
*Diamond events as records, and two pivots. Starting from loader-X on one laptop, the capability pivot finds a second victim, and the shared IP links that intrusion to a web-shell event on a server. Synthetic data.*

**From events to campaigns.** Events are phase-ordered into **activity threads**: for one adversary-victim pair, a directed graph of events whose arcs are labelled with confidence and marked as actual or hypothesised. Threads and events with shared features are then clustered into **activity groups**, built to answer a stated analytic problem (for example, "which intrusions share an operator?"). The paper's six-step process for groups runs: define the analytic problem, select features, create, grow, analyse, redefine.

The extended model adds a **social-political** meta-feature on the adversary-victim axis (what need does the victim satisfy for the adversary?) and a **technology** meta-feature on the capability-infrastructure axis. Victimology questions follow: why this victim, do the victims share a trait, who else might be next?

**Where analysts start.** The paper names "centered" approaches by starting corner:

- **Victim-centred**: what most organisations do, by monitoring their own networks. Honeypots (hosts set up to be attacked, as the Honeynet Project does) are a deliberate version.
- **Capability-centred**: start from malware, as antivirus vendors do; Kaspersky's "Red October" analysis pivoted from samples to over 1,000 related files, to infrastructure, to victims.
- **Infrastructure-centred**: start from domains and IPs; the paper cites an investigation that pivoted on domain registration details to find attacker domains before they were used.
- **Adversary-centred**: watch the adversary directly. The most fruitful and the rarest, because it needs access (the paper's example is the US Federal Bureau of Investigation (FBI) monitoring the "Phonemasters" group's phone calls).
- **Social-political-centred**: predict likely victims or adversaries from needs and motives, then watch there.

> **warn:** Two traps. First, Type 2 infrastructure is what victims usually see, so an IP address's owner is often another victim, not the adversary. Second, a shared feature is a lead, not a link: two events that share a widely used tool are not necessarily the same adversary (the attribution lesson returns to this).

**Quiz:** A phishing email came from a real supplier's mailbox that attackers had taken over. In the Diamond Model, what is that mailbox?
A. Type 1 infrastructure, owned by the adversary
B. Type 2 infrastructure, controlled by an unwitting intermediary, and also a victim asset in an earlier event
C. The adversary feature
D. A capability

*Answer:* B. Type 2 infrastructure, controlled by an unwitting intermediary, and also a victim asset in an earlier event. The paper's Type 2 infrastructure includes compromised email accounts controlled by witting or unwitting intermediaries, and notes that a victim asset in one event can be leveraged as infrastructure in later events. Treating the supplier as the adversary would be a classic mistake.

**Quiz:** Your endpoint detection tool found malware on one laptop and you have the C2 domain from reversing it. Which pivot is most likely to find other compromised machines in your own network?
A. Search DNS and proxy logs for other hosts that resolved or contacted the C2 domain and its IPs
B. Look up the adversary's motive
C. Check the malware's capacity against CVE lists
D. Wait for the attacker's next phishing email

*Answer:* A. Search DNS and proxy logs for other hosts that resolved or contacted the C2 domain and its IPs. That is the infrastructure-to-victim pivot (pivot 4 in the paper's example): hosts talking to the same C2 infrastructure are candidate victims. It uses data you already hold, which is why victim-centred work starts there.

## Lesson 8: Kill chain and ATT&CK as analytic frames

In *Security from zero: assets, threats, vulnerabilities and exploits* you met the intrusion kill chain (seven phases, break any link) and MITRE ATT&CK (tactics as the why, techniques as the how). Those were vocabularies. In CTI they become tools: for planning defences against a specific adversary, for linking intrusions into campaigns, and for comparing a threat report with what you can actually detect.

**Courses of action.** The 2011 kill chain paper maps each phase against six defensive actions taken from US Department of Defense information operations doctrine: **detect, deny, disrupt, degrade, deceive, destroy**. Its Table 1 is a *course of action matrix*. For the exploitation phase, for example, a host intrusion detection system (HIDS) can detect, patching denies, and data execution prevention (DEP) disrupts. Network intrusion detection and prevention systems (NIDS, NIPS) appear in several rows. "Here, completeness equates to resiliency."

**Animation: The kill chain course of action matrix (paper's Table 1)**
1. Filled cells are where the paper's example lists a capability. Reading across a row shows how many ways you can act at that phase; reading down shows where one kind of action is missing.
2. Exploitation: HIDS detects, patching denies, DEP disrupts. Three independent ways to break one link.
3. Command and control has the most options: NIDS, firewall rules, NIPS, a tarpit to slow it, and DNS redirection to deceive the implant.
4. Nothing in the Destroy column: the paper's example lists no capability there. Each empty cell is a question to ask, not a rule.
5. Weaponization happens out of sight, yet the paper lists NIDS and NIPS there: its case study linked intrusions by identical weaponization traits in the delivered files.

**Campaign analysis and key indicators.** Analysing several intrusions side by side shows which indicators repeat across them. The paper calls the most consistent ones a campaign's **key indicators**: "centers of gravity" for defence, and the basis for linking new intrusions to known campaigns. It also makes a point about zero-days that every CTI analyst should keep: an adversary who spends a new exploit but "reuse[s] observable tools or infrastructure in other phases" is still caught if you hold mitigations for the repeated indicators. The goal, in the paper's words, is "less to positively attribute the identity of the intruders than to evaluate their capabilities, doctrine, objectives and limitations".

**ATT&CK as an intelligence source.** Beyond techniques, ATT&CK publishes entries for **groups** (IDs like G0016), **software** (S0365) and **campaigns** (C0024), each listing procedures with references to public reports. Two everyday uses:

- **Mapping a report**: tag each behaviour with a technique ID, so detection engineers read it in their own vocabulary. CISA advisories do this in an appendix.
- **Coverage comparison**: compare the techniques a relevant group uses with the techniques you have tested detections for. The gaps are your next detection or hunting work, and teams usually draw this comparison as layers in ATT&CK Navigator.

**Versions matter.** ATT&CK changes. At the time of writing, the current release is v20.2, October 2026 (see the [versions page](https://attack.mitre.org/resources/versions/)). The old Defense Evasion tactic TA0005 is now named **Stealth**, a new **Defense Impairment** tactic (TA0112) has been added, and some technique IDs have moved: T1070.001, Clear Windows Event Logs, now redirects to T1685.005 under Disable or Modify Tools. A 2024 advisory mapped with v14 will not match a 2026 detection catalogue tagged with v20 unless you translate.

```
# Techniques CISA AA24-038A (mapped with ATT&CK v14) lists for Volt Typhoon
advisory = {
    "T1190": "Exploit Public-Facing Application",
    "T1133": "External Remote Services",
    "T1078": "Valid Accounts",
    "T1021.001": "Remote Desktop Protocol",
    "T1047": "Windows Management Instrumentation",
    "T1003.003": "OS Credential Dumping: NTDS",
    "T1070.001": "Clear Windows Event Logs",
    "T1090.003": "Multi-hop Proxy",
}
# IDs that moved between ATT&CK versions (v14 to v20)
moved = {"T1070.001": "T1685.005"}
# Techniques our SIEM has a tested rule for, tagged with v20 IDs (SYNTHETIC)
ours = {"T1190", "T1021.001", "T1003.001", "T1059.001", "T1685.005"}

naive = advisory.keys() & ours
fixed = {moved.get(t, t) for t in advisory} & ours
print(f"naive match : {len(naive)} of {len(advisory)}")
print(f"after remap : {len(fixed)} of {len(advisory)}")
for t in sorted(advisory):
    if moved.get(t, t) not in ours:
        print("  gap:", t, advisory[t])

# Output:
# naive match : 2 of 8
# after remap : 3 of 8
#   gap: T1003.003 OS Credential Dumping: NTDS
#   gap: T1047 Windows Management Instrumentation
#   gap: T1078 Valid Accounts
#   gap: T1090.003 Multi-hop Proxy
#   gap: T1133 External Remote Services
```
*Comparing the techniques CISA AA24-038A maps for Volt Typhoon, a Chinese state-sponsored group that lesson 13 covers in full (a subset, ATT&CK v14), with a synthetic detection catalogue tagged with v20 IDs. Without remapping, a real detection is miscounted as a gap.*

**Predict:** The naive comparison reported 2 of 8 techniques covered; after remapping, 3. What would have happened if nobody noticed?

*Answer:* The coverage report would show log clearing as a gap, and someone might spend a week writing a detection that already exists, while the real gaps (valid accounts over the VPN, theft of NTDS.dit (the Active Directory database file), WMI execution, proxy chains) wait. Worse, metrics built on mismatched versions drift silently. Record the ATT&CK version on every mapping, and translate IDs using the release notes or the redirects ATT&CK publishes before comparing.

> **key:** Use the kill chain to ask "where can we act against this adversary, and how many independent ways?" and ATT&CK to ask "which of their known behaviours can we see?". Both answer defender decisions, which is why they belong in intelligence products.

**Quiz:** An adversary uses a new zero-day exploit but the same command-and-control domains and the same mail-theft tool as last year. According to the kill chain paper, what does that mean for a well-prepared defender?
A. Nothing can stop a zero-day, so the intrusion succeeds
B. The defender must first attribute the zero-day to a country
C. Mitigations for the repeated indicators in other phases can still break the chain
D. Only patching can help

*Answer:* C. Mitigations for the repeated indicators in other phases can still break the chain. The paper argues the exploit 'is but one change in a broader process': if intruders reuse tools or infrastructure in other phases, defenders holding mitigations for those indicators still stop the intrusion. That is the value of complete, multi-phase coverage.

**Quiz:** A 2024 advisory tags log clearing as T1070.001. Your 2026 detection list (ATT&CK v20) has a rule tagged T1685.005. What is the right conclusion?
A. They are unrelated techniques
B. They describe the same behaviour under different ATT&CK versions; translate the ID before measuring coverage
C. The advisory is wrong
D. T1685.005 must be deprecated

*Answer:* B. They describe the same behaviour under different ATT&CK versions; translate the ID before measuring coverage. In ATT&CK v20, T1070.001 Clear Windows Event Logs redirects to T1685.005 under Disable or Modify Tools. Mappings are version-specific, so compare like with like.

## Lesson 9: STIX 2.1: threat intelligence as a graph

Your team writes: "domain update-check.example indicates LoaderX; LoaderX is used by cluster UNC-EXAMPLE-1; we saw the domain three times; confidence moderate; share with the community". A human reads that in five seconds. A partner's SIEM cannot read it at all, and if each partner retypes it, errors creep in. Machine-to-machine sharing needs an agreed structure.

**STIX** (Structured Threat Information Expression) is that structure: a language and serialization format for CTI. Version 2.1 became an **OASIS Standard** on 10 June 2021; OASIS is a standards consortium, and its CTI Technical Committee (the 2.1 specification names chairs from MITRE and CERT.be, Belgium's national computer emergency response team) maintains STIX and its transport protocol TAXII (next lesson). STIX 2.1 serialises to JSON.

**A connected graph.** The specification says it plainly: "STIX is a connected graph of nodes and edges". The node types:

- **SDOs** (STIX Domain Objects): the analyst's concepts. The overview lists 18 (section 4 also defines a stub Incident object): Attack Pattern, Campaign, Course of Action, Grouping, Identity, Indicator, Infrastructure, Intrusion Set, Location, Malware, Malware Analysis, Note, Observed Data, Opinion, Report, Threat Actor, Tool and Vulnerability.
- **SCOs** (STIX Cyber-observable Objects): facts seen on hosts and networks, such as a file, a domain name or network traffic, which "do not capture the who, when, or why".

The edges are **SROs** (STIX Relationship Objects): the generic **Relationship**, whose `relationship_type` is a verb such as `indicates`, `uses` or `attributed-to`, and the **Sighting**, which records that someone saw something and how often. **Bundles** wrap objects for transport, and **marking definitions** carry handling rules such as TLP.

**Three easily confused SDOs.**

- **Campaign**: "a set of malicious activities or attacks ... that occur over a period of time against a specific set of targets", usually with well-defined objectives.
- **Intrusion Set**: "a grouped set of adversarial behaviors and resources with common properties that is believed to be orchestrated by a single organization". Activity can be attributed to an intrusion set "even if the Threat Actors behind the attack are not known". Mandiant's UNC clusters and named APT groups map naturally here.
- **Threat Actor**: "actual individuals, groups, or organizations believed to be operating with malicious intent".

So the usual chain is campaign `attributed-to` intrusion set `attributed-to` threat actor, and each link can carry its own `confidence` (0 to 100).

**Animation: A small STIX 2.1 bundle as a graph**
1. The indicator holds a detection pattern, [domain-name:value = 'update-check.example'], plus validity dates and a confidence.
2. A Relationship object of type indicates links it to the Malware object. The edge is its own object, so it can carry its own confidence and author.
3. The intrusion set uses the malware. New intrusions using LoaderX can now be linked to the cluster even though nobody knows who is behind it.
4. A Sighting records that the SOC (an Identity) saw the indicator 3 times. Sightings are how producers learn which indicators fire.
5. Embedded references such as object_marking_refs point at a TLP marking. The dashed attributed-to? edge marks a gap: leave it out of the bundle until there is evidence.

```
from stix2 import (Bundle, Identity, Indicator, IntrusionSet, Malware,
                   Relationship, Sighting, TLP_GREEN)

soc = Identity(name="Example Corp SOC", identity_class="organization")
loader = Malware(name="LoaderX", is_family=True)
group = IntrusionSet(name="UNC-EXAMPLE-1", confidence=50)
ind = Indicator(
    name="LoaderX C2 domain",
    pattern="[domain-name:value = 'update-check.example']",
    pattern_type="stix", valid_from="2026-11-13T00:00:00Z",
    confidence=70, object_marking_refs=[TLP_GREEN], created_by_ref=soc)

bundle = Bundle(soc, loader, group, ind,
                Relationship(ind, "indicates", loader),
                Relationship(group, "uses", loader),
                Sighting(sighting_of_ref=ind, where_sighted_refs=[soc], count=3))

name = {o.id: o.get("name", o.type) for o in bundle.objects}
for o in bundle.objects:
    if o.type == "relationship":
        print("edge:", name[o.source_ref], f"[{o.relationship_type}]", name[o.target_ref])
    elif o.type == "sighting":
        print("edge:", name[o.sighting_of_ref], f"[seen x{o.count}]", "by", name[o.where_sighted_refs[0]])
    else:
        print("node:", o.type, "|", o.name)

# Output:
# node: identity | Example Corp SOC
# node: malware | LoaderX
# node: intrusion-set | UNC-EXAMPLE-1
# node: indicator | LoaderX C2 domain
# edge: LoaderX C2 domain [indicates] LoaderX
# edge: UNC-EXAMPLE-1 [uses] LoaderX
# edge: LoaderX C2 domain [seen x3] by Example Corp SOC
```
*Building the same bundle with the OASIS stix2 Python library (version 3.0.2). IDs are random UUIDs, so the script prints types and names rather than IDs.*

**Rules worth knowing.** Every object has `type`, `spec_version`, `id`, `created` and `modified`; an ID is the type, two hyphens and a UUID, for example `indicator--` followed by 36 characters. An Indicator also requires `pattern`, `pattern_type` and `valid_from`; the pattern may be STIX patterning or "another appropriate language such as SNORT, YARA". References that are an inherent fact of an object, such as `created_by_ref`, are **embedded relationships**, and only the object's creator can assert them; anything a third party might add, or that needs its own confidence, is a separate Relationship.

**A version mismatch to watch.** STIX 2.1's built-in TLP marking definitions are the four TLP 1.0 labels: WHITE, GREEN, AMBER and RED. FIRST's current [TLP 2.0](https://www.first.org/tlp/) (authoritative from August 2022) labels are RED, AMBER (with an AMBER+STRICT variant), GREEN and CLEAR, so CLEAR and AMBER+STRICT have no built-in STIX 2.1 definition. The OASIS CTI TC publishes TLP 2.0 markings as a STIX extension; check which form your tools accept before trusting a marking.

> **warn:** STIX makes sharing easy, including sharing mistakes. A wrong `attributed-to` edge, or an indicator without `valid_until` and confidence, propagates to every consumer automatically. Model uncertainty explicitly: use confidence, Opinion objects, and leave edges out when evidence is missing.

**Quiz:** You have linked twelve intrusions by shared tooling and infrastructure but have no idea who is behind them. Which STIX object fits the cluster?
A. Threat Actor
B. Identity
C. Observed Data
D. Intrusion Set

*Answer:* D. Intrusion Set. STIX defines an Intrusion Set as grouped adversarial behaviours and resources believed to be orchestrated by a single organisation, and allows activity to be attributed to it even when the Threat Actors are not known. A Threat Actor object asserts actual individuals or organisations.

**Quiz:** Which properties must every STIX 2.1 Indicator have in addition to the common ones (type, spec_version, id, created, modified)?
A. name and description
B. confidence and labels
C. pattern, pattern_type and valid_from
D. kill_chain_phases

*Answer:* C. pattern, pattern_type and valid_from. The specification marks pattern, pattern_type and valid_from as required for Indicator. name and description are optional (producers SHOULD provide them), and confidence is an optional common property.

## Lesson 10: Sharing at machine speed: TAXII, MISP and communities

STIX describes the intelligence; something still has to move it. In December 2020, a few days after the SolarWinds compromise became public, CISA updated its advisory [AA20-352A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a) and "provided a downloadable STIX file of the IOCs". A file on a web page works, but every consumer has to notice the update, download it and load it. Sharing at scale needs a protocol that machines can poll, and platforms where analysts can work on the shared data together.

**TAXII** (Trusted Automated Exchange of Intelligence Information) is the protocol: in the words of the TAXII 2.1 specification (an OASIS Standard, also 10 June 2021), "an application layer protocol used to exchange cyber threat intelligence (CTI) over HTTPS". It is designed for STIX but not limited to it.

**TAXII 2.1 in five ideas.**

- **Discovery**: a server describes itself at `/taxii2/` (or is advertised with a DNS SRV record), listing its **API Roots**.
- **API Roots** are separate instances of the API at different URLs, so one server can host, for example, one root per trust group with its own access control.
- **Collections**: "an interface to a logical repository of CTI objects". Clients GET objects from `{api-root}/collections/{id}/objects/` and POST new ones to the same URL; a status endpoint reports whether a POST was accepted.
- **Channels** (publish-subscribe) are named in the specification but their services are left to a future version.
- **Content negotiation**: requests and responses use the media type `application/taxii+json;version=2.1`. Polling clients pass `added_after` to fetch only what is new since their last request.

**Animation: A TAXII 2.1 client polling a collection**
1. Discovery: the client asks the server what it offers and gets a list of API Roots it may use.
2. It lists the collections in its trust group's API Root and picks one, say the sector's high-confidence indicators.
3. Each poll asks only for objects added since the last poll. The response is an envelope of STIX objects.
4. The client converts usable indicators into SIEM lookups, with their confidence and valid_until dates, so they can age out.
5. Sharing back: the client POSTs a Sighting to the collection, if the API Root allows writes, and checks the status endpoint.

```
GET /api1/collections/91a7b528-80eb-42ed-a74d-c6fbd5a26116/objects/?added_after=2026-11-12T00:00:00Z HTTP/1.1
Host: taxii.example.org
Accept: application/taxii+json;version=2.1
Authorization: Basic <redacted>

HTTP/1.1 200 OK
Content-Type: application/taxii+json;version=2.1
X-TAXII-Date-Added-First: 2026-11-12T08:14:03.000Z
X-TAXII-Date-Added-Last: 2026-11-13T07:02:41.000Z

{"more": false, "objects": [ { "type": "indicator", "spec_version": "2.1", ... } ]}
```
*The shape of one poll, following the TAXII 2.1 specification (host, collection ID and dates are examples). The X-TAXII-Date-Added headers tell the client where to resume next time.*

**MISP, the platform.** MISP began in May 2011 when Christophe Vandeplas, then at the Belgian Defence, was frustrated that "way to many IOCs were shared by email, or in pdf documents and were not parseable by automatic machines". Vandeplas's prototype, CyDefSIG (Cyber Defence Signatures), was adopted by the Belgian Defence that August; NATO began contributing developers in 2012, and the project was renamed **MISP: Malware Information Sharing Platform**, a name invented by Alex Vandurme of NATO. Today the project says "MISP is just called MISP", a general platform for storing and sharing intelligence; its lead developer, Andras Iklody, works at CIRCL (Computer Incident Response Center Luxembourg), and the other widely used open-source platform, OpenCTI, is built natively on STIX 2.1.

**Its data model** (the MISP core format):

- An **event** is "a simple meta structure scheme where attributes and meta-data are embedded": one incident, one report, or one actor analysis.
- **Attributes** are typed values (`ip-dst`, `domain`, `sha256`) with a `to_ids` flag: true means "meant to be actionable" by detection tools, false means context only.
- **Objects** group attributes (a file with its hashes and name); **tags** from shared **taxonomies** (for example `tlp:green`) classify them; **galaxies** attach larger clusters such as threat actors, malware families and ATT&CK techniques.
- **Distribution** controls reach, from 0 (your organisation only) through 1 (this community), 2 (connected communities) and 3 (all communities) to 4 (a named sharing group).

```
from collections import defaultdict

# Three MISP-style events (SYNTHETIC): (type, value, to_ids)
events = {
    "EV-101 phishing wave": [("domain", "invoice-portal.example", True),
                             ("ip-dst", "8.8.8.8", False),
                             ("ip-dst", "203.0.113.80", True)],
    "EV-102 partner IR report": [("ip-dst", "203.0.113.80", True),
                                 ("sha256", "9f2c...e1", True)],
    "EV-103 sandbox run": [("ip-dst", "8.8.8.8", False),
                           ("domain", "invoice-portal.example", True)],
}
# A warning list: values known to be benign or too common to mean anything
warninglist = {"8.8.8.8"}  # a public DNS resolver contacted by everything

seen_in = defaultdict(set)
for event, attrs in events.items():
    for _type, value, _ids in attrs:
        seen_in[value].add(event)

for value, evs in sorted(seen_in.items()):
    if len(evs) < 2:
        continue
    flag = "WARNING LIST: probably noise" if value in warninglist else "lead"
    print(f"{value:<22} in {len(evs)} events  {flag}")

# Output:
# 203.0.113.80           in 2 events  lead
# 8.8.8.8                in 2 events  WARNING LIST: probably noise
# invoice-portal.example in 2 events  lead
```
*MISP's core idea in miniature: values that appear in more than one event become correlations, and a warning list marks the ones that are probably noise. 8.8.8.8 is on MISP's real public-DNS warning list. Synthetic events.*

**Correlation is a lead, not a conclusion.** MISP's user guide is explicit: "A match is a lead: it does not by itself establish maliciousness, common ownership, causality, or independent confirmation." Two events sharing an IP address may share an attacker, or may both have recorded a cloud provider's shared address. Pivot from the match, then check.

**Sharing well.** Label everything with TLP (introduced in the alert triage course). Strip anything that identifies a victim unless you have permission: share the indicator, not the customer's hostname. Mind the law too: under the EU's GDPR, IP and email addresses can be personal data, and in the US the Cybersecurity Information Sharing Act of 2015 gives liability protection to sharing done in line with it, though Congress has had to keep extending it, so check its current status. Set the narrowest distribution that still reaches the defenders who need it. And send sightings back, including false positives, because producers can only improve what they hear about.

> **warn:** Automated sharing amplifies errors as fast as it spreads truth. Before publishing, check values against warning lists, set `to_ids` only on values safe to block, add an expiry or decay model, and never publish an indicator you have not graded. Indicators extracted by machine and summaries written by AI tools go through the same checks.

**Quiz:** Your TAXII client polls a collection every hour. What stops it re-downloading the same objects each time?
A. Passing added_after with the time of the last successful poll, using the X-TAXII-Date-Added headers to know where to resume
B. Nothing: TAXII always returns the full collection
C. Deleting the collection after each download
D. Using DNS SRV records

*Answer:* A. Passing added_after with the time of the last successful poll, using the X-TAXII-Date-Added headers to know where to resume. TAXII 2.1 supports an added_after URL parameter, and servers return X-TAXII-Date-Added-First and -Last headers describing the page returned. Clients resume from there. DNS SRV records are for discovering servers, not paging.

**Quiz:** In a MISP event, an analyst records the victim's internal file-server name as context. Which settings make sense?
A. to_ids true, distribution 3 (all communities)
B. to_ids true, distribution 0
C. Tag it tlp:clear so everyone can use it
D. to_ids false and distribution 0 (your organisation only), or leave it out of what you share

*Answer:* D. to_ids false and distribution 0 (your organisation only), or leave it out of what you share. The hostname is not an indicator anyone else could block (so to_ids false), and it identifies the victim, so it should not leave the organisation. Distribution 0 keeps it local; sharing the actual indicators can still happen at a wider level.

## Lesson 11: Analytic tradecraft: bias and competing hypotheses

An analyst finds code in a new wiper that closely resembles code from a known North Korean group. The obvious story writes itself, and every later clue seems to fit it. That feeling is the danger. The evidence may fit other stories just as well, and an adversary may have planted it precisely because analysts look for it.

Much of CTI tradecraft comes from Richards J. Heuer Jr., who spent 24 years in the CIA's operations directorate, moved to its analysis directorate in 1975, and was heading its methodology unit when he retired in 1979. Heuer's book *Psychology of Intelligence Analysis*, published by the CIA's Center for the Study of Intelligence in 1999, is free online and still the standard text. The Diamond Model paper opens with Heuer's line: analysts "should think about how they make judgments and reach conclusions, not just about the judgments and conclusions themselves".

**Three biases Heuer describes that bite CTI analysts.**

- **Confirmation**: "People have a natural tendency to concentrate on confirming hypotheses they already believe to be true, and they commonly give more weight to information that supports a hypothesis than to information that weakens it."
- **Anchoring**: a starting point, such as last month's assessment or a vendor's first attribution, "serves as an anchor or drag that reduces the amount of adjustment", so the final estimate stays too close to it.
- **Mirror-imaging**: "filling gaps in the analyst's own knowledge by assuming that the other side is likely to act in a certain way because that is how the US would act under similar circumstances". In CTI: "if I were the attacker, I would never reuse that tool".

Knowing about biases does not remove them. Heuer's answer is a procedure that forces the opposite of what comes naturally.

**Analysis of Competing Hypotheses (ACH)**, in Heuer's eight steps:

1. Identify the possible hypotheses, ideally with a diverse group of analysts.
2. List the significant evidence and arguments for and against each.
3. Build a matrix: hypotheses across, evidence down. Judge the **diagnosticity** of each item: how much it helps tell the hypotheses apart.
4. Refine: reconsider hypotheses and drop evidence with no diagnostic value.
5. Draw tentative conclusions by trying to **disprove** hypotheses, not prove them.
6. Analyse how sensitive the conclusion is to a few critical items: what if one is wrong or planted?
7. Report the likelihood of all hypotheses, not just the winner.
8. Identify milestones that would show events taking a different course.

Heuer's key rule for step 5: the hypothesis with the fewest inconsistencies (minuses) is probably the most likely, and the one with the most is probably the least likely. A long list of consistent evidence proves little, because "a long list of evidence that is consistent with almost any reasonable hypothesis can be easily made".

**Case: Olympic Destroyer, February 2018.** Malware hit the IT systems of the Winter Olympics in Pyeongchang, South Korea, around the opening ceremony on 9 February. The security company Kaspersky first heard of it from partners under TLP:RED, and found that a ski resort's automation server was the starting point; the malware disabled ski gates and lifts there. Several researchers noted similarities to Lazarus, a group widely believed to be North Korean, which Kaspersky links to the 2016 theft from Bangladesh Bank over SWIFT (Society for Worldwide Interbank Financial Telecommunication, the bank-to-bank payment messaging network) through a sub-group it calls Bluenoroff.

Then Kaspersky found the strongest-looking link of all: the wiper's **Rich header** was byte-for-byte identical to one in Bluenoroff samples. The Rich header is an undocumented block Microsoft's linker writes after the DOS header: a "bill of materials" of the compilers and tool versions used to build the file, XOR-encrypted with a checksum. A matching header suggests a matching build environment.

**But the header did not fit the code.** It described a Visual Studio 6 build, while the binary contained startup code that only Visual Studio 2010's runtime produces, and references to `mscoree.dll` (part of Microsoft's .NET runtime), which did not exist when Visual Studio 6 was released. Kaspersky concluded "the Rich header in the wiper was deliberately copied from the Bluenoroff samples; it is a fake". Other details also jarred: the worm carried its payload password hardcoded, which Kaspersky said Lazarus never did. Pure sabotage timed to the opening ceremony argues against ordinary criminals, but not against Lazarus, which ATT&CK reports ran the destructive 2014 wiper attack on Sony Pictures.

The matrix below is our teaching reconstruction of an ACH on the evidence public by March 2018. C is consistent (green), I inconsistent (red), N neutral.

**Animation: ACH on Olympic Destroyer (teaching reconstruction, March 2018)**
1. The full matrix. Green is consistent, red inconsistent, white neutral. At first glance H1 has plenty of green: the 'obvious story'.
2. E1, E2 and E5 are green for both H1 and H2. They cannot tell Lazarus from someone imitating Lazarus: low diagnostic value between the two leading hypotheses.
3. E3 is the most diagnostic item: a forged header is inconsistent with a genuine Lazarus build and with criminals who had no reason to fake one.
4. Count the reds, not the greens. H1 has 2, H3 has 3, H2 has none. H2 survives best, as Heuer's rule predicts.
5. Sensitivity: E3 rests on one company's technical analysis. If it were wrong, H2 would still lead, 0 reds against 1, but more narrowly. Report that dependency.

```
# ACH on Olympic Destroyer, using evidence public by March 2018.
# C = consistent, I = inconsistent, N = neutral (a teaching reconstruction)
H = ["H1 Lazarus", "H2 Someone framing Lazarus", "H3 Unrelated criminals"]
matrix = {
    "E1 wiper routine resembles Bluenoroff": "CCN",
    "E2 Rich header identical to Bluenoroff": "CCI",
    "E3 Rich header does not match the code": "ICI",
    "E4 payload password hardcoded in worm": "ICC",
    "E5 evtchk.txt resembles Lazarus names": "CCN",
    "E6 no ransom, timed to opening ceremony": "NCI",
}

# Rank by inconsistencies (Heuer): the hypothesis with the fewest I's survives
for i, h in enumerate(H):
    against = [e[:2] for e, r in matrix.items() if r[i] == "I"]
    print(f"{h:<27} inconsistent with {len(against)}: {against}")

# Diagnosticity: which items can tell H1 from H2 at all?
split = [e[:2] for e, r in matrix.items() if r[0] != r[1]]
print("items that separate H1 from H2:", split)

# Sensitivity: if E3 turned out to be wrong, how close is the race?
rest = [r for e, r in matrix.items() if not e.startswith("E3")]
print("without E3:", [sum(r[i] == "I" for r in rest) for i in range(3)])

# Output:
# H1 Lazarus                  inconsistent with 2: ['E3', 'E4']
# H2 Someone framing Lazarus  inconsistent with 0: []
# H3 Unrelated criminals      inconsistent with 3: ['E2', 'E3', 'E6']
# items that separate H1 from H2: ['E3', 'E4', 'E6']
# without E3: [1, 0, 2]
```
*The same matrix as code: rank by inconsistencies, list the items that separate H1 from H2, and test sensitivity to E3.*

**What happened next.** On 19 October 2020 the UK government said Olympic Destroyer was the work of the GRU's (Russia's military intelligence service) Main Centre for Special Technologies (GTsST, field post number 74455, known in open sources as Sandworm), and that it "attempted to disguise itself as North Korean and Chinese hackers" when it targeted the opening ceremony. The same day the US Department of Justice announced charges against GRU officers for the attack.

ACH could not have named the GRU in 2018; it is not designed to. What it does is keep the false-flag hypothesis from being buried under consistent-looking evidence. Kaspersky showed the same discipline: it "refrained from making any connections" to known actors despite a match that "seemed too good to be true".

**Two limits of this reconstruction.** Heuer's step 1 asks for every reasonable hypothesis, yet H3 is a weak one that E6 rules out almost at once, and H2 never says who might do the framing. A fuller matrix would name a candidate, such as Russia, whose national Olympic committee had been suspended from the Pyeongchang Games in December 2017 over doping, and would add that suspension as evidence of a motive. ACH itself is an aid, not a proof: in a 2018 experiment with intelligence analysts (Mandel, Karvetski and Dhami), it did not make their judgements more accurate, so its main value is making the reasoning visible for others to check.

> **key:** Weigh evidence by how well it *discriminates* between hypotheses, not by how much of it agrees with your favourite. Look for the item that would disprove each hypothesis, check its sensitivity, and always keep "someone wants us to think this" on the list.

**Quiz:** In an ACH matrix, an item of evidence is consistent with all four hypotheses. What does Heuer say about it?
A. It is the strongest evidence because everything agrees with it
B. It has no diagnostic value for choosing between them and can be set aside in step 4
C. It proves all four hypotheses
D. It should be counted twice

*Answer:* B. It has no diagnostic value for choosing between them and can be set aside in step 4. Diagnosticity is about telling hypotheses apart. Heuer's example is a high temperature: useful to know the patient is ill, useless to decide which illness. Evidence consistent with every hypothesis does not move their relative likelihood.

**Quiz:** Why did Kaspersky treat the identical Rich header with suspicion rather than as proof?
A. The header's contents contradicted the binary it was attached to, and a 100% match with a famous group seemed too convenient
B. Rich headers are encrypted and cannot be read
C. Lazarus never uses Windows
D. TLP:RED forbade attribution

*Answer:* A. The header's contents contradicted the binary it was attached to, and a 100% match with a famous group seemed too convenient. The header described a Visual Studio 6 build while the code could only come from Visual Studio 2010's runtime, so it had been copied in. Combined with other inconsistencies, the 'perfect' match pointed to a false flag.

## Lesson 12: Attribution: levels, evidence and its limits

"Who did it?" is the first question executives ask and often the last one CTI can answer well. Attribution is not one claim but a ladder of claims, each needing different evidence:

1. **Same activity**: these intrusions were done by the same operators (a cluster, such as Mandiant's UNC groups or Microsoft's temporary Storm-#### names).
2. **Known group**: the cluster belongs to a tracked group with a history (APT29, Volt Typhoon).
3. **Sponsor**: the group works for a state organisation or criminal enterprise (Russia's SVR, its Foreign Intelligence Service; Unit 61398 of China's People's Liberation Army, PLA).
4. **Individuals**: named people, which usually takes law enforcement or state intelligence powers.

STIX encodes the same caution: analysts "may be able to only attribute [an intrusion set] back to a nation state or perhaps back to an organization within that nation state". Technical evidence climbs the first rungs well. The upper rungs usually need sources that companies do not have.

**Names multiply.** Each vendor names clusters in its own scheme. Mandiant starts with **UNC** ("uncategorized") clusters that can "grow, merge with, or break off from other clusters" and may later "graduate" into named APT or FIN groups, a road that "typically takes years". Microsoft uses a [weather taxonomy](https://learn.microsoft.com/en-us/unified-secops/microsoft-threat-actor-naming): a family name gives the origin or motive (Typhoon for China, Blizzard for Russia, Tempest for financially motivated actors) and Storm plus four digits marks a developing cluster. ATT&CK lists 14 associated names for APT29, among them NOBELIUM, UNC2452, Dark Halo, The Dukes, Cozy Bear and Midnight Blizzard. Vendor clusters rarely line up exactly, so "X is Y" claims across vendors are themselves analytic judgements.

**Case: what the APT1 evidence could and could not show.** Mandiant built its case from what it saw while responding to victims. Over two years it saw 1,905 Remote Desktop logins by APT1 operators into their own attack infrastructure, from 832 IP addresses; 1,849 of those sessions (97%) had the keyboard layout "Chinese (Simplified) - US Keyboard", and 817 of the 832 addresses (98%) resolved to China. All 614 addresses seen using HTRAN (HUC Packet Transmit Tool, a connection relay) were registered in China, 613 of them in four Shanghai network blocks, two serving the Pudong New Area, home of PLA Unit 61398.

The report concluded that "the totality of the evidence" supported the claim that APT1 is Unit 61398, but listed the alternative it could not rule out: "A secret, resourced organization full of mainland Chinese speakers with direct access to Shanghai-based telecommunications infrastructure is engaged in a multi-year, enterprise scale computer espionage campaign right outside of Unit 61398's gates". Its conclusions rested "exclusively on unclassified, open source information".

**Animation: APT1: the technical evidence behind the 2013 attribution**
1. Operator side: 97% of 1,905 observed Remote Desktop sessions used a Simplified Chinese keyboard layout, and 98% of the 832 source IPs resolved to China.
2. Network side: 614 of 614 HTRAN relay addresses were registered in China, 613 (99.8%) to four Shanghai blocks, two serving Pudong, where Unit 61398 sits.
3. Victim side: 87% of the 141 victims were headquartered in English-speaking countries. This fits the mission, but says nothing about who sits at the keyboard.
4. Strong for 'Shanghai-based, Chinese-speaking operators'. The step from there to 'this PLA unit' rests on location and mission fit, which is why the report names its alternative hypothesis.

**Not all fingerprints weigh the same.** The APT1 report's appendix on how Mandiant distinguishes groups makes the key point: digital fingerprints' value "depends largely on their likelihood of uniqueness". A widely available tool such as HTRAN "is not unique" and, by itself, not useful as an indicator of a specific group, while "a specific, custom backdoor not observed elsewhere is a much stronger indicator", though "generally still not sufficient, on its own, for positive attribution". Adversaries know this: Mandiant later reported that APT29 began deploying BEACON, the implant of the commercial red-team tool Cobalt Strike, partly "to complicate attribution efforts given the tool's wide use".

One way to make that weighting explicit when clustering intrusions is to weight each shared feature by how rare it is:

$$
w(f) = \ln\frac{N}{n_f} \qquad \text{sim}(A,B) = \frac{\sum_{f \in A \cap B} w(f)}{\sum_{f \in A \cup B} w(f)}
$$
*N is the number of past intrusions in your data and n_f how many showed feature f. A feature seen everywhere weighs almost nothing; a feature seen twice weighs a lot. This is a teaching heuristic, not a published attribution method.*

```
from math import log

# Features seen in four intrusions (SYNTHETIC)
intrusions = {
    "I1": {"htran", "custom-backdoor-Q", "registrant-mail-7", "cobalt-strike"},
    "I2": {"htran", "custom-backdoor-Q", "registrant-mail-7"},
    "I3": {"htran", "cobalt-strike", "mimikatz"},
    "I4": {"cobalt-strike", "mimikatz", "rclone"},
}
# How many of 1,000 past intrusions in our data showed each feature
seen_in = {"htran": 120, "cobalt-strike": 400, "mimikatz": 450, "rclone": 90,
           "custom-backdoor-Q": 2, "registrant-mail-7": 3}

def weight(f):
    return log(1000 / seen_in[f])          # rare features weigh more

def similarity(a, b):
    shared = sum(weight(f) for f in a & b)
    total = sum(weight(f) for f in a | b)
    return shared / total

for x, y in [("I1", "I2"), ("I1", "I3"), ("I3", "I4")]:
    common = sorted(intrusions[x] & intrusions[y])
    print(f"{x}-{y}: {similarity(intrusions[x], intrusions[y]):.2f} shared {common}")

# Output:
# I1-I2: 0.94 shared ['custom-backdoor-Q', 'htran', 'registrant-mail-7']
# I1-I3: 0.19 shared ['cobalt-strike', 'htran']
# I3-I4: 0.27 shared ['cobalt-strike', 'mimikatz']
```
*Four synthetic intrusions. I1 and I2 share a rare custom backdoor and a domain-registration email, and score 0.94. I1 and I3 share only common tools and score 0.19, despite two shared features.*

**Animation: From 'an APT actor' to APT29: the SolarWinds attribution path**
1. November 2020: FireEye investigates an odd MFA device registration (see the alert triage course). December 2020: it names the actor UNC2452, an uncategorised cluster.
2. 17 December 2020: CISA's advisory AA20-352A speaks only of 'an advanced persistent threat (APT) actor'. Other vendors use their own names: Volexity says Dark Halo; Microsoft names it NOBELIUM in March 2021.
3. 15 April 2021: the US formally names Russia's SVR, with 'high confidence'; the UK NCSC judges it 'highly likely'. The underlying evidence was not published.
4. 27 April 2022: Mandiant merges UNC2452 into APT29, 'based on firsthand data'. Seventeen months after discovery, the vendor's own evidence reaches the group rung.

**The defender's view of attribution.** The kill chain paper put it bluntly: the defender's objective "is less to positively attribute the identity of the intruders than to evaluate their capabilities, doctrine, objectives and limitations". Mandiant's explanation of UNC groups makes the same point from the other side: even an unattributed cluster is useful, because tracking it lets defenders recognise its infrastructure and techniques and prioritise. What you rarely need to defend a network is a country name.

In April 2021, for example, the US named the SVR with "high confidence" and the [UK NCSC](https://www.ncsc.gov.uk/news/uk-and-us-call-out-russia-for-solarwinds-compromise) judged it "highly likely", without publishing the underlying evidence. When attribution does matter (to a board, a regulator, a government, or for sanctions and indictments) treat each rung as a separate claim with its own evidence and confidence, and say which rung a statement is on. And remember Olympic Destroyer: adversaries can plant evidence for the rung you are trying to reach. Ransomware, which many corporate teams track more closely than state actors, adds its own twist: groups rebrand, and affiliates rent the same ransomware from its operators, so a brand name alone says little about who was at the keyboard.

> **warn:** Technical evidence shows *what* and often *where*: tools, infrastructure, keyboard layouts, working hours. It rarely shows *who pays*. Be wary of attribution that rests on one artefact, on a tool many groups use, or on a country's motive alone, and never copy another vendor's attribution into your report without its confidence and basis.

**Quiz:** Two intrusions share HTRAN, Mimikatz (a widely used credential theft tool) and Cobalt Strike. A junior analyst wants to merge them into one cluster. What is the best response?
A. Merge them: three shared tools is strong evidence
B. Merge them and attribute the cluster to China because HTRAN was in the APT1 report
C. Do not merge on these alone: all three are widely used, so they have low uniqueness; look for rare shared features such as custom code or infrastructure registration details
D. Never cluster intrusions without a government statement

*Answer:* C. Do not merge on these alone: all three are widely used, so they have low uniqueness; look for rare shared features such as custom code or infrastructure registration details. Mandiant's APT1 appendix warns that widely available tools are not useful by themselves as indicators of a specific group; rare features such as a custom backdoor carry far more weight, and even those are rarely enough alone.

**Quiz:** In April 2021 the US named the SVR; in April 2022 Mandiant merged UNC2452 into APT29. Why might a vendor take a year longer than a government?
A. Vendors are not allowed to attribute
B. The vendor only reached the conclusion once its own firsthand evidence supported it, while the government could draw on intelligence sources a company does not have
C. The government statement was wrong
D. APT29 did not exist before 2022

*Answer:* B. The vendor only reached the conclusion once its own firsthand evidence supported it, while the government could draw on intelligence sources a company does not have. Mandiant said its merge was 'based on firsthand data gathered by Mandiant'. Governments can use signals and human intelligence that are not public, which supports the sponsor rung earlier but cannot be checked by outsiders.

## Lesson 13: Reading an intelligence product: CISA AA24-038A on Volt Typhoon

On 7 February 2024 a water utility's IT manager receives a government advisory titled *PRC State-Sponsored Actors Compromise and Maintain Persistent Access to U.S. Critical Infrastructure* (PRC is the People's Republic of China). What does it actually claim, how sure are its authors, and what should the utility do by Friday? Reading a finished intelligence product critically is as much a CTI skill as writing one.

**Who wrote it.** Advisory AA24-038A was issued by CISA, the NSA (US National Security Agency) and the FBI, with the US Department of Energy, the Environmental Protection Agency and the Transportation Security Administration, and the national cyber agencies of Australia, Canada, the UK and New Zealand. It concerns **Volt Typhoon**, a name from Microsoft's weather taxonomy (Typhoon marks China), also tracked as Vanguard Panda, BRONZE SILHOUETTE, Dev-0391, UNC3236, Voltzite and Insidious Taurus.

**The key judgement, and its basis.** The U.S. authoring agencies "assess with high confidence that Volt Typhoon actors are pre-positioning themselves on IT networks to enable lateral movement to OT assets to disrupt functions". **OT** (operational technology) means the systems that control physical processes, such as pumps and valves. The basis is stated: "observations from the U.S. authoring agencies' incident response activities at critical infrastructure organizations" in communications, energy, transportation and water. The reasoning is stated too: the targets and behaviour are "not consistent with traditional cyber espionage or intelligence gathering operations". And a striking finding: indications of access lasting "at least five years" in some victims.

Notice the structure: a judgement, a confidence level, the evidence base, and the reasoning that links them. That is what a good intelligence product looks like.

**Animation: The intrusion pattern in AA24-038A, and where defenders can see it**
1. Traffic arrives through compromised small office and home office (SOHO) routers, so source addresses look like ordinary US broadband. IP blocklists help little.
2. Initial access: known or zero-day bugs in internet-facing appliances. In one case, likely CVE-2022-42475 on an unpatched Fortinet FortiGate firewall; a domain admin account was stored on the device.
3. They return through the VPN as real users, and may keep to normal working hours to avoid alerts. Defender signal: new source or device, then admin actions the account never did.
4. Remote Desktop (RDP) to the domain controller (DC), a shadow copy with vssadmin, then ntdsutil copies the Active Directory database. Defender signal: these commands on a DC, by that account, at that hour.
5. With cracked hashes they test access to OT systems, including with default vendor credentials. Then mostly silence: persistence, not data theft, is the goal.

**Why indicators are not enough here.** The advisory says "conventional IOCs associated with the malicious activity are generally lacking". Volt Typhoon relies on **living off the land** (LOTL): using tools already present on the system, such as PowerShell, `wmic`, `ntdsutil` and `vssadmin`, with valid accounts, and selectively clearing logs. There is little malware to hash. The advisory therefore pushes defenders towards behaviour analytics, baselines of normal activity and proactive hunting, and maps behaviours to ATT&CK (version 14, so remember the version translation from the ATT&CK lesson).

The detection logic for this lesson's code is defensive: it looks for the specific command patterns the advisory describes, on the hosts where they matter most.

```
# Process-creation events from domain controllers (SYNTHETIC)
events = [
    {"host": "DC01", "user": "svc-backup", "time": "02:00",
     "cmd": "wbadmin start backup -quiet"},
    {"host": "DC01", "user": "j.ortiz-adm", "time": "03:12",
     "cmd": "vssadmin create shadow /for=C:"},
    {"host": "DC01", "user": "j.ortiz-adm", "time": "03:14",
     "cmd": "ntdsutil.exe ... ifm ... (shortened)"},
    {"host": "DC01", "user": "j.ortiz-adm", "time": "03:20",
     "cmd": "wevtutil cl Security"},
]
# Behaviours AA24-038A describes, as simple command-line checks
behaviours = {
    "shadow copy made on a DC (T1006)": lambda c: "vssadmin create shadow" in c,
    "NTDS.dit copy via ntdsutil (T1003.003)": lambda c: c.startswith("ntdsutil") and " ifm " in c,
    "Security log cleared (T1685.005)": lambda c: c.startswith("wevtutil cl"),
}
for e in events:
    for name, test in behaviours.items():
        if test(e["cmd"].lower()):
            print(f'{e["time"]} {e["host"]} {e["user"]:<12} {name}')

# Output:
# 03:12 DC01 j.ortiz-adm  shadow copy made on a DC (T1006)
# 03:14 DC01 j.ortiz-adm  NTDS.dit copy via ntdsutil (T1003.003)
# 03:20 DC01 j.ortiz-adm  Security log cleared (T1685.005)
```
*Turning three behaviours from AA24-038A into checks over process-creation events from a domain controller. Synthetic events; the ntdsutil command line is shortened. A real rule would also baseline who normally runs backups on DCs.*

**The response guidance is unusually direct.** If compromise is suspected, "organizations should assume full domain compromise because of Volt Typhoon's known behavioral pattern of extracting the NTDS.dit from the DCs". The steps include severing or limiting internet access where that is safe, resetting credentials across the trust boundary, and resetting the `krbtgt` account (the account whose key signs Kerberos tickets) twice, "because the account has a two-password history".

**Turning it into products for the utility.**

- **Strategic** (board): a foreign state is assessed with high confidence to be pre-positioning in sectors including water, for disruption in a crisis; fund replacing end-of-life edge devices.
- **Operational** (IT manager): do we run the named appliance families, are they patched, do we log VPN and DC activity centrally? Answer by Friday.
- **Tactical and technical** (SOC): hunt the advisory's behaviours on DCs, review VPN logins against baselines, load the published IOC files with their dates.

> **tip:** What makes AA24-038A a model product: a clear key judgement with a stated confidence level and evidence base; behaviours mapped to ATT&CK with the version named; indicators kept in separate downloadable files; and recommendations split into hunt, mitigate and respond. Use it as a template.

**Quiz:** AA24-038A says conventional IOCs are 'generally lacking' for Volt Typhoon. What is the main reason?
A. The agencies chose not to publish indicators
B. The malware deletes itself after exactly 24 hours
C. IOCs are illegal to share across borders
D. The actors use built-in system tools, valid accounts and proxy networks of ordinary home and office routers, leaving few unique artefacts

*Answer:* D. The actors use built-in system tools, valid accounts and proxy networks of ordinary home and office routers, leaving few unique artefacts. Living off the land means using tools already on the system and legitimate accounts, and the KV botnet routers give ordinary-looking source addresses. There is little malware to hash and little stable infrastructure to block, so behaviour detection and hunting carry the load.

**Quiz:** Which sentence from a summary for the board best preserves the advisory's meaning?
A. China has hacked all US water utilities.
B. A virus might be in our network.
C. US agencies, allies co-signing, assess with high confidence that a Chinese state-sponsored group is pre-positioning in critical infrastructure IT, including water, to enable disruption in a crisis.
D. We are certainly compromised and must shut down.

*Answer:* C. US agencies, allies co-signing, assess with high confidence that a Chinese state-sponsored group is pre-positioning in critical infrastructure IT, including water, to enable disruption in a crisis.. It keeps the actor, the sponsor, the confidence level, the sector scope and the purpose, without inflating 'multiple organisations' to 'all' or turning an assessment into certainty about your own network.

## Lesson 14: Writing an intelligence product people act on

Compare two openings. *"Threat actors may be targeting organisations like ours, and we believe the activity could possibly be linked to a state."* versus *"A Chinese state-sponsored group is likely to target our VPN appliances in the next 90 days. We have moderate confidence. Patch the two unpatched units by Friday."* The first sounds careful and says nothing. The second can be acted on, checked later, and proved wrong, which is exactly what makes it useful.

This lesson pulls the course together into one skill: writing the product. FIRST's advice on PIR briefings sets the bar: think like a reporter (who, what, when, why), end with the recommendation and what you need the reader to do, and "do all this in 3-5 sentences".

**A structure that works for most products.**

1. **Bottom line up front**: the judgement and the recommended action in the first lines, for the reader who stops there.
2. **Key judgements**: each a single sentence with a probability word and a confidence level.
3. **Evidence and sources**: what was observed, by whom, graded (Admiralty code), with dates. Separate *observed facts* from *assessments*.
4. **Relevance to us**: which of our assets, PIRs or past incidents this touches.
5. **Recommendations**: per audience (leadership, IT, SOC), with owners and deadlines.
6. **Intelligence gaps**: what we do not know and what would change the judgement (Heuer's milestones).
7. **Handling and annex**: TLP label, ATT&CK version used, machine-readable indicators in STIX or MISP, and a feedback contact.

**Saying how likely, and how sure.** FIRST's CTI SIG warns that words like "may", "we believe" and "we assess" "can be misleading and often depend on interpretation". It recommends NATO's **words of estimative probability** (WEP) for likelihood:

- Highly unlikely (less than 10%), Unlikely (10% to 40%), Even chance (40% to 60%), Likely (60% to 90%), Highly likely (greater than 90%).

and NATO's **levels of confidence in assessment** (LCA) for the quality of the evidence:

- **High**: good quality information, evidence from multiple collection capabilities, a clear judgement possible.
- **Moderate**: open to several interpretations, or credible and plausible but lacking correlation.
- **Low**: fragmentary information, or from collection of dubious reliability.

FIRST's rules: use WEP and LCA for each judgement "but not in the same sentence", or use only one of them when that is what matters; the percentages "express the relationship of some of these terms to each other, not quantitative probability".

**Animation: FIRST's recommended probability words and their ranges**
1. Upper bound of each term's range. Five words, five ranges that do not overlap, so two readers translate 'likely' into the same band.
2. Lower bound of each range. 'Likely' means somewhere from 60% to 90%: a band, not a precise number. FIRST stresses these show relationships between words, not computed probabilities.

```
import re

WEP = ["highly unlikely", "unlikely", "even chance", "likely", "highly likely"]
VAGUE = ["may", "might", "could", "possibly", "we believe", "it seems"]
CONF = re.compile(r"\b(high|moderate|low) confidence\b")

draft = [
    "The actor may be preparing to target our VPN.",
    "It is likely that the actor will target our VPN within 30 days.",
    "We assess with moderate confidence that UNC-EXAMPLE-1 used LoaderX.",
    "We believe this is a state actor.",
]
for n, s in enumerate(draft, 1):
    low = s.lower()
    vague = [w for w in VAGUE if re.search(rf"\b{w}\b", low)]
    wep = [w for w in WEP if re.search(rf"\b{w}\b", low)]
    conf = CONF.search(low)
    verdict = "ok" if (wep or conf) and not vague else "REWRITE"
    print(f"{n} {verdict:<7} vague={vague} wep={wep[-1:] or ''} "
          f"conf={conf.group(1) if conf else ''}")

# Output:
# 1 REWRITE vague=['may'] wep= conf=
# 2 ok      vague=[] wep=['likely'] conf=
# 3 ok      vague=[] wep= conf=moderate
# 4 REWRITE vague=['we believe'] wep= conf=
```
*A tiny linter for drafts: flag vague hedges and check that each judgement carries a WEP term or a confidence level. Real reviews are done by people; a check like this just catches the habit.*

```
TLP:AMBER  |  CTI-2026-041  |  2026-11-13  |  ATT&CK v20.2
BOTTOM LINE: A state-sponsored group is likely to target our two
unpatched VPN appliances within 90 days. Patch both by 2026-11-20.
KEY JUDGEMENTS
1. The group is exploiting this appliance family at sector peers.
   We have high confidence: two IR reports (A1) and a CISA advisory.
2. It is likely we are already being scanned. Moderate confidence:
   our VPN logs show probes, but the source IPs are shared proxies.
RELEVANCE: PIR-1 (VPN exploitation). Assets: vpn-01, vpn-02.
RECOMMENDATIONS
- IT (owner: J. Ortiz): patch vpn-01/02 by 2026-11-20.
- SOC: hunt VPN logins outside baseline since 2026-10-01.
GAPS: We do not know whether credentials were taken before patching.
      A confirmed login from a new device would raise judgement 2.
ANNEX: 14 indicators (STIX bundle), graded, valid_until set.
FEEDBACK: cti@example.org
```
*A one-page product built on the structure above (synthetic). Each judgement is one sentence; probability and confidence are kept in separate sentences, as FIRST recommends.*

**Predict:** Rewrite this so a reader can act on it and check it later: 'The actor may be preparing to target our VPN.'

*Answer:* One possible rewrite: "It is likely (60 to 90%) that the group will attempt to exploit our VPN appliances within the next 30 days. We have moderate confidence: we have seen scanning from its known proxy ranges, but no exploitation attempt. Recommendation: patch both appliances by Friday and alert on VPN logins from new devices." It names the actor, the target, a time window, a probability band, a confidence level and its basis, and an action with a deadline, so next month you can tell whether it was right.

**Closing the loop.** Ask every consumer the same three questions: did it answer your requirement, did you act on it, what do you need next? Track the answers per PIR. They tell you which products to keep, which sources earned their cost, and which requirements are stale. That is the feedback step of the intelligence cycle from the start of this course, and the only honest measure of a CTI team.

**Practise legally.** Work only with data you are allowed to use and platforms that invite you.

- [MITRE ATT&CK CTI training](https://attack.mitre.org/resources/learn-more-about-attack/training/cti/): free modules with exercises on mapping real reports to ATT&CK and comparing groups.
- [MISP training materials](https://www.misp-project.org/misp-training/): slides and exercises from the MISP project; run MISP in a local lab VM and build events, objects, taxonomies and sightings.
- [CyberDefenders challenges](https://cyberdefenders.org/blueteam-ctf-challenges/): blue-team labs, including threat intelligence investigations.
- [Blue Team Labs Online](https://blueteamlabs.online/): defensive investigations with free and paid challenges.
- Read a real advisory end to end, such as [AA24-038A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a), and write the three-audience summary from the last lesson.

> **key:** A good intelligence product states a judgement, says how likely and how sure in standard words, shows the evidence and its grade, tells each reader what to do and by when, admits its gaps, and asks for feedback. Everything else in CTI exists to make that page right.

**Quiz:** Which key judgement follows FIRST's guidance on communicating uncertainty?
A. It is likely that the actor will target our VPN within 30 days. We have moderate confidence in this assessment.
B. We believe the actor could possibly be targeting us.
C. It is likely, with moderate confidence and maybe high, that the actor might target us.
D. The actor will definitely attack us.

*Answer:* A. It is likely that the actor will target our VPN within 30 days. We have moderate confidence in this assessment.. The correct sentence pair uses a WEP term for probability and an LCA level for confidence, in separate sentences, with a bounded time window. 'We believe ... could possibly' uses the vague words FIRST warns against; the mixed sentence piles terms into one hedge; 'definitely' claims certainty no evidence supports.

**Quiz:** Your report's indicators section lists 200 IP addresses inline in a PDF. What would make that section more useful to the SOC?
A. Make the font smaller
B. Remove all indicators from intelligence reports
C. Convert them to a screenshot
D. Move them into a machine-readable annex (STIX bundle or MISP event) with types, dates, confidence and valid_until, and keep only the summary in the text

*Answer:* D. Move them into a machine-readable annex (STIX bundle or MISP event) with types, dates, confidence and valid_until, and keep only the summary in the text. MISP was started precisely because indicators shared in emails and PDFs 'were not parseable by automatic machines'. A structured annex lets tools load, age and grade them; the prose stays readable for humans.

## Sources

- [NIST SP 800-150: Guide to Cyber Threat Information Sharing](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf)
- [FIRST CTI SIG curriculum: Introduction to CTI as a general topic](https://www.first.org/global/sigs/cti/curriculum/cti-introduction)
- [FIRST CTI SIG curriculum: Priority Intelligence Requirements](https://www.first.org/global/sigs/cti/curriculum/pir)
- [FIRST CTI SIG curriculum: Analysis techniques and the intelligence cycle](https://www.first.org/global/sigs/cti/curriculum/machine-human)
- [FIRST CTI SIG curriculum: Source evaluation and information reliability](https://www.first.org/global/sigs/cti/curriculum/source-evaluation)
- [FIRST CTI SIG: Communicating uncertainties in CTI reporting](https://www.first.org/global/sigs/cti/curriculum/cti-reporting/)
- [Hutchins, Cloppert and Amin: Intelligence-Driven Computer Network Defense (2011)](https://www.lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf)
- [Caltagirone, Pendergast and Betz: The Diamond Model of Intrusion Analysis (2013)](https://www.activeresponse.org/wp-content/uploads/2013/07/diamond.pdf)
- [Richards J. Heuer Jr.: Psychology of Intelligence Analysis (CIA, 1999)](https://www.cia.gov/resources/csi/static/Pyschology-of-Intelligence-Analysis.pdf)
- [OASIS: STIX Version 2.1](https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html)
- [OASIS: TAXII Version 2.1](https://docs.oasis-open.org/cti/taxii/v2.1/os/taxii-v2.1-os.html)
- [MISP core format (Internet-Draft)](https://github.com/MISP/misp-rfc)
- [MISP user guide: Correlation](https://www.circl.lu/doc/misp/correlation/)
- [MISP user guide: Decaying models](https://www.circl.lu/doc/misp/decaying-models/)
- [MISP project: history and team](https://www.misp-project.org/who/)
- [Mandiant: APT1, Exposing One of China's Cyber Espionage Units (2013)](https://services.google.com/fh/files/misc/mandiant-apt1-report.pdf)
- [Mandiant: DebUNCing Attribution, how Mandiant tracks uncategorized threat actors](https://cloud.google.com/blog/topics/threat-intelligence/how-mandiant-tracks-uncategorized-threat-actors/)
- [Mandiant: UNC2452 merged into APT29 (2022)](https://cloud.google.com/blog/topics/threat-intelligence/unc2452-merged-into-apt29)
- [White House: Fact sheet on Russian harmful foreign activities (15 April 2021)](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2021/04/15/fact-sheet-imposing-costs-for-harmful-foreign-activities-by-the-russian-government/)
- [Kaspersky: The devil's in the Rich header (Olympic Destroyer, 2018)](https://securelist.com/the-devils-in-the-rich-header/84348/)
- [Kaspersky: OlympicDestroyer is here to trick the industry (2018)](https://securelist.com/olympicdestroyer-is-here-to-trick-the-industry/84295/)
- [UK government: UK exposes series of Russian cyber attacks against Olympic and Paralympic Games (2020)](https://www.gov.uk/government/news/uk-exposes-series-of-russian-cyber-attacks-against-olympic-and-paralympic-games)
- [CISA AA24-038A: PRC state-sponsored actors compromise and maintain persistent access to US critical infrastructure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)
- [MITRE ATT&CK: APT29 (G0016)](https://attack.mitre.org/groups/G0016/)
