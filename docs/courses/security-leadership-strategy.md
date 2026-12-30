# Security leadership: strategy, programmes and teams

Run a security programme as a leader: maturity and roadmaps, budgets and prioritisation, metrics, board reporting, team design and hiring, crisis leadership, disclosure rules and the CISO liability cases.

Security · Advanced · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/security-leadership-strategy

Why it matters: CISM, CISSP (management domains), CCISO; senior roles; existing risk-governance-compliance stops at frameworks and accountability.

Prerequisites: [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md), [Secure SDLC, code review and vulnerability management](https://devdump.katkode.com/courses/appsec-program-sdlc.md), [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Explain what a CISO is accountable for and compare reporting lines by independence and information flow
- Compute C2M2 maturity levels and turn target gaps into a dependency-ordered roadmap
- Build a security budget and rank initiatives by expected loss removed per dollar
- Choose metrics that drive decisions and detect when a target has corrupted a measure
- Size round-the-clock coverage and design hiring around methods that predict performance
- Describe what boards, the SEC and NYDFS require of security leaders and what the Uber and SolarWinds records show
- Lead the executive layer of a major incident using the Maersk and Change Healthcare cases

## Lesson 1: What a security leader is for: the CISO's job and reporting line

Picture a 300-person software company. Engineers fix vulnerabilities, IT runs the laptops, legal writes the contracts. Someone still has to decide whether next year's money goes to backups or to a new monitoring tool, tell the board which risks are growing, hire the people who do the work, and take the 03:00 call when ransomware hits. That someone is the security leader.

The prerequisite courses taught the parts: risk registers and frameworks (*Risk, governance and compliance for engineers*), the secure SDLC and vulnerability management (*Secure SDLC, code review and vulnerability management*), and incident process (*Incident response and digital forensics*). This course is the layer above them: strategy, money, people, measurement, crises, regulators and personal liability.

**CISO** stands for *chief information security officer*: the senior executive responsible for an organisation's information security programme. Like CEO or CFO, the "chief ... officer" form marks a member of the top management team. Steve Katz, a banking security executive, recalled being recruited in 1995 after Citicorp was hacked into a job that "was going to be called chief information security officer, the first time that title had ever been used" ([ISC2 tribute, 2023](https://www.isc2.org/insights/2023/12/first-ciso-steve-katz-passes-away)).

Some companies say **CSO** (chief security officer), often covering physical security too. Regulators now define the role. New York's financial regulator, NYDFS (New York State Department of Financial Services), writes in its cybersecurity regulation, 23 NYCRR Part 500 (NYCRR: New York Codes, Rules and Regulations): a CISO is "a qualified individual responsible for overseeing and implementing a covered entity's cybersecurity program and enforcing its cybersecurity policy." 

The job has four parts:

1. **Direction**: decide what the programme is trying to achieve and in what order (lessons 2 to 4).
2. **Resources**: get money and people, and spend them where they remove the most risk (lessons 5 to 7, 10 and 11).
3. **Visibility**: measure the programme and make risk visible to the people who own it, up to the board (lessons 8 and 9).
4. **Response**: lead the executive side of crises and deal with regulators honestly (lessons 13 to 15).

What the job is not: owning every risk decision. Recall the Three Lines Model: the business owner of a system owns its risk and the decision to accept it; the CISO advises, measures and challenges.

**Reporting line** means whom the CISO works for. In a 2025 survey of 662 CISOs by IANS Research and Artico Search (a security research firm and an executive search firm), 64% reported into IT leadership and 36% to business leaders such as the CEO, chief operating officer, general counsel or chief risk officer ([IANS, January 2026](https://www.ians.com/press/2026-report-finds-executive-level-ciso-titles-more-prevalent-than-ever)).

Each line has a trade-off:

- **Under the CIO** (chief information officer): close to the technology, but security competes with IT for the same budget and may have to report weaknesses in the CIO's own systems.
- **Under the CEO**: authority and a seat where trade-offs are made, but more distance from engineering detail.
- **Under the general counsel**: close to legal and regulatory work. Recall that the House report on Equifax quoted the former CIO: security under the Chief Legal Officer was not typical. When Equifax hired Jamil Farshchi as CISO in February 2018, the new CEO told the Senate the CISO reported directly to the CEO.

**Animation: Three places to put the CISO, and what each one sees**
1. Most common (64% in the IANS survey): the CISO reports to the CIO. Close to the systems, but every finding about IT systems travels through the person who runs them.
2. Under the CEO: the CISO sits where budget trade-offs are made. Equifax moved to this line after its 2017 breach.
3. Under the general counsel: close to regulators and legal advice, but further from engineering. Equifax had this line before the breach.
4. Whatever the line, a direct channel to the board's audit committee lets bad news arrive unfiltered. The line decides who can filter information, not how good security is.

> **warn:** Misconception: "a higher reporting line means better security". The reporting line decides two things: whether bad news can be filtered before it reaches the people who decide, and whether the CISO is grading their own boss's work. A CISO under the CEO with no budget and no board access can be weaker than one under a CIO with a standing audit-committee slot.

> **key:** A security leader sets direction, secures resources, makes risk visible to its owners and leads in crises. The reporting line should keep information flowing to the decision makers without a filter or a conflict of interest.

**Quiz:** A CISO reports to the CIO. The CIO's infrastructure team owns 40 unpatched internet-facing servers. What is the main governance risk of this reporting line here?
A. The CISO cannot technically scan the servers
B. The finding about the CIO's own systems may be softened or delayed before it reaches the CEO and board
C. The CIO is legally barred from fixing servers the CISO has flagged
D. Reporting to the CIO makes the CISO the owner of the risk

*Answer:* B. The finding about the CIO's own systems may be softened or delayed before it reaches the CEO and board. The issue is a conflict of interest in the information path, not technical access. Risk ownership stays with the business or system owner under the Three Lines Model; a direct audit-committee channel is the usual remedy.

**Quiz:** Which of these is NOT part of the CISO's job as this lesson defines it?
A. Deciding on the business owner's behalf to accept a high risk to a revenue system
B. Building a roadmap and budget for the programme
C. Reporting the top risks and their trend to the board
D. Leading the executive side of a major incident

*Answer:* A. Deciding on the business owner's behalf to accept a high risk to a revenue system. Risk acceptance belongs to the owner of the system and the delegation of authority (recall the first lesson of the risk course). The CISO advises, measures and challenges; accepting risk quietly on the owner's behalf hides it from the people with budget and authority.

## Lesson 2: Building a programme from zero: the first 90 days

You are the first security lead at a 250-person SaaS company. There is no asset inventory, single sign-on (SSO) covers half the applications, backups have never been restored, and a big customer wants a SOC 2 report within nine months.

Two naive starts fail. **Buying tools first** produces alerts nobody owns about assets nobody listed. **Writing forty policies first** produces documents that do not match reality, which an auditor will read as documented failure (recall *Policies people follow*). A programme starts by finding out what exists, what matters and who owns it.

**Days 0 to 30: listen and inventory.**

- Meet every executive and ask what would hurt the business most. This finds the **crown jewels**: the few assets whose loss or compromise would do the most damage (customer data store, payment flow, source code, identity provider).
- Build a first asset and owner list, even a spreadsheet, and the top risks in a register (recall the risk course's register and FAIR estimates).
- Record a current profile against NIST CSF 2.0 (recall: current and target profiles) and every external commitment already made: contracts, audits, regulators, insurance questionnaires.
- Find out who would be called in an incident tonight.

**Days 30 to 60: quick wins.** Pick actions that remove a whole class of risk cheaply and need nothing else first:

- MFA (multi-factor authentication) on email, the identity provider and every admin account.
- A real **restore test** of the most important backup.
- Close public storage buckets and internet-exposed admin panels found in the inventory.
- An incident contact list, an out-of-band channel and, if affordable, a retainer with a response firm (recall *Preparation*).
- A named risk owner for each top risk.

**Days 60 to 90: plan and govern.** Write a one-page strategy (lesson 4), a 12 to 18 month roadmap, a budget ask (lesson 5), a baseline for a handful of metrics (lesson 8) and a monthly forum where owners review risks.

**Animation: The first 90 days, three workstreams**
1. Weeks 1 to 4: interviews, crown jewels, asset and owner list, risk register, current profile. Nothing is bought yet.
2. Weeks 5 to 8: quick wins start while the inventory keeps improving. MFA on admins and a restore test need no prior project.
3. Weeks 9 to 13: strategy, roadmap, budget and metric baseline, built on what the first two months found. Quick wins continue to finish.

**Predict:** Your CEO offers to approve one purchase in week 2: a SIEM (security information and event management, a central log search and alerting system) for USD 300k a year, or nothing until day 60. What do you recommend, and why?

*Answer:* Usually: not yet. In week 2 you do not know which systems exist, which logs matter or who would answer an alert at night, so the SIEM would ingest whatever is easy and alert nobody useful. Ask instead for small approvals that need no inventory (MFA on admin and email accounts, a restore test, a response retainer) and bring the SIEM decision to the day-90 budget with a logging plan tied to the crown jewels. Saying "not yet" with a date is still an answer.

> **warn:** Do not promise a compliance date (a SOC 2 report, an ISO certificate) before you know the current state. Recall that SOC 2 Type II needs a period of operating evidence: a date picked in week one becomes a commitment you may have to break publicly.

> **key:** Inventory and owners first, then cheap actions that remove whole classes of risk, then a written strategy and budget built on what you found. Tools come after you know what they will watch and who will respond.

**Quiz:** Which first-month action gives the best base for everything after it?
A. Buying an EDR (endpoint detection and response) licence for every laptop
B. Writing a full policy set from a template
C. Listing crown-jewel assets with named owners and the top risks in a register
D. Scheduling an external penetration test

*Answer:* C. Listing crown-jewel assets with named owners and the top risks in a register. Every later decision (what to protect first, what to log, whom to call, what to test) depends on knowing the assets and their owners. The other options are useful later but are aimed blind without that list.

**Quiz:** Which pair is a good day 30 to 60 quick win?
A. A three-year zero trust architecture programme
B. A custom detection engineering pipeline
C. Replacing the firewall vendor
D. MFA on email, identity provider and admin accounts, and a real restore of the most important backup

*Answer:* D. MFA on email, identity provider and admin accounts, and a real restore of the most important backup. Quick wins are cheap, need no earlier project and remove a whole class of risk: stolen passwords and untested backups. The others are large projects with dependencies that belong on the roadmap.

## Lesson 3: Maturity models: measuring where you are with C2M2 levels

After 90 days the board asks: "how mature is our security?" You need a scale that is shared, repeatable and honest. A **maturity model**, in the words of the C2M2 itself, is "a set of characteristics, attributes, indicators, or patterns that represent capability and progression in a particular discipline." It gives a benchmark for where you are and a way to state where you want to be.

**C2M2** is the *Cybersecurity Capability Maturity Model* from the US Department of Energy (DOE), developed with the energy industry but usable by any organisation. Version 1.0 appeared in 2012; version 2.1 (June 2022) groups more than 350 practices into 10 **domains**, such as Asset, Change, and Configuration Management (ASSET), Identity and Access Management (ACCESS) and Event and Incident Response, Continuity of Operations (RESPONSE).

Maturity is scored per domain as a **MIL** (maturity indicator level), 0 to 3:

- **MIL0**: practices are not performed.
- **MIL1**: initial practices are performed, but may be ad hoc (depending on one person's initiative rather than a plan).
- **MIL2**: practices are documented and resourced, and more complete.
- **MIL3**: activities are guided by policy, responsibility and authority are assigned, people have the skills, effectiveness is evaluated and tracked, and practices are more advanced still.

Two scoring rules matter. In the DOE self-evaluation tools a practice counts as performed if it is *Fully* or *Largely Implemented* (not *Partially* or *Not Implemented*). And MILs are **cumulative**: "To earn a MIL in a given domain, an organization must perform all practices in that level and in the preceding level." 

```
# C2M2 scoring: a practice counts as performed if Fully (FI) or Largely (LI)
# Implemented; a MIL is earned only if every practice at that level AND all
# lower levels is performed (MILs are cumulative).
PERFORMED = {"FI", "LI"}

answers = {  # domain -> {MIL: [response per practice]}
    "ASSET":    {1: ["FI", "FI", "LI"], 2: ["LI", "PI", "FI"], 3: ["NI", "NI"]},
    "ACCESS":   {1: ["FI", "LI", "FI"], 2: ["FI", "FI", "LI"], 3: ["LI", "PI"]},
    "RESPONSE": {1: ["FI", "PI", "FI"], 2: ["FI", "FI", "FI"], 3: ["FI", "FI"]},
}
target = {"ASSET": 2, "ACCESS": 2, "RESPONSE": 3}

def mil(levels):
    earned = 0
    for level in (1, 2, 3):
        if all(r in PERFORMED for r in levels[level]):
            earned = level
        else:
            break          # cumulative: a gap stops the climb
    return earned

for d, levels in answers.items():
    m = mil(levels)
    gap = "meets target" if m >= target[d] else f"gap of {target[d] - m}"
    print(f"{d:<9} MIL{m}  target MIL{target[d]}  {gap}")
```
*Scoring three domains from self-evaluation answers (FI, LI, PI, NI = fully, largely, partially, not implemented). Sample answers are invented; the rules are C2M2's.*

```
ASSET     MIL1  target MIL2  gap of 1
ACCESS    MIL2  target MIL2  meets target
RESPONSE  MIL0  target MIL3  gap of 3
```
*Real output. RESPONSE has every MIL2 and MIL3 practice fully implemented, but one partial MIL1 practice holds it at MIL0.*

**Animation: Current level, target level and gap per domain**
1. Current MILs from the script: ASSET 1, ACCESS 2, RESPONSE 0. The zero is surprising given how advanced the RESPONSE practices are.
2. Targets chosen by the business: RESPONSE matters most for this company (it runs a 24x7 service), so it gets MIL3; the others MIL2.
3. Gaps: 1, 0 and 3. The RESPONSE gap of 3 is mostly one missing basic practice; fixing it first lifts the domain straight to MIL3 because the higher practices already exist.

**Targets, not maximums.** C2M2 says plainly: "Striving to achieve the highest MIL in all domains may not be optimal. Companies should evaluate the costs of achieving a specific MIL versus its potential benefits." It also says the model was designed so that every organisation, whatever its size, should be able to reach MIL1 in all domains. Its recommended cycle: self-evaluate, choose a **target profile** (the desired MIL per domain), analyse gaps, prioritise by business importance and cost, implement, repeat.

Other models you already know play different roles: CSF tiers describe the rigour of risk governance overall, not a level per control (recall the CSF lesson), and OWASP SAMM measures an application security programme (recall the appsec course).

> **warn:** A maturity score measures capability, not outcomes. A domain at MIL3 can still miss an intrusion, and self-evaluations drift upward when the people scoring are the people judged. Ask for evidence for each "Fully Implemented", and pair the maturity view with outcome metrics (lesson 8).

**Quiz:** A domain's self-evaluation: all MIL2 and MIL3 practices Fully Implemented; MIL1 practices: three Fully, one Partially Implemented. What MIL does C2M2 assign?
A. MIL0, because MILs are cumulative and one MIL1 practice is not performed
B. MIL3, because most practices are advanced
C. MIL2, rounding down
D. It cannot be scored

*Answer:* A. MIL0, because MILs are cumulative and one MIL1 practice is not performed. A practice counts only if Fully or Largely Implemented, and every practice at a level and all levels below must be performed. One partial MIL1 practice stops the climb at MIL0, which is why basic gaps deserve attention before advanced work.

**Quiz:** A director asks why the target profile is not MIL3 in every domain. Best answer?
A. Because the auditors would object
B. Because MIL3 everywhere would cost more than the risk reduction it buys in low-impact domains; targets follow business importance, as C2M2 itself recommends
C. Because MIL3 cannot be reached by any company
D. Because C2M2 forbids MIL3 outside the energy sector

*Answer:* B. Because MIL3 everywhere would cost more than the risk reduction it buys in low-impact domains; targets follow business importance, as C2M2 itself recommends. C2M2 states that the highest MIL in all domains may not be optimal and that costs should be weighed against benefits. MIL3 is reachable, and the model is not limited to energy.

## Lesson 4: From gaps to a roadmap: strategy, sequencing and dependencies

A list of gaps is not a strategy. A **strategy**, in the sense the strategy scholar Richard Rumelt sets out in *Good Strategy Bad Strategy* (2011), says three things: what situation you are in (the diagnosis), what you have chosen to do *and not to do* about it, and which coordinated actions follow. A **roadmap** is the actions placed in time with owners.

Tiny example for our SaaS company: "Diagnosis: our biggest exposures are stolen employee logins and a ransomware event we could not recover from within a week. Choice: for 12 months we put identity and recovery ahead of everything else, and we will not start a data loss prevention (DLP) programme this year. Actions: SSO everywhere, then phishing-resistant MFA; immutable backups, then quarterly restore tests." The sentence "we will not start" is what makes it a strategy: it tells people what to stop asking for.

A public example of a security strategy with a stated trade-off is Microsoft's **Secure Future Initiative** (SFI), launched in November 2023 and, after the US Cyber Safety Review Board (CSRB) criticised its security culture, widened in May 2024 (lesson 12). SFI rests on three principles, *secure by design*, *secure by default* and *secure operations*, and six engineering pillars: protect identities and secrets; protect tenants and isolate production systems; protect networks; protect engineering systems; monitor and detect threats; accelerate response and remediation.

The trade-off was explicit. CEO Satya Nadella wrote to employees in May 2024: "If you're faced with the tradeoff between security and another priority, your answer is clear: Do security." ([Microsoft, 3 May 2024](https://blogs.microsoft.com/blog/2024/05/03/prioritizing-security-above-all-else/))

Sequencing follows **dependencies**: an item can start only when the things it needs are finished. Common ones:

- An asset inventory before vulnerability SLAs (you cannot measure fix times for assets you cannot list).
- SSO before phishing-resistant MFA (enforce strong login once, at the identity provider, rather than in every app).
- Central logging before detections and an on-call rota.
- Immutable backups before restore tests of them.

The team's **capacity** limits how many workstreams run at once. The script below places each initiative in the first quarter where its dependencies are done and a workstream is free.

```
# Place initiatives into quarters. Each one occupies one workstream for its
# duration, and can start only after all its dependencies have finished.
items = {  # name: (quarters, dependencies)
    "asset inventory":      (1, []),
    "SSO for all apps":     (2, []),
    "immutable backups":    (1, []),
    "phish-resistant MFA":  (1, ["SSO for all apps"]),
    "vuln mgmt SLAs":       (1, ["asset inventory"]),
    "central logging":      (1, ["asset inventory"]),
    "detections + on-call": (2, ["central logging"]),
    "restore test":         (1, ["immutable backups"]),
}
STREAMS = 3                  # parallel workstreams the team can run
start, end = {}, {}
q = 0
while len(end) < len(items):
    q += 1
    busy = sum(1 for n in start if start[n] <= q <= end[n])
    for name, (dur, deps) in items.items():
        ready = all(d in end and end[d] < q for d in deps)
        if name not in start and ready and busy < STREAMS:
            start[name], end[name] = q, q + dur - 1
            busy += 1

for q in range(1, max(end.values()) + 1):
    running = [n for n in start if start[n] <= q <= end[n]]
    print(f"Q{q}: {', '.join(running)}")
```
*A dependency- and capacity-aware roadmap. Durations, dependencies and three parallel workstreams are invented for the example.*

```
Q1: asset inventory, SSO for all apps, immutable backups
Q2: SSO for all apps, vuln mgmt SLAs, central logging
Q3: phish-resistant MFA, detections + on-call, restore test
Q4: detections + on-call
```
*Real output. Detections cannot start until central logging is done (Q2), and logging waits for the inventory (Q1).*

**Animation: The roadmap from the script, by workstream**
1. Q1: three items with no dependencies fill the three workstreams. SSO takes two quarters.
2. Q2: the inventory is done, so vulnerability SLAs and central logging can start. SSO still occupies its workstream.
3. Q3 and Q4: MFA follows SSO, detections follow logging (two quarters), the restore test follows backups. Everything ends in Q4.

> **key:** A strategy is a diagnosis, a choice (including what you will not do) and coordinated actions. A roadmap places those actions by dependency and capacity, with an owner and a measurable outcome for each item. Re-plan it every quarter and show the board what is unfunded.

**Quiz:** In the script's roadmap, what decides that 'detections + on-call' cannot start before Q3?
A. Detections are always scheduled last
B. Its duration is two quarters
C. The team has only two workstreams
D. It depends on central logging, which depends on the asset inventory, so the earliest start is Q3

*Answer:* D. It depends on central logging, which depends on the asset inventory, so the earliest start is Q3. The chain inventory (Q1) then logging (Q2) then detections (Q3 and Q4) fixes the earliest start. Duration affects when it ends, not when it can begin; the team has three workstreams.

**Quiz:** Which statement is a strategy rather than a wish?
A. We will be world-class in security
B. We will improve our posture across all areas this year
C. For 12 months identity and recovery come first; we will not start a DLP programme this year
D. Security is everyone's responsibility

*Answer:* C. For 12 months identity and recovery come first; we will not start a DLP programme this year. Only that option contains a diagnosis-driven choice and an explicit thing not to do, which lets people decide what to stop asking for. The others cannot guide a single resource decision.

## Lesson 5: Budgets: what security costs and how to ask for money

The CFO asks: "how much should security cost us?" There are three honest inputs: what similar organisations spend (benchmarks), what your risks justify (recall FAIR and the Gordon-Loeb model from the risk course: spending has diminishing returns), and what you are already obliged to pay for (audits, contracts, regulation). A budget built from only one of them is easy to attack.

**Benchmarks, with their caveats.** IANS Research and Artico Search survey CISOs every year. Their 2025 report (587 CISOs) found average budget growth of 4%, down from 8% in 2024, and security spending falling from 11.9% to 10.9% of IT spend ([IANS, August 2025](https://www.ians.com/press/ians-research-and-artico-search-release-security-budget-benchmark-report)). The 2026 report (more than 500 security executives) found average growth of 5%, and budgets of about USD 1 million a year at companies with revenue up to USD 100 million against more than USD 30 million above USD 10 billion ([Cybersecurity Dive, September 2026](https://www.cybersecuritydive.com/news/ai-leading-driver-cybersecurity-spending/830418/)).

Treat these numbers carefully:

- They are **self-reported surveys** of CISOs who chose to answer, run by a research firm and a recruiting firm, not audited accounts.
- **Averages hide spread**: a few large increases lift the average while many budgets stay flat.
- **Definitions differ**: one company counts identity, backup or fraud teams as security, another does not.

**Breach-cost figures** need the same care. IBM's *Cost of a Data Breach Report 2026*, researched by the Ponemon Institute (a privacy and security research firm), puts the global average cost of a breach at USD 4.99 million, 12% more than a year earlier ([IBM](https://www.ibm.com/reports/data-breach)). It is sponsored by a security vendor, built from organisations that had a breach and agreed to take part, and its averages include estimated items such as lost business. It is context, not your expected loss; your own FAIR estimate is the number to defend.

A budget has three parts:

- **People**: salaries times a **loaded cost** factor (benefits, payroll tax, equipment, training). For most security teams this is the largest line.
- **Run**: what it costs to keep today's controls working: licences, managed services, audits, penetration tests. Run costs recur every year.
- **Change**: projects that build new capability (an SSO migration, backup isolation). They end, but often leave new run costs behind.

Finance teams may also split spending into **OPEX** (operating expenditure, expensed in the year it is spent) and **CAPEX** (capital expenditure on assets that are depreciated over several years); ask your finance partner which items they treat as which.

```
# A made-up 1,200-person company. All figures USD thousands per year.
EMPLOYEES, IT_BUDGET = 1200, 38000
LOADED = 1.3     # salary x 1.3 for benefits, tax, equipment (assumed)

people = {"CISO": (1, 330), "GRC": (2, 150), "SecOps": (4, 160),
          "AppSec": (3, 175), "Cloud/IAM": (2, 180)}  # (headcount, salary)
run = {"EDR": 210, "SIEM + storage": 380, "email security": 70,
       "IdP/MFA": 160, "MDR night cover": 300, "pentests": 120,
       "audit (SOC 2)": 90}
change = {"SSO migration": 250, "backup isolation": 200}

staff = sum(n * s * LOADED for n, s in people.values())
lines = {"people": staff, "run: tools+services": sum(run.values()),
         "change: projects": sum(change.values())}
total = sum(lines.values())
for k, v in lines.items():
    print(f"{k:<22} {v:>7.0f}k  {v / total:>4.0%}")
print(f"{'total':<22} {total:>7.0f}k")
print(f"share of IT budget:    {total / IT_BUDGET:.1%}")
print(f"per employee:          USD {total * 1000 / EMPLOYEES:,.0f}")
```
*A budget for a made-up 1,200-person company. Every figure, including the 1.3 loaded-cost factor and the IT budget, is invented for the example. MDR (managed detection and response) is an outsourced monitoring service, explained in lesson 7.*

```
people                    2802k   61%
run: tools+services       1330k   29%
change: projects           450k   10%
total                     4582k
share of IT budget:    12.1%
per employee:          USD 3,818
```
*Real output. 12 people cost 2.8 million loaded; 12.1% of IT spend is a little above the 10.9% IANS average, which tells you nothing yet about whether it is the right amount.*

**Animation: This year's budget, then next year's proposal (USD thousands)**
1. This year, from the script: people 2,802k (61%), run 1,330k (29%), change 450k (10%). Total 4,582k.
2. Next year's proposal (invented): two SecOps hires add 416k loaded (2 x 160 x 1.3), the SSO licence adds 90k of run cost, and change falls to 300k. Total 4,938k, up 7.8%: each line needs its own reason.

How to ask for money so that a CFO can say yes:

- Tie every line to one of three reasons: **risk removed** (expected loss reduced, lesson 6), an **obligation** (contract, regulation, audit), or **run cost** of something already decided.
- Offer **options**, not a single number: do nothing (and the risk that remains, with its owner), minimum, recommended.
- Show **what you will stop paying for** (lesson 7) and what change projects will add to next year's run cost.
- Recall Gordon-Loeb: the first dollars on a large exposure remove the most loss; say where you are on that curve.

> **warn:** Weak argument: "the average breach costs USD 4.99 million, so give us 1 million." The average is not your loss, the board knows it, and the request names no risk and no result. Strong argument: "this USD 250k removes an estimated 700k of expected annual loss from ransomware on our order system, according to our FAIR model with these ranges." 

**Quiz:** Which budget justification is the most defensible to a CFO?
A. This line removes an estimated USD 700k of expected annual loss from a named risk; this one is required by a customer contract; this one is the run cost of last year's SSO project
B. Our spend is below the IANS average of 10.9% of IT, so we should raise it to the average
C. Average breach costs rose 12% this year, so security must grow 12%
D. Peer companies have bigger teams

*Answer:* A. This line removes an estimated USD 700k of expected annual loss from a named risk; this one is required by a customer contract; this one is the run cost of last year's SSO project. Each line has a reason the CFO can check: risk removed, an obligation, or an existing commitment. Benchmarks and industry averages describe other organisations and cannot tell you whether a specific line is worth it.

**Quiz:** The 2025 IANS figure of 10.9% of IT spend is best used as...
A. A target every company should hit
B. A rough sense check from a self-reported survey, with definitions that vary between companies
C. A regulatory minimum
D. Proof that budgets are falling everywhere

*Answer:* B. A rough sense check from a self-reported survey, with definitions that vary between companies. It is a self-reported average from responding CISOs. It can flag a budget far outside the usual range, but it is not a target, a rule, or a statement about every company.

## Lesson 6: Prioritising a portfolio: expected loss removed per dollar

You have USD 900k and six good ideas. Funding all of them would cost 1.81 million. Something has to give, and the question is how to choose.

Recall from the risk course: **ALE** (annualised loss expectancy) is the expected loss per year from a risk, and a FAIR analysis gives it with ranges. For each option, the **loss removed** is the ALE before minus the ALE after. That turns "which idea is best?" into a comparison of numbers you can argue about openly.

Three ways people actually choose:

1. **Headline-driven**: fund what last month's news made people afraid of.
2. **Largest benefit first**: fund the option that removes the most loss, then the next, until the money runs out.
3. **Benefit per dollar**: rank by loss removed divided by cost, then fund in that order.

The third is the classic greedy answer to what computer science calls the **knapsack problem** (choose items with values and weights to maximise value within a weight limit). Greedy is not always optimal, so with few options it is worth checking every combination.

```
from itertools import combinations

# name: (cost per year, expected annual loss removed), USD thousands.
# Loss removed = ALE before minus ALE after, from the risk register.
options = {
    "EDR on servers":           (400, 520),
    "phish-resistant MFA":      (150, 610),
    "immutable backups":        (250, 700),
    "DLP suite":                (500, 300),
    "secrets scanning in CI":   (60, 180),
    "24x7 MDR service":         (450, 650),
}
BUDGET = 900

def value(names):
    return sum(options[n][1] for n in names)

def cost(names):
    return sum(options[n][0] for n in names)

# 1. fund what last month's headlines made people afraid of
by_fear = ["DLP suite", "EDR on servers", "24x7 MDR service"]
# 2. fund the biggest benefit first until money runs out
by_size = sorted(options, key=lambda n: -options[n][1])
# 3. fund by loss removed per dollar spent
by_ratio = sorted(options, key=lambda n: -options[n][1] / options[n][0])
for label, order in [("headline-driven", by_fear),
                     ("largest benefit first", by_size),
                     ("benefit per dollar", by_ratio)]:
    chosen = []
    for n in order:
        if cost(chosen) + options[n][0] <= BUDGET:
            chosen.append(n)
    print(f"{label:<22} spend {cost(chosen)}k removes {value(chosen)}k")

# 4. check every combination (64 subsets)
best = max((c for r in range(len(options) + 1)
            for c in combinations(options, r) if cost(c) <= BUDGET),
           key=value)
print(f"{'best possible':<22} spend {cost(best)}k removes {value(best)}k")
print("  ", ", ".join(best))
```
*Six options with invented costs and loss estimates (USD thousands per year), four ways to choose.*

```
headline-driven        spend 900k removes 820k
largest benefit first  spend 850k removes 1960k
benefit per dollar     spend 860k removes 2010k
best possible          spend 860k removes 2010k
   EDR on servers, phish-resistant MFA, immutable backups, secrets scanning in CI
```
*Real output. Headline-driven funding spends the whole budget and removes the least; ranking by benefit per dollar matches the best combination here.*

**Animation: Same budget, four ways to choose (USD thousands)**
1. Expected loss removed per year. Headline-driven funding (DLP suite plus EDR) removes 820k; the others remove 1,960k to 2,010k.
2. Money spent: 900k, 850k, 860k, 860k. The worst choice spends the most. Spending everything is not the goal; removing loss is.

**Predict:** Suppose the MFA estimate was too optimistic and it really removes 305k, not 610k. Does the funded set change?

*Answer:* No. Re-running the script with 305k gives the same four options (EDR on servers, phishing-resistant MFA, immutable backups, secrets scanning), now removing 1,705k instead of 2,010k; benefit per dollar still matches the best combination. A decision that survives a halving of its most uncertain input is **robust**, which is worth telling the board. When a decision flips with small changes in an estimate, spend effort on improving that estimate before committing.

Real portfolios add constraints the script ignores:

- **Obligations** (a contractual audit, a legal requirement) are funded first, whatever their ratio.
- **Dependencies** (lesson 4) mean some high-ratio items cannot start until a low-ratio foundation is done.
- **Uncertainty**: use ranges and Monte Carlo (recall the risk course) instead of single numbers.

Then **say no in writing**. Every unfunded risk goes back to its owner with the estimate, the option you could not fund, and a request to accept it with an expiry date (recall risk treatment and exceptions). A clear "not funded" list protects the organisation and you: the decision is visible and owned.

> **key:** Rank by expected loss removed per dollar, check combinations when options are few, fund obligations and foundations first, test whether the decision survives changes to the shakiest estimate, and hand every unfunded risk back to its owner in writing.

**Quiz:** Why does the 'largest benefit first' rule remove less loss than 'benefit per dollar' in the script?
A. It always picks the cheapest option first
B. It cannot handle more than four options
C. It ignores costs, so an expensive option (the 450k MDR service) uses budget that could fund cheaper options with more total benefit
D. It double counts the backup option

*Answer:* C. It ignores costs, so an expensive option (the 450k MDR service) uses budget that could fund cheaper options with more total benefit. Picking by size alone spends 450k on the MDR service, which then blocks EDR. Dividing by cost favours the options that remove the most loss for each dollar, here leaving room for EDR.

**Quiz:** An option removes little expected loss per dollar but is required by a signed customer contract. What should happen?
A. Fund it as an obligation, and record why it sits outside the ranking
B. Drop it; ratios decide everything
C. Hide it in another line
D. Ask the customer to remove the clause before deciding

*Answer:* A. Fund it as an obligation, and record why it sits outside the ranking. Obligations are funded regardless of ratio, and the reason is recorded so the portfolio stays explainable. The ranking applies to discretionary spending.

## Lesson 7: Vendors and tools: buy, build, consolidate and plan the exit

Security teams accumulate tools: one bought after an incident, one that came with a bundle, one a previous leader liked. Each costs licences, people's time and an integration to maintain. **Tool rationalisation** means checking which capabilities you need, which tool provides each one, and retiring tools that add nothing unique.

Tiny example: five tools cost 1,110k a year. The script asks two questions per tool: what would we lose if it went, and can we remove the most expensive tools one by one without losing any capability?

```
# Which tool covers which capability, and what each costs (USD k/year).
tools = {
    "EDR A":        (300, {"endpoint detect", "host isolation", "threat intel"}),
    "SIEM B":       (420, {"log search", "detection rules", "threat intel"}),
    "Email gw C":   (90,  {"phish filter", "url rewrite"}),
    "XDR add-on D": (180, {"endpoint detect", "detection rules", "log search"}),
    "Intel feed E": (120, {"threat intel"}),
}
needed = set().union(*(caps for _, caps in tools.values()))

for name, (cost, caps) in tools.items():
    others = set().union(*(c for n, (_, c) in tools.items() if n != name))
    unique = caps - others          # what we lose if this tool goes
    print(f"{name:<13} {cost:>4}k  unique: {sorted(unique) or 'none'}")

# Remove tools that add nothing unique, one at a time, re-checking each time
keep = dict(tools)
for name in sorted(tools, key=lambda n: -tools[n][0]):
    rest = set().union(*(c for n, (_, c) in keep.items() if n != name))
    if rest >= needed:
        del keep[name]
        print(f"retire {name}: saves {tools[name][0]}k, coverage intact")
print("keep:", ", ".join(keep), f"total {sum(c for c, _ in keep.values())}k")
```
*Tools, their capabilities and costs are invented. XDR (extended detection and response) joins endpoint, email, identity and cloud signals in one platform. The retirement loop tries the most expensive tool first and re-checks coverage after each removal.*

```
EDR A          300k  unique: ['host isolation']
SIEM B         420k  unique: none
Email gw C      90k  unique: ['phish filter', 'url rewrite']
XDR add-on D   180k  unique: none
Intel feed E   120k  unique: none
retire SIEM B: saves 420k, coverage intact
retire Intel feed E: saves 120k, coverage intact
keep: EDR A, Email gw C, XDR add-on D total 570k
```
*Real output. On paper, retiring the SIEM and the intel feed saves 540k with coverage intact. The next block explains why 'on paper' matters.*

**Animation: Which tool covers which capability (1 = covers)**
1. Every 1 is a capability a tool claims. Columns with several 1s are overlaps; a column with a single 1 is a capability only that tool provides.
2. Unique capabilities: host isolation (only EDR A), phishing filter and URL rewriting (only the email gateway). Those tools cannot go without a replacement.
3. Retiring SIEM B and the intel feed (masked) leaves every column with at least one 1. That is the paper answer; depth, retention and integrations still have to be checked.

> **warn:** A capability label is not a capability. "Log search" in a SIEM with a year of retention and in an XDR add-on with 30 days are different things for an investigation that looks back three months (recall dwell time in *Preparation*). Before retiring a tool: compare depth and retention, count integrations and detections built on it, check the contract's end date, and run both in parallel for a period.

**Buy, build or outsource?**

- **Buy** a product when the capability is common (endpoint detection, email filtering) and vendors improve it faster than you could.
- **Build** only where your environment is unusual or the capability is part of what makes your product trustworthy, and budget for maintaining it.
- **Outsource** operations to a managed provider. An **MSSP** (managed security service provider) runs security tools or monitoring for you; **MDR** (managed detection and response) is a service that watches your telemetry and responds to threats, often around the clock. Lesson 10 shows why 24x7 coverage is expensive to staff yourself, which is the usual reason to buy MDR for nights.

**Concentration risk** applies to your vendors too (recall CrowdStrike in July 2024, from the risk and incident response courses). Consolidating onto one platform saves money and integration work but makes one vendor's failure everyone's failure. CrowdStrike's root cause analysis committed to staged deployment of its content updates, with canary testing and wider rings, and to giving customers control over when such content is deployed ([RCA](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)).

Questions to ask any vendor with kernel, admin or production access: Do updates roll out in stages? Can we control timing? How do you roll back? What happens to us if your cloud is down? What does the contract say about breach notice and exit, and how would we move our data and detections out?

> **key:** Retire tools that add nothing unique, but only after checking depth, retention and what was built on them. Buy common capabilities, build only where you are different, outsource what you cannot staff, and treat every critical vendor as a concentration risk with an exit plan.

**Quiz:** The script says retiring SIEM B keeps 'log search' covered by XDR add-on D. What should you check before signing the retirement?
A. Nothing; the script proved coverage
B. Only whether the SIEM vendor offers a discount to stay
C. Whether the XDR add-on has the same logo colour
D. Retention, query depth, data sources and the detections and investigations built on SIEM B, ideally by running both in parallel for a period

*Answer:* D. Retention, query depth, data sources and the detections and investigations built on SIEM B, ideally by running both in parallel for a period. The script compares labels. Real coverage depends on what data is kept, for how long, and what has been built on top; a parallel run shows whether investigations still work.

**Quiz:** A team wants to consolidate endpoint, email and identity security onto one vendor's platform. Which risk grows most?
A. Licence cost
B. Concentration risk: one vendor failure or bad update now affects several layers at once
C. The number of consoles analysts use
D. Alert volume from duplicate tools

*Answer:* B. Concentration risk: one vendor failure or bad update now affects several layers at once. Consolidation usually lowers cost and console count. The risk that grows is concentration: layers that were independent now share a single point of failure, which defence in depth tries to avoid.

## Lesson 8: Metrics that drive decisions, and how targets corrupt them

Two dashboards. One says "1.2 million threats blocked, 40,000 scans run". The other says "phishing-resistant MFA on 85% of admin accounts (target 100% by Q2); restore of the order system took 31 hours in the last test (target 8)". Only the second tells a leader what to decide.

NIST SP 800-55 Volume 1 (December 2024), the US measurement guide for information security, defines **metrics** as "measures and assessment results designed to track progress, facilitate decision-making, and improve performance with respect to a set target". It sorts measures into four types:

- **Implementation**: progress of specific controls, usually a percentage. Example from NIST: the percentage of systems with password policies configured as required.
- **Effectiveness**: how well controls work and whether they meet the desired outcomes (did the restore succeed within target?).
- **Efficiency**: timeliness, how fast controls give feedback and issues are addressed (median days to fix a critical finding).
- **Impact**: the effect on the mission, such as costs from security events, fines, cost-effectiveness of controls. NIST notes these "are sought by executives".

Two more terms. A **KPI** (key performance indicator) shows how well a process performs against a target. A **KRI** (key risk indicator) is a signal that a risk is rising towards the organisation's appetite, for example the number of internet-facing systems with a known exploited vulnerability. And recall from the appsec course: show MTTR next to open age, because closed findings alone hide the oldest problems.

**Goodhart's law.** Marilyn Strathern, a Cambridge social anthropologist writing about university audits, put it in 1997: "When a measure becomes a target, it ceases to be a good measure." Strathern notes that the educationalist K. Hoskin calls this 'Goodhart's law', after the British economist Charles Goodhart's observation about instruments of monetary control ([Strathern 1997, copy](https://www.gwern.net/doc/statistics/decision/1997-strathern.pdf)).

In security: if bonuses depend on "share of critical findings fixed within 15 days", the cheapest way to improve the number is to re-rate slow criticals as highs. The script shows two quarters with identical fix times.

```
from statistics import median

# (initial severity, final severity, days to fix) for one quarter's findings
q1 = [("crit", "crit", d) for d in (5, 9, 12, 20, 31, 44)]
# Q2: the SLA % became a bonus target. Slow criticals got "re-rated" to high.
# Same fix times as Q1; only the labels changed.
q2 = ([("crit", "crit", d) for d in (5, 9, 12)] +
      [("crit", "high", d) for d in (20, 31, 44)])

def report(name, rows):
    crit = [d for first, final, d in rows if final == "crit"]
    in_sla = sum(d <= 15 for d in crit) / len(crit)
    downgraded = sum(first != final for first, final, _ in rows)
    reported_crit = [d for first, _, d in rows if first == "crit"]
    print(f"{name}: critical fixed in 15 days {in_sla:.0%} | "
          f"downgraded {downgraded} | median days, all found as "
          f"critical {median(reported_crit)}")

report("Q1", q1)
report("Q2", q2)
```
*Two quarters of invented findings. In Q2 the SLA percentage became a bonus target; three slow criticals were re-rated as high.*

```
Q1: critical fixed in 15 days 50% | downgraded 0 | median days, all found as critical 16.0
Q2: critical fixed in 15 days 100% | downgraded 3 | median days, all found as critical 16.0
```
*Real output. The headline doubles while nothing about fix times changed; the downgrade count and the median over everything first reported as critical expose it.*

**Animation: The headline metric, then the paired metrics (%, count, days)**
1. Headline only: critical findings fixed within 15 days went from 50% to 100%. It looks like a great quarter.
2. Paired view: three downgrades in Q2, none in Q1, and the median fix time for everything first reported as critical is 16 days in both quarters. Nothing improved except the label.

**A real case: Maersk before NotPetya.** Andy Greenberg, a senior writer at Wired magazine, reports in a 2018 investigation, from Maersk staff many of whom spoke anonymously, that in 2016 a group of IT executives pushed for a redesign of Maersk's network, warning about patching, outdated operating systems and above all insufficient network segmentation. The revamp "was green-lit and budgeted. But its success was never made a so-called key performance indicator for Maersk's most senior IT overseers, so implementing it wouldn't contribute to their bonuses. They never carried the security makeover forward." A year later NotPetya spread across exactly that flat network ([Wired](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)).

Goodhart's law cuts both ways: what is rewarded gets gamed, and what is not measured or rewarded loses to whatever is.

> **key:** Choose a few metrics that map to decisions: implementation for rollout, effectiveness and efficiency for whether controls work, impact for executives. Pair each target with a metric that would reveal gaming, measure what is still open, and make the things that matter part of how leaders are judged.

**Quiz:** Which is an effectiveness measure in NIST SP 800-55's sense?
A. Percentage of servers with the EDR agent installed
B. Number of phishing simulations sent
C. Share of quarterly restore tests that brought the system back within its target time
D. Licence spend per employee

*Answer:* C. Share of quarterly restore tests that brought the system back within its target time. Effectiveness asks whether a control achieves its outcome. Agent installation is an implementation measure, simulations sent is activity, and spend per employee is closer to an impact or cost figure.

**Quiz:** In the script's Q2, which pair of numbers reveals that the SLA headline was gamed?
A. SLA 100% and total findings
B. Three downgrades and an unchanged 16-day median over everything first reported as critical
C. SLA 50% in Q1 and 100% in Q2
D. The number of critical findings in Q2

*Answer:* B. Three downgrades and an unchanged 16-day median over everything first reported as critical. The downgrade count shows labels changed, and the median computed on the original severity shows the work did not get faster. Comparing the two SLA figures is exactly what the gaming fools.

## Lesson 9: Reporting to the board: oversight duties and the annual cycle

Recall from the risk course: the board (the governing body) is ultimately accountable and sets risk appetite; internal audit gives it independent assurance. The CISO's job is to make sure the board can actually exercise that oversight: that directors know the main risks, how they are trending, what management is doing, and which decisions are theirs.

This is no longer only good practice. Two rule sets spell out what boards and management must do and say, and they are the skeleton of a board reporting cycle.

**SEC Regulation S-K Item 106(c)** (the US Securities and Exchange Commission's July 2023 rule, recalled from the risk course) requires a listed company's annual report to describe:

- the board's oversight of risks from cybersecurity threats, any committee responsible, and "the processes by which the board or such committee is informed about such risks";
- management's role: which positions or committees assess and manage the risks, "the relevant expertise of such persons", how they are informed about prevention, detection, mitigation and remediation of incidents, and whether they report to the board.

The SEC had proposed also requiring disclosure of directors' own cybersecurity expertise (a new Item 407(j)) and did not adopt it ([final rule](https://www.govinfo.gov/content/pkg/FR-2023-08-04/pdf/2023-16194.pdf)). Your board pack is now evidence for what the company says in that annual report.

**NYDFS Part 500**, as amended in November 2023, is more specific for New York financial companies. Section 500.4(b): the CISO "shall report in writing at least annually" to the senior governing body on the cybersecurity programme, including, to the extent applicable: the confidentiality of nonpublic information and integrity and security of systems; policies and procedures; material cybersecurity risks; overall effectiveness of the programme; material cybersecurity events in the period; and plans for remediating material inadequacies. Section 500.4(c) adds timely reports on material issues such as significant events.

Section 500.4(d) gives the board duties of its own: have sufficient understanding to exercise oversight (advisors allowed), require management to develop and maintain the programme, regularly receive and review management reports, and confirm that management has allocated sufficient resources ([amendment text](https://www.dfs.ny.gov/system/files/documents/2023/10/rf_fs_2amend23NYCRR500_text_20231101.pdf)).

Guidance for directors points the same way. In 2021 the World Economic Forum, with the consultancy PwC and building on guidance from the US National Association of Corporate Directors (NACD) and the Internet Security Alliance, published six principles for board governance of cyber risk: cybersecurity is a strategic business enabler; understand its economic drivers and impact; align cyber-risk management with business needs; ensure organisational design supports cybersecurity; incorporate cybersecurity expertise into board governance; encourage systemic resilience and collaboration.

On expertise, it suggests companies "consider whether the board would be better served by increasing the entire board's understanding of cyber risk, rather than relying on a single member". Recall also the risk course: the board needs few risks, in business terms, with trends and decisions, not activity counts.

**Animation: One year of board reporting (a typical cycle)**
1. Quarterly: the CISO reports top risks against appetite, programme progress and metrics to the executives, then to the audit committee (or a risk or technology committee).
2. Independent assurance: internal audit tests selected controls and reports directly to the audit committee, not through the CISO (recall the Three Lines Model).
3. Material issues do not wait for the quarter: a significant incident or programme change goes to the committee promptly (NYDFS 500.4(c) requires timely reports).
4. Annually: a written report on the whole programme to the full board (NYDFS 500.4(b)), and decisions only the board can take: risk appetite, major investments.
5. The board's own duties close the loop: understand enough to oversee, require a programme, review reports, confirm resources are sufficient (NYDFS 500.4(d)).

What a board pack contains, assembled from these sources:

1. **Top risks** (three to five) against appetite, each with a trend and an owner.
2. **Programme progress** against the roadmap: what finished, what slipped and why.
3. **A few metrics** of effectiveness and impact (lesson 8), with targets.
4. **Incidents and near misses**: what happened, impact, what changed.
5. **Independent assurance**: internal audit or third-party results, including what failed.
6. **Decisions requested**, as options with costs.

Two public examples of cadence: Equifax's CEO told the Senate in 2019 that the board was regularly updated by the CISO and that the CISO had built a "Board Cyber Audit Framework" of programmatic and operational metrics; Microsoft's SFI report (September 2024) says its senior leadership team reviews SFI progress weekly and the board is updated quarterly. How to write the slides themselves is a lesson in the course *Writing and influence for security work*.

> **warn:** A board is not an operations audience. Pages of vulnerability counts, tool names or "attacks blocked" give directors nothing to oversee and can later read as a CISO who never explained the real risk. Equally, never let the pack say something rosier than the internal record (lesson 15).

**Quiz:** Under NYDFS 500.4(b), which item must the CISO's annual written report cover, to the extent applicable?
A. Plans for remediating material inadequacies
B. Each employee's training score
C. The vendor list with prices
D. Every alert from the year

*Answer:* A. Plans for remediating material inadequacies. The section lists confidentiality and integrity, policies, material risks, overall effectiveness, material events and plans for remediating material inadequacies. Operational detail is not required and rarely helps oversight.

**Quiz:** A director asks for 'the number of attacks blocked each month'. What is the most useful response?
A. Provide it; directors decide what they need
B. Refuse, as it is confidential
C. Provide it with a larger number to reassure them
D. Explain that it measures traffic rather than risk, and offer measures tied to the top risks and their targets, such as restore time against target

*Answer:* D. Explain that it measures traffic rather than risk, and offer measures tied to the top risks and their targets, such as restore time against target. Blocked-attack counts rise with traffic and say nothing about exposure. Directors need effectiveness and impact measures tied to the risks they oversee; explaining why respects their question.

## Lesson 10: Designing the team: functions, coverage and where people sit

A security team is a set of functions, not a set of job titles. Typical ones:

- **Governance, risk and compliance** (GRC): risk register, policies, audits, customer assurance.
- **Security operations**: detection, triage, incident response.
- **Product or application security**: the secure SDLC from the appsec course.
- **Cloud and infrastructure security**, and **identity and access**.
- **Architecture and engineering**: standards, paved roads, automation.

The NICE Framework (from NICE, the National Initiative for Cybersecurity Education, led by NIST) gives a shared vocabulary for this work. It now has five work role categories: Oversight and Governance (OG), Design and Development (DD), Implementation and Operation (IO), Protection and Defense (PD) and Investigation (IN). Its Executive Cybersecurity Leadership role is "responsible for establishing vision and direction for an organization's cybersecurity operations and resources" ([NICCS](https://niccs.cisa.gov/tools/nice-framework)).

**Where people sit** is a design choice:

- **Centralised**: one security team serves everyone. Consistent and easy to manage; becomes a queue as the company grows.
- **Embedded**: security engineers sit inside product or business units. Close to the work; standards drift apart.
- **Hub and spoke** (federated): a central team owns standards, shared tools and risk reporting; embedded people or champions (recall the appsec course) do the work locally.

Microsoft's SFI is a large hub and spoke. Its September 2024 report describes Deputy CISOs "aligned to foundational security functions and all engineering divisions"; each "represents and is accountable for a security domain", either an engineering division they report into or a foundational function reporting to the CISO. Together with the CISO they form a Cybersecurity Governance Council that reports on cyber risk to the CISO, who reports to the senior leadership team and the board.

**Animation: Centralised, then hub and spoke**
1. Centralised: every product team sends requests to one security team. Fine at 50 engineers; at 500 the central team is a queue.
2. Hub and spoke: each division gets an embedded security lead (a deputy CISO in Microsoft's model) who does the work locally and follows central standards and tools.
3. The hub keeps what must be shared: risk reporting (GRC), detection and response across the estate, and the paved roads. The spokes keep context.

**Coverage arithmetic.** "24x7 monitoring" sounds like one job. It is not. A year has 8,760 hours; one analyst works far fewer once leave, holidays, sickness and training are taken out. **FTE** (full-time equivalent) is the unit: one person working full time.

```
import math

HOURS_PER_YEAR = 24 * 365             # one seat, staffed around the clock
# Assumptions (yours will differ): 40-hour weeks, 25 days leave,
# 8 public holidays, 5 sick days, 10 days training. 8-hour days.
worked = 52 * 40 - (25 + 8 + 5 + 10) * 8
print(f"hours one analyst actually works per year: {worked}")

per_seat = HOURS_PER_YEAR / worked
print(f"people needed to keep ONE seat filled 24x7: {per_seat:.2f}")

for seats in (1, 2, 3):
    print(f"{seats} seat(s) 24x7 = {math.ceil(seats * per_seat)} analysts")

# Business hours only (Mon-Fri 08:00-18:00) for comparison
bh = 5 * 10 * 52 - 8 * 10              # minus 8 weekday holidays
print(f"business hours, 1 seat: {bh / worked:.2f} analysts")
```
*How many people a round-the-clock seat needs. The leave, holiday, sickness and training assumptions are examples; use your own.*

```
hours one analyst actually works per year: 1696
people needed to keep ONE seat filled 24x7: 5.17
1 seat(s) 24x7 = 6 analysts
2 seat(s) 24x7 = 11 analysts
3 seat(s) 24x7 = 16 analysts
business hours, 1 seat: 1.49 analysts
```
*Real output. One seat staffed 24x7 needs about 5.2 FTE, so 6 people; two seats need 11. Business hours need about 1.5.*

That arithmetic is why many mid-sized organisations buy an MDR service (lesson 7) for nights and weekends and staff business hours themselves, and why on-call rotations need enough people that nobody is paged every week. Recall the IR course: the incident commander should not also be the person debugging, so a serious incident needs several people at once, not one heroic analyst.

> **warn:** Single points of failure apply to people. If one engineer is the only person who understands the detection pipeline or the privileged access management (PAM) vault that holds admin passwords, the programme fails when they go on leave or resign. Recall from the appsec course how Equifax's patch alert went to a mailing list for roles that had no named owner. Pair people, document runbooks, rotate duties.

**Quiz:** Why does one 24x7 seat need about 5 people rather than 168 / 40 = 4.2?
A. Because night shifts are shorter by law
B. Because MDR vendors require it
C. Because each analyst actually works fewer than 52 x 40 hours once leave, holidays, sickness and training are removed
D. Because the script rounds up twice

*Answer:* C. Because each analyst actually works fewer than 52 x 40 hours once leave, holidays, sickness and training are removed. 168 / 40 assumes every person works every week of the year. With 48 days away (in the example), one person works 1,696 hours, so 8,760 / 1,696 = 5.17, rounded up to 6 people.

**Quiz:** A 2,000-engineer company has a 12-person central security team with a six-week review queue. Which structure change most directly addresses this?
A. Hub and spoke: embedded security leads or champions in product groups, with central standards and tools
B. Hire 12 more central reviewers
C. Stop doing reviews
D. Move the CISO under the CFO

*Answer:* A. Hub and spoke: embedded security leads or champions in product groups, with central standards and tools. The queue exists because all work flows through one team. Embedding people in product groups moves routine work closer to the teams while the hub keeps standards and shared risk reporting; doubling the queue's staff helps less as the company grows.

## Lesson 11: Hiring and keeping people: what predicts performance

Your budget has two new SecOps roles. Who do you hire, and how do you keep them?

Start with the market, from public data with its limits. The US Bureau of Labor Statistics (BLS) reports a median annual wage of USD 129,180 for **information security analysts** in May 2025, about 192,900 such jobs in 2025, and projected employment growth of 21% from 2025 to 2035 ([BLS](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm)). Caveats: it is US data for one occupation definition (not managers or CISOs), and a national median hides large differences by city, sector and seniority.

ISC2, the membership body behind the CISSP (Certified Information Systems Security Professional) certification, surveyed 16,029 practitioners and decision makers for its 2025 workforce study. It did not include a workforce gap estimate this year, pointing to skills shortages rather than headcount; 59% reported critical or significant skills needs, with AI (41%) and cloud security (36%) at the top. 48% reported feeling exhausted from trying to stay current and 47% often felt overwhelmed by their workload ([ISC2, December 2025](https://www.isc2.org/Insights/2025/12/2025-ISC2-Cybersecurity-Workforce-Study)). As with any member survey, treat the percentages as indications, not measurements of the whole field.

**What predicts job performance?** Industrial psychologists measure a selection method's **validity**: the correlation between candidates' scores and their later job performance (1 would be perfect prediction, 0 none). In 2022 Paul Sackett, an industrial-organisational psychologist at the University of Minnesota, and colleagues re-analysed decades of studies in the *Journal of Applied Psychology* and found earlier estimates had been inflated by over-corrections; mean validities fell by 0.10 to 0.20, and **structured interviews** came out on top ([Sackett et al., copy](https://www.gwern.net/doc/statistics/meta-analysis/2021-sackett.pdf)).

A **structured interview** asks every candidate the same job-related questions and scores answers against anchored rating scales. A **work sample** asks the candidate to do a small piece of the real job.

**Animation: Validity of selection methods (Sackett et al. 2022)**
1. Mean operational validity from the 2022 re-analysis: structured interviews 0.42, job knowledge tests 0.40, work samples 0.33, cognitive ability tests 0.31.
2. Two common habits score poorly: unstructured 'chat' interviews 0.19 and years of job experience 0.07. A hard '10 years required' filter screens on the weakest predictor.

Turning that into a hiring loop:

- Write the role from the work (NICE tasks help) rather than copying a list of years and certificates.
- Use a **work sample** that matches the job: triage a set of alerts, review a small design, write a short risk note.
- Run a **structured interview** with the same questions and anchored scores, scored independently before any debrief so one confident voice cannot anchor everyone.
- Large disagreements are information: discuss the evidence, not the impressions.

Caveat: these validities are averages across many occupations, not a security-specific study; they tell you which methods tend to work, not how to score a particular candidate.

```
from statistics import mean

# Same questions, same anchored 1-4 scale, scored independently
# before the debrief (so the loudest interviewer cannot anchor others).
WEIGHTS = {"triage exercise": 0.4, "explain a past incident": 0.3,
           "write a risk note": 0.3}
scores = {
    "cand-17": {"triage exercise": [4, 3, 4],
                "explain a past incident": [3, 3, 2],
                "write a risk note": [2, 4, 1]},
    "cand-22": {"triage exercise": [3, 3, 3],
                "explain a past incident": [4, 4, 3],
                "write a risk note": [3, 3, 3]},
}
for cand, qs in scores.items():
    total = sum(WEIGHTS[q] * mean(s) for q, s in qs.items())
    flags = [q for q, s in qs.items() if max(s) - min(s) >= 2]
    note = f"; discuss: {', '.join(flags)}" if flags else ""
    print(f"{cand}: weighted score {total:.2f} / 4{note}")
```
*Combining independent structured-interview scores (1 to 4, anchored). Candidates, weights and scores are invented.*

```
cand-17: weighted score 2.97 / 4; discuss: write a risk note
cand-22: weighted score 3.20 / 4
```
*Real output. cand-17's 'risk note' scores range from 1 to 4: interviewers saw different things, so the panel looks at the written note together before deciding.*

**Keeping people.** In the same ISC2 study, 75% expected to stay with their employer for the next 12 months, falling to 66% over two years, and 31% named opportunities for career growth, advancement and unplanned rewards as important drivers of engagement. What leaders control: a career ladder with a senior individual-contributor track (not only management), fair on-call load (lesson 10), time to learn, and removing toil through automation. Burnout is a risk to the programme like any other single point of failure.

> **key:** Hire with work samples and structured, independently scored interviews; do not filter on years of experience or credentials the job does not need. Keep people with growth paths, sustainable on-call and time to learn.

**Quiz:** According to Sackett et al. (2022), which method had the highest mean validity?
A. Years of job experience
B. Structured interviews
C. Unstructured interviews
D. Cognitive ability tests

*Answer:* B. Structured interviews. Structured interviews (0.42) ranked first; cognitive ability tests (0.31) were lower than earlier estimates suggested; unstructured interviews (0.19) and years of experience (0.07) were weak.

**Quiz:** Why should interviewers record scores before the debrief?
A. To save time
B. Because it is required by law
C. So that the hiring manager can overrule the panel
D. So that the first or most senior opinion cannot anchor the others, keeping each score an independent piece of evidence

*Answer:* D. So that the first or most senior opinion cannot anchor the others, keeping each score an independent piece of evidence. Independent scores are separate measurements; discussing first turns them into one measurement repeated. Disagreements then surface as evidence to examine.

## Lesson 12: The operating model: decision rights, incentives and culture

An **operating model** describes how security work is requested, decided, done and checked across the company. Without one, every team negotiates from scratch and the loudest request wins.

Its parts:

- **Decision rights**: who decides what (below).
- **Intake and service levels**: how teams ask for a design review or a vendor assessment, and how fast they get an answer.
- **Standards and paved roads**: a *paved road* is the default, pre-approved way to do something common (a service template with logging, SSO and secrets handling built in). Teams that use it need no review; teams that leave it get one. Recall *Secure by Design* from the appsec course.
- **Exceptions**: recall risk acceptance with an owner and an expiry.
- **Cadence**: weekly operations reviews, monthly risk forums, quarterly board reports (lesson 9).

**Decision rights** are often written as a **RACI** chart. RACI stands for the four roles a person can have in an activity: **R**esponsible (does the work), **A**ccountable (owns the outcome and makes the final decision; exactly one per activity), **C**onsulted (gives input before) and **I**nformed (told after). The rule of one A matters: if two people are accountable, each can assume the other decided.

The matrix shows a typical chart for five activities. Values: 4 = Accountable, 3 = Responsible, 2 = Consulted, 1 = Informed, 0 = not involved. Your company's chart will differ; what matters is that it exists and that people know it.

**Animation: A RACI chart as numbers (4 A, 3 R, 2 C, 1 I)**
1. Each row is an activity, each column a role. Darker means more ownership. Exactly one 4 (Accountable) per row.
2. Accepting a high risk: the business owner is accountable; the CISO is consulted and the board committee informed. Security advises; it does not own the business's risk.
3. Setting the MFA standard and declaring a major incident: here the CISO is accountable. Standards and the security response are the security function's own decisions.
4. Read down a column to see a role's load: the CISO column is Consulted or Accountable on every row, which is why intake processes and delegation matter.

**Incentives** decide what actually happens (recall Maersk in lesson 8). Two companies changed them after failures:

- **Equifax**: its CEO told the Senate in March 2019 that in 2018 it "implemented a company-wide security goal in our annual bonus for the 3,900 bonus eligible employees across the company" ([testimony](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Begor%20Testimony.pdf)).
- **Microsoft**: Nadella's May 2024 memo said part of the senior leadership team's compensation would depend on security progress; the September 2024 SFI report says security became a "Core Priority" in performance reviews for all employees from fiscal year 2025 ([SFI report](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/SFI_September_2024_progress_report.pdf)).

Lesson 8's warning applies: tie rewards to outcomes that are hard to game, and pair them with measures that would reveal gaming.

**Culture** is what people do when a security cost meets a business priority and nobody is watching. The CSRB, reviewing the 2023 Exchange Online intrusion by Storm-0558 (a China-linked espionage group) at Microsoft, concluded that "Microsoft's security culture was inadequate and requires an overhaul" and saw "a corporate culture that deprioritized both enterprise security investments and rigorous risk management". It recommended that Microsoft's leadership consider directing teams "to deprioritize feature developments across the company's cloud infrastructure and product suite until substantial security improvements have been made" ([CSRB, March 2024](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)). The board's members were dismissed by the Department of Homeland Security in January 2025 ([Security Magazine](https://www.securitymagazine.com/articles/101326-trump-administration-dismisses-cyber-safety-review-board-csrb)), but the report stands as a public record of how culture is judged: by the trade-offs leaders make with resources.

> **key:** Write down who decides (one Accountable per activity), make the secure way the easy way, give teams a clear intake with service levels, and align incentives with security outcomes. Culture shows in which priority wins when they conflict.

**Quiz:** Why does a RACI chart allow exactly one Accountable per activity?
A. Because with two, each can assume the other decided, and the decision ends up owned by nobody
B. To limit meeting sizes
C. Because auditors require a single signature
D. Because Responsible and Accountable must be the same person

*Answer:* A. Because with two, each can assume the other decided, and the decision ends up owned by nobody. One A means one owner of the outcome and the final call. Responsible can be several people, and R and A are often different people.

**Quiz:** Which incentive design is most likely to be gamed?
A. Security as one dimension of performance reviews judged on evidence of outcomes
B. Executive compensation tied to milestones of a public plan with independent progress reports
C. A bonus tied to a single headline number such as 'share of criticals fixed in 15 days', with no paired measures
D. Recognition for teams that report their own security bugs

*Answer:* C. A bonus tied to a single headline number such as 'share of criticals fixed in 15 days', with no paired measures. A single, easily relabelled number invites Goodhart effects (lesson 8). The other designs use several measures, independent checking, or reward honesty, which are harder to game.

## Lesson 13: Leading through a major incident: the executive layer

Recall from the IR course: an **incident commander** (IC) runs the technical response, holds the picture and assigns work, and should not also be the person typing commands. In a major incident there is a second layer above the IC: an **executive crisis team** (typically CEO, CISO, general counsel, CFO, communications and the heads of affected operations). It takes the decisions only executives can take:

- Shut down or isolate parts of the business, accepting lost revenue.
- Pay or refuse a ransom (recall the ransomware response lesson: sanctions, law enforcement).
- Approve spending without normal procurement (responders, hardware, hotels).
- Decide what to tell customers, regulators and markets, and when (lesson 14).
- Keep the business running by other means while systems are down.

The CISO is the bridge: translating technical status into options with consequences, and executive decisions back into priorities for the IC.

**Change Healthcare, February 2024.** UnitedHealth Group's CEO, Andrew Witty, told the US Senate Finance Committee that on 12 February criminals "used compromised credentials to remotely access a Change Healthcare Citrix portal", which "did not have multi-factor authentication"; ransomware was deployed nine days later, on 21 February. The company "immediately severed connectivity with Change's data centers", and by that afternoon experts from Google, Microsoft, Cisco, Amazon and others were on the way to its command centre. The team replaced thousands of laptops, rotated credentials and rebuilt the data centre network and core services "in just weeks".

Witty also said: "As chief executive officer, the decision to pay a ransom was mine." Restoration was prioritised on what mattered most for access to care: pharmacy, provider payments and claims. By 26 April UnitedHealth had advanced more than USD 6.5 billion in accelerated payments and no-interest loans to providers ([testimony, 1 May 2024](https://www.finance.senate.gov/imo/media/doc/0501_witty_testimony.pdf)).

**Animation: Change Healthcare 2024, days from 12 February (simplified)**
1. Day 0 to 9: the attacker logs in to a Citrix portal without MFA, moves laterally and takes data, unseen. Ransomware runs on day 9 (21 February).
2. Day 9: an executive decision to sever connectivity to the data centres, accepting that Change's services stop. Outside experts are on their way the same afternoon.
3. While systems are rebuilt (the end of the bar is approximate: 'just weeks'), the business keeps providers paid another way: accelerated payments and loans, over USD 6.5 billion by 26 April (day 74).
4. Day 79 (1 May): the CEO testifies to the Senate and states the ransom decision was his. Accountability for the hardest call sat at the top.

**Maersk and NotPetya, June 2017.** Wired's reconstruction describes Maersk IT staff taking more than two hours to disconnect the company's global network on 27 June. A recovery centre in Maidenhead, England, was run with the consultancy Deloitte, with as many as 200 Deloitte staff alongside up to 400 Maersk personnel. The team found backups of almost all servers but none of the domain controllers (the servers holding Active Directory); the one usable copy came from a controller in Ghana that a power cut had knocked offline before the attack. Staff kept shipping moving with paper, personal email, WhatsApp and spreadsheets.

Maersk's chair, Jim Hagemann Snabe, later said at the World Economic Forum in Davos that it took ten days to rebuild 4,000 servers and 45,000 PCs (Wired notes full recovery took close to two months), that shipping volume fell only about 20%, and that the attack cost USD 250 to 300 million. Maersk also reimbursed many customers for rerouting or storing stranded cargo.

**Predict:** Maersk had backups of almost every server, but none of its domain controllers, because each controller replicated to the others and that was assumed to be enough. What general lesson should a security leader take into business continuity planning?

*Answer:* Replication is not a backup: it copies a destructive change to every copy at machine speed. Every system the rest depends on (identity above all) needs an offline or immutable backup, and the *restore order* must be tested, not just the backups' existence. Maersk was saved by an accident, a controller that happened to be offline. Recall the IR course's eradication and recovery lesson: credentials and the identity system (krbtgt included) are rebuilt before everything that depends on them. The course *Resilience, business continuity and disaster recovery* goes deeper.

Habits that make executive decisions better under uncertainty:

- **Decide with what you know, and say so**: record the decision, the assumptions and a time to revisit it in a **decision log** (a dated list of who decided what, on what information).
- **Pre-agree the hard calls** in the IR plan: who may disconnect the network, who may engage a negotiator, who decides on disclosure.
- **Separate tracks**: the IC runs the response; the executive team runs the business and external communication; the CISO connects them on a fixed cadence (for example every four hours).
- **Protect the responders**: shifts, food, sleep, someone to handle the executives' questions so the IC can work.

> **warn:** The commonest executive failure is not a wrong technical call; it is delay while waiting for certainty, or deciding in a side conversation that nobody records. Both later look like concealment (lessons 14 and 15). An imperfect decision, logged with its reasons, is defensible.

**Quiz:** Which decision belongs to the executive crisis team rather than the incident commander?
A. Which host to image first
B. Whether to take a revenue-generating platform offline for days to contain the attacker
C. Which detection rule to deploy
D. Which analyst writes the timeline

*Answer:* B. Whether to take a revenue-generating platform offline for days to contain the attacker. Shutting down revenue-generating systems trades business impact against containment, which needs executive authority. The other choices are operational and belong to the IC and the technical team.

**Quiz:** What is the main purpose of a decision log during a crisis?
A. To record who decided what, on what information and assumptions, so decisions can be revisited, handed over and later explained honestly
B. To slow decisions down
C. To replace the incident timeline
D. To meet a SOC 2 requirement

*Answer:* A. To record who decided what, on what information and assumptions, so decisions can be revisited, handed over and later explained honestly. A decision log makes uncertainty explicit and decisions reviewable. It is also the best defence against later claims that something was hidden, because it shows what was known at the time.

## Lesson 14: Regulators and disclosure: materiality, risk factors, certifications

Recall the SEC rules from the risk and IR courses: Form 8-K Item 1.05 requires disclosure of a material cybersecurity incident within four business days of determining it is material, and that determination must be made without unreasonable delay. This lesson is about the machinery behind those words, which the security leader helps run.

**Disclosure controls and procedures** are the company's processes for getting the right information to the people who decide what the company says publicly, in time. In practice, a disclosure committee (finance, legal, investor relations, the CISO) makes the materiality call, and the CISO's job is to bring facts fast: what systems, what data, how many people, what downtime, what is still unknown. **Material** means what a reasonable investor would consider important; it is a legal judgement, not a technical one.

**Sub-certifications.** Senior executives sign and certify a company's SEC filings, and they rely on internal sign-offs from the people who know each area. In SolarWinds, the court, summarising the SEC's allegations in a footnote, described the CISO as having "signed sub-certifications that were relied on by the senior executives responsible for signing and certifying the filings that contained the risk disclosures" ([opinion, July 2024](https://nysd.uscourts.gov/sites/default/files/2024-07/SolarWinds%20Opinion%20%28Dkt.%20125%29.pdf)). A sub-certification is a statement you can be asked to defend: sign only what your records support.

**Risk factors that pretend.** On 22 October 2024 the SEC settled with four companies that had been hit through the SolarWinds Orion compromise: Unisys (USD 4 million), Avaya (1 million), Check Point (995,000) and Mimecast (990,000). Per the SEC, Unisys "described its risks from cybersecurity events as hypothetical despite knowing that it had experienced two SolarWinds-related intrusions"; Avaya said the attacker accessed a "limited number" of email messages when it knew at least 145 files in its cloud file-sharing environment had also been accessed; Check Point described the intrusion and its risks in generic terms; Mimecast left out the nature of the stolen code and the number of encrypted credentials accessed ([SEC 2024-174](https://www.sec.gov/newsroom/press-releases/2024-174)). An SEC enforcement official put it plainly: "there is no exception for statements in risk-factor disclosures." 

Two commissioners, Hester Peirce and Mark Uyeda, dissented, calling it "the Commission playing Monday morning quarterback", and warned that companies might fill their disclosures with immaterial details for fear of being second-guessed ([statement](https://www.sec.gov/newsroom/speeches-statements/peirce-uyeda-statement-solarwinds-102224)).

**Where the SEC rules stand (November 2026).** The rules are in force. On 22 May 2025 banking and securities trade groups, including the American Bankers Association, petitioned the SEC to rescind Item 1.05 ([petition 4-856](https://www.sec.gov/rules-regulations/2025/05/joint-petition-rulemaking-amend-sec-cybersecurity-risk-management-strategy-governance-incident)); in January 2026 SEC Chairman Paul Atkins invited comments on reforming all of Regulation S-K ([statement](https://www.sec.gov/newsroom/speeches-statements/atkins-statement-reforming-regulation-s-k-011326)), and the same groups asked again for Item 1.05 and Item 106 to be rescinded, but the SEC's rulemaking list through November 2026 shows no proposal to change them ([SEC rulemaking activity](https://www.sec.gov/rules-regulations/rulemaking-activity)). Check the current state before relying on any of this; it is not legal advice.

**NYDFS** (lesson 9) adds its own clocks for New York financial companies: notice to the regulator no later than **72 hours** after determining a cybersecurity incident has occurred; for an extortion payment, notice within **24 hours** and within **30 days** a written explanation of why payment was necessary, the alternatives considered and the sanctions diligence done (OFAC, the US Treasury's Office of Foreign Assets Control); and every **15 April** a certification of material compliance, or an acknowledgment of non-compliance with a remediation timeline, signed by the highest-ranking executive and the CISO and based on documentation kept for five years.

**Animation: From a confirmed intrusion to the filings (simplified)**
1. Facts first: the IR team gives the CISO scope, data types and downtime as known, plus what is still unknown. Unknowns are facts too.
2. If the company is NYDFS-regulated, the 72-hour clock starts when it determines a cybersecurity incident occurred, which can be well before any materiality decision.
3. The CISO briefs the disclosure committee without delay; the committee decides materiality. The SEC requires that determination without unreasonable delay.
4. Material: an 8-K under Item 1.05 within four business days, describing nature, scope, timing and impact; then amendments as facts change.
5. Later, every risk factor and statement is checked against what is now known. A risk described as 'could happen' after it has happened is the Unisys problem.

> **warn:** Writing "a breach could harm us" in a filing after a breach has happened is not cautious; the SEC treated it as a misleading half-truth. When a risk has materialised, say so in proportion. And never let a public statement (filing, trust page, customer questionnaire) say more than your internal records support.

> **key:** The CISO feeds facts and unknowns into the disclosure process fast, signs only sub-certifications the records support, keeps risk factors honest about what has already happened, and knows each regulator's clock and who signs what.

**Quiz:** Per the SEC's October 2024 order, what was wrong with Unisys's risk factor?
A. It disclosed too many technical details
B. It was filed one day late
C. It described cybersecurity events as hypothetical although the company knew it had suffered two SolarWinds-related intrusions
D. It named the attacker

*Answer:* C. It described cybersecurity events as hypothetical although the company knew it had suffered two SolarWinds-related intrusions. The SEC's point was that framing a risk as hypothetical after it had materialised misleads investors. Peirce and Uyeda disagreed with the case, but the order is the SEC's stated position.

**Quiz:** Under NYDFS Part 500 as amended in 2023, who signs the annual certification of compliance?
A. Any senior officer
B. The external auditor
C. The board chair alone
D. The highest-ranking executive and the CISO

*Answer:* D. The highest-ranking executive and the CISO. Section 500.17(b)(2) requires the highest-ranking executive and the CISO (or, without a CISO, the senior officer responsible for the programme). It must rest on documentation kept for five years.

## Lesson 15: Personal liability: what the Uber and SolarWinds records say

The risk course told these two stories. This lesson reads the court records for what they say about a security leader's choices, because "CISOs are being prosecuted for breaches" is a common and wrong summary.

**Uber's former CSO.** The opinion of the Ninth Circuit, a federal appeals court (filed March 2025, amended November 2025) records that Uber hired Joseph Sullivan as chief security officer in 2015, and that in August 2016 Sullivan also took the title of Deputy General Counsel while presenting to the FTC (Federal Trade Commission, a US regulator) and testifying about Uber's data security, including encryption. After the October 2016 breach, nobody told the FTC; Sullivan and staff had the hackers sign an NDA (non-disclosure agreement) recasting the hack as "research" under the bug bounty programme and paid USD 100,000. Sullivan told CEO Travis Kalanick the hackers had signed, did not inform Uber's general counsel, and signed off new statements to the FTC that the data was encrypted ([opinion](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)).

What the court held matters for every programme that runs a bug bounty:

- The hackers' access was unauthorised when it happened; their "illegal conduct could not be laundered through an NDA". So the felony that Sullivan concealed was real. (Misprision of a felony: knowing that a felony was committed and actively concealing it; obstruction here meant impeding the FTC proceeding.)
- The court left open whether a bug bounty can give researchers *prior* authorisation, but warned that allowing *after-the-fact* authorisation "could encourage extortionary schemes: hackers could download sensitive data, demand a data ransom, and then insist that the company alter its bug bounty program terms to retroactively immunize their conduct."

The conviction for obstruction and misprision was affirmed, and the US Supreme Court denied review on 29 June 2026 ([docket 25-1082](https://www.supremecourt.gov/docket/docketfiles/html/public/25-1082.html)). The liability came from concealing the breach from a regulator and from Uber's own lawyers, not from the breach.

**SolarWinds and its CISO.** Timothy Brown joined SolarWinds in 2017 as vice president of security and architecture and was later its CISO. According to the July 2024 opinion, in August 2017, one month after joining, Brown presented that the "current state of security leaves us in a very vulnerable state for our critical assets", repeated in December 2017 and October 2018 (the SEC press release cites 2018). In late 2017 the company posted a public **Security Statement** on its website's Trust Center; internal documents named Brown as its "owner" or "approver". The court found the SEC had adequately pleaded that the statement's access-control and password claims were false, noting that the alleged access-control deficiencies were "not only glaring" but "long-standing, well-recognized within the company, and unrectified over time". Among the allegations: during an October 2020 call with Palo Alto Networks, a customer reporting suspicious Orion activity, an employee denied having seen similar activity before and then messaged a colleague "Well I just lied." 

The same opinion dismissed most of the SEC's case. Claims about the post-attack 8-Ks "impermissibly rely on hindsight and speculation"; the claim that weak cybersecurity was a failure of *internal accounting controls* failed because that statute covers accounting controls; the disclosure-controls claim failed too. A footnote noted that Brown signed sub-certifications but that, on the pleadings, the executives who signed the filings, "not Brown", appeared to have had "ultimate authority" over the risk disclosure. On 20 November 2025 the SEC and the defendants stipulated to dismiss the remaining claims with prejudice; the SEC said this "does not necessarily reflect the Commission's position on any other case" ([LR-26423](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26423)).

**Animation: Two cases on one axis (years from 2014)**
1. Uber: a 2014 breach starts an FTC investigation, still open when the October 2016 breach is hidden behind an NDA and a USD 100,000 payment; disclosed November 2017 after a new CEO learns the truth.
2. SolarWinds: August 2017 internal warning, late 2017 public Security Statement, December 2020 SUNBURST disclosed. The gap between the two documents is the case.
3. Outcomes: Sullivan sentenced May 2023, affirmed 2025, review denied June 2026. SEC sues SolarWinds and Brown October 2023; mostly dismissed July 2024; rest dropped November 2025.

Patterns across the records, and the habits that answer them:

- **Concealment, not compromise, creates personal exposure.** Report incidents through the documented path, including to counsel and, where required, regulators.
- **Public statements are tested against internal records.** Review trust pages, questionnaires and filings against your own risk register at least yearly; fix the statement or fix the control.
- **Write risks down and route them to their owners** (lesson 6), so that a known weakness is a recorded, owned decision rather than a secret.
- **Sign only what you can evidence**: sub-certifications, NYDFS certifications, board reports.
- **Know your protection**: ask how the company's indemnification and its D&O insurance (directors and officers liability insurance, which covers claims against company leaders) apply to your role, before you need them.

These are general habits drawn from public records, not legal advice; for your own position, ask the company's counsel or a lawyer of your own.

> **warn:** Misconception: "the lesson of these cases is that CISOs get jailed for breaches". Sullivan was convicted for covering up a breach and misleading a regulator; the SEC's case against Brown was about public statements allegedly contradicted by internal knowledge, and most of it was dismissed. In these two records the liability followed concealment and false statements, not the breach itself; that is a reading of two cases, not a promise about any other. In the EU, Article 20 of the NIS 2 Directive makes management bodies approve and oversee cybersecurity risk-management measures and lets them be held liable for infringements; the Digital Operational Resilience Act (DORA) does the same for financial firms.

**Quiz:** What did the Ninth Circuit hold about Uber's NDA with the hackers?
A. It made their access authorised, so no felony was concealed
B. Their unauthorised access could not be laundered through an after-the-fact NDA
C. Bug bounty programmes are illegal
D. The NDA was valid but should have been filed with the FTC

*Answer:* B. Their unauthorised access could not be laundered through an after-the-fact NDA. Authorisation is judged at the moment of access. The court left open whether a bounty can grant prior authorisation and warned that retroactive authorisation would invite extortion.

**Quiz:** Which part of the SEC's SolarWinds case survived the July 2024 motion to dismiss?
A. Fraud claims based on the public Security Statement's access-control and password representations
B. Claims that weak cybersecurity violated internal accounting controls
C. Claims about the December 2020 8-Ks
D. Disclosure-controls claims

*Answer:* A. Fraud claims based on the public Security Statement's access-control and password representations. The court sustained claims about the Security Statement and dismissed the others; in November 2025 the remaining claims were dismissed with prejudice by stipulation.

## Lesson 16: Rebuilding after failure: Equifax, Maersk and Microsoft

After a public failure, what does a real rebuild change? Three organisations described theirs in public records, written by the people being judged, so read them as their own accounts.

**Equifax (after 2017).** In March 2019 CEO Mark Begor told the Senate that Jamil Farshchi joined as CISO in February 2018 "reporting directly to me"; four new directors joined the board, which was "regularly updated by our CISO"; a company-wide security goal entered the 2018 bonus for 3,900 employees; nearly 1,000 IT and security professionals were added in 2018; spending rose by an incremental USD 1.25 billion over 2018 to 2020. Results listed included a 24x7 follow-the-sun security operations centre, deleting unnecessary data, tighter control of privileged and service accounts, and penetration tests of hundreds of external applications. Equifax has since published a yearly Security Annual Report ([Equifax, October 2024](https://www.equifax.com/newsroom/all-news/-/story/how-equifax-continues-to-strengthen-its-cybersecurity-readiness)).

**Maersk (after 2017).** Snabe told the Davos audience that Maersk aimed to make security a "competitive advantage". IT staff told Wired that after NotPetya practically every security feature they asked for was approved almost immediately, multi-factor authentication was rolled out across the company, and a long-delayed upgrade to Windows 10 went ahead.

**Microsoft (after 2023).** After the CSRB report, SFI added governance (Deputy CISOs and a governance council, lesson 10), incentives (compensation and performance reviews, lesson 12), cadence (weekly senior leadership review, quarterly board updates, lesson 9) and published progress reports: the September 2024 report counted the equivalent of 34,000 full-time engineers; the November 2025 report counted 35,000 and reported phishing-resistant MFA for 99.6% of employees and devices and 99.5% detection and remediation of live secrets in code ([Microsoft, November 2025](https://www.microsoft.com/en-us/security/blog/2025/11/10/securing-our-future-november-2025-progress-report-on-microsofts-secure-future-initiative/)). The CSRB had recommended a public plan with specific timelines; the progress reports are the visible part of that.

**Animation: What each rebuild changed, per its public record (1 = documented)**
1. Rows are companies, columns are levers. A 1 means the sources read for this course document that change; a 0 means they do not (not that it never happened).
2. Money and people appear in all three. A crisis reliably unlocks budget; that column alone does not tell you whether the change lasts.
3. The durable levers are governance: who leads and reports to whom, what is rewarded, how often the board looks. Equifax and Microsoft documented these; for Maersk, the Wired account describes approvals and projects.
4. Equifax (a Security Annual Report) and Microsoft (SFI progress reports) publish recurring progress. Public, dated reporting lets outsiders, and their own boards, check whether the plan is kept.

The common pattern: a crisis gives the security leader attention and money for a year or two. What survives the next budget cycle is what was built into the organisation: a reporting line with access to the board, measures leaders are judged on, a cadence that keeps looking, and honest public statements. That is the whole of this course in one sentence: strategy and money get the work started; metrics, governance, incentives and honest disclosure keep it going.

> **warn:** Beware survivorship and self-reporting. You read about rebuilds that companies chose to describe; failed rebuilds rarely get Senate testimony. Figures such as "35,000 engineers" or "USD 1.25 billion" are the companies' own, with their own definitions. Use them as examples of levers, not as benchmarks.

**Practice (legal, hands-on).** Leadership skills are practised on paper and in exercises:

- Write a one-page strategy and a four-quarter roadmap for a project or employer you know, using this course's scripts for the roadmap, budget and portfolio.
- Self-evaluate a small environment with the free [C2M2 tools from the US Department of Energy](https://www.energy.gov/ceser/cybersecurity-capability-maturity-model-c2m2) and set a target profile.
- Build current and target profiles with the [NIST CSF 2.0 resources](https://www.nist.gov/cyberframework).
- Run an executive tabletop with a [CISA Tabletop Exercise Package](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages), practising the decision log and disclosure questions from lessons 13 and 14.
- Practise the investigations that feed executive decisions on [Blue Team Labs Online](https://blueteamlabs.online/).

> **key:** Rebuilds that last change who leads and to whom they report, what leaders are rewarded for, how often the board looks, and what the company says publicly, not only how much it spends.

**Quiz:** Which change appears in the public records of both Equifax's and Microsoft's rebuilds?
A. Moving the CISO under the general counsel
B. Outsourcing the whole security team
C. Tying security to compensation or bonuses
D. Stopping all feature development permanently

*Answer:* C. Tying security to compensation or bonuses. Equifax added a security goal to the bonus of 3,900 employees; Microsoft tied senior leadership compensation to security and made it a core priority in reviews. Equifax moved the CISO to report to the CEO, not to legal.

**Quiz:** Why should Equifax's 'USD 1.25 billion' or Microsoft's '35,000 engineers' not be used as benchmarks for your budget?
A. They are illegal to cite
B. They are self-reported by the companies, with their own definitions and circumstances, and survivorship hides rebuilds that failed
C. They are too small
D. They were later retracted

*Answer:* B. They are self-reported by the companies, with their own definitions and circumstances, and survivorship hides rebuilds that failed. Company-reported figures describe one firm's situation and accounting; they illustrate which levers were pulled. Your budget should rest on your own risks and obligations (lessons 5 and 6).

## Sources

- [SEC Release 33-11216: cybersecurity disclosure rules (Federal Register, 2023)](https://www.govinfo.gov/content/pkg/FR-2023-08-04/pdf/2023-16194.pdf)
- [SEC press release 2024-174: four companies charged over misleading cyber disclosures](https://www.sec.gov/newsroom/press-releases/2024-174)
- [Commissioners Peirce and Uyeda: dissent on the SolarWinds customer cases (2024)](https://www.sec.gov/newsroom/speeches-statements/peirce-uyeda-statement-solarwinds-102224)
- [SEC: joint petition 4-856 to rescind Form 8-K Item 1.05 (May 2025)](https://www.sec.gov/rules-regulations/2025/05/joint-petition-rulemaking-amend-sec-cybersecurity-risk-management-strategy-governance-incident)
- [SEC v. SolarWinds and Brown, opinion and order (SDNY, July 2024)](https://nysd.uscourts.gov/sites/default/files/2024-07/SolarWinds%20Opinion%20%28Dkt.%20125%29.pdf)
- [SEC press release 2023-227: SEC charges SolarWinds and its CISO](https://www.sec.gov/newsroom/press-releases/2023-227)
- [SEC Litigation Release 26423: SolarWinds case dismissed (November 2025)](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26423)
- [United States v. Sullivan, Ninth Circuit amended opinion (2025)](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)
- [US Supreme Court docket 25-1082: Sullivan v. United States](https://www.supremecourt.gov/docket/docketfiles/html/public/25-1082.html)
- [NYDFS: Second Amendment to 23 NYCRR Part 500 (2023), text](https://www.dfs.ny.gov/system/files/documents/2023/10/rf_fs_2amend23NYCRR500_text_20231101.pdf)
- [Cyber Safety Review Board: Review of the Summer 2023 Microsoft Exchange Online Intrusion](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [Microsoft: Secure Future Initiative progress report, September 2024](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/SFI_September_2024_progress_report.pdf)
- [Microsoft: Secure Future Initiative progress report, November 2025](https://www.microsoft.com/en-us/security/blog/2025/11/10/securing-our-future-november-2025-progress-report-on-microsofts-secure-future-initiative/)
- [US DOE: Cybersecurity Capability Maturity Model (C2M2) v2.1](https://www.energy.gov/sites/default/files/2022-06/C2M2%20Version%202.1%20June%202022.pdf)
- [NIST SP 800-55 Vol. 1: Measurement Guide for Information Security (2024)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-55v1.pdf)
- [Strathern: 'Improving ratings': audit in the British University system (1997, copy)](https://www.gwern.net/doc/statistics/decision/1997-strathern.pdf)
- [Sackett et al.: Revisiting meta-analytic estimates of validity in personnel selection (copy)](https://www.gwern.net/doc/statistics/meta-analysis/2021-sackett.pdf)
- [World Economic Forum: Principles for Board Governance of Cyber Risk (2021)](https://www3.weforum.org/docs/WEF_Cyber_Risk_Corporate_Governance_2021.pdf)
- [IANS Research and Artico Search: Security Budget Benchmark Report (2025)](https://www.ians.com/press/ians-research-and-artico-search-release-security-budget-benchmark-report)
- [IBM and Ponemon Institute: Cost of a Data Breach Report 2026](https://www.ibm.com/reports/data-breach)
- [Equifax CEO Mark Begor: Senate testimony (March 2019)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Begor%20Testimony.pdf)
- [UnitedHealth Group CEO Andrew Witty: Senate Finance testimony (May 2024)](https://www.finance.senate.gov/imo/media/doc/0501_witty_testimony.pdf)
- [Wired (Andy Greenberg): The Untold Story of NotPetya (2018)](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [US BLS Occupational Outlook: Information Security Analysts](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm)
