# Adversary emulation, red teaming and purple teaming

Plan threat-informed red and purple team exercises: choose adversaries from ATT&CK and intelligence, write emulation plans and rules of engagement, deconflict, and measure what defenders detect.

Security · Advanced · 17 lessons · about 200 minutes · https://devdump.katkode.com/courses/adversary-emulation-red-teaming

Why it matters: Red team and purple team roles in offensive ads; CRTO, OSEP and GXPN; the two draft courses shared most of their syllabus.

Prerequisites: [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md), [Active Directory and Kerberos attacks](https://devdump.katkode.com/courses/active-directory-attacks.md)

## What you will learn

- Explain how red teams, pentests and purple teams differ in the question each answers and who knows about the test
- Choose adversaries to emulate from intelligence and ATT&CK data, and turn them into plan steps with expected telemetry
- Write red team rules of engagement with a control group, stop conditions, leg-ups and a deconfliction process
- Describe C2 architecture at the design level and detect it from egress data with beacon statistics and mismatches
- Run a purple team exercise with Atomic Red Team or Caldera and score outcomes with graded levels and gap categories
- Read real red team reports (CISA AA23-059A, AA24-193A) and frameworks (TIBER-EU, CBEST) and turn findings into retested fixes

## Lesson 1: Red team, pentest, purple team: three different questions

The penetration testing course separated four engagements: a scan asks *what might be wrong*, a pentest asks *what can an attacker do inside this scope*, a red team asks *would we notice and stop them*, and a bug bounty asks the crowd. This course is about the third question and its cooperative cousin, and about doing both safely.

Tiny example. A bank wants to know whether its defenders would catch someone heading for the payment system. A pentest of the payment application finds three bugs and stops. A red team phishes a clerk, moves through the network for weeks, and reports that nobody noticed. Both are useful. Only the second measured the defenders.

Joe Vest and James Tubberville, authors of the book *Red Team Development and Operations*, define **red teaming** as "the process of using Tactics, Techniques, and Procedures (TTPs) to emulate real-world threats with the goal of training and measuring the effectiveness of the people, processes, and technology used to defend an environment". They contrast it with a pentest, which finds technical flaws "with the ultimate goal of reducing a target's attack surface", while red teaming aims at "understanding security operations as a whole".

The colour names come from exercises: their glossary says "red cell" is "borrowed from the military", where it means the side playing the opposing force. The **blue team** is the defence: security operations centre (SOC), threat hunters and incident responders.

**Emulation** versus **simulation.** *Threat emulation* is "the process of mimicking the TTPs of a specific threat" (Vest and Tubberville). MITRE's Center for Threat-Informed Defense (CTID), a research centre run by MITRE with member companies, builds emulation plans that capture "the pertinent elements that accurately generate appropriate test telemetry", explicitly "not an exact representation". Many red teams do something else: the *Purple Team Exercise Framework* (PTEF), published by the security company SCYTHE, notes that many "are their own threat actor with custom tools", playing a generic skilled intruder rather than a named group.

A **purple team**, in PTEF's words, is "a collaboration" of cyber threat intelligence (CTI), the red team and the blue team. Purple is red and blue mixed: the attackers work in the open, one technique at a time, and both sides look at the same screen.

**Animation: Who knows what, in three kinds of exercise**
1. Pentest: the red side attacks a written scope, usually with the administrators' knowledge (overt). The question is which weaknesses exist, so nobody needs to be kept in the dark.
2. Red team: the blue team is not told. Only a small control group of trusted agents knows, directs the test and can stop it. Intelligence decides which adversary to play.
3. Purple team: the same three skill sets work together. Red runs one technique, blue looks for it immediately, and gaps are fixed while everyone is in the room.

**How a red team engagement unfolds.** Vest and Tubberville summarise it as *Get In, Stay In, Act*: gain access (or be given it), establish persistence that survives the weeks of the engagement, then perform the **operational impact**, the goal-driven action such as reaching a payment system. In the **assumed breach** model the team starts with some access already granted, for example a normal user's laptop, because the question being asked is about detection and response inside, not about the phishing filter.

**Defender view.** In a red team the SOC's job does not change: treat every alert as real and escalate through the normal process. The control group, not the analyst, decides whether something is the exercise (lesson 5).

> **key:** Pentest: find and fix weaknesses in a scope. Red team: measure whether people, process and technology detect and respond to a realistic adversary. Purple team: improve detection together, technique by technique. Adversary emulation is the method underneath the last two: play a specific, intelligence-backed threat.

**Quiz:** A company's SOC has never been tested and the CISO (chief information security officer) wants detection rules improved by next quarter, with the SOC learning as it goes. Which exercise fits best?
A. An unannounced red team engagement with only the CEO informed
B. A vulnerability scan of every server
C. A purple team exercise: red runs techniques openly while the SOC checks its alerts
D. A bug bounty programme

*Answer:* C. A purple team exercise: red runs techniques openly while the SOC checks its alerts. The goal is improvement with learning, so the cooperative format fits: each technique is run, checked and fixed in the room. A covert red team measures current detection but teaches little until the report; scans and bounties do not test the SOC at all.

**Quiz:** What separates threat emulation from a red team simply acting as 'its own threat actor'?
A. Emulation mimics the TTPs of a specific, intelligence-described threat
B. Emulation uses only open-source tools
C. Emulation is always automated
D. There is no difference

*Answer:* A. Emulation mimics the TTPs of a specific, intelligence-described threat. Emulation is defined by fidelity to a specific threat's behaviour, drawn from intelligence. A red team playing its own persona tests detection generally but does not tell you how you would fare against the groups that target you.

## Lesson 2: Threat-informed planning: choosing who to emulate

An emulation is only as useful as its choice of adversary. Emulate a group that will never target you and you tune detections for the wrong behaviours.

Tiny example. A hotel and retail chain processes card payments at thousands of tills. A state espionage group that steals diplomatic email is real, but a financially motivated group that hunts payment data is far more likely to come. The plan should start there.

PTEF borrows three questions from SANS (SysAdmin, Audit, Network, Security: the SANS Institute, a security training organisation) for choosing an adversary: **intent** (what they want; "driven by the industry you are in"), **opportunity** (timing and knowledge of your environment) and **capability** (skills and resources to succeed). It also advises starting "with lower sophistication actors" while a programme is young.

Sources of that intelligence: public reports, government advisories, vendors, and industry **ISACs** (information sharing and analysis centres, member groups per sector). MITRE ATT&CK (recall from *Logging and detection engineering*: tactics are the attacker's goals, techniques the how) keeps a page per **group** listing the techniques public reporting attributes to it, each with the procedure examples that justify the link.

**Worked example with real ATT&CK data.** For the retailer, take three financially motivated groups that CTID has written emulation plans for: **FIN6** (G0037, which CTID describes as targeting "high-volume POS systems in the hospitality and retail sectors since at least 2015"; POS means point of sale), **FIN7** (G0046) and **Wizard Spider** (G0102, the group behind the Trickbot banking malware and later Ryuk ransomware).

In the [ATT&CK v20.1 data](https://github.com/mitre-attack/attack-stix-data) (November 2026), counting only techniques linked to each group directly, FIN6 has 40, FIN7 67 and Wizard Spider 64. Of the 120 distinct techniques, 16 are shared by all three, 19 by exactly two and 85 by one. Techniques used by every likely adversary are the first things to test.

**Animation: Eight techniques against three groups and today's coverage**
1. Direct group-to-technique links from ATT&CK v20.1 for eight techniques (1 = linked). All three groups phish with attachments, run PowerShell, use valid accounts and use WMI (Windows Management Instrumentation).
2. Rows shared by all three groups are the safest bets: whichever of these adversaries arrives, it is likely to do these things.
3. The last column is today's coverage, from detection tests that actually fired (not from rule tags). Two shared techniques, valid accounts and WMI, have no passing test.
4. Techniques used by one group still matter, but test them after the shared gaps. A zero here can also mean 'not reported', not 'never done': see the caveat below.

```
# Techniques each group is linked to directly in ATT&CK (a subset of 8)
groups = {
    "FIN6":          {"T1566.001", "T1059.001", "T1078", "T1047", "T1003.001"},
    "FIN7":          {"T1566.001", "T1059.001", "T1078", "T1047", "T1558.003", "T1486"},
    "Wizard Spider": {"T1566.001", "T1059.001", "T1078", "T1047", "T1003.001",
                      "T1558.003", "T1490"},
}
# What our coverage map says today (from detection tests, not tags)
tested_ok = {"T1566.001", "T1059.001"}

techniques = sorted(set().union(*groups.values()))
rows = []
for t in techniques:
    users = [g for g, ts in groups.items() if t in ts]
    rows.append((len(users), t not in tested_ok, t, users))
rows.sort(key=lambda r: (-r[0], -r[1], r[2]))
for n, gap, t, users in rows:
    flag = "GAP " if gap else "ok  "
    print(f"{flag}{t:10} used by {n}: {', '.join(users)}")

# Output:
# GAP T1047      used by 3: FIN6, FIN7, Wizard Spider
# GAP T1078      used by 3: FIN6, FIN7, Wizard Spider
# ok  T1059.001  used by 3: FIN6, FIN7, Wizard Spider
# ok  T1566.001  used by 3: FIN6, FIN7, Wizard Spider
# GAP T1003.001  used by 2: FIN6, Wizard Spider
# GAP T1558.003  used by 2: FIN7, Wizard Spider
# GAP T1486      used by 1: FIN7
# GAP T1490      used by 1: Wizard Spider
```
*Rank techniques by how many likely adversaries use them, untested ones first. Group sets are the direct ATT&CK v20.1 links for these eight techniques.*

> **warn:** ATT&CK records what has been publicly reported, at two levels. Wizard Spider has no direct link to T1486 (encrypting data for impact), yet the group deployed Ryuk ransomware, and ATT&CK links that technique to the Ryuk software entry instead. Counting through each group's software as well, the three groups reach 146, 185 and 213 techniques. Decide which level you count, and treat a zero as "not reported" rather than "never done".

**From techniques to procedures.** PTEF stresses that the most useful intelligence is at the **procedure** level: the exact steps a group took, not just the technique name. "With only technique level mapping", it warns, the red team "is left to choose generic ways for executing the TTP". In the Pyramid of Pain from *Logging and detection engineering*, this is the top layer, the one that hurts an attacker most to change, so it is also the layer worth testing your detections against.

**Defender view.** The same ranked list doubles as a detection backlog: the techniques at the top are where a missing log source or rule costs most.

**Quiz:** Your coverage map shows a passing test for T1059.001 but none for T1078 (valid accounts). All three likely adversaries use both. What should the emulation plan test first?
A. T1059.001, because it is already covered and a demonstration will impress the board
B. T1486, because ransomware is the worst outcome
C. Whatever the red team's favourite tool does best
D. T1078 and T1047, shared by every likely adversary and not yet shown to be detected

*Answer:* D. T1078 and T1047, shared by every likely adversary and not yet shown to be detected. Shared techniques with no passing test are where a real intrusion by any of the three groups is most likely to go unnoticed. Impact techniques matter, but by then the intruder has already passed through the shared steps.

**Quiz:** ATT&CK shows no direct link between Wizard Spider and T1486, yet the group is known for Ryuk ransomware. What is the best reading?
A. Wizard Spider never encrypts data
B. T1486 is linked to Ryuk's software entry; group pages and software pages must be read together
C. The ATT&CK data is wrong and should be ignored
D. Ransomware is outside ATT&CK's scope

*Answer:* B. T1486 is linked to Ryuk's software entry; group pages and software pages must be read together. ATT&CK attaches behaviour to whichever object the reporting supports: the group, or software the group uses. Planning from direct links alone undercounts what a group does through its tools.

## Lesson 3: Anatomy of an adversary emulation plan

An **adversary emulation plan** turns intelligence into steps a red team can run and a blue team can check. MITRE's early public prototypes were for APT3, with a companion *field manual* that "breaks out command-by-command actions", and described them as "prototype documents of what can be done with publicly available threat reports and ATT&CK".

Tiny example. "FIN6 dumps credentials" is intelligence. "After gaining a foothold on a workstation, read credentials from LSASS memory (T1003.001) as FIN6 did, expect Sysmon event 10 on the host, then remove any files written" is a plan step.

CTID's library holds two kinds of plan. **Full emulation plans** cover one adversary "from initial access to exfiltration"; the library lists plans for APT29, Blind Eagle, Carbanak, FIN6, FIN7, menuPass, OceanLotus, OilRig, Sandworm Team, Turla and Wizard Spider. **Micro emulation plans** cover "compound behaviors" that many groups share, such as planting a web shell and running commands through it, or creating and using named pipes.

The FIN6 plan, the first in the library, shows the structure:

1. **Intelligence Summary**: 15 public sources describing FIN6's motives, targets and attributed TTPs, mapped to ATT&CK.
2. **Operations Flow**: techniques chained in the order they occur, in two phases: initial access, discovery, privilege escalation and exfiltration of what was found; then the objective, with "three potential options" based on past operations.
3. **Emulation Plan**: infrastructure, Phase 1 and Phase 2 step by step, plus a machine-readable version in YAML (a plain-text data format) kept in step with the human-readable text.

**Animation: From intelligence to a runnable, checkable plan**
1. Every plan starts from public reporting. FIN6's intelligence summary draws on 15 sources and maps the attributed behaviour to ATT&CK.
2. The operations flow orders the techniques the way an intrusion unfolds. Technique lists alone do not say what comes first.
3. Phase 1 is the common path: initial access, discovery, and exfiltrating what was found. Phase 2 offers alternative objectives, because the group's past operations ended in different ways.
4. A YAML copy lets tools run the same steps, and each step names the telemetry defenders should see. That pairing is what makes the plan a test, not just an attack.

**What one plan step should contain.** Whatever the format, a usable step answers:

- **Which technique and which procedure**, with the intelligence source that says this adversary did it this way.
- **Preconditions**: what access or information the step needs (a domain user account, a reachable file server).
- **Expected telemetry**: which log or sensor should record it, and which detection should fire.
- **Safety notes and cleanup**: what it changes and how to undo it.
- **Success criteria**: for the red side (step done) and for the blue side (seen, alerted, triaged).

The example below is a skeleton in that shape. Procedures are written as descriptions for planning; the executable detail lives in the reviewed plan, not in a training course.

```
# Planning skeleton for one emulation step (illustrative)
- step: "1.4"
  adversary: FIN6
  tactic: Credential Access
  technique: T1003.001          # OS Credential Dumping: LSASS Memory
  procedure: >
    Read credential material from LSASS memory on the first
    workstation, as reported in the intelligence summary.
  source: "Intelligence summary: the report that describes it"
  preconditions: [local administrator on WS-0412]
  expected_telemetry:
    - "Sysmon event 10: process access to lsass.exe"
    - "EDR alert: credential dumping"
  safety: "Lab image of the standard build; no real user sessions"
  cleanup: "Delete any dump file; confirm with file listing"
  pass_blue: "Alert triaged as true positive within 15 minutes"
```
*A plan step written for both teams: what to do, why the adversary did it, and what defenders should see.*

**Quiz:** Which part of an emulation plan turns 'the red team did X' into a measurable detection test?
A. The expected telemetry and blue-side success criteria for each step
B. The intelligence summary
C. The list of tools the red team owns
D. The infrastructure section

*Answer:* A. The expected telemetry and blue-side success criteria for each step. Without a stated expectation (which log, which alert, how fast) a step can be executed but not graded. Expected telemetry is what lets the purple team say 'seen', 'alerted' or 'missed'.

**Quiz:** Why does CTID publish micro emulation plans as well as full ones?
A. Full plans are classified
B. Micro plans contain zero-day exploits
C. Many behaviours, like web-shell use or named pipes, are shared across groups and can be tested in isolation
D. ATT&CK only supports small plans

*Answer:* C. Many behaviours, like web-shell use or named pipes, are shared across groups and can be tested in isolation. A compound behaviour that appears in many intrusions can be tested quickly and repeatedly without staging an entire adversary campaign.

## Lesson 4: Rules of engagement for a red team

The pentest course covered scope, rules of engagement (ROE), permission to test and the Iowa courthouse arrests, where ambiguity about hours, ownership and who had been told put two testers in jail. All of that applies here. A red team adds three problems a pentest does not have: it runs for weeks, the defenders are not told, and it deliberately behaves like a real intruder.

Tiny example. On day 19 the SOC isolates a server the red team is using, and the incident response lead wants to call the police. Who may say "that is the exercise", and how do they say it without telling the SOC everything else the red team is doing?

**The people.** Vest and Tubberville's glossary defines an **Engagement Control Group** (ECG): "one or two senior managers from the target environment", one IT member, a **white cell** and a red team liaison, all **trusted agents**. The white cell (a referee, in exercise language) "correlates Red Team activities with defensive actions" and "monitors adherence to the ROE". A trusted agent has detailed knowledge of the engagement and must keep it from the defenders; their primary role is "to limit irreversible damage". TIBER-EU (the European Central Bank's framework for regulated red team tests, lesson 16) calls the same group the **control team**, "the only ones there who know a test is happening".

**Two-person integrity**: another team member reviews each action before it runs, a "sanity check" that reduces risk.

**What a red team ROE adds.** From the Red Team Guide's ROE template and TIBER-EU:

- **Objectives or flags**: the outcomes that prove impact (read a payment table, not empty it).
- **Prohibited actions**: the template says the team "will not intentionally modify or delete any operational user data, or conduct any Denial of Service attacks".
- **Stop conditions**: activity "will be terminated if information is gathered pertaining to an actual intrusion"; "the Engagement Director ... may alter or cease activities"; TIBER-EU lets the control team order "a temporary or complete halt".
- **Escalation**: the control team defines how to stop the real-incident machinery (calls to a national CERT or computer emergency response team, a sector sharing group or police) without leaking the test.
- **Sensitive finds**: anything risking "life, limb, or eyesight" is reported at once.
- **Leg-ups**: access the control team hands over when the team is stuck, logged so the report reflects it (lesson 16).

**Animation: A pre-action check that reads the ROE before every step**
1. The ROE is data: the agreed window, prohibited activity types, off-limits systems, and a halt flag that the control group owns.
2. AD enumeration of dc-02 on 10 November: inside the window, target allowed, activity allowed. The check returns 'allowed' and reminds the operator to log it.
3. A simulated exfiltration from payroll-db-01 stops: the system is on the off-limits list, so no activity is allowed there, however harmless.
4. Deleting user data is prohibited by the ROE whatever the target, so it stops even on an in-scope file server.
5. The control group sets the halt flag, for example because a real intruder may be present. Every later action stops first, before any other rule is consulted.

**Data and legal lines.** Test only what the signed authorisation covers, and remember that a red team handles real data: the template allows reading files and email "specifically related to the accomplishment of their objectives", reporting "in a way that does not attribute information or particular activity to an individual", and requires users to have been notified that systems are monitored. Where the team's infrastructure stores collected data (the red team of CISA, the US Cybersecurity and Infrastructure Security Agency, noted that its control servers "retained all assessment data"), that storage is part of the ROE: who can reach it, how it is encrypted, and when it is destroyed.

**Defender view.** The ROE should also say what the blue team may do: contain, block, rebuild. A red team that complains about being caught has misunderstood the job.

> **warn:** Never let the red team decide alone that something is safe. Offensive actions have side effects that nobody planned: an old system that falls over when scanned, a test that locks out a service account. Two-person integrity, a named control-group contact who answers at 2 a.m., and a halt that works in minutes are cheaper than any of those outcomes.

**Quiz:** Halfway through an engagement the red team finds files showing someone else has a web shell on a server they compromised. What does a well-written ROE require?
A. Use the web shell, since it saves time
B. Remove the web shell quietly to protect the client
C. Note it in the final report in six weeks
D. Stop, report it to the named control-group contact, and suspend activity until the control group decides

*Answer:* D. Stop, report it to the named control-group contact, and suspend activity until the control group decides. The template terminates activity on information about an actual intrusion and has the team report it to the designated contact. Touching or removing the attacker's tooling would destroy evidence and mix exercise and real activity.

**Quiz:** Why does the pre-action check test the halt flag before anything else?
A. It is faster
B. The halt flag is optional
C. Python requires it
D. A halt must stop every action regardless of window, target or activity type

*Answer:* D. A halt must stop every action regardless of window, target or activity type. Order matters: if the halt were checked last, a bug or missing field earlier in the function could let an action through after the control group said stop.

## Lesson 5: Deconfliction: is this the red team or a real intruder?

During a red team, two kinds of malicious-looking activity can happen at once: the exercise, and a real attack. **Deconfliction** is, in the Red Team Guide's words, "a process that provides a way to separate Red Team activity from real-world activity".

Tiny example. At 10:05 the SOC sees credential dumping on server SRV-SP01. The red team's log shows an operator did exactly that at 10:02. The same minute, an identical alert fires on SRV-HR02, a host the red team never touched. The first is the exercise. The second is an incident.

**How it works.** The ROE template says all detected incidents, "whether real-world or alleged Red Team activity, should immediately be reported using normal incident reporting processes". The SOC never decides "probably the red team" by itself. Instead:

1. The SOC escalates as usual. The escalation reaches a trusted agent in the control group.
2. The trusted agent asks the red team lead a narrow question: this host, this time, this behaviour, is it yours?
3. The red team checks its **operator logs**, the record every operator keeps of each action with time, host and technique.
4. The answer is yes or no. A "yes" lets the control group decide whether the blue team keeps responding (often useful practice) or is quietly steered. A "no" makes it a real incident, and the red team pauses.

The answer should not leak the rest of the plan: which other hosts are compromised, which tools are in use.

**Animation: Two alerts, one answer each**
1. 10:05: credential dumping alert on SRV-SP01. The analyst follows the normal process and escalates. The analyst does not know an exercise is running.
2. The trusted agent asks only the three facts needed to match: host, time, behaviour. The red team lead searches the operator log.
3. The control group lets the SOC keep investigating as practice. The analyst's work is still graded: was it detected, how fast, and was the scope found?
4. Same minute, SRV-HR02. No entry in the operator log matches, so this is not the exercise: it is a real incident, and the red team stops until the control group says otherwise.

```
from datetime import datetime, timedelta
# Red team operator log: every action, with time (UTC), host and technique
oplog = [
    ("2026-11-12 09:14", "WS-0412", "T1087.002", "operator A"),
    ("2026-11-12 10:02", "SRV-SP01", "T1003.001", "operator B"),
    ("2026-11-12 13:40", "SRV-SP01", "T1021.002", "operator B"),
]
def ts(s): return datetime.strptime(s, "%Y-%m-%d %H:%M")

def deconflict(alert_time, host, technique, slack_min=15):
    """Answer only: is this ours? Never hand the SOC the whole log."""
    for t, h, tech, who in oplog:
        if h == host and tech == technique and \
           abs(ts(t) - ts(alert_time)) <= timedelta(minutes=slack_min):
            return f"red team ({who}, {t})"
    return "NOT red team: handle as a real incident"

print(deconflict("2026-11-12 10:05", "SRV-SP01", "T1003.001"))
print(deconflict("2026-11-12 10:05", "SRV-HR02", "T1003.001"))
print(deconflict("2026-11-12 16:30", "SRV-SP01", "T1021.002"))

# Output:
# red team (operator B, 2026-11-12 10:02)
# NOT red team: handle as a real incident
# NOT red team: handle as a real incident
```
*A minimal deconfliction lookup: match host, technique and time against the operator log. Note the third alert: right host and technique, but hours later, so it is not ours.*

**Predict:** The third query matches host and technique but is three hours after the logged action. Why should the answer be 'not red team' rather than 'probably us'?

*Answer:* An intruder using the same technique on a host the red team also used is exactly the case deconfliction exists for. Real attackers and red teams use the same well-known techniques, and sometimes the same tools (lesson 15), so host and technique alone do not identify the actor.

A precise operator log with times is what makes a confident "no" possible. When in doubt, the safe answer treats it as real; the cost is a wasted hour of investigation, not a missed intrusion.

**Case: a real attacker during a red team.** In 2023 CISA (the US Cybersecurity and Infrastructure Security Agency) ran an eight-month red team assessment against a US federal civilian agency, published as advisory AA24-193A. The team got in through CVE-2022-21587, an unauthenticated remote code execution flaw in an unpatched Oracle web application. The team "promptly informed the organization's trusted agents", but patching took over two weeks. About two weeks after the team's access, exploit code appeared in a popular open-source framework, and "CISA identified that the vulnerability was exploited by an unknown third party".

The red team also "did not clean up or delete system logs", so defenders could later scope everything. Yet five months in, the organisation "had not submitted deconflictions" and "did not appear to be actively investigating". System administrators who did look into the red team's payload never raised it with the SOC, so nobody asked "is this you?".

> **key:** Deconfliction protects the organisation, not the red team. Every alert goes through normal escalation; the control group answers "ours or not" from precise operator logs; anything that does not match is a real incident; and the red team pauses when a real intruder may be present.

**Quiz:** A SOC analyst sees odd PowerShell on a finance server during a known red team week and closes the alert as 'red team, expected'. What went wrong?
A. Nothing; red team activity should be ignored
B. The analyst should have escalated normally so the control group could check it against the operator log
C. The analyst should have blocked the red team's IP addresses
D. The analyst should have phoned the red team directly

*Answer:* B. The analyst should have escalated normally so the control group could check it against the operator log. Analysts cannot tell exercise from attack, and closing alerts on a guess is how real intruders hide inside exercises. Normal escalation lets someone with the operator log answer precisely.

**Quiz:** In AA24-193A, what did the five-month absence of deconfliction requests tell CISA?
A. The organisation had not noticed the activity enough to ask whether it was the exercise
B. The SOC was deliberately ignoring the red team
C. Deconfliction was disabled in the ROE
D. The red team had deleted all logs

*Answer:* A. The organisation had not noticed the activity enough to ask whether it was the exercise. A deconfliction request is a sign that defenders saw something and escalated it. None in five months meant nothing seen reached the SOC as a question: system administrators did look into the red team's activity, but that inquiry never became a deconfliction request. CISA notes the logs were left intact for later investigation.

## Lesson 6: Command and control at the design level

**Command and control** (C2) is how an intruder sends instructions to compromised machines and gets results back. ATT&CK's tactic TA0011 describes it as "techniques that adversaries may use to communicate with systems under their control", adding that adversaries "commonly attempt to mimic normal, expected traffic". Red teams need C2 too, so understanding its design tells defenders where to look.

Tiny example. A program on a laptop asks a web server every minute: "anything for me?" Usually the answer is "no". Sometimes it is "list the files in Documents", and a minute later the list goes back. That program is an implant; the question is its check-in.

**The parts**, in the terms of MITRE's Caldera (an emulation platform, lesson 10):

- **Agent or implant**: a program on the compromised host that "connect[s] back ... at certain intervals to get instructions". Caldera identifies each agent by its **paw** (paw print).
- **Check-in interval** (often called sleep): how long the agent waits between contacts. Caldera's **beacon timers** set a minimum and maximum, so each wait is somewhere in between. The variation is called **jitter**.
- **Server** (Cobalt Strike, a commercial red team tool covered in lesson 15, calls it a team server): where operators queue tasks and collect results.
- **Contact method or channel**: HTTP or HTTPS, DNS, or others. Caldera's Sandcat agent supports HTTP, GitHub Gist and DNS tunnelling.
- **Watchdog**: Caldera kills an agent after a set time without reaching the server, so a lost implant does not live on.

Fortra, the company that sells Cobalt Strike, describes its Beacon payload as using an asynchronous "low and slow" pattern "common with advanced threat malware", calling home "over DNS, HTTP, or HTTPS".

**Infrastructure.** CISA's critical infrastructure red team (AA23-059A, lesson 13) described its own setup:

- several team servers at a cloud provider, "each server with a different domain";
- **redirectors**: cloud servers running HTTPS reverse proxies that pass traffic to the team servers, which "make it difficult for defenders to attribute assessment activities to the backend team servers" (ATT&CK T1090.002, External Proxy);
- a service to change redirector IP addresses quickly "in the event of detection and eradication";
- content delivery networks (CDNs) with high-reputation domains, including **domain fronting** (T1090.004): the TLS handshake's server name field (SNI, Server Name Indication, where a client names the site it wants) carries one domain, the HTTP Host header inside the encrypted request carries another, and the CDN routes on the inner one (most large CDNs have since blocked domain fronting, so it is now largely historical).

Inside the network, peers can relay for each other: CISA's team moved laterally with an "SMB beacon" (SMB, Server Message Block, the Windows file-sharing protocol) when its HTTPS beacon failed to call back.

**Animation: C2 parts from the implant to the operator, and what a defender can see**
1. The basic loop: the implant checks in over HTTPS through the organisation's own egress point. Every check-in crosses the proxy and firewall, the defender's best vantage point.
2. The redirector is disposable: if defenders block it, a new one appears with a new address, and the team server behind it is untouched. Blocking one IP address is the bottom of the Pyramid of Pain.
3. Through a CDN with domain fronting, the egress logs show a connection to a well-known domain. Only inspection that compares the TLS name with the HTTP Host header sees the mismatch.
4. A host without internet access relays through a peer over an SMB named pipe. That traffic is internal, workstation to workstation, which is unusual in most networks and visible to endpoint sensors.
5. Defender's summary: the team server is out of reach, but every design choice leaves something at the egress point and on the host: regular check-ins, new domains, name mismatches, unusual peer traffic.

**Why red teams choose these designs**, and what each one tests:

- Disposable redirectors test whether defenders can respond to *behaviour* rather than chase addresses.
- High-reputation and fronted domains test TLS inspection and whether egress is allowed to anywhere at all.
- Peer-to-peer relays test internal visibility: many networks watch only the perimeter.

In ATT&CK v19 and later, hiding activity sits under the **Stealth** tactic (TA0005) and breaking security tools under **Defense Impairment** (TA0112); older reports such as CISA's 2023 advisory use the earlier single tactic, Defense Evasion. This course stays at the design level: what the parts are and what they leave behind, not how to configure them.

> **warn:** Do not treat C2 detection as "find the red team's tool". CISA's federal red team (AA24-193A) "deployed over seven different implants" with different host and network signatures precisely to show that defenders who hunt one framework's fingerprints miss the rest. Detect the behaviour every implant shares: periodic contact, new destinations, odd egress from servers.

**Quiz:** Defenders block a red team's redirector IP address. Two hours later check-ins resume to a new address. What does this demonstrate?
A. The firewall is broken
B. Redirectors cannot be detected
C. Indicators at the bottom of the Pyramid of Pain are cheap for the attacker to replace
D. The team server was compromised

*Answer:* C. Indicators at the bottom of the Pyramid of Pain are cheap for the attacker to replace. Addresses and domains are the cheapest things to change; CISA's team even used a service to change redirector addresses quickly. Lasting detection targets the behaviour: periodic contact from the implant host.

**Quiz:** Which observation is the strongest sign of domain fronting at the egress proxy?
A. A connection to a popular CDN-hosted domain
B. The TLS server name and the HTTP Host header name different domains
C. TLS on port 443
D. A large download

*Answer:* B. The TLS server name and the HTTP Host header name different domains. ATT&CK's detection strategy for T1090.004 looks for the TLS SNI not matching the HTTP Host header. Popular domains and port 443 alone describe most normal traffic.

## Lesson 7: Detecting C2: beacons, egress and fingerprints

An implant that checks in on a schedule produces something human browsing rarely does: many connections to the same destination at nearly regular intervals. Jitter makes the intervals vary, but only within a window, so the regularity is weakened, not erased.

Tiny example. Three flows from one laptop over an hour: one connects every 60 seconds exactly; one waits a random 45 to 75 seconds each time; one is a person reading web pages. Which are machines?

A simple measure is the **coefficient of variation** (cv): the standard deviation of the gaps between connections divided by their mean. A perfect clock has cv 0. A gap drawn uniformly between 45 and 75 seconds has standard deviation $30/\sqrt{12} \approx 8.7$ seconds around a mean of 60, so cv is about 0.14. Human browsing is bursty: many short gaps, some very long ones, and cv near 1.

The script below draws 40 gaps for each flow (with a fixed random seed, so the output is reproducible) and also counts how many gaps fall within 25% of the median gap.

```
import random, statistics as st
random.seed(7)
n = 40
flows = {
    "fixed 60 s":   [60.0] * n,
    "45 to 75 s":   [random.uniform(45, 75) for _ in range(n)],
    "human browse": [random.expovariate(1 / 60) for _ in range(n)],
}
for name, gaps in flows.items():
    mean, sd = st.mean(gaps), st.pstdev(gaps)
    med = st.median(gaps)
    near = sum(abs(g - med) <= 0.25 * med for g in gaps) / n
    print(f"{name:13} mean {mean:5.1f} s  cv {sd / mean:4.2f}  "
          f"within 25% of median {near:4.0%}")

# Output:
# fixed 60 s    mean  60.0 s  cv 0.00  within 25% of median 100%
# 45 to 75 s    mean  56.7 s  cv 0.14  within 25% of median  92%
# human browse  mean  65.5 s  cv 0.91  within 25% of median  18%
```
*Toy data: interval regularity separates scheduled check-ins, with or without jitter, from bursty human traffic.*

**Animation: How 40 gaps between connections are spread (toy data, seed 7)**
1. A fixed 60-second check-in: all 40 gaps land in one bin. Nothing human looks like this.
2. With a 45 to 75 second window, the gaps spread over two bins (25 and 15) but nothing falls outside 46 to 75 seconds. Jitter widens the spike; it does not hide it.
3. Human browsing with a similar mean: gaps from about 1 second to 299 seconds, spread across every bin. This is the shape a beacon detector must not alert on.

**Beyond timing.** Useful C2 signals, each cheap to compute from proxy, firewall or Zeek logs (Zeek is an open-source network monitor that writes one log line per connection):

- **Consistent sizes**: check-ins with nothing to do have nearly identical request and response sizes.
- **Long or frequent connections to a rare destination**: a domain only one host in the company talks to, first seen this week.
- **Servers with internet egress.** Both CISA red team advisories list unrestricted outbound access from servers, including domain controllers, as a finding. A domain controller rarely needs to browse the web.
- **Protocol mismatches**: SSH (Secure Shell) on port 443, or the TLS server name not matching the HTTP Host header (lesson 6).
- **Client fingerprints**: JA4+, from the network security company FoxIO, is "a suite of network fingerprinting methods"; a TLS client fingerprint seen only on one host stands out against a fleet of identical browsers.

[RITA](https://github.com/activecm/rita) (Real Intelligence Threat Analytics), an open-source tool from Active Countermeasures, ingests Zeek logs and offers exactly these: "Beaconing Detection", "Long Connection Detection" and "DNS Tunneling Detection".

> **warn:** Regular is not the same as malicious. Software updaters, monitoring agents and chat clients poll on timers too. A beacon score is a hunting lead, ranked with rarity of the destination and the type of host, not an alert on its own. Allowlist known pollers by destination and process, and review the list, because an intruder can hide behind an allowlisted name.

**Quiz:** A detector alerts on any destination contacted at least 30 times an hour with cv below 0.2. It fires on 400 hosts talking to the endpoint security vendor's update service. What is the best fix?
A. Raise the cv threshold to 0.9
B. Delete the detector
C. Block the update service
D. Allowlist that destination for the vendor's own process, and rank remaining hits by destination rarity

*Answer:* D. Allowlist that destination for the vendor's own process, and rank remaining hits by destination rarity. The behaviour is real but benign for that destination and process. A narrow allowlist keeps the detector working everywhere else; raising cv to 0.9 would start matching human browsing.

**Quiz:** A beacon uses random check-in gaps between 45 and 75 seconds. Roughly what cv should you expect?
A. 0
B. About 0.14
C. About 0.9
D. Exactly 1

*Answer:* B. About 0.14. A uniform gap on a 30-second window has standard deviation 30 divided by the square root of 12, about 8.7 s, on a mean of about 60 s: cv near 0.14. That is far below bursty human traffic, which is why jitter alone does not defeat timing analysis.

## Lesson 8: OPSEC through the defender's eyes: every action leaves a trace

Vest and Tubberville define **OPSEC** (operational security) for red teams as "understanding what actions Blue can observe and minimiz[ing] exposure". Turn that around and it is a defender's checklist: for every step an intruder takes, which log could have seen it?

Tiny example. Kerberoasting (from *Active Directory attacks*) needs no malware on the domain controller, yet every service ticket requested leaves a 4769 event there. A defender who knows it watches for one account asking for tickets to many services within minutes, especially RC4-encrypted ones.

**Animation: Where common red team steps can be seen (simplified)**
1. 1 means the source can record the step when its logging is turned on. Simplified: real coverage depends on audit policy, sensor configuration and retention.
2. Some steps leave a trace in only one place. Reading LSASS memory appears in the endpoint sensor (Sysmon event 10, if configured to watch LSASS access, or the EDR) and almost nowhere else: lose that sensor and the step is invisible.
3. Steps aimed at the directory leave records on the domain controller: 4769 service tickets for Kerberoasting, 4662 directory access with replication rights for DCSync. These need DC auditing and the DC logs collected centrally.
4. Lateral movement through SMB and a new service is visible almost everywhere: network logon 4624 type 3, service install 4697 or 7045, SMB traffic, the new process. Missing it means alerting is the gap, not telemetry.

**Case: rules that looked for the tool, not the behaviour.** In CISA's federal red team (AA24-193A), defenders used rules such as `CommandLine=kerberoast*` or a file named `bloodhound.zip`, and "did not detect the team's kerberoasting activity". They "were accustomed to catching internal red teams that used specific TTPs; introducing a new 'threat actor' with new TTPs sidestepped nearly all detections". Worse, "detection rules were visible from compromised systems", so the red team could read exactly what to avoid.

Forensic analysts in the same assessment "blindly trusted the timestamps" on files and scheduled tasks; the red team had altered the last-modified times, and CISA notes that the other timestamps a file system keeps (last access, last change) "would have revealed abnormal file attributes". Defender lesson: corroborate one timestamp with another source before building a timeline on it.

```
# Process events (Sysmon 1) and Kerberos service-ticket events (4769)
procs = [("WS-0412", "jdoe", r"C:\Users\jdoe\AppData\Local\Temp\upd.exe -q")]
tickets = [  # (minute, account, service SPN, encryption type)
    (0, "jdoe", "MSSQLSvc/sql01", "0x17"), (1, "jdoe", "HTTP/web02", "0x17"),
    (1, "jdoe", "CIFS/fs03", "0x17"),      (2, "jdoe", "HTTP/crm01", "0x17"),
    (2, "jdoe", "MSSQLSvc/sql02", "0x17"), (5, "asmith", "CIFS/fs03", "0x12"),
]
# Rule A: the tool's name appears on the command line
rule_a = [p for p in procs if "kerberoast" in p[2].lower()]
# Rule B: one account asks for RC4 (0x17) tickets to 5+ services in 10 min
spns = {}
for minute, acct, spn, etype in tickets:
    if etype == "0x17" and minute < 10:
        spns.setdefault(acct, set()).add(spn)
rule_b = [a for a, s in spns.items() if len(s) >= 5]
print("rule A (tool name):", rule_a or "no alert")
print("rule B (behaviour):", rule_b or "no alert")

# Output:
# rule A (tool name): no alert
# rule B (behaviour): ['jdoe']
```
*Toy data. Rule A depends on what the attacker named a file; rule B depends on what Kerberoasting must do: request service tickets, here RC4-encrypted (type 0x17), for many services.*

**Predict:** Rule B fires on jdoe. Kerberoasting can also be done with AES-encrypted tickets (type 0x12) when the service account supports AES. What does rule B miss in that case, and what does that tell you about rule design?

*Answer:* Rule B goes quiet, because it filters on encryption type 0x17. The behaviour underneath (one account asking for tickets to many services in minutes) is still there, so a sturdier rule drops the encryption filter and baselines how many distinct services each account normally requests.

This is the idea behind MITRE CTID's [Summiting the Pyramid](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/) project, which PTEF cites: score detections by how hard they are for an adversary to evade, not only by whether they fired once. RC4 tickets still matter: modern domains should rarely issue them, so they are a useful extra signal.

> **key:** Map each emulated step to the log that must record it before the exercise. If the step passes unseen, the gap is in one of three places: the data was never collected, it was collected but no rule looked, or a rule fired and nobody acted. Lesson 12 names these gaps.

**Quiz:** Defenders detect BloodHound by a file named bloodhound.zip. The red team runs the same collection but names the output report.zip. Which statement is accurate?
A. The detection fails; a sturdier approach looks at the behaviour, such as one host querying the directory for every user, group and session
B. The detection still works because the file contents are identical
C. BloodHound cannot be detected
D. Renaming files is prohibited by the ROE

*Answer:* A. The detection fails; a sturdier approach looks at the behaviour, such as one host querying the directory for every user, group and session. A filename is an artefact the attacker controls completely. AA24-193A records exactly this failure. Behavioural detection targets what the collection must do: many directory and session queries from one host in a short time.

**Quiz:** CISA found detection rules readable from compromised systems. Why does that matter?
A. It slows the SIEM
B. It breaks the ROE
C. An intruder can read precisely which strings and exceptions to avoid
D. It does not matter if the rules are good

*Answer:* C. An intruder can read precisely which strings and exceptions to avoid. Rules full of hard-coded strings and exceptions become a map of the blind spots once an intruder reads them. Keep rule logic in protected systems and prefer detections that do not depend on secrets an attacker can sidestep.

## Lesson 9: Atomic Red Team: testing one technique at a time

*Logging and detection engineering* introduced **Atomic Red Team**, the security company Red Canary's "library of simple, focused tests mapped to the MITRE ATT&CK matrix", each running "in five minutes or less". This lesson looks inside a test, at how it is run and cleaned up, and at what it can and cannot tell you.

Tiny example. You have just written a rule for system discovery on Linux servers. Rather than wait for an intruder, you run the atomic test for T1082 on a lab copy of the server, watch the commands appear in your process telemetry, and check that the rule fires.

**Anatomy of a test.** Each technique has one YAML file holding several tests. A test has a name and a stable `auto_generated_guid` (a GUID, globally unique identifier), the platforms it supports, optional `input_arguments` with defaults (substituted wherever `#{name}` appears), an `executor` naming the shell and the commands, and often a `cleanup_command`. Tests may also list dependencies with commands to check and fetch them, and set `elevation_required` when they need administrator rights.

The test below is real and deliberately harmless: it records operating system details and uptime into a file, prints them, and deletes the file during cleanup. That is exactly what the first minutes of many intrusions look like.

**Animation: What a test runner does with one atomic test**
1. The file is keyed by ATT&CK technique. One technique, T1082, holds many tests; this is test 3, identified by its GUID so results stay comparable across library updates.
2. Platform check: this test runs only on Linux and macOS. A runner skips it on Windows instead of failing noisily.
3. Input arguments: output_file defaults to /tmp/T1082.txt and replaces every #{output_file} in the commands. Change it to keep test artefacts somewhere you can find and remove.
4. The executor runs these commands with sh. The defender's question starts here: did process telemetry record uname, cat and uptime with this parent process, and did the rule fire?
5. Cleanup removes the file. Cleanup commands are part of the test, and a run is not finished until they have run and someone has checked the host is back to its baseline.

**Running tests.** Invoke-AtomicRedTeam is the PowerShell framework that runs these files (PowerShell Core also runs on Linux and macOS). Its documented switches include `-ShowDetailsBrief` to list tests, `-TestNumbers` or `-TestGuids` to choose them, `-GetPrereqs` to fetch dependencies, `-Cleanup` to run the cleanup commands, and `-TimeoutSeconds`, after which a hung test and its children are killed (default 120 seconds).

**Safety rules for defenders running atomics:**

- Read every test before running it. Some change system settings, add accounts or stop services.
- Run in a lab copy of your standard build first; run in production only with change approval and the SOC told the time and host.
- Record start time, host, account and test GUID, so the blue side can match alerts to tests (the same discipline as an operator log).

> **warn:** An atomic test is a *generic procedure* for one technique. Passing it shows your detection catches that procedure, not every way to perform the technique, and not a chain of techniques the way an adversary uses them. PTEF makes the same point: with technique-level intelligence only, the red side "is left to choose generic ways" such as Atomic Red Team tests. Use atomics for breadth and regression testing; use emulation plans for realism.

**Quiz:** Your rule for T1082 fires when the atomic test runs. What can you claim?
A. T1082 is fully covered
B. The rule detects this procedure on this build; other ways to perform T1082 remain untested
C. No adversary can perform discovery undetected
D. The SOC will respond correctly

*Answer:* B. The rule detects this procedure on this build; other ways to perform T1082 remain untested. One test is one procedure. Coverage claims should name the procedures tested, and detection is not the same as response: whether an analyst triages it is a separate measurement.

**Quiz:** Why do atomic tests carry a stable GUID in addition to a name and number?
A. To encrypt the test
B. Because YAML requires it
C. So the SOC cannot see the test
D. So results can be matched to the exact same test across library updates, when numbering may change

*Answer:* D. So results can be matched to the exact same test across library updates, when numbering may change. Test numbers within a technique can shift as tests are added or removed. A GUID pins your results and regression history to one specific test.

## Lesson 10: MITRE Caldera: automated adversary emulation

Atomic tests are single steps run by hand. **Caldera** chains steps automatically, choosing what to run next from what earlier steps found. MITRE built it, with support from the US National Science Foundation, and describes it as "an open-source cybersecurity platform for automated adversary emulation" built on ATT&CK. In May 2026 MITRE announced that it had contributed it to the Apache Software Foundation (the project entered the Apache Incubator in December 2025), where it is now **Apache Caldera (incubating)**, a project still in the foundation's probation stage for new projects.

Tiny example. An operation starts with one agent on a lab workstation. Step 1 lists the local users and records "alice" as a fact. Step 2, which needs a user name, can now run, using "alice". Nobody typed the name in: the planner found that step 2's requirement had been met.

**Caldera's vocabulary**, from its documentation:

- **Agents** connect back to the Caldera server "at certain intervals to get instructions" (lesson 6). Sandcat is a Go agent with several channels; Manx works like a reverse shell (the compromised host opens the connection out to the operator, who then types commands into it); Ragdoll is written in Python. Agents in the group "blue" appear on the blue dashboard; all others are red.
- An **ability** is "a specific ATT&CK tactic/technique implementation": commands per platform and **executor** (for example `sh` on Linux, `psh` for PowerShell on Windows), optional payload files, **cleanup** commands and **parsers**.
- An **adversary profile** is a group of abilities "representing the tactics, techniques, and procedures (TTPs) available to a threat actor".


**Running them:**

- An **operation** runs a profile's abilities against a group of agents. The **planner** decides the order: *atomic* follows the profile's order, *batch* runs everything at once, *buckets* groups abilities by ATT&CK tactic.
- **Facts** are pieces of information about a host. Parsers turn command output into facts, and an ability whose required facts exist becomes a **link**: one command for one agent, added to the operation's **chain**.

**Animation: One Caldera operation, two links**
1. The operator starts an operation: adversary profile plus agent group plus planner. Nothing runs yet; the agent has to check in.
2. The agent checks in on its timer, and the server answers with the first link. Blue sensors can already see the check-in: it is C2 traffic like any other.
3. The agent runs the command and returns the output. A parser on the server extracts facts, for example user names, and adds them to the operation.
4. An ability that required a user-name fact can now become link 2. The planner chains steps from evidence, as a human operator would, and records every link for the report.
5. At the end, cleanup commands run in reverse order. The operation's chain is a timestamped list of every command, which is what the blue team grades its detections against.

```
# Illustrative ability in Caldera's Stockpile YAML format
- id: 3b6f1c2e-0000-4000-8000-example00001   # real abilities use a UUID
  name: List OS information
  description: Record kernel and OS release details
  tactic: discovery
  technique:
    attack_id: T1082
    name: System Information Discovery
  platforms:
    linux:
      sh:
        command: |
          uname -a; cat /etc/os-release
        cleanup: |
          true

```
*A harmless discovery ability in the documented format: tactic, ATT&CK technique, and commands per platform and executor. Many real abilities also name parsers and required facts.*

**Plugins** extend the server: *Stockpile* holds "the majority of open-source abilities, adversaries, planners, and obfuscators"; *Training* "walks users through most of Caldera's functionality". Use cases the Apache Caldera site lists include autonomous adversary emulation, testing detection and response platforms, assisting manual red team engagements, and red versus blue research.

**Defender view.** A Caldera agent is a real C2 implant from the network's point of view: it beacons, downloads payloads and runs commands. Treat a Caldera server like any other red team infrastructure: limit who can reach it, keep it out of production unless the ROE says otherwise, and remember the documentation's own options for obfuscating commands and packing payloads exist so that tests can be made harder to detect. Decide in the ROE whether a test should be easy to see (purple) or realistic (red).

> **tip:** Atomic Red Team or Caldera? Atomic tests are quick to read, run and repeat for one technique, which suits detection regression tests. Caldera suits multi-step operations where later steps depend on what earlier ones found, and keeps a full record of every command. Many teams use both.

**Quiz:** An ability requires the fact 'domain user name' and no parser has produced one yet. What does Caldera do with it?
A. Runs it with an empty value
B. Asks the blue team
C. Does not create a link for it until the required fact exists
D. Crashes the operation

*Answer:* C. Does not create a link for it until the required fact exists. Links are generated only when an ability's fact requirements are met (and the agent has a suitable executor). This is how Caldera chains steps from discovered evidence.

**Quiz:** Why should the ROE state whether Caldera's command obfuscation may be used in an exercise?
A. It changes what the exercise measures: easy-to-see tests suit purple teaming, harder ones measure realistic detection
B. Obfuscation is illegal
C. Caldera cannot run without it
D. It makes cleanup impossible

*Answer:* A. It changes what the exercise measures: easy-to-see tests suit purple teaming, harder ones measure realistic detection. The same tool can produce a cooperative test or a stealthy one. Agreeing which, in advance, keeps results interpretable and avoids surprising the SOC.

## Lesson 11: Running a purple team exercise

A purple team exercise is a scheduled working session, often a full day, in which red, blue and intelligence people go through a list of techniques together. SCYTHE's Purple Team Exercise Framework (PTEF), now in version 4, describes the method; TIBER-EU uses purple teaming after its red team tests too.

Tiny example. 10:00: intelligence explains how FIN7 used valid accounts. 10:05: everyone agrees which controls *should* catch it. 10:15: the red operator does it, screen shared. 10:20: the SOC looks. 10:40: nothing alerted, but the logs are there, so a detection engineer writes a rule. 11:10: the red operator repeats it and the rule fires.

**Roles** in PTEF: **sponsors** (managers who approve goals, budget and scope, and free attendees from daily work), an **exercise coordinator** (the lead contact, who records notes and action items and writes the lessons learned), **CTI** (presents each technique's context), the **red team** (executes and shares exactly what it did) and the **blue team** (SOC, hunt team, digital forensics and incident response).

**For each technique (TTP)**, PTEF's exercise-day guide repeats six steps:

1. CTI presents context.
2. Table-top discussion of the *expected* controls.
3. Red team executes, with the screen shared.
4. Blue team investigates and responds.
5. Detection engineering, if needed.
6. Document and track results.

The red side reports the attacker address, target system, target account, exact time, the action, and the artefacts it expects. The blue side reports whether it detected it (yes, no or partial), how (alert, telemetry, hunt or forensics), the times to detect, investigate and remediate, the data sources used, and the gaps found.

**Animation: One technique through the PTEF loop (toy schedule, minutes)**
1. CTI presents how the adversary used the technique, then the room agrees which controls should catch it. Writing the expectation down first is what makes a miss visible later.
2. The red operator executes at 15 minutes, announcing the exact time. The coordinator starts the clock for time to detect.
3. The blue team investigates: no alert fired, but process and logon telemetry are in the SIEM. That is a detection logic gap, found in 20 minutes instead of a real intrusion.
4. A detection engineer writes and deploys a rule, the red operator repeats the technique at 70 minutes, and the alert fires within 5. Results are documented before moving on.

**Planning before the day**, from PTEF: pick the adversary and techniques with CTI, agree target systems and accounts, and make sure security tools report to the production dashboards the SOC really uses (a test against a lab console proves little). Decide whether to share the technique list with the blue team in advance: sharing speeds the day up, while withholding it tests real detection. Book retests: PTEF's lessons-learned stage tracks action items and retests them.

**A real tension.** PTEF's FAQ records a complaint from red teams: tools used in purple exercises get "burned" (detected and therefore useless for covert work). One approach it reports is a separate purple-team group building emulation tools "with the intention of collaboratively burning them with the blue team", leaving the covert team's tools untouched.

> **key:** A purple team exercise is a loop per technique: context, expectation, execution, investigation, fix, retest, record. The output is not a list of what the red team achieved but a list of what the blue team can now see that it could not see in the morning.

**Quiz:** Why does PTEF put a table-top discussion of expected controls before the red team executes?
A. To give the red team time to prepare
B. So the result can be compared with a stated expectation, which turns a miss into a specific, assignable gap
C. Because tools need warming up
D. To decide who presents

*Answer:* B. So the result can be compared with a stated expectation, which turns a miss into a specific, assignable gap. Without a prior expectation, 'nothing fired' is ambiguous. With one ('the EDR should alert, the SIEM should correlate'), the team knows which layer failed and who owns the fix.

**Quiz:** The blue team finds a technique only by searching raw logs 25 minutes after execution; no alert fired. How should PTEF's blue-side report record the detection method?
A. Alert
B. Not detected
C. Forensics
D. Telemetry or hunt: the data existed and was found by searching, but no alert

*Answer:* D. Telemetry or hunt: the data existed and was found by searching, but no alert. PTEF separates how something was found: alert, telemetry, hunt or forensics. Found by searching existing logs is not an alert, and the gap is the missing rule, which is the most useful fact to record.

## Lesson 12: Scoring outcomes and measuring detection coverage

A pass/fail tick per technique hides too much. Did the data exist? Did a rule fire? Did anyone act? PTEF v4 replaces the tick with a graded scale, adds a label for *why* something was missed, and aggregates both over time.

Tiny example. Credential dumping: the EDR alert fired, but it sat in the queue as "informational" and nobody looked. Pass or fail? Neither word helps. "Score 3, process gap" tells the SOC manager exactly what to fix.

**PTEF's graded outcome scale (0 to 5):**

- **0 No visibility**: no telemetry collected.
- **1 Telemetry available**: raw logs exist, but no rule or hunt references them.
- **2 Hunt capable**: a hunt can find it, but nothing alerts.
- **3 Alert generated**: a rule fires into the SOC queue.
- **4 Alert triaged**: an analyst picks it up, confirms it and escalates within the expected time.
- **5 Full response**: triage, investigation and a containment or remediation action, as designed.

**Gap categories**, for anything short of the target:

- **Visibility**: the telemetry is not collected.
- **Detection logic**: collected, but no rule.
- **Alert suppression**: a rule existed but was tuned out or disabled after false positives.
- **Process**: the alert fired and nobody acted.
- **Timeliness**: found, but too late to stop the objective.

Tracked over many exercises, PTEF notes, mostly visibility gaps means "a data engineering problem", mostly process gaps "a people or workflow problem".

```
from collections import Counter
# One purple-team day (toy data). score: PTEF graded outcome 0-5
# ttd: minutes from execution to first alert or hunt finding (None = never)
results = [
    ("T1566.001", 5, 4,    None),
    ("T1059.001", 4, 6,    None),
    ("T1087.002", 1, None, "detection logic"),
    ("T1558.003", 0, None, "visibility"),
    ("T1003.001", 3, 9,    "process"),
    ("T1021.002", 2, 95,   "timeliness"),
    ("T1047",     1, None, "alert suppression"),
    ("T1105",     4, 12,   None),
]
alerted = [r for r in results if r[1] >= 3]   # our line: an alert fired
print(f"detection rate (score 3+): {len(alerted)}/{len(results)}"
      f" = {len(alerted) / len(results):.0%}")
print(f"average score: {sum(r[1] for r in results) / len(results):.2f}")
ttds = [r[2] for r in alerted]
print(f"average TTD of alerted TTPs: {sum(ttds) / len(ttds):.2f} min")
print("gaps:", dict(Counter(r[3] for r in results if r[3])))

# Output:
# detection rate (score 3+): 4/8 = 50%
# average score: 2.50
# average TTD of alerted TTPs: 7.75 min
# gaps: {'detection logic': 1, 'visibility': 1, 'process': 1, 'timeliness': 1, 'alert suppression': 1}
```
*Toy results for eight techniques. 'Detected' here means an alert fired (score 3 or more), a line this team chose and states; PTEF's detection rate is detected TTPs divided by total.*

**Animation: Graded outcome per technique, before and after fixes (toy data)**
1. First exercise: average 2.5. Phishing and PowerShell reach full response or triage; Kerberoasting (T1558.003) has no telemetry collected at all.
2. Each gap gets its own fix: DC ticket auditing (visibility), a domain discovery rule (logic), the WMI rule re-enabled with a narrower filter (suppression), dumping alert severity raised (process), the SMB hunt made a rule (timeliness).
3. Retest a month later: average 3.75 (30 points over 8 techniques). Every technique now at least alerts. The next target is moving the 3s to 4s and 5s, which is response work, not detection work.

**Coverage that means something.** Lay the scores on the ATT&CK matrix (MITRE's [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) colours a matrix from a layer file) and keep three rules from *Logging and detection engineering*: count a technique as covered only when a realistic procedure was tested, name the procedures tested, and re-test on a schedule because environments drift.

**Continuous validation.** PTEF recommends turning exercise findings into automated regression tests, run by atomics, Caldera or a commercial **breach and attack simulation** (BAS) platform (products that run attack simulations on a schedule). A rule that passed in March and silently broke in June is a gap you will otherwise find during an incident.

**Robustness is a second axis.** PTEF points out that a detection can score 5 and still be fragile "if it relies on indicators that an adversary can trivially change (such as a specific filename or hash)", and recommends scoring robustness too, for example with CTID's Summiting the Pyramid (lesson 8).

> **warn:** Averages hide shapes. An average score of 3 can be every technique alerting but never triaged, or half the techniques perfect and half invisible. Always report the distribution and the gap categories with the average, and never report coverage as "techniques with a rule tagged".

**Quiz:** A rule for scheduled-task creation was disabled six months ago because a software deployment tool triggered it daily. The purple team's scheduled task test produces no alert. Which gap is it?
A. Visibility
B. Alert suppression
C. Detection logic
D. Timeliness

*Answer:* B. Alert suppression. A rule existed and would have fired, but it was switched off after false positives. PTEF's fix is to revisit that tuning decision and write a narrower rule that excludes the deployment tool, not to start from scratch.

**Quiz:** Over four exercises, 70% of all gaps are process gaps. What does PTEF suggest this means?
A. The organisation needs more log sources
B. The red team is too skilled
C. The organisation has a people or workflow problem: alerts fire but are not acted on
D. Detection rules are too precise

*Answer:* C. The organisation has a people or workflow problem: alerts fire but are not acted on. Process gaps mean the technology produced an alert and the response chain broke. More data or rules would not help; triage capacity, severity settings, playbooks and escalation paths would.

## Lesson 13: Case: CISA's red team at a critical infrastructure organisation

In February 2023 CISA published advisory **AA23-059A**, an unusually detailed account of one of its own red team assessments (RTA), released "in coordination with the assessed organization". It is the best public model of what a red team report should teach defenders.

The setting: "a large critical infrastructure organization with multiple geographically separated sites", which had asked for the assessment. It ran for three months in 2022 in two phases. In **Phase I** the team tried to reach certain **sensitive business systems** (SBSs) "while avoiding detection". In **Phase II** it deliberately tried "to trigger a security response".

**Animation: Phase I: from two phishing clicks to the edge of the sensitive systems**
1. Tailored emails to seven people built rapport and led to a fake meeting link that downloaded an ISO file (a disk image). Two of the seven ran it, giving workstations at two sites.
2. Directory data showed 52 hosts with unconstrained delegation (from Active Directory attacks: they keep the tickets of everyone who logs in) and ordinary users with admin rights on a SharePoint (Microsoft document-sharing) server. A second phish caught one.
3. From the SharePoint server, which also had unconstrained delegation, the team made the domain controller authenticate to it, captured its ticket, and used DCSync to take the krbtgt key. The krbtgt password had not changed in over a decade.
4. With golden tickets for any account, the team spread through SCCM (Microsoft's System Center Configuration Manager) and mobile device management (MDM) servers across the sites. Endpoint management systems reach thousands of hosts and were not monitored.
5. Root on workstations next to both SBSs, but an MFA (multifactor authentication) prompt blocked SBS 2 and time ran out for SBS 1. Strong controls at the last hop held.

**Phase II: 13 measurable events.** The team then did loud things on purpose and recorded, for each, the expected detection point, the expected defender reaction and the reaction that actually happened. Events included an internal port scan, full directory enumeration, sending 1 GB of mock sensitive data out over several protocols, locking out admin accounts, creating local and domain admin accounts, lateral movement with service creation onto a domain controller, cleartext sessions from a domain controller to the internet, a well-known malicious file on a domain controller, and simulated ransomware that did not encrypt files.

Ten of the 13 events drew no reported reaction. Three did: directory enumeration was stopped and the host "isolated and sent for forensics"; antivirus removed the known-malicious file; and "four users reported" the simulated ransomware.

**Animation: Phase II: reported reactions to 13 deliberate events**
1. The team expected each event to be seen by named sources (intrusion detection systems or IDS, endpoint protection, Windows event logs, web proxy). Ten produced no reported reaction at all.
2. Three reactions: one investigation that stopped directory enumeration, one signature-based antivirus removal, and four users who reported the simulated ransomware. Note who caught the last one: people, not tools.

**Findings CISA highlighted**, each with a defender fix in the advisory:

- **Insufficient host and network monitoring**: no detection of lateral movement, persistence or C2 by the IDS, endpoint protection, proxy logs or Windows logs; "no deconflictions" during Phase I. Fix: baseline normal traffic, alert on domain controller authentication events, focus detection on identity ("who is accessing what ... from where ... and when").
- **Unmonitored endpoint management**: treat SCCM and MDM as high value assets.
- **krbtgt never changed**: rotate every 6 to 12 months, twice, waiting longer than the maximum ticket lifetime (10 hours by default) between resets.
- **Excessive user rights and unnecessary unconstrained delegation**: separate admin accounts; remove the delegation.
- **No server egress control**: most servers, including domain controllers, could reach the internet.

What worked: MFA on some SBSs, and segmentation around them. CISA also asks readers to replay the advisory's ATT&CK techniques against their own controls, and points to [RedEye](https://github.com/cisagov/RedEye), its open-source tool for visualising red team C2 activity in reports.

> **key:** A red team report is most valuable when it records, for every step, what the defenders should have seen and did not. AA23-059A does this in both phases, which is why its findings turn directly into detections and hardening work.

**Quiz:** The organisation was described as having 'a mature cyber posture', yet 10 of 13 loud events drew no reaction. What is the most useful conclusion?
A. Mature controls on paper must be validated by testing whether they produce alerts that people act on
B. Red teams always win, so the test proves nothing
C. The organisation should buy a new SIEM
D. Phase II events were too subtle

*Answer:* A. Mature controls on paper must be validated by testing whether they produce alerts that people act on. Phase II events were designed to be noticed, and the expected detection points were named in advance. The gap between expected and actual reactions is exactly what assessments exist to measure.

**Quiz:** Which single finding enabled the team to impersonate any account for the rest of the assessment?
A. Users clicked a phishing link
B. Music software was installed on servers
C. Passwords were changed every 60 days
D. The krbtgt key, unchanged for over a decade, was taken through DCSync and used to forge tickets

*Answer:* D. The krbtgt key, unchanged for over a decade, was taken through DCSync and used to forge tickets. With the krbtgt key, the team forged golden tickets for any account. Rotating krbtgt twice (with the wait) invalidates forged tickets; *Active Directory attacks* covers why both resets are needed.

## Lesson 14: Case: FireEye's stolen red team tools (2020)

Red team tools are attack tools. If they leak, they help real attackers, and defenders everywhere need to recognise them. In December 2020 that happened to one of the best-known red teams in the industry.

FireEye, a US security company whose post now sits on Google Cloud's Mandiant blog, announced on **8 December 2020** that "a highly sophisticated state-sponsored adversary stole FireEye Red Team tools". The company had run red team assessments for customers "for over 15 years". The stolen material ranged "from simple scripts used for automating reconnaissance to entire frameworks that are similar to publicly available technologies such as CobaltStrike and Metasploit". Some were public tools "modified to evade basic security detection mechanisms"; others were built in-house.

**What FireEye did.** Rather than keep quiet, it published countermeasures the same day, in four public formats:

- **YARA** (rules that match patterns inside files),
- **Snort** (network intrusion detection rules),
- **ClamAV** (signatures for the open-source antivirus engine),
- **HXIOC** (host indicators; the blog lists the format as OpenIOC, an XML format for describing indicators).

Rules were labelled **production** ("expected to perform with minimal tuning") or **supplemental** ("known to require further environment-specific tuning", often used for hunting). FireEye also published a prioritised list of 16 CVEs (published vulnerabilities, from *Security basics*) "that should be addressed to limit the effectiveness of the Red Team tools", headed by CVE-2019-11510 (Pulse Secure VPN file read), CVE-2020-1472 (Zerologon, from *Active Directory attacks*) and CVE-2018-13379 (Fortinet VPN file read). The tools contained no zero-day exploits: they "apply well-known and documented methods".

```
import csv
from collections import Counter
# signatures_table_of_content.csv from mandiant/red_team_tool_countermeasures
rows = list(csv.DictReader(open("signatures_table_of_content.csv")))
print(len(rows), "rules for", len({r["family"] for r in rows}), "tool families")
print("by format:", Counter(r["type"] for r in rows).most_common())
print("by state: ", Counter(r["status"] for r in rows).most_common())

# Output:
# 324 rules for 61 tool families
# by format: [('yara', 172), ('hxioc', 88), ('snort', 40), ('clamav', 24)]
# by state:  [('production', 233), ('supplemental', 88), ('new', 3)]
```
*Counting the signature index of the public countermeasures repository (now archived read-only).*

**Animation: December 2020: from a stolen toolkit to SUNBURST**
1. Late November: FireEye investigates an alert that an employee's account had registered a second phone for two-factor codes (the device-registration alert from Logging and detection engineering).
2. 8 December: FireEye discloses the intrusion and the tool theft, and publishes the countermeasures and CVE list on GitHub the same day.
3. Following every lead on how the intruders got in, FireEye reverse engineered its own copy of SolarWinds Orion, found the implant, and told SolarWinds on 12 December.
4. 13 December: FireEye publishes indicators and detections for SUNBURST, the backdoor in Orion updates. The tool theft was one consequence of a much larger supply chain campaign.

Kevin Mandia, FireEye's chief executive, told the US Senate Intelligence Committee in February 2021 that the company "developed more than 500 countermeasures" and had "seen no evidence to date that any attacker has used the stolen Red Team tools".

**Lessons for red teams and defenders:**

- **Red team tooling is a crown jewel.** Treat it like source code and signing keys: segmented, access-controlled, monitored.
- **Be able to detect your own red team's tools.** If your SOC cannot recognise the tools your own testers use, it cannot recognise them in an attacker's hands.
- **Most countermeasures sat low on the Pyramid of Pain.** Signatures for specific tools and files help fast, but an adversary can modify tools. The CVE list was the lasting defence: a patched system cannot be exploited through those vulnerabilities, whatever tool is used.

**Quiz:** Why did FireEye publish a prioritised CVE list alongside the signatures?
A. To advertise its products
B. Because the CVEs were zero-days
C. Because patching the vulnerabilities the tools relied on defeats them whatever form the tools take
D. Because signatures do not work on Windows

*Answer:* C. Because patching the vulnerabilities the tools relied on defeats them whatever form the tools take. Signatures detect specific tools and can be evaded by modifying them. Removing the vulnerabilities the tools exploited closes the door regardless of tooling; FireEye stressed the tools used no zero-days.

**Quiz:** What does the 'supplemental' label on a countermeasure rule tell a defender?
A. The rule is experimental and unsafe
B. The rule only works on FireEye products
C. The rule needs environment-specific tuning and suits hunting more than alerting
D. The rule detects zero-days

*Answer:* C. The rule needs environment-specific tuning and suits hunting more than alerting. FireEye's README defines supplemental rules as needing further tuning and often used in hunting workflows. Deploying them straight to alerting would flood the queue.

## Lesson 15: Case: cracked Cobalt Strike and the takedowns

The most famous red team tool is also one of the most abused. **Cobalt Strike**, developed in 2012 and bought in 2020 by HelpSystems, now Fortra, is described in its official user guide as "a platform for adversary simulations and red team operations". Its **Beacon** payload uses a "low and slow" asynchronous pattern and calls home "over DNS, HTTP, or HTTPS"; its **Malleable C2** language lets operators "reprogram Beacon to use network indicators that look like known malware or blend in with existing traffic", so that a red team can mimic a particular adversary's network traffic.

The same properties make cracked copies attractive to criminals. Infosecurity Magazine summarised the problem: threat actors "have been able to steal older versions and create cracked copies for distribution".

**The legal and police response.**

- **March 2023**: a US federal court (Eastern District of New York) [issued an order](https://blogs.microsoft.com/on-the-issues/2023/04/06/stopping-cybercriminals-from-abusing-security-tools/) letting Microsoft's Digital Crimes Unit, Fortra and Health-ISAC (the Health Information Sharing and Analysis Center, a non-profit for the health sector) go after "malicious infrastructure" behind cracked copies, notifying internet providers and CERTs (computer emergency response teams) so they could take servers offline. [Health-ISAC's](https://health-isac.org/microsoft-teams-up-to-take-legal-action-against-cybercriminals) chief security officer, Errol Weiss, said it would let Microsoft "take ownership of IP addresses and domains associated with command-and-control servers used by cracked copies".


- **Week of 24 June 2024: Operation Morpheus**, led by the UK National Crime Agency (NCA) with Europol (the EU's police cooperation agency) and police in several countries. It targeted "690 instances of unlicensed Cobalt Strike software hosted by 129 internet service providers in 27 countries"; by the end of the week 593 had been taken down. Private partners shared "nearly 1.2 million indicators of compromise" through MISP, the open-source Malware Information Sharing Platform.
- **March 2025**: Fortra said unauthorised copies in the wild were down 80% over two years, and that it had "seized and sinkholed over 200 malicious domains".

**Animation: Cobalt Strike: product, abuse and disruption (years from 2012)**
1. 2012: Cobalt Strike is developed as a commercial adversary simulation tool. 2020: HelpSystems, now Fortra, buys it.
2. March 2023: the court order lets Microsoft, Fortra and Health-ISAC have infrastructure behind cracked copies taken down through providers and CERTs.
3. June 2024: Operation Morpheus flags 690 servers at 129 providers in 27 countries; 593 are taken down within the week.
4. March 2025: Fortra reports unauthorised copies down 80% in two years. Cracked copies are reduced, not gone, and other frameworks fill the gap.

**Why this matters for red and purple teams.**

- **The same tool sits on both sides.** CISA's own red team used Cobalt Strike (and Merlin, which CISA describes as a post-exploit tool that uses HTTP for C2) in AA23-059A. A Cobalt Strike detection during an exercise is therefore not evidence that it is the red team. Only deconfliction against operator logs says that (lesson 5).
- **Licensing and infrastructure are part of the ROE.** Use only licensed or open-source frameworks, restrict who can reach team servers, and destroy collected data afterwards.
- **Defenders detect the family, not the brand.** Open-source frameworks such as Sliver (from the security consultancy Bishop Fox) and Mythic, and commercial ones such as Brute Ratel C4, share the architecture of lesson 6. Detections built on behaviour (beaconing, rare destinations, injected code in memory, unusual named pipes between workstations) survive a change of framework; a detection for one product's default settings does not.

> **warn:** Do not write rules for a framework's defaults and call C2 covered. Malleable profiles exist precisely so that traffic can be made to look like something else, and CISA's federal red team ran more than seven different implants to prove the point (lesson 6).

**Quiz:** During a red team week, the EDR flags a Cobalt Strike beacon on a finance laptop. The red team is known to use Cobalt Strike. What should happen?
A. Escalate normally; the control group deconflicts against the operator log before anyone treats it as the exercise
B. Close it as the red team
C. Uninstall the EDR
D. Ask the user

*Answer:* A. Escalate normally; the control group deconflicts against the operator log before anyone treats it as the exercise. Cracked Cobalt Strike has been used widely by criminals, so the tool name identifies nobody. Deconfliction by host, time and action is the only reliable answer.

**Quiz:** Operation Morpheus flagged 690 servers and took down 593 in a week. Why is that a disruption rather than a cure?
A. Because the remaining 97 are legitimate
B. Because infrastructure is replaceable: it raises cost and time for criminals, but the techniques and other frameworks remain
C. Because Cobalt Strike was discontinued
D. Because court orders expire

*Answer:* B. Because infrastructure is replaceable: it raises cost and time for criminals, but the techniques and other frameworks remain. Takedowns remove servers and domains, which attackers can replace, though at a cost. Health-ISAC's chief security officer framed the aim as to 'slow them down or create distrust', not to end the problem.

## Lesson 16: Regulated red teaming: TIBER-EU, DORA and CBEST

Financial regulators use red teaming as a supervisory tool, under the name **threat-led penetration testing** (TLPT). A bank's failure can harm the whole financial system, so regulators want evidence that defenders can detect and respond, not just a list of patched bugs.

Tiny example. A central bank tells a large payment processor: within six months, start a test in which an independent intelligence provider describes who would attack you, and an independent red team then tries to reach your payment settlement system, while your SOC is not told.

**TIBER-EU** (Threat Intelligence-Based Ethical Red teaming) was developed by the European Central Bank (ECB) and the EU's national central banks, published in May 2018 and "updated in 2024 to ensure its full alignment" with the TLPT rules under **DORA**, the Digital Operational Resilience Act (Regulation (EU) 2022/2554), which requires financial entities identified by their authority to run TLPT at least every three years ([Article 26](https://publications.europa.eu/resource/cellar/0caf473a-85bd-11ed-9887-01aa75ed71a1.0006.03/DOC_1)). It has been adopted in over 20 countries. "The outcome is not a pass or fail": the aim is learning.

Five teams take part: the **blue team**, "whose prevention, detection and response capabilities are being tested without their foreknowledge"; the **threat intelligence provider**; the **red team testers**; the **control team**, the only people in the entity who know; and the authority's **TIBER cyber team**, which oversees the test and signs an **attestation** so other authorities can recognise it. Participants use code names for the tested entity.

**The rules that shape a TIBER-EU test**, from the 2025 framework document:

- **Scope**: the entity lists its **critical or important functions** (CIFs), the systems behind each, and at least one **flag** per system: an objective such as compromising the confidentiality, integrity or availability of that system.
- **Threat intelligence first**: a targeted report on the entity's attack surface and likely attackers, turned into scenarios.
- **At least 12 weeks of active testing**, every action logged "for the replay exercise".
- **Leg-ups**: when the red team is stuck it may be given access or information, approved by the control team and the authority, and logged. Directly providing access to flags or "disabling security controls should not be proposed as leg-ups".
- **If the blue team catches the test** or a real compromise appears, the control team proposes how to continue, or may suspend the test.
- **Closure**: red and blue reports, then a **replay** where both teams walk through the timeline together, then a **purple teaming** exercise, then a test summary, a remediation plan and the attestation.

**Animation: TIBER-EU and CBEST phases (weeks, indicative or maximum)**
1. TIBER-EU preparation (notification, initiation, scoping, procurement) lasts at most six months, shown as 26 weeks. Threat intelligence is indicatively 4 to 6 weeks, the red team test plan 2 to 3.
2. Active red team testing: at least 12 weeks, so that every attack phase can be executed and the flags reached.
3. Closure: reports, replay and purple teaming within 10 weeks, then summary and remediation plan within 8 more; with the authority's review the whole phase can exceed 18 weeks.
4. CBEST, the UK scheme, for comparison: initiation about 6 weeks, threat intelligence about 10, penetration testing about 14, closure about 4. The Bank of England says projects average 9 to 12 months overall.

**CBEST** has been part of the UK regulators' toolkit since 2014: the Bank of England, the Prudential Regulation Authority (PRA) and the Financial Conduct Authority (FCA). It has four phases (initiation, threat intelligence, penetration testing, closure) and a "golden thread" linking the testing to the threats against the firm's **important business services**. A **control group** of senior people "at the top of the security incident escalation chain" manages it, and the threat intelligence and penetration testing providers must be accredited (CREST, a professional body, is the accreditation and certification body). Since 2024 a complementary scheme, STAR-FS (Simulated Targeted Attack and Response for the Finance Sector), extends threat-led testing to more firms.

The 2025 CBEST thematic, drawn from 13 assessments, reads like a red team findings list: inconsistent configuration and patching, weak identity and access control including plaintext passwords, poorly tuned detection including for data exfiltration, weak segmentation, staff susceptible to social engineering, and help desks with "limited or no authentication of users".

> **key:** Regulated schemes formalise everything in this course: intelligence chooses the adversary, a small control team holds the secret and the stop button, flags define success, leg-ups are logged, every action is recorded, and the test ends in a replay and purple teaming rather than a pass mark.

**Quiz:** A TIBER-EU red team is stuck at the perimeter after six weeks. Which leg-up is acceptable under the framework?
A. Disabling the EDR on target servers
B. Giving the team direct access to the flag system
C. Ending the test with a pass
D. Giving the team a standard employee laptop and account, approved by the control team and the authority, and logged

*Answer:* D. Giving the team a standard employee laptop and account, approved by the control team and the authority, and logged. Leg-ups such as system or network access move a time-limited test forward and must be approved and logged. Handing over flags or disabling security controls is explicitly excluded, because it would stop the test measuring anything.

**Quiz:** Why does TIBER-EU say the outcome is 'not a pass or fail'?
A. Because the aim is to reveal strengths and weaknesses and drive learning, which a pass mark would discourage
B. Because results are secret
C. Because tests always fail
D. Because regulators cannot read reports

*Answer:* A. Because the aim is to reveal strengths and weaknesses and drive learning, which a pass mark would discourage. A pass/fail grade gives entities an incentive to narrow scope and hide weaknesses. Framing the test as learning, with replay, purple teaming and a remediation plan, rewards finding gaps.

## Lesson 17: Reporting, retesting and where to practise

The engagement is not finished when the operators log off. Its value arrives as changed defences, and that requires a report people can act on, a meeting where both sides learn, and a retest that proves the fixes.

Tiny example. "We obtained Domain Admin" is a headline. "At 10:02 on day 4 we read LSASS on SRV-SP01; Sysmon event 10 was recorded but no rule fired; here is the query that would have alerted; owner: detection engineering" is a finding someone can close.

**What a red team report contains:**

- **Executive summary**: objectives, whether flags were reached, and the two or three decisions leaders need to make (see the course *Security writing and communication*).
- **Attack narrative**: a timeline of every step, from operator logs, with ATT&CK technique IDs (CISA's advisories map each step this way).
- **Detection opportunities**: for each step, which data source could have seen it and whether anything did. AA23-059A's table of expected and actual reactions is the model.
- **Findings with root causes and fixes**: not "we kerberoasted", but "service accounts with weak passwords and RC4 allowed; no rule on ticket requests".
- **Leg-ups and limits**: what was given, what was out of scope, what more time would have achieved.

**Meetings.** Vest and Tubberville describe an **executive out-brief**, "a meeting with management to discuss the results of an engagement", held soon after execution, and a **technical out-brief** ("tech-on-tech"), a "bi-directional technical exchange" in which red and blue walk through the actions step by step. TIBER-EU calls the latter the replay.

**Animation: From finding to proven fix**
1. A finding starts with a step and its evidence, then a root cause and a gap type from lesson 12: visibility, logic, suppression, process or timeliness.
2. Every finding needs a named owner and a date. A report with 40 unowned findings changes nothing.
3. The fix depends on the gap: hardening (remove unconstrained delegation), a new log source (DC ticket auditing), or a rule.
4. Retest the same procedure. If it still fails, go back to the root cause: the diagnosis was wrong.
5. When it passes, the test joins the regression suite (atomics, Caldera or BAS) so the fix is proven again every month, not once.

**Careers and certifications.** Red teaming usually comes after pentesting experience. Certifications aimed at it include **OSEP** from OffSec (a security training company) (OffSec Experienced Penetration Tester, from the PEN-300 course on evading defences and advanced Active Directory attacks), the certification body GIAC's **GXPN** (Exploit Researcher and Advanced Penetration Tester), and Zero-Point Security's **Red Team Ops** course, which covers adversary simulation with Cobalt Strike using a licensed copy in its labs. Purple team and detection roles value the other half of this course: emulation plans, scoring and regression testing.

**Where to practise, legally.** Only in a lab you own or on platforms that invite you:

- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) with [Invoke-AtomicRedTeam](https://github.com/redcanaryco/invoke-atomicredteam): run tests in a lab VM with Sysmon and score your own detections.
- [Apache Caldera](https://github.com/apache/caldera): its Training plugin walks through every concept in lesson 10.
- [CTID's FIN6 intelligence summary](https://github.com/center-for-threat-informed-defense/adversary_emulation_library/blob/master/fin6/Intelligence_Summary.md) and [operations flow](https://github.com/center-for-threat-informed-defense/adversary_emulation_library/blob/master/fin6/Operations_Flow.md): see how public reporting becomes an ordered plan.
- [Blue Team Labs Online](https://blueteamlabs.online/) and [CyLab Security Academy](https://cylabacademy.org/) (a free programme from Carnegie Mellon University) for the defensive side.

> **key:** Measure a red or purple team by what it changes: findings with owners, fixes retested with the same procedure, and tests that keep running afterwards. Everything is done under written authorisation, inside agreed rules, with a way to stop in minutes.

**Quiz:** Which finding is most useful to a defender?
A. 'We achieved Domain Admin in four days'
B. 'At 10:02 on day 4 we read LSASS on SRV-SP01; Sysmon 10 was logged but no rule fired; suggested rule attached; owner detection engineering'
C. 'The network is insecure'
D. 'We used 12 tools'

*Answer:* B. 'At 10:02 on day 4 we read LSASS on SRV-SP01; Sysmon 10 was logged but no rule fired; suggested rule attached; owner detection engineering'. It names the step, the evidence, the gap type (detection logic), a proposed fix and an owner. The others describe the red team's success, not the defenders' next action.

**Quiz:** A retest of a fixed finding still fails. What should happen next?
A. Mark it fixed anyway, since work was done
B. Remove the test from the suite
C. Return to the root cause: the diagnosis or the fix was wrong
D. Blame the red team

*Answer:* C. Return to the root cause: the diagnosis or the fix was wrong. A failed retest means the gap is not where the team thought, for example a rule was written but the log source is not reaching the SIEM. Re-diagnosing is the point of retesting.

## Sources

- [CISA AA23-059A: CISA Red Team Shares Key Findings to Improve Monitoring and Hardening of Networks](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-059a)
- [CISA AA24-193A: CISA Red Team's Operations Against a Federal Civilian Executive Branch Organization](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-193a)
- [Mandiant (FireEye): Unauthorized Access of FireEye Red Team Tools (December 2020)](https://cloud.google.com/blog/topics/threat-intelligence/unauthorized-access-of-fireeye-red-team-tools)
- [FireEye Red Team Tool Countermeasures (GitHub, archived)](https://github.com/mandiant/red_team_tool_countermeasures)
- [Kevin Mandia, prepared statement to the Senate Intelligence Committee (Feb 2021)](https://www.intelligence.senate.gov/wp-content/uploads/2024/08/sites-default-files-documents-os-kmandia-022321.pdf)
- [MITRE Center for Threat-Informed Defense: Adversary Emulation Library](https://github.com/center-for-threat-informed-defense/adversary_emulation_library)
- [CTID: FIN6 adversary emulation plan](https://github.com/center-for-threat-informed-defense/adversary_emulation_library/tree/master/fin6)
- [MITRE ATT&CK: Adversary Emulation Plans](https://attack.mitre.org/resources/adversary-emulation-plans/)
- [Infosecurity Magazine: UK's NCA Leads Major Cobalt Strike Takedown (July 2024)](https://www.infosecurity-magazine.com/news/uks-nca-leads-major-cobalt-strike/)
- [MITRE ATT&CK: Proxy: Domain Fronting (T1090.004)](https://attack.mitre.org/techniques/T1090/004/)
- [Caldera documentation: Learning the terminology](https://caldera.readthedocs.io/en/latest/Learning-the-terminology.html)
- [Caldera documentation: Basic usage (agents and abilities)](https://caldera.readthedocs.io/en/latest/Basic-Usage.html)
- [MITRE: Caldera contributed to the Apache Incubator (May 2026)](https://caldera.mitre.org/)
- [Red Canary: Atomic Red Team](https://atomicredteam.io/)
- [Invoke-AtomicRedTeam wiki: Execute atomic tests (local)](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Execute-Atomic-Tests-%28Local%29)
- [SCYTHE: Purple Team Exercise Framework v4](https://github.com/scythe-io/purple-team-exercise-framework/blob/master/PTEFv4.md)
- [Vest and Tubberville: Red Team Guide definitions](https://redteam.guide/docs/definitions/)
- [Red Team Guide: Rules of Engagement template](https://redteam.guide/docs/Templates/roe_template/)
- [European Central Bank: TIBER-EU](https://www.ecb.europa.eu/paym/cyber-resilience/tiber-eu/html/index.en.html)
- [ECB: TIBER-EU Framework (2025)](https://www.ecb.europa.eu/pub/pdf/other/ecb.tiber_eu_framework_2025~b32eff9a10.en.pdf)
- [Bank of England: CBEST Threat Intelligence-Led Assessments implementation guide](https://www.bankofengland.co.uk/financial-stability/operational-resilience-of-the-financial-sector/cbest-threat-intelligence-led-assessments-implementation-guide)
- [Bank of England: 2025 CBEST thematic](https://www.bankofengland.co.uk/financial-stability/operational-resilience-of-the-financial-sector/2025-cbest-thematic)
- [Fortra: Cobalt Strike user guide, welcome](https://hstechdocs.helpsystems.com/manuals/cobaltstrike/current/userguide/content/topics/welcome_main.htm)
- [The Record: Malicious use of Cobalt Strike down 80% after crackdown (March 2025)](https://therecord.media/malicious-cobalt-strike-use-down)
