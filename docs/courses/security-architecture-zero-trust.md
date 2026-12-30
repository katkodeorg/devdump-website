# Security architecture and zero trust

How architects place and justify controls: formal models from Bell-LaPadula to Brewer-Nash, Common Criteria assurance, BeyondCorp and NIST zero trust, ZTNA, microsegmentation, SASE and design reviews.

Security · Core · 16 lessons · about 205 minutes · https://devdump.katkode.com/courses/security-architecture-zero-trust

Why it matters: CISSP Domain 3 (security models, evaluation criteria, SASE) and CompTIA SecurityX/Security+ Security Architecture domain (19%) expect this; Biba/Clark-Wilson are absent from the existing 38 (grep: 0 hits); SASE/CASB/SD-WAN 0 hits.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md), [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Explain what a security architecture is, and apply the reference monitor's three requirements to any enforcement point
- Decide whether an access is allowed under Bell-LaPadula, Biba, Clark-Wilson and Brewer-Nash, and say where each lives today
- Read a Common Criteria claim (TOE, PP, ST, EAL, CCRA) and say what it does and does not prove
- Trace a request through BeyondCorp and the NIST SP 800-207 components, and compare criteria, score and contextual trust algorithms
- Explain why VPN appliances became a liability, and verify identity-aware proxy assertions so the proxy cannot be bypassed
- Plan microsegmentation from flow data in permissive mode, and compute blast radius before and after
- Place SASE, SSE, SD-WAN, SWG, CASB and FWaaS in a design, and rate maturity with CISA's Zero Trust Maturity Model
- Run a security design review and write findings with evidence, a fix and an owner

## Lesson 1: What security architecture is: where every control sits

The prerequisite courses each added one control to a small notes app: a login, an authorization check on every request, a least-privilege database role, a firewall rule, a threat model. Each was right on its own. **Security architecture** is the decision about where all of those controls sit, what each one trusts, and how they fit together so that nothing important is left between them.

NIST (the US National Institute of Standards and Technology) defines a system's security architecture, in SP 800-160 Vol. 1, as a set of views of the system that conveys "how the system is partitioned into security domains and makes use of security-relevant elements to enforce security policies within and between security domains". A **security domain** is a part of the system where one set of rules applies, so it lines up with the trust boundaries you drew in data flow diagrams.

An architect answers three questions for every design.

1. **Where are the domains?** Every place where trust changes: browser to API, API to database, vendor to company, laptop to network.
2. **Where are the enforcement points?** Each crossing needs something that checks the request and can say no.
3. **What must we trust?** The parts that, if they fail, break the policy for everyone.

The third question has an old name. The US Department of Defense's 1985 *Trusted Computer System Evaluation Criteria* (TCSEC) calls it the **trusted computing base** (TCB): the totality of the hardware, firmware and software protection mechanisms that together enforce a security policy. *Trusted* here means depended on, not trustworthy: the goal is to keep the TCB small enough to examine closely.

The enforcement point also has a classic name. In October 1972 a planning study for the US Air Force led by James P. Anderson, a computer security consultant, introduced the **reference monitor**: something that "enforces the authorized access relationships between subjects and objects". A **subject** is an active thing that asks (a user or a process); an **object** is what is asked for (a file, a record, an API). TCSEC quotes the three requirements the Anderson report set for any implementation of it:

- it must be **tamper proof**;
- it must **always be invoked**;
- it must be **small enough to be subject to analysis and tests**, the completeness of which can be assured.

You met these as design principles already: always invoked is complete mediation, small is economy of mechanism. The rest of this course keeps finding reference monitors under new names: an authorization middleware, a policy enforcement point, an identity-aware proxy.

```
AUDIT = []
POLICY = {("ana", "payroll.csv"): {"read"},
          ("bo", "payroll.csv"): {"read", "write"}}

def reference_monitor(subject, obj, mode):
    allowed = mode in POLICY.get((subject, obj), set())
    AUDIT.append((subject, obj, mode, "allow" if allowed else "deny"))
    return allowed

def open_file(subject, name, mode):
    if not reference_monitor(subject, name, mode):
        raise PermissionError(f"{subject} may not {mode} {name}")
    return f"handle:{name}:{mode}"

for who, mode in [("ana", "read"), ("ana", "write"), ("eve", "read")]:
    try:
        print(open_file(who, "payroll.csv", mode))
    except PermissionError as e:
        print("denied:", e)
print(len(AUDIT), "decisions logged; last:", AUDIT[-1])

# Output:
# handle:payroll.csv:read
# denied: ana may not write payroll.csv
# denied: eve may not read payroll.csv
# 3 decisions logged; last: ('eve', 'payroll.csv', 'read', 'deny')
```
*A toy reference monitor in Python: one function that every file open must pass, deny by default, and a log of every decision.*

**Animation: A reference monitor, and the side door that bypasses it**
1. Every request for an object goes through one checker. It allows only what the policy lists and refuses everything else.
2. Each decision, allow or deny, is written to an audit log. Because there is one checker, there is one log to read.
3. Months later someone adds an export feature that opens the file itself. The monitor is no longer always invoked, and the log never sees it.
4. The fix routes the export through the same monitor. The rule to remember: one door per object, and the door is the checker.

```
# Vulnerable: a feature added later reads the file itself
def export_report_vulnerable(subject, name):
    return f"contents of {name} for {subject}"   # no reference monitor call

# Fixed: the only way to a file is through the monitor
def export_report(subject, name):
    handle = open_file(subject, name, "read")    # mediated and logged
    return f"contents via {handle} for {subject}"

print(export_report_vulnerable("eve", "payroll.csv"))
try:
    print(export_report("eve", "payroll.csv"))
except PermissionError as e:
    print("denied:", e)
print(len(AUDIT), "decisions logged")

# Output:
# contents of payroll.csv for eve
# denied: eve may not read payroll.csv
# 4 decisions logged
```
*Vulnerable and fixed versions of the export feature, run after the code above. The fix works because the monitor is the only path to the object, so the deny and the log both happen.*

Architects rarely start from a blank page. A **reference architecture** is a reusable template: named components, what each does and how they connect, which a team adapts to its own system. This course uses three. NIST SP 800-207 (2020) gives the logical components of zero trust. NIST SP 1800-35 (June 2025) shows how to build it: NIST's National Cybersecurity Center of Excellence worked with 24 collaborators to build 19 example implementations from commercial products. CISA (the US Cybersecurity and Infrastructure Security Agency) publishes a Zero Trust Maturity Model to measure progress.

Before those, the course covers the older half of the discipline: formal security models, which state a policy as exact rules, and assurance, which asks how sure you can be that a mechanism follows them.

> **key:** Architecture is placement. For each trust boundary, name the enforcement point, check that nothing can go around it, and list what it depends on. Those dependencies are your trusted computing base, and they deserve the most scrutiny.

**Quiz:** A team adds a GraphQL endpoint that queries the database directly, while the REST routes all pass through the authorization middleware. Which reference monitor requirement does the new endpoint break?
A. Always invoked
B. Tamper proof
C. Small enough to analyse
D. Open design

*Answer:* A. Always invoked. The middleware is a reference monitor, and the new endpoint reaches the objects without calling it. Tamper proofing is about attackers modifying the checker; size is about whether it can be reviewed; open design is a separate Saltzer and Schroeder principle.

**Quiz:** Which of these belongs in the notes app's trusted computing base?
A. The CSS stylesheet for the login page
B. The marketing website on a separate host
C. The identity provider that signs session tokens, and the authorization middleware
D. Every user's laptop

*Answer:* C. The identity provider that signs session tokens, and the authorization middleware. The TCB is what enforces the policy: if the token signer or the authorization code fails, every access decision is wrong. Stylesheets and a separate marketing site do not enforce anything. Laptops are subjects to be checked, not part of the checker.

## Lesson 2: Bell-LaPadula: no read up, no write down

Tiny example: one computer holds a secret war plan and an unclassified bowling league table. An analyst cleared for SECRET uses it. What exact rules stop secrets leaking into the bowling table, even through a buggy or malicious program the analyst runs?

In the late 1960s time-sharing let many users share one expensive mainframe, and US defence agencies wanted to put data of different classifications on the same machine. In the summer of 1972 MITRE, a US non-profit that runs research centres for the government, started a task to describe "a mathematical model of security in computer systems". It fell to David Elliott Bell and Leonard LaPadula, and their model, published in MITRE reports from 1973 to 1976, carries their names. A **formal model** states a policy as precise rules about subjects and objects, so a design can be checked against them instead of argued about.

Every subject and object gets a **security label** with two parts:

- a **level** from an ordered list: UNCLASSIFIED, CONFIDENTIAL, SECRET, TOP SECRET (a subject's level is its *clearance*, an object's is its *classification*);
- a set of **categories** (also called compartments) such as NUCLEAR or CRYPTO, which express need-to-know: being SECRET does not entitle you to every SECRET topic.

One label **dominates** another when its level is at least as high and its categories include all of the other's. Labels ordered this way form a **lattice**, a mathematical structure in which any two elements have a least upper bound and a greatest lower bound; here, the lowest label that dominates both and the highest label both dominate.

$$
(L_1, C_1)\ \text{dom}\ (L_2, C_2) \iff L_1 \ge L_2 \ \wedge\ C_1 \supseteq C_2
$$
*Dominance: level at least as high, and every category of the other label. (SECRET, {NUCLEAR}) dominates (CONFIDENTIAL, {}) but not (SECRET, {CRYPTO}).*

The model's rules, as Bell described them in a 2005 retrospective:

- **Simple security property**: a subject may read an object only if the subject's label dominates the object's. No read up.
- **Star property** (`*-property`): a subject may write an object only if the object's label dominates the subject's. No write down. Bell recalls it as "a hard-to-name information flow property", and it kept a symbol for a name.
- **Discretionary security property**: on top of the labels, the subject must also be listed as having access to the object, the ordinary owner-controlled permission (discretionary access control).

Why forbid writing down if the analyst is trusted? Because programs act for users. Bell's own example: if a paragraph from the intelligence summary could be copied into the bowling scores, the system has lost control of it. A Trojan horse (a program that does something hidden alongside what it claims to do) running as the analyst could do exactly that.

```
LEVEL = {"UNCLASSIFIED": 0, "CONFIDENTIAL": 1, "SECRET": 2, "TOP SECRET": 3}

def dominates(a, b):
    """a dominates b: level at least as high AND every category of b."""
    return LEVEL[a[0]] >= LEVEL[b[0]] and set(b[1]) <= set(a[1])

def can_read(subject, obj):   # simple security property: no read up
    return dominates(subject, obj)

def can_write(subject, obj):  # *-property: no write down
    return dominates(obj, subject)

analyst = ("SECRET", {"NUCLEAR"})
files = {
    "memo":     ("CONFIDENTIAL", set()),
    "warplan":  ("TOP SECRET", {"NUCLEAR"}),
    "keys":     ("SECRET", {"CRYPTO"}),
    "bowling":  ("UNCLASSIFIED", set()),
    "summary":  ("SECRET", {"NUCLEAR"}),
}
for name, label in files.items():
    print(f"{name:8} read={can_read(analyst, label)!s:5} write={can_write(analyst, label)}")

# Output:
# memo     read=True  write=False
# warplan  read=False write=True
# keys     read=False write=False
# bowling  read=True  write=False
# summary  read=True  write=True
```
*A Bell-LaPadula checker. Reading needs the subject to dominate the object; writing needs the object to dominate the subject.*

**Animation: Checking five files for a SECRET, NUCLEAR analyst**
1. memo is CONFIDENTIAL with no categories. The analyst dominates it, so reading is allowed. Writing would move SECRET data down, so it is refused.
2. warplan is TOP SECRET, NUCLEAR. Reading up is refused. Writing up is allowed: the analyst may add to a higher file without seeing it.
3. keys is SECRET but CRYPTO. Same level, different compartment: neither label dominates the other, so both read and write are refused.
4. bowling is UNCLASSIFIED. Reading down is fine; writing down is exactly the leak the star property exists to stop.
5. summary has the analyst's exact label. Each dominates the other, so this is the only file the analyst may both read and write.

Engineers building a prototype secure operating system soon hit a problem, Bell recalls: the scheduler must read and write TOP SECRET and UNCLASSIFIED process state in turn, so under the star property it cannot exist. The model was revised to allow **trusted subjects**, those that "will never mix information of different security levels", exempt from the star property. Every real multilevel system has some, and they become part of the TCB.

The model proved a **Basic Security Theorem**: if a system starts in a secure state and every rule preserves the properties, it stays secure. That says nothing about channels the model does not see, such as a high process signalling a low one by how much CPU it uses (a **covert channel**).

**Where it lives today.** The SELinux Notebook (the reference guide of the SELinux project; SELinux, Security-Enhanced Linux, is a mandatory access control system built into the Linux kernel) says SELinux's optional MLS (multi-level security) policy conforms to Bell-LaPadula: a process can read and write at its own level, but only read down and write up (the reference policy goes further and allows writes only at the process's own level unless the process is specially privileged). TCSEC made mandatory labels the dividing line between its C and B classes (next lessons). Outside defence, the idea survives as data classification labels and as the rule that data may only flow towards places at least as protected as where it came from.

