# Identity governance and privileged access management

Who should have access, and who said so: joiner-mover-leaver, access reviews, role mining, separation of duties, PAM vaults, bastions, PAWs, just-in-time admin, break-glass and non-human identities.

Security · Core · 13 lessons · about 165 minutes · https://devdump.katkode.com/courses/identity-governance-pam

Why it matters: CISSP Domain 5 (identity lifecycle), Security+ IAM objectives, IAM in 28% of postings; 'identity governance' has 0 hits and PAM appears only in passing in the existing 38.

Prerequisites: [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md), [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md)

## What you will learn

- Explain the identity, access and privileged access lifecycles, and trace every entitlement to a rule or an approved request
- Design joiner, mover and leaver handling from an authoritative source, including SCIM deprovisioning and reconciliation
- Run access reviews that remove access, and mine candidate roles while spotting the exceptions that matter
- Write separation-of-duties rules and check them preventively and detectively
- Design a privileged access path with a vault, a bastion, short-lived certificates, PAWs and just-in-time activation
- Set up break-glass accounts and govern service accounts and other non-human identities
- Measure identity hygiene and detect terminated logins, out-of-process grants and vault misuse

## Lesson 1: Who has access, why, and who said so: identity governance

Picture a company with 5,000 people and 300 applications. Every person has an account in dozens of those applications, and every account carries permissions. Ana works in sales. Today Ana can read the customer database, export it, and also read payroll. The first two make sense. Nobody can say why Ana can read payroll.

The authentication course (a prereq) taught how a system proves *who* is asking. The access control course (also a prereq) taught how an application decides *whether this request* is allowed. This course asks a third question that sits above both: **should this access exist at all, today, and who decided that?** That question, asked continuously for every person and every machine, is **identity governance**.

Words used all course:

- **Identity**: a person or thing the organisation knows about, usually a record in a central directory.
- **Account**: that identity's record inside one system. One identity has many accounts.
- **Entitlement**: one specific right granted to an account, such as a group membership, an application role or a permission (the word means something one is entitled to).
- **Authoritative source**: the system whose record wins when two disagree. For employees it is usually the HR (human resources) system; Microsoft's docs call it the HCM (human capital management) system.
- **Provisioning**: creating accounts and granting entitlements; **deprovisioning** is removing them.
- **PAM** (privileged access management): the tools and processes for the accounts whose misuse could damage many users or systems at once, such as administrators.
- **JIT** (just-in-time) access: privileged rights switched on for one task and off again afterwards, instead of held all the time (lesson 11).

Microsoft's documentation for its governance product frames the job as four questions, and they work for any product or none:

1. Which identities should have access to which resources?
2. What are those identities doing with that access?
3. Are there organisational controls in place for managing access?
4. Can auditors verify that the controls are working effectively?

The same page splits the work into three lifecycles, which is also the map of this course: the **identity lifecycle** (people join, move and leave: lessons 2 and 3), the **access lifecycle** (requests, reviews, roles and conflicts: lessons 4 to 6) and the **privileged access lifecycle** (administrators, vaults, jump hosts, just-in-time access and emergency accounts: lessons 7 to 11). Lesson 12 adds identities that are not people, and lesson 13 measures the whole thing.

**Animation: Where governance sits around the login you already know**
1. The HR record is the starting point: it says who works here, in which job, and until when. Governance turns that record into accounts and entitlements.
2. Provisioning pushes accounts from the directory into each application. The login you met in the authentication course happens here; governance decides what the account holds.
3. Ana holds payroll access that no rule or request explains. Governance exists to find and remove grants like this one.
4. Administrators take a separate, guarded path: PAM decides who may be an administrator, when, and records what they do.
5. Every decision leaves evidence, so the fourth question (can an auditor verify it?) has an answer.

The standard most controls are written against is **NIST SP 800-53 Rev. 5**, *Security and Privacy Controls for Information Systems and Organizations*, from NIST (the US National Institute of Standards and Technology). Controls have family codes: **AC** is Access Control, **PS** is Personnel Security, **IA** is Identification and Authentication.

Its control **AC-2, Account Management**, reads like this course's checklist. Among its items: define the account types allowed and prohibited; assign account managers; require approvals for requests to create accounts; create, enable, modify, disable and remove accounts according to policy; monitor account use; notify account managers when accounts are no longer required and when users are terminated or transferred; review accounts on a set frequency; and align account management with personnel termination and transfer processes.

```
# Every grant answers: who, what, why (which rule or request), approved by whom
GRANTS = [
    {"who": "ana", "what": "crm:read",     "why": "role:sales",  "by": "policy"},
    {"who": "ana", "what": "crm:export",   "why": "REQ-311",     "by": "mgr:lee"},
    {"who": "ana", "what": "payroll:read", "why": None,          "by": None},
    {"who": "ben", "what": "db:admin",     "why": "REQ-207",     "by": "ben"},
]
HR = {"ana": "active", "ben": "active"}

for g in GRANTS:
    problems = []
    if HR.get(g["who"]) != "active":
        problems.append("no active HR record")
    if g["why"] is None:
        problems.append("no reason on file")
    if g["by"] == g["who"]:
        problems.append("approved own request")
    print(f'{g["who"]:4} {g["what"]:13} {"; ".join(problems) or "ok"}')

# output:
# ana  crm:read      ok
# ana  crm:export    ok
# ana  payroll:read  no reason on file
# ben  db:admin      approved own request
```
*Python. Each grant carries who, what, why and who approved it. Two of four fail: one has no reason, one was approved by the person who asked. Output is from running the script.*

