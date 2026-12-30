# Resilience, business continuity and disaster recovery

Size recovery from a business impact analysis, engineer availability, design backups that survive mistakes, fires and attackers, test restores, run a crisis, and meet DORA and UK resilience rules.

Security · Core · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/business-continuity-resilience

Why it matters: CISSP Domain 7 (BCP/DRP), Security+ resilience and recovery objectives, CCSP, CyBOK resilience; 'disaster recovery' has 0 hits in the existing 38. Takes backups out of draft data-security-dlp.

Prerequisites: [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md), [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Run a business impact analysis and derive MTD, RTO and RPO, including the limits that dependencies impose
- Compute availability for serial and redundant designs and explain why shared failure domains undo redundancy
- Explain why high availability is not disaster recovery, using GitLab 2017, Atlassian 2022 and UniSuper 2024
- Design a backup set (3-2-1-1-0, time-based retention, separate control planes, isolated restore) and prove it by testing
- Choose a DR site or cloud strategy for a given RTO and cost, and keep keys, admin access and security tools recoverable
- Plan crisis management and exercises, and explain what DORA and PRA SS1/21 require for continuity and resilience testing

## Lesson 1: Resilience, continuity and recovery: the words and the plans

At 00:46 on 10 March 2021 a fire started in SBG2, one of four OVHcloud data-centre buildings in Strasbourg, France (OVHcloud is a large French hosting and cloud provider). Octave Klaba, its founder and chairman, posted on Twitter that the whole site had been isolated, affecting all services in SBG1 to SBG4, and added: "We recommend to activate your Disaster Recovery Plan."

That sentence assumes every customer has a plan, knows which plan it is, and has practised it. This course is about building that plan and the things behind it. The incident response course taught you to handle an incident; this course asks what the business needs to keep running while you do, and how fast it must come back.

Three words get mixed up, so fix them first. NIST SP 800-34 (the US National Institute of Standards and Technology's contingency planning guide for information systems, Rev. 1) defines them like this:

- **Resilience**: the ability to quickly adapt and recover from any known or unknown changes to the environment. NIST calls it an end state, not a process: the goal is to keep essential functions running during any kind of disruption.
- **Continuity planning** applies to the *business*: keeping critical functions and processes going during and after a disruption.
- **Contingency planning** applies to *information systems*: the steps to recover all or part of a system at its current location or a new one.

Recovery is what you do; continuity is what the business experiences while you do it; resilience is how little the business notices.

SP 800-34 lists a family of plans, and real organisations need several of them:

- **OEP** (occupant emergency plan): first response for the people in a building: evacuation, fire, medical emergency.
- **Cyber incident response plan**: detect, respond to and recover from attacks (the incident response course).
- **DRP** (disaster recovery plan): for major, usually physical disruptions that deny access to the primary facility for a long time; it moves systems to an **alternate site**.
- **ISCP** (information system contingency plan): recovers one system, wherever it runs. After a DRP has moved a site, each system uses its own ISCP.
- **BCP** (business continuity plan): keeps a business process, such as payroll or customer service, going during and after the disruption, even by manual means.
- **Crisis communications plan**: who may speak to staff, customers and the public, with templates.
- **COOP** (continuity of operations plan): the US federal government's version, restoring mission essential functions at an alternate site for up to 30 days.

**Animation: One disruption, several plans (after NIST SP 800-34)**
1. The plan family. Each plan answers a different question: are people safe, is there an attacker, is the site usable, is each system back, is the business process still running, and who tells the world.
2. A data-centre fire (OVHcloud, March 2021): people first (OEP), then the DRP moves systems to another site, each ISCP brings its system back, the BCP keeps customers served, and crisis comms speaks for the company.
3. A mistaken deletion on a production database (GitLab, January 2017): the building is fine and there is no attacker, so no OEP or DRP. The ISCP restores the database while the BCP and comms handle customers.
4. Ransomware: the cyber IR plan leads (contain, find the way in), and recovery runs through the same ISCPs and BCP. Plans must agree on who decides what, or they collide.

```
# Which NIST SP 800-34 plans does a disruption activate? (simplified routing)
def plans_for(event):
    plans = []
    if event["people_in_danger"]:
        plans.append("OEP (occupant emergency)")
    if event["malicious"]:
        plans.append("Cyber incident response plan")
    if event["site_unusable"]:
        plans.append("DRP (move systems to alternate site)")
    if event["systems_down"]:
        plans.append("ISCP (recover each system)")
    if event["business_process_stopped"]:
        plans.append("BCP (keep the process running)")
    if event["public_or_customer_impact"]:
        plans.append("Crisis communications plan")
    return plans

fire = dict(people_in_danger=True, malicious=False, site_unusable=True,
            systems_down=True, business_process_stopped=True,
            public_or_customer_impact=True)
bad_delete = dict(people_in_danger=False, malicious=False, site_unusable=False,
                  systems_down=True, business_process_stopped=True,
                  public_or_customer_impact=True)
for name, ev in [("data-centre fire", fire), ("wrong-host delete", bad_delete)]:
    print(name, "->", "; ".join(plans_for(ev)))
```
*A toy router from the features of a disruption to the plans it activates. For the fire it prints OEP, DRP, ISCP, BCP and crisis communications; for the wrong-host delete only ISCP, BCP and crisis communications.*

SP 800-34 describes contingency planning as seven steps, which this course follows: develop the policy; conduct the **business impact analysis** (lessons 2 and 3); identify preventive controls (lessons 4 to 9); create recovery strategies (lessons 8 to 11); write the plan; train, test and exercise it (lesson 13); and keep it up to date. When a plan is used, it runs in three phases: **activation and notification** (decide the plan applies, call people), **recovery** (restore temporary operations), and **reconstitution** (return to normal, test, and stand down).

In the vocabulary of NIST CSF 2.0 from the risk course, this course is mostly the **Recover** function, with a large share of **Protect** (backups, redundancy) and **Govern** (who sets the targets).

> **warn:** A disaster recovery plan is not a business continuity plan. The DRP brings systems back at another site; the BCP keeps the business working while they are gone, often by hand. Maersk staff booked containers through WhatsApp and personal Gmail during NotPetya: that was continuity without systems, improvised because it was not planned.

> **key:** Resilience is the outcome; continuity is about business processes; contingency and disaster recovery are about systems and sites. A real organisation needs a small family of plans that agree with each other on who decides, in what order things come back, and who speaks.

**Quiz:** A ransomware attack encrypts your billing system, but the office building and the data centre are untouched. Which plan is LEAST likely to be activated?
A. The cyber incident response plan
B. The information system contingency plan for billing
C. The disaster recovery plan for relocating to an alternate site
D. The crisis communications plan

*Answer:* C. The disaster recovery plan for relocating to an alternate site. SP 800-34 scopes the DRP to disruptions that deny access to the primary facility and require relocation. Here the facility works; the incident response (IR) plan handles the attacker, the billing ISCP restores the system in place, and crisis comms handles customers.

**Quiz:** What does NIST SP 800-34 say distinguishes continuity planning from contingency planning?
A. Continuity planning applies to business functions and processes; contingency planning applies to recovering information systems
B. Continuity planning is for natural disasters; contingency planning is for cyber attacks
C. Continuity is required by law; contingency is optional
D. They are synonyms used by different agencies

*Answer:* A. Continuity planning applies to business functions and processes; contingency planning applies to recovering information systems. SP 800-34: continuity planning normally applies to the mission or business itself; contingency planning normally applies to information systems. Both cover any cause, which is why neither is tied to attacks or to weather.

## Lesson 2: Business impact analysis: from processes to tolerable downtime

Before you buy a second data centre, find out what actually hurts when things stop. A **business impact analysis** (BIA) is that study: for each business process, what happens to the organisation, hour by hour, if it cannot run, and how long can that go on.

A tiny example. A shop has three processes: online ordering, payroll and the staff wiki. Ordering loses sales every hour it is down. Payroll can be down for days, as long as it runs before payday. The wiki can be down for a week. The same server outage means three different things, and the BIA writes those differences down so that recovery money goes to ordering first.

SP 800-34 describes the BIA in three steps:

1. **Determine business processes and recovery criticality.** Work with process owners to list the processes a system supports and the impact of losing each, in units that mean something to the organisation (costs, staff overtime, fees, safety, legal duties). The availability impact level from FIPS 199 (Federal Information Processing Standard 199: low, moderate or high) is the starting point.
2. **Identify resource requirements**: every component the process needs (servers, databases, network links, people, suppliers).
3. **Identify recovery priorities**: the order in which resources come back, from criticality, outage impacts and tolerable downtime.

DORA (Digital Operational Resilience Act), the EU regulation from the risk course, makes a BIA mandatory for financial entities (Article 11(5)) and asks it to cover business functions, support processes, third-party dependencies, information assets and their interdependencies.

The key output is the **maximum tolerable downtime** (MTD): in SP 800-34's words, the total amount of time the system owner or authorising official is willing to accept for a business process outage, including all impact considerations. It is a business decision, made by the people who own the loss, not by IT. (The first edition of SP 800-34 called it the maximum allowable outage.)

To find it, list impact over time. Impacts are rarely linear: they jump when a contract penalty starts, when a regulator must be told, or when customers start leaving. The script below adds two such steps (a contract penalty and a regulator report) to a steady revenue loss and finds the last hour that stays within the loss management said it accepts.

```
# Business impact of an outage of "online ordering", hour by hour.
# Illustrative numbers agreed with the process owner (not real data).
REVENUE_PER_HOUR = 20_000          # USD of orders that go to competitors
SLA_PENALTY = (8, 150_000)         # after 8 h, contract penalties start
REGULATOR = (48, 500_000)          # after 48 h, a reportable failure (est.)
TOLERANCE = 1_000_000              # most loss management will accept

def impact(hours):
    cost = REVENUE_PER_HOUR * hours
    if hours > SLA_PENALTY[0]:
        cost += SLA_PENALTY[1]
    if hours > REGULATOR[0]:
        cost += REGULATOR[1]
    return cost

for h in (4, 8, 9, 24, 40, 42, 48, 49):
    print(f"{h:>3} h  USD {impact(h):>9,}")
mtd = next(h for h in range(1, 200) if impact(h) > TOLERANCE) - 1
print("MTD (last hour within tolerance):", mtd, "h")
```

```
  4 h  USD    80,000
  8 h  USD   160,000
  9 h  USD   330,000
 24 h  USD   630,000
 40 h  USD   950,000
 42 h  USD   990,000
 48 h  USD 1,110,000
 49 h  USD 1,630,000
MTD (last hour within tolerance): 42 h
```
*Output. The penalty step at hour 9 and the regulator step at hour 49 matter more than the steady loss; the MTD of 42 h comes from where the total first exceeds USD 1 million (hour 43).*

Recovery capability costs money too. SP 800-34 draws two curves against the length of a disruption: the **cost of disruption** rises the longer you are down, while the **cost to recover** falls the longer you are allowed to take (a mirrored site that fails over in seconds costs far more than tapes restored over two days). The point where they cross is SP 800-34's **cost balance point**, and it differs for every system.

**Animation: Cost balancing (simplified model, thousands of USD)**
1. At USD 20,000 per hour of disruption and a recovery cost factor of 3,000, the curves cross near 11.8 hours (about USD 235,000 each). A shorter target means a much more expensive recovery solution.
2. A process that loses USD 40,000 per hour pulls the crossing earlier: faster recovery is now worth paying for.
3. If fast recovery is very expensive (factor 6,000) and disruption cheap, the balance point moves out to about a day (24 hours). The wiki in the shop example lives here.

> **warn:** Do not let IT set the MTD by asking "how fast could we restore it?". That gives you the current capability, not the requirement. The BIA asks the process owner "how long until this becomes unacceptable?", and the gap between the two answers is the work of the rest of this course.

> **key:** A BIA turns "everything is critical" into an ordered list: for each process, the impact over time, the resources it needs, and its maximum tolerable downtime, decided by the people who own the loss. Everything later (targets, backups, sites, tests) is sized from it.

**Quiz:** In the script, the contract penalty grows from USD 150,000 to USD 400,000. What happens to the MTD?
A. It stays at 42 h because the penalty is a one-off
B. It gets shorter, because the total crosses USD 1 million earlier
C. It gets longer, because penalties are paid by the customer
D. It cannot be computed any more

*Answer:* B. It gets shorter, because the total crosses USD 1 million earlier. The penalty applies from hour 9, so every later hour carries USD 250,000 more. Then 20,000 x h + 400,000 first exceeds USD 1 million at hour 31, so the MTD drops to 30 h. Steps in the impact curve move the MTD more than the hourly rate does.

**Quiz:** Who should decide a process's maximum tolerable downtime?
A. The backup administrator, from measured restore times
B. The security team, from the threat model
C. The process owner and leadership who carry the impact
D. The cloud provider, from its service level agreement

*Answer:* C. The process owner and leadership who carry the impact. SP 800-34 defines MTD as the time the system owner or authorising official is willing to accept, including all impacts. Restore times and SLAs are capabilities to compare against it, not the requirement itself.

## Lesson 3: MTD, RTO and RPO: the arithmetic and the dependency trap

SP 800-34 defines two recovery targets: the **recovery point objective** (RPO), how far back in time the recovered data may be, and the **recovery time objective** (RTO), how long a system may be down. This lesson puts numbers on them and connects them to the MTD.

A tiny example. The BIA gave online ordering an MTD of 42 hours. While the system is down, staff take orders on paper; once it is back, typing those orders in takes 6 hours. So the *system* must be back within 36 hours, or the *process* misses its 42.

SP 800-34 states the rules precisely:

- The **RTO** is the maximum time a system resource can stay unavailable before there is an unacceptable impact on other resources, the supported processes and the MTD.
- Because the RTO must keep the process inside the MTD, it must normally be *shorter* than the MTD: time to reprocess data has to be added to the RTO to stay within the MTD.
- The **RPO** is the point in time before the outage to which data can be recovered, given the most recent backup. Unlike the RTO, it is *not* part of the MTD; it measures how much data loss the process can tolerate.

If the RTO cannot be met today and the MTD will not move, SP 800-34 says to open a plan of action and milestones: a tracked remediation item, like the risk register entries in the risk course.

$$
\text{RTO} + T_{\text{reprocess}} \le \text{MTD} \qquad \text{RPO}_{\text{worst}} \approx \text{copy interval} + \text{copy lag}
$$
*The time budget, and a rule of thumb for worst-case data loss: a failure just before the next copy loses a whole interval plus whatever had not yet been shipped.*

```
from graphlib import TopologicalSorter

MTD = 42            # hours, from the BIA
REPROCESS = 6       # hours to re-enter orders taken on paper meanwhile
print("RTO budget for the ordering system:", MTD - REPROCESS, "h")

# Worst-case data loss = time between copies + time to ship a copy
for name, every, lag in [("nightly dump", 24, 1), ("hourly snapshot", 1, 0.25),
                         ("log shipping", 0.0833, 0.0167)]:
    print(f"RPO {name:<16} up to {every + lag:5.2f} h")

# Restore times (h) and what each needs first (simplified estate)
restore = {"network": 2, "identity": 6, "database": 10, "app servers": 3,
           "ordering": 1}
needs = {"network": [], "identity": ["network"], "database": ["network"],
         "app servers": ["identity"], "ordering": ["database", "app servers"]}
done = {}
for svc in TopologicalSorter(needs).static_order():
    start = max((done[d] for d in needs[svc]), default=0)
    done[svc] = start + restore[svc]
    print(f"{svc:<12} ready at {done[svc]:>2} h")
print("Achievable RTO:", done["ordering"], "h; sum of restore times:",
      sum(restore.values()), "h")
```

```
RTO budget for the ordering system: 36 h
RPO nightly dump     up to 25.00 h
RPO hourly snapshot  up to  1.25 h
RPO log shipping     up to  0.10 h
network      ready at  2 h
identity     ready at  8 h
database     ready at 12 h
app servers  ready at 11 h
ordering     ready at 13 h
Achievable RTO: 13 h; sum of restore times: 22 h
```
*Output. The achievable RTO is the longest chain of dependencies: network (2 h), database (10 h), then ordering (1 h), 13 h in all. The identity chain (network, identity, app servers) is ready at 11 h, so it has 1 h of slack. It is not the sum of all restores, assuming teams work in parallel.*

**The dependency trap.** A system's RTO is meaningless on its own. Ordering cannot come back before its database, its identity provider and the network. So the achievable RTO of a service is the longest path through its dependency graph, and every dependency on that path needs an RTO shorter than the service's by the time of every step after it. In the script, the 13-hour RTO for ordering runs along network, database, ordering, so the database must be back by 12 hours; identity sits on the other chain and must be back by 9 hours (that chain has 1 hour of slack), even if identity's own owner would have accepted 24.

The same graph also gives the order of a rebuild; here it sets *targets*: when the BIA gives a business process a short MTD, that short time flows down to every shared component under it. This is why identity, DNS, the network and the backup system itself usually end up with the shortest RTOs in the company.

**Animation: One outage of online ordering (from the scripts, synthetic)**
1. Hour 0: the last good copy. Hour 6: the database is lost. With an hourly snapshot the gap would be at most 1.25 h; with only a nightly dump, these 6 hours of orders are gone.
2. Restore along the critical path takes 13 hours. Meanwhile the BCP keeps the process alive by hand: orders on paper.
3. System back at hour 19, but the process is not normal until the paper orders are typed in: 6 more hours of reprocessing.
4. The MTD of 42 h runs from the outage, so the process must be normal by hour 48. It is normal at hour 25: 23 hours of margin. The RTO budget was 36 h; the achievable RTO is 13 h.

**Predict:** Your database replicates synchronously to a second zone, so its RPO is close to zero for a zone failure. A bad migration deletes half the customers' rows at 10:00 and nobody notices until 16:00. What is the RPO now?

*Answer:* The replica received the deletion at 10:00 too, so it holds the same damage. Your real RPO is set by the most recent copy taken *before* 10:00 that the deletion did not reach: 09:59 with point-in-time recovery from an archived log, otherwise an hourly snapshot from 09:00 or last night's backup, and good writes made after 10:00 must be replayed. RPO is not one number per system; it is one number per *failure type*, and logical errors get the worst one unless you keep point-in-time recovery. Lesson 5 shows this happening.

> **key:** RTO plus reprocessing time must fit inside the MTD. A service's achievable RTO is the longest path through its dependencies, so shared components inherit the shortest targets. State RPO per failure type: replication protects against losing a site, not against bad writes.

**Quiz:** The ordering process has an MTD of 24 h and needs 4 h of data reprocessing after any restore. Its database restores in 10 h, but identity takes 16 h and must be up first. What should happen?
A. Nothing: the database's 10 h is well under 24 h
B. Set ordering's RTO to 24 h, since that is the MTD
C. Record a gap: the critical path is at least 26 h against a 20 h RTO budget, so identity recovery must get faster
D. Drop the reprocessing step from the plan

*Answer:* C. Record a gap: the critical path is at least 26 h against a 20 h RTO budget, so identity recovery must get faster. The RTO budget is 24 - 4 = 20 h. With identity first, ordering cannot be back before 16 + 10 = 26 h, so the plan misses. SP 800-34 says to track this with a plan of action and milestones, and the fix belongs to identity, a shared dependency.

**Quiz:** Why does SP 800-34 say RPO is not part of the MTD?
A. RPO measures how much data may be lost, not how long the process is down
B. RPO is set by the vendor rather than the business
C. RPO only applies to databases, MTD only to servers
D. RPO is always shorter than the MTD, so it never matters

*Answer:* A. RPO measures how much data may be lost, not how long the process is down. MTD is a duration of outage. RPO is a point in time to which data is recovered: a statement about tolerable data loss. A system can come back in 1 hour (good RTO) with a day of data missing (bad RPO), or the reverse.

## Lesson 4: Availability engineering: nines, redundancy and failure domains

Recovery is what happens after something stops. **High availability** (HA) is engineering so that it does not stop: redundant components that take over automatically. Before comparing HA with disaster recovery (lesson 5), learn to put numbers on it.

AWS's Well-Architected reliability pillar defines **availability** as the percentage of time a workload is available for use, meaning it performs its agreed function, over a period such as a month or a year. "Three nines" is 99.9%, "five nines" 99.999%. A tiny example: a service available 99.9% of a year may be down for about 8.8 hours of that year in total. AWS advises counting planned maintenance as downtime, because users want the service then too.

```
HOURS_PER_YEAR = 365 * 24

def downtime_per_year(a):
    return (1 - a) * HOURS_PER_YEAR

for a in (0.99, 0.999, 0.9999, 0.99999):
    print(f"{a:.3%} -> {downtime_per_year(a) * 60:8.1f} min/year")

serial = 0.9999 * 0.9999 * 0.9999          # hard dependencies multiply
print(f"app 99.99% with two 99.99% hard deps: {serial:.4%}")

pair = 1 - (1 - 0.999) ** 2                 # two independent copies
print(f"two independent 99.9% copies: {pair:.4%}")

# Same pair, but 1 failure in 10 is a shared cause (same power feed)
p_fail, shared = 0.001, 0.1
pair_shared = 1 - (shared * p_fail + ((1 - shared) * p_fail) ** 2)
print(f"same pair with a 10% common cause: {pair_shared:.4%}")

mtbf_h, mttr_h = 150 * 24, 1
print(f"MTBF 150 d, MTTR 1 h: {mtbf_h / (mtbf_h + mttr_h):.4%}")
```

```
99.000% ->   5256.0 min/year
99.900% ->    525.6 min/year
99.990% ->     52.6 min/year
99.999% ->      5.3 min/year
app 99.99% with two 99.99% hard deps: 99.9700%
two independent 99.9% copies: 99.9999%
same pair with a 10% common cause: 99.9899%
MTBF 150 d, MTTR 1 h: 99.9722%
```
*Output. Every extra nine divides the yearly downtime budget by ten.*

Three rules from the AWS pillar, all in the script:

- **Hard dependencies multiply.** If your app needs two other systems to work, its availability is at most the product: 99.99% x 99.99% x 99.99% is about 99.97%. Every dependency costs you some availability.
- **Independent redundant copies multiply failure rates.** Two independent components at 99.9% each give 100% - (0.1% x 0.1%) = 99.9999%: six nines from two sets of three.
- **Availability from repair times**: availability is about MTBF / (MTBF + MTTR), where MTBF is the mean time between failures and MTTR the mean time to recover. A component that fails every 150 days and takes 1 hour to recover is about 99.97% available. Cutting MTTR is often cheaper than raising MTBF, and it is exactly what restore testing and runbooks do.

The word that carries the redundancy rule is **independent**. Two servers on the same power feed, the same storage array, the same software version or the same administrator account fail together. Engineers call a group of components that a single cause can take down a **failure domain**, and a cause that hits several redundant copies at once a **common cause** (or common mode) failure.

The script's last pair assumes one failure in ten is shared. That small share is enough to undo the extra nines: the pair drops from six nines to about four (99.9899%), because now almost all of the pair's downtime comes from the shared cause. The plot below shows how fast this happens.

**Animation: A redundant pair: downtime vs shared-cause fraction (simplified model)**
1. Two copies at 99.9% each. With fully independent failures the pair is down about half a minute a year. Model: a shared cause takes both copies down; other failures need both to fail at once.
2. At 10% shared causes the pair is down about 53 minutes a year, a hundred times worse. At 50% it is about 263 minutes: barely better than one copy alone (526).
3. Making each copy better (99.98%) helps, but the line still climbs with the shared fraction. Removing shared causes (separate power, versions, credentials, sites) beats polishing components.

Typical failure domains, from small to large: a disk, a server, a rack (shared power and switch), a building, a site or availability zone (an isolated data-centre group within a region), a region, a whole cloud provider, and two that people forget: a **software version** (every node runs the same buggy release) and an **identity or admin plane** (one account can delete every copy). OVHcloud's fire took out a building and, through isolation, a site; CrowdStrike's update took out a software domain across thousands of companies; and an attacker who holds one identity domain, such as Windows Domain Admin, can reach every backup that trusts it (lesson 9 shows the defence).

> **warn:** Nines from a vendor apply to the vendor's component, under its definition of "available". Your service's availability is lower: it multiplies every hard dependency, and redundancy only helps for failures that do not hit all copies at once.

> **key:** Availability = uptime over total time. Hard dependencies multiply availabilities; independent redundant copies multiply failure rates; MTTR is a lever as strong as MTBF. Redundancy is only as good as its independence, so map failure domains, including software versions and admin identities.

**Quiz:** Two web servers in different availability zones each run at 99.9%, but both read their configuration from one config service at 99.95% that they cannot start without. Roughly what is the availability of the web tier?
A. About 99.9999%, because the servers are redundant
B. About 99.9%, the availability of one server
C. About 99.85%, the sum of the losses
D. About 99.95%, because the shared hard dependency caps it

*Answer:* D. About 99.95%, because the shared hard dependency caps it. The pair alone gives about 99.9999%, but it has a hard dependency on a single 99.95% service, so multiply: 0.999999 x 0.9995 is about 99.95%. The shared dependency is now the failure domain that matters.

**Quiz:** Which change most improves a redundant database pair whose two nodes run the same version, on the same storage array, managed by the same admin account?
A. Buying faster disks for each node
B. Adding a third node on the same array
C. Moving one copy to separate storage and a separately administered account
D. Raising each node's MTBF with better hardware

*Answer:* C. Moving one copy to separate storage and a separately administered account. The pair's weakness is shared causes, not each node's quality. Separating storage and admin identity removes common-cause failures; a third node on the same array shares the same domain.

## Lesson 5: High availability is not disaster recovery: GitLab, January 2017

HA protects you from a component dying. It does not protect you from a *correct-looking but wrong* change, because redundancy faithfully copies wrong changes. Google's SRE book (*Site Reliability Engineering*, written by Google engineers about running production systems) puts it bluntly in its data integrity chapter: replication and redundancy are not recoverability. Datastores that sync replicas push "a corrupt database row or errant delete" to every copy, likely before you can isolate the problem.

A tiny example in the script below: a primary and a replica, plus a snapshot taken earlier. One normal write, then one mistaken "delete everything". The replica obeys both.

```
import copy

primary = {"issue:1": "bug", "issue:2": "feature"}
replica = copy.deepcopy(primary)
snapshot = copy.deepcopy(primary)          # point-in-time copy, taken earlier

def write(op, key=None, value=None):
    for db in (primary, replica):          # replication: every change, everywhere
        if op == "put":
            db[key] = value
        elif op == "delete_all":           # a bad migration or a mistaken command
            db.clear()

write("put", "issue:3", "new comment")
before = set(primary)
write("delete_all")

print("primary :", primary)
print("replica :", replica)
print("snapshot:", snapshot)
print("lost even with the snapshot:", sorted(before - set(snapshot)))
```
*Output: primary: {}; replica: {}; snapshot: {'issue:1': 'bug', 'issue:2': 'feature'}; lost even with the snapshot: ['issue:3']. Only a copy that did not follow the deletion can undo it, and anything written after that copy is lost.*

**GitLab.com, 31 January 2017**, from GitLab's own postmortem. GitLab.com ran PostgreSQL (an open-source relational database) with one primary, `db1`, and one secondary, `db2`, in **hot standby**: kept continuously up to date from the primary so it can take over, and used only for failover. The secondary followed the primary through the **WAL** (write-ahead log: every change is written to a log before it is applied, so the log can be replayed elsewhere).

That evening, a spike in load, partly spam and partly a background job deleting a GitLab employee's account that a troll had reported for abuse, made replication fall behind. The WAL segments the secondary needed were already removed from the primary, and GitLab was not archiving WAL, so the secondary had to be rebuilt by hand: wipe its data directory, then copy the database across with `pg_basebackup` (PostgreSQL's tool for copying a running database). Its other copies were nightly `pg_dump` exports and disk snapshots made with LVM (Linux's Logical Volume Manager).

**Animation: GitLab.com, 31 January 2017 (times UTC, from the postmortem)**
1. About 23:00: under heavy load, replication fails. The WAL segments db2 needs are already gone from db1, and there is no WAL archive to fetch them from.
2. To resync, an engineer wipes db2's data directory and runs pg_basebackup. It hangs silently. Changing max_wal_senders (3 to 32) makes PostgreSQL refuse to restart until max_connections is cut from 8000 to 2000.
3. Around 23:00 to 23:30: believing leftover files block the copy, an engineer wipes the data directory again, but on db1, not db2. They stop it a second or two later (the live notes log 23:27); about 300 GB is already gone.
4. Both database hosts are now empty: db2 was emptied on purpose for the resync, db1 by mistake. The HA pair offers nothing. Everyone turns to the backups.
5. The nightly pg_dump backups are missing, Azure disk snapshots were never enabled for the database servers, and the daily LVM snapshot is almost 24 h old. A manual LVM snapshot from about 6 h earlier, made for staging, is the best copy.

**What was lost and how long it took.** GitLab restored to the state of 17:20 UTC, losing database changes made from then until the deletion: by its estimate at least 5,000 projects, 5,000 comments and about 700 new user accounts. Git repositories and wikis were stored separately and were not lost. The only usable copy sat on staging machines with cheap, throttled network disks (about 60 Mbps), so copying it back took about 18 hours; GitLab.com was restored on 1 February around 17:00 to 18:00 UTC.

Note what did *not* happen: replication did not copy the `rm` to the standby. The standby was useless because it was being rebuilt at the very moment it was needed, which is common: failover replicas are a single, live, operational copy, maintained by the same people under the same pressure. GitLab's postmortem says it plainly: replication was "primarily used for failover purposes and not for disaster recovery".

**Predict:** GitLab's first public notes said: "out of five backup/replication techniques deployed none are working reliably or set up in the first place." Before reading lesson 6, guess the most common reason a backup that runs every night turns out to be empty.

*Answer:* It failed silently and nobody was watching. At GitLab, the nightly `pg_dump` ran PostgreSQL 9.2 tools against a 9.6 database, errored out every time, and uploaded nothing. Failure emails existed, but were rejected by the receiving mail server, so no one saw them. The postmortem's root cause for why the procedure was never tested: "there was no ownership". Lesson 6 is about making that impossible.

> **key:** High availability copies every change, good or bad, as fast as it can; it protects against component failure. Disaster recovery needs copies that did *not* follow the bad change: point-in-time backups or snapshots, kept separately. Ask of every copy: which failures does it survive?

**Quiz:** A team says: "We don't need backups, our database has three synchronous replicas in three zones." Which event do the replicas NOT protect against?
A. One zone losing power
B. One replica's disk failing
C. A network partition isolating one zone
D. A deployment that runs a migration dropping a column

*Answer:* D. A deployment that runs a migration dropping a column. A migration is a valid write: all three replicas apply it. Zone, disk and partition failures are what replicas are for. Recovering from the bad migration needs a point-in-time copy from before it ran.

**Quiz:** Why could GitLab not fail over to db2 when db1's data was deleted?
A. db2 had automatically replayed the deletion from db1
B. db2's data directory had already been wiped deliberately to rebuild replication
C. db2 was in a different cloud region and could not be reached
D. db2 ran an older PostgreSQL version

*Answer:* B. db2's data directory had already been wiped deliberately to rebuild replication. The postmortem's 5 whys: the secondary's data was wiped as part of restoring replication. The `rm` on db1 was a filesystem command, not a replicated SQL write; the standby simply had nothing left to offer.

## Lesson 6: Backups nobody restored: monitoring and testing that prove recovery

Google's SRE book repeats an old saying: "No one really wants to make backups; what people really want are restores." A backup job that runs every night proves only that a job runs. The question that matters is whether, today, under pressure, you can get the data back within the RTO.

A tiny example from GitLab's postmortem. The nightly backup ran `pg_dump` (PostgreSQL's tool that writes a database out as a file of SQL statements) and uploaded the file to Amazon S3. On 31 January 2017 the bucket was empty. The runs had been failing, and nobody knew.

**Why it failed silently**, from the postmortem's root cause analysis:

1. The job ran on an application server, not the database server. GitLab's Omnibus package (its all-in-one installer) picks the PostgreSQL tool version by reading the database's data directory; there was none on that server, so it defaulted to 9.2 tools while the database ran 9.6. A major version mismatch made `pg_dump` exit with an error.
2. Cron (the Unix job scheduler) sent failure emails, but the receiving mail server rejected them because they failed DMARC (Domain-based Message Authentication, Reporting and Conformance, which lets receiving servers reject mail that fails sender authentication): the cron mail was not authenticated for GitLab's domain. So no failure ever reached a person.
3. Why was the procedure never tested? In the postmortem's words: "there was no ownership, as a result nobody was responsible for testing this procedure."

Three failures, three fixes: check the result of every step, alert on the *absence of success* through a channel that is itself monitored, and give the backup an owner.

**Animation: GitLab's copies of the production database, 31 January 2017**
1. Four procedures (the live notes counted five techniques). 1 = yes, 0 = no, all from GitLab's postmortem.
2. pg_dump to S3: the real backup, designed for recovery, covering the database. Unusable: every run had failed and the bucket was empty.
3. Azure disk snapshots: built to restore whole disks, but enabled only for file servers, not the database, "as we assumed that our other backup procedures were sufficient".
4. db2: a failover replica, not a backup, and wiped for resync that night.
5. The copy that saved the day was an LVM snapshot made to refresh staging, "not really meant to be used for disaster recovery", taken by hand 6 hours earlier. LVM is Linux's Logical Volume Manager.

**Fix the job first.** The vulnerable version below throws errors away and uploads whatever file exists. The fixed version stops on any failure, refuses a suspiciously small dump, and records a success timestamp only when everything worked. Both were run here against a stub `pg_dump` that fails like GitLab's did.

```
#!/bin/sh
# Nightly job: errors go nowhere, and the upload runs anyway
pg_dump app > backup/app.sql 2>/dev/null
upload backup/app.sql

# output (exit status 0, so the scheduler sees success):
# uploaded backup/app.sql (0 bytes)
```
*Vulnerable: stderr is discarded and nothing checks pg_dump's exit status, so an empty file is uploaded and the job still exits 0.*

```
#!/bin/bash
set -euo pipefail              # any failing command stops the job
out=backup/app-$(date +%F).sql
pg_dump app > "$out"           # errors reach the job log
size=$(wc -c < "$out")
if [ "$size" -lt 1000000 ]; then
  echo "dump only $size bytes, refusing to upload" >&2; exit 1
fi
upload "$out"
push_metric backup_last_success_timestamp "$(date +%s)"

# output (exit status 1, so the job is marked failed):
# pg_dump: error: server version mismatch
```
*Fixed: set -e stops at the first failing command (pipefail would also catch a failure hidden in a pipeline such as pg_dump | gzip), and the size check catches dumps that 'succeed' with nothing in them. The timestamp is the only proof of success.*

**Alert on silence, not on failure messages.** A failure email depends on the failing system to send it and on mail to deliver it. Instead, store the time of the last *successful* backup as a metric, and alert when it gets too old. In Prometheus (an open-source monitoring system that scrapes numeric metrics and evaluates alert rules), the rule is one line: `time() - backup_last_success_timestamp > 26 * 3600`, meaning no success for 26 hours. Add `absent(backup_last_success_timestamp)` as a second rule, so the alert also fires if the metric itself disappears (for example, the exporter or the push gateway holding it is gone). Together they fire whether the job errored, hung, was deleted, or the server is gone. GitLab's own follow-up list included "Prometheus monitoring for backups", "Automated testing of recovering PostgreSQL database backups" and "Assign an owner for data durability".

**Then test the restore, automatically.** The SRE book's advice: "you only know that you can recover your recent state if you actually do so", so automate restore tests and run them continuously. Its checklist: are the backups valid and complete, or empty? Are there enough machines to restore? Does the restore finish in reasonable wall time? Can you watch its progress? Does it depend on anything outside your control, such as an offsite media vault that is not open 24/7? NIST SP 800-209 (storage infrastructure security guidelines) asks for backup tests at least monthly for critical data and, where restore speed matters, a full end-to-end restore into a sandbox recovery environment.

```
import sqlite3, time, os

def make_prod(path):
    db = sqlite3.connect(path)
    db.execute("CREATE TABLE issues(id INTEGER PRIMARY KEY, title TEXT)")
    db.executemany("INSERT INTO issues(title) VALUES (?)",
                   [(f"issue {i}",) for i in range(5000)])
    db.commit()
    return db

def restore_test(backup_path, prod, max_age_h=26):
    """Restore into a scratch copy and check what a real restore needs."""
    problems = []
    if not os.path.exists(backup_path) or os.path.getsize(backup_path) < 4096:
        return ["backup missing or only a few bytes"]
    age_h = (time.time() - os.path.getmtime(backup_path)) / 3600
    if age_h > max_age_h:
        problems.append(f"backup is {age_h:.0f} h old")
    r = sqlite3.connect(":memory:")
    sqlite3.connect(backup_path).backup(r)          # the actual restore
    if r.execute("PRAGMA integrity_check").fetchone()[0] != "ok":
        problems.append("integrity check failed")
    want = prod.execute("SELECT count(*) FROM issues").fetchone()[0]
    got = r.execute("SELECT count(*) FROM issues").fetchone()[0]
    if got < 0.99 * want:
        problems.append(f"rows {got} vs {want} in production")
    return problems or ["OK"]

for f in ("prod.db", "good.db", "bad.db"):
    if os.path.exists(f): os.remove(f)
prod = make_prod("prod.db")
open("bad.db", "wb").write(b"pg_dump: error")      # a failed job's leftovers
prod.backup(sqlite3.connect("good.db"))
print("bad.db :", restore_test("bad.db", prod))
print("good.db:", restore_test("good.db", prod))
```
*A restore test that really restores (SQLite's backup API into a scratch database) and checks size, age, integrity and row counts against production. Output: bad.db: ['backup missing or only a few bytes']; good.db: ['OK'].*

**When it pays off: Gmail, February 2011.** The SRE book describes Gmail losing a significant amount of user data on 27 February 2011, despite its replicas, and the first large-scale use of GTape, Google's tape backup system for Gmail, to restore live customer data. Because similar restores "had been previously simulated many times", the team could give an estimate of how long the restore would take, restore all accounts within several hours of that estimate, and recover over 99% of the data before the estimated completion time. Compare GitLab, which first learned how its copies behaved during the incident: an 18-hour copy over throttled disks, and an Azure snapshot path that, the postmortem notes, had once taken over a week to restore across storage accounts.

> **warn:** A green backup dashboard measures jobs, not recovery. Measure what a restore needs: the latest *verified restorable* point (your real RPO) and the last measured restore time at full size (your real RTO). Restore time grows with data size, so a test on last year's volume says little about today's.

> **key:** Every backup needs an owner, a check on every step, an alert on missing success through a separate channel, and an automated restore test that measures time and verifies content. Rehearsed restores (Gmail 2011) produce estimates; unrehearsed ones (GitLab 2017) produce surprises.

**Quiz:** Your backup job emails the team on failure. The mail relay is reconfigured and silently drops its messages for a month. Which control would have caught this?
A. An alert that fires when the last-success timestamp is older than the backup interval plus a margin
B. A daily email saying the job succeeded
C. Making the failure email high priority
D. Running the backup twice a night

*Answer:* A. An alert that fires when the last-success timestamp is older than the backup interval plus a margin. Only an alert on the absence of success, evaluated by a separate monitoring system, detects every failure mode: errors, hangs, deleted jobs and broken notification paths. A daily success email is easy to stop reading, and its absence is easy to miss.

**Quiz:** A restore test copies the newest backup file to a test server and checks that its checksum matches the stored checksum. What does it NOT prove?
A. That the file was not corrupted in storage
B. That the file is the one the job wrote
C. That the database can be started from it, with the right data, within the RTO
D. That the storage location is reachable

*Answer:* C. That the database can be started from it, with the right data, within the RTO. A checksum proves the bytes are unchanged since the job computed it. GitLab's failed dumps would have matched their own checksums perfectly. Only a real restore, started and queried, proves recoverability and measures time.

## Lesson 7: Restoring at the right size: Atlassian's two-week outage, April 2022

Having good backups is not the same as being able to restore *what you lost* quickly. Restores come in sizes: one row, one customer, one service, a whole environment. A plan that only practises the whole environment can fail badly when the loss is a few hundred customers mixed in with thousands who are fine.

**Atlassian, April 2022**, from its post-incident review (PIR). Atlassian, which sells Jira and Confluence as cloud services, needed to delete a retired app, "Insight - Asset Management", from customer sites. One team handed another a list of IDs to delete. Instead of the app's IDs, the list held the IDs of the customers' entire cloud **sites** (a site is the container for a customer's products). The deletion API accepted both kinds of ID without a warning. On 5 April 2022 between 07:38 and 08:01 UTC, a script deleted 883 sites belonging to 775 customers.

**Why review and testing missed it.** The script passed peer review, which checked which endpoint was called and how, not what the IDs referred to. It was tested in staging, where those production IDs did not exist. A first production run on 30 sites worked fine because its IDs had been gathered before the mix-up.

**Detection and response.** Internal monitoring saw nothing, because sites were deleted by a standard workflow; the first support ticket from a customer arrived at 07:46. Atlassian started its major incident process at 08:17 and linked the ticket to the script at 08:53.

```
import time
store = {"site-17": {"type": "site", "deleted_at": None},
         "app-9":   {"type": "app",  "deleted_at": None, "site": "site-17"}}

def delete_unsafe(ids):                 # accepts any id, deletes for good
    for i in ids:
        store.pop(i)

def delete_apps(ids, dry_run=True, max_items=50):
    """Typed, previewed, bounded and reversible."""
    wrong = [i for i in ids if store[i]["type"] != "app"]
    if wrong:
        raise ValueError(f"not app ids: {wrong}")
    if len(ids) > max_items:
        raise ValueError("batch too large, needs a second approver")
    if dry_run:
        return f"would soft-delete {len(ids)} app(s)"
    for i in ids:
        store[i]["deleted_at"] = time.time()   # purge only after retention
    return f"soft-deleted {len(ids)} app(s)"

try:
    delete_apps(["site-17"])             # the Atlassian-style mix-up
except ValueError as e:
    print("refused:", e)
print(delete_apps(["app-9"]))
print(delete_apps(["app-9"], dry_run=False))
print("site still there:", "site-17" in store)
```
*delete_unsafe is the shape of the bug: any ID, immediate and permanent. delete_apps refuses the wrong type, previews by default, caps batch size, and soft-deletes. Output: refused: not app ids: ['site-17'] / would soft-delete 1 app(s) / soft-deleted 1 app(s) / site still there: True.*

**RPO met, RTO missed.** Atlassian backed up its databases with full and incremental backups allowing point-in-time recovery within a 30-day retention period, and restored main data stores to five minutes before the deletion. It met its RPO of one hour. But each data store held many customers, so restoring 883 sites meant extracting individual customers' data from shared backups across many products. The PIR: "At the time of the incident, we did not have the ability to select a large set of customer sites and restore all of their inter-connected products from backups to a previous point in time."

The first method (Restoration 1) created a new site for each deleted one and remapped every identifier; it took about 48 hours per batch and restored 53% of affected users across 112 sites. A second method, proposed on 9 April (Restoration 2), un-deleted the records and reused the old identifiers, which removed over half of the steps; it took about 12 hours per site and restored the other 47% across 771 sites. All sites were back by 18 April: up to 14 days for some customers.

**Animation: Atlassian, April 2022 (days from 5 April 00:00 UTC, from the PIR)**
1. Day 0, 07:38 to 08:01 UTC: 883 sites deleted in 23 minutes. Restoring them will take up to 13 more days.
2. Restoration 1 starts at once: recreate each site, remap identifiers, restore every product. About 48 hours per batch; first customers back on 8 April (day 3).
3. Atlassian's first broad public message is a tweet on 7 April (day 2); deleted contact details meant many customers could not be reached directly.
4. Restoration 2, proposed on 9 April and used from 14 April: undelete and keep old identifiers, about 12 hours per site. 771 sites, 47% of users, done by 17 April; all restored by 18 April.

**Defence in depth for data.** The SRE book's data integrity chapter layers protections. The first layer is **soft deletion**: deleted data is marked unusable but kept for a delay (it lists 15, 30, 45 or 60 days as common choices; in Google's experience most hijacking and integrity problems are detected within 60 days) and can be undeleted by administrators. The second layer is backups. The third is early detection through **out-of-band validation**: separate jobs that check data invariants, such as Gmail's daily validators. Atlassian's fixes followed the first layer: a soft-delete policy so that external scripts or systems cannot delete customer data in production, with deletion only after a retention period, and a tested rollback plan for every soft delete.

> **warn:** Granularity is a recovery requirement. In multi-tenant systems (one data store, many customers), "restore the database" also rolls back every unaffected customer. Write RTOs per restore size (one record, one tenant, many tenants, everything) and test each, because they are different procedures with very different times.

> **key:** Prevent mass deletion at the API (typed IDs, previews, batch caps, second approvers), make deletion reversible for a period (soft delete), and practise restores at the sizes you will really need. Atlassian met its RPO and still took up to 14 days, because its restore procedure did not fit the shape of the loss.

**Quiz:** Atlassian's script passed peer review and a staging test. Which control would most directly have stopped the deletion of whole sites?
A. A longer peer review
B. Running the script more slowly
C. An API that checks the type of each ID and refuses site IDs when the operation is an app deletion
D. Encrypting the site IDs

*Answer:* C. An API that checks the type of each ID and refuses site IDs when the operation is an app deletion. The root problem was an API that accepted both site and app IDs and assumed the input was right. Reviewers looked at the call, not the data; staging lacked the production IDs. A typed check at the point of deletion catches the mix-up whatever the process upstream.

**Quiz:** Atlassian met its one-hour RPO but missed its RTO. What does that tell you?
A. The backups were too old
B. The data was safe, but the procedure to restore it at that granularity and scale was slow
C. Soft delete was working correctly
D. Replication caused the outage

*Answer:* B. The data was safe, but the procedure to restore it at that granularity and scale was slow. Point-in-time backups to five minutes before the deletion meant little data loss. The time went into extracting hundreds of customers from shared stores and re-linking their products, a restore shape that had not been automated or rehearsed.

## Lesson 8: Designing the backup set: 3-2-1-1-0, schedules and retention

The incident response course passed on CISA's advice to keep offline, encrypted backups and to test them. This lesson designs a whole backup set: how many copies, of what kind, how often, kept for how long, and where.

CISA's version comes from a 2012 US-CERT paper, *Data Backup Options* (by Paul Ruggiero and Matthew Heckathorn; US-CERT is now part of CISA), which credits the rule to *The DAM Book*, the photographer Peter Krogh's guide to managing digital photos: keep **3** copies of any important file (one primary and two backups), on **2** different media types "to protect against different types of hazards", with **1** copy offsite. The numbers *are* the name. Veeam, a backup software company, extended it to **3-2-1-1-0**: one more copy that is immutable or air-gapped (disconnected), and **0** errors when the backups are verified by recovery. The extra 1 answers ransomware; the 0 answers GitLab.

**Backup types**, as SP 800-34 defines them:

- **Full**: everything. Simple to restore, slow and large to take.
- **Incremental**: only what changed since the *last backup of any type*. Fast and small, but a restore needs the last full plus every incremental since.
- **Differential**: everything changed since the *last full*. It grows every day until the next full, but a restore needs only the full and the latest differential.

SP 800-34's example: a full backup at the weekend with differentials each evening. Modern systems blur the lines (snapshots, continuous log shipping for point-in-time recovery, "synthetic fulls" built from incrementals), but the trade-off is the same: storage and backup time against the length of the restore chain, and every link in a chain is one more thing that must be readable.

**Animation: One week of backups (GB written each night, from the script)**
1. Sunday full of 1,000 GB, then 50 GB of new changes a day. Incrementals stay at 50 GB; differentials grow because each repeats everything since Sunday.
2. Restore to Friday night with incrementals: the full plus all five incrementals, six sets that must all be present and readable, applied in order.
3. With differentials: only the full and Friday's differential. Shorter chain, faster restore, but 2,050 GB stored by Saturday instead of 1,300 GB.

```
FULL_GB, CHANGE_GB = 1000, 50          # full size; new changes per day (distinct)
days = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"]

inc  = {d: CHANGE_GB for d in days[1:]}                 # since last backup
diff = {d: CHANGE_GB * i for i, d in enumerate(days) if i}  # since last full

def restore_set(kind, day):
    i = days.index(day)
    return ["Sun full"] + ([f"{d} inc" for d in days[1:i + 1]] if kind == "inc"
                           else [f"{day} diff"])

print("restore to Fri, incremental:", restore_set("inc", "Fri"))
print("restore to Fri, differential:", restore_set("diff", "Fri"))
print("stored per week: incremental", FULL_GB + sum(inc.values()), "GB;",
      "differential", FULL_GB + sum(diff.values()), "GB")

# Retention by count vs by time, when an attacker forces 10 junk backups
backups = [("good", h) for h in range(0, 24 * 7, 24)] + \
          [("junk", 24 * 7 + i) for i in range(10)]     # 10 in 10 hours
now = backups[-1][1]
keep_last_7 = backups[-7:]
keep_14_days = [b for b in backups if now - b[1] <= 14 * 24]
print("keep last 7  -> good copies left:", sum(k == "good" for k, _ in keep_last_7))
print("keep 14 days -> good copies left:", sum(k == "good" for k, _ in keep_14_days))
```

```
restore to Fri, incremental: ['Sun full', 'Mon inc', 'Tue inc', 'Wed inc', 'Thu inc', 'Fri inc']
restore to Fri, differential: ['Sun full', 'Fri diff']
stored per week: incremental 1300 GB; differential 2050 GB
keep last 7  -> good copies left: 0
keep 14 days -> good copies left: 7
```
*Output. The last two lines are the retention test: an attacker (or a bug) writes 10 junk backups in 10 hours.*

**Retention by time, not by count.** The UK NCSC (National Cyber Security Centre) principles for ransomware-resistant backups warn that an attacker who can trigger backups can "flood the backup store with corrupted backup data", pushing every good version out of a keep-the-last-N policy. Their fix is retention based on time rather than a fixed number of backups, with versions the owner can choose from, and tiers such as daily backups for a month and monthly for a year. The script shows the difference: keeping the last 7 leaves no good copy; keeping 14 days leaves 7.

How far back? The SRE book says Google "chose to draw the line between 30 and 90 days of backups for many services", depending on how much data loss a service tolerates and how good its early detection is. Slow corruption that goes unnoticed for weeks needs old copies. Keep **backups** (data you can load back into the application quickly) distinct from **archives** (kept for years for audit and legal reasons, where a week to retrieve is acceptable): different jobs, different targets.

**Independent failure domains, including the provider.** In May 2024 Google Cloud deleted one of UniSuper's private clouds in Google Cloud VMware Engine (GCVE, a Google Cloud service that runs VMware's virtualisation platform as dedicated private clouds; UniSuper is an Australian pension fund). Google's account: during a 2023 deployment with an internal tool, operators left a parameter blank, the system silently defaulted to a fixed one-year term, and at the end of the term deleted the private cloud, which spanned two zones, without notice. The customer's backups in Google Cloud Storage, a separate service, were not affected, and together with third-party backup software they "were instrumental in aiding the rapid restoration".

Two zones were one failure domain for this event: the same service's control plane deleted both. The copy that survived lived in a different service. That is the 2 in 3-2-1, read for the cloud era: not just two media types, but two different ways of failing.

> **key:** Choose the backup type by restore chain, the frequency by RPO, the retention by how late you will notice damage (by time, never by count), and the locations by failure domain, including the provider's own control plane. 3-2-1-1-0 adds an immutable copy and zero errors on verified restores.

**Quiz:** Your policy keeps the last 30 backups and backups run hourly. Malware corrupts data quietly, and you notice two days later. What is the problem?
A. Hourly backups are too slow
B. 30 hourly backups cover only 30 hours, so every kept version already contains the corruption
C. Incremental backups cannot hold corrupted data
D. There is no problem; 30 copies is plenty

*Answer:* B. 30 hourly backups cover only 30 hours, so every kept version already contains the corruption. Count-based retention turns into time-based retention through the schedule: 30 copies x 1 hour = 30 hours. Damage noticed after 48 hours is in every version. NCSC recommends retention defined by time, sized to how late you might detect damage.

**Quiz:** In the UniSuper case, why did the private cloud being spread across two zones not protect it?
A. The zones were in the same building
B. Zones only protect against network failures
C. The backups were in the same zone
D. The deletion was a control-plane action on the whole private cloud, so both zones went at once

*Answer:* D. The deletion was a control-plane action on the whole private cloud, so both zones went at once. Zones protect against physical failures of one data-centre group. A provider's control plane deleting a resource removes it everywhere that resource lives. The backups in a separate service (Cloud Storage) and the third-party backup software were outside that action.

## Lesson 9: Backups attackers cannot reach: immutability and isolated recovery

The incident response course noted that many ransomware strains look for reachable backups and destroy them. The first answer is **immutable** storage, which refuses to change or delete a copy before its retention date: in the compliance mode of [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) (which the risk course used for audit evidence), not even the account's root user can delete a locked object. This lesson builds the rest of the design around that idea: what else an attacker can do to a backup system besides deleting files, and where you restore so that you do not restore the attacker too.

A tiny example. A backup vault has perfect immutable storage. The attacker cannot delete anything, so they instead: shorten the retention period for future backups to one day; delete the encryption key the backups are encrypted with; disable every account that can sign in to the vault; and turn off the backup jobs. Each move leaves the data "safe" and useless.

The NCSC's five principles for ransomware-resistant backups cover exactly those moves:

- Principle 1, **Backups resist destructive actions**: block deletion or change once written, or use soft delete that the customer's own accounts cannot purge, or *delay* deletions for a pre-agreed period with an alert, with exceptional deletions authorised out of band.
- Principle 2, **Access cannot be fully denied**: keep an out-of-band way in that does not depend on corporate IT (a separately authorised account or device, or a passphrase stored physically and confirmed by phone), and no policy may leave access in one account an attacker could take.

- Principle 3, **Restore from a chosen version even if later ones are corrupted**: time-based retention (lesson 8) and regular restore tests.
- Principle 4, **Robust key management**: losing the key loses the backups; NCSC suggests options such as committing a master key to paper (text or QR code) kept in a safe.
- Principle 5, **Alerts on significant changes or privileged actions**, whether they succeed or fail, delivered through channels that still work if your infrastructure is compromised: mass deletions, backups stopping, retention or encryption policy changes, admin account changes.

```
# Alert on significant backup-system changes, successful or not (NCSC principle 5)
SIGNIFICANT = {"retention.change", "encryption.policy.change", "admin.change",
               "job.disable", "backup.delete"}
MASS_DELETE = 20                       # deletes per hour that count as "mass"

events = [  # from the backup system's own audit log (synthetic)
    {"t": "02:00", "action": "job.run", "ok": True, "who": "svc-backup"},
    {"t": "02:41", "action": "admin.change", "ok": False, "who": "dom\\it-adm"},
    {"t": "02:43", "action": "retention.change", "ok": True, "who": "dom\\it-adm",
     "detail": "30d to 1d"},
] + [{"t": "02:50", "action": "backup.delete", "ok": True, "who": "dom\\it-adm"}] * 25

deletes = sum(e["action"] == "backup.delete" for e in events)
for e in events:
    if e["action"] in SIGNIFICANT - {"backup.delete"}:
        status = "succeeded" if e["ok"] else "FAILED attempt"
        print(f"ALERT {e['t']} {e['action']} by {e['who']}: {status}",
              e.get("detail", ""))
if deletes >= MASS_DELETE:
    print(f"ALERT mass deletion: {deletes} backups deleted in one hour")
```
*Principle 5 as code, over the backup system's own audit log (synthetic). It prints three alerts: the failed admin change, the successful retention change from 30 days to 1 day, and the mass deletion of 25 backups in one hour.*

**Separate the control planes.** NIST SP 800-209 asks for separate administrative control planes for storage, so that an attacker who compromises a host or a host admin role cannot "trivially compromise its data assets, backups, and replicas". It distinguishes production data, **disaster recovery** copies (for failures and disasters), **cyber-attack recovery** copies and long-term archives, and asks that cyber-attack recovery copies have no dependency on production data and are never mounted on production hosts. It also suggests an **air gap** around them: full physical and network separation in strict form, or weaker forms where storage ports open only for a limited window to sync.

**Detect the attack on recovery.** MITRE ATT&CK, the public catalogue of attacker techniques, lists **Inhibit System Recovery** (T1490): deleting or disabling built-in recovery features such as Windows volume shadow copies (VSS, the Volume Shadow Copy Service), the Windows Backup catalogue, automatic repair, and virtual machine snapshots on ESXi (VMware's hypervisor, the software layer that runs many virtual machines on one physical server). Defenders watch process creation logs (from EDR or Windows process auditing) for `vssadmin.exe`, `wbadmin.exe`, `bcdedit.exe` and `wmic` used to delete shadows, catalogues or disable recovery; on almost any server, that is a high-severity alert.

**Restore into isolation.** NIST SP 800-209 says cyber-attack recovery copies should be restored (pushed) onto an **isolated staging** or air-gapped environment rather than directly onto the target hosts. DORA, the EU regulation for financial entities, makes this a legal requirement in Article 12(3): when restoring backup data using their own systems, financial entities must use ICT systems "physically and logically segregated from the source ICT system". Vendors call this an **isolated recovery environment** (IRE) or clean room: a separate network with its own identity, its own admin workstations and its own tools, where restored systems are scanned for the attacker's tools and checked against known-good hashes (the incident response course's validation step) before anything is promoted back to production.

**Animation: A backup design that assumes Domain Admin is lost**
1. Normal days: production data flows to a backup system with its own accounts (not joined to the domain), which writes to an immutable vault in a separately administered account.
2. The attacker holds Domain Admin. Production is theirs, but Domain Admin means nothing to the backup system, and the vault refuses deletes before the retention date.
3. They try the backup console and a retention change. Both attempts, failed or not, raise alerts through a channel that does not depend on the compromised domain.
4. Recovery: restore from the vault into an isolated environment with its own identity, scan and validate, and only then promote to a rebuilt production.

> **warn:** Immutable storage is not an immutable backup *system*. If the same admin can change retention for future backups, delete the encryption key, disable the backup jobs or lock everyone out of the console, the attacker wins slowly instead of quickly. Protect the policies, keys and access paths as carefully as the bytes.

> **key:** Assume production identity is lost. Give backups their own control plane, immutable and time-based retention, delayed and out-of-band-approved deletions, keys you cannot lose, alerts on every significant change, and restore into an isolated environment before anything returns to production.

**Quiz:** Backups are stored in an immutable bucket, but the encryption key that protects them lives in the production key management service, administered by the same team as production. What is the weakness?
A. None: immutable data cannot be lost
B. An attacker who controls production can delete or disable the key, making the immutable backups unreadable
C. Immutable buckets cannot hold encrypted data
D. The key should be stored inside the bucket

*Answer:* B. An attacker who controls production can delete or disable the key, making the immutable backups unreadable. NCSC principle 4: an attacker need not delete data if they can delete or modify its key. The key needs the same independence as the data: separate administration, and an offline recovery copy such as a printed master key in a safe.

**Quiz:** Why restore into an isolated recovery environment rather than straight back onto the production network?
A. It is faster
B. Production disks are too small
C. Restored systems may contain the attacker's persistence; checking them in isolation stops reinfection and protects the restore itself
D. Regulators forbid restoring to production ever

*Answer:* C. Restored systems may contain the attacker's persistence; checking them in isolation stops reinfection and protects the restore itself. Backups taken during the attacker's dwell time can contain their tools and accounts. SP 800-209 pushes cyber-attack recovery copies to isolated staging; DORA Art. 12(3) requires segregated systems for restores. Promotion follows validation, not the other way round.

## Lesson 10: When the building burns: OVHcloud 2021 and DR site strategies

Some disasters take the whole building. At 00:46 on 10 March 2021, fire broke out in SBG2, a five-storey, 500 square metre OVHcloud data centre in Strasbourg. It destroyed SBG2 and damaged servers in neighbouring SBG1; SBG3 and SBG4 kept running, but the whole site was isolated, so all four buildings' services went down (The Register, a UK technology news site, from OVHcloud's statements and a fire service report).

