# Security operations: alert triage and investigation

The SOC analyst's daily work: triage alerts with four questions and enrich them. Investigate logins, endpoints, egress, cloud keys and ransomware precursors. Then escalate, write it up and automate safely.

Security · Core · 16 lessons · about 185 minutes · https://devdump.katkode.com/courses/soc-alert-triage

Why it matters: The day job of most entry roles: triaging alerts, enriching them, deciding true or false positive and escalating.

Prerequisites: [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md), [Python for security work: parsing, automating and calling APIs](https://devdump.katkode.com/courses/python-for-security.md), [Phishing, social engineering and email security](https://devdump.katkode.com/courses/phishing-email-security.md)

## What you will learn

- Explain how events, alerts and incidents differ, and how an alert moves from firing to a documented verdict
- Triage an alert with four questions, classify it as a true, false or benign true positive, and keep severity separate from priority
- Enrich alerts with asset, identity and intel context in Python, and spot the traps of shared IPs, CDNs, stale intel and geolocation
- Investigate impossible travel, MFA push storms, help desk MFA resets, process trees, data egress, cloud key misuse and ransomware precursors
- Pivot across data sources, build a UTC timeline and map it to MITRE ATT&CK, with inferences labelled as inferences
- Decide when to escalate, and write case notes and stakeholder updates that others can act on
- Choose what a SOAR playbook should automate and where a human must approve; judge SOC metrics, burnout risks and access ethics

## Lesson 1: What a SOC is, and what an analyst does all day

It is 09:02 on a Tuesday. A detection rule fires: *a laptop in Finance just ran `rundll32.exe` on a file in its Temp folder*. Somebody has to look at that alert and decide within minutes whether it is an attack. Then they either close it with a reason or raise the alarm. That person works in a **SOC** (security operations centre: the team, and often the room, that watches an organisation's security data around the clock and responds to what it finds).

The previous course built the systems that produce alerts: log pipelines, the SIEM and the rules themselves. A SIEM (security information and event management system) stores logs and runs detection rules over them. This course is about the person who receives those alerts. Their work is the day job of many entry-level security roles.

People constantly mix up three words, so we fix their meaning now. We use the definitions in NIST SP 800-61r3. NIST is the US National Institute of Standards and Technology. SP 800-61 (Special Publication 800-61) is its incident response guide. Revision 3 was published in April 2025.

- An **event** is "any observable occurrence" involving computing assets: a login attempt, a software update, a web request.
- An **adverse event** is an event "associated with a negative consequence". Many adverse events need more analysis before anyone knows what they mean.
- An **incident** is an occurrence that "actually or imminently jeopardizes" the confidentiality, integrity or availability of information or systems. An occurrence that violates security policy is also an incident.

An **alert** sits between them. An alert is a rule's way of saying *a human should look at this event*. The UK National Cyber Security Centre (NCSC) says it bluntly in its SOC guidance: "Not every alert will be an incident."

A SOC is more than people who stare at a queue. The NCSC lists the common functions:

- **Threat intelligence**: what attackers are doing now, including IOCs (indicators of compromise: hashes, IP addresses, domains that mark known attacker activity).
- **Threat hunting**: a proactive search for attackers that no rule caught.
- **Content development**: turning intelligence into detection rules.
- **Engineering**: keeping the tools running and the logs flowing ("plumbing").
- **Incident response or handling**: investigating events to decide whether they are incidents.
- **Incident management**: running a confirmed incident, from communications to technical containment.

Most SOCs split the triage work into levels. Sathya Chandran Sundaramurthy and colleagues at Kansas State University did a six-month anthropological study of a corporate SOC. They presented it at SOUPS 2015 (the Symposium on Usable Privacy and Security). In the SOC they studied, the roles were:

- **Level 1 (L1)** analysts were "the first line of defense". They watched the SIEM console in 10-hour shifts.
- **Level 2 (L2)** analysts mentored the L1 analysts and produced metrics.
- A separate **incident management** team took the cases that L1 escalated, for in-depth analysis.

Many SOCs call these levels Tier 1, Tier 2 and Tier 3. The names and boundaries vary from company to company. Many smaller teams have no tiers at all.

The NCSC warns against pigeonholing, which means keeping analysts on one narrow task. Pigeonholing "often leads to issues, like triage fatigue, poor job satisfaction and therefore poor security". The NCSC recommends that analysts rotate through intelligence, rule writing and incident handling.

**Animation: Where an alert goes inside a SOC**
1. Endpoints, servers, identity providers and cloud accounts send logs. EDR (endpoint detection and response) agents and the SIEM run rules over them.
2. A rule matches and an alert lands in the shared queue with a severity, the matching event and whatever context the rule could attach.
3. A Tier 1 analyst picks it up and triages: is this real, is it expected, how bad could it be? Most alerts end here, closed with a verdict and a note.
4. If triage cannot rule out an attack, the case goes to Tier 2 for deeper investigation, and from there to incident response if it meets the incident criteria.
5. Every verdict feeds back to the content team: a rule that keeps producing false positives gets tuned. This loop is what keeps the queue workable.

**Shifts and handover.** Attacks do not stop outside office hours, but people must. The NCSC notes that a 24/7 SOC "will require significantly more staff" than a 9 to 5 operation with out-of-hours on-call. For high-priority alerts out of hours, the NCSC suggests two routes:

- Send them to an existing 24/7 IT team for first triage.
- Send them straight to an on-call analyst.

Whatever the model, every shift change is a moment when work can get lost.

A good **handover** answers four questions for the next shift:

1. What is still open?
2. What is each case waiting on, and since when?
3. What is the next step, and what is its deadline?
4. What has changed in the environment? Examples are a log source that went silent, a new rule or a planned change window.

The script below prints such a handover note from case records.

```
# SYNTHETIC open cases at the end of a night shift
cases = [
    {"id": "C-311", "title": "Impossible travel: ana.silva",
     "status": "waiting", "waiting_on": "user reply (phoned 05:40)",
     "next": "if no reply by 09:00, revoke sessions"},
    {"id": "C-305", "title": "Encoded PowerShell on WEB-PROD-01",
     "status": "escalated", "waiting_on": "IR on-call (paged 04:10)",
     "next": "host isolated 04:05; IR owns it now"},
    {"id": "C-313", "title": "Proxy log source silent since 02:00",
     "status": "open", "waiting_on": "platform team ticket P-88",
     "next": "web alerts are blind until fixed"},
]

def handover(cases, shift="night 2026-11-12/13"):
    lines = [f"HANDOVER {shift}"]
    for c in sorted(cases, key=lambda c: c["status"] != "escalated"):
        lines.append(f"- {c['id']} [{c['status']}] {c['title']}")
        lines.append(f"    waiting on: {c['waiting_on']}")
        lines.append(f"    next step:  {c['next']}")
    return "\n".join(lines)

print(handover(cases))
```
*handover.py: lists escalated cases first, then each case's blocker and next step. All data is synthetic.*

```
HANDOVER night 2026-11-12/13
- C-305 [escalated] Encoded PowerShell on WEB-PROD-01
    waiting on: IR on-call (paged 04:10)
    next step:  host isolated 04:05; IR owns it now
- C-311 [waiting] Impossible travel: ana.silva
    waiting on: user reply (phoned 05:40)
    next step:  if no reply by 09:00, revoke sessions
- C-313 [open] Proxy log source silent since 02:00
    waiting on: platform team ticket P-88
    next step:  web alerts are blind until fixed
```
*Output. Note C-313: a broken log source is a handover item. Every rule that reads that source is silently blind.*

> **key:** An alert is a question, not an answer. The analyst answers the question with evidence. They record the answer so someone else can check it. Then they feed what they learned back into the rules.

**Quiz:** A rule fires because a user typed the wrong password three times. Using the NIST definitions, what is this alert so far?
A. An event that may be an adverse event; triage decides whether anything jeopardised systems or data
B. An incident, because a security rule fired
C. A false positive, because wrong passwords are normal
D. Nothing worth recording

*Answer:* A. An event that may be an adverse event; triage decides whether anything jeopardised systems or data. Failed logins are events. Triage decides whether they are adverse, and whether they add up to an incident (for example, a password-guessing attack that succeeded). If you call the alert an incident or a false positive before you look, you skip the work.

**Quiz:** Which handover note is most useful to the next shift?
A. "Quiet night, a few alerts, all handled"
B. A list of every alert ID closed during the shift
C. "C-311: waiting on user reply since 05:40; if none by 09:00, revoke sessions. Proxy logs silent since 02:00, ticket P-88"
D. "Ask me if anything comes up"

*Answer:* C. "C-311: waiting on user reply since 05:40; if none by 09:00, revoke sessions. Proxy logs silent since 02:00, ticket P-88". The next shift needs four things. They need the open items and what blocks each one. They need the next step with a deadline, and any change in the environment, such as a dead log source. A list of closed IDs or a vague summary gives them nothing to act on. Also, the author may be asleep.

## Lesson 2: The alert lifecycle, and why the queue is not first come, first served

Every alert goes through the same life, whatever the tool:

1. **Fire**: a rule matches and creates the alert. The alert often opens a ticket automatically as well (NIST SP 800-61r3 suggests considering exactly that).
2. **Triage**: a quick, structured first look. Is it real, is it expected, how bad could it be?
3. **Investigate**: if triage cannot close the alert, gather more evidence across data sources.
4. **Escalate or close**: hand the alert to incident response, or close it with a verdict.
5. **Document**: at every step, write what you saw, what you did and why.

Case management tools (the ticketing systems that SOCs use) model this life as states. The rules for moves between states are worth enforcing in code. Everyone is tempted by one shortcut: to close a case without saying why. That shortcut is the one that hides attacks.

```
ALLOWED = {
    "new":           {"triage"},
    "triage":        {"investigating", "closed"},
    "investigating": {"escalated", "closed"},
    "escalated":     {"closed"},
    "closed":        set(),
}
VERDICTS = {"true_positive", "benign_true_positive",
            "false_positive", "undetermined"}

def move(case, to, note="", verdict=None):
    if to not in ALLOWED[case["state"]]:
        raise ValueError(f"{case['state']} cannot go to {to}")
    if not note.strip():
        raise ValueError("every move needs a note: what you saw and did")
    if to == "closed" and verdict not in VERDICTS:
        raise ValueError("closing needs a verdict")
    case["history"].append((case["state"], to, note))
    case["state"], case["verdict"] = to, verdict
    return case

case = {"id": "A-1009", "state": "new", "verdict": None, "history": []}
move(case, "triage", "picked up 09:02 UTC")
try:
    move(case, "closed", "looks fine")          # no verdict
except ValueError as e:
    print("refused:", e)
move(case, "closed", "dest IP is our CDN; rule lacks CDN allow list",
     verdict="false_positive")
print(case["state"], case["verdict"], len(case["history"]), "moves")
```
*lifecycle.py: a tiny case state machine. Every move needs a note, and closing needs a verdict.*

```
refused: closing needs a verdict
closed false_positive 2 moves
```
*Output: the tool refuses the lazy close. The second close records why the alert was wrong.*

The NCSC asks SOCs to record the actions taken during triage. Then periodic quality reviews can check "that alerts (false positive or not) aren't being dismissed without good reason". The note also helps the rule get better. The note "dest IP is our CDN; rule lacks CDN allow list" tells the content team exactly what to fix.

Now the queue. Alerts arrive unevenly. A noisy rule, a misconfigured scanner or a real campaign can add hundreds in an hour. NIST SP 800-61r3 is direct about what this means for the order of work: "Because of resource limitations, incidents should not be handled on a first-come, first-served basis." The same is true of alerts. The figure shows a synthetic morning in a small SOC.

**Animation: One morning's alert queue by severity (synthetic)**
1. 08:00, start of shift after handover: 39 open alerts, mostly low and informational. Two highs are waiting.
2. 10:00: a misconfigured vulnerability scanner trips a port-scan rule over and over. Low alerts jump to 94. Working the queue oldest first would bury the three highs under scanner noise.
3. Same moment, worked by priority: the three highs are triaged first (two closed, one escalated), mediums next. Lows wait, which is acceptable only because someone is looking at why they spiked.
4. 12:00: one analyst traced the spike to the scanner, the rule now excludes the scanner's address for its scheduled window, and the 80 duplicates were closed together under one note. The queue is workable again.

**Predict:** At 10:00 the queue holds 94 low alerts from one port-scan rule. It also holds 3 high alerts from three different rules. You have one hour. What do you do first, and what do you do second?

*Answer:* First, triage the three highs by priority (the next lessons show how to rank them). Second, spend a few minutes on the *spike itself*. 94 alerts from one rule in two hours is a signal. Either something is scanning your network, or something changed (a new scanner, a broken parser). Find out which, and fix the cause. Then close the duplicates together with one note.

The worst option is to click through 94 alerts one by one. That option is slow and mind-numbing. Also, the one real alert hidden among them gets the same three seconds as the rest.

> **warn:** An allow list entry for the scanner fixes the noise but creates a blind spot. An attacker on that address is now invisible to the rule. The NCSC says allow lists must be "strongly object/time bounded" (one address, its scheduled window, an expiry date). The goal is "to minimise the risk of perpetual allow listing and the evasion of monitoring".

**Quiz:** An analyst tries to close a case with the note "looks fine" and no verdict. Why should the case tool refuse?
A. Because closed cases cannot be reopened
B. Because without a verdict and a reason, nobody can review the decision or tune the rule, and real attacks dismissed this way are never found
C. Because every alert must be escalated to Tier 2 before closing
D. Because notes must be at least 100 characters

*Answer:* B. Because without a verdict and a reason, nobody can review the decision or tune the rule, and real attacks dismissed this way are never found. Quality review and rule tuning depend on the verdict and the evidence-based reason. Nobody can check "looks fine". That is exactly how alerts get "dismissed without good reason".

**Quiz:** Why does NIST advise against first-come, first-served handling?
A. Because older alerts are usually false positives
B. Because analysts work faster on new alerts
C. Because resources are limited and the order of work should follow risk: asset criticality, impact, how far the attack has progressed
D. Because SIEMs sort alerts randomly

*Answer:* C. Because resources are limited and the order of work should follow risk: asset criticality, impact, how far the attack has progressed. If you order work by arrival time, the noisiest source decides what gets attention. NIST lists risk evaluation factors as the basis for triage and prioritisation. Examples are asset criticality, functional and data impact, stage of observed activity and recoverability.

## Lesson 3: The four triage questions, and the decision flow they make

Triage (from the French *trier*, to sort) comes from emergency medicine. There it means sorting patients by urgency when there are more patients than doctors. In a SOC, triage means a short, structured first look. The look ends in one of three outcomes: close the alert, keep investigating, or escalate now. The NCSC says triage depends on context: "Without a contextual grasp of the system, alerts will be difficult to triage."

Four questions, asked in order, do most of the work:

1. **What fired?** Read the rule, not only its name. What exactly does it match, and what does it *not* see?
2. **Is the data right?** Did the parser read the event correctly? Is the timestamp in the right zone? Is the sensor healthy? Is this a duplicate or a test?
3. **Is it expected?** Is there a change ticket, a known admin task, a scheduled scan or a penetration test? Does the user's job explain it?
4. **What is the blast radius?** If this is real, what can the account, host or key reach? That reach is the blast radius. Is anything already happening?

Here is a synthetic alert. Before you read further, try the four questions on it yourself. Like every sample in this course, the alert is invented. Its IP addresses come from ranges that [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737.txt) reserves for documentation.

```
{
  "alert_id": "A-2041",
  "rule": "Privileged role granted in identity provider",
  "rule_logic": "role in (super_admin, org_admin) AND action = grant",
  "severity": "medium",
  "time_utc": "2026-11-13T13:58:12Z",
  "actor": "helpdesk.ops3",
  "target_user": "raj.patel",
  "role": "super_admin",
  "source_ip": "198.51.100.71",
  "raw_event_id": "evt-77f1c0"
}
```
*A-2041 (synthetic).*

Here is the walk-through:

- **What fired?** Someone granted `super_admin`, the highest role in the identity provider. An identity provider (IdP) is the service that checks who you are and issues sign-in sessions, such as Okta or Microsoft Entra ID. The rule logs grants of the two top roles only. It would not see a smaller role that can still reset passwords.
- **Is the data right?** Find the raw event `evt-77f1c0` in the IdP's own log. Does it show the same actor, target and time? Rules sometimes mis-map fields.
- **Is it expected?** Look for an approved change ticket. In most organisations, it is unusual for help desk staff to grant super admin. An approved, time-limited request from the identity team would be expected.
- **Blast radius?** A super admin can reset anyone's MFA (multi-factor authentication: a second proof such as a phone prompt or security key). They can also add identity providers and change policies. If this grant is malicious, it is a whole-company problem. So this alert outranks its "medium" label.

**Animation: The triage decision flow, applied to A-2041**
1. Start at the top: read what the rule matched. Here it matched a super_admin grant, a real event type the rule was built for. No sign the rule matched the wrong thing.
2. If the rule had matched something it should not (wrong field, bad pattern), stop: close as false positive, incorrect logic, and send the rule back for tuning.
3. Is the data right? The raw IdP event agrees with the alert: same actor, target, role, time. Had the log been malformed or duplicated, the fix is the data source, not the user.
4. Is it expected? Branch one: change ticket CHG-204 asks for exactly this grant, approved by the identity team lead, expiring tonight. That is a benign true positive: real, but expected. Record the ticket and close.
5. Branch two: no ticket, and the help desk account did it four minutes after an MFA reset for raj.patel. Not expected, so on to blast radius.
6. Super admin over the whole IdP: the radius is the entire company. Escalate now and say why. Lesson 7 shows the real attacks this pattern comes from.

> **warn:** "Expected" needs evidence: a ticket, a calendar entry, or a confirmation through a channel the attacker does not control. "The user is an admin, admins do this" is a guess. Attackers who steal admin accounts do exactly what admins do.

Two habits make the four questions fast:

- **Read the raw event**, not only the alert summary. The summary is the rule author's interpretation. The raw event is the evidence.
- **Time-box the first look** (give it a fixed time limit). Triage should take minutes. Sometimes you cannot answer the questions quickly. That fact is itself the answer: move the alert to investigation, and say what is still unknown. Do not leave the alert half-read in the queue.

**Predict:** Alert: "PowerShell downloaded a file" on WEB-PROD-01 at 02:00 UTC. The deployment calendar shows a release at 02:00 by the web team's pipeline account. The download URL is the company's own artifact server. Which question has the strongest answer, and what is your verdict?

*Answer:* Question 3, *is it expected?*, has a documented yes. The pipeline account ran a scheduled release that pulled from the company's artifact server. Suppose the raw event confirms that the account, URL and time match the release. Then this alert is a **benign true positive**: the rule correctly saw PowerShell downloading, and the download was legitimate. Record the release ID in the note.

If the account, URL or time did *not* match the release, the same alert would deserve a much closer look. Attackers like to hide inside release windows.

**Quiz:** An alert says "login from new country" for a user. The raw event shows that the country field is empty, and the SIEM's geolocation lookup defaulted to the first entry in its table. Which question caught this, and what is the right action?
A. Question 1; tune the rule to ignore that user
B. Question 3; ask the user whether they travelled
C. Question 4; escalate because geolocation failures can hide attacks
D. Question 2, the data is wrong; fix the enrichment or parser and note that the rule fired on bad data

*Answer:* D. Question 2, the data is wrong; fix the enrichment or parser and note that the rule fired on bad data. The data is wrong, so nothing has shown that the user's behaviour is unusual at all. Microsoft Sentinel even has a separate closing reason for this case: false positive due to incorrect data. The fix belongs to the pipeline. The note tells the engineers what broke.

**Quiz:** Why should the blast radius question sometimes raise an alert above the severity its rule assigned?
A. Because severity labels are always wrong
B. Because escalating more alerts improves metrics
C. Because the rule author set severity for the rule in general, while blast radius depends on this specific account, host or key and what it can reach
D. Because medium alerts are never investigated

*Answer:* C. Because the rule author set severity for the rule in general, while blast radius depends on this specific account, host or key and what it can reach. A rule's severity is a default. The author wrote it before anyone knew which account would trigger the rule. A super admin, a domain controller or a production cloud key has a far bigger blast radius than a test account. So the same rule can deserve very different urgency.

## Lesson 4: Verdicts, severity and priority: true, false and benign positives

When an alert closes, it gets a **verdict**. The verdict words follow one pattern. *Positive* means the rule fired. *True* or *false* says whether the rule was right to fire.

- **True positive (TP)**: the rule fired, and the activity is malicious or a real policy violation.
- **False positive (FP)**: the rule fired, but it should not have. Its logic matched the wrong thing, or the data was wrong.
- **Benign true positive (BTP)**: the rule fired correctly on what it was built to see, but the activity was legitimate. Examples are an admin's planned change, a penetration test or a backup job.
- **False negative (FN)**: an attack with no alert. It never appears in the queue, which is why hunting exists.

Tools spell these verdicts differently. Microsoft Sentinel offers *True Positive: suspicious activity*, *Benign Positive: suspicious but expected*, *False Positive: incorrect alert logic*, *False Positive: incorrect data* and *Undetermined*. Microsoft Defender XDR calls the benign case *Informational, expected activity*. Defender XDR suggests this verdict for security tests, red team activity and expected unusual behaviour.

You met these outcomes, and precision, in the logging course, from the rule author's side. Here they are the analyst's closing verdict. The difference between FP and BTP matters because they need different fixes. A false positive means the **rule** is wrong and should be tuned. A benign true positive means the rule is right. The fix, if any, is **context**: an exception for that job, a tag for that account, or a change ticket the rule can check.

Some teams lump both verdicts under "false positive". Then good rules look broken, and teams delete detections that were working.

The heatmap counts a synthetic month of closed alerts by rule and verdict. Read each column as one rule's track record.

**Animation: One month of verdicts per rule (synthetic counts)**
1. Each column is a rule, each row a verdict. Totals: 60, 50, 5, 10 and 40 alerts. Precision, the share that were real, is the TP row divided by the column total.
2. Outbound to bad IP: 39 of 40 were false positives. That pattern (stale intel, shared CDN addresses, lesson 5) says fix the rule or its feed, not the analysts.
3. Impossible travel: 40 benign true positives, mostly VPN users. The rule sees what it should; it lacks context about the VPN. Precision 3 of 60, or 5 percent.
4. Shadow copies deleted: only 5 alerts, 3 real. Rare and usually real: an alert that should jump the queue every time it fires.

**A real case of alerts not acted on: Target, 2013.** Attackers used credentials stolen from an HVAC (heating, ventilation and air conditioning) contractor, Fazio Mechanical, to enter Target's network. Then they installed memory-scraping malware on point-of-sale terminals.

A US Senate Commerce Committee staff report (2014) drew on Bloomberg Businessweek reporting. The report says Target's FireEye malware detection system "triggered urgent alerts with each installation of the data exfiltration malware". It also says Target's Symantec antivirus flagged the same server around November 28. The security team "neither reacted to the alarms nor allowed the FireEye software to automatically delete the malware". Data flowed out for about two weeks. Target learned of the breach when the US Department of Justice notified it on December 12.

The report's explanation is the lesson for triage. The FireEye alert carried the generic name "malware.binary". The report says "it is possible that Target staff could have viewed this alert as a false positive if the system was frequently alarming". Two things went wrong at once. A noisy alert stream had trained people to dismiss alerts. A rule with a vague name gave no reason to stop and look.

Better triage would have asked question 4: this is a payment network server. It would also have noticed that a second, independent product flagged the same server. The NCSC makes the same point in general terms. Real attacks often trigger multiple detections, so alerts that agree with each other deserve more weight.

Now **severity versus priority**:

- **Severity**: how bad it would be *if* the alert is a true positive. The rule author sets it ahead of time.
- **Priority**: what to work on *now*. Priority combines severity with this alert's context: how critical the asset is, how often this rule is right, how far the attack seems to have got.

NIST SP 800-61r3 lists example "risk evaluation factors" for prioritising. They are asset criticality, functional impact, data impact, stage of observed activity, threat actor characterisation and recoverability. NIST also says the set "can range from simple to incredibly complex". The function below is a deliberately simple, illustrative way to combine some of these ideas into a number. It uses three of them (impact through the rule's severity, asset criticality and stage), plus the rule's track record. The function is not a standard, and real SOCs tune their own.

```
SEVERITY = {"low": 1, "medium": 2, "high": 3, "critical": 4}
ASSET = {"low": 1, "medium": 2, "high": 3}
LATE_STAGE = {"exfiltration", "impact"}   # harm may already be happening

def priority(a):
    """Illustrative only: one way to fold NIST's risk factors
    (asset criticality, impact, stage, confidence) into a number."""
    score = SEVERITY[a["severity"]] * ASSET[a["asset"]]
    score *= a["precision"]            # share of past alerts that were real
    if a["stage"] in LATE_STAGE:
        score += 6
    return round(score, 2)

# SYNTHETIC queue in arrival order
queue = [
    {"id": "A1", "rule": "Impossible travel", "severity": "high",
     "asset": "low", "precision": 0.05, "stage": "initial-access"},
    {"id": "A2", "rule": "AV quarantined file", "severity": "medium",
     "asset": "medium", "precision": 0.10, "stage": "execution"},
    {"id": "A3", "rule": "Shadow copies deleted", "severity": "high",
     "asset": "high", "precision": 0.60, "stage": "impact"},
    {"id": "A4", "rule": "New admin on IdP", "severity": "medium",
     "asset": "high", "precision": 0.40, "stage": "persistence"},
]
for a in sorted(queue, key=priority, reverse=True):
    print(a["id"], a["rule"], priority(a))
```
*priority.py: multiplies severity, asset criticality and the rule's historical precision, then adds a bump for late-stage activity. The precisions match the heatmap.*

```
A3 Shadow copies deleted 11.4
A4 New admin on IdP 2.4
A2 AV quarantined file 0.4
A1 Impossible travel 0.15
```
*Output. A1 arrived first and carries "high" severity. But it is on a low-value account with a 5 percent track record, so it goes last.*

> **warn:** If you use a rule's historical precision in priority, there is a trap. A rule that is usually wrong will sink to the bottom forever, including the one time it is right. Precision should make you fix the rule, not ignore it. Target's "malware.binary" alerts are the cautionary tale.

**Quiz:** A rule detects `vssadmin delete shadows`. It fires because the backup product deletes old shadow copies every night at 01:00, exactly as configured. What is the verdict, and what is the fix?
A. False positive; delete the rule
B. True positive; escalate to incident response
C. Benign true positive; record the backup schedule and add a narrow, documented exception for that product's signed process at that time
D. Undetermined; leave it open

*Answer:* C. Benign true positive; record the backup schedule and add a narrow, documented exception for that product's signed process at that time. The rule saw exactly what it was built to see, so the verdict is not false positive. The activity is legitimate, so it is not an attack. The fix is context: a narrow exception tied to the backup product. Do not delete a rule that catches ransomware precursors.

**Quiz:** Two alerts arrive at once. Alert X: severity critical, on a test VM that holds no data, from a rule that is right 2 percent of the time. Alert Y: severity medium, on the payroll database server, from a rule that is right 40 percent of the time. Which should you normally work first, and why?
A. Y, because priority weighs severity against asset criticality and the rule's track record, and Y wins on both
B. X, because critical always beats medium
C. Whichever arrived first
D. Neither until both rules are tuned

*Answer:* A. Y, because priority weighs severity against asset criticality and the rule's track record, and Y wins on both. Severity is only one input. Y sits on one of the most critical assets, and its rule is right far more often. That is the point of keeping severity (bad if true) separate from priority (what to do now).

## Lesson 5: Enrichment: asset, identity and intel context, and where it lies

In Python for security, you enriched an indicator by asking an outside API about it. But most of what an analyst needs lives *inside* the organisation. **Enrichment** means adding that context to an alert before or during triage. With enrichment, you can answer the four questions in seconds:

- **Asset inventory**: What is this host? Who owns it? How critical is it? Teams often keep this data in a CMDB (configuration management database: the register of IT assets and how they relate).
- **Identity context**: Who is this user, and which department are they in? Who is their manager? Are they an admin? Where do they normally sign in from?
- **Threat intelligence reputation**: Has anyone reported this IP, domain or hash as malicious, and when?
- **Geolocation**: roughly where an IP address is registered or observed.
- **Past alerts**: Was this host, user or indicator in the queue before? What was the verdict?

NIST SP 800-61r3 recommends exactly this practice. It says to integrate threat intelligence "and other contextual information (e.g., asset inventories)" into analysis "to improve detection accuracy".

```
# assets.csv (SYNTHETIC)
hostname,ip,owner,role,criticality
FIN-LT-042,10.20.4.42,ana.silva,laptop,medium
FILE-SRV-02,10.10.1.12,it-ops,file server,high
WEB-PROD-01,10.10.2.5,web-team,public web,high

# identities.json (SYNTHETIC)
{"ana.silva": {"dept": "Finance", "manager": "lee.wong",
               "admin": false, "usual_countries": ["GB"]},
 "raj.patel": {"dept": "Engineering", "manager": "kim.osei",
               "admin": true, "usual_countries": ["GB", "IN"]}}

# intel.json (SYNTHETIC)
{"203.0.113.50": {"verdict": "malicious", "source": "feed-A",
                  "last_seen": "2026-01-03"},
 "198.51.100.23": {"verdict": "benign", "source": "feed-B",
                   "last_seen": "2026-11-12", "note": "CDN edge"}}
```
*Three context sources, in the formats you usually get them: a CSV export, a JSON dump from the directory and a JSON intel cache.*

```
import csv, json
from datetime import date

def load(assets_csv, ids_json, intel_json):
    with open(assets_csv, newline="") as f:
        assets = {row["ip"]: row for row in csv.DictReader(f)}
    with open(ids_json) as f:
        ids = json.load(f)
    with open(intel_json) as f:
        intel = json.load(f)
    return assets, ids, intel

def enrich(alert, assets, ids, intel, today):
    out = dict(alert)              # never mutate the original
    asset = assets.get(alert["src_ip"])
    out["asset"] = asset or "UNKNOWN ASSET: ask why"
    person = ids.get(alert["user"])
    out["identity"] = person or "UNKNOWN USER: ask why"
    hit = intel.get(alert["dest_ip"])
    if hit:
        age = (today - date.fromisoformat(hit["last_seen"])).days
        out["intel"] = {**hit, "age_days": age,
                        "stale": age > 30}
    else:
        out["intel"] = "no record (not the same as clean)"
    tags = []
    if asset and asset["criticality"] == "high":
        tags.append("crown-jewel")
    if person and person["admin"]:
        tags.append("privileged-user")
    if hit and hit["verdict"] == "malicious" and age > 30:
        tags.append("stale-intel: re-check")
    out["tags"] = tags
    return out

if __name__ == "__main__":
    a, i, t = load("assets.csv", "identities.json", "intel.json")
    alert = {"id": "A-1009", "rule": "Outbound to known-bad IP",
             "src_ip": "10.10.1.12", "user": "raj.patel",
             "dest_ip": "203.0.113.50"}
    print(json.dumps(enrich(alert, a, i, t, date(2026, 11, 13)),
                     indent=1))
```
*enrich.py adds asset, identity and intel context to one alert. It flags data that is missing or stale instead of hiding it.*

**Animation: Enriching alert A-1009 step by step**
1. Copy the alert first. Enrichment adds fields; it never edits the original evidence.
2. The source IP is in the inventory: FILE-SRV-02, a high-criticality file server owned by it-ops. Had it been missing, the alert would say so, because an unknown device is a finding in itself.
3. The user is in the directory and is an admin. Same rule: a user the directory does not know gets an explicit UNKNOWN, not silence.
4. The destination IP is in the intel cache as malicious, but the record was last seen on 2026-01-03, 314 days before this alert.
5. Tags summarise what a human must weigh: a crown-jewel server, a privileged user, and intel too old to trust without re-checking.

Every enrichment source can mislead. Here are the four classic traps:

- **Shared IP addresses.** Mobile carriers and many ISPs put thousands of customers behind one public IPv4 address (carrier-grade NAT). RFC 6269 is the IETF's survey of address sharing. It warns that "IP blocking for abuse/spam will cause collateral damage", and that traceability of abuse suffers. So an IP's bad reputation may belong to a different customer.
- **CDN addresses.** A CDN (content delivery network: a provider whose edge servers serve many websites from shared addresses) puts unrelated sites on the same IPs. One malicious site on a CDN can give a bad reputation to an IP that also serves your payroll SaaS. SaaS (software as a service) is an application the vendor runs and you use over the web. Shared CDN addresses are the most likely story behind the 39 false positives in the "Outbound to bad IP" column of the previous lesson.

- **Reputation lag.** Intel describes the past. People rent, abandon and re-use infrastructure. So last year's malicious IP may be a clean cloud host today. And today's attacker IP may not be in any feed yet. "No record" is not the same as clean.
- **Geolocation is approximate.** MaxMind is a major IP geolocation vendor. It estimates country-level accuracy at 99.8 percent, but city-level accuracy (within 50 km) at about 66 percent, for US addresses. MaxMind also notes that for a VPN user, it locates the VPN server, not the person. Attackers know this weakness.

  The SolarWinds intrusion was a 2020 espionage campaign that lesson 7 tells in full. In that intrusion, Mandiant (then FireEye) found that the attackers "primarily used only IP addresses originating from the same country as the victim". The attackers used rented virtual private servers. So a country check saw nothing odd.

> **key:** Enrichment answers "what is this thing?", not "is this bad?". Treat every enriched field as a claim with a source and an age. Show unknowns explicitly. Never let a single reputation score close or escalate an alert by itself.

**Quiz:** Enrichment says the source IP of a failed-login burst is "malicious (feed-A, last seen 2 years ago)". The IP geolocates to a mobile carrier. What is the soundest reading?
A. Confirmed attacker; block the IP everywhere
B. Weak evidence: the intel is old and many subscribers share carrier IPs, so judge the alert on the login pattern itself
C. Definitely benign, because carrier IPs are always legitimate users
D. Ignore the alert, since enrichment disagrees with itself

*Answer:* B. Weak evidence: the intel is old and many subscribers share carrier IPs, so judge the alert on the login pattern itself. Both enrichment facts are weak. The reputation is stale, and many unrelated customers share the address. Blocking the IP could cut off your own mobile users (collateral damage, in RFC 6269's words). The behaviour in the logs is better evidence than the label.

## Lesson 6: Suspicious logins: impossible travel and MFA push spam

Many intrusions start with a login, not an exploit. The Uber intrusion began with valid credentials. So did every Snowflake intrusion that Mandiant investigated (lesson 10). MGM's breach reportedly began with a help desk call that handed some credentials over. The evidence lives in the IdP's **sign-in log**. The log has one record per attempt, with the user, time, source IP, device, app, whether MFA was asked for, and the result.

**Impossible travel** is the classic identity alert. Microsoft's documentation for Defender for Cloud Apps describes it as "two user activities ... originating from geographically distant locations within a time period shorter than the time it would have taken the user to travel from the first location to the second, indicating that a different user is using the same credentials." The check itself is simple arithmetic. Take the distance between the two geolocated points, and divide it by the time between the sign-ins.

$$
d = 2r \arcsin\sqrt{\sin^2\frac{\varphi_2-\varphi_1}{2} + \cos\varphi_1\cos\varphi_2\sin^2\frac{\lambda_2-\lambda_1}{2}}, \qquad v = \frac{d}{t_2 - t_1}
$$
*The haversine formula gives the great-circle distance between two points on a sphere of radius r (6371 km for Earth). The points have latitudes phi and longitudes lambda. The implied speed v is the distance divided by the time.*

```
from math import radians, sin, cos, asin, sqrt
from datetime import datetime

def km_between(lat1, lon1, lat2, lon2):
    # haversine: great-circle distance on a sphere of radius 6371 km
    p1, p2 = radians(lat1), radians(lat2)
    dp, dl = p2 - p1, radians(lon2 - lon1)
    h = sin(dp / 2) ** 2 + cos(p1) * cos(p2) * sin(dl / 2) ** 2
    return 2 * 6371 * asin(sqrt(h))

def implied_speed(a, b):
    km = km_between(a["lat"], a["lon"], b["lat"], b["lon"])
    t1 = datetime.fromisoformat(a["time"])
    t2 = datetime.fromisoformat(b["time"])
    hours = abs((t2 - t1).total_seconds()) / 3600
    return km, hours, km / hours if hours else float("inf")

# SYNTHETIC sign-ins for one user (locations come from IP geolocation)
london = {"time": "2026-11-13T08:02:00+00:00", "lat": 51.507, "lon": -0.128}
singapore = {"time": "2026-11-13T08:49:00+00:00", "lat": 1.352, "lon": 103.820}
km, h, kmh = implied_speed(london, singapore)
print(f"{km:.0f} km in {h:.2f} h = {kmh:.0f} km/h")
MAX_KMH = 1000  # tunable threshold, set above airliner speeds
print("impossible travel" if kmh > MAX_KMH else "plausible")
```
*travel.py computes the implied speed between two sign-ins. The coordinates come from IP geolocation, so they inherit its errors (lesson 5).*

```
10848 km in 0.78 h = 13848 km/h
impossible travel
```
*Output: London at 08:02 UTC, then Singapore 47 minutes later. Nobody flies at 13,848 km/h.*

The arithmetic is never the hard part. The hard part is that *impossible travel* is often perfectly possible for a packet. A corporate VPN can exit in another country. A phone can be on mobile data while the laptop is on office Wi-Fi. Other examples are a cloud proxy and a browser privacy relay.

Microsoft's detection tries to ignore "obvious false positives", such as VPNs and locations that other users in the organisation use regularly. The detection needs an initial learning period of seven days for each new user. Even so, expect many benign true positives (lesson 4's heatmap: 40 of 60).

Triage the alert with questions that the formula cannot answer:

- Did *both* sign-ins pass MFA, and with which method?
- Is either IP a known VPN, proxy or cloud egress for the company?
- Did the sign-ins use the same device and browser as usual, or new ones?
- What did each session do afterwards? Did it read mail, create inbox rules, download files or change MFA settings?

**MFA push spam.** Push MFA sends an "Approve sign-in?" prompt to the user's phone. An attacker who already has the password can trigger prompt after prompt.

MITRE ATT&CK is a public knowledge base of attacker behaviour. It organises behaviour into tactics (the goal) and techniques (the method). ATT&CK files push spam as **T1621, Multi-Factor Authentication Request Generation**. It notes that repeated attempts to bombard users with prompts can end with "the user finally accepting the authentication request in response to 'MFA fatigue'". CISA (the US Cybersecurity and Infrastructure Security Agency) [calls it](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf) "push bombing".

**Uber, September 2022.** Uber's own update says that the password of an external contractor was likely bought on the dark web. The likely sale came after malware infected the contractor's personal device.

The attacker "repeatedly tried to log in". Each time, the contractor got a two-factor approval request, which "initially blocked access. Eventually, however, the contractor accepted one". From there, the attacker reached other employee accounts. The attacker also elevated permissions in tools including G-Suite and Slack.

**Animation: A push storm, the approval, and the SOC's response (synthetic times)**
1. 23:30. The attacker signs in with a bought password. The IdP sends a push to the real user's phone, which goes unanswered.
2. 23:31 to 23:39. Six more attempts, six more pushes. The user denies some and ignores others. Each one is a line in the sign-in log.
3. 23:41. Tired, or assuming it is an IT test, the user taps Approve. The attacker gets a session.
4. The pattern (many failures, then a success) is what the detection looks for. The alert reaches the SOC within a minute.
5. The analyst calls the user on the number in the HR record, not by replying in chat or email the attacker might control. The user says they did not sign in.
6. Contain: revoke all sessions, reset the password, review the MFA device list, then investigate what the session did in its minutes of access.

```
from datetime import datetime, timedelta

def push_storms(events, window_min=10, threshold=5):
    """events: dicts with time, user, result, sorted by time.
    Flags users with many denied or ignored pushes in a short
    window, and whether a push was then approved."""
    by_user = {}
    for e in events:
        by_user.setdefault(e["user"], []).append(e)
    findings = []
    for user, evs in by_user.items():
        bad = [e for e in evs if e["result"] in ("denied", "timeout")]
        for i, first in enumerate(bad):
            start = datetime.fromisoformat(first["time"])
            end = start + timedelta(minutes=window_min)
            burst = [e for e in bad[i:]
                     if datetime.fromisoformat(e["time"]) <= end]
            if len(burst) >= threshold:
                approved = [e for e in evs if e["result"] == "approved"
                            and datetime.fromisoformat(e["time"]) > start]
                findings.append({"user": user, "pushes": len(burst),
                                 "then_approved": bool(approved)})
                break
    return findings

# SYNTHETIC: 7 unanswered or denied pushes, then an approval at 23:41
log = [{"time": f"2026-11-12T23:{m:02d}:00", "user": "ana.silva",
        "result": r} for m, r in [(30, "timeout"), (31, "denied"),
        (33, "timeout"), (34, "denied"), (36, "timeout"),
        (37, "denied"), (39, "timeout"), (41, "approved")]]
print(push_storms(log))
```
*pushes.py finds bursts of denied or unanswered pushes for each user. Then it checks whether an approval followed.*

```
[{'user': 'ana.silva', 'pushes': 7, 'then_approved': True}]
```
*Output: seven bad pushes in ten minutes, then an approval. The last field turns a nuisance into an urgent case.*

**Defender view.** *Prevent*: CISA recommends phishing-resistant MFA, which means methods built on the Web Authentication standard (WebAuthn), such as security keys and passkeys. As an interim step, CISA recommends number matching: the user types into the app a number shown on the sign-in screen. Number matching stops a blind tap from approving.

*Detect*: look for bursts of MFA failures for one user, especially late at night. The CSRB (the US Cyber Safety Review Board) noted that Lapsus$ prompts "sometimes ... occurred late at night". Also look for any success right after a burst. *Respond*, as Uber did: block or reset compromised accounts, rotate keys, require re-authentication, and add monitoring.

> **warn:** The CSRB reviewed the group known as Lapsus$. It found that, in a few cases, the attackers "impersonated help desk personnel over direct chat messages and encouraged employees to approve the MFA prompts". When you contact a user about an alert, use a channel that the attacker cannot be in. Also teach users that the real SOC never asks them to approve a prompt.

**Quiz:** Impossible travel fires: a sign-in from Paris, then one from Toronto 40 minutes later. Both passed MFA on the same phone. The Toronto IP belongs to the company's VPN provider. The user agent and device ID match the user's laptop. What is the best verdict?
A. True positive: credentials stolen
B. False positive: the haversine formula is wrong
C. Undetermined: escalate to incident response
D. Benign true positive: the travel is impossible for a person but the VPN explains it; record it and suggest adding the VPN egress to the rule's known locations

*Answer:* D. Benign true positive: the travel is impossible for a person but the VPN explains it; record it and suggest adding the VPN egress to the rule's known locations. The rule correctly measured an impossible speed between two IPs, so the alert is not a false positive. The context explains the speed: the company VPN, the same device, and MFA passed on the user's phone. So the activity is benign. The note should feed a context fix, not a rule deletion.

**Quiz:** Which single field most changes the urgency of a push-storm alert?
A. Whether a push was approved after the storm
B. The number of pushes
C. The user's department
D. The phone's operating system

*Answer:* A. Whether a push was approved after the storm. Many denied pushes mean that the attacker has the password but not the account yet. That case is urgent, but contained: reset the password. An approval after a storm means that the attacker may already hold a session. So revoke the session now and find out what it did.

## Lesson 7: When the attacker calls the help desk: MFA resets and new devices

MFA stops an attacker who only has a password. So attackers go after the *process* that gives people new MFA devices: the IT help desk. A caller says "I'm Raj, I got a new phone, I'm locked out". A well-meaning technician then resets the account's MFA. From the identity provider's point of view, everything after the reset is legitimate.

CISA and the FBI describe the pattern in advisory AA23-320A on the group known as **Scattered Spider**. The group has "posed as employees to convince IT and/or helpdesk staff to provide sensitive information, reset the employee's password, and transfer the employee's MFA to a device they control". It has also posed as IT staff to employees, and used push bombing (T1621). It has used SIM swapping: convincing a mobile carrier to move a victim's phone number to the attacker's SIM card. SIM is the subscriber identity module.

In later intrusions, the group encrypted VMware ESXi servers. ESXi, which AA23-320A expands as Elastic Sky X integrated, is VMware's hypervisor: the layer that runs many virtual machines.

**MGM Resorts, September 2023.** Slot machines and hotel room key cards stopped working at MGM casinos in Las Vegas. [Ars Technica](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/) republished a Financial Times report about the attack. The report said that Scattered Spider was the likely culprit, and that "a phone call to helpdesk was likely all it took". MGM did not respond to the reporters' request for comment. So treat the method as reported, not confirmed.

On August 31, 2023, Okta, the identity provider company, published what it had seen. The date was ten days before MGM discovered its breach. Several US customers reported callers who convinced their IT service desk "to reset all Multi-factor Authentication (MFA) factors enrolled by highly privileged users". The attackers then signed in through anonymising proxies from "an IP and device not previously associated with the user account". They gave more privileges to other accounts. They even added a second identity provider so that they could impersonate other users.

Okta's post lists concrete System Log queries that a SOC can alert on. Three queries matter most here:

- `eventType eq "user.mfa.factor.reset_all"`: someone reset all of a user's factors.
- `eventType eq "user.session.start" and securityContext.isProxy eq "true"`: a sign-in through an anonymising proxy.
- `eventType eq "system.idp.lifecycle.create"`: someone created a new identity provider.

Each event is weak alone, because help desk resets happen every day. Together, in order, within minutes, on a privileged account, the events tell a story. Finding that story is a job for **correlation**: joining records from different systems by user and time. ATT&CK files the attacker's step of enrolling their own device under T1098.005, Account Manipulation: Device Registration.

```
from datetime import datetime, timedelta

def ts(s):
    return datetime.fromisoformat(s)

def risky_resets(tickets, idp_events, admins, window=timedelta(hours=2)):
    """Join help desk tickets to identity-provider events: an MFA reset
    followed soon by a sign-in from a never-seen IP and device."""
    findings = []
    resets = [e for e in idp_events if e["type"] == "mfa.factor.reset_all"]
    for r in resets:
        user, t0 = r["user"], ts(r["time"])
        ticket = next((t for t in tickets if t["user"] == user
                       and abs(ts(t["time"]) - t0) < window), None)
        later = [e for e in idp_events if e["user"] == user
                 and e["type"] == "session.start"
                 and t0 < ts(e["time"]) <= t0 + window
                 and e["new_ip"] and e["new_device"]]
        if later:
            findings.append({
                "user": user, "admin": user in admins,
                "ticket": ticket["id"] if ticket else "NO TICKET",
                "caller_verified_by": ticket["verified_by"] if ticket else None,
                "first_new_signin": later[0]["time"]})
    return findings

# SYNTHETIC records
tickets = [{"id": "HD-5521", "user": "raj.patel", "time": "2026-11-13T14:02",
            "verified_by": "employee ID + date of birth"}]
idp = [{"type": "mfa.factor.reset_all", "user": "raj.patel",
        "time": "2026-11-13T14:06"},
       {"type": "session.start", "user": "raj.patel", "time": "2026-11-13T14:19",
        "new_ip": True, "new_device": True}]
print(risky_resets(tickets, idp, admins={"raj.patel"}))
```
*helpdesk.py joins help desk tickets with IdP events. It looks for a reset followed within two hours by a sign-in from a new IP and a new device. That pattern is worth a human's attention, more so for an admin.*

```
[{'user': 'raj.patel', 'admin': True, 'ticket': 'HD-5521', 'caller_verified_by': 'employee ID + date of birth', 'first_new_signin': '2026-11-13T14:19'}]
```
*Output. The ticket shows how the help desk verified the caller: with two facts that are often available online or in breached data.*

**Animation: Correlating a help-desk-driven account takeover**
1. 14:02. A caller claiming to be raj.patel asks the help desk to reset MFA. A ticket is opened, verified with employee ID and date of birth.
2. 14:06. The technician resets all MFA factors. The IdP logs user.mfa.factor.reset_all. Routine, on its own.
3. 14:19. A sign-in for raj.patel from an IP and device never seen before, through a proxy. The attacker enrols their own phone.
4. The correlation rule joins all three records by user and time window and raises one high-priority alert, because raj.patel is a super admin.
5. The analyst calls the real raj.patel on the number in the HR record: no, they called nobody. Revoke sessions and the new factor, freeze admin changes, escalate. Then check what the session did.
6. Had the SOC missed it, the next step in Okta's account of the attacks was admin actions: more privileges for other accounts, a new identity provider for impersonation.

**How SolarWinds was discovered: one routine MFA alert.** On November 10, 2020, according to Wired's reconstruction, an analyst responded to "a routine security alert". The analyst was Henna Parviz, of Mandiant (then part of FireEye). (Kevin Mandia's Senate testimony, retold in the logging course, says only late November.) This kind of alert was raised whenever an employee enrolled a new phone in the company's MFA system.

The new Samsung device had no phone number. Its VPN sign-ins came from an IP address in Florida, where the employee did not live.

The sign-ins happened at the same time as sign-ins from the employee's old iPhone, which was still enrolled. Kevin Mandia, the company's CEO, told [NPR](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack) what happened next. The team called the employee, "and that phone call is when we realized, hey, this isn't our employee registering that second phone".

Over the following weeks, that thread led to a backdoor hidden in signed updates of SolarWinds Orion (IT monitoring software). Mandiant published its [analysis of the SUNBURST backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/) in December 2020. A supply chain attack against thousands of organisations surfaced because one analyst took a routine enrollment alert seriously. The analyst checked the alert against the user.

> **key:** The help desk is part of your attack surface and part of your sensor network. Alert on MFA resets and new device enrollments for privileged users. Correlate those alerts with what happens next. Verify with the real person through a channel that the caller cannot control. Okta also recommends stronger help desk identity checks, such as visual verification.

**Quiz:** A help desk resets MFA for a finance clerk at 10:00 after a call. At 10:05, the clerk's account signs in from a new device through an anonymising proxy. The session creates a mail rule that forwards all mail with "invoice" to an outside address. What do you do first?
A. Close: the help desk ticket shows the reset was authorised
B. Email the clerk to ask whether they set up the rule
C. Revoke the sessions and the new factor, remove the forwarding rule, and verify with the clerk by phone on the HR-listed number
D. Wait for a second alert to confirm

*Answer:* C. Revoke the sessions and the new factor, remove the forwarding rule, and verify with the clerk by phone on the HR-listed number. The ticket proves only that someone called. Then came a new device through a proxy within minutes, and a forwarding rule aimed at invoices. That pattern is classic account takeover. Contain first, then verify out of band (through a separate channel, such as a phone call). An email goes to the account that the attacker may control, so email is the wrong channel.

**Quiz:** Why did the SolarWinds discovery start from a *routine* alert?
A. Because high-severity alerts were switched off
B. Because a careful analyst checked an MFA enrollment alert against what they knew about the user (location, existing devices, simultaneous sessions) and found contradictions
C. Because the backdoor itself raised the alert
D. Because the employee reported the phone

*Answer:* B. Because a careful analyst checked an MFA enrollment alert against what they knew about the user (location, existing devices, simultaneous sessions) and found contradictions. Per Wired and NPR, the alert only said that a new phone was enrolled. The analyst noticed three things:

- The phone had no phone number.
- The phone signed in from a state where the employee did not live.
- The phone was active at the same time as the employee's real phone.

Then the analyst called the employee. Context, not severity, made the alert matter.

## Lesson 8: Malware on an endpoint: reading a process tree

Endpoint alerts come from EDR or from Sysmon. EDR (endpoint detection and response) is an agent on each computer. It records process, file and network activity, raises alerts, and can act, for example by isolating the machine from the network. Sysmon (System Monitor) is Microsoft's free Sysinternals tool that you met in the Windows course. The single most useful view of an endpoint alert is the **process tree**: which program started which, in order.

Every process has a parent: the process that created it. In a normal tree for an office worker, `explorer.exe` (the Windows desktop shell) starts Word, Chrome or Teams. Analysts pay close attention to a parent and child that should never be related. Examples are Word starting a command shell, a PDF reader starting PowerShell, or a web server process starting `whoami`.

Sysmon's Event ID 1 (process creation) records each new process with its parent. The documentation explains the key design choice. Each event includes a **process GUID** (globally unique identifier) "to allow for correlation of events even when Windows reuses process IDs". A PID (process ID) is only a number that Windows assigns and later recycles. The GUID is unique for that process.

Build trees on GUIDs, never on PIDs. Sysmon timestamps are in UTC.

Here are three of the seven synthetic events from one Finance laptop. The other four follow the same shape: explorer.exe, powershell.exe, rundll32.exe and a later notepad.exe. Event ID 5 records a process ending.

```
[
 {"EventID": 1, "UtcTime": "2026-11-13 09:15:40.220",
  "ProcessGuid": "{G-0002}", "ProcessId": 6604,
  "Image": "C:\\Program Files\\Microsoft Office\\root\\Office16\\WINWORD.EXE",
  "CommandLine": "WINWORD.EXE /n C:\\Users\\ana.silva\\Downloads\\invoice_8812.docm",
  "ParentProcessGuid": "{G-0001}", "ParentProcessId": 4120,
  "User": "EXAMPLE\\ana.silva"},
 {"EventID": 1, "UtcTime": "2026-11-13 09:15:52.903",
  "ProcessGuid": "{G-0003}", "ProcessId": 7312,
  "Image": "C:\\Windows\\System32\\cmd.exe",
  "CommandLine": "cmd.exe /c powershell.exe -EncodedCommand <redacted>",
  "ParentProcessGuid": "{G-0002}", "ParentProcessId": 6604,
  "User": "EXAMPLE\\ana.silva"},
 {"EventID": 5, "UtcTime": "2026-11-13 09:15:53.200",
  "ProcessGuid": "{G-0003}", "ProcessId": 7312,
  "Image": "C:\\Windows\\System32\\cmd.exe"}
]
```
*sysmon_events.json (excerpt, synthetic). The backslashes are doubled because this file is JSON.*

```
import json

def build_tree(events):
    """Link Sysmon Event ID 1 records by GUID, not by PID:
    Windows reuses PIDs, GUIDs are unique per process."""
    procs = {e["ProcessGuid"]: e for e in events if e["EventID"] == 1}
    children = {}
    for e in procs.values():
        children.setdefault(e["ParentProcessGuid"], []).append(e)
    roots = [e for e in procs.values()
             if e["ParentProcessGuid"] not in procs]
    return roots, children

def show(node, children, depth=0):
    name = node["Image"].split("\\")[-1]
    print(f'{"   " * depth}{name} (pid {node["ProcessId"]}) '
          f'{node["UtcTime"][11:19]}  {node["CommandLine"][:48]}')
    kids = sorted(children.get(node["ProcessGuid"], []),
                  key=lambda e: e["UtcTime"])
    for kid in kids:
        show(kid, children, depth + 1)

with open("sysmon_events.json") as f:
    roots, children = build_tree(json.load(f))
for r in roots:
    show(r, children)
```
*proctree.py indexes process-creation events by ProcessGuid. It groups the events under their ParentProcessGuid and prints the tree from each root.*

```
explorer.exe (pid 4120) 09:14:02  explorer.exe
   WINWORD.EXE (pid 6604) 09:15:40  WINWORD.EXE /n C:\Users\ana.silva\Downloads\invo
      cmd.exe (pid 7312) 09:15:52  cmd.exe /c powershell.exe -EncodedCommand <redac
         powershell.exe (pid 7388) 09:15:53  powershell.exe -EncodedCommand <redacted>
            rundll32.exe (pid 8020) 09:16:20  rundll32.exe C:\Users\ana.silva\AppData\Local\Te
   notepad.exe (pid 7312) 09:20:11  notepad.exe
```
*Output. notepad.exe got PID 7312, the same number that cmd.exe had. Windows recycled the PID after cmd.exe exited at 09:15:53.*

**Animation: Reading the tree top-down (synthetic events)**
1. explorer.exe is the user's desktop shell. Everything the user launches by double-clicking hangs under it. Nothing unusual yet.
2. 09:15:40. The user opens invoice_8812.docm from Downloads in Word. A .docm is a macro-enabled document. Opening a file is normal; the file type from an outside sender is worth noting.
3. 09:15:52. Word starts cmd.exe. Office applications almost never need a shell. ATT&CK T1204.002, User Execution: Malicious File, is the likely start of the story.
4. 09:15:53. cmd.exe starts PowerShell with -EncodedCommand: the script is base64-encoded so it is not readable in the command line. T1059.001, PowerShell.
5. 09:16:20. PowerShell starts rundll32.exe on a DLL in the user's Temp folder. Rundll32 is a signed Windows binary, which is why attackers use it to run their code (T1218.011). Next pivot: its network connections.
6. 09:20:11. notepad.exe with PID 7312. Its parent is explorer.exe, so it lands correctly either way. The danger is powershell.exe: its parent PID 7312 now also matches notepad, so PID linking can hang PowerShell under notepad. GUIDs keep the real chain.

Check each suspicious node for these items, roughly in this order:

- **Path**: Is the binary where it should be? `rundll32.exe` belongs in System32. The DLL that it loads from a user's Temp folder does not belong anywhere trusted.
- **Command line**: encoded commands, download URLs, unusual flags.
- **Signer and hash**: Did the real publisher sign the file? What do your intel sources say about the hash? Look up the hash before you upload anything. Files that you send to public scanning or sandbox services can be visible to other users, attackers included.
- **User and integrity**: Which account ran the process, and was it elevated?
- **Children and side effects**: network connections from the process (Sysmon Event ID 3 links each connection to its ProcessGuid), files it wrote (Event ID 11), and registry changes.

The Windows course covered how persistence and Event IDs look. Here the question is narrower: *is this tree explainable by normal work?*

**Defender view.** *Prevent*: block macros in files from the internet. Restrict which apps may start script interpreters. Keep PowerShell logging on.

*Detect*: write rules for an Office parent with a shell child, for encoded PowerShell, and for rundll32 loading from user-writable folders.

*Respond*: treat this tree as a true positive until proven otherwise. Isolate the host through the EDR. For example, Microsoft's documentation for its EDR says that [isolation](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts) disconnects the device from the network but keeps its connection to the security service. So you can still investigate. Do not wipe the host before incident response has collected evidence. Then pivot:

- the file name and hash to the mail system (who else received it?)
- the destination IP to proxy logs (who else connected?)
- the user to sign-in logs

Lesson 12 builds the full timeline from exactly these pivots.

> **warn:** A process tree shows execution, not intent. Developer tools, installers and IT scripts produce strange trees every day. The tree tells you where to look. The evidence on each node (path, signer, command line, network) decides the verdict.

**Quiz:** Your tree-building script links children to parents by ParentProcessId. Which bug will it produce?
A. None; PIDs are unique for the life of the machine
B. It will run too slowly
C. It will skip all processes started by SYSTEM
D. A child whose parent has exited can be attached to a later, unrelated process that reused the parent's PID, producing a false lineage

*Answer:* D. A child whose parent has exited can be attached to a later, unrelated process that reused the parent's PID, producing a false lineage. Windows recycles PIDs, which is why Sysmon adds ProcessGuid. In the example, notepad.exe reused PID 7312 from cmd.exe. Linking by PID can fabricate a malicious-looking tree, or hide a real one.

**Quiz:** Four parent and child pairs appear in today's EDR data. Which deserves the fastest look?
A. explorer.exe starting WINWORD.EXE
B. explorer.exe starting chrome.exe
C. explorer.exe starting Teams.exe
D. WINWORD.EXE starting powershell.exe -EncodedCommand

*Answer:* D. WINWORD.EXE starting powershell.exe -EncodedCommand. The first three pairs show a user who launches ordinary applications from the desktop. A word processor that launches an encoded PowerShell command is a classic sign of a malicious document.

## Lesson 9: Phishing reports and unusual data egress

A reported phish has its own analyst workflow. The steps are: acknowledge, triage the headers, sandbox the links and attachments, scope, contain, and close the loop. The phishing and email security course teaches this workflow in full.

Inside a SOC, one part connects a phish to everything else: **scoping by pivoting**. First you search for the same sender, subject, URL or attachment hash across *all* mailboxes. Then you search for the URL across proxy logs, and for the attachment name or hash across EDR. These searches would connect the `invoice_8812.docm` in the previous lesson's process tree to the message that delivered it. They would also find every other person who received it.

The main subject of this lesson is the other end of an intrusion: data leaving. **Egress** means outbound traffic. **Exfiltration** is egress the owner did not want.

ATT&CK lists many ways to exfiltrate data. One is T1048, Exfiltration Over Alternative Protocol: FTP or DNS instead of the attacker's command channel. Another is T1567.002, Exfiltration to Cloud Storage. When hosts already talk to that service, it can "provide a significant amount of cover".

**Target again.** The Senate report describes the end of the 2013 kill chain. The malware sent stolen card data to an external FTP (file transfer protocol) server. The data went through another compromised Target server. The transfers started December 2 and continued for about two weeks, "in plain text via FTP". At least one destination was in Russia.

The report suggests allow-listing approved FTP destinations. It notes that analysing a busy network's traffic "may be like searching for a needle in a haystack". Even so, an upload to a server in Russia "presumably would have been flagged as suspicious if discovered". The report also says the FireEye product had decoded the destination of the servers that held the stolen data.

The practical detection is simple to state. Compare each host's outbound volume with *its own* history, not with the fleet. A build server that uploads 9 GB a day is normal. A file server that usually sends 120 MB and suddenly sends 6 GB is not.

```
from statistics import median

def egress_outliers(daily_mb, today_mb, factor=10, floor_mb=500):
    """daily_mb: {host: [MB sent on each of the last N days]}
    today_mb: {host: MB sent today}. Compare each host with
    ITS OWN history, not with the fleet average."""
    out = []
    for host, today in today_mb.items():
        base = median(daily_mb.get(host, [0])) or 1
        ratio = today / base
        if today >= floor_mb and ratio >= factor:
            out.append((host, today, base, round(ratio, 1)))
    return sorted(out, key=lambda r: -r[3])

# SYNTHETIC history: MB uploaded per day over 7 days
history = {
    "FIN-LT-042":  [40, 35, 52, 38, 41, 44, 39],
    "BUILD-07":    [9000, 8700, 9400, 9100, 8800, 9200, 9050],
    "FILE-SRV-02": [120, 110, 135, 128, 119, 122, 131],
}
today = {"FIN-LT-042": 46, "BUILD-07": 9800, "FILE-SRV-02": 6400}
for row in egress_outliers(history, today):
    print(row)
```
*egress.py: flag hosts whose upload volume today is at least 10 times their own 7-day median, ignoring small absolute volumes.*

```
('FILE-SRV-02', 6400, 122, 52.5)
```
*Output: the script flags only the file server, at 52.5 times its usual daily volume.*

**Animation: The same numbers, three ways (synthetic MB uploaded)**
1. Today's raw upload volume. BUILD-07 towers over everything, so a dashboard ranked by bytes would point you at the build server, which does this every day.
2. Each host's own baseline: the median of the last 7 days. The median ignores a single odd day, which a mean would not.
3. Today divided by baseline: 1.15, 1.08 and 52.5. Relative to its own normal, only the file server is strange. Same data, very different priority.

Triage an egress alert with the four questions, made specific:

- **What fired?** Was it a volume threshold, a new destination or a known-bad destination? Or was it a protocol the host never uses, such as FTP from a file server?
- **Is the data right?** Flow records and proxy logs count bytes differently. Check that the volume is real, and not a counter reset or a duplicated log feed.
- **Is it expected?** Backups, replication to a disaster-recovery site, software updates and large legitimate uploads all produce spikes. Look for a change ticket or a scheduled job.
- **Blast radius?** Find which **process** sent the data: EDR or Sysmon Event ID 3 ties connections to processes. Find who received the data: who owns the destination IP or domain, and does the company use that service? Note the time of day. Check what that host read immediately before, in the file access logs.

> **key:** Volume alone is a weak signal. A strong signal combines three things: volume against the host's own baseline, the sending process, and the owner of the destination. Exfiltration to a popular cloud storage service will look normal by destination. So the process and the account that do the upload matter most.

**Quiz:** A laptop normally uploads about 50 MB a day. Today it sent 4 GB to a well-known cloud storage provider, and the company uses that provider. Which next step best separates exfiltration from normal work?
A. Close it: the provider is an approved service
B. Block the provider for the whole company
C. Find which process and which account did the upload, and whether the destination account is in the company's tenant or someone else's
D. Geolocate the provider's IP address

*Answer:* C. Find which process and which account did the upload, and whether the destination account is in the company's tenant or someone else's. A sanctioned (company-approved) provider gives cover (T1567.002). Two facts tell the cases apart. The first is the process: is it the sync client or something odd? The second is the destination tenant or account. Geolocation of a cloud provider's IP tells you where their data centre is, nothing more.

## Lesson 10: Cloud key misuse, and what Snowflake customers could see in 2024

In the cloud, a stolen **access key** is as good as a stolen password with no MFA in front of it. An access key is a long secret string that lets a program call the provider's API as a particular identity. AWS (Amazon Web Services) makes the first triage step easy: the access key ID itself says what kind of credential it is. AWS's GuardDuty documentation explains the two prefixes:

- Keys beginning **AKIA** are "a long term customer-managed credential associated with an IAM user or AWS account root user".
- Keys beginning **ASIA** are "a short term temporary credential generated by AWS Security Token Service".

IAM is Identity and Access Management, AWS's permission system. STS, the Security Token Service, issues temporary credentials, for example to a server or a role. A leaked AKIA key works until someone deactivates it. An ASIA key expires on its own, but it can still do a lot of damage first.

The evidence is in **CloudTrail**, AWS's log of API calls. Know one trap before an incident. CloudTrail's documentation says "By default, trails and event data stores do not log data events". Data events include reads of individual objects (files) in S3, Amazon Simple Storage Service. If nobody turned data events on, you may see that a key listed buckets. But you may not see which files the key read.

**GuardDuty** is AWS's managed threat detection service. One of its findings maps directly onto key theft: `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`, with default severity High. An EC2 (Elastic Compute Cloud) instance is a virtual server. The finding fires when someone uses temporary credentials created for an EC2 instance "from an external IP address". That use means someone may have copied the credentials off the server.

The same page lists the classic benign true positive. Some networks send traffic out through an on-premises gateway, not through AWS's internet gateway, for example over a VPN connection. These networks produce this finding legitimately. The fix there is a narrow suppression rule for that finding type and that gateway's IP range.

The page also gives a warning. If activity from one remote host continues, GuardDuty's machine-learning model will "identify this as an expected behavior" and stop generating the finding for that host. A slow analyst can let a real intruder become the baseline.

AWS's remediation guidance for a possibly compromised credential reads like a triage checklist:

1. Identify the IAM entity and the API call in the finding.
2. Review the entity's permissions.
3. Then "contact the user of the credentials". Confirm whether they made that call, at that time, from that IP.

If you can confirm the call, it is legitimate. "If you can't confirm", treat it as a possible compromise. The compromise may be of the key, the user's sign-in credentials, or the whole account.

The script below runs the first part of that review over a simplified CloudTrail extract. It checks four things: what kind of key it is, any calls from unfamiliar networks, any discovery calls, and any bulk reads.

```
import ipaddress

KNOWN_NETS = [ipaddress.ip_network(n) for n in
              ("192.0.2.0/24",)]          # SYNTHETIC office egress range
RECON = {"ListBuckets", "GetCallerIdentity", "ListUsers",
         "ListAccessKeys"}

def key_kind(key_id):
    if key_id.startswith("AKIA"):
        return "long-term (IAM user)"
    if key_id.startswith("ASIA"):
        return "temporary (STS)"
    return "unknown"

def review(events):
    """events: simplified CloudTrail records for ONE access key."""
    notes = []
    new_ips = {e["sourceIPAddress"] for e in events
               if not any(ipaddress.ip_address(e["sourceIPAddress"]) in n
                          for n in KNOWN_NETS)}
    if new_ips:
        notes.append(f"calls from unfamiliar IPs: {sorted(new_ips)}")
    names = [e["eventName"] for e in events]
    if RECON & set(names):
        notes.append(f"discovery calls: {sorted(RECON & set(names))}")
    reads = names.count("GetObject")
    if reads > 100:
        notes.append(f"{reads} object reads: possible bulk collection")
    return key_kind(events[0]["accessKeyId"]), notes

# SYNTHETIC: one key, normal use from the office, then a burst elsewhere
ev = [{"eventName": "PutObject", "sourceIPAddress": "192.0.2.10",
       "accessKeyId": "AKIAEXAMPLEKEY000001"}]
ev += [{"eventName": n, "sourceIPAddress": "203.0.113.77",
        "accessKeyId": "AKIAEXAMPLEKEY000001"}
       for n in ["GetCallerIdentity", "ListBuckets"] + ["GetObject"] * 2400]
print(review(ev))
```
*cloudkey.py: review one access key's recent CloudTrail activity. Field names follow CloudTrail; the records are simplified and synthetic.*

```
('long-term (IAM user)', ["calls from unfamiliar IPs: ['203.0.113.77']", "discovery calls: ['GetCallerIdentity', 'ListBuckets']", '2400 object reads: possible bulk collection'])
```
*Output: a long-term key, a new source IP, the standard "who am I and what is here" calls, then 2,400 reads. You can see the reads only because someone enabled S3 data events.*

**Snowflake, 2024: the vendor was not breached, but its customers were.** Snowflake is a cloud data warehouse. In June 2024 Mandiant reported a campaign against Snowflake customer accounts. Mandiant tracks the group behind the campaign as UNC5537. UNC is Mandiant's prefix for an uncategorized cluster of activity not yet tied to a named group.

Every incident that Mandiant responded to traced back to stolen customer credentials. Most of the credentials came from **infostealer** malware (malware that harvests saved passwords from a computer). Some of the thefts date back to November 2020.

Three things made the campaign work:

- The accounts had no MFA.
- The stolen credentials were still valid. Some were unrotated for years.
- No network allow lists limited where logins could come from.

Mandiant and Snowflake notified about 165 potentially exposed organisations.

The detection story is humbling for SOCs. Mandiant first learned of the campaign through threat intelligence about database records from a victim's Snowflake instance. Mandiant then notified the victim. The data had already left before most victims saw anything.

**Animation: What a Snowflake customer's logs could show (from Mandiant's report)**
1. The attacker logs in with a username and password harvested by infostealer malware. No MFA, no network allow list. Mandiant saw mostly VPN exit addresses (Mullvad, Private Internet Access) as sources.
2. Reconnaissance: listing tables. Mandiant saw an attacker-named utility it tracks as FROSTBITE, and the database client DBeaver Ultimate, both visible in the login's client application field.
3. Staging: create a temporary stage (a storage area for data files), copy whole tables into it compressed with GZIP, then GET the files to the attacker's machine.
4. The first outside sign: data offered on criminal forums, picked up by threat intelligence. In April 2024 Mandiant traced records to a victim's instance and notified it.
5. The customer's SOC hunts its own login and query history: unfamiliar client application IDs, VPN source IPs, temporary stages, COPY INTO and GET from a user who never did that before.
6. Response: rotate credentials, enforce MFA, add network allow lists, and scope what each session read. Snowflake published detection and hardening guidance on May 30, 2024.

> **key:** Cloud and SaaS triage starts with three questions:
> 
> - What kind of credential is this?
> - Where is someone using it from, compared with normal?
> - What did it touch?
> 
> You can answer the third question only if someone switched on the right logs before the incident. Examples are S3 data events and the warehouse's query history. The team must also keep those logs long enough.

**Quiz:** GuardDuty raises InstanceCredentialExfiltration.OutsideAWS for a web server's role credentials. The source IP is the company's own on-premises VPN gateway. The web team confirms that the server routes outbound traffic through that gateway. What is the right outcome?
A. Benign true positive: document it and add a suppression rule scoped to that finding type and the gateway's IP range
B. True positive: rotate everything and escalate
C. False positive: disable GuardDuty
D. Ignore it; GuardDuty will learn the behaviour anyway

*Answer:* A. Benign true positive: document it and add a suppression rule scoped to that finding type and the gateway's IP range. This is the benign case that AWS describes, and AWS recommends exactly this suppression rule with two criteria. If you let the model learn the behaviour silently, the result is worse. First, you lose the record of why. Second, anything that later uses that same remote address would stop producing findings. That includes a real attacker behind the gateway.

**Quiz:** Mandiant's Snowflake investigation found that infostealers had exposed most stolen credentials long before use, some since 2020. Which control would have made those old credentials useless, no matter when they leaked?
A. Longer log retention
B. Requiring MFA (and network allow lists) on the accounts
C. A larger SOC team
D. Geolocation-based alerting

*Answer:* B. Requiring MFA (and network allow lists) on the accounts. Mandiant names three factors: missing MFA, unrotated credentials and missing network allow lists. MFA and allow lists block a leaked password outright. Logging and staffing only help you notice afterwards.

## Lesson 11: Ransomware precursors, and deciding fast: Colonial Pipeline

Ransomware is malware that encrypts data and demands payment for the key. Ransomware is usually the *last* step of an intrusion. By then, the attackers have spent days or weeks inside. Some of the last steps before encryption are loud enough to catch.

These are the main precursors to look for:

- **Recovery tampering**, ATT&CK T1490, Inhibit System Recovery. Attackers delete the copies that would let you undo the damage. ATT&CK lists the native Windows tools they use. `vssadmin.exe` and `wmic` delete **volume shadow copies** (Windows' built-in point-in-time snapshots of a disk). `wbadmin.exe` deletes the backup catalog, and `bcdedit.exe` turns off automatic recovery.
- **Mass file changes**, the visible side of T1486, Data Encrypted for Impact. One process renames or rewrites hundreds of files a minute.
- Earlier signs on the same host are worth a look: new remote access tools, credential dumping, and stopped security tools.

```
from collections import Counter

RECOVERY_KILLERS = ("delete shadows", "shadowcopy delete",
                    "delete catalog", "recoveryenabled no")

def precursors(file_events, proc_events, per_min_limit=200):
    """file_events: (minute, host, action) tuples from EDR or Sysmon.
    proc_events: (minute, host, command_line) tuples."""
    alerts = []
    writes = Counter((m, h) for m, h, a in file_events
                     if a in ("rename", "modify"))
    for (minute, host), n in sorted(writes.items()):
        if n > per_min_limit:
            alerts.append((minute, host, f"{n} file changes/min"))
    for minute, host, cmd in proc_events:
        low = cmd.lower()
        if any(k in low for k in RECOVERY_KILLERS):
            alerts.append((minute, host, f"recovery tampering: {cmd}"))
    return sorted(alerts)

# SYNTHETIC: a file server's normal churn, then a sudden storm
normal = [(m, "FILE-SRV-02", "modify") for m in range(0, 5) for _ in range(30)]
storm = [(m, "FILE-SRV-02", "rename") for m in range(6, 9) for _ in range(1800)]
procs = [(5, "FILE-SRV-02", "vssadmin.exe delete shadows /all /quiet")]
for a in precursors(normal + storm, procs):
    print(a)
```
*ransom.py: two precursor checks over EDR or Sysmon events. One check finds recovery-tampering command lines. The other counts file changes per minute per host. The command string is what defenders see in process logs.*

```
(5, 'FILE-SRV-02', 'recovery tampering: vssadmin.exe delete shadows /all /quiet')
(6, 'FILE-SRV-02', '1800 file changes/min')
(7, 'FILE-SRV-02', '1800 file changes/min')
(8, 'FILE-SRV-02', '1800 file changes/min')
```
*Output: the shadow copy deletion comes one minute before the storm of file changes.*

**Animation: File changes per minute on FILE-SRV-02 (synthetic)**
1. 09:00 to 09:04: normal churn, about 30 file modifications a minute from people saving documents.
2. 09:05: no file changes, but a process runs vssadmin to delete every shadow copy. One alert, high severity, rare and usually real (lesson 4's heatmap).
3. 09:06 to 09:08: 1,800 renames a minute. Encryption is under way. Every minute here is another 1,800 files.
4. 09:09: the host is isolated and the storm stops. About 5,400 files were hit in three minutes.
5. Had the 09:05 alert been acted on within a minute, the storm would never have shown. Precursor alerts are worth an immediate, pre-approved response.

**Colonial Pipeline, May 2021.** Colonial runs the largest refined-products pipeline by volume in the US. The pipeline runs more than 5,500 miles from Gulf Coast refineries to New York Harbor. Its CEO, Joseph Blount, gave the US Senate a minute-by-minute account. The account starts just before 5:00 AM Eastern Daylight Time on Friday, May 7: "one of our employees identified the ransom note on a system in the IT network".

The employee notified the Operations Supervisor at the Control Center. The supervisor put in a stop work order to halt the whole pipeline. The goal was to make sure the malware "did not spread to the Operational Technology (OT) network, which controls our pipeline operations, if it had not already." Shutdown began around 5:55 AM. By 6:10 Colonial had confirmed that all 5,500 miles were shut down, about fifteen minutes of work.

**Animation: Colonial Pipeline, morning of May 7, 2021 (minutes after 04:50 EDT)**
1. Just before 05:00: an employee finds a ransom note on a system in the IT network. The exact minute is not public; the block is placed approximately.
2. "Shortly after", per the testimony: the Operations Supervisor issues a stop work order. Everyone at Colonial has stop work authority. Timing approximate.
3. About 05:55: employees begin shutting the pipeline down. Nobody yet knows where the attack started or how far it reached.
4. 06:10: all 5,500 miles confirmed shut down, roughly fifteen minutes after the start. The same morning Colonial reached out to the FBI and set up a call with the FBI and CISA.

Blount explained the reasoning: "When we learned of the attack, we did not know the point of origination of the attack nor the scope of it, so bringing the entire system down was the surest way ... to contain any potential damage." Colonial began to return all pipelines to service only on the evening of Wednesday, May 12. The shutdown led to panic buying and shortages on the East Coast. The company later said the attacker had used "a legacy virtual private network (VPN) profile that was not intended to be in use". Blount named the attackers as the cyber-criminal group DarkSide.

For an analyst, the lesson is not "shut everything down". The lesson has two parts. First, the decision to contain under uncertainty belongs to people with **pre-agreed authority**. Second, the analyst's job is to get the facts to those people in minutes, not to wait until the scope is clear. The scope is never clear at 5 AM.

> **warn:** Do not "watch it to learn more" once you see encryption or recovery tampering. Every minute of observation costs files. Escalate immediately with what you know. Isolate the host if your playbook allows it. Let incident response decide about wider containment.

**Quiz:** At 02:14 a shadow-copy deletion alert fires on a file server. There are no other alerts yet. The on-call IR lead is asleep. What is the best first move?
A. Wait until the morning shift and investigate then
B. Restore the shadow copies
C. Email the server owner and wait for a reply
D. Page the IR lead now, isolate the host if the playbook pre-authorises it, and collect the process tree and the account that ran the command

*Answer:* D. Page the IR lead now, isolate the host if the playbook pre-authorises it, and collect the process tree and the account that ran the command. Recovery tampering is a late-stage precursor, and encryption may be minutes away. Paging at 02:14 is exactly what on-call exists for. Pre-authorised isolation gives you time. Evidence about the process and account tells IR how far the intrusion has spread.

**Quiz:** Colonial shut down the whole pipeline, but the ransomware was found on the IT network, not on the systems that control the pipeline. According to the CEO's testimony, why did Colonial shut it down?
A. Because they did not know where the attack started or how far it had spread, and a full stop was the surest way to keep it off the OT network
B. Because the OT network had already been encrypted
C. Because the ransom note demanded it
D. Because regulators ordered the shutdown

*Answer:* A. Because they did not know where the attack started or how far it had spread, and a full stop was the surest way to keep it off the OT network. The testimony says the stop work order aimed to keep the malware from spreading to the OT network "if it had not already". The reason was that the origin and scope were unknown. The shutdown is a textbook decision under uncertainty, made by people with authority to make it.

## Lesson 12: Pivoting, building a timeline, and mapping it to ATT&CK

One alert is a single point. An investigation turns the alert into a story by **pivoting**. You take one indicator from the alert (a host, a user, a file hash, an IP, a domain) and search *other* data sources for it. Those searches surface new indicators to pivot on in turn. Each pivot either widens the story ("three other mailboxes got the same file") or bounds it ("no other host talked to that IP"). Both results go in the notes.

Mandiant's SUNBURST write-up gives two pivots worth copying. The first pivot uses the ASN (autonomous system number), which identifies the network operator an IP address belongs to. The attackers used several IP addresses per hosting provider. So "once a malicious login from an unusual ASN is identified, looking at all logins from that ASN can help detect additional malicious activity".

The second pivot follows accounts. The attackers moved between systems with many different accounts. So Mandiant suggested looking for "any single system authenticating to multiple systems with multiple accounts, a relatively uncommon occurrence during normal business operations".

As you pivot, build a **timeline**: every relevant event, one line each, in time order, with its source. Two rules keep the timeline honest:

- **One clock.** Convert everything to UTC, because sources disagree. Sysmon's documentation says its timestamps are UTC, but a mail server may log with an offset. A proxy may log seconds since 1970 (Unix epoch time). Some appliances log local time with no offset at all, and you must look up that offset.
- **Facts separate from inferences.** "09:16:35 FIN-LT-042 connected to 203.0.113.50:443 [proxy]" is a fact. "This was command and control" is an inference, and you label it as one.

In a real SOC, each pivot is one SIEM query, pasted into the case note. These are the KQL and SPL queries you wrote in the logging course. The script below merges four synthetic sources in four time formats.

```
from datetime import datetime, timezone, timedelta

def to_utc(raw, fmt):
    """Turn each source's timestamp format into aware UTC."""
    if fmt == "epoch":                    # seconds since 1970 UTC
        return datetime.fromtimestamp(int(raw), tz=timezone.utc)
    if fmt == "iso":                      # carries its own offset
        return datetime.fromisoformat(raw).astimezone(timezone.utc)
    if fmt == "sysmon":                   # UtcTime field is UTC
        dt = datetime.strptime(raw, "%Y-%m-%d %H:%M:%S.%f")
        return dt.replace(tzinfo=timezone.utc)
    if fmt == "cet":                      # no offset in the data
        cet = timezone(timedelta(hours=1))
        dt = datetime.fromisoformat(raw).replace(tzinfo=cet)
        return dt.astimezone(timezone.utc)
    raise ValueError(f"unknown time format {fmt}")

def build(sources):
    rows = [(to_utc(t, fmt), name, what)
            for name, fmt, events in sources
            for t, what in events]
    return sorted(rows)

# SYNTHETIC events from four sources in four time formats
sources = [
  ("mail", "iso", [("2026-11-13T10:12:30+01:00",
                    "invoice_8812.docm delivered to ana.silva")]),
  ("edr", "sysmon", [("2026-11-13 09:15:40.220", "WINWORD opens the .docm"),
                     ("2026-11-13 09:16:20.477", "rundll32 runs Temp upd.dll")]),
  ("proxy", "epoch", [("1794561395", "FIN-LT-042 to 203.0.113.50:443")]),
  ("idp", "cet", [("2026-11-13T10:41:00", "ana.silva sign-in, new device")]),
]
for t, src, what in build(sources):
    print(t.strftime("%H:%M:%S"), f"{src:<6}", what)
```
*timeline.py: normalise each source's timestamps to UTC, then sort. Note the IdP source. Its log has no offset, so the analyst must know that the log uses CET (UTC+01:00) and say so.*

```
09:12:30 mail   invoice_8812.docm delivered to ana.silva
09:15:40 edr    WINWORD opens the .docm
09:16:20 edr    rundll32 runs Temp upd.dll
09:16:35 proxy  FIN-LT-042 to 203.0.113.50:443
09:41:00 idp    ana.silva sign-in, new device
```
*Output, all UTC. In the raw logs, the mail log said 10:12 and the IdP 10:41. Both are an hour off, which would have put delivery after the infection.*

**Animation: Investigation timeline, minutes after 09:10 UTC (synthetic)**
1. Start: the EDR alert. rundll32 ran a DLL from Temp at 09:16:20. One block, no story yet.
2. Pivot 1, host to process tree: Word opened a .docm at 09:15:40; cmd.exe and an encoded PowerShell started 12 and 13 seconds later. The alert now has a cause.
3. Pivot 2, file name to mail logs: the .docm arrived at 09:12:30, three minutes before it was opened. The same message reached three more mailboxes (unopened).
4. Pivot 3, host to proxy logs: 15 seconds after rundll32 started, the laptop connected to 203.0.113.50:443. No other host contacted that IP in seven days, which bounds the scope.
5. Pivot 4, user to identity logs: 25 minutes later, a sign-in as ana.silva from a device never seen before. This turns a malware case into an account compromise. Escalate.
6. Map each fact to ATT&CK. The last two are inferences (command and control, C2, over HTTPS; use of stolen credentials) until IR confirms them, and the note must say so.

**Mapping to ATT&CK.** MITRE's design paper for ATT&CK explains its two main levels. Tactics "represent the 'why'" of a technique: the attacker's goal, such as Initial Access or Execution. Techniques "represent 'how' an adversary achieves a tactical objective". Procedures are the specific way a particular group did it. Mapping the timeline above gives:

- T1566.001 Phishing: Spearphishing Attachment (Initial Access)
- T1204.002 User Execution: Malicious File, and T1059.001 Command and Scripting Interpreter: PowerShell (Execution)
- T1218.011 System Binary Proxy Execution: Rundll32
- T1071.001 Application Layer Protocol: Web Protocols (Command and Control), inferred
- T1078 Valid Accounts, inferred

Why bother? There are three reasons. A shared vocabulary lets IR and detection teams read your case instantly. The mapping shows how far the attack got. Gaps in the mapping suggest where to look next.

ATT&CK has versions, and MITRE sometimes renames or moves things. For example, the current site lists Rundll32 under a tactic named Stealth. Record the version you mapped against.

> **warn:** Do not force-fit. If you cannot say which technique an event shows, write the plain fact and omit the ID. A wrong mapping in a case note propagates into reports and detection gap analyses.

**Quiz:** A firewall logs in local time without an offset, and the appliance uses UTC-05:00. Your EDR logs in UTC. A firewall line says 04:10 and an EDR line says 09:05. In UTC, which happened first?
A. The firewall event, at 04:10 UTC
B. They happened at the same moment
C. The EDR event: the firewall's 04:10 is 09:10 UTC, five minutes after the EDR's 09:05
D. It cannot be determined from timestamps

*Answer:* C. The EDR event: the firewall's 04:10 is 09:10 UTC, five minutes after the EDR's 09:05. Local 04:10 at UTC-05:00 is 09:10 UTC, five minutes after the EDR event. If you ordered the raw strings from mixed zones, the firewall event would appear five hours earlier.

**Quiz:** You pivot from a malicious IP to proxy logs and find no other host contacted it in the last 7 days. What should the case note say?
A. Nothing, since the search found nothing
B. That the scope is bounded: the exact query, the time range and that no other host connected, so others can trust (or extend) the check
C. That the IP is safe
D. That the proxy logs must be broken

*Answer:* B. That the scope is bounded: the exact query, the time range and that no other host connected, so others can trust (or extend) the check. Negative results are findings. The exact query and range let IR rely on the check, or rerun it over a longer window. The negative result says nothing about whether the IP is safe.

## Lesson 13: When to escalate, and case notes someone else can act on

**Escalation** hands a case to people with more time, skill or authority. Usually these people are in incident response (IR).

NIST SP 800-61r3 treats escalation as a decision against criteria that you write in advance: "Incidents are declared when adverse events meet the defined incident criteria". You apply those criteria "to known and assumed characteristics of analyzed activity", and you consider known false positives. The word *assumed* matters. You may escalate on what the evidence suggests, before anyone proves it.

Every SOC writes its own criteria. Here is a typical set (illustrative). Escalate when any one of these is true:

- Confirmed or likely malicious activity on a privileged account or a critical asset.
- Late-stage signs: data leaving, recovery tampering, encryption.
- More than one host or account is involved, or there are signs of movement between them.
- The case may expose personal or regulated data (legal and privacy teams must hear early).
- Your time box (the time limit for triage) ends on a high-impact alert, and you still cannot explain the alert.

There are two failure modes, one on each side. **Escalating too late** is the costly one: remember Target's alerts and Colonial's minutes. **Escalating everything** is the slow one. Incident responders get more cases than they can handle, and real incidents wait behind the noise. The cure for both failure modes is the same:

- a clear list of criteria,
- permission to escalate on reasonable suspicion,
- a case note good enough that the receiver can act without calling you back.

NIST lists what to track for each incident: "an incident summary, indicators of compromise related to the incident, the status and expected time frame for each assigned action, and next steps to be taken". NIST also suggests that you name an incident lead. The NCSC suggests that you design alerts around the "5W1H" questions (who, what, when, where, why, how). Case notes benefit from the same discipline. Here is a template built on both sources.

```
CASE <id>  |  status: <open / escalated / closed>  |  TLP:<label>
SUMMARY (bottom line first, 2-3 sentences)
  What happened, to whom, how sure you are, what you need now.
VERDICT AND CONFIDENCE
  <true positive / benign true positive / false positive / undetermined>
  confidence <low / medium / high> because <evidence>
SCOPE
  Hosts: ...  Accounts: ...  Data possibly touched: ...
  Checked and clean: ...  (say what you looked at and found nothing)
TIMELINE (UTC, one line per fact, source in brackets)
  09:12:30 [mail] ...
EVIDENCE
  Queries run (exact text), event IDs, hashes, screenshots location
ACTIONS TAKEN (who, when, reversible?)
  ...
OPEN QUESTIONS
  ...
NEXT STEPS AND OWNERS (with times)
  ...
```
*Case-note template. TLP (Traffic Light Protocol, lesson 14) labels how far the note may travel. It has a BLUF (bottom line up front) summary and explicit confidence. It gives scope, including what you checked and found clean. Then a UTC timeline, exact evidence, reversible actions, owners and times.*

```
CASE C-312  |  status: escalated to IR (INC-0077)  |  TLP:AMBER+STRICT
SUMMARY
  ana.silva opened invoice_8812.docm at 09:15 UTC; it ran encoded
  PowerShell and a DLL from Temp on FIN-LT-042, which contacted
  203.0.113.50. At 09:41 an unknown device signed in as ana.silva.
  High confidence of compromise. Need IR to own scope of the account.
VERDICT  true positive, high: process tree + proxy + IdP agree
SCOPE
  Hosts: FIN-LT-042 (isolated 09:52). Accounts: ana.silva.
  Same message in 3 more mailboxes; none opened it (mail trace, 09:58).
  Checked and clean: no other host contacted 203.0.113.50 (proxy, 7 days).
TIMELINE  see attached; all times UTC
ACTIONS  09:52 host isolated via EDR (reversible); 09:55 sessions
  revoked and password reset for ana.silva; 09:58 message purged.
OPEN  What did the 09:41 session access? Was upd.dll seen elsewhere?
NEXT  IR lead (on-call) owns from 10:05; SOC watches for the hash
  and IP fleet-wide; user informed by phone 10:02.
```
*The same template, filled in for the lesson 12 investigation (synthetic). A person who has never seen the case can act on it.*

**Animation: Who reads your case note, and what each needs from it**
1. One note, many readers, most of whom were not there. Write it for them, not for yourself.
2. The incident lead reads the summary, verdict and scope first: is this an incident, how big, what is already contained?
3. The next shift reads open questions and next steps with owners and times, the same things a handover needs.
4. The system owner reads actions taken and whether they are reversible: their laptop is isolated, their account was reset.
5. The detection team reads the evidence and verdict to tune or add rules. Quality review, weeks later, reads why it was closed or escalated.

> **tip:** Write times in UTC with the date. Paste the exact queries; do not describe them. Keep "checked and clean" separate from "not checked". In many notes, the most useful sentence is the one that says what you did not look at.

**Predict:** You have triaged a suspicious sign-in for 40 minutes. You are fairly sure it is an attacker, but you have not found what the session did. Your time box was 30 minutes. Do you escalate now, or keep investigating until you know the impact?

*Answer:* Escalate now, with a note that says exactly that. State the likely compromise, your confidence (medium to high) and why. List the actions already taken (did you revoke sessions?). Add the open question "what did the session access".

NIST's criteria explicitly allow assumed characteristics. Incident response has more access and more people, so it can widen the search. Waiting for certainty gives attackers hours they should not have.

**Quiz:** Which case-note summary lets an incident lead act fastest?
A. "Weird stuff on a laptop, see the logs"
B. "Malware alert. Ran some queries. Looks bad."
C. "FIN-LT-042 ran a malicious macro at 09:15 UTC; an unknown device signed in as the user at 09:41. Host isolated, sessions revoked. Need IR to scope the account's access."
D. A copy of the full raw logs with no summary

*Answer:* C. "FIN-LT-042 ran a malicious macro at 09:15 UTC; an unknown device signed in as the user at 09:41. Host isolated, sessions revoked. Need IR to scope the account's access.". This summary states what happened, when, and to what. It says how sure the analyst is, what the analyst already did and what they need now. The other options force the reader to redo the triage.

**Quiz:** Why should a case note list what was checked and found clean?
A. To make the note longer
B. Because auditors only read negative results
C. It should not; only findings belong in a note
D. Because negative results mark the edge of the scope: others do not repeat those checks, and they see exactly which checks to extend

*Answer:* D. Because negative results mark the edge of the scope: others do not repeat those checks, and they see exactly which checks to extend. "No other host contacted the IP in 7 days of proxy logs" is a scope boundary. Without that line, IR either repeats the search, or wrongly assumes that someone searched more broadly.

## Lesson 14: Talking to users, owners and leaders during an investigation

Analysts spend a surprising share of the day talking to people. Some examples: a user who may have been phished, an owner whose server you want to isolate, an incident lead who needs a two-line summary, and a manager who wants to know whether to worry. Four rules cover most of these conversations.

**1. Use a channel the attacker cannot control.** If an account may be compromised, the attacker may also control its mail, its chat and even its phone number (after a SIM swap). Contact people through a number from the HR record, or in person. Ron Plesco is a cybercrime lawyer at the firm DLA Piper. Plesco told NPR about investigations where attackers were "watching your email, they're compromising your phone calls or your Zooms" while defenders planned their response.

**2. No blame, ever.** The user who clicked is your best witness. They are also the next person to report a phish. The NCSC warns that blame or punishment for clicking does not work, and that it stops people from reporting mistakes. Say what happened, what you did and what they need to do. Then thank them.

**3. Write for the audience.** Each reader needs something different:

- A system owner needs the actions and the impact on their system.
- An incident lead needs scope and confidence.
- Leadership needs impact, decisions, and when they will hear next.

Start every update with the bottom line. Keep what is known separate from what is unknown. Give the time of the next update, even if nothing changes.

**4. Think about who may hear it.** The NCSC notes that insider threat work is sensitive, and that it should be kept separate from routine monitoring. The person you would normally call could be the suspect. In that case, do not call them: go first to the incident lead, HR and legal.

Label what you share. The [Traffic Light Protocol](https://www.first.org/tlp/) (TLP) uses traffic-light colours to mark how far information may travel. FIRST (the Forum of Incident Response and Security Teams) maintains the TLP. The labels are:

- TLP:RED: named recipients only.
- TLP:AMBER+STRICT: within the organisation.
- TLP:AMBER: within the organisation and its clients, on a need-to-know basis.
- TLP:GREEN: within a community.
- TLP:CLEAR: anyone.

```
# Call script (to the number in the HR record, never one the alert supplied)
"Hi Ana, this is Sam from the security team. You can check this call
by phoning the IT service desk and asking for the SOC. We saw a
sign-in to your account at 09:41 UTC today from a device we do not
recognise. Was that you?  [listen]  Thanks. Nothing you did is a
problem; you helped by answering. We have signed your account out
everywhere and you will need a new password. Please do not approve
any sign-in prompt you did not start. We will call again by 14:00."

# Stakeholder update (to incident lead and leadership)  TLP:AMBER+STRICT
BOTTOM LINE: One Finance laptop and one account compromised via a
  malicious attachment at 09:15 UTC. Contained at 09:55. No evidence yet
  of data leaving; account access review in progress.
KNOWN: ...      UNKNOWN: ...      DECISION NEEDED: none / <decision>
NEXT UPDATE: 14:00 UTC, or sooner if scope changes.
```
*Two templates: a call script for the user, and a stakeholder update. Both say what is known, what was done, what is needed, and when the next contact will be.*

**Animation: Who hears what, and when, during case C-312 (synthetic)**
1. 10:02. The analyst calls the user on the HR-listed number, explains how to verify the call, and asks one clear question. The user confirms they opened the invoice and did not sign in at 09:41.
2. 10:05. Escalation with the case note. The incident lead declares an incident and takes ownership; the SOC keeps watching for the indicators.
3. 10:20. The system owner (end-user IT) hears what was done to the laptop and why: isolated, not wiped, because IR needs the evidence.
4. 11:00. The incident lead, not the analyst, briefs leadership: bottom line, known and unknown, decisions needed, next update at 14:00.
5. Afterwards the analyst closes the loop with the user: what happened, that they helped, and what to watch for. That conversation is what makes the next report come in early.

**Real communication under pressure.** Colonial Pipeline's CEO told the Senate that the company "proactively reached out" to the FBI on the morning of the attack. Within hours, the company scheduled a debrief call with the FBI and CISA. The company also shared indicators of compromise with law enforcement.

Uber published a plain-language security update within days. The update said what happened, how Uber responded, what the impact was, and who Uber believed was responsible. Neither company knew everything when it spoke. Both said what they knew and what they were still checking. An analyst should follow the same pattern in every internal update.

> **warn:** Never let a message from an attacker decide who you trust. A chat message that says "I'm from IT, please approve the prompt" is exactly what the Lapsus$ actors sent, according to the CSRB. The same rule applies inside the SOC. Verify urgent requests to disable monitoring or grant access through a second channel.

**Quiz:** You suspect an employee is copying customer data to a personal cloud account. Who do you contact first?
A. The employee, to hear their side
B. Their manager, by email
C. The incident lead and, through them, HR and legal, keeping the case need-to-know
D. The whole security team channel

*Answer:* C. The incident lead and, through them, HR and legal, keeping the case need-to-know. Possible insider cases are sensitive. If you contact the employee or a wide channel, you can warn the suspect, harm an innocent person, or break legal process. The NCSC advises keeping insider threat work separate for exactly these reasons.

**Quiz:** Which first line suits an update to leadership at hour two of an incident?
A. "We have run 140 queries across 6 data sources."
B. "Attack by a sophisticated nation-state."
C. "One laptop and one account compromised; contained; no evidence yet of data loss; next update 14:00 UTC."
D. "Too early to say anything."

*Answer:* C. "One laptop and one account compromised; contained; no evidence yet of data loss; next update 14:00 UTC.". Put the bottom line first: impact, containment status, what is still unknown, and when leaders will hear next. Activity counts tell leaders nothing. Attribution without support misleads them. Silence leads to rumours.

## Lesson 15: SOAR playbooks: what to automate and what to keep human

A **playbook** is the agreed sequence of steps for one kind of alert or incident. A **runbook** usually means the detailed, step-by-step instructions for one task. **SOAR** (security orchestration, automation and response) platforms run playbooks as code:

- *Orchestration* means connecting tools through their APIs: the SIEM, the EDR, the identity provider and the ticketing system.
- *Automation* means running steps without a person.
- *Response* means taking actions, such as revoking a session.

The pressure to automate is real. In the SOUPS 2015 study, analysts sent hundreds of near-identical "please re-image your device" emails by hand every day. Only the username and hostname changed. Then an L2 analyst scripted the emails in their own time. The authors found that automation happened through *reflection*: analysts reviewed procedures periodically to find repetitive steps. They also found that automation freed skilled analysts for "more sophisticated investigations".

The Python for security course covered how to write such scripts safely. This lesson covers what the scripts should and should not do.

The NCSC calls runbooks "a contentious subject". The NCSC notes that scripted steps can "limit the level of genuine investigation". Yet guidance on "which log sources to examine, which systems to investigate and who to contact" is extremely useful. Here is a practical split.

**Automate** the steps that are repetitive, fast and safe to repeat:

- enrichment (lesson 5),
- de-duplication,
- opening tickets (NIST suggests automatic ticket creation for certain alerts),
- collecting evidence,
- notifying the right queue,
- low-risk, reversible actions on low-value targets.

**Keep a human** wherever judgement or impact is high:

- anything destructive or hard to undo,
- actions on executives, production servers or break-glass accounts (emergency admin accounts),
- verdicts on novel activity,
- every conversation with a user.

A good pattern is *the robot prepares, a human decides*. The playbook gathers evidence and proposes the containment steps. Then an analyst approves the steps with one click.

```
# Illustrative format, not any vendor's syntax
name: suspicious-mfa-push-storm
trigger:
  rule: mfa_push_storm          # 5+ denied or ignored pushes in 10 min
steps:
  - id: enrich
    action: lookup
    with: [identity, asset_owner, past_alerts_30d, ip_reputation]
  - id: open_case
    action: create_ticket
    with: {queue: soc-l1, severity: "{{ alert.severity }}"}
  - id: approved_after_storm
    action: branch
    if: "{{ alert.then_approved }}"
    then: contain
    else: ask_user
  - id: ask_user
    action: notify_user
    channel: phone_number_from_hr_record   # never reply in the same session
    template: did_you_try_to_sign_in
    timeout: 30m
    on_timeout: contain
    on_denied: contain           # "it was not me"
    on_confirmed: record
  - id: contain
    action: require_approval      # a human decides; the robot prepares
    approver: soc-l2-on-call
    proposes:
      - revoke_sessions: "{{ alert.user }}"
      - reset_password: "{{ alert.user }}"
      - block_new_mfa_enrolment: "{{ alert.user }}"
    never_for: [break_glass_accounts]
  - id: record
    action: append_case_note
    always: true
```
*playbook.yaml: a push-storm playbook in an illustrative YAML format (not any vendor's syntax). Look at the approval gate, the out-of-band channel (a phone number from the HR record) and the never_for list.*

**Animation: The push-storm playbook running on two alerts**
1. Run 1: a push storm for ana.silva followed by an approval. The trigger fires and enrichment adds identity, owner, past alerts and IP reputation in seconds.
2. then_approved is true: skip asking and go straight to containment, because a session may already exist.
3. The playbook proposes: revoke sessions, reset the password, block new MFA enrolment. The on-call L2 analyst reviews the evidence and approves. The robot prepared, a human decided.
4. Every step, including the approval and who gave it, is appended to the case note automatically.
5. Run 2: a storm with no approval. The playbook phones the user via the HR-listed number. They answer: "Yes, that was me; my phone was in another room." Same laptop and IP as usual, so the analyst closes it as benign with that note.
6. Run 3 would be a timeout: no answer in 30 minutes means containment is proposed anyway. Silence is not consent, and not proof of innocence either.

Automation has its own failure modes, and an attacker can aim at them:

- **Automation acts on input that an attacker controls.** Suppose a playbook auto-blocks any IP named in an alert. An attacker can trick the playbook into blocking a partner's address, or your own DNS resolver. Keep a never-block list, and require approval for anything shared.
- **Automation trusts enrichment, even when enrichment is wrong.** A playbook that auto-closes on "benign reputation" closes the case on an attacker who uses a CDN. A playbook that auto-escalates on "malicious reputation" escalates last year's IP (lesson 5).
- **Automation fails silently.** An expired API key turns enrichment into empty fields. Alert on playbook errors, as you would for any other log source that goes quiet.
- **Automation hides the reasoning.** If the playbook decides, the note must say what the playbook checked and why.

OASIS publishes a format for sharing playbooks between organisations and tools. OASIS (Organization for the Advancement of Structured Information Standards) is a standards body. The format is [CACAO](https://docs.oasis-open.org/cacao/security-playbooks/v2.0/security-playbooks-v2.0.html), Collaborative Automated Course of Action Operations, a JSON format for security playbooks.

**Quiz:** Which step is the best candidate for full automation with no human approval?
A. Disabling the CEO's account on a push-storm alert
B. Isolating a production database server on an EDR alert
C. Adding identity, asset owner and past-alert context to every new identity alert
D. Closing alerts whose destination IP has a benign reputation

*Answer:* C. Adding identity, asset owner and past-alert context to every new identity alert. Enrichment is repetitive and fast, and it is harmless if it is wrong: it only adds context for a human. The other steps are high-impact (the CEO account, a production database), or they rely on reputation data that can easily be wrong (lesson 5).

**Quiz:** A playbook automatically blocks at the firewall every source IP that triggers a brute-force alert. What is the main risk?
A. Attackers or simple misconfigurations can make it block addresses you depend on, such as shared carrier IPs or partners. Your own automation then becomes a denial of service
B. Firewalls cannot block IPs automatically
C. It makes the SOC too fast
D. Brute-force alerts are always false positives

*Answer:* A. Attackers or simple misconfigurations can make it block addresses you depend on, such as shared carrier IPs or partners. Your own automation then becomes a denial of service. Input that others control drives the trigger, and IPs are shared (lesson 5). Put limits on the action: never-block lists, expiry times, and approval for anything that is not clearly hostile and clearly yours to block.

## Lesson 16: Metrics, burnout and the analyst's ethics

Organisations measure their SOCs, and the measures shape behaviour. Here are the common measures, as defined in [the incident management guide of Atlassian, the company behind Jira](https://www.atlassian.com/incident-management/kpis/common-metrics):

- **MTTA**, mean time to acknowledge: how long it takes to "recognize or respond to" an alert or incident.
- **MTTR**: Atlassian notes that it can mean mean time to repair, recovery, resolve or respond. Always say which one you mean, and where the clock starts and stops.

SOCs add their own metrics. One is the **false positive rate** (false positives divided by alerts closed). Others are the number of true positives found, and alerts per analyst per shift. The script below computes these metrics for a synthetic week. It also shows why a mean alone misleads.

```
from statistics import mean, median

# SYNTHETIC: one week of closed alerts
# (minutes to acknowledge, minutes to close, verdict)
closed = [(2, 9, "fp"), (3, 12, "fp"), (3, 7, "btp"), (4, 15, "fp"),
          (5, 30, "tp"), (5, 11, "fp"), (6, 8, "btp"), (7, 14, "fp"),
          (8, 20, "fp"), (240, 300, "tp")]   # one alert sat over a weekend

tta = [a for a, _, _ in closed]
ttc = [c for _, c, _ in closed]
verdicts = [v for _, _, v in closed]
print(f"MTTA {mean(tta):.1f} min, median {median(tta)} min")
print(f"mean time to close {mean(ttc):.1f} min, median {median(ttc)} min")
fp_rate = verdicts.count("fp") / len(verdicts)
print(f"false positive rate {fp_rate:.0%}, true positives {verdicts.count('tp')}")
```
*metrics.py: mean and median time to acknowledge and close, and the false positive rate, for ten synthetic alerts.*

```
MTTA 28.3 min, median 5.0 min
mean time to close 42.6 min, median 13.0 min
false positive rate 60%, true positives 2
```
*Output. One alert sat over a weekend, and it drags the MTTA from about 5 minutes to 28.*

**Animation: Minutes to acknowledge, ten alerts (synthetic)**
1. Nine alerts acknowledged within 8 minutes. The tenth, a true positive, sat for 240 minutes over a weekend.
2. Mean 28.3 minutes, median 5. Neither number alone says the important thing: one true positive waited four hours. Report the median, a high percentile and the worst case for true positives.
3. Minutes to close for the same alerts: median 13, mean 42.6. The fast closes were mostly false positives. Speed is only good if the verdicts are right.

People game metrics when someone judges them on those metrics. In the SOUPS study, an L1 analyst said: "I think we are just working to generate numbers for higher management." A senior manager wanted something else: "If you tell me you processed some thousands of events over a month that does not tell anything interesting to me". For that manager, a case that led to new detections would be interesting.

Good SOC reporting pairs a few numbers with short stories of what the team found and what improved. Useful numbers include the median time to acknowledge true positives, the false positive rate per rule, and coverage gaps.

**Burnout.** The same study models burnout as a vicious cycle. The cycle connects four parts of what the authors call *human capital*: skills, empowerment, creativity and growth. Low-skilled hires get little trust, so they are not empowered. Without empowerment they cannot be creative, so they do not grow, so they stay low-skilled. Repetitive work with no reflection "exhausts the analysts".

The study suggests three remedies:

- Empower analysts gradually.
- Automate repetitive work through reflection.
- Choose metrics that reflect real value.

The NCSC adds rotation across intelligence, rule writing and incident handling, to avoid "triage fatigue".

**Ethics: the access you hold.** A SOC can read mail metadata, browsing logs, sign-in locations and file activity for everyone. The NCSC's SOC guidance expects requests like "Can you tell me what employee x was doing all day". The guidance says that answering "might not fall within the remit of the security operations centre". The guidance suggests operating principles such as these:

- Work within the law, regulation and policy.
- Collect or search sensitive data "only ... in order to detect malicious, suspicious or abusive behaviour".
- Keep data only as long as needed.

In practice:

- **Least access**: query only what the case needs, and only for cases assigned to you.
- **Purpose**: curiosity about a colleague or a celebrity customer is never a reason to look. Neither is a manager's request outside a formal process.
- **Accountability**: your own queries should be logged and reviewable, just like the activity of the users you watch. The NCSC also recommends that SOC services sit in a separate security domain. With that separation, a compromised admin cannot quietly edit the audit trail.
- **Discretion**: what you see in an investigation stays need-to-know.

> **key:** The analyst's job, in short: answer each alert with evidence, quickly and in order of risk. Write the answer down so others can act on it and check it. Use the access that makes this work possible only for that purpose.

**Practice legally.** These free or freemium platforms let you triage realistic alerts in safe labs:

- [Blue Team Labs Online](https://blueteamlabs.online/): investigations for defenders, with free and paid tiers.
- [LetsDefend](https://letsdefend.io/): you investigate attacks inside a simulated SOC.
- [CyberDefenders](https://cyberdefenders.org/): blue team labs for SOC work and DFIR (digital forensics and incident response).
- [TryHackMe](https://tryhackme.com/): its SOC Level 1 learning path.

Pair each lab with the habits from this course: the four triage questions, UTC timelines, and a written case note for every verdict.

**Quiz:** A new rule lets analysts bulk-close alerts from noisy rules. After the change, your SOC's MTTA improved from 20 to 6 minutes. What should you check before you celebrate?
A. Nothing; faster is better
B. Whether analysts still find true positives, how fast they acknowledged them, and whether bulk closures carry reasons that quality review can check
C. Whether the analysts are working longer hours
D. Whether the SIEM clock is correct

*Answer:* B. Whether analysts still find true positives, how fast they acknowledged them, and whether bulk closures carry reasons that quality review can check. Speed can improve when analysts look less. The metric that matters is how quickly the SOC caught real attacks, and whether closures are still based on evidence. This is the gaming risk that the SOUPS study describes.

**Quiz:** A manager asks you for a list of the websites their employee visited last week, "to check if they're working". There is no case number. What do you do?
A. Run the query; managers can see their team's data
B. Run it but only share the top ten sites
C. Ask the employee for permission first
D. Decline, and point them to the formal process (HR and legal). The SOC's access exists to detect malicious or abusive behaviour, not for performance monitoring outside a sanctioned process

*Answer:* D. Decline, and point them to the formal process (HR and legal). The SOC's access exists to detect malicious or abusive behaviour, not for performance monitoring outside a sanctioned process. This request is the NCSC's example almost word for word. Monitoring for performance is a separate matter that policy governs. If you use SOC access for performance monitoring outside that process, you break the limits of least access and purpose.

## Sources

- [NIST SP 800-61r3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NCSC: Building a Security Operations Centre, Detection practices](https://www.ncsc.gov.uk/collection/building-a-security-operations-centre/detection/detection-practices)
- [NCSC: Building a Security Operations Centre, Designing an operating model](https://www.ncsc.gov.uk/collection/building-a-security-operations-centre/operating-model/designing-an-operating-model)
- [NCSC: Building a Security Operations Centre, Incidents](https://www.ncsc.gov.uk/collection/building-a-security-operations-centre/incidents)
- [Sundaramurthy et al., A Human Capital Model for Mitigating Security Analyst Burnout (SOUPS 2015)](https://www.usenix.org/conference/soups2015/proceedings/presentation/sundaramurthy)
- [Microsoft Sentinel: Navigate and triage incidents (classification)](https://learn.microsoft.com/en-us/azure/sentinel/incident-navigate-triage)
- [Microsoft Defender for Cloud Apps: Anomaly detection policies (impossible travel)](https://learn.microsoft.com/en-us/defender-cloud-apps/anomaly-detection-policy)
- [Microsoft Sysinternals: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE: ATT&CK Design and Philosophy](https://attack.mitre.org/docs/ATTACK_Design_and_Philosophy_March_2020.pdf)
- [MITRE ATT&CK T1621: Multi-Factor Authentication Request Generation](https://attack.mitre.org/techniques/T1621/)
- [MITRE ATT&CK T1490: Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/)
- [AWS GuardDuty: IAM finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
- [AWS GuardDuty: Remediating potentially compromised AWS credentials](https://docs.aws.amazon.com/guardduty/latest/ug/compromised-creds.html)
- [AWS CloudTrail: Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [RFC 6269: Issues with IP Address Sharing](https://www.rfc-editor.org/rfc/rfc6269.txt)
- [MaxMind: Geolocation accuracy](https://support.maxmind.com/hc/en-us/articles/4407630607131-Geolocation-Accuracy)
- [US Senate Commerce Committee: A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [Uber: Security update (September 2022)](https://www.uber.com/us/en/newsroom/security-update/)
- [Cyber Safety Review Board: Review of the attacks associated with Lapsus$ and related threat groups](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [CISA and FBI AA23-320A: Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [Okta Security: Cross-Tenant Impersonation, Prevention and Detection](https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection)
- [Wired: The Untold Story of SolarWinds, the Boldest Supply-Chain Hack Ever](https://www.wired.com/story/the-untold-story-of-solarwinds-the-boldest-supply-chain-hack-ever/)
- [Testimony of Joseph Blount, Colonial Pipeline CEO, US Senate HSGAC, June 8, 2021](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [Mandiant: UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
