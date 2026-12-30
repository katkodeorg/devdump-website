# Logging and detection engineering

What to log and how to ship, shape and time it; SIEM queries, Sigma, ATT&CK, detection as code, precision and base rates, tuning, correlation and UEBA, through Target, Equifax, FireEye, Storm-0558 and Uber.

Security · Core · 17 lessons · about 204 minutes · https://devdump.katkode.com/courses/logging-detection-engineering

Why it matters: What to log, SIEM pipelines, Sigma rules, ATT&CK mapping and detection as code.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [Windows for security: accounts, processes, registry and event logs](https://devdump.katkode.com/courses/windows-for-security.md), [Linux for security: users, permissions, processes and logs](https://devdump.katkode.com/courses/linux-for-security.md)

## What you will learn

- Choose log sources and retention for an environment by walking an attack path, and explain what logging everything costs
- Normalise syslog, JSON and Windows events into one schema with correct UTC timestamps
- Write a Sigma rule, convert it to a SIEM query, and test it with sample events in CI
- Compute precision from a base rate and false positive rate, and explain why a 99% accurate rule can drown analysts
- Tune with safe allowlists and write correlation rules with sliding windows
- Map detections to ATT&CK, validate them with emulation, and report coverage and MTTD honestly

## Lesson 1: Why log at all, and why not log everything

A **log** is a timestamped record that a program writes when something happens: a sign-in, a process starting, a file being read. You met the raw material in earlier courses: Windows event IDs such as 4624 and 4688, Sysmon, `auth.log` and the systemd journal on Linux, and network records from Zeek, Suricata and NetFlow. This course is about the engineering that turns those records into decisions.

Tiny example: one Windows event says user `deploy` failed to sign in to server FS01 from 203.0.113.45 at 14:14:31 UTC. That single record can serve three different jobs.

**1. Detection: notice it now.** A rule sees 40 such failures in five minutes and raises an **alert** (a notification that a person or an automated playbook must look at).

**2. Investigation: reconstruct it later.** Weeks later, a responder asks "when did this address first appear, and which accounts did it try?" Only stored logs can answer.

**3. Compliance and accountability: prove it.** Laws, contracts and auditors ask you to show who accessed what. A US federal memo, **OMB M-21-31** (Office of Management and Budget memorandum, August 2021, written after the SolarWinds intrusion), sets logging maturity tiers for agencies and, for many log types, requires 12 months in fast "active" storage plus 18 more months in cheap "cold" storage.

**Why not simply log everything?** Because every event has a cost: network to ship it, licence or compute to index it, disk to keep it, and analyst time when a search returns too much. Logs can also hold secrets and personal data that then need protecting.

Cloud providers make the trade-off explicit. AWS (Amazon Web Services) CloudTrail, Amazon's audit log of API calls, records **management events** (control-plane actions, which manage resources, such as changing an IAM (Identity and Access Management) policy) by default. **Data events** (data-plane actions, which use the data inside a resource, such as reading an object from S3, the Simple Storage Service, with `GetObject`) are *off* by default, are "often high-volume activities", and cost extra. Someone has to decide, bucket by bucket, whether knowing who read each file is worth the bill.

**Animation: Retention decides what an investigation can see**
1. An intruder gets in on day 0 and stays. Nobody notices yet. (Illustrative numbers; Equifax's attackers went unnoticed for 76 days.)
2. Day 76: the intrusion is detected. Responders now need to know how it began, which means events from day 0.
3. With only 30 days of searchable logs, the evidence covers days 46 to 76. The first 46 days, including the way in, are already gone.
4. With 12 months kept, the whole intrusion is on record. Retention is chosen by how long intruders stay hidden, not by how big the disk is.

> **key:** The log you need is usually older than the moment you learn you need it. Decide what to collect and how long to keep it from the questions an investigation will ask, then pay for that deliberately.

**Detection engineering** is the discipline this course teaches: choosing data, writing the logic that turns it into alerts, testing that logic, and keeping it working as systems change. Employers ask for it: in a sample of 100 security job postings DevDump reviewed, 41 asked for detection engineering or detection as code, and 79 asked for security automation and scripting, which is how detection work gets done.

The course runs in the order you would build a programme: what to collect, how it is shaped and moved, how to query it, how to write, test and tune detections, how to measure them, and five real cases where logging made or broke the outcome.

**Quiz:** A team keeps 14 days of searchable logs. An intrusion is discovered 60 days after it began. Which question can they still answer from their logs?
A. What the intruder did in the last two weeks
B. How the intruder first got in
C. Every account the intruder touched
D. Nothing at all, logs older than 14 days corrupt the rest

*Answer:* A. What the intruder did in the last two weeks. Only the most recent 14 days survive, so they can describe recent activity but not the way in or the full scope. That gap is why retention is set from expected dwell time (how long intruders stay unnoticed).

**Quiz:** Why are AWS CloudTrail data events, such as S3 object reads, off by default?
A. They are not security-relevant
B. AWS cannot record object reads
C. They are high-volume and cost extra, so each organisation chooses where they are worth it
D. They duplicate management events exactly

*Answer:* C. They are high-volume and cost extra, so each organisation chooses where they are worth it. AWS's documentation says data events are often high-volume and carry additional charges. For a bucket of sensitive data they can be the only record of who read what, so the choice should be deliberate.

## Lesson 2: What to log, source by source

Each log source sees a different slice of an attack, and none sees all of it. The practical way to choose sources is to walk through an attack and ask, step by step, "where would this show up?"

Tiny example: a phishing email leads to a click, a script, a stolen password, a new MFA (multi-factor authentication) device and finally data leaving. The email gateway sees step one, the endpoint sees the script, and only the identity provider sees the sign-in with a stolen password.

The sources most programmes start with:

- **Endpoint**: process creation with full command lines (Sysmon event 1 or Windows 4688 with command-line auditing), PowerShell script blocks (4104); on Linux, process and file events from **auditd** (the Linux Audit daemon, which writes kernel audit records) or Sysmon for Linux; and an **EDR** (endpoint detection and response) agent, which records process, file and network activity and can block or isolate a machine.
- **Identity provider (IdP)**: the service that signs users in for many apps, such as Microsoft Entra ID or Okta. Sign-ins and their source address, MFA prompts and answers, MFA device registrations, password resets, admin role changes.
- **Cloud control plane**: the management API of each cloud account (AWS CloudTrail management events and their equivalents): who created keys, changed policies, opened storage to the internet.

- **Network**: firewall allow and deny records, flow records (NetFlow or IPFIX), Zeek's `conn.log`, `dns.log` and `http.log`, and IDS alerts.
- **DNS**: query logs from your resolvers: which internal host asked for which name. They catch lookups of known-bad domains and DNS tunnelling, and they survive encryption of the traffic that follows.
- **Web proxy**: URL, user, bytes in and out, user agent for outbound web traffic.
- **Email**: gateway verdicts, sender, recipients, attachment hashes and URL clicks; and **mailbox audit logs** recording who read or moved mail.
- **Application**: your own software's security events: sign-ins, permission changes, exports, admin actions.

**Animation: Which source sees which step of one intrusion**
1. Rows are steps of one intrusion, columns are sources. 1 means the source records the step clearly, 0.5 partly, 0 not at all. Simplified: real coverage depends on configuration.
2. The endpoint column is strong for what runs on a machine (the script, its network calls) and blind to everything that happens in the identity provider or the cloud.
3. Steps 5 to 7 use valid credentials. No malware runs, so endpoint and network see nothing unusual. Only identity and cloud logs record them.
4. Command and control (C2: the channel an attacker uses to steer infected machines) shows up in three sources at once, and partly in a fourth. Overlap is useful: if one sensor fails, another still sees it.

**Your own application logs** are often the weakest. M-21-31 lists the minimum each event should carry: an accurate timestamp, a status code, a device identifier, a session or transaction ID, source and destination IP, the user name or ID and the command executed where appropriate, key-value formatting where possible, and a unique event identifier per event type for correlation.

```
{"@timestamp": "2026-11-13T14:20:07.312Z", "event.id": "a1f3c9e2",
 "event.action": "report.export", "event.outcome": "success",
 "user.id": "u-1042", "user.name": "dana", "session.id_hash": "9c1e7d0a",
 "source.ip": "198.51.100.10", "http.response.status_code": 200,
 "report.rows": 48211, "service.name": "billing-api"}
```
*One application audit event as a single JSON line: who, what, when, from where, result, and how much. The session ID is stored hashed, never raw.*

> **warn:** Never write secrets into logs. The OWASP Logging Cheat Sheet lists data to exclude or mask: passwords, access tokens, session identifiers (hash them if you need to follow a session), encryption keys, connection strings and sensitive personal data. Logs are copied widely, so anything in them leaks widely.

**Quiz:** An attacker signs in with a stolen password, approves their own newly registered MFA device, and reads files in a SaaS (software as a service: a hosted web application) app. No program runs on any company laptop. Which source is most likely to show it?
A. Endpoint process creation logs
B. The identity provider's sign-in and MFA registration logs
C. Firewall deny records
D. DNS query logs

*Answer:* B. The identity provider's sign-in and MFA registration logs. Valid-credential intrusions leave little on endpoints or networks. The identity provider records the unusual sign-in and the new device, which is exactly the signal FireEye, a US security company, followed in 2020 (lesson 16).

## Lesson 3: Log formats: syslog, JSON and Windows XML

A **log format** is the layout of the fields inside one record. A parser must know the layout to pull out the user, the address and the time; get it wrong and the fields land in the wrong columns or nowhere.

Tiny example: the same failed SSH sign-in, written two ways:

```
Nov 13 09:14:04 web1 sshd[2190]: Failed password for deploy from 203.0.113.45 port 51530 ssh2
<38>1 2026-11-13T14:14:04.000Z web1 sshd 2190 - - Failed password for deploy from 203.0.113.45 port 51530 ssh2
```

The first is classic BSD syslog as a collector writes it to a file such as auth.log (on the wire it would start with the PRI, `<38>`); the second is the newer syslog protocol. Same event, different amounts of certainty.

**Syslog** is the old Unix logging convention: programs send short text messages to a local or remote collector. Two RFCs (Request for Comments, the Internet's standards documents) describe it:

- **RFC 3164** (2001) documented the BSD syslog format already in use: `<PRI>Mmm dd hh:mm:ss HOSTNAME TAG: message`. The timestamp has **no year and no time zone**; the RFC itself notes that people bolt on scripts to add the year and that this still does not fix the time zone.
- **RFC 5424** (2009) defines a stricter header: `PRI VERSION TIMESTAMP HOSTNAME APP-NAME PROCID MSGID STRUCTURED-DATA MSG`. The timestamp follows RFC 3339, the Internet profile of the ISO 8601 date and time standard (full date, time, an optional fraction of a second, and a required offset from UTC), and a dash (the NILVALUE) marks any field the sender does not know.

The leading **PRI** (priority) packs two numbers into one: the **facility** (which part of the system, 0 to 23) and the **severity** (0 Emergency to 7 Debug).

$$
\mathrm{PRI} = 8 \times \mathrm{Facility} + \mathrm{Severity}
$$
*RFC 5424 section 6.2.1. Facility 4 is security/authorization messages and severity 6 is Informational, so the example's PRI is 8 x 4 + 6 = 38.*

**Animation: Taking apart one RFC 5424 header**
1. Nine fields: PRI and VERSION run together (<38>1), the rest are separated by single spaces. The time is shortened here to fit; the real field is 2026-11-13T14:14:04.000Z.
2. PRI 38 decodes to facility 4 (security/authorization) and severity 6 (Informational): 38 = 8 x 4 + 6.
3. The timestamp carries a date, a year, milliseconds and an explicit zone (Z means UTC). A collector in any time zone reads it the same way.
4. MSGID and STRUCTURED-DATA are dashes: the sender had nothing to put there. Structured data, when present, holds key=value pairs in brackets, which parsers love.
5. Everything after the header is free text. Pulling the user and address out of it still needs a parser that knows how sshd words its messages.

**Predict:** A message has facility 10 (the second security/authorization facility) and severity 4 (Warning). What PRI goes in the angle brackets?

*Answer:* 8 x 10 + 4 = **84**, written `<84>`. Going the other way, divide by 8: the quotient is the facility and the remainder is the severity (84 / 8 = 10 remainder 4). RFC 5424 forbids leading zeros except for PRI 0.

**JSON** (JavaScript Object Notation) logs are self-describing: every value travels with its key, values can nest, and adding a field does not break old parsers. Cloud services (CloudTrail, identity providers, SaaS audit APIs) mostly emit JSON, and many teams make their own applications log one JSON object per line.

**Windows** stores events in a binary format and renders them as **XML** (Extensible Markup Language) with a `System` part (provider, Event ID, time, computer) and an `EventData` part of named fields, as you saw for 4624. Forwarding agents usually convert them to JSON on the way out.

**Transport matters too.** Classic syslog over UDP (RFC 5426) gives no delivery guarantee, so messages can vanish under load without anyone noticing; RFC 5425 defines syslog over TLS, which is reliable and encrypted. RFC 9662 (2024) updates it: TLS 1.2 stays mandatory, TLS 1.3 should be supported and preferred, and a forward-secret cipher suite is preferred.

**Quiz:** Two data centres, in London and Chicago, send RFC 3164 syslog to one collector. Why is ordering their events by timestamp unreliable?
A. RFC 3164 timestamps are in seconds, not milliseconds
B. UDP reorders packets by priority
C. Syslog sorts messages by PRI, not time
D. RFC 3164 timestamps carry no time zone (and no year), so 09:14 in Chicago and 09:14 in London look identical

*Answer:* D. RFC 3164 timestamps carry no time zone (and no year), so 09:14 in Chicago and 09:14 in London look identical. Without a zone, the collector has to guess each sender's offset. RFC 5424 fixes this by requiring RFC 3339 timestamps with an offset or Z. Lesson 6 shows what a wrong guess does to an investigation.

**Quiz:** Which is the PRI of a message with facility 13 (log audit) and severity 5 (Notice)?
A. 18
B. 65
C. 109
D. 135

*Answer:* C. 109. 8 x 13 + 5 = 104 + 5 = 109.

## Lesson 4: Normalisation: one event, one shape (ECS and OCSF)

**Normalisation** means rewriting events from many sources into one shared set of field names and values, so one query or rule works across all of them.

Tiny example: a failed sign-in arrives three ways. sshd writes free text (`Failed password for deploy from 203.0.113.45`). Windows 4625 has `TargetUserName` and `IpAddress`. An identity provider's JSON might say `actor` and `client.ipAddress`. Without normalisation, the rule "more than 20 failures per source address" must be written three times, and the third copy is the one nobody updates.

Two open **schemas** (agreed lists of field names, types and meanings) are widely used:

- **ECS, the Elastic Common Schema**, an open-source specification from Elastic. Fields are dotted names: `@timestamp` (when the event originated), `event.category` (big buckets such as `authentication` or `process`), `event.outcome` (`success`, `failure` or `unknown`), `user.name`, `source.ip`, `host.name`, and `event.original` for the raw text. ECS is permissive: data that does not fit can go in custom fields.
- **OCSF, the Open Cybersecurity Schema Framework**, an open standard built from categories, **event classes** and an attribute dictionary. A failed logon is class `Authentication` (class_uid 3002) in category Identity and Access Management (3), with `activity_id` 1 (Logon) and `status_id` 2 (Failure). Its `type_uid` is defined as class_uid x 100 + activity_id, so 300201.

You do not need to memorise either. You need the habit: pick one schema, map every source into it at ingest, and write detections against the schema.

**Animation: Three shapes of one failed sign-in, mapped to one**
1. Three sources record the same kind of event with different field names and formats.
2. The normaliser parses the text line with a regular expression (regex: a pattern language for matching text) and renames the structured fields. It also converts every timestamp to UTC.
3. Out comes one shape. The raw text is kept in event.original, so nothing the mapping missed is lost.
4. Now a single rule covers all three sources, and a fourth source only needs a new mapping, not new rules.

```
import re
from datetime import datetime, timedelta, timezone

SSHD = re.compile(r"^(?P<ts>\w{3} [ \d]\d \d\d:\d\d:\d\d) (?P<host>\S+) sshd\[\d+\]: "
                  r"(?P<result>Failed|Accepted) (?P<method>\S+) for (?:invalid user )?"
                  r"(?P<user>\S+) from (?P<ip>\S+) port \d+")

def from_syslog(line, received_utc, host_utc_offset_h):
    m = SSHD.match(line)
    if not m:
        return None          # unknown shape: route to an "unparsed" store and count it
    # RFC 3164 timestamps carry no year and no time zone: supply both
    local = datetime.strptime(f"{received_utc.year} {m['ts']}", "%Y %b %d %H:%M:%S")
    ts = (local - timedelta(hours=host_utc_offset_h)).replace(tzinfo=timezone.utc)
    if ts > received_utc + timedelta(days=1):   # a 31 Dec line read on 1 Jan
        ts = ts.replace(year=ts.year - 1)
    return {"@timestamp": ts.strftime("%Y-%m-%dT%H:%M:%S.%f")[:-3] + "Z",
            "host.name": m["host"], "event.category": "authentication",
            "event.outcome": "failure" if m["result"] == "Failed" else "success",
            "user.name": m["user"], "source.ip": m["ip"], "event.original": line}
```
*A normaliser for sshd lines (Python). Run on the lesson 3 line with the host's offset of UTC-5, it returns @timestamp 2026-11-13T14:14:04.000Z, user.name deploy, source.ip 203.0.113.45, event.outcome failure.*

Three design choices in that code matter more than the regular expression:

1. **Unknown lines are not dropped.** A parser that silently discards what it cannot read hides exactly the unusual messages you care about. Send them somewhere searchable and alert when the unparsed rate jumps.
2. **The raw line is kept** in `event.original`. Mappings have bugs; the raw text lets you re-parse history after fixing them.
3. **Time is fixed at ingest.** The host's offset comes from configuration, and the year is inferred with a guard for New Year. Tested: from a host whose offset is 0 (UTC), a line stamped `Dec 31 23:59:58` received at 00:00:05 UTC on 1 January 2027 comes out as 2026-12-31T23:59:58.000Z, not a date eleven months in the future.

> **warn:** A Windows 4625 converted to ECS and an sshd failure converted to ECS look identical to a rule, which is the point, but also a risk: a mapping mistake (say, putting the target host into source.ip) now breaks every rule at once. Test mappings with sample events from each source, exactly like rules (lesson 11).

**Quiz:** In OCSF, type_uid = class_uid x 100 + activity_id. What is the type_uid of an Authentication (3002) Logoff (activity 2) event?
A. 300202
B. 3002
C. 300102
D. 32002

*Answer:* A. 300202. 3002 x 100 + 2 = 300202. OCSF's schema lists it as 'Authentication: Logoff'.

**Quiz:** Why keep the raw text in event.original after normalising?
A. Schemas forbid deleting fields
B. ECS requires it for authentication events
C. It makes queries faster
D. It lets you re-parse old events after fixing a mapping bug and shows exactly what the source said

*Answer:* D. It lets you re-parse old events after fixing a mapping bug and shows exactly what the source said. Normalised fields are an interpretation. When an interpretation turns out wrong, the original is the only way to recover the truth for past events.

## Lesson 5: The pipeline: collect, ship, parse, enrich, store

Logs are useless where they are born: on the laptop an attacker controls, in a cloud account's API history that expires, on a firewall with a small disk. A **log pipeline** copies them to a place where they are safe, searchable and watched.

NIST SP 800-92 (the US National Institute of Standards and Technology's *Guide to Computer Security Log Management*) describes three tiers: **log generation** (the hosts), **log analysis and storage** (servers that receive copies, which it calls collectors or aggregators), and **log monitoring** (consoles where people review data and automated analysis). Modern pipelines split the middle tier into several steps.

**Animation: A log pipeline, one stage at a time**
1. Sources produce events in their own formats. Cloud audit logs are usually pulled from the provider's API rather than pushed.
2. Agents on hosts (a SIEM agent, Windows Event Forwarding, rsyslog or journald forwarders) read events as they are written and send copies off the machine, so an intruder with admin rights cannot erase what has already left.
3. Transport goes over TLS into a buffer or queue. If the SIEM is down for an hour, events wait in the queue instead of being lost.
4. Parsing pulls out fields and normalises them to one schema (lesson 4). Lines that fail to parse go to their own store and are counted.
5. Enrichment adds context the source never had: which team owns host FS01, whether it is a domain controller, the user's department, the country of an IP address, whether a domain is on a threat-intel list.
6. Storage is tiered. Hot storage is indexed for fast search and expensive; after a set time events age out to cold storage (object storage, archives) that is cheap but slow to query.
7. Detections run on the stream as events arrive, or as scheduled searches over the hot store. A match becomes an alert in an analyst's queue.
8. Every arrow is a place where data can silently stop flowing. The pipeline itself needs monitoring, which the Equifax case below shows the hard way.

**Enrichment** deserves a second look because it decides how fast an analyst can judge an alert. Compare "process `rundll32.exe` on host 10.0.7.31" with "process `rundll32.exe` on FS01, a finance file server owned by the payments team, user dana (finance), first time this hash has been seen in the company". The second can be triaged in a minute. Enrich at ingest when the context changes slowly (asset inventory, HR data) and at query time when it changes fast (threat intelligence).

**Retention and tiers** are a cost decision: M-21-31's "12 months active, 18 months cold" is one government's answer; for comparison, AWS CloudTrail's free event history keeps only 90 days of management events, so anything longer needs storage you configure and pay for.

**Case: Equifax 2017, the pipeline that went blind.** Equifax ran an **SSL Visibility (SSLV) appliance**, a device that decrypted traffic to and from its online dispute portal, ACIS (Automated Consumer Interview System) so the intrusion detection and prevention systems behind it could inspect it. According to the US House Oversight Committee's report, the certificate installed on that device expired on 31 January 2016. The device's default was to let traffic continue through without inspection, so the IDS and IPS saw only encrypted bytes, for 19 months.

An internal tracker entry on 20 January 2017 already said "SSLV devices are missing certificates, limiting visibility to web based attacks". Attackers entered through an unpatched Apache Struts flaw on 13 May 2017. On 29 July 2017 staff uploaded 67 new certificates, and that same evening the newly visible traffic showed suspicious requests from an IP address in China. The report counts 76 days of undetected access and at least 324 expired certificates across the company.

**Animation: Equifax: 545 days without inspection**
1. Day 0 is 31 January 2016, when the SSLV certificate expired. From then on, traffic to the dispute portal passed through uninspected.
2. Day 355 (20 January 2017): an internal entry records that SSLV devices are missing certificates. Nothing turns that into an alert or a fix.
3. Day 468 (13 May 2017): attackers get in through the Struts flaw and begin querying databases. The sensors that could have seen them are blind.
4. Day 545 (29 July 2017): certificates are renewed and the suspicious traffic is visible the same night. Detection followed visibility within hours.

```
from datetime import datetime, timedelta

expected = {"fw-edge": 5, "dc01-security": 10, "sslv-inspect": 15, "idp-signins": 5}  # max quiet minutes
last_seen = {"fw-edge":       datetime(2026, 11, 13, 10, 58),
             "dc01-security": datetime(2026, 11, 13, 10, 55),
             "sslv-inspect":  datetime(2026, 11, 13, 7, 12),
             "idp-signins":   datetime(2026, 11, 13, 10, 59)}
now = datetime(2026, 11, 13, 11, 0)

for source, limit in expected.items():
    quiet = (now - last_seen[source]) / timedelta(minutes=1)
    status = "SILENT" if quiet > limit else "ok"
    print(f"{source:<14} quiet {quiet:>5.0f} min (limit {limit:>2})  {status}")

# fw-edge        quiet     2 min (limit  5)  ok
# dc01-security  quiet     5 min (limit 10)  ok
# sslv-inspect   quiet   228 min (limit 15)  SILENT
# idp-signins    quiet     1 min (limit  5)  ok
```
*A silent-source check, the cheapest detection there is: every source has an expected heartbeat, and silence is an alert. Toy data, real output.*

> **key:** Monitor the pipeline like a production service: events per source per hour, parse-failure rate, queue depth, and the age of the newest event. A sensor that stops sending looks exactly like a quiet, safe network. Also alert on deliberate blinding: Windows event 1102 (Security log cleared) and CloudTrail StopLogging or DeleteTrail calls are ATT&CK Defense Impairment techniques (T1685.005, T1685.002).

**Quiz:** At Equifax, what would most directly have shortened the 76 days?
A. A new Sigma rule for Struts exploits
B. An alert when an inspection device stops decrypting (expired certificate) or its sensors stop producing alerts
C. Longer log retention
D. Moving the IDS in front of the SSLV device

*Answer:* B. An alert when an inspection device stops decrypting (expired certificate) or its sensors stop producing alerts. The detection layer was fine once it could see. What failed was visibility, and nothing alerted on its loss. Monitoring sensor health (and owning certificate renewal) attacks the actual cause. An IDS in front of the decryptor would see only ciphertext.

**Quiz:** Why does a pipeline put a buffer or queue between agents and the SIEM?
A. So events wait instead of being lost when the SIEM is slow or down
B. To encrypt events
C. To remove duplicate events
D. To convert XML to JSON

*Answer:* A. So events wait instead of being lost when the SIEM is slow or down. Without a buffer, an outage or a burst larger than the indexer can absorb drops events, and dropped events are invisible by definition.

## Lesson 6: Time: clocks, time zones and the order of events

Detection and investigation are mostly about **order**: the failed logins came before the successful one, the new service appeared after the remote logon. Order comes from timestamps, and timestamps come from clocks that can be wrong, zones that can be missing and pipelines that can be slow.

NIST SP 800-92 gives the canonical warning: if a host's clock is inaccurate, its logs might show event A 45 seconds before event B "when event A actually happened two minutes after event B".

**Animation: One attacker, two servers, one wrong time-zone guess**
1. web1 writes RFC 3164 syslog in local time (UTC-5): 'Nov 13 09:14:04'. The collector assumes UTC and files it at 09:14 UTC.
2. FS01's event 4625 carries a true UTC time, 14:14:31Z. On one timeline the two failures look five hours apart: no link, no alert.
3. Corrected with web1's real offset, the sshd failure moves to 14:14:04 UTC, 27 seconds before the Windows failure: one source address trying two servers.

**Three different times live in a single event.** ECS names them:

- `@timestamp`: when the event happened at the source.
- `event.created`: when an agent first saw it.
- `event.ingested`: when it reached the central store.

In normal conditions `@timestamp < event.created < event.ingested`. When the order is violated, a clock is wrong or someone has tampered with something, and both are worth an alert. The gap between `@timestamp` and `event.ingested` is your **ingest lag**, and it matters for scheduled rules.

**Predict:** A rule runs every 5 minutes and searches events whose @timestamp falls in the last 5 minutes. At 10:05 it searches 10:00 to 10:05. A laptop on a train logs a suspicious event at 10:03 but only reaches the network at 10:07. Is it ever searched?

*Answer:* **No.** At 10:05 the event is not in the store yet. At 10:10 the rule searches 10:05 to 10:10 by @timestamp, and 10:03 is outside that window. The event sits in the SIEM, never alerted on.

Fixes: schedule the search over **ingest time** (`event.ingested`, with a small delay for indexing), or search overlapping windows (for example the last 20 minutes every 5) and suppress duplicate alerts. Measure your real ingest lag per source before choosing.

**Fixing time, in order of importance:**

1. **Synchronise every clock** with NTP (Network Time Protocol). M-21-31 requires agencies to use a GPS master clock as reference, or NIST's authenticated time service, and treats public unauthenticated NTP pools as a last resort.
2. **Log in UTC with an explicit offset**, in ISO 8601 / RFC 3339 form with milliseconds, such as `2026-11-13T14:14:04.000Z`. M-21-31 prescribes exactly that shape.
3. **Fix old formats at ingest**: configure each source's real zone in the parser (lesson 4) instead of letting the collector guess.
4. **Alert on skew**: a host whose `@timestamp` runs minutes ahead of `event.created` has a broken clock or is being manipulated.

Even Python now refuses to guess: recent versions warn about, and the newest reject, parsing a day of the month without a year, because "Feb 29" is ambiguous. That is why the lesson 4 normaliser adds the year explicitly.

> **warn:** Daylight saving time makes 'local time' worse: once a year, an hour of local timestamps happens twice. Two events at 01:30 local on that night cannot be ordered without the offset. Log in UTC.

**Quiz:** An event has @timestamp 10:00:00Z, event.created 09:58:10Z and event.ingested 09:58:12Z. What is the most likely explanation?
A. Normal ingest lag
B. The agent clock is fast
C. The source host's clock runs about two minutes fast (or the time was altered)
D. The SIEM reordered the event

*Answer:* C. The source host's clock runs about two minutes fast (or the time was altered). The event cannot have happened after the agent saw it. The agent and the SIEM agree closely (seen 09:58:10, stored 09:58:12, a plausible 2-second lag), so the source clock is the odd one out: roughly 110 seconds ahead.

**Quiz:** Which timestamp should a scheduled rule window on to avoid missing late-arriving events?
A. @timestamp only
B. event.ingested, or overlapping @timestamp windows with duplicate suppression
C. The analyst's local clock
D. The PRI field

*Answer:* B. event.ingested, or overlapping @timestamp windows with duplicate suppression. Windowing on arrival time, with a small delay so the newest events are searchable, searches every stored event once. Overlapping windows on event time work too, at the price of deduplication.

## Lesson 7: SIEM queries: SQL, KQL and SPL on one toy dataset

A **SIEM** (security information and event management system) is the central platform that stores normalised events, lets people search them, runs detection rules, and manages the resulting alerts. Each SIEM has a query language, but they all express the same three moves: **filter** rows, **group and count**, **compare with a threshold**.

The three you will meet most: **KQL** (Kusto Query Language), used in Microsoft Sentinel (Microsoft's cloud SIEM), Microsoft Defender advanced hunting (queries over Defender's endpoint, identity and email data) and Azure Data Explorer; **SPL** (Search Processing Language), the language of Splunk, a widely used commercial SIEM; and plain **SQL**, used by security data lakes. We will run the same question in all three on a toy dataset: identity provider events where one user, `c7`, receives a burst of MFA push requests and keeps denying them.

```
import sqlite3
rows = [  # time (UTC), user, action, source ip
 ("2026-11-13 22:41", "ana", "login_ok",          "198.51.100.10"),
 ("2026-11-13 22:56", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 22:58", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 22:59", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 23:01", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 23:02", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 23:04", "c7",  "mfa_push_denied",   "203.0.113.45"),
 ("2026-11-13 23:05", "c7",  "mfa_push_approved", "203.0.113.45"),
 ("2026-11-13 23:09", "c7",  "mfa_device_added",  "203.0.113.45"),
 ("2026-11-13 23:12", "ben", "mfa_push_denied",   "198.51.100.22"),
 ("2026-11-13 23:13", "ben", "mfa_push_approved", "198.51.100.22")]
db = sqlite3.connect(":memory:")
db.execute("create table auth(ts text, user text, action text, src text)")
db.executemany("insert into auth values (?,?,?,?)", rows)

for r in db.execute('''
    select user, substr(ts, 1, 15) || '0' as bucket, count(*) as n
    from auth where action = 'mfa_push_denied'
    group by user, bucket order by user, bucket'''):
    print(r)
# ('ben', '2026-11-13 23:10', 1)
# ('c7', '2026-11-13 22:50', 3)
# ('c7', '2026-11-13 23:00', 3)
```
*SQL over the toy dataset, run with Python's built-in sqlite3. Ten-minute buckets are made by cutting the minute to its tens digit.*

**Animation: Filter, bucket, count: what the query does to the rows**
1. Eleven events from the identity provider, in time order.
2. Filter: keep only denied pushes. Seven rows survive; sign-ins, approvals and device registrations drop out.
3. Bucket: c7's denials at 22:56, 22:58 and 22:59 fall in the 22:50 bucket, a count of 3.
4. The next three, 23:01 to 23:04, fall in the 23:00 bucket: another 3. Ben's single denial lands in the 23:10 bucket.
5. Threshold: with 'alert at 5 or more per bucket', nothing fires, although c7 denied six pushes in eight minutes. Fixed buckets split the burst. Lesson 14 fixes this.

```
// KQL: the same question over an inline toy table (first three rows of c7's
// burst; add the other three to reproduce the SQL counts)
let Auth = datatable(TimeGenerated:datetime, User:string, Action:string, SrcIp:string) [
    datetime(2026-11-13 22:56:00), "c7", "mfa_push_denied", "203.0.113.45",
    datetime(2026-11-13 22:58:00), "c7", "mfa_push_denied", "203.0.113.45",
    datetime(2026-11-13 22:59:00), "c7", "mfa_push_denied", "203.0.113.45"
];
Auth
| where Action == "mfa_push_denied"
| summarize Denials = count() by User, bin(TimeGenerated, 10m)
| where Denials >= 5

// KQL on a real Defender table: encoded PowerShell in the last day
DeviceProcessEvents
| where Timestamp > ago(1d)
| where FileName =~ "powershell.exe" or FileName =~ "pwsh.exe"
| where ProcessCommandLine contains " -enc "
| project Timestamp, DeviceName, AccountName, InitiatingProcessFileName, ProcessCommandLine

// SPL: the burst query in Splunk's pipe syntax
action="mfa_push_denied" | bin _time span=10m | stats count by _time user | search count >= 5
```
*KQL and SPL read top to bottom as a pipeline, each | passing a table to the next step. Column names on DeviceProcessEvents are from Microsoft's schema reference.*

Habits that make queries fast and correct in any SIEM:

- **Filter on time first** (`Timestamp > ago(1d)`), then on indexed fields. Every SIEM charges for scanning.
- **Know your string operators.** In KQL, `has` matches whole indexed *terms* (runs of letters and digits) and is fast; `contains` matches any substring and has to scan. Microsoft's docs give the example that `"KustoExplorerQueryRun" has "Explorer"` is false while `contains` is true. Use `has` for whole words, `contains` when you truly need a substring such as a command-line flag.
- **Case**: `==` is case-sensitive in KQL and `=~` is not. File names on Windows are case-insensitive, so `FileName == "powershell.exe"` misses `PowerShell.EXE`.
- **Project** only the columns you need before sorting or joining.

**Quiz:** In KQL, why does `where FileName == "powershell.exe"` risk missing real events?
A. == does not work on strings
B. It only matches the first row
C. FileName is not a column of DeviceProcessEvents
D. == is case-sensitive, and Windows file names can appear as PowerShell.EXE

*Answer:* D. == is case-sensitive, and Windows file names can appear as PowerShell.EXE. Windows treats file names case-insensitively, so attackers and legitimate tools can produce any capitalisation. Use =~ (case-insensitive equals) for such fields.

**Quiz:** Our toy query counts c7's denials in fixed 10-minute buckets with a threshold of 5. What does it report for c7?
A. One alert with 6 denials
B. Two alerts with 3 each
C. No alert: the buckets hold 3 and 3
D. An error, because 22:56 is not on a bucket boundary

*Answer:* C. No alert: the buckets hold 3 and 3. Fixed (tumbling) buckets cut the burst at 23:00, so neither bucket reaches 5. Six denials in eight minutes go unreported. Sliding windows, in lesson 14, catch it.

## Lesson 8: The detection lifecycle: hypothesis to retirement

A **detection** is a piece of logic plus everything that keeps it useful: the data it depends on, its tests, its documentation and the plan for what a person does when it fires. Writing the query is maybe a fifth of the work.

Tiny example: "attackers who steal a password often register their own MFA device to keep access." That sentence is a hypothesis. Turning it into a reliable alert takes the seven steps below.

**Animation: The detection lifecycle**
1. Hypothesis: a specific behaviour, ideally tied to an ATT&CK technique. 'Attacker registers an MFA device to a stolen account' is ATT&CK T1098.005, Device Registration.
2. Data check: does the identity provider log device registrations, with user, device and source address, and do they reach the SIEM? If not, the output is a logging request, not a rule.
3. Rule: write the logic with its metadata (severity, ATT&CK tags, known false positives). Lessons 10 to 14 cover how.
4. Test: unit tests with sample events that must and must not match, then a real emulation in a lab to prove the events actually arrive in that shape (lessons 11 and 17).
5. Deploy: often first in shadow mode, where matches are recorded but nobody is paged, to measure the alert volume before it reaches people.
6. Tune: track how many alerts were real, adjust logic and allowlists (lesson 13). Lessons learned feed new hypotheses.
7. Retire: when the data source is gone, a better rule covers the behaviour, or the rule has produced only noise for months. Dead rules cost money and attention.

**Write it down.** In 2017 the incident response team at Palantir, a US data-analytics software company, published the **ADS framework** (Alerting and Detection Strategy), a plain-language template they adopted after "sub-optimal alerts" reached production without documentation or review and caused "fatigue, alerting apathy". Every detection must fill these sections before going live:

Goal, Categorization (map to ATT&CK), Strategy Abstract, Technical Context, **Blind Spots and Assumptions**, **False Positives**, Validation, Priority, **Response**.

The bold three are the ones teams skip and regret: what the rule cannot see, what will fool it, and what the person who receives it should do.

```
goal: Detect an attacker adding their own MFA device to a stolen account.
categorization: ATT&CK Persistence, T1098.005 Device Registration
strategy_abstract: >
  Alert when an MFA device is registered from a source address the user has
  not used in the last 30 days, or within 1 hour of a password reset.
technical_context: IdP event 'mfa_device_added'; fields user, device_type, src.
blind_spots:
  - Attacker registers from the user's usual network (e.g. via their VPN).
  - IdP logs are delayed up to 15 min, so alerts lag.
false_positives:
  - New phones around major phone launches; travel.
validation: Lab tenant test account registers a device from a new address.
priority: high
response: >
  Call the user on a known number (not the new device). If not them, revoke
  sessions, remove the device, reset password, review the account's last 7 days.
```
*An ADS-style record for the MFA device rule, kept next to the rule in version control.*

> **key:** An alert without a written response is a notification nobody owns. If you cannot say what the analyst should do in the first ten minutes, the detection is not finished.

**Quiz:** Step 2 (data check) shows that MFA device registrations are not forwarded to the SIEM. What is the right output of the lifecycle at this point?
A. A logging request to onboard the source, recorded as a coverage gap
B. Write the rule anyway, it will start working later
C. Drop the hypothesis
D. Write a rule on endpoint logs instead

*Answer:* A. A logging request to onboard the source, recorded as a coverage gap. A rule over data you do not have is a false sense of coverage. The gap goes on the record and becomes a data-onboarding task; the rule follows when the events arrive.

**Quiz:** Which ADS section would have warned the team that the MFA device rule gets noisy when a popular phone launches?
A. Goal
B. Priority
C. Categorization
D. False Positives

*Answer:* D. False Positives. Known benign triggers belong in False Positives, together with how to tell them apart. FireEye's 2020 detection (lesson 16) came from exactly such an alert, investigated despite that known noise.

## Lesson 9: MITRE ATT&CK as a coverage map

**MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge) is a public knowledge base of how real attackers behave, maintained by MITRE, the US not-for-profit that also runs the CVE programme. MITRE started it in 2013 to document attacker behaviour inside Windows enterprise networks for a research project on endpoint telemetry, so it was built for detection from day one.

Its vocabulary, from MITRE's FAQ: a **tactic** is the attacker's goal, the *why* (Credential Access); a **technique** is *how* they reach it (dumping credentials); a **sub-technique** is a more specific how (T1059.001, PowerShell, under T1059, Command and Scripting Interpreter).

The Enterprise matrix currently has 15 tactics, roughly in the order an intrusion unfolds: Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Stealth (TA0005), Defense Impairment (TA0112), Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact. Stealth and Defense Impairment come from v19 (April 2026), which split the older Defense Evasion tactic in two: hiding activity, and breaking the security tools and pipelines that would see it.

For detection engineers, ATT&CK does two jobs. It is a **shared language** (a rule tagged `attack.t1098.005` tells everyone what it is for), and it is a **coverage map**: lay your detections over the matrix and the empty cells are behaviours nobody is watching for.

**From data sources to detection strategies.** Until 2025, each technique listed the **data sources** that could reveal it. In the v18 release (October 2025) MITRE deprecated data sources and introduced **detection strategies**, each made of **analytics** that name concrete **data components** and log channels, plus **mutable elements**: the parts you are expected to tune.

Example: T1059.001 PowerShell is covered by detection strategy **DET0455**, *Abuse of PowerShell for Arbitrary Execution*. Its Windows analytic **AN1252** looks for PowerShell launched with encoded commands, unusual parents or suspicious modules. Its log sources include Process Creation (DC0032) from Sysmon event 1, Command Execution (DC0064) from PowerShell events 4103 to 4106, Process Metadata (DC0034) from PowerShell events 400 and 403, and Module Load (DC0016) from Sysmon event 7. Its mutable elements include a CommandLinePattern ("e.g., '-enc', '-nop'") and a ParentProcessName filter. That is close to a rule specification, and lesson 10 writes the rule.

**Animation: A coverage map: tested detections per tactic and data source**
1. A toy programme: each cell counts detections that have a passing test, by tactic (rows) and the data source they use (columns). Illustrative numbers.
2. The cloud column is almost empty. If the company runs production in the cloud, persistence through new access keys or roles goes unwatched.
3. The identity column has no Persistence rule: an attacker who registers their own MFA device (T1098.005) to keep access goes unwatched.
4. Execution has five endpoint rules. That looks strong, but five rules for one sub-technique and none for others is not coverage. Counts flatter; tested behaviours matter.

> **warn:** A green cell is not protection. One rule tagged with a technique usually catches one or two of the many ways to perform it. Count a technique as covered only if a test of a realistic procedure produced an alert (lesson 17), and record which procedures were tested.

**Using it in practice:**

1. Pick techniques by threat, not alphabet: those used by groups that target your sector, and those that show up across many intrusions (valid accounts, PowerShell, scheduled tasks).
2. For each, read its detection strategy and data components, then check you collect them (lesson 8, step 2).
3. Tag every rule with its techniques, and generate the coverage layer automatically from your rule repository. MITRE's free **ATT&CK Navigator** web app colours a matrix from such a layer file.
4. Record which ATT&CK version your tags use. Releases renumber techniques: v19 moved Clear Windows Event Logs from T1070.001 to T1685.005, and old IDs only redirect.

**Quiz:** A rule's tag is attack.t1059.001. What does it tell another engineer?
A. The rule's severity
B. Which ATT&CK sub-technique (PowerShell, under Command and Scripting Interpreter) the rule is meant to detect
C. The rule's Sigma version
D. The Windows event ID it reads

*Answer:* B. Which ATT&CK sub-technique (PowerShell, under Command and Scripting Interpreter) the rule is meant to detect. Sigma tags use the attack namespace for ATT&CK. T1059.001 is the PowerShell sub-technique; tags let tools build coverage maps automatically.

**Quiz:** Your coverage map shows three rules tagged T1098.005 (Device Registration). Which fact would most change your confidence?
A. None has been tested end to end, and the identity provider's registration events are not ingested
B. All three are severity high
C. They were written by different people
D. They use different query languages

*Answer:* A. None has been tested end to end, and the identity provider's registration events are not ingested. Untested rules over missing data detect nothing, whatever the map says. Coverage claims need data and tests behind them.

## Lesson 10: Sigma: one rule format, many SIEMs

Every SIEM has its own query language, so a detection written for Splunk cannot be shared with a team on Sentinel. **Sigma**, "Generic Signature Format for SIEM Systems", solves that: you write the rule once in YAML and convert it to each backend. Its README puts it as: Sigma is for log files what Snort (the signature IDS from the networking course) is for network traffic and YARA (a tool that matches files against text and byte patterns) is for files. The SigmaHQ project lists early talks on it by two of its maintainers, Florian Roth and Thomas Patzke (Patzke's at Hack.lu 2017, a security conference in Luxembourg), and its repository holds more than 3,000 rules.

Here is a rule for the PowerShell behaviour from lesson 9, with every part explained below.

```
title: PowerShell Started With an Encoded Command
id: 7f3c2a10-5b1e-4d8e-9a61-2f0c4b7d9e11
status: test
description: powershell.exe launched with an encoded command, which hides the script text.
references:
    - https://attack.mitre.org/techniques/T1059/001/
tags:
    - attack.execution
    - attack.t1059.001
logsource:
    category: process_creation
    product: windows
detection:
    selection_img:
        Image|endswith: '\powershell.exe'
    selection_cli:
        CommandLine|contains:
            - ' -enc '
            - ' -EncodedCommand '
    filter_deploy:
        ParentImage|endswith: '\DeployAgent.exe'
    condition: all of selection_* and not filter_deploy
falsepositives:
    - Deployment tools that pass scripts encoded (allowlisted by parent above)
level: medium
```
*Version 1 of our rule. YAML (a plain-text format of indented key: value pairs) is what Sigma rules are written in.*

**The parts, per the Sigma specification:**

- `title`, `id` (a UUID, universally unique identifier, so rules can be referenced), `status` (`stable`, `test`, `experimental`, `deprecated`, `unsupported`), `description`, `references`.
- `logsource` names the *kind* of data, not a product's index: `category: process_creation` plus `product: windows` means any Windows process-creation source (Sysmon event 1, Security 4688, an EDR feed). Converters map it to the right place.
- `detection` holds named **search identifiers**. Inside one identifier, a **map** of fields is AND; a **list** of values is OR. Matching is case-insensitive (except regular expressions), and **modifiers** after a pipe change how a value matches: `endswith`, `startswith`, `contains`, `re` (regular expression) and more.
- `condition` combines identifiers: `all of selection_*` means every identifier starting with `selection_`; `and not filter_deploy` removes the allowlisted case.
- `falsepositives`, `level` (`informational`, `low`, `medium`, `high`, `critical`) and `tags` (here the ATT&CK tactic and technique).

**Animation: Evaluating the rule against one process event**
1. A process event from Sysmon: Word started PowerShell with an encoded command. Word spawning PowerShell is itself a classic sign of a malicious document.
2. selection_img: does Image end with `\powershell.exe`? Compared case-insensitively: yes.
3. selection_cli is a list, so any value may match. ' -enc ' appears in the command line: true.
4. filter_deploy: the parent is WINWORD.EXE, not DeployAgent.exe, so the filter does not apply.
5. Condition: all selections true and not the filter: the rule matches, and an alert of level medium is raised.

**Converting.** The reference toolchain is **pySigma** (a Python library) with **sigma-cli** on top. Conversion needs two plug-ins: a **backend**, which writes a query language (Splunk SPL, Elastic, Microsoft KQL and others), and one or more **processing pipelines**, which rewrite field names and log sources for a specific environment (for example, "process_creation on Windows means Sysmon event 1 in this index").

```
> pip install sigma-cli pysigma-backend-splunk pysigma-pipeline-sysmon
> sigma check ps_enc.yml
Found 0 errors, 0 condition errors and 0 issues.
> sigma convert -t splunk -p sysmon -p splunk_windows ps_enc.yml
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
Image="*\\powershell.exe" (CommandLine IN ("* -enc *", "* -EncodedCommand *"))
NOT ParentImage="*\\DeployAgent.exe"
```
*Real output from sigma-cli 4.0.1 (wrapped onto three lines). The sysmon pipeline turned the generic logsource into Sysmon event 1; the Splunk backend turned modifiers into wildcards.*

> **warn:** A converted query is only as right as its pipeline's field mapping. If your SIEM stores Sysmon in a different source, or the 4688 field is NewProcessName rather than Image, the query is valid, runs, and silently matches nothing. Always test converted rules against real events from your own environment.

**Quiz:** In a Sigma detection, what does this selection match?

```
selection:
    EventID: 4624
    LogonType:
        - 3
        - 10
```
A. Event 4624 or logon type 3 or 10
B. Events 4624, 3 and 10
C. Event 4624 with logon type 3 or 10
D. Logon type 3 and logon type 10 at once

*Answer:* C. Event 4624 with logon type 3 or 10. Keys in a map are ANDed, values in a list are ORed: EventID is 4624 AND LogonType is (3 OR 10), meaning network or remote interactive logons.

**Quiz:** Why does a rule say `category: process_creation, product: windows` instead of naming Sysmon?
A. Sigma cannot read Sysmon
B. So one rule applies to any Windows process-creation source; processing pipelines map it to Sysmon, 4688 or an EDR feed per environment
C. Category is required by Splunk
D. To lower the rule's level

*Answer:* B. So one rule applies to any Windows process-creation source; processing pipelines map it to Sysmon, 4688 or an EDR feed per environment. The abstract logsource is what makes rules portable. The environment-specific mapping lives in the pipeline, not in every rule.

## Lesson 11: Detection as code: rules in git, tests and CI

**Detection as code** means managing detections the way engineers manage software: rules live as text files in a version-control repository (git), every change goes through a pull request with review, automated tests run on every change, and a pipeline deploys the result to the SIEM. **CI** (continuous integration) is the system that runs those checks automatically on every proposed change.

Tiny example of why it matters: someone raises a threshold from 5 to 50 to stop noise on a Friday. With rules edited by hand in a SIEM console, nobody knows who, when or why. In git, the change has an author, a reviewer, a reason and a one-command rollback.

**Animation: A detection change on its way to production**
1. A change starts as a branch: the rule file and its test events change together.
2. CI runs two checks in parallel: a linter (sigma check) for syntax and required metadata, and unit tests that run the rule over sample events.
3. A failing test turns the pull request red and blocks the merge. This is where the blind spot below gets caught.
4. Once green and approved, the rule is converted for each backend and deployed, first in shadow mode if it is new.
5. Production metrics (alert counts, how many were real) flow back into the next change. The loop is the lifecycle from lesson 8, automated.

```
import json, sys

RULE = {  # the lesson 10 Sigma rule, as data
    "selection_img": {"Image|endswith": ["\\powershell.exe"]},
    "selection_cli": {"CommandLine|contains": [" -enc ", " -EncodedCommand "]},
    "filter_deploy": {"ParentImage|endswith": ["\\DeployAgent.exe"]},
}

def field_ok(event, key, values):
    field, _, mod = key.partition("|")
    actual = str(event.get(field, "")).lower()      # Sigma: case-insensitive
    test = {"endswith": actual.endswith, "contains": actual.__contains__,
            "": actual.__eq__}[mod]
    return any(test(v.lower()) for v in values)     # list = OR

def block_ok(event, block):
    return all(field_ok(event, k, v) for k, v in block.items())  # map = AND

def matches(event):
    sel = all(block_ok(event, b) for n, b in RULE.items() if n.startswith("selection"))
    flt = any(block_ok(event, b) for n, b in RULE.items() if n.startswith("filter"))
    return sel and not flt          # all of selection_* and not filter_deploy

failures = 0
for line in open(sys.argv[1]):
    case = json.loads(line)
    got = matches(case["event"])
    if got != case["expect"]:
        failures += 1
        print("FAIL", case["name"], "expected", case["expect"], "got", got)
print(f"{failures} failing test(s)")
sys.exit(1 if failures else 0)       # CI blocks the merge on a non-zero exit
```
*A minimal test harness in Python: the rule as data, a tiny Sigma-style matcher (case-insensitive, lists OR, maps AND), and test cases read from a JSON-lines file.*

```
{"name": "encoded from Word", "expect": true, "event": {"Image": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe", "CommandLine": "powershell.exe -NoP -enc ZABpAHIA", "ParentImage": "C:\\Program Files\\Microsoft Office\\root\\Office16\\WINWORD.EXE"}}
{"name": "upper-case flag", "expect": true, "event": {"Image": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\PowerShell.EXE", "CommandLine": "PowerShell.EXE -EncodedCommand ZABpAHIA", "ParentImage": "C:\\Windows\\explorer.exe"}}
{"name": "admin runs a script file", "expect": false, "event": {"Image": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe", "CommandLine": "powershell.exe -File C:\\ops\\backup.ps1", "ParentImage": "C:\\Windows\\explorer.exe"}}
{"name": "deployment agent (allowlisted)", "expect": false, "event": {"Image": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe", "CommandLine": "powershell.exe -enc ZABpAHIA", "ParentImage": "C:\\Program Files\\Deploy\\DeployAgent.exe"}}
{"name": "PowerShell 7 short flag", "expect": true, "event": {"Image": "C:\\Program Files\\PowerShell\\7\\pwsh.exe", "CommandLine": "pwsh.exe -ec ZABpAHIA", "ParentImage": "C:\\Windows\\explorer.exe"}}
```
*tests.jsonl: five sample events, each with the answer the rule must give. Positive cases prove it fires; negative cases prove it stays quiet. ZABpAHIA is the Base64 of the harmless command dir: -EncodedCommand takes Base64 of UTF-16LE text (about_pwsh).*

**Animation: Running the tests: one case fails**
1. Cases 1 to 4 pass: Word's encoded launch and the upper-case flag match (case-insensitive), the script file and the allowlisted agent do not.
2. Case 5: PowerShell 7 runs as pwsh.exe, not powershell.exe, so selection_img is false.
3. matches() returns False but the test expects True. The harness records a failure.
4. The script exits with status 1, and CI blocks the merge. The blind spot was found by a test, not by an attacker.

**Reading the failure.** Two things were missing. PowerShell 7 is a separate program, `pwsh.exe`. And its documentation (about_Pwsh) lists `-EncodedCommand | -e | -ec`: two short forms our list never included. The fix adds both to the rule and its data form:

```
Image|endswith: ['\powershell.exe', '\pwsh.exe']
CommandLine|contains: [' -enc ', ' -EncodedCommand ', ' -e ', ' -ec ']
```

Re-running the harness prints `0 failing test(s)` and exits 0; `sigma check` reports no issues and the Splunk conversion now lists both images and four flags. One more test belongs in the file before merging: a benign `pwsh.exe` command that happens to contain ` -e `, to measure what the broader pattern costs in false positives. The list is still incomplete: SigmaHQ's [maintained rule](https://github.com/SigmaHQ/sigma/blob/master/rules/windows/process_creation/proc_creation_win_powershell_encode.yml) for this behaviour also matches ` -en ` and ` -enco`, and filters out ` -Encoding ` (a different parameter). Compare with the community version before calling a rule done.

> **tip:** Every incident and every false positive should end as a test case: the true positive you missed becomes a must-match event, and the noisy benign event becomes a must-not-match event. Over time the test file becomes the rule's real specification.

**Quiz:** A colleague edits the rule to fix noise and the unit tests still pass. What can you conclude?
A. The rule is now correct
B. The SIEM will convert it correctly
C. The rule has no false positives
D. The rule still gives the expected answer on the cases in the test file, and nothing more

*Answer:* D. The rule still gives the expected answer on the cases in the test file, and nothing more. Tests prove behaviour only on the cases they contain. That is why every miss and every false positive should be added as a new case, and why lab emulation (lesson 17) checks real event shapes.

**Quiz:** Why should the test events and the rule live in the same repository and change in the same pull request?
A. Git cannot store JSON elsewhere
B. To make the SIEM faster
C. So a reviewer sees the logic change and the evidence it behaves as intended together, and history links them
D. Sigma requires it

*Answer:* C. So a reviewer sees the logic change and the evidence it behaves as intended together, and history links them. Reviewing a rule change without its tests is reviewing intent, not behaviour. Keeping them together also means reverting one reverts both.

## Lesson 12: Alert quality: precision, recall and the base-rate trap

Every alert is either right or wrong, and every attack is either caught or missed. Four outcomes:

- **True positive (TP)**: the rule fired on real malicious activity.
- **False positive (FP)**: it fired on benign activity.
- **False negative (FN)**: malicious activity happened and the rule stayed silent.
- **True negative (TN)**: benign activity, no alert.

Tiny example: in one day a rule fires 12 times. 3 were real intrusion steps (TP), 9 were admins (FP), and an incident review later finds 1 real step it missed (FN).

$$
\text{precision} = \frac{TP}{TP+FP} \qquad \text{recall} = \frac{TP}{TP+FN} \qquad \text{FPR} = \frac{FP}{FP+TN}
$$
*Precision: of the alerts, how many were real. Recall (also called detection rate or true positive rate): of the real attacks, how many alerted. FPR, the false positive rate: of the benign events, how many alerted.*

In the tiny example, precision is 3 / 12 = 25% and recall is 3 / 4 = 75%.

Now the trap. Stefan Axelsson, a computer security researcher at Chalmers University of Technology in Sweden, showed in a 1999 paper at the ACM Conference on Computer and Communications Security (*The Base-Rate Fallacy and Its Implications for the Difficulty of Intrusion Detection*) that, because attacks are rare among events, even a tiny false positive rate swamps the true alerts. The **base rate** is how common the thing you are looking for is. Robin Sommer and Vern Paxson, network security researchers at the International Computer Science Institute, cite the argument to explain why anomaly detectors struggle in real deployments (lesson 15).

```
def alert_quality(events, bad, tpr, fpr):
    tp = bad * tpr                    # attacks caught
    fp = (events - bad) * fpr         # benign events flagged
    precision = tp / (tp + fp)
    return tp, fp, precision

EVENTS, BAD = 1_000_000, 10          # per day, on one data source
for fpr in (0.01, 0.001, 0.0001, 0.00001, 0.000001):
    tp, fp, p = alert_quality(EVENTS, BAD, tpr=0.99, fpr=fpr)
    print(f"FPR {fpr:<8} alerts/day {tp+fp:>9,.1f}  true {tp:.1f}  "
          f"false {fp:>9,.1f}  precision {p:.2%}")

# FPR 0.01     alerts/day  10,009.8  true 9.9  false   9,999.9  precision 0.10%
# FPR 0.001    alerts/day   1,009.9  true 9.9  false   1,000.0  precision 0.98%
# FPR 0.0001   alerts/day     109.9  true 9.9  false     100.0  precision 9.01%
# FPR 1e-05    alerts/day      19.9  true 9.9  false      10.0  precision 49.75%
# FPR 1e-06    alerts/day      10.9  true 9.9  false       1.0  precision 90.83%
```
*A base-rate calculator. One million events a day, 10 of them malicious, a rule that catches 99% of attacks.*

Read the first line carefully. The rule catches 99% of attacks and flags only 1% of benign events, so it is right about 99% of all events: (9.9 + 989,990.1) / 1,000,000 = 0.99. Anyone would call it "99% accurate". It produces **10,009.8 alerts a day, of which 9.9 are real: precision 0.10%**. An analyst must wade through about a thousand false alarms per real one.

To get to one false alarm per real alert (precision near 50%), the false positive rate must drop to one in 100,000. That is why detection engineering obsesses over specificity and context, and why "accuracy" is the wrong number to quote for a detector.

One cheap way to a near-zero false positive rate is deception: a **honeytoken** (a fake credential, file or key that no legitimate user or process ever touches; Canarytokens is a free example) alerts only when someone uses it, so almost every alert is real.

**Animation: Alerts per day against what a team can triage**
1. FPR 1%: 10,009.8 alerts a day against an assumed capacity of 50 triaged alerts per analyst per day. The 9.9 real alerts are invisible at this scale.
2. FPR 0.1%: still 1,009.9 a day, about 20 analysts' worth, with under 1% of them real.
3. FPR 0.01%: 109.9 a day, a little over two analysts' worth, and nine in ten alerts are still false.
4. FPR 0.001%: 19.9 a day, about half of them real. Recall never changed (9.9 of 10 caught in every scene); only the false positive rate did.

**Animation: Precision as the false positive rate falls**
1. With 10 malicious events in a million, precision is near zero until the false positive rate falls below about one in ten thousand.
2. With 1 malicious event a day the curve shifts left: the rarer the attack, the more specific the rule must be.
3. With 1,000 malicious events a day (a noisy, common behaviour) the same rule is far more precise. Base rate, not rule quality alone, sets precision.

**Case: Target, 2013.** Attackers entered Target's network on 12 November 2013 with credentials stolen from Fazio Mechanical Services, a refrigeration contractor, and installed memory-scraping malware on point-of-sale terminals. The US Senate Commerce Committee's kill-chain report, citing Bloomberg Businessweek, records that Target's FireEye malware detection system "triggered urgent alerts with each installation of the data exfiltration malware" (30 November, and again around 2 and 3 December), and Symantec antivirus flagged the same server around 28 November. The alerts carried a generic name, `malware.binary`. Target's security team "neither reacted to the alarms nor allowed the FireEye software to automatically delete the malware." The report adds: "It is possible that Target staff could have viewed this alert as a false positive if the system was frequently alarming."

The US Department of Justice told Target about the breach on 12 December; 40 million card records were stolen.

**Animation: Target 2013: the alerts that fired**
1. Day 0: attackers are inside. Days 3 to 16 (15 to 28 November): malware is installed on a growing number of checkout terminals.
2. Days 16 to 20: Symantec flags malicious behaviour, then FireEye fires urgent alerts on 30 November and again on 2 December. The tools did their job.
3. From day 20 stolen data flows out to an external FTP server for about two weeks. No one acts on the alerts.
4. Day 30: the Department of Justice notifies Target. Day 33: most malware is removed. Day 37: public confirmation. Detection worked; triage and response did not.

> **key:** Low precision does not just waste time; it trains people to ignore alerts. Target's alerts were real, but an alert stream that is usually wrong teaches analysts that the next one probably is too. Precision is a security property.

**Quiz:** A rule sees 2,000,000 events a day, 4 of them malicious. It catches all 4 and flags 0.05% of benign events. About how many alerts a day, and what precision?
A. About 1,004 alerts, precision about 0.4%
B. About 4 alerts, precision 100%
C. About 104 alerts, precision about 4%
D. About 10,004 alerts, precision about 0.04%

*Answer:* A. About 1,004 alerts, precision about 0.4%. False positives: 1,999,996 x 0.0005 = about 1,000. Alerts = 1,000 + 4 = 1,004; precision = 4 / 1,004 = about 0.4%.

**Quiz:** Which change raises precision without changing recall in the bars above?
A. Catching more attacks
B. Lowering the base rate of attacks
C. Hiring more analysts
D. Lowering the false positive rate, for example by adding context such as parent process or asset role

*Answer:* D. Lowering the false positive rate, for example by adding context such as parent process or asset role. In every scene the rule still caught 9.9 of 10 attacks; only the false positive rate moved. Analysts raise capacity, not precision.

## Lesson 13: Tuning and allowlisting without blinding yourself

**Tuning** is changing a detection so it produces fewer false positives while keeping its true positives. The most common tool is the **allowlist** (also called an exclusion or filter): a condition that says "do not alert on this known-benign case".

Tiny example: our PowerShell rule fires 40 times a day, and 38 come from the company's software deployment agent, which passes encoded scripts by design. Excluding the agent removes 95% of the noise. The question is *how* you describe the agent, because an attacker reads the same rule logic you do.

Options, from most to least preferred:

1. **Make the logic more specific**: add context that separates bad from benign (unusual parent such as Word, a user who is not an admin, a host that is a domain controller).
2. **Allowlist narrowly**: on fields the attacker cannot easily control, scoped to the smallest set of hosts or accounts, with an owner, a reason and an expiry date.
3. **Raise thresholds or lower severity**: acceptable for volume-based rules, risky for single-event rules.
4. **Group duplicates**: one case per host and rule per hour, rather than 40 alerts, keeps every match but saves attention.
5. **Disable the rule**: sometimes right, but record the gap on the coverage map.

Allowlist the alert, not the data: suppressed events must still be stored and searchable for hunting and investigations.

```
# Bad: the attacker controls the command line, and can add the word.
filter_deploy:
    CommandLine|contains: 'DeployAgent'

# Risky: the attacker can name their own program DeployAgent.exe, anywhere.
filter_deploy:
    ParentImage|endswith: '\DeployAgent.exe'

# Better: the exact path, in a folder standard users cannot write to.
filter_deploy:
    ParentImage: 'C:\Program Files\Deploy\DeployAgent.exe'
# Best, where your EDR provides it: also require the parent's code-signing
# publisher, and scope the filter to the managed workstation group.
```
*Three versions of the same allowlist, from exploitable to robust. Sigma matches without modifiers are exact (case-insensitive) comparisons. The risky middle version is the filter_deploy our lesson 10 rule shipped with; use the better one from here on.*

**Animation: Which events still alert after each allowlist**
1. Six PowerShell launches. 0: Word spawned it (malicious). 1: an admin (benign). 2 and 3: the real deployment agent. 4: an attacker's program named DeployAgent.exe in a Downloads folder. 5: a script file, no encoded flag. Before tuning, five alert.
2. Allowlist by name (ParentImage endswith DeployAgent.exe): noise from 2 and 3 disappears, but so does event 4, the attacker. The filter just became an evasion recipe.
3. Allowlist by exact path in Program Files: 2 and 3 are suppressed, 4 still alerts because its folder does not match. Same noise reduction, no blind spot.

**Predict:** After the exact-path allowlist, event 1 (an admin running an encoded command from Explorer) still alerts every day. Should you add the admin's user name to the allowlist?

*Answer:* Usually **no**, not by name alone. An attacker who steals that admin's password becomes the allowlisted user, which is exactly the case you want to catch. Better options: ask the admin to stop using encoded commands (run script files instead), scope by user *and* a jump host (a hardened server admins must connect through) they always use, or keep the alert at low severity grouped into one daily case. Whatever you choose, give it an owner and an expiry date and add the event as a must-not-match test case.

> **warn:** Every allowlist entry is a promise that this pattern will never be malicious. Prefer fields the attacker cannot set (exact path in a protected folder, code-signing publisher, asset group from your inventory) over fields they can (process name, command-line text, user agent, file name).

**Keep tuning honest with numbers.** For each rule, track alerts per week, the share closed as true positive, and the time analysts spend on it. Review allowlists on their expiry date: a filter added for a migration that ended last year is now pure blind spot. And run the rule's test file (lesson 11) after every tuning change, because the easiest way to tune a rule is to accidentally stop it firing at all.

**Quiz:** Which allowlist is safest for a deployment agent that triggers the PowerShell rule?
A. CommandLine contains 'DeployAgent'
B. Exact ParentImage path under Program Files, plus the signer and the managed-host group
C. ParentImage endswith `\DeployAgent.exe`
D. Any event from user svc_deploy

*Answer:* B. Exact ParentImage path under Program Files, plus the signer and the managed-host group. Only the exact-path option uses facts an attacker cannot cheaply forge: a path standard users cannot write to, a code-signing identity, and an inventory-defined scope. The others can be met by renaming a file, adding a word, or stealing one account.

**Quiz:** A rule's alert count drops from 40 a day to 0 after a tuning change. What should you check first?
A. That the rule's must-match test cases still pass, and that the data source is still arriving
B. Nothing, the tuning worked perfectly
C. The SIEM licence
D. Whether analysts are happy

*Answer:* A. That the rule's must-match test cases still pass, and that the data source is still arriving. Zero is suspicious. Either the filter is too broad (tests catch that), or the source went silent (pipeline health catches that). Both look like success.

## Lesson 14: Correlation and sequence rules: Uber 2022 and MFA fatigue

So far every rule judged one event at a time. Many attacks are only visible as a **pattern across events**: many failures from one address, one address trying many accounts, or a specific chain of steps in a short time. Rules that look across events are **correlation rules**.

Tiny example: one denied MFA push means a user tapped "deny" once. Six denied pushes for the same user in eight minutes, followed by an approval, means someone else has the password and is pestering the user until they give in. This is **MFA fatigue** (also called push bombing).

**Case: Uber, September 2022.** Uber's own security update says an attacker likely bought an external contractor's corporate password after malware infected the contractor's personal device. The attacker "repeatedly tried to log in", each attempt sent the contractor a two-factor approval request, and "eventually, however, the contractor accepted one". The attacker then reached other employee accounts, gained access to tools including G-Suite and Slack, posted in a company-wide Slack channel and reconfigured Uber's OpenDNS. Uber said it believed the attacker was affiliated with the hacking group Lapsus$, and wrote that "our existing security monitoring processes allowed our teams to quickly identify the issue".

The US Cyber Safety Review Board's later review of Lapsus$ and related groups describes the same technique across many victims: "spamming employees with MFA prompts" until they said yes, sometimes late at night. Uber did not publish which alert fired; what follows is how you would write one for this pattern.

**Sigma correlation rules** (specification v2.1.0, August 2025) express these patterns separately from the single-event rules they build on. Four core types (v2.1.0 also added metric types for numeric fields: value_sum, value_avg and value_percentile):

- `event_count`: at least N matches of a rule per group (for example per user) within a `timespan`. Brute force, push bombing.
- `value_count`: at least N *distinct values* of a field per group. Password spraying: one source address, many different user names.
- `temporal`: several different rules all match for the same group within the timespan, in any order.
- `temporal_ordered`: the same, in a given order. Deny burst, then approve, then new MFA device.

```
title: MFA Push Denied
id: 3b1d6f0e-8a2c-4c55-b0a7-9d2e61f4a001
name: mfa_push_denied
logsource:
    product: example_idp
    service: auth
detection:
    selection:
        action: mfa_push_denied
    condition: selection
level: low
---
title: Many MFA Pushes Denied for One User
id: 3b1d6f0e-8a2c-4c55-b0a7-9d2e61f4a002
correlation:
    type: event_count
    rules:
        - mfa_push_denied
    group-by:
        - user
    timespan: 10m
    condition:
        gte: 5
level: high

# sigma convert -t splunk --without-pipeline mfa_rules.yml
action="mfa_push_denied"
| bin _time span=10m
| stats count as event_count by _time user
| search event_count >= 5
```
*A base rule and an event_count correlation over it, with the real Splunk output from sigma-cli. The log source is a toy identity provider.*

Look at the converted query: `bin _time span=10m` cuts time into **fixed 10-minute buckets** (a *tumbling* window). The Sigma specification warns about exactly this: when a backend can only use "static time boundaries", a `timespan` of 1h "only matches if all events appear within a full hour", which "could cause false negatives". A **sliding** window instead asks, at every event, "how many in the 10 minutes ending (or starting) here?". On our toy data from lesson 7 the difference decides everything.

**Animation: Tumbling buckets versus a sliding window**
1. User c7 denies six pushes between 22:56 and 23:04, approves one at 23:05, and a new MFA device is registered at 23:09.
2. Fixed buckets 22:50 to 23:00 and 23:00 to 23:10 hold 3 denials each. With a threshold of 5, neither fires.
3. A sliding 10-minute window starting at the first denial (22:56 to 23:06) holds all 6. Starting at 22:58 it holds 5. Either fires.
4. An ordered sequence rule adds context: burst, then approval within minutes, then a new device. Each step alone is common; together they describe an account takeover.

```
-- Sliding window in SQL: for each denial, count this user's denials in the next 10 minutes
select a.user, a.ts as start, count(*) as n
from auth a join auth b
  on b.user = a.user and b.action = 'mfa_push_denied'
 and b.ts >= a.ts and b.ts < datetime(a.ts, '+10 minutes')
where a.action = 'mfa_push_denied'
group by a.user, a.ts having n >= 5;
-- c7 | 2026-11-13 22:56 | 6
-- c7 | 2026-11-13 22:58 | 5
```
*The same toy table as lesson 7, run in sqlite3. Both windows that reach 5 are reported; a real rule would merge them into one alert.*

**Animation: A streaming sequence detector: burst, then approval**
1. Each user gets a queue of recent denial times (t in minutes after 22:00). At t=56 the first denial goes in.
2. Denials at 58, 59, 61 are appended. None is 10 or more minutes older than the newest, so nothing slides out.
3. At t=62 the queue holds 5 denials inside 10 minutes: the burst condition is met and the user is armed.
4. t=64: a sixth denial. Anything at or before 54 would be dropped; nothing is. Armed time moves to 64.
5. t=65: an approval arrives 1 minute after the burst. That combination is the alert.

> **tip:** Correlation rules need a group-by key that means 'the same actor': user, source address, host, session. Choose it carefully: grouping push denials by source IP would miss an attacker who rotates addresses, while grouping by user catches them.

**Quiz:** One IP address fails to log in once each to 300 different accounts in 20 minutes. Which Sigma correlation type fits best?
A. event_count grouped by user
B. temporal_ordered
C. value_count of user grouped by source IP
D. No correlation needed, one failure is enough

*Answer:* C. value_count of user grouped by source IP. Password spraying is few attempts per account but many distinct accounts per source. Counting distinct user values per source IP catches it; counting events per user (1 each) never would.

**Quiz:** Why can a correlation rule converted to a backend with fixed time buckets miss a real burst?
A. Buckets drop events
B. A burst that straddles a bucket boundary is split into two smaller counts, each below the threshold
C. Buckets reorder events
D. Splunk cannot count

*Answer:* B. A burst that straddles a bucket boundary is split into two smaller counts, each below the threshold. The Sigma specification warns that static time boundaries can cause false negatives. Our 6 denials became 3 + 3. Sliding windows, or overlapping buckets, avoid it.

## Lesson 15: Baselines, anomalies and UEBA: how Storm-0558 was caught

A rule describes the bad thing. **Anomaly detection** instead learns what normal looks like and flags departures from it, so it can catch behaviour nobody wrote a rule for. **UEBA** (user and entity behaviour analytics) is the product category that applies this to identities and things: it builds a **baseline** per user, host or application (usual sign-in hours, countries, data volumes, which apps they use), often compares each against a **peer group** (others in the same team), and turns deviations into risk scores.

Tiny example: account `dana` downloads about 40 files a day from the finance share; today it is 4,000. No rule says "4,000 is bad", but the deviation is large enough to look at.

**Case: Storm-0558, 2023.** Storm-0558 (Microsoft's temporary label for a developing cluster; now Antique Typhoon) is a China-based espionage group. In May and June 2023 it used a stolen Microsoft signing key to forge authentication tokens and read Exchange Online mailboxes. The US Cyber Safety Review Board (CSRB) found it reached 22 organisations and 503 personal accounts, and downloaded about 60,000 emails from the State Department alone.

The State Department was the first to notice. On 15 June 2023 its security operations centre (SOC) saw anomalies in mailbox access; on 16 June it saw multiple alerts from a custom rule it called "Big Yellow Taxi" and contacted Microsoft. The rule ran over **MailItemsAccessed**, a mailbox audit event that records when mail items are accessed by any protocol or client. CISA and the FBI (advisory AA23-193A) describe the signal: MailItemsAccessed events with "an unexpected ClientAppID and AppID", an application that "did not normally access mailbox items in their environment", spotted against "an established baseline of normal Outlook activity".

**Animation: Which applications read mailboxes, per hour**
1. Baseline: average mailbox reads per hour by application ID over 30 days (toy numbers). Four known applications; the fifth column has never appeared.
2. This hour: the familiar apps look normal, and an application ID with no history accesses mail 14 times.
3. A 'first seen' rule fires on the new ID regardless of volume. Volume rules would not: 14 reads is small. Novelty, not size, was the signal.

```
# Which application IDs touched mailboxes this hour that never did in the
# last 30 days? (toy data; real logs: MailItemsAccessed records with AppId)
baseline = {"outlook-desktop": 41210, "outlook-mobile": 9830,
            "owa-browser": 15544, "backup-svc": 2880}       # 30-day counts
this_hour = {"outlook-desktop": 61, "owa-browser": 22,
             "app-7f3e": 14}                                 # hypothetical new AppId

for app, n in this_hour.items():
    if app not in baseline:
        print(f"FIRST SEEN: {app} accessed mail {n} times; no history in 30 days")

# FIRST SEEN: app-7f3e accessed mail 14 times; no history in 30 days
```
*A first-seen baseline, the simplest and often most useful anomaly technique. The bar chart's baseline is these counts divided by 720 hours.*

**The logging-tier debate.** State could build that rule because it had bought Microsoft's government G5 licence, which included **Purview Audit (Premium)**; the CSRB writes that MailItemsAccessed "was not accessible without that 'premium' service" and that few, if any, other victims had it. Victims without it could not look back: Microsoft enabled the logging for them after discovery, but it captured only activity from that moment on. CISA and the FBI wrote that they were "not aware of other audit logs or events that would have detected this activity".

The CSRB recommended that cloud providers stop selling security logging as a paid extra (its recommendation 4) and adopt a default where customers can see all access to their data at no additional charge, with at least six months of retention (recommendation 10). Microsoft's current documentation lists MailItemsAccessed as part of Audit (Standard), enabled by default for users with Office 365 or Microsoft 365 E3 and E5 licences.

> **key:** State's advantage was not a product; it was three years of experience with anomalous mailbox access and a baseline of which applications normally read mail, which let a modest-looking event stand out. The CSRB notes that buying the logs alone would not have been enough: few organisations analysed that voluminous log in detail.

**Limits of anomaly detection.** Robin Sommer and Vern Paxson's 2010 paper *Outside the Closed World* explains why anomaly detectors rarely work as advertised in security: the very high cost of each error (the base-rate problem from lesson 12), a lack of attack-free training data, a **semantic gap** between "this is unusual" and "this is malicious" that an analyst must bridge, enormous diversity in normal traffic, and difficulty evaluating them soundly. They argue machine learning is best at finding activity *similar to something previously seen*. NIST SP 800-94 (recalled from the networking course) adds that a patient attacker can slowly train a profile to accept their behaviour.

Practical consequences: baseline narrow, well-understood things (which apps read mail, which admins log in to domain controllers), prefer "first seen" and "rare for this entity" over generic scores, and route anomalies to investigation queues rather than paging people.

**Quiz:** Why did a small number of MailItemsAccessed events from a new AppID matter more than a large spike from Outlook?
A. New AppIDs are always malicious
B. The CSRB required it
C. Outlook events are not logged
D. Against a baseline of which applications normally read mail, a never-seen application is rare and specific, while Outlook spikes happen for many benign reasons

*Answer:* D. Against a baseline of which applications normally read mail, a never-seen application is rare and specific, while Outlook spikes happen for many benign reasons. Novelty relative to a well-understood baseline is a strong, low-noise signal. Volume anomalies on common applications have many benign causes and drown analysts.

**Quiz:** Which of these is a limit of anomaly detection that Sommer and Paxson identify?
A. It cannot run on network data
B. It needs Sigma rules
C. The semantic gap: an alert says something is unusual, not why it is malicious, so analysts must interpret it
D. It only works on Windows

*Answer:* C. The semantic gap: an alert says something is unusual, not why it is malicious, so analysts must interpret it. Unusual is not the same as malicious. Without context the analyst cannot act, which is why anomaly output works best as an investigation lead.

## Lesson 16: Threat hunting and the Pyramid of Pain: the FireEye alert

**Detection** is automated: rules run continuously and raise alerts. **Threat hunting** is human-led: an analyst starts from a hypothesis ("an intruder with stolen credentials would register their own MFA device") and searches the data for evidence, without waiting for an alert. A hunt has three useful outputs: an intrusion found, a new detection (when the search can be automated with acceptable noise), or a data gap (when the search cannot be done).

Tiny example: a weekly hunt lists every MFA device registration from an address that user has never signed in from. It is too noisy to page on, but a person can review 20 rows in five minutes.

```
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("create table idp(ts text, user text, action text, src text)")
db.executemany("insert into idp values (?,?,?,?)", [
  ("2026-10-20 09:02", "dana", "login_ok",         "198.51.100.10"),
  ("2026-11-02 08:55", "dana", "login_ok",         "198.51.100.10"),
  ("2026-11-12 09:10", "dana", "mfa_device_added", "198.51.100.10"),  # usual network
  ("2026-10-28 13:30", "eli",  "login_ok",         "198.51.100.31"),
  ("2026-11-12 22:47", "eli",  "mfa_device_added", "203.0.113.45"),   # never-seen address
])
# Device registrations from an address this user never used in the prior 30 days
for row in db.execute('''
  select d.ts, d.user, d.src from idp d
  where d.action = 'mfa_device_added'
    and not exists (select 1 from idp h
                    where h.user = d.user and h.src = d.src
                      and h.ts <  d.ts and h.ts >= datetime(d.ts, '-30 days'))'''):
    print("REVIEW", row)

# REVIEW ('2026-11-12 22:47', 'eli', '203.0.113.45')
```
*A hunting query over toy identity data (Python and sqlite3). Dana's new phone comes from their usual network; Eli's comes from an address never seen for them.*

**Case: how FireEye found SolarWinds, 2020.** Kevin Mandia, then FireEye's chief executive, told the US Senate Intelligence Committee in February 2021 that FireEye first identified the intrusion in late November 2020 "upon investigating a peculiar alert indicating that one of our employee's accounts had registered a second phone in order to receive codes" for two-factor authentication. Mandia added: "Although such activities are common during the release of popular new cell phones, we followed up on the alert and ascertained that the employee had not registered a new device."

That thread led to the discovery of a nation-state intrusion. In December 2020 FireEye published its analysis of SUNBURST, a backdoor delivered inside trojanised updates of SolarWinds' Orion IT monitoring and management software, through which the attackers had reached "numerous public and private organizations around the world". In ATT&CK terms the alert was T1098.005, Device Registration: a behaviour, not an indicator.

**Predict:** FireEye's alert is known to be noisy every time a popular phone launches. Your team proposes disabling it during launch weeks. What do you lose, and what would you do instead?

*Answer:* You lose coverage exactly when it is easiest for an attacker to blend in, and you announce the gap to anyone who knows your calendar. Better: keep the rule and add context that separates the cases, such as the user's usual addresses and devices, a recent password reset, or whether the old phone was removed; lower its severity during launch weeks if needed, and keep a fast confirmation step (FireEye's was simply asking the employee). The cheapest true positive in this story came from one question to one person.

**The Pyramid of Pain.** In 2013 David Bianco, a detection and threat-hunting practitioner, drew the indicators defenders use as a pyramid, ordered by how much it hurts the attacker when you detect and deny them. From the bottom: **hash values** (any change to a file, "even an inconsequential one", gives a new hash), **IP addresses** (an attacker "can usually recover without even breaking stride"), **domain names** (slightly more effort to register and host), **network and host artifacts** (distinctive URI patterns, user agents, registry keys: now the attacker must reconfigure tools), **tools** (they must find or build new ones), and at the top **TTPs** (tactics, techniques and procedures), where they must "learn new behaviors".

**Animation: The Pyramid of Pain**
1. The bottom levels are precise and easy to share, which is why threat-intel feeds are full of them. They are also the easiest for the attacker to change.
2. Artifacts and tools cost the attacker real work: a distinctive user agent or tool signature forces them to rebuild or replace software.
3. TTP detections, such as 'an account registers a second MFA device' or 'Word spawns PowerShell with an encoded command', survive new hashes, servers and tools. The attacker has to change how they operate.
4. FireEye's alert sits at the top. SUNBURST's file hashes and domains were unknown when the alert fired; the behaviour was not.

> **key:** Use indicators (hashes, IPs, domains) for fast, cheap blocking and for searching history after a report is published. Invest your engineering time in behaviour detections, because they are the ones that still work next month.

**Quiz:** Which detection causes the attacker the most pain to evade, according to the Pyramid of Pain?
A. Alerting whenever an Office application spawns a command interpreter
B. Blocking their command-and-control IP address
C. Blocking the SHA-256 hash of their loader
D. Blocking their phishing domain

*Answer:* A. Alerting whenever an Office application spawns a command interpreter. Office spawning a shell is a behaviour (a TTP). Changing a hash, IP or domain is cheap; changing how the intrusion starts means new tradecraft.

**Quiz:** What distinguishes threat hunting from detection?
A. Hunting uses different logs
B. Detection is done by people and hunting by machines
C. Hunting only uses threat intelligence feeds
D. Hunting is a human-led, hypothesis-driven search that does not wait for an alert; good hunts become detections or reveal data gaps

*Answer:* D. Hunting is a human-led, hypothesis-driven search that does not wait for an alert; good hunts become detections or reveal data gaps. Both use the same data. Hunting explores what rules do not yet cover; when a hunt's query proves precise enough it graduates into an automated detection.

## Lesson 17: Proving it works: purple teams, emulation and metrics

A detection you have never seen fire is a hypothesis. **Validation** means making the behaviour happen in a controlled way and checking that the right alert appears, with the right content, in the right queue.

**Purple teaming** is the cooperative form of this: the **red team** (people who emulate attackers) and the **blue team** (defenders) work side by side, one technique at a time, instead of a red team attacking in secret and handing over a report. Purple is simply red and blue combined. The output is a list of techniques that were tested, which alerted, and which gaps were fixed.

**Atomic Red Team** is an open-source library from the security company Red Canary: "a library of simple, focused tests mapped to the MITRE ATT&CK matrix", where each test runs "in five minutes or less" and many include cleanup commands. **Invoke-Atomic** is its PowerShell framework for running tests. A test for T1059.001, for instance, runs a harmless encoded PowerShell command so you can see whether lesson 10's rule fires.

Run emulation only on systems you own or are explicitly authorised to test, ideally a lab copy of your standard workstation build, and tell the SOC first so the alert is recognised as a test.

**Animation: One purple-team test, end to end**
1. Red runs one atomic test for T1059.001 on a lab workstation built like production. Sysmon records process creation, event 1.
2. No alert appears. Blue records the result honestly: the technique is not covered, even though a rule exists for it.
3. Blue searches for the raw event and finds it: the pipeline stored the command line in a different field than the converted rule expects (the lesson 10 warning).
4. Blue fixes the field mapping, adds this exact event to the unit tests, and Red reruns the test. This time the alert fires with the right fields.

**Metrics that mean something:**

- **Coverage**: of the techniques you decided matter (lesson 9), how many have a detection that passed a realistic emulation test in, say, the last 90 days. Not "rules tagged".
- **MTTD** (mean time to detect): the average time from an attacker's first action to the first alert or human recognition. Its partner **MTTR** (mean time to respond) runs from detection to containment.
- **Precision per rule**: share of alerts closed as true positive (lesson 12), reviewed monthly.
- **Pipeline health**: sources silent beyond their limit, parse-failure rates, ingest lag (lessons 5 and 6).

Means hide shapes. Incident durations are skewed: one long, quiet intrusion dominates an average.

```
from statistics import mean, median
# toy incidents: (name, hours from first malicious event to detection)
incidents = [("phish-a", 3), ("phish-b", 5), ("cloud-key", 26),
             ("ransom-pre", 9), ("web-shell", 1824)]   # 1824 h = 76 days
hours = [h for _, h in incidents]
print(f"MTTD mean   {mean(hours):.1f} h")
print(f"MTTD median {median(hours):.1f} h")
print(f"mean without the outlier {mean(hours[:-1]):.2f} h")

# MTTD mean   373.4 h
# MTTD median 9.0 h
# mean without the outlier 10.75 h
```
*Five toy incidents. The 76-day one (Equifax's duration) multiplies the mean by about 35.*

**Animation: Mean versus median time to detect**
1. The mean says detection takes about 16 days; the median says 9 hours. Both are true; they answer different questions.
2. Report the median for typical speed and list the long-tail cases by name: the 76-day web shell is the one that needs a post-mortem, not a smaller average.

**Where to practise, legally.** Only use systems you own or platforms that invite you.

- [Blue Team Labs Online](https://blueteamlabs.online/): free and paid defensive investigations and SIEM challenges.
- [CyberDefenders](https://cyberdefenders.org/): blue-team labs built on real-looking logs and captures.
- [Splunk Boss of the SOC v3](https://github.com/splunk/botsv3): a free, pre-indexed security dataset from Splunk's capture-the-flag event; load it in a local Splunk and hunt.
- [SigmaHQ rules](https://github.com/SigmaHQ/sigma): read real rules, run `sigma check` and `sigma convert` on them, and write tests for a few.
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team): run tests in your own lab VM, with Sysmon installed, and check what your rules catch.

**Quiz:** Your coverage report says 120 of 150 priority techniques are covered because a rule is tagged with each. What is the most useful question to ask?
A. How many rules are severity high?
B. For how many of the 120 has an emulation test produced the expected alert recently?
C. Which query language they use
D. How long the rules are

*Answer:* B. For how many of the 120 has an emulation test produced the expected alert recently?. Coverage means demonstrated detection. Tags show intent; a passing emulation test shows the data, pipeline, field mapping and rule all work together.

**Quiz:** Incident detection times this quarter were 2, 4, 6, 8 and 700 hours. Which statement is accurate?
A. The median is 6 hours; the 700-hour incident should be examined on its own
B. The mean, 144 hours, describes a typical incident
C. The median is 144 hours
D. Both mean and median are 6 hours

*Answer:* A. The median is 6 hours; the 700-hour incident should be examined on its own. Mean = 720 / 5 = 144 hours, pulled up by one case; median = 6 hours. Report both and investigate the outlier.

## Sources

- [US Senate Commerce Committee: A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [US House Oversight Committee: The Equifax Data Breach (2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [Kevin Mandia, prepared statement to the Senate Intelligence Committee (Feb 2021)](https://www.intelligence.senate.gov/wp-content/uploads/2024/08/sites-default-files-documents-os-kmandia-022321.pdf)
- [Mandiant (FireEye): SolarWinds supply chain compromise with SUNBURST backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)
- [Cyber Safety Review Board: Review of the Summer 2023 Microsoft Exchange Online Intrusion](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [CISA and FBI AA23-193A: Enhanced Monitoring to Detect APT Activity Targeting Outlook Online](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-193a)
- [Microsoft Learn: Use MailItemsAccessed to investigate compromised accounts](https://learn.microsoft.com/en-us/purview/audit-log-investigate-accounts)
- [Uber: Security update (September 2022)](https://www.uber.com/us/en/newsroom/security-update/)
- [Cyber Safety Review Board: Review of the Attacks Associated with Lapsus$](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [NIST SP 800-92: Guide to Computer Security Log Management](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf)
- [OMB M-21-31: Improving the Federal Government's Investigative and Remediation Capabilities](https://www.whitehouse.gov/wp-content/uploads/2021/08/M-21-31-Improving-the-Federal-Governments-Investigative-and-Remediation-Capabilities-Related-to-Cybersecurity-Incidents.pdf)
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424)
- [RFC 3164: The BSD syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164)
- [Elastic Common Schema: event fields](https://www.elastic.co/docs/reference/ecs/ecs-event)
- [Open Cybersecurity Schema Framework (OCSF) schema browser](https://schema.ocsf.io/)
- [SigmaHQ: Sigma rules specification](https://github.com/SigmaHQ/sigma-specification/blob/main/specification/sigma-rules-specification.md)
- [SigmaHQ: Sigma correlation rules specification](https://github.com/SigmaHQ/sigma-specification/blob/main/specification/sigma-correlation-rules-specification.md)
- [MITRE ATT&CK: DET0455, Abuse of PowerShell for Arbitrary Execution](https://attack.mitre.org/detectionstrategies/DET0455/)
- [David Bianco: The Pyramid of Pain](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html)
- [Palantir: Alerting and Detection Strategies framework](https://github.com/palantir/alerting-detection-strategy-framework)
- [Sommer and Paxson: Outside the Closed World (IEEE S&P 2010)](https://www.icir.org/robin/papers/oakland10-ml.pdf)
- [Red Canary: Atomic Red Team](https://www.atomicredteam.io/)
- [AWS CloudTrail: logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Microsoft Learn: about_Pwsh (PowerShell 7 command-line parameters)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh?view=powershell-7.5)