A report by the Bas-Rhin fire service, published by the French IT site Journal du Net, described contributing factors: no automatic fire extinguishing system and no electrical cutoff mechanism, a wooden ceiling rated to resist fire for only an hour, and two inner courtyards that acted as "fire chimneys". Electricity in the burning room was not cut until about 03:29.

NIST SP 800-34 lists the preventive controls that make a site loss less likely: UPS (uninterruptible power supply) units for short power gaps, generators for long ones, spare cooling capacity, and fire and smoke detection and fire suppression.

**Where the backups were.** Some customers lost their backups along with production, because both were on the same site, sometimes in the same building. Blocks and Files, a storage industry news site, reported two court decisions from the Commercial Court of Lille in 2023. In one, the customer Bati Courtage had bought OVH's automatic backup option; its contract stated that the "back-up option is physically isolated from the infrastructure in which the VPS server is set up", yet the backups sat in the same building as its VPS (virtual private server), and the court awarded damages in January 2023. In another, the court ordered OVH to pay the SaaS company Bluepad EUR 153,837 in March 2023. OVH said it intended to appeal. The Register reported over 140 customers in a class action.

The engineering lesson does not depend on the verdicts: "offsite" must mean outside the failure domain you are protecting against, and you must know where your copies physically are, in writing.

