# Writing and influence for security work

Write findings, reports, executive summaries, risk memos, incident updates, review comments, board briefings and disclosures that get read and acted on, through Equifax, Storm-0558 and Project Zero.

Security · Core · 13 lessons · about 145 minutes · https://devdump.katkode.com/courses/security-writing-communication

Why it matters: 'Writing and influence' appears in 79% of postings (jobs.md 5c), the single most common non-technical requirement; OSCP/OSCP+ and GIAC practical exams are graded on the report. No existing course teaches it beyond a reporting lesson.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md)

## What you will learn

- Write a finding whose title, impact, evidence and fix let an owner act without asking you a question
- State severity with its scale, environment adjustments and confidence, using CVSS nomenclature correctly
- Write executive summaries, risk memos and exceptions that end in a decision by a named risk owner
- Write incident updates that separate confirmed facts, calibrated judgements and unknowns, and correct errors
- Write review comments and fix requests that get security changes shipped without formal authority
- Brief a board with business risks, measures of control and clear asks, and write vendor reports and advisories

## Lesson 1: Writing is a security control: Equifax's patch email

Most security work ends in writing. A tester's finding, an analyst's escalation, an engineer's review comment: each one only matters if a reader understands it and does something. When the words fail, the control fails, even if the technical work was perfect.

Tiny example. Two messages report the same bug:

1. "FYI, there is a critical Struts vulnerability, please patch as appropriate."
2. "Priya: the dispute portal runs Struts 2.3.31, which attackers are exploiting now. Please patch it by Thursday 17:00; reply here when done or if you are blocked."

The first informs everyone and obliges no one. The second names a reader, a system, a reason, an action, a deadline and a way to report back.

That gap is not hypothetical. In March 2017 the Apache Struts project disclosed CVE-2017-5638, a flaw in a widely used Java web framework (recall the Equifax case from security-basics). The US House Committee on Oversight and Government Reform investigated the Equifax breach that followed and published its majority staff report in December 2018. It describes how the warning travelled inside Equifax:

- 7 March: Struts discloses the flaw and releases the patch.
- 8 March: US-CERT (the US Computer Emergency Readiness Team, the government's alerting centre) emails Equifax.
- 9 March: Equifax's GTVM team (Global Threat and Vulnerability Management) forwards the alert to a mailing list, asking anyone running Struts to patch within 48 hours. The report counts 430 recipients.
- 10 March: first evidence of attackers exploiting the flaw on Equifax servers, one day after the email.
- 15 March: a scan finds no vulnerable internet-facing system.
- 13 May: attackers break in through the unpatched dispute portal and stay for 76 days.

**Animation: How the Struts warning travelled inside Equifax (2017)**
1. 8 March: US-CERT alerts Equifax's vulnerability team. The information is correct and arrives a day after disclosure.
2. 9 March: GTVM emails a list of about 430 people. It tells whoever is responsible for Struts installations to patch within 48 hours, without naming anyone.
3. The policy named roles (business, system and application owner) but, witnesses testified, nobody was officially designated for them. No one on the list was clearly obliged to act.
4. 15 March: a scan of external systems finds nothing, so the silence looks like success. Struts had been spotted in ACIS in January 2017, but nobody documented or tracked it.
5. 13 May: attackers exploit the unpatched portal. The report finds no redundancy: no follow-up message checked that the right person had acted.

Equifax fired Graeme Payne, a senior vice president whose area included ACIS (the Automated Consumer Interview System, the dispute portal), for, as human resources told them, failing to forward an email. The committee report records Payne's answer: they were one of 430 recipients, copied for information, and not a system or application owner under the policy. The former CEO, Richard Smith, told Congress the cause was "human error"; Payne called that "a gross simplification".

The writing lesson is not about who was to blame. A broadcast to 430 people is a message with no addressee. Security writing works when it answers four questions for one specific reader: **who** must act, **what** exactly, **by when**, and **how** they will tell you it is done.

```
To: Dispute Portal owners (ACIS): Ana Ruiz (app), Sam Lee (servers)
Cc: GTVM, CIO Global Platforms
Subject: ACTION by Sat 11 Mar 09:30 - patch Apache Struts on ACIS (CVE-2017-5638)

ACIS uses Apache Struts 2. CVE-2017-5638 lets an unauthenticated
attacker run commands on the server; attacks are already happening.

Please:
  1. Apply Struts 2.3.32 (or 2.5.10.1) to every ACIS server.
  2. Reply "done" with the version string, or "blocked" with the reason.

If we have no reply by Sat 09:30, GTVM will call you and then escalate
to the CIO. GTVM will rescan within 48 hours of your reply to confirm.
Not running Struts? Reply "not affected" so we can close the item.
```
*An illustrative rewrite, not a real Equifax message. The names are invented; the fixed Struts versions are the ones in the Apache S2-045 bulletin. It names owners, a deadline, three replies, a follow-up and a check. CIO is the chief information officer, the executive in charge of IT.*

> **key:** A security message is a control with a single point of failure: the reader. Write it to one accountable person, say what to do and by when, and say what happens if they do not answer.

**Quiz:** Under Equifax's 2016 patch policy, why was a 430-person email a weak control even though its content was correct?
A. The email was sent too late to matter
B. Nobody was officially designated as owner, so no recipient was clearly obliged to act, and nothing checked for a reply
C. US-CERT alerts are not trustworthy enough to act on
D. Emails cannot contain patch instructions

*Answer:* B. Nobody was officially designated as owner, so no recipient was clearly obliged to act, and nothing checked for a reply. The alert went out two days after disclosure, well before the May intrusion. The failure was ownership and follow-up: roles existed on paper without designees, and the report found no redundancy to confirm the right person had acted.

**Predict:** Rewrite exercise. Take this broadcast and rewrite it for one accountable reader: "All teams: a critical OpenSSL issue was announced today. Please update as appropriate." What must your version contain?

*Answer:* A strong rewrite names:

- **The reader**: the owner of the specific systems, by name or team (find them in your asset inventory, not in a mailing list).
- **What and where**: which hosts run the affected version and how you know (scan date, package inventory).
- **Why now**: impact in one sentence, and whether exploitation is known.
- **The action**: the fixed version or the mitigation.
- **The deadline** and the **reply you want** ("done" with version, "blocked" with reason, or "not affected").
- **Follow-up**: when you will check, how you will verify, and who you escalate to if there is no answer.

## Lesson 2: Plain, direct and first: sentences a busy reader acts on

**Plain language** means writing your reader can understand and use the first time they read it. The US government's plain language guidance (now kept by Digital.gov, the General Services Administration's site for digital teams) states the first rule as: write for your audience. That does not mean dumbing down. A detection engineer and a chief financial officer need different words for the same fact.

Tiny example, same fact twice:

- "It was observed that various systems may potentially be affected and it is recommended that appropriate patches be applied as needed."
- "Two internet-facing servers run a Struts version that attackers are exploiting now. The ACIS team should patch both by Friday."

The second is shorter, but that is not the point. It says what, where, how bad, who and when.

Four habits from the guidance do most of the work:

- **Active voice.** The guidance's own example: not "It must be done," but "You must do it." Passive voice ("patches should be applied") hides who acts, which in security writing is the most important fact.
- **Present tense** where you can: "the server accepts the old password" is stronger than "it was found that the server would accept".
- **No hidden verbs.** A hidden verb is a verb turned into a noun: "perform an analysis of" instead of "analyse", "make a recommendation" instead of "recommend".
- **Organise for the reader.** Summarise long documents up front, use lists and tables. Many teams call this **BLUF**, bottom line up front: the conclusion and the ask come first, the reasoning after.

```
import re

VAGUE = ["may", "might", "potentially", "various", "appropriate", "as needed"]
PASSIVE = re.compile(r"\b(is|are|was|were|be|been)\s+(\w+ed)\b", re.I)

def check(text):
    words = len(text.split())
    vague = [w for w in VAGUE if re.search(r"\b" + w + r"\b", text, re.I)]
    passive = [" ".join(m) for m in PASSIVE.findall(text)]
    print(f"{words} words | vague: {vague} | passive: {passive}")

before = ("It was observed that various systems may potentially be affected "
          "and it is recommended that appropriate patches be applied as needed.")
after = ("Two internet-facing servers run a Struts version that attackers "
         "are exploiting now. The ACIS team should patch both by Friday.")
check(before)
check(after)
```
*A rough checker, run for real (Python 3). It flags a few vague words and the simple pattern 'to be' plus a word ending in -ed. It is a heuristic: it misses irregular passives such as 'was found' and can flag harmless phrases. Use it to start a revision, not to grade one.*

```
21 words | vague: ['may', 'potentially', 'various', 'appropriate', 'as needed'] | passive: ['was observed', 'be affected', 'is recommended', 'be applied']
20 words | vague: [] | passive: []
```
*Real output. Almost the same length, yet the first sentence names no system, no actor and no deadline.*

**Animation: Same fact, two drafts: what the checker counts**
1. The vague draft: 21 words, five hedges and four passive phrases. A reader cannot tell what is affected or who should act.
2. The rewrite: 20 words, no hedges, no passives, and it carries four facts the reader needs (systems, threat, owner, deadline). Length barely changed; content did.

> **warn:** Hedging is not the same as honesty. "May potentially" hides uncertainty instead of stating it. If you are unsure, say what you know, what you do not, and how sure you are (the incident lesson later in this course gives you the words). If you are sure, do not hedge to sound modest.

Two more habits matter in security writing specifically:

- **Define or drop jargon.** "SSRF to IMDS" (server-side request forgery against the cloud instance metadata service) means something to a cloud security engineer and nothing to a product manager. For mixed audiences write the effect ("the server can be tricked into fetching its own cloud credentials") and put the term in brackets.
- **One idea per sentence, numbers instead of adjectives.** "Many hosts" invites argument; "17 of 52 hosts" invites action. "Critical" is a label; "lets anyone on the internet read every customer's address" is a reason.

