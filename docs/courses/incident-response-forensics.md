# Incident response and digital forensics

Run an incident from declaration to postmortem: the NIST and SANS lifecycles, containment trade-offs, evidence and chain of custody, Windows, Linux and memory forensics, timelines, recovery and disclosure.

Security · Core · 17 lessons · about 204 minutes · https://devdump.katkode.com/courses/incident-response-forensics

Why it matters: The IR lifecycle, containment, disk and memory forensics, timelines and blameless postmortems.

Prerequisites: [Security operations: alert triage and investigation](https://devdump.katkode.com/courses/soc-alert-triage.md), [Malware and reverse engineering](https://devdump.katkode.com/courses/malware-reverse-engineering.md)

## What you will learn

- Explain the difference between an event, an adverse event and an incident, and when to declare one
- Map NIST SP 800-61r3 (CSF 2.0), 800-61r2 and SANS PICERL onto each other and run the first hour of a response
- Choose a containment action and explain its trade-offs for evidence, tipping off and business impact
- Collect evidence in order of volatility, hash it and keep a chain of custody record
- Read key Windows, Linux and memory artefacts and say what each does and does not prove
- Build a UTC timeline from mixed sources, including local-time and FILETIME timestamps
- Plan eradication and recovery: rebuild versus clean, double krbtgt reset, validated backups
- Work the ransom, sanctions and notification decisions (GDPR 72 hours, SEC Item 1.05) and run a blameless review

## Lesson 1: Events, alerts and incidents: when does it become an incident?

Picture one Monday at a mid-sized company. Before lunch its systems record millions of **events**: logins, software updates, web requests. Five of them reach a human:

1. One user mistypes a password once.
2. Windows installs the monthly updates on 900 laptops.
3. Antivirus reports that Mimikatz (a well-known credential-dumping tool) ran on one workstation, but it is set to *monitor mode*, so it only logged it.
4. A web server is slow because of a marketing campaign.
5. A government agency phones to say your customers' card numbers are for sale online.

Which of these is an *incident*? This course is about what happens from that question onward: **incident response (IR)**, managing and ending a security incident, and **digital forensics**, establishing the facts from evidence in a way that can stand scrutiny. Together the field is called **DFIR** (digital forensics and incident response).

The vocabulary comes from **NIST** (the US National Institute of Standards and Technology), whose **SP 800-61** (Special Publication 800-61) is the standard IR guide. Its April 2025 update, Revision 3, defines:

- **Event**: any observable occurrence involving computing assets (a login attempt, an update, a request).
- **Adverse event**: an event with a negative consequence, whatever the cause (power failure, attack).
- **Incident**: an occurrence that *actually or imminently jeopardizes*, without lawful authority, the confidentiality, integrity or availability of information or a system, or violates security policy or law. NIST quotes this from **FISMA**, the US Federal Information Security Modernization Act of 2014.

An **alert** is an event that a tool decided a human should look at; triage (your previous course) decides whether it is an adverse event and then whether it meets the incident definition. A **CSIRT** (computer security incident response team) is the group that then takes over.

**Animation: From millions of events to one declared incident**
1. Everything starts as an event. Most are routine; a detection rule turns a few into alerts.
2. Triage (the previous course) validates each alert. Most are benign or false positives and stop here.
3. Some are adverse events. Only those that meet the plan's criteria are declared incidents, which starts the IR plan, roles and clocks.
4. Many incidents never come through your own alerts: an outside party tells you. NIST asks for a way to receive and take such reports seriously.

**Predict:** Back to the five Monday events. Which ones should be declared incidents, using the NIST definition?

*Answer:* Events 3 and 5. Event 3 is malicious code that actually ran on a company machine: integrity is already lost, whatever the antivirus mode. Event 5 is a credible outside report of data theft: confidentiality is lost even though you have no alert of your own. Events 1, 2 and 4 are events (4 is even an adverse one) but nothing jeopardizes the system without authority.

Both 3 and 5 are real. The HSE (Ireland's Health Service Executive) saw event 3 in March 2021; Target saw event 5 in December 2013.

**Target, 2013.** A US Senate committee's staff report, citing Bloomberg Businessweek, says Target's FireEye malware detection system raised alerts when attackers installed data-theft malware on 30 November and 2 December, and that its Symantec antivirus flagged the same server around Thanksgiving (28 November). The alerts were not acted on. Target told Congress it learned of the breach when the US Department of Justice contacted it on 12 December; about 40 million card accounts were exposed.

**HSE, 2021.** The independent post-incident review by PwC (a professional services firm) found that on 31 March antivirus detected Cobalt Strike (a commercial attack-simulation tool that criminals widely abuse) and Mimikatz on the first infected workstation but was in monitor mode, and that on 13 May the security provider emailed about unhandled threat events on at least 16 systems; the response was to ask for servers to be restarted. Conti ransomware ran on 14 May. In both cases the signal existed weeks earlier; what was missing was the decision to call it an incident.

```
def should_declare(e):
    """True if a validated adverse event meets the plan's incident criteria."""
    return any([
        e.get("confirmed_malicious_code_ran"),       # e.g. Mimikatz executed
        e.get("unauthorised_access_confirmed"),      # valid login, not the user
        e.get("data_left_the_network"),
        e.get("service_down_by_attack"),
        e.get("third_party_report_credible"),        # FBI, partner, researcher
    ])

alerts = [
    {"name": "one failed login"},
    {"name": "AV: Mimikatz seen, monitor mode", "confirmed_malicious_code_ran": True},
    {"name": "DOJ: your card data is for sale", "third_party_report_credible": True},
]
for a in alerts:
    print(f'{a["name"]:34} declare={should_declare(a)}')
```
*Declaration criteria written down in advance turn "is this bad enough?" into a quick check. The criteria here are an example; your plan defines its own.*

> **warn:** An incident starts when the attacker acts, not when you declare it. The HSE intrusion began on 18 March 2021 and was declared on 14 May. The gap (dwell time) is what your logs, memory and timeline work must reach back across.

> **key:** Declaring is a decision with consequences: it starts the plan, assigns an incident commander and may start legal clocks. Write the criteria down beforehand so that nobody has to be brave at 2 a.m.

**Quiz:** Antivirus in monitor mode logs that Mimikatz ran on a finance PC. Nothing else is known yet. What is the best classification?
A. An incident: unauthorised code ran, so integrity is already jeopardized
B. A routine event, because the tool did not block anything
C. An adverse event to keep watching, with no declaration until data is lost
D. A false positive until a second tool confirms it

*Answer:* A. An incident: unauthorised code ran, so integrity is already jeopardized. The NIST definition covers occurrences that actually or imminently jeopardize integrity or confidentiality. Credential-dumping code running on a host already does. Waiting for data loss is how the HSE detection on 31 March became a nationwide outage on 14 May.

**Quiz:** Which statement about a third-party report (for example from law enforcement) is right?
A. It should be ignored until your own monitoring confirms it
B. It is only relevant for public companies
C. It can be the first and only signal of an incident, so the plan needs a way to receive and assess such reports
D. It replaces the need for internal detection

*Answer:* C. It can be the first and only signal of an incident, so the plan needs a way to receive and assess such reports. NIST SP 800-61r3 recommends mechanisms for third parties to report possible incidents and says such reports should be taken seriously. Target first learned of its breach from the Department of Justice.

## Lesson 2: The IR lifecycle: NIST 800-61r3, CSF 2.0 and SANS PICERL

An IR lifecycle is a shared map: everyone, from the analyst to the CEO, can say "we are containing" and mean the same thing. Two maps dominate, and they describe the same loop with different words.

From 2012 to 2025 the standard was **NIST SP 800-61 Revision 2**, with four phases: *Preparation*; *Detection and Analysis*; *Containment, Eradication and Recovery*; and *Post-Incident Activity*, with an arrow from the last back to the first. You will still see it in many plans and job descriptions.

**Revision 3 (April 2025)** replaced it. It reorganises IR around the six *functions* of the **NIST Cybersecurity Framework (CSF) 2.0** and publishes the result as a *Community Profile* (a baseline of CSF outcomes for a shared purpose). The six functions:

- **Govern (GV)**: risk strategy, expectations and policy are set and monitored.
- **Identify (ID)**: current cybersecurity risks are understood.
- **Protect (PR)**: safeguards are in use.
- **Detect (DE)**: possible attacks and compromises are found and analysed.
- **Respond (RS)**: action is taken on a detected incident.
- **Recover (RC)**: affected assets and operations are restored.

Govern, Identify and Protect are *preparation*: broader risk management that supports IR. Detect, Respond and Recover are the response itself. Lessons learned flow through **Improvement (ID.IM)**, a category inside Identify, and feed every function, at any time rather than only at the end.

**Animation: NIST SP 800-61r3: incident response on top of CSF 2.0**
1. Bottom layer: Govern, Identify and Protect. NIST says these are not part of the response itself; they are the preparation that makes a response possible.
2. Top layer, left: Detect. Adverse events are found and analysed, and an incident is declared. Alert triage lives here.
3. Respond: manage the incident, analyse it, communicate, contain and eradicate. Most of this course is here.
4. Recover: restore systems from clean sources, verify them, declare the end of recovery and write the after-action report.
5. Lessons from every function go to Improvement (the dashed green lines in NIST's figure) and change all functions. Revision 3 says share lessons as soon as they are found.

The other common model comes from the **SANS Institute** (its name stands for SysAdmin, Audit, Network, Security, per [its About page](https://www.sans.org/about/)), a security training company. Its *Incident Handler's Handbook* (Patrick Kral, 2012) uses six phases, remembered by their initials as **PICERL**:

1. **Preparation**: team, plan, tools, training.
2. **Identification**: decide whether an event is an incident and gather the facts.
3. **Containment**: short-term containment (stop the spread now), then a *system back-up* (a forensic image before anything is wiped), then long-term containment (temporary fixes while clean systems are built).
4. **Eradication**: remove the attacker's artefacts and the root cause.
5. **Recovery**: return systems to production, tested and monitored.
6. **Lessons learned**: report and meeting, as soon as possible (the handbook suggests within two weeks).

How the three line up (Revision 3's Table 1 maps r2 onto CSF; the PICERL column is our alignment):

- PICERL *Preparation* = 800-61r2 *Preparation* = CSF *Govern, Identify, Protect*.
- PICERL *Identification* = r2 *Detection and Analysis* = CSF *Detect* (plus Improvement).
- PICERL *Containment, Eradication, Recovery* = r2 *Containment, Eradication and Recovery* = CSF *Respond* and *Recover* (plus Improvement).
- PICERL *Lessons learned* = r2 *Post-Incident Activity* = CSF *Identify: Improvement*.

NIST itself says organisations should use whichever model suits them. What matters is that your plan names one so that everyone uses the same words.

```
# NIST SP 800-61r3 Table 1, plus SANS PICERL phases mapped onto it
R2_TO_CSF = {
    "Preparation": ["Govern", "Identify (all)", "Protect"],
    "Detection & Analysis": ["Detect", "Identify (Improvement)"],
    "Containment, Eradication & Recovery": ["Respond", "Recover", "Identify (Improvement)"],
    "Post-Incident Activity": ["Identify (Improvement)"],
}
PICERL_TO_R2 = {
    "Preparation": "Preparation",
    "Identification": "Detection & Analysis",
    "Containment": "Containment, Eradication & Recovery",
    "Eradication": "Containment, Eradication & Recovery",
    "Recovery": "Containment, Eradication & Recovery",
    "Lessons learned": "Post-Incident Activity",
}
for phase, r2 in PICERL_TO_R2.items():
    print(f"{phase:16} | {r2:36} | {', '.join(R2_TO_CSF[r2])}")
```
*The mapping as data. Translating between models matters when your plan uses one and your IR retainer or regulator uses another.*

> **key:** Revision 3's main shift is not new phases but a new framing: IR is part of everyday cybersecurity risk management, and improvement is continuous rather than a meeting at the end.

**Quiz:** Under NIST SP 800-61r3, which CSF 2.0 functions make up the incident response itself (the top layer of the model)?
A. Govern, Identify, Protect
B. Identify, Protect, Detect
C. Respond and Recover only
D. Detect, Respond, Recover

*Answer:* D. Detect, Respond, Recover. Detect, Respond and Recover are the response. Govern, Identify and Protect are preparation activities that support it, and Improvement (inside Identify) carries lessons learned.

**Quiz:** In the SANS PICERL model, why does containment include a "system back-up" step before long-term containment?
A. To restore the user's files faster
B. To take a forensic image of affected systems before they are wiped or rebuilt, preserving evidence
C. Because backups are required before any patch
D. To test the backup software

*Answer:* B. To take a forensic image of affected systems before they are wiped or rebuilt, preserving evidence. The handbook places a forensic image (it names commercial forensic imaging tools such as FTK (Forensic Toolkit) and EnCase) before wiping and reimaging, so the evidence survives for prosecution or for the lessons-learned analysis.

## Lesson 3: Preparation: plan, people, contacts, retainers and logs

Everything you will need in the first hour of an incident has to exist before the incident. At 02:00, with email encrypted, nobody can draft a policy, sign a contract with a forensic firm or turn on logging retroactively.

A tiny example: the HSE's post-incident review describes staff losing email and networked phones the moment the ransomware ran. They switched to mobile and analogue phones, fax and face-to-face meetings, and some used personal email accounts and devices, which months later became a data-protection clean-up job of its own. The review also found the HSE *did not have a documented cyber incident response plan* and had not exercised one.

What preparation contains, from NIST SP 800-61r3 and r2:

- **An IR policy**: management commitment, scope, definitions of event and incident, roles and *authorities* (who may disconnect or shut down systems), and how to prioritise and rate severity.
- **A plan and playbooks**: a playbook is a step-by-step procedure for one scenario (ransomware, stolen credentials). Revision 3 suggests writing them for the most common incident types and for emergency tasks such as rebuilding the main authentication platform.
- **Roles beyond the security team**: leadership, incident handlers, IT, legal, public affairs, human resources, physical security and asset owners.
- **A contact list** with backups for each person, phone numbers, and how to verify a caller's identity, plus law enforcement and outside IR teams.
- **A retainer**: a contract with an IR firm, signed in advance. The HSE review recommends pre-agreed legal terms (such as non-disclosure agreements) so partners can start immediately.

**Out-of-band (OOB) communication** means a channel that does not depend on the systems under attack: a phone bridge, a separate chat tenant, personal phones with an agreed group, paper. It matters for two reasons. Your normal channels may be down (HSE), and an intruder may be reading them. CISA (the US Cybersecurity and Infrastructure Security Agency) told SolarWinds victims to build an operational security plan, shared over OOB channels, with a call tree and guidance on what normal business may still run on the suspect network.

NIST r2 also describes a **war room** (a central place for coordination) and a **jump kit**: a ready-packed case with a forensic laptop, blank media, trusted tools, chain-of-custody forms and evidence bags, never borrowed for other work.

**Logging ready before you need it.** Investigations look backwards. The HSE attacker was inside for 57 days (18 March to 14 May 2021). Every log source you have keeps data for some number of days, then overwrites it. If a source keeps less than the dwell time, the start of the story is gone before anyone looks. The fix is cheap compared with the incident: forward logs to a central store with retention longer than a plausible dwell time, and check it.

```
from datetime import date

# HSE 2021: first infection to ransomware (PwC post-incident review)
dwell = (date(2021, 5, 14) - date(2021, 3, 18)).days
print("dwell time:", dwell, "days")

retention_days = {          # synthetic example estate
    "DC Security log (local)": 3, "firewall": 7, "web proxy": 14,
    "EDR telemetry": 30, "SIEM (central copy)": 90,
}
for source, days in retention_days.items():
    verdict = "covers it" if days >= dwell else "GONE before you look"
    print(f"{source:24} {days:4} days  {verdict}")
```
*Compare each log source's retention with a realistic dwell time. The estate is synthetic; the 57 days are the HSE's.*

**Animation: Log retention against a 57-day dwell time (synthetic estate)**
1. Days of history each source keeps, against the 57 days the HSE attacker was inside. Only the central copy reaches back to the first infection.
2. After preparation: every source is forwarded to central storage kept for 120 days, so the whole intrusion is still on record when the investigation starts.

> **warn:** A plan that has never been exercised is a guess. The HSE review recommends testing plans against a catastrophic ransomware scenario in which all IT, all security tools and all usual communication channels are unavailable for weeks.

**Quiz:** Why should the incident bridge for a suspected intrusion run on an out-of-band channel?
A. Because corporate chat is too slow
B. Because regulators require it
C. Because the usual channels may be down, and an intruder with access may be reading them
D. Because out-of-band channels are encrypted and corporate ones are not

*Answer:* C. Because the usual channels may be down, and an intruder with access may be reading them. Both reasons appear in real cases: the HSE lost email and phones, and CISA warned SolarWinds victims that the actor may watch defenders' activity, so remediation plans should be shared out of band.

**Quiz:** Your EDR keeps 30 days of telemetry and your SIEM 14 days. A partner reports that your credentials were sold on a forum six weeks ago. What is the consequence?
A. The earliest attacker activity is probably no longer in any log, so scoping will rely on disk and memory artefacts and the partner's information
B. None, because the EDR can still see the attacker
C. You can recover the old telemetry from the EDR vendor in all cases
D. You must restore the SIEM from backup

*Answer:* A. The earliest attacker activity is probably no longer in any log, so scoping will rely on disk and memory artefacts and the partner's information. Six weeks is about 42 days, longer than either retention window. Whatever happened at the start has aged out; some artefacts on disk that reach further back, such as the master file table and Amcache, and external information become the main sources.

## Lesson 4: Declaring, severity, the incident commander and the first hour

Declaring an incident is the moment the organisation switches from routine work to the IR plan. NIST SP 800-61r3 describes the steps that surround it: *triage and validate* the report (is it really an incident?), *estimate severity and urgency*, *categorise* it (data breach, ransomware, account takeover, denial of service), and designate an **incident lead** for each incident.

A concrete case: a SOC analyst sees a domain administrator account log in to 40 servers in ten minutes at 03:00, from a workstation in accounts payable. It is validated (the admin is asleep and confirms by phone), categorised (account compromise, possible ransomware staging) and given a severity. Severity decides who is woken up.

NIST r2 offered three factors for severity, still widely used:

- **Functional impact** on the business: none, low (lost efficiency), medium (a critical service lost for some users), high (a critical service lost for all users).
- **Information impact**: none, privacy breach (personal data accessed or taken), proprietary breach, integrity loss (data changed or deleted).
- **Recoverability**: regular (predictable with existing resources), supplemented (needs more resources), extended (unpredictable, needs outside help), not recoverable (for example data already published).

Revision 3 adds asset criticality, the stage of the attacker's activity and who the attacker seems to be. Most organisations turn these into a few severity levels (SEV1 to SEV4) with a paging rule for each.

```
# Factor names follow NIST SP 800-61r2 tables 3-2 to 3-4; the scoring is ours.
FUNCTIONAL = {"none": 0, "low": 1, "medium": 2, "high": 3}
INFORMATION = {"none": 0, "privacy": 2, "proprietary": 2, "integrity": 2}
RECOVERY = {"regular": 0, "supplemented": 1, "extended": 2, "not recoverable": 3}

def severity(functional, information, recoverability):
    score = (FUNCTIONAL[functional]
             + max((INFORMATION[i] for i in information), default=0)
             + RECOVERY[recoverability])
    if score >= 6: return "SEV1: page incident commander, execs, legal now"
    if score >= 4: return "SEV2: incident commander within 30 min"
    if score >= 2: return "SEV3: handle in business hours"
    return "SEV4: track as a ticket"

print(severity("low", [], "regular"))                       # adware on one laptop
print(severity("medium", ["privacy"], "supplemented"))       # HR share copied
print(severity("high", ["privacy", "integrity"], "extended"))  # ransomware
```
*The three factors are NIST's; the weights and thresholds are an example. The point is that the mapping is written down before the incident.*

The **incident commander (IC)** holds the overall picture and makes decisions. Google's SRE (site reliability engineering) book describes its incident management as based on the **Incident Command System**, the structure emergency services use to run fires and disasters, and lists separate roles:

- **Incident command**: assigns work, removes roadblocks, and by default holds every role not delegated.
- **Operations**: the only people changing systems during the incident.
- **Communication**: the public face of the response; regular updates to stakeholders and the incident document.
- **Planning**: longer-term needs, hand-offs, tracking what was changed so it can be reverted.

A *live incident document*, kept by a scribe, records facts and actions with times. NIST r3 asks that these records be kept with their integrity preserved. NIST also separates **escalation** (more resources or time) from **elevation** (involving higher management).

**Animation: Incident command: one decision maker, delegated roles**
1. At declaration the IC holds every role. That is fine for a minute and fails within an hour.
2. The IC delegates hands-on work. Only operations changes systems, which keeps evidence and rollback under control.
3. Communications and a scribe take the talking and writing load off the IC and keep the timeline of decisions.
4. Legal joins early (notification duties, privilege). High-impact calls such as shutting down a business service are elevated to executives.

**The first hour**, assembled from NIST, CISA's ransomware guide and the SRE book:

1. Validate and declare; name the IC and a scribe; open the incident document and the OOB bridge.
2. Set the severity and page the people it requires; call the retainer firm if needed.
3. **Preserve before you change**: capture memory and volatile data on key hosts (lessons 6 to 8) before rebooting or cleaning them.
4. Scope: look for the same indicators of compromise (IOCs: hashes, addresses, names that mark the intrusion) and persistence on *other* hosts too. NIST warns that skipping this underestimates the incident's magnitude.
5. Decide initial containment (next lesson) and record who decided, when and why.
6. Tell legal, and start a list of possible notification duties (lesson 15).

> **key:** The IC decides and coordinates; they should not also be the person typing commands. When the IC is debugging, nobody is commanding.

**Quiz:** In the SRE incident model, who should be making changes to production systems during an incident?
A. Anyone who spots a fix
B. The incident commander personally
C. Whoever the executives choose
D. Only the operations team, coordinated by the IC

*Answer:* D. Only the operations team, coordinated by the IC. The SRE book says the operations team should be the only group modifying the system during an incident. Uncoordinated changes destroy evidence, collide with each other and make rollback impossible.

**Quiz:** An incident takes all payroll processing down for every employee, no data appears to be stolen, and the restore time is unpredictable without outside help. Using the NIST r2 factors, how would you describe it?
A. Functional impact low, information impact privacy, recoverability regular
B. Functional impact high, information impact none, recoverability extended
C. Functional impact medium, information impact integrity, recoverability not recoverable
D. It cannot be rated until the root cause is known

*Answer:* B. Functional impact high, information impact none, recoverability extended. A critical service lost for all users is high functional impact; nothing accessed or altered is information impact none; unpredictable time that needs outside help is extended. Rating does not wait for root cause.

## Lesson 5: Containment: isolate, watch, disable, block, and the trade-offs

**Containment** means preventing the incident from expanding (NIST's definition). It buys time to plan eradication. A small example: an attacker has a remote-control session on one laptop. You can unplug that laptop in a second, but if they already hold a domain administrator's password, unplugging one laptop contains nothing.

The usual options:

- **Isolate a host**: EDR (endpoint detection and response) tools can cut a machine off the network except for the EDR's own connection, so responders can still collect from it.
- **Disable or reset accounts** the attacker uses.
- **Block at the network**: firewall rules for attacker IP addresses, DNS blocks for their domains, closing the VPN (virtual private network) profile they came in through.
- **Take services or whole networks offline**, at the switch if many subnets are affected (CISA's ransomware guide).
- **Watch instead of cutting**: redirect the attacker to a sandbox and observe.

NIST r2 lists the criteria for choosing: potential damage and theft, the need to preserve evidence, service availability, time and resources, effectiveness (partial or full), and duration (an emergency workaround for four hours, a temporary fix for two weeks, a permanent solution).

Three traps recur:

- **Tipping off the attacker.** CISA advises isolating systems in a coordinated way and using OOB channels; otherwise the actor may move laterally to keep access or deploy ransomware early.
- **Dead-man switches.** RFC 3227 and NIST both warn that disconnecting a host can trigger malware that notices it is offline and wipes data or evidence.
- **Watching too long.** NIST says monitoring an attacker delays containment, should be cleared with legal first, and is dangerous: the attacker can escalate access or harm others while you watch.

**Animation: Containment decision points with stakeholders**
1. Validated: a stolen admin account is active on three servers. The analyst escalates; the IC opens the OOB bridge.
2. Decision 1: watch or cut? Watching may reveal the attacker's tools and goal, but NIST says check feasibility with legal and accept the risk of escalation.
3. Decision 2: coordinated containment. Everything happens in one window so the attacker cannot react to the first move.
4. Decision 3 is elevated: stopping a business service affects revenue, so the authority sits with the executive named in the IR policy.
5. Execution is reported back with times for the scribe. Containment now has an expiry, which forces a follow-up decision.

**Accounts are subtler than they look.** Disabling an Active Directory account stops new logons, but Kerberos tickets already issued stay valid until they expire. Microsoft's documentation gives 10 hours as the default maximum lifetime of a user ticket. Microsoft also warns that a disabled user may keep reaching services with service tickets issued before the account was disabled, and a password reset does not revoke issued tickets either. So disable *and* reset the password (that makes the stolen password useless), isolate the hosts the attacker is using, look for accounts the attacker created, and remember that an attacker who reached domain administrator may hold keys that survive both (the krbtgt reset in lesson 13).

```
Import-Module ActiveDirectory

# 1. Stop new logons with the stolen service account
Disable-ADAccount -Identity svc_backup

# 2. Change its password, so the stolen one is useless once re-enabled
Set-ADAccountPassword -Identity svc_backup -Reset `
  -NewPassword (Read-Host -AsSecureString 'New password')

# 3. Scope: accounts created in the last 7 days (intruders often add one)
Get-ADUser -Filter * -Properties whenCreated |
  Where-Object whenCreated -gt (Get-Date).AddDays(-7) |
  Select-Object SamAccountName, whenCreated, Enabled

# 4. Scope: who is in Domain Admins right now (nested groups too)
Get-ADGroupMember 'Domain Admins' -Recursive | Select-Object SamAccountName
```
*PowerShell with Microsoft's ActiveDirectory module. Steps 1 and 2 change state, so they are run by operations on the IC's instruction and logged; 3 and 4 only read.*

**Colonial Pipeline, 7 May 2021.** CEO Joseph Blount testified to the US Senate that an employee found a ransom note on an IT system just before 05:00, and the control-centre supervisor ordered the pipeline stopped to keep the malware from reaching the **OT** (operational technology: the systems that physically run the pipeline). Shutdown began about 05:55 and all 5,500 miles were stopped by 06:10, about 15 minutes. Blount said that every employee has stop-work authority when safety is at risk, and that the company did not yet know where the attack came from or its scope, so stopping everything was the surest containment. The cost was a multi-day fuel disruption on the US East Coast; lines returned to service on the evening of 12 May.

**Predict:** Your EDR can isolate the first infected laptop with one click. You suspect, but have not confirmed, that the attacker also has a server foothold. What happens if you click now?

*Answer:* You contain one host and announce your discovery. An attacker who notices (their session drops) may switch to the server foothold, change tools, or start the destructive stage early, and you have not yet found the other footholds to cut at the same moment.

Usually better: capture memory from the laptop, spend a short, bounded time scoping (same indicators on other hosts, the accounts used), then contain everything found in one coordinated window. If damage is actively happening (encryption running, data leaving), contain immediately anyway.

> **warn:** Isolating a host is not the same as stopping damage on it. NIST's example: a process that pings a remote host and, when the ping fails after disconnection, encrypts the disk. Capture what you need first when you can.

**Quiz:** Which is the strongest reason NIST gives against prolonged "watch the attacker" containment?
A. The attacker can escalate access or compromise other systems while you watch, and the organisation may be liable
B. It is illegal everywhere
C. It produces too much log data
D. Attackers always notice monitoring

*Answer:* A. The attacker can escalate access or compromise other systems while you watch, and the organisation may be liable. NIST calls delayed containment dangerous because the attacker could escalate unauthorised access or compromise other systems, and recommends discussing any sandbox strategy with legal first.

**Quiz:** You disable a compromised user account at 10:00. At 13:00 the account still accesses a file server. Which explanation fits best?
A. Disabling accounts does nothing in Active Directory
B. The file server ignores account status
C. A Kerberos ticket issued before 10:00 is still within its lifetime (10 hours by default)
D. The attacker re-enabled it, which is the only possible cause

*Answer:* C. A Kerberos ticket issued before 10:00 is still within its lifetime (10 hours by default). Tickets already issued stay valid until they expire, by default up to 10 hours for user tickets. Neither disabling nor a password reset revokes them, so also isolate the hosts and sessions involved, and check whether the attacker has other accounts or higher privileges.

## Lesson 6: Evidence first: the order of volatility (RFC 3227)

Some evidence lives for nanoseconds, some for years. Turn a computer off and its RAM (random-access memory) is gone: running processes, open network connections, decrypted data, malware that never touched the disk. The disk survives, but every program you run on the live system changes it a little.

**RFC 3227**, *Guidelines for Evidence Collection and Archiving* (Brezinski and Killalea, 2002), sets the rule: collect from the most volatile to the least volatile. An **RFC** (Request for Comments) is a document in the series that defines Internet standards and practices; this one is a *Best Current Practice* (BCP 55).

RFC 3227's example order for a typical system:

1. Registers and cache.
2. Routing table, ARP cache (Address Resolution Protocol: which IP address maps to which hardware address), process table, kernel statistics, memory.
3. Temporary file systems.
4. Disk.
5. Remote logging and monitoring data relevant to the system.
6. Physical configuration and network topology.
7. Archival media.

Its other principles are just as practical: keep detailed notes with dates and times; note the difference between the system clock and UTC (Coordinated Universal Time); minimise changes, including file *access times*; collect first, analyse later; do not shut down until collection is complete; do not trust the system's own programs; run tools from read-only media.

**Animation: RFC 3227 order of volatility (rank, not measured lifetime)**
1. Rank 7 is most volatile. Bars show order only, not measured time: register contents change every instant, archives last years.
2. Following the RFC: memory and live state are captured first (registers are rarely practical), then temporary files, then the disk image.
3. Remote logs and topology are collected next. They change more slowly, but log rotation still erases them on its own schedule.
4. The mistake: shutting down first. Memory, live state and tmpfs (often RAM-backed) are lost; a shutdown script planted by the attacker may also run.

In practice responders capture a full memory image first (lesson 8), then run a short list of commands that record live state, writing everything to an external evidence drive, never to the suspect disk. RFC 3227 puts memory and the process table in the same tier; capturing memory first means the later commands' own footprint is not in the image. Write down every command and the time you ran it; the Unix `script` program can record a transcript, as the RFC suggests.

```
#!/bin/sh
# Run from the responder's read-only USB; write ONLY to the evidence drive.
# Use the USB's trusted static binaries, not the suspect's (RFC 3227).
PATH=/mnt/usb/bin; export PATH
OUT=/mnt/evidence/case42/web01
mkdir -p "$OUT"
{
  echo "== collector clock (UTC), compare with a trusted clock"; date -u
  echo "== uptime: seconds since boot";            cat /proc/uptime
  echo "== interfaces and addresses";              ip addr
  echo "== routing table";                         ip route
  echo "== ARP / neighbour cache";                 ip neigh
  echo "== sockets with owning process";           ss -tunap
  echo "== process table as a tree, full cmdlines"; ps auxwwf
  echo "== who is logged in, recent logins";       who; last -F | head -50
  echo "== loaded kernel modules";                 lsmod
} > "$OUT/volatile.txt" 2>&1
sha256sum "$OUT/volatile.txt" > "$OUT/volatile.txt.sha256"
```
*A Linux volatile-data snapshot. Every command only reads. The output and its SHA-256 hash go to the evidence drive. The first lines record the clock, so later you can correct for drift.*

> **warn:** RFC 3227 names programs to avoid on a live suspect system, such as `tar` or `xcopy`, because they update the access time of every file they touch, overwriting evidence of what the attacker read.

> **tip:** CISA's ransomware guide says to power devices down only if you cannot disconnect them from the network, and notes this loses evidence in volatile memory. Isolation keeps the machine running for collection.

**Quiz:** You can do one of these first on a compromised Linux server. Which follows RFC 3227?
A. Image the disk, then dump memory
B. Capture memory and live network and process state to an external drive, then image the disk
C. Copy /var/log with tar, then reboot to remove the malware
D. Shut down cleanly to protect the filesystem, then image the disk

*Answer:* B. Capture memory and live network and process state to an external drive, then image the disk. Memory and live state are more volatile than the disk, so they come first. Rebooting or shutting down destroys them, and tar changes access times.

**Quiz:** RFC 3227 asks you to record the difference between the system clock and UTC. Why?
A. To meet a legal formatting rule
B. Because UTC is more secure
C. To detect whether the attacker changed the time zone
D. So that timestamps from this system can be aligned with other sources when building a timeline

*Answer:* D. So that timestamps from this system can be aligned with other sources when building a timeline. Timelines merge events from many machines. A server whose clock is 4 minutes fast puts its events in the wrong order relative to the firewall unless you record and correct the drift.

## Lesson 7: Hashing evidence and keeping a chain of custody

Evidence is only useful if you can show two things: that it has not changed since you collected it, and who had it at every moment. The first is done with a **cryptographic hash**, the second with a **chain of custody** record.

A hash function turns any amount of data into a fixed-size fingerprint. Change one bit of a 500 GB disk image and the fingerprint changes completely. **SHA-256** (Secure Hash Algorithm, 256-bit output, from the SHA-2 family that NIST standardises in [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)) is the usual choice today. NIST SP 800-86 (2006, on integrating forensics into IR) said MD5 or SHA-1; both now have practical collision attacks, and NIST has said SHA-1 should be [phased out by 2030](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm).

SP 800-86's procedure for imaging: compute the hash of the original media and record it *before* imaging; image; hash the copy and compare; then hash the original again to show imaging did not alter it. RFC 3227 adds: make a second copy of your evidence copy and do the analysis on that, because analysis changes access times.

**Chain of custody** (RFC 3227, section 4.1) documents where, when and by whom evidence was found and collected; who handled or examined it and when; who had custody and how it was stored; and every transfer, with shipping numbers if it travelled. NIST r2 adds the details of the item itself (serial number, hostname, MAC and IP addresses) and the time zone of each timestamp.

**Animation: Hashing an image and appending custody records**
1. The image is opened read-only ('rb'). Opening evidence for writing, even by accident, could change it.
2. It is hashed in 1 MiB blocks, so memory use stays small even for a 500 GB disk image.
3. The digest is a 64-hex-character fingerprint of every byte.
4. Each custody record has a UTC time, the item ID, the action, the person and the hash at that moment.
5. Records are appended as JSON lines, never rewritten, so history cannot silently change.
6. A transfer to the evidence locker is a second record, by a second person, with the hash recomputed.
7. Verification compares the current hash with the hash at acquisition.
8. Appending one byte to the image and calling verify again (not part of the script shown): the hash no longer matches.

The script above ran on a synthetic 25-byte "image"; the hashes shown are its real output. In a real case the custody log is also protected (stored on write-once media or in a system with its own audit trail) and the evidence itself goes into a locked store with a sign-in sheet. Commercial forensic suites record much of this automatically, but the information required is the same.

NIST r3 makes a practical point: formal chain-of-custody procedures are not used for every incident (most malware incidents never reach court), but all collected incident data is still evidence and its integrity and provenance should be preserved. You rarely know on day one which incident will end in a lawsuit, a regulator's inquiry or an insurance dispute.

> **key:** Hash at collection, hash at every transfer, analyse only copies. A hash that matches the one recorded at acquisition is what lets you say "this is exactly what we took from the machine".

**Quiz:** Six months later, a lawyer asks you to prove the memory image used in your report is the one taken from WKS-07. What answers that?
A. The custody log: who acquired it and when, each transfer, and the SHA-256 recorded at acquisition matching the image's hash today
B. The file name contains WKS-07
C. The file's modification date
D. Your memory of the day

*Answer:* A. The custody log: who acquired it and when, each transfer, and the SHA-256 recorded at acquisition matching the image's hash today. Names and dates are easy to change. A hash recorded at acquisition, matched today, plus an unbroken record of who held it, is the standard RFC 3227 and NIST describe.

**Quiz:** Why does RFC 3227 tell you to analyse a copy of your evidence copy?
A. Analysis tools usually require two copies
B. To save disk space
C. Analysis can change the data (for example file access times), and the evidence copy must stay as acquired
D. Because the first copy is always corrupted

*Answer:* C. Analysis can change the data (for example file access times), and the evidence copy must stay as acquired. Opening and searching files changes metadata such as access times. Working on a second copy keeps the evidence copy, and its hash, exactly as acquired.

## Lesson 8: Acquisition: memory, disk images, cloud snapshots and logs

**Acquisition** is making a faithful copy of evidence. There are four kinds you will meet in almost every serious case.

**Memory.** A raw image of physical RAM. Tools: **WinPmem** (open-source physical memory acquisition for Windows, maintained by Velocidex), **LiME** (Linux Memory Extractor, a loadable kernel module), and **AVML** (Acquire Volatile Memory for Linux, a Microsoft tool shipped as a single static binary, so nothing has to be compiled on the suspect host). Volatility, the analysis framework in lesson 11, does not acquire memory; its documentation points to such tools.

**Disk.** NIST SP 800-86 separates a *logical backup* (copies files and folders) from **bit-stream imaging** (a bit-for-bit copy of the whole medium, including free space and slack space, where deleted data lingers). For evidence that may go to court, it says to take a bit-stream image. A **write-blocker**, hardware or software, sits between the evidence drive and the imaging computer and prevents any write to the evidence. Classic tools include `dd` (Unix block copier) and FTK Imager (a Windows imager); hashes before and after prove the copy (lesson 7).

**Cloud.** You usually cannot pull a cloud disk out of a server, but you can take a **snapshot**: a point-in-time copy of a volume, for example an [Amazon EBS snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html). CISA's ransomware guide says to snapshot cloud volumes for later forensic review. A disk snapshot does not include the VM's memory.

**Logs.** Export before they roll over: CISA lists Windows Security logs and firewall log buffers among evidence that is highly volatile or limited in retention.

**Animation: Acquisition paths into the evidence store**
1. Memory first: trusted tools run from the responder's USB and write the image to external media, not the suspect disk.
2. Event logs are exported before they roll over and copies already in the SIEM are preserved.
3. The disk is removed (or the machine booted from responder media) and imaged through a write-blocker, so the evidence cannot change.
4. Cloud: snapshot the volume through the provider's API. Memory needs a separate capture inside the VM before it is stopped.
5. Everything is hashed and logged before it goes into the evidence store.

```
# Run as admin from the responder drive E:. Memory first: it changes fastest.
E:\tools\winpmem_mini_x64.exe E:\case42\WKS-07\memory.raw

$o = 'E:\case42\WKS-07'
(Get-Date).ToUniversalTime().ToString('o') | Out-File "$o\clock.txt"

# Processes with parent and full command line (a snapshot of the tree)
Get-CimInstance Win32_Process |
  Select-Object ProcessId, ParentProcessId, Name, CommandLine, CreationDate |
  Export-Csv "$o\processes.csv" -NoTypeInformation

# Network connections and which process owns each
Get-NetTCPConnection |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess |
  Export-Csv "$o\tcp.csv" -NoTypeInformation

# Recently resolved names (fades within minutes to hours)
Get-DnsClientCache | Export-Csv "$o\dns.csv" -NoTypeInformation

# Export whole event logs before they roll over
wevtutil epl Security "$o\Security.evtx"
wevtutil epl System   "$o\System.evtx"

# Hash everything collected, for the custody record
Get-FileHash -Algorithm SHA256 "$o\*" | Export-Csv "$o\hashes.csv" -NoTypeInformation
```
*A Windows live-response sequence. Apart from writing to the responder's drive E:, every step only reads. wevtutil epl exports a log to an .evtx file; Get-FileHash defaults to SHA-256.*

At scale, responders use an agent that can run these collections on thousands of hosts at once. **Velociraptor**, an open-source DFIR tool, is a common example: its documentation covers collecting forensic artefacts, volatile state and files across a fleet, and quarantining hosts. Whatever the tool, the principles stay the same: trusted tools, external output, hashes, notes with times.

> **warn:** Encryption changes the plan. If a disk uses BitLocker or another full-disk encryption, an image taken after power-off is unreadable without the recovery key. Capture what you need from the running system, or make sure the key is in your hands before you shut it down.

**Quiz:** Which statement about a cloud volume snapshot is right?
A. It includes the virtual machine's memory
B. It cannot be used as evidence
C. It must be taken after terminating the instance
D. It is a point-in-time copy of the disk; memory must be captured separately before the VM is stopped

*Answer:* D. It is a point-in-time copy of the disk; memory must be captured separately before the VM is stopped. A volume snapshot copies the disk. Memory lives only in the running VM, so capture it first if it matters, and do not terminate the instance before collection.

**Quiz:** Why does SP 800-86 prefer a bit-stream image over a logical backup when evidence may go to court?
A. It is faster
B. It copies free space and slack space too, where deleted files and fragments remain
C. It compresses better
D. Logical backups cannot be hashed

*Answer:* B. It copies free space and slack space too, where deleted files and fragments remain. A logical backup copies only current files and folders. A bit-stream image copies every bit of the medium, including unallocated space and slack space (the unused tail of a file's last cluster), where deleted evidence may still sit.

## Lesson 9: Windows artefacts: event logs, Prefetch, Amcache, Shimcache, MFT

When one program runs on Windows it leaves footprints in several places at once. Each footprint answers a slightly different question (did it exist? did it run? when? how often? does it come back at boot?), and none is perfect alone. Investigators call these records **artefacts**.

You know the event logs from *windows-for-security*: 4624 (logon), 4688 (process created, when auditing is on; command lines need a separate policy), 7045 (service installed), 1102 (audit log cleared). Here are the others.

- **Prefetch.** To speed up launches, Windows records what each program loads. Files live in `C:\Windows\Prefetch`, named `PROGRAM.EXE-HASH.pf`. Per the docs of libscca (a Prefetch-parsing library), they store a run count and last run times: one in older formats, up to eight from Windows 8. Since Windows 10 they are compressed. Workstation evidence of execution, with times; Windows Server has Prefetch off by default.
- **Amcache** (an application inventory hive). `C:\Windows\AppCompat\Programs\Amcache.hve` is a registry-format file (a *hive*). Kaspersky researchers describe it recording paths, publishers, sizes and SHA-1 hashes of executables (over the first 31,457,280 bytes only), and warn it is [not a true execution log](https://securelist.com/amcache-forensic-artifact/117622/): some entries come from scans, not runs.
- **Shimcache** (Application Compatibility Cache; a *shim* is a compatibility fix Windows can insert for old programs). Mandiant notes entries for files that were [never executed](https://cloud.google.com/blog/topics/threat-intelligence/caching-out-the-val/), so read it as "this file existed here"; Windows writes it to the registry only at shutdown or reboot.

- **Run keys and services** (registry and 7045): persistence, the program comes back at logon or boot.
- **The MFT** (master file table) of NTFS: every file has at least one entry holding its size, timestamps and location ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)). Two attributes each hold four times (created, modified, MFT entry modified, accessed): `$STANDARD_INFORMATION` (SI), which Explorer shows, and `$FILE_NAME` (FN), maintained by the kernel. Forensic tools label the four as **MACB** (modified, accessed, changed, born). *Timestomping* (MITRE ATT&CK T1070.006) changes timestamps to blend a file in, most often the SI ones; SI times much older than FN times are a classic red flag.

**Animation: One program run, many footprints**
1. A dropped tool runs once at 09:18 and installs persistence. Each place on the map records part of that story.
2. Presence: the MFT shows the file and its times; Shimcache and Amcache show it was on this host, Amcache with a SHA-1 to look up.
3. Execution: 4688 (if auditing is on) gives the time, parent and user; Prefetch gives run count and last run times.
4. Persistence: a Run key or a new service (7045) means it will come back. Eradication must find every one of these.
5. Even if the attacker deletes upd.exe and clears the Security log (1102), Prefetch, Amcache and the MFT still hold traces. Corroborate across sources.

```
# Read-only triage queries (on a live host or a mounted copy's exported logs)

# Process creation, last 24 h (needs process-creation auditing turned on)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688;
    StartTime=(Get-Date).AddDays(-1)} | Select-Object -First 20 TimeCreated, Message

# Services installed (7045) and audit log cleared (1102)
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102} -MaxEvents 5

# Run keys: programs started at every logon
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run',
                 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'

# Prefetch: newest first. File time = roughly the last run
Get-ChildItem C:\Windows\Prefetch\*.pf |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 20 Name, LastWriteTime
```
*Read-only triage queries. On a real case, parse copies of Prefetch, Amcache.hve and the MFT from the disk image with forensic tools (for example The Sleuth Kit and Autopsy, open-source disk-image analysers) rather than browsing the live system.*

> **warn:** A Shimcache or Amcache entry alone does not prove the program ran. Mandiant showed Shimcache entries created just by browsing a folder on some Windows versions. Look for corroboration: Prefetch, 4688, Sysmon, EDR telemetry.

**Quiz:** A suspicious EXE appears in Shimcache, and nowhere else: no Prefetch file, no 4688 event, no EDR record. What can you conclude?
A. It definitely ran
B. Shimcache is unreliable, so ignore it
C. It existed on the host at some point, but execution is not proven
D. The attacker must have deleted the Prefetch file

*Answer:* C. It existed on the host at some point, but execution is not proven. Shimcache can record files that were present but not executed. Treat it as evidence of presence and look for other execution artefacts before concluding it ran.

**Quiz:** A file's `$STANDARD_INFORMATION` creation time is 2019, but its `$FILE_NAME` creation time is last Tuesday, the day of the intrusion. What is the most likely explanation?
A. The file was timestomped: its user-visible times were changed to look old
B. Normal NTFS behaviour for every file
C. The disk clock was wrong in 2019
D. The file was restored from a 2019 backup, so it is safe

*Answer:* A. The file was timestomped: its user-visible times were changed to look old. ATT&CK T1070.006 notes that `$SI` is the attribute most often modified because it is changeable from user mode, while `$FN` is maintained by the kernel. A large mismatch is a classic sign of tampering, worth corroborating.

## Lesson 10: Linux artefacts: shell history, auth logs, cron, systemd, timestamps

Linux keeps fewer automatic records of *what ran* than Windows does. A Linux investigation leans on logs, configuration files and file timestamps, and on knowing their limits. You met the persistence locations in *linux-for-security*; here we read them as evidence on a disk image.

**Shell history.** Bash keeps commands in memory and, *when the shell exits*, writes them to `~/.bash_history` (the file named by HISTFILE). Lines carry timestamps only if HISTTIMEFORMAT was set. So a session that was killed, run with history disabled or still open leaves no history on disk, and an empty file proves nothing. A live session's history may still be in memory.

**Authentication logs.** On Debian and Ubuntu, sshd and sudo write to `/var/log/auth.log`; on Red Hat family systems to `/var/log/secure`; on systemd systems also to the journal, which can be read from an image with `journalctl --directory`. Classic syslog lines such as `Mar  2 05:31:17 web01 sshd[2211]: ...` have **no year and no time zone**: they are in the server's local time, a trap we return to in the timeline lesson.

**Scheduled code.** Cron tables (`/etc/crontab`, `/etc/cron.d`, per-user crontabs under `/var/spool/cron`) and systemd unit files (`/etc/systemd/system`) are where persistence hides; their contents and timestamps both matter.

**File timestamps** (from the inode(7) manual):

- **atime**: last access. Mount options can stop it being updated, so it is often unreliable.
- **mtime**: last modification of the contents.
- **ctime**: last *status change*, when the inode itself changed (contents, owner, permissions, link count, or timestamps being set).
- **btime**: birth (creation), available through `statx` where the filesystem records it.

The useful asymmetry: atime and mtime can be set to any value (ATT&CK T1070.006, timestomping), but setting them is itself a change to the inode, so ctime moves to *now*. A file whose mtime claims 2024 but whose ctime is the morning of the intrusion was probably backdated; package installs can also leave mtime older than ctime, so check package data.

**Animation: Timestamps of a planted unit file (synthetic, UTC)**
1. A legitimate unit for comparison: mtime and ctime both date from the 2025 package install.
2. 10:35 UTC: the attacker writes dbus-update.service. All three timestamps are the moment of creation.
3. 10:41: the attacker backdates it with touch to blend in. atime and mtime now say 2025, matching the real units.
4. But setting timestamps changed the inode, so ctime is 10:41 today. mtime far older than ctime on a unit file is a red flag.

```
# The disk image is mounted read-only at /mnt/web01 (ext4: -o ro,noload,
# so even the filesystem journal is not replayed onto the evidence).

# Logins: accepted and failed SSH, including rotated .gz logs
zgrep -h -E 'Accepted|Failed password' /mnt/web01/var/log/auth.log*

# Systemd journal from the image, in UTC
journalctl --directory=/mnt/web01/var/log/journal --utc \
  --since '2026-03-02 09:00 UTC' --until '2026-03-02 12:00 UTC'

# Shell history (written when each shell exits; may be missing)
cat /mnt/web01/root/.bash_history /mnt/web01/home/*/.bash_history

# Scheduled code: cron tables, and unit files whose inode changed (ctime)
# since the intrusion; backdating mtime cannot hide from this
ls -la /mnt/web01/etc/cron.d /mnt/web01/var/spool/cron/crontabs
find /mnt/web01/etc/systemd/system -type f -newerct '2026-03-02'

# All timestamps of one suspicious unit file
stat /mnt/web01/etc/systemd/system/dbus-update.service
```
*Run against a read-only mount of the disk image, never the live suspect. -newerct lists files whose inode changed (ctime) after a date, which backdating cannot hide; stat prints every timestamp of one file.*

> **tip:** Package managers can check installed files against their packages, which catches replaced system binaries even when the timestamps were faked. Point a trusted copy of the tool at the mounted image (`dpkg --root=/mnt/web01 --verify`, `rpm --root /mnt/web01 -Va`). It compares with the package database on the image, which an attacker with root could also have edited, so confirm hits against the original packages.

**Quiz:** A unit file in /etc/systemd/system that no package owns has mtime 2025-01-10 and ctime of this morning, 10:41, the hour of the intrusion. Nobody on the team touched it. What does this suggest?
A. The package was updated this morning
B. ctime is unreliable on Linux
C. The file was created in 2025 and only read this morning
D. Its timestamps were set back after it was written: the content's time is fake, the ctime is real

*Answer:* D. Its timestamps were set back after it was written: the content's time is fake, the ctime is real. Reading changes atime, not ctime. Setting mtime with touch or utime updates ctime to now, so a large mtime-before-ctime gap on a file that should not change is a classic sign of backdating. Confirm against package data.

**Quiz:** A compromised server's /root/.bash_history has no commands from the intrusion window. Which conclusion is justified?
A. The attacker never used a root shell
B. Nothing: history is written at shell exit, can be disabled or redirected, and may never have been saved
C. The history file must have been edited
D. Root logins are not recorded by Linux

*Answer:* B. Nothing: history is written at shell exit, can be disabled or redirected, and may never have been saved. Missing history is an absence of evidence, not evidence of absence. Look for other sources: auth logs, the journal, process accounting if enabled, file timestamps, and memory.

## Lesson 11: Memory forensics: processes, connections and injected code

RAM holds the present: every running process, its command line, open network connections, loaded code, and often data that exists on disk only in encrypted form. It also holds code that never touched the disk at all, which file-based antivirus cannot see.

**Volatility** is the standard open-source memory analysis framework, written in Python and maintained by the Volatility Foundation. Version 3 is current. You give it a memory image and a *plugin*; it finds the operating system's own data structures in the image and prints them. Plugin names are namespaced by OS, such as `windows.pslist` or `linux.pslist`.

The first plugins most analysts run on a Windows image:

- **windows.pslist**: lists processes by following the kernel's list of active processes.
- **windows.psscan**: *scans* the whole image for process structures. It can also find processes that have exited, or that were unlinked from the list to hide. A process in psscan but not pslist deserves a look.
- **windows.pstree**: the same processes as a parent and child tree (the process-tree reasoning from alert triage, now from memory).
- **windows.cmdline**: each process's command line.
- **windows.netscan**: network connections and listening sockets, with the owning process.
- **windows.malware.malfind**: per its documentation, lists process memory ranges that *potentially contain injected code*.

**Injected code**, as a concept: one process writes code into another's memory and runs it there, so the malicious logic hides inside a legitimate process name such as svchost.exe. In memory that usually looks like a region that is executable but backed by no file on disk. malfind flags such regions; an analyst confirms by extracting the bytes and applying the static analysis and YARA rules from the malware course.

**Animation: pslist and psscan disagree (synthetic image)**
1. pslist follows the kernel's active-process list: System, services, svchost (2264), EXCEL (3880), powershell (4312).
2. psscan searches the whole image for process structures and finds one more: PID 5120, rundll32.exe, child of the PowerShell process.
3. Either it already exited, or it was unlinked to hide. Its parent, 4312, was started by EXCEL.EXE: Office spawning PowerShell is the phishing pattern.
4. malfind flags an executable, file-less region inside svchost 2264: possible injected code, so 2264 is suspect too despite its normal name.

```
# Volatility 3 analyses an image; it does not capture one.
python3 vol.py -f WKS-07.raw windows.pslist     # walk the active-process list
#  PID   PPID  ImageFileName   CreateTime (UTC)
#  3880  3204  EXCEL.EXE       2026-03-02 09:16:22
#  4312  3880  powershell.exe  2026-03-02 09:16:40

python3 vol.py -f WKS-07.raw windows.psscan     # scan memory for process objects
#  5120  4312  rundll32.exe    2026-03-02 09:18:05   (not in pslist)

python3 vol.py -f WKS-07.raw windows.cmdline --pid 4312
#  4312  powershell.exe  powershell -nop -w hidden -enc <base64 omitted>

python3 vol.py -f WKS-07.raw windows.netscan
#  TCPv4  10.0.4.7:49822  203.0.113.50:443  ESTABLISHED  4312  powershell.exe

python3 vol.py -f WKS-07.raw windows.malware.malfind --pid 2264
#  2264  svchost.exe  0x1c0000  PAGE_EXECUTE_READWRITE  private, no file
```
*Volatility 3 commands with synthetic, shortened output. The connection to 203.0.113.50 (a documentation-only address) is what you would block and hunt for across the fleet.*

How memory findings flow back into the response: the process names, command lines, remote addresses and injected-region hashes become **IOCs** (indicators of compromise) to hunt on other hosts; the parent chain (EXCEL then powershell then rundll32) dates the initial access and points to the phishing email; and the remote address becomes a firewall block during containment. Memory also often holds the only copy of a script that ran from an encoded command line and never touched disk.

> **key:** Memory answers "what is running right now and talking to whom", which disk forensics cannot. That is why memory is captured first and why rebooting a suspect machine before capture is so costly.

**Quiz:** A process appears in windows.psscan output but not in windows.pslist. What is the right next step?
A. Investigate it: it may have exited, or it may have been unlinked from the active list to hide. Check its parent, times and command line
B. Ignore it; psscan produces false positives
C. Delete it from memory
D. Re-acquire memory because the image is corrupt

*Answer:* A. Investigate it: it may have exited, or it may have been unlinked from the active list to hide. Check its parent, times and command line. psscan finds process structures anywhere in the image, including exited or hidden ones. A mismatch is not proof of malice, but it is exactly the kind of difference worth explaining.

**Quiz:** Why might malware hidden by process injection survive a disk-only investigation?
A. Injected code always deletes the disk
B. Disk images cannot contain executables
C. The malicious code may live only in another process's memory, with no file on disk to scan
D. Injection only works on Linux

*Answer:* C. The malicious code may live only in another process's memory, with no file on disk to scan. With injection the malicious logic runs inside a legitimate process's memory and may never be written to disk. Only memory analysis (malfind-style checks, then extraction and scanning) sees it.

## Lesson 12: Building a timeline: super timelines, plaso and a worked merge

A timeline puts every timestamp you have, from every machine and source, on one axis, in one time zone (UTC). It is how an investigation turns hundreds of artefacts into a story: initial access, then execution, then lateral movement, then impact, with the gaps made visible.

A **super timeline** merges *all* timestamped artefacts from an image (file system MACB times, event logs, registry, browser history, Prefetch and more) rather than one source at a time. **Plaso** builds them; its documentation expands the name as a recursive acronym, *Plaso Langar Að Safna Öllu*, glossed as "super timeline all the things". Its tools: `log2timeline.py` extracts events from an image, directory or file into a Plaso storage file; `psort.py` filters, sorts and writes them out, with all times in UTC by default; `psteal.py` does both in one step. Output can be a CSV with a MACB column, and the Plaso storage file can be loaded into Timesketch, a collaborative timeline viewer.

Merging sources by hand teaches what the tools must handle:

- **Different clocks and formats.** Windows FILETIME counts 100-nanosecond intervals since 1 January 1601 UTC ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime)); Unix time counts seconds since 1 January 1970 UTC; syslog lines have neither year nor zone.
- **Local time.** A Linux server set to US Eastern (UTC minus 5 in early March) writes 05:31 for an event at 10:31 UTC.
- **Clock drift.** Record each system's offset from a trusted clock at collection (RFC 3227) and correct for it.

The script below merges six synthetic artefacts from four sources, converting each to UTC.

```
from datetime import datetime, timezone, timedelta
UTC = timezone.utc
EST = timezone(timedelta(hours=-5))  # web01 logs local time, no zone

def filetime(ft):  # 100 ns ticks since 1601-01-01 UTC
    return datetime(1601, 1, 1, tzinfo=UTC) + timedelta(microseconds=ft // 10)

events = []
def add(ts, host, src, what):
    events.append((ts.astimezone(UTC), host, src, what))

# 1. mail gateway export (ISO 8601, already UTC)
add(datetime.fromisoformat("2026-03-02T09:14:05+00:00"),
    "mail", "gateway", "invoice.xlsm delivered to ana")
# 2. Windows Security 4688 (SystemTime is UTC)
add(datetime.fromisoformat("2026-03-02T09:16:40+00:00"),
    "WKS-07", "4688", "EXCEL.EXE started powershell.exe")
# 3. Prefetch last run time (FILETIME)
add(filetime(134169166010000000),
    "WKS-07", "prefetch", "POWERSHELL.EXE last run")
# 4. firewall log (Unix epoch seconds)
add(datetime.fromtimestamp(1772443022, UTC),
    "fw", "firewall", "WKS-07 to 203.0.113.50:443")
# 5. auth.log line: no year, no zone, local clock
line = "Mar  2 05:31:17 web01 sshd[2211]: Accepted password for deploy"
ts = datetime.strptime("2026 " + line[:15], "%Y %b %d %H:%M:%S")
add(ts.replace(tzinfo=EST), "web01", "auth.log", line.split(": ")[1])
# 6. file birth time (btime) from stat; its mtime was backdated (epoch)
add(datetime.fromtimestamp(1772447702, UTC),
    "web01", "btime", "/etc/systemd/system/dbus-update.service")

for ts, host, src, what in sorted(events):
    print(ts.strftime("%H:%M:%SZ"), f"{host:6} {src:9} {what}")
```
*Runs as shown with Python 3.9+. Output: 09:14:05Z mail, 09:16:40Z 4688, 09:16:41Z prefetch, 09:17:02Z firewall, 10:31:17Z auth.log, 10:35:02Z btime.*

**Animation: Worked example: one intrusion, four sources (hours after 05:00 UTC)**
1. Naive merge: the auth.log line read as if it were UTC lands at 05:31, before the phishing email even arrived. The story makes no sense.
2. Normalised: auth.log is US Eastern (UTC minus 5), so 05:31 local is 10:31 UTC. The SSH login now follows the workstation compromise.
3. Add the unit file's birth time (10:35 UTC; its mtime was backdated): persistence on web01 four minutes after the login.
4. The gap from 09:17 to 10:31 UTC is now a question with a time window: how did they get the deploy password? Search WKS-07 memory and logs in that window.

**A real timeline: the HSE, 2021**, from the PwC review. 16 March: phishing email with a malicious Excel attachment. 18 March: the user opens it; the "Patient Zero" workstation is infected. 23 March: persistence created on it. 31 March: antivirus (monitor mode) detects Cobalt Strike and Mimikatz. 1 April to 6 May: no significant activity found. 7 May: first server compromise. 8 to 12 May: six voluntary and one statutory hospital compromised. 10 to 13 May: hospitals and the Department of Health spot activity; the provider emails about unhandled threats. 14 May about 01:00: Conti executed; 02:50: reports of encrypted systems; that day all HSE IT is shut down.

Laid out like this, the six weeks between the first alert (31 March) and the ransomware (14 May), inside an eight-week intrusion, are the finding.

> **warn:** Never mix time zones silently. Convert everything to UTC at ingestion and keep the original value and its assumed zone, so that a later correction (a server set to the wrong zone, a drifting clock) can be applied and explained.

**Quiz:** A Linux server's auth.log says `Mar  2 05:31:17` and the server's zone is US Eastern in early March (UTC minus 5). What is the UTC time?
A. 2 March 00:31:17 UTC
B. 2 March 10:31:17 UTC
C. 2 March 05:31:17 UTC
D. It cannot be determined because syslog has no year

*Answer:* B. 2 March 10:31:17 UTC. UTC minus 5 means local time is five hours behind UTC, so add five hours: 10:31:17 UTC. The year is missing too, which you fill from the case context (file dates, other logs).

**Quiz:** What does a super timeline add over looking at each log on its own?
A. It removes the need for memory forensics
B. It detects malware automatically
C. It fixes clock drift without any input
D. It merges all timestamped artefacts into one ordered view, so cause and effect across sources and hosts become visible

*Answer:* D. It merges all timestamped artefacts into one ordered view, so cause and effect across sources and hosts become visible. The value is correlation: an email, a process start, a firewall connection and a file creation on another host line up as one chain. Clock and zone issues still need your input.

## Lesson 13: Eradication and recovery: rebuild, credentials, krbtgt and backups

**Eradication** removes the attacker: their persistence, their tools, their accounts and the hole they came through (NIST: deleting malware, disabling breached accounts, mitigating every exploited vulnerability, across *all* affected hosts). **Recovery** restores systems to normal operation and proves they are clean.

The central choice is **clean or rebuild**. Cleaning (removing what you found) is fast but bets that you found everything. Rebuilding from trusted media and known-good images is slower but does not depend on that bet. NIST notes that against a sophisticated actor whose full tactics are unknown, organisations may go as far as replacing hardware. CISA's ransomware guide recommends rebuilding by business priority from pre-configured standard images (*golden images*) and infrastructure-as-code templates.

**SolarWinds, December 2020.** A backdoor in signed SolarWinds Orion updates gave an advanced persistent threat (APT) actor a foothold in many networks. CISA's Emergency Directive 21-01 ordered federal agencies to forensically image memory and host systems running the affected Orion versions (where they had the expertise), then disconnect or power them down, block their outside traffic, and remove attacker accounts and persistence. Then: treat every host Orion monitored as compromised, rebuild them from trusted sources, reset all credentials used by or stored in Orion, and reset the Kerberos ticket-granting account's password twice. CISA's advisory AA20-352A adds that once administrator credentials or SAML (Security Assertion Markup Language, used for single sign-on tokens) abuse is involved, fixing individual systems or accounts will likely not remove the actor.

**Why krbtgt, and why twice.** In Active Directory, Kerberos (named after the three-headed dog that guards the underworld in Greek myth) issues every user a *ticket-granting ticket* (TGT), encrypted with a key derived from the password of a special account, **krbtgt**. An attacker who steals that key can forge TGTs for any user (a "golden ticket"). Changing the password once is not enough. Microsoft's forest recovery guide notes that the account's password history holds the **two** most recent passwords and says to reset it **twice** so the old ones are cleared, waiting at least 10 hours between resets because that is the default maximum lifetime of user and service tickets. A stolen key keeps working until it has left that history, and the resets only help once the attacker's admin access is gone.

**Animation: krbtgt password history during a double reset**
1. Before: the domain accepts tickets under the current key K0 and the previous key. The attacker stole K0 and forges tickets with it.
2. First reset: K1 becomes current, K0 moves to the previous slot. Tickets made with K0 are still accepted.
3. Wait at least 10 hours so real users' tickets issued under K0 expire normally instead of failing all at once.
4. Second reset: K2 current, K1 previous. K0 is gone from the history, so every ticket forged with the stolen key is now rejected.

**Backups are part of recovery, not the end of it.** NIST r3 asks you to check restoration assets for indicators of compromise, corruption and other integrity problems *before* use (RC.RP-03), and to check restored systems again before putting them into production. CISA warns that ransomware actors often drop other malware first, which must be found before restoring, or you restore the attacker. CISA also recommends offline, encrypted backups, tested regularly, because many ransomware strains look for reachable backups and destroy them.

**Maersk and NotPetya, June 2017**, from Andy Greenberg's account in Wired. The shipping company found backups of almost all its servers, but none of its roughly 150 domain controllers: they synced with each other, so each was assumed to back up the others, and NotPetya wiped them all at once. One survived, in Ghana, offline because of a local power outage. With too little bandwidth to copy it, the drive was carried by a Ghanaian staffer to Nigeria and handed to a colleague who flew it to London. Chair Jim Hagemann Snabe later [said](https://www.ciodive.com/news/maersk-reconstructed-entire-it-infrastructure-in-10-days-following-nyetya/515755/) the company reinstalled 4,000 servers, 45,000 PCs and 2,500 applications in 10 days, and Maersk put the cost at USD 250 to 300 million.

```
import hashlib, pathlib

def sha256(p):
    return hashlib.sha256(p.read_bytes()).hexdigest()

def validate(restore_dir, golden, iocs):
    """golden: {relative path: sha256} saved when the system was known good.
    iocs: set of sha256 values of attacker tools from the investigation."""
    report = {"ok": [], "changed": [], "new": [], "malicious": []}
    for p in sorted(pathlib.Path(restore_dir).rglob("*")):
        if not p.is_file():
            continue
        rel, h = str(p.relative_to(restore_dir)), sha256(p)
        if h in iocs:
            report["malicious"].append(rel)       # known attacker file
        elif rel not in golden:
            report["new"].append(rel)             # not in the baseline
        elif golden[rel] != h:
            report["changed"].append(rel)         # differs from baseline
        else:
            report["ok"].append(rel)
    return report
```
*Before trusting a restore, compare every file with a baseline taken when the system was known good and with the IOC hashes from the investigation. Tested on synthetic files: one ok, one changed, one new, one malicious.*

> **warn:** Replication is not backup. Synchronised copies (domain controllers, mirrored disks, cloud sync) receive the attacker's deletions and encryption as fast as your legitimate changes. Keep at least one copy offline and immutable, and practise restoring it.

**Quiz:** Why does Microsoft say to reset the krbtgt password twice, with at least 10 hours in between?
A. The account keeps the two most recent passwords; the second reset removes the stolen one from the history, and the wait lets legitimate tickets expire normally
B. The first reset often fails silently
C. Domain controllers replicate only on the second change
D. Ten hours is how long a reset takes to replicate

*Answer:* A. The account keeps the two most recent passwords; the second reset removes the stolen one from the history, and the wait lets legitimate tickets expire normally. With a history of two, the stolen key is still in the history after one reset; the second reset pushes it out. The wait matches the default maximum ticket lifetime (10 hours), so tickets issued before the first reset have expired first.

**Quiz:** You restore a file server from last week's backup after ransomware. What should happen before it goes back on the production network?
A. Nothing; backups are trusted by definition
B. Only check that the files open
C. Scan and compare the restored data and system for the incident's IOCs and integrity problems, and make sure the entry point is fixed
D. Turn off antivirus so the restore is faster

*Answer:* C. Scan and compare the restored data and system for the incident's IOCs and integrity problems, and make sure the entry point is fixed. NIST RC.RP-03 and RC.RP-05 and the CISA guide all say to verify restoration assets and restored systems. Attackers are often inside weeks before encrypting, so last week's backup may already contain their tools.

## Lesson 14: Ransomware response: pay or not, law enforcement and sanctions

A modern ransomware incident usually has three parts: files encrypted, data stolen beforehand (so the threat is also to publish it, *double extortion*), and a demand. The response is the normal lifecycle plus one extra, very hard decision.

What feeds the decision:

- **Can you restore without the key, and how fast?** That depends on backups you checked last lesson.
- **Was data stolen?** Paying for deletion relies on criminals' word. Caesars' own investor filing said it had taken steps to have stolen data deleted, "although we cannot guarantee this result".
- **Will a key even work?** Decryptors from criminals can be slow or buggy. And some "ransomware" is not ransomware: Kaspersky researchers showed NotPetya's installation ID was [random data](https://securelist.com/expetrpetyanotpetya-is-a-wiper-not-ransomware/78902/), so the attackers could not decrypt a disk even if paid. It was a wiper in disguise.
- **Is a free decryptor known?** CISA's guide says to consult federal law enforcement about possible decryptors even if you can mitigate yourself.
- **Sanctions.** See below.

**Sanctions (US).** OFAC (the US Treasury's Office of Foreign Assets Control) issued an updated advisory on 21 September 2021. It says the US government strongly discourages paying ransoms; that paying a sanctioned person or group can violate OFAC regulations, and that this applies to companies facilitating payments (insurers, financial institutions, DFIR firms) too; that OFAC may impose civil penalties on a **strict liability** basis, meaning a payer can be liable even without knowing the recipient was sanctioned; and that a complete, early report to law enforcement and full cooperation are significant mitigating factors in any enforcement response. Other countries have their own regimes; legal counsel owns this check.

**Law enforcement.** In the US the FBI; in Ireland the Garda (An Garda Siochana, the national police) and the NCSC (National Cyber Security Centre); in the UK the NCSC and police. Your plan should already say who calls whom.

**Animation: The ransom decision: who says what, in what order**
1. The demand arrives as a note or a leak-site post. Nobody replies yet: any contact goes through counsel and, often, a specialist negotiator.
2. IR lead reports facts, not opinions: what is encrypted, the state of backups, whether exfiltration is confirmed.
3. Legal reports early to law enforcement (an OFAC mitigating factor) and asks about decryptors and the group's sanctions status.
4. Legal advises the board: sanctions risk, notification duties already triggered by the theft, and that payment cannot undo it.
5. The board decides. Here: do not pay, restore from backups, prepare for publication of the HR data.

**Real decisions.**

- **Colonial Pipeline (2021) paid.** Blount testified to deciding to pay "to have every tool available to us" to restart the pipeline, following regulatory guidance, and the company told the FBI on the morning of the attack. The US Department of Justice later seized 63.7 bitcoins, worth about USD 2.3 million, of the payment.
- **HSE Ireland (2021) did not.** The government said on day one it would not pay. On 20 May the attackers posted a decryption key anyway; the HSE's IR provider validated it on 21 May. Even so, recovering all servers and 1,075 of 1,087 applications took until 21 September, and the review notes backups were only periodically copied to offline tape.

**MGM Resorts and Caesars Entertainment (2023)**, hit by the same crime group per reporting. Caesars' Form 8-K (a report to the SEC, the US Securities and Exchange Commission, on a major event) said the actor took a copy of its loyalty database and that it had taken steps to have the data deleted; it was [reportedly](https://www.theregister.com/2023/12/28/casino_ransomware_attacks/) paid about USD 15 million. MGM shut down systems and, per reporting, did not pay; its later 8-K estimated about USD 100 million of negative impact on Adjusted Property EBITDAR (earnings before interest, taxes, depreciation, amortization and rent, a casino-industry profit measure), mostly in Las Vegas in September.

```
playbook: ransomware
severity: SEV1
trigger:
  - ransom note found, or files being encrypted on several hosts
  - EDR alert for shadow copy deletion or a known ransomware family
roles:
  incident_commander: on-call IR lead     # decides, does not type commands
  scribe: second on-call                  # keeps the incident log
  comms: communications on-call
  legal: general counsel + outside counsel on retainer
first_hour:
  - open the bridge on the out-of-band channel (phones, separate tenant)
  - capture memory and a disk image from a sample of affected hosts
  - isolate affected hosts with EDR; if whole subnets, cut at the switch
  - disable accounts seen in the attack; wipe nothing yet
  - confirm backups are offline and untouched; cut backup servers off
  - legal decides on law enforcement contact and starts the notice clocks
decision_points:
  - id: shutdown
    ask: could the spread reach safety systems or OT? stop operations?
    owner: CEO (anyone may stop work if safety is at risk)
  - id: ransom
    ask: can backups restore in time? was data stolen? sanctions check?
    owner: CEO with board and legal, after law enforcement input
  - id: notify
    ask: personal data hit (GDPR 72 h)? material for investors (8-K)?
    owner: legal
recovery:
  - rebuild domain controllers first, from a backup checked for IOCs
  - reset privileged credentials; krbtgt twice, 10+ hours apart
  - restore in business priority order; scan restored data for IOCs
exit:
  - no attacker activity through the agreed monitoring window
  - after-action review booked with all teams
```
*A ransomware playbook in YAML. Owners are named for each decision before the incident; the details are an example to adapt.*

> **warn:** Do not read the casino pair as "paying works". As one threat analyst quoted by The Register put it, the incidents are not necessarily comparable: we do not know their scope or which systems and backups were hit. And paying did not stop Caesars' data theft or its notification duties.

**Quiz:** A US company is considering paying a ransom. Under OFAC's 2021 advisory, which statement is correct?
A. Paying is legal as long as you did not know the group was sanctioned
B. Only the insurer is liable, never the victim
C. OFAC requires every victim to pay through the Treasury
D. Civil liability can be strict, so a payment to a sanctioned party can violate regulations even without knowledge; early law enforcement reporting and cooperation are significant mitigating factors

*Answer:* D. Civil liability can be strict, so a payment to a sanctioned party can violate regulations even without knowledge; early law enforcement reporting and cooperation are significant mitigating factors. The advisory says OFAC may impose civil penalties based on strict liability, and treats a complete, early report to law enforcement and ongoing cooperation as significant mitigating factors.

**Quiz:** During the 2017 NotPetya outbreak, a victim pays the ransom. What happens, according to Kaspersky's analysis?
A. They get a working key within hours
B. Nothing useful: the installation ID was random, so the attackers had no way to produce a key for that disk
C. Only the master boot record is restored
D. The payment is automatically refunded

*Answer:* B. Nothing useful: the installation ID was random, so the attackers had no way to produce a key for that disk. Kaspersky found the installation ID that a real ransomware operator needs for key recovery was generated from random data. NotPetya was a wiper presented as ransomware.

## Lesson 15: Communication: staff, customers, regulators and the legal clocks

Communication goes wrong in incidents more often than forensics does. NIST SP 800-61r3 sorts it into four kinds:

- **Coordination**: between the people and organisations doing the response.
- **Notification**: formally telling affected customers, employees, partners or regulators.
- **Public communication**: the press and the public.
- **Information sharing**: usually voluntary, for example telling your sector's **ISAC** (Information Sharing and Analysis Center) about the attacker's tactics so others can defend.

Internal updates go on a fixed rhythm over the OOB channel, to the people who need them, from the communications role, with facts and the time of the next update. NIST recommends regularly updating senior leadership on major incidents and having media procedures in advance.

**The clocks.** Several laws start a timer from a defined moment, and the moment is rarely "when the investigation is finished":

- **GDPR Article 33** (the EU General Data Protection Regulation): a controller must notify the supervisory authority of a personal data breach *without undue delay and, where feasible, not later than 72 hours after having become aware of it*, unless it is unlikely to result in a risk to people. Later notices must give reasons for the delay, and information may be provided *in phases*. A processor must tell the controller without undue delay. The HSE reported to Ireland's Data Protection Commission (DPC) on 15 May 2021, the day after the attack.

- **SEC Form 8-K Item 1.05** (US Securities and Exchange Commission rule of July 2023): a registrant (a company filing reports with the SEC, typically a listed company) must disclose a cybersecurity incident it determines to be **material** within **four business days of that determination**, which itself must be made without unreasonable delay. Disclosure can be delayed if the US Attorney General determines it would pose a substantial risk to national security or public safety.
- **NIS2** (the EU's second Network and Information Security Directive, applied from October 2024): in-scope entities give the national CSIRT or authority an early warning within 24 hours of becoming aware of a significant incident, a notification within 72 hours and a final report within a month.
- Sector and national rules add others (health, finance, critical infrastructure, US states). NIST notes that notification law changes often; legal keeps the list.

```
from datetime import datetime, timedelta

def gdpr_deadline(aware):              # Art. 33: 72 hours, calendar time
    return aware + timedelta(hours=72)

def sec_8k_deadline(material_day, holidays=()):
    d, left = material_day, 4          # Item 1.05: four business days
    while left:
        d += timedelta(days=1)
        if d.weekday() < 5 and d not in holidays:   # Mon-Fri only
            left -= 1
    return d

aware = datetime(2026, 3, 6, 16, 0)    # Friday 16:00: breach of EU data confirmed
print("GDPR report due:", gdpr_deadline(aware).strftime("%a %d %b %H:%M"))

material = datetime(2026, 3, 12).date()   # Thursday: board finds it material
print("8-K due by:     ", sec_8k_deadline(material).strftime("%a %d %b"))
```
*Deadline arithmetic for a synthetic case. GDPR counts calendar hours; Item 1.05 counts business days, so the weekend does not count. Public holidays would be passed in the holidays argument.*

**Animation: Two clocks in one week (synthetic case, days from Fri 6 March 00:00)**
1. Friday 16:00: the team confirms EU customers' data was accessed. The controller is now aware; the 72-hour clock starts.
2. Monday 16:00 is the deadline, weekend included. An initial notice with what is known, completed in phases, beats a perfect late one.
3. Thursday 12 March: the disclosure committee determines the incident is material. The SEC clock starts from that determination, not from discovery.
4. Four business days after Thursday is Wednesday 18 March (Fri, Mon, Tue, Wed); Saturday and Sunday do not count. The 8-K is filed by then.

**In practice (2023).** MGM and Caesars both reported their incidents on Form 8-K in September 2023, before Item 1.05 disclosures were required, using other items. Caesars' filing described the social-engineering attack on an outsourced IT support vendor, the stolen loyalty database, free credit monitoring for all loyalty members and a dedicated incident response phone line, with individual notices to follow "on a rolling basis". MGM's October 8-K gave the estimated financial impact and the categories of customer data taken.

Customers want three things: what happened to *their* data, what you are doing, and what they should do (change a password, watch for phishing that uses the incident as a lure).

> **warn:** Clocks start at awareness or determination, not at the end of the investigation. If you wait until you know everything, you will be late. Plan for phased notices: first what you know, then updates.

**Quiz:** A listed US company determines on a Thursday that an incident is material. With no holidays, what is the latest day to file the Item 1.05 Form 8-K?
A. The following Monday
B. The following Tuesday
C. The following Wednesday
D. Exactly 96 hours later, on Monday

*Answer:* C. The following Wednesday. The rule counts four business days after the determination: Friday, Monday, Tuesday, Wednesday. Weekends are skipped, so unlike GDPR's 72 hours it is not a calendar clock, and it does not end after 96 hours on Monday.

**Quiz:** When does the GDPR Article 33 clock for notifying the supervisory authority start?
A. When the controller becomes aware of the personal data breach
B. When the investigation is complete
C. When the first customer complains
D. When the attacker publishes the data

*Answer:* A. When the controller becomes aware of the personal data breach. Article 33 says not later than 72 hours after having become aware of the breach, where feasible. Information that is not yet available may be provided in phases.

## Lesson 16: When the incident is not an attack: CrowdStrike, July 2024

NIST's incident definition is about confidentiality, integrity and **availability**; an incident needs no attacker. In July 2024 a security product's update took millions of Windows machines down, and the organisations that recovered fastest were the ones that ran it like any other major incident: declare, scope, contain, recover, communicate, learn.

**What happened**, from CrowdStrike's root cause analysis (RCA). The Falcon sensor (CrowdStrike's EDR agent, which runs partly in the Windows kernel) receives *Rapid Response Content* through *channel files* interpreted by its content interpreter. A template type for detecting attacks via Windows interprocess communication defined 21 input fields, but the code calling the interpreter supplied only 20. Earlier content had used a wildcard for the 21st field, so the mismatch went unnoticed. On 19 July 2024 at 04:09 UTC, a new version of Channel File 291 used the 21st field for real; reading it went past the end of the input array, an out-of-bounds read in kernel code, and Windows crashed. The update was reverted at 05:27 UTC.

**Scale and recovery.** Microsoft estimated 8.5 million Windows devices were affected, under one percent of all Windows machines (per CISA's alert), concentrated in enterprises running critical services. Machines that pulled the file crashed at boot, usually before a fix could arrive (some got it after many reboots), so most needed hands-on work: boot into Safe Mode or the Windows Recovery Environment and delete the file matching `C-00000291*.sys`, or for virtual machines attach the disk to a repair VM ([Ars Technica](https://arstechnica.com/information-technology/2024/07/crowdstrike-fixes-start-at-reboot-up-to-15-times-and-get-more-complex-from-there/)). Disks protected by BitLocker needed their recovery keys first, a problem where the keys sat on servers that were also down. By 21 July Microsoft had released a USB-based recovery tool (per CISA's alert).

CISA's alert relayed CrowdStrike's confirmation that the outage was not caused by malicious cyber activity, and warned that threat actors were using it for phishing; CrowdStrike published lists of domains impersonating it.

**Animation: 19 July 2024 in UTC hours (simplified)**
1. 04:09: Channel File 291 version with the bad template instances is released to sensors that are online.
2. Hosts that receive it crash, and crash again at each boot, because the sensor reads the file early. Most cannot fetch a fix before crashing again.
3. 05:27: reverted. Per CrowdStrike, hosts that did not connect during the 78-minute window were not impacted; crashed ones stayed down, which is why recovery took days.
4. Customer IT declares, triages by business priority and fixes each machine by hand. BitLocker key access decides how fast.
5. Same day: fake fixes and look-alike domains appear. Communications must point staff to the one legitimate source of guidance.

**Predict:** The bad file was reverted 78 minutes after release. Why did many organisations still need days to recover?

*Answer:* Because the crash happened at boot, before the sensor or any management tool could download the corrected file. Apart from the lucky ones that grabbed the fix after many reboots, affected machines needed someone (or a script on recovery media) to delete the file locally, and encrypted machines needed their BitLocker recovery keys first.

The recovery bottlenecks were all *preparation* items: an inventory of what was affected, recovery keys reachable when Windows servers are down, enough hands at each site, and runbooks for cloud VMs.

```
# Preparation check, read-only: is there a recovery password for C:, and
# is it stored somewhere you can reach when every Windows PC is down?
manage-bde -protectors -get C:

# Same information as objects, for a fleet report
Get-BitLockerVolume -MountPoint C: |
  Select-Object -ExpandProperty KeyProtector |
  Select-Object KeyProtectorType, KeyProtectorId
```
*A read-only preparation check. Both commands list the protectors on drive C:, including the recovery password protector whose key you would need. Verify the keys are escrowed where you can read them during a Windows-wide outage.*

**What changed.** CrowdStrike's preliminary post-incident review committed to a staggered deployment of Rapid Response Content (canary hosts first, then wider rings) and to giving customers control over when and where such updates deploy. Its RCA lists the validation gaps: the content validator expected 21 inputs, and testing used wildcards for the 21st field.

For IR teams the lessons are general: any agent with kernel access and a fast update channel is a single point of failure; recovery tooling must not depend on the systems it recovers; and the playbook for "half the company's PCs will not boot" is worth having whether the cause is a wiper or a vendor.

> **key:** Treat large non-malicious outages with the same machinery as attacks: incident commander, severity, OOB communications, a timeline and a blameless review. Attackers will use the confusion either way.

**Quiz:** Why could CrowdStrike's revert at 05:27 UTC not fix machines that had already crashed?
A. The revert was only for Linux
B. Customers had to pay for the fix
C. Windows blocks all updates for 24 hours after a crash
D. The machines usually crashed at boot before they could download the corrected channel file, so most needed local intervention

*Answer:* D. The machines usually crashed at boot before they could download the corrected channel file, so most needed local intervention. The faulty file was loaded early in boot, causing a crash before the sensor or management tools could fetch the fix. Recovery meant Safe Mode or recovery environment work on each machine, slowed by BitLocker keys.

**Quiz:** Which preparation item would have most shortened recovery for a company whose BitLocker recovery keys were stored only in on-premises Active Directory, whose servers also crashed?
A. A faster internet connection
B. Keeping recovery keys escrowed in a place reachable during a Windows-wide outage (for example a separate, tested system or offline copy)
C. Disabling BitLocker permanently
D. Buying more EDR licences

*Answer:* B. Keeping recovery keys escrowed in a place reachable during a Windows-wide outage (for example a separate, tested system or offline copy). The keys were needed before any fix, and they sat on systems that were also down. Recovery dependencies must survive the failure you are recovering from.

## Lesson 17: Blameless postmortems, lessons learned and tabletop exercises

An incident's value to the organisation comes from what changes afterwards. NIST r2 calls the lessons-learned step one of the most important and most often omitted parts of IR.

A **postmortem** (also *post-incident review* or *after-action report*) is a written record of what happened, its impact, the actions taken, the root and contributing causes, and follow-up actions with owners. Google's SRE book defines a **blameless** postmortem as one that focuses on the contributing causes without indicting any individual or team, assuming everyone acted with good intentions on the information they had. It traces blameless culture to healthcare and aviation, where mistakes can be fatal, and gives the reason: where people are punished, they stop bringing problems to light.

Questions NIST r2 suggests for the lessons-learned meeting (held within several days of the end of the incident; the SANS handbook suggests within two weeks):

- Exactly what happened, and at what times?
- How well did staff and management perform? Were procedures followed and adequate?
- What information was needed sooner?
- Were any steps taken that might have inhibited recovery?
- What would we do differently next time?
- What corrective actions would prevent similar incidents, and which precursors or indicators should we watch for?
- What tools or resources are missing?

Revision 3 adds: share lessons as soon as they are identified, not only after recovery, and analyse for **systemic** root causes (RS.AN-03). "An analyst missed an alert" is a contributing factor; "nobody owned unhandled-threat emails from the provider" is systemic.

**A public example: the HSE review.** The HSE board commissioned PwC in June 2021; the 14-week review was published with its full timeline, missed detections, a maturity assessment and prioritised recommendations, such as a central cybersecurity function, an exercised cyber IR plan and recovery planning for a scenario where all IT and communications are down. Publishing it let other health systems learn from it; the US HC3 (Health Sector Cybersecurity Coordination Center) turned it into a lessons-learned brief for American hospitals.

**Tabletop exercises** test plans before a real incident. A facilitator walks the players (incident commander, IT, legal, communications, executives) through a scenario as a series of **injects**, new facts released over time, and asks what they would do, who decides and how they would communicate. Nothing is touched; the output is the gaps. CISA publishes free [Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages) with template objectives, scenarios and discussion questions.

**Animation: A 2-hour ransomware tabletop: injects and what they test**
1. Inject 1 at minute 0: a ransom note on the file server. Tests paging, declaration and who becomes incident commander.
2. Minute 20: email and phones are down. Tests the OOB channel and whether the contact list exists outside the encrypted systems.
3. Minute 45: 40 GB of HR files on a leak site. Tests whether legal knows which notification clocks start and who owns the decision.
4. Minutes 70 and 90: a journalist calls; backups are 9 days old on offline tape. Tests spokesperson rules, restore priorities and the ransom decision.
5. Minute 110: the hot wash, an immediate debrief while memories are fresh. Every gap becomes an action with an owner and a date, exactly like a postmortem.

```
exercise: "Friday 02:00 ransomware"
objective: test decisions, roles and out-of-band comms, not tools
players: [incident commander, IT ops, legal, comms, CEO]
rules: no blame; "we would check X" is fine, say how and who
injects:
  - t: 0
    say: night shift finds a ransom note on the file server
    ask: who is paged first, and how, if email is down?
  - t: 20
    say: email and the phone system are encrypted too
    ask: where is the contact list? where does the bridge run?
  - t: 45
    say: a leak site lists 40 GB of your HR files
    ask: does this start a regulator clock? whose decision?
  - t: 70
    say: a journalist calls the CEO's mobile
    ask: who speaks, and what can be said yet?
  - t: 90
    say: the newest clean backup is 9 days old, on tape off site
    ask: what do you restore first? who decides on the ransom?
hot_wash:
  - what did we not know that we needed?
  - which decision had no owner?
  - three fixes, each with an owner and a date
```
*The same exercise as a script for the facilitator. Each inject has one question, so the discussion produces a decision or a visible gap.*

> **key:** Blameless does not mean nobody is accountable. It means the review asks why the system let a reasonable person make that choice, and fixes the system: alert routing, ownership, tooling, training.

**Practise legally.** Only investigate systems and data you own or have written permission to examine.

- [Blue Team Labs Online](https://blueteamlabs.online/): free and paid investigation challenges (memory images, disk images, logs).
- [CyberDefenders](https://cyberdefenders.org/): blue-team labs with real artefacts to analyse in your own tools.
- [TryHackMe](https://tryhackme.com/) and [Hack The Box](https://www.hackthebox.com/): both have DFIR and memory-forensics rooms, several free.
- Tools from this course that you can run at home on your own machines: [Volatility 3](https://volatility3.readthedocs.io/en/latest/), [Plaso](https://plaso.readthedocs.io/en/latest/), [Velociraptor](https://docs.velociraptor.app/), [AVML](https://github.com/microsoft/avml), [LiME](https://github.com/504ensicsLabs/LiME), [WinPmem](https://github.com/Velocidex/WinPmem).
- Run a 60-minute tabletop with friends or colleagues using a CISA package.

**Quiz:** A postmortem says: "Root cause: the on-call analyst ignored the alert." Why would a blameless review reject this as the conclusion?
A. Because it names a person and stops there; the review should ask why the alert was easy to miss (volume, routing, ownership, monitor mode) and fix that
B. Because analysts never make mistakes
C. Because alerts are not part of IR
D. Because only executives can be named

*Answer:* A. Because it names a person and stops there; the review should ask why the alert was easy to miss (volume, routing, ownership, monitor mode) and fix that. Blameless reviews look for systemic causes. If one tired person could miss it, the next one can too; the fix is in the system (alert design, ownership, staffing), which NIST r3 calls the underlying or systemic root cause.

**Quiz:** What is the main output of a tabletop exercise?
A. Forensic evidence for court
B. A certification for the IR team
C. A list of gaps in plans, roles and communication, each turned into an action with an owner
D. A restored backup

*Answer:* C. A list of gaps in plans, roles and communication, each turned into an action with an owner. Nothing is touched in a tabletop; it tests decisions and coordination. Its value is the gaps it exposes (no OOB contact list, no owner for the ransom decision) and the actions that close them.

## Sources

- [NIST SP 800-61 Rev. 3: Incident Response Recommendations and Considerations (CSF 2.0 Community Profile), 2025](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide, 2012](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf)
- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227)
- [SANS: Incident Handler's Handbook (Patrick Kral)](https://www.sans.org/white-papers/33901/)
- [Google SRE book: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE book: Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/)
- [CISA and partners: #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [HSE: Conti cyber attack on the HSE, independent post incident review (PwC)](https://about.hse.ie/publications/conti-cyber-attack-on-the-hse-independent-post-incident-review/)
- [Senate testimony of Joseph Blount, Colonial Pipeline CEO, 8 June 2021](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [Wired (Andy Greenberg): The Untold Story of NotPetya](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [US Senate Commerce Committee staff: A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [CISA Emergency Directive 21-01: Mitigate SolarWinds Orion Code Compromise](https://www.cisa.gov/news-events/directives/ed-21-01-mitigate-solarwinds-orion-code-compromise)
- [CISA AA20-352A: APT Compromise of Government Agencies, Critical Infrastructure and Private Sector](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
- [Microsoft: AD Forest Recovery, reset the krbtgt password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)
- [CrowdStrike: External Technical Root Cause Analysis, Channel File 291](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf)
- [CISA: Widespread IT Outage Due to CrowdStrike Update](https://www.cisa.gov/news-events/alerts/2024/07/19/widespread-it-outage-due-crowdstrike-update)
- [US Treasury OFAC: Updated Advisory on Potential Sanctions Risks for Facilitating Ransomware Payments (2021)](https://ofac.treasury.gov/media/912981/download?inline)
- [SEC final rule: Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure (Federal Register, 2023)](https://www.govinfo.gov/content/pkg/FR-2023-08-04/pdf/2023-16194.pdf)
- [GDPR Article 33: Notification of a personal data breach to the supervisory authority](https://gdpr-info.eu/art-33-gdpr/)
- [The Register: A tale of 2 casino ransomware attacks (MGM and Caesars)](https://www.theregister.com/2023/12/28/casino_ransomware_attacks/)
- [Volatility 3 documentation](https://volatility3.readthedocs.io/en/latest/)
- [Plaso (log2timeline) documentation](https://plaso.readthedocs.io/en/latest/)
- [MITRE ATT&CK T1070.006: Timestomp](https://attack.mitre.org/techniques/T1070/006/)