**Animation: Strasbourg, 10 March 2021 (simplified)**
1. Four buildings on one site. A customer's VPS runs in SBG2; the provider's backup option keeps copies, which the customer believes are physically isolated.
2. 00:46: fire in SBG2. The building is destroyed, SBG1 damaged. The VPS and the backup in the same building burn together: one failure domain.
3. The whole site is isolated: SBG3 and SBG4 survive physically but are offline. Even a copy in another Strasbourg building would have been unreachable for days.
4. A copy in another region or with another provider survives, and the customer restores somewhere else. That is what "activate your Disaster Recovery Plan" required.

```
# Does each copy survive the loss of any one failure domain? (synthetic estate)
# Location path: provider / region / site / building / room
copies = {
    "web-prod":     ("cloud-a", "eu-west", "site-1", "bldg-2", "room-1"),
    "nightly dump": ("cloud-a", "eu-west", "site-1", "bldg-2", "room-3"),
    "weekly copy":  ("cloud-a", "eu-west", "site-4", "bldg-8", "room-2"),
    "monthly copy": ("cloud-b", "eu-cent", "site-9", "bldg-1", "room-4"),
}
levels = ["provider", "region", "site", "building", "room"]
prod = copies["web-prod"]
for name, loc in copies.items():
    if name == "web-prod":
        continue
    shared = []
    for lvl, a, b in zip(levels, loc, prod):   # a path: stop at first difference
        if a != b:
            break
        shared.append(lvl)
    smallest = shared[-1] if shared else "none"
    print(f"{name:<13} shares {len(shared)} levels; "
          f"smallest event that destroys both: {smallest}")
```
*Check every copy against production's location path. Output: nightly dump shares 4 levels (destroyed by a building loss); weekly copy shares 2 (destroyed by a region loss); monthly copy shares none.*

