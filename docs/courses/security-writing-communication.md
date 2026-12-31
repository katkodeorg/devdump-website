# Writing and influence for security work

Write findings, reports, executive summaries, risk memos, incident updates, review comments, board briefings and disclosures that people read and act on. Cases: Equifax, Storm-0558 and Project Zero.

Security · Core · 13 lessons · about 145 minutes · https://devdump.katkode.com/courses/security-writing-communication

Why it matters: 'Writing and influence' appears in 79% of postings (jobs.md 5c), the single most common non-technical requirement; OSCP/OSCP+ and GIAC practical exams are graded on the report. No existing course teaches it beyond a reporting lesson.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md)

## What you will learn

- Write a finding whose title, impact, evidence and fix let an owner act without asking you a question
- State severity with its scale, environment adjustments and confidence, and use CVSS nomenclature correctly
- Write executive summaries, risk memos and exceptions that end in a decision by a named risk owner
- Write incident updates that separate confirmed facts, calibrated judgements and unknowns, and that correct errors
- Write review comments and fix requests that get security changes shipped without formal authority
- Brief a board with business risks, measures of control and clear asks; write vendor reports and advisories

## Lesson 1: Writing is a security control: Equifax's patch email

Most security work ends in writing. A tester's finding, an analyst's escalation, an engineer's review comment: each one matters only if a reader understands it and does something. When the words fail, the control fails, even if the technical work was perfect.

Here is a tiny example. Two messages report the same bug:

1. "FYI, there is a critical Struts vulnerability, please patch as appropriate."
2. "Priya: the dispute portal runs Struts 2.3.31, which attackers are exploiting now. Please patch it by Thursday 17:00; reply here when done or if you are blocked."

The first message informs everyone and obliges no one. The second message names a reader, a system, a reason, an action, a deadline and a way to report back.

That gap is not hypothetical. In March 2017 the Apache Struts project disclosed CVE-2017-5638, a flaw in a widely used Java web framework (recall the Equifax case from security-basics). The US House Committee on Oversight and Government Reform investigated the Equifax breach that followed. The committee published its majority staff report in December 2018. The report describes how the warning travelled inside Equifax:

- 7 March: Struts discloses the flaw and releases the patch.
- 8 March: US-CERT (the US Computer Emergency Readiness Team, the government's alerting centre) emails Equifax.
- 9 March: Equifax's GTVM team (Global Threat and Vulnerability Management) forwards the alert to a mailing list. The email asks anyone running Struts to patch within 48 hours. The report counts 430 recipients.
- 10 March: first evidence of attackers exploiting the flaw on Equifax servers, one day after the email.
- 15 March: a scan finds no vulnerable internet-facing system.
- 13 May: attackers break in through the unpatched dispute portal and stay for 76 days.

**Animation: How the Struts warning travelled inside Equifax (2017)**
1. 8 March: US-CERT alerts Equifax's vulnerability team. The information is correct and arrives a day after disclosure.
2. 9 March: GTVM emails a list of about 430 people. It tells whoever is responsible for Struts installations to patch within 48 hours, without naming anyone.
3. The policy named roles (business, system and application owner) but, witnesses testified, nobody was officially designated for them. No one on the list was clearly obliged to act.
4. 15 March: a scan of external systems finds nothing, so the silence looks like success. Struts had been spotted in ACIS in January 2017, but nobody documented or tracked it.
5. 13 May: attackers exploit the unpatched portal. The report finds no redundancy: no follow-up message checked that the right person had acted.

Equifax fired Graeme Payne, a senior vice president whose area included ACIS (the Automated Consumer Interview System, the dispute portal). Human resources told Payne the reason: they had failed to forward an email. The committee report records Payne's answer. They were one of 430 recipients, copied for information, and not a system or application owner under the policy. The former CEO, Richard Smith, told Congress the cause was "human error". Payne called that explanation "a gross simplification".

The writing lesson is not about who was to blame. A broadcast to 430 people is a message with no addressee. Security writing works when it answers four questions for one specific reader:

- **Who** must act?
- **What** exactly must they do?
- **By when** must they do it?
- **How** will they tell you it is done?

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
*An illustrative rewrite, not a real Equifax message. We invented the names. The fixed Struts versions come from the Apache S2-045 bulletin. The message names owners, a deadline, three replies, a follow-up and a check. CIO is the chief information officer, the executive in charge of IT.*

> **key:** A security message is a control with a single point of failure: the reader. Write the message to one accountable person. Say what to do and by when, and say what happens if they do not answer.

**Quiz:** Under Equifax's 2016 patch policy, why was a 430-person email a weak control, even though its content was correct?
A. The email went out too late to matter
B. Nobody was officially the designated owner, so no recipient had a clear duty to act, and nothing checked for a reply
C. US-CERT alerts are not trustworthy enough to act on
D. Emails cannot contain patch instructions

*Answer:* B. Nobody was officially the designated owner, so no recipient had a clear duty to act, and nothing checked for a reply. The alert went out two days after disclosure, well before the May intrusion. The failure was ownership and follow-up. Roles existed on paper, but nobody was designated for them. The report found no redundancy to confirm that the right person had acted.

**Predict:** Rewrite exercise. Take this broadcast and rewrite it for one accountable reader: "All teams: a critical OpenSSL issue was announced today. Please update as appropriate." What must your version contain?

*Answer:* A strong rewrite names:

- **The reader**: the owner of the specific systems, by name or team. Find them in your asset inventory, not in a mailing list.
- **What and where**: which hosts run the affected version, and how you know (scan date, package inventory).
- **Why now**: the impact in one sentence, and whether there is known exploitation.
- **The action**: the fixed version or the mitigation.
- **The deadline** and the **reply you want** ("done" with version, "blocked" with reason, or "not affected").
- **Follow-up**: when you will check, how you will verify, and who you escalate to if there is no answer.

## Lesson 2: Plain, direct and first: sentences a busy reader acts on

**Plain language** means writing that your reader can understand and use the first time they read it. The US government's plain language guidance states the first rule as: write for your audience. Digital.gov, the General Services Administration's site for digital teams, now keeps that guidance. The rule does not mean leaving out depth. A detection engineer and a chief financial officer need different words for the same fact.

Here is a tiny example, with the same fact twice:

- "It was observed that various systems may potentially be affected and it is recommended that appropriate patches be applied as needed."
- "Two internet-facing servers run a Struts version that attackers are exploiting now. The ACIS team should patch both by Friday."

The second version is shorter, but length is not the point. The second version says what, where, how bad, who and when.

Four habits from the guidance do most of the work:

- **Active voice.** The guidance gives its own example: not "It must be done," but "You must do it." Passive voice ("patches should be applied") hides who acts. In security writing, who acts is the most important fact.
- **Present tense** where you can. "the server accepts the old password" is stronger than "it was found that the server would accept".
- **No hidden verbs.** A hidden verb is a verb turned into a noun: "perform an analysis of" instead of "analyse", "make a recommendation" instead of "recommend".
- **Organise for the reader.** Summarise long documents at the start, and use lists and tables. Many teams call this **BLUF** (bottom line up front): the conclusion and the ask come first, and the reasoning comes after.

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
*A rough checker, run for real (Python 3). It flags a few vague words and a simple pattern: 'to be' plus a word ending in -ed. It is only a heuristic. It misses irregular passives such as 'was found', and it can flag harmless phrases. Use it to start a revision, not to grade one.*

```
21 words | vague: ['may', 'potentially', 'various', 'appropriate', 'as needed'] | passive: ['was observed', 'be affected', 'is recommended', 'be applied']
20 words | vague: [] | passive: []
```
*Real output. The two sentences have almost the same length, but the first one names no system, no actor and no deadline.*

**Animation: Same fact, two drafts: what the checker counts**
1. The vague draft: 21 words, five hedges and four passive phrases. A reader cannot tell what is affected or who should act.
2. The rewrite: 20 words, no hedges, no passives, and it carries four facts the reader needs (systems, threat, owner, deadline). Length barely changed; content did.

> **warn:** Hedging means adding words such as "may" or "potentially" to soften a claim. Hedging is not the same as honesty. "May potentially" hides uncertainty instead of stating it. If you are unsure, say what you know, what you do not know, and how sure you are. The incident lesson later in this course gives you the words. If you are sure, do not hedge to sound modest.

Two more habits matter in security writing specifically:

- **Define or drop jargon.** "SSRF to IMDS" (server-side request forgery against the cloud instance metadata service) means something to a cloud security engineer. The same phrase means nothing to a product manager. For mixed audiences, write the effect and put the term in brackets. For example: "the server can be tricked into fetching its own cloud credentials".
- **One idea per sentence, and numbers instead of adjectives.** "Many hosts" invites argument. "17 of 52 hosts" invites action. "Critical" is a label. "lets anyone on the internet read every customer's address" is a reason.

**Quiz:** Which sentence follows the plain language guidance best for a message to a service owner?
A. Your login service accepts expired session tokens; please deploy the fix in pull request 812 by Wednesday.
B. It is recommended that remediation of the identified issue be performed in a timely manner.
C. Remediation should be considered by the relevant stakeholders.
D. A potential weakness may exist in some authentication components.

*Answer:* A. Your login service accepts expired session tokens; please deploy the fix in pull request 812 by Wednesday.. The right sentence is active and in the present tense. It names the system, the defect, the action and the deadline. The other options use passive voice and hidden verbs ('remediation be performed'), and they leave out who and when.

**Quiz:** Why is passive voice especially harmful in a security recommendation?
A. It is grammatically wrong
B. It makes sentences too short
C. It hides who must act, and ownership usually decides whether a fix happens
D. Executives do not understand passive voice

*Answer:* C. It hides who must act, and ownership usually decides whether a fix happens. Plain language guidance notes that passive voice hides who handles what. In remediation, an action with no named actor is the Equifax failure on a small scale.

**Predict:** Rewrite exercise. "Following the completion of the assessment, it was determined that there is a lack of enforcement of multi-factor authentication on a number of administrative accounts, which could potentially result in compromise." Rewrite it in two sentences.

*Answer:* One good version:

"12 of 40 administrator accounts in the identity provider can sign in with a password alone. A phished or reused password for any of them gives full admin access; the IAM (identity and access management) team should require MFA for the admin group by 30 November."

What changed:

- A number replaced "a number of".
- "lack of enforcement" became the verb phrase "can sign in with a password alone".
- A concrete consequence replaced the vague "could potentially result in compromise".
- The rewrite adds an owner and a date.

MFA (multi-factor authentication) needs no expansion for this audience. For a board, it would.

## Lesson 3: Writing a finding: title, impact, evidence, fix

A **finding** is one documented security problem: what is wrong, why it matters, how you know, and how to fix it. You met its fields in pentest-methodology-recon ("Reporting: from finding to fix, and the retest"). This lesson is about writing each field well. A different person reads each field, for a different decision.

Here is a tiny example. A weak finding title: "XSS vulnerability". A strong one: "Stored XSS in support-ticket subject runs in agents' sessions".

XSS (cross-site scripting, recalled from web-security-model) means that script supplied by one party runs in another user's page. A triager is the person who sorts and routes new findings. The strong title tells a triager what kind of bug it is, where it lives and who it hurts. The triager learns all three before they open the finding.

**The title** is the line that people read most. It appears in ticket lists, dashboards and the executive summary table. A reliable shape is *weakness + location + consequence*: "Missing ownership check on /api/invoices/{id} exposes all customers' invoices". Avoid tool names ("Burp found..."), CVE numbers alone, and words like "issue" or "problem".

**The impact** answers "so what?" for this client, not for the internet in general. Write the impact as a scenario:

- who the attacker is (anyone on the internet, a logged-in customer, an employee)
- what they do
- what the organisation loses

NIST's guidance on risk registers (NIST IR 8286 Rev. 1) suggests the same cause-and-effect shape for risk descriptions: if this event happens, then this harm follows. Name data and numbers. "any customer can read any other customer's invoices (about 48,000 accounts)" is better than "data exposure".

**The evidence** convinces a sceptical engineer that the finding is real. The evidence also lets them reproduce the check. Give the exact request or configuration, the observed response, the time (UTC) and the account you used. Redact secrets and personal data in the report itself:

- Show the first and last characters of a token.
- Blur names.
- Never paste a full session cookie.

Evidence is not a story of your afternoon. Keep only what proves the claim.

**The fix** must be specific enough to act on. Order the fix by urgency:

1. Contain: what to do today.
2. Correct: what to change in code or configuration.
3. Prevent: what would stop the whole class of bug.

"Implement input validation" is not a fix. "Encode the subject field with the template engine's HTML escaping on output; add a strict Content Security Policy as a second layer" is a fix. Every finding also needs an **owner** and a **due date**. Without them, the finding will sit in a report forever.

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
*An illustrative finding (invented system and people). The evidence proves the bug with a harmless marker, not a working attack. The harmless marker keeps the report safe to circulate.*

> **warn:** Do not paste working attack strings into client reports "for reproduction". The client needs to confirm the defect and the fix, and a harmless marker or a version check does that. Exam reports are different. OSCP+ (OffSec Certified Professional Plus) is a hands-on penetration testing certification. Its exam guide requires every step, command and console output, so that a technically competent reader can replicate the attack. Know which audience you are writing for.

**Quiz:** Which finding title is most useful in a ticket list read by an engineering manager?
A. Critical vulnerability found during testing
B. Burp Suite scanner result #44
C. CVE-style issue in API
D. Missing ownership check on /api/invoices/{id} exposes all customers' invoices

*Answer:* D. Missing ownership check on /api/invoices/{id} exposes all customers' invoices. The correct title names the weakness, the location and the consequence. The manager can route it and judge urgency without opening it. The other titles say nothing about what or where.

**Quiz:** A finding's fix says "Implement proper input validation." What is the main problem?
A. It is too long
B. It is not specific: it does not say what to change, where, or how the change stops this bug (and validation alone may be the wrong control)
C. Findings should never include fixes
D. It should name a vendor product

*Answer:* B. It is not specific: it does not say what to change, where, or how the change stops this bug (and validation alone may be the wrong control). A useful fix names the exact change and the reason it works. For XSS, that change is context-aware output encoding. CSP (Content Security Policy) adds defence in depth, a second layer of protection. 'Input validation' is vague, and it is often not the right fix for an output-encoding bug.

**Predict:** Rewrite exercise. Here is a draft finding:

"Title: Weak passwords. Impact: Attackers could compromise accounts. Evidence: we cracked some. Fix: enforce a strong password policy."

Rewrite the title and impact, and say what evidence you would include.

*Answer:* Title: "Domain password hashes crack offline; 312 of 2,100 cracked in 4 hours, including 3 admins". Use your own test numbers and method.

Impact: "Anyone with the password hash database (for example, from one compromised server) can recover many passwords, including three domain admins: control of every computer in the Active Directory domain."

Evidence: say how you got the hashes under the rules of engagement. Give tool, wordlist type, counts by account type and cracking time. Add redacted examples (first and last letters only), and never cleartext.

Fix: a breached-password deny-list, longer minimums, MFA for admins, and resets for cracked accounts.

## Lesson 4: Severity you can defend: scores, context and confidence

Every finding carries a **severity**: a rating of how bad the problem is. Most arguments with readers start at the severity. Readers will negotiate down a severity that you cannot explain. A severity that you can explain gets fixed. Three things make a severity defensible:

- Say which scale you used.
- Adjust for this environment.
- Say how sure you are.

Here is a tiny example. NVD (the US National Vulnerability Database) lists the Struts flaw CVE-2017-5638 at **9.8 Critical** under CVSS version 3.1. Under the older CVSS version 2, NVD lists the same flaw at **10.0**. Same bug, two numbers. A report that says only "CVSS 10" is ambiguous before anyone reads further.

CVSS (Common Vulnerability Scoring System) has metric groups that you met in security-basics. FIRST (the Forum of Incident Response and Security Teams) maintains CVSS. The version 4.0 specification is explicit about writing:

- **Base** metrics describe the vulnerability's intrinsic characteristics and assume "the reasonable worst-case impact across different deployed environments".
- **Threat** metrics adjust for things like proof-of-concept code or active exploitation. **Environmental** metrics adjust for your mitigations and for how critical the system is.
- Threat and Environmental values are the consumer's job. Vendors and NVD "typically provide only the Base Scores".
- Label every score with what produced it: **CVSS-B** (base only), **CVSS-BT**, **CVSS-BE** or **CVSS-BTE**. The specification says this nomenclature "should be used wherever a numerical CVSS value is displayed or communicated".

**Animation: From a public base score to your priority**
1. The vendor or NVD publishes a base score: the reasonable worst case anywhere. For CVE-2017-5638 NVD gives 9.8 under CVSS 3.1.
2. Threat information comes next: is there public exploit code, is it exploited now? For Struts in March 2017, yes on both, which pushes urgency up.
3. Your environment: is the component reachable from the internet, what data sits behind it, what mitigations exist? An internal lab copy and the public dispute portal deserve different priorities.
4. Confidence is separate from severity: did you confirm the flaw, or only match a version number? Say which. A critical but unconfirmed finding asks for a quick check first.
5. The finding states all of it in one line: scale and label, the adjustments and why, and the confidence. A reader can now disagree with a specific input instead of with you.

**Confidence** tells the reader how you know. Three levels cover most findings:

- **Confirmed**: you observed the effect (the server returned another user's record).
- **Likely**: strong indirect evidence (the version appears on the affected list and the vulnerable feature is on), but you did not trigger the flaw.
- **Possible**: a weak signal (a banner says an old version, but vendors often backport fixes without changing banners). To backport a fix is to apply a fix from a newer version to an older version.

Many teams also agree on a severity scale at the kickoff, for example Critical, High, Medium, Low with written definitions. These teams use CVSS only as an input. Either approach is fine if the report states which one it uses and applies it consistently. Severity inflation (calling everything critical) teaches readers to ignore your labels.

```
Severity: Critical
  Scale:      CVSS-BT 4.0 vector in Appendix B, adjusted per client scale
  Why:        unauthenticated, internet-facing, exploitation seen in the
              wild (CISA KEV), server holds customer dispute files
  Lowered by: nothing found; no WAF rule matched the test request
Confidence: Likely - installed build is in the vendor's affected list;
            vulnerable path reachable; no exploit attempted (ROE 5.2)
```
*An illustrative severity block. KEV is CISA's Known Exploited Vulnerabilities catalogue. ROE are the rules of engagement. WAF is a web application firewall. Each line gives the reader something specific to check or dispute.*

**Quiz:** A report says only: "Severity: 9.8". What is the most important thing missing?
A. Which scale and version produced it (for example CVSS 3.1 base), and whether anyone adjusted it for this environment
B. Nothing; 9.8 is clear
C. The colour of the severity badge
D. The name of the tester

*Answer:* A. Which scale and version produced it (for example CVSS 3.1 base), and whether anyone adjusted it for this environment. The CVSS 4.0 specification asks for its nomenclature (CVSS-B, BT, BE, BTE) wherever a number appears. The same bug scores differently by version, and by which metric groups the scorer used.

**Quiz:** You see an old version banner on a Linux server, but you did not test the flaw. The vendor has a record of backporting fixes. How should the finding read?
A. Critical, Confirmed
B. Omit it entirely
C. Severity per the scale, Confidence: Possible, with a safe check the owner can run (package changelog or vendor advisory) to confirm or close it
D. Mark it fixed

*Answer:* C. Severity per the scale, Confidence: Possible, with a safe check the owner can run (package changelog or vendor advisory) to confirm or close it. A banner is weak evidence when the vendor backports fixes. State the low confidence and the check that would settle the question. Stating both is honest and saves the owner time.

**Predict:** Rewrite exercise. "SEVERITY: CRITICAL!!! This is extremely dangerous and must be fixed immediately." Rewrite the severity line so that a sceptical engineer would accept it.

*Answer:* For example: "Severity: High on the client scale (CVSS 3.1 base score 8.1, vector in Appendix B). Kept at High rather than lowered because the endpoint is internet-facing and holds payment data; not Critical because exploitation needs a valid customer account. Confidence: Confirmed (test account cust-test-03, 2026-11-10 14:22 UTC)."

The rewrite replaces capitals and adjectives with:

- a scale and a vector
- the reasons for adjusting it
- the reason it is not higher
- the evidence behind the confidence

## Lesson 5: Whole reports: pentest and audit, read by different people

A report is a set of documents bound together for different readers. PTES (the Penetration Testing Execution Standard) splits a test report into two parts. You met PTES in pentest-methodology-recon.

- An **executive summary**, for people who own risk and budget.
- A **technical report**, for people who fix things.

An **audit report** is an internal or external check of controls against a policy or standard. An audit report has the same split, with one extra job: it records management's committed actions and dates.

Here is a tiny example: one report, three readers. The CIO reads two pages and decides funding. The application team reads only their five findings. Next year's auditor reads the appendix to see what management promised and whether it happened.

**Animation: One report, three readers, three parts**
1. The report has three layers: summary, findings, and appendices (method, scope, activity log, raw evidence).
2. Executives read the summary: overall posture, top risks in business terms, the decisions and money needed. They rarely open a finding.
3. Engineers jump straight to their own findings. Each finding must stand alone: no 'as described above'.
4. Auditors and retesters use the appendices: what was in scope, what was tested, what management committed to and by when.

Order matters. Sort findings by severity. Then group related findings under the **systemic** cause that PTES describes (recall: "lacking effective patch management" versus "MS08-067 missing on one host"). Three missing-patch findings on three servers are one systemic finding with three instances. Written that way, the finding shows the reader a process to fix, not three chores.

A helpful shape for a systemic or audit finding has four parts:

- **Condition**: what you found ("12 of 40 internet-facing hosts were more than 90 days behind on critical patches").
- **Criteria**: what it should be, and where that rule comes from (the patch policy, a standard clause).
- **Cause**: why the gap exists ("no host has an assigned owner; patching relies on an email list").
- **Effect**: what it risks or has cost.

Cause is the part that most reports skip. Cause is also the part that decides whether the fix lasts.

**Case: Equifax's 2015 patch audit.** The House report reproduces an internal Equifax audit from 2015. The audit had eight findings, each paired with a management action and a completion date. Among them:

- Equifax did not patch vulnerabilities and systems in a timely manner.
- There was no comprehensive IT asset inventory (action due 30 June 2017).
- Patching ran on an "honor system". There was no exception tracker to escalate critical vulnerabilities that missed their deadline.

The report says Equifax did not remediate many of these findings before the 2017 breach. In August 2017, a security employee listed six concerns about the ACIS environment. The 2015 audit had already identified three of those concerns.

The audit was well written in one sense: clear conditions, actions and dates. What the audit lacked was a mechanism to make a missed date visible to someone who would act. A report's job does not end at delivery. Its findings must go into a tracker with owners, and overdue items must surface.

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
*An illustrative outline that follows the two audiences of PTES. Section 2 includes limits: what you could not test is part of the truth of the report.*

> **tip:** State your limits. For example: "We did not test the mobile app; the payment API was out of scope; two days of testing were lost to VPN problems". A statement like this protects the reader from reading "no findings" as "no problems".

**Quiz:** Three findings say "Server A missing patch", "Server B missing patch", "Server C missing patch". What is the better way to write them?
A. Delete two of them as duplicates
B. Move them to the appendix
C. Raise all three to Critical so they get attention
D. One systemic finding about the patch process (condition, criteria, cause, effect) with the three servers as instances

*Answer:* D. One systemic finding about the patch process (condition, criteria, cause, effect) with the three servers as instances. PTES separates systemic issues from symptomatic issues. Grouping shows the cause (for example, no owner per host). Fixing the cause prevents the next ten instances.

**Quiz:** What does the Equifax 2015 audit case show about audit writing?
A. Audits should not include dates
B. Clear findings with management actions and dates are not enough on their own: something must track them and escalate missed dates
C. Audits are only for compliance and have no security value
D. The audit missed the patching problem

*Answer:* B. Clear findings with management actions and dates are not enough on their own: something must track them and escalate missed dates. The audit named the patching and inventory problems, with actions and dates. Equifax had not completed many of those actions by the 2017 breach. The weak link was follow-through, and a report must plan for follow-through.

**Predict:** Rewrite exercise. A report's "Scope" section reads: "Testing was performed on the in-scope systems." Rewrite the section so that the reader cannot misunderstand what the test covered.

*Answer:* For example: "Scope: the customer web app (app.example.com) and its public API (api.example.com/v2). We tested from 3 to 14 November 2026 from 198.51.100.40, grey box (with partial knowledge of the system), with two customer test accounts. Out of scope: the mobile apps, the payment provider's hosted pages, internal networks and social engineering. Limits: no source code access. The admin console was unavailable on 6 and 7 November, so admin functions received about one day of testing."

Now a reader knows what "no critical findings" covers, and what it does not.

## Lesson 6: Executive summaries: one page for the person who decides

An **executive summary** is the part of a report for the person who decides. That person can be a CIO (chief information officer), a product head or a risk committee. They read the summary in a few minutes and may never read anything else. So the summary must stand alone.

Tiny example. Weak opening: "Between 3 and 14 November the team performed a grey-box assessment using industry-standard tools and methodologies." Strong opening: "An attacker with a free customer account can read every other customer's invoices. We recommend fixing this before the 1 December launch; it is a two-day change."

The weak opening describes your work. The strong opening gives the decision-maker what they need first.

Use this dependable order for one page:

1. **The answer**: the overall posture in one or two sentences, in business terms.
2. **What matters most**: the top two or three risks. State each risk as a consequence for the business ("customer invoices exposed", "payroll can be changed"), not as a bug class.
3. **What we recommend and what it costs**: actions, rough effort, and who must decide.
4. **Trend or comparison**, if there is a baseline (last year's test, the previous quarter).
5. **What the test did not cover**, in one line.

Leave out tool names, CVE numbers, payloads and anything the reader cannot act on. Keep the numbers: counts by severity, how many issues the team fixed during the test, and how many customers the issues expose.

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
*Illustrative, with invented numbers. The 'after' version gives a verdict, the top consequence and the cost of the fix. It also gives a trend, and a decision with an owner, options and a date.*

> **warn:** Do not soften the verdict to keep a client happy. Do not dramatise the verdict to get attention, either. Both mistakes destroy the main asset of the summary: the reader can believe it exactly as written. If the news is good, say so plainly. A calibrated "the defences held" is as useful as a warning.

**Quiz:** Which sentence belongs in an executive summary?
A. An attacker on the internet can take control of the main firewall; the vendor fix takes about an hour to apply, so apply it today.
B. We used Nmap 7.95 and Burp Suite to enumerate the attack surface.
C. We observed CVE-2024-3400 on the edge firewall.
D. The team worked hard over two weeks.

*Answer:* A. An attacker on the internet can take control of the main firewall; the vendor fix takes about an hour to apply, so apply it today.. The first sentence states the consequence in business terms, the cost of the fix and the urgency. Tool names, bare CVE numbers and statements about effort belong elsewhere or nowhere.

**Quiz:** A summary lists 23 findings by severity and stops. What does the summary miss most?
A. A longer methodology section
B. Screenshots
C. A verdict and an ask: what the numbers mean for the current decision, and what the reader must decide, by when
D. The CVSS vectors

*Answer:* C. A verdict and an ask: what the numbers mean for the current decision, and what the reader must decide, by when. Counts without a conclusion leave the analysis to the decision-maker. The summary must answer their question and state the decision needed.

**Predict:** Rewrite exercise. "Overall the security posture is moderate with some areas for improvement. Several high-risk issues were found which should be addressed." Rewrite this text as the short opening of a summary. The reader is a CIO who is deciding next quarter's budget.

*Answer:* For example: "Our internet-facing systems are well patched, but three ways in remain. Each one would give an attacker access to customer data. The teams can fix two of them this month at no cost. The third (moving 40 admin accounts to phishing-resistant MFA) needs about 30 security keys and a week of help-desk time. We ask you to fund it in Q1."

The rewrite replaces "moderate" with a specific picture and ties risks to consequences. It separates free fixes from fixes that need money. It also makes a concrete budget ask.

## Lesson 7: Risk memos and exceptions: making someone own the decision

Teams do not fix every finding on time. Sometimes the fix is expensive or risky, or a vendor blocks it. That is allowed. But it must be a **decision**: someone with the authority makes it, writes it down and returns to it later. Two documents carry the decision:

- A **risk memo**: a short document that explains a risk and asks a named person to choose a response.
- A **security exception** (also called a risk acceptance or waiver): a time-limited record that a specific system may stay out of policy. It lists compensating controls (other measures that reduce the risk in the meantime) and an expiry date.

Tiny example. "We can't patch the dispute portal until the vendor certifies Java 17" is a reason. Here is a decision: "The VP of Consumer Apps accepts the residual risk until 30 March. A web application firewall rule and daily log review are in place. The exception expires and comes back to them on that date."

Recall from threat-modeling-principles that each risk ends with a response: mitigate, eliminate (avoid), transfer or accept. NIST IR 8286 Rev. 1 (*Integrating Cybersecurity and Enterprise Risk Management*, December 2025, replacing the 2020 edition) gives the vocabulary that makes the memo effective with management:

- **Risk appetite**: the broad amount of risk an organisation is willing to accept in pursuit of its mission. Senior leadership sets it.
- **Risk tolerance**: the acceptable variation around the risk appetite, usually set per programme or system.
- **Accept**: keep a risk that is within tolerance; "no additional risk response action is needed except for monitoring".
- **Risk owner**: "the designated party responsible and accountable" for the risk. The risk owner is a person or role, not "IT".

The security team advises. The risk owner decides. Your memo should make the decision easy to make and impossible to make by accident.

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
*An illustrative memo (invented numbers). The risk uses the cause-and-effect form of NIST IR 8286 Rev. 1: 'if this happens, then that follows'. The options have costs, and the decision line has a signature and an expiry.*

Exceptions decay when nobody reviews them. Equifax's 2015 audit named exactly this gap. The audit found an "honor system" for patching. It also found no patching exception tracker to escalate critical vulnerabilities that missed their deadline.

A tracker can be a simple list. Four columns matter: **risk owner**, **compensating control**, **expiry** and **status**. A script checks them automatically. The script below flags exceptions that need a person's attention.

**Animation: Checking an exception register (real run, Python 3)**
1. Four exceptions, each with an owner, a compensating control and an expiry date. Today is fixed at 13 November 2026 so the output is reproducible.
2. EX-12 expired on 30 September: 44 days ago. An expired exception is a system out of policy with nobody's decision behind it.
3. EX-15 has no named risk owner and no compensating control. It is not an exception, just an unfixed problem with paperwork.
4. EX-19 expires in 32 days: time to ask the owner to renew with fresh reasons, or fix. EX-21 is fine.

> **key:** An exception is a decision with a name, a reason, compensating controls and an end date. Without all four, it is only an unfixed vulnerability that someone has stopped looking at.

**Quiz:** Who should sign a risk acceptance for an unpatched customer-facing system?
A. The security engineer who found it
B. Whoever is on call that week
C. Nobody; acceptances should be verbal
D. The designated risk owner, who is accountable for the business outcome and has authority to accept it

*Answer:* D. The designated risk owner, who is accountable for the business outcome and has authority to accept it. NIST IR 8286 defines the risk owner as the party responsible and accountable. Security advises and records. The owner decides. A security engineer who accepts business risk decides something they do not own.

**Quiz:** Why should every exception have an expiry date?
A. So that it is automatically deleted
B. Because the conditions behind it (no fix, compensating controls, threat level) change, so the decision must go back to the owner to make again
C. Expiry dates are only required by PCI DSS
D. To make the register shorter

*Answer:* B. Because the conditions behind it (no fix, compensating controls, threat level) change, so the decision must go back to the owner to make again. Threats and fixes change. An expiry forces a fresh decision with current facts. Equifax's 'honor system' lacked exactly this.

**Predict:** Rewrite exercise. An engineer writes in a ticket: "Can't patch this, it'll break stuff. Closing as won't fix." Rewrite it as a short exception request.

*Answer:* For example: "Exception request for billing-api-02 (CVE-2026-XXXX, High). The vendor patch breaks the invoice export (test run 12 Nov, ticket OPS-881). The vendor promises a fixed build by 15 January. Compensating controls: only the internal load balancer can reach the service, and we added an alert on requests to the affected endpoint. Requested expiry: 31 January 2027. Risk owner for approval: Head of Billing. If the vendor build is late, we will take the export offline instead."

The rewrite turns a closure into a decision request. It says what, why, what reduces the risk in the meantime, until when, and who decides.

## Lesson 8: Incident updates when you do not know yet

During an incident, people need information before anyone has the answers. Executives must decide whether to notify customers. Engineers must know what to change. Support must know what to say. The writer must be useful without claiming more than anyone knows.

Tiny example. Hour two of an incident:

- Bad: "We have identified the root cause and the situation is under control." (Is it? If the claim proves false, readers doubt every later update.)
- Better: "Confirmed: an attacker used one stolen VPN account at 02:14 UTC. Not yet known: whether they reached the customer database; we expect to know by 16:00. Doing now: account disabled, VPN logs being reviewed. Next update: 14:00 UTC, or sooner if this changes."

The better update has four parts, and they work for every audience:

1. **Confirmed**.
2. **Not yet known** (and when you expect to know).
3. **What we are doing**.
4. **When the next update comes**.

The fixed next-update time matters more than it looks. It stops people from interrupting the responders to ask for news.

Google's book *Site Reliability Engineering* describes incident roles. One role is a communications lead, "the public face of the incident response task force". The duties of this lead include periodic updates to the team and stakeholders. The book also asks the incident commander to keep a **living incident document**, with the most important information at the top. Security incidents have the same role. Legal and regulatory notification deadlines add clocks of their own.

This lesson covers the craft at the sentence level. Also mark how far each update may travel. Many teams use the Traffic Light Protocol (TLP, from FIRST, the Forum of Incident Response and Security Teams). Its labels TLP:RED, TLP:AMBER, TLP:GREEN and TLP:CLEAR say who the reader may share the update with.

**Words of estimative probability.** Sherman Kent, a member of the CIA's Board of National Estimates, wrote an essay with that title. The CIA declassified the essay in 1993. In March 1951, a US National Intelligence Estimate said a Soviet attack on Yugoslavia "should be considered a serious possibility". A policy official asked Kent what odds that phrase meant. Kent said about 65 to 35 in favour, but the official had read it as much lower.

Kent then asked the board members who had agreed on the wording. The lowest had meant odds of about 20 to 80 (a 20% chance), and the highest 80 to 20.

Kent proposed tying a few words to number ranges. Kent's chart:

- **almost certain**: 93%, plus or minus about 6
- **probable**: 75%, plus or minus about 12
- **chances about even**: 50%, plus or minus about 10
- **probably not**: 30%, plus or minus about 10
- **almost certainly not**: 7%, plus or minus about 5

Agree on such a table in your incident plan. Use the number when no word fits.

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
*A small helper that uses Kent's bands (real run below). 15% and 61% fall between bands, so the honest output is the number.*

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
*An illustrative update. It separates fact from judgement and gives the judgement a word and a number. It says what evidence the judgement rests on, and lists what changed since the last update.*

> **warn:** Never let an update claim more than the evidence supports in order to sound reassuring. A confident claim that later proves wrong costs more trust than an honest "not yet known". The next lesson is a real case.

**Quiz:** Which incident update sentence best states uncertainty?
A. We judge it unlikely (about 30%) that customer data was accessed; this rests on 60% of logs reviewed, and we expect a firmer answer by 16:00.
B. The attacker definitely did not reach customer data.
C. Customer data may have potentially been impacted in some way.
D. We cannot comment during an investigation.

*Answer:* A. We judge it unlikely (about 30%) that customer data was accessed; this rests on 60% of logs reviewed, and we expect a firmer answer by 16:00.. The first option gives a word with a number, the basis for the judgement, and when the answer will improve. The option 'Definitely did not' overstates. The option 'may have potentially' is vague. The option 'cannot comment' gives readers nothing to plan with.

**Quiz:** Why give a fixed time for the next update, even if nothing has changed?
A. Because regulators require it every hour
B. It makes the incident shorter
C. It sets expectations, stops people interrupting responders for news, and makes 'no change' itself informative
D. So the update can be automated

*Answer:* C. It sets expectations, stops people interrupting responders for news, and makes 'no change' itself informative. Predictable updates reduce ad hoc questions and let stakeholders plan. The update 'no change, next update 16:00' is still useful information.

**Predict:** Rewrite exercise. Hour one update: "We are aware of an issue and are investigating. More info soon." Rewrite it with the four-part structure. Invent plausible details.

*Answer:* For example: "13 Nov 09:20 UTC, update 1. Confirmed: since 08:05 UTC our login page has rejected about 40% of valid sign-ins; customers see 'session expired'. Not yet known: whether this is an attack or a faulty deployment; we expect to know by 10:00. Doing now: rolling back this morning's identity service release and checking for unusual sign-in sources. Next update: 10:00 UTC."

Even when you know little, the reader learns the scope, the symptom, the two hypotheses, the action and when to look again.

## Lesson 9: Case: Storm-0558, a corrected blog and the CSRB report

In May and June 2023, a threat actor read email in Microsoft Exchange Online (cloud email). Microsoft calls the actor **Storm-0558**. "Storm" plus four digits is Microsoft's temporary label for a developing group, and the actor is now renamed Antique Typhoon. The actor is assessed to be linked to the People's Republic of China.

The **Cyber Safety Review Board** (CSRB) published its review on 20 March 2024. The CSRB is a US public-private board, formed in 2022 to review major cyber incidents. DHS (the US Department of Homeland Security) removed the members of the CSRB in January 2025. The Board found that the actor had accessed mailboxes of 22 organisations and 503 related users, including the US Commerce Secretary. The actor also downloaded about 60,000 emails from the State Department alone.

The attacker used authentication tokens signed with a Microsoft consumer signing key. This key was an MSA key (Microsoft Services Account), created in 2016. A separate validation flaw let the key work on enterprise mail.

The State Department noticed first, on 15 and 16 June. The department used a custom alert it had built (nicknamed "Big Yellow Taxi") on an audit log called MailItemsAccessed. The department could see this log because it paid for a premium logging licence.

This case is in a writing course because of what happened next. On 6 September 2023, Microsoft published a blog post, "Results of Major Technical Investigations for Storm-0558 Key Acquisition". The post said a 2021 crash of a signing system had produced a crash dump: a snapshot of a crashed process's memory. According to the post, the dump "incorrectly contained the key" and was moved to a corporate debugging environment. An engineer's account, compromised by the actor, could reach the dump. The post called this chain "the most probable mechanism".

The CSRB reports that soon afterwards Microsoft found no crash dump containing the key. In November 2023, Microsoft told the Board that the post was inaccurate. Microsoft also told the Board that the errors were "not material". Microsoft did not correct the post until an addendum on 12 March 2024, after repeated questions from the Board.

The reasoning of the CSRB: customers relied on the post to judge whether the way in was now closed. A key lost "through unknown means is far more significant" than one lost through a known and fixed path.

**Animation: Storm-0558: the intrusion and the public statements (2023 to 2024)**
1. May to June 2023: the actor reads mailboxes. Mid-June: State's alert fires and it contacts Microsoft.
2. July 2023: Microsoft's first two posts (11 and 14 July) disclose forged tokens and give indicators and technical detail.
3. 6 September: a post names the crash dump as the most probable mechanism. Soon after, Microsoft finds no dump containing the key.
4. November 2023 to March 2024: Microsoft has told the Board the post is inaccurate, but the public text stays unchanged for more than six months.
5. 12 March 2024: addendum published. 20 March: the CSRB report, which lists the late correction among its reasons for calling Microsoft's security culture inadequate.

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
*The calibrated version is illustrative, not Microsoft's text. It separates hypothesis from evidence, states what is missing, and promises an update. The CSRB notes that Microsoft developed 46 hypotheses in total.*

**The CSRB report as a model of institutional writing.** Read its structure, not only its findings:

- **The report separates facts from judgements.** Section 1 (Facts) comes before Section 2 (Findings and Recommendations). Section 1 covers an overview, intrusion details, incident management and public reporting. So a reader can check the evidence before meeting the conclusions.
- **The report puts conclusions first and numbers them.** The executive summary states that the intrusion "was preventable and should never have occurred". The summary also states that Microsoft's security culture "was inadequate". Then the summary lists seven numbered reasons.

- **Counterfactuals make causes concrete.** A counterfactual is a statement about what would have happened if one thing had been different. Sentences such as "If Microsoft had not paused manual rotation of keys..." show which single change would have stopped or narrowed the attack.
- **The recommendations are numbered, addressed and testable.** There are 25, and each one names who should act (Microsoft, all cloud providers, CISA, NIST). For example, Recommendation 5 sets log retention for identity systems: at least two years beyond the expiry of a key.

> **key:** When an earlier statement proves wrong, correct it publicly, quickly and visibly. Say what changed. Readers make decisions on what you wrote. If you leave an error standing, those decisions stay wrong.

**Quiz:** Why did the CSRB treat an inaccurate root-cause blog post as a serious problem, not as a communications slip?
A. Because blogs are legally binding
B. Because the blog named the wrong threat actor
C. Because it was published too quickly
D. Because customers used it to assess their own risk; they believed the cause was known and closed, so they lacked essential facts while the real cause was still unknown

*Answer:* D. Because customers used it to assess their own risk; they believed the cause was known and closed, so they lacked essential facts while the real cause was still unknown. The Board wrote that customers relied on the public statements. The Board also wrote that a key lost through unknown means is far more significant than one lost through a known path. The reason: nobody can say the hole is closed.

**Quiz:** What structural choice in the CSRB report helps a sceptical reader most?
A. Using no numbers
B. Separating a facts section from the findings and recommendations, and numbering both reasons and recommendations
C. Putting the recommendations before the facts
D. Avoiding any footnotes

*Answer:* B. Separating a facts section from the findings and recommendations, and numbering both reasons and recommendations. A separate facts section lets readers test the conclusions against the evidence. Numbers let later readers track which recommendations organisations adopted.

**Predict:** Rewrite exercise. A status page says: "Root cause identified: a misconfigured firewall rule. The issue is fully resolved." Two days later, you learn the rule change was a symptom of a stolen admin token. You do not yet know how the token was stolen. Write the correction.

*Answer:* For example: "Update 15 Nov, correcting our 13 Nov statement. We said the root cause was a misconfigured firewall rule. That was wrong: an attacker changed the rule with a stolen administrator token. We have revoked the token and reset all admin sessions. We do not yet know how the attacker stole the token. Our leading hypothesis is a compromised laptop, which we are examining. If you rely on our admin API, review your audit log for changes between 10 and 13 Nov. Next update by 18 Nov."

The correction names the old claim and says plainly that it was wrong. It gives the new facts and the remaining unknowns. It tells readers what to do and commits to a next update.

## Lesson 10: Design-review and code-review comments that authors act on

A **design review** is a check of a proposed system before anyone builds it (often a written design document). A **code review** checks a change before it merges. On GitHub the change is a pull request (PR); at Google it is a changelist (CL). Security engineers write many short comments in both kinds of review. Each comment competes with dozens of others for the author's attention. So each comment must say how much it matters and why.

Tiny example, same concern twice:

- "This is insecure."
- "issue (security, blocking): The upload handler trusts the client's Content-Type. So a user can upload an HTML file. The CDN (content delivery network, the caching servers in front of the site) then serves that file from our domain. Could we check the file's bytes and serve uploads from a separate domain? Happy to pair on it."

Google publishes its code review guidance on the eng-practices site. For comments, the guidance asks reviewers to do four things:

- **Be courteous; comment on the code, never the developer.** The guide's example rewrites "Why did you use threads here when there's obviously no benefit..." into a statement about the code.
- **Explain why**, so the author learns and can disagree with facts.
- **Balance pointing out problems with direct guidance**: sometimes a suggestion, or even code, helps more.
- **Label severity**: "Nit:" (minor), "Optional" or "Consider", "FYI". Without labels, the guide notes, authors may treat every comment as mandatory.

**Conventional Comments** (conventionalcomments.org, "comments that are easy to grok and grep") makes these labels a formal format: `label (decorations): subject`, with an optional discussion. Labels include praise, nitpick, suggestion, issue, todo, question, thought, chore and note. Decorations such as `blocking`, `non-blocking` or `security` add context. The site's example: "suggestion (security): I'm a bit concerned that we are implementing our own DOM purifying function here..."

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
*A tiny parser for the Conventional Comments format (real run below). Labelled comments are machine-readable. The unlabelled comment tells the author nothing about urgency.*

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

A security comment that authors act on usually has five parts:

1. **Label and blocking status**: is this comment a merge blocker?
2. **The defect**, located precisely (file and line, or design section).
3. **The scenario**: who could do what, in one sentence. Without the scenario, the author must imagine the attack themselves.
4. **A suggested fix**, or a question if you are not sure the problem is real. Conventional Comments recommends `question:` for that case.
5. **An offer or a pointer**: a link to the internal guideline, a library to use, or time to pair.

In design reviews, write at the level of the design, not with line-level details. For example: "the session service trusts the user id in the JWT (JSON Web Token, a signed token format) from the mobile app without verifying the signature". Also say which threat from your STRIDE list the comment addresses (recall threat-modeling-principles).

**Quiz:** Which review comment is most likely to get a correct fix quickly?
A. issue (security, blocking): /export joins a user-supplied path to the reports directory, so ../ can reach other files. Could we resolve it and check it stays inside? Helper: docs/safe-paths.md
B. Insecure. Fix.
C. Why would anyone build it like this?
D. nitpick: path handling

*Answer:* A. issue (security, blocking): /export joins a user-supplied path to the reports directory, so ../ can reach other files. Could we resolve it and check it stays inside? Helper: docs/safe-paths.md. The first comment is labelled and blocking, and it locates the defect. It gives the scenario, proposes a specific fix and points to a helper. The other comments give no reason, attack the author, or understate a real issue as a nitpick.

**Quiz:** You are not sure a pattern in a PR is exploitable. What is the best comment?
A. Block the merge until the author proves it is safe
B. Say nothing
C. A question: explain the concern and ask whether this input can ever come from a user, marked non-blocking unless the answer is yes
D. Mark it as an issue and Critical to be safe

*Answer:* C. A question: explain the concern and ask whether this input can ever come from a user, marked non-blocking unless the answer is yes. Questions are for uncertain concerns. A block based on a guess damages trust, and silence can let a bug through. A clear question puts the knowledge of the author on the record.

**Predict:** Rewrite exercise. Rewrite this design review comment: "Storing tokens in localStorage is bad practice. Please follow best practices."

*Answer:* For example: "issue (security, blocking): Section 4.2 stores the refresh token in localStorage, where any script running on our origin can read it. One XSS bug anywhere on app.example.com would then let an attacker keep a user's session for 30 days. Could we keep the refresh token in an HttpOnly, Secure, SameSite cookie scoped to /auth? Page scripts cannot read that cookie. Our auth guide covers this pattern; happy to review the revised section."

The rewrite names the location, the mechanism and the consequence with its duration. It gives a specific alternative and why it helps. It ends with an offer.

## Lesson 11: Getting a fix shipped when you cannot order it

Security engineers rarely own the systems where they find problems. They cannot order a product team to drop its roadmap. **Influence without authority** means that you get the fix shipped anyway. You make the fix easy, you give it a clear owner, and you make it visible to the people who do have authority.

Here is a small example. One security engineer files "SQL injection in reports service" in a shared backlog and waits. Nothing happens for two months.

Another engineer opens a ticket and assigns it to the lead of the reports team. They link a pull request that already fixes the bug and includes a test. They offer to review it and ask for a merge date. The fix ships that week. The bug is the same, but the writing and the effort are different.

These things move fixes, in approximate order of strength:

- **A named owner.** Equifax's patch policy named roles. But the House report says that Equifax did not officially designate anybody for those roles, and the alert went to a list. Find the person in the asset inventory, the code owners file or the on-call rota.
- **A cheap fix.** A ready pull request, a config snippet or a library call. Every hour of work that you remove from the owner's cost raises the odds.
- **A reason in their terms.** Customer data, outage risk, an audit date or a launch. Not "best practice".
- **A date and a follow-up.** Agreed service-level targets (for example, 15 days for critical) turn your request into their commitment.
- **A visible, predictable escalation path.** Say it at the start, not as a threat: "if this misses the date we will review it in the monthly risk meeting with your director." Escalation is a routine part of the process. It is not a personal failure.

**Animation: From finding to merged fix, with an escalation that stays polite**
1. The security engineer opens a ticket assigned to the owning team's lead, with the scenario, a ready PR and a proposed date.
2. The owner pushes back: the sprint is full. This is normal and is information, not refusal.
3. The engineer offers options with costs: merge the ready PR (2 hours of review), or request a time-limited exception signed by the risk owner.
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
*An illustrative ticket. ORDER BY cannot take a bound parameter for a column name, so the fix is an allow-list (recall injection-attacks). The ticket states the escalation path once, calmly, before anyone is late.*

**Scale it up.** One engineer influences a team. A security programme influences a company in the same way: owners, cheap fixes, reasons, dates and routine escalation.

The CSRB aimed its first recommendation to Microsoft at exactly that level. Microsoft's CEO and Board of Directors should develop and share publicly a plan with specific timelines for security reforms. They should also hold leaders at all levels accountable for the plan. The second recommendation suggested deprioritising feature work until Microsoft made substantial security improvements. Influence at the top is still writing: a plan with dates that someone senior signs.

**Keep relationships.** Credit teams publicly when they fix things fast. Keep your severity honest, so your "urgent" stays believable. Never surprise an owner: tell them the escalation path before you escalate.

> **warn:** Escalation is not a weapon. Owners can learn that a talk with security leads to a report to their managers. If they learn this, they stop talking to security, and you lose the early warnings that matter most. Agree the path in advance and use it predictably. Always make the first step a direct conversation.

**Quiz:** A team ignores a High finding for six weeks. What is the most effective next message?
A. A broadcast email to the whole engineering department
B. Silently lower the severity so the backlog looks better
C. Fix it yourself in production without telling them
D. A message to the team lead offering the ready fix or an exception, with a date, and naming the pre-agreed escalation if neither happens

*Answer:* D. A message to the team lead offering the ready fix or an exception, with a date, and naming the pre-agreed escalation if neither happens. This message makes the cheapest path obvious. It gives the owner a real choice, including a formal exception. It also uses a known escalation route, not public shaming or unilateral action.

**Quiz:** Why did Equifax's emailed patch alert fail as an influence attempt, in this lesson's terms?
A. It was too technical
B. It had no named owner, no reply or follow-up step, and no routine escalation when nothing happened
C. The wrong team sent it
D. It did not use CVSS

*Answer:* B. It had no named owner, no reply or follow-up step, and no routine escalation when nothing happened. The House report found no designated owners and no redundancy to confirm action. Those gaps match exactly the levers in this lesson: owner, date, follow-up and escalation.

**Predict:** Rewrite exercise. Here is a Slack message: "Hey, you really need to fix that S3 bucket thing, it's super dangerous." (S3 is Amazon's Simple Storage Service. A bucket is one storage container in S3.) Rewrite it as a message to the bucket's owner that is likely to get the bucket fixed today.

*Answer:* "Hi Mei, the bucket acme-exports-prod allows public read. Data Platform owns it, per the inventory. Anyone with the URL list can download yesterday's customer export (about 12,000 rows with emails and addresses).

The fix is Block Public Access (it overrides public permissions). The access log shows no public consumer in the last 30 days. Could you apply it today? I can screen-share if useful. If it must stay public for a reason I've missed, let's talk at 15:00, and I'll raise it with your director's risk review."

It names the owner and exact resource, the consequence with a number, a specific fix and evidence it is safe. It ends with a time, an offer and a calm escalation path.

## Lesson 12: Presenting to a board: risk, money and decisions

A **board of directors** oversees a company on behalf of its owners. The board does not run security. It asks whether management is managing the risk, and it approves big decisions. A security briefing to a board is short, and the directors read it in advance. The board judges the briefing on one question. Do the directors now understand the main risks well enough to ask good questions and make the decisions in front of them?

Here is a small example. Weak slide: "We blocked 4.2 million attacks this quarter." Strong slide: "Our largest risk is ransomware stopping order fulfilment. Today we could restore core systems in about five days; our target is two. Closing that gap needs immutable backups for 14 systems, which is the budget item on today's agenda."

The first slide is a number with no decision. The second slide is a risk, a measure, a gap and an ask.

In the US, public companies must now describe how their board oversees cyber risk. The US Securities and Exchange Commission (SEC) adopted rules on 26 July 2023. The rules add **Item 106** to Regulation S-K (the SEC's rules for the non-financial content of company filings). Item 106 requires companies to describe three things in their annual report (Form 10-K):

- the board's oversight of risks from cybersecurity threats
- any board committee responsible
- how the board is informed about those risks

The rules also add **Item 1.05** to Form 8-K (the form for reporting major events). A company must generally disclose a material cybersecurity incident within four business days after it determines that the incident is material.

So your briefing is evidence of oversight. Write it so that a director could later explain what you told them and what they decided.

Directors can use these things:

- **Few risks, in business language**: three to five top risks. Tie each risk to a business outcome (revenue stopped, data exposed, regulatory penalty) and a trend (better, worse, same).
- **Measures that show control, not activity**: time to fix critical issues, share inside agreed targets, restore time in the last test, coverage of MFA on admin accounts. Avoid counts that only grow with traffic ("attacks blocked").
- **Honest comparison**: against last quarter, against your own targets, or against a recognised framework.
- **Decisions and asks**, stated as options with costs.
- **Incidents**: what happened, the impact and what changed. No blame, no drama.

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
*This code turns a quarter's closed findings into board measures (real run below). We invented the numbers as sample data. The method is the point: the median time and the share inside the target, per severity.*

```
critical median  14 days; 3/5 inside the 15-day target (60%)
high     median  33 days; 3/7 inside the 30-day target (43%)
```
*Real output. A median resists one very slow item better than an average does.*

**Animation: Two ways to show the same quarter to a board**
1. Activity view: counts that sound impressive but carry no target and no decision. A director cannot tell if this is good.
2. Control view: share of fixes inside target. Critical 60%, High 43%, both below an 80% goal. Now there is a gap to discuss and a decision to make.

> **warn:** Do not present fear or vanity. Breach headlines from other companies and "millions of attacks blocked" both waste the board's attention. Directors respond to clear risk, honest measures and a specific ask. They also remember who was honest with them.

**Quiz:** Which slide title is best for a board?
A. Ransomware could stop order fulfilment for about 5 days; target 2; closing the gap needs the backup budget on today's agenda
B. Firewall dropped 4.2M packets from 37 countries
C. We are fully compliant with all frameworks
D. Top 10 CVEs this quarter

*Answer:* A. Ransomware could stop order fulfilment for about 5 days; target 2; closing the gap needs the backup budget on today's agenda. This title names a business outcome, a measured current state, a target and the decision needed. The other titles are activity, an unfalsifiable claim, or technical detail that directors cannot act on.

**Quiz:** Under the SEC rules adopted in July 2023, what must a public company describe about the board in its annual report?
A. Each director's password policy
B. Every vulnerability found during the year
C. The board's oversight of risks from cybersecurity threats, any responsible committee, and how the board is informed about those risks
D. Nothing; the rules only cover incidents

*Answer:* C. The board's oversight of risks from cybersecurity threats, any responsible committee, and how the board is informed about those risks. Regulation S-K Item 106(c)(1) requires a description of board oversight, the responsible committee if any, and the processes that inform the board. Item 1.05 of Form 8-K separately covers material incidents.

**Predict:** Rewrite exercise. Here is a bullet from a board slide: "Security posture improved significantly in Q3 thanks to many new tools and initiatives." Rewrite it as one or two bullets that a director could question and remember.

*Answer:* For example:

- "Admin accounts with phishing-resistant MFA: 22% in Q2, 85% in Q3; the remaining 15% are in the plant control network, planned for Q1."
- "Critical findings fixed inside 15 days: 60% (target 80%). Main cause: two legacy systems with no owner; we ask the board to note the Q1 decommissioning decision."

Each bullet has a measure, a trend or target, a reason and, where needed, an ask. A director can now ask "why only 60%?" and get a concrete answer.

## Lesson 13: Writing for disclosure: vendor reports, advisories and Project Zero

**Coordinated vulnerability disclosure** (CVD) is the process that moves a vulnerability from the person who found it to the people who can fix it. Then the process moves it to the public, so that people deploy the fixes. You met disclosure and CVE records in security-basics. Here we focus on the two documents involved: the **report to the vendor** and the **public advisory**.

The CERT Coordination Center (CERT/CC) is part of the Software Engineering Institute at Carnegie Mellon University. It has coordinated disclosures since 1988. Its *Guide to Coordinated Vulnerability Disclosure* says that a report should give:

- the exact affected versions
- how the finder found the flaw
- proof-of-concept code or reproduction steps
- ideally, a suggested fix
- the impact and an attack scenario
- time constraints, such as a planned talk

The guide warns that vendors may delay or reject thin reports.

**Project Zero as a style model.** Google's Project Zero team publishes its bug reports when its deadline arrives. Its 2026 policy post says the team holds itself "to high standards with regards to the reproducibility, readability, reachability and reported security impact" of its reports. One example is a 2017 report by team member Tavis Ormandy on a Cloudflare memory leak. Its title is "cloudflare: Cloudflare Reverse Proxies are Dumping Uninitialized Memory".

Read the shape of the report:

- **Title**: a vendor prefix, then the effect in plain words.
- **Context**: what the team was doing (a fuzzing corpus project) when odd data appeared. Fuzzing feeds a program many generated inputs to find bugs.
- **Trigger**: what reproduced the leak (certain unbalanced HTML tags on pages behind the proxy).
- **Observed impact**: what samples showed (keys, cookies, passwords, POST data from other sites), stated as fact.
- **Action**: they stopped and contacted Cloudflare's security team through Twitter, because on a Friday evening "seconds mattered".
- **Deadline**: the standard 90-day footer.

Cloudflare's incident report says that Cloudflare disabled the first affected feature 47 minutes after it got the details.

**Deadlines are writing decisions too.** Changes to the Project Zero policy show how disclosure timing works:

- Since 2021 the team used "90 + 30": up to 90 days to fix, plus 30 days for patches to reach users.
- A July 2025 trial, *Reporting Transparency*, publishes the vendor, product and report date within about a week of the report. It gives no technical details.
- On 13 November 2026 the team announced a **"Full X"** policy. Under it, Project Zero discloses details X days after the report, whether or not a fix exists. X is 90 now, 60 from 2 February 2027 and 30 from 3 January 2028. The post gives the reason: AI-assisted discovery and exploitation have shortened the time that attackers need. That time includes the time to reverse-engineer a patch.
- Vulnerabilities that attackers exploit in the wild follow Google's 7-day policy. A vendor can also ask for earlier disclosure.

Whatever your own deadline is, state it in the first message, so that the vendor can plan.

**Animation: Project Zero disclosure clocks under Full X (days after report)**
1. Full 90, from 13 November 2026: details become public on day 90, whether the vendor patched on day 47, day 90, or not at all.
2. From 2 February 2027 the window is 60 days; from 3 January 2028, 30 days. Vendors must fix faster or protect users some other way.
3. Exploited in the wild: 7 days under Google's policy, because users are already being attacked.
4. Since July 2025, a short public notice (vendor, product, report date) appears about a week after the report. It is an alert, not a blueprint: no technical details until the deadline.

**Find the right reader.** RFC 9116 defines **security.txt**, a file at `/.well-known/security.txt` that tells researchers how to report. Two fields are mandatory:

- `Contact`: an email, phone or web address.
- `Expires`: the date after which the file is stale and researchers should not use it. RFC 9116 recommends a date less than a year ahead.

Check the file before you write. A report to a support inbox can sit unread. The checker below catches a common failure: a file whose expiry date has passed.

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
*Real run, Python 3. Output: 'Contact present: True' then 'Expires: 2026-01-31 STALE'. A stale file means that the contact may be wrong. Look for another route (a bug bounty page, CERT/CC), and do not give up.*

**The public advisory** is for the people who must act: administrators and downstream vendors. CERT/CC's guide stresses that the point of disclosure is to provoke action. The guide also says that information can be *public* (a commit message, a diff) without being *publicised*. A useful advisory states these things near the top:

- the product and the **affected versions**
- the **fixed versions**
- a **workaround**, if patching must wait
- the impact in one sentence
- the CVE ID
- whether exploitation is known
- credit to the finder

Technical depth can follow. But a reader who stops after five lines should know whether they are affected and what to do.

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
*An illustrative vendor report that follows the CERT/CC checklist. The reproduction reads a harmless file. The harmless read proves the bug without shipping a weapon in an email that someone may forward. PGP (Pretty Good Privacy) is the usual email encryption for such reports.*

**Quiz:** A researcher's first email to a vendor says: "Your product has a critical RCE. Contact me for details." What is the main problem?
A. It is too long
B. You must always disclose RCE publicly first
C. Vendors do not accept email
D. It gives the vendor nothing to triage (no version, reproduction, impact scenario or timeline), so the vendor will likely delay or dismiss it

*Answer:* D. It gives the vendor nothing to triage (no version, reproduction, impact scenario or timeline), so the vendor will likely delay or dismiss it. The CERT/CC checklist (versions, how found, reproduction, fix idea, impact, time constraints) exists because thin reports stall. RCE is remote code execution. A claim of RCE without evidence invites doubt.

**Quiz:** Under Project Zero's Full 90 policy, a vendor patches on day 47. When are the details published?
A. Day 47
B. Day 90
C. Day 77, after 30 days of patch uptake
D. Never, because it is fixed

*Answer:* B. Day 90. Full X discloses X days after the report, no matter when the fix lands. The policy page's own example is a day-47 patch with disclosure on day 90. Disclosure comes earlier only if the vendor asks, or if the bug is exploited in the wild or already public.

**Predict:** Rewrite exercise. A public advisory begins with three paragraphs on the history of the affected protocol. Only paragraph four says which versions are affected. Rewrite the first five lines.

*Answer:* For example:

"AcmeFiles server 4.2.0 to 4.2.6 lets an unauthenticated attacker read files on the server, including stored credentials (CVE-2026-XXXXX, CVSS-B 4.0 vector below). Fixed in 4.2.7, released 11 February 2027. If you cannot upgrade now, block /api/preview at your proxy. We are not aware of exploitation. Thanks to R. Osei for reporting it."

Affected versions, impact, fixed version, workaround, exploitation status and credit come first. The background can follow for readers who want it.

**Practise this course legally.** Writing improves only when you practise on real findings that you had permission to make.

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): after each lab, write a full finding (title, impact, evidence, fix) as if for a client.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): run it locally. Then write a two-page report with an executive summary and three findings.
- [TryHackMe](https://tryhackme.com/) and [Hack The Box](https://www.hackthebox.com/): many free rooms. Write an exam-style report for one machine. Then write a client-style version of the same finding and compare the two.
- [CyLab Security Academy](https://cylabacademy.org/): Carnegie Mellon's free practice. Write a short incident update for one challenge as if it were happening to you.

Test only systems that you own or have written permission to test. For every piece of writing, ask a friend outside security to read your executive summary. Ask them what they would do next. If they cannot tell you, rewrite the summary.

> **key:** Disclosure writing is for action. Give the vendor everything that they need to reproduce and fix the bug. Give the public what they need to know: whether they are affected and what to do. State your timeline at the start.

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