> **warn:** Bell-LaPadula protects secrecy only. Writing up is allowed, so a low-level process may write into (in the original model, append to) a TOP SECRET file it cannot read, and so damage it. Nothing in the model protects the integrity of data; that needs a different model, next lesson.

**Quiz:** Under Bell-LaPadula, a subject labelled (SECRET, {NUCLEAR}) asks for an object labelled (SECRET, {CRYPTO}). What is allowed?
A. Read only, because the levels are equal
B. Write only, because writing across equal levels is safe
C. Both, because the levels are equal
D. Neither, because neither label dominates the other

*Answer:* D. Neither, because neither label dominates the other. Dominance needs both the level and the categories. Neither category set contains the other, so neither label dominates: read fails the simple security property and write fails the star property.

**Quiz:** Why does the star property forbid writing down even for a fully trusted, cleared user?
A. Because cleared users are often careless
B. Because programs run with the user's label, and a Trojan horse could copy high data into low files
C. Because writing down is slower on multilevel systems
D. Because the discretionary property already allows it

*Answer:* B. Because programs run with the user's label, and a Trojan horse could copy high data into low files. The rule constrains subjects, and processes are subjects acting with the user's label. A malicious or buggy program could leak data without the user's knowledge, as in Bell's intelligence-summary-into-bowling-scores example.

## Lesson 3: Biba and integrity: no read down, no write up

Tiny example: a browser tab renders a page from an unknown website. Secrecy is not the worry; the worry is that the page's code changes your documents or your system files. That is **integrity**: data and programs are changed only in authorised ways, so you can rely on them.

K. J. Biba, also at MITRE, published *Integrity Considerations for Secure Computer Systems* in April 1977, and the model carries the author's name. Biba kept Bell-LaPadula's machinery of subjects, objects and ordered labels, but the labels mean something different: an **integrity level** is how much you trust that data is accurate or that a program behaves correctly. A course built on Matt Bishop's textbook *Computer Security: Art and Science* stresses the point: integrity levels are not security levels.

Biba offered three policies.

- **Low-water mark**: a subject may write only at or below its level, and when it reads something lower, its own level drops to that lower level. The trouble is that levels only ever fall; soon nothing can touch high-integrity objects.
- **Ring policy**: subject levels are fixed, any subject may read anything, and writes go only at or below the subject's level.
- **Strict integrity**: a subject may read an object only if the object's level is at least the subject's (**no read down**), and write only if its own level is at least the object's (**no write up**). This is the one people mean by "the Biba model".

Strict integrity is the exact dual of Bell-LaPadula: the inequalities flip. Confidentiality stops information flowing down; integrity stops it flowing up, because low-integrity input must not contaminate high-integrity data.

```
LV = {"low": 0, "medium": 1, "high": 2}

def blp(s, o):    # confidentiality: no read up, no write down
    return LV[s] >= LV[o], LV[o] >= LV[s]

def biba(s, o):   # strict integrity: no read down, no write up
    return LV[o] >= LV[s], LV[s] >= LV[o]

for name, model in [("BLP", blp), ("Biba", biba)]:
    print(name)
    for s in LV:
        row = []
        for o in LV:
            r, w = model(s, o)
            row.append(("r" if r else "-") + ("w" if w else "-"))
        print(f"  subject {s:6}", " ".join(row))

# Output (r = may read, w = may write; columns: object low, medium, high):
# BLP
#   subject low    rw -w -w
#   subject medium r- rw -w
#   subject high   r- r- rw
# Biba
#   subject low    rw r- r-
#   subject medium -w rw r-
#   subject high   -w -w rw
```
*The same three levels under both models. Each cell shows what a subject at that level may do to an object at each level.*

**Animation: Access by level (0 none, 1 read, 2 write, 3 both)**
1. Bell-LaPadula: read down (1 below the diagonal), write up (2 above it). Information can only move upwards in secrecy.
2. Biba strict integrity: the mirror image. Read up, write down. Information can only move downwards in trust, so low data never reaches high objects.
3. Enforce both with the same labels and only the diagonal survives: a subject can touch only its own level. This is why real systems keep secrecy and integrity labels separate.

**Where it lives today: Windows.** Microsoft's documentation for **Mandatory Integrity Control** (MIC) describes integrity levels low, medium, high and system. Standard users get medium, elevated administrators high, system services system. A new process gets the minimum of the user's level and the program file's level, so launching a low-integrity program never yields a higher one. By default every object is created with the flag `SYSTEM_MANDATORY_LABEL_NO_WRITE_UP`, and objects with no label are treated as medium, so a low-integrity process cannot modify ordinary user files even if their permissions would allow it.

That is Biba's no-write-up rule, applied before the ordinary permission check. Windows does not enforce Biba's no-read-down rule, so software running at high integrity must still treat what it reads from lower levels as untrusted input. The course *Windows for security* (not a prerequisite here) covers this mechanism in its lesson on UAC (User Account Control, the Windows elevation prompt) and integrity levels.

**Combining the two.** Steven Lipner, a security engineer at Digital Equipment Corporation, proposed in 1982 an integrity matrix for commercial systems that uses Bell-LaPadula categories and Biba levels together, as Bishop's course material describes. Its categories separate development, production code, production data, system development and software tools, so that ordinary users can run production programs and change production data but cannot change the programs, while developers work on copies. The goal was the separation that commercial auditors wanted, expressed in lattice rules. The next lesson shows the model that argued lattices were the wrong tool for that job.

> **key:** Confidentiality: no read up, no write down. Integrity: no read down, no write up. If you remember which way information is allowed to flow, you can rebuild both rule sets.

**Quiz:** A sandboxed process running at low integrity on Windows tries to write a file in the user's Documents folder, which has no integrity label. What happens?
A. The write succeeds because the user owns Documents
B. The write succeeds but is logged
C. The process's level rises to medium so it can write
D. The write is refused, because unlabelled objects count as medium and no-write-up applies first

*Answer:* D. The write is refused, because unlabelled objects count as medium and no-write-up applies first. Objects without a label are treated as medium, and the default policy forbids writing up. The integrity check runs before the ordinary permission check, so ownership does not help. Levels never rise automatically.

**Quiz:** Why does Biba's strict integrity forbid a high-integrity subject from reading low-integrity data?
A. Because low data could steer the subject's actions and so corrupt what it writes to high objects
B. Because reading low data could reveal secrets
C. Because reading is slower across levels
D. It does not; strict integrity only restricts writes

*Answer:* A. Because low data could steer the subject's actions and so corrupt what it writes to high objects. Integrity is about what you can rely on. A high subject that acts on low input can carry that contamination into high objects. Revealing secrets is a confidentiality concern, which is Bell-LaPadula's job.

## Lesson 4: Clark-Wilson: well-formed transactions and separation of duty

Tiny example: a bank clerk can move money between accounts. No one wants the clerk to see less; they want the clerk to be unable to make money appear from nowhere, and to be caught if they try. Lattices of labels do not express that.

In 1987 David Clark, a computer scientist at MIT, and David Wilson, of the accounting firm Ernst and Whinney, published *A Comparison of Commercial and Military Computer Security Policies* at the IEEE Symposium on Security and Privacy. They argued that commercial security is mostly about integrity, against fraud and error, and that commerce had controlled both for centuries with two mechanisms: the **well-formed transaction** (data changes only in constrained ways that keep it valid, and every change is recorded) and **separation of duty** (no single person can complete a sensitive operation alone). Bookkeepers wrote in ink and made correcting entries instead of erasing, so the books themselves were the log.

The model names four kinds of thing.

- **CDI** (constrained data item): data the integrity policy covers, such as account balances.
- **UDI** (unconstrained data item): anything else, notably input typed by users.
- **IVP** (integrity verification procedure): a check that all CDIs are in a valid state.
- **TP** (transformation procedure): a certified program that takes CDIs from one valid state to another; the only way CDIs may change.

Bishop's course example of a validity condition for a bank: today's balance equals yesterday's balance plus deposits minus withdrawals.

$$
TB = YB + D - W
$$
*TB today's balance, YB yesterday's balance, D deposits, W withdrawals. An IVP checks conditions like this one.*

Nine rules tie it together. **Certification rules** are checked by a person (a security officer or auditor); **enforcement rules** are checked by the system.

- C1: IVPs ensure all CDIs are valid when run. C2: each TP takes valid CDIs to a valid state.
- E1: only certified TPs may change a CDI. E2: the system keeps **access triples** (user, TP, CDIs) and runs a TP only for its listed users. C3: those triples meet separation of duty.
- E3: the system authenticates every user who runs a TP.
- C4: every TP writes enough to an append-only CDI, the log, to reconstruct what it did.
- C5: a TP that takes a UDI either turns it into a valid CDI or rejects it.
- E4: only a TP's certifier may change its triples, and a certifier may never execute what it certified.

Elliott Bell later wrote that the paper's main contribution was the triple: earlier models related only a user and a file; Clark-Wilson puts the program in the middle.

```
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE accounts(name TEXT PRIMARY KEY, balance INTEGER NOT NULL);
CREATE TABLE log(n INTEGER PRIMARY KEY, user TEXT, tp TEXT, detail TEXT);
INSERT INTO accounts VALUES ('ana', 500), ('bo', 300);
""")
TOTAL = 800  # in this toy bank, money only moves between accounts

def ivp():  # integrity verification procedure: is the CDI set valid?
    total = db.execute("SELECT SUM(balance) FROM accounts").fetchone()[0]
    negative = db.execute("SELECT COUNT(*) FROM accounts WHERE balance < 0").fetchone()[0]
    return total == TOTAL and negative == 0

TRIPLES = {("clerk1", "transfer")}  # (user, TP); every TP here touches accounts

def transfer(user, src, dst, amount_text):  # a certified TP
    if (user, "transfer") not in TRIPLES:
        raise PermissionError(f"{user} may not run transfer")
    if not amount_text.isdigit() or int(amount_text) == 0:  # UDI in: validate or reject
        raise ValueError(f"rejected input {amount_text!r}")
    amount = int(amount_text)
    with db:  # one transaction: both rows change, or neither
        (bal,) = db.execute("SELECT balance FROM accounts WHERE name=?", (src,)).fetchone()
        if bal < amount:
            raise ValueError("insufficient funds")
        db.execute("UPDATE accounts SET balance=balance-? WHERE name=?", (amount, src))
        db.execute("UPDATE accounts SET balance=balance+? WHERE name=?", (amount, dst))
        db.execute("INSERT INTO log(user,tp,detail) VALUES (?,?,?)",
                   (user, "transfer", f"{src} to {dst} {amount}"))
```
*A toy bank in Python with SQLite. accounts are CDIs, transfer is a TP, ivp is the IVP, and the log table stands for the append-only CDI that rule C4 asks for (here it is an ordinary table; a real system would give the TP INSERT-only rights on it).*

```
transfer("clerk1", "ana", "bo", "200")
print("after TP:", db.execute("SELECT * FROM accounts").fetchall(), "valid:", ivp())
for user, amt in [("clerk1", "-50"), ("intern", "10")]:
    try:
        transfer(user, "ana", "bo", amt)
    except (ValueError, PermissionError) as e:
        print("refused:", e)

# The bypass: a user with raw UPDATE rights edits the CDI directly
db.execute("UPDATE accounts SET balance = balance + 1000 WHERE name='bo'")
print("after raw UPDATE:", db.execute("SELECT * FROM accounts").fetchall(), "valid:", ivp())
print("log entries:", db.execute("SELECT COUNT(*) FROM log").fetchone()[0])

# Output:
# after TP: [('ana', 300), ('bo', 500)] valid: True
# refused: rejected input '-50'
# refused: intern may not run transfer
# after raw UPDATE: [('ana', 300), ('bo', 1500)] valid: False
# log entries: 1
```
*Run after the code above. The TP keeps the books valid, rejects bad input (C5) and unlisted users (E2). A raw UPDATE breaks the invariant and leaves no log entry: that is what E1 forbids.*

**Animation: Clark-Wilson: users reach data only through certified programs**
1. The clerk is authenticated and listed in a triple for transfer. The typed amount is a UDI, so the TP validates it before using it.
2. The TP moves 200 from ana to bo inside one database transaction and records it in the log. Only certified TPs write accounts.
3. The IVP checks the books: total still 800 and no negative balance. Valid state in, valid state out, so the system stays valid by induction.
4. Someone with raw UPDATE rights adds 1000 to bo. No TP ran, nothing was logged, and the IVP now fails. Enforcement rule E1 exists to make this path impossible.