**Alternate sites.** SP 800-34 classifies them by readiness:

- **Cold site**: space, power, telecoms and cooling, but no equipment. Cheapest; long setup.
- **Warm site**: partly equipped with some or all hardware, software, telecoms and power.
- **Hot site**: fully equipped and staffed, sized for the system. Short setup.
- **Mirrored site**: fully redundant, with real-time mirroring, identical to the primary; the most expensive, "virtually 100 percent availability".

SP 800-34 adds two warnings: the site should be in a geographic area unlikely to be hit by the same hazard, and a commercial site shared by many customers may not fit them all if one disaster hits many at once. DORA asks central securities depositories for a secondary site at a geographical distance so that it "bears a distinct risk profile" (Art. 12(5)). SP 800-34 also describes mobile sites (transportable shells fitted with the needed equipment) and reciprocal agreements, where another organisation agrees to host your systems.

**Cloud versions.** AWS's disaster recovery whitepaper describes four strategies, from cheapest to most expensive:

- **Backup and restore**: back up to another region and rebuild there after a disaster. Lowest cost, longest RTO.
- **Pilot light**: data continuously replicated to live databases in the recovery region, with the rest of the infrastructure defined but switched off. It cannot serve requests until you "turn on" and scale up.
- **Warm standby**: a scaled-down but fully working copy that can take traffic at once at reduced capacity, then scales up.
- **Multi-site active/active**: every region serves traffic; the most complex and costly.

