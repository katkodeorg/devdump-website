# Security leadership: strategy, programmes and teams

Learn to run a security programme as a leader: maturity and roadmaps, budgets and priorities, metrics, board reports, team design and hiring, crisis leadership, disclosure rules and the CISO liability cases.

Security · Advanced · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/security-leadership-strategy

Why it matters: CISM, CISSP (management domains), CCISO; senior roles; existing risk-governance-compliance stops at frameworks and accountability.

Prerequisites: [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md), [Secure SDLC, code review and vulnerability management](https://devdump.katkode.com/courses/appsec-program-sdlc.md), [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Explain what a CISO is accountable for, and compare reporting lines by independence and information flow
- Compute C2M2 maturity levels, and turn target gaps into a roadmap ordered by dependencies
- Build a security budget, and rank initiatives by the expected loss that each dollar removes
- Choose metrics that drive decisions, and detect when a target has corrupted a measure
- Calculate the staff for round-the-clock coverage, and design hiring around methods that predict performance
- Describe what boards, the SEC and NYDFS require of security leaders, and what the Uber and SolarWinds records show
- Lead the executive layer of a major incident, using the Maersk and Change Healthcare cases

## Lesson 1: What a security leader is for: the CISO's job and reporting line

Picture a 300-person software company. Engineers fix vulnerabilities, IT runs the laptops, and legal writes the contracts. Someone still has to do the work above all of that:

- decide whether next year's money goes to backups or to a new monitoring tool
- tell the board which risks are growing
- hire the people who do the work
- take the 03:00 call when ransomware hits

That someone is the security leader.

The prerequisite courses taught the parts:

- risk registers and frameworks (*Risk, governance and compliance for engineers*)
- the secure SDLC and vulnerability management (*Secure SDLC, code review and vulnerability management*)
- incident process (*Incident response and digital forensics*)

This course is the layer above them: strategy, money, people, measurement, crises, regulators and personal liability.

**CISO** stands for *chief information security officer*. The CISO is the senior executive responsible for an organisation's information security programme. Like CEO or CFO, the "chief ... officer" form marks a member of the top management team.

Steve Katz was a banking security executive. In 1995, after a hack at Citicorp, Katz was recruited into a new job. Katz recalled that the job "was going to be called chief information security officer, the first time that title had ever been used" ([ISC2 tribute, 2023](https://www.isc2.org/insights/2023/12/first-ciso-steve-katz-passes-away)).

Some companies say **CSO** (chief security officer). A CSO role often covers physical security too.

Regulators now define the role. NYDFS (New York State Department of Financial Services) is New York's financial regulator. Its cybersecurity regulation is 23 NYCRR Part 500 (NYCRR: New York Codes, Rules and Regulations). The regulation defines a CISO as "a qualified individual responsible for overseeing and implementing a covered entity's cybersecurity program and enforcing its cybersecurity policy." 

The job has four parts:

1. **Direction**: decide what the programme is trying to achieve, and in what order (lessons 2 to 4).
2. **Resources**: get money and people. Spend them where they remove the most risk (lessons 5 to 7, 10 and 11).
3. **Visibility**: measure the programme. Make risk visible to the people who own it, up to the board (lessons 8 and 9).
4. **Response**: lead the executive side of crises. Deal with regulators honestly (lessons 13 to 15).

The job does not include owning every risk decision. Recall the Three Lines Model. The business owner of a system owns its risk and the decision to accept that risk. The CISO advises, measures and challenges.

**Reporting line** means the person the CISO works for. IANS Research is a security research firm, and Artico Search is an executive search firm. In 2025 the two firms surveyed 662 CISOs. Of these CISOs, 64% reported into IT leadership. The other 36% reported to business leaders such as the CEO, chief operating officer, general counsel or chief risk officer ([IANS, January 2026](https://www.ians.com/press/2026-report-finds-executive-level-ciso-titles-more-prevalent-than-ever)).

Each line has a trade-off:

- **Under the CIO** (chief information officer): the CISO is close to the technology. But security competes with IT for the same budget. The CISO may also have to report weaknesses in the CIO's own systems.
- **Under the CEO**: the CISO has authority and a seat where the company makes trade-offs. But the CISO has more distance from engineering detail.
- **Under the general counsel**: the CISO is close to legal and regulatory work. Recall that the House report on Equifax quoted the former CIO: security under the Chief Legal Officer was not typical. When Equifax hired Jamil Farshchi as CISO in February 2018, the new CEO told the Senate that the CISO reported directly to the CEO.

**Animation: Three places to put the CISO, and what each one sees**
1. Most common (64% in the IANS survey): the CISO reports to the CIO. Close to the systems, but every finding about IT systems travels through the person who runs them.
2. Under the CEO: the CISO sits where budget trade-offs are made. Equifax moved to this line after its 2017 breach.
3. Under the general counsel: close to regulators and legal advice, but further from engineering. Equifax had this line before the breach.
4. Whatever the line, a direct channel to the board's audit committee lets bad news arrive unfiltered. The line decides who can filter information, not how good security is.

> **warn:** Misconception: "a higher reporting line means better security". The reporting line decides two things:
> 
> - whether someone can filter bad news before it reaches the people who decide
> - whether the CISO is grading their own boss's work
> 
> A CISO under the CEO with no budget and no board access can be weaker than one under a CIO with a standing audit-committee slot.

> **key:** A security leader sets direction, secures resources, makes risk visible to its owners and leads in crises. The reporting line should keep information flowing to the decision makers, with no filter and no conflict of interest.

**Quiz:** A CISO reports to the CIO. The CIO's infrastructure team owns 40 unpatched internet-facing servers. What is the main governance risk of this reporting line here?
A. The CISO cannot technically scan the servers
B. The finding about the CIO's own systems may reach the CEO and board softened or late
C. The law bars the CIO from fixing servers that the CISO has flagged
D. Reporting to the CIO makes the CISO the owner of the risk

*Answer:* B. The finding about the CIO's own systems may reach the CEO and board softened or late. The issue is a conflict of interest in the information path, not technical access. Under the Three Lines Model, risk ownership stays with the business or system owner. The usual remedy is a direct channel to the audit committee.

**Quiz:** Which of these is NOT part of the CISO's job as this lesson defines it?
A. Deciding on the business owner's behalf to accept a high risk to a revenue system
B. Building a roadmap and budget for the programme
C. Reporting the top risks and their trend to the board
D. Leading the executive side of a major incident

*Answer:* A. Deciding on the business owner's behalf to accept a high risk to a revenue system. Risk acceptance belongs to the owner of the system and to the delegation of authority (recall the first lesson of the risk course). The CISO advises, measures and challenges. If the CISO quietly accepts risk on the owner's behalf, the risk stays hidden from the people with budget and authority.

## Lesson 2: Building a programme from zero: the first 90 days

You are the first security lead at a 250-person SaaS company. Here is the current state:

- There is no asset inventory.
- Single sign-on (SSO) covers half the applications.
- Nobody has ever restored the backups.
- A big customer wants a SOC 2 report within nine months.

Two naive starts fail. **Buying tools first** produces alerts that nobody owns, about assets that nobody listed. **Writing forty policies first** produces documents that do not match reality. An auditor will read those documents as documented failure (recall *Policies people follow*). A programme starts with three questions: what exists, what matters and who owns it.

**Days 0 to 30: listen and inventory.**

- Meet every executive. Ask what would hurt the business most. The answers identify the **crown jewels**. The crown jewels are the few assets whose loss or compromise would do the most damage (customer data store, payment flow, source code, identity provider).
- Build a first list of assets and owners, even in a spreadsheet. Put the top risks in a register (recall the risk course's register and FAIR estimates).
- Record a current profile against NIST CSF 2.0 (recall: current and target profiles).
- Record every external commitment already made: contracts, audits, regulators, insurance questionnaires.
- Learn whom the company would call in an incident tonight.

**Days 30 to 60: quick wins.** Pick actions that remove a whole class of risk cheaply and need nothing else first:

- MFA (multi-factor authentication) on email, the identity provider and every admin account.
- A real **restore test** of the most important backup.
- Close public storage buckets and internet-exposed admin panels that the inventory found.
- An incident contact list.
- An out-of-band channel (a way to talk that does not depend on the normal company systems).
- If affordable, a retainer with a response firm (recall *Preparation*).
- A named risk owner for each top risk.

**Days 60 to 90: plan and govern.** Produce these items:

- a one-page strategy (lesson 4)
- a 12 to 18 month roadmap
- a budget ask (lesson 5)
- a baseline for a handful of metrics (lesson 8)
- a monthly forum where owners review risks

**Animation: The first 90 days, three workstreams**
1. Weeks 1 to 4: interviews, crown jewels, asset and owner list, risk register, current profile. Nothing is bought yet.
2. Weeks 5 to 8: quick wins start while the inventory keeps improving. MFA on admins and a restore test need no prior project.
3. Weeks 9 to 13: strategy, roadmap, budget and metric baseline, built on what the first two months found. Quick wins continue to finish.

**Predict:** Your CEO offers to approve one purchase in week 2. The choice is a SIEM for USD 300k a year, or nothing until day 60. A SIEM (security information and event management) is a central log search and alerting system. What do you recommend, and why?

*Answer:* Usually: not yet. In week 2 you do not know which systems exist, which logs matter or who would answer an alert at night. So the SIEM would ingest whatever is easy, and its alerts would reach nobody useful.

Ask instead for small approvals that need no inventory: MFA on admin and email accounts, a restore test, a response retainer. Bring the SIEM decision to the day-90 budget, with a logging plan tied to the crown jewels. Saying "not yet" with a date is still an answer.

> **warn:** Do not promise a compliance date (a SOC 2 report, an ISO certificate) before you know the current state. Recall that SOC 2 Type II needs a period of operating evidence. A date that you pick in week one becomes a commitment that you may have to break publicly.

> **key:** Start with inventory and owners. Next, take cheap actions that remove whole classes of risk. Then write a strategy and budget built on what you found. Buy tools only after you know what they will watch and who will respond.

**Quiz:** Which first-month action gives the best base for everything after it?
A. Buying an EDR (endpoint detection and response) licence for every laptop
B. Writing a full policy set from a template
C. Listing crown-jewel assets with named owners and the top risks in a register
D. Scheduling an external penetration test

*Answer:* C. Listing crown-jewel assets with named owners and the top risks in a register. Every later decision depends on knowing the assets and their owners: what to protect first, what to log, whom to call, what to test. The other options are useful later. Without that list, they have no clear target.

**Quiz:** Which pair is a good day 30 to 60 quick win?
A. A three-year zero trust architecture programme
B. A custom detection engineering pipeline
C. Replacing the firewall vendor
D. MFA on email, identity provider and admin accounts, and a real restore of the most important backup

*Answer:* D. MFA on email, identity provider and admin accounts, and a real restore of the most important backup. Quick wins are cheap, need no earlier project and remove a whole class of risk. Here the classes are stolen passwords and untested backups. The other options are large projects with dependencies, and they belong on the roadmap.

## Lesson 3: Maturity models: measuring where you are with C2M2 levels

After 90 days the board asks: "how mature is our security?" You need a scale that is shared, repeatable and honest. A **maturity model** is, in the words of the C2M2 itself, "a set of characteristics, attributes, indicators, or patterns that represent capability and progression in a particular discipline." A maturity model gives a benchmark for where you are. It also gives a way to state where you want to be.

**C2M2** is the *Cybersecurity Capability Maturity Model* from the US Department of Energy (DOE). DOE developed C2M2 with the energy industry, but any organisation can use it. Version 1.0 appeared in 2012. Version 2.1 (June 2022) groups more than 350 practices into 10 **domains**. Examples of domains:

- Asset, Change, and Configuration Management (ASSET)
- Identity and Access Management (ACCESS)
- Event and Incident Response, Continuity of Operations (RESPONSE)

C2M2 scores maturity per domain as a **MIL** (maturity indicator level), from 0 to 3:

- **MIL0**: the organisation does not perform the practices.
- **MIL1**: the organisation performs initial practices, but they may be ad hoc (they depend on one person's initiative, not on a plan).
- **MIL2**: the practices are documented and resourced, and more complete.
- **MIL3**: policy guides the activities. The organisation assigns responsibility and authority. People have the skills. The organisation evaluates and tracks effectiveness. The practices are more advanced still.

Two scoring rules matter:

1. In the DOE self-evaluation tools, a practice counts as performed if it is *Fully* or *Largely Implemented*. *Partially* and *Not Implemented* do not count.
2. MILs are **cumulative**: "To earn a MIL in a given domain, an organization must perform all practices in that level and in the preceding level." 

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
*The script scores three domains from self-evaluation answers. FI, LI, PI and NI mean fully, largely, partially and not implemented. We invented the sample answers. The rules are C2M2's.*

```
ASSET     MIL1  target MIL2  gap of 1
ACCESS    MIL2  target MIL2  meets target
RESPONSE  MIL0  target MIL3  gap of 3
```
*Real output. RESPONSE has every MIL2 and MIL3 practice fully implemented. But one partial MIL1 practice holds RESPONSE at MIL0.*

**Animation: Current level, target level and gap per domain**
1. Current MILs from the script: ASSET 1, ACCESS 2, RESPONSE 0. The zero is surprising given how advanced the RESPONSE practices are.
2. Targets chosen by the business: RESPONSE matters most for this company (it runs a 24x7 service), so it gets MIL3; the others MIL2.
3. Gaps: 1, 0 and 3. The RESPONSE gap of 3 is mostly one missing basic practice; fixing it first lifts the domain straight to MIL3 because the higher practices already exist.

**Targets, not maximums.** C2M2 says plainly: "Striving to achieve the highest MIL in all domains may not be optimal. Companies should evaluate the costs of achieving a specific MIL versus its potential benefits." C2M2 also says the model was designed so that every organisation, whatever its size, should be able to reach MIL1 in all domains.

The recommended C2M2 cycle has six steps:

1. Self-evaluate.
2. Choose a **target profile** (the desired MIL per domain).
3. Analyse gaps.
4. Prioritise by business importance and cost.
5. Implement.
6. Repeat.

Other models that you already know play different roles. CSF tiers describe the rigour of risk governance overall, not a level per control (recall the CSF lesson). OWASP SAMM measures an application security programme (recall the appsec course).

> **warn:** A maturity score measures capability, not outcomes. A domain at MIL3 can still miss an intrusion. Self-evaluations also drift upward when people score their own work. Ask for evidence for each "Fully Implemented". Pair the maturity view with outcome metrics (lesson 8).

**Quiz:** A domain's self-evaluation shows all MIL2 and MIL3 practices Fully Implemented. At MIL1, three practices are Fully Implemented and one is Partially Implemented. What MIL does C2M2 assign?
A. MIL0, because MILs are cumulative and one MIL1 practice is not performed
B. MIL3, because most practices are advanced
C. MIL2, rounding down
D. It cannot be scored

*Answer:* A. MIL0, because MILs are cumulative and one MIL1 practice is not performed. A practice counts only if it is Fully or Largely Implemented. Every practice at a level, and at all levels below, must be performed. One partial MIL1 practice stops the climb at MIL0. So basic gaps deserve attention before advanced work.

**Quiz:** A director asks why the target profile is not MIL3 in every domain. What is the best answer?
A. Because the auditors would object
B. Because in low-impact domains MIL3 would cost more than the risk reduction it buys; targets follow business importance, as C2M2 recommends
C. Because MIL3 cannot be reached by any company
D. Because C2M2 forbids MIL3 outside the energy sector

*Answer:* B. Because in low-impact domains MIL3 would cost more than the risk reduction it buys; targets follow business importance, as C2M2 recommends. C2M2 states that the highest MIL in all domains may not be optimal. C2M2 says to weigh costs against benefits. MIL3 is reachable, and the model is not limited to energy.

## Lesson 4: From gaps to a roadmap: strategy, sequencing and dependencies

A list of gaps is not a strategy. The strategy scholar Richard Rumelt sets out what a **strategy** is in *Good Strategy Bad Strategy* (2011). In that sense, a strategy says three things:

1. what situation you are in (the diagnosis)
2. what you have chosen to do *and not to do* about it
3. which coordinated actions follow

A **roadmap** is the actions placed in time, with owners.

Here is a tiny example for our SaaS company: *"Diagnosis: our biggest exposures are stolen employee logins and a ransomware event we could not recover from within a week. Choice: for 12 months we put identity and recovery ahead of everything else. We will not start a data loss prevention (DLP) programme this year. Actions: SSO everywhere, then phishing-resistant MFA; immutable backups, then quarterly restore tests."*

The sentence "we will not start" makes the example a strategy. That sentence tells people what to stop asking for.

Microsoft's **Secure Future Initiative** (SFI) is a public example of a security strategy with a stated trade-off. Microsoft launched SFI in November 2023. Microsoft widened SFI in May 2024, after the US Cyber Safety Review Board (CSRB) criticised Microsoft's security culture (lesson 12).

SFI rests on three principles: *secure by design*, *secure by default* and *secure operations*. SFI also has six engineering pillars:

- protect identities and secrets
- protect tenants and isolate production systems
- protect networks
- protect engineering systems
- monitor and detect threats
- accelerate response and remediation

The trade-off was explicit. CEO Satya Nadella wrote to employees in May 2024: "If you're faced with the tradeoff between security and another priority, your answer is clear: Do security." ([Microsoft, 3 May 2024](https://blogs.microsoft.com/blog/2024/05/03/prioritizing-security-above-all-else/))

Sequencing follows **dependencies**: an item can start only when the things it needs are finished. Common dependencies:

- An asset inventory comes before vulnerability SLAs (service level agreements: deadlines to fix). You cannot measure fix times for assets that you cannot list.
- SSO comes before phishing-resistant MFA. You enforce strong login once, at the identity provider, not in every app.
- Central logging comes before detections and an on-call rota.
- Immutable backups come before restore tests of those backups.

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
*The script builds a roadmap that respects dependencies and capacity. We invented the durations, the dependencies and the three parallel workstreams for the example.*

```
Q1: asset inventory, SSO for all apps, immutable backups
Q2: SSO for all apps, vuln mgmt SLAs, central logging
Q3: phish-resistant MFA, detections + on-call, restore test
Q4: detections + on-call
```
*Real output. Detections cannot start until central logging is done (Q2). Logging waits for the inventory (Q1).*

**Animation: The roadmap from the script, by workstream**
1. Q1: three items with no dependencies fill the three workstreams. SSO takes two quarters.
2. Q2: the inventory is done, so vulnerability SLAs and central logging can start. SSO still occupies its workstream.
3. Q3 and Q4: MFA follows SSO, detections follow logging (two quarters), the restore test follows backups. Everything ends in Q4.

> **key:** A strategy is a diagnosis, a choice (including what you will not do) and coordinated actions. A roadmap places those actions by dependency and capacity. Each item has an owner and a measurable outcome. Re-plan the roadmap every quarter, and show the board what is unfunded.

**Quiz:** In the script's roadmap, what decides that 'detections + on-call' cannot start before Q3?
A. Detections are always scheduled last
B. Its duration is two quarters
C. The team has only two workstreams
D. It depends on central logging, which depends on the asset inventory, so the earliest start is Q3

*Answer:* D. It depends on central logging, which depends on the asset inventory, so the earliest start is Q3. The chain inventory (Q1), then logging (Q2), then detections (Q3 and Q4) fixes the earliest start. Duration affects when the item ends, not when it can begin. Also, the team has three workstreams, not two.

**Quiz:** Which statement is a strategy rather than a wish?
A. We will be world-class in security
B. We will improve our posture across all areas this year
C. For 12 months identity and recovery come first; we will not start a DLP programme this year
D. Security is everyone's responsibility

*Answer:* C. For 12 months identity and recovery come first; we will not start a DLP programme this year. Only that option contains a diagnosis-driven choice and an explicit thing not to do. That choice lets people decide what to stop asking for. The other options cannot guide a single resource decision.

## Lesson 5: Budgets: what security costs and how to ask for money

The CFO (chief financial officer) asks: "how much should security cost us?" You have three honest inputs:

- **Benchmarks**: what similar organisations spend.
- **Risks**: what your risks justify. Recall FAIR and the Gordon-Loeb model from the risk course: spending has diminishing returns.
- **Obligations**: what you already must pay for, such as audits, contracts and regulation.

A budget built from only one of these inputs is easy to attack.

**Benchmarks, with their caveats.** IANS Research and Artico Search survey CISOs every year. Their 2025 report (587 CISOs) found average budget growth of 4%, down from 8% in 2024. The report also found that security spending fell from 11.9% to 10.9% of IT spend ([IANS, August 2025](https://www.ians.com/press/ians-research-and-artico-search-release-security-budget-benchmark-report)).

The 2026 report (more than 500 security executives) found average growth of 5%. At companies with revenue up to USD 100 million, budgets were about USD 1 million a year. At companies with revenue above USD 10 billion, budgets were more than USD 30 million ([Cybersecurity Dive, September 2026](https://www.cybersecuritydive.com/news/ai-leading-driver-cybersecurity-spending/830418/)).

Treat these numbers carefully:

- They are **self-reported surveys** of CISOs who chose to answer. A research firm and a recruiting firm run them. They are not audited accounts.
- **Averages hide spread**: a few large increases lift the average, while many budgets stay flat.
- **Definitions differ**: one company counts identity, backup or fraud teams as security, and another does not.

**Breach-cost figures** need the same care. IBM's *Cost of a Data Breach Report 2026* puts the global average cost of a breach at USD 4.99 million. That figure is 12% more than a year earlier ([IBM](https://www.ibm.com/reports/data-breach)). The Ponemon Institute (a privacy and security research firm) did the research. A security vendor sponsors the report. Its data comes from organisations that had a breach and agreed to take part.

Its averages include estimated items such as lost business. So the report is context, not your expected loss. Your own FAIR estimate is the number to defend.

A budget has three parts:

- **People**: salaries times a **loaded cost** factor. The factor adds benefits, payroll tax, equipment and training. For most security teams, people are the largest line.
- **Run**: the cost to keep today's controls working, such as licences, managed services, audits and penetration tests. Run costs recur every year.
- **Change**: projects that build new capability, such as an SSO migration or backup isolation. Change projects end, but they often leave new run costs behind.

Finance teams may also split spending into **OPEX** and **CAPEX**. OPEX (operating expenditure) is expensed in the year you spend it. CAPEX (capital expenditure) is spending on assets that the company depreciates over several years. Ask your finance partner which items they treat as which.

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
*A budget for a made-up 1,200-person company. Every figure is invented for the example, including the 1.3 loaded-cost factor and the IT budget. MDR (managed detection and response) is an outsourced monitoring service. Lesson 7 explains it.*

```
people                    2802k   61%
run: tools+services       1330k   29%
change: projects           450k   10%
total                     4582k
share of IT budget:    12.1%
per employee:          USD 3,818
```
*Real output. The 12 people cost 2.8 million loaded. The budget is 12.1% of IT spend, a little above the 10.9% IANS average. That comparison tells you nothing yet about whether the amount is right.*

**Animation: This year's budget, then next year's proposal (USD thousands)**
1. This year, from the script: people 2,802k (61%), run 1,330k (29%), change 450k (10%). Total 4,582k.
2. Next year's proposal (invented): two SecOps hires add 416k loaded (2 x 160 x 1.3), the SSO licence adds 90k of run cost, and change falls to 300k. Total 4,938k, up 7.8%: each line needs its own reason.

Ask for money in a way that lets a CFO say yes:

- Tie every line to one reason: **risk removed** (expected loss reduced, lesson 6), an **obligation** (contract, regulation, audit), or **run cost** of an earlier decision.
- Offer **options**, not a single number: do nothing, minimum and recommended. For "do nothing", state the risk that remains and its owner.
- Show **what you will stop paying for** (lesson 7). Also show what change projects will add to next year's run cost.
- Recall Gordon-Loeb: the first dollars on a large exposure remove the most loss. Say where you are on that curve.

> **warn:** Weak argument: "the average breach costs USD 4.99 million, so give us 1 million." The average is not your loss, and the board knows it. The request also names no risk and no result. Strong argument: "this USD 250k removes an estimated 700k of expected annual loss from ransomware on our order system, according to our FAIR model with these ranges."

**Quiz:** Which budget justification is the most defensible to a CFO?
A. This line removes an estimated USD 700k of expected annual loss from a named risk. A customer contract requires this one. This one is the run cost of last year's SSO project.
B. Our spend is below the IANS average of 10.9% of IT, so we should raise it to the average
C. Average breach costs rose 12% this year, so security must grow 12%
D. Peer companies have bigger teams

*Answer:* A. This line removes an estimated USD 700k of expected annual loss from a named risk. A customer contract requires this one. This one is the run cost of last year's SSO project.. Each line has a reason that the CFO can check: risk removed, an obligation, or an existing commitment. Benchmarks and industry averages describe other organisations. They cannot tell you whether a specific line is worth its cost.

**Quiz:** What is the best use of the 2025 IANS figure of 10.9% of IT spend?
A. A target every company should hit
B. A rough sense check from a self-reported survey, with definitions that vary between companies
C. A regulatory minimum
D. Proof that budgets are falling everywhere

*Answer:* B. A rough sense check from a self-reported survey, with definitions that vary between companies. The figure is a self-reported average from the CISOs who responded. It can flag a budget far outside the usual range. But it is not a target, a rule, or a statement about every company.

## Lesson 6: Prioritising a portfolio: expected loss removed per dollar

You have USD 900k and six good ideas. All six together would cost 1.81 million. You cannot fund every idea, so you must choose.

Recall from the risk course: **ALE** (annualised loss expectancy) is the expected loss per year from a risk. A FAIR analysis gives the ALE with ranges. For each option, the **loss removed** is the ALE before minus the ALE after. With this number, "which idea is best?" becomes a comparison of numbers that you can argue about openly.

In practice, people choose in three ways:

1. **Headline-driven**: fund what last month's news made people afraid of.
2. **Largest benefit first**: fund the option that removes the most loss, then the next, until no money is left.
3. **Benefit per dollar**: rank by loss removed divided by cost, then fund in that order.

The third way is the classic greedy answer to the **knapsack problem** from computer science. In that problem, you choose items with values and weights to maximise value within a weight limit. Greedy is not always optimal. So when you have few options, it is worth the effort to check every combination.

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
*Six options with invented costs and loss estimates (USD thousands per year), and four ways to choose.*

```
headline-driven        spend 900k removes 820k
largest benefit first  spend 850k removes 1960k
benefit per dollar     spend 860k removes 2010k
best possible          spend 860k removes 2010k
   EDR on servers, phish-resistant MFA, immutable backups, secrets scanning in CI
```
*Real output. Fear-driven funding spends the whole budget and removes the least loss. Here, ranking by benefit per dollar matches the best combination.*

**Animation: Same budget, four ways to choose (USD thousands)**
1. Expected loss removed per year. Headline-driven funding (DLP suite plus EDR) removes 820k; the others remove 1,960k to 2,010k.
2. Money spent: 900k, 850k, 860k, 860k. The worst choice spends the most. Spending everything is not the goal; removing loss is.

**Predict:** Suppose the MFA estimate was too optimistic: MFA really removes 305k, not 610k. Does the funded set change?

*Answer:* No. Run the script again with 305k. You get the same four options (EDR on servers, phishing-resistant MFA, immutable backups, secrets scanning). They now remove 1,705k instead of 2,010k. Benefit per dollar still matches the best combination.

A decision that survives a halving of its most uncertain input is **robust**, and that fact is worth telling the board. Sometimes a decision flips with small changes in an estimate. In that case, spend effort to improve that estimate before you commit.

Real portfolios add constraints that the script ignores:

- **Obligations** (a contractual audit, a legal requirement) get funding first, whatever their ratio.
- **Dependencies** (lesson 4) mean that some high-ratio items cannot start until a low-ratio foundation is done.
- **Uncertainty**: use ranges and Monte Carlo (recall the risk course) instead of single numbers.

Then **say no in writing**. Send every unfunded risk back to its owner. Include the estimate, the option you could not fund, and a request to accept the risk with an expiry date. (Recall risk treatment and exceptions.) A clear "not funded" list protects the organisation and you. The decision is visible, and it has an owner.

> **key:** Rank options by expected loss removed per dollar. Check every combination when options are few. Fund obligations and foundations first. Test whether the decision survives changes to the least certain estimate. Hand every unfunded risk back to its owner in writing.

**Quiz:** In the script, why does the 'largest benefit first' rule remove less loss than 'benefit per dollar'?
A. It always picks the cheapest option first
B. It cannot handle more than four options
C. It ignores costs, so an expensive option (the 450k MDR service) uses budget that could fund cheaper options with more total benefit
D. It double counts the backup option

*Answer:* C. It ignores costs, so an expensive option (the 450k MDR service) uses budget that could fund cheaper options with more total benefit. A choice by size alone spends 450k on the MDR service, and that spend then blocks EDR. Division by cost favours the options that remove the most loss for each dollar. Here, that rule leaves room for EDR.

**Quiz:** An option removes little expected loss per dollar, but a signed customer contract requires it. What should happen?
A. Fund it as an obligation, and record why it sits outside the ranking
B. Drop it; ratios decide everything
C. Hide it in another line
D. Ask the customer to remove the clause before deciding

*Answer:* A. Fund it as an obligation, and record why it sits outside the ranking. You fund obligations regardless of ratio. You also record the reason, so the portfolio stays explainable. The ranking applies to discretionary spending.

## Lesson 7: Vendors and tools: buy, build, consolidate and plan the exit

Security teams collect tools over time. The team bought one after an incident, one came with a bundle, and a previous leader liked another. Each tool costs licences, people's time and an integration to maintain. **Tool rationalisation** means that you check which capabilities you need and which tool provides each one. Then you retire the tools that add nothing unique.

Here is a tiny example: five tools cost 1,110k a year. The script asks two questions for each tool:

- What would we lose if the tool went?
- Can we remove the most expensive tools one by one, and still keep every capability?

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
*The tools, their capabilities and their costs are invented. XDR (extended detection and response) joins endpoint, email, identity and cloud signals in one platform. The retirement loop tries the most expensive tool first. After each removal, the loop checks coverage again.*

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
*Real output. On paper, you can retire the SIEM and the intel feed, save 540k, and keep coverage intact. The next block explains why 'on paper' matters.*

**Animation: Which tool covers which capability (1 = covers)**
1. Every 1 is a capability a tool claims. Columns with several 1s are overlaps; a column with a single 1 is a capability only that tool provides.
2. Unique capabilities: host isolation (only EDR A), phishing filter and URL rewriting (only the email gateway). Those tools cannot go without a replacement.
3. Retiring SIEM B and the intel feed (masked) leaves every column with at least one 1. That is the paper answer; depth, retention and integrations still have to be checked.

> **warn:** A capability label is not a capability. Take "log search": a SIEM with a year of retention and an XDR add-on with 30 days are different things. The difference matters for an investigation that looks back three months (recall dwell time in *Preparation*). Before you retire a tool:
> 
> - Compare depth and retention.
> - Count the integrations and detections built on the tool.
> - Check the end date of the contract.
> - Run both tools in parallel for a period.

**Buy, build or outsource?**

- **Buy** a product when the capability is common (endpoint detection, email filtering) and vendors improve it faster than you could.
- **Build** only where your environment is unusual, or where the capability is part of what makes your product trustworthy. Budget for its maintenance.
- **Outsource** operations to a managed provider. An **MSSP** (managed security service provider) runs security tools or monitoring for you. **MDR** (managed detection and response) is a service that watches your telemetry and responds to threats, often around the clock. Lesson 10 shows why 24x7 coverage is expensive when you staff it yourself. That cost is the usual reason to buy MDR for nights.

**Concentration risk** applies to your vendors too (recall CrowdStrike in July 2024, from the risk and incident response courses). Consolidation onto one platform saves money and integration work. But consolidation also turns one vendor's failure into everyone's failure. In its root cause analysis, CrowdStrike committed to staged deployment of its content updates, with canary testing and wider rings. CrowdStrike also committed to give customers control over when they deploy such content ([RCA](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)).

Ask these questions of any vendor with kernel, admin or production access:

- Do updates roll out in stages?
- Can we control timing?
- How do you roll back?
- What happens to us if your cloud is down?
- What does the contract say about breach notice and exit?
- How would we move our data and detections out?

> **key:** Retire tools that add nothing unique, but only after you check depth, retention and what the team built on them. Buy common capabilities. Build only where you are different. Outsource what you cannot staff. Treat every critical vendor as a concentration risk with an exit plan.

**Quiz:** The script says that XDR add-on D still covers 'log search' if you retire SIEM B. What should you check before you sign the retirement?
A. Nothing; the script proved coverage
B. Only whether the SIEM vendor offers a discount to stay
C. Whether the XDR add-on has the same logo colour
D. Retention, query depth, data sources and the detections and investigations built on SIEM B, ideally by running both in parallel for a period

*Answer:* D. Retention, query depth, data sources and the detections and investigations built on SIEM B, ideally by running both in parallel for a period. The script compares labels. Real coverage depends on what data the tool keeps, for how long, and what the team built on top. A parallel run shows whether investigations still work.

**Quiz:** A team wants to consolidate endpoint, email and identity security onto one vendor's platform. Which risk grows most?
A. Licence cost
B. Concentration risk: one vendor failure or bad update now affects several layers at once
C. The number of consoles analysts use
D. Alert volume from duplicate tools

*Answer:* B. Concentration risk: one vendor failure or bad update now affects several layers at once. Consolidation usually lowers cost and the number of consoles. The risk that grows is concentration. Layers that were independent now share a single point of failure, and defence in depth tries to avoid a single point of failure.

## Lesson 8: Metrics that drive decisions, and how targets corrupt them

Compare two dashboards. One says "1.2 million threats blocked, 40,000 scans run". The other says "phishing-resistant MFA on 85% of admin accounts (target 100% by Q2); restore of the order system took 31 hours in the last test (target 8)". Only the second tells a leader what to decide.

NIST SP 800-55 Volume 1 (December 2024) is the US measurement guide for information security. The guide defines **metrics** as "measures and assessment results designed to track progress, facilitate decision-making, and improve performance with respect to a set target". It sorts measures into four types:

- **Implementation**: progress of specific controls, usually a percentage. NIST gives an example: the percentage of systems with password policies configured as required.
- **Effectiveness**: how well controls work, and whether they meet the desired outcomes (did the restore succeed within target?).
- **Efficiency**: timeliness. These measures show how fast controls give feedback and how fast teams address issues (median days to fix a critical finding).
- **Impact**: the effect on the mission, such as costs from security events, fines, and the cost-effectiveness of controls. NIST notes that these measures "are sought by executives".

Two more terms:

- A **KPI** (key performance indicator) shows how well a process performs against a target.
- A **KRI** (key risk indicator) is a signal that a risk is rising towards the organisation's appetite. One example is the number of internet-facing systems with a known exploited vulnerability.

Also recall from the appsec course: show MTTR (mean time to remediate) next to open age (how long open findings have stayed open). Closed findings alone hide the oldest problems.

**Goodhart's law.** Marilyn Strathern is a Cambridge social anthropologist. In 1997, in writing about university audits, Strathern put it this way: "When a measure becomes a target, it ceases to be a good measure." Strathern notes that the educationalist K. Hoskin calls this idea 'Goodhart's law'. The name comes from an observation by the British economist Charles Goodhart about instruments of monetary control ([Strathern 1997, copy](https://www.gwern.net/doc/statistics/decision/1997-strathern.pdf)).

Here is the law in security. Suppose bonuses depend on "share of critical findings fixed within 15 days". Then the cheapest way to improve the number is to re-rate slow criticals as highs. The script shows two quarters with identical fix times.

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
*Two quarters of invented findings. In Q2, the SLA (service level agreement) percentage became a bonus target. The team re-rated three slow criticals as high.*

```
Q1: critical fixed in 15 days 50% | downgraded 0 | median days, all found as critical 16.0
Q2: critical fixed in 15 days 100% | downgraded 3 | median days, all found as critical 16.0
```
*Real output. The headline doubles, but nothing about fix times changed. Two numbers expose the trick: the downgrade count, and the median over everything first reported as critical.*

**Animation: The headline metric, then the paired metrics (%, count, days)**
1. Headline only: critical findings fixed within 15 days went from 50% to 100%. It looks like a great quarter. (Other bars not shown yet.)
2. Paired view: three downgrades in Q2, none in Q1, and the median fix time for everything first reported as critical is 16 days in both quarters. Nothing improved except the label.

**A real case: Maersk before NotPetya.** Andy Greenberg is a senior writer at Wired magazine. Greenberg's 2018 investigation draws on Maersk staff, many of whom spoke anonymously. The investigation reports that in 2016 a group of IT executives pushed for a redesign of Maersk's network. The executives warned about patching, outdated operating systems and, above all, insufficient network segmentation.

The revamp "was green-lit and budgeted. But its success was never made a so-called key performance indicator for Maersk's most senior IT overseers, so implementing it wouldn't contribute to their bonuses. They never carried the security makeover forward." A year later, NotPetya spread across exactly that flat network ([Wired](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)).

Goodhart's law works in two directions. People game whatever earns a reward. And whatever has no measure or reward loses to whatever has one.

> **key:** Choose a few metrics that map to decisions:
> 
> - implementation measures for rollout
> - effectiveness and efficiency measures for whether controls work
> - impact measures for executives
> 
> Pair each target with a metric that would reveal gaming. Measure what is still open. Make the things that matter part of how the organisation judges its leaders.

**Quiz:** Which is an effectiveness measure in the sense of NIST SP 800-55?
A. Percentage of servers with the EDR agent installed
B. Number of phishing simulations sent
C. Share of quarterly restore tests that brought the system back within its target time
D. Licence spend per employee

*Answer:* C. Share of quarterly restore tests that brought the system back within its target time. Effectiveness asks whether a control achieves its outcome. Agent installation is an implementation measure. Simulations sent is an activity count. Spend per employee is closer to an impact or cost figure.

**Quiz:** In the script's Q2, which pair of numbers reveals that the SLA headline was gamed?
A. SLA 100% and total findings
B. Three downgrades and an unchanged 16-day median over everything first reported as critical
C. SLA 50% in Q1 and 100% in Q2
D. The number of critical findings in Q2

*Answer:* B. Three downgrades and an unchanged 16-day median over everything first reported as critical. The downgrade count shows that the labels changed. The median, computed on the original severity, shows that the work did not get faster. A comparison of the two SLA figures is exactly what the gaming fools.

## Lesson 9: Reporting to the board: oversight duties and the annual cycle

Recall from the risk course: the board (the governing body) is ultimately accountable and sets risk appetite. Internal audit gives the board independent assurance. The CISO makes sure that the board can exercise that oversight in practice. Directors must know the main risks and how those risks are trending. They must also know what management is doing, and which decisions are theirs.

Board oversight is no longer only good practice. Two rule sets state what boards and management must do and say. These two rule sets give the basic structure of a board reporting cycle.

**SEC Regulation S-K Item 106(c)** is the July 2023 rule of the US Securities and Exchange Commission, recalled from the risk course. The rule requires the annual report of a listed company to describe two things:

- The board's oversight of risks from cybersecurity threats, any committee responsible, and "the processes by which the board or such committee is informed about such risks".
- Management's role: which positions or committees assess and manage the risks, and "the relevant expertise of such persons". The report also says how these people get information about prevention, detection, mitigation and remediation of incidents, and whether they report to the board.

The SEC had also proposed disclosure of the directors' own cybersecurity expertise (a new Item 407(j)). The SEC did not adopt that part ([final rule](https://www.govinfo.gov/content/pkg/FR-2023-08-04/pdf/2023-16194.pdf)). Your board pack (the set of documents you give the board) is now evidence for what the company says in that annual report.

**NYDFS Part 500** is the cybersecurity regulation of the New York State Department of Financial Services. Part 500, as amended in November 2023, is more specific for New York financial companies. Section 500.4(b) says that the CISO "shall report in writing at least annually" to the senior governing body on the cybersecurity programme. To the extent applicable, the report covers:

- the confidentiality of nonpublic information, and the integrity and security of systems
- policies and procedures
- material cybersecurity risks
- the overall effectiveness of the programme
- material cybersecurity events in the period
- plans for remediating material inadequacies

Section 500.4(c) adds timely reports on material issues, such as significant events.

Section 500.4(d) gives the board duties of its own ([amendment text](https://www.dfs.ny.gov/system/files/documents/2023/10/rf_fs_2amend23NYCRR500_text_20231101.pdf)). The board must:

- have enough understanding to exercise oversight (advisors are allowed)
- require management to develop and maintain the programme
- regularly receive and review management reports
- confirm that management has allocated enough resources

Guidance for directors points the same way. In 2021 the World Economic Forum published six principles for board governance of cyber risk. The Forum worked with the consultancy PwC. It built on guidance from the US National Association of Corporate Directors (NACD) and the Internet Security Alliance. The six principles are:

- Cybersecurity is a strategic business enabler.
- Understand the economic drivers and impact of cybersecurity.
- Align cyber-risk management with business needs.
- Ensure that organisational design supports cybersecurity.
- Incorporate cybersecurity expertise into board governance.
- Encourage systemic resilience and collaboration.

On expertise, the guidance suggests that companies "consider whether the board would be better served by increasing the entire board's understanding of cyber risk, rather than relying on a single member". Recall also the risk course: the board needs few risks, in business terms, with trends and decisions. It does not need activity counts.

**Animation: One year of board reporting (a typical cycle)**
1. Quarterly: the CISO reports top risks against appetite, programme progress and metrics to the executives, then to the audit committee (or a risk or technology committee).
2. Independent assurance: internal audit tests selected controls and reports directly to the audit committee, not through the CISO (recall the Three Lines Model).
3. Material issues do not wait for the quarter: a significant incident or programme change goes to the committee promptly (NYDFS 500.4(c) requires timely reports).
4. Annually: a written report on the whole programme to the full board (NYDFS 500.4(b)), and decisions only the board can take: risk appetite, major investments.
5. The board's own duties close the loop: understand enough to oversee, require a programme, review reports, confirm resources are sufficient (NYDFS 500.4(d)).

A board pack contains six parts, assembled from these sources:

1. **Top risks** (three to five) against appetite, each with a trend and an owner.
2. **Programme progress** against the roadmap: what finished, what slipped and why.
3. **A few metrics** of effectiveness and impact (lesson 8), with targets.
4. **Incidents and near misses**: what happened, the impact, and what changed.
5. **Independent assurance**: results from internal audit or third parties, including what failed.
6. **Decisions requested**, as options with costs.

Two public examples show the cadence:

- Equifax's CEO told the Senate in 2019 that the CISO regularly updated the board. The CEO also said that the CISO had built a "Board Cyber Audit Framework" of programmatic and operational metrics.
- Microsoft's SFI report (September 2024) says that its senior leadership team reviews SFI progress weekly. The board gets an update every quarter.

How to write the slides is a lesson in the course *Writing and influence for security work*.

> **warn:** A board is not an operations audience. Pages of vulnerability counts, tool names or "attacks blocked" give directors nothing to oversee. Later, such pages can read as a CISO who never explained the real risk. Equally, never let the pack say something more positive than the internal record (lesson 15).

**Quiz:** Under NYDFS 500.4(b), which item must the CISO's annual written report cover, to the extent applicable?
A. Plans for remediating material inadequacies
B. Each employee's training score
C. The vendor list with prices
D. Every alert from the year

*Answer:* A. Plans for remediating material inadequacies. The section lists confidentiality and integrity, policies, material risks, overall effectiveness, material events and plans for remediating material inadequacies. The section does not require operational detail, and operational detail rarely helps oversight.

**Quiz:** A director asks for 'the number of attacks blocked each month'. What is the most useful response?
A. Provide it; directors decide what they need
B. Refuse, as it is confidential
C. Provide it with a larger number to reassure them
D. Explain that it measures traffic rather than risk, and offer measures tied to the top risks and their targets, such as restore time against target

*Answer:* D. Explain that it measures traffic rather than risk, and offer measures tied to the top risks and their targets, such as restore time against target. Counts of blocked attacks rise with traffic. They say nothing about exposure. Directors need measures of effectiveness and impact that are tied to the risks they oversee. When you explain why, you respect their question.

## Lesson 10: Designing the team: functions, coverage and where people sit

A security team is a set of functions, not a set of job titles. Typical functions are:

- **Governance, risk and compliance** (GRC): risk register, policies, audits, customer assurance.
- **Security operations**: detection, triage, incident response.
- **Product or application security**: the secure SDLC from the appsec course.
- **Cloud and infrastructure security**, and **identity and access**.
- **Architecture and engineering**: standards, paved roads (the pre-approved default ways to build, lesson 12), automation.

The NICE Framework gives a shared vocabulary for this work. NICE is the National Initiative for Cybersecurity Education, led by NIST. The framework now has five work role categories:

- Oversight and Governance (OG)
- Design and Development (DD)
- Implementation and Operation (IO)
- Protection and Defense (PD)
- Investigation (IN)

Its Executive Cybersecurity Leadership role is "responsible for establishing vision and direction for an organization's cybersecurity operations and resources" ([NICCS](https://niccs.cisa.gov/tools/nice-framework)).

**Where people sit** is a design choice:

- **Centralised**: one security team serves everyone. The model is consistent and easy to manage. It becomes a queue as the company grows.
- **Embedded**: security engineers sit inside product or business units. They are close to the work, but standards diverge over time.
- **Hub and spoke** (federated): a central team owns standards, shared tools and risk reporting. Embedded people or champions (recall the appsec course) do the work locally.

Microsoft's SFI is a large hub and spoke. Its September 2024 report describes Deputy CISOs "aligned to foundational security functions and all engineering divisions". Each Deputy CISO "represents and is accountable for a security domain". The domain is either an engineering division that they report into, or a foundational function that reports to the CISO. Together with the CISO, the Deputy CISOs form a Cybersecurity Governance Council. The council reports on cyber risk to the CISO, who reports to the senior leadership team and the board.

**Animation: Centralised, then hub and spoke**
1. Centralised: every product team sends requests to one security team. Fine at 50 engineers; at 500 the central team is a queue.
2. Hub and spoke: each product gets an embedded security lead (a deputy CISO in Microsoft's model) who does the work locally and follows central standards and tools.
3. The hub keeps what must be shared: risk reporting (GRC), detection and response across the estate, and the paved roads. The spokes keep context.

**Coverage arithmetic.** "24x7 monitoring" sounds like one job, but it is not. A year has 8,760 hours. One analyst works far fewer hours after you remove leave, holidays, sickness and training. The unit is the **FTE** (full-time equivalent): one person working full time.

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
*This code shows how many people a round-the-clock seat needs. The leave, holiday, sickness and training assumptions are examples, so use your own.*

```
hours one analyst actually works per year: 1696
people needed to keep ONE seat filled 24x7: 5.17
1 seat(s) 24x7 = 6 analysts
2 seat(s) 24x7 = 11 analysts
3 seat(s) 24x7 = 16 analysts
business hours, 1 seat: 1.49 analysts
```
*Real output. One seat staffed 24x7 needs about 5.2 FTE, so 6 people. Two seats need 11 people. Business hours need about 1.5 FTE.*

That arithmetic explains two habits. Many mid-sized organisations buy an MDR service (lesson 7) for nights and weekends, and staff business hours themselves. On-call rotations also need enough people so that nobody gets a page every week. Recall the IR course: the incident commander should not also be the person who debugs. So a serious incident needs several people at once, not one heroic analyst.

> **warn:** Single points of failure apply to people. Suppose one engineer is the only person who understands the detection pipeline, or the privileged access management (PAM) vault that holds admin passwords. Then the programme fails when they go on leave or resign. Recall from the appsec course: Equifax's patch alert went to a mailing list for roles that had no named owner. Pair people, document runbooks and rotate duties.

**Quiz:** Why does one 24x7 seat need about 5 people rather than 168 / 40 = 4.2?
A. Because night shifts are shorter by law
B. Because MDR vendors require it
C. Because each analyst works fewer than 52 x 40 hours after you remove leave, holidays, sickness and training
D. Because the script rounds up twice

*Answer:* C. Because each analyst works fewer than 52 x 40 hours after you remove leave, holidays, sickness and training. 168 / 40 assumes that every person works every week of the year. In the example, each person is away for 48 days. So one person works 1,696 hours, and 8,760 / 1,696 = 5.17, rounded up to 6 people.

**Quiz:** A 2,000-engineer company has a 12-person central security team. The team has a six-week review queue. Which structure change most directly addresses the queue?
A. Hub and spoke: embedded security leads or champions in product groups, with central standards and tools
B. Hire 12 more central reviewers
C. Stop doing reviews
D. Move the CISO under the CFO

*Answer:* A. Hub and spoke: embedded security leads or champions in product groups, with central standards and tools. The queue exists because all work flows through one team. Embedded people in product groups do routine work closer to the teams, and the hub keeps standards and shared risk reporting. Twice as many staff on the central queue helps less as the company grows.

## Lesson 11: Hiring and keeping people: what predicts performance

Your budget has two new SecOps (security operations) roles. Who do you hire, and how do you keep them?

Start with the market, from public data with its limits. The US Bureau of Labor Statistics (BLS) reports three numbers for **information security analysts** ([BLS](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm)):

- a median annual wage of USD 129,180 in May 2025
- about 192,900 such jobs in 2025
- projected employment growth of 21% from 2025 to 2035

There are caveats. The figures are US data for one occupation definition, not for managers or CISOs. A national median also hides large differences by city, sector and seniority.

ISC2 is the membership body behind the CISSP (Certified Information Systems Security Professional) certification. For its 2025 workforce study, ISC2 surveyed 16,029 practitioners and decision makers. This year the study did not include an estimate of the workforce gap. ISC2 pointed to skills shortages rather than headcount.

In the study, 59% reported critical or significant skills needs, with AI (41%) and cloud security (36%) at the top. 48% reported that they felt exhausted from trying to stay current. 47% often felt overwhelmed by their workload ([ISC2, December 2025](https://www.isc2.org/Insights/2025/12/2025-ISC2-Cybersecurity-Workforce-Study)). As with any member survey, treat the percentages as indications, not measurements of the whole field.

**What predicts job performance?** Industrial psychologists measure the **validity** of a selection method. Validity is the correlation between the scores of candidates and their later job performance (1 would be perfect prediction, 0 none).

In 2022 Paul Sackett and colleagues re-analysed decades of studies in the *Journal of Applied Psychology*. Sackett is an industrial-organisational psychologist at the University of Minnesota. The authors found that over-corrections had inflated earlier estimates. Mean validities fell by 0.10 to 0.20, and **structured interviews** ranked first ([Sackett et al., copy](https://www.gwern.net/doc/statistics/meta-analysis/2021-sackett.pdf)).

A **structured interview** asks every candidate the same job-related questions. Interviewers score the answers against anchored rating scales (scales where each score has a written description). A **work sample** asks the candidate to do a small piece of the real job.

**Animation: Validity of selection methods (Sackett et al. 2022)**
1. Mean operational validity from the 2022 re-analysis: structured interviews 0.42, job knowledge tests 0.40, work samples 0.33, cognitive ability tests 0.31. (Last two bars not shown yet.)
2. Two common habits score poorly: unstructured 'chat' interviews 0.19 and years of job experience 0.07. A hard '10 years required' filter screens on the weakest predictor.

Here is how to turn those results into a hiring loop:

- Write the role from the work (NICE tasks help). Do not copy a list of years and certificates.
- Use a **work sample** that matches the job: triage a set of alerts, review a small design, or write a short risk note.
- Run a **structured interview** with the same questions and anchored scores. Each interviewer scores independently before any debrief, so one confident voice cannot anchor everyone.
- Large disagreements are information. Discuss the evidence, not the impressions.

Caveat: these validities are averages across many occupations, not results from a security-specific study. They tell you which methods tend to work. They do not tell you how to score a particular candidate.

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
*This code combines independent structured-interview scores (1 to 4, anchored). The candidates, weights and scores are invented.*

```
cand-17: weighted score 2.97 / 4; discuss: write a risk note
cand-22: weighted score 3.20 / 4
```
*Real output. The 'risk note' scores for cand-17 range from 1 to 4, so the interviewers saw different things. The panel looks at the written note together before it decides.*

**Keeping people.** In the same ISC2 study, 75% expected to stay with their employer for the next 12 months, falling to 66% over two years. 31% named opportunities for career growth, advancement and unplanned rewards as important drivers of engagement. Leaders control these things:

- a career ladder with a senior individual-contributor track (not only management)
- a fair on-call load (lesson 10)
- time to learn
- less toil (repetitive manual work), through automation

Burnout is a risk to the programme like any other single point of failure.

> **key:** Hire with work samples and with structured, independently scored interviews. Do not filter on years of experience or on credentials that the job does not need. Keep people with growth paths, sustainable on-call and time to learn.

**Quiz:** According to Sackett et al. (2022), which method had the highest mean validity?
A. Years of job experience
B. Structured interviews
C. Unstructured interviews
D. Cognitive ability tests

*Answer:* B. Structured interviews. Structured interviews (0.42) ranked first. Cognitive ability tests (0.31) were lower than earlier estimates suggested. Unstructured interviews (0.19) and years of experience (0.07) were weak.

**Quiz:** Why should interviewers record scores before the debrief?
A. To save time
B. Because the law requires it
C. So that the hiring manager can overrule the panel
D. So that the first or most senior opinion cannot anchor the others, keeping each score an independent piece of evidence

*Answer:* D. So that the first or most senior opinion cannot anchor the others, keeping each score an independent piece of evidence. Independent scores are separate measurements. A discussion before scoring turns them into one measurement, repeated. Disagreements then appear as evidence to examine.

## Lesson 12: The operating model: decision rights, incentives and culture

An **operating model** describes how people across the company request, decide, do and check security work. Without an operating model, every team negotiates each request from the beginning, and the loudest request wins.

The parts of an operating model are:

- **Decision rights**: who decides what (below).
- **Intake and service levels**: how teams ask for a design review or a vendor assessment, and how fast they get an answer.
- **Standards and paved roads**: a *paved road* is the default, pre-approved way to do something common. An example is a service template with logging, SSO and secrets handling built in. Teams that use the paved road need no review. Teams that leave the paved road get a review. Recall *Secure by Design* from the appsec course.
- **Exceptions**: recall risk acceptance with an owner and an expiry.
- **Cadence**: weekly operations reviews, monthly risk forums, quarterly board reports (lesson 9).

Companies often write **decision rights** as a **RACI** chart. RACI stands for the four roles that a person can have in an activity:

- **R**esponsible: does the work.
- **A**ccountable: owns the outcome and makes the final decision. Each activity has exactly one A.
- **C**onsulted: gives input before.
- **I**nformed: hears the outcome after.

The rule of one A matters. If two people are accountable, each can assume that the other decided.

The matrix shows a typical chart for five activities. The values are 4 = Accountable, 3 = Responsible, 2 = Consulted, 1 = Informed, 0 = not involved. Your company's chart will differ. What matters is that the chart exists and that people know it.

**Animation: A RACI chart as numbers (4 A, 3 R, 2 C, 1 I)**
1. Each row is an activity, each column a role. Darker means more ownership. Exactly one 4 (Accountable) per row.
2. Accepting a high risk: the business owner is accountable; the CISO is consulted and the board committee informed. Security advises; it does not own the business's risk.
3. Setting the MFA standard and declaring a major incident: here the CISO is accountable. Standards and the security response are the security function's own decisions.
4. Read down a column to see a role's load: the CISO column is Consulted or Accountable on every row, which is why intake processes and delegation matter.

**Incentives** decide what happens in practice (recall Maersk in lesson 8). Two companies changed their incentives after failures:

- **Equifax**: its CEO told the Senate in March 2019 that in 2018 it "implemented a company-wide security goal in our annual bonus for the 3,900 bonus eligible employees across the company" ([testimony](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Begor%20Testimony.pdf)).
- **Microsoft**: Nadella's May 2024 memo said that part of the compensation of the senior leadership team would depend on security progress. The September 2024 SFI report says that security became a "Core Priority" in performance reviews for all employees from fiscal year 2025 ([SFI report](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/SFI_September_2024_progress_report.pdf)).

The warning from lesson 8 applies. Tie rewards to outcomes that are hard to game. Pair the rewards with measures that would reveal gaming.

**Culture** is what people do when a security cost meets a business priority and nobody is watching. The CSRB reviewed the 2023 Exchange Online intrusion at Microsoft by Storm-0558, a China-linked espionage group. The CSRB concluded that "Microsoft's security culture was inadequate and requires an overhaul". It also saw "a corporate culture that deprioritized both enterprise security investments and rigorous risk management". It recommended that Microsoft's leadership consider directing teams "to deprioritize feature developments across the company's cloud infrastructure and product suite until substantial security improvements have been made" ([CSRB, March 2024](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)).

The Department of Homeland Security dismissed the members of the CSRB in January 2025 ([Security Magazine](https://www.securitymagazine.com/articles/101326-trump-administration-dismisses-cyber-safety-review-board-csrb)). But the report stands as a public record of how people judge culture: by the trade-offs that leaders make with resources.

> **key:** Write down who decides, with one Accountable per activity. Make the secure way the easy way. Give teams a clear intake with service levels. Align incentives with security outcomes. Culture shows in which priority wins when security and other priorities conflict.

**Quiz:** Why does a RACI chart allow exactly one Accountable per activity?
A. Because with two, each can assume the other decided, and nobody owns the decision
B. To limit meeting sizes
C. Because auditors require a single signature
D. Because Responsible and Accountable must be the same person

*Answer:* A. Because with two, each can assume the other decided, and nobody owns the decision. One A means one owner of the outcome and of the final call. Responsible can be several people, and R and A are often different people.

**Quiz:** Which incentive design are people most likely to game?
A. Security as one dimension of performance reviews judged on evidence of outcomes
B. Executive compensation tied to milestones of a public plan with independent progress reports
C. A bonus tied to a single headline number such as 'share of criticals fixed in 15 days', with no paired measures
D. Recognition for teams that report their own security bugs

*Answer:* C. A bonus tied to a single headline number such as 'share of criticals fixed in 15 days', with no paired measures. A single number that is easy to relabel invites Goodhart effects (lesson 8). The other designs use several measures or independent checks, or they reward honesty. These features make them harder to game.

## Lesson 13: Leading through a major incident: the executive layer

Recall from the IR course: an **incident commander** (IC) runs the technical response. The IC keeps track of the whole situation and assigns work. The IC should not also be the person who types commands. A major incident has a second layer above the IC: an **executive crisis team**. This team typically includes the CEO, CISO, general counsel, CFO, communications and the heads of affected operations. The team takes the decisions that only executives can take:

- Shut down or isolate parts of the business, and accept the lost revenue.
- Pay or refuse a ransom (recall the ransomware response lesson: sanctions, law enforcement).
- Approve spending without normal procurement (responders, hardware, hotels).
- Decide what to tell customers, regulators and markets, and when (lesson 14).
- Keep the business running by other means while systems are down.

The CISO is the bridge between the two layers. The CISO translates technical status into options with consequences. The CISO also translates executive decisions back into priorities for the IC.

**Change Healthcare, February 2024.** UnitedHealth Group's CEO, Andrew Witty, testified to the US Senate Finance Committee. Witty said that on 12 February criminals "used compromised credentials to remotely access a Change Healthcare Citrix portal". The portal "did not have multi-factor authentication". The criminals deployed ransomware nine days later, on 21 February.

The company "immediately severed connectivity with Change's data centers". By that afternoon, experts from Google, Microsoft, Cisco, Amazon and others were on the way to its command centre.

The team replaced thousands of laptops and rotated credentials. The team also rebuilt the data centre network and core services "in just weeks".

Witty also said: "As chief executive officer, the decision to pay a ransom was mine."

The company set restoration priorities by what mattered most for access to care: pharmacy, provider payments and claims. By 26 April, UnitedHealth had advanced more than USD 6.5 billion to providers in accelerated payments and no-interest loans ([testimony, 1 May 2024](https://www.finance.senate.gov/imo/media/doc/0501_witty_testimony.pdf)).

**Animation: Change Healthcare 2024, days from 12 February (simplified)**
1. Day 0 to 9: the attacker logs in to a Citrix portal without MFA, moves laterally and takes data, unseen. Ransomware runs on day 9 (21 February).
2. Day 9: an executive decision to sever connectivity to the data centres, accepting that Change's services stop. Outside experts are on their way the same afternoon.
3. While systems are rebuilt (the end of the bar is approximate: 'just weeks'), the business keeps providers paid another way: accelerated payments and loans, over USD 6.5 billion by 26 April (day 74).
4. Day 79 (1 May): the CEO testifies to the Senate and states the ransom decision was theirs. Accountability for the hardest call sat at the top.

**Maersk and NotPetya, June 2017.** Wired's reconstruction describes how Maersk IT staff took more than two hours to disconnect the company's global network on 27 June. Maersk ran a recovery centre in Maidenhead, England, with the consultancy Deloitte. As many as 200 Deloitte staff worked alongside up to 400 Maersk personnel.

The team found backups of almost all servers but none of the domain controllers (the servers that hold Active Directory). The one usable copy came from a controller in Ghana, which a power cut had taken offline before the attack. Staff kept shipping moving with paper, personal email, WhatsApp and spreadsheets.

Maersk's chair, Jim Hagemann Snabe, later spoke at the World Economic Forum in Davos. Snabe said that it took ten days to rebuild 4,000 servers and 45,000 PCs. (Wired notes that full recovery took close to two months.) Snabe also said that shipping volume fell only about 20%. According to Snabe, the attack cost USD 250 to 300 million. Maersk also reimbursed many customers for rerouting or storing stranded cargo.

**Predict:** Maersk had backups of almost every server, but none of its domain controllers. Each controller replicated to the others, and the team assumed that replication was enough. What general lesson should a security leader take into business continuity planning?

*Answer:* Replication is not a backup: replication copies a destructive change to every copy at machine speed. Every system that the rest depends on (identity above all) needs an offline or immutable backup. Test the *restore order*, not only the existence of the backups. An accident saved Maersk: a controller that happened to be offline.

Recall the IR course's eradication and recovery lesson. Rebuild credentials and the identity system (krbtgt included) before everything that depends on them. The course *Resilience, business continuity and disaster recovery* goes deeper.

These habits make executive decisions better under uncertainty:

- **Decide with what you know, and say so.** Record the decision, the assumptions and a time to revisit it in a **decision log**. A decision log is a dated list of who decided what, on what information.
- **Agree on the hard calls in advance**, in the IR plan. Decide who may disconnect the network, who may engage a negotiator and who decides on disclosure.
- **Separate the tracks.** The IC runs the response. The executive team runs the business and external communication. The CISO connects the two tracks on a fixed cadence (for example every four hours).
- **Protect the responders.** Give them shifts, food and sleep. Assign someone to handle the executives' questions so that the IC can work.

> **warn:** The commonest executive failure is not a wrong technical call. The commonest failure is delay while waiting for certainty, or a decision in a side conversation that nobody records. Both failures later look like concealment (lessons 14 and 15). An imperfect decision, logged with its reasons, is defensible.

**Quiz:** Which decision belongs to the executive crisis team rather than the incident commander?
A. Which host to image first
B. Whether to take a revenue-generating platform offline for days to contain the attacker
C. Which detection rule to deploy
D. Which analyst writes the timeline

*Answer:* B. Whether to take a revenue-generating platform offline for days to contain the attacker. A shutdown of revenue-generating systems trades business impact against containment. That trade needs executive authority. The other choices are operational, so they belong to the IC and the technical team.

**Quiz:** What is the main purpose of a decision log during a crisis?
A. To record who decided what, on what information and assumptions, so that the team can revisit, hand over and later explain decisions honestly
B. To slow decisions down
C. To replace the incident timeline
D. To meet a SOC 2 requirement

*Answer:* A. To record who decided what, on what information and assumptions, so that the team can revisit, hand over and later explain decisions honestly. A decision log makes uncertainty explicit and decisions reviewable. The log is also the best defence against later claims that someone hid something. The log shows what the team knew at the time.

## Lesson 14: Regulators and disclosure: materiality, risk factors, certifications

Recall the SEC rules from the risk and IR courses. Form 8-K Item 1.05 requires disclosure of a material cybersecurity incident within four business days of determining that it is material. The company must make that determination without unreasonable delay. This lesson is about the machinery behind those words, which the security leader helps run.

**Disclosure controls and procedures** are the company's processes for public statements. They get the right information, in time, to the people who decide what the company says publicly. In practice, a disclosure committee (finance, legal, investor relations, the CISO) makes the materiality call. The CISO's job is to bring facts fast: what systems, what data, how many people, what downtime, and what is still unknown.

**Material** means what a reasonable investor would consider important. Materiality is a legal judgement, not a technical one.

**Sub-certifications.** Senior executives sign and certify a company's SEC filings. They rely on internal sign-offs from the people who know each area.

In SolarWinds, the court summarised the SEC's allegations in a footnote. The court described the CISO as having "signed sub-certifications that were relied on by the senior executives responsible for signing and certifying the filings that contained the risk disclosures" ([opinion, July 2024](https://nysd.uscourts.gov/sites/default/files/2024-07/SolarWinds%20Opinion%20%28Dkt.%20125%29.pdf)). A sub-certification is a statement that someone can ask you to defend. Sign only what your records support.

**Risk factors that pretend.** On 22 October 2024, the SEC settled with four companies that the SolarWinds Orion compromise had hit. The amounts were: Unisys (USD 4 million), Avaya (1 million), Check Point (995,000) and Mimecast (990,000). The SEC described each failure ([SEC 2024-174](https://www.sec.gov/newsroom/press-releases/2024-174)):

- Unisys "described its risks from cybersecurity events as hypothetical despite knowing that it had experienced two SolarWinds-related intrusions".
- Avaya said that the attacker accessed a "limited number" of email messages. Avaya knew that the attacker had also accessed at least 145 files in its cloud file-sharing environment.
- Check Point described the intrusion and its risks in generic terms.
- Mimecast left out the nature of the stolen code and the number of encrypted credentials accessed.

An SEC enforcement official said it plainly: "there is no exception for statements in risk-factor disclosures."

Two commissioners, Hester Peirce and Mark Uyeda, dissented. They called the action "the Commission playing Monday morning quarterback". They warned that companies might fill their disclosures with immaterial details, because the companies fear that the SEC will second-guess them ([statement](https://www.sec.gov/newsroom/speeches-statements/peirce-uyeda-statement-solarwinds-102224)).

**Where the SEC rules stand (November 2026).** The rules are in force. On 22 May 2025, banking and securities trade groups petitioned the SEC to rescind Item 1.05. The groups included the American Bankers Association ([petition 4-856](https://www.sec.gov/rules-regulations/2025/05/joint-petition-rulemaking-amend-sec-cybersecurity-risk-management-strategy-governance-incident)).

In January 2026, SEC Chairman Paul Atkins invited comments on reforming all of Regulation S-K ([statement](https://www.sec.gov/newsroom/speeches-statements/atkins-statement-reforming-regulation-s-k-011326)). The same groups asked the SEC again to rescind Item 1.05 and Item 106.

But the SEC's rulemaking list through November 2026 shows no proposal to change Item 1.05 or Item 106 ([SEC rulemaking activity](https://www.sec.gov/rules-regulations/rulemaking-activity)). Check the current state before you rely on any of this. This text is not legal advice.

**NYDFS** (lesson 9) adds its own clocks for New York financial companies:

- Notify the regulator no later than **72 hours** after determining that a cybersecurity incident has occurred.
- For an extortion payment, notify within **24 hours**. Within **30 days**, send a written explanation. The explanation covers why the payment was necessary, the alternatives considered and the sanctions diligence done (OFAC, the US Treasury's Office of Foreign Assets Control).
- Every **15 April**, submit a certification of material compliance, or an acknowledgment of non-compliance with a remediation timeline. The highest-ranking executive and the CISO sign it. The certification rests on documentation kept for five years.

**Animation: From a confirmed intrusion to the filings (simplified)**
1. Facts first: the IR team gives the CISO scope, data types and downtime as known, plus what is still unknown. Unknowns are facts too.
2. If the company is NYDFS-regulated, the 72-hour clock starts when it determines a cybersecurity incident occurred, which can be well before any materiality decision.
3. The CISO briefs the disclosure committee without delay; the committee decides materiality. The SEC requires that determination without unreasonable delay.
4. Material: an 8-K under Item 1.05 within four business days, describing nature, scope, timing and impact; then amendments as facts change.
5. Later, every risk factor and statement is checked against what is now known. A risk described as 'could happen' after it has happened is the Unisys problem.

> **warn:** Do not write "a breach could harm us" in a filing after a breach has happened. That wording is not cautious: the SEC treated it as a misleading half-truth. When a risk has materialised, say so, in proportion. And never let a public statement (filing, trust page, customer questionnaire) say more than your internal records support.

> **key:** The CISO has four duties in the disclosure process:
> 
> - Feed facts and unknowns into the process fast.
> - Sign only the sub-certifications that the records support.
> - Keep risk factors honest about what has already happened.
> - Know each regulator's clock and who signs what.

**Quiz:** According to the SEC's October 2024 order, what was wrong with Unisys's risk factor?
A. It disclosed too many technical details
B. It was filed one day late
C. It described cybersecurity events as hypothetical although the company knew it had suffered two SolarWinds-related intrusions
D. It named the attacker

*Answer:* C. It described cybersecurity events as hypothetical although the company knew it had suffered two SolarWinds-related intrusions. The SEC's point was this: a risk framed as hypothetical after it had materialised misleads investors. Peirce and Uyeda disagreed with the case. But the order is the SEC's stated position.

**Quiz:** Under NYDFS Part 500 as amended in 2023, who signs the annual certification of compliance?
A. Any senior officer
B. The external auditor
C. The board chair alone
D. The highest-ranking executive and the CISO

*Answer:* D. The highest-ranking executive and the CISO. Section 500.17(b)(2) requires the highest-ranking executive and the CISO to sign. Without a CISO, the senior officer responsible for the programme signs instead. The certification must rest on documentation kept for five years.

## Lesson 15: Personal liability: what the Uber and SolarWinds records say

The risk course told these two stories. This lesson reads the court records for what they say about a security leader's choices. The reason: "CISOs are being prosecuted for breaches" is a common and wrong summary.

**Uber's former CSO.** The Ninth Circuit is a federal appeals court. Its opinion (filed March 2025, amended November 2025) records these facts.

Uber hired Joseph Sullivan as chief security officer in 2015. In August 2016, Sullivan also took the title of Deputy General Counsel. At that time, Sullivan was presenting to the FTC (Federal Trade Commission, a US regulator). Sullivan was also testifying about Uber's data security, including encryption.

After the October 2016 breach, nobody told the FTC. Sullivan and staff had the hackers sign an NDA (non-disclosure agreement). The NDA recast the hack as "research" under the bug bounty programme. Sullivan and staff paid the hackers USD 100,000.

Sullivan told CEO Travis Kalanick that the hackers had signed. Sullivan did not inform Uber's general counsel. Sullivan approved new statements to the FTC that said the data was encrypted ([opinion](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)).

The court's holdings matter for every programme that runs a bug bounty:

- The hackers' access was unauthorised when it happened. Their "illegal conduct could not be laundered through an NDA". So the felony that Sullivan concealed was real. (Misprision of a felony means knowing that someone committed a felony and actively concealing it. Obstruction here meant impeding the FTC proceeding.)
- The court left open whether a bug bounty can give researchers *prior* authorisation. But the court warned that allowing *after-the-fact* authorisation "could encourage extortionary schemes: hackers could download sensitive data, demand a data ransom, and then insist that the company alter its bug bounty program terms to retroactively immunize their conduct."

The appeals court affirmed the conviction for obstruction and misprision. The US Supreme Court denied review on 29 June 2026 ([docket 25-1082](https://www.supremecourt.gov/docket/docketfiles/html/public/25-1082.html)). The liability came from concealing the breach from a regulator and from Uber's own lawyers, not from the breach.

**SolarWinds and its CISO.** Timothy Brown joined SolarWinds in 2017 as vice president of security and architecture. Brown later became its CISO.

The July 2024 opinion records that Brown gave a presentation in August 2017, one month after joining. The presentation said that the "current state of security leaves us in a very vulnerable state for our critical assets". Brown repeated the warning in December 2017 and October 2018 (the SEC press release cites 2018).

In late 2017, the company posted a public **Security Statement** in the Trust Center on its website. Internal documents named Brown as its "owner" or "approver".

The court found that the SEC had adequately pleaded that the statement's access-control and password claims were false. The court noted that the alleged access-control deficiencies were "not only glaring" but "long-standing, well-recognized within the company, and unrectified over time".

Among the allegations is an October 2020 call with Palo Alto Networks, a customer that reported suspicious Orion activity. During the call, an employee denied having seen similar activity before. The employee then messaged a colleague: "Well I just lied."

The same opinion dismissed most of the SEC's case:

- Claims about the post-attack 8-Ks "impermissibly rely on hindsight and speculation".
- The claim that weak cybersecurity was a failure of *internal accounting controls* failed, because that statute covers accounting controls.
- The disclosure-controls claim failed too.

A footnote noted that Brown signed sub-certifications. But on the pleadings, the executives who signed the filings, "not Brown", appeared to have had "ultimate authority" over the risk disclosure.

On 20 November 2025, the SEC and the defendants stipulated to dismiss the remaining claims with prejudice. The SEC said that this dismissal "does not necessarily reflect the Commission's position on any other case" ([LR-26423](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26423)).

**Animation: Two cases on one axis (years from 2014)**
1. Uber: a 2014 breach starts an FTC investigation, still open when the October 2016 breach is hidden behind an NDA and a USD 100,000 payment; disclosed November 2017 after a new CEO learns the truth.
2. SolarWinds: August 2017 internal warning, late 2017 public Security Statement, December 2020 SUNBURST disclosed. The gap between the two documents is the case.
3. Outcomes: Sullivan sentenced May 2023, affirmed 2025, review denied June 2026. SEC sues SolarWinds and Brown October 2023; mostly dismissed July 2024; rest dropped November 2025.

These patterns appear across the records. Each pattern has a habit that answers it:

- **Concealment, not compromise, creates personal exposure.** Report incidents through the documented path, including to counsel and, where required, to regulators.
- **Public statements are tested against internal records.** Review trust pages, questionnaires and filings against your own risk register at least yearly. Fix the statement or fix the control.
- **Write risks down and route them to their owners** (lesson 6). Then a known weakness is a recorded, owned decision rather than a secret.
- **Sign only what you can evidence**: sub-certifications, NYDFS certifications, board reports.
- **Know your protection.** Ask how the company's indemnification and its D&O insurance apply to your role, before you need them. D&O insurance (directors and officers liability insurance) covers claims against company leaders.

These are general habits drawn from public records, not legal advice. For your own position, ask the company's counsel or a lawyer of your own.

> **warn:** Misconception: "the lesson of these cases is that CISOs get jailed for breaches". Sullivan was convicted for concealing a breach and misleading a regulator. The SEC's case against Brown was about public statements that internal knowledge allegedly contradicted. The court dismissed most of that case.
> 
> In these two records, the liability followed concealment and false statements, not the breach itself. That is a reading of two cases, not a promise about any other (recall NIS2 Article 20).

**Quiz:** What did the Ninth Circuit hold about Uber's NDA with the hackers?
A. It made their access authorised, so no felony was concealed
B. Their unauthorised access could not be laundered through an after-the-fact NDA
C. Bug bounty programmes are illegal
D. The NDA was valid but should have been filed with the FTC

*Answer:* B. Their unauthorised access could not be laundered through an after-the-fact NDA. The court judged authorisation at the moment of access. The court left open whether a bounty can grant prior authorisation. The court also warned that retroactive authorisation would invite extortion.

**Quiz:** Which part of the SEC's SolarWinds case survived the July 2024 motion to dismiss?
A. Fraud claims based on the public Security Statement's access-control and password representations
B. Claims that weak cybersecurity violated internal accounting controls
C. Claims about the December 2020 8-Ks
D. Disclosure-controls claims

*Answer:* A. Fraud claims based on the public Security Statement's access-control and password representations. The court sustained the claims about the Security Statement and dismissed the others. In November 2025, the parties dismissed the remaining claims with prejudice by stipulation.

## Lesson 16: Rebuilding after failure: Equifax, Maersk and Microsoft

After a public failure, what does a real rebuild change? Three organisations described their rebuilds in public records. The people being judged wrote those records, so read them as the organisations' own accounts.

**Equifax (after 2017).** In March 2019, CEO Mark Begor testified to the Senate. Begor said that Jamil Farshchi joined as CISO in February 2018, "reporting directly to me". Begor also listed these changes:

- Four new directors joined the board, which was "regularly updated by our CISO".
- A company-wide security goal entered the 2018 bonus for 3,900 employees.
- Equifax added nearly 1,000 IT and security professionals in 2018.
- Spending rose by an incremental USD 1.25 billion over 2018 to 2020.

The results that Begor listed included:

- a 24x7 follow-the-sun security operations centre (teams in different time zones hand over the work as the day moves)
- deleting unnecessary data
- tighter control of privileged and service accounts
- penetration tests of hundreds of external applications

Equifax has since published a yearly Security Annual Report ([Equifax, October 2024](https://www.equifax.com/newsroom/all-news/-/story/how-equifax-continues-to-strengthen-its-cybersecurity-readiness)).

**Maersk (after 2017).** Snabe told the Davos audience that Maersk aimed to make security a "competitive advantage". IT staff told Wired about the changes after NotPetya. Practically every security feature that they asked for was approved almost immediately. Maersk rolled out multi-factor authentication across the company. A long-delayed upgrade to Windows 10 went ahead.

**Microsoft (after 2023).** After the CSRB report, SFI added four things:

- governance: Deputy CISOs and a governance council (lesson 10)
- incentives: compensation and performance reviews (lesson 12)
- cadence: a weekly senior leadership review and quarterly board updates (lesson 9)
- published progress reports

The September 2024 progress report counted the equivalent of 34,000 full-time engineers. The November 2025 report counted 35,000. That report also stated phishing-resistant MFA for 99.6% of employees and devices, and 99.5% detection and remediation of live secrets in code ([Microsoft, November 2025](https://www.microsoft.com/en-us/security/blog/2025/11/10/securing-our-future-november-2025-progress-report-on-microsofts-secure-future-initiative/)).

The CSRB had recommended a public plan with specific timelines. The progress reports are the visible part of that plan.

**Animation: What each rebuild changed, per its public record (1 = documented)**
1. Rows are companies, columns are levers. A 1 means the sources read for this course document that change; a 0 means they do not (not that it never happened).
2. Money and people appear in all three. A crisis reliably unlocks budget; that column alone does not tell you whether the change lasts.
3. The durable levers are governance: who leads and reports to whom, what is rewarded, how often the board looks. Equifax and Microsoft documented these; for Maersk, the Wired account describes approvals and projects.
4. Equifax (a Security Annual Report) and Microsoft (SFI progress reports) publish recurring progress. Public, dated reporting lets outsiders, and their own boards, check whether the plan is kept.

The three rebuilds share a pattern. A crisis gives the security leader attention and money for a year or two. What survives the next budget cycle is what the company built into the organisation:

- a reporting line with access to the board
- measures that leaders are judged on
- a cadence that keeps looking
- honest public statements

Here is the whole course in one sentence: strategy and money start the work; metrics, governance, incentives and honest disclosure keep the work going.

> **warn:** Beware of survivorship and self-reporting. You read about the rebuilds that companies chose to describe. Failed rebuilds rarely get Senate testimony. Figures such as "35,000 engineers" or "USD 1.25 billion" are the companies' own, with their own definitions. Use these figures as examples of levers, not as benchmarks.

**Practice (legal, hands-on).** You practise leadership skills on paper and in exercises:

- Write a one-page strategy and a four-quarter roadmap for a project or employer that you know. Use this course's scripts for the roadmap, budget and portfolio.
- Self-evaluate a small environment with the free [C2M2 tools from the US Department of Energy](https://www.energy.gov/ceser/cybersecurity-capability-maturity-model-c2m2), and set a target profile.
- Build current and target profiles with the [NIST CSF 2.0 resources](https://www.nist.gov/cyberframework).
- Run an executive tabletop (a discussion exercise about an imagined incident) with a [CISA Tabletop Exercise Package](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages). Practise the decision log and disclosure questions from lessons 13 and 14.
- Practise the investigations that feed executive decisions on [Blue Team Labs Online](https://blueteamlabs.online/).

> **key:** Rebuilds that last change more than the amount of money spent. They change who leads and to whom that leader reports. They change what leaders are rewarded for and how often the board looks. They also change what the company says publicly.

**Quiz:** Which change appears in the public records of both Equifax's and Microsoft's rebuilds?
A. Moving the CISO under the general counsel
B. Outsourcing the whole security team
C. Tying security to compensation or bonuses
D. Stopping all feature development permanently

*Answer:* C. Tying security to compensation or bonuses. Equifax added a security goal to the bonus of 3,900 employees. Microsoft tied senior leadership compensation to security and made security a core priority in reviews. Equifax moved the CISO to report to the CEO, not to legal.

**Quiz:** Why should you not use Equifax's 'USD 1.25 billion' or Microsoft's '35,000 engineers' as benchmarks for your budget?
A. They are illegal to cite
B. They are self-reported by the companies, with their own definitions and circumstances, and survivorship hides rebuilds that failed
C. They are too small
D. They were later retracted

*Answer:* B. They are self-reported by the companies, with their own definitions and circumstances, and survivorship hides rebuilds that failed. Company-reported figures describe one firm's situation and accounting. The figures show which levers the company pulled. Base your budget on your own risks and obligations (lessons 5 and 6).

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