**Quiz:** Which sentence follows the plain language guidance best for a message to a service owner?
A. Your login service accepts expired session tokens; please deploy the fix in pull request 812 by Wednesday.
B. It is recommended that remediation of the identified issue be performed in a timely manner.
C. Remediation should be considered by the relevant stakeholders.
D. A potential weakness may exist in some authentication components.

*Answer:* A. Your login service accepts expired session tokens; please deploy the fix in pull request 812 by Wednesday.. It is active, present tense, names the system, the defect, the action and the deadline. The others are passive, use hidden verbs ('remediation be performed') and leave out who and when.

**Quiz:** Why is passive voice especially harmful in a security recommendation?
A. It is grammatically wrong
B. It makes sentences too short
C. It hides who must act, and ownership is usually the thing that decides whether a fix happens
D. Executives do not understand passive voice

*Answer:* C. It hides who must act, and ownership is usually the thing that decides whether a fix happens. Plain language guidance notes that passive voice obscures who handles what. In remediation, an action with no named actor is the Equifax failure in miniature.

**Predict:** Rewrite exercise. "Following the completion of the assessment, it was determined that there is a lack of enforcement of multi-factor authentication on a number of administrative accounts, which could potentially result in compromise." Rewrite it in two sentences.

*Answer:* One good version:

"12 of 40 administrator accounts in the identity provider can sign in with a password alone. A phished or reused password for any of them gives full admin access; the IAM (identity and access management) team should require MFA for the admin group by 30 November."

What changed: a number replaced "a number of", "lack of enforcement" became the verb phrase "can sign in with a password alone", the vague "could potentially result in compromise" became a concrete consequence, and an owner and date were added. (MFA, multi-factor authentication, needs no expansion for this audience; for a board it would.)

## Lesson 3: Writing a finding: title, impact, evidence, fix

A **finding** is one documented security problem: what is wrong, why it matters, how you know, and how to fix it. You met its fields in pentest-methodology-recon ("Reporting: from finding to fix, and the retest"). This lesson is about writing each field well, because each one is read by a different person for a different decision.