**Where it lives today.** You will rarely see the words CDI or TP, but the shape is everywhere. Double-entry ledgers make every change balance. Payment systems use maker-checker approval, which is separation of duty. Well-run services own their database: only the service's code (its TPs) holds write credentials, people and other services go through its API, and direct production database writes need a separate, logged break-glass procedure. Database constraints and nightly reconciliation jobs are IVPs.

The paper is honest about its limit: the system can ensure that only TPs manipulate CDIs, but "it cannot ensure that the TP performs a well-formed transformation". That part is certification: code review, testing and audit, done by someone other than the author.

> **warn:** Giving a reporting job or an engineer direct write access to production tables quietly turns them into an uncertified TP. Read-only replicas for reporting, and audited break-glass access for emergencies, keep rule E1 true.

**Quiz:** A developer runs a one-off UPDATE in the production accounts table to fix a customer's balance, without going through the application. Which Clark-Wilson rule does this break most directly?
A. C1: IVPs must validate CDIs
B. E3: users must be authenticated
C. C5: UDIs must be validated
D. E1: only certified TPs may change CDIs

*Answer:* D. E1: only certified TPs may change CDIs. The developer changed a CDI without any certified TP. They were probably authenticated (E3 holds), the IVP may even pass by luck (C1), and no UDI was turned into a CDI by a TP (C5 is about TPs).

**Quiz:** The engineer who reviewed and certified the payments TP also has permission to run it. Which rule is violated?
A. E2
B. C4
C. E4
D. C2

*Answer:* C. E4. E4 says a certifier may never have execute permission on what they certified, which enforces separation of duty between approving the program and using it. E2 is about keeping triples, C4 about logging, C2 about the TP being valid.

## Lesson 5: Brewer-Nash's Chinese Wall, and choosing the right model

Tiny example: an analyst at an investment bank advises an oil company. Next week a rival oil company asks for advice. The analyst may not take it, because they now hold the first company's confidential plans. Yet before the first job, either company would have been fine.

David Brewer and Michael Nash, of the UK consultancy Gamma Secure Systems, modelled this in *The Chinese Wall Security Policy* at the 1989 IEEE Symposium on Security and Privacy. The name is the financial industry's own: they modelled the Chinese Wall requirements of the UK Stock Exchange, which they note have the authority of law. What makes the policy unusual is that access depends not on labels fixed in advance but on what the subject has already accessed. Bell summed it up as a free-will choice that limits future actions in a non-discretionary way.

Objects are grouped in three layers: individual items, **company datasets** (all the items about one company), and **conflict of interest classes** (all the datasets of companies in competition, such as oil companies or banks). A sanitized dataset, information disguised so the company cannot be identified, sits in a class of its own.

- **Simple security rule**: a subject may read an object if it is in a dataset the subject has already read, or in a conflict of interest class the subject has not touched at all.
- **Star property**: a subject may write an object only if it may read it, and it has read no unsanitized data from any other company's dataset.

The write rule closes an indirect leak the paper describes. Ana reads Oil A and writes to Bank A; Bo, who works for Oil B, reads Bank A. Each step looks fine, but Oil A's data has crossed the wall to its competitor's advisor.

```
COI = {"OilA": "oil", "OilB": "oil", "BankA": "banks", "BankB": "banks",
       "Public": "sanitized"}        # company dataset: its conflict of interest class
history = {}                         # subject: datasets already read

def can_read(subject, ds):
    seen = history.get(subject, set())
    # allowed if inside a wall already chosen, or no competitor has been read
    return ds in seen or all(COI[d] != COI[ds] for d in seen)

def read(subject, ds):
    ok = can_read(subject, ds)
    if ok:
        history.setdefault(subject, set()).add(ds)
    print(f"{subject} reads {ds:6}: {'allow' if ok else 'deny'}")

def can_write(subject, ds):          # *-property: no unsanitized data from another company
    seen = history.get(subject, set())
    return can_read(subject, ds) and all(d in (ds, "Public") for d in seen)

read("ana", "OilA"); read("ana", "BankA"); read("ana", "OilB"); read("ana", "Public")
read("bo", "OilB")
print("ana may write BankA:", can_write("ana", "BankA"))
read("cy", "BankA")
print("cy may write BankA:", can_write("cy", "BankA"))

# Output:
# ana reads OilA  : allow
# ana reads BankA : allow
# ana reads OilB  : deny
# ana reads Public: allow
# bo reads OilB  : allow
# ana may write BankA: False
# cy reads BankA : allow
# cy may write BankA: True
```
*A Chinese Wall checker that remembers each subject's history. Ana's first oil choice walls off the other oil company; that mixed history then bars Ana from writing anywhere.*

**Animation: Ana's wall takes shape with each read**
1. At the start Ana has read nothing, so every dataset is open to Ana. Two conflict of interest classes: oil and banks.
2. Ana reads Oil A. Oil B, its competitor, is now behind the wall. Banks are a different class, so they are still open.
3. Ana reads Bank A, a free choice in the bank class. Bank B is walled off too. Sanitized data stays readable by everyone.
4. Can Ana write to Bank A? No: Ana has read unsanitized Oil A data, which could flow to whoever reads Bank A next. Cy, who has read only Bank A, may write it.

**Where it lives today.** Microsoft Purview Information Barriers, for example, restricts communication and file sharing between defined groups of users in Teams, SharePoint and OneDrive, which Microsoft says helps avoid conflicts of interest in regulated industries. Note the difference: those barriers are segments set by administrators, while Brewer-Nash builds each person's wall from their own access history. Consulting, audit and law firms do the history part with conflict checks before accepting a client.

**Choosing a model.** Each model answers a different question.

- Bell-LaPadula: who may *see* data, by fixed labels. Military classification, data labels.
- Biba: whose input may *change* trusted data. Sandboxes, integrity levels.
- Clark-Wilson: *how* data may change. Ledgers, payments, any business invariant.
- Brewer-Nash: who may see data *given what they have already seen*. Advisers, auditors, multi-client analysts.

> **key:** A formal model is a precise statement of what secure means for one kind of system. Pick the model by the harm you fear: disclosure, contamination, invalid change, or conflict of interest. Real systems combine several.

**Quiz:** Using the code above, Ana has read Oil A and Bank A. Ana now asks to read Bank B. What happens and why?
A. Allowed, because Bank B is in a different class from Oil A
B. Allowed, because reading is always safe under Brewer-Nash
C. Denied, because Ana already chose Bank A in the banks class
D. Denied, because Ana has read too many datasets

*Answer:* C. Denied, because Ana already chose Bank A in the banks class. Bank B and Bank A share the banks conflict of interest class, and Ana has already read Bank A. The free choice in that class is used up. The number of datasets is irrelevant; only conflicts matter.

**Quiz:** A hospital wants to ensure that prescription records change only through the pharmacy system's dispensing workflow, with a pharmacist approving what a doctor writes. Which model fits best?
A. Bell-LaPadula
B. Biba strict integrity
C. Brewer-Nash
D. Clark-Wilson

*Answer:* D. Clark-Wilson. The concern is how data changes: through certified programs (the dispensing workflow) with separation of duty (doctor writes, pharmacist approves). That is Clark-Wilson. Bell-LaPadula is about disclosure, Biba about trust levels, Brewer-Nash about conflicts of interest.

## Lesson 6: Assurance: the Orange Book, Common Criteria and what they prove

A model says what secure means. **Assurance** asks how sure you are that a real product enforces it. The Common Criteria define assurance as "grounds for confidence" that a product meets its security functional requirements. A buyer who cannot audit a firewall's source code wants someone qualified to have done it.

The first large scheme was the US *Trusted Computer System Evaluation Criteria* (DoD 5200.28-STD, December 1985), usually called the **Orange Book**. It sorted systems into divisions and classes: D (minimal protection); C1 and C2 (discretionary protection, C2 being "controlled access protection"); B1, B2 and B3 (mandatory protection, starting with B1 "labeled security protection"); and A1 ("verified design"). Bell, who helped, called its construction "an exercise in giving partial credit": the best security known became A1 and lower classes were subsets. Evaluated products included SCOMP at A1, Multics at B2 and Windows NT 3.5 at C2 in 1995.

Today's international standard is the **Common Criteria for Information Technology Security Evaluation** (CC), published since November 2022 as CC:2022 and also as ISO/IEC 15408:2022. Its core vocabulary:

- **TOE** (target of evaluation): the "set of software, firmware and/or hardware" being evaluated, possibly with guidance documents. Often a specific version in a specific configuration.
- **PP** (protection profile): an "implementation-independent statement of security needs" for a type of product, such as all network firewalls.
- **ST** (security target): an "implementation-dependent statement of security requirements" for one product, built from a security problem definition (threats, organisational policies and assumptions about the environment).
- **SFR** (security functional requirement): what the product must do, such as authenticate administrators.
- **SAR** (security assurance requirement): what the developer and evaluators must do to show it, such as design documentation and testing.

SARs come in pre-defined packages, the seven **evaluation assurance levels** in CC Part 5:

- EAL1 functionally tested; EAL2 structurally tested; EAL3 methodically tested and checked;
- EAL4 methodically designed, tested and reviewed;
- EAL5 semi-formally verified designed and tested; EAL6 semi-formally verified design and tested;
- EAL7 formally verified design and tested.

A higher EAL means more evidence was examined, not more security features. A product certified at EAL4 against a weak ST can protect less than one at EAL2 against a demanding PP.

Under the **Common Criteria Recognition Arrangement** (CCRA, 2014), member countries accept each other's certificates without re-evaluation, but only up to EAL2 plus flaw remediation, or against **collaborative protection profiles** (cPPs) written by international technical communities. Certificates above that carry the words "CCRA recognition for components up to EAL 2 and ALC_FLR only".

**Animation: From a protection profile to a recognised certificate**
1. A protection profile states what any product of one type must do. A vendor writes a security target for its product, claiming conformance to the PP.
2. The ST defines the TOE: which version, which components, which configuration. Anything outside that boundary is not evaluated.
3. An accredited lab evaluates the TOE against the ST's SFRs and the SARs of the chosen package, and reports to a national certification body.
4. The body issues a certificate that buyers in other member countries accept, within the CCRA limits: up to EAL2 plus flaw remediation, or cPP-based.

**What a certificate does not prove.** It covers the TOE as the ST defines it, in its evaluated configuration, against the threats and assumptions in its security problem definition. A feature left outside the TOE boundary, a configuration the guidance forbids, an assumption your environment breaks (for example "administrators are trusted and the management interface is not reachable from the internet"), or a bug found after the evaluation is not covered. Bell was blunt about the old scale too: Windows NT 3.5 (C2) and the almost-B1 Trusted Solaris were "inadequate to counter any focused attack", and marketing B1-like systems as "high assurance" was "purposefully misleading or a reflection of ignorance".

For an architect, evaluation is evidence to weigh, not a verdict. Read the ST: what is in the TOE, which threats it addresses, what it assumes about you.

> **warn:** "EAL4 certified" on a datasheet tells you how hard the evaluators looked, not what they looked at. The answer to "certified for what?" is in the security target, and it may exclude the very feature you are buying the product for.

**Quiz:** A vendor says its VPN gateway is "Common Criteria EAL4 certified". What should you check first?
A. Nothing more: EAL4 means it resists skilled attackers
B. The security target: the TOE boundary, the evaluated configuration and the assumptions about the environment
C. Whether EAL4 is higher than the competitor's EAL3
D. Whether the vendor's website uses TLS 1.3

*Answer:* B. The security target: the TOE boundary, the evaluated configuration and the assumptions about the environment. The certificate only means the TOE described in the ST met that ST's requirements at that assurance level. If your deployment uses features outside the TOE or breaks its assumptions, the certificate says nothing about it. A higher EAL is more scrutiny of possibly different claims.

**Quiz:** Under the 2014 CCRA, what is mutually recognised across member countries?
A. Any certificate at any EAL
B. Only EAL7 certificates
C. Certificates up to EAL2 plus flaw remediation, or those based on collaborative protection profiles
D. Only certificates issued by the US

*Answer:* C. Certificates up to EAL2 plus flaw remediation, or those based on collaborative protection profiles. The arrangement limits recognition to components up to EAL2 and ALC_FLR (flaw remediation), or to cPP-based evaluations with assurance activities up to EAL4. Higher levels may be valid nationally but carry a note that CCRA recognition is limited.

## Lesson 7: The perimeter model, Operation Aurora and the road to BeyondCorp

Recall from the prerequisites: zero trust means no trust from network location alone, and Google's BeyondCorp was its best-known early build. This lesson is about why a company would take its internal network's trust away at all.