The script is tiny, but it is the core habit of governance: **every grant must be traceable** to a rule (Ana is in sales, so Ana gets the sales role) or to a request with a named approver (REQ-311, approved by Ana's manager). A grant that traces to neither is called an **unexplained entitlement**, and it is exactly what an attacker or an auditor finds first.

Ben's line shows the second habit: the person who benefits from a grant must not be the one who approves it. Lesson 6 makes that rule precise as separation of duties.

> **key:** Identity governance answers: should this access exist, who decided, and can we prove it? Every entitlement should trace to a rule or an approved request, and the authoritative record (usually HR) drives the rest.

> **warn:** A common misconception is that identity and access management means single sign-on. Single sign-on proves who is logging in, once. It says nothing about whether Ana should still hold payroll access three jobs later. Governance works on the access itself, over time.

**Quiz:** Which of these is an identity governance question rather than an authentication or per-request authorization question?
A. Did this login present a valid passkey for ana@corp.example?
B. Should Ana, who moved from finance to sales in March, still hold the payments role?
C. May the request GET /invoices/1002 return invoice 1002 to user 7?
D. Has this session cookie expired?

*Answer:* B. Should Ana, who moved from finance to sales in March, still hold the payments role?. Governance asks whether an entitlement should exist at all, over time. The passkey check and cookie expiry are authentication and session questions; the invoice check is the per-request authorization decision from the access control course.

**Quiz:** In the script, Ben's db:admin grant was approved by Ben. Why is that a finding even though a request exists?
A. Because database access should never be requested
B. Because a request without a ticket number is invalid
C. Because the person who benefits approved it, so no second person ever judged the need
D. Because admin rights can only be granted by HR

*Answer:* C. Because the person who benefits approved it, so no second person ever judged the need. An approval is a second person's judgment. When the requester approves their own request, the record looks complete but no independent check happened. This is the core of separation of duties (lesson 6).

## Lesson 2: Joiner, mover, leaver: the lifecycle and how access creeps

Every person's access has a life. The industry names three phases, and Microsoft's lifecycle workflow documentation defines them well:

- **Joiner**: someone enters the scope of needing access, such as a new employee.
- **Mover**: someone moves between boundaries inside the organisation, such as from marketing to sales. The move might need more access, or different access.
- **Leaver**: someone leaves the scope of needing access, for example by retiring or being terminated. Their access must be removed.

These events usually start in the HR system: a hire date, a department change, an end date. Lifecycle tools watch those attributes; Microsoft's example workflow emails a manager seven days before a new employee's `employeeHireDate`.

**Joiners** get two kinds of access. **Birthright access** is what everyone in a population gets automatically: email, the wiki, the expense tool. **Role-based access** comes from the job, using the RBAC (role-based access control) you met in the access control course: sales people get the sales role. The goal Microsoft states is that people are ready to work on day one, with nothing more than the job needs: least privilege from the start.

**Movers** are where most organisations quietly fail. NIST SP 800-53 control **PS-5, Personnel Transfer**, asks the organisation to review and confirm ongoing need for current access when someone is reassigned, and to modify access to match. The easy implementation only adds the new department's access. The old access stays. Do that three times and you get **privilege creep**: a long-serving employee who holds the access of every job they ever had.

**Animation: Ana changes jobs twice: add-only versus desired state**
1. Ana joins marketing: birthright email and wiki, plus the marketing role (cms, ads). Both methods agree: 4 entitlements.
2. Ana moves to sales. Add-only grants crm and quotes and removes nothing (6). Desired state recomputes from HR: it adds crm and quotes and removes cms and ads (4).
3. Ana moves to finance. Add-only now holds all 8, including quotes (create quotes) and pay (approve payments) together. Desired state holds the 4 the finance job needs.

```
BIRTHRIGHT = {"email", "wiki"}                      # every employee
ROLE_ACCESS = {"marketing": {"cms", "ads"},
               "sales":     {"crm", "quotes"},
               "finance":   {"ledger", "pay"}}

# WRONG: each change only ADDS the new department's access
def apply_change_additive(current, dept):
    return current | ROLE_ACCESS[dept]

# RIGHT: recompute desired state from the HR record, then diff
def desired(dept):
    return BIRTHRIGHT | ROLE_ACCESS[dept]

def apply_change_desired(current, dept):
    want = desired(dept)
    return want, sorted(want - current), sorted(current - want)

history = ["marketing", "sales", "finance"]       # Ana's three jobs
acc = desired(history[0])
for dept in history[1:]:
    acc = apply_change_additive(acc, dept)
print("additive:", sorted(acc), len(acc))

acc = desired(history[0])
for dept in history[1:]:
    acc, add, remove = apply_change_desired(acc, dept)
    print(f"to {dept}: add {add} remove {remove}")
print("desired: ", sorted(acc), len(acc))

# output:
# additive: ['ads', 'cms', 'crm', 'email', 'ledger', 'pay', 'quotes', 'wiki'] 8
# to sales: add ['crm', 'quotes'] remove ['ads', 'cms']
# to finance: add ['ledger', 'pay'] remove ['crm', 'quotes']
# desired:  ['email', 'ledger', 'pay', 'wiki'] 4
```
*Python. The wrong version edits access by adding; the right version computes what the HR record says Ana should hold, then applies the difference both ways. Output is from running the script.*

Why the desired-state version works: it never asks "what should we add?". It asks "what should this person hold, given the authoritative record?", then makes reality match, removals included. Removal stops depending on someone remembering. This is the same idea as infrastructure as code (servers and settings described in files, with a tool making reality match them): declare the target, compute the diff.

Two practical wrinkles:

- **Handover periods.** A mover sometimes needs old access for a few weeks to train a replacement; Microsoft's access review documentation names exactly this case. Grant it as a **time-bound** exception with an end date, not as a permanent leftover.
- **People with no HR record.** Contractors, partners and guests often never appear in HR, so no mover or leaver event will ever fire for them. Give each one a named **sponsor** (an employee accountable for them) and an expiry date, and review them (lesson 4).

**Predict:** Under add-only provisioning, Ana ends up with 8 entitlements after two moves. Before reading on: besides the sheer number, what specific danger does the final add-only set contain?

*Answer:* Ana holds both **quotes** (from sales: set prices and discounts for customers) and **pay** (from finance: approve payments). Sales and payment approval are normally kept in different hands, so that one person cannot both arrange a deal and approve the money that moves on it, such as a refund or credit; lesson 6 calls a pair like this a toxic combination. Nobody ever *decided* to give Ana both; it accumulated. Creep is not only more access, it is combinations no single approval ever saw.

> **key:** Compute access from the authoritative record (desired state) and apply the difference both ways. Movers are the riskiest event, because add-only processes never remove anything.

**Quiz:** A company's provisioning tool grants the new department's role whenever someone changes department, and removes nothing. Which control from NIST SP 800-53 does this fail?
A. PS-5, which asks to review and confirm ongoing need for current access on reassignment and modify it
B. IA-5(7), which bans embedded static authenticators
C. AC-6(9), which asks to log privileged functions
D. PS-4, which covers exit interviews

*Answer:* A. PS-5, which asks to review and confirm ongoing need for current access on reassignment and modify it. PS-5 Personnel Transfer is the mover control: on reassignment, review and confirm ongoing need for existing access and modify it to match. Add-only provisioning skips exactly that step. PS-4 is the leaver control.

**Quiz:** A contractor was onboarded directly in three applications and never appears in the HR system. What is the most important control to add?
A. Give the contractor a longer password
B. Wait for the HR leaver event to remove their access
C. Assign a named employee sponsor and an expiry date, and include the accounts in reviews
D. Convert the contractor's accounts to shared accounts

*Answer:* C. Assign a named employee sponsor and an expiry date, and include the accounts in reviews. No HR record means no leaver event will ever fire. A sponsor makes a person accountable, and an expiry date makes removal the default. Shared accounts make accountability worse, not better.

## Lesson 3: Leavers: deprovisioning, SCIM and the Cash App download

When someone leaves, everything that lets them act as the organisation must stop working: every account, every open session, every token and API key they created, every shared password they knew, every badge and hardware key. Anything left behind is access held by someone who no longer has a reason, a manager or a contract.

NIST SP 800-53 control **PS-4, Personnel Termination**, says that on termination the organisation disables system access within a defined time, terminates or revokes any authenticators and credentials associated with the person, and retrieves security-related property. Its guidance adds that timely action is essential when someone is terminated for cause, and that organisations may consider disabling the accounts *before* the person is told. AC-2 adds one item people forget: change the password of any shared or group account when a member leaves the group.

**Real case: Cash App Investing, 2022.** On 4 April 2022 Block, Inc., the company behind Cash App, filed a Form 8-K (the report US public companies file with the SEC, the Securities and Exchange Commission, to announce material events). It said a former employee had downloaded certain reports of its subsidiary Cash App Investing on 10 December 2021.

The filing is precise about the access problem: the employee had regular access to these reports as part of their past job responsibilities, but in this instance the reports were accessed without permission after their employment ended. The reports held customers' full names and brokerage account numbers, and for some customers portfolio value, holdings and one day of trading activity; Block said they did not include passwords, Social Security numbers, dates of birth, payment card or bank details. Cash App Investing contacted about **8.2 million** current and former customers and notified regulators and law enforcement.

**Animation: One leaver, five systems: where the gap appears (illustration)**
1. Simplified illustration, not Cash App's actual timeline. At hour 0 HR records the termination. Until then every system shows the person as active.
2. Within an hour the IdP account is disabled and SCIM pushes the change to App A. New logins through single sign-on now fail.
3. Two gaps remain: a session opened before termination keeps working until it expires at hour 12, and the reports tool, with its own local login and no connector, stays active.
4. At hour 30 the former employee logs in to the reports tool directly. Nothing in single sign-on sees it. Only reconciliation (below) or the tool's own logs would.

**SCIM** (System for Cross-domain Identity Management) is the IETF standard for pushing these changes into applications: RFC 7643 defines the user and group schema and RFC 7644 the protocol, both from September 2015. It is JSON over HTTPS. The IdP (identity provider) is the SCIM *client* and calls the application, which is the SCIM *service provider*.

A leaver can be handled two ways. **Deactivate**: set the user's `active` attribute to false. RFC 7643 leaves its exact meaning to the application, with the typical example that false means the account is suspended and cannot log in. **Delete**: send DELETE; RFC 7644 lets the application keep the record internally but requires it to return 404 for every later operation on that user. Deactivation is usually preferred first, because it keeps the account's history for investigations.

```
PATCH /scim/v2/Users/2819c223-7f76-453a HTTP/1.1
Host: app.example.com
Authorization: Bearer <token the app issued to the IdP>
Content-Type: application/scim+json

{"schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
 "Operations": [{"op": "replace", "path": "active", "value": false}]}

HTTP/1.1 204 No Content
```
*A SCIM deactivation, sent as a PATCH as RFC 7644 defines. The IdP sends it the moment HR marks the person as gone. What it does inside the app (block login, end sessions or neither) is up to the app.*

SCIM closes the front door of *connected* applications. It does not, by itself, touch:

- **Sessions and refresh tokens** already issued (the session lesson in the authentication course: a token works until it expires or is revoked server-side).
- **Personal API keys, OAuth grants and SSH keys** the person created, which live in the application, not the IdP.
- **Applications with no connector** and their local accounts, like the reports tool in the timeline.
- **Shared passwords** the person knew (AC-2 asks for them to be changed).

The safety net is **reconciliation**: regularly export every application's account list and compare it with the authoritative source.

```
from datetime import date

HR = {  # authoritative source: employee id -> status, end date
    "E1001": ("active", None),
    "E1002": ("terminated", date(2026, 10, 2)),
    "E1003": ("terminated", date(2026, 11, 10)),
}
# accounts exported from one application (external id = HR id)
APP = [
    {"user": "ana", "ext": "E1001", "enabled": True,  "last_login": date(2026, 11, 12)},
    {"user": "raj", "ext": "E1002", "enabled": True,  "last_login": date(2026, 11, 9)},
    {"user": "kim", "ext": "E1003", "enabled": False, "last_login": date(2026, 11, 7)},
    {"user": "tmp-admin", "ext": None, "enabled": True, "last_login": date(2026, 6, 1)},
]

for a in APP:
    status, end = HR.get(a["ext"], (None, None))
    if status is None:
        print(f'{a["user"]:9} ORPHAN: no HR record, nobody will ever offboard it')
    elif status == "terminated" and a["enabled"]:
        late = a["last_login"] > end
        print(f'{a["user"]:9} LEAVER STILL ENABLED since {end}'
              + (f', logged in AFTER leaving ({a["last_login"]})' if late else ''))
    else:
        print(f'{a["user"]:9} ok')

# output:
# ana       ok
# raj       LEAVER STILL ENABLED since 2026-10-02, logged in AFTER leaving (2026-11-09)
# kim       ok
# tmp-admin ORPHAN: no HR record, nobody will ever offboard it
```
*Python. Reconciliation joins an application's accounts to HR records. It finds a leaver who is still enabled (and used the account after leaving) and an orphan account that matches nobody. Output is from running the script.*

**Defender view.**

- *Prevent*: drive leavers from HR; connect every application that holds sensitive data to SCIM or another connector; on termination also revoke sessions and refresh tokens, personal tokens and keys, and change shared secrets; for terminations for cause, disable first.
- *Detect*: alert on any successful login or data access by an identity whose HR status is terminated; reconcile disconnected applications at least weekly; watch bulk downloads by people who have resigned and are working their notice period.
- *Respond*: disable everything at once, preserve the application's logs, establish exactly what was accessed, and notify as the law requires, as Block did with regulators and customers.

> **warn:** Disabling the IdP account is not deprovisioning. It blocks the next single sign-on. Sessions already open, tokens already issued, local accounts and shared passwords all survive it.

**Quiz:** Block's filing says the former employee had regular access to the reports in a past role, and used it after leaving. Which control most directly addresses that failure?
A. Stronger password rules for employees
B. Removing every entitlement, including in tools with local accounts, at termination, then reconciling to catch misses
C. Encrypting the reports at rest
D. Requiring employees to sign a non-disclosure agreement

*Answer:* B. Removing every entitlement, including in tools with local accounts, at termination, then reconciling to catch misses. The access itself outlived the job. Complete deprovisioning, including applications outside single sign-on, and reconciliation to catch what was missed, address that directly. Encryption at rest does not stop an authorised account from reading data.

**Quiz:** An application handles SCIM deactivation by setting active to false, which blocks new logins. What still needs to happen for a leaver?
A. Nothing: SCIM deactivation is complete deprovisioning
B. Delete the user's HR record
C. Send a second PATCH setting active to true and then false again
D. Revoke existing sessions, refresh tokens, personal API keys and OAuth grants, and change shared passwords they knew

*Answer:* D. Revoke existing sessions, refresh tokens, personal API keys and OAuth grants, and change shared passwords they knew. RFC 7643 lets each application define what active false means; commonly it only blocks login. Anything already issued keeps working until revoked, and shared secrets the person knew must be changed.

## Lesson 4: Access reviews and certification: asking again, and meaning it

Lifecycle automation handles the events HR knows about. It cannot know that Ben no longer uses the export function, that a project ended, or that a guest finished their work. So, periodically, a person who understands the business is asked to look at who holds what and say yes or no again. That is an **access review**; when the reviewer formally attests to the result, it is called **certification** or **recertification**.

NIST SP 800-53 asks for this twice: **AC-2** says to review accounts for compliance with account management requirements at a set frequency, and **AC-6(7), Review of User Privileges**, says to review the privileges assigned to defined roles or classes of users to validate the need for them, and to remove privileges that are no longer needed.

**Real case: Twitter, July 2020.** The New York State Department of Financial Services (NYDFS) investigated how attackers took over 130 Twitter accounts after phoning employees (the authentication course told the phishing half). Its report found that Twitter did limit access to its powerful internal tools, but **over 1,000 Twitter employees** still had access to them for job functions such as account support and content review. The report states that each user should have access only to the extent necessary for their job and that "Access should be recertified regularly, to account for changes in roles and responsibilities." Immediately after the attack, Twitter further limited the number of employees with access, even though that slowed some job functions.

With 1,000 people holding the tool, attackers only needed to fool a few of them.

Who reviews? Microsoft's access review product shows the usual choices: a **resource owner** (who knows what the application is for), the person's **manager** (who knows what the job is), named **specified reviewers**, or **self-review** (the user confirms they still need it, which is cheap but weak). Reviews can recur weekly, monthly, quarterly or annually.

A review produces a decision per **item** (one person, one entitlement): approve or deny. Decide in advance what a missing answer means. For privileged and sensitive access the safe default is removal, because "nobody answered" is not evidence that the access is needed. Denials must flow back into provisioning so the entitlement is actually removed, and the whole campaign produces evidence for auditors.

**Animation: One review campaign from launch to evidence**
1. The campaign starts: the tool pulls who holds what from the application, plus last-used dates from its logs, and sends each reviewer their items.
2. The reviewer decides each item. Hints from usage data make the obvious denials quick: never used, or idle for months.
3. Denials become removals. A review whose denials are never applied changes nothing but paperwork.
4. The tool keeps who decided what and when, and proves removal happened. That is the fourth governance question answered.

```
from datetime import date
TODAY = date(2026, 11, 13)

# one review item per (user, entitlement), with usage pulled from logs
items = [
    ("ana", "crm:export",    date(2026, 11, 10)),
    ("ben", "crm:export",    date(2026, 3, 2)),
    ("cy",  "admin-console", None),               # never used
    ("dee", "admin-console", date(2026, 11, 1)),
]

def recommend(last_used, stale_days=90):
    if last_used is None:
        return "REVOKE (never used)"
    idle = (TODAY - last_used).days
    return f"REVOKE (idle {idle} d)" if idle > stale_days else f"keep (used {idle} d ago)"

for user, ent, used in items:
    print(f"{user:4} {ent:14} {recommend(used)}")

# reviewer behaviour: (reviewer, items, approved, median seconds per item)
for who, n, ok, secs in [("lee", 212, 212, 2), ("mo", 40, 31, 45)]:
    flag = "  <- rubber stamp?" if ok == n and secs < 5 else ""
    print(f"{who}: approved {ok}/{n} ({ok/n:.0%}), {secs}s per item{flag}")

# output:
# ana  crm:export     keep (used 3 d ago)
# ben  crm:export     REVOKE (idle 256 d)
# cy   admin-console  REVOKE (never used)
# dee  admin-console  keep (used 12 d ago)
# lee: approved 212/212 (100%), 2s per item  <- rubber stamp?
# mo: approved 31/40 (78%), 45s per item
```
*Python. Usage data turns each item into a recommendation, and reviewer behaviour shows whether anyone is really looking. Output is from running the script.*

The last two lines show the classic failure, **rubber-stamping**: a reviewer who approves every one of 212 items at two seconds each did not review anything. Reviews fail this way when reviewers get long lists of cryptic entitlement names with no context.

What makes reviews real:

- **Context**: show the reason each grant exists (the rule or request from lesson 1) and when it was last used.
- **Small, targeted campaigns**: review privileged and sensitive access often; review birthright access rarely or not at all, because rules already govern it.
- **Event-triggered reviews**: a mover event should trigger a review of the old department's access.
- **Measure the reviewers**: approval rates near 100% and seconds per item are signals to escalate, not to celebrate.

> **warn:** A completed review is not the same as a working control. 100% approved in two seconds per item is evidence that a form was filled in.

**Quiz:** NYDFS found over 1,000 Twitter employees had access to internal tools that could take over any account. Which governance practice most directly reduces that exposure?
A. Annual security awareness training for all staff
B. Regular recertification of who needs the tools, with denials actually removed, plus fewer people holding them
C. A longer minimum password length
D. Moving the internal tools to a different domain name

*Answer:* B. Regular recertification of who needs the tools, with denials actually removed, plus fewer people holding them. The exposure is the number of people holding a powerful entitlement. Recertification with removal shrinks it; NYDFS states access should be recertified regularly. Training helps against phishing but leaves 1,000 targets.

**Quiz:** A quarterly review of the admin console finishes 100% complete. One reviewer approved 212 of 212 items in about 2 seconds each. What should happen next?
A. Nothing: the campaign completed on time
B. Delete the reviewer's own account
C. Treat those decisions as unreviewed: re-run them with usage context or a different reviewer, and follow up with the reviewer
D. Approve all items automatically next quarter to save time

*Answer:* C. Treat those decisions as unreviewed: re-run them with usage context or a different reviewer, and follow up with the reviewer. Completion is not quality. Uniform approval at two seconds an item suggests nobody judged the need, so the decisions provide no assurance. Re-review with context, and treat reviewer behaviour as a metric.

## Lesson 5: Role mining and role engineering: from a pile of grants to roles

The access control course introduced RBAC (role-based access control): permissions go to roles, people go to roles. It also warned about **role explosion**, one role per combination of team, region and customer. Governance meets the opposite problem first: a company that has run for years on direct grants, with thousands of people each holding a slightly different pile of entitlements. Reviews of 50,000 individual grants are hopeless. Reviews of 40 well-understood roles are possible.

There are two ways to get roles:

- **Role engineering** (top down): start from job functions and ask owners what each job needs. NIST's RBAC project page describes the basic move: administrators determine which operations each job needs, then assign staff to the matching roles.
- **Role mining** (bottom up): start from who holds what today and look for groups of permissions that many people share.

In 2007 Jaideep Vaidya, Vijayalakshmi Atluri and Qi Guo, researchers at Rutgers University, defined the **role mining problem** at SACMAT (the Association for Computing Machinery's Symposium on Access Control Models and Technologies): discover an optimal set of roles from existing user permissions, meaning the smallest set of roles that exactly reproduces the current user-permission table. They proved it is **NP-complete** by reducing the known set basis problem to it. NP-complete means no known algorithm solves every instance quickly, so real tools use heuristics: they generate candidate roles and pick good ones greedily.

The input is a matrix: one row per user, one column per permission, a 1 where the user holds it. Roles show up as blocks of 1s that many rows share.

**Animation: Six users, seven permissions: what a miner sees**
1. The raw table: 26 grants across 6 users. Nobody wrote down why any of them exist.
2. Candidate role 1: ledger, mail, pay, wiki, held in full by dee, eli and fay. Assigning it explains 12 grants at once.
3. Candidate role 2: crm, mail, quotes, wiki, held by ana, ben and cy. Another 12 grants explained.
4. Two grants fit no role: cy's ledger and fay's db. These exceptions are the most interesting output of the whole exercise.

```
from itertools import combinations
UP = {  # user -> permissions they hold today
    "ana": {"mail", "wiki", "crm", "quotes"},
    "ben": {"mail", "wiki", "crm", "quotes"},
    "cy":  {"mail", "wiki", "crm", "quotes", "ledger"},
    "dee": {"mail", "wiki", "ledger", "pay"},
    "eli": {"mail", "wiki", "ledger", "pay"},
    "fay": {"mail", "wiki", "ledger", "pay", "db"},
}
# candidate roles: every user's set and every pairwise intersection
cands = {frozenset(s) for s in UP.values()}
cands |= {frozenset(a & b) for a, b in combinations(UP.values(), 2) if a & b}

todo = {(u, p) for u, ps in UP.items() for p in ps}   # pairs to explain
roles = []
while todo:
    # a role may go only to users who already hold ALL of its permissions
    def gain(r):
        return sum((u, p) in todo for u, ps in UP.items() if r <= ps for p in r)
    best = max(cands, key=lambda r: (gain(r), len(r), sorted(r)))
    if gain(best) < 4:            # too little left to explain: stop
        break
    users = [u for u, ps in UP.items() if best <= ps]
    roles.append((sorted(best), users))
    todo -= {(u, p) for u in users for p in best}

for i, (perms, users) in enumerate(roles, 1):
    print(f"role {i}: {perms} -> {users}")
print("left as direct grants:", sorted(todo))

# output:
# role 1: ['ledger', 'mail', 'pay', 'wiki'] -> ['dee', 'eli', 'fay']
# role 2: ['crm', 'mail', 'quotes', 'wiki'] -> ['ana', 'ben', 'cy']
# left as direct grants: [('cy', 'ledger'), ('fay', 'db')]
```
*Python. A greedy miner: candidates are users' own sets and pairwise intersections; it repeatedly picks the candidate that explains the most remaining grants. Output is from running the script.*

Two roles plus two exceptions now describe 26 grants. Notice what the miner did *not* do: it never gave a role to someone who lacked any of its permissions (`r <= ps`), so mining never adds access. But it also cannot tell good access from bad. It found what exists.

That is why the exceptions matter. Is cy's ledger access a real need, or a leftover from a move (lesson 2)? Does fay need the database? Mining turns 26 unexplained grants into two questions an owner can answer in a minute. The mined roles also need an owner's sign-off before they become official, because they encode today's reality, mistakes included. In practice the two methods meet in the middle: mine candidates, then engineer them with the business.

**Predict:** Suppose ana and ben also held ledger, left over from earlier jobs in finance, just like cy. Re-run the same miner. What do you expect it to do with ledger?

*Answer:* It bakes the leftover into the roles. Running the script with that change gives:

```
role 1: ['ledger', 'mail', 'wiki'] -> ['ana', 'ben', 'cy', 'dee', 'eli', 'fay']
role 2: ['crm', 'ledger', 'mail', 'quotes', 'wiki'] -> ['ana', 'ben', 'cy']
left as direct grants: [('dee', 'pay'), ('eli', 'pay'), ('fay', 'db'), ('fay', 'pay')]
```

Ledger is now part of the *sales* role. Once that role is approved, every future sales joiner gets ledger by design. The real finance role also vanishes: pay is left as three direct grants. Mining finds patterns, including the pattern of a common mistake, so owners must validate roles before adopting them.

> **key:** Role mining compresses what exists; it does not judge it. Use it to find candidate roles and, above all, the exceptions, then have owners confirm each role before it governs new joiners.

**Quiz:** Why do role-mining tools use heuristics such as greedy selection instead of always finding the minimal set of roles?
A. Because minimal role sets are always insecure
B. Because Vaidya, Atluri and Guo showed the role mining problem is NP-complete, so exact solutions do not scale
C. Because RBAC forbids more than ten roles
D. Because the user-permission matrix is secret

*Answer:* B. Because Vaidya, Atluri and Guo showed the role mining problem is NP-complete, so exact solutions do not scale. The 2007 SACMAT paper proved RMP NP-complete by reduction from the set basis problem. Large real matrices therefore need approximate methods.

**Quiz:** A mined role for the support team includes the permission to delete customer accounts, because most support staff happen to hold it today. What should happen before the role is adopted?
A. Adopt it: mining reflects what people use
B. Remove the support team from RBAC entirely
C. The role owner checks each permission against the job; holding something widely is not evidence it is needed
D. Split the role so each person has a personal role

*Answer:* C. The role owner checks each permission against the job; holding something widely is not evidence it is needed. Mining reproduces current access, including widespread over-provisioning. An owner must validate the role. Personal roles would recreate the original mess.

## Lesson 6: Separation of duties: toxic combinations and two-person control

Some tasks are safe only when two different people do the parts. If one person can create a new supplier in the finance system *and* approve payments, they can invent a supplier and pay it. Neither permission is dangerous alone; the pair is. Practitioners call such pairs **toxic combinations**.

NIST SP 800-53 control **AC-5, Separation of Duties**, asks organisations to identify the duties that must be separated and to define access to support that. Its guidance explains the purpose: separation addresses the potential for abuse of authorised privileges and reduces the risk of malicious activity *without collusion*, meaning one person can no longer do it alone; two would have to conspire. The guidance gives a security example too: security staff who administer access control should not also administer the audit functions that would record their actions.

Ravi Sandhu, David Ferraiolo and Richard Kuhn, the researchers behind the NIST RBAC model, describe separation of duties (SOD) as a time-honoured technique, practised long before computers, that spreads the responsibility and authority for an action over multiple users. Their model names two kinds:

- **Static SOD**: enforced at assignment time. Two conflicting roles may never be assigned to the same user.
- **Dynamic SOD**: enforced at activation time. A user may hold both roles but may not use both in the same session.

Static SOD is simpler to reason about and to audit. Dynamic SOD suits small teams where people must cover for each other, at the cost of needing the system to track sessions carefully.

**Animation: One person or two: the supplier payment path**
1. Raj holds both permissions. Raj can create a fake supplier and approve its invoice. Nothing technical stops it, and nobody else is involved.
2. Split the duties: Raj creates suppliers, Mo approves payments. A fake supplier now needs Mo to approve its payment, so fraud needs collusion.
3. AC-5's own example: whoever administers access control should not also administer the audit log. Applied here, the log of payment approvals has a separate administrator, so a misused approval leaves a record the approver cannot erase.

```
# Conflicting pairs: holding both lets one person finish a risky task alone
SOD_RULES = [
    ("vendor:create",    "payment:approve", "could pay a fake vendor"),
    ("user:grant-admin", "audit-log:delete", "could cover own tracks"),
    ("code:merge",       "deploy:prod-approve", "could ship unreviewed code"),
]
HOLDINGS = {
    "ana": {"vendor:create", "invoice:view"},
    "raj": {"vendor:create", "payment:approve"},     # existing violation
    "sam": {"user:grant-admin"},
}

def conflicts(perms):
    return [(a, b, why) for a, b, why in SOD_RULES if a in perms and b in perms]

# detective: scan what people already hold
for user, perms in HOLDINGS.items():
    for a, b, why in conflicts(perms):
        print(f"VIOLATION {user}: {a} + {b} ({why})")

# preventive: check a request BEFORE granting it
def request(user, perm):
    clash = conflicts(HOLDINGS[user] | {perm})
    if clash:
        a, b, _ = clash[0]
        return f"DENY {user} {perm}: conflicts with {b if perm == a else a}"
    HOLDINGS[user].add(perm)
    return f"GRANT {user} {perm}"

print(request("ana", "payment:approve"))
print(request("sam", "audit-log:delete"))
print(request("sam", "invoice:view"))

# output:
# VIOLATION raj: vendor:create + payment:approve (could pay a fake vendor)
# DENY ana payment:approve: conflicts with vendor:create
# DENY sam audit-log:delete: conflicts with user:grant-admin
# GRANT sam invoice:view
```
*Python. The same rule list runs two ways: detective (scan what people already hold) and preventive (check a request before granting it). Output is from running the script.*

Both modes matter. **Preventive** checks stop new violations at request time, as in the last three lines. **Detective** scans find violations that already exist, from before the rules were written or from grants made outside the request process, like Raj's.

Sometimes a violation cannot be removed: a three-person company has nobody else to approve payments. Then you add a **mitigating control** and write it down: someone outside the duty reviews every payment report weekly, or the bank requires a second signature above a threshold.

For the most dangerous actions, the strongest form is **two-person control**: the action itself needs two people at the time it happens. The NYDFS report on Twitter suggests exactly this for high-risk functions, requiring approval by a second employee before the action, so compromising one employee's access is not enough. Microsoft's privileged access guidance likewise recommends a second person in business-critical workflows to raise the cost of insider collusion.

> **key:** Separation of duties makes misuse require collusion. Write the conflicting pairs down, check requests against them (preventive), scan existing access (detective), and add a mitigating control wherever a split is impossible.

**Quiz:** A user may hold both the 'payment requester' and 'payment approver' roles, but the system refuses to let them approve a payment in a session where they requested it. Which kind of separation of duties is this?
A. Static, because it is decided when roles are assigned
B. Dynamic, because it is enforced when roles are used in a session
C. Neither: holding both roles always violates SOD
D. Discretionary access control

*Answer:* B. Dynamic, because it is enforced when roles are used in a session. Sandhu, Ferraiolo and Kuhn distinguish static SOD (based on user-role assignment) from dynamic SOD (based on role activation). Holding both but not using both together is dynamic.

**Quiz:** Why does AC-5's guidance say people who administer access control should not also administer audit functions?
A. Because audit logs are too large for one team
B. Because someone who grants themselves access could otherwise also erase the record of doing so
C. Because audit tools need a different operating system
D. Because access administrators are always contractors

*Answer:* B. Because someone who grants themselves access could otherwise also erase the record of doing so. Separating the two means misuse of access administration still leaves a record that the same person cannot remove. One person would need both duties, or a colluder, to hide it.

## Lesson 7: Privileged access: why admin rights differ, and the Snowden case

Most accounts can damage what one person can see. A few can damage everything: the domain administrator who can reset any password, the cloud administrator who can delete every account, the database administrator who can read every row, the person who manages the backup system. NIST's glossary defines a **privileged account** as a system account with the authorizations of a privileged user, and SP 800-53 **AC-6(5)** says to restrict privileged accounts to specific named personnel or roles.

Privileged access is not only people. A service account that the backup software uses to read every server is privileged too (lesson 12). So is anyone who can change *who* is privileged: whoever administers the PAM tool, the identity provider or the group that grants admin rights.

Three rules follow from the NIST controls:

- **Fewer.** Count privileged accounts and drive the number down (AC-6(5)).
- **Separate.** **AC-6(2)** says users with privileged accounts use non-privileged accounts for non-security work. The administrator reads email as ana, and administers as a separate ana-admin account, so a phishing email lands on an account with no admin rights.
- **Scrutinised.** NIST SP 800-207, the zero trust architecture standard, says users with special privileges, such as developers or system administrators, require additional scrutiny when being assigned attributes or roles, and that logs and audit actions should be used to identify their access behaviour patterns.

The biggest structural problem is **standing privilege**: rights that are on all the time, whether or not anyone is using them. A stolen admin password is useful at 03:00 on a Sunday because the rights behind it never switch off.

**Animation: Hours per week that one admin's rights are live**
1. Standing privilege is live all 168 hours of the week, whatever the admin does. Just-in-time rights are live only during activations: at 3 activations of 2 hours, 6 hours.
2. Longer windows erode the benefit: at 8 hours per activation and 20 activations, rights are live 160 of 168 hours. Just-in-time access with day-long windows is standing privilege with extra steps.
3. Simplified model: it counts exposure time only. Lessons 10 and 11 add what also matters, such as which device the session runs on and who approved it.

```
HOURS_PER_WEEK = 24 * 7
admins = 12

standing = admins * HOURS_PER_WEEK            # admin rights live all week
activations, hours_each = 3, 2                # JIT: 3 windows of 2 h per admin
jit = admins * activations * hours_each

print("standing admin-hours/week:", standing)
print("JIT admin-hours/week:     ", jit)
print(f"reduction: {1 - jit / standing:.1%}")
# chance a stolen admin session lands inside a live window, if theft
# time is uniform over the week (a simplification)
print(f"P(window open at a random hour): {activations * hours_each / HOURS_PER_WEEK:.1%}")

# output:
# standing admin-hours/week: 2016
# JIT admin-hours/week:      72
# reduction: 96.4%
# P(window open at a random hour): 3.6%
```
*Python. Twelve admins with standing rights versus three 2-hour activations each. The last line assumes theft happens at a uniformly random hour, a deliberate simplification. Output is from running the script.*

**Real case: Edward Snowden and the NSA, 2013.** In June 2013 Edward Snowden, then a contractor for the NSA (US National Security Agency), carried out what the House committee calls the largest and most damaging public release of classified information in US intelligence history. The House Permanent Select Committee on Intelligence (HPSCI) reviewed the case for two years. Its unclassified summary (September 2016) says Snowden removed more than 1.5 million classified documents from NSA networks.

For identity governance, three of the committee's findings matter. Snowden obtained colleagues' security credentials through misleading means; **abused their access as a systems administrator** to search co-workers' personal network drives; and began mass downloading two weeks after being reprimanded in a workplace dispute in 2012. Its [highlights document](https://intelligence.house.gov/uploadedfiles/snowden_report_highlights.pdf) dates the start of the mass downloading to 12 July 2012, eight months before the March 2013 testimony Snowden later called the breaking point.

What changed afterwards was a privileged access programme. A Department of Defense Inspector General audit (report DODIG-2016-129, August 2016, released in redacted form in 2017) looked at seven of NSA's **Secure-the-Net** initiatives, aimed at malicious insiders. According to Nextgov (a US government tech news site), NSA had implemented two-person access controls for data centres and machine rooms and two-stage authentication for administrators (not yet for all high-level ones), but had not fully implemented technology to oversee privileged user activity, nor reduced the number of privileged users and authorised data transfer agents. The inspector general recommended automated, technology-based monitoring of all administrators. The HPSCI summary, a month later, said NSA had yet to effectively implement its post-Snowden security improvements.

Map that to this course: fewer administrators (AC-6(5)), no credential sharing, two-person control (lesson 6), monitored privileged sessions (lesson 9) and someone other than the administrators reading those logs.

> **warn:** Administrators are trusted to touch everything, so their misuse looks like their job. Detection only works if privileged activity is logged somewhere the administrator cannot edit, and reviewed by someone else (AC-5 and AC-6(9), log the use of privileged functions).

**Quiz:** Ana is a domain administrator who also reads email and browses the web all day on the same account. Which NIST control does this break, and why does it matter?
A. AC-6(2): privileged users should use a non-privileged account for non-security work, so a phishing email does not land on an admin account
B. PS-4: Ana has not left the company
C. AC-2(3): Ana's account is not dormant
D. IA-5(7): there is no embedded password

*Answer:* A. AC-6(2): privileged users should use a non-privileged account for non-security work, so a phishing email does not land on an admin account. AC-6(2) separates everyday work from admin work. If the account that opens attachments is also a domain admin, any malware it runs starts with domain admin rights.

**Quiz:** The DoD Inspector General audit of NSA's post-Snowden initiatives found which privileged-access measures were not fully implemented?
A. Two-person access controls for data centres and machine rooms
B. Encryption of all classified documents at rest
C. Technology to oversee privileged user activity, and reducing the number of privileged users and data transfer agents
D. Background checks for all contractors

*Answer:* C. Technology to oversee privileged user activity, and reducing the number of privileged users and data transfer agents. Per the redacted DODIG-2016-129 as reported by Nextgov, two-person access to data centres and machine rooms was implemented; monitoring privileged users and shrinking their numbers were not. (Two-stage authentication was installed for administrators but, per the same report, not yet fully for high-level administrators.)

## Lesson 8: PAM vaults: check-out, rotation, and the Uber 2022 script

Imagine 400 servers, each with a root password, plus database admin passwords, network device passwords and cloud break-glass keys. Before PAM, these lived in spreadsheets, scripts and people's memories, rarely changed, and were known by everyone who had ever needed them once.

A **PAM vault** takes all of them into one encrypted store and changes how people use them. Microsoft's guidance on privileged access lists what PAM solutions typically do: simplify service account management and password rotation (which it calls critically important), provide workflows for just-in-time access, and record and monitor administrative sessions.

The core workflow is **check-out and check-in**:

1. Ana asks the vault for the root password of db1, citing a change ticket.
2. Policy decides: automatic for low-risk targets, or an approver must agree.
3. The vault releases the credential for a fixed window, or better, never shows it: it **injects** it into a session it opens for Ana (session brokering, next lesson).
4. When Ana checks in, or the window ends, the vault **rotates** the password. Whatever Ana saw is now useless.

The strongest form removes long-lived passwords entirely. The database secrets engine of HashiCorp Vault (a widely used secrets management tool) generates **dynamic credentials**: a new database user, created on request, with a lease (a time to live; the role in the docs example sets a default of one hour and a maximum of 24), revoked by Vault when the lease expires. Each service gets its own credentials, so the database username in a log points to one client.

**Animation: Check-out, injection and rotation**
1. Ana requests access to db1 and names the change ticket. Nobody holds the root password; only the vault does.
2. Policy requires approval for production databases. A second person agrees, and the decision is logged with the ticket.
3. The vault logs in to db1 on Ana's behalf and hands Ana the session, not the password. The session is recorded.
4. At check-in, or when 2 hours end, the vault sets a new random password on db1. Any copy that leaked during the window is dead.

```
$ vault read database/creds/my-role
Key                Value
---                -----
lease_id           database/creds/my-role/2f6a614c-4aa2-7b19-24b9-ad944a8d4de6
lease_duration     1h
lease_renewable    true
password           FSREZ1S0kFsZtLat-y94
username           v-vaultuser-e2978cd0-ugp7iqI2hdlff5hfjylJ-1602537260
```
*The example output from HashiCorp's database secrets engine documentation (not run here). The username is generated per request and the lease says when Vault will revoke it.*

A vault concentrates risk as well as control. Microsoft's guidance puts it plainly: PIM (privileged identity management) and PAM solutions typically store the credentials for most or all privileged roles in the organisation, which makes them a highly lucrative target. Whoever administers the vault administers everything in it.

**Real case: Uber, September 2022.** The authentication course covered how the attacker got in: a contractor's stolen password plus repeated MFA push prompts until one was accepted. What happened next is a PAM lesson. The Cyber Safety Review Board (CSRB, a US board, disbanded in January 2025, that reviewed major cyber incidents) report on Lapsus$ and related groups lists, among the ways these attackers escalated, "privileged credentials embedded in a PowerShell script, stored on a misconfigured network share", citing an analysis by CyberArk, a PAM vendor. CyberArk's account is that the share was readable by ordinary staff and the script held hard-coded administrator credentials for Uber's PAM system, from which the attacker could reach further secrets.

Uber's own update did not describe the script. It said the attacker reached other employee accounts that gave elevated permissions to tools including G-Suite and Slack, accessed an internal finance tool and Uber's dashboard on HackerOne (its bug bounty platform), and that Uber rotated keys to many internal services and locked down its codebase. So treat the script details as reported by the CSRB and CyberArk, not confirmed by Uber.

The pattern has a MITRE ATT&CK entry, **T1552.001, Unsecured Credentials: Credentials In Files**, and a NIST control, **IA-5(7)**: ensure that unencrypted static authenticators are not embedded in applications or other forms of static storage.

```
# VULNERABLE: the pattern the Uber reports describe. A script on a share
# that ordinary staff can read, holding a PAM administrator password.
$user = "pam-admin"
$pass = ConvertTo-SecureString "Winter-2019!" -AsPlainText -Force
$cred = New-Object System.Management.Automation.PSCredential($user, $pass)
Invoke-RestMethod -Uri "https://pam.corp.example/api/report" -Credential $cred

# FIXED: no secret in the file. The task runs as its own least-privilege
# identity, reads a credential scoped to read-only reporting from a vault
# at run time, and the vault rotates it.
$cred = Get-Secret -Name "pam-report-reader" -Vault "CorpVault"
Invoke-RestMethod -Uri "https://pam.corp.example/api/report" -Credential $cred
```
*PowerShell (Microsoft's scripting shell), not run here. The fix removes the secret from storage (IA-5(7)) and the admin rights from the job. Get-Secret comes from Microsoft's SecretManagement module, feature complete and archived; an identity needing no stored secret is better still.*

Why the fix works: the file now contains nothing worth stealing. The secret it fetches is scoped to read-only reporting, so even someone who runs the script gets a report, not the keys to the vault. And because the vault rotates it, a copy taken today expires.

**Defender view.**

- *Prevent*: scan shares and repositories for secrets; phishing-resistant MFA and a dedicated workstation (lesson 10) for vault administrators; no human or script holds vault admin rights by default.
- *Detect*: alert on logins to the vault's admin console, on bulk secret retrieval, and on secrets retrieved by identities that never did so before.
- *Respond*: if the vault is touched, assume every secret in it is exposed and rotate all of them, as Uber rotated keys across many internal services.

> **key:** A PAM vault turns many secrets into one, rotates them after use, and ideally never shows them to people. That makes the vault and its administrators the most valuable target you own: protect them as the top of the control plane.

**Quiz:** Why does rotating a privileged password at check-in matter even if the admin was fully trusted?
A. It makes the password longer
B. Any copy that leaked during the window, from a keylogger, a screenshot or a note, stops working
C. It is required for the session recording to start
D. It deletes the admin's account

*Answer:* B. Any copy that leaked during the window, from a keylogger, a screenshot or a note, stops working. Rotation limits the life of every copy. The admin's trustworthiness does not protect against malware on their device or a password pasted somewhere it should not be.

**Quiz:** After the Uber pattern, a team moves the PAM admin password from a script into an environment variable on the same file server. What is still wrong?
A. Nothing: environment variables are encrypted
B. PowerShell cannot read environment variables
C. The password is now too short
D. A static PAM admin secret is still stored where people and processes on that server can read it, and the job still runs with vault admin rights

*Answer:* D. A static PAM admin secret is still stored where people and processes on that server can read it, and the job still runs with vault admin rights. Moving a static secret to another readable place does not satisfy IA-5(7)'s intent, and the job still holds far more privilege than reporting needs. Remove the secret and the excess privilege.

## Lesson 9: Bastions, jump hosts and session brokering

If every administrator can reach every server directly, from any laptop, then every laptop is a path to every server, and there is no single place to watch admin traffic. The classic fix is to funnel administration through one guarded doorway.

A **jump server** (also **jump host**) is a machine administrators connect to first, and only from it onward to the servers they manage; the servers accept admin connections only from it. NIST's glossary, quoting the US Committee on National Security Systems, defines a **bastion host** as a special purpose computer on a network specifically designed and configured to withstand attacks. In practice the two names are used for the same role: the one hardened, exposed entry point for administration.

**Animation: Funnelling admin access through one doorway**
1. Before: the laptop reaches db1 directly. Any laptop could, so the servers' firewalls cannot tell admin traffic from an intruder's.
2. After: servers accept SSH only from the bastion's address. One door to harden, patch and require MFA at.
3. One door is also one place to log and record every privileged session, which AC-17(4) and AC-6(9) ask for.
4. The catch: the bastion now sees every admin session. If admins type passwords or park keys on it, compromising it yields all of them.

That last scene is Microsoft's main warning about such **intermediaries**. Its guidance calls jump servers used by administrators a host where many or all sensitive sessions pass through, enabling attackers to use standard credential-theft tools to steal and reuse credentials; VPNs and jump servers are frequently exposed and neglected, and an attacker needs only one unpatched service. The rule it states for every intermediary: it is a link in the chain and must sustain or improve the security of the session, so it needs secure configuration, rapid patching, endpoint detection and response (EDR), and strict control over who administers the intermediary itself.

Design so the bastion does not *hold* secrets. With SSH this is easy. `ssh -J bastion db1` (the ProxyJump option) makes an SSH connection to the bastion and then a TCP forwarding through it, so the end-to-end SSH session runs from the laptop to db1 and the private key never leaves the laptop, but the bastion sees only who connected, where and when, not what was typed. The ssh manual warns that the older habit, **agent forwarding** (`ssh -A`), lets anyone who can bypass file permissions on the remote host use your loaded keys, and suggests a jump host as the safer alternative.

```
# ~/.ssh/config on the admin workstation
Host bastion
    HostName bastion.corp.example
    User ana

Host db1
    HostName 10.20.0.15
    User db-admin
    ProxyJump bastion        # same as: ssh -J bastion db1
    ForwardAgent no          # never expose the agent to hosts on the way

# /etc/ssh/sshd_config on db1: trust the admin CA, not individual keys
TrustedUserCAKeys /etc/ssh/admin_ca.pub
AuthorizedPrincipalsFile /etc/ssh/principals/%u   # db-admin -> "db-admin"
RevokedKeys /etc/ssh/revoked.krl
```
*OpenSSH configuration. The client hops through the bastion without leaving keys on it; the server accepts only certificates from the admin CA whose principals match. Options are as documented in the OpenSSH manual pages.*

**Short-lived certificates instead of standing keys.** A plain SSH key in `authorized_keys` is standing privilege: it works until someone remembers to remove it. OpenSSH can instead trust a **certificate authority** (CA): `TrustedUserCAKeys` lists CA keys whose certificates sshd accepts, and `AuthorizedPrincipalsFile` lists the principal names, one of which must appear in the certificate. The CA signs a user's public key with a list of principals (roles), a validity window and options. The ssh-keygen manual notes that the key identifier given with `-I` is logged by the server whenever the certificate is used, so naming it after the change ticket links every login to a reason.

Below, the CA gives Ana a one-hour certificate for the `db-admin` principal with agent, port and X11 (the Unix graphical display system) forwarding off (real output from OpenSSH 10.3). The start is backdated to tolerate poorly synchronised clocks: ssh-keygen's source subtracts 59 seconds and rounds down to the minute, so here it starts 1 minute 45 seconds early.

```
$ ssh-keygen -s admin_ca -I ana-CHG-1042 -n db-admin -z 1042 -V +1h \
      -O no-agent-forwarding -O no-port-forwarding -O no-x11-forwarding ana.pub
Signed user key ana-cert.pub: id "ana-CHG-1042" serial 1042 for db-admin valid from 2026-11-13T23:14:00 to 2026-11-14T00:15:45

$ ssh-keygen -L -f ana-cert.pub
ana-cert.pub:
        Type: ssh-ed25519-cert-v01@openssh.com user certificate
        Public key: ED25519-CERT SHA256:nzzsX6bfPnQyKhnprbdAjM8f+dVRnQEeUCnpcbhtbG4
        Signing CA: ED25519 SHA256:e73H7hTeKSfLbDmtD6rLbVIqpTaQP6tJDavsbCjUs+I (using ssh-ed25519)
        Key ID: "ana-CHG-1042"
        Serial: 1042
        Valid: from 2026-11-13T23:14:00 to 2026-11-14T00:15:45
        Principals:
                db-admin
        Critical Options: (none)
        Extensions:
                permit-pty
                permit-user-rc
```
*Real output. In a PAM or just-in-time system, the CA signing step runs only after the request is approved (lesson 11), so the approval and the credential are the same event. To cut a certificate off early, list it in the RevokedKeys file.*

**Session brokering** goes one step further. Unlike ProxyJump, a PAM proxy terminates the admin's connection, opens a second connection to the target using a credential the admin never sees (injection, lesson 8), and records the session: keystrokes, commands, or screen video for RDP (Remote Desktop Protocol). NIST SP 800-53 **AC-17(4)** asks that privileged commands over remote access be authorised only in a format that provides assessable evidence, and **AC-6(9)** asks to log the execution of privileged functions. A recording that nobody can edit and somebody actually samples is that evidence.

**Defender view.** *Prevent*: servers accept admin protocols only from the bastion or broker; no passwords or keys stored on it; MFA at the bastion; patch it first. *Detect*: any admin login to a server from a source that is not the bastion is a high-severity alert; certificate key IDs in sshd logs that match no approved ticket. *Respond*: revoke the CA's trust or add certificates to the revocation list, and rotate anything that passed through a compromised intermediary.

**Quiz:** Why is `ssh -J bastion db1` safer than logging in to the bastion and then running `ssh -A` onward?
A. Because -J uses a stronger cipher
B. Because with -J the end-to-end session runs from the laptop and keys stay there, while -A lets anyone who controls the bastion use the forwarded agent's keys
C. Because -J disables logging on the bastion
D. Because -A only works with passwords

*Answer:* B. Because with -J the end-to-end session runs from the laptop and keys stay there, while -A lets anyone who controls the bastion use the forwarded agent's keys. The ssh manual says agent forwarding lets users who can bypass file permissions on the remote host use the local agent, and names a jump host (-J) as the safer alternative.

**Quiz:** A company adds a jump server and requires all admin RDP to pass through it. Admins type their domain admin passwords into RDP sessions launched from the jump server. What has the company created?
A. A host where every admin credential passes through, which attackers will target with credential-theft tools
B. A complete privileged access solution
C. A network that no longer needs patching
D. A way to make domain admin passwords expire

*Answer:* A. A host where every admin credential passes through, which attackers will target with credential-theft tools. Microsoft's guidance warns exactly about this: jump servers where many sensitive sessions pass let attackers steal and reuse credentials. Keep secrets off the intermediary and protect it as a privileged system.

## Lesson 10: Privileged access workstations and the clean source rule

A vault, a bastion and a one-hour certificate all assume the admin's own computer is trustworthy. If Ana's laptop runs an infostealer (malware that copies passwords, cookies and tokens), the attacker sees whatever Ana sees, and can act in Ana's sessions while Ana is logged in. Microsoft calls the rule behind this the **clean source principle**: the security of a session is limited by the security of the device it starts from. Its guidance says an attacker with control of the device can impersonate users on it or steal their credentials, undermining assurances on the account, on intermediaries like jump servers, and on the resources.

Microsoft's own PAM guidance is blunt about the limit: PAM capabilities mitigate some attacks but do not address device compromise; vendors who sell PAM as a silver bullet for device risk are, in Microsoft's incident experience, wrong.

A **privileged access workstation** (PAW) is Microsoft's name for a computer used only for privileged work. Its guidance defines three device levels:

- **Enterprise**: managed, with anti-malware and EDR; users can browse the web and install software.
- **Specialized**: users are not local administrators of their machine and can run only applications installed by IT.
- **Privileged (PAW)**: the highest level. It blocks the most common phishing vectors, email and general web browsing; web traffic is limited to an allowlist of admin sites; applications are controlled; disks are encrypted. Admins get a second, ordinary device for email and the web.

Microsoft's emergency access guidance (lesson 11) also says the people allowed to use break-glass accounts should do so from a PAW or a similar designated secure workstation.

Where does a PAW fit? Microsoft's **enterprise access model** sorts systems into planes: the **control plane** (identity systems that decide access for everything, "Tier 0" in Microsoft's older tier model for Active Directory, the Windows directory service), the **management plane** (enterprise-wide IT management) and the **data and workload plane** (applications and data). Its rule is to **enforce hierarchy**: prevent control of higher planes from lower planes. A control-plane admin working from an ordinary laptop breaks that rule, because the laptop sits in the lowest plane.

Zero trust gives the vocabulary to design the whole admin path. NIST SP 800-207 defines a **policy engine** (PE), which makes the decision to grant, deny or revoke; a **policy administrator** (PA), which executes it by setting up or shutting down the path and generating any session-specific credential; and a **policy enforcement point** (PEP), which enables, monitors and terminates the connection. Together PE and PA play the role of the policy decision point (PDP) from the access control course.

**Animation: A zero trust admin path: who decides, who issues, who enforces**
1. Ana asks from the PAW to administer a control-plane server. The PEP in front of it lets nothing through on its own.
2. The policy engine decides from signals: is Ana an active employee in an admin role, is the device a healthy PAW, is there an approved just-in-time request?
3. The policy administrator carries out the decision: it issues a one-hour certificate and opens the path at the PEP. The session reaches the server.
4. The same request from Ana's email laptop fails the device check. Same person, same approval, wrong source: denied.

```
# A toy policy engine (PE) for admin sessions: every input must pass
def decide(req):
    reasons = []
    if req["device"] != "paw":
        reasons.append("not a privileged access workstation")
    if not req["phishing_resistant_mfa"]:
        reasons.append("MFA is not phishing-resistant")
    if req["target_tier"] == 0 and not req["jit_approved"]:
        reasons.append("no approved just-in-time request")
    if req["device_health"] != "compliant":
        reasons.append("device not compliant")
    return ("ALLOW", []) if not reasons else ("DENY", reasons)

base = {"device": "paw", "phishing_resistant_mfa": True, "target_tier": 0,
        "jit_approved": True, "device_health": "compliant"}
print(decide(base))
print(decide({**base, "device": "laptop"}))
print(decide({**base, "jit_approved": False, "phishing_resistant_mfa": False}))

# output:
# ('ALLOW', [])
# ('DENY', ['not a privileged access workstation'])
# ('DENY', ['MFA is not phishing-resistant', 'no approved just-in-time request'])
```
*Python. A toy policy engine for admin sessions. Every check is independent and the answer is deny unless all pass, so a stolen approval from the wrong device still fails. Output is from running the script.*

The phishing-resistant MFA check is the one the authentication course explained: a passkey or security key is bound to the real site, so a phishing proxy cannot relay it. The Cyber Safety Review Board's Lapsus$ report (lesson 8) recommends requiring a phishing-resistant MFA event, such as a FIDO2 key, for each sensitive transaction, naming "using privileged access in the infrastructure, for example to raise privileges to Administrator" as an example.

**Defender view.** *Prevent*: PAWs for control-plane admins, separate admin accounts usable only from PAWs, phishing-resistant MFA at every elevation. *Detect*: admin accounts signing in from non-PAW devices, which device management and the IdP's sign-in log both show. *Respond*: treat an admin credential used from an unknown device as a compromise of that account and of the device it came from.

> **key:** Session security cannot exceed device security. PAM, bastions and JIT protect the path; the PAW protects its start. Decide at a policy engine using identity, device and approval together, issue short-lived credentials, and enforce at one point.

**Quiz:** An admin uses JIT approval and a PAM-brokered session, but launches them from a daily laptop used for email. An infostealer runs on that laptop. What is the gap?
A. None: PAM brokers the session so the laptop does not matter
B. The JIT approval was too long
C. The device: malware can act inside the admin's live sessions and steal tokens, which PAM cannot see or stop
D. The bastion's certificate was not signed

*Answer:* C. The device: malware can act inside the admin's live sessions and steal tokens, which PAM cannot see or stop. Microsoft's guidance says PAM does not address device compromise. An attacker controlling the workstation uses the admin's access while the admin is logged in. Hence the PAW and the clean source principle.

**Quiz:** In NIST SP 800-207's terms, which component generates the session-specific credential and tells the enforcement point to open the path?
A. The policy administrator (PA)
B. The policy engine (PE)
C. The policy enforcement point (PEP)
D. The subject's device

*Answer:* A. The policy administrator (PA). SP 800-207: the PE makes and logs the decision; the PA executes it, generating any session-specific credential and configuring the PEP; the PEP enables, monitors and terminates the connection.

## Lesson 11: Just-in-time admin and break-glass accounts

**Just-in-time** (JIT) access makes privilege something you switch on for a task and off afterwards. Microsoft's Privileged Identity Management (PIM) documentation gives the vocabulary that most products now share:

- **Eligible**: the user holds no power yet but may **activate** the role by performing actions such as MFA, giving a business justification, or getting approval.
- **Active**: the user holds the role's privileges now, without doing anything.
- **Time-bound**: an assignment valid only between start and end dates; an activation also lasts only a configured period.

The documentation makes one point that is easy to miss: there is no difference in the access an eligible or a permanent assignment gives once active. The difference is that people do not hold it when they do not need it. The plot in lesson 7 showed what that is worth.

The pattern is vendor-neutral. Cloud consoles, PAM products and home-grown tools all implement the same loop: an eligible person asks, with a reason; policy (and sometimes an approver) decides; a time-limited grant or certificate is issued; it expires on its own; everything is logged. PIM's feature list adds the governance pieces: notifications when privileged roles are activated, access reviews of who is eligible, and downloadable audit history.

The script below is a toy JIT broker that enforces the rules that matter: only eligible people, only with a ticket, never self-approved, capped duration, automatic expiry.

```
ELIGIBLE = {("ana", "db-admin"), ("ben", "db-admin")}   # may ACTIVATE, holds nothing
MAX_HOURS = 2
active = {}                                             # (user, role) -> expiry hour

def activate(user, role, hours, ticket, approver, now):
    if (user, role) not in ELIGIBLE:
        return "DENY: not eligible"
    if not ticket:
        return "DENY: justification (ticket) required"
    if approver == user:
        return "DENY: cannot approve own request"
    hours = min(hours, MAX_HOURS)
    active[(user, role)] = now + hours
    return f"ACTIVE until t={now + hours} ({ticket}, approved by {approver})"

def allowed(user, role, now):
    exp = active.get((user, role))
    if exp is not None and now >= exp:
        del active[(user, role)]                        # expiry removes it
        print(f"  t={now}: {user}/{role} expired and was removed")
        return False
    return exp is not None

print(activate("ana", "db-admin", 8, "CHG-1042", "ana", now=9))
print(activate("ana", "db-admin", 8, "CHG-1042", "ben", now=9))
print("t=10 allowed:", allowed("ana", "db-admin", 10))
print("t=11 allowed:", allowed("ana", "db-admin", 11))
print("t=11 cy:", activate("cy", "db-admin", 1, "CHG-1043", "ben", now=11))

# output:
# DENY: cannot approve own request
# ACTIVE until t=11 (CHG-1042, approved by ben)
# t=10 allowed: True
#   t=11: ana/db-admin expired and was removed
# t=11 allowed: False
# t=11 cy: DENY: not eligible
```
*Python. Ana asks for 8 hours and gets the 2-hour maximum, but only after someone else approves. Expiry is checked on use, so nothing has to remember to remove it. Output is from running the script.*

**Animation: A day of privileged access: JIT windows and one break-glass event**
1. All day, Ana and Ben are only eligible: no admin rights exist for an attacker to use.
2. 09:00 Ana activates for CHG-1042, approved by Ben, capped at 2 hours. At 11:00 it expires without anyone acting.
3. 20:00 the identity provider is down and nobody can sign in or activate. An emergency account is used. Its sign-in fires a critical alert immediately.
4. Next morning a post-mortem confirms why the account was used and what it did. Use is rare, loud and reviewed.

JIT has its own failure modes:

- **Windows that are too long** quietly turn into standing privilege (lesson 7).
- **Weak activation**: if activating needs only a push approval, a phished admin activates for the attacker. Require phishing-resistant MFA at activation.
- **Locking yourself out.** Microsoft lists a real trap in Entra ID, its cloud directory: if every Global Administrator (the all-powerful role) and Privileged Role Administrator (the role that manages role assignments) assignment is eligible, activation requires approval, and no approvers are left, then nobody can approve anything and the tenant (the organisation's whole directory) is effectively locked.

That last trap is why every JIT design needs a planned way around it.

**Break-glass accounts** (emergency access accounts) are the planned way in when normal admin paths fail: the identity provider is down, MFA is unreachable, or approvals are deadlocked. NIST SP 800-53 lists emergency accounts among the types meant for short-term use and among those organisations may wish to prohibit because of their risk. Microsoft's checklist for its cloud directory:

- At least **two** accounts, **cloud-only**, not dependent on federation (sign-in handed to another identity provider) or on-premises systems.
- **Phishing-resistant** sign-in (FIDO2 security key or certificate), different from normal admin methods.
- **Excluded** from Conditional Access policies (Microsoft's rules that allow or block a sign-in based on device, location or risk) that could block them, because the strong credential is their protection.
- Not tied to one person; credentials kept in separate, secure, fireproof locations.
- **Alert on every sign-in**, and run a post-mortem after each use.
- **Validate at least every 90 days**, and change safe combinations when someone with access leaves.

> **warn:** A break-glass account that nobody monitors is just a permanent, policy-exempt Global Administrator. Its safety comes entirely from being rare, strongly authenticated, loudly alerted and regularly tested.

**Quiz:** A tenant makes every Global Administrator and Privileged Role Administrator assignment eligible, requires approval to activate, and the only approvers have left the company. What happens, and what prevents it?
A. Activation is approved automatically after 24 hours
B. Nobody can activate, so administration is locked; tested break-glass accounts with permanently active rights prevent it
C. HR can approve activations instead
D. The eligible users become active automatically

*Answer:* B. Nobody can activate, so administration is locked; tested break-glass accounts with permanently active rights prevent it. Microsoft documents this exact lockout. Its emergency access guidance makes break-glass accounts permanently active Global Administrators, outside the approval flow, protected by phishing-resistant credentials and alerting.

**Quiz:** Why does Microsoft recommend excluding emergency access accounts from conditional access policies that could block sign-in?
A. Because conditional access does not apply to administrators
B. Because exclusions make the accounts faster
C. To save licences
D. Because a policy needing, say, a compliant device or a working MFA service could block them in the very outage they exist for; their strong credential and alerting protect them instead

*Answer:* D. Because a policy needing, say, a compliant device or a working MFA service could block them in the very outage they exist for; their strong credential and alerting protect them instead. The accounts must work when other systems are failing. Their protection comes from a strong, separate credential, secure storage, alerting on every use and regular tests.

## Lesson 12: Service accounts and non-human identities

Many identities are not people: the service account the backup system logs in as, the API key a script uses, the token an integration holds, the OAuth app connected to email, the identity a CI/CD pipeline (continuous integration and delivery) runs under, and increasingly AI agents. NIST SP 800-207 calls them **NPEs** (non-person entities) and gives service accounts as the example; industry now says **non-human identities** (NHIs).

They break the governance model of lessons 2 to 4 in specific ways. They have **no HR record**, so no joiner, mover or leaver event ever fires. Their **owner** leaves and nobody inherits them. Their **secrets are long-lived**, because rotating them might break something. They are often **over-privileged** because nobody knew what they needed. And people **log in as them** to get around controls on their own accounts.

OWASP's **Non-Human Identities Top 10 (2025)** names these risks:

- NHI1 Improper Offboarding
- NHI2 Secret Leakage
- NHI3 Vulnerable Third-Party NHI
- NHI4 Insecure Authentication
- NHI5 Overprivileged NHI
- NHI6 Insecure Cloud Deployment Configurations
- NHI7 Long-Lived Secrets
- NHI8 Environment Isolation
- NHI9 NHI Reuse
- NHI10 Human Use of NHI

The first item is the leaver problem from lesson 3, for identities that never had a leaving date.

**Real case: Cloudflare, Thanksgiving 2023.** In October 2023 Okta, an identity provider Cloudflare uses, was breached, and some Cloudflare credentials leaked. Cloudflare's post says it "failed to rotate one service token and three service accounts (out of thousands)", because it was mistakenly believed they were unused: a token for Moveworks (an AI help-desk tool) with remote access to Cloudflare's Atlassian server (Confluence wiki, Jira bug tracker, Bitbucket code host), a service account of Smartsheet (a work-management tool) with admin access to Jira, a Bitbucket account, and an AWS (Amazon Web Services) environment with no customer data.

An attacker Cloudflare believes was a nation-state began probing on 14 November and, from 15 November, used them to reach its wiki and bug tracker, created an account that looked like a normal user, and downloaded 76 source code repositories to the Atlassian server. Cloudflare detected the attacker on 23 November; its "Code Red" response rotated more than 5,000 credentials. No customer data or systems were affected.

**Animation: Cloudflare 2023: four credentials that were believed unused**
1. Okta's breach leaks a set of Cloudflare credentials. Cloudflare starts rotating all of them.
2. One service token and three service accounts are skipped because they look unused. Unused but valid is still valid.
3. From 15 November the attacker uses the Moveworks token and the Smartsheet account to reach the wiki and Jira and, a week later, the Bitbucket account for source code.
4. 23 November: Cloudflare detects it. Code Red rotates more than 5,000 credentials, this time without exceptions.

**Real case: Internet Archive, October 2024.** [BleepingComputer](https://www.bleepingcomputer.com/news/security/internet-archive-breached-again-through-stolen-access-tokens/), a security news site, reported the attacker's claim of starting from a GitLab (code hosting) configuration file left on a development server, and confirmed that token was exposed from at least December 2022, though rotated repeatedly. An attacker email sent on about 20 October 2024 via the Archive's Zendesk help desk claimed many API keys from its GitLab secrets were still not rotated, and that a Zendesk token reached more than 800,000 support tickets sent to info@archive.org since 2018. These are the attacker's claims, but the mail passed SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail) and DMARC (Domain-based Message Authentication, Reporting and Conformance), the checks that mail came from the domain's own systems, so it really came through the Archive's Zendesk.

Both cases are the same failure: a secret that should have been dead was still alive, because nobody owned the job of killing it.

```
from datetime import date
TODAY = date(2026, 11, 13)
STAFF = {"lee", "mo"}                     # current employees (from HR)

# inventory of non-human identities: owner, secret age, last use, scope
NHI = [
    {"id": "svc-backup",     "owner": "lee",  "created": date(2026, 9, 1),
     "last_used": date(2026, 11, 12), "scope": "backup:write"},
    {"id": "token-helpdesk", "owner": "raj",  "created": date(2022, 12, 5),
     "last_used": date(2026, 11, 11), "scope": "tickets:read-all"},
    {"id": "svc-wiki-sync",  "owner": None,   "created": date(2023, 3, 9),
     "last_used": None, "scope": "wiki:admin"},
]

def audit(n, max_age=90, idle=30):
    out = []
    if n["owner"] not in STAFF:
        out.append("no current owner")
    if (TODAY - n["created"]).days > max_age:
        out.append(f'secret {(TODAY - n["created"]).days} d old')
    if n["last_used"] is None or (TODAY - n["last_used"]).days > idle:
        out.append("unused: disable, then delete")
    if "admin" in n["scope"] or "all" in n["scope"]:
        out.append(f'broad scope {n["scope"]}')
    return out or ["ok"]

for n in NHI:
    print(f'{n["id"]:15}', "; ".join(audit(n)))

# output:
# svc-backup      ok
# token-helpdesk  no current owner; secret 1439 d old; broad scope tickets:read-all
# svc-wiki-sync   no current owner; secret 1345 d old; unused: disable, then delete; broad scope wiki:admin
```
*Python. An inventory audit for non-human identities. Every NHI gets an owner who is a current employee, a secret age, a last-used date and a scope. Output is from running the script.*

How to govern NHIs, using the course's toolkit:

- **Inventory with owners.** Every NHI has a human owner (Microsoft now requires a sponsor, an accountable user or group, for each AI agent identity, the same idea). When the owner leaves, ownership moves as part of their leaver process.
- **No static secrets where avoidable.** Prefer short-lived, automatically issued credentials (cloud workload identities, dynamic secrets from lesson 8, one-hour certificates from lesson 9).
- **Least privilege and separation.** One NHI per job and environment (NHI8, NHI9); scope it to what the job does.
- **Rotate on schedule and on events**: owner leaves, a vendor that held it is breached, a repository leaks. During an event, "probably unused" means rotate or disable, never skip.
- **No human use** (NHI10): interactive logins by a service account are an alert.

> **key:** Non-human identities have no leaving date, so give them an owner, an expiry and a last-used check. When a secret may be exposed, rotate all of them, including the ones you believe are unused: that belief is what Cloudflare's attacker used.

**Quiz:** During an incident response, a team decides not to rotate four service credentials because logs suggest they are unused. What does the Cloudflare case suggest?
A. Skipping is fine: unused credentials cannot be used
B. Rotate only the most privileged one
C. Rotate or disable them anyway; unused credentials stay valid, and an attacker who holds them can use them
D. Delete the logs to avoid confusion

*Answer:* C. Rotate or disable them anyway; unused credentials stay valid, and an attacker who holds them can use them. Cloudflare's post says it failed to rotate one token and three service accounts because they were mistakenly believed unused, and those four were what the attacker used.

**Quiz:** An engineer logs in interactively with the deployment service account because their own account lacks production rights. Which OWASP NHI risk is this, and why does it matter?
A. NHI10 Human Use of NHI: actions can no longer be tied to a person, and it bypasses the controls on the engineer's own account
B. NHI3 Vulnerable Third-Party NHI: the vendor is at fault
C. NHI6 Insecure Cloud Deployment Configurations: the cloud is misconfigured
D. It is not a risk if the password is strong

*Answer:* A. NHI10 Human Use of NHI: actions can no longer be tied to a person, and it bypasses the controls on the engineer's own account. Using a machine identity as a person breaks accountability and sidesteps the approval, MFA and review that apply to the engineer's own access.

## Lesson 13: Measuring identity hygiene, detecting abuse, and running the programme

"Our access is well governed" is not a measurement. A programme needs a few numbers that move when things get better or worse, computed from the same sources the earlier lessons used: HR, application account lists, review results, the PAM vault and the NHI inventory. Useful ones:

- **Time to deprovision**: hours from HR termination to the *last* account disabled, per leaver. Report the median and the worst cases (a high percentile such as the 95th), because one leaver with 400 hours of access is the Cash App story.
- **Orphan accounts**: accounts that match no HR record or NHI owner (lesson 3).
- **Dormant accounts**: enabled but unused for N days; AC-2(3) asks to disable accounts inactive for a defined period.
- **Standing privilege**: share of privileged role holders who are permanently active rather than eligible (lessons 7 and 11).
- **Review quality**: completion, revocation rate, and reviewers who approve everything (lesson 4).
- **SoD violations** open, and their age.
- **NHIs without a current owner**, and secrets older than the rotation policy (lesson 12).

```
from statistics import median, quantiles

# hours from HR termination to the LAST account being disabled, per leaver
deprov_hours = [0.5, 1, 1, 2, 3, 4, 6, 8, 26, 30, 72, 400]
accounts = {"total": 5200, "orphan": 37, "dormant_90d": 410}
privileged = {"standing": 46, "eligible_jit": 18}
review = {"items": 9800, "decided": 9310, "revoked": 286}

p95 = quantiles(deprov_hours, n=20, method="inclusive")[18]
print(f"leavers: median {median(deprov_hours)} h, p95 {p95:.0f} h, "
      f"max {max(deprov_hours)} h, over 24 h: "
      f"{sum(h > 24 for h in deprov_hours)}/{len(deprov_hours)}")
print(f"orphan accounts: {accounts['orphan']} "
      f"({accounts['orphan'] / accounts['total']:.1%}), "
      f"dormant 90 d: {accounts['dormant_90d']}")
share = privileged["standing"] / sum(privileged.values())
print(f"privileged roles held standing (not JIT): {share:.0%}")
print(f"review: {review['decided'] / review['items']:.0%} decided, "
      f"{review['revoked'] / review['decided']:.1%} revoked")

# output:
# leavers: median 5.0 h, p95 220 h, max 400 h, over 24 h: 4/12
# orphan accounts: 37 (0.7%), dormant 90 d: 410
# privileged roles held standing (not JIT): 72%
# review: 95% decided, 3.1% revoked
```
*Python. Hygiene metrics from sample data (invented numbers for illustration). The median looks healthy; the tail does not. Output is from running the script.*

**Animation: Hours from termination to last account disabled (12 leavers)**
1. The sample data from the script. The median is 5 hours, yet 4 of 12 leavers kept some access for more than a day, one for 400 hours.
2. Hypothetical after-state: the two applications without connectors are connected to SCIM, so those four leavers now finish in 2 to 5 hours. The tail is gone, the median barely moved.

Metrics tell you about hygiene; detections tell you about abuse happening now. The highest-value identity governance detections, each tied to a lesson:

- **A terminated identity authenticates or reads data anywhere** (lesson 3). Join sign-in and application logs to HR status.
- **Bulk downloads by people who have resigned** and are still working their notice period (lesson 3).
- **Privilege granted outside the governance process**: a role assignment or group change that matches no request. MITRE ATT&CK calls this **T1098, Account Manipulation**.
- **Valid accounts used in unusual ways** (ATT&CK **T1078, Valid Accounts**): an admin login from a non-PAW device, a server admin login not via the bastion (lessons 9 and 10).
- **PAM vault anomalies**: vault admin logins, bulk checkouts (lesson 8).
- **Any break-glass sign-in** (lesson 11).
- **Interactive logins by service accounts** (lesson 12).

**Responding to an insider or leaver incident** follows the incident response pattern, with identity-specific steps: disable every account and revoke every session and token at once (not one system at a time, which warns the person); preserve the application's own logs before they roll over; establish exactly what was accessed and copied; rotate shared secrets the person knew; involve HR and legal early; and notify as required, as Block did.

**Where to start** if none of this exists: (1) connect HR as the authoritative source and automate leavers for the applications holding sensitive data; (2) inventory privileged accounts and put them in a vault with rotation; (3) separate admin accounts and move them to JIT; (4) two tested break-glass accounts; (5) quarterly reviews of privileged and sensitive access; (6) an NHI inventory with owners. Roles, mining and SoD rules follow once the data is clean.

**Practice, legally.** Only test systems you own or are permitted to test.

- Build the admin path from lessons 8 to 10 in a local lab of two or three virtual machines: a bastion with `ProxyJump`, a server that trusts an SSH CA, one-hour certificates, and a `RevokedKeys` list, using the [OpenSSH ssh-keygen manual](https://man.openbsd.org/ssh-keygen).
- Run HashiCorp Vault in [dev server mode](https://developer.hashicorp.com/vault/docs/concepts/dev-server) on your own machine and follow its [dynamic database secrets tutorial](https://developer.hashicorp.com/vault/tutorials/db-credentials/database-secrets) to watch leases expire.
- Use the [OWASP Non-Human Identities Top 10](https://owasp.github.io/www-project-non-human-identities-top-10/2025/top-10-2025) as a checklist against your own projects' tokens and keys.
- [Blue Team Labs Online](https://blueteamlabs.online/) has defensive investigations in which you read authentication and account logs.

Platform depth lives in other courses: "Who runs the tenant: Entra roles, Global Administrator and PIM" in *Microsoft Entra ID and Microsoft 365 security*, "Tiered administration, Protected Users and LAPS" in *Active Directory and Kerberos attacks*, "Human access: LastPass 2022, Identity Center and break-glass" in *Cloud security architecture*, and "SCIM provisioning: creating and removing accounts in every app" in *SSO and federation*.

> **key:** Measure the tail, not just the median: one leaver with 400 hours of access matters more than a good average. Pair hygiene metrics (orphans, dormant, standing privilege, owners) with detections for terminated logins, out-of-process grants, vault and break-glass use.

**Quiz:** A dashboard shows a median time to deprovision of 5 hours. Why is that not enough to call leaver handling healthy?
A. Because medians are always wrong
B. Because the median hides the tail: a few leavers keeping access for days, often through applications without connectors, is where incidents like Cash App's come from
C. Because 5 hours is longer than NIST allows
D. Because time to deprovision should be measured in days

*Answer:* B. Because the median hides the tail: a few leavers keeping access for days, often through applications without connectors, is where incidents like Cash App's come from. In the sample, the median is 5 hours but 4 of 12 leavers kept access for over a day and one for 400 hours. Report high percentiles and the maximum, and fix the systems that cause the tail.

**Quiz:** A role assignment granting database admin appears in the logs with no matching access request or JIT activation. What is the best reading and response?
A. It is normal background activity; ignore it
B. It is a performance problem in the governance tool
C. Wait for the next quarterly review
D. An out-of-process grant (ATT&CK T1098, Account Manipulation): investigate who made it and why, remove it if unexplained, and check what the account did

*Answer:* D. An out-of-process grant (ATT&CK T1098, Account Manipulation): investigate who made it and why, remove it if unexplained, and check what the account did. Every grant should trace to a rule or request (lesson 1). A privileged grant outside the process is either a broken process or an attacker establishing access, and both need action now, not next quarter.

## Sources

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls (AC-2, AC-5, AC-6, PS-4, PS-5, IA-5)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-207: Zero Trust Architecture (2020)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf)
- [Microsoft Learn: What are lifecycle workflows? (joiner, mover, leaver)](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows)
- [Microsoft Learn: Microsoft Entra ID Governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
- [Microsoft Learn: What are access reviews?](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
- [Microsoft Learn: What is Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Microsoft Learn: Manage emergency access admin accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Microsoft Learn: Securing privileged access intermediaries](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-intermediaries)
- [Microsoft Learn: Why are privileged access devices important](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-devices)
- [Microsoft Learn: Enterprise access model](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model)
- [RFC 7643 and RFC 7644: SCIM core schema and protocol (2015)](https://www.rfc-editor.org/rfc/rfc7644)
- [Vaidya, Atluri and Guo: The role mining problem (SACMAT 2007)](https://scholarship.libraries.rutgers.edu/esploro/outputs/conferenceProceeding/The-role-mining-problem-finding-a/991031654849804646)
- [Sandhu, Ferraiolo and Kuhn: The NIST Model for Role-Based Access Control](https://csrc.nist.gov/CSRC/media/Projects/Role-Based-Access-Control/documents/RBACSTD-ACM.pdf)
- [OpenSSH manual pages: ssh-keygen (certificates), ssh and sshd_config](https://man.openbsd.org/ssh-keygen)
- [HashiCorp Vault: database secrets engine (dynamic credentials)](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [OWASP Non-Human Identities Top 10 (2025)](https://owasp.github.io/www-project-non-human-identities-top-10/2025/top-10-2025)
- [Block, Inc.: Form 8-K of 4 April 2022 (Cash App Investing)](https://www.sec.gov/Archives/edgar/data/1512673/000119312522095215/d343042d8k.htm)
- [Cyber Safety Review Board: Review of the attacks associated with Lapsus$ (2023)](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [Uber: Security update (September 2022)](https://www.uber.com/us/en/newsroom/security-update/)
- [CyberArk: Unpacking the Uber breach (2022, archived)](https://web.archive.org/web/20231208090126/https://www.cyberark.com/resources/blog/unpacking-the-uber-breach)
- [HPSCI: Executive summary of the review of the Snowden disclosures (2016)](https://documents.theblackvault.com/documents/defenseissues/hpsci_snowden_review_-_unclass_summary_-_final.pdf)
- [Nextgov: NSA still vulnerable to insider threats, watchdog found (DODIG-2016-129)](https://www.nextgov.com/digital-government/2017/06/nsa-still-vulnerable-insider-threats-watchdog-found/138806/)
- [NYDFS: Twitter investigation report (2020)](https://www.dfs.ny.gov/system/files/documents/2026/07/Twitter-Investigation-Report.pdf)
- [Cloudflare: Thanksgiving 2023 security incident](https://blog.cloudflare.com/thanksgiving-2023-security-incident/)