AWS adds a design rule: fail over using **data plane** operations (the parts that deliver the service, such as DNS health checks) rather than **control plane** operations (the parts that configure resources), because data planes typically have higher availability design goals than control planes.

> **key:** A disaster recovery copy must sit outside the failure domain of the disaster: another building is not enough if the site is isolated, another zone is not enough if the control plane deletes both. Pick a site or cloud strategy by RTO and cost, and fail over with the most available mechanisms.

**Quiz:** A company's RTO for its main app is 15 minutes and it can afford a second region but not double the running cost. Which AWS strategy fits best?
A. Backup and restore
B. Warm standby
C. Multi-site active/active
D. Pilot light with servers created from scratch at failover

*Answer:* B. Warm standby. Warm standby runs a smaller but working copy that can take traffic immediately and then scale up, which fits a short RTO at below double cost. Backup and restore is too slow; pilot light needs servers turned on first; active/active costs the most.

**Quiz:** Why might backups in SBG3 not have helped a customer whose server was in SBG2?
A. The whole site was isolated, so SBG3's services were down too
B. SBG3 was also destroyed
C. Backups cannot be restored across buildings
D. SBG3 used different hardware

*Answer:* A. The whole site was isolated, so SBG3's services were down too. Octave Klaba's message said the whole site was isolated, affecting SBG1 to SBG4. SBG3 survived the fire but was unreachable, so a copy there shared the site failure domain.