The 2014 BeyondCorp paper by Rory Ward and Betsy Beyer of Google describes the traditional model as a medieval castle: thick walls, a moat, one guarded gate; outside is dangerous, inside is trusted, and "anyone who makes it past the drawbridge has ready access to the resources of the castle". For remote staff the drawbridge is a **VPN** (virtual private network): an encrypted tunnel that places the laptop on the internal network as if it were in the office, after which the internal network's rules apply. The paper's point is that the walls stopped matching reality once staff worked from anywhere on many devices and applications moved to the cloud.

**Case: Operation Aurora.** On 12 January 2010 Google wrote that in mid-December it had detected "a highly sophisticated and targeted attack on our corporate infrastructure originating from China that resulted in the theft of intellectual property", and that at least twenty other large companies in sectors from finance to chemicals had been targeted too. [Reporting by Kim Zetter in *Wired*](https://www.wired.com/2010/01/operation-aurora/), citing analysis by the antivirus firm McAfee, said the attackers combined an unknown hole in Internet Explorer with stealthy malware and went after source code. McAfee named the operation Aurora after a file folder called "Aurora" that showed up in the malware, apparently from an attacker's own computer.

Microsoft fixed the browser flaw, CVE-2010-0249, in an emergency update (MS10-002) on 21 January 2010. Its bulletin describes Internet Explorer accessing an object that "has not been correctly initialized or has been deleted", a use-after-free: one crafted web page, one click, code running as the user, inside the castle.

Google's own account is short. In a [July 2021 post](https://cloud.google.com/blog/topics/public-sector/accelerating-governments-zero-trust-journey), Google Cloud wrote that it had been targeted by nation-state attacks (Operation Aurora) and that "in the aftermath, we recognized that providing remote access with VPNs was not sustainable or efficient for business performance". Its BeyondCorp page gives the mission, dated 2011 to the present: "To enable every Google employee to work successfully from untrusted networks without the use of a VPN", and three principles:

- access to services must not be determined by the network from which you connect;
- access to services is granted based on contextual factors from the user and their device;
- access to services must be authenticated, authorized, and encrypted.

The 2014 paper states the consequence: "one should assume that an internal network is as fraught with danger as the public Internet". So Google removed the privileged intranet and put its corporate applications on the internet, each behind an access check.

**Animation: From Aurora to a standard (years counted from January 2009)**
1. Late 2009: the intrusion. Google detects it in mid-December; a browser zero-day had given the attackers a foothold inside.
2. January 2010: Google goes public on 12 January and Microsoft ships MS10-002 on 21 January. The hole is patched; the model that let one click reach source code is not.
3. From 2011: BeyondCorp's mission starts, to let every employee work from untrusted networks without a VPN. It is a multi-year migration, not a product switch.
4. December 2014 and spring 2016: Google describes the design in two ;login: papers. August 2020: NIST SP 800-207 turns the ideas into a vendor-neutral architecture.

```
$ dig @8.8.8.8 codereview.corp.google.com
;; ANSWER SECTION:
codereview.corp.google.com. 21599 IN CNAME accessproxy.l.google.com.
accessproxy.l.google.com.   299   IN A     74.125.136.129
```
*From the 2014 paper (output trimmed): an internal application's name is in public DNS and points at the internet-facing access proxy. Being unlisted is not the protection; the proxy's checks are.*

**Defender view.** Aurora's entry point was ordinary: a link, a page, a browser bug. Prevention at the perimeter failed because the attack arrived through a channel the perimeter allowed, the web. What limits damage in that situation is what the compromised laptop can reach next. In a castle design it reaches everything a logged-in employee could. In a per-request design, each source code system asks again who the user is, whether the device is healthy and whether this person needs this repository, and logs the answer, which gives detection a record to work from.

> **warn:** Zero trust does not mean "no VPN" or "no firewall". BeyondCorp removed the trust that came with being on the network. Encrypted tunnels and network filters still exist in zero trust designs; they just stop being the reason anyone gets access.

**Quiz:** In BeyondCorp, a Google engineer plugs a managed laptop into a wired port inside a Google office. What network do they get?
A. An unprivileged network that closely resembles an external network, so access works the same as from a café
B. The privileged corporate network, because they are in the building
C. No network until they start a VPN
D. A guest network with internet access only

*Answer:* A. An unprivileged network that closely resembles an external network, so access works the same as from a café. The 2014 paper says all client devices in Google buildings go on an unprivileged network that very closely resembles an external one; unmanaged or unrecognised devices go to a remediation or guest network. Location no longer grants access, and no VPN is needed.

**Quiz:** Why can BeyondCorp list internal applications in public DNS without weakening security?
A. Because DNS records are encrypted
B. Because the names are random
C. Because the access proxy checks user and device on every request, so knowing the name grants nothing
D. Because Google's DNS servers refuse queries from outside

*Answer:* C. Because the access proxy checks user and device on every request, so knowing the name grants nothing. This is open design: protection rests on the proxy's checks, not on secrecy of names. The record is ordinary public DNS, the name is readable (codereview), and anyone can query it, as the dig output shows.

## Lesson 8: Inside BeyondCorp: inventory, trust tiers and the access proxy

Tiny example from the 2014 paper: an engineer opens codereview.corp.google.com from an airport. No VPN. The request reaches an internet-facing proxy, which must decide two things it cannot learn from the network: is this a Google-managed device in good health, and is this a full-time or part-time engineer?

The paper's components, grouped by the question they answer:

- **Which device?** A **device inventory database** tracks every managed device through its life; a meta-inventory merges several sources. Each managed device has a unique certificate, stored in a TPM (trusted platform module, a tamper-resistant chip) or a qualified certificate store. The certificate identifies the device but does not by itself grant access; it is "a key to a set of information regarding the device".
- **Which user?** User and group databases tied to HR processes, so joiners, movers and leavers update access. A single sign-on (SSO) system checks the password and second factor and issues **short-lived tokens**.

- **No trust from the network.** Devices in Google buildings get an **unprivileged network** that resembles an external one, assigned through 802.1X (the port authentication standard from the network attacks course) with RADIUS servers choosing the VLAN dynamically. Unmanaged devices land on a remediation or guest network.
- **One door per application.** Every application sits behind an **internet-facing access proxy**, which provides encryption, load balancing, denial-of-service protection and the access check, and is registered in public DNS.
- **The decision.** An **Access Control Engine** inside the proxy authorises each request, using the user, their groups, the device certificate and inventory data, plus an inferred trust level for both. A pipeline feeds it constantly changing data.

The 2016 follow-up paper names the trust levels **tiers**. Each resource has a minimum tier. A **Trust Inferer** continuously analyses each device and sets the maximum tier it may access, and the VLAN it gets; reevaluation happens when the device's state changes or it stops reporting.

**Animation: An engineer opens code review from an airport**
1. The laptop connects to the proxy, presenting its device certificate. The proxy does not know the user yet, so it redirects to single sign-on.
2. The engineer gives a password and a second factor. SSO checks the user and group databases and issues a short-lived token.
3. The proxy now knows the device (certificate) and the user (token). The access engine checks the rule for this application: engineering group, managed device, high enough trust.
4. All checks pass, so the proxy forwards the request to the back end. The application itself is reachable only through the proxy.
5. Later the laptop misses OS updates and the trust inference lowers its tier. The very next request is checked again and refused, with no network change at all.

```
# Simplified from the 2016 BeyondCorp paper: each resource has a minimum
# trust tier, the Trust Inferer gives each device a maximum tier.
RESOURCES = {"codereview": {"min_tier": 3, "groups": {"eng-ft", "eng-pt"}},
             "wiki":       {"min_tier": 1, "groups": {"all-staff"}}}
DEVICES = {"laptop-17": {"managed": True, "tier": 3},
           "laptop-22": {"managed": True, "tier": 1},   # missed OS patches
           "home-pc":   {"managed": False, "tier": 0}}
USERS = {"ana": {"eng-ft", "all-staff"}, "bo": {"sales", "all-staff"}}

def decide(user, device, resource):
    r, d = RESOURCES[resource], DEVICES.get(device)
    if d is None or not d["managed"]:
        return "deny: unknown or unmanaged device"
    if not USERS.get(user, set()) & r["groups"]:
        return "deny: user not in an allowed group"
    if d["tier"] < r["min_tier"]:
        return f"deny: device tier {d['tier']} < required {r['min_tier']}"
    return "allow"

for req in [("ana", "laptop-17", "codereview"), ("ana", "laptop-22", "codereview"),
            ("ana", "laptop-22", "wiki"), ("bo", "laptop-17", "codereview"),
            ("ana", "home-pc", "wiki")]:
    print(*req, "=", decide(*req))

# Output:
# ana laptop-17 codereview = allow
# ana laptop-22 codereview = deny: device tier 1 < required 3
# ana laptop-22 wiki = allow
# bo laptop-17 codereview = deny: user not in an allowed group
# ana home-pc wiki = deny: unknown or unmanaged device
```
*A simplified access decision with tiers: unmanaged devices first, then group membership, then the device's tier against the resource's minimum. Real policies have more inputs; the order of checks and the default deny are the point.*

**Migration, not a switch.** The 2014 paper describes how Google moved without stopping work. Each application was qualified to work through the proxy, first in parallel with VPN access, then proxy only. User groups were chosen by job function. VPN access was restricted to users with a proven need and removed from those who stopped using it.

To know when a user could safely move to the unprivileged network, Google built a **traffic analysis pipeline** from sampled netflow data on every switch, compared against the planned access control list, and installed a **traffic monitor** on devices with two modes: logging (record traffic that would fail, but let it through) and enforcement (drop it). Users and devices with over 99.9% eligible traffic for 30 days were candidates; those over 99.99% were switched to enforcement; after 30 days of enforcement they were moved for real. Workflows not yet ready could get temporary, approved exemptions.

The 2016 paper's first lesson learned was data quality: typos and swapped parts in asset records made devices lose access unexpectedly.

> **key:** In an access-proxy design the device inventory and the identity system are part of the trusted computing base. If the inventory says a stolen laptop is healthy, every check downstream agrees.

**Quiz:** A laptop misses several OS patches. The engineer can still open the wiki but not code review. Which BeyondCorp component made that change, according to the 2016 paper?
A. The SSO system, by expiring the user's token
B. The RADIUS server, by moving the laptop to the guest network
C. The application, by checking the OS version itself
D. The Trust Inferer, by lowering the device's maximum trust tier

*Answer:* D. The Trust Inferer, by lowering the device's maximum trust tier. The Trust Inferer analyses device state and sets the maximum tier; resources have minimum tiers, so the wiki (low minimum) stays available and code review (high minimum) does not. The user's identity did not change, and the application does not need its own logic.

**Quiz:** Google's migration put a user on enforcement only after over 99.99% of their traffic had been eligible for 30 days in logging mode. What problem does that rule solve?
A. It avoids breaking real work by enforcing before all of a user's workflows function through the new path
B. It prevents attackers from guessing the rules
C. It reduces bandwidth costs
D. It satisfies a legal requirement for 30 days of logs

*Answer:* A. It avoids breaking real work by enforcing before all of a user's workflows function through the new path. Logging mode shows exactly which traffic would be dropped. Waiting for near-complete eligibility means enforcement breaks almost nothing, and the leftover flows point to workflows that still need fixing or an exemption.

## Lesson 9: NIST SP 800-207: the logical architecture of zero trust

BeyondCorp was one company's design. **NIST SP 800-207, Zero Trust Architecture** (August 2020, by Scott Rose, Oliver Borchert, Stu Mitchell and Sean Connelly) describes the idea without products. Its seven tenets, shortened:

1. All data sources and computing services are resources.
2. All communication is secured regardless of network location.
3. Access to each resource is granted per session; access to one does not grant another.
4. Access is decided by dynamic policy: client identity, application, the asset's state, behaviour and environment.
5. The enterprise monitors the integrity and security posture of all owned and associated assets; no asset is inherently trusted.
6. Authentication and authorisation are dynamic and strictly enforced before access.
7. The enterprise collects as much information as it can and uses it to improve.

The document's picture of the problem is an airport. Everyone passes the security checkpoint (a decision and enforcement point), and afterwards passengers, staff and crew mix freely in the terminal: the **implicit trust zone**, where everyone is trusted to the level of the last checkpoint. A checkpoint cannot apply policy beyond where it stands, so zero trust moves checkpoints close to each resource and shrinks the implicit trust zones.

The prerequisites' policy decision point becomes the PE and PA; a PEP enforces:

- **Policy engine (PE)**: makes and logs the decision to grant, deny or revoke, using policy and outside inputs fed through a **trust algorithm**.
- **Policy administrator (PA)**: carries the decision out, setting up or shutting down the path between subject and resource, and issuing any session token or credential.
- **Policy enforcement point (PEP)**: enables, monitors and terminates connections, sometimes split into a client agent and a gateway in front of the resource.

PE, PA and PEP talk on a separate **control plane**; application traffic uses the **data plane**.

**Animation: NIST SP 800-207 logical components**
1. A subject, a user on a device, asks for a resource. The PEP sits in front of it and lets nothing through on its own authority.
2. On the control plane the PEP forwards the request to the policy administrator, which asks the policy engine for a decision.
3. The policy engine runs its trust algorithm over policy and live inputs: device state from CDM (continuous diagnostics and mitigation), identity, threat intelligence, and logs from a SIEM (security information and event management system).
4. Allowed: the administrator configures the PEP for this session only, and data flows to the resource on the data plane.
5. Threat intelligence later flags the device. The engine revokes, the administrator tells the PEP to close the session, and the next request starts from zero.

**Three approaches**, each emphasising one part (a full solution uses all three):

- **Enhanced identity governance**: identity and its attributes drive policy. Fits SaaS (software as a service) apps you cannot put a gateway in front of. Downside: devices still get basic network access, so reconnaissance and denial of service remain possible.
- **Micro-segmentation**: resources sit in small segments behind gateways (smart switches, next-generation firewalls) or host agents acting as PEPs.
- **Network infrastructure and software defined perimeters**: an overlay network whose controller (the PA) builds paths on the PE's decisions.

**Four deployment models** say where the PEP physically sits: a device **agent plus gateway** in front of each resource; an **enclave gateway** in front of a group (for legacy systems, but subjects may see resources they cannot use); a **resource portal** with no client software (suits contractors' own devices, but the device is visible only while connected, and the portal can be attacked); and **application sandboxing** on the device.

**What can go wrong** (section 5 of the document):

- **Subversion of the decision process.** No communication happens unless the PE and PA approve it, so an administrator who can change PE rules, or a compromised PA, can grant anything. Configuration changes must be logged and audited.
- **Denial of service.** If the PEP or PE/PA is unreachable, work stops; the document suggests secured cloud hosting or replication, and notes the same risk exists for legacy VPNs.
- **Stolen credentials and insiders.** Zero trust stops a compromised account reaching resources outside its normal purview, but not those it is allowed to use, so valuable accounts become the targets.
- **Visibility** into encrypted traffic, and the **stored logs and policies themselves**, which tell an attacker which accounts are worth stealing.
- Dependence on proprietary formats and on non-person entities such as automated agents.

> **warn:** Zero trust concentrates trust in the policy engine, the administrator, the identity provider and the device inventory. Protect them as the most critical systems you run, and treat a change to access policy as a security event.

**Quiz:** A company lets contractors use their own laptops and cannot install software on them. Which SP 800-207 deployment model fits, and what is its main weakness?
A. Device agent and gateway; contractors can bypass the agent
B. Resource portal; the enterprise can assess the device only while it is connected to the portal, and the portal is exposed to attack
C. Enclave gateway; it cannot protect legacy databases
D. Application sandboxing; sandboxes cannot reach the network

*Answer:* B. Resource portal; the enterprise can assess the device only while it is connected to the portal, and the portal is exposed to attack. A resource portal needs no client software, which suits bring-your-own-device. SP 800-207 notes the trade-off: limited, connection-time-only view of the device, and a portal that attackers can find and target with denial of service.

**Quiz:** During a session the policy engine learns that the device is infected and revokes access. Which component carries out that decision?
A. The policy engine itself, by blocking packets
B. The resource, by logging the user out
C. The policy administrator, by signalling the PEP to terminate the session
D. The SIEM, by alerting an analyst

*Answer:* C. The policy administrator, by signalling the PEP to terminate the session. The PE decides and logs; the PA executes, including revoking an earlier approval by telling the PEP to shut the connection. The PEP is what actually terminates the traffic. A SIEM alert alone does not close anything.

## Lesson 10: The trust algorithm: criteria, scores and context

SP 800-207 calls the policy engine the brain and its **trust algorithm** (TA) the brain's primary thought process. Its inputs fall into five groups:

- the **access request**: the resource, plus facts about the requester such as OS version and patch level;
- the **subject database**: who is asking, their attributes and privileges, and possibly past behaviour;
- the **asset database**: the known state of each device, compared with what the device reports now;
- **resource requirements**: the minimum for this resource, such as MFA (multi-factor authentication) or a network location;
- **threat intelligence**: known attacks, malware and suspicious traffic from the device.

The document then separates trust algorithms along two axes. **Criteria-based** algorithms grant access only if every configured criterion is met; **score-based** ones compute a weighted confidence and compare it with a threshold per resource. **Singular** algorithms judge each request alone; **contextual** ones also consider the subject's recent history.

```
def criteria_based(req):            # every criterion must hold
    return (req["mfa"] and req["managed"] and req["patched"]
            and req["group"] == "hr")

WEIGHTS = {"mfa": 30, "managed": 25, "patched": 20, "usual_hours": 15, "known_place": 10}
def score_based(req, threshold):    # weighted confidence vs per-resource threshold
    score = sum(w for k, w in WEIGHTS.items() if req[k])
    return score, score >= threshold

def contextual(records_today, alert_at=100):  # NIST HR example: 20-30 is normal
    return "step-up auth + alert" if records_today > alert_at else "allow"

base = dict(mfa=True, managed=True, patched=True, usual_hours=True,
            known_place=True, group="hr")
night = dict(base, usual_hours=False, known_place=False)
unpatched = dict(base, patched=False)

for name, r in [("day", base), ("night", night), ("unpatched", unpatched)]:
    print(f"{name:9} criteria={criteria_based(r)!s:5} score={score_based(r, 80)}")
print("record 25 of the day: ", contextual(25))
print("record 101 of the day:", contextual(101))

# Output:
# day       criteria=True  score=(100, True)
# night     criteria=True  score=(75, False)
# unpatched criteria=False score=(80, True)
# record 25 of the day:  allow
# record 101 of the day: step-up auth + alert
```
*Three requests from the same HR user through a criteria-based check, a score-based check with threshold 80, and a contextual check that counts records read today. The weights are invented for the example.*

**Predict:** Before reading the output: the night request is the same user on the same healthy laptop, outside usual hours and from an unfamiliar place. The unpatched request is in the office during the day. Which algorithm allows which?

*Answer:* **They disagree in both directions.** The criteria-based check never looked at time or place, so it allows the night request; it requires a patched device, so it refuses the unpatched one. The score-based check loses 25 points at night and refuses (75 below 80), but loses only 20 for the missing patches and allows (exactly 80).

Neither is wrong by itself. The criteria version cannot express "unusual, ask for more"; the score version lets a strong factor make up for a missing one that should have been mandatory.

**Animation: Confidence scores against the resource threshold**
1. Score-based, threshold 80: day scores 100, night 75 (refused), unpatched 80 (allowed, just). The patch level was outweighed by the other factors.
2. Raise the threshold to 90 for a sensitive resource: only the day request passes. Simple, but every unusual request is now refused rather than challenged.
3. A common fix mixes both: patch level as a hard criterion (the unpatched request is refused before scoring, shown as 0), the score for the rest, and step-up MFA between 70 and 80.

**Context catches what single requests hide.** SP 800-207's example: an HR employee normally opens 20 to 30 employee records a day, so a contextual algorithm may alert when requests suddenly exceed 100, or arrive after hours, which could be an attacker exfiltrating records with a compromised HR account. A singular algorithm sees each request as allowed, because each one is within the role. The cost is state: the engine must remember recent behaviour for every subject. The document says a TA should ideally be contextual, but warns that constant re-prompting for normal behaviour hurts usability, and that initial deployments go through a **tuning phase** where some good requests are wrongly refused.

**Defender view.** Tenet 7 asks you to collect information and use it. In practice: log every decision with its inputs (who, which device, which resource, which factors passed or failed, the score and the threshold) so an analyst can answer "why was this allowed?" after an incident. Alert on patterns the algorithm can see but may not block, such as a sudden rise in records per day, a new device for a privileged user, or many refusals for one account. Review the weights and thresholds like code, because changing them changes who gets in.

> **warn:** A score hides which factor failed. If a control must always hold (a patched OS for admin consoles, phishing-resistant MFA for payroll), make it a criterion, not a weight that other good signals can outvote.

**Quiz:** An attacker with a stolen HR account reads employee records slowly, 25 a day, during office hours, from the victim's own laptop. Which algorithm design is most likely to catch it?
A. A singular, criteria-based algorithm
B. A singular, score-based algorithm
C. A contextual algorithm that also uses other signals such as data destinations
D. None: zero trust cannot detect insiders at all

*Answer:* C. A contextual algorithm that also uses other signals such as data destinations. Every request is valid alone, so singular designs allow all of them. Even the contextual record count stays normal here; SP 800-207 notes an attacker with valid credentials can still reach what the account may use. Context plus other signals (where the data goes, new behaviour) gives the best chance. It is hard, not impossible.

**Quiz:** Why does SP 800-207 warn about a tuning phase?
A. Because trust algorithms need training data before they work at all
B. Because new criteria and weights will wrongly deny some legitimate requests until they are adjusted to real workflows
C. Because policy engines are slow at first
D. Because the law requires a pilot

*Answer:* B. Because new criteria and weights will wrongly deny some legitimate requests until they are adjusted to real workflows. Policies written from documents rarely match how people actually work. Expect false denials and adjust, the same lesson as BeyondCorp's logging mode, while measuring how many wrong decisions the business will tolerate.

## Lesson 11: Identity-aware proxies and ZTNA versus the VPN

Tiny example: a contractor needs one internal wiki. With a classic remote-access VPN they connect and receive an internal IP address; from then on what they can reach is decided by internal network rules, which in many networks means the wiki, the file servers and the domain controller. If their laptop is infected, so is that reach.

**ZTNA** (zero trust network access) turns this around: access is brokered per application by a PEP, and applications are not reachable at all except through it. NIST SP 800-215 (*Guide to a Secure Enterprise Network Landscape*, 2022) lists three building blocks that have emerged from NIST's zero trust work and real implementations: the **client or browser**, a **controller** that acts as the policy decision point, and a **gateway** that acts as the policy enforcement point.

**Animation: One contractor, two access designs**
1. VPN: the tunnel puts the laptop on the internal network. Every internal system that allows the VPN's address range is now in reach.
2. Malware on the laptop uses the same tunnel to probe the file server and domain controller. The VPN authenticated the person once; it does not judge each connection.
3. Identity-aware proxy: each request to the wiki is checked for user, device and context. Nothing else is published, so the file server and DC are not reachable at all.
4. The trap: if the wiki is also reachable directly (a firewall slip) and trusts an identity header, anyone can send that header themselves.
5. Fixed: the wiki verifies a signed assertion from the proxy and the firewall admits only the proxy. The proxy is always invoked again.

An **identity-aware proxy** is a reverse proxy (a server that receives requests for an application and forwards them) that authenticates the user and evaluates access policy before forwarding. Google Cloud's product is literally named Identity-Aware Proxy (IAP). Its documentation says IAP passes the user's identity to the application in headers such as `X-Goog-Authenticated-User-Email` (value like `accounts.google.com:example@example.com`) and also in a signed **JWT** (JSON Web Token: signed fields, called claims, such as the user and the intended app) in the header `x-goog-iap-jwt-assertion`.

The signed-headers page is explicit about why the JWT exists: if an attacker bypasses IAP, they can forge the unsigned identity headers. Verifying the JWT protects the app if "IAP is accidentally disabled", against "misconfigured firewalls" and "unauthorized access from within the project". The page also says IAP strips any `x-goog-*` headers supplied by the client, which is why the plain header is trustworthy only on requests that really came through IAP.

```
import time, jwt  # PyJWT, with the cryptography package for ES256
from cryptography.hazmat.primitives.asymmetric import ec

# Lab stand-in for the proxy's signing key. In production the app never
# holds a private key: it fetches the proxy's published public keys.
proxy_key = ec.generate_private_key(ec.SECP256R1())
PUBLIC = proxy_key.public_key()
AUD = "/projects/123/global/backendServices/456"
ISS = "https://cloud.google.com/iap"

def user_vulnerable(h):   # trusts a plain header anyone can send
    return h.get("x-goog-authenticated-user-email")

def user_fixed(h):        # verifies the signed assertion
    try:
        claims = jwt.decode(h.get("x-goog-iap-jwt-assertion", ""), PUBLIC,
                            algorithms=["ES256"], audience=AUD,
                            issuer=ISS, leeway=30)
        return claims["email"]
    except jwt.PyJWTError as e:
        return "rejected: " + type(e).__name__

def token(aud):
    now = int(time.time())
    return jwt.encode({"email": "ana@example.com", "aud": aud, "iss": ISS,
                       "iat": now, "exp": now + 600}, proxy_key, algorithm="ES256")

cases = {
  "via proxy": {"x-goog-authenticated-user-email": "accounts.google.com:ana@example.com",
                "x-goog-iap-jwt-assertion": token(AUD)},
  "direct, forged": {"x-goog-authenticated-user-email": "accounts.google.com:boss@example.com"},
  "other app's token": {"x-goog-iap-jwt-assertion": token("/projects/123/apps/other")},
}
for name, h in cases.items():
    print(f"{name:17} | vulnerable: {user_vulnerable(h)} | fixed: {user_fixed(h)}")
```
*Run in a lab with PyJWT and cryptography. The vulnerable function believes whatever header arrives; the fixed one accepts only a token signed by the proxy's key, for this back end, from the right issuer, not expired.*

```
via proxy         | vulnerable: accounts.google.com:ana@example.com | fixed: ana@example.com
direct, forged    | vulnerable: accounts.google.com:boss@example.com | fixed: rejected: DecodeError
other app's token | vulnerable: None | fixed: rejected: InvalidAudienceError
```
*Output of the lab script: the forged header fools the vulnerable function; the fixed one rejects it (no valid signature) and rejects a genuine token minted for another application (wrong audience).*

**Why the fix works.** IAP signs the token with ES256 (ECDSA on the P-256 curve with SHA-256) and publishes its public keys; the documentation tells apps to check that the header names a known key, that the signature verifies, that `exp` is in the future and `iat` in the past (allowing 30 seconds of clock skew), that `aud` (audience) equals this back end's identifier, and that `iss` (issuer) is `https://cloud.google.com/iap`. A forged plain header carries no signature, so it fails. A genuine token minted for another application fails the audience check, which stops one compromised app from replaying its users' tokens against yours. The maximum lifetime is short, 10 minutes plus twice the skew, which limits replay. ES256 is elliptic-curve cryptography, which NIST IR 8547 deprecates after 2030, so expect proxies to move to post-quantum signatures.

In the lab code the private key exists only to mint test tokens. A real app holds no private key; it fetches the proxy's public keys and caches them, refreshing as the keys rotate.

**Defender view.** *Prevent*: verify the signed assertion in the application, and also restrict the back end's network so only the proxy can reach it (two independent layers; the earlier lesson on reference monitors called this always invoked). *Detect*: log JWT verification failures in the app; any request that reaches the back end without a valid assertion means the proxy was bypassed or misconfigured, which should never happen in normal operation. Compare the proxy's access log with the app's: requests in the app log that the proxy never saw are a bypass. *Respond*: close the direct path first, then look at what the bypass was used for.

> **key:** A proxy only protects an application if it is the only way in and the application can tell the difference. Signed, audience-bound assertions let the application check for itself.

**Quiz:** An internal app behind an identity-aware proxy reads the user from `X-Goog-Authenticated-User-Email` and nothing else. A firewall change accidentally exposes the app's load balancer to the internet. What can an attacker do, and what is the fix in the app?
A. Nothing, because the header is encrypted
B. Send the header with any email address and be treated as that user; fix by verifying the signed JWT's signature, audience and issuer
C. Only read public pages; fix by adding a CAPTCHA
D. Only cause a denial of service; fix by rate limiting

*Answer:* B. Send the header with any email address and be treated as that user; fix by verifying the signed JWT's signature, audience and issuer. The plain header is just text. IAP strips client-supplied x-goog headers, but a request that bypasses IAP never meets that filter. Google's documentation lists exactly this case, misconfigured firewalls, as a reason to verify the signed header.

**Quiz:** Why must the application check the token's `aud` claim, not only its signature?
A. Because the signature alone does not prove the token was meant for this application; a valid token for another back end would also verify
B. Because `aud` contains the user's password hash
C. Because without `aud` the token cannot be decoded
D. Because the signature covers only the header

*Answer:* A. Because the signature alone does not prove the token was meant for this application; a valid token for another back end would also verify. Every app behind the same proxy sees tokens signed by the same keys. The audience binds a token to one back end, so a token captured by, or issued for, another application is rejected, as the lab's InvalidAudienceError shows.

## Lesson 12: Case: VPN appliances under attack, Pulse 2021 and Ivanti 2024

A remote-access VPN gateway is, by design, a program that anyone on the internet can talk to before they have logged in, sitting at the edge with a foot inside the network and seeing every employee's password as they type it. When that program has a bug, the castle gate itself changes sides.

**April 2021: Pulse Connect Secure.** On 20 April 2021 CISA issued Emergency Directive 21-03 after observing active exploitation of Pulse Connect Secure, a widely used SSL VPN. Exploitation could let an attacker "place webshells on the appliance" (a **webshell** is a small script on a web server that runs commands sent to it) for persistent access. One of the flaws, CVE-2021-22893, is described in the US National Vulnerability Database (NVD) as an authentication bypass that "can allow an unauthenticated user to perform remote arbitrary code execution". The directive warned that "adversaries are known to maintain persistence over upgrade cycles", so agencies had to run the vendor's integrity tool even if fully updated, and isolate any appliance with mismatched files.

**December 2023 to March 2024: Ivanti Connect Secure** (the same product line, renamed). In the second week of December 2023 Volexity, a security firm, saw lateral movement (an intruder hopping between machines inside) and webshells on internal servers. The trail led to the internet-facing Ivanti VPN appliance, whose logs had been wiped; suspicious activity went back to 3 December.

From memory images Volexity found two chained zero-days: CVE-2023-46805, an authentication bypass, and CVE-2024-21887, a command injection (input run as an operating system command). The attacker, tracked as UTA0178 and believed to be a Chinese nation-state actor, backdoored a CGI script (Common Gateway Interface: a program a web server runs per request), changed the login page's JavaScript to steal typed passwords, and used them on internal systems over RDP, SMB and SSH. Both published on 10 January 2024, with a temporary mitigation. Five days later [Volexity found](https://www.volexity.com/blog/2024/01/15/ivanti-connect-secure-vpn-exploitation-goes-global/) over 1,700 compromised devices worldwide.

**Animation: Ivanti Connect Secure, day 0 = 1 December 2023**
1. From 3 December the attacker is inside through the VPN appliance. In the second week Volexity notices the lateral movement, not the appliance itself.
2. 10 January: disclosure with a mitigation, before patches exist. Within days exploitation spreads beyond one actor: over 1,700 compromised devices by 15 January.
3. 19 January: CISA's Emergency Directive 24-01. 31 January: supplemental direction to disconnect every Ivanti Connect Secure and Policy Secure appliance by 2 February.
4. 8 February: another flaw, CVE-2024-22024, and new updates; agencies must apply them by 12 February. By 1 March they must reset credentials connected to the devices.

**CISA's response shows what an edge compromise costs.** The supplemental direction (February 2024) said defenders "should assume a sophisticated threat actor may deploy rootkit-level persistence that can survive a factory reset", and that continuing to run the devices "carries significant risk". To bring one back, agencies had to export the configuration, factory reset, rebuild on a supported version, revoke and reissue every certificate, key and password connected to it, and reset the admin and API keys. Because the VPN handled domain logins, agencies had to "assume domain accounts associated with the affected products have been compromised" and, by 1 March, reset passwords twice for on-premises accounts, revoke Kerberos tickets (Kerberos is the Windows domain login protocol; its tickets stand in for the password), then revoke cloud tokens in hybrid setups and disable cloud-joined devices.

A patch closes the hole. It does not take back the passwords captured from the login page, the tickets issued with them, or a webshell the attacker planted earlier.

**The architectural argument.** Ivanti's appliance was a policy enforcement point, and a perimeter one: once it fell, the attacker held the gate and everything behind it trusted the gate. Zero trust answers with three changes. Access is per application, so a stolen session reaches one service, not a network. Users authenticate at an identity provider with phishing-resistant MFA, so a modified login page does not collect reusable passwords. Applications check every request themselves, so a foothold at the edge is not one inside.

Be honest about the limit. An identity-aware proxy or ZTNA service is also software at the internet edge that parses requests before login; SP 800-207 itself warns that portals can be discovered and attacked. What changes is what that component can reach and see once compromised. Ask of any edge product: what does it reach, can you see its logs from outside it, can you check its integrity, how fast is it patched. The course *Edge devices and exposure management: VPNs, firewalls and appliances* covers that side in depth.

**Defender view.** *Detect*: Volexity's signals were network ones, because the appliance's own logs had been wiped: outbound connections from the appliance's management address, reverse tunnels, webshells appearing on internal web servers, and RDP or SMB logins using credentials of VPN users from unusual hosts. Ivanti's integrity checker found mismatched or new files on many compromised devices, but a joint CISA advisory (AA24-060B, 29 February 2024) found that both the internal and external checkers missed some compromises, so a clean result does not prove a device is clean. Send appliance logs to a SIEM in real time so wiping the device does not wipe the evidence. *Respond*: isolate, preserve memory and disk images, follow the vendor's rebuild, rotate every secret the device touched and every credential typed through it, and hunt on systems it connected to.

> **warn:** Mitigation is not remediation. Volexity's disclosure warned that a mitigation "does not remedy a past or ongoing compromise". After an edge device is exploited, assume its secrets and its users' credentials are gone, and rotate them.

**Quiz:** An agency patched its Ivanti appliances on the day updates appeared. Why did CISA still require resetting domain passwords twice and revoking Kerberos tickets?
A. Because the patch itself reset all passwords incorrectly
B. Because credentials typed through a compromised login page, and tickets issued with them, stay valid after the patch
C. Because Kerberos tickets expire too slowly to matter
D. Because the law requires annual password changes

*Answer:* B. Because credentials typed through a compromised login page, and tickets issued with them, stay valid after the patch. The attacker harvested credentials by modifying the login page and could have used them to obtain tickets and tokens. Patching the appliance removes the entry point, not the stolen access. Resetting twice and revoking tickets and tokens invalidates what was taken.

**Quiz:** Which design most limits the damage if the remote-access component at the edge is fully compromised?
A. A bigger VPN appliance with more CPU
B. A VPN that gives remote users the whole internal network, plus a strong perimeter firewall
C. Per-application access where each application verifies a signed, audience-bound identity assertion and users authenticate with phishing-resistant MFA at a separate identity provider
D. Hiding the VPN's address from public DNS

*Answer:* C. Per-application access where each application verifies a signed, audience-bound identity assertion and users authenticate with phishing-resistant MFA at a separate identity provider. Per-application access limits reach; app-side verification means a foothold at the edge is not trusted by default; phishing-resistant MFA at a separate identity provider means a hijacked edge page does not yield reusable passwords. Hiding the address is security by obscurity, and internet-wide scans find it anyway.

## Lesson 13: Segmentation and microsegmentation, planned from real traffic

The prerequisites defined segmentation and microsegmentation and walked through Target's flat network. This lesson is about designing them.

CISA's *Microsegmentation in Zero Trust, Part One* (July 2025) separates two scales. **Macrosegmentation** divides a network into large chunks for business needs: development apart from production, a DMZ, user networks apart from server networks. A **DMZ** (demilitarised zone; [NIST SP 800-41](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf) traces it to buffer zones between warring countries) is a firewall interface for hosts such as public web and mail servers, whose traffic to the internal network still passes the firewall. **Microsegmentation** divides further, down to a single workload, and its rules may be dynamic and enforced in hosts, applications or platforms as well as in network devices.

CISA also says the old idea of **trust zones**, where some firewall interfaces are "trusted", needs updating: segments should be drawn by risk, visibility and control, not by an assumption that inside is safe.

**Name the workloads, not the addresses.** NIST SP 800-215 lists prerequisites for microsegmentation, starting with a unique **application identity** for each workload, because proxies, NAT (network address translation), moving virtual machines and load balancers make IP addresses useless as identity. Its example is a **SPIFFE ID** (from SPIFFE, the Secure Production Identity Framework for Everyone, an open standard): a URI of the form `spiffe://trust-domain/workload-identifier`, carried in a verifiable document called an SVID, either a short-lived X.509 certificate (the standard public key certificate format, the one TLS uses) or a JWT. Then come discovering the workloads, grouping those with identical security needs, and mapping the groups onto the infrastructure.

**Measure blast radius.** If an attacker takes over one host, everything that host may connect to is the next step. The code below models a small retail network and counts what the vendor portal can eventually reach, assuming each reachable host can also be taken over.

```
from collections import deque

HOSTS = ["vendor-portal", "laptop", "billing-app", "billing-db",
         "pos-1", "pos-2", "pos-mgmt", "file-server", "dc"]

def flat(src, dst):                 # one big zone: everything talks to everything
    return src != dst

ALLOW = {                           # microsegmented: only flows the business needs
    "vendor-portal": {"billing-app"},
    "laptop":        {"billing-app", "file-server", "dc"},
    "billing-app":   {"billing-db", "dc"},
    "pos-mgmt":      {"pos-1", "pos-2"},
}
def segmented(src, dst):
    return dst in ALLOW.get(src, set())

def reachable(start, may_connect):  # breadth-first search over allowed flows
    seen, todo = {start}, deque([start])
    while todo:
        h = todo.popleft()
        for nxt in HOSTS:
            if nxt not in seen and may_connect(h, nxt):
                seen.add(nxt)
                todo.append(nxt)
    return sorted(seen - {start})

for policy in (flat, segmented):
    r = reachable("vendor-portal", policy)
    print(f"{policy.__name__:9} {len(r)} hosts reachable: {r}")

# Output:
# flat      8 hosts reachable: ['billing-app', 'billing-db', 'dc', 'file-server', 'laptop', 'pos-1', 'pos-2', 'pos-mgmt']
# segmented 3 hosts reachable: ['billing-app', 'billing-db', 'dc']
```
*Blast radius as graph reachability (breadth-first search). Flat: everything. Segmented to the flows the business needs: three hosts, and the list shows exactly which paths remain.*

**Animation: Allowed connections, source (row) to destination (column)**
1. Flat network: 72 of 72 possible connections between different hosts are allowed. From the vendor portal an attacker can reach every till.
2. Microsegmented: 8 allowed flows, each one a business need. Tills accept connections only from their management server.
3. The remaining paths: portal to billing app, then on to its database and the domain controller. Segmentation did not remove them; it showed you where to harden next (which ports, which identity).

**A phased approach.** CISA's four phases: (1) identify candidate resources, starting with what is easiest to move and later the most critical; (2) identify their dependencies, with the people who run them; (3) choose segmentation policies; (4) deploy, first in a **permissive mode** that flags violations without blocking, to find missed dependencies, then enforce, with documentation and a channel for users to report breakage. It is the same method as BeyondCorp's logging and enforcement modes.

The second script replays 30 days of summarised flow records against a proposed policy in permissive mode.

```
from collections import Counter

PROPOSED = {("laptop", "billing-app", 443), ("billing-app", "billing-db", 5432),
            ("pos-mgmt", "pos-1", 22), ("pos-mgmt", "pos-2", 22)}

# 30 days of flow records (src, dst, port, count), summarised
observed = [("laptop", "billing-app", 443, 51234), ("billing-app", "billing-db", 5432, 880412),
            ("pos-mgmt", "pos-1", 22, 310), ("pos-mgmt", "pos-2", 22, 297),
            ("billing-app", "backup", 873, 30),        # nightly backup nobody listed
            ("laptop", "pos-1", 3389, 2)]              # someone remote-desktops to a till

would_block = Counter()
total = 0
for src, dst, port, n in observed:
    total += n
    if (src, dst, port) not in PROPOSED:       # permissive mode: log, do not drop
        would_block[(src, dst, port)] += n
eligible = 100 * (total - sum(would_block.values())) / total
print(f"eligible traffic: {eligible:.4f}%")
for flow, n in would_block.most_common():
    print("would block:", flow, n)

# Output:
# eligible traffic: 99.9966%
# would block: ('billing-app', 'backup', 873) 30
# would block: ('laptop', 'pos-1', 3389) 2
```
*Permissive mode in miniature: count what would be blocked before blocking it. The two leftovers need different answers.*

Read the leftovers as an architect. The backup flow (30 connections a night) is a missed dependency: confirm it with the owner and add it, narrowly. The laptop opening a remote desktop to a till is not a dependency to add but a finding to investigate: either an undocumented support process, which should go through the management server, or someone who should not be there. Eligible traffic is already 99.9966%, so a percentage alone would have hidden both.

**Defender view.** Once enforcement is on, a denied flow inside a microsegmented network is a high-quality signal, because legitimate traffic was mapped first. A till that suddenly tries to reach the file server is worth an alert. Keep the flow records: they are both your policy source and your evidence.

> **warn:** Segmenting by host pairs is not the finish line. The billing app still talks to the domain controller; restrict that flow to the authentication ports it needs and to the app's own identity, and watch it closely.

**Quiz:** In permissive mode, a proposed policy would block a nightly connection from the billing app to the backup server, and two remote-desktop sessions from a staff laptop to a till. What should happen next?
A. Allow both, since together they are under 0.01% of traffic
B. Block both immediately, since anything unlisted is an attack
C. Confirm the backup dependency with its owner and add it narrowly; investigate the till sessions before deciding anything
D. Switch back to a flat network until all flows are documented

*Answer:* C. Confirm the backup dependency with its owner and add it narrowly; investigate the till sessions before deciding anything. Permissive mode exists to find missed dependencies (the backup) and anomalies (remote desktop to a till). Tiny percentages can hide both. Blanket allow or block skips the analysis that makes the policy right.

**Quiz:** Why does SP 800-215 put a unique application identity first among microsegmentation prerequisites?
A. Because IP addresses change and are hidden by NAT, proxies, load balancers and moving VMs, so policy written on addresses cannot say which workload is talking
B. Because identities are cheaper to store than addresses
C. Because firewalls cannot read IP headers
D. Because SPIFFE is required by law

*Answer:* A. Because IP addresses change and are hidden by NAT, proxies, load balancers and moving VMs, so policy written on addresses cannot say which workload is talking. Policy should say which workload may call which, and only a verifiable workload identity (such as a SPIFFE ID in a short-lived certificate) survives the address changes of modern infrastructure.

## Lesson 14: SASE, SSE and the cloud edge: SD-WAN, SWG, CASB and FWaaS

Tiny example: a company with 40 branch offices and many home workers bought a firewall, a web filter and a data loss prevention appliance for its headquarters. To be protected, every branch's and home worker's traffic is sent to headquarters first, then out to the SaaS email system in the cloud, and back. It is slow, and anyone not on the VPN is not protected at all.

The industry's answer has a stack of acronyms. NIST SP 800-215 (November 2022) defines most of them.

- **SD-WAN** (software-defined wide area network): separates the WAN's control plane from its data plane so routing, access control and traffic priority are set centrally per application.
- **SWG** (secure web gateway): fundamentally a web filter for outbound user traffic, inspecting HTTP and HTTPS and blocking malicious sites, wherever the user is.
- **FWaaS** (firewall as a service): firewall functions delivered from the cloud.
- **ZTNA**: per-application access, as in the previous lessons.

- **CASB** (cloud access security broker): software that sits between an enterprise's users (cloud service customers) and its cloud service providers. SP 800-215 says the first generation mainly discovered which cloud services people used, exposing **shadow IT** (applications used without IT's approval). Current CASBs enforce policy on cloud apps: data loss prevention (DLP) on data going in and out, detecting account hijacking and unusual behaviour (UEBA, user and entity behaviour analytics), and flagging misconfigured cloud resources.

**SASE** (secure access service edge). SP 800-215 says Gartner, an IT research firm, coined the term in 2019 for an architecture that converges networking and security functions and delivers them as a cloud service from globally distributed **points of presence** (PoPs). Its point: the services "are not new but simply delivered together as a single package". The minimum security services in most offerings, per SP 800-215, are firewall, SWG, anti-malware, IPS (intrusion prevention), CASB and DLP.

**SSE** (security service edge), a later Gartner term (2021), is the security half of SASE without the WAN networking: typically SWG, CASB and ZTNA. Microsoft, for example, [says](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) that Microsoft Entra Internet Access and Microsoft Entra Private Access make up its SSE solution, under the name Global Secure Access.

**Animation: Backhaul through headquarters versus a SASE edge**
1. Backhaul: branch and home traffic travels to headquarters to pass the security stack, then out to the cloud. Every trip to SaaS takes the long way.
2. A home worker who is not on the VPN goes straight to SaaS with none of the controls. Policy depends on where the user happens to be.
3. SASE: the same controls (SWG, CASB, FWaaS, ZTNA, DLP) run in the provider's nearby point of presence. Everyone gets one policy, wherever they connect from.
4. The trade-off: the provider now decrypts and sees much of your traffic, and its outage is your outage. It has joined your trusted computing base.

```
from collections import defaultdict

SANCTIONED = {"mail.example-saas.com", "crm.example-saas.com"}
# proxy log lines: user, destination host, bytes uploaded
LOG = """ana mail.example-saas.com 12000
bo  files.freeshare.example 48000000
ana crm.example-saas.com 3000
cy  files.freeshare.example 52000000
bo  notes.quickpad.example 9000
cy  mail.example-saas.com 15000"""

usage = defaultdict(lambda: {"users": set(), "up": 0})
for line in LOG.splitlines():
    user, host, up = line.split()
    usage[host]["users"].add(user)
    usage[host]["up"] += int(up)

for host, u in sorted(usage.items(), key=lambda kv: -kv[1]["up"]):
    tag = "sanctioned" if host in SANCTIONED else "SHADOW IT"
    print(f"{tag:10} {host:25} users={len(u['users'])} uploaded={u['up'] // 1000:,} kB")

# Output:
# SHADOW IT  files.freeshare.example   users=2 uploaded=100,000 kB
# sanctioned mail.example-saas.com     users=2 uploaded=27 kB
# SHADOW IT  notes.quickpad.example    users=1 uploaded=9 kB
# sanctioned crm.example-saas.com      users=1 uploaded=3 kB
```
*First-generation CASB work in miniature: group proxy log lines by destination, mark unsanctioned services, and rank by data uploaded. The domains are invented.*

**Reading the output.** The unsanctioned file-sharing site has received 100 MB from two people. That is the CASB's discovery role: it turns "someone might be using shadow IT" into names, volumes and services. The next steps are policy and people, not just blocking: find out why staff needed it, offer a sanctioned alternative, then apply DLP rules and block the rest.

**Architecture trade-offs.** SASE and SSE move enforcement points to a provider. That brings one policy for every location and fewer appliances to patch, but the provider decrypts traffic to inspect it (so it is now in your TCB), an outage there stops your work (SP 800-207 warns that a hosting provider "may also accidentally take a cloud-based PE or PA offline"), and policies may be hard to move to another vendor (SP 800-207's reliance on proprietary formats). Ask what logs you get, where traffic is decrypted, and how you would leave.

> **key:** SASE is a delivery model, not a new control. Underneath it are the same enforcement points as before (firewall, web filter, CASB, ZTNA), moved from your data centre to someone else's points of presence.

**Quiz:** Security wants to know which unapproved cloud file-sharing services employees use and how much data goes to each. Which component is designed for this?
A. SD-WAN
B. CASB
C. A stateful firewall
D. DNSSEC

*Answer:* B. CASB. Discovery of cloud service use (shadow IT) was the first-generation CASB's main job, and current CASBs add data protection and policy enforcement on those services. SD-WAN routes traffic; a firewall sees addresses and ports, not services and uploads per user; DNSSEC authenticates DNS answers.

**Quiz:** A vendor sells SWG, CASB and ZTNA from its cloud, but no SD-WAN or WAN optimisation. Which term fits best?
A. SASE
B. SSE
C. FWaaS
D. NGFW

*Answer:* B. SSE. SSE is the security service set without the WAN networking half; adding SD-WAN makes it SASE. FWaaS is a single function, and an NGFW (next-generation firewall) is usually an appliance.

## Lesson 15: Measuring the journey: CISA's maturity model and a migration plan

No organisation switches to zero trust in one step. SP 800-207 says most will "operate in a hybrid zero-trust/perimeter-based mode for an indefinite period", and calls implementation "a journey rather than a wholesale replacement". So architects need a way to say where they are and what comes next.

In the US federal government the push came from **Executive Order 14028** (May 2021) and the Office of Management and Budget's memorandum **M-22-09** (26 January 2022), which required agencies to meet specific zero trust goals by the end of fiscal year 2024. For example: staff use enterprise-managed identities with **phishing-resistant MFA**; agencies keep a complete inventory of devices; they encrypt DNS requests and HTTP traffic internally and begin breaking their perimeters into isolated environments; and, with a shorter deadline of one year, each agency must pick at least one FISMA Moderate system (a system rated moderate impact under the US Federal Information Security Modernization Act) that requires authentication and make it work fully over the public internet.

M-22-09 organises its goals by the pillars of **CISA's Zero Trust Maturity Model**, now in version 2.0 (April 2023). It has five **pillars**: Identity, Devices, Networks, Applications and Workloads, and Data. Three **cross-cutting capabilities** apply to all of them: Visibility and Analytics, Automation and Orchestration, and Governance.

Each pillar is rated at one of four stages:

- **Traditional**: manual lifecycles and attributes, static policies, one pillar at a time, least privilege set only at provisioning.
- **Initial**: starting automation, initial cross-pillar solutions, some responsive changes to least privilege, aggregated visibility of internal systems.
- **Advanced**: automated controls where applicable, centralised visibility and identity control, enforcement integrated across pillars, least privilege adjusted by risk and posture.
- **Optimal**: fully automated, just-in-time lifecycles, dynamic least privilege enterprise-wide, cross-pillar interoperability with continuous monitoring.

Each pillar may advance at its own pace until cross-pillar coordination is needed.

Two rows from the model make the stages concrete.

**Identity, authentication.** Traditional: passwords or MFA with static access. Initial: MFA, possibly with a password as one factor, plus validation of multiple entity attributes (such as locale or activity). Advanced: phishing-resistant MFA begins for all identities, including initial passwordless MFA through FIDO2 (passwordless protocols from the FIDO (Fast IDentity Online) Alliance and the W3C, the World Wide Web Consortium) or PIV (the US federal Personal Identity Verification smart card). Optimal: identity validated continuously with phishing-resistant MFA, "not just when access is initially granted".

**Networks, segmentation.** Traditional: large perimeter or macro-segmentation with minimal restrictions inside segments. Initial: isolation of critical workloads. Advanced: more ingress and egress micro-perimeters and service-specific interconnections. Optimal: fully distributed micro-perimeters around application profiles, with dynamic just-in-time and just-enough connectivity.

**Animation: Fictional self-assessment (0 Traditional to 3 Optimal)**
1. Year one, invented numbers: identity is Initial (MFA, not yet phishing-resistant), networks Traditional (a flat internal network behind a VPN), data Traditional.
2. The plan targets the weakest pillars that unlock others: a device inventory feeds access decisions in identity and networks, so devices and networks move first.
3. Year two: phishing-resistant MFA rolls out (identity Advanced) and one internal app runs over the internet behind an access proxy. Data remains the gap to plan next.

**From scores to a plan.** SP 800-207 section 7.3 gives the order of work for a perimeter-based network:

1. Identify the actors: people and non-person entities such as service accounts, with extra scrutiny for administrators and developers.
2. Identify the assets: devices, accounts, applications and certificates, and catalogue unmanaged devices and shadow IT as well as possible.
3. Identify key business processes and evaluate the risk of running each.
4. Formulate access policies for one candidate process.
5. Identify candidate solutions.
6. Deploy initially and monitor, at first in a reporting-only mode that grants most requests and compares the logs with the policy.
7. Expand to the next process.

For worked examples, NIST SP 1800-35 (June 2025) documents 19 example implementations that NIST's National Cybersecurity Center of Excellence built with 24 collaborators from commercial products, with lessons learned and mappings to common standards.

> **warn:** A maturity score measures capabilities, not outcomes. An agency can be Advanced in every pillar and still be breached through an unpatched edge appliance. Track both: the stage per pillar, and evidence such as how many apps still need a VPN and how many accounts still use phishable MFA.

**Quiz:** An agency authenticates users with a password plus a one-time code from an app, and at login also checks attributes such as the user's usual locale and recent activity. It has no phishing-resistant authenticators yet. Which CISA identity stage does this best match?
A. Traditional
B. Initial
C. Advanced
D. Optimal

*Answer:* B. Initial. MFA that may include a password, plus validation of several entity attributes such as locale or activity, is Initial. Traditional is passwords or MFA with static access and no attribute checks. Advanced begins phishing-resistant MFA for all identities; Optimal validates identity continuously.

**Quiz:** According to SP 800-207's migration steps, what should an organisation do before formulating policies for its first zero trust candidate?
A. Buy a ZTNA product
B. Identify its actors, its assets and its key business processes with their risks
C. Turn off the VPN
D. Reach the Optimal stage in the identity pillar

*Answer:* B. Identify its actors, its assets and its key business processes with their risks. Policies need something to talk about: who the subjects are, what the resources are, and which processes matter most. Buying a product or turning off the VPN first is how migrations break real work.

## Lesson 16: Running a security design review

A **security design review** (or architecture review) examines a proposed design before it is built, or before a significant change, and records what must change. It is cheaper to move a box on a diagram than to rebuild a service. Its inputs are the ones you already know how to make: a data flow diagram with trust boundaries and a threat model from the prerequisites, plus the architecture views from this course: domains, enforcement points and the trusted computing base.

A useful set of lenses comes from the UK's National Cyber Security Centre (NCSC), whose secure design principles are grouped in five categories:

1. **Establish the context**: know every component and what it is for.
2. **Make compromise difficult**.
3. **Make disruption difficult**.
4. **Make compromise detection easier**.
5. **Reduce the impact of compromise**.

Questions that turn this course into a checklist:

- **Enforcement points.** For each trust boundary, what checks the request? Can anything reach the resource without it (always invoked)? Is the check small enough to review?
- **TCB.** What must be trusted? Is it inventoried, monitored and patched first?
- **Model.** What is the harm: disclosure (labels, Bell-LaPadula), contamination (Biba), invalid change (Clark-Wilson), conflict of interest (Brewer-Nash)? Does the design enforce the matching rule?
- **Trust decisions.** Which signals does the policy use, criteria or scores, per session or per request? What happens on a policy engine outage?
- **Blast radius.** If this component is fully compromised, what can it reach and what secrets does it hold? Ask it of every box, including the security products.
- **Evidence.** What logs prove a decision, and do they leave the component in real time?
- **Assurance.** For bought components, what does the certification actually cover?

**Animation: Reviewing a partner billing portal**
1. The proposal: partners log into a VPN, land on the internal network, and use the billing app, which writes invoices. A reporting job also writes to the database.
2. F1: the VPN gives partners the whole internal network, the Target pattern from the prerequisites. One partner's infected laptop has the reach of an employee's.
3. F2: the app takes the partner's identity from an X-Partner-Id header any client can send, and its back end is reachable directly: the forged-header problem from the identity-aware proxy lesson.
4. F3: the reporting job has UPDATE on invoices, an uncertified writer in Clark-Wilson terms. A bug there corrupts billing silently.
5. Revised design: an identity-aware proxy publishes only the billing app, the app verifies signed assertions, and reporting reads a replica. Each finding has an owner, and the decision says which must be fixed before launch.

```
review: partner-billing-portal
date: 2026-11-02
reviewers: [security-architecture, billing-team]
findings:
  - id: F1
    severity: high
    finding: Partners connect by VPN and land on the internal network.
    evidence: VPN profile 'partners' routes 10.0.0.0/8.
    recommendation: Publish only the billing app through an identity-aware
      proxy; remove the partner VPN profile.
    owner: network-team
  - id: F2
    severity: high
    finding: Billing app takes the partner's identity from an X-Partner-Id
      header that any client can send.
    evidence: app/auth.py reads the header; backend also reachable on :8080.
    recommendation: Verify the proxy's signed assertion (signature, aud,
      iss, exp); firewall the backend to proxy addresses only.
    owner: billing-team
  - id: F3
    severity: medium
    finding: Nightly reporting job writes to the invoices table directly.
    evidence: role 'reporting' has UPDATE on invoices.
    recommendation: Read-only replica for reporting; only the invoice
      service writes invoices (Clark-Wilson E1).
    owner: data-team
decision: approved with F1 and F2 fixed before launch; F3 by next quarter.
```
*A review record in YAML. Each finding has a severity, evidence someone can check, a concrete recommendation, and an owner; the decision says what blocks launch.*

**Writing findings people act on.** State the risk in terms of the system ("partners land on the internal network"), not a principle name. Give evidence that can be checked (a config line, a route, a role grant). Recommend a specific change and, where you can, the smallest one that closes the risk. Assign an owner. Separate what blocks launch from what can follow. Many teams also keep **architecture decision records**: short documents capturing one decision, its context, the options considered and the consequences, so the next reviewer knows why the design looks the way it does, including risks that were knowingly accepted and by whom.

Review is not a one-time gate. Re-review when trust boundaries move: a new partner, a new data store, an internet-facing endpoint, a new identity provider.

> **tip:** For every box on the diagram ask: if this is fully compromised, what can it reach, what secrets does it hold, and who would notice? Include the security components. Edge VPNs, proxies, identity providers and policy engines are boxes too.

**Practise.** Only on systems you own or are explicitly allowed to test.

- [PortSwigger Web Security Academy: access control](https://portswigger.net/web-security/access-control): free labs on broken enforcement points, the bug class behind most bypasses in this course.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure app to practise reviewing and testing a whole design.
- In a home lab, put [OAuth2 Proxy](https://oauth2-proxy.github.io/oauth2-proxy/) (an open-source authenticating reverse proxy) in front of a toy app, then check whether the app can be reached directly and what identity headers it trusts.
- Follow the [SPIFFE/SPIRE getting started guide](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/) to issue workload identities on your own machine.
- Rate an organisation you know against the [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model), pillar by pillar.

**Quiz:** A design gives an internal analytics service read access to the customer database and a direct network path to the payment processor, "for convenience". Which review question exposes the problem fastest?
A. Is the service written in a memory-safe language?
B. If this service is fully compromised, what can it reach and what secrets does it hold?
C. Does the service have a CC certificate?
D. Is the database encrypted at rest?

*Answer:* B. If this service is fully compromised, what can it reach and what secrets does it hold?. Blast-radius thinking shows that one analytics bug becomes access to customer data and payments. Language choice, certification and encryption at rest matter, but none of them reveals the unnecessary path.

**Quiz:** Which finding is written so that an engineer can act on it?
A. "The design violates zero trust."
B. "Least privilege is not followed."
C. "The reporting role has UPDATE on invoices (grant in db/roles.sql line 14); move reporting to a read-only replica; owner data-team; before Q1."
D. "Consider improving database security."

*Answer:* C. "The reporting role has UPDATE on invoices (grant in db/roles.sql line 14); move reporting to a read-only replica; owner data-team; before Q1.". It states the risk in system terms, gives checkable evidence, recommends a specific change, and assigns an owner and a deadline. The others name principles or vague goals without saying what to change.

## Sources

- [NIST SP 800-207: Zero Trust Architecture (2020)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf)
- [Ward and Beyer: BeyondCorp, A New Approach to Enterprise Security (;login:, 2014)](https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf)
- [Osborn et al.: BeyondCorp, Design to Deployment at Google (;login:, 2016)](https://www.usenix.org/system/files/login/articles/login_spring16_06_osborn.pdf)
- [Google Cloud: BeyondCorp principles and mission](https://cloud.google.com/beyondcorp)
- [Google: A new approach to China (Operation Aurora disclosure, 2010)](https://googleblog.blogspot.com/2010/01/new-approach-to-china.html)
- [Microsoft Security Bulletin MS10-002 (CVE-2010-0249)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-002)
- [Bell: Looking Back at the Bell-La Padula Model (ACSAC 2005)](https://www.acsac.org/2005/papers/Bell.pdf)
- [Clark and Wilson: A Comparison of Commercial and Military Computer Security Policies (1987)](https://theory.stanford.edu/~ninghui/courses/Fall03/papers/clark_wilson.pdf)
- [Brewer and Nash: The Chinese Wall Security Policy (1989)](https://www.cs.purdue.edu/homes/ninghui/readings/AccessControl/brewer_nash_89.pdf)
- [UIUC CS461 (after Bishop): Integrity policies, Biba, Lipner and Clark-Wilson](https://courses.grainger.illinois.edu/cs461/fa2009/slides/461.6%20Integrity%20Policies.pdf)
- [DoD 5200.28-STD: Trusted Computer System Evaluation Criteria (1985)](https://csrc.nist.gov/files/pubs/conference/1998/10/08/proceedings-of-the-21st-nissc-1998/final/docs/early-cs-papers/dod85.pdf)
- [Microsoft Learn: Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)
- [SELinux Notebook: Multi-Level and Multi-Category Security](https://github.com/SELinuxProject/selinux-notebook/blob/main/src/mls_mcs.md)
- [Common Criteria portal: CC:2022 and CEM:2022](https://www.commoncriteriaportal.org/cc/index.cfm)
- [Common Criteria Recognition Arrangement (2014)](https://www.commoncriteriaportal.org/ccra/index.cfm)
- [Google Cloud: Securing your app with signed IAP headers](https://cloud.google.com/iap/docs/signed-headers-howto)
- [CISA Emergency Directive 21-03: Pulse Connect Secure](https://www.cisa.gov/news-events/directives/ed-21-03-mitigate-pulse-connect-secure-product-vulnerabilities)
- [CISA Emergency Directive 24-01 and supplemental direction: Ivanti](https://www.cisa.gov/news-events/directives/ed-24-01-mitigate-ivanti-connect-secure-and-ivanti-policy-secure-vulnerabilities)
- [Volexity: Active exploitation of two zero-days in Ivanti Connect Secure VPN](https://www.volexity.com/blog/2024/01/10/active-exploitation-of-two-zero-day-vulnerabilities-in-ivanti-connect-secure-vpn/)
- [CISA: Microsegmentation in Zero Trust, Part One (2025)](https://www.cisa.gov/sites/default/files/2025-07/ZT-Microsegmentation-Guidance-Part-One_508c.pdf)
- [NIST SP 800-215: Guide to a Secure Enterprise Network Landscape (2022)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-215.pdf)
- [CISA Zero Trust Maturity Model v2.0 (2023)](https://www.cisa.gov/sites/default/files/2023-04/zero_trust_maturity_model_v2_508.pdf)
- [OMB M-22-09: Moving the U.S. Government Toward Zero Trust (2022)](https://www.whitehouse.gov/wp-content/uploads/2022/01/M-22-09.pdf)
- [NCSC: Secure design principles](https://www.ncsc.gov.uk/collection/cyber-security-design-principles)
