# Risk, governance and compliance for engineers

Who decides about risk, how to measure risk in money (FAIR, Monte Carlo, Gordon-Loeb), and what NIST CSF, ISO 27001, SOC 2, PCI DSS, GDPR, NIS2 and SEC rules ask engineers to do and prove.

Security · Core · 18 lessons · about 220 minutes · https://devdump.katkode.com/courses/risk-governance-compliance

Why it matters: Risk registers, NIST CSF, ISO 27001, SOC 2, PCI DSS and breach notification, explained for builders.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Secure SDLC, code review and vulnerability management](https://devdump.katkode.com/courses/appsec-program-sdlc.md)

## What you will learn

- Explain how governance, risk management and compliance differ, and who owns and accepts each risk
- Build and score a risk register, and compute ALE with a FAIR-style Monte Carlo simulation in Python
- Choose to accept, mitigate, transfer or avoid a risk, based on expected loss, tail loss and cost
- Apply the Gordon-Loeb model, and explain its 1/e bound and its limits
- Describe what NIST CSF 2.0, ISO 27001, SOC 2, PCI DSS, CIS Controls and HIPAA ask for, and what evidence auditors sample
- Automate a control as a CI policy check on a Terraform plan, and collect evidence continuously
- Work out breach notification deadlines under GDPR, NIS2, the SEC rules and US state laws
- Use real cases to explain why concealment and misstatement create personal liability, not breaches alone

## Lesson 1: Governance, risk and compliance: three jobs and who decides

Your team stores customer invoices in a cloud storage bucket. Three different questions come up. Each question belongs to a different job:

- **Governance**: *who* decides how much security this data needs, and by what rule? (For example: "the data classification policy says invoices are confidential, and we encrypt confidential data with keys we control.")
- **Risk management**: *how likely and how bad* is a leak from the bucket? Is the protection worth its cost?
- **Compliance**: *which obligations* apply (a law, a contract, a certification)? Can we *prove* to an outsider that we meet them?

Together, we call the three jobs **GRC** (governance, risk and compliance). This course treats GRC the way an engineer meets it: as decisions, numbers, checks in CI and evidence that an auditor will ask for. The course explains laws and enforcement cases for understanding only. It is not legal advice.

Each of the three words has a precise meaning.

- **Governance** is the system that directs an organisation and holds it accountable. It says who sets objectives, who may decide what, and who checks. NIST's Cybersecurity Framework 2.0 (lesson 7) made governance a function of its own, *Govern*. Under *Govern*, the organisation establishes, communicates and monitors its cybersecurity risk management strategy, expectations and policy.
- **Risk management** is a cycle of four activities in NIST SP 800-39. SP 800-39 is the guide from the US standards body on how to manage information security risk. The four activities are: **frame** risk (state assumptions, constraints and how much risk is tolerable), **assess** it, **respond** to it, and **monitor** it.
- **Compliance** means that you meet obligations you do not set yourself: laws, regulations, contracts, industry standards. It also means that you keep **evidence** that you met them. Evidence is a record an outsider can check: a log export, a screenshot with a date, a signed approval, a configuration file from version control.

**Who decides.** The Institute of Internal Auditors (IIA) is the professional body for internal auditors. The IIA publishes the **Three Lines Model** (2020; its earlier name was Three Lines of Defense). The model separates roles, not departments:

- The **governing body** (usually the board of directors) is ultimately accountable. It sets direction and **risk appetite**: how much risk the organisation is willing to take to reach its goals.
- **First line** roles deliver the product and own its risks. They include the business leader who owns a system (the **risk owner**) and the engineers who run its controls (the **control owners**). A **control** is any safeguard that reduces risk: a firewall rule, a code review step, an access review.
- **Second line** roles help manage risk with expertise and challenge. They include the **CISO** (chief information security officer, the executive who leads security) and the risk and compliance teams.
- The **third line** is **internal audit**, which gives independent assurance and reports to the governing body, not to the managers it checks.

**Animation: Who decides what about one risk**
1. The board sets risk appetite and oversees; executives run the company within it. Neither writes firewall rules, but both are accountable for whether the rules exist.
2. The CISO and risk team (second line) supply the method: scales, the register, policies. They challenge first-line decisions but do not own the business risk.
3. An engineer finds a weakness and reports it. The risk owner, who owns the system and its budget, decides what to do, within the authority delegated to them.
4. Internal audit (third line) tests whether controls really work and reports to the board directly, so bad news cannot be filtered by the managers it concerns. External auditors and regulators sit outside.

How far can each person go? Organisations write a **delegation of authority**: a rule that says who may accept a risk of a given size. The board does not need to hear about a risk that a team lead can accept. And one engineer must not quietly accept a risk that could make the company fail.

The code below writes that rule as data. It uses a simple 1 to 5 score for likelihood and impact (lesson 2 explains the scales). The thresholds are an example; each organisation sets its own. (CTO means chief technology officer, the executive for technology. CIO means chief information officer, the executive for IT.)

```
# Who may accept a risk, by score: a "delegation of authority"
APPROVERS = [                 # (highest score this role may accept, role)
    (4, "team lead"),
    (9, "risk owner (a director)"),
    (16, "CISO and CTO together"),
    (25, "executive risk committee, reported to the board"),
]

def approver(likelihood, impact):
    score = likelihood * impact          # both on a 1 to 5 scale
    for limit, role in APPROVERS:
        if score <= limit:
            return score, role

for name, l, i in [("verbose logs in staging", 2, 2),
                   ("no MFA on the admin console", 4, 4),
                   ("unpatched internet-facing payment server", 5, 5)]:
    print(name, *approver(l, i), sep=" | ")
```
*A delegation of authority as data. Output:
verbose logs in staging | 4 | team lead
no MFA on the admin console | 16 | CISO and CTO together
unpatched internet-facing payment server | 25 | executive risk committee, reported to the board*

> **warn:** A common misconception is that "security owns security risk". Every framework in this course says otherwise. The **business owner** of a system owns its risk and the decision to accept it. The security team advises, measures and challenges. If the security team silently accepts a risk for the business, nobody with budget or authority knows that the risk exists.

> **key:** Governance decides who decides. Risk management decides what is worth doing. Compliance proves to outsiders that you did what you must do. The three jobs overlap. But a company can be compliant and still badly governed. A company can also be well governed and still suffer a breach.

**Quiz:** A developer finds that the production admin console has no multi-factor login. Under the Three Lines Model, who should decide whether to accept or fix this risk?
A. The developer, because they found it
B. Internal audit, because it is independent
C. The risk owner of the system, within their delegated authority, advised by the CISO's team
D. The external auditor at the next audit

*Answer:* C. The risk owner of the system, within their delegated authority, advised by the CISO's team. First-line owners own their risks and decide on them, with advice and challenge from the second line. Internal audit stays independent for exactly this reason: so that it can judge that decision later. External auditors only report.

**Quiz:** Why does internal audit report to the board (usually its audit committee) and not to the CIO or CISO?
A. So that managers under audit cannot suppress findings about management
B. Because the board writes the security controls
C. Because auditors are second line
D. To save meeting time

*Answer:* A. So that managers under audit cannot suppress findings about management. The IIA model makes third-line independence a principle. Audit is accountable to the governing body and has unrestricted access to people and records. These two things give audit its objectivity.

## Lesson 2: Assessing risk in practice: from asset list to risk register

You already know the vocabulary from the prerequisites. An **asset** is something of value. A **threat** could harm an asset through a **vulnerability**. **Risk** combines how likely that harm is with how bad it would be.

Threat modelling gave you a list of things that could go wrong in one design. Risk assessment takes those lists from every system and ranks them for the whole organisation. Then money and time go to the worst risks first.

Tiny example: a small invoicing company has three assets that matter most. They are the customer database, the checkout service and the source code. Its threat models produce three risks:

- an attacker copies the database through a web flaw,
- someone loses a laptop with source code,
- its single cloud region has an outage.

Which risk comes first?

NIST SP 800-30 Rev. 1 (*Guide for Conducting Risk Assessments*) describes the process in four steps:

1. **Prepare**: set the purpose, scope, assumptions and the scales to use.
2. **Conduct**: identify threat sources and events, vulnerabilities and predisposing conditions. Then determine likelihood, impact and risk.
3. **Communicate** the results to decision makers.
4. **Maintain** the assessment as things change.

This process sits inside the larger SP 800-39 cycle: frame, assess, respond, monitor. The figure follows one risk around that cycle.

**Animation: The risk lifecycle (NIST SP 800-39), one risk at a time**
1. Frame first: what is in scope, what scales mean, and how much risk the board will tolerate (appetite). Without this, two teams scoring the same risk get different answers.
2. Assess: the customer-database risk is scored likelihood 3, impact 5. The score goes into the risk register, the single list of all risks.
3. Respond: 15 is above appetite, so the owner chooses to mitigate (a web application firewall, parameterised queries, alerts). The decision and owner are recorded.
4. Monitor: key risk indicators (KRIs, measurements that warn a risk is growing, such as count of unpatched internet-facing hosts) and quarterly reviews. A new product or a new law sends you back to framing.

**Scales need anchors.** "High likelihood" means nothing until you define it. A practical 5-point scale ties each level to something you can check:

- Likelihood: 1 = less than once in 20 years, 3 = about once in 2 to 5 years, 5 = more than once a year. Level 5 also covers a bug already seen in the wild against systems like ours. An example is a bug on the Known Exploited Vulnerabilities list of CISA (the US Cybersecurity and Infrastructure Security Agency).
- Impact: 1 = under USD 10,000 and no customer effect; 3 = a day of outage or a few thousand records; 5 = over USD 5 million, regulator notification, or loss of a key customer.

These anchors are an example. What matters is that you write them down in the framing step and everyone uses them. NIST SP 800-30 itself uses five qualitative levels (very low to very high) and a lookup table, not multiplication. Multiplying two 1 to 5 numbers is a common company convention, not a standard.

The **risk register** holds all of this. Each entry names the risk, the asset, an owner (a person, not a team), the scores, the chosen treatment and the evidence. Keep the register as a YAML file in version control, not as a spreadsheet that people send around by email. Version control gives you history: who changed a score and why. It also gives you review through pull requests, and a file that a script can check.

```
# risks.yaml: one entry per risk, reviewed every quarter
- id: R-001
  title: Customer DB copied through a web app flaw
  asset: customers-db
  owner: head-of-payments-eng       # a named person in real life
  likelihood: 3                     # 1 rare .. 5 almost certain
  impact: 5                         # 1 negligible .. 5 severe
  treatment: mitigate
  controls: [waf, parameterised-queries, db-egress-alerts]
  due: 2026-12-31
- id: R-002
  title: Laptop with source code lost
  asset: source-code
  owner: it-lead
  likelihood: 3
  impact: 2
  treatment: accept
  accepted_by: cto
  accept_until: 2026-06-30          # acceptances expire
- id: R-003
  title: Single cloud region outage
  asset: checkout-service
  owner: ""                          # nobody owns it yet
  likelihood: 2
  impact: 4
  treatment: transfer
```
*A risk register as YAML. The checker below compares dates against 13 November 2026.*

```
import datetime, yaml

APPETITE = 9                     # board: scores above 9 need a plan
TODAY = datetime.date(2026, 11, 13)

def band(score):
    return ("low" if score <= 4 else "medium" if score <= 9
            else "high" if score <= 16 else "critical")

for r in yaml.safe_load(open("risks.yaml")):
    score = r["likelihood"] * r["impact"]
    problems = []
    if not r.get("owner"):
        problems.append("no owner")
    if score > APPETITE and r["treatment"] == "accept":
        problems.append("accepted above appetite")
    until = r.get("accept_until")
    if r["treatment"] == "accept" and (until is None or until < TODAY):
        problems.append("acceptance expired")
    if r["treatment"] == "mitigate" and not r.get("controls"):
        problems.append("mitigate with no controls")
    print(f'{r["id"]} {score:>2} {band(score):<8} {r["treatment"]:<8}',
          "; ".join(problems) or "ok")
```
*Scoring and hygiene checks (needs PyYAML: pip install pyyaml). Output:
R-001 15 high     mitigate ok
R-002  6 medium   accept   acceptance expired
R-003  8 medium   transfer no owner*

**Animation: The three register entries on a 5 x 5 grid (score = L x I)**
1. Each cell is likelihood x impact. The organisation's appetite is 9: anything above needs a treatment plan approved at the right level.
2. R-001, customer database through a web flaw: L3 x I5 = 15, high. Mitigate.
3. R-002, lost laptop: L3 x I2 = 6, medium, accepted. But the acceptance expired in June; an expired acceptance is an unmanaged risk.
4. R-003, cloud region outage: L2 x I4 = 8. Fine on score, but nobody owns it. A risk without an owner never gets a decision.
5. Simplification warning: L5 x I4 and L4 x I5 both score 20, yet one is a frequent moderate loss and the other a rarer severe one. Ordinal scores hide that; lessons 3 and 4 use money and ranges instead.

> **warn:** A 5 x 5 grid multiplies ordinal numbers (ranks, like 1 to 5). The multiplication treats the gap between 4 and 5 as equal to the gap between 1 and 2. That equal gap is rarely true of real losses. Grids are fine for sorting a long list quickly and for talking to non-specialists. Grids are not fine for deciding whether a USD 300,000 control is worth buying. For that decision, estimate in money.

> **key:** An auditor who asks about risk management wants to see four things:
> 
> - a documented method (scales, appetite),
> - a register with named owners,
> - dated decisions by people with the authority to make them,
> - evidence that you review the register on schedule.
> 
> A register that nobody reviews fails the audit, even if every score is right.

**Quiz:** The CTO accepted risk R-002 until 30 June 2026. It is now November 2026 and nothing changed. What is the correct status?
A. Accepted, because the risk score did not change
B. Closed, because no incident happened
C. Transferred to the CTO personally
D. Unmanaged until someone with authority re-accepts it or treats it, because the acceptance has expired

*Answer:* D. Unmanaged until someone with authority re-accepts it or treats it, because the acceptance has expired. Acceptances expire on purpose, so that someone re-examines the risk as the world changes. After an acceptance expires, nobody currently owns the decision. Reviewers look for exactly this case.

**Quiz:** Two risks score 20 on a 5 x 5 grid: (likelihood 5, impact 4) and (likelihood 4, impact 5). What does that tell you about their expected yearly loss?
A. They are equal
B. Nothing reliable: the scores are ranks, so you need money estimates to compare them
C. The first is always larger
D. The second is always larger

*Answer:* B. Nothing reliable: the scores are ranks, so you need money estimates to compare them. Ordinal levels do not carry magnitudes. Impact 5 might mean ten times impact 4, or twice. Equal grid scores can hide very different expected losses.

## Lesson 3: Putting money on risk: ALE and the FAIR model

Executives fund things in money, not in colours. The oldest money-based measure is **annualised loss expectancy** (ALE): the loss you should expect from a risk in an average year. The US standard FIPS PUB 65 (1979) defined ALE as estimated impact in dollars times estimated frequency per year. Today people usually write ALE with two named parts (NIST IR 8286A uses the first):

- **SLE** (single loss expectancy): what one occurrence costs. Security textbooks compute SLE = asset value x **exposure factor**. The exposure factor is the fraction of the asset's value lost in one event. That split is a later textbook convention, not from FIPS 65.
- **ARO** (annualised rate of occurrence): how many times per year the event happens on average.

Tiny example: company laptops are worth USD 2,000 each. A lost laptop is a total loss (exposure factor 1.0), so SLE = USD 2,000. The company loses about 3 a year, so ARO = 3 and ALE = USD 6,000. A control is worth buying when it lowers ALE by more than it costs. Cable locks at USD 20,000 a year, to save part of USD 6,000, are not worth buying.

Full-disk encryption does not lower this ALE at all, because the company still loses the hardware. A different risk justifies encryption: the data breach that a lost laptop could cause. That risk needs its own SLE.

$$
\text{ALE} = \text{SLE} \times \text{ARO}, \qquad \text{SLE} = \text{asset value} \times \text{exposure factor}
$$
*ALE lets you compare risks with each other and with the yearly cost of a control.*

ALE has two weaknesses. First, single numbers pretend to a precision that nobody has. You do not know that a breach happens 0.42 times a year. Second, an average hides the shape. A risk that costs USD 100,000 every year has the same ALE as a risk that costs USD 10 million once a century. But only one of them can bankrupt you.

**FAIR** (Factor Analysis of Information Risk) addresses both weaknesses. Jack Jones, a former CISO, created FAIR. Two groups publish it. The Open Group (a standards consortium) publishes it as its Risk Taxonomy (O-RT) and Risk Analysis (O-RA) standards. The FAIR Institute also publishes it. FAIR breaks risk into factors that you can estimate separately.

Practitioners usually estimate each factor as a **range** (minimum, most likely, maximum), not as a point. They combine the ranges by simulation (lesson 4). The FAIR standard itself does not mandate a particular distribution or method.

**Animation: The FAIR taxonomy: risk broken into estimable factors**
1. At the top: risk is how often losses happen times how big they are. FAIR calls these loss event frequency (LEF) and loss magnitude (LM).
2. Frequency splits further. TEF (threat event frequency): how often a threat acts against the asset. Susceptibility (older name: vulnerability): chance an attempt becomes a loss.
3. If TEF is hard to estimate directly, split again: how often the threat comes into contact with the asset, times the probability it acts once there.
4. Magnitude: primary loss (response, replacement, downtime) plus secondary loss from others' reactions (regulators, customers, lawyers), which happens only sometimes. FAIR lists six forms of loss.

FAIR's six forms of loss are productivity, response, replacement, fines and judgments, competitive advantage and reputation. The current FAIR Institute standard (v3.0, 2025) renames the old *vulnerability* factor to **susceptibility**. Susceptibility itself comes from threat capability versus resistance strength. This course uses "vulnerability" in code to match older texts.

Why decompose? The parts are easier to estimate honestly than the whole:

- "How often do people try SQL injection on our login page?" Your web application firewall logs have the answer.
- "What fraction of those attempts would succeed?" It depends on testing results and controls.
- "What does incident response cost?" Past incidents and retainer contracts tell you.
- "How big are regulatory fines?" Published enforcement tells you (lessons 13 and 14).

The estimates are **calibrated ranges**. The estimator has training to give a range that they are 90 percent confident contains the true value. A calibrated range replaces a falsely precise single number. A most likely value inside the range sets the peak.

Here is the worked example for the next lessons. Risk: *an attacker copies the customer database through a flaw in the public web application.* The team's estimates are illustrative, for a mid-size SaaS company (SaaS means software as a service):

- TEF (threat event frequency): 0.5 to 6 serious attempts a year, most likely 2.
- Vulnerability: 5 to 40 percent of attempts succeed, most likely 15.
- Primary loss per event (response, forensics, rebuild, downtime): USD 150,000 to 1.5 million, most likely 400,000.
- Secondary loss happens in 60 percent of events (notification, regulator, claims): USD 200,000 to 8 million, most likely 1 million.

A naive ALE uses the most likely values alone:

1. LEF (loss event frequency) = 2 x 0.15 = 0.3 events a year.
2. Loss per event = 400,000 + 0.6 x 1,000,000 = USD 1 million.
3. ALE = USD 300,000.

Remember this USD 300,000 figure.

**Predict:** The naive calculation used only the most likely values. The ranges are lopsided: the maximums are far above the most likely values (8 million versus 1 million). With the whole ranges, will the expected yearly loss be higher than USD 300,000, lower, or about the same?

*Answer:* **Much higher: about USD 750,000** (lesson 4 computes it). The long tail of a skewed range pulls its mean toward the tail.

Take the PERT distribution used here. Its mean for (min, most likely, max) is (min + 4 x most likely + max) / 6. So the secondary loss averages (0.2 + 4 + 8) / 6 = about USD 2.03 million, not 1 million. TEF and vulnerability average 2.42 and 0.175.

An ALE from only the most likely values systematically underestimates skewed risks.

> **key:** ALE = SLE x ARO gives the right *shape* of answer: frequency times magnitude, in money, per year. FAIR keeps that shape. But FAIR estimates each factor as a range and keeps the full distribution. So you can talk about bad years, not only average ones.

**Quiz:** In FAIR, a web application firewall blocks most injection attempts. Which factor does the firewall mainly reduce?
A. Vulnerability (the probability an attempt becomes a loss event)
B. Contact frequency
C. Secondary loss magnitude
D. Probability of action

*Answer:* A. Vulnerability (the probability an attempt becomes a loss event). Attackers still arrive and still try (contact and action), but fewer attempts succeed. Fewer successes means a lower vulnerability factor. Breach notification readiness or encryption would act on magnitude instead.

**Quiz:** Laptop theft: asset value USD 1,500, exposure factor 1.0, about 4 thefts a year. A control costs USD 5,000 a year and halves the theft rate. Based on ALE alone, is the control worth it?
A. Yes, it saves USD 6,000 a year
B. Yes, any control that halves risk is worth it
C. No: ALE falls from USD 6,000 to 3,000, saving USD 3,000 for USD 5,000
D. Cannot compute without FAIR

*Answer:* C. No: ALE falls from USD 6,000 to 3,000, saving USD 3,000 for USD 5,000. SLE = 1,500 and ALE = 1,500 x 4 = 6,000. With the control, ALE = 3,000. Saving 3,000 a year for 5,000 a year loses money. The exception is laptops that hold data whose breach costs more, which would change the SLE.

## Lesson 4: Monte Carlo: simulating 100,000 years of losses

How do you multiply ranges? Pencil arithmetic cannot multiply "2 to 6" by "5 to 40 percent" and keep the shape. **Monte Carlo simulation** does it by brute force. The mathematician Stanislaw Ulam conceived the method in 1946 and developed it with John von Neumann at Los Alamos. Their colleague Nicholas Metropolis suggested the name. Metropolis recalled that Ulam had an uncle who "just had to go to Monte Carlo", the casino town.

The method works like this:

1. Draw one random value from each range.
2. Compute the outcome.
3. Repeat many thousands of times.

The collection of outcomes *is* the distribution of the answer.

Tiny example: roll two dice 10,000 times and count the sums. You get the triangle-shaped distribution of sums without any algebra. Here, each draw is one simulated year of the company's life.

Two ingredients turn the FAIR estimates into random draws.

- **PERT distribution**: a smooth hump between min and max that peaks at the most likely value (ml). PERT takes its name from the Program Evaluation and Review Technique, a project-scheduling method built on three-point estimates. The PERT distribution is a rescaled **beta distribution**. Its shape parameters are a = 1 + 4(ml - min)/(max - min) and b = 1 + 4(max - ml)/(max - min). So its mean is (min + 4 ml + max) / 6.
- **Poisson distribution** (after the French mathematician Simeon Denis Poisson): the number of events in a year when events happen independently at an average rate lambda. With lambda = 0.3, most years have zero events, some have one, and a few have two or more.

```
import math, random, statistics

random.seed(7)

def pert(lo, ml, hi):
    """Sample a PERT (smoothed min / most likely / max) estimate."""
    a = 1 + 4 * (ml - lo) / (hi - lo)
    b = 1 + 4 * (hi - ml) / (hi - lo)
    return lo + random.betavariate(a, b) * (hi - lo)

def poisson(lam):
    """Number of events in one year when the average is lam (Knuth)."""
    k, p, limit = 0, 1.0, math.exp(-lam)
    while True:
        p *= random.random()
        if p <= limit:
            return k
        k += 1

def simulate_year():
    tef = pert(0.5, 2, 6)          # attack attempts per year
    vuln = pert(0.05, 0.15, 0.40)  # chance an attempt becomes a loss event
    loss = 0.0
    for _ in range(poisson(tef * vuln)):
        loss += pert(150e3, 400e3, 1.5e6)        # primary: response, rebuild
        if random.random() < 0.6:                # secondary: fines, claims
            loss += pert(200e3, 1e6, 8e6)
    return loss

years = sorted(simulate_year() for _ in range(100_000))
q = lambda p: years[int(p * len(years)) - 1]
print(f"ALE (mean)      USD {statistics.fmean(years):>12,.0f}")
print(f"median year     USD {q(0.50):>12,.0f}")
print(f"P90 year        USD {q(0.90):>12,.0f}")
print(f"P95 (1 in 20)   USD {q(0.95):>12,.0f}")
print(f"P99 (1 in 100)  USD {q(0.99):>12,.0f}")
print(f"years with no loss: {sum(y == 0 for y in years) / len(years):.1%}")
```
*The whole simulation, standard library only (Python 3). Output with seed 7:
ALE (mean)      USD      751,641
median year     USD            0
P90 year        USD    2,927,038
P95 (1 in 20)   USD    4,177,809
P99 (1 in 100)  USD    6,695,593
years with no loss: 67.0%*

**Animation: One simulated year (seed 17)**
1. Draw this year's attack rate from the TEF range: about 1.9 serious attempts expected.
2. Draw this year's success probability: 31.7 percent, a bad year for the defenders (the range tops out at 40).
3. Expected loss events: 1.946 x 0.3168 = 0.617. The Poisson draw says one event actually happens this year.
4. Primary loss for that event, drawn from 150,000 to 1.5 million: USD 393,683.
5. The roll says secondary loss happens; its draw is large (USD 5.08 million). Total for this year: USD 5.47 million, a top-5-percent year.
6. Repeat 100,000 times with fresh draws, sort the results, and read off the mean and percentiles.

**Animation: Distribution of yearly loss, 100,000 simulated years**
1. Two years in three have no loss at all. A single bar for 'zero' dominates: the typical (median) year costs nothing, which is why breaches surprise people.
2. The loss years spread from under 0.5 million to over 8 million. The mean over all years, the ALE, is about USD 750,000: a number that almost never happens in any single year.
3. The tail: 1 year in 10 costs at least 2.9 million (P90), 1 in 20 at least 4.2 million (P95), 1 in 100 at least 6.7 million (P99). This is what a CFO (chief financial officer) needs to plan cash reserves or insurance.
4. After a control that cuts vulnerability to 2 to 15 percent (most likely 5): 86.7 percent of years are loss-free and the ALE drops to about USD 256,000. Lesson 5 asks whether that is worth its price.

How to read and report the result:

- **ALE (mean)**: about USD 750,000. Different seeds give 735,000 to 755,000 with 100,000 years, so report the ALE rounded. The ALE is the right number to compare with the yearly cost of controls.
- **Percentiles**: P95 means that 95 percent of simulated years were at or below this value. Boards understand language like "A 1-in-20 year costs at least USD 4.2 million".
- **Loss exceedance curve**: for each amount x, plot the probability that a year's loss exceeds x. The curve is the standard FAIR output. It is only the sorted results, read backwards.
- Compare with the naive point estimate of USD 300,000 from lesson 3. The long tails of the ranges more than doubled the expected loss.

> **warn:** Monte Carlo is not magic. Bad ranges give bad results that look precise. The model also assumes that the factors are independent. Here, a bad attack year does not make secondary losses bigger, and that assumption may not hold. Show your inputs with the outputs, say what you assume, and rerun when estimates change.
> 
> This model is a simplification. Real FAIR tools also model multiple loss forms separately, and correlations between factors.

> **key:** Simulate; do not multiply point estimates. The mean of the simulation is the ALE. The percentiles describe bad years. A typical year (the median) may cost nothing at all. That zero median is exactly why risk without numbers is easy to ignore until a loss happens.

**Quiz:** A simulation gives median yearly loss USD 0, mean USD 750,000 and P95 USD 4.2 million. A manager says 'our median is zero, so this risk does not need a budget'. What is wrong?
A. Nothing; the median is the best summary of a typical year
B. The median ignores the tail: one year in three has a loss and one in twenty costs over 4 million, which is what the budget must cover on average and in bad years
C. The mean is wrong because it is not zero
D. Monte Carlo cannot produce a median of zero

*Answer:* B. The median ignores the tail: one year in three has a loss and one in twenty costs over 4 million, which is what the budget must cover on average and in bad years. With rare large losses, the median is often zero. Budgets and control decisions use the mean (the ALE). Reserves or insurance use the tail percentiles.

**Quiz:** Why does the code draw a fresh TEF and vulnerability for every simulated year instead of fixing them once?
A. To make the program slower
B. Because PERT only works for one draw
C. Because the Poisson function requires it
D. Because the true values are uncertain, and drawing them each year spreads that uncertainty into the result

*Answer:* D. Because the true values are uncertain, and drawing them each year spreads that uncertainty into the result. The ranges express uncertainty about the inputs themselves. Sampling the inputs in each iteration carries that uncertainty into the loss distribution. Fixing them once would understate the spread.

## Lesson 5: Treating risk: accept, mitigate, transfer, avoid

After you assess a risk, someone must choose a **response** (another name is risk treatment). NIST SP 800-39 lists the options: **accept**, **avoid**, **mitigate**, and **share or transfer**. Tiny example with the lost-laptop risk:

- *Accept*: decide that the loss is tolerable and do nothing more, on record.
- *Mitigate*: reduce likelihood or impact. Full-disk encryption makes a lost laptop a hardware loss instead of a data breach.
- *Transfer* (or share): move some of the financial impact to someone else, by insurance or by contract.
- *Avoid*: stop the activity that creates the risk. For example, keep no source code on laptops at all, only in cloud development environments.

Two more terms. **Inherent risk** is the risk before your controls. **Residual risk** is what remains after them. Every treatment leaves some residual risk, and someone formally accepts that residual. Treatments also combine: you mitigate, insure part of what remains, and accept the rest.

Back to the worked example from lesson 4: an attacker copies the customer database through a web flaw. The same simulation computes three choices:

- **Accept**: ALE about USD 752,000.
- **Mitigate**: a web application firewall, a yearly penetration test and faster patching, for USD 150,000 a year. These controls cut vulnerability from 5 to 40 percent (most likely 15) down to 2 to 15 percent (most likely 5). Simulated ALE: about USD 256,000.
- **Transfer**: a cyber insurance policy pays each year's losses above a USD 250,000 deductible, up to a USD 3 million limit. Its premium is illustrative: USD 650,000. Insurers charge their expected payout (here about USD 530,000 a year) plus costs and profit.

**Animation: Three treatments for one risk (USD thousands, simulated)**
1. Expected yearly loss you still bear: 752 if you accept, 256 after mitigation, 222 with insurance (the deductible plus anything above the limit).
2. Add what the treatment costs per year: accept 752, mitigate 256 + 150 = 406, insure 222 + 650 = 872. On average, mitigation is cheapest and insurance is the most expensive.
3. But look at a 1-in-100 year (P99 loss you bear): 6,695 accepting, 4,485 mitigated, 3,696 insured. Insurance buys protection from the tail, not a lower average.

A common way to express the mitigation case is **return on security investment** (ROSI). ROSI is the yearly risk reduction minus the yearly cost, divided by the cost. Here (751,600 - 255,600 - 150,000) / 150,000 = 2.31. So the expected return on each dollar spent is about 2.3 dollars of avoided loss, on top of the dollar itself. ROSI is only as good as the estimates that feed it. That dependence is why lesson 4 insisted on ranges.

$$
\text{ROSI} = \frac{(\text{ALE}_{\text{before}} - \text{ALE}_{\text{after}}) - \text{cost}}{\text{cost}} = \frac{(751.6 - 255.6) - 150}{150} \approx 2.31
$$
*Values are in USD thousands per year, from the simulation.*

**Avoid** is often the strongest option and the least used. Suppose the company did not store full card numbers at all, and used a payment provider's tokens instead (lesson 10). Then the card-theft risk and much of the compliance scope disappear together. Avoidance is a product decision, so engineers should take part in that decision.

**Accept** must be explicit, owned and time-boxed. In practice, a company handles the acceptance of a risk that breaks a policy as an **exception**. An exception is a written record of:

- which control the system does not meet, and why,
- which compensating controls are in place (alternative safeguards that reduce the same risk),
- who approved the exception,
- when the exception expires.

```
# exceptions/EX-2026-014.yaml: a time-boxed risk acceptance
id: EX-2026-014
risk: R-007
control_not_met: "TLS 1.2+ on all internal services"
system: legacy-billing-batch
reason: "Vendor library supports TLS 1.0 only; replacement project BILL-88"
compensating_controls:
  - "Host reachable only from billing subnet (security group sg-0b1c)"
  - "Traffic captured and reviewed weekly"
residual_score: 6            # likelihood 2 x impact 3, after compensating controls
requested_by: billing-team-lead
approved_by: vp-engineering  # score 6 is within a director-level limit
approved_on: 2026-09-01
expires_on: 2027-03-01       # forces a fresh decision in six months
```
*A policy exception as a reviewable file. An auditor will sample exceptions. The auditor checks that the approver had the authority, that the compensating controls exist, and that someone renewed or closed each expired exception.*

> **warn:** "Transfer" moves money, not responsibility. An insurer may pay for forensics and claims, and a contract may make a vendor liable. But regulators and customers still hold you accountable for the breach of your data. Also, insurers can deny claims when the controls you declared on the application form were in fact missing (lesson 17).

> **key:** Every risk ends in one of four decisions. Record each decision with an owner and a date. Compare options in money. For the average, use expected yearly loss plus treatment cost. For survival, use tail percentiles. Mitigation usually wins on average; insurance wins on the tail; avoidance can win on both.

**Quiz:** After mitigation, the residual ALE is USD 256,000, and the board's appetite allows that. What should happen next?
A. Nothing; the risk is closed
B. The residual risk must be transferred to insurance
C. The risk owner formally accepts the residual risk, recorded in the register with a review date
D. Mitigate until residual risk is zero

*Answer:* C. The risk owner formally accepts the residual risk, recorded in the register with a review date. Residual risk is never zero. Someone with the authority to accept it accepts it explicitly. Then the organisation reviews it on a schedule.

**Quiz:** Why might a company buy insurance that costs more per year than the expected payout?
A. To reduce the loss it bears in rare catastrophic years, which could threaten its survival
B. Insurance always pays more than it costs
C. Because regulators require all risks to be transferred
D. Because insurance lowers the ALE below mitigation

*Answer:* A. To reduce the loss it bears in rare catastrophic years, which could threaten its survival. Insurance premiums include the insurer's costs and profit, so on average you pay more than you get back. What you buy is a thinner tail. In the 1-in-100 year, the simulated loss you bear drops from 6.7 to 3.7 million.

## Lesson 6: Security economics: how much to spend (the Gordon-Loeb model)

Is there a principled answer to "how much should we spend on protecting this?" Spending nothing leaves the full expected loss. Spending without limit costs more than any loss. The best amount is somewhere in between. In 2002 Lawrence Gordon and Martin Loeb, accounting professors at the University of Maryland, published a simple model of that trade-off. The paper appeared in *ACM Transactions on Information and System Security*, and people now call it the **Gordon-Loeb model**.

Tiny example: a breach of a data set would cost USD 4 million (L). With no extra protection, the data set has a 50 percent chance of a breach this year (v). The expected loss is vL = USD 2 million. How much of that 2 million should you spend to reduce the expected loss?

The model's pieces:

- **L**: the loss if a breach happens.
- **v**: the vulnerability, the probability of a breach with no additional investment (between 0 and 1).
- **z**: the amount you invest in security.
- **S(z, v)**: the breach probability after you invest z. S starts at v when z = 0 and falls as z grows. The fall has **diminishing returns**: the first dollars help most.

The **expected net benefit of investment in information security** (ENBIS) is the reduction in expected loss minus what you spent. The best z maximises ENBIS.

$$
\text{ENBIS}(z) = \big[v - S(z,v)\big]\,L - z, \qquad S^{I}(z,v) = \frac{v}{(\alpha z + 1)^{\beta}}, \qquad S^{II}(z,v) = v^{\alpha z + 1}
$$
*Two example families of breach-probability functions from the paper. Alpha and beta measure how productive security spending is.*

Set the derivative of ENBIS to zero for class I. The result is the optimal investment in closed form:

$$
z^{*}_{I} = \frac{(v \beta \alpha L)^{1/(\beta+1)} - 1}{\alpha}, \qquad z^{*} \le \frac{1}{e}\, vL \approx 0.37\, vL
$$
*If the formula gives a negative number, the best investment is zero. The bound on the right is the paper's headline result for both classes.*

**Animation: Gordon-Loeb class I (beta = 1): net benefit of spending z**
1. v = 0.5, L = 4,000k: expected loss 2,000k. Net benefit peaks at z* = 414k (breach probability drops to 0.354), netting 172k. Spending 1,000k nets zero; more loses money.
2. v = 0.2: the formula gives a negative number, so z* = 0. When an asset is already hard to breach, extra spending of this kind does not pay for itself.
3. v = 0.9: z* = 897k, 25 percent of the 3,600k expected loss, still far below the 1/e cap of 1,324k.
4. Tripling effectiveness (alpha = 0.003) at v = 0.5: z* = 483k, but net benefit jumps to 700k. Better security per dollar matters more than a bigger budget.

```
import math

def optimal_spend(v, L, alpha, beta=1.0):
    """Gordon-Loeb class I: S(z, v) = v / (alpha*z + 1)**beta."""
    z = ((v * beta * alpha * L) ** (1 / (beta + 1)) - 1) / alpha
    return max(0.0, z)              # never spend a negative amount

L, alpha = 4000, 0.001              # loss in USD thousands; effectiveness
for v in (0.2, 0.5, 0.9):
    z = optimal_spend(v, L, alpha)
    print(f"v={v}: spend {z:6.1f}k of expected loss {v*L:6.0f}k "
          f"({z/(v*L):.0%}; cap 1/e = {v*L/math.e:6.1f}k)")
```
*The class I optimum with beta = 1. Output:
v=0.2: spend    0.0k of expected loss    800k (0%; cap 1/e =  294.3k)
v=0.5: spend  414.2k of expected loss   2000k (21%; cap 1/e =  735.8k)
v=0.9: spend  897.4k of expected loss   3600k (25%; cap 1/e = 1324.4k)*

**Predict:** In class II, S = v^(alpha z + 1). Take L = 4,000k and alpha = 0.001. The optimum is about 306k at v = 0.3 and about 471k at v = 0.5. What do you expect at v = 0.7, a more vulnerable asset?

*Answer:* **Zero.** The class II formula is $z^*$ = ln(1 / (-alpha v L ln v)) / (alpha ln v). At v = 0.7 the formula gives a negative value, so the best investment is nothing. In that family, very vulnerable assets are so expensive to protect that each dollar buys little reduction.

Gordon and Loeb's point: optimal spending does **not** always rise with vulnerability. So "protect the most vulnerable things first" is not automatically right. Mid-range vulnerabilities may give the best return.

**Limits.** The model assumes a risk-neutral firm, one asset, one loss amount L, and a known, smooth breach function S. In practice, nobody knows any of these precisely. The 1/e bound also holds only for functions like classes I and II. In 2006 Jan Willemson, an Estonian cryptographer, showed a breach function where the optimal investment comes arbitrarily close to 50 percent of expected loss. With relaxed assumptions, the optimal investment comes arbitrarily close to 100 percent.

The model also counts only the firm's own loss, not harm to customers or society. So the model can justify less security than society would want. Use the model for intuition about diminishing returns, not as a budget formula.

> **key:** Gordon-Loeb's lessons for engineers:
> 
> - Spend where a dollar reduces the most expected loss, not where the scariest weakness is.
> - For the paper's broad families of breach functions, the optimum is at most about 37 percent of expected loss.
> - More effective controls beat bigger budgets.

**Quiz:** Expected loss from a breach is USD 3 million (v = 0.6, L = 5 million). Under the Gordon-Loeb assumptions for classes I and II, what is the most that can be optimal to spend on protection?
A. USD 3 million
B. There is no upper bound
C. About USD 1.84 million (1/e of 5 million)
D. About USD 1.1 million (1/e of 3 million)

*Answer:* D. About USD 1.1 million (1/e of 3 million). The bound is z* at most vL / e = 3,000,000 / 2.718 = about 1.10 million. The bound applies to expected loss vL, not to L.

**Quiz:** Which statement is the model's main limitation in practice?
A. It cannot handle money
B. It needs the breach-probability function S(z, v), which nobody knows precisely for a real organisation
C. It says security spending is never worth it
D. It only applies to class III functions

*Answer:* B. It needs the breach-probability function S(z, v), which nobody knows precisely for a real organisation. The shape of S is an assumption. The model is a way to think about diminishing returns and caps. It is not a calculator that takes a real budget as input.

## Lesson 7: NIST CSF 2.0: six functions, profiles and tiers

Frameworks exist so that every company does not have to invent its own list of "what good looks like". Tiny example: a 40-person startup gets its first enterprise customer. The customer asks "do you follow a recognised security framework?" The cheapest honest answer usually starts with the **NIST Cybersecurity Framework** (CSF). The CSF is free and short, and both engineers and boards can read it.

NIST (the National Institute of Standards and Technology) is the US agency that publishes measurement and technology standards. NIST released CSF 1.0 in 2014 for critical infrastructure. It released CSF 2.0 on 26 February 2024 for organisations of any size or sector (NIST CSWP 29; CSWP means Cybersecurity White Paper). The CSF is voluntary. It describes **outcomes** (what should be true), not how to achieve them.

The **CSF Core** is a hierarchy: 6 **Functions**, 22 **Categories**, 106 **Subcategories**. Each Subcategory has an identifier such as `PR.AA-03` (Function PR = Protect, Category AA = Identity Management, Authentication, and Access Control, item 03: "Users, services, and hardware are authenticated"). The six Functions, in NIST's words:

- **Govern (GV)**: strategy, expectations and policy are established, communicated and monitored. New in 2.0.
- **Identify (ID)**: current cybersecurity risks are understood.
- **Protect (PR)**: safeguards to manage risks are used.
- **Detect (DE)**: possible attacks and compromises are found and analysed.
- **Respond (RS)**: actions regarding a detected incident are taken.
- **Recover (RC)**: assets and operations affected by an incident are restored.

**Animation: CSF 2.0: Govern wraps the other five functions**
1. CSF 1.1 had five functions in a loop: know your assets and risks, protect them, detect attacks, respond, recover. Recovery feeds lessons back into identification.
2. CSF 2.0 adds Govern at the centre: six categories covering organisational context, risk strategy (including appetite, GV.RM-02), roles, policy, oversight and supply chain risk.
3. An incident walks the outer loop: Detect (alerts), Respond (contain, notify stakeholders: RS.CO-02), Recover (restore). Govern decides in advance who may declare an incident and who tells the regulator.

Two tools make the CSF practical.

- A **Profile** is a selection of Subcategories with a state. A **Current Profile** says which outcomes you achieve now. A **Target Profile** says which outcomes you have chosen and prioritised. The gap between the two profiles is your roadmap. NIST also publishes Community Profiles for sectors.
- **Tiers** describe how rigorous your risk governance and management practices are overall: Partial (Tier 1), Risk Informed (Tier 2), Repeatable (Tier 3), Adaptive (Tier 4). Tiers are not a maturity score to maximise. A small company may sensibly target Tier 2.

The code below keeps a slice of a profile as data. It prints the gaps, largest first, with their owners. The 0 to 2 scale is an internal choice. The CSF does not prescribe a scoring scale for Subcategories.

```
# A slice of a CSF 2.0 organizational profile: current vs target
# 0 = not done, 1 = partly, 2 = done (an internal scale; CSF does not prescribe one)
PROFILE = {
    "GV.RM-02": ("Risk appetite and tolerance statements",   0, 2, "CEO"),
    "GV.SC-07": ("Supplier risks assessed and monitored",    1, 2, "procurement"),
    "ID.AM-02": ("Software and services inventory",          1, 2, "platform"),
    "PR.AA-03": ("Users, services, hardware authenticated",  2, 2, "IAM team"),
    "PR.DS-11": ("Backups created, protected and tested",    1, 2, "SRE"),
    "DE.CM-09": ("Runtime environments monitored",           1, 1, "SRE"),
    "RS.CO-02": ("Stakeholders notified of incidents",       0, 2, "legal + CISO"),
}

gaps = [(target - current, sid, name, owner)
        for sid, (name, current, target, owner) in PROFILE.items()
        if current < target]
for size, sid, name, owner in sorted(gaps, reverse=True):
    print(f"{sid:9} gap {size}  {name:42} owner: {owner}")
```
*A CSF profile slice as code. Output: RS.CO-02 gap 2 (legal + CISO), GV.RM-02 gap 2 (CEO), then PR.DS-11, ID.AM-02 and GV.SC-07 with gap 1. We shortened the names from the official subcategory text.*

**What an assessor looks for.** The CSF is not certifiable: there is no "CSF certificate". A customer, regulator or board may ask how you align with the CSF. They then want three things:

- the current and target profiles
- evidence for the outcomes you claim (the same kinds of evidence as for ISO 27001 certification or a SOC 2 report, lessons 8 and 9)
- a dated plan for the gaps

NIST publishes official **informative references** from CSF 2.0 to SP 800-53 (the US federal control catalogue), ISO/IEC 27001:2022 and CIS Controls v8.1. Informative references are mappings. NIST publishes them through its OLIR programme (Online Informative References). These mappings are how one set of controls can answer several frameworks (lesson 11).

> **warn:** Misconception: "we implemented the CSF". The CSF lists outcomes, not controls, so you cannot install it. To say you *use* the CSF means that you have profiles, owners for the gaps and a review cycle. A slide with the six function names is not alignment.

> **key:** CSF 2.0 has six Functions: Govern, Identify, Protect, Detect, Respond, Recover. It has 22 categories and 106 subcategories. Current and target profiles define your roadmap, and tiers describe rigour. The CSF is voluntary, outcome-based and free. These qualities make the CSF the common language between engineers, executives and other frameworks.

**Quiz:** Which CSF 2.0 Function contains the subcategory 'Risk appetite and risk tolerance statements are established, communicated, and maintained'?
A. Govern
B. Identify
C. Protect
D. Recover

*Answer:* A. Govern. The subcategory is GV.RM-02, in the Risk Management Strategy category of Govern. Appetite is a governance decision. That is why 2.0 moved such outcomes into the new function.

**Quiz:** A startup is at Tier 2 (Risk Informed) and its board asks whether to target Tier 4 (Adaptive) next year. What is the best answer?
A. Yes, higher tiers are always required
B. You need Tier 4 for a CSF certificate
C. Tiers are not a score to maximise. Choose the tier that fits the risk and resources, and close the profile gaps that matter most
D. Tiers measure the number of subcategories implemented

*Answer:* C. Tiers are not a score to maximise. Choose the tier that fits the risk and resources, and close the profile gaps that matter most. NIST says that tiers characterise the rigour of risk governance and management. Organisations pick a target that fits their context. There is no CSF certificate.

## Lesson 8: ISO/IEC 27001: an ISMS, Annex A and the certification audit

Tiny example: a European bank will only buy your software if you hold an **ISO/IEC 27001 certificate**. Two bodies publish the standard jointly. ISO is the International Organization for Standardization. Its short name comes from the Greek *isos*, equal, chosen so that the name is the same in every language. IEC is the International Electrotechnical Commission.

The current edition is ISO/IEC 27001:2022, published 25 October 2022. A small 2024 amendment adds climate change as an issue to consider in clauses 4.1 and 4.2.

Unlike the CSF, ISO/IEC 27001 is **certifiable**: an accredited certification body audits you and issues a certificate.

The certificate does not say that you are secure. It says that you run an **ISMS** (information security management system). An ISMS is a management process. In the standard's words, an ISMS preserves the confidentiality, integrity and availability of information by applying a risk management process and gives confidence to interested parties that risks are adequately managed.

The requirements sit in clauses 4 to 10, the same structure as other ISO management system standards:

- **4 Context**: what the organisation is, who cares (customers, regulators), and the ISMS **scope** (which products, sites, teams).
- **5 Leadership**: top management commits, sets the security policy, assigns roles.
- **6 Planning**: risk assessment and risk treatment (lessons 2 to 5), security objectives, and planning of changes (6.3, new in 2022).
- **7 Support**: resources, competence, awareness, communication, documented information.
- **8 Operation**: run the risk process and the treatment plan in practice.
- **9 Performance evaluation**: monitoring and measurement, **internal audit**, **management review**.
- **10 Improvement**: nonconformities, corrective action, continual improvement.

**Annex A** is a reference list of 93 controls, down from 114 in the 2013 edition. Of the 93 controls, 11 are new. The companion standard ISO/IEC 27002:2022 describes the controls in detail. Annex A groups them into four themes: organisational (5.x), people (6.x), physical (7.x) and technological (8.x). Examples: 5.19 information security in supplier relationships, 6.3 awareness, education and training, 8.8 management of technical vulnerabilities, 8.24 use of cryptography, 8.28 secure coding.

Annex A is not a checklist you must fully implement. Clause 6.1.3 requires these steps:

1. Choose risk treatment options.
2. Determine the controls necessary.
3. Compare them with Annex A, so that you do not overlook a control.
4. Produce a **Statement of Applicability** (SoA).

The SoA lists each necessary control, why you include it and whether you have implemented it. For each Annex A control you exclude, the SoA gives the reason.

```
# Statement of Applicability (excerpt)
- control: "A.5.23 Information security for use of cloud services"
  applicable: true
  reason: "All production runs on AWS (risk R-003, R-011)"
  implemented: true
  evidence: [cloud-security-standard-v3.pdf, aws-config-conformance-report]
- control: "A.7.4 Physical security monitoring"
  applicable: false
  reason: "No offices or data centres in scope; cloud provider's
           physical controls covered by its ISO 27001 certificate"
- control: "A.8.28 Secure coding"
  applicable: true
  reason: "We develop software (risks R-001, R-009)"
  implemented: partial
  evidence: [sast-ci-logs, secure-coding-training-records]
  plan: "Extend SAST to mobile repos by 2027-03 (owner: mobile lead)"
```
*A Statement of Applicability in YAML. Auditors read the SoA first. Every exclusion needs a reason they can verify, and every 'implemented' needs evidence.*

**Animation: The certification cycle (typical, in months)**
1. Build the ISMS: scope, risk assessment, SoA, policies, controls. Then run one internal audit and one management review, because the auditor will ask to see both.
2. Stage 1: a readiness review of documentation and scope. Stage 2: the full assessment against all requirements and controls, with interviews and evidence sampling. Nonconformities must be corrected.
3. The certificate is valid for three years, kept alive by surveillance audits in years one and two and a recertification audit in year three. Between audits, the ISMS must keep running.

**What the auditor asks an engineer.** Auditors sample. Expect requests like these:

- "show me the access review for production for last quarter and the tickets for removed users"
- "pick three changes from this list; show approval and testing for each"
- "show the vulnerability scan for this date and how the critical findings were handled"
- "this control is excluded in the SoA; why?"

Auditors grade findings as major or minor **nonconformities** (a requirement not met). Each nonconformity needs a corrective action with a root cause.

The 2013 edition is gone. Certification bodies had to move all clients to the 2022 edition by 31 October 2025. So any certificate you see now should say 2022.

> **warn:** Check the **scope** on any certificate a vendor shows you. A certificate that covers "the corporate office in Lisbon" says nothing about the SaaS product you are buying. Ask for the certificate and the SoA, or at least the scope statement. Also check that the issuing body has accreditation.

> **key:** ISO 27001 certifies a management system: risk assessment, treatment, a Statement of Applicability against 93 Annex A controls, internal audit, management review and continual improvement. A certificate lasts three years, with a surveillance audit each year. Everything else depends on two documents: the SoA and your risk register.

**Quiz:** A company excludes Annex A control 7.4 (physical security monitoring) in its SoA. When is that acceptable?
A. Never; all 93 controls are mandatory
B. When the company justifies the exclusion, for example: no premises in scope, and the cloud provider's physical controls are covered elsewhere
C. Only if the CEO signs it
D. Only in the first year of certification

*Answer:* B. When the company justifies the exclusion, for example: no premises in scope, and the cloud provider's physical controls are covered elsewhere. Clause 6.1.3 d) requires a justification for each excluded Annex A control. A justified exclusion is fine. An unjustified exclusion is a nonconformity.

**Quiz:** Which statement about an ISO/IEC 27001 certificate is true?
A. It proves that the company has never had a breach
B. It replaces the need for a risk register
C. It certifies every product the company sells
D. It shows that an accredited body found the ISMS, within the stated scope, meets the standard's requirements. Surveillance audits keep the certificate valid

*Answer:* D. It shows that an accredited body found the ISMS, within the stated scope, meets the standard's requirements. Surveillance audits keep the certificate valid. The certificate is about the management system within its scope. Breaches can still happen. The question is whether the company manages risk systematically.

## Lesson 9: SOC 2: trust services criteria, Type I vs II, and your evidence

Tiny example: the procurement team of a US enterprise customer sends a security questionnaire. One line sits at the top: "Please provide your most recent SOC 2 Type II report." In North America, this report is the most common way for a service company to prove its controls to customers.

**SOC 2** means System and Organization Controls 2. (SOC 1 covers controls relevant to customers' financial reporting.) SOC 2 is an **attestation** report. An independent CPA firm (certified public accountants) examines management's description of its system and its controls, and gives an opinion.

The AICPA (American Institute of Certified Public Accountants) sets the attestation standards for this work (AT-C section 105 and 205). The AICPA also sets the **Trust Services Criteria** (TSC, 2017, with revised points of focus in 2022). The auditor measures the controls against these criteria.

There is no pass or fail certificate. The deliverable is a report with the auditor's opinion and any exceptions the auditor found.

The criteria cover five **categories**. Every report includes **security**. **Availability**, **processing integrity**, **confidentiality** and **privacy** are optional. Security is the **common criteria** (CC), in two groups:

- CC1 control environment, CC2 communication and information, CC3 risk assessment, CC4 monitoring of controls, CC5 control activities. These series align with the 17 principles of the 2013 COSO internal control framework. COSO (the Committee of Sponsoring Organizations of the Treadway Commission) defines internal control for US companies.
- Extra series for IT: CC6 logical and physical access controls, CC7 system operations, CC8 change management, CC9 risk mitigation (including vendors, CC9.2).

The criteria say *what* the company must achieve. For example, CC8.1 says that changes are authorised, designed, developed, configured, documented, tested, approved and implemented. The company writes its own controls to meet the criteria.

**Type I versus Type II** is the difference that matters most.

- A **Type I** report says the system description is fair and the controls were **suitably designed** *as of a point in time*. A Type I report shows the controls exist on one day.
- A **Type II** report adds whether the controls **operated effectively throughout a period** of time. The period is commonly 6 or 12 months, and the company agrees the length with the auditor. The auditor samples evidence across the whole period.

A Type I is a reasonable first step for a young company. But customers who know the difference will ask for Type II. A control that existed on one day may not have run on any other.

**Animation: Type I is a snapshot; Type II samples a whole period**
1. Month 3: controls are designed and in place. A Type I report tests design and implementation as of that date only.
2. A Type II covers a period, here months 3 to 12. The auditor picks samples across it: changes, joiners and leavers, quarterly access reviews, alerts.
3. In month 7 the quarterly access review was skipped during a reorganisation. The sample hits it: the report lists an exception, and customers will read it.

**The evidence engineers produce.** For a typical SaaS company, most SOC 2 evidence is engineering output:

- **Change management (CC8.1)**: pull requests with an approving review by someone other than the author, passing CI, and a link to a ticket. Also branch protection settings that prove the merge could not bypass review.
- **Logical access (CC6.1 to CC6.3)**: SSO and MFA configuration exports; joiner and leaver tickets matched to account creation and removal times; quarterly access reviews with the reviewer's sign-off.
- **Operations (CC7.1 to CC7.4)**: vulnerability scan results and remediation tickets; alert rules and an example of an alert that someone triaged; incident tickets and post-mortems.
- **Availability (A1.2)**, if in scope: backup job logs and a dated restore test.

> **tip:** Design controls so that evidence appears automatically: required reviews enforced by branch protection, access granted only through an identity provider, tickets linked from commits. Then evidence collection is an export, not a long search through old records. Keep a **control-to-evidence map** (lesson 11) so that each control names its evidence and owner.

> **warn:** Read two sections of any vendor's SOC 2: the **exceptions** and the **complementary user entity controls** (CUECs). Exceptions are where the auditor found a control did not operate. CUECs are controls the vendor assumes *you* perform. For example: "customers are responsible for enabling MFA for their users". If you do not perform them, the vendor's report does not cover that risk.

> **key:** SOC 2 is a CPA's opinion on your controls against the Trust Services Criteria. Type I: designed and in place on a date. Type II: operating effectively over a period, tested by sampling. Most of the evidence is ordinary engineering records, if your process creates them.

**Quiz:** During a Type II period, an engineer is under pressure in an outage and merges a hotfix without review. What should happen so that the audit treats the hotfix correctly?
A. Delete the commit history
B. Nothing; auditors do not look at hotfixes
C. Follow the documented emergency change procedure: record the reason, get a retrospective review and approval soon after, and keep the ticket
D. Rewrite the change as a Type I control

*Answer:* C. Follow the documented emergency change procedure: record the reason, get a retrospective review and approval soon after, and keep the ticket. Emergency changes are normal, but undocumented ones are exceptions. A defined emergency process with retrospective approval is a control the auditor can test.

**Quiz:** A vendor offers a SOC 2 Type I report dated 14 months ago. What does it tell you?
A. That its controls were suitably designed and in place on one date 14 months ago, and nothing about whether they operated since
B. That its controls worked for the last 14 months
C. That it is ISO 27001 certified
D. That it passed a PCI assessment

*Answer:* A. That its controls were suitably designed and in place on one date 14 months ago, and nothing about whether they operated since. Type I is a point-in-time design opinion. For operating effectiveness you need a Type II that covers a recent period. You also need a bridge letter for the gap since the period ended.

## Lesson 10: PCI DSS v4: the cardholder data environment and scoping

Tiny example: your shop takes card payments. If a card number touches your servers, a set of contractual rules follows it: the **PCI DSS** (Data Security Standard). The card brands set these rules through the **PCI SSC** (Payment Card Industry Security Standards Council, founded by the major card brands). PCI DSS is not a law. The contracts between merchants, their banks (acquirers) and the card brands enforce it. The brands decide who must validate compliance and how.

Versions:

- The PCI SSC published v4.0 in 2022.
- v3.2.1 retired on 31 March 2024.
- v4.0.1 (June 2024) is a limited revision with no new or deleted requirements.
- v4.0 retired at the end of 2024.

Requirements that v4.0 first introduced as best practices became mandatory on 31 March 2025.

The 12 principal requirements, grouped as the standard groups them:

- **Network and systems**: 1 network security controls; 2 secure configurations.
- **Protect account data**: 3 protect stored account data; 4 strong cryptography in transit over open, public networks.
- **Vulnerability management**: 5 anti-malware; 6 secure systems and software.
- **Access control**: 7 restrict access by business need to know; 8 identify users and authenticate access; 9 restrict physical access.
- **Monitor and test**: 10 log and monitor all access; 11 test security regularly.
- **Policy**: 12 support information security with organisational policies and programmes.

Two data types matter:

- **Cardholder data** (CHD): at least the primary account number (PAN), the long card number.
- **Sensitive authentication data** (SAD): full magnetic stripe or chip data, the card verification code, PINs.

Requirement 3.3.1: SAD is not stored after authorisation, *even if encrypted*. Requirement 3.5.1: PAN is rendered unreadable anywhere it is stored.

**Scope is everything in PCI.** The PCI glossary defines the **cardholder data environment** (CDE) as:

- the system components, people and processes that store, process or transmit CHD or SAD
- plus system components that do not touch card data but have unrestricted connectivity to components that do

Systems that can affect the security of the CDE are in scope too: a jump host, the identity provider, the log server.

Segmentation (isolating the CDE from the rest of the network) is not itself required. But the standard strongly recommends segmentation. Without it, in a so-called flat network, the entire network is in scope. Requirement 12.5.2 also makes you document and confirm scope at least every 12 months and after significant changes. That work includes finding card data outside where you think it is.

**Animation: Shrinking PCI scope: flat network, segmentation, then tokenisation**
1. Flat network: card numbers reach the app and the database, and nothing separates them from offices or analytics. Every system here is in PCI scope, laptops included.
2. Segmentation: firewall rules isolate the CDE so offices cannot reach it, and analytics gets data with card numbers removed. Those systems leave scope. Admin and logging systems stay in scope: they can affect CDE security.
3. Tokenisation: the card fields come from the payment provider in an iframe (an embedded frame), so the card number goes straight to the PSP (payment service provider); you store only a token. The database leaves scope. This is risk avoidance (lesson 5).
4. But the page that loads the iframe is still yours. If an attacker changes a script on it, they can capture what customers type. That is why requirements 6.4.3 and 11.6.1 target payment page scripts.

**A real case: British Airways, 2018.** The UK Information Commissioner's Office (ICO) described the attack in its penalty notice:

1. From 22 June 2018, an attacker used a supplier employee's stolen credentials for a Citrix remote access gateway. The gateway had no multi-factor authentication.
2. The attacker found a domain administrator password in plain text.
3. The attacker modified a JavaScript file on BA's website. The changed file also sent the card details that customers typed to `BAways.com`, an attacker-controlled domain.
4. The theft ran from 21 August until 5 September 2018, when a third party told BA.

The attack affected about 429,612 customers and staff. For 244,000 of them, the name, address, card number and CVV (card verification value) leaked.

PCI DSS v4 answers exactly this pattern.

- **6.4.3**: you authorise every script on payment pages, assure its integrity, and keep an inventory with a justification for each script.
- **11.6.1**: a change- and tamper-detection mechanism alerts on unauthorised changes to the scripts and security-relevant HTTP headers of the payment page *as received by the browser*. The mechanism runs at least weekly, or at a frequency that a targeted risk analysis sets.

```
"""Weekly job (PCI DSS 6.4.3 / 11.6.1 idea): compare the scripts the payment
page actually serves with the approved inventory."""
import hashlib
from html.parser import HTMLParser

APPROVED = {   # src -> (business justification, sha256 of approved content)
    "/static/checkout.js": ("our checkout logic",
                            hashlib.sha256(b"// v42").hexdigest()),
    "https://js.payments.example/v3/": ("PSP card fields", None),  # vendor-managed
}

class Scripts(HTMLParser):
    def __init__(self):
        super().__init__(); self.found = []
    def handle_starttag(self, tag, attrs):
        if tag == "script":
            self.found.append(dict(attrs).get("src", "<inline>"))

def check(page_html, fetch):
    p = Scripts(); p.feed(page_html)
    for src in p.found:
        if src not in APPROVED:
            print("ALERT unapproved script:", src)
            continue
        why, expected = APPROVED[src]
        if expected and hashlib.sha256(fetch(src)).hexdigest() != expected:
            print("ALERT approved script changed:", src)
        else:
            print("ok", src, "-", why)

page = """<script src="/static/checkout.js"></script>
<script src="https://js.payments.example/v3/"></script>
<script src="https://cdn.stats-collector.example/a.js"></script>"""
check(page, fetch=lambda src: b"// v42")   # pretend download
```
*The idea behind 6.4.3 and 11.6.1 in miniature. Output: two ok lines, then ALERT unapproved script: https://cdn.stats-collector.example/a.js. This check is simplified. Real tools load the page in a browser, because other code can inject scripts after the HTML arrives.*

**Key requirements engineers meet most:**

- **8.4.2**: MFA for all non-console access into the CDE. PCI's FAQ adds: if someone can use access to an out-of-CDE component to connect into the CDE, MFA is required there too.
- **6.3.3**: critical or high-security patches (as ranked under 6.3.1) installed within one month of release.
- **10.2.1**: audit logs enabled and active for all system components and cardholder data.
- **11.3.1**: internal vulnerability scans at least every three months.
- **12.10.1 and 12.10.2**: an incident response plan, reviewed and tested at least once every 12 months.

The way you show compliance depends on volume and the brands' rules:

- Large merchants get an on-site assessment by a **QSA** (Qualified Security Assessor), who produces a **Report on Compliance** (ROC).
- Smaller merchants fill in a **Self-Assessment Questionnaire** (SAQ).
- Both come with an **Attestation of Compliance** (AOC).

> **warn:** Card data leaks into places nobody planned. Examples: support call recordings with spoken CVVs (PCI FAQ 1210 says such recordings violate 3.3.1), debug logs that print request bodies, analytics events, spreadsheets. So scoping means that you search for card numbers everywhere. Do not trust the architecture diagram.

> **key:** PCI DSS is a contractual standard with 12 requirements. Scope is the CDE plus anything connected to it or able to affect it. So reduce scope first: segment the network. Better still, never touch card numbers: tokenise with a payment provider. You must inventory and watch what remains on your side, especially the payment page's scripts.

**Quiz:** You moved card entry to a payment provider's hosted iframe and store only tokens. Which statement is right?
A. You are now out of PCI DSS entirely
B. You must now store CVV codes to match tokens
C. Only the payment provider must patch anything
D. Your scope shrinks a lot. But the page that hosts the iframe and the systems that serve the page still matter, because a modified script on that page can capture card data

*Answer:* D. Your scope shrinks a lot. But the page that hosts the iframe and the systems that serve the page still matter, because a modified script on that page can capture card data. Tokenisation removes stored card data from your systems. But the merchant still controls the page and its scripts. That page is the BA-style attack path, which 6.4.3 and 11.6.1 address.

**Quiz:** Requirement 3.3.1 says that you must not store sensitive authentication data after authorisation. A developer proposes to keep CVV codes encrypted with a strong key 'for retries'. Is that allowed?
A. Yes, if encrypted with AES-256
B. No: you must not store SAD after authorisation, even if encrypted
C. Yes, for up to 30 days
D. Only for SAQ merchants

*Answer:* B. No: you must not store SAD after authorisation, even if encrypted. The requirement explicitly says 'even if encrypted'. Retry flows must use the provider's tokens or stored-credential mechanisms instead.

## Lesson 11: One control, many frameworks: CIS Controls, HIPAA and the crosswalk

A tiny example: one company sells to a hospital, so HIPAA applies. It takes card payments, so PCI DSS applies. It has a SOC 2 report for US customers and an ISO 27001 certificate for European ones. Suppose each framework got its own controls and its own evidence. Then engineers would spend their year answering auditors.

The fix is a **crosswalk**: a mapping from each internal control to every framework requirement it satisfies. With a crosswalk, you build a control once and reuse its evidence everywhere.

First, we look at two more frameworks.

**CIS Controls v8** is a prioritised list of security controls. CIS is the Center for Internet Security, a US nonprofit. The list has 18 Controls and 153 **Safeguards** (the specific actions inside the controls). CIS published v8 in May 2021. Version 8.1, from June 2024, added a Govern function to align with CSF 2.0.

CIS groups the Safeguards into **Implementation Groups**:

- IG1 has 56 safeguards, which CIS defines as *essential cyber hygiene*. These are the minimum every organisation should do.
- IG2 builds on IG1.
- IG3 is all of them.

The first controls show the order of priorities:

1. Inventory of enterprise assets
2. Inventory of software assets
3. Data protection
4. Secure configuration
5. Account management
6. Access control management
7. Continuous vulnerability management
8. Audit log management

Later ones include 11 data recovery, 14 security awareness, 15 service provider management, 17 incident response and 18 penetration testing.

CIS is the most practical starting list for a small team. It says what to do first.

**HIPAA** is the US Health Insurance Portability and Accountability Act of 1996. Its **Security Rule** covers electronic protected health information (ePHI). The rule is 45 CFR Part 164, Subpart C (CFR is the Code of Federal Regulations). It requires administrative safeguards (164.308), physical safeguards (164.310) and technical safeguards (164.312).

The Security Rule starts with risk. Section 164.308(a)(1)(ii)(A) requires an accurate and thorough **risk analysis**. Part (B) requires risk management.

HIPAA specifications are **required** or **addressable**. Addressable does not mean optional. You assess whether the specification is reasonable and appropriate. If you do not implement it, you document why. You also implement an equivalent alternative where reasonable. Encryption at rest (164.312(a)(2)(iv)) is addressable.

Some companies handle ePHI for a covered entity (an organisation that HIPAA covers directly, such as a hospital). These companies are **business associates**, and they need a business associate agreement.

HHS (the US Department of Health and Human Services) enforces HIPAA. HHS proposed a substantial update to the Security Rule in January 2025. As of late 2026, HHS has not finalised the update.

**Animation: Crosswalk: how each framework covers eight common controls**
1. 0 = not specifically addressed, 1 = an outcome or principle you implement your own way, 2 = a specific requirement (a technology, frequency or deadline). Simplified: a reading of each text, not an official mapping.
2. PCI DSS is the most prescriptive column: MFA into the CDE (8.4.2), PAN unreadable at rest (3.5.1), critical patches within a month (6.3.3), training yearly (12.6.3), IR plan tested yearly (12.10.2).
3. Gaps are informative: PCI has no general backup requirement (its focus is card data), and HIPAA has no explicit patching standard (it falls under risk management). CIS sets frequencies: monthly patching, weekly backups.
4. One MFA control can satisfy every column at once if it is built to the strictest one (PCI's). Build to the most prescriptive requirement, then map it everywhere.

The control-to-evidence map below is the working document of a multi-framework programme. Each internal control has:

- one statement
- one owner
- its mappings (CSF subcategory, ISO Annex A control, SOC 2 criterion, PCI requirement, HIPAA section)
- the evidence that proves it, with the collection method and frequency

The map lives in version control, so it is also input to automation. For example, lesson 12's CI check and nightly snapshot are the evidence for `SC-ENC-01`.

```
# controls.yaml: one control, many framework claims
- id: AC-MFA-01
  statement: "All human access to production and the CDE requires phishing-resistant MFA"
  maps_to: {csf: PR.AA-03, iso27001: "A.8.5", soc2: CC6.1, pci: "8.4.2", hipaa: "164.312(d)"}
  owner: iam-team
  evidence:
    - {what: "IdP policy export showing MFA required", how: automated, every: daily}
    - {what: "MFA exemptions with approvals", how: automated, every: monthly}
- id: SC-ENC-01
  statement: "Data stores holding customer data are encrypted at rest with KMS keys"
  maps_to: {csf: PR.DS-01, iso27001: "A.8.24", soc2: CC6.1, pci: "3.5.1", hipaa: "164.312(a)(2)(iv)"}
  owner: platform-team
  evidence:
    - {what: "CI policy check logs on every Terraform pull request", how: automated, every: change}
    - {what: "Nightly bucket encryption snapshot", how: automated, every: daily}
- id: VM-PATCH-01
  statement: "Critical vulnerabilities on in-scope systems are patched within 30 days"
  maps_to: {csf: ID.RA-01, iso27001: "A.8.8", soc2: CC7.1, pci: "6.3.3"}
  owner: each-service-owner
  evidence:
    - {what: "Scanner findings, first-seen and fixed dates", how: automated, every: weekly}
    - {what: "Approved exceptions for anything older than 30 days", how: manual, every: monthly}
- id: IR-PLAN-01
  statement: "Incident response plan is reviewed and exercised every 12 months"
  maps_to: {csf: ID.IM-04, iso27001: "A.5.24", soc2: CC7.4, pci: "12.10.2", hipaa: "164.308(a)(6)"}
  owner: security-team
  evidence:
    - {what: "Tabletop report: date, attendees, actions", how: manual, every: yearly}
```
*A control-to-evidence mapping table. One MFA control answers five frameworks. Auditors from each framework sample the same evidence.*

> **tip:** Official mappings exist. Where possible, use them over home-made ones. NIST publishes CSF 2.0 informative references to SP 800-53, ISO/IEC 27001:2022 and CIS Controls v8.1. CIS also publishes its own mappings. Mapping is many-to-many and often partial. So record *why* a control satisfies a requirement, not only the ID.

> **key:** Do not run one programme per framework. Instead:
> 
> 1. Write each control once.
> 2. Build it to the strictest applicable requirement.
> 3. Map it to every framework it satisfies.
> 4. Attach evidence that a system collects automatically.
> 
> If you have nothing, start from CIS IG1. Use the crosswalk to answer everyone else.

**Quiz:** Your company must meet HIPAA and PCI DSS. HIPAA makes encryption at rest addressable. PCI DSS requires the PAN to be unreadable wherever you store it. How should you design the encryption control?
A. One control built to the stricter requirement, mapped to both, with one set of evidence
B. Two separate controls with separate evidence
C. Skip it for HIPAA because addressable means optional
D. Only encrypt the card data and document nothing else

*Answer:* A. One control built to the stricter requirement, mapped to both, with one set of evidence. The point of a crosswalk is to build once to the strictest requirement, then map the control. Addressable is not optional. If you do not implement it, you need a documented reason and an equivalent alternative.

**Quiz:** A five-person startup has no security programme. It asks where to start. Which first step is the most sensible?
A. Buy an ISO 27001 certification audit immediately
B. Write a 200-page policy library
C. Implement CIS Controls IG1 (essential cyber hygiene), starting with asset and software inventories
D. Run a red team exercise

*Answer:* C. Implement CIS Controls IG1 (essential cyber hygiene), starting with asset and software inventories. CIS designed IG1 as the minimum baseline every organisation should implement. Its first controls (inventories) make everything else possible. Certification comes later, when there is a programme to certify.

## Lesson 12: Compliance as code: policy checks in CI and automatic evidence

Most audit pain comes from two questions. Auditors ask them months after the fact: "was this control in place the whole year?" and "show me". Screenshots collected the week before the audit are a slow and unconvincing answer. **Compliance as code** turns a control into a program. The program has two parts: a policy check that runs on every change, and a job that saves evidence automatically.

A tiny example. The company standard says "all storage buckets holding company data are encrypted with keys we manage in KMS" (AWS Key Management Service). An engineer adds a new bucket for CSV exports and forgets the encryption block. Without automation, someone finds the gap at the next audit, if ever. With automation, the pull request fails within a minute.

Here are the pieces, on AWS (Amazon Web Services) with **Terraform**. Terraform is HashiCorp's infrastructure-as-code tool: you describe cloud resources in files, and Terraform makes the cloud match.

1. `terraform plan -out=plan.bin` computes the changes a pull request would make.
2. `terraform show -json plan.bin` turns the plan into documented, machine-readable JSON. Its `resource_changes` list has one entry per resource. Each entry has the `address`, the `type`, the planned `actions` and the values `after` the change.
3. A policy program reads that JSON. If the plan breaks any rule, the program exits non-zero. A non-zero exit fails the CI job (continuous integration: the automated checks on every change).

Since version 4 of the AWS provider, bucket encryption is a separate resource (`aws_s3_bucket_server_side_encryption_configuration`) linked to its bucket. So the check must join the two resources.

```
resource "aws_s3_bucket" "invoices" { bucket = "acme-invoices" }
resource "aws_s3_bucket_server_side_encryption_configuration" "invoices" {
  bucket = aws_s3_bucket.invoices.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.data.arn
    }
  }
}
resource "aws_s3_bucket" "exports" { bucket = "acme-exports" }   # forgot one
```
*main.tf: two buckets, one encryption configuration. The exports bucket has no encryption configuration.*

```
{
  "format_version": "1.2",
  "resource_changes": [
    {"address": "aws_s3_bucket.exports", "type": "aws_s3_bucket",
     "change": {"actions": ["create"], "after": {"bucket": "acme-exports"}}},
    {"address": "aws_s3_bucket.invoices", "type": "aws_s3_bucket",
     "change": {"actions": ["create"], "after": {"bucket": "acme-invoices"}}},
    {"address": "aws_s3_bucket_server_side_encryption_configuration.invoices",
     "type": "aws_s3_bucket_server_side_encryption_configuration",
     "change": {"actions": ["create"], "after": {"rule": [
       {"apply_server_side_encryption_by_default": [{"sse_algorithm": "aws:kms"}]}]}}}
  ],
  "configuration": {"root_module": {"resources": [
    {"address": "aws_s3_bucket_server_side_encryption_configuration.invoices",
     "expressions": {"bucket": {"references":
       ["aws_s3_bucket.invoices.id", "aws_s3_bucket.invoices"]}}}
  ]}}
}
```
*Trimmed from a real `terraform show -json` of that file (Terraform 1.7, AWS provider 5). The bucket's id is unknown until apply. So the link appears only as references in the configuration section.*

**Animation: The CI gate reading the plan**
1. Load the plan JSON and keep every resource that will exist after the change. Pure deletions cannot violate an encryption rule.
2. List the buckets being created or updated: aws_s3_bucket.exports and aws_s3_bucket.invoices.
3. Index the configuration by address. The encryption resource's bucket field is an expression referring to aws_s3_bucket.invoices.
4. For each encryption configuration, collect its algorithm. aws:kms (or the dual-layer aws:kms:dsse) satisfies the standard.
5. Record which buckets that configuration points at, using the references Terraform recorded.
6. exports has no encryption configuration referring to it: fail.
7. invoices passes. Exit status 1 fails the CI job, so the pull request cannot merge until the engineer adds the block.

This checker is simplified. It reads only the root module (not child modules) and only resources in the plan. A production rule set would also cover modules and existing resources.

Dedicated tools do the same job with a policy language:

- **Open Policy Agent** (OPA) is a general-purpose policy engine from the Cloud Native Computing Foundation. OPA evaluates rules written in **Rego**, its declarative policy language, against any JSON.
- **Conftest** is a command-line tool. In CI, it runs Rego policies against configuration files such as Terraform plans or Kubernetes manifests.

Cloud vendors also offer managed checks, for example AWS Config rules. These checks watch the live account, not the plan. Both layers are useful. The plan check stops new mistakes, and the live check catches manual changes.

> **tip:** A useful detail: since January 2023, AWS applies SSE-S3 encryption (keys managed by S3 itself) to every new object by default. So "is it encrypted at all?" is no longer the interesting question. The company standard here asks for KMS keys for two reasons. KMS keys give key-level access control. They also give an audit trail of every key use. Write policies for the control that your standard requires.

**Evidence automation.** An auditor who tests a control over a year (lesson 9) samples dates. For each date, the auditor asks for proof that the control operated. A scheduled job produces that proof as a by-product. The job snapshots the relevant settings and timestamps them. Then the job writes them to storage that nobody can edit after the fact.

The script below sketches one such job with boto3 (the AWS SDK for Python). The evidence bucket would use S3 Object Lock, so nobody can alter or delete the files during the retention period.

```
"""Nightly job: snapshot S3 encryption settings as audit evidence."""
import datetime, hashlib, json
import boto3

s3 = boto3.client("s3")
snapshot = {"collected_at": datetime.datetime.now(datetime.timezone.utc).isoformat(),
            "control": "SC-ENC-01 data at rest encrypted with KMS",
            "buckets": {}}
for b in s3.list_buckets()["Buckets"]:
    enc = s3.get_bucket_encryption(Bucket=b["Name"])
    rules = enc["ServerSideEncryptionConfiguration"]["Rules"]
    algo = rules[0]["ApplyServerSideEncryptionByDefault"]["SSEAlgorithm"]
    snapshot["buckets"][b["Name"]] = algo

body = json.dumps(snapshot, indent=2, sort_keys=True)
digest = hashlib.sha256(body.encode()).hexdigest()
name = f"evidence/s3-encryption-{snapshot['collected_at'][:10]}-{digest[:12]}.json"
s3.put_object(Bucket="acme-audit-evidence", Key=name, Body=body)   # write-once bucket
print(name)
```
*A nightly evidence collector (sketch). The control id ties the file to the control-to-evidence map in lesson 11. The content hash in the name makes tampering detectable.*

> **key:** A control that runs as code on every change gives stronger security and better evidence. The CI logs show that the check ran on every pull request all year. The evidence store shows the state on any date an auditor picks. A failed build is the cheapest moment to fix a compliance gap.

**Quiz:** The plan check passes. Later, an engineer disables encryption on a bucket by hand in the AWS console. What catches the change?
A. Nothing can catch it
B. A live-configuration check (for example an AWS Config rule) or the nightly evidence snapshot, plus Terraform drift detection
C. The same plan check on the next pull request, always
D. The SOC 2 report

*Answer:* B. A live-configuration check (for example an AWS Config rule) or the nightly evidence snapshot, plus Terraform drift detection. Plan checks see only changes made through Terraform. Manual changes need detection on the live account. Use config rules, scheduled snapshots, or a terraform plan that shows drift (the live state no longer matches the code).

**Quiz:** Why does the checker read `configuration` references instead of matching the encryption resource's `bucket` value in `change.after`?
A. Because `after` is always empty
B. Because Terraform forbids reading `after`
C. Because references are faster to parse
D. Because the bucket id is unknown until apply, so `after` has no usable value; the references show which resource the expression points at

*Answer:* D. Because the bucket id is unknown until apply, so `after` has no usable value; the references show which resource the expression points at. In the real plan, the encryption resource lists bucket under after_unknown. Terraform's JSON format documents expression references, so tools can link resources before apply.

## Lesson 13: EU law for engineers: GDPR, NIS2, DORA and the Cyber Resilience Act

You choose frameworks. You do not choose laws. A tiny example: a Berlin user's email address sits in your US-hosted database. You offer a service to people in the EU. So the EU **GDPR** covers that data wherever you store it. GDPR is the General Data Protection Regulation, Regulation (EU) 2016/679, and it has applied since 25 May 2018.

GDPR is mostly about privacy. But three articles are security law, and engineers meet those three:

- **Article 32, security of processing.** Implement appropriate measures, taking into account the state of the art, costs and risks. As appropriate, the measures include pseudonymisation and encryption. They include the ongoing confidentiality, integrity, availability and resilience of systems. They include the ability to restore access to data in a timely manner after an incident. They also include a process for regularly testing and evaluating the measures.
- **Article 33.** Notify the supervisory authority of a **personal data breach** without undue delay. Where feasible, notify no later than **72 hours** after becoming aware of the breach. The exception is a breach that is unlikely to result in a risk to people. A processor (a vendor that processes data for you) must tell the controller without undue delay.
- **Article 34.** Tell the affected people without undue delay when the breach is likely to result in a **high** risk to them.

Definitions decide whether the clock starts. Article 4(12) defines a **personal data breach**. It is a breach of security leading to accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to personal data. A ransomware attack that only makes data unavailable counts. The **controller** decides why and how to process data. The **processor** processes the data on the controller's behalf.

When are you "aware"? The European Data Protection Board (EDPB) is the body of EU data protection authorities. Its Guidelines 9/2022 give the answer. Awareness starts when the controller has a reasonable degree of certainty that a security incident has occurred that compromised personal data. The controller may run a short investigation to establish this, and the investigation does not count as awareness. An alert that nobody acts on for a week is not an investigation.

Article 34(3) has an engineering exception. You need not notify individuals if measures **such as encryption** made the data unintelligible to unauthorised people. A lost laptop with full-disk encryption and a strong key is a very different event from one without.

**Animation: How the ICO got from intent to final fine (GBP millions)**
1. British Airways (penalty notice, 16 October 2020): a notice of intent for GBP 183.39 million in July 2019, assessed at GBP 30 million, reduced 20 percent for mitigating factors to 24 million, then by 4 million for the pandemic's impact: GBP 20 million.
2. Marriott (penalty notice, 30 October 2020): intent GBP 99.2 million, assessed at 28 million, reduced 20 percent to 22.4 million, then GBP 18.4 million after the COVID-19 reduction. Both companies did not admit liability.

**What the regulator criticised** reads like an engineering backlog. Take **BA** first (lesson 10's skimming attack). The ICO found breaches of Article 5(1)(f), the integrity and confidentiality principle, and of Article 32. The central failure was the lack of multi-factor authentication on remote access. BA's own access control policy required that authentication. There was also a plain-text admin password.

**Marriott** is the second case. The attackers entered the systems of Starwood, a hotel group, in 2014. Marriott acquired Starwood in 2016. Marriott did not detect the attack until September 2018, when a database monitoring alert fired. By Marriott's own estimate, cited in the ICO notice, the attack affected 339 million guest records. Of those, 30.1 million came from the European Economic Area.

The ICO fined only for the period after GDPR took effect. It named four failures:

- insufficient monitoring of privileged accounts
- insufficient monitoring of databases
- weak control of critical systems
- encryption gaps (some passport numbers had no encryption)

The lesson for acquisitions: you inherit the attacker along with the systems. So assess and monitor what you buy.

```
# Maximum fines are "whichever is higher" of a fixed amount and a share of
# worldwide annual turnover (undertakings). Regulators then decide the actual
# fine within the cap, considering the factors in GDPR Art. 83(2).
CAPS = {
    "GDPR Art. 83(4) (e.g. Arts 32-34)":   (10_000_000, 0.02),
    "GDPR Art. 83(5) (principles, rights)": (20_000_000, 0.04),
    "NIS2 essential entity (minimum cap)":  (10_000_000, 0.02),
    "NIS2 important entity (minimum cap)":  (7_000_000, 0.014),
    "CRA essential requirements, Art. 14":  (15_000_000, 0.025),
}

def cap(fixed, share, turnover):
    return max(fixed, share * turnover)

for turnover in (50e6, 5e9):
    print(f"turnover EUR {turnover:,.0f}")
    for name, (fixed, share) in CAPS.items():
        print(f"  {name:40} EUR {cap(fixed, share, turnover):>13,.0f}")
```
*Maximum fine caps are 'whichever is higher'. For a company with EUR 5 billion turnover, the cap for an Article 32 to 34 failure is EUR 100 million. Output (abridged): at EUR 50m turnover, the fixed amounts apply. At EUR 5bn, GDPR 83(4) gives 100,000,000 and 83(5) gives 200,000,000.*

**NIS2** is Directive (EU) 2022/2555, the second Network and Information Security directive. Member states had to apply national laws from 18 October 2024. NIS2 covers medium and large organisations in sectors listed in its annexes. Examples are energy, transport, banking, health, digital infrastructure, cloud and data centre providers, managed service providers and some manufacturing. NIS2 classes these organisations as **essential** or **important** entities. What it asks:

- **Article 20**: management bodies must approve the risk-management measures and oversee them. They must follow training, and the law can hold them liable.
- **Article 21**: the measures follow an all-hazards approach. At a minimum, they include risk analysis, incident handling, business continuity and backups, and **supply chain security**. They also include secure development with vulnerability handling and disclosure, cyber hygiene and training, and cryptography. Access control, asset management and multi-factor authentication where appropriate complete the list.
- **Article 23**: report **significant incidents** to the national CSIRT (computer security incident response team) or authority. Send an early warning within 24 hours, a notification within 72 hours and a final report within one month.
- **Article 34**: fines must be available of at least EUR 10 million or 2 percent of turnover for essential entities. For important entities, the minimum is EUR 7 million or 1.4 percent.

**DORA** is the Digital Operational Resilience Act, Regulation (EU) 2022/2554. It applies from 17 January 2025. DORA is the financial sector's version. It covers banks, payment and e-money institutions, investment firms, insurers, crypto-asset service providers and others. Its pillars:

- ICT (information and communication technology) risk management, owned by the management body
- classifying and reporting major ICT incidents
- resilience testing, including threat-led penetration testing (TLPT) on live production systems at least every three years for designated firms
- ICT third-party risk, including a **register of information** on all contracts with ICT providers, and exit strategies
- an EU oversight regime for **critical ICT third-party providers**, such as major cloud platforms

**The Cyber Resilience Act** (CRA, Regulation (EU) 2024/2847) regulates **products with digital elements** sold in the EU, hardware and software. Manufacturers must meet the essential requirements in Annex I. These include secure-by-default configuration and vulnerability handling. They also include a **software bill of materials** (SBOM: a list of the components inside the software) covering at least top-level dependencies. Manufacturers must provide security updates for a support period of at least five years, or the expected use time if shorter.

Article 14 covers reporting to the national CSIRT and ENISA (the EU cybersecurity agency). Manufacturers must report actively exploited vulnerabilities and severe incidents. This duty applies from **11 September 2026**: an early warning within 24 hours and a notification within 72 hours. Most other obligations apply from 11 December 2027.

> **warn:** Notification duties stack. Take one ransomware incident at a cloud provider in Germany. It can mean all of these:
> 
> - a GDPR notification to the data protection authority (72 hours)
> - a NIS2 early warning to the CSIRT (24 hours)
> - DORA reports through financial customers
> - contractual notices to customers
> 
> Decide in advance who files which report. The clocks start whether or not you have a plan.

> **key:** GDPR Art. 32 asks for appropriate security, including encryption, restore ability and regular testing. Art. 33: tell the authority within 72 hours of awareness. Art. 34: tell individuals if the risk is high, unless the data was unintelligible (encrypted).
> 
> NIS2 adds management liability and 24/72-hour incident reports for essential and important entities. DORA does the same for finance, with third-party registers. The CRA puts security duties, SBOMs and 24-hour reporting on product makers.

**Quiz:** You find a database backup with customer emails on a public bucket. Only your KMS holds the key that encrypts the backup. Access logs show no downloads of the key. Under GDPR Article 34, must you notify the affected individuals?
A. Yes, always within 72 hours
B. No, and you need not record it anywhere
C. Probably not: Art. 34(3)(a) exempts data rendered unintelligible to unauthorised people, such as by encryption; still document it and assess whether you must tell the authority
D. Only if the breach affects more than 500 people

*Answer:* C. Probably not: Art. 34(3)(a) exempts data rendered unintelligible to unauthorised people, such as by encryption; still document it and assess whether you must tell the authority. Encryption with an uncompromised key is the textbook Art. 34(3)(a) case. Art. 33(5) still requires you to document all breaches. You also assess the risk for the Art. 33 notification to the authority.

**Quiz:** Which NIS2 article makes management bodies approve and oversee cybersecurity risk-management measures, and says they can be liable?
A. Article 20
B. Article 23
C. Article 21
D. Article 34

*Answer:* A. Article 20. Article 20 covers governance: approval, oversight, liability and mandatory training for management. Article 21 lists the measures. Article 23 covers reporting, and Article 34 covers fines.

## Lesson 14: Breach notification clocks and US disclosure rules

A tiny example: on Monday 2 March 2026 at 09:00, your team confirms that an attacker copied a customer table. Who must you tell, and by when? The answer depends on four things:

- whose data it is
- where they live
- what sector you are in
- whether you are a listed company

Each regime (each law or set of rules) starts its clock from a different event: *awareness*, *discovery*, *determination of a breach*, or *determination of materiality*. The script below computes the upper limits for one company subject to all of these regimes. Most laws say "without undue delay". So these deadlines are maximums, not targets.

```
from datetime import datetime, timedelta

def add_business_days(start, n):
    day = start
    while n:
        day += timedelta(days=1)
        if day.weekday() < 5:          # Monday=0 .. Friday=4 (ignores holidays)
            n -= 1
    return day

aware = datetime(2026, 3, 2, 9, 0)        # Monday 09:00: breach confirmed
material = datetime(2026, 3, 11, 17, 0)   # Wednesday: board finds it material

clock = {
    "NIS2 early warning (24 h)":        aware + timedelta(hours=24),
    "GDPR Art. 33 authority (72 h)":    aware + timedelta(hours=72),
    "NIS2 incident notification (72 h)": aware + timedelta(hours=72),
    "SEC 8-K Item 1.05 (4 bus. days)":  add_business_days(material, 4),
    "Florida residents (30 days)":      aware + timedelta(days=30),
    "HIPAA individuals (60 days)":      aware + timedelta(days=60),
}
for what, due in sorted(clock.items(), key=lambda kv: kv[1]):
    print(f"{due:%a %d %b %H:%M}  {what}")
```
*Upper-limit deadlines from two trigger times. Output: NIS2 early warning Tue 3 Mar 09:00, GDPR and NIS2 notification Thu 5 Mar 09:00, SEC 8-K Tue 17 Mar, Florida Wed 1 Apr, HIPAA Fri 1 May.*

**Animation: One breach, many clocks (days after confirming it on Monday 2 March)**
1. Day 1: the NIS2 early warning to the CSIRT is due within 24 hours of awareness. It can be brief: is the incident suspected malicious, could it have cross-border impact?
2. Day 3: GDPR Article 33 notice to the data protection authority and the NIS2 incident notification are both due 72 hours after awareness. Information may follow in phases.
3. The SEC clock starts later: on day 9 the company determines the incident is material (it must decide without unreasonable delay). Form 8-K Item 1.05 is due four business days later: day 15.
4. Day 30: Florida's law requires notice to affected residents within 30 days of determining the breach. Day 33 or so: the NIS2 final report, one month after the notification.
5. Day 60: HIPAA's outer limit for notifying individuals after discovery (and HHS at the same time if 500 or more people). Still: without unreasonable delay. Simplified: real cases add contracts and other countries.

**The US SEC rules** apply to public companies. The SEC is the Securities and Exchange Commission, and the rules are release 33-11216 of July 2023. The rules have two main parts.

**Form 8-K Item 1.05.** Form 8-K is the report for major events. Under Item 1.05, a company must disclose a **material** cybersecurity incident within **four business days** after it determines that the incident is material. The disclosure describes the material aspects of the incident's nature, scope and timing. It also describes the incident's material impact or reasonably likely impact.

More rules for Item 1.05:

- The company must make the materiality determination without unreasonable delay after discovery.
- The company may delay disclosure only if the US Attorney General finds that disclosure poses a substantial risk to national security or public safety.
- The company need not disclose technical details that would impede the response.
- Item 1.05 has been in force since 18 December 2023 (June 2024 for smaller companies).

**Regulation S-K Item 106** applies to the annual **Form 10-K**. The company describes its processes for assessing, identifying and managing material cyber risks, and whether it uses third parties. It also describes its **governance**: the board's oversight and management's role. This includes the relevant expertise of the people responsible.

Material means what a reasonable investor would consider important. Materiality is a legal judgment. So engineers must feed facts (scope, data types, downtime) fast to the people who make that judgment. SEC staff later gave guidance on incidents that are not material, or not yet material. Companies that want to disclose those incidents should use a different item, such as 8.01. Item 1.05 stays for material incidents.

**US state breach laws.** The National Conference of State Legislatures (NCSL) reports that all 50 states have laws that require businesses to notify individuals of security breaches. So do the District of Columbia, Guam, Puerto Rico and the US Virgin Islands. These laws typically define:

- *personal information*: a name with a Social Security number, driver's licence number or financial account number
- what counts as a breach, often unauthorised *acquisition*
- the timing and method of notice
- exemptions, most importantly for **encrypted** data

Florida's statute is an example. It requires notice to individuals no later than 30 days after determining a breach. It requires notice to the state's Department of Legal Affairs if the breach affects 500 or more Floridians. Its definition of personal information excludes encrypted information.

**HIPAA's Breach Notification Rule** sets three duties:

- Notify individuals without unreasonable delay, and no later than 60 calendar days after discovery.
- Notify HHS at the same time for breaches of 500 or more. Report smaller breaches to HHS in an annual log.
- Notify prominent media if the breach affects more than 500 residents of one state.

**A real case: the SEC versus SolarWinds and its CISO.** SUNBURST was a supply chain attack through SolarWinds, covered in the threat modelling course. After that attack, the SEC sued SolarWinds and its CISO, Timothy Brown, in October 2023. The charges were fraud and internal control failures.

The SEC's complaint contrasted two things. The first was a public **Security Statement** on the company website. The statement claimed role-based access controls, least privilege and strong password policies. The second was internal messages. These included a 2017 presentation saying the current state of security left the company in a very vulnerable state for its critical assets.

In July 2024, Judge Paul Engelmayer of the Southern District of New York dismissed most of the case. The court dismissed two kinds of claims:

- claims about post-attack disclosures, which relied on hindsight
- the novel claim that weak cybersecurity was a failure of *internal accounting controls*. The court said that no reasonable reading of that term covers password and VPN practices.

The court let the fraud claims about the Security Statement proceed. It found the statement's access control and password claims materially misleading. In November 2025, the SEC and the defendants stipulated to dismiss the remaining case with prejudice (so the SEC cannot bring the same claims again). The SEC said the decision did not necessarily reflect its position on other cases.

> **warn:** The engineering lesson from SolarWinds is about **public security statements**: trust pages, questionnaire answers and marketing claims. Every sentence like "we enforce least privilege everywhere" is a claim someone may later test against your internal tickets. Write such statements so they are true. Keep evidence that they are true, and update them when the facts change.

> **key:** Know your clocks before the incident:
> 
> - NIS2: 24 h and 72 h.
> - GDPR: 72 h from awareness.
> - SEC: four business days from a materiality decision, which you must make without unreasonable delay.
> - State laws: often 30 to 60 days.
> - HIPAA: at most 60 days.
> 
> Encryption is an exemption almost everywhere. Prepare templates and decision owners in the incident plan.

**Quiz:** A listed US company discovers an intrusion on 1 June. Its disclosure committee finally concludes on 20 June that the intrusion is material. When is Form 8-K Item 1.05 due, and what is the risk?
A. Four business days after 1 June, always
B. Only in the next 10-K
C. Within 72 hours of 1 June
D. Four business days after 20 June; but the company must make the materiality decision itself without unreasonable delay, so someone can challenge a slow determination

*Answer:* D. Four business days after 20 June; but the company must make the materiality decision itself without unreasonable delay, so someone can challenge a slow determination. The four-day clock runs from the materiality determination. The rule requires that determination without unreasonable delay after discovery. A company may not delay the decision in order to delay the filing.

**Quiz:** Which part of the SEC's SolarWinds case survived the July 2024 motion to dismiss?
A. The internal accounting controls claim
B. Fraud claims based on the public Security Statement's access control and password claims
C. Claims based on post-attack press releases
D. Nothing; the court dismissed the whole case in 2024

*Answer:* B. Fraud claims based on the public Security Statement's access control and password claims. Judge Engelmayer sustained the Security Statement fraud claims and dismissed the rest. In November 2025, the parties dismissed the remaining case by stipulation.

## Lesson 15: Third-party risk: questionnaires, SBOMs and concentration risk

Your security now depends on companies you do not run. A tiny example: a 200-person SaaS company uses roughly a hundred vendors. They include a cloud provider, an identity provider, a payroll system and an email service. They also include an endpoint security agent on every laptop and dozens of open-source libraries. Each one can leak your data, ship you a bad update or stop working.

**Third-party risk management** (TPRM) is the process for these vendors. You decide which vendors matter and check them before you sign. You write the right contract, and you watch the vendors afterwards. These frameworks and laws cover TPRM:

- NIST CSF puts it under Govern (GV.SC, supply chain risk management).
- ISO 27001 Annex A has supplier controls (5.19 to 5.22).
- SOC 2 has CC9.2.
- NIS2 Article 21 requires supply chain security.
- DORA requires a register of every ICT contract.

**Tiering comes first.** Not every vendor deserves the same scrutiny. Tier vendors by what they can touch and what breaks without them.

A vendor with production access or customer data is tier 1. So is a vendor the business cannot run without. A design tool with no data is tier 3. Then match the diligence to the tier:

- **Questionnaires**: standard questionnaires save everyone time. The **SIG** is the Standardized Information Gathering questionnaire from Shared Assessments, a third-party risk membership organisation. The SIG covers many control domains. The **CAIQ** is the Consensus Assessments Initiative Questionnaire from the Cloud Security Alliance (CSA). It is a set of yes/no questions mapped to the CSA's Cloud Controls Matrix.
- **Reports**: a SOC 2 Type II report or an ISO 27001 certificate, with its scope (lessons 8 and 9). Check the period and the exceptions. Check the subservice organisations: the vendor's own vendors, its fourth parties. Check the complementary user entity controls that you must operate. If the period ended months ago, ask for a **bridge letter**: the vendor's statement that nothing material changed since.

- **Contracts**: require breach notification to you within a fixed time, and a right to audit or receive reports. Also require data return and deletion at exit, and sub-processor approval.

**Software suppliers and SBOMs.** A **software bill of materials** (SBOM) lists the components inside a piece of software, like the ingredient list on food. The US NTIA (National Telecommunications and Information Administration) set the minimum data fields in 2021:

- supplier
- component name
- version
- other unique identifiers
- dependency relationship
- author of the SBOM data
- timestamp

The data goes in machine-readable formats such as SPDX (Software Package Data Exchange) and CycloneDX. CISA (the US Cybersecurity and Infrastructure Security Agency) published a draft update in August 2025. The draft adds fields such as component hash and licence. The EU Cyber Resilience Act requires manufacturers to draw up an SBOM (lesson 13).

The payoff is **recall speed**. Log4Shell appeared in December 2021. Its CVE ID (the public ID of a known vulnerability) is CVE-2021-44228. It is a remote code execution flaw in the Apache Log4j logging library, fixed by default from version 2.15.0. Organisations spent weeks asking: "do we run it, and do our vendors?" With SBOMs collected from your builds and your suppliers, that question becomes a query.

```
"""Which of our products and vendors' products contain an affected component?
Reads CycloneDX JSON SBOMs collected from our builds and from suppliers."""
import glob, json

PACKAGE = "pkg:maven/org.apache.logging.log4j/log4j-core"
FIRST_FIXED = (2, 15, 0)            # CVE-2021-44228 was fixed in 2.15.0

def version_tuple(v):
    return tuple(int(x) for x in v.split(".")[:3])

for path in sorted(glob.glob("sboms/*.json")):
    bom = json.load(open(path))
    product = bom["metadata"]["component"]
    for c in bom.get("components", []):
        if c.get("purl", "").split("@")[0] != PACKAGE:
            continue
        hit = version_tuple(c["version"]) < FIRST_FIXED
        print(f'{product["name"]} {product["version"]}: log4j-core {c["version"]}',
              "AFFECTED" if hit else "ok",
              f'(SBOM from {bom["metadata"]["timestamp"][:10]})')
```
*Searching CycloneDX SBOMs for an affected component. Output: billing-api 4.2.0 has log4j-core 2.14.1, AFFECTED. acme-crm-onprem has 2.17.1, ok. Simplified: later Log4j CVEs moved the safe version to 2.17.1. Real tools match advisory version ranges automatically.*

**Concentration risk** is the risk that many of your systems, or many companies at once, depend on the same provider. Then one failure hits everything together. Concentration risk exists even with a perfectly secure vendor.

**A real case: CrowdStrike, 19 July 2024.** CrowdStrike, a security vendor, pushed a content update (Channel File 291) to its Falcon endpoint sensor. The sensor runs inside the Windows kernel.

CrowdStrike's root cause analysis explains the crash. A new template type defined 21 input fields, but the code that used it supplied only 20 values. The code read the 21st value out of bounds. Windows machines crashed and failed to boot.

Microsoft estimated that the update affected 8.5 million Windows devices. That is under one percent of all Windows machines. Yet airlines, hospitals and banks stopped together, because so many had the same agent. CISA confirmed that the outage was not a cyberattack. CrowdStrike's fixes included staged deployment of this kind of content.

Delta Air Lines, for one, reported about USD 380 million of lost revenue from the disruption. Delta reported this figure in its October 2024 quarterly results.

**Animation: Concentration risk: many services, one shared dependency**
1. Three unrelated business services run on Windows machines that all carry the same endpoint detection and response (EDR) agent. On a risk register they look like three independent systems.
2. 19 July 2024: a faulty content update reaches every sensor within minutes. The kernel agent crashes, and so does every machine it runs on.
3. The failure spreads upward: every service fails at once, so the business has no unaffected system to fall back on. Recovery needed hands-on fixes, machine by machine.
4. Treatments: map shared dependencies in the register, ask vendors for staged rollout and customer control of update timing, keep manual fallbacks and tested recovery for critical services.

> **warn:** A questionnaire contains a vendor's own claims. Suppose a 20-person startup answers "Yes" to every question. That answer is a signal to ask for evidence, not a pass. Also, a vendor that is excellent at security can still be a concentration risk. CrowdStrike was the security control, not the attacker. Score both "how likely is an attacker to breach this vendor" and "what happens to us if this vendor stops working for a day".

> **key:** The main points of this lesson:
> 
> - Tier vendors by access and criticality.
> - Use standard questionnaires and independent reports. Check their scope, exceptions and user-entity controls.
> - Write breach notice and exit into contracts.
> - Collect SBOMs, so a new CVE becomes a query.
> - Record shared dependencies as their own concentration risks, with fallbacks.

**Quiz:** A tier 1 vendor's SOC 2 Type II period ended nine months ago. What is the most reasonable request?
A. A bridge letter covering the gap, then the next report when issued, and a check of exceptions and complementary user entity controls
B. Nothing; Type II reports are valid forever
C. A Type I report instead
D. Their ISO 9001 certificate

*Answer:* A. A bridge letter covering the gap, then the next report when issued, and a check of exceptions and complementary user entity controls. Reports cover a past period. A bridge letter is the vendor's statement about the gap. Exceptions and CUECs (complementary user entity controls) tell you what the report does not cover.

**Quiz:** Which treatment best addresses concentration risk from a single endpoint security vendor across all company machines?
A. Ask the vendor for a SOC 2 report
B. Accept it silently because the vendor is reputable
C. Record it as its own risk, require staged rollout or control over update timing, and keep tested manual fallbacks for critical services
D. Remove all endpoint security

*Answer:* C. Record it as its own risk, require staged rollout or control over update timing, and keep tested manual fallbacks for critical services. The CrowdStrike outage was not a breach, so security attestations do not address it. Concentration risk needs resilience treatments: staged updates, fallbacks and recovery plans.

## Lesson 16: Policies people follow and awareness that works

Here is a small example. A company downloads a 40-page "Information Security Policy" from the internet. The policy says "passwords must be changed every 30 days" and "removable media is prohibited". Nobody reads it.

In reality, the company uses SSO with MFA, and engineers use USB keys for hardware tokens. The auditor finds that the policy and reality disagree. A policy that does not match practice is worse than no policy: it is a documented failure.

Organisations usually write four levels of document:

- A **policy** states management's intent and who is responsible, in a page or two ("we control access to production based on need").
- A **standard** makes the policy specific and mandatory ("SSO with phishing-resistant MFA; access reviewed quarterly").
- A **procedure** gives the steps ("how to request production access").
- A **guideline** is recommended practice.

Frameworks ask for policies that management approves (ISO 27001 clause 5.2, CSF GV.PO-01, PCI DSS requirement 12). They also ask for regular reviews of those policies.

**How to write policies that people follow:**

- Keep each policy short, plain and specific. If you cannot test a sentence, the sentence is a wish.
- Match reality, or change reality first. Never publish a rule that you do not enforce.
- Give each policy one named owner, and an approver with the authority to set it (lesson 1).
- Add an **exception process** (lesson 5). Then people ask for an exception instead of quietly ignoring the rule.
- **Enforce by default with guardrails.** The best policy is the one that the system makes hard to break. "Production access requires MFA" becomes an identity provider setting. "All changes are reviewed" becomes branch protection. Then the policy describes the system, and the configuration is the evidence.
- Keep policies in version control with a review date. Then everyone can see the history and the approvals.

**Animation: From intent to evidence: a policy that enforces itself**
1. The policy states intent in one sentence that management approves. On its own, it changes nothing.
2. The standard makes it testable: which mechanism, how often reviewed. Procedures tell people how to get access the right way.
3. The guardrail enforces it: the identity provider refuses logins without MFA. Now breaking the policy takes effort, and the configuration export is the audit evidence.
4. Real life needs exceptions (a service account, a legacy system). They go through a recorded, expiring exception rather than around the rule.

```
"""CI check for the policy repo: every policy has an owner, an approver,
a review in the last 12 months, and names what enforces it."""
import datetime, glob, sys, yaml

TODAY = datetime.date(2026, 11, 13)
problems = 0
for path in sorted(glob.glob("policies/*.md")):
    meta = yaml.safe_load(open(path).read().split("---")[1])
    issues = [f"missing {k}" for k in ("owner", "approved_by") if not meta.get(k)]
    if (TODAY - meta["last_reviewed"]).days > 365:
        issues.append(f"review overdue (last {meta['last_reviewed']})")
    if not meta.get("enforced_by"):
        issues.append("nothing enforces it: guidance, not a control")
    problems += len(issues)
    print(path, "OK" if not issues else "; ".join(issues))
sys.exit(1 if problems else 0)
```
*A CI check for a policy repository. Each policy is a Markdown file with YAML front matter. Output:
policies/acceptable-use.md review overdue (last 2025-01-15); nothing enforces it: guidance, not a control
policies/access-control.md OK*

**Security awareness.** Frameworks require security awareness (CSF PR.AT-01, ISO 27001 Annex A 6.3, PCI DSS 12.6). PCI DSS 12.6 requires training on hire and at least every 12 months. NIST SP 800-50 Rev. 1 (2024) describes how to build a cybersecurity and privacy learning programme. It treats the programme as a life cycle: assess needs, design, deliver, measure, improve.

What does the evidence say about phishing simulation, the most common awareness activity? In a phishing simulation, the company sends fake phishing emails to its own staff. Two large studies give answers:

- Daniele Lain, Kari Kostiainen and Srdjan Capkun (IEEE Symposium on Security and Privacy 2022) followed more than 14,000 employees for 15 months. Some employees saw embedded training after they clicked a simulated phish. That training did not make employees more resilient, and it could even make them more susceptible. But employee reports of phishing worked well as a crowd-sourced detector of new campaigns.
- University of California San Diego researchers ran a 2025 randomised controlled trial at a US healthcare organisation. The trial covered over 19,500 employees and 10 simulated campaigns over 8 months. It found no significant relationship between recent completion of annual awareness training and failure on a phishing test. Embedded training reduced failure rates by only about 2 percent on average.

**Animation: Phishing failure depends on the lure (2025 UCSD study)**
1. Across the study's lures, failure rates ranged from 1.82 percent to 30.80 percent. Which email people receive matters much more than which training they had.
2. Embedded training lowered average failure by only about 2 percent. With a determined attacker sending the best lure, some people will click: plan controls that survive it.

> **warn:** Do not build a programme that blames the people who click. The evidence says that training alone does not stop phishing. Make the click harmless instead:
> 
> - Use phishing-resistant MFA (security keys, passkeys), so stolen passwords are useless.
> - Add a one-click report button, and respond fast.
> - Give each account fewer privileges.
> 
> The Uber 2022 breach began when a contractor approved repeated MFA push prompts. Number matching or security keys defeat that pattern.

> **key:** Policies must be short, owned, true and enforced by guardrails. Each policy needs an exception path and a review date. Every framework requires awareness training, but measure it honestly. Put the weight on controls that make human mistakes survivable, and on easy reporting.

**Quiz:** An auditor finds that the policy says 'all laptops use full-disk encryption'. The device report shows 7 percent unencrypted. Which response best fixes the problem?
A. Change the policy to 'most laptops'
B. Enforce encryption through device management, so unencrypted laptops cannot reach company systems. Record exceptions for the rest with expiry dates, and keep the device report as evidence
C. Send a reminder email
D. Remove the policy

*Answer:* B. Enforce encryption through device management, so unencrypted laptops cannot reach company systems. Record exceptions for the rest with expiry dates, and keep the device report as evidence. Make the system enforce the rule. Handle real exceptions explicitly. Let the enforcement produce the evidence. A new wording or a reminder leaves the gap open.

**Quiz:** What did the 15-month study by Lain et al. find most useful?
A. Embedded training pages after a click
B. Annual compliance quizzes
C. Punishing repeat clickers
D. Employees reporting suspicious emails, which detected new phishing campaigns quickly

*Answer:* D. Employees reporting suspicious emails, which detected new phishing campaigns quickly. Embedded training showed no benefit and possible side effects. Crowd-sourced reporting detected new campaigns fast.

## Lesson 17: Cyber insurance: what it pays, what it asks, what it excludes

Here is a small example. Ransomware encrypts your servers on a Friday night. A cyber insurance policy may pay for forensic investigators, lawyers, restoring systems, lost income while you are down, and claims from customers whose data leaked. That payment is risk **transfer** (lesson 5). A common board question is "are we insured?"

The UK National Cyber Security Centre (NCSC) has guidance for buyers. According to the NCSC, most cover responds to the immediate effects: restoring systems and data, and minimising business interruption losses. For data breaches, cover would normally include defence and settlement of claims. Some policies go further, for example to computer-enabled fraud. Many insurers also supply incident response services, such as forensic, legal and public relations support. They may put you in touch with an incident response firm.

**Insurance has requirements, and they are security requirements.** The application form asks which controls you have. Examples are MFA on remote access and email, backups kept separate from the network, and patching.

The NCSC gives three warnings. Insurers reassess most policies every 12 months. You are responsible for keeping those details accurate. If you claim security measures are in place when they are not, **the insurer may not be obliged to pay** any claims.

So the insurance application is another public security statement (like SolarWinds' in lesson 14). Engineers should check every answer.

Read what the policy excludes. The NCSC gives an example: some policies do not cover money lost to business email compromise fraud. Also check these terms:

- whether cover is **per claim** or **aggregate per year**
- the **deductible** (also called retention: what you pay first)
- the **limit**
- **sub-limits** for things like ransom payments

```
# Run after mc.py: apply a policy to each simulated year
import statistics
DEDUCTIBLE, LIMIT = 250_000, 3_000_000      # per policy year (simplified)

paid = [min(max(y - DEDUCTIBLE, 0), LIMIT) for y in years]
kept = [y - p for y, p in zip(years, paid)]
print(f"insurer pays on average  USD {statistics.fmean(paid):>10,.0f}")
print(f"we keep on average       USD {statistics.fmean(kept):>10,.0f}")
print(f"years above the limit    {sum(y > DEDUCTIBLE + LIMIT for y in years) / len(years):.1%}")
print(f"our 1-in-100 year        USD {sorted(kept)[int(0.99 * len(kept)) - 1]:>10,.0f}")
```
*Apply a policy (USD 250,000 deductible, USD 3 million limit) to the 100,000 simulated years from lesson 4. Output:
insurer pays on average  USD    529,590
we keep on average       USD    222,051
years above the limit    8.4%
our 1-in-100 year        USD  3,695,593*

**Animation: Who pays in a bad year? (one simulated USD 5.47 million year)**
1. Lesson 4's traced year lost USD 5,469k. You pay the first 250k (the deductible).
2. The insurer pays the next 3,000k, up to the limit.
3. Everything above deductible plus limit (3,250k) is yours again: 2,219k. In the simulation 8.4 percent of years exceed the limit, so the limit choice matters as much as having a policy.

**War and state-backed attack exclusions.** NotPetya (June 2017) was destructive malware. According to CISA, attackers delivered NotPetya through a backdoored update of M.E.Doc, Ukrainian tax accounting software. The US government publicly attributed NotPetya to the Russian military. The malware hit companies worldwide. Merck, a drug maker, said NotPetya infected more than 40,000 of its computers and caused about USD 1.4 billion in losses.

Merck's property insurers denied the claim under a standard "hostile or warlike action" exclusion. The trial court held that the war exclusions did not apply. In May 2023, the New Jersey Appellate Division held the same. Both courts read the exclusions as concerned with military action. The parties were later reported to have settled.

The market reacted. Lloyd's of London is the insurance marketplace. In Market Bulletin Y5381 (August 2022), Lloyd's gave its members a new rule. From 31 March 2023, every standalone cyber-attack policy must exclude losses from **state-backed cyber attacks**, unless Lloyd's agrees otherwise. The exclusion covers attacks that significantly impair a state's ability to function or its security capabilities. Each policy must also have a robust basis for agreeing how attacks will be **attributed** (traced to the party that carried them out).

Attribution was once an intelligence question. Now attribution decides payouts.

> **warn:** Insurance does not replace controls or accountability. Regulators still fine you, and customers still leave. A claim can fail if your application overstated your controls. A claim can also fail if the event falls under an exclusion. Treat the policy wording as a contract that engineers should read. Check what counts as a covered event, which notice deadlines apply, and which incident responders you must use.

> **key:** Cyber insurance transfers part of the financial tail: forensics, restoration, business interruption and liability. Insurers base the price and the conditions on your controls, and misstatements can void claims. Model the deductible and the limit against your loss distribution. Read the exclusions (fraud, war and state-backed attacks). Keep the application as true as your SOC 2.

**Quiz:** Your insurance application says 'MFA is enforced on all remote access'. A forgotten VPN appliance allows password-only logins. Ransomware enters through that appliance. What is the risk?
A. None; insurance always pays
B. The deductible doubles automatically
C. The insurer may dispute or deny the claim because the declared control was not in place
D. Only the VPN vendor is liable

*Answer:* C. The insurer may dispute or deny the claim because the declared control was not in place. The NCSC warns about this case. If you claim measures are in place when they are not, the insurer may not be obliged to pay. Applications deserve the same accuracy as audit evidence.

**Quiz:** A policy has a USD 250,000 deductible and a USD 3 million limit. How much does the company bear in a year with a USD 2 million loss?
A. USD 250,000
B. USD 0
C. USD 1,750,000
D. USD 2,000,000

*Answer:* A. USD 250,000. The company pays the first 250,000. The insurer pays the remaining 1.75 million, which is within the limit.

## Lesson 18: Accountability: what boards, CISOs and engineers have answered for

Governance becomes concrete when someone is held responsible. Here is a small example. You find a breach on Friday evening, and a senior person says "let's handle this quietly". This lesson shows why that sentence has ended careers, and once led to a criminal conviction. It also shows what regulators expect from boards and executives instead. We summarised the cases from court opinions and regulator documents.

**Uber, 2016.** The US Federal Trade Commission (FTC) was already investigating Uber over a 2014 breach. In that breach, an AWS key had been exposed in code on GitHub. Joseph Sullivan had been Uber's chief security officer (CSO) since 2015. Sullivan presented to FTC staff on Uber's data security. Sullivan also testified in an investigational hearing, including about encryption.

In October 2016, attackers got into Uber's private GitHub account. They found AWS keys and downloaded data from Uber's cloud storage. The FTC later counted about 25.6 million names and email addresses, 22.1 million names and phone numbers, and 607,000 names and driver's licence numbers. All of that data was unencrypted.

According to the Ninth Circuit's opinion, nobody at Uber told the FTC about the breach. Sullivan and a group of staff found the attackers. They had the attackers sign a non-disclosure agreement (NDA). The NDA recast the hack as "research" under Uber's **bug bounty programme** (a programme that pays outside researchers for reporting vulnerabilities). Uber paid the attackers USD 100,000 in exchange for signatures and a promise to delete the data.

Sullivan did not inform Uber's general counsel. Sullivan also approved new statements to the FTC that Uber's AWS data was encrypted. A new CEO arrived in autumn 2017, and Sullivan told them that no data had been downloaded. When the CEO learned the truth, Uber fired Sullivan and disclosed the breach (21 November 2017).

The case had three consequences:

- Uber reached a USD 148 million settlement with all 50 US states and the District of Columbia (2018).
- An expanded 20-year FTC order requires Uber to report future incidents.
- Prosecutors brought criminal charges against Sullivan.

A jury convicted Sullivan of obstructing FTC proceedings and of misprision of a felony (concealing a felony). In May 2023, the court sentenced Sullivan to three years' probation, a USD 50,000 fine and 200 hours of community service. The Ninth Circuit affirmed in March 2025. The US Supreme Court declined to hear the case in June 2026.

**Animation: Uber: from a known weakness to a criminal conviction (years from 2014)**
1. 2014: an AWS key in public GitHub code exposes driver data. The FTC opens an investigation into Uber's data security, including what Uber says about encryption.
2. October 2016: the same kind of breach, much larger, while the investigation is still open. The data downloaded was unencrypted.
3. Instead of reporting, the attackers are paid USD 100,000 through the bug bounty programme and sign an NDA. Statements to the FTC claiming encryption continue for about a year.
4. November 2017: a new CEO learns the truth and discloses. 2018: USD 148 million settlement with the states and a stricter FTC order with mandatory incident reporting.
5. The CSO is prosecuted and convicted, sentenced in May 2023 to probation and a fine. Appeal affirmed in 2025; Supreme Court review denied in 2026.

**Equifax, 2017.** The security-basics course covered the missed Struts patch. The House Oversight Committee's report found these problems:

- "a lack of accountability and no clear lines of authority" in Equifax's IT management
- an execution gap between policy and operation
- more than 300 expired security certificates, including the one that blinded traffic monitoring for 19 months

The report also noted that security had moved from the CIO's control to the Chief Legal Officer's. According to the former CIO, that reporting line was unusual.

The CIO and CSO retired, and the CEO left. In July 2019, Equifax agreed a settlement of up to USD 700 million. The other parties were the FTC, the Consumer Financial Protection Bureau (CFPB) and 48 states, DC and Puerto Rico. The settlement had these parts:

- up to 425 million for consumers
- 175 million to the states
- a 100 million civil penalty
- annual certifications from the board (or a board committee) that the company complies with the order's security requirements

**Capital One, 2019.** An attacker used a misconfigured web application firewall to get cloud credentials. The attacker then copied data on about 100 million people in the US and 6 million in Canada. The bank regulator, the OCC (Office of the Comptroller of the Currency), fined Capital One USD 80 million in August 2020. The OCC's findings were about governance, not code:

- The bank failed to establish effective risk assessment before it migrated to the cloud.
- Internal audit failed to identify and report control weaknesses to the audit committee.
- The board failed to hold management accountable.

**Personal liability is spreading.** Uber's CSO is not the only case:

- **Drizly** (an alcohol delivery company): an FTC order covered a breach of 2.5 million customers' data. The FTC proposed the order in October 2022 and made it final in January 2023. The order named the CEO, James Cory Rellas, personally. For ten years, a rule applies to any business that Rellas leads or majority-owns and that collects data from more than 25,000 people. Each such business must run an information security programme. The order follows the person, not the company.

- **SolarWinds** (lesson 14): the SEC sued the CISO personally over the public Security Statement. A court dismissed most claims, and the SEC dropped the rest in 2025. But the case shows that a CISO's public statements can be tested against internal records.
- **NIS2 Article 20** and **DORA** make management bodies responsible for approving and overseeing cyber risk measures. NIS2 says that management bodies can be held liable.

The common thread is not that security people are punished for being breached. They, and their bosses, are punished for **concealing, misrepresenting, or failing to govern**.

```
# incidents/2026-031/decisions.yaml: append-only, written as decisions happen
- at: 2026-03-02T09:00Z
  decision: "Confirmed: customer table copied via compromised CI token"
  by: incident-commander
- at: 2026-03-02T11:30Z
  decision: "Engaged outside counsel and forensics; preserved logs and images"
  by: ciso
  informed: [general-counsel, ceo]
- at: 2026-03-04T16:00Z
  decision: "GDPR Art. 33 notice filed with lead authority (ref 26-0193)"
  by: dpo                       # data protection officer (GDPR Art. 37)
- at: 2026-03-11T17:00Z
  decision: "Disclosure committee: incident is material; 8-K due 2026-03-17"
  by: disclosure-committee
  informed: [board-audit-committee]
- at: 2026-03-12T10:00Z
  decision: "Attacker offers deletion for payment via bug bounty: REFUSED.
             Bounty programme is for authorised research, not extortion."
  by: ceo
  informed: [general-counsel, board-audit-committee, fbi-field-office]
```
*An append-only incident decision log. The team writes the log as decisions happen. The log shows who decided what, with which information. Investigators later reconstruct exactly that. The last entry is the decision that Uber got wrong.*

> **warn:** Some red flags should make any engineer escalate in writing. Escalate if someone asks you to:
> 
> - delete or delay logs
> - describe an intrusion as "research"
> - pay an attacker through a bug bounty
> - tell a regulator or customer something that you know is false
> - keep the general counsel or the board uninformed
> 
> Follow your company's whistleblowing or escalation path. Your own integrity is the control.

> **key:** Breaches are survivable. Cover-ups are not. Regulators judge governance:
> 
> - risk assessed before big changes
> - audit that reports independently
> - boards that hold management accountable
> - statements that match reality
> - incidents disclosed on time to the people with authority to decide

**Where to practise.** GRC has no hacking lab, but you can still practise hands-on:

- Use the [NIST CSF 2.0](https://www.nist.gov/cyberframework) resources to build a current and target profile for a project of yours. Then use this course's scripts to build a register and a FAIR estimate for the project's top three risks.
- Write compliance checks against your own infrastructure with [Conftest](https://www.conftest.dev/) and the [OPA Terraform tutorial](https://www.openpolicyagent.org/docs/terraform).
- Work through implementation group 1 of the [CIS Controls](https://www.cisecurity.org/controls/implementation-groups/ig1) for a home lab.
- Practise defensive investigation, which feeds incident decisions, at [Blue Team Labs Online](https://blueteamlabs.online/).

**Quiz:** In the Uber case, what did the jury convict Sullivan of?
A. Causing the 2016 breach
B. Failing to patch Apache Struts
C. Running a bug bounty programme
D. Obstructing FTC proceedings and misprision of a felony, for concealing the breach while the FTC investigation was open

*Answer:* D. Obstructing FTC proceedings and misprision of a felony, for concealing the breach while the FTC investigation was open. The judgment lists obstruction of proceedings before the FTC (18 U.S.C. 1505) and misprision of a felony (18 U.S.C. 4). The breach itself was not the crime. The concealment was the crime.

**Quiz:** The OCC's 2020 penalty against Capital One focused mainly on which failure?
A. Using a cloud provider at all
B. Governance: no effective risk assessment before the cloud migration, internal audit not reporting weaknesses to the audit committee, and a board that did not hold management accountable
C. Not having a bug bounty programme
D. Paying the attacker

*Answer:* B. Governance: no effective risk assessment before the cloud migration, internal audit not reporting weaknesses to the audit committee, and a board that did not hold management accountable. The consent order's findings were about risk assessment, internal audit and board oversight. These are the governance roles from lesson 1.

## Sources

- [NIST CSWP 29: The NIST Cybersecurity Framework (CSF) 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
- [NIST SP 800-39: Managing Information Security Risk](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-39.pdf)
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf)
- [IIA: The Three Lines Model (2020)](https://www.theiia.org/globalassets/documents/resources/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense-july-2020/three-lines-model-updated-english.pdf)
- [FAIR Institute: FAIR Standard v3.0 (2025)](https://www.fairinstitute.org/hubfs/Standards%20Artifacts/Factor%20Analysis%20of%20Information%20Risk%20(FAIR)%20Standard%20v3.0%20(January%202025).pdf)
- [FIPS PUB 65: Guideline for ADP Risk Analysis (1979)](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub65.pdf)
- [Metropolis: The Beginning of the Monte Carlo Method (Los Alamos Science, 1987)](https://permalink.lanl.gov/object/tr?what=info:lanl-repo/lareport/LA-UR-88-9067)
- [Gordon and Loeb: The Economics of Information Security Investment (2002, copy)](https://www2.bdoargentina.com/eventos/The%20Economics%20of%20Information%20Security%20Investment.pdf)
- [Willemson: On the Gordon and Loeb model (WEIS 2006)](https://www.econinfosec.org/archive/weis2006/docs/12.pdf)
- [CIS Controls Implementation Groups](https://www.cisecurity.org/controls/implementation-groups)
- [PCI SSC: PCI DSS v4.0.1 published](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1)
- [Terraform JSON output format](https://developer.hashicorp.com/terraform/internals/json-format)
- [Open Policy Agent: Terraform policies](https://www.openpolicyagent.org/docs/terraform)
- [GDPR, Regulation (EU) 2016/679 (Publications Office)](http://publications.europa.eu/resource/cellar/3e485e15-11bd-11e6-ba9a-01aa75ed71a1.0006.03/DOC_1)
- [NIS2 Directive (EU) 2022/2555 (Publications Office)](http://publications.europa.eu/resource/cellar/9b84d482-85bd-11ed-9887-01aa75ed71a1.0006.03/DOC_1)
- [ICO penalty notice: British Airways (2020)](https://ico.org.uk/media2/migrated/2618421/ba-penalty-20201016.pdf)
- [ICO penalty notice: Marriott International (2020)](https://ico.org.uk/media2/migrated/2618524/marriott-international-inc-mpn-20201030.pdf)
- [SEC Release 33-11216: Cybersecurity disclosure rules (Federal Register)](https://www.govinfo.gov/content/pkg/FR-2023-08-04/pdf/2023-16194.pdf)
- [SEC v. SolarWinds and Brown, opinion and order (SDNY, 2024)](https://nysd.uscourts.gov/sites/default/files/2024-07/SolarWinds%20Opinion%20%28Dkt.%20125%29.pdf)
- [United States v. Sullivan, Ninth Circuit amended opinion (2025)](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)
- [US House Oversight: The Equifax Data Breach (2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [OCC: USD 80 million penalty against Capital One (2020)](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html)
- [CrowdStrike: Channel File 291 root cause analysis](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)
- [NCSC: Cyber insurance guidance](https://www.ncsc.gov.uk/guidance/cyber-insurance-guidance)
