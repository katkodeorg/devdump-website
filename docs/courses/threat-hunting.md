# Threat hunting

Find intruders that your alerts missed. Covers hypothesis, intelligence and baseline hunts, PEAK and TaHiTI, stacking and baselines, KQL over EDR, network and identity data, and how hunts become detections.

Security · Advanced · 12 lessons · about 160 minutes · https://devdump.katkode.com/courses/threat-hunting

Why it matters: Detection engineering is in 41% of postings and hunting in most senior SOC ads; GCIA, GCFA and CySA+ include hunting. Existing logging course has one hunting lesson.

Prerequisites: [Cyber threat intelligence](https://devdump.katkode.com/courses/threat-intelligence.md), [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md)

## What you will learn

- Write a testable hunt hypothesis with ABLE, and choose between hypothesis, intelligence and baseline hunts
- Run a hunt from start to finish with PEAK or TaHiTI, from the backlog abstract to the documented handover
- Use stacking, prevalence and robust baselines to find rare behaviour without being overwhelmed by noise
- Write KQL hunts over EDR data: Office starting shells, renamed tools, LSASS access, WMI and silent sensors
- Hunt living-off-the-land activity, network beacons and identity misuse with the help of public advisories
- Decide when a hunt becomes an alert or a scheduled hunt, and measure a hunt programme by what it changes

## Lesson 1: What threat hunting is, and the hunt that started at 75 cents

**Detection** waits: a rule runs and raises an alert when something matches. **Threat hunting** goes looking: a person assumes that an intruder may already be inside, undetected, and searches the data for traces of them.

Here is a tiny example. No alert has fired this month. A hunter asks: "if someone stole an administrator's password, they would sign in from a network that admin never uses. Is there any such sign-in in the last 30 days?"

They query the sign-in logs and review the dozen rows that come back. Either they find an intruder, or they learn something about normal. That knowledge makes the next search sharper.

You met hunting briefly at the end of *Logging and detection engineering*. There, a hunt ends in an intrusion found, a new detection, or a data gap. This course covers the full discipline:

- how hunts start
- the frameworks that structure them
- the analysis techniques
- hunting across endpoint, network and identity data
- running a hunt programme

**Two definitions worth knowing.**

- TaHiTI is the Dutch financial sector's methodology (lesson 3). It defines threat hunting as "the proactive effort of searching for signs of malicious activity in the IT infrastructure, both current and historical, that have evaded existing security defenses."
- PEAK is Splunk's framework (lesson 3). It defines hunting as "any manual or machine-assisted process intended to find security incidents" that automated detection missed.

Both definitions stress the same point: hunting covers the gap that automation leaves. TaHiTI names that gap the **breach detection gap**, also called **dwell time**. Dwell time is the time between an attacker's first compromise and its discovery. In TaHiTI's words, the main purpose of hunting is "to reduce the time required to find traces of attackers that have already compromised the IT environment."

**Case: Cliff Stoll and the Lawrence Berkeley Laboratory, 1986.** Clifford Stoll was an astronomer who was managing computers at the Lawrence Berkeley Laboratory (LBL) in California. Stoll published the story in May 1988 in *Communications of the ACM*, the magazine of the Association for Computing Machinery. The title of the article was "Stalking the Wily Hacker".

Stoll retold the story in the 1989 book *The Cuckoo's Egg*. A cuckoo lays its eggs in other birds' nests. The title extends that habit to an intruder who plants code in someone else's computer.

The story began with bookkeeping, not a security alert. In August 1986 "one of LBL's computers reported an accounting error". Someone had created a new account "without a corresponding billing address". As a result, the lab's accounting program "could not balance its books". The book puts the discrepancy at 75 cents. Soon after, the US National Computer Security Center reported that someone from LBL had tried to break into one of its computers.

**Animation: Stoll's hunt, step by step (CACM, 1988)**
1. The first signal was in data no security tool watched: an account with no billing address made the accounting program fail to balance.
2. A hypothesis: someone is acting as a system manager. Watching them modify accounting records confirmed it.
3. Collection: line printers and recorders on all incoming ports, printed out traffic. Off-line monitors the intruder could not see, even with system privileges.
4. A detailed logbook of traffic, traces and suspicions. Months later, re-reading it surfaced 'buried clues to the intruder's origin'.
5. What the hunt learned became detection: alarms watched incoming lines for the stolen account names and paged the operator.
6. Fast alerts made fast traces possible: to a dial-up port of Tymnet (a commercial data network) in Oakland, a defense contractor's modems in McLean, Virginia, then sources in Germany.
7. Over 10 months LBL watched the intruder attack about 450 computers and enter more than 30. Almost none of the victims noticed.

**What the printouts and logbook made possible.** Stoll's team compared activity across dates "to watch him learn a new system". They saw the intruder's targets and keywords. They also correlated a defense contractor's telephone records with other sites' audit trails. A histogram of the times the intruder was active showed "most activity occurring at around noon, Pacific time". The records also showed that the attacks had started many months before LBL noticed.

Every hunter should remember this line: "From the intruder's viewpoint, almost everyone except LBL detected his activity. In reality, almost nobody except LBL detected him."

The article notes that several military sites had even detected intruders coming in over their phone lines, "but had not bothered to trace them".

```
from collections import Counter
from datetime import datetime, timedelta

# A toy logbook of intruder session start times, in Pacific Standard Time (UTC-8)
sessions_pst = ["11:42", "12:05", "12:31", "11:58", "13:10", "12:47", "10:55", "12:12"]

hours = Counter(int(t[:2]) for t in sessions_pst)
for h in sorted(hours):
    print(f"{h:02d}:00 PST  {'#' * hours[h]}")

# Same clock times seen from West Germany in winter (CET, UTC+1): add 9 hours
peak = datetime(1986, 11, 3, 12, 0)
print("noon PST is", (peak + timedelta(hours=9)).strftime("%H:%M"), "CET")

# Output:
# 10:00 PST  #
# 11:00 PST  ##
# 12:00 PST  ####
# 13:00 PST  #
# noon PST is 21:00 CET
```
*Toy data: we turn a logbook's session times into a histogram, the same step that Stoll's team took. A peak at one time of day is a clue to where the operator lives. It is not proof.*

**Predict:** The intruder was busiest around noon Pacific Standard Time (UTC-8). What local time is that in West Germany in winter (Central European Time, UTC+1)? What does that suggest, and why is it not proof?

*Answer:* 12:00 PST is 20:00 UTC, which is **21:00 CET**: evening in Germany. Activity at a sensible local hour hints at where the operator sits. It is not proof. An operator can work odd hours, use automation, or deliberately keep to the victim's office hours.

Stoll wrote that "we needed to temper inferences based on traffic analysis. Only a complete trace back would identify the culprit." Treat working hours as one item of evidence among several. This is exactly what the attribution lesson in *Cyber threat intelligence* taught.

> **key:** A hunt assumes two things: the attacker is already inside, and existing alerts missed them. The hunt then tests that assumption against data. Its value is not only the intrusions it finds. What a hunt learns should become a detection, a fix, or a request for better data, like Stoll's alarms on stolen account names.

**Quiz:** Stoll's first clue was an accounting program that could not balance its books. In today's terms, what kind of signal was that clue?
A. A honeypot alert
B. An anomaly in operational data that no security tool was watching
C. An indicator of compromise from a threat-intelligence feed
D. An intrusion detection alert that was correctly triaged

*Answer:* B. An anomaly in operational data that no security tool was watching. No security control fired. A business system's data was slightly wrong, and someone asked why. Many hunts still start this way: a number that does not add up, a log source that changed volume, or a host that behaves unlike its peers. The honeypot (bait files) came later in Stoll's investigation. It was a tool to keep the intruder connected.

**Quiz:** Stoll learned which accounts the intruder had stolen. LBL then placed alarms on the incoming lines, which paged an operator whenever those account names appeared. Which hunting outcome is that?
A. Escalating to incident response and ending the hunt
B. Turning what the hunt learned into an automated detection
C. Attribution of the intruder
D. A data gap that needs a new log source

*Answer:* B. Turning what the hunt learned into an automated detection. The hunt discovered something specific and reliable: the stolen account names. The team automated the watch for those names, so people could spend their time on what was still unknown. Modern frameworks call this step 'create detections' (PEAK) or 'inform and enrich analytics' (Sqrrl's Hunting Loop).

## Lesson 2: Three ways to start a hunt: hypothesis, intelligence and data

Every hunt needs a starting point. Here are three common ones:

1. **A hypothesis**: "if an attacker sent a malicious Office document, Word or Excel would start a command shell." You search for exactly that.
2. **Threat intelligence**: a government advisory says that a group copies the Active Directory database with `ntdsutil` on domain controllers. You search your domain controllers for that activity.
3. **The data itself**: you have never looked closely at your VPN logins. So you describe what normal looks like (who, when, from which networks). Then you investigate whatever does not fit.

The first two say what you are looking for before you look. The third does not. It finds things that nobody thought to describe.

**How the frameworks name them.**

- **TaHiTI** (Targeted Hunting integrating Threat Intelligence) splits hunting into two kinds. **Structured** hunting is "based on hypotheses". **Unstructured** hunting "is data-driven", with no hypothesis and no predetermined path. TaHiTI describes it as a hunter "simply digging through available data looking for anomalies". TaHiTI itself is a structured method. Its name says where its hypotheses come from: intelligence.
- **PEAK** names three types: **hypothesis-driven** hunts, **baseline** hunts and **model-assisted** threat hunts (**M-ATH**). Baseline hunts are also called exploratory data analysis (**EDA**). They establish normal and look for deviations. M-ATH hunts use algorithms such as clustering, classification or anomaly detection to produce leads.

An intelligence-driven hunt is a hypothesis-driven hunt whose hypothesis comes from a threat report.

**Animation: Where hunts come from, and which kind each becomes**
1. Intelligence, gaps in your detection coverage and lessons from past incidents all suggest a specific behaviour to look for: a hypothesis.
2. A data source nobody has studied calls for a baseline hunt first: describe normal, then look at what does not fit. PEAK suggests this when you hunt in a new dataset or environment.
3. Models (clustering, classifiers, anomaly scores) can assist either kind, which is why PEAK lists M-ATH as its own type.
4. The kinds feed each other: an outlier in a baseline hunt often becomes the hypothesis of the next hunt. Every idea waits in a backlog until it is picked.

**How to write a hypothesis that you can test.** PEAK's advice has three steps:

1. Pick a topic. A topic "is not yet a hypothesis".
2. State the topic as something "you can either prove or disprove".
3. Refine the statement until it is huntable.

PEAK's worked example is: "A threat actor may be exfiltrating sensitive financial data using DNS tunneling."

PEAK's **ABLE** checklist makes a hypothesis concrete. The name comes from the initials of its four parts:

- **Actor**: the threat actor or kind of actor. You "won't always need" it.
- **Behavior**: "the specific activity you're trying to find", that is, the TTPs (tactics, techniques and procedures).
- **Location**: "the part(s) of your organization's network where you would expect to find the behavior".
- **Evidence**: the data sources you would need to consult, and what the activity would look like in them.

```
# PEAK's ABLE: Actor, Behavior, Location, Evidence. A hunt is ready only
# when Behavior, Location and Evidence are concrete (Actor is optional).
hunts = {
    "H1": {"actor": "Volt Typhoon",
           "behavior": "copies NTDS.dit with ntdsutil after a shadow copy",
           "location": "domain controllers DC01-DC04",
           "evidence": "process creation (4688, Sysmon 1); ESENT 216/325/326/327"},
    "H2": {"actor": None,
           "behavior": "attackers might be in our network",
           "location": "everywhere",
           "evidence": None},
    "H3": {"actor": None,
           "behavior": "Office apps start cmd, PowerShell, wscript or cscript",
           "location": "all Windows workstations",
           "evidence": "EDR process events, 30 days"},
}
VAGUE = {"everywhere", "attackers might be in our network"}

for hid, h in hunts.items():
    missing = [k for k in ("behavior", "location", "evidence")
               if not h[k] or h[k] in VAGUE]
    print(hid, "ready" if not missing else f"not testable: fix {missing}")

# Output:
# H1 ready
# H2 not testable: fix ['behavior', 'location', 'evidence']
# H3 ready
```
*If Behavior, Location or Evidence is missing or vague, nobody can prove or disprove the hunt, so it is not ready. NTDS.dit is the Active Directory database, and ESENT (Extensible Storage Engine) is its engine. ntdsutil ifm (Install From Media) copies NTDS.dit to build a new domain controller.*

**Predict:** A colleague proposes the hunt: 'Attackers might be stealing our data.' Rewrite the hunt with ABLE so that you can test it.

*Answer:* Here is one possible rewrite:

- **Actor**: any intruder with a foothold (left open).
- **Behavior**: sending data out by DNS tunnelling. It shows up as unusually long, high-entropy subdomains or high query volume to one domain.
- **Location**: the finance subnet and its file servers.
- **Evidence**: 30 days of DNS resolver logs and Zeek `dns.log` for that subnet.

Now the hunt can end in one of two ways. Either such queries exist, and you explain or escalate them. Or they do not exist, and you have checked one specific way that data could leave. Nobody could ever disprove the original sentence, so that hunt could never end.

> **warn:** A hypothesis that cannot fail is not a hypothesis. "Something bad may be happening somewhere" will consume a week and conclude nothing. Name the behaviour, the place and the data. A disproved hypothesis is a useful result. It is evidence that one specific attack path is not in use, at least in the data you have.

**An older loop that still describes the work.** In 2015 the security company Sqrrl published its **Hunting Loop**. The loop has four steps, and then it starts again:

1. Create a hypothesis.
2. Investigate it with tools and techniques.
3. Uncover new patterns and TTPs.
4. Inform and enrich automated analytics.

Sqrrl called a hunt's starting points "trailheads". It stressed that hunting "is most effective when it's habitual". Sqrrl also uses a helpful term: **friendly intelligence**. Its definition is "information about your own environment and how it is meant to operate, such as network maps, software inventories, lists of authorized web servers". Hunts both consume and produce friendly intelligence.

**Quiz:** A team has newly onboarded DNS logs from all resolvers. The team has never looked at these logs. Which hunt type fits best first?
A. Baseline (exploratory data analysis): describe normal query patterns and investigate outliers
B. Hypothesis-driven: search for DNS tunnelling by a named actor
C. Intelligence-driven: load a feed of bad domains and match it
D. None: wait until a detection rule fires on the data

*Answer:* A. Baseline (exploratory data analysis): describe normal query patterns and investigate outliers. PEAK recommends baseline hunts when you enter a dataset or environment that you have never hunted. You cannot judge 'unusual' until you know 'usual'. The baseline you produce also makes every later hypothesis hunt in that data faster. Matching a feed is useful, but it is not hunting the data that you do not yet understand.

**Quiz:** Which hypothesis is ready to hunt?
A. We should look at PowerShell
B. Our network may contain advanced attackers
C. Ransomware is a big risk this year
D. On domain controllers, an account that has never run ntdsutil.exe runs it with the ifm argument; evidence: 30 days of process creation logs with command lines

*Answer:* D. On domain controllers, an account that has never run ntdsutil.exe runs it with the ifm argument; evidence: 30 days of process creation logs with command lines. Only the domain controller hypothesis names a behaviour, a location and the evidence to check. So you can prove or disprove it. The other options are topics or worries. They are useful for the backlog, but they are not yet hypotheses.

## Lesson 3: PEAK and TaHiTI: from backlog to handover

A hunt is a small project: it has inputs, a plan, work, and deliverables. Without structure, hunts drift ("let me just look at one more thing"). They end without a record. Their findings never reach the people who could fix anything. Two public frameworks give the structure.

Here is a tiny example of the difference:

- Unstructured: an analyst spends an afternoon in the SIEM (security information and event management, the central log search tool), finds nothing, and closes the tab.
- Structured: the same afternoon produces a written hypothesis, the queries used and the data gaps hit. It also produces a note that the hunt disproved the hypothesis for 30 days of data, and one new detection request.

You can reuse the second afternoon. The first afternoon is gone.

**PEAK: Prepare, Execute, and Act with Knowledge.** Splunk published PEAK in April 2023. The authors are David Bianco (who drew the Pyramid of Pain) and Ryan Fetterman. For a hypothesis-driven hunt, the steps are:

- **Prepare**: select topic, research topic, generate hypothesis, scope hunt ("identifying the systems, data, and timeframes to examine"), plan.
- **Execute**: gather data, pre-process data, analyse, refine hypothesis, escalate critical findings. Escalation is immediate: "Should you be lucky enough to find likely or confirmed malicious activity during your hunt, escalate it immediately."
- **Act**: preserve hunt, document findings, create detections, re-add topic to backlog, communicate findings.

**Knowledge** runs through every phase. It includes business expertise, threat intelligence, the hunter's experience, and what this hunt is finding. Baseline and M-ATH hunts use the same three phases, with their own steps inside each phase. Lesson 5 covers baseline hunts.

**Animation: PEAK: three phases, with knowledge in all of them**
1. Prepare turns a topic into a scoped plan. Scoping names the systems, data and time range, which is what makes the hunt finishable.
2. Execute is the analysis. The hypothesis may be refined as data comes in; that is expected, not a failure.
3. If likely malicious activity turns up, it goes to incident response immediately. The hunt does not wait for its report.
4. Act produces the deliverables: an archived hunt, a write-up, detections, and a communication to the people who own the systems.
5. The topic goes back on the backlog to be revisited, and knowledge from every phase feeds the next hunt.

**TaHiTI: Targeted Hunting integrating Threat Intelligence.** Members of the Dutch financial sector published TaHiTI in 2018. The authors came from de Volksbank, Rabobank, ING and ABN AMRO, several of them through FinancialCERT. They wrote it because in-house methods "were being developed separately". TaHiTI has three phases and six steps:

- **Initiate**: a **trigger** arrives from threat intelligence, security monitoring, incident response, ATT&CK or other sources. The hunter turns the trigger into a short **hunting investigation abstract** and stores it on a **backlog**. The backlog "does not need to be a complex tool".
- **Hunt**: first **define / refine**: add data sources, analysis techniques and, most importantly, the hypothesis. Then **execute**. Repeat these two steps until the investigation is right. Hunters use intelligence throughout to add context and to pivot to related TTPs.
- **Finalize**: **document** the findings with recommendations and lessons learned. Then **hand over** to incident response, security monitoring, threat intelligence, vulnerability management and others.

**Animation: TaHiTI: how a hunt ends**
1. Initiate: a trigger becomes a short abstract on the backlog. Most detail is added later, when the hunt is chosen.
2. Hunt: define and refine the investigation, then execute it. Refinement is iterative.
3. Hypothesis validation has four outcomes: proven (malicious activity found, incident response started), disproven, inconclusive, or failed because the data simply was not there.
4. Inconclusive loops back to define / refine with changed parameters. A failed hunt still yields lessons, often a logging request.
5. Finalize: document results, recommendations and lessons learned, and hand them to the processes that act on them.

```
# A TaHiTI-style hunting investigation abstract (illustrative fields)
id: HUNT-2026-031
trigger: threat intelligence (CISA AA23-144A, living off the land)
abstract: >
  Check whether any account copied the Active Directory database
  on a domain controller with ntdsutil in the last 30 days.
priority: high          # sector-relevant actor, crown-jewel systems
status: backlog
# Added during define / refine:
hypothesis:
  actor: state-sponsored, living off the land (optional)
  behavior: ntdsutil "ifm" creates a copy of ntds.dit after a shadow copy
  location: domain controllers DC01 to DC04
  evidence: [process creation with command line, ESENT events 216 325 326 327]
analysis: [search, stacking by account, per-account baseline]
```
*The abstract is short on purpose. The hunter adds the hypothesis and data plan when they pick the hunt from the backlog.*

> **key:** Both frameworks end the same way. A hunt is finished when you document its results and hand them to the teams that act on them. The query is not the deliverable. The deliverables are:
> 
> - an escalation (if needed)
> - detections
> - data and security recommendations
> - knowledge for the next hunt

**How mature is a hunting team?** In 2015 David Bianco proposed the **Hunting Maturity Model** (HMM). The model measures three things: the quality of data collected, the tools to access and analyse the data, and the analysts' skills. It has five levels:

- **HMM0 Initial**: relies on automated alerts; little or no routine data collection.
- **HMM1 Minimal**: collects some data and searches it for indicators from threat reports.
- **HMM2 Procedural**: follows hunting procedures that others wrote, often least-frequency analysis (lesson 4).
- **HMM3 Innovative**: creates and documents its own procedures.
- **HMM4 Leading**: automates its successful procedures, so analysts can keep inventing new ones.

**Quiz:** A TaHiTI hunt needs 60 days of process creation events with command lines. But the domain controllers only record process creation without command lines. What is the outcome?
A. Proven: missing data means the attacker deleted it
B. Failed: the required data is not available, which is itself a finding
C. Inconclusive: run the same queries again next week
D. Disproven: nothing malicious was found

*Answer:* B. Failed: the required data is not available, which is itself a finding. TaHiTI notes that sometimes 'the required data may simply not be available'. Then you can consider the hunt failed. A failed hunt 'can still lead to valuable lessons learned'. Here the lesson is a logging recommendation: enable command-line capture on domain controllers (event 4688 with command lines, or Sysmon). A 'disproven' result would claim a check that never happened.

**Quiz:** A team routinely runs hunt procedures that it downloaded from public repositories. It has not yet written its own. Which HMM level is the team at?
A. HMM2 Procedural
B. HMM1 Minimal
C. HMM0 Initial
D. HMM4 Leading

*Answer:* A. HMM2 Procedural. Bianco's HMM2 describes teams that can follow procedures that others developed. These teams do not yet create new procedures (that is HMM3). HMM1 teams mainly search for indicators from reports. HMM4 teams automate their own successful hunts.

## Lesson 4: Stacking: let the rare thing rise to the top

**Stacking** means counting how often each distinct value of a field occurs across many machines. You then sort the counts so that the rarest values come first. Stacking works because of an asymmetry. Organizations deploy legitimate software to hundreds of machines, and the software behaves the same way on each. An intruder usually touches a handful. In a sorted count, the intruder tends to sit in the **long tail**: the many values that occur only once or twice.

Here is a tiny example. List every program set to start automatically on 2,000 laptops. 1,990 laptops share the same 40 entries. One laptop has an entry that no other laptop has, and the entry points into a user's temp folder. That single row is where you start looking.

PEAK calls this method "stacking or least frequency of occurrence analysis (LFO)". Sqrrl called it "stack counting". David Bianco's 2015 maturity model notes that most published hunting procedures rely on stacking. The model uses exactly the autostart example above. It also adds the condition that makes stacking work: stacking "is only effective if there is data from many different hosts."

```
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("create table proc(host text, parent text, child text)")
rows = []
for h in range(200):                                   # 200 workstations, 7 days
    host = f"WS{h:03d}"
    rows += [(host, "explorer.exe", "chrome.exe")] * 40
    rows += [(host, "explorer.exe", "outlook.exe")] * 7
    rows += [(host, "services.exe", "svchost.exe")] * 30
    if h % 4 == 0: rows += [(host, "explorer.exe", "powershell.exe")] * 3   # IT staff
    if h % 25 == 0: rows += [(host, "excel.exe", "splwow64.exe")]           # printing
rows += [("SRV-BUILD", "msbuild.exe", "cmd.exe")] * 120   # one noisy build server
rows += [("WS017", "winword.exe", "cmd.exe")]             # the needle
db.executemany("insert into proc values (?,?,?)", rows)

print("parent -> child                hosts  events")
for r in db.execute("""
    select parent || ' -> ' || child, count(distinct host) as hosts, count(*) as n
    from proc group by parent, child order by hosts asc, n asc"""):
    print(f"{r[0]:<30} {r[1]:>5} {r[2]:>7}")

# Output:
# parent -> child                hosts  events
# winword.exe -> cmd.exe             1       1
# msbuild.exe -> cmd.exe             1     120
# excel.exe -> splwow64.exe          8       8
# explorer.exe -> powershell.exe    50     150
# explorer.exe -> outlook.exe      200    1400
# services.exe -> svchost.exe      200    6000
# explorer.exe -> chrome.exe       200    8000
```
*Toy data: seven days of parent and child process names on 200 workstations plus one build server. The code stacks each pair by how many hosts show it, then by event count.*

**Animation: Hosts showing each parent and child pair (toy data)**
1. Sorted by how many of the 201 hosts show each pair. Three pairs are shared by every workstation; nobody hunts there.
2. The long tail: two pairs appear on exactly one host. Word starting cmd.exe once on WS017 is the classic sign of a malicious document.
3. msbuild starting cmd.exe is just as rare by host, but it is the build server doing its job 120 times. Rare is where you look, not what you conclude.
4. excel starting splwow64 (the printing helper) on 8 hosts and PowerShell from Explorer on 50 IT staff machines are common enough to be explained once and recorded as known-benign.

**Count events or count hosts?** The output shows why the choice matters. Sorted by raw events, msbuild's 120 events look ordinary, and Word's single event looks rare. Sorted by **prevalence** (the number of distinct hosts), both are rare. Prevalence is usually the better key for a fleet: one noisy machine cannot make a value look common. In KQL (Kusto Query Language) the two counts are `count()` and `dcount(DeviceId)`.

**What to stack.** Pick a key that should be identical across similar machines. Examples:

- parent and child process names
- a file's hash with its folder
- service names and their binary paths
- autostart entries
- scheduled task names
- DLLs loaded by a given process
- destination domains per host

Stack within a **peer group**: domain controllers with domain controllers, workstations with workstations. A value common on servers can be rare on laptops, and the other way round.

```
// KQL: least-frequent parent and child pairs on workstations, last 7 days
DeviceProcessEvents
| where Timestamp > ago(7d)
| summarize Hosts = dcount(DeviceId), Events = count(),
            Example = take_any(ProcessCommandLine)
    by InitiatingProcessFileName, FileName
| where Hosts <= 3
| order by Hosts asc, Events asc
```
*Not run here, because it needs a Defender tenant. The Python above performs the same grouping. dcount() returns an estimate for very large sets and an exact count for small ones.*

**Normalise before you stack.** Some values differ only in an irrelevant part. They split one common thing into many rare ones and flood the long tail. The usual cause is a user name inside a path. Every user's copy of the same chat app lives in a different folder under `C:\Users\<name>`.

Replace the variable part with a placeholder first. Other examples: version numbers in folder names, random GUIDs in temporary file names, IP addresses in the same cloud range.

```
import re
from collections import Counter

paths = [rf"C:\Users\{u}\AppData\Local\Microsoft\Teams\current\Teams.exe"
         for u in ("ana", "ben", "chen", "dana", "eli", "femi")]
paths += [r"C:\Users\eli\AppData\Roaming\Microsoft\Teams\Teams.exe"]   # odd folder

raw = Counter(paths)
norm = Counter(re.sub(r"(?i)^C:\\Users\\[^\\]+\\", r"C:\\Users\\*\\", p) for p in paths)

print("raw distinct paths:", len(raw), "| each seen", set(raw.values()), "time(s)")
for p, n in sorted(norm.items(), key=lambda kv: kv[1]):
    print(f"{n}  {p}")

# Output:
# raw distinct paths: 7 | each seen {1} time(s)
# 1  C:\Users\*\AppData\Roaming\Microsoft\Teams\Teams.exe
# 6  C:\Users\*\AppData\Local\Microsoft\Teams\current\Teams.exe
```
*Before normalising, the data has seven paths that each appear once: seven false leads. After we replace the user name, six paths collapse into one common path. One odd install location remains.*

> **warn:** Rare is not malicious, and common is not safe. PEAK says: "Just because something is abnormal doesn't mean it's malicious." Also, an attacker can push the same tool to every machine at once. Examples are ransomware deployment through a management tool, or a compromised software update. Such a tool is not rare at all. Stacking finds the start of an intrusion well, but it finds the widespread final stage poorly.

**Quiz:** You stack 'process opened a handle to LSASS' across 3,000 machines. LSASS handles Windows sign-ins and holds credentials in memory. One backup agent made 50,000 such events on one server. Sorted by count(), it looks like the most common program. Which aggregation shows it is on only one machine?
A. Sorting by time instead of by count
B. dcount(DeviceId) per process, the number of distinct devices
C. count() of events per process
D. sum of event sizes per process

*Answer:* B. dcount(DeviceId) per process, the number of distinct devices. Counting distinct devices measures prevalence. A value seen on one device stays at 1, however many events that device produces. So the backup agent rises into the rare list next to the other one-machine programs. There, a person can confirm that the machine is the expected server. Counting raw events lets any chatty process look 'common' and sink out of a least-frequent list.

**Quiz:** Stacking scheduled task names across all machines gives 4,800 values that each appear once. What most likely went wrong?
A. The query needs a longer time range
B. Stacking does not work on scheduled tasks
C. The key contains a variable part (for example a user name or GUID) that should be normalised first
D. The fleet is heavily compromised

*Answer:* C. The key contains a variable part (for example a user name or GUID) that should be normalised first. A long tail made of thousands of singletons usually means that the values differ only in an irrelevant part. Replace the variable part with a placeholder and stack again. The real outliers then stand out from a short tail.

## Lesson 5: Baselines: describing normal before hunting the abnormal

A **baseline** is a written description of normal behaviour for one data source and one group of systems. It records which values occur, how often, when, and in what combinations. Stacking (lesson 4) compares machines with each other. A baseline also compares a machine with its own past.

Tiny example: a file server uploads about 200 MB a day to the backup site. One day it uploads 640 MB. Is that bad? Only a baseline can tell you that 640 MB is three times normal. Only the system owner can tell you whether anything legitimate changed that day.

**PEAK's baseline hunt**, step by step (Bianco and Fetterman, July 2023):

- **Prepare**: select a data source and research it (key fields, existing detections, who owns it). Scope the hunt: group similar systems and take 30 to 90 days of data. PEAK says that "for most sources, between 30 and 90 days of data will probably be fine". Then plan.
- **Execute**: gather the data. Create a **data dictionary** ("a structured repository of information about the data elements"). It lists field names, descriptions, types and values, for the security-relevant fields only. Then review distributions, investigate outliers, do a gap analysis, and identify relationships between fields.
- **Act**: preserve the hunt. Document the baseline, including **known-benign outliers**. Create detections for patterns that you understand well. Share the baseline with system owners, the SOC (security operations centre: the team that handles alerts) and responders.

PEAK also gives a warning about time: "Be sure you also understand what time zone these fields represent!"

**Describing a distribution.** PEAK's toolbox has five tools:

- averages or medians
- the most common values of categorical fields
- **cardinality**: how many distinct values a field has
- stacking
- **z-scores**: how many standard deviations a value sits from the mean

The standard deviation is the typical distance of values from their mean. PEAK flags values beyond "two or three standard deviations".

The z-score has a weakness on security data. The outliers you are trying to find also pull the mean and the standard deviation. One huge legitimate spike inflates the standard deviation so much that a moderate malicious spike no longer stands out.

A **robust** alternative uses the median and the **MAD** (median absolute deviation: the median distance of each value from the median). A few extreme values barely move these two numbers. The NIST/SEMATECH e-Handbook of Statistical Methods gives the **modified z-score** of the statisticians Iglewicz and Hoaglin. It also gives their recommendation: treat values above 3.5 as potential outliers.

$$
M_i = \frac{0.6745\,(x_i - \tilde{x})}{\mathrm{MAD}}
$$
*x tilde is the median. The constant 0.6745 makes the MAD comparable to a standard deviation for normally distributed data.*

```
from statistics import mean, stdev, median

# Upload MB per day for one file server, 14 days (toy data)
mb = [210, 195, 220, 205, 198, 215, 202, 9800, 208, 199, 640, 211, 204, 207]
#                                         ^ day 7: approved backup migration
#                                                           ^ day 10: ?

m, s = mean(mb), stdev(mb)
med = median(mb)
mad = median(abs(x - med) for x in mb)          # median absolute deviation

print(f"mean {m:.0f}  stdev {s:.0f}  |  median {med:.1f}  MAD {mad:.1f}")
for day, x in enumerate(mb):
    z = (x - m) / s
    rz = 0.6745 * (x - med) / mad                 # robust (modified) z-score
    flag = []
    if abs(z) > 3:  flag.append("z>3")
    if abs(rz) > 3.5: flag.append("robust>3.5")
    if flag:
        print(f"day {day:>2}: {x:>5} MB  z={z:5.2f}  robust={rz:7.1f}  {' '.join(flag)}")

# Output:
# mean 922  stdev 2558  |  median 207.5  MAD 6.5
# day  7:  9800 MB  z= 3.47  robust=  995.4  z>3 robust>3.5
# day 10:   640 MB  z=-0.11  robust=   44.9  robust>3.5
```
*Toy data: 14 days of uploads from one server. Day 7 is an approved migration. Day 10 has no explanation. The mean-based z-score sees only day 7.*

**Animation: Same 14 days, two ways of judging them**
1. Fourteen days of uploads. Most days sit near 200 MB. Two days stand out to the eye: day 7 and day 10.
2. Mean and standard deviation: the 9,800 MB migration drags the mean to 922 and the deviation to 2,558. Only day 7 passes z above 3; day 10 scores minus 0.11 and vanishes.
3. Median 207.5 and MAD 6.5 ignore the spike. Day 10 now scores 44.9, far beyond 3.5. The migration still scores high and is explained by its change ticket.
4. Act: record day 7 as a known-benign outlier in the baseline, and ask the owner about day 10. Exfiltration of a few hundred MB looks exactly like this.

**Baselines of what, exactly?** Useful baselines in hunting are narrow:

- **Per entity**: each admin account's usual tools, hours and target hosts (lesson 8). Each server's usual outbound destinations.
- **Per peer group**: what all finance laptops or all domain controllers normally run.
- **Time of day and week**: logins rise at the start of a shift, as PEAK notes. Activity at 03:00 on a Sunday is a different matter if the account never works then.
- **First seen**: a value with no history at all for this entity. This signal is behind the Storm-0558 case in *Logging and detection engineering*.

CISA, the NSA, the FBI and partner agencies wrote a 2024 joint guide on living off the land. The guide puts baselines at the centre: "Establish and continuously maintain baselines of network, user, administrative, and application activity". The baselines include "the sequence of use".

**Predict:** You build a 30-day baseline of VPN logins. Later you learn that an intruder used a stolen account throughout those 30 days. What happened to your baseline, and how do you guard against it?

*Answer:* The intruder's activity is **inside** the baseline, so it now counts as normal. Their source network, hours and targets are 'known'. Guards:

- Build baselines from a period you have reason to trust, for example after a password reset or before an incident window.
- Prefer narrow baselines that a person reviews. For example: which networks does each user log in from, and is each one explained?
- Keep the raw data, so that you can rebuild a baseline.
- Combine baselines with hypothesis hunts that do not depend on history.

A baseline is a description of the past, not a certificate that the past was clean.

> **tip:** Write the known-benign outliers down. Picture a baseline document that says "day 7: approved backup migration, change ticket 4471". That note saves the next hunter an hour. It also stops someone from escalating the same outlier again in three months. PEAK makes this documentation part of the Act phase.

**Quiz:** Why do the median and MAD find day 10, when the mean and standard deviation do not?
A. A single extreme value inflates the mean and standard deviation, but barely moves the median and MAD
B. The median ignores all values above 1,000
C. The modified z-score uses a lower threshold
D. Day 10 is the median value

*Answer:* A. A single extreme value inflates the mean and standard deviation, but barely moves the median and MAD. The 9,800 MB day pulls the mean from about 240 to 922. It pulls the standard deviation from about 121 to 2,558. So everything else looks 'within one deviation'. The median and the median absolute deviation depend on the middle of the data, so one or two extreme values hardly change them. The modified z-score does not use a lower threshold: its threshold is higher (3.5 against 3).

**Quiz:** PEAK suggests a scope of about 30 to 90 days and groups of similar systems. What goes wrong if you baseline all 4,000 machines (servers, laptops, domain controllers) as one group?
A. Nothing; more data always gives a better baseline
B. The query will time out
C. Normal behaviour for one role looks abnormal for another, so most outliers are role differences, and these differences hide real outliers within a role
D. Baselines must always cover exactly one machine

*Answer:* C. Normal behaviour for one role looks abnormal for another, so most outliers are role differences, and these differences hide real outliers within a role. A domain controller and a laptop do different things. In one mixed group, most 'outliers' are servers that look unlike laptops. A laptop that does something server-like disappears into the average. PEAK names the grouping of similar systems explicitly as a scoping step.

## Lesson 6: Hunting in EDR data I: process trees in KQL

An **EDR** (endpoint detection and response) agent records what happens on each machine: processes starting, files written, registry changes, network connections, DLLs loaded. Its alerts are rules over that telemetry. Hunting means querying the same telemetry yourself, for things no rule covers.

The most useful structure in endpoint data is the **process tree**: every process has a parent that started it.

Tiny example: `explorer.exe` (the Windows desktop shell) starts `excel.exe` when a user opens a spreadsheet. If Excel then starts `cmd.exe`, which runs `whoami.exe`, something inside the spreadsheet is running commands. The joint living-off-the-land guide says Office applications spawning `cmd.exe`, PowerShell, `wscript.exe` or `cscript.exe` "is a red flag, as it is uncommon". The guide advises establishing "baselines for normal parent-child process activities".

**Microsoft Defender advanced hunting** is the query interface to the telemetry of Defender for Endpoint. It is a widely used example of hunting in EDR data. Microsoft's documentation gives these facts about advanced hunting:

- It lets you "explore up to 30 days of raw Defender data" with **KQL** (Kusto Query Language, recalled from *Logging and detection engineering*).
- It returns at most 100,000 rows per query.
- It uses UTC for all data.

These are the endpoint tables you need first:

- `DeviceProcessEvents`: process creation and related events.
- `DeviceEvents`: miscellaneous event types, "including events triggered by security controls, such as Microsoft Defender Antivirus and exploit protection".
- `DeviceImageLoadEvents`: DLL loading events.
- `DeviceNetworkEvents`, `DeviceRegistryEvents`, `DeviceFileEvents`: connections, registry and file changes.
- `DeviceInfo`: one record per device update, with OS, sensor health and onboarding status.

The same ideas work in any EDR's query language, and on Sysmon data in a SIEM. Only the table and column names change.

**Animation: One process tree, three columns of one row**
1. A user opens a spreadsheet, and the spreadsheet's macro runs a command. Each arrow is one process starting another.
2. The event for cmd.exe's creation is one row in DeviceProcessEvents. The new process is in FileName and ProcessCommandLine.
3. The process that started it, excel.exe, is the initiating process. Its parent, explorer.exe, is also on the same row: two generations of ancestry without a join.
4. whoami.exe gets its own row, with cmd.exe as initiating process. Walking a tree further up or down means matching process IDs and creation times across rows.

```
// Hunt 1: Office applications starting shells or script hosts, last 30 days,
// with how many devices show the same pair (prevalence, lesson 4)
DeviceProcessEvents
| where Timestamp > ago(30d)
| where InitiatingProcessFileName in~ ("winword.exe", "excel.exe",
                                       "powerpnt.exe", "outlook.exe")
| where FileName in~ ("cmd.exe", "powershell.exe", "pwsh.exe",
                      "wscript.exe", "cscript.exe", "mshta.exe")
| summarize Devices = dcount(DeviceId), Events = count(),
            FirstSeen = min(Timestamp), Example = take_any(ProcessCommandLine)
    by InitiatingProcessFileName, FileName
| order by Devices asc

// Hunt 2: a tool renamed on disk; the PE version info keeps the original name
DeviceProcessEvents
| where Timestamp > ago(30d)
| where ProcessVersionInfoOriginalFileName in~ ("net.exe", "net1.exe",
        "netsh.exe", "wevtutil.exe", "cmd.exe")
| where tolower(FileName) != tolower(ProcessVersionInfoOriginalFileName)
| project Timestamp, DeviceName, FileName, FolderPath,
          ProcessVersionInfoOriginalFileName, ProcessCommandLine
```
*KQL for Defender advanced hunting, not run here. `in~` and `tolower()` compare without case. A case-insensitive comparison matters because Windows file names are case-insensitive.*

**Reading the operators.**

- `where` filters rows. Always filter on time first.
- `in~` tests membership and ignores case.
- `summarize ... by` groups rows and computes aggregates per group. Here `dcount()` counts distinct devices, `count()` counts events, `min()` gives the first time seen, and `take_any()` gives one example value.
- `order by Devices asc` puts the rarest pairs first.

**Hunt 2, renamed tools.** Renaming a built-in tool is ATT&CK T1036.003, Rename Legitimate Utilities. For example, an attacker copies `net.exe` to `net2.exe`, so a rule that matches the name misses it. The living-off-the-land guide points out the fix. The program's PE header (the Portable Executable header of Windows programs) stores the original name, so compare `OriginalFileName` with the name on disk.

Defender exposes the original name as `ProcessVersionInfoOriginalFileName`, and Sysmon as `OriginalFileName`. The tool list above comes from SigmaHQ's rule for this behaviour.

```
# Toy rows shaped like DeviceProcessEvents: DeviceName, InitiatingProcessFileName,
# FileName, ProcessVersionInfoOriginalFileName, ProcessCommandLine
events = [
 ("WS017", "excel.exe",    "cmd.exe",        "Cmd.Exe",        "cmd.exe /c whoami"),
 ("WS017", "cmd.exe",      "whoami.exe",     "whoami.exe",     "whoami"),
 ("WS088", "winword.exe",  "splwow64.exe",   "splwow64.exe",   "splwow64.exe 12288"),
 ("WS101", "explorer.exe", "update.exe",     "wevtutil.exe",   "update.exe cl Security"),
 ("WS150", "explorer.exe", "net2.exe",       "net.exe",        "net2.exe group /domain"),
 ("WS150", "explorer.exe", "powershell.exe", "PowerShell.EXE", "powershell.exe -File inv.ps1"),
]
OFFICE = {"winword.exe", "excel.exe", "powerpnt.exe", "outlook.exe"}
SHELLS = {"cmd.exe", "powershell.exe", "pwsh.exe", "wscript.exe", "cscript.exe", "mshta.exe"}

print("Hunt 1: Office application starts a shell or script host")
for dev, parent, child, orig, cmd in events:
    if parent.lower() in OFFICE and child.lower() in SHELLS:
        print("  ", dev, parent, "->", child, "|", cmd)

print("Hunt 2: on-disk name differs from the name in the PE version info")
for dev, parent, child, orig, cmd in events:
    if orig and orig.lower() != child.lower():
        print("  ", dev, child, "was built as", orig)

# Output:
# Hunt 1: Office application starts a shell or script host
#    WS017 excel.exe -> cmd.exe | cmd.exe /c whoami
# Hunt 2: on-disk name differs from the name in the PE version info
#    WS101 update.exe was built as wevtutil.exe
#    WS150 net2.exe was built as net.exe
```
*The same two hunts on six toy rows in Python. You can see exactly what each condition keeps.*

**Reading the result.** Hunt 1 returns one row: Excel on WS017 started `cmd.exe /c whoami`. Your next steps:

- Pull every process on WS017 within an hour of that event. You will find `whoami.exe` as its child.
- Find the file that Excel had open.
- Find how that file arrived (email, download).
- Check whether any other device opened the same file.

Hunt 2 returns two renamed tools. The one that clears the Security log under a false name is urgent.

**DLL loads.** `DeviceImageLoadEvents` supports the same stacking: for one DLL name, count devices per `FolderPath`. Suppose a DLL normally loads from `C:\Windows\System32`, but appears from a user-writable folder on one machine. That machine is worth a look.

**Quiz:** In a DeviceProcessEvents row for a newly created `cmd.exe`, which column names the program that started it?
A. InitiatingProcessFileName
B. FileName
C. ProcessVersionInfoOriginalFileName
D. DeviceName

*Answer:* A. InitiatingProcessFileName. FileName (with ProcessCommandLine) describes the new process. InitiatingProcessFileName is the process responsible for the event, here its parent. InitiatingProcessParentFileName goes one generation further up. The version-info column holds the name compiled into the file, and the renamed-tool hunt uses it.

**Quiz:** Why compare the original file name from the PE version information with the file name on disk?
A. Because the original file name contains the file's hash
B. Because Defender cannot record file names
C. Because the on-disk name is always wrong
D. Because an attacker can rename a copy of a built-in tool to avoid name-based rules, but renaming does not change the name stored inside the file

*Answer:* D. Because an attacker can rename a copy of a built-in tool to avoid name-based rules, but renaming does not change the name stored inside the file. Renaming a file changes its path, not its contents. The version resource inside the PE file still says net.exe. A mismatch between the two names on a known system tool is a cheap hunt with a strong signal. Legitimate mismatches exist (some installers ship renamed copies), so record them as known-benign.

## Lesson 7: Hunting in EDR data II: LSASS, WMI and sensors that go quiet

Lesson 6 hunted what processes start. This lesson hunts three other questions that endpoint data can answer:

- Who is reading credentials from memory?
- What runs remotely through WMI?
- Which machines have stopped reporting at all?

Tiny example of the third question: 500 laptops send events every few minutes. One laptop has sent nothing for 31 hours. It may sit powered off in a drawer. Or someone may have disabled its sensor. Absence is data, but only if you look for it.

**Who opens LSASS?** LSASS (Local Security Authority Subsystem Service, `lsass.exe`) is the Windows process that handles logons. It holds credential material in memory. For that reason, reading its memory is ATT&CK T1003.001, OS Credential Dumping: LSASS Memory.

Defender records process access to LSASS in `DeviceEvents`, with `ActionType == "OpenProcessApiCall"` and `FileName` set to `lsass.exe`. Jouni Mikkola wrote a community hunting query in Microsoft's Azure Sentinel repository that uses exactly that. The query joins each access to a file that the same process creates within a minute. In this way it catches a process that writes a dump.

Many legitimate programs open LSASS (security agents, backup and management tools), so a list of every access is noise. Stacking by the accessing program and its folder turns that noise into a short list.

```
// Which programs, from which folders, open LSASS, and on how many devices?
DeviceEvents
| where Timestamp > ago(30d)
| where ActionType == "OpenProcessApiCall" and FileName =~ "lsass.exe"
| summarize Devices = dcount(DeviceId), Calls = count(),
            Example = take_any(InitiatingProcessCommandLine)
    by InitiatingProcessFileName, InitiatingProcessFolderPath
| order by Devices asc
```
*KQL, not run here. The Python below runs the same aggregation on toy rows.*

```
from collections import defaultdict
# Toy DeviceEvents rows: OpenProcessApiCall on lsass.exe
calls = ([("avagent.exe", r"C:\Program Files\ExampleAV", f"WS{i:03d}") for i in range(180)]
       + [("bkpagent.exe", r"C:\Program Files\ExampleBackup", f"WS{i:03d}") for i in range(0, 180, 3)]
       + [("taskmgr.exe", r"C:\Windows\System32", "WS044")]
       + [("rundll32.exe", r"C:\Windows\System32", "WS131")]
       + [("dbgsvc.exe", r"C:\Users\Public", "WS131")])

devices = defaultdict(set)
for proc, folder, dev in calls:
    devices[(proc, folder)].add(dev)
for (proc, folder), devs in sorted(devices.items(), key=lambda kv: len(kv[1])):
    print(f"{len(devs):>4} device(s)  {proc:<13} {folder}")

# Output:
#    1 device(s)  taskmgr.exe   C:\Windows\System32
#    1 device(s)  rundll32.exe  C:\Windows\System32
#    1 device(s)  dbgsvc.exe    C:\Users\Public
#   60 device(s)  bkpagent.exe  C:\Program Files\ExampleBackup
#  180 device(s)  avagent.exe   C:\Program Files\ExampleAV
```
*Toy data: who opened LSASS on 180 workstations over 30 days, stacked by program and folder.*

**Animation: Devices per program that opened LSASS (toy data)**
1. Two agents open LSASS on dozens or all machines: deployed software, explained once and recorded.
2. Three programs on one device each. Task Manager can write a memory dump of any process, so an admin may have done this, and ATT&CK also lists attackers dumping LSASS with Task Manager.
3. rundll32.exe opening LSASS matches a procedure ATT&CK lists (the comsvcs.dll minidump). An unknown program in a world-writable folder is worse. Both on WS131: escalate.

**What WMI runs.** WMI (Windows Management Instrumentation) is the management interface of Windows. WMI can start processes on remote machines (ATT&CK T1047). According to the 2023 advisory AA23-144A, Volt Typhoon used `wmic process call create` to run `ntdsutil` on domain controllers. The advisory also names Impacket's `wmiexec` among the group's regular tools. Impacket is an open-source Python toolkit for Windows network protocols.

Processes that WMI starts have `WmiPrvSE.exe` (the WMI provider host) as their parent. So a classic hunt stacks the children of `WmiPrvSE.exe` across devices. SigmaHQ's rule for this hunt is by Roberto Rodriguez, author of the Threat Hunter Playbook (lesson 12). The rule warns you to expect false positives where WinRM (Windows Remote Management, Microsoft's remote administration protocol) is in legitimate use. So exclude what your management tools do, and look at the rest.

```
DeviceProcessEvents
| where Timestamp > ago(30d) and InitiatingProcessFileName =~ "wmiprvse.exe"
| summarize Devices = dcount(DeviceId) by FileName
| order by Devices asc
```

**Sensors that go quiet.** An attacker who disables or removes the EDR agent leaves a gap, not an alert. Two hunts catch that gap:

1. Find devices whose last event is older than expected. Run `summarize LastEvent = max(Timestamp) by DeviceId, DeviceName` over a week of events. Keep the devices that are quiet for more than a day.
2. Find devices that are onboarded but sent **nothing at all** in the window. Query 1 cannot find them, because a device with no rows produces no group. Start from the inventory: `DeviceInfo`, which also has `SensorHealthState` and `OnboardingStatus`. Keep the devices with no matching events. This query is a **left anti join**: it keeps rows from the left table that have no match on the right.

```
DeviceInfo
| summarize arg_max(Timestamp, *) by DeviceId
| where OnboardingStatus == "Onboarded"
| join kind=leftanti (DeviceProcessEvents | where Timestamp > ago(7d)
                      | distinct DeviceId) on DeviceId
```

```
from collections import defaultdict
from datetime import datetime, timedelta

now = datetime(2026, 11, 13, 12, 0)
# Inventory: every onboarded device (like DeviceInfo)
inventory = ["WS001", "WS002", "WS003", "SRV-FS1", "SRV-DC1"]
# Last process event seen from each device in the past 7 days (like
# DeviceProcessEvents | summarize max(Timestamp) by DeviceName)
last_event = {"WS001": now - timedelta(minutes=4),
              "WS002": now - timedelta(hours=31),     # went quiet yesterday
              "SRV-FS1": now - timedelta(minutes=1),
              "SRV-DC1": now - timedelta(minutes=2)}  # WS003: nothing all week

quiet = {d: t for d, t in last_event.items() if now - t > timedelta(hours=24)}
never = [d for d in inventory if d not in last_event]  # the "left anti join"

for d, t in quiet.items():
    print(f"{d}: silent for {(now - t) / timedelta(hours=1):.0f} h")
for d in never:
    print(f"{d}: onboarded but no events in 7 days")

# Output:
# WS002: silent for 31 h
# WS003: onboarded but no events in 7 days
```
*The two silence hunts on toy data. WS003 never appears in the event data, so only the inventory comparison finds it.*

**Case: HSE Ireland, 2021.** Conti ransomware hit Ireland's Health Service Executive (HSE), its national health service, on 14 May 2021. The independent review by PwC (a professional services firm) sets out the timeline:

- **18 March**: a staff member opened a malicious Excel attachment, on what the report calls the Patient Zero Workstation.
- **31 March**: the HSE's antivirus detected Cobalt Strike (a commercial attack-simulation tool that criminals widely abuse) and Mimikatz (a credential theft tool) there. But the antivirus "was set to monitor mode so it did not block the malicious commands".
- **From 7 May**: the attacker spread and used highly privileged accounts. Antivirus identified Cobalt Strike on six servers that day, but the alerts "were not appropriately actioned".
- **13 May**: the HSE's security provider wrote that there were "unhandled threat events since 7 May 2021 on at least 16 systems".

The review found "several missed opportunities to detect malicious activity, prior to the detonation phase of the ransomware".

**Animation: HSE 2021: 57 days in which the evidence existed**
1. Day 0 (18 March): a phishing Excel file infects the Patient Zero Workstation. Day 5: the attacker adds persistence so access survives a reboot.
2. Day 13 (31 March): antivirus detects Cobalt Strike and Mimikatz, in monitor mode, so nothing is blocked. A weekly hunt over 30 days of detections would list this machine.
3. Days 14 to 49: the incident responders later found no significant attacker activity. The detection is still sitting in the logs.
4. Day 50 (7 May): new malware, Active Directory reconnaissance, privileged accounts, Cobalt Strike detected on six servers. Alerts are not actioned.
5. Days 55 and 56: the security provider emails about two servers, then about unhandled threats on at least 16 systems. The response is scans and server restarts.
6. Day 57 (14 May): Conti ransomware runs across the HSE and several hospitals. Every earlier step was recorded by some tool.

> **warn:** "Detected" and "remediated" are not the end. At Hospital C, a voluntary hospital, the security provider advised that the risk was low, because antivirus had remediated the Cobalt Strike alerts. So nobody started an investigation. A recurring hunt over your own security-control detections is cheap. It shows which tool names fired, on which hosts, and whether in monitor mode or not. Such a hunt would have listed the Patient Zero Workstation six weeks early.

**Quiz:** Your silence hunt computes the last event time per device from DeviceProcessEvents over 7 days. It flags devices quiet for more than 24 hours. Which compromised machine can it never flag?
A. One whose sensor was disabled 8 days ago and has sent nothing since
B. One whose last process event was 3 days ago
C. One whose clock is wrong
D. One whose sensor stopped 30 hours ago

*Answer:* A. One whose sensor was disabled 8 days ago and has sent nothing since. A device with no events in the window produces no group, so it cannot appear in the output at all. You need to start from the inventory (DeviceInfo or your asset list) and find devices with no matching events: a left anti join. The query does catch the 30-hour case.

**Quiz:** In the HSE timeline, antivirus detected Cobalt Strike and Mimikatz on 31 March, in monitor mode. Which recurring hunt would most directly have shown that detection?
A. Stacking the DNS names every workstation resolves
B. A weekly review of all security-control detections, grouped by threat name and device, including ones not blocked
C. Baselining VPN logins
D. Searching for the ransomware's file hash

*Answer:* B. A weekly review of all security-control detections, grouped by threat name and device, including ones not blocked. The evidence was a detection that a security control had already recorded. Group all such detections by tool name and device. Treat 'not blocked' or 'remediated' as still needing a look. Then two well-known attack tools on one workstation go to the top of the list. The ransomware hash did not exist on that machine until 14 May.

## Lesson 8: An intelligence-driven hunt: living off the land and Volt Typhoon

**Living off the land** (LOTL) means that an attacker uses the tools already on the system. The 2024 joint guide *Identifying and Mitigating Living Off the Land Techniques* defines it as "the abuse of native tools and processes on systems, especially living off the land binaries, often referred to as LOLBins". CISA, the NSA, the FBI, three other US agencies and the cyber agencies of Australia, Canada, the UK and New Zealand wrote the guide. The LOLBAS project (Living Off The Land Binaries, Scripts and Libraries) catalogues these binaries.

Tiny example: `ntdsutil.exe` is Microsoft's own Active Directory maintenance tool. An administrator uses it to clean up metadata. An intruder uses it to copy the domain's password database. Same program, same signature, different intent. No hash list can distinguish the two uses, but a baseline of who normally runs the tool can.

**The trigger.** You read advisory AA24-038A on Volt Typhoon in *Cyber threat intelligence*. Its 2023 predecessor, AA23-144A, is the one aimed at hunters. It lists command lines the group ran, the logs that record them, and how to judge matches. Key points for hunting:

- Process creation with command lines (event 4688, or Sysmon) is the core evidence. If you must limit logging, focus on "systems that are externally facing or perform authentication or authorization, especially including domain controllers".
- `ntdsutil` copies of `ntds.dit` (the Active Directory database) leave ESENT events 216, 325, 326 and 327 in the Application log. ESENT (Extensible Storage Engine) is the database engine behind ntds.dit. The details of these events "should contain the file path where the file copies were created".
- `netsh interface portproxy` (forwarding a port to another host) creates a registry key under `HKLM\SYSTEM\CurrentControlSet\Services\PortProxy\v4tov4\tcp`. Defenders "should look for the presences of keys in this path".
- Event 1102 records that someone cleared the Security log.

**The hypothesis (ABLE).**

- Actor: a state-sponsored group living off the land.
- Behavior: an account runs `ntdsutil` to copy the AD database, sets up a port proxy, or clears logs.
- Location: domain controllers and internet-facing servers.
- Evidence: 90 days of process creation with command lines, ESENT events, registry events for the PortProxy key, Security event 1102, and admin logon history.

**Why a baseline is essential.** AA23-144A warns that LOTL commands "might appear on a system as the result of benign activity". It says that defenders "must evaluate matches ... applying their knowledge of the system and baseline behavior". The joint guide is specific about the baseline for privileged accounts: "what tools admins typically use, the commands they execute, their active timeframes, and the specific devices they interact with". The baseline includes the sequence of use.

**Animation: The hunt plan: four evidence sources, one per-account baseline**
1. One hypothesis, four independent evidence sources. If an attacker deletes the copied files, the ESENT events still hold the path where they were written.
2. Raw matches are ambiguous: admins run ntdsutil too. Each match is checked against what that account has done before on these hosts.
3. A port proxy key names a listening port and a destination. The advisory says to use those ports and addresses to find other hosts involved and the traffic sent through the proxy: a pivot from host to network data.
4. A confirmed ntds.dit copy by an unexpected account means escalation. AA24-038A advises assuming full domain compromise when Volt Typhoon activity is found.

```
# Baseline: which built-in admin tools each account ran on domain
# controllers in the previous 30 days (toy data)
baseline = {"svc-backup": {"wbadmin.exe"},
            "j.ortiz-adm": {"dsac.exe", "repadmin.exe", "dcdiag.exe"},
            "k.lee-adm": {"repadmin.exe", "ntdsutil.exe"}}   # k.lee does AD maintenance

# This week's process events on DCs: (day, account, tool, command line)
week = [
    ("Mon", "svc-backup",  "wbadmin.exe",  "wbadmin start backup -quiet"),
    ("Tue", "k.lee-adm",   "ntdsutil.exe", "ntdsutil (metadata cleanup)"),
    ("Wed", "j.ortiz-adm", "repadmin.exe", "repadmin /replsummary"),
    ("Thu", "j.ortiz-adm", "wmic.exe",     "wmic process call create ..."),
    ("Thu", "j.ortiz-adm", "ntdsutil.exe", "ntdsutil ... ifm ..."),
    ("Thu", "j.ortiz-adm", "netsh.exe",    "netsh interface portproxy add v4tov4 ..."),
]
for day, acct, tool, cmd in week:
    if tool not in baseline.get(acct, set()):
        print(f"{day} {acct:<12} first use of {tool:<13} {cmd}")

# Output:
# Thu j.ortiz-adm  first use of wmic.exe      wmic process call create ...
# Thu j.ortiz-adm  first use of ntdsutil.exe  ntdsutil ... ifm ...
# Thu j.ortiz-adm  first use of netsh.exe     netsh interface portproxy add v4tov4 ...
```
*Toy data: a 30-day baseline of which admin tools each account ran on domain controllers, then this week's events. The code prints only first uses.*

**Reading the result.** `k.lee-adm` runs `ntdsutil` on Tuesday. That use is in the baseline (that person does AD maintenance), so it does not appear. `j.ortiz-adm` has never used `wmic`, `ntdsutil` or `netsh` on a DC (domain controller). On Thursday that account runs all three: the same tools AA23-144A describes. That pattern is an escalation, not a note in a report.

Note what the baseline did. It did not decide that `ntdsutil` is bad. It removed the explained uses, so a person looks only at the unexplained ones. The same KQL shape works in Defender:

1. Build the set of (account, tool) pairs from the 30 days before this week. Defender keeps 30 days of native data. A longer baseline needs Sentinel or SIEM retention.
2. Keep this week's rows with no match, using `join kind=leftanti` as in lesson 7.

```
// Port proxy entries created on any device in the last 90 days
DeviceRegistryEvents
| where Timestamp > ago(90d)
| where RegistryKey has @"Services\PortProxy\v4tov4"
| project Timestamp, DeviceName, ActionType, RegistryKey,
          RegistryValueName, RegistryValueData, InitiatingProcessFileName,
          InitiatingProcessAccountName
```
*KQL, not run here. The @ prefix makes a verbatim string in KQL, so the backslashes are literal. AA23-144A says legitimate port proxies are rare: review every one. Defender keeps 30 days of native data. A 90-day window needs Sentinel retention or your SIEM.*

> **key:** Every LOTL hunt is a baseline hunt, even when it does not look like one. The tools are legitimate, so the evidence is never the tool alone. The evidence is the tool in a context that this environment has not seen before: used by an account, on a host, at a time, or in a sequence.

**Quiz:** Why does an indicator-based search (hashes of malicious files) find little in a Volt Typhoon intrusion?
A. The group mainly uses signed tools already present on Windows with valid accounts, so there are few attacker files to hash
B. Volt Typhoon encrypts all its files
C. Hash searches only work on Linux
D. The advisories publish no indicators at all

*Answer:* A. The group mainly uses signed tools already present on Windows with valid accounts, so there are few attacker files to hash. Living off the land means ntdsutil, wmic, netsh and PowerShell. These are Microsoft's own signed binaries, identical on every machine. Their hashes are the same for the admin and the attacker. The advisories do publish some indicators (for example of proxy tools). But you have to find the core activity by behaviour and baseline.

**Quiz:** A Volt Typhoon-style actor copied ntds.dit with ntdsutil and then deleted the copy. Which evidence from the hunt plan most likely still records where the actor wrote the copy?
A. Event 1102
B. ESENT events 216, 325, 326 and 327 in the Application log
C. The PortProxy registry key
D. The firewall log

*Answer:* B. ESENT events 216, 325, 326 and 327 in the Application log. AA23-144A notes that the details of the ESENT events should contain the file path where the copies were created. It says this path 'can greatly aid in a hunt operation', because an attacker can delete the files themselves. Event 1102 would only show that someone cleared a log. The port proxy and firewall evidence concern a different behaviour.

## Lesson 9: Hunting in network data: rare, regular and unresolved

Endpoint data shows what ran. Network data shows who talked to whom, how often and for how long.

Network evidence survives some things that endpoint evidence does not. For example, an attacker who wipes a machine cannot unsend its traffic. But the joint living-off-the-land guide notes a limit. Network artifacts "are largely transient". Also, "if there are no sensors in place to capture the traffic, then there will be no way to see the LOTL activity from a network perspective."

Tiny example: a workstation connects to the same external address every ten minutes, day and night. The timing varies by only a few seconds of jitter. The workstation never looked up a domain name for that address. Humans do not browse like that. Programs that check in with a controller do.

**Four network hunts that work with flow and Zeek logs.** Zeek is an open-source network monitor. It writes one log per protocol, such as `conn.log` for connections and `dns.log` for lookups. You met Zeek in *Logging and detection engineering*.

1. **Connections to IPs with no DNS lookup.** The joint guide says: "Look for raw connections to IP addresses without corresponding DNS requests." Software normally resolves names first. A hard-coded address skips that step.
2. **Rare destinations.** Stack external domains or addresses by how many internal hosts contact them (lesson 4). A domain that one host in 5,000 talks to is a lead.

3. **Regular timing.** Implants (malware that an attacker leaves on a machine) check in on a schedule. For each pair of host and destination, measure the gaps between connections. The **coefficient of variation** (CV) is the standard deviation divided by the mean. The CV is near 0 for a metronome and large for a human.

The robust statistics of lesson 5 apply here too. One long gap, such as a laptop asleep overnight, inflates the standard deviation. So a median-based spread is steadier.

4. **Traffic that does not fit the role.** The guide gives three examples:

- LDAP requests to a domain controller from non-domain Linux hosts. LDAP (Lightweight Directory Access Protocol) is the protocol that programs use to query a directory such as Active Directory.
- SMB across sites that a user has no reason to reach. SMB (Server Message Block) is a file-sharing protocol used mainly by Windows.
- A workstation that talks straight to a back-end database.

```
from statistics import mean, pstdev

# Toy Zeek-style records. dns: (host, answer IP); conn: (host, dest IP, start second)
dns = [("10.0.7.31", "198.51.100.20"), ("10.0.7.40", "198.51.100.20"),
       ("10.0.7.31", "192.0.2.80")]
conn = [("10.0.7.31", "198.51.100.20", t) for t in (5, 900, 2400, 2460)] # web, irregular
conn += [("10.0.7.40", "198.51.100.20", t) for t in (60, 1300)]
conn += [("10.0.7.55", "203.0.113.66", 600 * k + j)                        # every ~10 min
         for k, j in enumerate((0, 4, -3, 2, 1, -2, 3, 0))]

resolved = {(h, ip) for h, ip in dns}
print("No DNS answer before connecting:")
for pair in sorted({(h, ip) for h, ip, _ in conn} - resolved):
    print("  ", *pair)

print("Interval regularity per pair (coefficient of variation, CV):")
pairs = {}
for h, ip, t in conn:
    pairs.setdefault((h, ip), []).append(t)
for (h, ip), ts in sorted(pairs.items()):
    ts.sort()
    gaps = [b - a for a, b in zip(ts, ts[1:])]
    if len(gaps) >= 3:
        cv = pstdev(gaps) / mean(gaps)
        print(f"   {h} -> {ip}: {len(ts)} conns, mean gap {mean(gaps):.0f} s, CV {cv:.3f}")

# Output:
# No DNS answer before connecting:
#    10.0.7.55 203.0.113.66
# Interval regularity per pair (coefficient of variation, CV):
#    10.0.7.31 -> 198.51.100.20: 4 conns, mean gap 818 s, CV 0.721
#    10.0.7.55 -> 203.0.113.66: 8 conns, mean gap 600 s, CV 0.007
```
*Toy Zeek-style records. The regularity check skips pairs with fewer than four connections, because three gaps are the minimum to say anything about spread.*

**Animation: Two hosts, 80 minutes of connections**
1. A person browsing: four connections to a resolved web server, gaps of 895, 1,500 and 60 seconds. CV 0.72: irregular, as people are.
2. Another host connects to 203.0.113.66 eight times. Gaps of 593 to 605 seconds: mean 600, CV 0.007. That regularity is machine-like.
3. And the host never resolved a name for that address. Regular timing plus no DNS is a strong lead; next, find which process on 10.0.7.55 makes the connection.

**Join network data to host data.** A connection tells you the machine. The endpoint tells you the process. The guide's example: "Few processes (such as lsass.exe) should be talking to Kerberos via port 88." Kerberos is the main authentication protocol in Active Directory.

On Windows, Kerberos requests normally come from LSASS. So another program that sends traffic to port 88 deserves a look. The KQL query below lists those other programs, with the number of devices and connections for each.

```
DeviceNetworkEvents
| where Timestamp > ago(7d) and RemotePort == 88
| where InitiatingProcessFileName !~ "lsass.exe"
| summarize Devices = dcount(DeviceId), Conns = count()
    by InitiatingProcessFileName, InitiatingProcessFolderPath
| order by Devices asc
```

> **warn:** Every network hunt has benign twins. Software update agents and monitoring tools beacon (check in on a schedule) perfectly regularly. Some applications connect to fixed IP addresses by design. Content delivery networks make 'rare destination' lists long. Attackers add **jitter** (random variation in the check-in interval) on purpose to raise the CV. So combine signals (regular, rare, no DNS, unusual process) rather than trusting one.

**Quiz:** Host A's connection gaps to one address have a mean of 300 seconds and a standard deviation of 3 seconds. Host B's gaps have a mean of 300 seconds and a standard deviation of 240 seconds. Which host more likely makes automated check-ins, and what is each CV?
A. A: CV 0.01; B: CV 0.8. A is machine-like
B. Both are the same because the means are equal
C. B: CV 0.8 is more regular than A
D. A: CV 100; B: CV 1.25

*Answer:* A. A: CV 0.01; B: CV 0.8. A is machine-like. CV = standard deviation / mean. For A, 3 / 300 = 0.01. For B, 240 / 300 = 0.8. A connects almost exactly every five minutes. Scheduled software (benign or malicious) behaves like that. B varies like human activity.

The next questions for A: which process makes the connection, and is the destination rare?

**Quiz:** Why can the hunt for 'connection to an IP with no DNS lookup' produce false positives?
A. DNS logs never record lookups
B. Attackers always use DNS
C. Some legitimate software connects to hard-coded addresses. Lookups made through a different resolver, or cached long before the window, will be missing
D. Zeek cannot see IP addresses

*Answer:* C. Some legitimate software connects to hard-coded addresses. Lookups made through a different resolver, or cached long before the window, will be missing. The hunt only proves one thing: your DNS logs have no matching answer in your window. Three things produce the same pattern: hard-coded addresses in legitimate software, DNS answers cached before the window, and resolvers that you do not log. Treat a match as a lead. Combine it with rarity, timing and process.

## Lesson 10: Hunting in identity data: what the SolarWinds intruders left

An intruder with valid credentials runs no malware at the moment of login. The evidence is in identity data: who signed in, from where, to which machines, and with which account. Identity hunts ask one question: do those relationships look like the people and systems they belong to?

Tiny example: on a normal day, each workstation authenticates to other machines as the one person who uses it. A jump host is a hardened server that admins go through. A jump host authenticates as a few admins to many servers. Now suppose a workstation suddenly authenticates as four different accounts, including a domain admin and a service account. That workstation fits neither pattern.

**Case: what FireEye told hunters about UNC2452.** UNC2452 is the name that FireEye gave to the actor behind the SolarWinds intrusion. You know from *Logging and detection engineering* how FireEye found the intrusion. In late November 2020, FireEye investigated one odd MFA (multi-factor authentication) device registration. FireEye took the name Mandiant in 2021, and has been part of Google since 2022.

In December 2020, FireEye published its analysis of SUNBURST, the backdoor in SolarWinds Orion updates. The analysis described the actor's habits after the compromise. For each habit, it gave a **detection opportunity**.

- **Hostnames that match the victim.** The actor named its servers after real hostnames in the victim's network. Those names leaked in RDP (Remote Desktop Protocol) certificates. The certificates were visible in internet-wide scan data. So a search of scan data for your own hostnames could reveal impostor IPs. You could then check those IPs against remote-access logs.
- **IP addresses in the victim's country**, from virtual private servers (VPS). One opportunity is impossible travel: one account signs in from two places too far apart for the time between the logins. A second opportunity starts when you find one malicious login from an unusual **ASN**. An ASN (autonomous system number) identifies the network that owns an IP range. The opportunity is "looking at all logins from that ASN", alongside a baseline of ASNs normally used for remote access.

- **Lateral movement with different credentials.** The accounts used to move inside were "always different from those used for remote access". Opportunity: graph logons and look for "a one-to-many relationship between source systems and accounts". That means a single system that authenticates to many systems with many accounts, "a relatively uncommon occurrence during normal business operations".
- **Temporary file and task replacement.** The actor swapped a legitimate utility or scheduled task, used it, and then restored it. Opportunity: look for SMB sessions that follow a "delete-create-execute-delete-create pattern in a short amount of time". Also use "frequency analysis to identify anomalous modification of tasks".

FireEye called these habits "some of the best operational security" it had seen. FireEye added that the activity "can be detected through persistent defense". Every opportunity above is a hunt, not a signature.

```
from collections import defaultdict

# Internal logons (source host, account, destination host), one week, toy data
logons = [("WS010", "ana", "FS01"), ("WS010", "ana", "MAIL1"),
          ("WS022", "ben", "FS01"), ("JUMP1", "ops-adm", "SRV1"),
          ("JUMP1", "ops-adm", "SRV2"), ("JUMP1", "ops-adm", "SRV3"),
          ("WS077", "chen", "FS01"), ("WS077", "svc-sql", "DB01"),
          ("WS077", "k.lee-adm", "DC01"), ("WS077", "backup-adm", "FS02")]

accts, dests = defaultdict(set), defaultdict(set)
for src, acct, dst in logons:
    accts[src].add(acct); dests[src].add(dst)
print("source  accounts  destinations")
for src in sorted(accts, key=lambda s: -len(accts[s])):
    print(f"{src:<7} {len(accts[src]):>8}  {len(dests[src]):>12}")

# Remote-access logins: has this user ever come from this network (ASN) before?
history = {"ana": {"AS64500"}, "ben": {"AS64500", "AS64501"}}
today = [("ana", "AS64500"), ("ben", "AS64501"), ("ana", "AS64511")]
for user, asn in today:
    if asn not in history.get(user, set()):
        print(f"first time {user} logs in from {asn}")

# Output:
# source  accounts  destinations
# WS077          4             4
# WS010          1             2
# WS022          1             1
# JUMP1          1             3
# first time ana logs in from AS64511
```
*Toy data: one week of internal logons, then remote-access logins checked against each user's ASN history. AS64500 to AS64511 are numbers reserved for documentation.*

**Animation: One-to-many: a jump host versus a stolen foothold**
1. JUMP1 authenticates as one admin account to three servers. One account, many destinations: exactly what a jump host is for.
2. WS077 is chen's laptop. Chen signing in to the file server from it is normal.
3. The same laptop also authenticates as a service account, a domain admin and a backup admin, each to a different server. Many accounts from one source is the pattern FireEye described.
4. The hunt's output is a short list ranked by distinct accounts per source. Known jump hosts and admin workstations are recorded as explained; WS077 goes to incident response.

```
// One source device, many accounts: Active Directory logons, last 7 days
IdentityLogonEvents
| where Timestamp > ago(7d) and ActionType == "LogonSuccess"
| summarize Accounts = dcount(AccountName), Targets = dcount(DestinationDeviceName),
            AccountList = make_set(AccountName, 10)
    by DeviceName
| where Accounts >= 3
| order by Accounts desc
```
*KQL, not run here. IdentityLogonEvents holds on-premises Active Directory authentication events seen by Defender for Identity (Microsoft's identity sensor on domain controllers), plus some Entra ID sign-ins. Check the ActionType values in your tenant's schema reference before you rely on the filter.*

**Other identity hunts from the joint living-off-the-land guide.** Compare activity with each user's normal behaviour. The guide lists: "odd login hours, access that conflicts with expected work schedules or planned holiday breaks, rapid succession or high volume of access attempts followed by a successful login, unusual access paths, concurrent sign-ins from multiple geographic locations, and instances of impossible time travel."

The guide also makes a point about architecture: good architecture makes hunts sharper. For example, suppose domain administrator accounts may log in **only** to domain controllers. Other admins may log in only through privileged access workstations and bastion hosts. Privileged access workstations are dedicated machines used only for admin work. Bastion hosts are hardened jump servers. Then any admin logon from anywhere else is a finding, not one row among thousands.

**Quiz:** Your one-to-many hunt flags JUMP1 (1 account, 40 servers) and WS077 (4 accounts, 4 servers). Which host deserves escalation, and why?
A. JUMP1, because 40 destinations is more
B. Both equally, because both exceed a threshold
C. Neither, because valid credentials were used
D. WS077. Many different accounts from one ordinary workstation is the unusual pattern. One admin account that reaches many servers is the purpose of a jump host

*Answer:* D. WS077. Many different accounts from one ordinary workstation is the unusual pattern. One admin account that reaches many servers is the purpose of a jump host. FireEye's opportunity was many accounts from one source. Normal business rarely produces that pattern. The purpose of a jump host is to let one admin reach many servers. So record JUMP1 as known-benign. Valid credentials are exactly what this hunt is for. The logons succeed because the attacker holds real accounts.

**Quiz:** Why should you baseline the ASNs (networks) that users log in from, rather than individual IP addresses?
A. IP addresses cannot be logged
B. ASNs reveal the user's identity
C. ASNs never change
D. Home and mobile IPs change often, so per-IP baselines fill with false 'new' addresses. A user's networks are stable. FireEye saw the actor use several IPs per VPS provider

*Answer:* D. Home and mobile IPs change often, so per-IP baselines fill with false 'new' addresses. A user's networks are stable. FireEye saw the actor use several IPs per VPS provider. A user's home broadband or phone gets new addresses regularly. So a 'never seen this IP' check fires daily. The provider network changes rarely. FireEye noted that the actor used multiple IP addresses per VPS provider. So once you find one bad login from an unusual ASN, all logins from that ASN are worth a review.

## Lesson 11: From hunt to detection: the FireEye countermeasures

A hunt that works once should not need a person every time. Sqrrl's Hunting Loop put it plainly: "Don't waste your team's time doing the same hunts over and over. Once you find a technique that works to bring threats to light, automate it." PEAK's Act phase has a step called "create detections". Bianco's maturity model defines its top level, HMM4, by the automation of successful hunts.

But not every hunt query should page someone. A hunter can happily review a query weekly (40 rows, mostly explainable). The same query would overload an on-call analyst. So decide which form the query takes. If it is precise enough and cheap enough, it becomes an **alert**. If not, it stays a **scheduled hunt** that a person reviews on a regular schedule.

**Case: the FireEye red team tools, December 2020.** On 8 December 2020, FireEye disclosed that "a highly sophisticated attacker" had stolen its **red team** tools. Red team tools are the tools that FireEye staff use to emulate attackers in authorised tests. The tools ranged "from simple scripts used for automating reconnaissance to entire frameworks". None contained zero-day exploits.

Kevin Mandia, FireEye's chief executive, later told the US Senate that the company "developed more than 500 countermeasures". FireEye released the countermeasures publicly.

The GitHub repository of those countermeasures holds rules in four formats: Snort, YARA, ClamAV (an open-source antivirus engine) and HXIOC (indicators for the FireEye HX endpoint agent). The repository sorts the rules into two release states:

- **Production**: "rules that are expected to perform with minimal tuning."
- **Supplemental**: "rules that are known to require further environment-specific tuning and tweaking to perform, and are often used for hunting workflows."

The repository also listed a prioritised set of 16 CVEs to patch, to limit what the tools could do. The list starts with the Pulse Secure VPN file-read flaw CVE-2019-11510.

**Animation: FireEye, November to December 2020**
1. Late November: an MFA device-registration alert, followed up instead of dismissed, reveals an intrusion. The investigation finds the red team tools were taken.
2. 8 December: public disclosure, with more than 500 countermeasures split into production rules and supplemental hunting rules, plus a CVE list.
3. Having 'exhausted virtually every investigative lead', FireEye analysed its own SolarWinds server and decompiled the whole Orion platform.
4. 12 December: FireEye tells SolarWinds its Orion platform has been compromised.
5. 13 December: indicators and detections for SUNBURST are published, and kept updated with host and network indicators.

**Notice what made the timeline possible.** FireEye's path from one alert to SolarWinds was a hunt:

1. FireEye followed up an anomaly.
2. FireEye exhausted every lead.
3. FireEye tested a hypothesis ("our SolarWinds server is how they got in") by reverse engineering.

The output went straight into both forms: production rules for everyone's sensors, and supplemental rules for everyone's hunters.

**Which form should a hunt become?** Ask three questions:

1. **Volume**: how many matches per day or week? Compare that number with the capacity that the security operations centre (SOC) has agreed for one rule.
2. **Precision**: of past matches, how many were real or worth a person's time? (Remember the base-rate lesson in *Logging and detection engineering*.)
3. **Response**: can you write what the analyst should do when the rule fires? If you cannot, the query is not an alert yet.

```
# Four weeks of running three hunt queries by hand (matches per week)
hunts = {
    "Office app starts a shell":       [3, 2, 4, 1],
    "Rare process opens LSASS":        [41, 38, 45, 40],
    "New source host, 3+ admin accts": [1, 0, 0, 1],
}
CAPACITY = 5   # alerts per week the SOC agreed this one rule may add

for name, weekly in hunts.items():
    avg = sum(weekly) / len(weekly)
    verdict = ("production rule: alert" if avg <= CAPACITY
               else "supplemental: scheduled hunt, tune first")
    print(f"{name:<32} {avg:5.1f}/week  {verdict}")

# Output:
# Office app starts a shell          2.5/week  production rule: alert
# Rare process opens LSASS          41.0/week  supplemental: scheduled hunt, tune first
# New source host, 3+ admin accts    0.5/week  production rule: alert
```
*Toy data: four weeks of running three hunt queries by hand. The SOC agreed a capacity of 5 alerts per week for any one rule.*

**How a hunt becomes detection-as-code.** The hunt already produced most of what a detection needs:

- **The query**, cleaned and parameterised. For Defender, Microsoft notes that "you can use the same threat hunting queries to build custom detection rules".
- **Test cases**: the true positive that the hunt found becomes a must-match event. Each benign match that the hunt explained becomes a must-not-match event. This is the testing practice from *Logging and detection engineering*.
- **Documentation**: the hunt write-up records blind spots, false positives and response notes. These notes fill the sections of the Alerting and Detection Strategy.
- **A coverage tag**: the ATT&CK technique, so that the coverage map shows the detection.

Finally, the topic goes back on the backlog (PEAK's "re-add topic to backlog"). The topic returns because attackers change. The next hunt on the same technique starts from a better baseline.

> **key:** Hunts and detections are two ends of one pipeline. Precise, low-volume hunts become alerts. Noisy but valuable hunts become scheduled hunts with an owner and a regular review, like FireEye's supplemental rules. Once the hunter moves on, a hunt that never feeds detection leaves the organisation exactly as blind as before.

**Quiz:** The 'Rare process opens LSASS' hunt returns about 41 matches a week, and almost all are explainable. The SOC's budget for one rule is 5 a week. What should the hunt become?
A. A supplemental, scheduled hunt that a person reviews weekly while it is tuned, with known-benign programs recorded
B. A blocking rule that kills any process opening LSASS
C. Nothing; delete it because it found no intrusion
D. A production alert, because credential theft is severe

*Answer:* A. A supplemental, scheduled hunt that a person reviews weekly while it is tuned, with known-benign programs recorded. At 41 a week, the alert would overload the queue and teach analysts to ignore it. But the hunt still covers an important technique. FireEye's 'supplemental' state fits exactly: needs environment-specific tuning, used in hunting workflows. Tune with known-benign entries until volume and precision justify promotion. A rule that blocks all LSASS access would break security and backup agents.

**Quiz:** A hunt for Office applications that start shells found one real intrusion and three benign matches over four weeks. When the hunt becomes a detection, what should those four events become?
A. Allowlist entries for all four
B. A threat intelligence report
C. Test cases: the intrusion as must-match, the three benign matches as must-not-match
D. Nothing; they are history

*Answer:* C. Test cases: the intrusion as must-match, the three benign matches as must-not-match. The hunt has produced labelled examples. A detection's unit tests need exactly that. The real event proves that the rule still fires after future changes. The benign events measure false positives and guard against them. An allowlist entry for the true positive would hide the very thing that the rule exists to catch.

## Lesson 12: Measuring a hunt programme, and where to practise

How do you know that a hunting team is worth its cost? The obvious metric is "intrusions found", but it is the wrong metric to lead with. PEAK's metrics article (Bianco, August 2023) explains why. Intrusions found is "probably the most obvious measure, it's not a strong indicator of success".

The reason: hunters do not control whether an adversary is present. A team that hunts well in a network with no intruder finds no intruders. That team has still made the network harder to attack.

Tiny example: in one quarter, a team runs four hunts and finds one intrusion. The same hunts also create four detections, close a logging gap on the domain controllers, and find three misconfigured servers. Judged only by intrusions, the quarter scored 1. Judged by what changed, the quarter moved the organisation a long way.

**PEAK's five metrics:**

1. Detections created or updated.
2. Incidents opened during the hunt, or later because of detections that the hunt created. (To count these, track which detection came from which hunt.)
3. Gaps identified and gaps closed: missing visibility, access, documentation or tooling.
4. Vulnerabilities and misconfigurations identified and closed.
5. Techniques hunted, counted as unique ATT&CK techniques (or kill chain stages, or Pyramid of Pain levels).

**TaHiTI's list** overlaps with PEAK's and adds one metric: the **dwell time of the findings**. Report the dwell time for any compromise that a hunt uncovers, because the point of hunting is to reduce dwell time. TaHiTI also counts new threat intelligence created and new preventive measures recommended.

```
# One quarter's hunt log (toy data). Outcome follows TaHiTI:
# proven, disproven, inconclusive, or failed (data not available).
hunts = [
  {"id": "H-01", "techniques": ["T1003.003"], "outcome": "disproven",
   "detections": 1, "gaps_found": 1, "gaps_closed": 1, "vulns": 0},
  {"id": "H-02", "techniques": ["T1059.001", "T1566.001"], "outcome": "disproven",
   "detections": 2, "gaps_found": 0, "gaps_closed": 0, "vulns": 2},
  {"id": "H-03", "techniques": ["T1090.001"], "outcome": "failed",
   "detections": 0, "gaps_found": 2, "gaps_closed": 0, "vulns": 0},
  {"id": "H-04", "techniques": ["T1078", "T1021.002"], "outcome": "proven",
   "detections": 1, "gaps_found": 0, "gaps_closed": 0, "vulns": 1},
]
total = lambda k: sum(h[k] for h in hunts)
techniques = {t for h in hunts for t in h["techniques"]}
print("hunts:", len(hunts), "| incidents (proven):",
      sum(h["outcome"] == "proven" for h in hunts))
print("detections created or updated:", total("detections"))
print(f"gaps found / closed: {total('gaps_found')} / {total('gaps_closed')}")
print("vulnerabilities and misconfigurations found:", total("vulns"))
print("unique ATT&CK techniques hunted:", len(techniques))

# Output:
# hunts: 4 | incidents (proven): 1
# detections created or updated: 4
# gaps found / closed: 3 / 1
# vulnerabilities and misconfigurations found: 3
# unique ATT&CK techniques hunted: 6
```
*Toy data: one quarter's hunt log with TaHiTI outcomes. The code reduces the log to PEAK's metrics.*

**Animation: One quarter of hunting, by what changed (toy data)**
1. Four hunts, one incident. Reported alone, that looks like a 25% hit rate and invites the question 'why fund this?'.
2. The same quarter also produced four detections that now run without a hunter, and three vulnerabilities or misconfigurations reported for fixing.
3. Three data gaps found, one closed. The two still open are the most actionable number on the chart: they are blind spots someone must fund.
4. Six unique ATT&CK techniques hunted. Over quarters, this shows which parts of the matrix have been examined by a person, not only covered by a rule.

**How to run the programme.**

- **Do not hunt what is already detected.** TaHiTI says: "Continuous insight into the state of detection mechanisms is required to avoid hunting for malicious activity that is already covered by traditional detection mechanisms." Overlay hunted techniques on the detection coverage map from *Logging and detection engineering*.
- **Keep a backlog and a regular schedule.** Fill the backlog with abstracts from intelligence, incidents, coverage gaps and new data sources (lesson 3). Prioritise the abstracts by threat relevance and by the value of the systems involved.

- **Document every hunt**, including disproven and failed ones. Record the hypothesis, data and time range, queries, results, known-benign findings, gaps and outputs.
- **Know your tools.** Use SIEM and EDR query languages for most hunts. To ask live questions of many endpoints at once, use osquery or Velociraptor. The osquery tool exposes an operating system as a "high-performance relational database" of SQL tables. In Velociraptor, a hunt collects one or more artifacts (packaged queries) from a whole group of systems.
- **Stay authorised.** Hunt only in data and systems that your role permits. Treat what you read about colleagues with the same care as any personal data.

**Where to practise, legally.** Practise only on platforms that invite you, or in a lab that you own.

- [KC7](https://kc7cyber.com/): free, realistic intrusion investigations that you play by querying logs in KQL.
- [Splunk Boss of the SOC v3](https://github.com/splunk/botsv3): a free, pre-indexed security dataset. Run stacking and baseline hunts on it in a local Splunk.
- [Threat Hunter Playbook](https://github.com/OTRF/ThreatHunter-Playbook): Roberto Rodriguez's open project of hunting notebooks. The notebooks run against pre-recorded security datasets.
- [CyberDefenders](https://cyberdefenders.org/) and [Blue Team Labs Online](https://blueteamlabs.online/): blue-team investigations with real-looking logs.
- [CyLab Security Academy](https://cylabacademy.org/): a free cybersecurity education programme and competition, created at Carnegie Mellon University. Use it for fundamentals that you want to reinforce.
- Your own lab VM with Sysmon or a trial EDR: emulate a technique, then hunt for it without looking at the alert.

> **key:** Measure a hunt programme by what it changes: detections created, gaps and vulnerabilities closed, techniques examined, and the dwell time of anything it finds. Intrusions found matter most when they happen. But a quarter without an intrusion is not a failed quarter if the organisation is harder to attack at the end of the quarter.

**Quiz:** Which metric does PEAK call the most obvious measure of a hunting team, but not a strong indicator of success?
A. Gaps identified and closed
B. Unique ATT&CK techniques hunted
C. Detections created or updated
D. Number of incidents found during hunts

*Answer:* D. Number of incidents found during hunts. Bianco calls incidents found the most obvious measure, but 'not a strong indicator of success'. The reason is that hunters do not control whether an adversary is present or active. The other three options measure lasting improvements that the team does control.

**Quiz:** A hunt team spends a month hunting for encoded PowerShell. A tested production rule for encoded PowerShell already exists and fires reliably. What does TaHiTI suggest the team should have done first?
A. Checked the state of existing detections, to avoid hunting for activity that traditional detection already covers
B. Hunted only for file hashes
C. Nothing; repeating hunts is always good
D. Bought a new EDR

*Answer:* A. Checked the state of existing detections, to avoid hunting for activity that traditional detection already covers. TaHiTI says continuous insight into the state of detection mechanisms is required 'to avoid hunting for malicious activity that is already covered'. Hunting time is scarce. Spend it where the coverage map is empty or untested.

**Quiz:** A hunt is disproven: no ntds.dit copies appeared on any domain controller in 90 days. What belongs in its write-up?
A. A statement that the network is secure
B. The hypothesis, data and time range checked, queries used, known-benign ntdsutil uses by named admins, any gaps found, and the detection or baseline it produced
C. Only the queries
D. Nothing; disproven hunts are not documented

*Answer:* B. The hypothesis, data and time range checked, queries used, known-benign ntdsutil uses by named admins, any gaps found, and the detection or baseline it produced. A disproven hunt is evidence of one thing: one behaviour did not occur in the data you had, for the period you checked. Write down exactly what was checked, what was benign and what was missing. That record lets the next hunter build on the hunt. The record also keeps anyone from overstating the result as 'the network is secure'.

## Sources

- [Clifford Stoll: Stalking the Wily Hacker (Communications of the ACM, May 1988)](https://nsarchive.gwu.edu/sites/default/files/documents/5626281/Clifford-Stoll-Communications-of-the-ACM.pdf)
- [Wikipedia: The Cuckoo's Egg (book)](https://en.wikipedia.org/wiki/The_Cuckoo%27s_Egg_(book))
- [Splunk: Introducing the PEAK Threat Hunting Framework (2023)](https://www.splunk.com/en_us/blog/security/peak-threat-hunting-framework.html)
- [Splunk: Hypothesis-Driven Hunting with the PEAK Framework](https://www.splunk.com/en_us/blog/security/peak-hypothesis-driven-threat-hunting.html)
- [Splunk: Baseline Hunting with the PEAK Framework](https://www.splunk.com/en_us/blog/security/peak-baseline-hunting.html)
- [Splunk: Measuring Hunting Success with PEAK](https://www.splunk.com/en_us/blog/security/peak-threat-hunting-metrics.html)
- [TaHiTI: a threat hunting methodology (Dutch financial sector whitepaper)](https://www.betaalvereniging.nl/wp-content/uploads/2026/03/TaHiTI-Threat-Hunting-Methodology-whitepaper.pdf)
- [Sqrrl: The Threat Hunting Reference Model Part 2, The Hunting Loop (2015)](https://www.threathunting.net/files/The%20Threat%20Hunting%20Reference%20Model%20Part%202_%20The%20Hunting%20Loop%20_%20Sqrrl.pdf)
- [David Bianco: A Simple Hunting Maturity Model (2015)](https://detect-respond.blogspot.com/2015/10/a-simple-hunting-maturity-model.html)
- [CISA, NSA, FBI and partners: Identifying and Mitigating Living Off the Land Techniques (2024)](https://www.cisa.gov/sites/default/files/2025-03/Joint-Guidance-Identifying-and-Mitigating-LOTL508.pdf)
- [CISA AA23-144A: PRC state-sponsored cyber actor living off the land to evade detection](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-144a)
- [CISA AA24-038A: PRC state-sponsored actors compromise US critical infrastructure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a)
- [Microsoft Learn: Advanced hunting overview](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [Microsoft Learn: DeviceProcessEvents table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
- [Microsoft Learn: DeviceEvents table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceevents-table)
- [Microsoft Learn: DeviceInfo table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceinfo-table)
- [Azure Sentinel hunting query: LSASS credential dumping (Jouni Mikkola)](https://github.com/Azure/Azure-Sentinel/blob/master/Hunting%20Queries/Microsoft%20365%20Defender/Credential%20Access/lsass-credential-dumping.yaml)
- [NIST/SEMATECH e-Handbook: Detection of outliers (modified z-score)](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm)
- [PwC for the HSE: Conti cyber attack on the HSE, independent post incident review (2021)](https://about.hse.ie/publications/conti-cyber-attack-on-the-hse-independent-post-incident-review/)
- [FireEye (Mandiant): Unauthorized access of FireEye red team tools (8 Dec 2020)](https://cloud.google.com/blog/topics/threat-intelligence/unauthorized-access-of-fireeye-red-team-tools)
- [FireEye: Red Team Tool Countermeasures (GitHub)](https://github.com/mandiant/red_team_tool_countermeasures)
- [Kevin Mandia, prepared statement to the Senate Intelligence Committee (Feb 2021)](https://www.intelligence.senate.gov/wp-content/uploads/2024/08/sites-default-files-documents-os-kmandia-022321.pdf)
- [Mandiant (FireEye): SolarWinds supply chain compromise with SUNBURST backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)
- [SigmaHQ: Potential Defense Evasion Via Binary Rename](https://github.com/SigmaHQ/sigma/blob/master/rules/windows/process_creation/proc_creation_win_renamed_binary.yml)