## Lesson 11: When recovery tools fail too: CrowdStrike 2024, keys and break-glass

Every recovery plan quietly assumes some things still work: you can sign in as an administrator, you can read your password vault, your encryption keys are retrievable, your EDR console and SIEM still answer, your phones ring. A **continuity plan for the recovery toolchain** checks those assumptions, because the worst outages remove them.

A tiny example. Laptops encrypted with BitLocker crash at boot and need their recovery keys. The keys are stored in Active Directory (AD). The domain controllers run on Windows servers that crashed too. The admin who could fix the domain controllers needs a password from the vault, which runs as an app on the laptops. Every step waits for another step.

**CrowdStrike, 19 July 2024, from the recovery side.** The incident response course covered the root cause: a Falcon sensor content update made Windows machines crash at boot, and Microsoft estimated 8.5 million devices were affected. Recovery was where organisations differed.

The fix itself was small (delete one channel file), but it had to be done on each machine, outside normal Windows. Ars Technica, a technology news site, reported Microsoft's note that some machines needed up to 15 reboots to pick up the corrected update before crashing, and that disks protected by **BitLocker** (Windows' full-disk encryption) needed their **recovery key** first. Normally the disk unlocks invisibly with a key held by the **TPM** (Trusted Platform Module), a security chip on the motherboard; repairing from outside normal Windows can mean typing the recovery key in by hand. Ars added that the server holding the keys "might also be affected by the CrowdStrike bug", and quoted the cryptography engineer Tony Arcieri calling a lost key "a self-inflicted ransomware attack".

**Microsoft's recovery tool** (released by 21 July and updated to version 3.1 on 22 July 2024) made bootable USB media with two options, and their requirements are a lesson in dependencies:

- **Recover from WinPE** (Windows Preinstallation Environment, a minimal Windows that boots from USB): recommended, needs no local admin rights, but needs the BitLocker recovery key for each encrypted device.
- **Recover from safe mode**: may avoid the recovery key on devices with TPM-only protectors, but needs an account with **local administrator** rights on each device; devices with TPM+PIN still need the PIN or the key.

Where USB was impossible, Microsoft described network boot (PXE, the Preboot Execution Environment, which loads a boot image over the network), and as a last resort reimaging the device. So an organisation needed, *before* the day: recovery keys exported somewhere that does not run on Windows endpoints, a known local admin credential for each device, and people physically near the machines.

**Animation: A recovery dependency cycle, and how to break it**
1. Laptops need keys, keys live in AD, AD needs an admin, the admin needs the vault, the vault runs on laptops. Each arrow points from what is needed to what needs it.
2. When everything crashes at once, follow the arrows: there is no starting point. Recovery stalls until someone finds a way into the loop.
3. Break the loop twice: an offline export of recovery keys (a separate store, or paper in a safe) and a break-glass admin account that depends on nothing in the failed estate.

```
from graphlib import TopologicalSorter, CycleError

# "X": what you need in hand to recover X (synthetic estate, July-2024 style)
needs = {
    "laptops":         ["bitlocker keys"],
    "bitlocker keys":  ["AD domain controllers"],     # keys escrowed only in AD
    "AD domain controllers": ["admin sign-in"],
    "admin sign-in":   ["password vault"],
    "password vault":  ["laptops"],                   # vault app runs on laptops
}

def check(graph):
    try:
        print("recovery order:", list(TopologicalSorter(graph).static_order()))
    except CycleError as e:
        print("CYCLE:", " is needed by ".join(e.args[1]))

check(needs)

# Fix: break-glass paths that depend on nothing in the failed estate
needs["bitlocker keys"] = ["offline key export"]       # printed / separate vault
needs["admin sign-in"] = ["break-glass account"]      # cloud-only, FIDO2 in a safe
needs["offline key export"] = []
needs["break-glass account"] = []
check(needs)
```
*Python's graphlib finds the cycle; adding the two break-glass paths gives a valid recovery order. The printed cycle reads: laptops is needed by password vault is needed by admin sign-in is needed by AD domain controllers is needed by bitlocker keys is needed by laptops.*

**Break-glass accounts.** Microsoft's guidance for Entra ID (its cloud identity service) is a good template for any platform. Create two or more **emergency access accounts** that are cloud-only (on the tenant's default `*.onmicrosoft.com` domain), not federated or synchronised from on-premises AD, so that an identity provider or AD outage cannot lock them out. Protect them with phishing-resistant methods (FIDO2 passkeys or certificates) that differ from normal admins' methods, exclude them from Conditional Access policies (Entra ID's if-then rules that decide whether a sign-in is allowed, for example only from managed devices) that could block sign-in during exactly the emergency they exist for, store the credentials in fireproof safes in separate locations, monitor and alert on their sign-ins, and test them regularly, for example every quarter. Keep on-premises and cloud emergency access separate, with no dependency of one on the other.

**Security tools need continuity too.** EDR, SIEM, the identity provider, the privileged access vault, the backup console and the incident chat channel are all dependencies of recovery, and some are single vendors running on every machine. The incident response course quoted the HSE review's recommendation to plan for a scenario in which all IT, all security tools and all usual communications are gone for weeks. GitLab in 2017 had a small version of this: GitLab developed GitLab on GitLab.com, so it published its incident blog post from a separate private GitLab instance, and its public monitoring dashboard collapsed under the load of users watching the outage.

Vendors are changing the platform too. In June 2025 Microsoft's Windows Resiliency Initiative announced a private preview letting antivirus and endpoint protection run in **user mode**, outside the kernel, and **quick machine recovery**, which lets Microsoft push targeted fixes to devices stuck in the Windows Recovery Environment without hands-on work.