Tiny example. A weak finding title: "XSS vulnerability". A strong one: "Stored XSS in support-ticket subject runs in agents' sessions". (XSS, cross-site scripting, recalled from web-security-model: script supplied by one party runs in another user's page.) The second tells a triager what kind of bug, where it lives and who it hurts, before they open the finding.

**The title** is the most-read line. It appears in ticket lists, dashboards and the executive summary table. A reliable shape is *weakness + location + consequence*: "Missing ownership check on /api/invoices/{id} exposes all customers' invoices". Avoid tool names ("Burp found..."), CVE numbers alone, and words like "issue" or "problem".

**The impact** answers "so what?" for this client, not for the internet in general. Write it as a scenario: who the attacker is (anyone on the internet, a logged-in customer, an employee), what they do, and what the organisation loses. NIST's guidance on risk registers (NIST IR 8286 Rev. 1) suggests the same cause-and-effect shape for risk descriptions: if this event happens, then this harm follows. Name data and numbers: "any customer can read any other customer's invoices (about 48,000 accounts)" beats "data exposure".

**The evidence** convinces a sceptical engineer that the finding is real and lets them reproduce the check. Give the exact request or configuration, the observed response, the time (UTC) and the account you used. Redact secrets and personal data in the report itself: show the first and last characters of a token, blur names, never paste a full session cookie. Evidence is not a story of your afternoon; keep only what proves the claim.

**The fix** must be specific enough to act on and ordered by urgency: what to do today (contain), what to change in code or configuration (correct), and what would stop the whole class of bug (prevent). "Implement input validation" is not a fix. "Encode the subject field with the template engine's HTML escaping on output; add a strict Content Security Policy as a second layer" is. Every finding also needs an **owner** and a **due date**, or it will sit in a report forever.

**Animation: Linting a draft finding (real run, Python 3)**
1. Six fields are required. The draft has a title, an impact and evidence, but no fix, owner or due date.
2. The loop records each missing required field: fix, owner and due.
3. 'XSS vulnerability' has two words: too short to say what is wrong and where.
4. The impact uses 'may' and 'various', words that commit to nothing. Sorting keeps the output stable between runs.
5. The rewritten finding passes: a specific title, a concrete impact, evidence, a fix, an owner and a date. A linter cannot judge truth; it only catches missing parts.

```
## F-07  Stored XSS in support-ticket subject runs in agents' sessions
Severity: High (client scale, agreed in kickoff)     Confidence: Confirmed
Affected: support.example.com /tickets/view, all agent accounts
Impact:   Any customer who opens a ticket can make script run in the
          browser of the support agent who reads it. The agent's session
          can view and edit every customer's account (about 48,000).
Evidence: 2026-11-10 14:22 UTC, test customer acct cust-test-03.
          Subject set to a harmless marker element; the agent view
          rendered it as markup, not text (screenshot E-07a, redacted).
Fix:      1. Today: none needed beyond the fix; no sign of abuse in logs.
          2. Encode the subject with the template's HTML escaping on output.
          3. Add a strict Content Security Policy to the agent console.
Owner:    Support Portal team (lead: J. Okafor)   Due: 2026-12-04
Retest:   repeat the marker test after deploy; expect it shown as text.
```
*An illustrative finding (invented system and people). The evidence proves the bug with a harmless marker instead of a working attack, which keeps the report safe to circulate.*

> **warn:** Do not paste working attack strings into client reports "for reproduction". The client needs to confirm the defect and the fix, which a harmless marker or a version check does. Exam reports are different: the exam guide for OSCP+ (OffSec Certified Professional Plus, a hands-on penetration testing certification) requires every step, command and console output so a technically competent reader can replicate the attack. Know which audience you are writing for.

**Quiz:** Which finding title is most useful in a ticket list read by an engineering manager?
A. Critical vulnerability found during testing
B. Burp Suite scanner result #44
C. CVE-style issue in API
D. Missing ownership check on /api/invoices/{id} exposes all customers' invoices

*Answer:* D. Missing ownership check on /api/invoices/{id} exposes all customers' invoices. It names the weakness, the location and the consequence, so the manager can route it and judge urgency without opening it. The others say nothing about what or where.

**Quiz:** A finding's fix says "Implement proper input validation." What is the main problem?
A. It is too long
B. It is not specific: it does not say what to change, where, or how the change stops this bug (and validation alone may be the wrong control)
C. Fixes should never be included in findings
D. It should name a vendor product

*Answer:* B. It is not specific: it does not say what to change, where, or how the change stops this bug (and validation alone may be the wrong control). A useful fix names the exact change and the reason it works: for XSS, context-aware output encoding, with CSP as defence in depth. 'Input validation' is vague and often not the right fix for an output-encoding bug.

**Predict:** Rewrite exercise. Draft: "Title: Weak passwords. Impact: Attackers could compromise accounts. Evidence: we cracked some. Fix: enforce a strong password policy." Rewrite the title and impact, and say what evidence you would include.

*Answer:* Title: "Domain password hashes crack offline; 312 of 2,100 cracked in 4 hours, including 3 admins" (numbers from your own test, stated with the method).

Impact: "Anyone who obtains the password hash database (for example after compromising one server) can recover a large share of passwords, including three domain admins, giving control of every computer in the Active Directory domain."

Evidence: how the hashes were obtained under the rules of engagement, tool and wordlist type, counts by account type, cracking time, redacted examples (first and last letters only), never cleartext. Fix, in line with NIST SP 800-63B: a breached-password deny-list, longer minimums, MFA for admins, and resets for cracked accounts.

## Lesson 4: Severity you can defend: scores, context and confidence

Every finding carries a **severity**, and severity is where most arguments with readers start. A severity you cannot explain will be negotiated down; one you can explain gets fixed. Three things make it defensible: say which scale you used, adjust for this environment, and say how sure you are.

Tiny example. NVD (the US National Vulnerability Database) lists the Struts flaw CVE-2017-5638 at **9.8 Critical** under CVSS version 3.1 and at **10.0** under the older CVSS version 2. Same bug, two numbers. A report that says only "CVSS 10" is ambiguous before anyone reads further.

CVSS (Common Vulnerability Scoring System, maintained by FIRST, the Forum of Incident Response and Security Teams) has metric groups you met in security-basics. The version 4.0 specification is explicit about writing:

- **Base** metrics describe the vulnerability's intrinsic characteristics and assume "the reasonable worst-case impact across different deployed environments".
- **Threat** metrics adjust for things like proof-of-concept code or active exploitation; in version 4.0 they start at the worst case, so they can only keep or lower the score. **Environmental** metrics adjust for your mitigations and how critical the system is.
- Threat and Environmental values are the consumer's job. Vendors and NVD "typically provide only the Base Scores". Two public aids help with that job: the Exploit Prediction Scoring System (EPSS) from FIRST, an estimated chance of exploitation in the next 30 days, and the Stakeholder-Specific Vulnerability Categorization (SSVC) decision tree that CISA uses.
- Scores must be labelled with what produced them: **CVSS-B** (base only), **CVSS-BT**, **CVSS-BE** or **CVSS-BTE**. The specification says this nomenclature "should be used wherever a numerical CVSS value is displayed or communicated".

**Animation: From a public base score to your priority**
1. The vendor or NVD publishes a base score: the reasonable worst case anywhere. For CVE-2017-5638 NVD gives 9.8 under CVSS 3.1.
2. Threat information comes next: is there public exploit code, is it exploited now? For Struts in March 2017, yes on both, which pushes urgency up.
3. Your environment: is the component reachable from the internet, what data sits behind it, what mitigations exist? An internal lab copy and the public dispute portal deserve different priorities.
4. Confidence is separate from severity: did you confirm the flaw, or only match a version number? Say which. A critical but unconfirmed finding asks for a quick check first.
5. The finding states all of it in one line: scale and label, the adjustments and why, and the confidence. A reader can now disagree with a specific input instead of with you.

**Confidence** tells the reader how you know. Three levels cover most findings:

- **Confirmed**: you observed the effect (the server returned another user's record).
- **Likely**: strong indirect evidence (the version is listed as affected and the vulnerable feature is enabled), but you did not trigger it.
- **Possible**: a weak signal (a banner says an old version, but vendors often backport fixes without changing banners).

Many teams also agree a severity scale in the kickoff (for example Critical, High, Medium, Low with written definitions) and use CVSS only as an input. Either is fine if the report states which and applies it consistently. Severity inflation, calling everything critical, teaches readers to ignore your labels.

```
Severity: Critical
  Scale:      CVSS-BT 4.0 vector in Appendix B, adjusted per client scale
  Why:        unauthenticated, internet-facing, exploitation seen in the
              wild (CISA KEV), server holds customer dispute files
  Lowered by: nothing found; no WAF rule matched the test request
Confidence: Likely - installed build is in the vendor's affected list;
            vulnerable path reachable; no exploit attempted (ROE 5.2)
```
*An illustrative severity block. KEV is CISA's Known Exploited Vulnerabilities catalogue; ROE are the rules of engagement. WAF is a web application firewall. Each line gives the reader something specific to check or dispute.*

**Quiz:** A report says only: "Severity: 9.8". What is the most important thing missing?
A. Which scale and version produced it (for example CVSS 3.1 base) and whether it was adjusted for this environment
B. Nothing; 9.8 is clear
C. The colour of the severity badge
D. The name of the tester

*Answer:* A. Which scale and version produced it (for example CVSS 3.1 base) and whether it was adjusted for this environment. The CVSS 4.0 specification asks for nomenclature (CVSS-B, BT, BE, BTE) wherever a number appears, because the same bug scores differently by version and by which metric groups were used.

**Quiz:** You see an old version banner on a Linux server but did not test the flaw. The vendor is known to backport fixes. How should the finding read?
A. Critical, Confirmed
B. Omit it entirely
C. Severity per the scale, Confidence: Possible, with a safe check the owner can run (package changelog or vendor advisory) to confirm or close it
D. Mark it fixed

*Answer:* C. Severity per the scale, Confidence: Possible, with a safe check the owner can run (package changelog or vendor advisory) to confirm or close it. A banner is weak evidence when fixes are backported. Stating low confidence and the check that would settle it is honest and saves the owner time.

**Predict:** Rewrite exercise. "SEVERITY: CRITICAL!!! This is extremely dangerous and must be fixed immediately." Rewrite the severity line so a sceptical engineer would accept it.

*Answer:* For example: "Severity: High on the client scale (CVSS 3.1 base score 8.1, vector in Appendix B). Kept at High rather than lowered because the endpoint is internet-facing and holds payment data; not Critical because exploitation needs a valid customer account. Confidence: Confirmed (test account cust-test-03, 2026-11-10 14:22 UTC)."

Capitals and adjectives were replaced by a scale, a vector, the reasons for adjusting it, the reason it is not higher, and the evidence behind the confidence.

## Lesson 5: Whole reports: pentest and audit, read by different people

A report is a set of documents bound together for different readers. PTES (the Penetration Testing Execution Standard), which you met in pentest-methodology-recon, splits a test report into an **executive summary** for people who own risk and budget and a **technical report** for people who fix things. An **audit report** (an internal or external check of controls against a policy or standard) has the same split, with one extra job: it records management's committed actions and dates.

Tiny example: one report, three readers. The CIO reads two pages and decides funding. The application team reads only their five findings. Next year's auditor reads the appendix to see what was promised and whether it happened.

**Animation: One report, three readers, three parts**
1. The report has three layers: summary, findings, and appendices (method, scope, activity log, raw evidence).
2. Executives read the summary: overall posture, top risks in business terms, the decisions and money needed. They rarely open a finding.
3. Engineers jump straight to their own findings. Each finding must stand alone: no 'as described above'.
4. Auditors and retesters use the appendices: what was in scope, what was tested, what management committed to and by when.

Order matters. Sort findings by severity, then group related ones under the **systemic** cause PTES describes (recall: "lacking effective patch management" versus "MS08-067 missing on one host"). Three missing-patch findings on three servers are one systemic finding with three instances; written that way, the reader sees a process to fix, not three chores.

A helpful shape for a systemic or audit finding has four parts, the elements of a finding in the Yellow Book, the US Government Accountability Office's auditing standards:

- **Condition**: what you found ("12 of 40 internet-facing hosts were more than 90 days behind on critical patches").
- **Criteria**: what it should be, and where that rule comes from (the patch policy, a standard clause).
- **Cause**: why the gap exists ("no owner is assigned per host; patching relies on an email list").
- **Effect**: what it risks or has cost.

Cause is the part most reports skip, and the part that decides whether the fix lasts.

**Case: Equifax's 2015 patch audit.** The House report reproduces an internal Equifax audit from 2015 with eight findings, each paired with a management action and a completion date. Among them: vulnerabilities and systems were not patched in a timely manner; there was no comprehensive IT asset inventory (action due 30 June 2017); and patching ran on an "honor system" with no exception tracker to escalate critical vulnerabilities that missed their deadline.

The report says Equifax did not remediate many of these before the 2017 breach, and in August 2017 a security employee listed six concerns about the ACIS environment, three of which the 2015 audit had already identified. The audit was well written in one sense: clear conditions, actions and dates. What it lacked was a mechanism to make a missed date visible to someone who would act. A report's job does not end at delivery; its findings must land in a tracker with owners, and overdue items must surface.

```
1  Executive summary              (2 pages: posture, top 3 risks, decisions)
2  Scope, method and limits        (what was and was not tested, dates, ROE)
3  Findings summary table          (ID, title, severity, confidence, owner, due)
4  Systemic findings               (condition, criteria, cause, effect)
5  Individual findings             (one per issue, each self-contained)
6  Strategic roadmap               (today / this quarter / this year)
A  Activity log                    (UTC, source IP, target, action)
B  Evidence index and CVSS vectors (redacted)
C  Retest results                  (status per finding, date, method)
```
*An illustrative outline that follows PTES's two audiences. Section 2 includes limits: what you could not test is part of the truth of the report.*

> **tip:** State your limits. "We did not test the mobile app; the payment API was out of scope; two days of testing were lost to VPN problems" protects the reader from reading "no findings" as "no problems".

**Quiz:** Three findings say "Server A missing patch", "Server B missing patch", "Server C missing patch". What is the better way to write them?
A. Delete two of them as duplicates
B. Move them to the appendix
C. Raise all three to Critical so they get attention
D. One systemic finding about the patch process (condition, criteria, cause, effect) with the three servers as instances

*Answer:* D. One systemic finding about the patch process (condition, criteria, cause, effect) with the three servers as instances. PTES distinguishes systemic from symptomatic issues. Grouping shows the cause (for example no owner per host) and fixing the cause prevents the next ten instances.

**Quiz:** What does the Equifax 2015 audit case show about audit writing?
A. Audits should not include dates
B. Clear findings with management actions and dates are not enough on their own: something must track them and escalate missed dates
C. Audits are only for compliance and have no security value
D. The audit missed the patching problem

*Answer:* B. Clear findings with management actions and dates are not enough on their own: something must track them and escalate missed dates. The audit named the patching and inventory problems with actions and dates. Many were not done by the 2017 breach. The weak link was follow-through, which a report must plan for.

**Predict:** Rewrite exercise. A report's "Scope" section reads: "Testing was performed on the in-scope systems." Rewrite it so the reader cannot misunderstand what the test covered.

*Answer:* For example: "Scope: the customer web app (app.example.com) and its public API (api.example.com/v2), tested 3 to 14 November 2026 from 198.51.100.40, grey box with two customer test accounts. Out of scope: the mobile apps, the payment provider's hosted pages, internal networks and social engineering. Limits: no source code access; the admin console was unavailable on 6 and 7 November, so admin functions received about one day of testing."

Now a reader knows what "no critical findings" covers, and what it does not.

## Lesson 6: Executive summaries: one page for the person who decides

An **executive summary** is the part of a report written for the person who decides: a CIO (chief information officer), a product head, a risk committee. They read it in a few minutes and may never read anything else. It must stand alone.

Tiny example. Weak opening: "Between 3 and 14 November the team performed a grey-box assessment using industry-standard tools and methodologies." Strong opening: "An attacker with a free customer account can read every other customer's invoices. We recommend fixing this before the 1 December launch; it is a two-day change." The first describes your work; the second gives the decision-maker what they need first.

A dependable order for one page:

1. **The answer**: the overall posture in one or two sentences, in business terms.
2. **What matters most**: the top two or three risks, each as a consequence for the business ("customer invoices exposed", "payroll can be changed"), not a bug class.
3. **What we recommend and what it costs**: actions, rough effort, and who must decide.
4. **Trend or comparison** if there is a baseline (last year's test, the previous quarter).
5. **What was not covered**, in one line.

Leave out tool names, CVE numbers, payloads and anything the reader cannot act on. Keep numbers: counts by severity, how many were fixed during the test, how many customers are exposed.

**Animation: Building a summary top-down: answer, reasons, evidence**
1. Start with the answer the reader asked for: are we safe to launch, and what must change first?
2. Support it with a few reasons, each a business consequence. Three is usually enough; more becomes a list nobody remembers.
3. Each reason points to findings in the technical report. The executive does not need them, but someone checking the summary does.
4. End with the ask: a decision, an owner and a date. A summary without an ask is a status report.

```
BEFORE
  This report presents the results of the security assessment conducted
  by the team. A total of 23 vulnerabilities were identified across
  various severity levels using industry-standard methodologies.
  Remediation is recommended in accordance with best practices.

AFTER
  The new billing portal is not ready to launch. Any customer can read
  every other customer's invoices (about 48,000 accounts) by changing a
  number in the address bar. The fix is a two-day change in one service.

  Other results: 2 high and 6 medium issues, none blocking launch; 15 of
  last year's 18 findings are fixed. Admin accounts without MFA (12 of
  40) remain the largest risk to the wider company.

  Decision needed by 20 Nov (Head of Product): delay launch to 4 Dec,
  or launch with invoice downloads switched off until the fix ships.
```
*Illustrative, with invented numbers. The 'after' version gives a verdict, the top consequence, the cost of the fix, a trend, and a decision with an owner, options and a date.*

> **warn:** Do not soften the verdict to keep a client happy, and do not dramatise it to be noticed. Both destroy the summary's main asset: that the reader can take it at face value. If the news is good, say so plainly; a calibrated "the defences held" is as useful as a warning.

**Quiz:** Which sentence belongs in an executive summary?
A. An attacker on the internet can take control of the main firewall; the vendor fix takes about an hour to apply and should be applied today.
B. We used Nmap 7.95 and Burp Suite to enumerate the attack surface.
C. CVE-2024-3400 was observed on the edge firewall.
D. The team worked hard over two weeks.

*Answer:* A. An attacker on the internet can take control of the main firewall; the vendor fix takes about an hour to apply and should be applied today.. It states the consequence in business terms, the cost of fixing it and the urgency. Tool names, bare CVE numbers and effort statements belong elsewhere or nowhere.

**Quiz:** A summary lists 23 findings by severity and stops. What is it missing most?
A. A longer methodology section
B. Screenshots
C. A verdict and an ask: what the numbers mean for the decision at hand, and what the reader must decide, by when
D. The CVSS vectors

*Answer:* C. A verdict and an ask: what the numbers mean for the decision at hand, and what the reader must decide, by when. Counts without a conclusion leave the decision-maker to do the analysis. The summary's job is to answer their question and state the decision needed.

**Predict:** Rewrite exercise. "Overall the security posture is moderate with some areas for improvement. Several high-risk issues were found which should be addressed." Rewrite it as the first two sentences of a summary for a CIO deciding next quarter's budget.

*Answer:* For example: "Our internet-facing systems are well patched, but three ways in remain that would each give an attacker access to customer data. Two can be fixed by the teams this month at no cost; the third (moving 40 admin accounts to phishing-resistant MFA) needs about 80 security keys (two per admin) and a week of help-desk time, which we ask you to fund in Q1."

The rewrite replaces "moderate" with a specific picture, ties risks to consequences, separates free fixes from ones that need money, and makes a concrete budget ask.

## Lesson 7: Risk memos and exceptions: making someone own the decision

Not every finding gets fixed on time. Sometimes the fix is expensive, risky or blocked by a vendor. That is allowed, but it must be a **decision** made by someone with the authority to make it, written down, and revisited. Two documents carry it:

- A **risk memo**: a short document that explains a risk and asks a named person to choose a response.
- A **security exception** (also called a risk acceptance or waiver): a time-limited record that a specific system may stay out of policy, with compensating controls and an expiry date.

Tiny example. "We can't patch the dispute portal until the vendor certifies Java 17" is a reason. "The VP of Consumer Apps accepts the residual risk until 30 March; a web application firewall rule and daily log review are in place; the exception expires and comes back to them on that date" is a decision.

Recall from threat-modeling-principles that each risk ends with a response: mitigate, eliminate (avoid), transfer or accept. NIST IR 8286 Rev. 1 (*Integrating Cybersecurity and Enterprise Risk Management*, December 2025, replacing the 2020 edition) gives the vocabulary that makes the memo land with management:

- **Risk appetite**: the broad amount of risk an organisation is willing to accept in pursuit of its mission, set by senior leadership.
- **Risk tolerance**: the acceptable variation around that, usually set per programme or system.
- **Accept**: keep a risk that is within tolerance; "no additional risk response action is needed except for monitoring".
- **Risk owner**: "the designated party responsible and accountable" for the risk. It is a person or role, not "IT".

The security team advises; the risk owner decides. Your memo should make that decision easy to make and impossible to make by accident.

```
RISK MEMO  RM-2026-031                         Decision needed by: 20 Nov
To:     VP Consumer Apps (risk owner for the dispute portal)
From:   Application Security

Risk    If an attacker exploits the unpatched framework flaw in the
        dispute portal, then they can read uploaded dispute documents
        (about 2.1 million files with ID scans).
Why now Exploitation is public (CISA KEV); the vendor fix needs Java 17,
        which the portal cannot run until its March upgrade.

Options
  A. Patch now with an emergency Java upgrade: 3 weeks, 2 engineers,
     some outage risk.                        Residual risk: low
  B. Accept until 30 Mar with compensating controls (WAF rule for the
     known attack pattern, file access alerts, daily log review).
                                              Residual risk: medium
  C. Take the upload feature offline until March.  Residual risk: low,
     customer impact: disputes by post only.

Recommendation: B, if the controls are live by 22 Nov; otherwise A.
Decision: ______   Signed: ______   Expires: 30 Mar 2027 (returns to owner)
```
*An illustrative memo (invented numbers). The risk uses the cause-and-effect 'if this happens, then that follows' form of NIST IR 8286 Rev. 1, the options have costs, and the decision line has a signature and an expiry.*

Exceptions rot when nobody looks at them. Equifax's 2015 audit named exactly this gap: an "honor system" for patching and no patching exception tracker to escalate critical vulnerabilities that missed their deadline. A tracker can be as simple as a list with four columns that matter: **risk owner**, **compensating control**, **expiry** and **status**, checked automatically. The script below flags exceptions that need a person's attention.

**Animation: Checking an exception register (real run, Python 3)**
1. Four exceptions, each with an owner, a compensating control and an expiry date. Today is fixed at 13 November 2026 so the output is reproducible.
2. EX-12 expired on 30 September: 44 days ago. An expired exception is a system out of policy with nobody's decision behind it.
3. EX-15 has no named risk owner and no compensating control. It is not an exception, just an unfixed problem with paperwork.
4. EX-19 expires in 32 days: time to ask the owner to renew with fresh reasons, or fix. EX-21 is fine.

> **key:** An exception is a decision with a name, a reason, compensating controls and an end date. Without all four it is just an unfixed vulnerability that someone has stopped looking at.

**Quiz:** Who should sign a risk acceptance for an unpatched customer-facing system?
A. The security engineer who found it
B. Whoever is on call that week
C. Nobody; acceptances should be verbal
D. The designated risk owner, who is accountable for the business outcome and has authority to accept it

*Answer:* D. The designated risk owner, who is accountable for the business outcome and has authority to accept it. NIST IR 8286 defines the risk owner as the party responsible and accountable. Security advises and records; the owner decides. A security engineer accepting business risk is deciding something they do not own.

**Quiz:** Why should every exception have an expiry date?
A. So that it is automatically deleted
B. Because the conditions that justified it (no fix, compensating controls, threat level) change, so the decision must come back to the owner to be made again
C. Expiry dates are only required by PCI DSS
D. To make the register shorter

*Answer:* B. Because the conditions that justified it (no fix, compensating controls, threat level) change, so the decision must come back to the owner to be made again. Threats and fixes change. An expiry forces a fresh decision with current facts, which is exactly what Equifax's 'honor system' lacked.

**Predict:** Rewrite exercise. An engineer writes in a ticket: "Can't patch this, it'll break stuff. Closing as won't fix." Rewrite it as a short exception request.

*Answer:* For example: "Exception request for billing-api-02 (CVE-2026-XXXX, High). The vendor patch breaks the invoice export (test run 12 Nov, ticket OPS-881); the vendor promises a fixed build by 15 January. Compensating controls: the service is only reachable from the internal load balancer, and we added an alert on requests to the affected endpoint. Requested expiry: 31 January 2027. Risk owner for approval: Head of Billing. If the vendor build slips, we will take the export offline instead."

The rewrite turns a closure into a decision request: what, why, what reduces the risk meanwhile, until when, and who decides.

## Lesson 8: Incident updates when you do not know yet

During an incident, people need information before anyone has the answers. Executives must decide whether to notify customers; engineers must know what to change; support must know what to say. The writer's job is to be useful without overstating what is known.

Tiny example. Hour two of an incident:

- Bad: "We have identified the root cause and the situation is under control." (Is it? If this turns out false, every later update is doubted.)
- Better: "Confirmed: an attacker used one stolen VPN account at 02:14 UTC. Not yet known: whether they reached the customer database; we expect to know by 16:00. Doing now: account disabled, VPN logs being reviewed. Next update: 14:00 UTC, or sooner if this changes." 

That structure has four parts and they work for every audience: **confirmed**, **not yet known (and when you expect to know)**, **what we are doing**, and **when the next update comes**. The fixed next-update time matters more than it looks: it stops people interrupting the responders to ask.

Google's book *Site Reliability Engineering* describes incident roles including a communications lead, "the public face of the incident response task force", whose duties include periodic updates to the team and stakeholders. It also asks the incident commander to keep a **living incident document** with the most important information at the top. In security incidents the same role exists, and legal and regulatory notification deadlines add clocks of their own. This lesson is the sentence-level craft. Also mark how far each update may travel: many teams use the Traffic Light Protocol (TLP, from FIRST), whose labels TLP:RED, TLP:AMBER, TLP:GREEN and TLP:CLEAR say who the reader may share it with.

**Words of estimative probability.** Sherman Kent, a member of the CIA's Board of National Estimates, wrote an essay with that title (the CIA declassified it in 1993). In March 1951 a US National Intelligence Estimate said a Soviet attack on Yugoslavia "should be considered a serious possibility". When a policy official asked what odds that meant, Kent said about 65 to 35 in favour; the official had read it as much lower. Kent then asked the board members who had agreed the wording: the lowest had meant odds of about 20 to 80 (a 20% chance), the highest 80 to 20.

Kent proposed tying a few words to number ranges. Kent's chart: **almost certain** (93%, give or take almost 6), **probable** (75%, give or take about 12), **chances about even** (50%, give or take about 10), **probably not** (30%, give or take about 10), **almost certainly not** (7%, give or take about 5). Agree such a table in your incident plan, and use the number when no word fits; the current US intelligence standard, ICD 203, has seven steps, from "almost no chance" (1 to 5%) to "almost certain" (95 to 99%).

**Animation: Kent's estimative words, and one phrase read three ways**
1. Kent's five middle words with the probabilities Kent attached to them (centres of each band).
2. Upper edges (centre plus spread). 'Almost certainly not' ends at 12% but 'probably not' starts at 20%, and 'about even' ends at 60% but 'probable' starts at 63%: no word covers those gaps.
3. 'Serious possibility', 1951: the lowest reader on Kent's board meant about 20%, Kent meant 65%, the highest meant 80%. One phrase, a 60-point spread.

```
# Sherman Kent's five middle bands: (word, centre %, give or take %)
BANDS = [("almost certain", 93, 6), ("probable", 75, 12),
         ("chances about even", 50, 10), ("probably not", 30, 10),
         ("almost certainly not", 7, 5)]

def words_for(p):
    for word, centre, spread in BANDS:
        if centre - spread <= p <= centre + spread:
            return f"{p}%: '{word}' ({centre - spread}-{centre + spread}%)"
    return f"{p}%: no band fits, state the number"

for p in (90, 65, 35, 15, 61):
    print(words_for(p))
```
*A small helper using Kent's bands (real run below). 15% and 61% fall between bands, so the honest output is the number.*

```
90%: 'almost certain' (87-99%)
65%: 'probable' (63-87%)
35%: 'probably not' (20-40%)
15%: no band fits, state the number
61%: no band fits, state the number
```
*Real output.*

```
INCIDENT 2026-114  Update 3   13 Nov 14:00 UTC   Next update: 16:00 UTC
Status: contained (attacker access removed); investigation ongoing

Confirmed
  - One VPN account (contractor) used from an unknown host, 02:14-06:40 UTC
  - That session reached file server FS-03; account disabled 06:52
Assessment
  - Customer data accessed: probably not (about 30%). FS-03 holds
    internal documents; no connection to the customer database seen
    in the logs reviewed so far (about 60% of them).
Not yet known
  - How the password was obtained. Expected by: 16:00
Doing now
  - Reviewing remaining logs; resetting the contractor team's passwords
Changes since update 2
  - Session end time moved from 05:10 to 06:40 after VPN log review.
```
*An illustrative update. It separates fact from judgement, gives the judgement a word and a number, says what evidence it rests on, and lists what changed since the last update.*

> **warn:** Never let an update outrun the evidence to sound reassuring. A confident claim that later proves wrong costs more trust than an honest "not yet known". The next lesson is a real case.

**Quiz:** Which incident update sentence best states uncertainty?
A. We judge it unlikely (about 30%) that customer data was accessed; this rests on 60% of logs reviewed, and we expect a firmer answer by 16:00.
B. The attacker definitely did not reach customer data.
C. Customer data may have potentially been impacted in some way.
D. We cannot comment during an investigation.

*Answer:* A. We judge it unlikely (about 30%) that customer data was accessed; this rests on 60% of logs reviewed, and we expect a firmer answer by 16:00.. It gives a word with a number, the basis for the judgement, and when it will improve. 'Definitely did not' overstates, 'may have potentially' is vague, and 'cannot comment' gives readers nothing to plan with.

**Quiz:** Why give a fixed time for the next update, even if nothing has changed?
A. Because regulators require it every hour
B. It makes the incident shorter
C. It sets expectations, stops people interrupting responders for news, and makes 'no change' itself informative
D. So the update can be automated

*Answer:* C. It sets expectations, stops people interrupting responders for news, and makes 'no change' itself informative. Predictable updates reduce ad hoc questions and let stakeholders plan. Saying 'no change, next update 16:00' is still useful information.

**Predict:** Rewrite exercise. Hour one update: "We are aware of an issue and are investigating. More info soon." Rewrite it with the four-part structure, inventing plausible details.

*Answer:* For example: "13 Nov 09:20 UTC, update 1. Confirmed: since 08:05 UTC our login page has rejected about 40% of valid sign-ins; customers see 'session expired'. Not yet known: whether this is an attack or a faulty deployment; we expect to know by 10:00. Doing now: rolling back this morning's identity service release and checking for unusual sign-in sources. Next update: 10:00 UTC."

Even with little known, the reader learns scope, symptom, the two hypotheses, the action and when to look again.

## Lesson 9: Case: Storm-0558, a corrected blog and the CSRB report

In May and June 2023 a threat actor Microsoft calls **Storm-0558** (Storm plus four digits: its temporary label for a developing group; now renamed Antique Typhoon), assessed to be linked to the People's Republic of China, read email in Microsoft Exchange Online (cloud email). The **Cyber Safety Review Board** (CSRB), a US public-private board formed in 2022 to review major cyber incidents (DHS removed its members in January 2025), published its review, dated 20 March 2024, on 2 April 2024. It found the actor had accessed mailboxes of 22 organisations and 503 related users, including the US Commerce Secretary, and downloaded about 60,000 emails from the State Department alone.

The attacker used authentication tokens signed with a Microsoft consumer signing key (an MSA key, Microsoft Services Account) created in 2016, which a separate validation flaw let work on enterprise mail. The State Department noticed first, on 15 and 16 June, through a custom alert it had built (nicknamed "Big Yellow Taxi") on an audit log called MailItemsAccessed, which it could see because it paid for a premium logging licence.

This case is in a writing course because of what happened next. On 6 September 2023 Microsoft published a blog post, "Results of Major Technical Investigations for Storm-0558 Key Acquisition". It said a 2021 crash of a signing system had produced a crash dump (a snapshot of a crashed process's memory) that "incorrectly contained the key", that the dump was moved to a corporate debugging environment, and that an engineer's account compromised by the actor could reach it. It called this "the most probable mechanism".

The CSRB reports that soon afterwards Microsoft found no crash dump containing the key. Microsoft told the Board in November 2023 that the post was inaccurate, and had earlier called the errors "not material". The post was not corrected until an addendum on 12 March 2024, after repeated questions from the Board. The CSRB's reasoning: customers relied on the post to judge whether the way in had been closed; a key lost "through unknown means is far more significant" than one lost through a known and fixed path.

**Animation: Storm-0558: the intrusion and the public statements (2023 to 2024)**
1. May to June 2023: the actor reads mailboxes. Mid-June: State's alert fires and it contacts Microsoft.
2. July 2023: Microsoft's first two posts (11 and 14 July) disclose forged tokens and give indicators and technical detail.
3. 6 September: a post names the crash dump as the most probable mechanism. Soon after, Microsoft finds no dump containing the key.
4. November 2023 to March 2024: Microsoft has told the Board the post is inaccurate, but the public text stays unchanged for four more months (more than six since publication).
5. 12 March 2024: addendum published. 2 April: the CSRB report (dated 20 March), which lists the late correction among its reasons for calling Microsoft's security culture inadequate.

```
AS PUBLISHED (6 Sep 2023, quoted in the CSRB report)
  "...this was the most probable mechanism by which the actor
   acquired the key."

A CALIBRATED VERSION (illustrative)
  Leading hypothesis: key material left the signing environment in a
  2021 crash dump and was reached through a compromised engineer
  account. Status: not confirmed. We have not found a crash dump
  containing this key, and we have no logs showing how it was taken.
  We are testing other hypotheses. We will update this post when the
  evidence changes; last reviewed 6 Sep 2023.
```
*The calibrated version is illustrative, not Microsoft's text. It separates hypothesis from evidence, states what is missing, and promises an update. The CSRB notes Microsoft developed 46 hypotheses in total.*

**The CSRB report as a model of institutional writing.** Read its structure, not just its findings:

- **Facts are separated from judgements.** Section 1 (Facts: overview, intrusion details, incident management, public reporting) comes before Section 2 (Findings and Recommendations), so a reader can check the evidence before meeting the conclusions.
- **Conclusions come first and are numbered.** The executive summary states that the intrusion "was preventable and should never have occurred" and that Microsoft's security culture "was inadequate", then lists seven numbered reasons.
- **Counterfactuals make causes concrete.** "If Microsoft had not paused manual rotation of keys..." sentences show which single change would have stopped or narrowed the attack.
- **Recommendations are numbered, addressed and testable.** There are 25, each naming who should act (Microsoft, all cloud providers, CISA, NIST). Recommendation 5, for example, sets log retention for identity systems of at least two years beyond a key's expiry.

> **key:** When an earlier statement turns out wrong, correct it publicly, quickly and visibly, and say what changed. Readers make decisions on what you wrote; leaving an error standing keeps those decisions wrong.

**Quiz:** Why did the CSRB treat an inaccurate root-cause blog as a serious problem rather than a communications slip?
A. Because blogs are legally binding
B. Because the blog named the wrong threat actor
C. Because it was published too quickly
D. Because customers used it to assess their own risk; believing the cause was known and closed, they lacked essential facts while the real cause was still unknown

*Answer:* D. Because customers used it to assess their own risk; believing the cause was known and closed, they lacked essential facts while the real cause was still unknown. The Board wrote that customers relied on the public statements, and that a key lost through unknown means is far more significant than one lost through a known path, since nobody can say the hole is closed.

**Quiz:** What structural choice in the CSRB report helps a sceptical reader most?
A. Using no numbers
B. Separating a facts section from the findings and recommendations, and numbering both reasons and recommendations
C. Putting the recommendations before the facts
D. Avoiding any footnotes

*Answer:* B. Separating a facts section from the findings and recommendations, and numbering both reasons and recommendations. Separating evidence from judgement lets readers test the conclusions; numbering lets later readers track which recommendations were adopted.

**Predict:** Rewrite exercise. A status page says: "Root cause identified: a misconfigured firewall rule. The issue is fully resolved." Two days later you learn the rule change was a symptom of a stolen admin token, and you do not yet know how the token was stolen. Write the correction.

*Answer:* For example: "Update 15 Nov, correcting our 13 Nov statement. We said the root cause was a misconfigured firewall rule. That was wrong: the rule was changed by an attacker using a stolen administrator token. The token has been revoked and all admin sessions reset. We do not yet know how the token was stolen; our leading hypothesis is a compromised laptop, which we are examining. If you rely on our admin API, review your audit log for changes between 10 and 13 Nov. Next update by 18 Nov."

It names the old claim, says plainly it was wrong, gives the new facts and the remaining unknowns, tells readers what to do, and commits to a next update.

## Lesson 10: Design-review and code-review comments that get acted on

A **design review** is a check of a proposed system before it is built (often a written design document); a **code review** checks a change before it merges (on GitHub a pull request, PR; at Google a changelist, CL). Security engineers write many short comments in both. Each one competes with dozens of others for the author's attention, so it must say how much it matters and why.

Tiny example, same concern twice:

- "This is insecure."
- "issue (security, blocking): The upload handler trusts the client's Content-Type, so a user can upload an HTML file that the CDN (content delivery network, the caching servers in front of the site) then serves from our domain. Could we check the file's bytes and serve uploads from a separate domain? Happy to pair on it." 

Google publishes its code review guidance (the eng-practices site). For comments it asks reviewers to:

- **Be courteous; comment on the code, never the developer.** Its example rewrites "Why did you use threads here when there's obviously no benefit..." into a statement about the code.
- **Explain why**, so the author learns and can push back with facts.
- **Balance pointing out problems with direct guidance**: sometimes a suggestion or even code is more helpful.
- **Label severity**: "Nit:" (minor), "Optional" or "Consider", "FYI". Without labels, the guide notes, authors may treat every comment as mandatory.

**Conventional Comments** (conventionalcomments.org, "comments that are easy to grok and grep") formalises labels as `label (decorations): subject` with an optional discussion. Labels include praise, nitpick, suggestion, issue, todo, question, thought, chore and note; decorations such as `blocking`, `non-blocking` or `security` add context. Its example: "suggestion (security): I'm a bit concerned that we are implementing our own DOM purifying function here..." 

```
import re

PATTERN = re.compile(r"^(?P<label>\w+)(?: \((?P<decos>[^)]*)\))?: (?P<subject>.+)$")
comments = [
    "issue (security,blocking): The upload handler trusts the client's Content-Type.",
    "nitpick: Rename tmp to upload_path.",
    "suggestion (security,non-blocking): Log rejected uploads with the user id.",
    "This seems wrong.",
]
for c in comments:
    m = PATTERN.match(c)
    if not m:
        print(f"{'UNLABELLED':<11}{'?':<7}{c}")
        continue
    decos = m["decos"].split(",") if m["decos"] else []
    print(f"{m['label']:<11}{'block' if 'blocking' in decos else '-':<7}{m['subject']}")
```
*A tiny parser for the Conventional Comments format (real run below). Labelled comments are machine-readable; the unlabelled one tells the author nothing about urgency.*

```
issue      block  The upload handler trusts the client's Content-Type.
nitpick    -      Rename tmp to upload_path.
suggestion -      Log rejected uploads with the user id.
UNLABELLED ?      This seems wrong.
```
*Real output.*

**Animation: A security review thread that converges**
1. The reviewer leads with the blocking issue: what is wrong, the concrete scenario, and a proposed fix.
2. Non-blocking items are labelled so the author can defer them without guilt.
3. The author disagrees with facts: the CDN already sets a download header. A good reviewer checks rather than insists.
4. The reviewer verifies and narrows the ask: the header covers browsers, but the API returns the file inline. One change remains.
5. The author pushes a fix; the reviewer approves and records the follow-up as a ticket, not a lingering comment.

A security comment that gets acted on usually has five parts:

1. **Label and blocking status** (is this a merge blocker?).
2. **The defect**, located precisely (file and line, or design section).
3. **The scenario**: who could do what, in one sentence. Without it, the author must imagine the attack themselves.
4. **A suggested fix**, or a question if you are not sure the problem is real (Conventional Comments recommends `question:` for that).
5. **An offer or a pointer**: a link to the internal guideline, a library to use, time to pair.

In design reviews, write at the design's level: "the session service trusts the user id in the JWT (JSON Web Token, a signed token format) from the mobile app without verifying the signature" rather than line-level details, and say which threat (from your STRIDE list, recall threat-modeling-principles) the comment addresses.

**Quiz:** Which review comment is most likely to get a correct fix quickly?
A. issue (security, blocking): /export joins a user-supplied path to the reports directory, so ../ can reach other files. Could we resolve it and check it stays inside? Helper: docs/safe-paths.md
B. Insecure. Fix.
C. Why would anyone build it like this?
D. nitpick: path handling

*Answer:* A. issue (security, blocking): /export joins a user-supplied path to the reports directory, so ../ can reach other files. Could we resolve it and check it stays inside? Helper: docs/safe-paths.md. It is labelled and blocking, locates the defect, gives the scenario, proposes a specific fix and points to a helper. The others give no reason, attack the author, or understate a real issue as a nitpick.

**Quiz:** You are not sure a pattern in a PR is exploitable. What is the best comment?
A. Block the merge until the author proves it is safe
B. Say nothing
C. A question: explain the concern and ask whether this input can ever come from a user, marked non-blocking unless the answer is yes
D. Mark it as an issue and Critical to be safe

*Answer:* C. A question: explain the concern and ask whether this input can ever come from a user, marked non-blocking unless the answer is yes. Questions are for uncertain concerns. Blocking on a guess burns trust; silence risks missing a bug. A clear question gets the author's knowledge on the record.

**Predict:** Rewrite exercise. Rewrite this design review comment: "Storing tokens in localStorage is bad practice. Please follow best practices."

*Answer:* For example: "issue (security, blocking): Section 4.2 stores the refresh token in localStorage, where any script running on our origin can read it. One XSS bug anywhere on app.example.com would then let an attacker keep a user's session for 30 days. Could we keep the refresh token in an HttpOnly, Secure, SameSite cookie scoped to /auth, which page scripts cannot read? Our auth guide covers this pattern; happy to review the revised section."

The rewrite names the location, the mechanism, the consequence with its duration, a specific alternative and why it helps, and an offer.

## Lesson 11: Getting a fix shipped when you cannot order it

Security engineers rarely own the systems they find problems in. They cannot order a product team to drop its roadmap. **Influence without authority** means getting the fix shipped anyway, by making it easy, clearly owned, and visible to the people who do have authority.

Tiny example. A security engineer files "SQL injection in reports service" in a shared backlog and waits. Nothing happens for two months. Another opens a ticket assigned to the reports team's lead, links a pull request that already fixes it with a test, offers to review, and asks for a merge date. The fix ships that week. Same bug; different writing and different effort.

What moves fixes, in rough order of strength:

- **A named owner.** Equifax's patch policy named roles but, the House report says, nobody was officially designated for them; the alert went to a list. Find the person: the asset inventory, the code owners file, the on-call rota.
- **A cheap fix.** A ready pull request, a config snippet, a library call. Every hour you remove from the owner's cost raises the odds.
- **A reason in their terms.** Customer data, outage risk, an audit date, a launch. Not "best practice".
- **A date and a follow-up.** Agreed service-level targets (for example 15 days for critical, the deadline CISA set for US federal agencies in 2019) turn your request into their commitment.
- **A visible, predictable escalation path.** Said up front, not as a threat: "if this misses the date we will review it in the monthly risk meeting with your director." Escalation is a routine part of the process, not a personal failure.

**Animation: From finding to merged fix, with an escalation that stays polite**
1. The security engineer opens a ticket assigned to the owning team's lead, with the scenario, a ready PR and a proposed date.
2. The owner pushes back: the sprint is full. This is normal and is information, not refusal.
3. The engineer offers options with costs: merge the ready PR (about 30 minutes of review), or request a time-limited exception signed by the risk owner.
4. No decision by the agreed date, so the pre-announced path is used: the decision goes to the director who owns both the roadmap and the risk.
5. The director chooses: merge this week. The engineer reviews quickly, then retests and closes with evidence.

```
Title:   Reports service builds SQL from the sort parameter (SQLi)  [High]
Assignee: Reports team lead (per CODEOWNERS for services/reports)
Due:      2026-12-12 (High = 30 days under the patch standard)

What:     GET /reports?sort= is concatenated into the ORDER BY clause.
          Any logged-in user can read other tenants' report data.
Evidence: staging, 2026-11-12 10:41 UTC, test tenant t-sec-01 (redacted
          request and response attached).
Fix:      PR 812 maps sort to an allow-list of column names; includes
          a test. Review time about 30 minutes; no schema change.
If you cannot meet the date: reply with a date you can meet, or ask
          the risk owner for an exception (template linked). Items past
          due are reviewed in the monthly risk meeting.
```
*An illustrative ticket. ORDER BY cannot take a bound parameter for a column name, which is why the fix is an allow-list (recall injection-attacks). The escalation path is stated once, calmly, before anyone is late.*

**Scale it up.** One engineer influences a team; a security programme influences a company the same way: owners, cheap fixes, reasons, dates, routine escalation. The CSRB's first recommendation to Microsoft was aimed at exactly that level: its CEO and Board of Directors should develop and share publicly a plan with specific timelines for security reforms, and hold leaders at all levels accountable for it. Its second suggested deprioritising feature work until substantial security improvements were made. Influence at the top is still writing: a plan with dates that someone senior signs.

**Keep relationships.** Credit teams publicly when they fix things fast, keep your severity honest so your "urgent" stays believable, and never surprise an owner by escalating without having told them the path first.

> **warn:** Escalation is not a weapon. If owners learn that talking to security means being reported upward, they stop talking to security, and you lose the early warnings that matter most. Agree the path in advance, use it predictably, and make the first step always a direct conversation.

**Quiz:** A team ignores a High finding for six weeks. What is the most effective next message?
A. A broadcast email to the whole engineering department
B. Silently lower the severity so the backlog looks better
C. Fix it yourself in production without telling them
D. A message to the team lead offering the ready fix or an exception, with a date, and naming the pre-agreed escalation if neither happens

*Answer:* D. A message to the team lead offering the ready fix or an exception, with a date, and naming the pre-agreed escalation if neither happens. It makes the cheapest path obvious, gives the owner a real choice including a formal exception, and uses a known escalation route rather than public shaming or unilateral action.

**Quiz:** Why did Equifax's emailed patch alert fail as an influence attempt, in this lesson's terms?
A. It was too technical
B. It had no named owner, no reply or follow-up step, and no routine escalation when nothing happened
C. It was sent by the wrong team
D. It did not use CVSS

*Answer:* B. It had no named owner, no reply or follow-up step, and no routine escalation when nothing happened. The House report found no designated owners and no redundancy to confirm action. Those are exactly the levers this lesson lists: owner, date, follow-up and escalation.

**Predict:** Rewrite exercise. Slack message: "Hey, you really need to fix that S3 bucket thing, it's super dangerous." (S3 is Amazon's Simple Storage Service; a bucket is one storage container in it.) Rewrite it as a message to the bucket's owner that is likely to get it fixed today.

*Answer:* For example: "Hi Mei, the bucket acme-exports-prod (owned by Data Platform per the inventory) allows public read, so anyone with the URL list can download yesterday's customer export (about 12,000 rows with emails and addresses). The fix is Block Public Access, which overrides public permissions; I checked that no public consumer uses it (access log, last 30 days). Could you apply it today? I can screen-share if useful. If it needs to stay public for a reason I've missed, let's talk at 15:00 and I'll raise it with your director's risk review."

Owner by name, exact resource, consequence with a number, specific fix, evidence the fix is safe, a time, an offer, and a calm escalation path.

## Lesson 12: Presenting to a board: risk, money and decisions

A **board of directors** oversees a company on behalf of its owners. It does not run security; it asks whether management is managing the risk, and it approves big decisions. A security briefing to a board is short, read in advance, and judged on one question: do the directors now understand the main risks well enough to ask good questions and make the decisions in front of them?

Tiny example. Weak slide: "We blocked 4.2 million attacks this quarter." Strong slide: "Our largest risk is ransomware stopping order fulfilment. Today we could restore core systems in about five days; our target is two. Closing that gap needs immutable backups for 14 systems, which is the budget item on today's agenda." The first is a number with no decision; the second is a risk, a measure, a gap and an ask.

In the US, board oversight of cyber risk is now something public companies must describe. The US Securities and Exchange Commission (SEC) adopted rules on 26 July 2023. They add **Item 106** to Regulation S-K (the SEC's rules for the non-financial content of company filings), which requires companies to describe in their annual report (Form 10-K) the board's oversight of risks from cybersecurity threats, any board committee responsible, and how the board is informed about those risks. They also add **Item 1.05** to Form 8-K (the form for reporting major events): a material cybersecurity incident must generally be disclosed within four business days after the company determines it is material.

So your briefing is evidence of oversight. Write it so that a director could later explain what they were told and what they decided.

What directors can use:

- **Few risks, in business language**: three to five top risks, each tied to a business outcome (revenue stopped, data exposed, regulatory penalty) and a trend (better, worse, same).
- **Measures that show control, not activity**: time to fix critical issues, share inside agreed targets, restore time in the last test, coverage of MFA on admin accounts. Avoid counts that only grow with traffic ("attacks blocked").
- **Honest comparison**: against last quarter, against your own targets, or against a recognised framework such as the NIST Cybersecurity Framework 2.0 or the CIS Controls.
- **Decisions and asks** stated as options with costs.
- **Incidents**: what happened, impact, what changed. No blame, no drama.

```
from statistics import median

# days from report to verified fix, for findings closed this quarter
closed = {"critical": [3, 9, 14, 30, 41],
          "high": [12, 20, 25, 33, 60, 75, 90]}
target = {"critical": 15, "high": 30}

for sev, days in closed.items():
    ok = sum(d <= target[sev] for d in days)
    print(f"{sev:<8} median {median(days):>3} days; "
          f"{ok}/{len(days)} inside the {target[sev]}-day target "
          f"({100 * ok / len(days):.0f}%)")
```
*Turning a quarter's closed findings into board measures (real run below). The numbers are invented sample data; the method is the point: median time and share inside the target, per severity.*

```
critical median  14 days; 3/5 inside the 15-day target (60%)
high     median  33 days; 3/7 inside the 30-day target (43%)
```
*Real output. A median resists one very slow item better than an average does.*

**Animation: Two ways to show the same quarter to a board**
1. Activity view: counts that sound impressive but carry no target and no decision. A director cannot tell if this is good.
2. Control view: share of fixes inside target. Critical 60%, High 43%, both below an 80% goal. Now there is a gap to discuss and a decision to make.

> **warn:** Do not present fear or vanity. Breach headlines from other companies and "millions of attacks blocked" both waste the board's attention. Directors respond to clear risk, honest measures and a specific ask, and they remember who was straight with them.

**Quiz:** Which slide title is best for a board?
A. Ransomware could stop order fulfilment for about 5 days; target 2; closing the gap needs the backup budget on today's agenda
B. Firewall dropped 4.2M packets from 37 countries
C. We are fully compliant with all frameworks
D. Top 10 CVEs this quarter

*Answer:* A. Ransomware could stop order fulfilment for about 5 days; target 2; closing the gap needs the backup budget on today's agenda. It names a business outcome, a measured current state, a target and the decision needed. The others are activity, an unfalsifiable claim, or technical detail directors cannot act on.

**Quiz:** Under the SEC rules adopted in July 2023, what must a public company describe about the board in its annual report?
A. Each director's password policy
B. Every vulnerability found during the year
C. The board's oversight of risks from cybersecurity threats, any responsible committee, and how the board is informed about those risks
D. Nothing; the rules only cover incidents

*Answer:* C. The board's oversight of risks from cybersecurity threats, any responsible committee, and how the board is informed about those risks. Regulation S-K Item 106(c)(1) requires a description of board oversight, the responsible committee if any, and the processes by which the board is informed. Item 1.05 of Form 8-K separately covers material incidents.

**Predict:** Rewrite exercise. Board slide bullet: "Security posture improved significantly in Q3 thanks to many new tools and initiatives." Rewrite it as one or two bullets a director could question and remember.

*Answer:* For example:

- "Admin accounts with phishing-resistant MFA: 22% in Q2, 85% in Q3; the remaining 15% are in the plant control network, planned for Q1."
- "Critical findings fixed inside 15 days: 60% (target 80%). Main cause: two legacy systems with no owner; we ask the board to note the Q1 decommissioning decision."

Each bullet has a measure, a trend or target, a reason and, where needed, an ask. A director can now ask "why only 60%?" and get a concrete answer.

## Lesson 13: Writing for disclosure: vendor reports, advisories and Project Zero

**Coordinated vulnerability disclosure** (CVD) is the process of getting a vulnerability from the person who found it to the people who can fix it, and then to the public, so that fixes are deployed. You met disclosure and CVE records in security-basics. Here the focus is the two documents involved: the **report to the vendor** and the **public advisory**.

The CERT Coordination Center (CERT/CC), at Carnegie Mellon University's Software Engineering Institute, has coordinated disclosures since 1988. Its *Guide to Coordinated Vulnerability Disclosure* says a report should give: exact affected versions; how the flaw was found; proof-of-concept code or reproduction steps; ideally a suggested fix; the impact and an attack scenario; and time constraints such as a planned talk. Thin reports, it warns, may be delayed or rejected.

**Project Zero as a style model.** Google's Project Zero team publishes its bug reports at its deadline. Its 2026 policy post says the team holds itself "to high standards with regards to the reproducibility, readability, reachability and reported security impact" of its reports. Example: team member Tavis Ormandy's 2017 report on a Cloudflare memory leak, titled "cloudflare: Cloudflare Reverse Proxies are Dumping Uninitialized Memory". Read its shape:

- **Title**: vendor prefix, then the effect in plain words.
- **Context**: what they were doing (a fuzzing corpus project) when odd data appeared.
- **Trigger**: what reproduced it (certain unbalanced HTML tags on pages behind the proxy).
- **Observed impact**: what samples showed (keys, cookies, passwords, POST data from other sites), stated as fact.
- **Action**: they stopped and contacted Cloudflare's security team, via Twitter, because on a Friday evening "seconds mattered".
- **Deadline**: the standard 90-day footer.

Cloudflare's incident report says it disabled the first affected feature 47 minutes after getting details.

**Deadlines are writing decisions too.** Project Zero's policy changes reflect how disclosure timing works:

- Since 2021 it used "90 + 30": up to 90 days to fix, plus 30 days for patches to reach users.
- A July 2025 trial, *Reporting Transparency*, publishes the vendor, product and report date within about a week of reporting, with no technical details.
- On 13 November 2026 it announced a **"Full X"** policy: details are disclosed X days after the report, whether or not a fix exists. X is 90 now, 60 from 2 February 2027 and 30 from 3 January 2028. The post gives the reason: AI-assisted discovery and exploitation have shortened the time attackers need, including the time to reverse-engineer a patch.
- Vulnerabilities exploited in the wild follow Google's 7-day policy, and a vendor can ask for earlier disclosure.

Whatever your own deadline, state it in the first message, so the vendor can plan; vendors selling in the EU have a clock of their own, since from 11 September 2026 the Cyber Resilience Act requires them to report an actively exploited vulnerability to the authorities within 24 hours.

**Animation: Project Zero disclosure clocks under Full X (days after report)**
1. Full 90, from 13 November 2026: details become public on day 90, whether the vendor patched on day 47, day 90, or not at all.
2. From 2 February 2027 the window is 60 days; from 3 January 2028, 30 days. Vendors must fix faster or protect users some other way.
3. Exploited in the wild: 7 days under Google's policy, because users are already being attacked.
4. Since July 2025, a short public notice (vendor, product, report date) appears about a week after the report. It is an alert, not a blueprint: no technical details until the deadline.

**Finding the right reader.** RFC 9116 defines **security.txt**, a file at `/.well-known/security.txt` that tells researchers how to report. Two fields are mandatory: `Contact` (an email, phone or web address) and `Expires` (after which the file is stale and should not be used; RFC 9116 recommends less than a year ahead). Check it before you write; a report to a support inbox can sit unread. The checker below catches a common failure: a file whose expiry has passed.

```
from datetime import datetime, timezone

text = """# https://example.com/.well-known/security.txt
Contact: mailto:security@example.com
Expires: 2026-01-31T00:00:00Z
Policy: https://example.com/security-policy
"""
fields = {}
for line in text.splitlines():
    if line and not line.startswith("#"):
        name, _, value = line.partition(": ")
        fields.setdefault(name.lower(), []).append(value)

now = datetime(2026, 11, 13, tzinfo=timezone.utc)
print("Contact present:", "contact" in fields)
expires = datetime.fromisoformat(fields["expires"][0].replace("Z", "+00:00"))
print("Expires:", expires.date(), "STALE" if expires < now else "valid")
```
*Real run, Python 3. Output: 'Contact present: True' then 'Expires: 2026-01-31 STALE'. A stale file means the contact may be wrong; look for another route (a bug bounty page, CERT/CC) rather than giving up.*

**The public advisory** is written for the people who must act: administrators and downstream vendors. CERT/CC's guide stresses that the point of disclosure is to provoke action, and that information can be *public* (a commit message, a diff) without being *publicised*. A useful advisory states, near the top: the product and **affected versions**, the **fixed versions**, a **workaround** if patching must wait, the impact in one sentence, the CVE ID, whether exploitation is known, and credit to the finder. Technical depth can follow, but a reader who stops after five lines should know whether they are affected and what to do.

```
Subject: [Security] Unauthenticated file read in AcmeFiles 4.2.0-4.2.6

Product / versions: AcmeFiles server 4.2.0 to 4.2.6 (4.1.x not affected;
                    tested on 4.2.6, Ubuntu 24.04, default config)
Summary:  An unauthenticated request to /api/preview can read any file the
          service account can read, including the config file holding the
          database password.
How found: code review of the preview handler while testing an integration.
Reproduce: attached script check_preview.py reads only /etc/hostname and
          prints it; please run it against a test instance.
Suggested fix: resolve the path and reject it unless it stays inside the
          preview directory (patch sketch attached).
Timeline: I plan to publish 90 days from today (11 Feb 2027), earlier if
          a fix ships and you agree. Happy to adjust if users are at risk.
Contact:  PGP key fingerprint ...   Credit as: R. Osei
```
*An illustrative vendor report following CERT/CC's checklist. The reproduction reads a harmless file, enough to prove the bug without shipping a weapon in an email that may be forwarded. PGP (Pretty Good Privacy) is the usual email encryption for such reports.*

**Quiz:** A researcher's first email to a vendor says: "Your product has a critical RCE. Contact me for details." What is the main problem?
A. It is too long
B. RCE must always be disclosed publicly first
C. Vendors do not accept email
D. It gives the vendor nothing to triage: no version, no reproduction, no impact scenario, no timeline, so it is likely to be delayed or dismissed

*Answer:* D. It gives the vendor nothing to triage: no version, no reproduction, no impact scenario, no timeline, so it is likely to be delayed or dismissed. CERT/CC's checklist (versions, how found, reproduction, fix idea, impact, time constraints) exists because thin reports stall. RCE is remote code execution; saying so without evidence invites doubt.

**Quiz:** Under Project Zero's Full 90 policy, a vendor patches on day 47. When are the details published?
A. Day 47
B. Day 90
C. Day 77, after 30 days of patch uptake
D. Never, because it is fixed

*Answer:* B. Day 90. Full X discloses X days after the report regardless of when the fix lands; the policy page's own example is a day-47 patch disclosed on day 90. Earlier only if the vendor asks, or if the bug is exploited in the wild or already public.

**Predict:** Rewrite exercise. A public advisory begins with three paragraphs on the history of the affected protocol, and only in paragraph four says which versions are affected. Rewrite the first five lines.

*Answer:* For example:

"AcmeFiles server 4.2.0 to 4.2.6 lets an unauthenticated attacker read files on the server, including stored credentials (CVE-2026-XXXXX, CVSS-B 4.0 vector below). Fixed in 4.2.7, released 11 February 2027. If you cannot upgrade now, block /api/preview at your proxy. We are not aware of exploitation. Thanks to R. Osei for reporting it."

Affected versions, impact, fixed version, workaround, exploitation status and credit come first; the background can follow for those who want it.

**Practise this course legally.** Writing improves only with practice on real findings you were allowed to make.

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): after each lab, write a full finding (title, impact, evidence, fix) as if for a client.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): run it locally, then write a two-page report with an executive summary and three findings.
- [TryHackMe](https://tryhackme.com/) and [Hack The Box](https://www.hackthebox.com/): many free rooms; write an exam-style report for one machine, then a client-style version of the same finding and compare them.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon's free practice; write a short incident update for one challenge as if it were happening to you.

Test only systems you own or have written permission to test. For every piece of writing, ask a friend outside security to read your executive summary and tell you what they would do next; if they cannot, rewrite it.

> **key:** Disclosure writing is for action: give the vendor everything needed to reproduce and fix, give the public what they need to know if they are affected and what to do, and state your timeline at the start.

## Sources

- [US House Oversight Committee: The Equifax Data Breach, majority staff report (Dec 2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [Cyber Safety Review Board: Review of the Summer 2023 Microsoft Exchange Online Intrusion (Mar 2024)](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [Penetration Testing Execution Standard (community copy): Reporting](https://pentest-standard.readthedocs.io/en/latest/reporting.html)
- [Digital.gov plain language guide: Writing for understanding](https://digital.gov/guides/plain-language/writing)
- [Digital.gov plain language guide: Principles of plain language](https://digital.gov/guides/plain-language/principles)
- [FIRST: CVSS v4.0 Specification Document](https://www.first.org/cvss/v4.0/specification-document)
- [NVD: CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638)
- [NIST IR 8286 Rev. 1 (2025): Integrating Cybersecurity and Enterprise Risk Management](https://csrc.nist.gov/pubs/ir/8286/r1/final)
- [Sherman Kent: Words of Estimative Probability (CIA)](https://www.cia.gov/resources/csi/static/Words-of-Estimative-Probability.pdf)
- [Google SRE book: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google eng-practices: How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)
- [Conventional Comments](https://conventionalcomments.org/)
- [17 CFR 229.106 (Regulation S-K Item 106), Cornell LII](https://www.law.cornell.edu/cfr/text/17/229.106)
- [CERT Guide to CVD: Providing useful information in a vulnerability report](https://certcc.github.io/CERT-Guide-to-CVD/howto/initiation/useful_reports/)
- [CERT Guide to CVD: Public awareness and disclosure decisions](https://certcc.github.io/CERT-Guide-to-CVD/topics/phases/public_awareness/)
- [Project Zero: Vulnerability Disclosure Policy](https://projectzero.google/vulnerability-disclosure-policy.html)
- [Project Zero: Policy and Disclosure, 2026 Edition](https://projectzero.google/2026/11/disclosure-policy.html)
- [Project Zero: Policy and Disclosure, 2025 Edition (Reporting Transparency)](https://projectzero.google/2025/07/reporting-transparency.html)
- [Project Zero issue 1139: Cloudflare Reverse Proxies are Dumping Uninitialized Memory](https://project-zero.issues.chromium.org/issues/42450151)
- [Cloudflare: Incident report on memory leak caused by Cloudflare parser bug](https://blog.cloudflare.com/incident-report-on-memory-leak-caused-by-cloudflare-parser-bug/)
- [RFC 9116: A File Format to Aid in Security Vulnerability Disclosure](https://www.rfc-editor.org/rfc/rfc9116)
- [Apache Struts security bulletin S2-045](https://cwiki.apache.org/confluence/display/WW/S2-045)
