# Security architecture and zero trust

How architects place controls and justify them: formal models from Bell-LaPadula to Brewer-Nash, Common Criteria assurance, BeyondCorp and NIST zero trust, ZTNA, microsegmentation, SASE and design reviews.

Security · Core · 16 lessons · about 205 minutes · https://devdump.katkode.com/courses/security-architecture-zero-trust

Why it matters: CISSP Domain 3 (security models, evaluation criteria, SASE) and CompTIA SecurityX/Security+ Security Architecture domain (19%) expect this; Biba/Clark-Wilson are absent from the existing 38 (grep: 0 hits); SASE/CASB/SD-WAN 0 hits.

Prerequisites: [Thinking like an attacker: threat models and security principles](https://devdump.katkode.com/courses/threat-modeling-principles.md), [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md), [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md)

## What you will learn

- Explain what a security architecture is, and apply the three requirements of a reference monitor to any enforcement point
- Decide if Bell-LaPadula, Biba, Clark-Wilson and Brewer-Nash allow an access, and say where each model is used today
- Read a Common Criteria claim (TOE, PP, ST, EAL, CCRA), and say what it proves and what it does not prove
- Trace a request through BeyondCorp and the NIST SP 800-207 components, and compare the criteria, score and contextual trust algorithms
- Explain why VPN appliances became a liability, and verify the assertions of an identity-aware proxy so that nobody can bypass the proxy
- Plan microsegmentation from flow data in permissive mode, and calculate the blast radius before and after
- Place SASE, SSE, SD-WAN, SWG, CASB and FWaaS in a design, and rate maturity with the CISA Zero Trust Maturity Model
- Run a security design review, and write each finding with evidence, a fix and an owner

## Lesson 1: What security architecture is: where every control sits

Each prerequisite course added one control to a small notes app. The controls were a login, an authorization check on every request, a least-privilege database role, a firewall rule and a threat model. Each control was right on its own. **Security architecture** is the decision about where all of those controls sit and what each one trusts. It also decides how the controls fit together, so that no important gap stays between them.

NIST (the US National Institute of Standards and Technology) defines a system's security architecture in SP 800-160 Vol. 1. NIST calls it a set of views of the system that conveys "how the system is partitioned into security domains and makes use of security-relevant elements to enforce security policies within and between security domains". A **security domain** is a part of the system where one set of rules applies. So security domains line up with the trust boundaries you drew in data flow diagrams.

An architect answers three questions for every design.

1. **Where are the domains?** They are every place where trust changes: browser to API, API to database, vendor to company, laptop to network.
2. **Where are the enforcement points?** Each crossing needs something that checks the request and can say no.
3. **What must we trust?** These are the parts that break the policy for everyone if they fail.

The third question has an old name. The US Department of Defense published the *Trusted Computer System Evaluation Criteria* (TCSEC) in 1985. TCSEC calls these parts the **trusted computing base** (TCB). The TCB is the totality of the hardware, firmware and software protection mechanisms that together enforce a security policy. *Trusted* here means depended on, not trustworthy. The goal is to keep the TCB small enough to examine closely.

The enforcement point also has a classic name: the **reference monitor**. James P. Anderson, a computer security consultant, led a planning study for the US Air Force. In October 1972 the study introduced the reference monitor: something that "enforces the authorized access relationships between subjects and objects". A **subject** is an active thing that asks, such as a user or a process. An **object** is the thing that a subject asks for, such as a file, a record or an API.

TCSEC quotes the three requirements that the Anderson report set for any implementation of a reference monitor:

- It must be **tamper proof**.
- It must **always be invoked**.
- It must be **small enough to be subject to analysis and tests**, the completeness of which can be assured.

You already met these requirements as design principles. "Always invoked" is complete mediation, and "small" is economy of mechanism. The rest of this course keeps finding reference monitors under new names: an authorization middleware, a policy enforcement point, an identity-aware proxy.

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
*A toy reference monitor in Python. Every file open must pass through one function, which denies by default and logs every decision.*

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
*Vulnerable and fixed versions of the export feature. Run this code after the code above. The fix works because the monitor is the only path to the object, so the deny and the log both happen.*

Architects rarely design without a template. A **reference architecture** is a reusable template that a team adapts to its own system. It names the components, says what each one does and shows how they connect. This course uses three reference architectures:

- NIST SP 800-207 (2020) gives the logical components of zero trust.
- NIST SP 1800-35 (June 2025) shows how to build zero trust. NIST's National Cybersecurity Center of Excellence worked with 24 collaborators to build 19 example implementations from commercial products.
- CISA (the US Cybersecurity and Infrastructure Security Agency) publishes a Zero Trust Maturity Model to measure progress.

Before those, the course covers the older half of the discipline. Formal security models state a policy as exact rules. Assurance asks how sure you can be that a mechanism follows those rules.

> **key:** Architecture is placement. For each trust boundary, name the enforcement point. Check that nothing can bypass it, and list what it depends on. Those dependencies are your trusted computing base, and they deserve the most careful review.

**Quiz:** A team adds a GraphQL endpoint that queries the database directly. All the REST routes pass through the authorization middleware. Which reference monitor requirement does the new endpoint break?
A. Always invoked
B. Tamper proof
C. Small enough to analyse
D. Open design

*Answer:* A. Always invoked. The middleware is a reference monitor, and the new endpoint reaches the objects without calling it. Tamper proofing is about attackers who modify the checker. Size is about whether people can review the checker. Open design is a separate Saltzer and Schroeder principle.

**Quiz:** Which of these belongs in the notes app's trusted computing base?
A. The CSS stylesheet for the login page
B. The marketing website on a separate host
C. The identity provider that signs session tokens, and the authorization middleware
D. Every user's laptop

*Answer:* C. The identity provider that signs session tokens, and the authorization middleware. The TCB is what enforces the policy. If the token signer or the authorization code fails, every access decision is wrong. Stylesheets and a separate marketing site do not enforce anything. Laptops are subjects to check, not part of the checker.

## Lesson 2: Bell-LaPadula: no read up, no write down

Tiny example: one computer holds a secret war plan and an unclassified bowling league table. An analyst cleared for SECRET uses the computer. What exact rules stop secrets leaking into the bowling table? The rules must hold even when the analyst runs a buggy or malicious program.

In the late 1960s, time-sharing let many users share one expensive mainframe. US defence agencies wanted to put data of different classifications on the same machine. In the summer of 1972, MITRE started a task to describe "a mathematical model of security in computer systems". MITRE is a US non-profit that runs research centres for the government. The task fell to David Elliott Bell and Leonard LaPadula. MITRE published their model in reports from 1973 to 1976, and the model carries their names.

A **formal model** states a policy as precise rules about subjects and objects. Then you can check a design against the rules, instead of arguing about it.

Every subject and object gets a **security label** with two parts:

- A **level** from an ordered list: UNCLASSIFIED, CONFIDENTIAL, SECRET, TOP SECRET. A subject's level is its *clearance*, and an object's level is its *classification*.
- A set of **categories** (also called compartments), such as NUCLEAR or CRYPTO. Categories express need-to-know: being SECRET does not entitle you to every SECRET topic.

One label **dominates** another when its level is at least as high and its categories include all of the other label's categories. Labels ordered this way form a **lattice**. A lattice is a mathematical structure in which any two elements have a least upper bound and a greatest lower bound. Here, the least upper bound is the lowest label that dominates both labels. The greatest lower bound is the highest label that both labels dominate.

$$
(L_1, C_1)\ \text{dom}\ (L_2, C_2) \iff L_1 \ge L_2 \ \wedge\ C_1 \supseteq C_2
$$
*Dominance means a level at least as high, plus every category of the other label. (SECRET, {NUCLEAR}) dominates (CONFIDENTIAL, {}) but not (SECRET, {CRYPTO}).*

Bell described the model's rules in a 2005 retrospective:

- **Simple security property**: a subject may read an object only if the subject's label dominates the object's label. No read up.
- **Star property** (`*-property`): a subject may write an object only if the object's label dominates the subject's label. No write down. Bell recalls it as "a hard-to-name information flow property", and it kept a symbol for a name.
- **Discretionary security property**: on top of the labels, the subject must also appear in the list of who may access the object. This list is the ordinary permission that the owner controls (discretionary access control).

Why forbid writing down if the system trusts the analyst? Because programs act for users. Bell gives an example: suppose a paragraph from the intelligence summary could be copied into the bowling scores. Then the system has lost control of that paragraph. A Trojan horse running as the analyst could do exactly that. A Trojan horse is a program that does something hidden alongside what it claims to do.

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
*A Bell-LaPadula checker. Reading needs the subject to dominate the object. Writing needs the object to dominate the subject.*

**Animation: Checking five files for a SECRET, NUCLEAR analyst**
1. memo is CONFIDENTIAL with no categories. The analyst dominates it, so reading is allowed. Writing would move SECRET data down, so it is refused.
2. warplan is TOP SECRET, NUCLEAR. Reading up is refused. Writing up is allowed: the analyst may add to a higher file without seeing it.
3. keys is SECRET but CRYPTO. Same level, different compartment: neither label dominates the other, so both read and write are refused.
4. bowling is UNCLASSIFIED. Reading down is fine; writing down is exactly the leak the star property exists to stop.
5. summary has the analyst's exact label. Each dominates the other, so this is the only file the analyst may both read and write.

Bell recalls that engineers who built a prototype secure operating system soon found a problem. The scheduler must read and write TOP SECRET and UNCLASSIFIED process state in turn. Under the star property, such a scheduler cannot exist. The revised model allowed **trusted subjects**, those that "will never mix information of different security levels". Trusted subjects are exempt from the star property. Every real multilevel system has some trusted subjects, and they become part of the TCB.

The model proved a **Basic Security Theorem**: if a system starts in a secure state and every rule preserves the properties, the system stays secure. The theorem says nothing about channels that the model does not see. One example is a high process that signals a low process by how much CPU it uses. Such a channel is a **covert channel**.

**Where it lives today.** SELinux (Security-Enhanced Linux) is a mandatory access control system built into the Linux kernel. The SELinux Notebook is the reference guide of the SELinux project. The Notebook says that the optional MLS (multi-level security) policy of SELinux conforms to Bell-LaPadula. A process can read and write at its own level, but can only read down and write up.

TCSEC made mandatory labels the dividing line between its C and B classes (next lessons). Outside defence, the idea survives as data classification labels. It also survives as a rule: data may only flow towards places at least as protected as its source.

> **warn:** Bell-LaPadula protects secrecy only. The model allows writing up, so a low-level process may overwrite a TOP SECRET file that it cannot read. Nothing in the model protects the integrity of data. Integrity needs a different model, which the next lesson covers.

**Quiz:** Under Bell-LaPadula, a subject labelled (SECRET, {NUCLEAR}) asks for an object labelled (SECRET, {CRYPTO}). What may the subject do?
A. Read only, because the levels are equal
B. Write only, because writing across equal levels is safe
C. Both, because the levels are equal
D. Neither, because neither label dominates the other

*Answer:* D. Neither, because neither label dominates the other. Dominance needs both the level and the categories. Neither category set contains the other, so neither label dominates. Reading fails the simple security property, and writing fails the star property.

**Quiz:** Why does the star property forbid writing down, even for a fully trusted, cleared user?
A. Because cleared users are often careless
B. Because programs run with the user's label, and a Trojan horse could copy high data into low files
C. Because writing down is slower on multilevel systems
D. Because the discretionary property already allows it

*Answer:* B. Because programs run with the user's label, and a Trojan horse could copy high data into low files. The rule constrains subjects, and processes are subjects that act with the user's label. A malicious or buggy program could leak data without the user's knowledge. Bell's example shows the risk: the intelligence summary copied into the bowling scores.

## Lesson 3: Biba and integrity: no read down, no write up

Tiny example: a browser tab renders a page from an unknown website. Secrecy is not the worry here. The worry is that the page's code changes your documents or your system files. That worry is about **integrity**: nobody changes data and programs except in authorised ways, so you can rely on them.

K. J. Biba, also at MITRE, published *Integrity Considerations for Secure Computer Systems* in April 1977, and the model carries the author's name. Biba kept the machinery of Bell-LaPadula: subjects, objects and ordered labels. But the labels mean something different. An **integrity level** is how much you trust that data is accurate or that a program behaves correctly. A course built on Matt Bishop's textbook *Computer Security: Art and Science* stresses the point: integrity levels are not security levels.

Biba offered three policies.

- **Low-water mark**: a subject may write only at or below its own level. When the subject reads something lower, its own level drops to that lower level. The trouble is that levels only ever fall, so soon nothing can touch high-integrity objects.
- **Ring policy**: subject levels never change. Any subject may read anything, and writes go only at or below the subject's level.
- **Strict integrity**: a subject may read an object only if the object's level is at least the subject's level (**no read down**). The subject may write only if its own level is at least the object's level (**no write up**). People mean this policy when they say "the Biba model".

Strict integrity is the exact dual (the mirror image) of Bell-LaPadula: the inequalities flip. Confidentiality stops information flowing down. Integrity stops information flowing up, because low-integrity input must not contaminate high-integrity data.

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
*The same three levels under both models. Each cell shows what a subject at one level may do to an object at each level.*

**Animation: Access by level (0 none, 1 read, 2 write, 3 both)**
1. Bell-LaPadula: read down (1 below the diagonal), write up (2 above it). Information can only move upwards in secrecy.
2. Biba strict integrity: the mirror image. Read up, write down. Information can only move downwards in trust, so low data never reaches high objects.
3. Enforce both with the same labels and only the diagonal survives: a subject can touch only its own level. This is why real systems keep secrecy and integrity labels separate.

**Where it lives today: Windows.** Microsoft's documentation for **Mandatory Integrity Control** (MIC) describes four integrity levels: low, medium, high and system. Standard users get medium, elevated administrators get high, and system services get system. A new process gets the minimum of the user's level and the program file's level. So a process started from a low-integrity program never gets a higher level.

By default, Windows creates every object with the flag `SYSTEM_MANDATORY_LABEL_NO_WRITE_UP`. Windows treats objects with no label as medium. So a low-integrity process cannot modify ordinary user files, even if their permissions would allow it.

That rule is Biba's no-write-up rule, and Windows applies it before the ordinary permission check. Windows does not enforce Biba's no-read-down rule. So software that runs at high integrity must still treat what it reads from lower levels as untrusted input. The course *Windows for security* (not a prerequisite here) covers this mechanism. See its lesson on UAC (User Account Control, the Windows elevation prompt) and integrity levels.

**Both models together.** In 1982 Steven Lipner, a security engineer at Digital Equipment Corporation, proposed an integrity matrix for commercial systems. Bishop's course material describes how the matrix uses Bell-LaPadula categories and Biba levels together. Its categories separate development, production code, production data, system development and software tools. The separation lets ordinary users run production programs and change production data, but not change the programs. Developers work on copies.

The goal was the separation that commercial auditors wanted, expressed in lattice rules. The next lesson shows the model that argued lattices were the wrong tool for that job.

> **key:** Confidentiality: no read up, no write down. Integrity: no read down, no write up. Remember which way each model lets information flow, and you can rebuild both rule sets.

**Quiz:** A browser's renderer runs at low integrity on Windows. It tries to write a file in the user's Documents folder, which has no integrity label. What happens?
A. The write succeeds because the user owns Documents
B. The write succeeds, and Windows logs it
C. The renderer's level rises to medium so it can write
D. The write fails, because unlabelled objects count as medium and no-write-up applies first

*Answer:* D. The write fails, because unlabelled objects count as medium and no-write-up applies first. Windows treats objects without a label as medium, and the default policy forbids writing up. The integrity check runs before the ordinary permission check, so ownership does not help. Levels never rise automatically.

**Quiz:** Why does Biba's strict integrity forbid a high-integrity subject from reading low-integrity data?
A. Because low data could steer the subject's actions and so corrupt what it writes to high objects
B. Because reading low data could reveal secrets
C. Because reading is slower across levels
D. It does not; strict integrity only restricts writes

*Answer:* A. Because low data could steer the subject's actions and so corrupt what it writes to high objects. Integrity is about what you can rely on. A high subject that acts on low input can carry that contamination into high objects. Revealing secrets is a confidentiality concern, which is the job of Bell-LaPadula.

## Lesson 4: Clark-Wilson: well-formed transactions and separation of duty

Tiny example: a bank clerk can move money between accounts. No one wants the clerk to see less. They want the clerk to be unable to make money appear from nowhere. They also want to catch the clerk if the clerk tries. Lattices of labels do not express that need.

In 1987 two authors published *A Comparison of Commercial and Military Computer Security Policies* at the IEEE Symposium on Security and Privacy. David Clark was a computer scientist at MIT. David Wilson was from the accounting firm Ernst and Whinney. They argued that commercial security is mostly about integrity, against fraud and error. They also argued that commerce had controlled both for centuries with two mechanisms:

- The **well-formed transaction**: data changes only in constrained ways that keep it valid, and every change leaves a record.
- **Separation of duty**: no single person can complete a sensitive operation alone.

Bookkeepers wrote in ink and made correcting entries instead of erasing. So the books themselves were the log.

The model names four kinds of thing.

- **CDI** (constrained data item): data that the integrity policy covers, such as account balances.
- **UDI** (unconstrained data item): anything else, notably input that users type.
- **IVP** (integrity verification procedure): a check that all CDIs are in a valid state.
- **TP** (transformation procedure): a certified program that takes CDIs from one valid state to another. A TP is the only way that CDIs may change.

Bishop's course gives an example of a validity condition for a bank: today's balance equals yesterday's balance plus deposits minus withdrawals.

$$
TB = YB + D - W
$$
*TB is today's balance, YB yesterday's balance, D deposits and W withdrawals. An IVP checks conditions like this one.*

Nine rules connect these parts. A person, such as a security officer or auditor, checks the **certification rules**. The system checks the **enforcement rules**.

- C1: IVPs ensure that all CDIs are valid when the IVPs run. C2: each TP takes valid CDIs to a valid state.
- E1: only certified TPs may change a CDI. E2: the system keeps **access triples** (user, TP, CDIs) and runs a TP only for its listed users. C3: those triples meet separation of duty.
- E3: the system authenticates every user who runs a TP.
- C4: every TP writes enough to an append-only CDI, the log, to reconstruct what the TP did.
- C5: a TP that takes a UDI either turns the UDI into a valid CDI or rejects it.
- E4: only a TP's certifier may change its triples, and a certifier may never execute what it certified.

Elliott Bell later wrote that the main contribution of the paper was the triple. Earlier models related only a user and a file. Clark-Wilson puts the program in the middle.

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
*A toy bank in Python with SQLite. The accounts are CDIs, transfer is a TP and ivp is the IVP. The log table stands for the append-only CDI that rule C4 asks for. Here the log is an ordinary table; a real system would give the TP INSERT-only rights on the log.*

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
*Run this code after the code above. The TP keeps the books valid, and rejects bad input (C5) and unlisted users (E2). A raw UPDATE breaks the invariant and leaves no log entry. Rule E1 forbids exactly that.*

**Animation: Clark-Wilson: users reach data only through certified programs**
1. The clerk is authenticated and listed in a triple for transfer. The typed amount is a UDI, so the TP validates it before using it.
2. The TP moves 200 from ana to bo inside one database transaction and records it in the log. Only certified TPs write accounts.
3. The IVP checks the books: total still 800 and no negative balance. Valid state in, valid state out, so the system stays valid by induction.
4. Someone with raw UPDATE rights adds 1000 to bo. No TP ran, nothing was logged, and the IVP now fails. Enforcement rule E1 exists to make this path impossible.

**Where it lives today.** You will rarely see the words CDI or TP, but the shape of the model is everywhere.

- Double-entry ledgers make every change balance.
- Payment systems use maker-checker approval, which is separation of duty.
- Well-run services own their database. Only the service's code (its TPs) holds write credentials. People and other services use the service's API. Direct writes to the production database need a separate, logged break-glass procedure.
- Database constraints and nightly reconciliation jobs are IVPs.

The paper is honest about its limit. The system can ensure that only TPs manipulate CDIs, but "it cannot ensure that the TP performs a well-formed transformation". That part is certification: code review, testing and audit, done by someone other than the author.

> **warn:** A reporting job or an engineer with direct write access to production tables quietly becomes an uncertified TP. Read-only replicas for reporting keep rule E1 true. Audited break-glass access for emergencies also keeps rule E1 true.

**Quiz:** A developer runs a one-off UPDATE in the production accounts table to fix a customer's balance. The developer does not go through the application. Which Clark-Wilson rule does this UPDATE break most directly?
A. C1: IVPs must validate CDIs
B. E3: users must be authenticated
C. C5: UDIs must be validated
D. E1: only certified TPs may change CDIs

*Answer:* D. E1: only certified TPs may change CDIs. The developer changed a CDI without any certified TP. The system probably authenticated the developer, so E3 holds. The IVP may even pass by luck (C1). C5 is about TPs, and no TP turned a UDI into a CDI here.

**Quiz:** The engineer who reviewed and certified the payments TP also has permission to run the TP. Which rule does this break?
A. E2
B. C4
C. E4
D. C2

*Answer:* C. E4. E4 says that a certifier may never have execute permission on what they certified. This rule enforces separation of duty between approving the program and using it. E2 is about keeping triples, C4 about logging and C2 about the TP being valid.

## Lesson 5: Brewer-Nash's Chinese Wall, and choosing the right model

Here is a small example. An analyst at an investment bank advises an oil company. Next week a rival oil company asks for advice. The analyst may not take the job, because they now hold the first company's confidential plans. Yet before the first job, either company would have been fine.

David Brewer and Michael Nash modelled this case in *The Chinese Wall Security Policy*. They worked at Gamma Secure Systems, a UK consultancy, and presented the paper at the 1989 IEEE Symposium on Security and Privacy. The name comes from the financial industry itself. They modelled the Chinese Wall requirements of the UK Stock Exchange, which they note have the authority of law.

The policy is unusual for one reason. Access does not depend on labels fixed in advance. It depends on what the subject has already accessed. Bell summed up the policy as a free-will choice that limits future actions in a non-discretionary way.

The model groups objects in three layers:

- individual items;
- **company datasets**: all the items about one company;
- **conflict of interest classes**: all the datasets of companies in competition, such as oil companies or banks.

A sanitized dataset holds information disguised so that no one can identify the company. A sanitized dataset sits in a class of its own.

- **Simple security rule**: a subject may read an object if the object is in a dataset the subject has already read. The subject may also read an object in a conflict of interest class the subject has not touched at all.
- **Star property**: a subject may write an object only if the subject may read the object. The subject also must have read no unsanitized data from any other company's dataset.

The write rule closes an indirect leak that the paper describes. Ana reads Oil A and writes to Bank A. Bo works for Oil B and reads Bank A. Each step looks fine, but Oil A's data has now crossed the wall to its competitor's advisor.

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
*A Chinese Wall checker that remembers the history of each subject. Ana's first oil choice walls off the other oil company. Ana's mixed history then stops Ana from writing anywhere.*

**Animation: Ana's wall takes shape with each read**
1. At the start Ana has read nothing, so every dataset is open to Ana. Two conflict of interest classes: oil and banks.
2. Ana reads Oil A. Oil B, its competitor, is now behind the wall. Banks are a different class, so they are still open.
3. Ana reads Bank A, a free choice in the bank class. Bank B is walled off too. Sanitized data stays readable by everyone.
4. Can Ana write to Bank A? No: Ana has read unsanitized Oil A data, which could flow to whoever reads Bank A next. Cy, who has read only Bank A, may write it.

**Where the model lives today.** Microsoft Purview Information Barriers, for example, restricts communication and file sharing between defined groups of users in Teams, SharePoint and OneDrive. Microsoft says that this restriction helps avoid conflicts of interest in regulated industries. Note the difference. Administrators set those barriers as segments, while Brewer-Nash builds each person's wall from their own access history. Consulting, audit and law firms do the history part with conflict checks before they accept a client.

**Choosing a model.** Each model answers a different question.

- Bell-LaPadula: who may *see* data, by fixed labels. Military classification, data labels.
- Biba: whose input may *change* trusted data. Sandboxes, integrity levels.
- Clark-Wilson: *how* data may change. Ledgers, payments, any business invariant.
- Brewer-Nash: who may see data *given what they have already seen*. Advisers, auditors, multi-client analysts.

> **key:** A formal model is a precise statement of what secure means for one kind of system. Pick the model by the harm you fear: disclosure, contamination, invalid change or conflict of interest. Real systems combine several models.

**Quiz:** Use the code above. Ana has read Oil A and Bank A. Now Ana asks to read Bank B. What happens, and why?
A. Allowed, because Bank B is in a different class from Oil A
B. Allowed, because reading is always safe under Brewer-Nash
C. Denied, because Ana already chose Bank A in the banks class
D. Denied, because Ana has read too many datasets

*Answer:* C. Denied, because Ana already chose Bank A in the banks class. Bank B and Bank A are in the same conflict of interest class, banks. Ana has already read Bank A, so Ana's free choice in that class is used up. The number of datasets does not matter. Only conflicts matter.

**Quiz:** A hospital wants prescription records to change only through the dispensing workflow of the pharmacy system. A pharmacist must approve what a doctor writes. Which model fits best?
A. Bell-LaPadula
B. Biba strict integrity
C. Brewer-Nash
D. Clark-Wilson

*Answer:* D. Clark-Wilson. The concern is how data changes. Changes go through certified programs (the dispensing workflow) with separation of duty (the doctor writes, the pharmacist approves). That is Clark-Wilson. Bell-LaPadula is about disclosure, Biba is about trust levels, and Brewer-Nash is about conflicts of interest.

## Lesson 6: Assurance: the Orange Book, Common Criteria and what they prove

A model says what secure means. **Assurance** asks how sure you are that a real product enforces the model. The Common Criteria define assurance as "grounds for confidence" that a product meets its security functional requirements. A buyer who cannot audit the source code of a firewall wants a qualified person to have done that audit.

The first large scheme was the US *Trusted Computer System Evaluation Criteria* (DoD 5200.28-STD, December 1985). People usually call it the **Orange Book**. The Orange Book sorted systems into divisions and classes:

- D (minimal protection);
- C1 and C2 (discretionary protection, C2 being "controlled access protection");
- B1, B2 and B3 (mandatory protection, starting with B1 "labeled security protection");
- A1 ("verified design").

Bell helped to build the Orange Book. Bell called its construction "an exercise in giving partial credit": the best security known became A1, and lower classes were subsets. Evaluated products included SCOMP at A1, Multics at B2 and Windows NT 3.5 at C2 in 1995.

Today's international standard is the **Common Criteria for Information Technology Security Evaluation** (CC). Since November 2022 the CC is published as CC:2022 and also as ISO/IEC 15408:2022. Here is its core vocabulary:

- **TOE** (target of evaluation): the "set of software, firmware and/or hardware" under evaluation, possibly with guidance documents. The TOE is often a specific version in a specific configuration.
- **PP** (protection profile): an "implementation-independent statement of security needs" for a type of product, such as all network firewalls.
- **ST** (security target): an "implementation-dependent statement of security requirements" for one product. The ST builds on a security problem definition: threats, organisational policies and assumptions about the environment.
- **SFR** (security functional requirement): what the product must do, such as authenticate administrators.
- **SAR** (security assurance requirement): what the developer and evaluators must do to show that the product meets its SFRs, such as design documentation and testing.

SARs come in pre-defined packages: the seven **evaluation assurance levels** (EALs) in CC Part 5.

- EAL1 functionally tested; EAL2 structurally tested; EAL3 methodically tested and checked;
- EAL4 methodically designed, tested and reviewed;
- EAL5 semi-formally verified designed and tested; EAL6 semi-formally verified design and tested;
- EAL7 formally verified design and tested.

A higher EAL means that evaluators examined more evidence. It does not mean more security features. A product certified at EAL4 against a weak ST can protect less than a product at EAL2 against a demanding PP.

Member countries of the **Common Criteria Recognition Arrangement** (CCRA, 2014) accept each other's certificates without re-evaluation. But they do so only up to EAL2 plus flaw remediation, or for evaluations against **collaborative protection profiles** (cPPs). International technical communities write the cPPs. Certificates above that limit carry the words "CCRA recognition for components up to EAL 2 and ALC_FLR only".

**Animation: From a protection profile to a recognised certificate**
1. A protection profile states what any product of one type must do. A vendor writes a security target for its product, claiming conformance to the PP.
2. The ST defines the TOE: which version, which components, which configuration. Anything outside that boundary is not evaluated.
3. An accredited lab evaluates the TOE against the ST's SFRs and the SARs of the chosen package, and reports to a national certification body.
4. The body issues a certificate that buyers in other member countries accept, within the CCRA limits: up to EAL2 plus flaw remediation, or cPP-based.

**What a certificate does not prove.** A certificate covers the TOE as the ST defines it. It covers only the evaluated configuration, against the threats and assumptions in the security problem definition. The certificate does not cover these cases:

- a feature left outside the TOE boundary;
- a configuration that the guidance forbids;
- an assumption that your environment breaks, for example "administrators are trusted and the management interface is not reachable from the internet";
- a bug found after the evaluation.

Bell was blunt about the old scale too. In Bell's view, Windows NT 3.5 (C2) and the almost-B1 Trusted Solaris were "inadequate to counter any focused attack". Bell also said that marketing B1-like systems as "high assurance" was "purposefully misleading or a reflection of ignorance".

For an architect, an evaluation is evidence to weigh, not a verdict. Read the ST. Check what is in the TOE, which threats the TOE addresses and what the ST assumes about you.

> **warn:** "EAL4 certified" on a datasheet tells you how hard the evaluators looked. It does not tell you what they looked at. The security target answers the question "certified for what?". The ST may exclude the very feature that you are buying the product for.

**Quiz:** A vendor says its VPN gateway is "Common Criteria EAL4 certified". What should you check first?
A. Nothing more: EAL4 means it resists skilled attackers
B. The security target: the TOE boundary, the evaluated configuration and the assumptions about the environment
C. Whether EAL4 is higher than the competitor's EAL3
D. Whether the vendor's website uses TLS 1.3

*Answer:* B. The security target: the TOE boundary, the evaluated configuration and the assumptions about the environment. The certificate only means one thing: the TOE described in the ST met the requirements of that ST at that assurance level. Your deployment may use features outside the TOE or break its assumptions. Then the certificate says nothing about your deployment. A higher EAL means more scrutiny of claims that may be different.

**Quiz:** Under the 2014 CCRA, which certificates do all member countries recognise?
A. Any certificate at any EAL
B. Only EAL7 certificates
C. Certificates up to EAL2 plus flaw remediation, or those based on collaborative protection profiles
D. Only certificates issued by the US

*Answer:* C. Certificates up to EAL2 plus flaw remediation, or those based on collaborative protection profiles. The arrangement limits recognition to two cases. The first is components up to EAL2 and ALC_FLR (flaw remediation). The second is cPP-based evaluations with assurance activities up to EAL4. Higher levels may be valid nationally, but they carry a note that CCRA recognition is limited.

## Lesson 7: The perimeter model, Operation Aurora and the road to BeyondCorp

Recall from the prerequisites: zero trust means no trust from network location alone. Google's BeyondCorp was the best-known early build of zero trust. This lesson asks why a company would take away the trust of its internal network at all.

Rory Ward and Betsy Beyer of Google wrote the 2014 BeyondCorp paper. The paper compares the traditional model to a medieval castle: thick walls, a moat and one guarded gate. The castle treats outside as dangerous and inside as trusted. In the paper's words, "anyone who makes it past the drawbridge has ready access to the resources of the castle".

For remote staff the drawbridge is a **VPN** (virtual private network). A VPN is an encrypted tunnel that places the laptop on the internal network, as if the laptop were in the office. After that, the rules of the internal network apply. The paper's point is that the walls stopped matching reality. Staff worked from anywhere on many devices, and applications moved to the cloud.

**Case: Operation Aurora.** Google published a post on 12 January 2010. Google wrote that in mid-December it had detected "a highly sophisticated and targeted attack on our corporate infrastructure originating from China that resulted in the theft of intellectual property". Google added that attackers had targeted at least twenty other large companies too, in sectors from finance to chemicals.

[Reporting by Kim Zetter in *Wired*](https://www.wired.com/2010/01/operation-aurora/) cited analysis by the antivirus firm McAfee. The report said that the attackers combined an unknown hole in Internet Explorer with stealthy malware. Their target was source code. McAfee named the operation Aurora after a file folder called "Aurora" that appeared in the malware. The folder apparently came from an attacker's own computer.

Microsoft fixed the browser flaw, CVE-2010-0249, in an emergency update (MS10-002) on 21 January 2010. The bulletin describes Internet Explorer accessing an object that "has not been correctly initialized or has been deleted". That bug is a use-after-free: code uses memory after the program has freed the memory. The result was one crafted web page, one click, and code running as the user, inside the castle.

Google's own account is short. Google Cloud wrote a [July 2021 post](https://cloud.google.com/blog/topics/public-sector/accelerating-governments-zero-trust-journey). The post says that nation-state attacks (Operation Aurora) had targeted Google. The post adds: "in the aftermath, we recognized that providing remote access with VPNs was not sustainable or efficient for business performance".

Google's BeyondCorp page gives the mission, dated 2011 to the present: "To enable every Google employee to work successfully from untrusted networks without the use of a VPN". The page also gives three principles:

- access to services must not be determined by the network from which you connect;
- access to services is granted based on contextual factors from the user and their device;
- access to services must be authenticated, authorized, and encrypted.

The 2014 paper states the result: "one should assume that an internal network is as fraught with danger as the public Internet". So Google removed the privileged intranet. Google put its corporate applications on the internet, each behind an access check.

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
*From the 2014 paper (output trimmed). The name of an internal application is in public DNS. The name points at the access proxy, which faces the internet. Keeping the name unlisted is not what protects the application. The checks in the proxy protect it.*

**Defender view.** Aurora's entry point was ordinary: a link, a page, a browser bug. Prevention at the perimeter failed because the attack arrived through a channel that the perimeter allowed: the web. In that situation, one thing limits the damage: what the compromised laptop can reach next. In a castle design, the laptop reaches everything that a logged-in employee could reach.

In a per-request design, each source code system asks three questions again:

- Who is the user?
- Is the device healthy?
- Does this person need this repository?

The system also logs the answer. The log gives detection a record to work from.

> **warn:** Zero trust does not mean "no VPN" or "no firewall". BeyondCorp removed the trust that came from being on the network. Encrypted tunnels and network filters still exist in zero trust designs. They only stop being the reason anyone gets access.

**Quiz:** In BeyondCorp, a Google engineer plugs a managed laptop into a wired port inside a Google office. What network do they get?
A. An unprivileged network that closely resembles an external network, so access works the same as from a café
B. The privileged corporate network, because they are in the building
C. No network until they start a VPN
D. A guest network with internet access only

*Answer:* A. An unprivileged network that closely resembles an external network, so access works the same as from a café. The 2014 paper says that all client devices in Google buildings go on an unprivileged network. That network very closely resembles an external one. Unmanaged or unrecognised devices go to a remediation or guest network. Location no longer grants access, and the engineer does not need a VPN.

**Quiz:** Why can BeyondCorp list internal applications in public DNS without weakening security?
A. Because DNS records are encrypted
B. Because the names are random
C. Because the access proxy checks user and device on every request, so knowing the name grants nothing
D. Because Google's DNS servers refuse queries from outside

*Answer:* C. Because the access proxy checks user and device on every request, so knowing the name grants nothing. This is open design: the protection rests on the checks in the proxy, not on secret names. The record is ordinary public DNS. The name is readable (codereview), and anyone can query it, as the dig output shows.

## Lesson 8: Inside BeyondCorp: inventory, trust tiers and the access proxy

Here is a small example from the 2014 paper. An engineer opens codereview.corp.google.com from an airport, with no VPN. The request reaches an internet-facing proxy. The proxy must decide two things that it cannot learn from the network:

- Is this a Google-managed device in good health?
- Is this a full-time or part-time engineer?

The paper's components, grouped by the question they answer:

- **Which device?** A **device inventory database** tracks every managed device through its life. A meta-inventory merges several sources. Each managed device has a unique certificate, stored in a TPM (trusted platform module, a tamper-resistant chip) or a qualified certificate store. The certificate identifies the device but does not by itself grant access. The certificate is "a key to a set of information regarding the device".
- **Which user?** User and group databases are tied to HR processes, so joiners, movers and leavers update access. A single sign-on (SSO) system checks the password and second factor. Then SSO issues **short-lived tokens**.

- **No trust from the network.** Devices in Google buildings get an **unprivileged network** that resembles an external one. Google assigns this network through 802.1X (the port authentication standard from the network attacks course). RADIUS servers choose the VLAN dynamically. Unmanaged devices land on a remediation or guest network.
- **One door per application.** Every application sits behind an **internet-facing access proxy**. The proxy provides encryption, load balancing, denial-of-service protection and the access check. The proxy has an entry in public DNS.
- **The decision.** An **Access Control Engine** inside the proxy authorises each request. The engine uses the user, their groups, the device certificate and inventory data, plus an inferred trust level for both. A pipeline feeds the engine constantly changing data.

The 2016 follow-up paper calls the trust levels **tiers**. Each resource has a minimum tier. A **Trust Inferer** continuously analyses each device. The Trust Inferer sets the maximum tier that the device may access, and the VLAN that the device gets. Reevaluation happens when the device's state changes or when the device stops reporting.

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
*A simplified access decision with tiers. The checks run in order: unmanaged devices first, then group membership, then the device's tier against the resource's minimum. Real policies have more inputs. The point is the order of checks and the default deny.*

**Migration, not a switch.** The 2014 paper describes how Google moved without stopping work. Google qualified each application to work through the proxy. At first the proxy ran in parallel with VPN access, and later the proxy was the only path. Google chose user groups by job function. Google restricted VPN access to users with a proven need and removed VPN access from users who stopped using it.

Google needed to know when a user could safely move to the unprivileged network. For that purpose, Google built two tools:

- A **traffic analysis pipeline**. The pipeline took sampled netflow data from every switch and compared the traffic against the planned access control list.
- A **traffic monitor** on devices, with two modes. Logging mode records traffic that would fail, but lets the traffic through. Enforcement mode drops that traffic.

Google then moved users and devices in stages:

1. Users and devices with over 99.9% eligible traffic for 30 days were candidates.
2. Those with over 99.99% moved to enforcement.
3. After 30 days of enforcement, Google moved them to the unprivileged network for real.

Workflows that were not ready yet could get temporary, approved exemptions.

The 2016 paper's first lesson learned was data quality. Typos and swapped parts in asset records made devices lose access unexpectedly.

> **key:** In an access proxy design, the device inventory and the identity system are part of the trusted computing base. If the inventory says that a stolen laptop is healthy, every check downstream agrees.

**Quiz:** A laptop misses several OS patches. The engineer can still open the wiki but not code review. According to the 2016 paper, which BeyondCorp component made that change?
A. The SSO system, by expiring the user's token
B. The RADIUS server, by moving the laptop to the guest network
C. The application, by checking the OS version itself
D. The Trust Inferer, by lowering the device's maximum trust tier

*Answer:* D. The Trust Inferer, by lowering the device's maximum trust tier. The Trust Inferer analyses device state and sets the maximum tier. Resources have minimum tiers. So the wiki (low minimum) stays available, and code review (high minimum) does not. The user's identity did not change, and the application does not need its own logic.

**Quiz:** Google put a user on enforcement only after over 99.99% of their traffic was eligible for 30 days in logging mode. What problem does that rule solve?
A. It avoids breaking real work by enforcing before all of a user's workflows function through the new path
B. It prevents attackers from guessing the rules
C. It reduces bandwidth costs
D. It satisfies a legal requirement for 30 days of logs

*Answer:* A. It avoids breaking real work by enforcing before all of a user's workflows function through the new path. Logging mode shows exactly which traffic enforcement would drop. Google waited for near-complete eligibility, so enforcement breaks almost nothing. The leftover flows point to workflows that still need a fix or an exemption.

## Lesson 9: NIST SP 800-207: the logical architecture of zero trust

BeyondCorp was the design of one company. **NIST SP 800-207, Zero Trust Architecture** (August 2020, by Scott Rose, Oliver Borchert, Stu Mitchell and Sean Connelly) describes the idea without products. Here are its seven tenets in short form:

1. All data sources and computing services are resources.
2. The enterprise secures all communication, whatever the network location.
3. The enterprise grants access to each resource per session. Access to one resource does not grant access to another.
4. Dynamic policy decides access: client identity, application, the state of the asset, behaviour and environment.
5. The enterprise monitors the integrity and security posture of all owned and associated assets. No asset is inherently trusted.
6. Authentication and authorisation are dynamic. The enterprise strictly enforces them before access.
7. The enterprise collects as much information as it can and uses it to improve.

The document explains the problem with an airport. Everyone passes the security checkpoint, which is a decision and enforcement point. After the checkpoint, passengers, staff and crew mix freely in the terminal. The terminal is an **implicit trust zone**: everyone in it has the trust level of the last checkpoint.

A checkpoint cannot apply policy beyond where it stands. So zero trust moves checkpoints close to each resource and makes the implicit trust zones smaller.

The policy decision point from the prerequisites becomes two parts, the PE and the PA. A PEP enforces their decisions:

- **Policy engine (PE)**: makes the decision to grant, deny or revoke access, and logs the decision. The PE uses policy and outside inputs, fed through a **trust algorithm**.
- **Policy administrator (PA)**: carries out the decision. The PA creates or closes the path between the subject (a user on a device who asks for access) and the resource. It also issues any session token or credential.
- **Policy enforcement point (PEP)**: enables, monitors and terminates connections. Sometimes the PEP is split into a client agent and a gateway in front of the resource.

The PE, PA and PEP talk to each other on a separate **control plane**. Application traffic uses the **data plane**.

**Animation: NIST SP 800-207 logical components**
1. A subject, a user on a device, asks for a resource. The PEP sits in front of it and lets nothing through on its own authority.
2. On the control plane the PEP forwards the request to the policy administrator, which asks the policy engine for a decision.
3. The policy engine runs its trust algorithm over policy and live inputs: device state from CDM (continuous diagnostics and mitigation), identity, threat intelligence, and logs from a SIEM (security information and event management system).
4. Allowed: the administrator configures the PEP for this session only, and data flows to the resource on the data plane.
5. Threat intelligence later flags the device. The engine revokes, the administrator tells the PEP to close the session, and the next request starts from zero.

**Three approaches** each give the most weight to one part. A full solution uses all three:

- **Enhanced identity governance**: identity and its attributes drive policy. This approach fits SaaS (software as a service) apps that you cannot put a gateway in front of. The downside is that devices still get basic network access. So reconnaissance and denial of service are still possible.
- **Micro-segmentation**: resources sit in small segments behind gateways or host agents that act as PEPs. The gateways can be smart switches or next-generation firewalls.
- **Network infrastructure and software defined perimeters**: an overlay network has a controller, which is the PA. The controller builds paths based on the decisions of the PE.

**Four deployment models** say where the PEP physically sits:

- An **agent plus gateway**: an agent on the device, and a gateway in front of each resource.
- An **enclave gateway** in front of a group of resources. It suits legacy systems, but subjects may see resources they cannot use.
- A **resource portal** with no client software. It suits devices that contractors own. But the device is visible only while it is connected, and attackers can target the portal.
- **Application sandboxing** on the device.

**What can go wrong** (section 5 of the document):

- **Subversion of the decision process.** No communication happens unless the PE and PA approve it. So an administrator who can change PE rules can grant anything, and so can a compromised PA. Log and audit every configuration change.
- **Denial of service.** If the PEP or the PE and PA are unreachable, work stops. The document suggests secured cloud hosting or replication. It notes that legacy VPNs have the same risk.
- **Stolen credentials and insiders.** Zero trust stops a compromised account from reaching resources outside its normal scope. It does not stop access to resources that the account may use. So valuable accounts become the targets.
- **Visibility** into encrypted traffic is limited. The **stored logs and policies themselves** are a risk too, because they tell an attacker which accounts are worth stealing.
- **Dependence** on proprietary formats and on non-person entities, such as automated agents, is also a risk.

> **warn:** Zero trust concentrates trust in four systems: the policy engine, the administrator, the identity provider and the device inventory. Protect them as the most critical systems you run. Treat a change to access policy as a security event.

**Quiz:** A company lets contractors use their own laptops. It cannot install software on them. Which SP 800-207 deployment model fits, and what is its main weakness?
A. Device agent and gateway; contractors can bypass the agent
B. Resource portal; the enterprise can assess the device only while it is connected to the portal, and the portal is exposed to attack
C. Enclave gateway; it cannot protect legacy databases
D. Application sandboxing; sandboxes cannot reach the network

*Answer:* B. Resource portal; the enterprise can assess the device only while it is connected to the portal, and the portal is exposed to attack. A resource portal needs no client software, so it suits bring-your-own-device. SP 800-207 notes the trade-off. The enterprise has a limited view of the device, and only at connection time. Also, attackers can find the portal and target it with denial of service.

**Quiz:** During a session, the policy engine learns that the device is infected. It revokes access. Which component carries out that decision?
A. The policy engine itself, by blocking packets
B. The resource, by logging the user out
C. The policy administrator, by telling the PEP to end the session
D. The SIEM, by alerting an analyst

*Answer:* C. The policy administrator, by telling the PEP to end the session. The PE decides and logs the decision. The PA carries out the decision, and that includes revoking an earlier approval by telling the PEP to shut the connection. The PEP is the component that terminates the traffic. A SIEM alert alone does not close anything.

## Lesson 10: The trust algorithm: criteria, scores and context

SP 800-207 calls the policy engine the brain. It calls the **trust algorithm** (TA) of the engine the brain's primary thought process. The inputs of the TA fall into five groups:

- the **access request**: the resource, plus facts about the requester, such as OS version and patch level;
- the **subject database**: who is asking, their attributes and privileges, and possibly their past behaviour;
- the **asset database**: the known state of each device, compared with what the device reports now;
- **resource requirements**: the minimum for this resource, such as MFA (multi-factor authentication) or a network location;
- **threat intelligence**: known attacks, malware, and suspicious traffic from the device.

The document then sorts trust algorithms along two axes:

- **Criteria-based** algorithms grant access only if the request meets every configured criterion. **Score-based** algorithms compute a weighted confidence. They compare the confidence with a threshold for each resource.
- **Singular** algorithms judge each request alone. **Contextual** algorithms also consider the recent history of the subject.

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
*Three requests from the same HR user go through three checks: criteria-based; score-based with threshold 80; and contextual, which counts the records read today. We invented the weights for this example.*

**Predict:** Before you read the output: the night request is the same user on the same healthy laptop. It comes outside usual hours, from an unfamiliar place. The unpatched request comes from the office during the day. Which algorithm allows which request?

*Answer:* **They disagree in both directions.** The criteria-based check never looks at time or place, so it allows the night request. It requires a patched device, so it refuses the unpatched request. The score-based check loses 25 points at night and refuses (75 is below 80). It loses only 20 points for the missing patches and allows (exactly 80).

Neither check is wrong by itself. The criteria version cannot express "unusual, ask for more". The score version lets a strong factor make up for a missing factor that should have been mandatory.

**Animation: Confidence scores against the resource threshold**
1. Score-based, threshold 80: day scores 100, night 75 (refused), unpatched 80 (allowed, just). The patch level was outweighed by the other factors.
2. Raise the threshold to 90 for a sensitive resource: only the day request passes. Simple, but every unusual request is now refused rather than challenged.
3. A common fix mixes both: patch level as a hard criterion (the unpatched request is refused before scoring, shown as 0), the score for the rest, and step-up MFA between 70 and 80.

**Context catches what single requests hide.** Here is the example from SP 800-207. An HR employee normally opens 20 to 30 employee records a day. A contextual algorithm may alert when requests suddenly exceed 100, or arrive after hours. Such a pattern could be an attacker who exfiltrates (copies out) records with a compromised HR account. A singular algorithm allows each request, because each one is within the role.

The cost is state: the engine must remember recent behaviour for every subject. The document says that a TA should ideally be contextual. But it warns that constant re-prompting for normal behaviour hurts usability. It also warns that initial deployments go through a **tuning phase**, where the engine wrongly refuses some good requests.

**Defender view.** Tenet 7 asks you to collect information and use it. In practice, log every decision with its inputs: who asked, which device, which resource, which factors passed or failed, the score and the threshold. Then an analyst can answer "why was this allowed?" after an incident.

Alert on patterns that the algorithm can see but may not block. Examples are a sudden rise in records per day, a new device for a privileged user, or many refusals for one account. Review the weights and thresholds like code, because a change to them changes who gets in.

> **warn:** A score hides which factor failed. Some controls must always hold, such as a patched OS for admin consoles or phishing-resistant MFA for payroll. Phishing-resistant MFA is MFA that a fake login page cannot capture and reuse. Make each such control a criterion, not a weight that other good signals can outvote.

**Quiz:** An attacker has a stolen HR account. They read employee records slowly: 25 a day, during office hours, from the victim's own laptop. Which algorithm design is most likely to catch the attacker?
A. A singular, criteria-based algorithm
B. A singular, score-based algorithm
C. A contextual algorithm that also uses other signals such as data destinations
D. None: zero trust cannot detect insiders at all

*Answer:* C. A contextual algorithm that also uses other signals such as data destinations. Every request is valid alone, so singular designs allow all of them. Even the contextual record count stays normal here. SP 800-207 notes that an attacker with valid credentials can still reach what the account may use. Context plus other signals, such as where the data goes or new behaviour, gives the best chance. Detection is hard, not impossible.

**Quiz:** Why does SP 800-207 warn about a tuning phase?
A. Because trust algorithms need training data before they work at all
B. Because new criteria and weights will wrongly deny some legitimate requests until they are adjusted to real workflows
C. Because policy engines are slow at first
D. Because the law requires a pilot

*Answer:* B. Because new criteria and weights will wrongly deny some legitimate requests until they are adjusted to real workflows. Policies written from documents rarely match how people work in practice. Expect false denials and adjust the policies. BeyondCorp's logging mode taught the same lesson. Meanwhile, measure how many wrong decisions the business will tolerate.

## Lesson 11: Identity-aware proxies and ZTNA versus the VPN

Here is a small example. A contractor needs one internal wiki. With a classic remote-access VPN, they connect and receive an internal IP address. From then on, internal network rules decide what they can reach. In many networks, that reach includes the wiki, the file servers and the domain controller. If their laptop is infected, the infection has the same reach.

**ZTNA** (zero trust network access) reverses this design. A PEP brokers access per application, and applications are not reachable at all except through the PEP.

NIST SP 800-215 (*Guide to a Secure Enterprise Network Landscape*, 2022) lists three building blocks. These blocks have emerged from the zero trust work of NIST and from real implementations:

- the **client or browser**;
- a **controller** that acts as the policy decision point;
- a **gateway** that acts as the policy enforcement point.

**Animation: One contractor, two access designs**
1. VPN: the tunnel puts the laptop on the internal network. Every internal system that allows the VPN's address range is now in reach.
2. Malware on the laptop uses the same tunnel to probe the file server and domain controller. The VPN authenticated the person once; it does not judge each connection.
3. Identity-aware proxy: each request to the wiki is checked for user, device and context. Nothing else is published, so the file server and DC are not reachable at all.
4. The trap: if the wiki is also reachable directly (a firewall slip) and trusts an identity header, anyone can send that header themselves.
5. Fixed: the wiki verifies a signed assertion from the proxy and the firewall admits only the proxy. The proxy is always invoked again.

An **identity-aware proxy** is a reverse proxy (a server that receives requests for an application and forwards them). It authenticates the user and evaluates access policy before it forwards a request. The Google Cloud product is literally named Identity-Aware Proxy (IAP).

The IAP documentation says that IAP passes the identity of the user to the application in headers. One example is `X-Goog-Authenticated-User-Email`, with a value like `accounts.google.com:example@example.com`. IAP also passes the identity in a signed **JWT** (JSON Web Token: signed fields, called claims, such as the user and the intended app). The JWT travels in the header `x-goog-iap-jwt-assertion`.

The signed-headers page is explicit about why the JWT exists. If an attacker bypasses IAP, they can forge the unsigned identity headers. JWT verification protects the app if "IAP is accidentally disabled". It also protects against "misconfigured firewalls" and "unauthorized access from within the project".

The page also says that IAP strips any `x-goog-*` headers that the client supplies. So the plain header is trustworthy only on requests that really came through IAP.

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
*Run this in a lab with PyJWT and cryptography. The vulnerable function believes whatever header arrives. The fixed function accepts only a token signed by the proxy's key, for this back end, from the right issuer, and not expired.*

```
via proxy         | vulnerable: accounts.google.com:ana@example.com | fixed: ana@example.com
direct, forged    | vulnerable: accounts.google.com:boss@example.com | fixed: rejected: DecodeError
other app's token | vulnerable: None | fixed: rejected: InvalidAudienceError
```
*Output of the lab script. The forged header fools the vulnerable function. The fixed function rejects the forged header (no valid signature). It also rejects a genuine token minted for another application (wrong audience).*

**Why the fix works.** IAP signs the token with ES256 (ECDSA on the P-256 curve with SHA-256) and publishes its public keys. The documentation tells apps to check these points:

- the header names a known key;
- the signature verifies;
- `exp` is in the future and `iat` is in the past, with 30 seconds allowed for clock skew;
- `aud` (audience) equals the identifier of this back end;
- `iss` (issuer) is `https://cloud.google.com/iap`.

A forged plain header carries no signature, so it fails. A genuine token minted for another application fails the audience check. The audience check stops one compromised app from replaying the tokens of its users against your app.

The maximum token lifetime is short: 10 minutes plus twice the skew, which limits replay. ES256 is elliptic-curve cryptography, which NIST IR 8547 deprecates after 2030. So expect proxies to move to post-quantum signatures.

In the lab code, the private key exists only to mint test tokens. A real app holds no private key. The app fetches the public keys of the proxy and caches them. It refreshes the cache as the keys rotate.

**Defender view.**

- *Prevent*: verify the signed assertion in the application. Also restrict the network of the back end so that only the proxy can reach it. These are two independent layers. The earlier lesson on reference monitors called this property always invoked.
- *Detect*: log JWT verification failures in the app. A request that reaches the back end without a valid assertion means that the proxy was bypassed or misconfigured. Such a request should never appear in normal operation. Compare the access log of the proxy with the log of the app. Requests in the app log that the proxy never saw are a bypass.
- *Respond*: close the direct path first. Then check what the bypass was used for.

> **key:** A proxy protects an application only if the proxy is the only way in and the application can tell the difference. Signed, audience-bound assertions let the application check for itself.

**Quiz:** An internal app sits behind an identity-aware proxy. The app reads the user from `X-Goog-Authenticated-User-Email` and nothing else. A firewall change accidentally exposes the load balancer of the app to the internet. What can an attacker do, and what is the fix in the app?
A. Nothing, because the header is encrypted
B. Send the header with any email address and be treated as that user; fix by verifying the signed JWT's signature, audience and issuer
C. Only read public pages; fix by adding a CAPTCHA
D. Only cause a denial of service; fix by rate limiting

*Answer:* B. Send the header with any email address and be treated as that user; fix by verifying the signed JWT's signature, audience and issuer. The plain header is only text. IAP strips x-goog headers that the client supplies, but a request that bypasses IAP never meets that filter. Google's documentation lists exactly this case, misconfigured firewalls, as a reason to verify the signed header.

**Quiz:** Why must the application check the token's `aud` claim, not only its signature?
A. Because the signature alone does not prove the token was meant for this application; a valid token for another back end would also verify
B. Because `aud` contains the user's password hash
C. Because without `aud` the token cannot be decoded
D. Because the signature covers only the header

*Answer:* A. Because the signature alone does not prove the token was meant for this application; a valid token for another back end would also verify. Every app behind the same proxy sees tokens signed by the same keys. The audience binds a token to one back end. So the app rejects a token captured by another application or issued for one. The InvalidAudienceError in the lab shows this rejection.

## Lesson 12: Case: VPN appliances under attack, Pulse 2021 and Ivanti 2024

A remote-access VPN gateway is, by design, a program that anyone on the internet can talk to before they log in. The gateway sits at the edge, but it also connects into the internal network. It sees the password of every employee as they type it. When that program has a bug, the gate itself starts to work for the attacker.

**April 2021: Pulse Connect Secure.** On 20 April 2021, CISA issued Emergency Directive 21-03. CISA had observed active exploitation of Pulse Connect Secure, a widely used SSL VPN. Exploitation could let an attacker "place webshells on the appliance" for persistent access. A **webshell** is a small script on a web server that runs commands sent to it.

One of the flaws is CVE-2021-22893. The US National Vulnerability Database (NVD) describes it as an authentication bypass that "can allow an unauthenticated user to perform remote arbitrary code execution". The directive warned that "adversaries are known to maintain persistence over upgrade cycles". So agencies had to run the integrity tool of the vendor even if they were fully updated. They also had to isolate any appliance with mismatched files.

**December 2023 to March 2024: Ivanti Connect Secure.** Ivanti Connect Secure is the same product line as Pulse Connect Secure, under a new name. In the second week of December 2023, the security firm Volexity saw lateral movement and webshells on internal servers. Lateral movement means an intruder hops between machines inside the network.

The trail led to the Ivanti VPN appliance that faced the internet. The logs of the appliance had been wiped. Suspicious activity went back to 3 December.

Volexity found two chained zero-days in memory images:

- CVE-2023-46805, an authentication bypass;
- CVE-2024-21887, a command injection (input that runs as an operating system command).

The attacker is tracked as UTA0178 and believed to be a Chinese nation-state actor. The attacker backdoored a CGI script (Common Gateway Interface: a program that a web server runs per request). The attacker changed the JavaScript of the login page to steal typed passwords, then used the passwords on internal systems over RDP, SMB and SSH. Both CVEs were made public on 10 January 2024, with a temporary mitigation. Five days later [Volexity found](https://www.volexity.com/blog/2024/01/15/ivanti-connect-secure-vpn-exploitation-goes-global/) over 1,700 compromised devices worldwide.

**Animation: Ivanti Connect Secure, day 0 = 1 December 2023**
1. From 3 December the attacker is inside through the VPN appliance. In the second week Volexity notices the lateral movement, not the appliance itself.
2. 10 January: disclosure with a mitigation, before patches exist. Within days exploitation spreads beyond one actor: over 1,700 compromised devices by 15 January.
3. 19 January: CISA's Emergency Directive 24-01. 31 January: supplemental direction to disconnect every Ivanti Connect Secure and Policy Secure appliance by 2 February.
4. 8 February: another flaw, CVE-2024-22024, and new updates; agencies must apply them by 12 February. By 1 March they must reset credentials connected to the devices.

**CISA's response shows what an edge compromise costs.** The supplemental direction (February 2024) said that defenders "should assume a sophisticated threat actor may deploy rootkit-level persistence that can survive a factory reset". It also said that continuing to run the devices "carries significant risk". To return one device to service, agencies had to do these steps:

1. Export the configuration.
2. Factory reset the device.
3. Rebuild the device on a supported version.
4. Revoke and reissue every certificate, key and password connected to the device.
5. Reset the admin and API keys.

The VPN handled domain logins. So agencies had to "assume domain accounts associated with the affected products have been compromised". By 1 March, they had to:

1. Reset passwords twice for on-premises accounts.
2. Revoke Kerberos tickets. Kerberos is the Windows domain login protocol, and its tickets act in place of the password.
3. Revoke cloud tokens in hybrid setups.
4. Disable cloud-joined devices.

A patch closes the hole. It does not take back the passwords captured from the login page, the tickets issued with them, or a webshell that the attacker planted earlier.

**The architectural argument.** The Ivanti appliance was a policy enforcement point, and a perimeter one. Once the appliance fell, the attacker held the gate, and everything behind the gate trusted it. Zero trust answers with three changes:

- Access is per application, so a stolen session reaches one service, not a network.
- Users authenticate at an identity provider with phishing-resistant MFA. So a modified login page does not collect reusable passwords.
- Applications check every request themselves. So a foothold at the edge is not a foothold inside.

Be honest about the limit. An identity-aware proxy or a ZTNA service is also software at the internet edge, and it parses requests before login. SP 800-207 itself warns that attackers can discover and attack portals. What changes is what that component can reach and see once it is compromised. Ask these questions of any edge product:

- What does it reach?
- Can you see its logs from outside it?
- Can you check its integrity?
- How fast is it patched?

The course *Edge devices and exposure management: VPNs, firewalls and appliances* covers that side in depth.

**Defender view.** *Detect*: Volexity's signals were network signals, because the appliance's own logs had been wiped. The signals were:

- outbound connections from the management address of the appliance;
- reverse tunnels;
- webshells that appear on internal web servers;
- RDP or SMB logins with the credentials of VPN users, from unusual hosts.

Ivanti's integrity checker found mismatched or new files on many compromised devices. But a joint CISA advisory (AA24-060B, 29 February 2024) found that both the internal and external checkers missed some compromises. So a clean result does not prove that a device is clean. Send appliance logs to a SIEM in real time, so that a wipe of the device does not wipe the evidence.

*Respond*: isolate the device, and preserve memory and disk images. Follow the vendor's rebuild. Rotate every secret the device touched and every credential typed through it. Hunt on the systems that the device connected to.

> **warn:** Mitigation is not remediation. Volexity's disclosure warned that a mitigation "does not remedy a past or ongoing compromise". After an attacker exploits an edge device, assume that its secrets and the credentials of its users are gone. Rotate them.

**Quiz:** An agency patched its Ivanti appliances on the day the updates appeared. Why did CISA still require the agency to reset domain passwords twice and revoke Kerberos tickets?
A. Because the patch itself reset all passwords incorrectly
B. Because credentials typed through a compromised login page, and tickets issued with them, stay valid after the patch
C. Because Kerberos tickets expire too slowly to matter
D. Because the law requires annual password changes

*Answer:* B. Because credentials typed through a compromised login page, and tickets issued with them, stay valid after the patch. The attacker harvested credentials by modifying the login page. The attacker could have used the credentials to get tickets and tokens. A patch on the appliance removes the entry point, not the stolen access. The double reset and the revocation of tickets and tokens invalidate what was taken.

**Quiz:** Which design most limits the damage if the remote-access component at the edge is fully compromised?
A. A bigger VPN appliance with more CPU
B. A VPN that gives remote users the whole internal network, plus a strong perimeter firewall
C. Per-application access where each application verifies a signed, audience-bound identity assertion and users authenticate with phishing-resistant MFA at a separate identity provider
D. Hiding the VPN's address from public DNS

*Answer:* C. Per-application access where each application verifies a signed, audience-bound identity assertion and users authenticate with phishing-resistant MFA at a separate identity provider. Per-application access limits reach. App-side verification means that the app does not trust a foothold at the edge by default. Phishing-resistant MFA at a separate identity provider means that a hijacked edge page does not yield reusable passwords. Hiding the address is security by obscurity, and internet-wide scans find it anyway.

## Lesson 13: Segmentation and microsegmentation, planned from real traffic

The prerequisites defined segmentation and microsegmentation and walked through Target's flat network. This lesson is about how to design them.

CISA's *Microsegmentation in Zero Trust, Part One* (July 2025) separates two scales. **Macrosegmentation** divides a network into large chunks for business needs: development apart from production, a DMZ, user networks apart from server networks. A **DMZ** (demilitarised zone; [NIST SP 800-41](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf) traces the name to buffer zones between warring countries) is a firewall interface for hosts such as public web and mail servers. Traffic from these hosts to the internal network still passes the firewall.

**Microsegmentation** divides the network further, down to a single workload. Its rules may be dynamic. Hosts, applications or platforms can enforce them, as well as network devices.

CISA also says the old idea of **trust zones** needs updating. In that idea, some firewall interfaces are "trusted". CISA says to draw segments by risk, visibility and control, not by an assumption that inside is safe.

**Name the workloads, not the addresses.** NIST SP 800-215 lists prerequisites for microsegmentation. The first is a unique **application identity** for each workload. Proxies, NAT (network address translation), moving virtual machines and load balancers make IP addresses useless as identity.

The example in SP 800-215 is a **SPIFFE ID** (from SPIFFE, the Secure Production Identity Framework for Everyone, an open standard). A SPIFFE ID is a URI of the form `spiffe://trust-domain/workload-identifier`. A verifiable document called an SVID carries the ID. An SVID is either a short-lived X.509 certificate (the standard public key certificate format, the one TLS uses) or a JWT. The next prerequisites are:

1. Discover the workloads.
2. Group the workloads with identical security needs.
3. Map the groups onto the infrastructure.

**Measure blast radius.** Suppose an attacker takes over one host. Everything that host may connect to is the attacker's next step. The code below models a small retail network. It counts what the vendor portal can eventually reach. It assumes that the attacker can also take over each reachable host.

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
*Blast radius as graph reachability (breadth-first search). In the flat network, the portal reaches everything. With segments for only the flows the business needs, the portal reaches three hosts, and the list shows exactly which paths remain.*

**Animation: Allowed connections, source (row) to destination (column)**
1. Flat network: 72 of 72 possible connections between different hosts are allowed. From the vendor portal an attacker can reach every till.
2. Microsegmented: 8 allowed flows, each one a business need. Tills accept connections only from their management server.
3. The remaining paths: portal to billing app, then on to its database and the domain controller. Segmentation did not remove them; it showed you where to harden next (which ports, which identity).

**A phased approach.** CISA gives four phases:

1. Identify candidate resources. Start with what is easiest to move, and later move the most critical.
2. Identify their dependencies, with the people who run them.
3. Choose segmentation policies.
4. Deploy. First deploy in a **permissive mode**, which flags violations without blocking them, to find missed dependencies. Then enforce, with documentation and a channel for users to report breakage.

CISA's method matches the logging and enforcement modes of BeyondCorp.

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
*A small model of permissive mode: count what the policy would block before you block it. The two leftovers need different answers.*

Read the leftovers as an architect. The backup flow (30 connections a night) is a missed dependency. Confirm it with the owner and add it, narrowly. The remote desktop sessions from the laptop to a till are not a dependency to add. They are a finding to investigate. Either they are an undocumented support process, which should go through the management server, or someone is there who should not be.

Eligible traffic is already 99.9966%, so a percentage alone would have hidden both leftovers.

**Defender view.** After you turn on enforcement, a denied flow inside a microsegmented network is a high-quality signal. The reason is that you mapped the legitimate traffic first. A till that suddenly tries to reach the file server is worth an alert. Keep the flow records. They are your policy source and also your evidence.

> **warn:** Rules for pairs of hosts are not the last step. The billing app still talks to the domain controller. Restrict that flow to the authentication ports it needs and to the app's own identity. Then watch that flow closely.

**Quiz:** A proposed policy in permissive mode would block two flows. They are a nightly connection from the billing app to the backup server, and two remote-desktop sessions from a staff laptop to a till. What should happen next?
A. Allow both, since together they are under 0.01% of traffic
B. Block both immediately, since anything unlisted is an attack
C. Confirm the backup dependency with its owner and add it narrowly; investigate the till sessions before deciding anything
D. Switch back to a flat network until all flows are documented

*Answer:* C. Confirm the backup dependency with its owner and add it narrowly; investigate the till sessions before deciding anything. Permissive mode exists to find missed dependencies (the backup) and anomalies (remote desktop to a till). Tiny percentages can hide both. A blanket allow or block skips the analysis that makes the policy right.

**Quiz:** Why does SP 800-215 put a unique application identity first among the microsegmentation prerequisites?
A. Because IP addresses change and are hidden by NAT, proxies, load balancers and moving VMs, so policy written on addresses cannot say which workload is talking
B. Because identities are cheaper to store than addresses
C. Because firewalls cannot read IP headers
D. Because SPIFFE is required by law

*Answer:* A. Because IP addresses change and are hidden by NAT, proxies, load balancers and moving VMs, so policy written on addresses cannot say which workload is talking. Policy should say which workload may call which. Only a verifiable workload identity (such as a SPIFFE ID in a short-lived certificate) survives the address changes of modern infrastructure.

## Lesson 14: SASE, SSE and the cloud edge: SD-WAN, SWG, CASB and FWaaS

Here is a tiny example: a company has 40 branch offices and many home workers. It bought a firewall, a web filter and a data loss prevention appliance for its headquarters. To protect its users, the company sends the traffic of every branch and home worker to headquarters first. From there the traffic goes out to the SaaS email system in the cloud, and back. The result is slow, and anyone not on the VPN gets no protection at all.

The industry's answer has a stack of acronyms. NIST SP 800-215 (November 2022) defines most of them.

- **SD-WAN** (software-defined wide area network): separates the control plane of the WAN from its data plane. You then set routing, access control and traffic priority centrally, per application.
- **SWG** (secure web gateway): at its core, a web filter for outbound user traffic. It inspects HTTP and HTTPS and blocks malicious sites, wherever the user is.
- **FWaaS** (firewall as a service): firewall functions that a provider delivers from the cloud.
- **ZTNA**: per-application access, as in the previous lessons.

- **CASB** (cloud access security broker): software that sits between an enterprise's users (cloud service customers) and its cloud service providers. SP 800-215 says the first generation mainly discovered which cloud services people used. In this way, the first CASBs exposed **shadow IT** (applications used without IT's approval).

Current CASBs enforce policy on cloud apps. They apply data loss prevention (DLP) to data going in and out. They detect account hijacking and unusual behaviour (UEBA, user and entity behaviour analytics). They also flag misconfigured cloud resources.

**SASE** (secure access service edge). SP 800-215 says Gartner, an IT research firm, coined the term in 2019. The term names an architecture that converges networking and security functions. SASE delivers these functions as a cloud service from globally distributed **points of presence** (PoPs). The key point: the services "are not new but simply delivered together as a single package". Per SP 800-215, the minimum security services in most offerings are firewall, SWG, anti-malware, IPS (intrusion prevention), CASB and DLP.

**SSE** (security service edge) is the vendors' name for the security half of SASE without the WAN networking. SSE typically includes SWG, CASB and ZTNA. For example, Microsoft [says](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) that Microsoft Entra Internet Access and Microsoft Entra Private Access make up its SSE solution. Microsoft calls this solution Global Secure Access.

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
*First-generation CASB work in a small model: group proxy log lines by destination, mark unsanctioned services, and rank them by data uploaded. We invented the domains.*

**Reading the output.** The unsanctioned file-sharing site has received 100 MB from two people. That result shows the discovery role of the CASB. The CASB turns "someone might be using shadow IT" into names, volumes and services. The next steps are about policy and people, not only blocking:

1. Find out why staff needed the site.
2. Offer a sanctioned alternative.
3. Apply DLP rules and block the rest.

**Architecture trade-offs.** SASE and SSE move enforcement points to a provider. You get one policy for every location and fewer appliances to patch. But you also accept three costs:

- The provider decrypts traffic to inspect it, so the provider is now in your TCB.
- An outage at the provider stops your work. SP 800-207 warns that a hosting provider "may also accidentally take a cloud-based PE or PA offline".
- Policies may be hard to move to another vendor (SP 800-207's reliance on proprietary formats).

Ask what logs you get, where the provider decrypts your traffic, and how you would leave.

> **key:** SASE is a delivery model, not a new control. Underneath it are the same enforcement points as before (firewall, web filter, CASB, ZTNA). They have moved from your data centre to someone else's points of presence.

**Quiz:** Security wants to know which unapproved cloud file-sharing services employees use, and how much data goes to each. Which component has this job?
A. SD-WAN
B. CASB
C. A stateful firewall
D. DNSSEC

*Answer:* B. CASB. Discovery of cloud service use (shadow IT) was the main job of the first-generation CASB. Current CASBs add data protection and policy enforcement on those services. SD-WAN routes traffic. A firewall sees addresses and ports, not services and uploads per user. DNSSEC authenticates DNS answers.

**Quiz:** A vendor sells SWG, CASB and ZTNA from its cloud, but no SD-WAN or WAN optimisation. Which term fits best?
A. SASE
B. SSE
C. FWaaS
D. NGFW

*Answer:* B. SSE. SSE is the set of security services without the WAN networking half. Adding SD-WAN makes it SASE. FWaaS is a single function, and an NGFW (next-generation firewall) is usually an appliance.

## Lesson 15: Measuring the journey: CISA's maturity model and a migration plan

No organisation switches to zero trust in one step. SP 800-207 says most will "operate in a hybrid zero-trust/perimeter-based mode for an indefinite period". It calls implementation "a journey rather than a wholesale replacement". So architects need a way to say where they are and what comes next.

In the US federal government, the push came from two documents. The first is **Executive Order 14028** (May 2021). The second is memorandum **M-22-09** (26 January 2022) from the Office of Management and Budget. M-22-09 required agencies to meet specific zero trust goals by the end of fiscal year 2024. For example:

- Staff use enterprise-managed identities with **phishing-resistant MFA**.
- Agencies keep a complete inventory of devices.
- Agencies encrypt DNS requests and HTTP traffic internally. They begin to break their perimeters into isolated environments.
- Each agency must pick at least one FISMA Moderate system that requires authentication, and make that system work fully over the public internet. This goal has a shorter deadline of one year. A FISMA Moderate system is a system rated moderate impact under the US Federal Information Security Modernization Act.

M-22-09 organises its goals by the pillars of **CISA's Zero Trust Maturity Model**, now in version 2.0 (April 2023). The model has five **pillars**: Identity, Devices, Networks, Applications and Workloads, and Data. Three **cross-cutting capabilities** apply to all of them: Visibility and Analytics, Automation and Orchestration, and Governance.

The model rates each pillar at one of four stages:

- **Traditional**: manual lifecycles and attributes, static policies, one pillar at a time, least privilege set only at provisioning.
- **Initial**: starting automation, initial cross-pillar solutions, some responsive changes to least privilege, aggregated visibility of internal systems.
- **Advanced**: automated controls where applicable, centralised visibility and identity control, enforcement integrated across pillars, least privilege adjusted by risk and posture.
- **Optimal**: fully automated, just-in-time lifecycles, dynamic least privilege enterprise-wide, cross-pillar interoperability with continuous monitoring.

Each pillar may advance at its own pace until the work needs cross-pillar coordination.

Two rows from the model make the stages concrete.

**Identity, authentication.**

- Traditional: passwords or MFA with static access.
- Initial: MFA, possibly with a password as one factor, plus validation of multiple entity attributes (such as locale or activity).
- Advanced: phishing-resistant MFA begins for all identities. This stage includes initial passwordless MFA through FIDO2 or PIV. FIDO2 is a set of passwordless protocols from the FIDO (Fast IDentity Online) Alliance and the W3C (the World Wide Web Consortium). PIV is the US federal Personal Identity Verification smart card.
- Optimal: identity validated continuously with phishing-resistant MFA, "not just when access is initially granted".

**Networks, segmentation.**

- Traditional: large perimeter or macro-segmentation with minimal restrictions inside segments.
- Initial: isolation of critical workloads.
- Advanced: more ingress and egress micro-perimeters and service-specific interconnections.
- Optimal: fully distributed micro-perimeters around application profiles, with dynamic just-in-time and just-enough connectivity.

**Animation: Fictional self-assessment (0 Traditional to 3 Optimal)**
1. Year one, invented numbers: identity is Initial (MFA, not yet phishing-resistant), networks Traditional (a flat internal network behind a VPN), data Traditional.
2. The plan targets the weakest pillars that unlock others: a device inventory feeds access decisions in identity and networks, so devices and networks move first.
3. Year two: phishing-resistant MFA rolls out (identity Advanced) and one internal app runs over the internet behind an access proxy. Data remains the gap to plan next.

**From scores to a plan.** SP 800-207 section 7.3 gives the order of work for a perimeter-based network:

1. Identify the actors: people and non-person entities such as service accounts. Give extra scrutiny to administrators and developers.
2. Identify the assets: devices, accounts, applications and certificates. Catalogue unmanaged devices and shadow IT as well as possible.
3. Identify key business processes and evaluate the risk of running each one.
4. Formulate access policies for one candidate process.
5. Identify candidate solutions.
6. Deploy initially and monitor. At first, use a reporting-only mode that grants most requests and compares the logs with the policy.
7. Expand to the next process.

For worked examples, see NIST SP 1800-35 (June 2025). It documents 19 example implementations from commercial products. NIST's National Cybersecurity Center of Excellence built them with 24 collaborators. The document also gives lessons learned and mappings to common standards.

> **warn:** A maturity score measures capabilities, not outcomes. An agency can be Advanced in every pillar, and attackers can still breach it through an unpatched edge appliance. Track both: the stage per pillar, and evidence. For example, count how many apps still need a VPN and how many accounts still use phishable MFA.

**Quiz:** An agency authenticates users with a password plus a one-time code from an app. At login it also checks attributes such as the user's usual locale and recent activity. It has no phishing-resistant authenticators yet. Which CISA identity stage does this setup best match?
A. Traditional
B. Initial
C. Advanced
D. Optimal

*Answer:* B. Initial. Initial means MFA that may include a password, plus validation of several entity attributes such as locale or activity. Traditional is passwords or MFA with static access and no attribute checks. Advanced begins phishing-resistant MFA for all identities. Optimal validates identity continuously.

**Quiz:** According to SP 800-207's migration steps, what should an organisation do before formulating policies for its first zero trust candidate?
A. Buy a ZTNA product
B. Identify its actors, its assets and its key business processes with their risks
C. Turn off the VPN
D. Reach the Optimal stage in the identity pillar

*Answer:* B. Identify its actors, its assets and its key business processes with their risks. Policies need something to talk about: who the subjects are, what the resources are, and which processes matter most. If a migration buys a product or turns off the VPN first, that is how it breaks real work.

## Lesson 16: Running a security design review

A **security design review** (or architecture review) examines a proposed design before the team builds it, or before a significant change. The review records what must change. It is cheaper to move a box on a diagram than to rebuild a service. The inputs are ones you already know how to make:

- a data flow diagram with trust boundaries, and a threat model, from the prerequisites;
- the architecture views from this course: domains, enforcement points and the trusted computing base.

The UK's National Cyber Security Centre (NCSC) gives a useful set of lenses. Its secure design principles fall into five categories:

1. **Establish the context**: know every component and what it is for.
2. **Make compromise difficult**.
3. **Make disruption difficult**.
4. **Make compromise detection easier**.
5. **Reduce the impact of compromise**.

These questions turn this course into a checklist:

- **Enforcement points.** For each trust boundary, what checks the request? Can anything reach the resource without that check (always invoked)? Is the check small enough to review?
- **TCB.** What must you trust? Do you inventory, monitor and patch it first?
- **Model.** What is the harm: disclosure (labels, Bell-LaPadula), contamination (Biba), invalid change (Clark-Wilson), conflict of interest (Brewer-Nash)? Does the design enforce the matching rule?
- **Trust decisions.** Which signals does the policy use? Does it use criteria or scores, per session or per request? What happens when the policy engine has an outage?
- **Blast radius.** If this component is fully compromised, what can it reach, and what secrets does it hold? Ask this question of every box, including the security products.
- **Evidence.** What logs prove a decision? Do the logs leave the component in real time?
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
*A review record in YAML. Each finding has a severity, evidence someone can check, a concrete recommendation and an owner. The decision says what blocks launch.*

**How to write findings that people act on.** State the risk in terms of the system ("partners land on the internal network"), not as a principle name. Give evidence that someone can check (a config line, a route, a role grant). Recommend a specific change and, where you can, the smallest one that closes the risk. Assign an owner. Separate what blocks launch from what can follow.

Many teams also keep **architecture decision records**. An architecture decision record is a short document about one decision: its context, the options considered and the consequences. With these records, the next reviewer knows why the design looks the way it does. The records include risks that someone knowingly accepted, and who accepted them.

Review is not a one-time gate. Review the design again when trust boundaries move: a new partner, a new data store, an internet-facing endpoint, a new identity provider.

> **tip:** For every box on the diagram, ask three questions. If this box is fully compromised, what can it reach? What secrets does it hold? Who would notice? Include the security components. Edge VPNs, proxies, identity providers and policy engines are boxes too.

**Practise.** Use only systems that you own or that you have explicit permission to test.

- [PortSwigger Web Security Academy: access control](https://portswigger.net/web-security/access-control): free labs on broken enforcement points, the bug class behind most bypasses in this course.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure app to practise reviewing and testing a whole design.
- In a home lab, put [OAuth2 Proxy](https://oauth2-proxy.github.io/oauth2-proxy/) (an open-source authenticating reverse proxy) in front of a toy app. Then check whether clients can reach the app directly, and what identity headers the app trusts.
- Follow the [SPIFFE/SPIRE getting started guide](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/) to issue workload identities on your own machine.
- Rate an organisation you know against the [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model), pillar by pillar.

**Quiz:** A design gives an internal analytics service read access to the customer database. It also gives the service a direct network path to the payment processor, "for convenience". Which review question exposes the problem fastest?
A. Is the service written in a memory-safe language?
B. If this service is fully compromised, what can it reach and what secrets does it hold?
C. Does the service have a CC certificate?
D. Is the database encrypted at rest?

*Answer:* B. If this service is fully compromised, what can it reach and what secrets does it hold?. Blast-radius thinking shows that one analytics bug becomes access to customer data and payments. Language choice, certification and encryption at rest matter. But none of them reveals the unnecessary path.

**Quiz:** Which finding gives an engineer enough detail to act on it?
A. "The design violates zero trust."
B. "Least privilege is not followed."
C. "The reporting role has UPDATE on invoices (grant in db/roles.sql line 14); move reporting to a read-only replica; owner data-team; before Q1."
D. "Consider improving database security."

*Answer:* C. "The reporting role has UPDATE on invoices (grant in db/roles.sql line 14); move reporting to a read-only replica; owner data-team; before Q1.". The third finding states the risk in system terms and gives checkable evidence. It recommends a specific change, and it assigns an owner and a deadline. The other findings name principles or vague goals without saying what to change.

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