> **warn:** A recovery key stored only inside the thing it recovers is not a recovery key. The same goes for admin passwords in a vault that runs on the failed platform, runbooks on the wiki that is down, and an on-call rota in the chat tool that is offline.

> **key:** Draw the dependency graph of recovery itself and look for cycles. Break them with out-of-band copies (exported keys, printed runbooks, separate comms), break-glass accounts that depend on nothing in the estate, and tested access paths for every security tool you will need on the worst day.

**Quiz:** Your BitLocker recovery keys are backed up to Entra ID, and admins read them in the Entra portal using accounts federated through on-premises AD FS (Active Directory Federation Services: cloud sign-in with on-premises accounts). What is the remaining single point of failure?
A. Nothing: the keys are in the cloud
B. The TPM chips
C. The federation: if AD FS or on-prem AD is down, admins cannot sign in to read the keys, unless cloud-only break-glass accounts exist
D. The USB drives used for recovery

*Answer:* C. The federation: if AD FS or on-prem AD is down, admins cannot sign in to read the keys, unless cloud-only break-glass accounts exist. The keys survive, but the path to them runs through federated sign-in. Microsoft's guidance is cloud-only emergency access accounts with no dependency on federation, so the key store stays reachable when the identity provider is down.

**Quiz:** Microsoft's recovery tool offered a safe mode option that could avoid typing BitLocker recovery keys. What did it need instead?
A. An account with local administrator rights on each device
B. Internet access on each device
C. A CrowdStrike license key
D. Nothing: it bypassed BitLocker

*Answer:* A. An account with local administrator rights on each device. Safe mode works on TPM-only protected devices because the TPM still unlocks the disk, but running the fix needs local admin rights. TPM+PIN devices still need the PIN or the recovery key. Nothing bypasses BitLocker; that is its purpose.

## Lesson 12: Crisis management: decisions, workarounds and communication

An incident team fixes systems. A **crisis** is when the incident threatens the organisation itself: its customers, its money, its reputation, its licence to operate. Crisis management is the layer above incident response that makes business decisions (stop taking orders? pay penalties? switch to manual work? tell the regulator?) and speaks for the organisation.

A tiny example from Wired's account of NotPetya at Maersk in June 2017. Gates at 17 of Maersk's 76 port terminals stopped; trucks queued for miles. A freight forwarder whom Wired calls Pablo Fernández (not their real name) said that on the first day the only official email to reach them came from a Maersk staffer's Gmail account and offered no real explanation. "Maersk was like a black hole." Systems were being rebuilt; customers had no idea what to do.

What the rules ask for. NIST SP 800-34's **crisis communications plan** sets out internal and external communication procedures, provides templates for press releases, and typically designates specific individuals as the *only* authority for answering questions from the public. DORA requires financial entities (other than microenterprises) to have a **crisis management function** that, when continuity or recovery plans are activated, sets out clear procedures for internal and external crisis communications (Article 11(7)), and to keep readily accessible **records of activities** before and during the disruption (Article 11(8)): a decision log, made at the time, with who decided what and why.

The usual structure is two tiers. A small **crisis team** of senior leaders (business, legal, communications, operations, with security and IT advising) meets on a fixed rhythm and decides. The **incident or recovery teams** do the technical work and report status, impact estimates and options up. Atlassian's 2022 review describes this cadence: a core incident team met every three hours until all sites were restored.

**Animation: One crisis cycle (illustrative)**
1. The recovery team reports facts and estimates, with confidence: what is down, what data is at risk, earliest and likely restore times.
2. The crisis team decides business actions against the BIA (activate the manual ordering procedure, accept SLA penalties, keep payments suspended until data integrity is confirmed) and records each decision in the log.
3. One voice outward. The comms lead sends approved messages through channels that still work, with a time for the next update.
4. Legal duties run in parallel (the risk course's breach clocks; DORA major incident reports for financial entities).
5. Next cycle at the agreed time, even if nothing changed: silence is what made customers call Maersk a black hole.

**Manual workarounds are part of the plan.** When Maersk's systems were gone, Wired reports, staff taped paper documents to shipping containers and took bookings through personal Gmail accounts, WhatsApp and Excel; one customer described booking 500 containers via WhatsApp. That worked because people improvised. A BCP turns improvisation into a procedure: paper forms ready to print, a pre-agreed messaging channel, a spreadsheet template, and the reprocessing step (lesson 3) to load it all back afterwards.

**Communication when your own channels fail.** Atlassian's review found that the deletion also removed customer contact details and site admin contacts, so affected customers could not even file support tickets, and it took days to rebuild a reliable contact list. Its conclusion: it should have communicated broadly much earlier. GitLab in 2017 chose the opposite extreme: a public live document, a YouTube stream of the recovery with about 5,000 peak viewers, and updates on Twitter; afterwards it decided to redact engineers' names in future, because not everyone would be comfortable with their name being public.

```
import csv, io
from datetime import date

# Nightly export of who to call per customer, kept OUTSIDE production
# (a separate SaaS account and a printed copy). Synthetic data.
export = io.StringIO("""tenant,admin_email,phone,exported
t-001,ops@alpha.example,+44 20 7946 0001,2026-11-13
t-002,it@beta.example,,2026-11-13
t-003,cto@gamma.example,+1 555 0103,2026-10-02
""")
tenants_in_prod = {"t-001", "t-002", "t-003", "t-004"}
today = date(2026, 11, 14)

rows = {r["tenant"]: r for r in csv.DictReader(export)}
for t in sorted(tenants_in_prod):
    r = rows.get(t)
    if r is None:
        print(t, "MISSING from export: unreachable if production is gone")
        continue
    age = (today - date.fromisoformat(r["exported"])).days
    issues = [f"{age} days old"] if age > 2 else []
    if not r["phone"]:
        issues.append("no phone (email may be down too)")
    print(t, "OK" if not issues else "; ".join(issues))
```
*Keep who-to-call data outside production, and check it like a backup. Output: t-001 OK / t-002 no phone (email may be down too) / t-003 43 days old / t-004 MISSING from export: unreachable if production is gone.*

> **warn:** Do not let the recovery team be the crisis team. Engineers in the middle of a restore should not also be negotiating with customers and drafting press statements; and executives should not be choosing which database snapshot to restore. Separate the roles, connect them with a fixed reporting rhythm.

> **key:** Crisis management decides and speaks; recovery teams fix. Keep a decision log, a fixed update rhythm, one authorised voice, contact lists stored outside production, and manual workarounds written down before they are needed.

**Quiz:** During a major outage your status page is hosted on the same platform that is down. What should the crisis communications plan have specified?
A. Waiting until the platform is back before saying anything
B. A status channel hosted independently of the affected platform, plus pre-collected out-of-band contacts
C. Letting each engineer post updates on their own social media
D. Sending updates only to the regulator

*Answer:* B. A status channel hosted independently of the affected platform, plus pre-collected out-of-band contacts. Communication channels are dependencies like any other (lesson 11). An independent status page and contact lists stored outside production are what Atlassian lacked when its contact data was deleted with the sites.

**Quiz:** Why does DORA ask for readily accessible records of activities during a disruption?
A. To assign blame to individuals afterwards
B. To replace the incident ticketing system
C. So that decisions and actions can be reconstructed, reviewed and reported, rather than remembered
D. Because regulators run the recovery

*Answer:* C. So that decisions and actions can be reconstructed, reviewed and reported, rather than remembered. Article 11(8) asks for records of activities before and during disruption events. A contemporaneous decision log supports the post-incident review (blameless, as the IR course taught), regulatory reporting and the next plan update.

## Lesson 13: Exercising the plan: tabletops, functional tests, failovers and chaos

A plan that has never been exercised is a hypothesis. The incident response course ran a tabletop exercise; this lesson climbs the ladder from talking about a disaster to causing one on purpose, in a controlled way.

A tiny example. A team's DR plan says "fail over the database to the standby region: 30 minutes". In a tabletop everyone agrees. In a real failover test, the promotion command needs a credential only one person has, and that person is on holiday. Only the test finds that.

SP 800-34, drawing on NIST SP 800-84 (its guide to test, training and exercise programmes), separates three activities:

- **Training** teaches people their roles. SP 800-34 asks for it at least yearly, and wants staff able to execute recovery *without the plan document*, because paper and electronic copies may be unavailable in the first hours.
- **Exercises** simulate an emergency. A **tabletop** is discussion only, with no equipment deployed. A **functional exercise** has people perform their duties in a simulated operational environment (communications, notifications, equipment setup), up to a **full-scale exercise** covering every part of the plan.
- **Tests** use quantifiable metrics in an environment as close to operational as possible: can the call tree reach everyone within the time limit; what happens when power is removed from a component; how long does a restore take.

Each needs written objectives and success criteria, and a scenario that is either the worst case or the most likely incident.

DORA turns this into law for financial entities: test ICT business continuity and response and recovery plans **at least yearly** and after substantive changes to systems supporting critical or important functions; include **cyber-attack scenarios** and **switchovers** between primary infrastructure and redundant capacity, backups and redundant facilities; and test the crisis communication plans (Article 11(6)).

A switchover test is where measured RTOs come from. The timeline shows a synthetic one: the target was 60 minutes, the measurement 85, and the slowest step was not technical.

**Animation: A regional failover test, measured (synthetic)**
1. Minute 0: the primary region is cut off as planned. Monitoring fires and the incident is declared in 10 minutes.
2. 15 minutes waiting for the one person allowed to approve failover. The runbook named a role; the rota named nobody on holiday cover.
3. Database promotion takes 30 minutes, then traffic moves in 5 via DNS health checks (a data-plane action, as lesson 10 recommended).
4. Verification takes 25 minutes because nobody had defined 'working'. Measured RTO: 85 minutes against a 60-minute target. Two fixes, neither of them technology: a deputy approver and a scripted health check.

**Chaos engineering** takes testing into production, continuously. The *Principles of Chaos Engineering* define it as "the discipline of experimenting on a system in order to build confidence in the system's capability to withstand turbulent conditions in production". An experiment has four steps: define a measurable **steady state** (throughput, error rate, latency); hypothesise that it continues in a control group and an experimental group; introduce real-world events (servers crashing, disks failing, connections severed); and try to disprove the hypothesis by comparing the two. The principles add: vary real-world events, run in production, automate experiments to run continuously, and **minimise the blast radius**.

[Chaos Monkey](https://github.com/Netflix/chaosmonkey), an open-source tool from the streaming company Netflix, is the classic example: it randomly terminates virtual machine instances and containers in production, so that engineers build services that survive instance failure. The script below runs one such experiment on a toy service.

```
import random

def run(instances, health_checks, requests=3000, seed=7):
    rng = random.Random(seed)
    ok = 0
    for _ in range(requests):
        pool = [i for i in instances if i["up"]] if health_checks else instances
        target = rng.choice(pool)
        ok += target["up"]
    return ok / requests

def experiment(health_checks):
    # Two identical fleets measured over the same period
    control = [{"name": f"web-{n}", "up": True} for n in range(3)]
    treated = [{"name": f"web-{n}", "up": True} for n in range(3)]
    treated[1]["up"] = False                     # inject: one instance dies
    c, t = run(control, health_checks), run(treated, health_checks)
    verdict = "hypothesis holds" if t >= 0.999 else "WEAKNESS FOUND"
    print(f"health checks={health_checks}: control {c:.1%}, "
          f"one instance down {t:.1%}: {verdict}")

# Hypothesis: losing one of three instances keeps success at 99.9% or more
experiment(health_checks=False)
experiment(health_checks=True)
```

```
health checks=False: control 100.0%, one instance down 66.8%: WEAKNESS FOUND
health checks=True: control 100.0%, one instance down 100.0%: hypothesis holds
```
*Output. Without health checks the load balancer keeps sending a third of requests to the dead instance; with them, the steady state holds.*

> **warn:** Exercises fail when they are rigged to pass: announced weeks ahead, run by the people who wrote the plan, on a quiet Sunday, with the expert in the room. Inject realistic constraints (a key person unavailable, the wiki down, a backup from yesterday rather than an hour ago) and record measured times, not opinions.

> **key:** Climb from training to tabletop, functional exercise, full switchover test and continuous chaos experiments. Each needs objectives, success criteria and measured results; the output is a list of gaps with owners, and the measured RTO replaces the guessed one in the plan.

**Quiz:** Which activity would reveal that a failover needs a credential held by only one person?
A. A tabletop exercise, because people discuss their roles
B. Reading the plan document carefully
C. Training staff on the plan's purpose
D. A functional exercise or switchover test where people actually perform the failover steps

*Answer:* D. A functional exercise or switchover test where people actually perform the failover steps. Discussion assumes credentials work. Only performing the steps, as in a functional exercise or test, hits the missing credential. That is the difference SP 800-34 draws between discussing roles and executing them in a simulated or real environment.

**Quiz:** In a chaos experiment, why compare an experimental group against a control group instead of just watching the error rate?
A. To separate the effect of the injected failure from normal variation in traffic
B. Because Chaos Monkey requires two clusters
C. To double the blast radius
D. Because steady state cannot be measured otherwise

*Answer:* A. To separate the effect of the injected failure from normal variation in traffic. The principles define the experiment as disproving the hypothesis that steady state holds in both groups. A control shows what normal looks like at the same moment, so a difference can be attributed to the injected event.

## Lesson 14: Regulated resilience: DORA testing, TLPT and UK impact tolerances

The risk course introduced DORA (the EU Digital Operational Resilience Act, Regulation (EU) 2022/2554) and its pillars. It has applied since 17 January 2025 to banks, insurers, investment firms and other financial entities. This lesson reads the resilience parts in detail, then compares the UK's approach, because together they show where business continuity is heading: from "do you have a plan?" to "prove, with tests, that you stay within limits".

A tiny example. A bank says its payments service has an RTO of 4 hours. A supervisor asks: in which scenarios? Tested how? Including the cloud provider? With the ransomware scenario where the backups are also targeted? DORA and the UK rules turn each of those questions into a requirement.

**DORA's continuity and recovery articles:**

- **Article 11**: an ICT business continuity policy; plans that ensure continuity of critical or important functions; a BIA of exposure to severe disruptions; tests at least yearly including cyber-attack and switchover scenarios; a crisis management function; records of activities during disruptions.
- **Article 12**: backup policies stating scope and minimum frequency by criticality; restoration and recovery procedures, tested periodically; restores onto systems physically and logically segregated from the source; redundant ICT capacity (except microenterprises); RTOs and RPOs per function that meet agreed service levels "in extreme scenarios"; and integrity checks and reconciliations when recovering.

DORA's testing articles:

- **Article 24**: a risk-based digital operational resilience testing programme, run by independent testers (internal or external, free of conflicts of interest), with appropriate tests at least yearly on all systems supporting critical or important functions.
- **Article 25**: the menu of tests: vulnerability assessments and scans, open source analyses, network security assessments, gap analyses, physical security reviews, questionnaires, source code reviews where feasible, scenario-based, compatibility, performance and end-to-end testing, and penetration testing.

**TLPT** (threat-led penetration testing), under Article 26: entities identified by their supervisors must run one at least every three years. It covers several or all critical or important functions, runs on **live production systems**, includes ICT third-party providers that support those functions (or pooled tests run directly with a provider), and ends with a summary of findings and remediation plans submitted to the authority, which issues an attestation. Entities that use internal testers must contract external testers every third test.

The method comes from **TIBER-EU** (Threat Intelligence-Based Ethical Red teaming), published by the European Central Bank (ECB) in May 2018 and updated in February 2025 to align with DORA's technical standards on TLPT. A test moves through phases: scoping, threat intelligence on the real adversaries of that entity, red-team testing (attackers emulating those adversaries against production), blue-team reporting, and a remediation plan, closed with a test summary report and attestation.

**The UK approach: impact tolerances.** The Prudential Regulation Authority (PRA), the Bank of England's regulator for banks and insurers, set out its expectations in supervisory statement SS1/21. Firms identify **important business services** (services that deliver a specific outcome to an identifiable user outside the firm, judged by what their disruption would do to financial stability, the firm's safety and soundness and, for insurers, policyholders; internal services such as payroll do not count on their own) and set an **impact tolerance** for each: "the maximum tolerable level of disruption to an important business service as measured by a length of time in addition to any other relevant metrics".

Four details of SS1/21 matter:

1. A time-based metric is mandatory; volume or value metrics (say, at least half of normal payments) may be added.
2. Tolerances assume the disruption **will happen**: firms must not consider its cause or probability when setting them.
3. Firms **map** the people, processes, technology, facilities and information behind each service (at least annually) and test that they stay within tolerance in **severe but plausible** scenarios.
4. Firms had to be able to remain within tolerances no later than **31 March 2025**; since then it is ongoing work.

An impact tolerance is the MTD idea from lesson 2, set from the harm to customers, the firm's safety and soundness, and the market, rather than from what the firm itself is willing to accept. SS1/21 also notes that sometimes the safer choice is to *suspend* a service, for example when the integrity of its data cannot be assured.

```
# Can "retail payments" stay within its impact tolerance in a severe but
# plausible scenario? Synthetic test results; tolerance set by the board.
TOLERANCE_H = 24          # max tolerable disruption (time-based metric)
MIN_CAPACITY = 0.5        # and at least half of normal payments by then

scenarios = {
    "primary data centre lost":         {"restore_h": 6,  "capacity": 0.8},
    "ransomware: AD + VMs encrypted":   {"restore_h": 60, "capacity": 0.3},
    "cloud provider region outage":     {"restore_h": 3,  "capacity": 1.0},
    "payment processor down (3rd pty)": {"restore_h": 30, "capacity": 0.6},
}
for name, r in scenarios.items():
    within = r["restore_h"] <= TOLERANCE_H and r["capacity"] >= MIN_CAPACITY
    print(f"{name:<34} {r['restore_h']:>3} h, {r['capacity']:.0%}: "
          f"{'within' if within else 'BREACH: remediate'}")
```

**Animation: Scenario tests vs a 24 h impact tolerance (synthetic, from the script)**
1. Measured or estimated time to restore the payments service in four severe but plausible scenarios.
2. Against a 24 h tolerance, two scenarios breach: ransomware that takes identity and the hypervisors, and the loss of a third-party payment processor. Both need remediation plans, not rewording.
3. After remediation (an isolated recovery environment with tested AD restores, and a second processor contract), the retest shows both within tolerance. Illustrative numbers.

```
primary data centre lost             6 h, 80%: within
ransomware: AD + VMs encrypted      60 h, 30%: BREACH: remediate
cloud provider region outage         3 h, 100%: within
payment processor down (3rd pty)    30 h, 60%: BREACH: remediate
```
*Output of the script: the time limit and the capacity limit are both checked.*

**Practise legally.** Everything in this course can be practised on systems you own:

- Run a continuity tabletop with CISA's free [Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages), which include natural disasters and ransomware.
- Build a home lab database with point-in-time recovery from PostgreSQL's documentation on [continuous archiving](https://www.postgresql.org/docs/current/continuous-archiving.html), then delete a table on purpose and restore to the minute before, timing every step.
- Write an automated restore test for your own backups (lesson 6) and alert on the last-success timestamp.
- Read the [Principles of Chaos Engineering](https://principlesofchaos.org/) and run a small experiment on your own lab cluster; never on systems you do not own or have no written permission to test.
- Practise investigation-side skills on [Blue Team Labs Online](https://blueteamlabs.online/).

> **key:** DORA requires a BIA, backup and restore procedures with segregated restore systems, yearly continuity and switchover tests, a crisis function, and TLPT on production every three years for designated firms. The UK sets impact tolerances per important business service and requires proof, by severe but plausible scenario tests, that firms stay within them.

**Quiz:** Under PRA SS1/21, a firm sets a short impact tolerance for its payments service, then argues it could be longer because a full data-centre loss is very unlikely. What is wrong with that argument?
A. Nothing: tolerances should reflect probability
B. Impact tolerances must assume the disruption occurs; cause and probability are not considered
C. Tolerances only apply to cyber attacks
D. The PRA sets the tolerance, not the firm

*Answer:* B. Impact tolerances must assume the disruption occurs; cause and probability are not considered. SS1/21 says impact tolerances should be set on the assumption that a disruption will occur, without considering its cause or probability. Likelihood belongs in risk management; the tolerance is about how much harm is tolerable once it happens.

**Quiz:** Which statement about DORA's threat-led penetration testing is correct?
A. It is run in a test environment so production is never at risk
B. It is optional for all financial entities
C. It is a yearly vulnerability scan
D. It runs on live production systems supporting critical or important functions, at least every three years for identified entities

*Answer:* D. It runs on live production systems supporting critical or important functions, at least every three years for identified entities. Article 26 requires identified entities to perform TLPT at least every three years on live production systems supporting critical or important functions, following the TIBER-EU-based technical standards, with risk controls to limit impact.

## Sources

- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf)
- [NIST SP 800-209: Security Guidelines for Storage Infrastructure](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-209.pdf)
- [GitLab: Postmortem of database outage of January 31 (2017)](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)
- [GitLab: GitLab.com database incident (live notes, 1 February 2017)](https://about.gitlab.com/blog/gitlab-dot-com-database-incident/)
- [Google SRE book: Data Integrity: What You Read Is What You Wrote](https://sre.google/sre-book/data-integrity/)
- [Atlassian: Post-Incident Review on the Atlassian April 2022 outage](https://www.atlassian.com/engineering/post-incident-review-april-2022-outage)
- [Google Cloud: Sharing details on a recent incident impacting one of our customers (UniSuper, May 2024)](https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident)
- [NCSC: Principles for ransomware-resistant cloud backups](https://www.ncsc.gov.uk/guidance/principles-for-ransomware-resistant-cloud-backups)
- [US-CERT (Ruggiero, Heckathorn): Data Backup Options (2012)](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf)
- [Veeam: The 3-2-1 backup rule and 3-2-1-1-0](https://www.veeam.com/blog/321-backup-rule.html)
- [AWS Well-Architected Reliability Pillar: Availability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/availability.html)
- [AWS whitepaper: Disaster Recovery of Workloads on AWS, DR options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [The Register: OVHcloud datacenter had no fire extinguisher system, report says (2022)](https://www.theregister.com/2022/03/22/ovhcloud_fire_datacenter/)
- [Blocks and Files: OVHcloud must pay damages for lost backup data (2023)](https://blocksandfiles.com/2023/03/23/ovh-cloud-must-pay-damages-for-lost-backup-data/)
- [Wired (Andy Greenberg): The Untold Story of NotPetya](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [Microsoft: New recovery tool to help with CrowdStrike issue impacting Windows endpoints](https://techcommunity.microsoft.com/blog/intunecustomersuccess/new-recovery-tool-to-help-with-crowdstrike-issue-impacting-windows-endpoints/4196959)
- [Ars Technica: CrowdStrike fixes start at reboot up to 15 times](https://arstechnica.com/information-technology/2024/07/crowdstrike-fixes-start-at-reboot-up-to-15-times-and-get-more-complex-from-there/)
- [Microsoft: The Windows Resiliency Initiative (June 2025)](https://blogs.windows.com/windowsexperience/2025/06/26/the-windows-resiliency-initiative-building-resilience-for-a-future-ready-enterprise/)
- [Microsoft Learn: Manage emergency access admin accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [MITRE ATT&CK T1490: Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/)
- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [DORA, Regulation (EU) 2022/2554, Official Journal text (EU Publications Office)](https://publications.europa.eu/resource/cellar/0caf473a-85bd-11ed-9887-01aa75ed71a1.0006.03/DOC_1)
- [ECB: TIBER-EU framework](https://www.ecb.europa.eu/paym/cyber-resilience/tiber-eu/html/index.en.html)
- [Bank of England PRA: SS1/21 Operational resilience: impact tolerances for important business services](https://www.bankofengland.co.uk/prudential-regulation/publication/2021/march/operational-resilience-impact-tolerances-for-important-business-services-ss)
