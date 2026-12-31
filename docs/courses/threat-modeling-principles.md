# Thinking like an attacker: threat models and security principles

Find design flaws before attackers do. Learn the four questions, data flow diagrams and trust boundaries, STRIDE, attack trees, the Saltzer and Schroeder principles, zero trust, and real breaches.

Security · Foundation · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/threat-modeling-principles

Why it matters: Every university course starts here: assets, trust boundaries, STRIDE and the design principles that prevent whole bug classes.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain the four threat modeling questions and apply them to a small system
- Draw a data flow diagram with trust boundaries and list the flows that cross them
- List threats with STRIDE per element and name the property that each letter violates
- Compute the cheapest attack in an attack tree and predict where a defence moves it
- Explain why DREAD scores are unreliable and choose a response for each threat
- Apply the Saltzer and Schroeder principles, defence in depth and zero trust to code
- Analyse Target 2013 and SolarWinds as trust-boundary failures, from entry to detection

## Lesson 1: What a threat model is: four questions before the code

Before you buy locks for a house, you ask a few questions without noticing. What is inside that is worth taking? Who might want it? Which doors and windows could they use? What would you do about each? **Threat modeling** is that habit, done deliberately for software.

Take a tiny example: a shared shopping-list app for a household. The valuable things are the accounts and the lists. A list can reveal when nobody is home. The people who might misuse the app are a nosy flatmate, a stranger who guessed a password, or someone who intercepts traffic on café Wi-Fi. You pay less if you spot these people before you write the login code than if you spot them after a breach.

A **model** is a simplified representation of something, made so you can reason about it. A **threat model** applies that idea to security. The Threat Modeling Manifesto defines threat modeling as *analyzing representations of a system to highlight concerns about security and privacy characteristics*. A working group of practitioners wrote the Manifesto. The group included Adam Shostack, who ran threat modeling for Microsoft's Security Development Lifecycle (SDL).

Three words from security-basics get precise meanings here. The meanings come from the 1999 Microsoft paper that introduced STRIDE (a later lesson covers STRIDE):

- **Threat**: any potential occurrence, malicious or otherwise, that can have an undesirable effect on the system.
- **Vulnerability**: some characteristic that makes it possible for a threat to occur.
- **Attack**: an action taken by an intruder to exploit vulnerabilities to make the threat real.

Most modern methods reduce to Shostack's **Four Question Framework**:

1. **What are we working on?** Draw the system: components, data, who talks to whom.
2. **What can go wrong?** List threats against that drawing.
3. **What are we going to do about it?** Decide a response for each threat.
4. **Did we do a good job?** Check the model against what was really built, and test the fixes.

The Manifesto words the last question as *Did we do a good enough job?* The wording is a reminder that the goal is enough for this system, not perfection. Every technique in this course answers one of the four questions:

- Diagrams answer question 1.
- STRIDE and attack trees answer question 2.
- Design principles answer question 3.
- Reviews and tests answer question 4.

**Animation: The four questions as a loop, for a shopping-list app**
1. Four questions, asked in order. The loop closes because the system keeps changing: a new feature means a new answer to question 1.
2. Question 1: the app is a phone client, an API (application programming interface: the set of requests the client is allowed to make) and a database of accounts and lists.
3. Question 2: a guessed password, a flatmate reading lists they were not invited to, traffic read on public Wi-Fi.
4. Question 3: rate-limit logins, check list membership on every request, use HTTPS (the web's HTTP protocol, encrypted so Wi-Fi snoopers cannot read it) everywhere.
5. Question 4: does the diagram match the code that shipped, and is there a test for each fix? Then the next feature starts the loop again.

Why "thinking like an attacker"? Because *secure* means nothing on its own. Bruce Schneier, a cryptographer and security writer, wrote a 1999 article on attack trees. Schneier opened the article with a point: the term security has no meaning unless you also know *secure from whom* and *secure for how long*.

Attackers also do not follow your rules. A 2006 Microsoft article on STRIDE states the point directly: the attacker is under no obligation to use your tools or respect your protocols. Shawn Hernan, Scott Lambert, Tomasz Ostwald and Adam Shostack wrote that article. Your own phone app is not the only thing that can talk to your API. Anyone can send your API any bytes.

```
# threat-model.yaml for the shopping-list app (question 1 to 4, one record)
system: shopping-list
working_on:
  components: [phone-app, api, list-db]
  assets: [accounts, lists]
threats:
  - id: T1
    what: stranger guesses a weak password
    response: mitigate
    how: rate-limit logins, allow long passphrases
    test: test_login_rate_limit
  - id: T2
    what: user reads a list they were not invited to
    response: mitigate
    how: check list membership on every request
    test: test_non_member_gets_404
reviewed: 2026-11-01   # question 4: re-check after each design change
```
*A threat model can be this small. Two things matter: each threat has a response and a test, and the team keeps the record with the code.*

> **key:** Threat modeling starts at design time and continues after that. The team maintains a threat model alongside the system and refines the model as the system changes. A threat model is not a document that you write once for an audit.

> **warn:** Common misconception: the diagram is the threat model. Shostack's own guide warns that people sometimes confuse the data flow diagram with the whole threat model. The diagram only answers question 1. The threats, responses and checks are the real output of the model.

**Predict:** Your team fixed every threat on its list and closed all the tickets. Is the threat model finished?

*Answer:* Not yet: question 4 is still open. You need to check three things. First, check that the diagram matches what the team actually built, because systems drift from their designs. Second, check that each threat got the right response. Third, check that a test would catch the problem if it came back. Shostack's guide lists exactly these checks: the model, each threat, and tests.

**Quiz:** Which statement best describes a vulnerability, in the 1999 Microsoft definitions?
A. An action an intruder takes against the system
B. Any potential occurrence that could harm the system
C. A characteristic that makes it possible for a threat to occur
D. The person or group that attacks the system

*Answer:* C. A characteristic that makes it possible for a threat to occur. A threat is the potential harm. An attack is the action. A vulnerability is the weakness that lets the threat happen. People usually call the attacker a threat agent or threat actor.

**Quiz:** A product manager asks: 'Is our app secure?' What is the best first reply from the threat modeler?
A. Secure against whom, protecting what, and for how long?
B. Yes, because we use HTTPS and hashed passwords
C. No system is secure, so the question is meaningless
D. Run a vulnerability scanner and report the score

*Answer:* A. Secure against whom, protecting what, and for how long?. Security is relative to an adversary and an asset. A list of controls (HTTPS) answers question 3 before questions 1 and 2. A scanner finds some implementation bugs, but it says nothing about design threats.

## Lesson 2: Assets and adversaries: what is worth taking, and by whom

An **asset** is anything of value that the system holds or controls. Assets include data (customer records, card numbers, private notes) and capabilities (sending email as your company, moving money). Access itself is also an asset (a login that opens other doors). An attacker rarely wants your server for its own sake. They want what the server holds or what it reaches.

Some assets are valuable in themselves, like card numbers. Other assets matter because they lead somewhere. A vendor's login to a supplier portal is worth little alone. But the login can be a stepping stone into a larger network: a first point of access that leads to more access. A list of both kinds tells you where the attacker is heading. The list also tells you which doors they will try on the way.

An **adversary** (also called a **threat actor** or **threat agent**) is the person or group who might attack. Shostack notes that people use the word *threat* for two different things: the agent attacking the system, and the thing that might go wrong. This course uses *adversary* for the first meaning and *threat* for the second.

Adversaries differ in **capabilities**. Schneier lists skill, access, risk aversion and money. Time and patience matter too. A bored student, a ransomware gang, an employee and a national intelligence service are all adversaries. But they can afford very different attacks.

**Animation: Adversary capability profiles (illustrative ratings, 0 to 3)**
1. Five adversary types rated on five capabilities. The numbers are teaching estimates, not measurements; real profiles come from your own context and threat intelligence.
2. Access stands out for the insider: they start inside the trust boundary, with legitimate credentials, so perimeter defences never see them.
3. A nation state scores high almost everywhere. If one is in your model, assume they can buy or build what cheaper attackers cannot.
4. The curious student scores low on risk taken: Schneier's example is that bored students usually will not try illegal attacks like bribery, so those branches matter less for them.

Why build profiles? Profiles decide which threats you take seriously. Schneier's attack-tree article makes the point with two cases:

- If you worry about organised crime, you must worry about expensive attacks by people willing to go to jail.
- If you worry about bored graduate students, you can usually ignore bribery and blackmail.

The characteristics of the attacker determine which parts of the analysis matter.

Insiders need special attention. The 2006 STRIDE article reminds readers that attackers may be insiders who have legitimate access to a database to do their jobs. A model that only imagines strangers on the internet will miss insiders.

```
# assets.yaml: what we protect, why, and from whom (notes app)
assets:
  - name: private-notes
    value: confidentiality of users' writing
    held_in: notes-db
  - name: user-sessions
    value: acting as a user without their password
    held_in: browser cookies, session store
  - name: support-staff-login
    value: stepping stone (can read any note for support)
    held_in: identity provider
adversaries:
  - name: credential-stuffer        # replays leaked passwords
    skill: low
    access: internet
  - name: curious-support-agent     # insider
    skill: low
    access: support console, legitimate
  - name: targeted-attacker
    skill: high
    access: internet, phishing
```
*An asset and adversary register for the notes app that later lessons use. Note the stepping-stone asset: a support login is valuable because of what it can reach.*

> **warn:** Do not let one view dominate the model. The Threat Modeling Manifesto lists *tendency to overfocus* as an anti-pattern: avoid exaggerating attention on adversaries, assets, or techniques. A model built only around a feared attacker misses dull, likely failures.

**Predict:** A big retailer lets a small refrigeration contractor log in to a billing portal. An attacker wants card data. Which target will they try first: the card database, the payment terminals, or the contractor's login?

*Answer:* Often the contractor's login. The login has far weaker protection than the card systems. The login also already has the trust to cross into the retailer's network. The 2013 Target breach began exactly this way, as a later lesson shows. The way in was credentials stolen from Fazio Mechanical Services, a refrigeration and HVAC (heating, ventilation and air conditioning) contractor.

**Quiz:** A support engineer's login holds no data itself. Why should a threat model still list the login as an asset?
A. Because logins are covered by compliance rules
B. Because it is a stepping stone that grants access to data the attacker wants
C. Because support engineers are the most likely attackers
D. Because every account must be listed for completeness

*Answer:* B. Because it is a stepping stone that grants access to data the attacker wants. Access is an asset. A login that can read any user's notes is as valuable to an attacker as the notes themselves. Compliance and completeness are not the reason. The model also makes no claim that support staff are likely attackers.

**Quiz:** Your adversary list contains only 'anonymous internet attacker'. What does the model most likely miss?
A. Denial-of-service attacks
B. Attacks on the encryption of web traffic
C. Phishing emails
D. Misuse by people who already have legitimate access

*Answer:* D. Misuse by people who already have legitimate access. Insiders start inside the trust boundary with real credentials. Anonymous internet attackers can attempt denial of service, phishing and network attacks, so those attacks are not the gap.

## Lesson 3: Drawing the system: data flow diagrams and trust boundaries

To find what can go wrong, first draw what moves where. A **data flow diagram** (DFD) shows how data travels through a system: who sends the data, what processes it, and where it rests. The DFD is the most common answer to question 1. DFDs existed before security work used them, and threat modelers added one extra symbol.

The 2006 Microsoft STRIDE article lists the elements:

- **External entities** (also called interactors): people or systems outside your control that send or receive data, such as users, partner services and third-party APIs. The symbol is a rectangle.
- **Processes**: code that does something with data, such as a web server or a worker. The symbol is a circle.
- **Data stores**: places where data rests, such as databases, files, caches and logs. The symbol is two parallel lines.
- **Data flows**: data in motion between the other elements, such as an HTTPS request or a database query. The symbol is a one-way arrow.

The extra symbol is the **trust boundary**. A trust boundary is a dotted line that marks the border between trusted and untrusted elements. In OWASP's words, a trust boundary is any location where the level of trust changes. OWASP (the Open Worldwide Application Security Project, a non-profit that publishes free application security guidance) also calls it a privilege boundary.

The article gives an analogy. You might trust your mechanic with your car and your dentist with your teeth. But you would not ask your dentist to change your spark plugs. Trust is specific. Every data flow that crosses a boundary needs three decisions on the receiving side: authenticate the sender, validate the data, and decide what the sender is allowed to do.

**Animation: Building the DFD of a small notes app**
1. Start with the core: a user's browser (external entity) sends requests to the Notes API (process) and gets responses back.
2. Add the data stores the API reads and writes: a database for users and notes, object storage for attachments.
3. Add everything else that touches data: an admin console, a third-party email service for password resets, and an audit log on the API host.
4. Colour shows trust zones: internet (users), application (API and its local log), data tier (database, storage), third party (email). Flows between colours cross a trust boundary.
5. F7 stays inside the application zone, so it gets less scrutiny, though not none: the 2006 article argues even flows inside a boundary deserve some attention, in proportion to exposure.

The same article gives rules for a sensible DFD:

- **No magic sources or sinks.** Data does not appear from nothing. Every data store needs someone who writes it and someone who reads it.
- **No psychokinesis.** Data never moves from a user's head straight to disk. A process always sits between the user and the disk.
- **Collapse similar elements** inside one trust boundary when they use the same technology. Think major function, not implementation.
- **Use a context diagram plus breakouts.** Do not cram every detail of both sides of a boundary into one picture.

```
zone = {"User": "internet", "Admin": "internet", "Notes API": "app",
        "Audit log": "app", "Database": "data", "Email service": "vendor"}
flows = [("F1", "User", "Notes API"),
         ("F3", "Notes API", "Database"),
         ("F7", "Notes API", "Audit log"),
         ("F5", "Notes API", "Email service")]
crossings = []
for name, src, dst in flows:
    if zone[src] != zone[dst]:
        crossings.append(name)
print(crossings)
```
*A DFD is data. Tag each element with its trust zone, and a script can list every flow that crosses a boundary. Those flows are where the checks must live.*

**Animation: Finding boundary-crossing flows**
1. F1: internet to app. Different zones, so it crosses a boundary.
2. F3: app to data tier. Also a crossing: the database should not trust the API blindly, and vice versa.
3. F7: app to app. Same zone, so the condition is false and nothing is added.
4. F5: app to a third-party vendor. A crossing, and one where you control only your side.
5. Three of four flows cross a boundary. These are where authentication, validation and authorization must be designed in.

OWASP's threat modeling process adds two related ideas. **Entry points** are where data enters the system, such as input fields and API methods. **Exit points** are where data leaves, such as rendered pages, exported files and outgoing email. Entry and exit points define trust boundaries. At these points, data passes between parties with different trust.

A practical habit: whenever an arrow crosses a dotted line, write down two answers for that arrow. Who authenticates whom? What does the receiver check? Blank answers are findings.

> **tip:** Model your own client as untrusted. The browser code is yours, but the browser belongs to the user. An attacker can replace your client with any tool that speaks HTTP. The trust boundary sits between the browser and your API, not around your whole codebase.

**Quiz:** A request travels from the Notes API to the database, on another host inside your private network. Does that flow cross a trust boundary?
A. No, because both are on the private network
B. No, because the API wrote the query itself
C. Usually yes: trust level changes between the app and data tiers, so the database should authenticate and limit the API
D. Only if the traffic is unencrypted

*Answer:* C. Usually yes: trust level changes between the app and data tiers, so the database should authenticate and limit the API. A boundary is wherever the level of trust changes, not only the internet edge. A shared network is a location, not a trust decision. Encryption protects the flow, but it does not decide whether a boundary exists.

**Quiz:** Which DFD breaks the rules for a sensible diagram?
A. A data store that nothing ever writes to
B. A process that reads from two data stores
C. A data flow that crosses a trust boundary
D. An external entity that only receives data

*Answer:* A. A data store that nothing ever writes to. A store that nothing writes to is a magic source. Data cannot come from nowhere, so the diagram is missing a writer. Missing elements hide threats. The other three options are normal.

## Lesson 4: Attack surface: every door, window and vent

A house has many ways in: the front door, the back door, the windows, the garage, the cat flap and the chimney. Each is a place where an outsider can try to get in. Software has the same thing, and it has a name: the **attack surface**.

NIST is the US National Institute of Standards and Technology, which publishes widely used security standards. NIST defines the attack surface as the set of points on the boundary of a system, a system element, or an environment where an attacker can try to enter, cause an effect on, or extract data from it. The word *surface* fits. The surface is the outside of the system, the part an attacker can touch.

For a web app, the surface includes more than the pages you designed:

- every route and API method, especially the ones that need no login;
- every open network port and the services behind the ports;
- file uploads, webhooks (URLs that other services call), and admin consoles;
- the libraries and services you depend on;
- people and partners with access, such as support staff and vendor accounts.

The DFD from the last lesson helps here. Every entry point on a flow that crosses a trust boundary is part of the surface. A smaller surface means fewer places to defend.

```
# Before: development conveniences shipped to production (Python, Flask)
from flask import Flask   # Flask: a small Python web framework
app = Flask(__name__)

@app.get("/debug/config")          # forgotten debugging route, no login
def dump_config():
    return {k: str(v) for k, v in app.config.items()}  # leaks SECRET_KEY, DB URL

if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)  # debugger reachable from the network

# After: the route is gone and production never enables debug
from flask import Flask
app = Flask(__name__)
# no /debug routes; the app is served by a production WSGI server (Web Server Gateway Interface)
# (gunicorn, uWSGI) and FLASK_DEBUG is unset in production
```
*To reduce attack surface, you often delete things. The fix works because nobody can attack a removed route or a disabled debugger, whatever bugs they contain.*

Why is `debug=True` on a public interface so bad? The Flask documentation gives a warning. The interactive debugger allows executing arbitrary Python code from the browser. A PIN protects the debugger, but the debugger still represents a major security risk. The documentation also says that you must not use the development server or the debugger in production. One flag turns a crash page into a remote console.

There are three ways to shrink a surface:

- **Remove** what you do not need. Removal is the cheapest and strongest way.
- **Restrict** who can reach what remains: require login, bind to localhost, or allow only an internal network.
- Keep risky features **default off** when only some users need them.

**Animation: Attack surface inventory of a toy app, before and after**
1. A toy inventory taken from the routing table, firewall rules and account list. Each bar counts places an attacker can try.
2. Remove and restrict: debug and unused routes deleted; three no-login routes now need a session; two ports closed.
3. Restrict: the second admin console is retired, the database port is reachable only from the API host, two dormant vendor accounts are disabled.

Do not forget the human surface. A vendor account is an entry point, as much as a route is. A vendor account is a credential that crosses your trust boundary, and someone outside your organisation holds it. The 2013 Target breach started there, as a later lesson shows. Inventory these accounts and give each one the narrowest access. Disable the accounts that nobody uses.

> **warn:** "Internal only" is not off the surface. Anyone who gets inside the network can still reach an internal-only endpoint. That includes a phished employee, a compromised vendor login, or a malicious insider. Count the endpoint, and protect it as if the network were hostile.

**Predict:** You can either delete an unused admin endpoint or keep it and add a web application firewall rule in front of it. Which reduces risk more, and why?

*Answer:* Deleting it. A WAF (web application firewall) rule filters HTTP requests by pattern. A request that the rule does not recognise can bypass it. Someone can also misconfigure the rule, and someone must maintain it forever. A deleted endpoint has no bugs left to find. Shostack lists *eliminate* (remove the feature that causes the threat) as a response in its own right, separate from *mitigate*.

**Quiz:** Which of these is NOT part of a web app's attack surface?
A. A webhook URL that a payment provider calls
B. A source code comment explaining a sorting algorithm
C. A support agent's login to the admin console
D. A file upload form

*Answer:* B. A source code comment explaining a sorting algorithm. A comment is not a point where an attacker can enter, affect, or extract data. Webhooks, privileged logins and upload forms are all entry points.

**Quiz:** A developer says the `/metrics` endpoint is safe because it listens only on the internal network. What is the strongest objection?
A. Metrics are never sensitive
B. Internal networks are always encrypted
C. Ports above 1024 are not attack surface
D. Anyone who gets inside, such as a phished user or a vendor login, can reach it, so it is still surface

*Answer:* D. Anyone who gets inside, such as a phished user or a vendor login, can reach it, so it is still surface. Location limits who can reach an endpoint, but it does not remove the endpoint from the surface. The other options are wrong: metrics can leak sensitive details, internal traffic is not necessarily encrypted, and port numbers are irrelevant.

## Lesson 5: STRIDE: six ways things go wrong

Ask a room of engineers "what can go wrong?" and you get whatever each person happens to remember. Experts do better, but even experts miss things and repeat themselves. A checklist of threat *categories* makes the brainstorm systematic.

The best known checklist is **STRIDE**. STRIDE comes from a 1999 internal Microsoft paper, *The threats to our products*, by Loren Kohnfelder and Praerit Garg. The Microsoft Security Task Force recommended that all product teams adopt STRIDE. The name is an acronym of the six categories (the 1999 paper writes it S.T.R.I.D.E.): **S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, **E**levation of privilege.

Each category is a violation of a security property. The 2006 Microsoft article maps each category to exactly one property:

- **Spoofing** violates **authentication**. To spoof is to pretend to be someone or something else. An attacker can use a stolen password or session cookie (the token a site stores in your browser to remember that you logged in). A server can also pretend to be your bank.
- **Tampering** violates **integrity**. Tampering means changing data that you should not change: editing a database row, altering a request in transit, swapping a file on disk.
- **Repudiation** violates **non-repudiation**. To repudiate is to deny. A user performs an action and later denies it. The system has no trustworthy record to prove otherwise.

- **Information disclosure** violates **confidentiality**. Data reaches someone who is not allowed to see it. Examples: someone reads another user's file or sniffs traffic, or an error page prints a stack trace with secrets.
- **Denial of service** (DoS) violates **availability**. The system becomes unusable for legitimate users. Examples: flooding the system, exhausting disk or memory, or locking accounts with failed logins.
- **Elevation of privilege** violates **authorization**. An unprivileged user gains rights they should not have, such as a normal user calling an admin function.

You know confidentiality, integrity and availability (the CIA triad) from security-basics. STRIDE adds authentication, authorization and non-repudiation. Together, these three properties cover the questions "who are you, what may you do, and can you deny it?"

**Animation: STRIDE on the notes app, one letter at a time**
1. Spoofing: the attacker replays a stolen session cookie and the API believes they are the user. Property lost: authentication.
2. Tampering: a request changes `owner_id` in its JSON (JavaScript Object Notation, a text data format) body and the API saves it, moving a note to another account. Property lost: integrity.
3. Repudiation: a user deletes a shared note and later says they never did. With no audit entry, nobody can show otherwise. Property lost: non-repudiation.
4. Information disclosure: `GET /notes/42` returns someone else's note because the API checked login but not ownership. Property lost: confidentiality.
5. Denial of service: thousands of large uploads fill the disk and the API stops answering everyone. Property lost: availability.
6. Elevation of privilege: a normal user calls `/admin/users` and it works, because the route only checked that someone was logged in. Property lost: authorization.

```
// Vulnerable (JavaScript, Express: a Node.js web server framework): the client sets its own role
app.get("/admin/users", (req, res) => {
  if (req.cookies.role === "admin") {        // attacker sets role=admin
    return res.json(listAllUsers());
  }
  res.sendStatus(403);
});

// Fixed: the role comes from server-side state tied to a verified session
app.get("/admin/users", requireSession, (req, res) => {
  const user = users.findById(req.session.userId);   // looked up on the server
  if (user && user.role === "admin") {
    return res.json(listAllUsers());
  }
  res.sendStatus(403);
});
```
*Cookie tampering becomes elevation of privilege when the server trusts authority that the client supplies.*

Here is why the fix works. A cookie is data that the browser stores and sends back. The user can edit a cookie freely. In the vulnerable version, the authorization decision depends on a value that crosses the trust boundary from the untrusted side. In the fixed version, the cookie only carries a session identifier (a long random value that the server issued). The server reads the role from its own records, which the user cannot change.

Notice that one bug carries two STRIDE letters: tampering (the edited cookie) enables elevation of privilege. That overlap is normal. STRIDE is a set of prompts for finding threats. STRIDE is not a filing system that must assign each threat exactly one letter.

> **key:** Each STRIDE letter names a broken property. The property tells you the family of fix:
> 
> - Spoofing needs authentication.
> - Tampering needs integrity checks.
> - Repudiation needs trustworthy logs.
> - Disclosure needs confidentiality controls.
> - Denial of service needs capacity and limits.
> - Elevation needs authorization.

> **tip:** Do not argue about labels. OWASP's cheat sheet maps repudiation to *accounting* rather than non-repudiation. The 2006 article says of a borderline case: don't get too hung up over the terminology. Finding the threat matters more than naming it.

**Quiz:** An attacker on café Wi-Fi reads session cookies from unencrypted HTTP traffic. At the moment of reading, which STRIDE category applies?
A. Information disclosure
B. Repudiation
C. Tampering
D. Denial of service

*Answer:* A. Information disclosure. The attacker sees data in transit that they should not see, which breaks confidentiality. Later use of the stolen cookie would be spoofing. A change to the traffic would be tampering.

**Quiz:** A banking app has no record of who approved a transfer. So a staff member can deny approving a fraudulent one. Which property is missing?
A. Availability
B. Confidentiality
C. Non-repudiation
D. Authentication

*Answer:* C. Non-repudiation. The staff member can deny an action because nothing trustworthy records it. That is repudiation, the threat against non-repudiation. The staff member was authenticated. The problem is the missing evidence.

## Lesson 6: STRIDE per element: from a diagram to a threat list

STRIDE gives six prompts, but where do you apply them? Shostack's 2008 paper *Experiences Threat Modeling at Microsoft* describes the answer that Microsoft chose: **STRIDE per element**. The paper notes that brainstorming may work for experts. But brainstorming has problems of completeness and repeatability. So the method walks through the DFD one element at a time.

The idea behind the method is that threats cluster by element type. A data flow cannot really be *spoofed* in the way that a user can. An external entity is outside your control, so you cannot prevent tampering with it. So each element type gets only the letters that usually apply.

**Animation: Which STRIDE letters apply to which DFD element**
1. 1 means the letter applies. The 2006 Microsoft article lists: tampering, disclosure and denial of service for flows and stores; all six for processes; spoofing and repudiation for interactors.
2. External entities (users, partner services) can be impersonated, and can deny what they did. You check their identity and keep evidence.
3. Processes run your code, so every category can hit them, including elevation of privilege.
4. Flows and stores hold or move data: it can be changed, read, or made unavailable.
5. A store that is a log adds repudiation: if attackers can delete or edit it, the evidence of who did what is gone.

Apply STRIDE per element to the notes app from lesson 3. The app has:

- 3 external entities: User, Admin, Email service.
- 1 process: Notes API.
- 3 data stores: Database, File storage, Audit log. The log also gets repudiation.
- 7 data flows: F1 to F7.

F1 and F2 are the user's request and the response. To keep the example small, F3 and F4 each count a query and its answer as one flow. A strict DFD would split them into one-way arrows, which adds 6 prompts.

The result is a fixed number of prompts. Each prompt asks one question: how could *this letter* happen to *this element*? You will answer most prompts with "already handled" or "not plausible here". But you will have asked every one, and that is the point.

$$
\underbrace{3 \times 2}_{\text{entities}} + \underbrace{1 \times 6}_{\text{process}} + \underbrace{3 \times 3 + 1}_{\text{stores, log R}} + \underbrace{7 \times 3}_{\text{flows}} = 6 + 6 + 10 + 21 = 43
$$
*43 threat prompts for an app with seven components and seven flows (14 elements). The count grows linearly with the diagram. That is why it matters to break a big system into smaller diagrams.*

```
APPLIES = {"entity": "SR", "process": "STRIDE", "store": "TID", "flow": "TID"}
elements = [("User", "entity"), ("Notes API", "process"),
            ("Audit log", "store"), ("F1", "flow")]
prompts = []
for name, kind in elements:
    letters = APPLIES[kind]
    if name == "Audit log":
        letters += "R"          # logs also face repudiation
    for letter in letters:
        prompts.append(f"{letter}:{name}")
print(len(prompts), prompts[:3])
```
*STRIDE per element as a tiny generator, run on four of the elements.*

**Animation: Generating prompts element by element**
1. User is an external entity: two prompts, spoofing and repudiation.
2. Notes API is a process: all six letters apply.
3. Audit log is a store, and because it is a log the code adds R.
4. F1 is a flow: tampering, disclosure, denial of service.
5. 15 prompts for four elements. The full app's 14 elements give the 43 from the formula.

Then filter the prompts. The 2006 article works through its own example and shows the judgement involved. A flow from laptops across the internet is clearly more exposed than a flow entirely inside one trust boundary, so it deserves more effort. But the internal flow is not risk-free. If the database later moves to a remote machine, the threat profile changes. Rank the threats; do not delete them.

Shostack's paper also says that the per-element table is not universal. The table reflects the issues that Microsoft shipped fixes for. Other organisations might extend or replace it.

> **warn:** STRIDE per element checks parts, not their combination. The 2006 article admits that threats frequently appear only when you join systems. Combining systems violates assumptions that each part made. Always ask what changes when you connect this system to the next one.

**Quiz:** A new feature adds one external partner API and one data flow to it. How many new STRIDE-per-element prompts appear?
A. 2
B. 6
C. 3
D. 5

*Answer:* D. 5. An external entity gets S and R (2 prompts). A data flow gets T, I and D (3 prompts). So 5 new prompts appear.

**Quiz:** Why does STRIDE per element NOT list spoofing for a data store?
A. Data stores are always encrypted
B. Spoofing applies to things with an identity to fake, like users and processes. A store's threats are that its data is changed, read or made unavailable
C. Data stores sit inside the trust boundary
D. Spoofing is the same as tampering

*Answer:* B. Spoofing applies to things with an identity to fake, like users and processes. A store's threats are that its data is changed, read or made unavailable. The table records where threats cluster in practice. Stores are not always encrypted or internal. Spoofing also differs from tampering: spoofing fakes an identity, and tampering changes data.

## Lesson 7: Attack trees: start from the attacker's goal

STRIDE starts from your system and asks what can go wrong with each part. An **attack tree** starts from the other end: the attacker's goal. Bruce Schneier described attack trees in *Dr. Dobb's Journal* in December 1999.

The goal is the **root** of the tree. The different ways to reach the goal are **child nodes**. Each child node splits again until the **leaves** are concrete actions. The name comes from the shape: the diagram branches like a tree, drawn upside down with the root at the top.

Schneier's example is opening a safe. The attacker can pick the lock, learn the combination, cut the safe open, or have the safe installed badly. "Learn the combination" splits again: find it written down, or get it from the owner. "Get it from the owner" splits into threaten, bribe, blackmail or eavesdrop.

There are two kinds of node:

- **OR** nodes are alternatives. Any one child is enough. (Pick the lock OR cut the safe.)
- **AND** nodes are steps that must all succeed. (Eavesdrop on the conversation AND get the owner to say the combination.)

Then assign values to the leaves and push the values up the tree. Take a Boolean value, such as possible or impossible. An OR node is possible if any child is possible. An AND node is possible only if all children are. With costs, Schneier's rule is: **an OR node takes the cost of its cheapest child; an AND node takes the sum of its children.** The root's value is the cost of the cheapest complete attack.

$$
\text{cost}(\text{OR}) = \min_i \text{cost}(c_i) \qquad \text{cost}(\text{AND}) = \sum_i \text{cost}(c_i)
$$

**Animation: Attack tree: read another user's private note**
1. Root goal at the top, four alternative routes. Taking over the account has two alternatives. The URL trick is two steps (open any account, find a valid note id); so is the DB route (get onto the internal network, get DB credentials).
2. Leaf costs, as illustrative estimates in USD of attacker effort: 200 to replay a leaked password, 300 to phish one, 0 plus 500 for the URL trick, 3,000 plus 5,000 for the database, 20,000 to bribe.
3. AND nodes sum their steps: URL trick 500, direct database 8,000. The account node is OR, so it takes its cheapest child: min(200, 300) = 200.
4. The root is OR: min(200, 500, 8,000, 20,000) = 200. The cheapest attack is replaying a leaked password. That is where to spend first.
5. Countermeasure: require MFA (multi-factor authentication, a second proof such as a code from an app) on every login. Both account routes now also need an MFA bypass, say 2,000: replay 2,200, phishing 2,300.
6. The cheapest path moves to the URL trick at 500. Fix it with an ownership check on every request and that branch is gone: the root rises to 2,200.

```
def cost(node):
    if "cost" in node:                      # leaf
        return node["cost"]
    kids = [cost(k) for k in node["kids"]]
    return min(kids) if node["type"] == "OR" else sum(kids)

stuffing = {"type": "AND", "kids": [{"cost": 200}]}
phishing = {"type": "AND", "kids": [{"cost": 300}]}
account  = {"type": "OR",  "kids": [stuffing, phishing]}
url_trick = {"type": "AND", "kids": [{"cost": 0}, {"cost": 500}]}
db_direct = {"type": "AND", "kids": [{"cost": 3000}, {"cost": 5000}]}
root = {"type": "OR", "kids": [account, url_trick, db_direct, {"cost": 20000}]}
print(cost(root))                           # 200

for path in (stuffing, phishing):           # MFA now required on every login
    path["kids"].append({"cost": 2000})
print(cost(root))                           # 500, the URL trick is cheapest

root["kids"].remove(url_trick)              # ownership check added
print(cost(root))                           # 2200
```
*The propagation rule in ten lines. Every number in the figure comes from running this code.*

The tree is a tool for asking questions. Schneier shows several: the cheapest attack, the cheapest attack that needs no special equipment, and all attacks under a budget. Suppose the safe holds less than the cheapest attack costs. Then the attacker loses money by attacking.

The tree also lets you test what-if cases for defences, as the figure did. Change a leaf, recompute, and see where the cheapest path moves. A defence that raises a branch that was never the cheapest does nothing for the root. Also match the tree to your adversary profiles. Bribery matters against organised crime, and much less against a curious student.

> **warn:** The numbers are estimates, and the tree is never complete. Schneier calls the safe example incomplete. Schneier also warns not to read its values as a statement about how secure a real safe is. Use trees to compare options and find the cheapest path. Do not use them to claim that an attack costs exactly 2,200.

**Predict:** In the figure, which attack becomes the cheapest after you turn on MFA? What does that tell you about where to spend next?

*Answer:* The URL trick at 500. An attacker changes the note id in the address and reads someone else's note, because the API checks login but not ownership. That flaw is the next thing to fix.

The flaw has a name: **IDOR** (insecure direct object reference). The app uses a direct reference to an object, here its database id, without checking that the caller may access it. If you fixed the password path without looking at the tree, a cheaper path would stay open.

(Real phishing kits can relay MFA codes as you type them. So phishing-resistant MFA, such as passkeys, raises that branch far more than codes do.)

**Quiz:** An AND node has children costing 300 and 700. It sits under an OR node whose other child costs 800. What is the OR node's cost?
A. 300
B. 1,000
C. 800
D. 1,800

*Answer:* C. 800. The AND node sums: 300 + 700 = 1,000. The OR node takes the cheaper of 1,000 and 800, which is 800.

**Quiz:** You can spend money on one defence. Which helps the root of an attack tree most?
A. Raising the cost of the branch that is currently cheapest
B. Raising the cost of the most expensive branch
C. Adding a new leaf to every branch
D. Whichever defence is cheapest to buy

*Answer:* A. Raising the cost of the branch that is currently cheapest. The root of an OR tree equals its cheapest branch. Raising any other branch leaves the root unchanged. Price matters, but only after you know which branch the defence changes.

## Lesson 8: Ranking threats: risk scores, DREAD and why it became less popular

A threat list is usually longer than the time you have. Ranking decides the order. The simplest rule comes from Microsoft's 2003 guide *Improving Web Application Security: Threats and Countermeasures*. The rule is: risk equals probability times damage potential, each scored 1 to 10.

A tiny example shows the catch. A near-certain threat with trivial damage (10 x 1) scores 10. A rare catastrophe (1 x 10) also scores 10. The product hides very different situations. Teams also disagree on the numbers. This disagreement led the same guide to a more detailed scheme.

**DREAD** is an acronym for five questions. The guide says Microsoft used these questions to rate a threat:

- **D**amage potential: how great is the damage if the vulnerability is exploited?
- **R**eproducibility: how easy is it to reproduce the attack?
- **E**xploitability: how easy is it to launch an attack?
- **A**ffected users: roughly what share of users is affected?
- **D**iscoverability: how easy is it to find the vulnerability?

You rate each question High (3), Medium (2) or Low (1). Then you add the five ratings, for a total from 5 to 15. Totals of 12 to 15 are High risk, 8 to 11 Medium, and 5 to 7 Low.

The guide gives its own examples. Sniffing credentials off the network scores 12. SQL injection (input pasted into a database query so that it runs as a command, covered in lesson 10) scores 14. Both are High.

```
def dread(damage, reproducibility, exploitability, affected, discoverability):
    total = damage + reproducibility + exploitability + affected + discoverability
    band = "High" if total >= 12 else "Medium" if total >= 8 else "Low"
    return total, band

# Same threat (IDOR on GET /notes/<id>), two reviewers
print(dread(3, 3, 3, 2, 2))   # (13, 'High')   reviewer A
print(dread(2, 3, 2, 1, 1))   # (9, 'Medium')  reviewer B
```
*The arithmetic is trivial. The inputs are the problem.*

**Animation: Two reviewers rate the same threat with DREAD**
1. Reviewer A rates the IDOR on notes: any note readable, trivially repeatable, one edited URL. Total 13: High.
2. Reviewer B: "notes are mostly shopping lists", "attacker must guess ids", "nobody will notice". Total 9: Medium. Same bug, different band.
3. The reviewers differ by one point on four of the five questions. Affected users and Discoverability are the most opinion-based: low discoverability is a bet that attackers will not look.

Why did DREAD become less popular? Shostack owned threat modeling for Microsoft's SDL. In 2008, Shostack wrote that DREAD was added to the method without understanding its costs. Shostack also wrote that, for software-centric threat modeling, DREAD seems to add numbers without defining their scales. In Shostack's view, this makes a risk assessment appear algorithmic when it is not.

The OWASP threat modeling process likewise recommends qualitative High, Medium and Low ratings instead of DREAD's numbers. The goal is to keep rankings from becoming overly subjective.

There is a design objection too. Scoring a threat lower because it is hard to discover rewards hiding flaws instead of fixing them. Such scoring fits badly with the open design principle in lesson 9.

After ranking, every threat needs a **response**. The OWASP cheat sheet cites Shostack's four responses:

- **Mitigate**: make it harder for the threat to happen (add an ownership check).
- **Eliminate**: remove the feature that causes the threat (delete the endpoint).
- **Transfer**: give responsibility to someone else (an insurer, a provider). Transfer does not reduce the likelihood itself. Record who owns the remaining risk.
- **Accept**: knowingly do nothing, because the cost outweighs the benefit. Write down why.

Shostack's 2008 paper gives Microsoft's order of preference for mitigation:

1. Redesign.
2. Standard mitigations, such as access control lists.
3. Unique mitigations, with caution.
4. Accepting risk according to policy.

> **key:** Ranking is a conversation, not a calculation. Use a simple scale, and write down the reasons behind each rating. Make sure that every threat ends with an explicit response: mitigate, eliminate, transfer or accept.

**Predict:** Reviewer A scored the IDOR 13, and reviewer B scored it 9. Before reading on: what would you do with the disagreement?

*Answer:* Treat the disagreement as information. The scores differ because the reviewers assumed different things. They assumed different things about the data in notes, and about whether attackers will find the bug.

Write those assumptions down and check them. Do notes ever hold sensitive data? Are ids sequential and easy to guess? The discussion shows the real risk. An average of 11 would hide it.

**Quiz:** Two threats score 10 x 1 and 1 x 10 on probability times damage. What does that tell you?
A. They are equally urgent
B. Very little on its own: a frequent nuisance and a rare disaster look identical. You need the reasons behind the scores
C. The first should be fixed first because it is more likely
D. The scoring was done wrong

*Answer:* B. Very little on its own: a frequent nuisance and a rare disaster look identical. You need the reasons behind the scores. The Microsoft guide shows exactly this example to explain how the product works. Equal scores do not mean equal decisions. The reasons and the kind of harm matter.

**Quiz:** A team accepts a threat and closes the ticket with no notes. What is wrong?
A. Accept is not a valid response
B. Accepted threats must be transferred to an insurer
C. Accepted threats must be scored with DREAD first
D. Acceptance should be explicit and recorded with the reason, so the team can revisit it when the system changes

*Answer:* D. Acceptance should be explicit and recorded with the reason, so the team can revisit it when the system changes. Accept is a legitimate response. But an unrecorded acceptance looks the same as forgetting. The OWASP cheat sheet asks teams to document each response, and why they accept the remaining risk.

## Lesson 9: Design principles I: simple, closed by default, checked every time

Threat modeling finds problems in one design. Design principles prevent whole families of problems in every design. The classic list comes from Jerome Saltzer and Michael Schroeder, then at MIT (the Massachusetts Institute of Technology). They wrote it in their 1975 tutorial paper *The Protection of Information in Computer Systems*.

Their starting point is honest. No one knew how to build a large system without flaws. So they offered eight principles that tend to reduce both the number and the seriousness of flaws. They add that the principles are not absolute rules, but serve best as warnings. If a design violates one, that is a symptom of potential trouble that is worth a review. This lesson covers four principles, and the next lesson covers the rest.

**Economy of mechanism**: keep the design as simple and small as possible. *Economy* here means thrift: spend as little mechanism as you can. The reason is specific to security. Normal use does not reveal design errors that create unwanted access paths, because normal use does not try improper paths. Finding such errors needs line-by-line inspection. And line-by-line inspection only works on something small.

**Fail-safe defaults**: base access decisions on permission instead of exclusion. The default is no access. The protection scheme lists the conditions under which access is allowed. Saltzer and Schroeder credit the idea to E. Glaser in 1965, and they give the reason:

- A mistake in a mechanism that grants explicit permission fails by refusing access. People notice the refusal quickly.
- A mistake in a mechanism that excludes fails by allowing access. The access may go unnoticed.

```
# Exclusion (deny-list): says who may NOT delete
BLOCKED = {"guest", "suspended"}
def can_delete_deny(role):
    return role not in BLOCKED          # unknown roles are allowed

# Permission (allowlist): says who MAY delete
ALLOWED = {"owner", "admin"}
def can_delete_allow(role):
    return role in ALLOWED              # unknown roles are refused
```
*Two ways to write the same rule. They agree on every role that anyone thought of. They disagree on the one role that nobody thought of.*

**Animation: A new role appears: which check fails safe?**
1. guest: in BLOCKED, so the deny-list refuses; not in ALLOWED, so the allowlist refuses too. They agree.
2. admin: both allow. Still in agreement.
3. contractor: a role added last month, never added to either list. The deny-list allows it to delete; the allowlist refuses. The allowlist's failure is a bug report; the deny-list's is a silent hole.

**Complete mediation**: the system must check every access to every object for authority. To *mediate* is to stand in the middle: the protection mechanism sits between every request and every object. The paper calls complete mediation the primary underpinning of the protection system. It covers not only normal operation, but also initialization, recovery, shutdown and maintenance. The paper also warns about performance tricks that *remember* the result of a check. Treat such tricks with scepticism: if authority changes, you must update the remembered result.

Web apps break complete mediation very often. The check exists, but each handler holds its own copy, and one handler forgets. OWASP's authorization cheat sheet says to validate permissions on every request. It prefers technology that allows global, application-wide configuration instead of per-method checks. The reason is that an attacker only needs to find one missed check.

```
// Before (JavaScript, Express): each handler carries its own check
app.get("/notes/:id", requireLogin, async (req, res) => {
  const note = await db.notes.find(req.params.id);
  if (!note || note.ownerId !== req.user.id) return res.sendStatus(404);
  res.json(note);
});
app.get("/export/:id", requireLogin, async (req, res) => {
  const note = await db.notes.find(req.params.id);   // ownership check forgotten
  res.attachment("note.txt").send(note.body);
});

// After: one check, run for every route that takes a note id
const notes = express.Router();
notes.use(requireLogin);
notes.param("id", async (req, res, next, id) => {
  const note = await db.notes.find(id);
  if (!note || note.ownerId !== req.user.id) return res.sendStatus(404);
  req.note = note;            // handlers only ever see an authorized note
  next();
});
notes.get("/notes/:id", (req, res) => res.json(req.note));
notes.get("/export/:id", (req, res) => res.attachment("note.txt").send(req.note.body));
app.use(notes);
```
*Express runs a router.param callback before any route in that router that uses the parameter. So a new route gets the check automatically. Mount this router after public routes such as /login, because notes.use(requireLogin) runs for every request that reaches it.*

**Animation: One forgotten check, then a central one**
1. Bob asks for note 42, which belongs to Alice. The /notes handler checks ownership and answers 404.
2. Same note through /export. That handler never checks, so Alice's note goes to Bob. Complete mediation failed on one path out of two.
3. With the central check, the router refuses before any handler runs. Every route that takes a note id now goes through the same gate.

**Open design**: the design should not be secret. Protection should depend on keys or passwords, not on attackers not knowing how the mechanism works. Keys and passwords are small, and easy to protect and change. When the mechanism is separate from its keys, many reviewers can examine the design without weakening it. The paper adds that keeping a widely distributed system secret is simply not realistic.

Notice that the central check also serves economy of mechanism. There is one piece of authorization code to inspect, instead of one per handler. Principles reinforce each other more often than they conflict.

> **key:** Default deny, check every request in one place, keep that place small, and assume the attacker has read the code. Most broken access control bugs violate at least one of these four principles.

**Quiz:** A file server grants access unless the path matches a list of forbidden folders. Someone creates a new folder of payroll files. What happens, and which principle explains it?
A. Payroll is readable until someone adds it to the list: fail-safe defaults was violated
B. Payroll is refused until someone grants it: complete mediation was followed
C. Nothing changes, because new folders inherit the parent's permissions
D. The server crashes: economy of mechanism was violated

*Answer:* A. Payroll is readable until someone adds it to the list: fail-safe defaults was violated. Rules based on exclusion fail open for anything new. Saltzer and Schroeder's point is that a rule based on permission would fail closed. The rule would refuse someone, and the team would notice the mistake.

**Quiz:** A service checks a user's permissions at login and caches the answer for the whole 8-hour session. Which principle does the cache strain, and why?
A. Open design, because the cache is secret
B. Economy of mechanism, because caching adds code
C. Complete mediation, because revoked rights keep working until the cached result expires
D. Fail-safe defaults, because the cache starts empty

*Answer:* C. Complete mediation, because revoked rights keep working until the cached result expires. The paper warns you to examine remembered authority checks with scepticism: if authority changes, you must update the remembered result. A fired employee's permissions should not survive 8 hours.

## Lesson 10: Design principles II: least privilege, two keys and shared parts

**Separation of privilege**: where feasible, a mechanism that needs two keys to unlock is more robust than one that needs one key. Saltzer and Schroeder credit Roger Needham, a Cambridge computer scientist, with pointing out its relevance to computers in 1973. Once different programs, organisations or people hold the keys, no single accident, deception or breach of trust is enough. One of their examples is the bank safe-deposit box. Another is the rule that a nuclear weapon fires only if two different people both give the correct command.

In software, separation of privilege means two independent conditions before something dangerous happens. For example:

- A code change needs a reviewer other than its author *and* a signature from the build system.
- A payment over a limit needs two approvers.

```
def can_deploy(change):
    # key 1: someone other than the author approved the change
    reviewed = any(person != change.author for person in change.approved_by)
    # key 2: the artifact was signed by the release build system
    signed = verify_signature(change.artifact, RELEASE_PUBLIC_KEY)
    return reviewed and signed
```
*Two keys held by different parties. A stolen developer laptop can push code but cannot approve it alone. A compromised reviewer cannot produce a signed artifact.*

**Least privilege**: every program and every user should operate using the least set of privileges necessary to complete the job. The paper's main reason is to limit the damage from an accident or error. It adds two more reasons: fewer privileged interactions to go wrong, and fewer programs to audit if someone misuses a privilege. The paper names the military *need-to-know* rule as an example. It also says that if a mechanism can provide firewalls, least privilege tells you where to put them.

Here is the most common violation in web apps: the application connects to its database as the database owner. Then any bug that lets an attacker run their own query inherits the owner's power. SQL injection is one such bug. In SQL injection, the app pastes input into a database query in SQL, so the input runs as a command. (SQL is the language that programs use to query databases.)

```
-- Before: the app logs in as the PostgreSQL (open-source database) superuser, its all-powerful admin role
--   it can read every table, drop tables, and read server files

-- After: a role with only what the notes API needs
CREATE ROLE notes_app LOGIN PASSWORD 'loaded-from-secret-store';
GRANT CONNECT ON DATABASE notes TO notes_app;
GRANT USAGE ON SCHEMA public TO notes_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON notes, attachments TO notes_app;
GRANT SELECT (id, email, display_name) ON users TO notes_app;
GRANT USAGE ON SEQUENCE notes_id_seq, attachments_id_seq TO notes_app;  -- if ids are serial
-- no billing tables, no password_hash column, no DDL, no superuser;
-- (before PostgreSQL 15, also run REVOKE CREATE ON SCHEMA public FROM PUBLIC)
-- the login service uses a separate role that can read password_hash
```
*PostgreSQL supports column-level grants, so the notes API cannot even read password hashes. A bug in the notes API now exposes notes, not everything.*

**Animation: Blast radius of a compromised API**
1. An attacker finds a way to run their own SQL through the API. What they can reach depends only on the database role the API uses.
2. As superuser: every table, password hashes, billing, and server files. One bug, everything lost.
3. As notes_app: notes and attachments are exposed, users only by id, email and display name, the rest unreachable. Same bug, much smaller loss.

**Least common mechanism**: minimise the amount of mechanism that is common to more than one user and that all users depend on. Every shared mechanism, especially one with shared variables, is a potential path for information between users. A shared mechanism must also satisfy every user at once. The paper's example is a choice between a shared supervisor routine and a library that each user runs as their own. Prefer the library, so that a user who distrusts it can replace it.

Modern examples follow the same logic (these are illustrations, not from the paper). A cache shared between tenants can leak one tenant's data to another. A build server shared by every project means that one compromised project can tamper with the builds of all the others. Lesson 13 shows exactly this case at SolarWinds.

**Psychological acceptability**: the human interface must be easy to use, so that people routinely and automatically apply the protection correctly. If users must translate what they want into a radically different specification language, they will make errors. People bypass security that is painful. Examples are passwords on sticky notes, shared admin accounts, and a permission system so complex that everyone receives everything.

The paper also mentions two principles from physical security. It says that they apply only imperfectly to computers.

- **Work factor**: compare the cost of defeating a mechanism with the attacker's resources.
- **Compromise recording**: if you cannot prevent a loss, at least reliably record that it happened. An example is an unbreakable padlock on a flimsy cabinet: nobody can open the cabinet without visible damage.

$$
26^4 = 456{,}976 \text{ passwords} \qquad \frac{456{,}976}{10^6 \text{ per second}} \approx 0.46 \text{ s}
$$
*Saltzer and Schroeder's own work-factor example. A four-letter alphabetic password is fine against someone typing at a terminal. It is a minor barrier to a computer that tries a million guesses per second.*

> **warn:** Principles pull against each other. Separation of privilege adds steps, and those steps strain psychological acceptability. Least privilege adds roles, and those roles strain economy of mechanism. Saltzer and Schroeder call the principles warnings, not rules. When you violate one, write down how you account for the trouble.

**Quiz:** A nightly backup job runs as a domain administrator (full control of every Windows machine in the company), because "it needs to read everything". The backup software has a remote code execution bug. Which principle would have limited the damage most?
A. Open design
B. Psychological acceptability
C. Economy of mechanism
D. Least privilege: a read-only backup account cannot create users or change systems

*Answer:* D. Least privilege: a read-only backup account cannot create users or change systems. The job needs to read files, not administer the domain. With least privilege, the bug gives the attacker read access to backed-up data. Read access is bad, but it is not control of every machine. (Keep that data narrow too: a backup that includes the domain's password database is nearly as bad as admin.)

**Quiz:** A payment system lets one clerk both create a new supplier and approve payments to it. Which principle is missing?
A. Least common mechanism
B. Separation of privilege: creating a payee and approving payment should need two different people
C. Fail-safe defaults
D. Work factor

*Answer:* B. Separation of privilege: creating a payee and approving payment should need two different people. When one person holds both powers, a single dishonest or deceived person can pay themselves. Two keys held by different people mean that no single breach of trust is enough.

## Lesson 11: Case: Target 2013, a vendor login across a trust boundary

In late 2013, attackers stole data on 40 million credit and debit cards used in Target's US stores. They also stole personal information on up to 70 million customers. Target is one of the largest US retailers.

The best public account is a March 2014 report by the majority staff of the US Senate Committee on Commerce, Science and Transportation. The report analysed the breach with the *intrusion kill chain*, a model of attack stages. Security researchers at Lockheed Martin, a US defence contractor, introduced the model in 2011. Its seven stages are reconnaissance, weaponisation, delivery, exploitation, installation, command and control, and actions on objectives. If a defender breaks any one stage, the attack stops.

The entry point was not a Target system at all. Brian Krebs, an independent security journalist, first broke the story. Krebs reported that the attackers used stolen network credentials from Fazio Mechanical Services. Fazio is a refrigeration and HVAC contractor in Pennsylvania. Fazio stated that its data connection with Target was exclusively for electronic billing, contract submission and project management.

**Animation: The path from a contractor's PC to card data**
1. At least two months before the breach, emails carrying malware stole Fazio's credentials for Target's network (Senate report).
2. Mid-November 2013 the attackers log in as Fazio. A trusted external entity is being spoofed: the S in STRIDE, at a trust boundary.
3. A former Target security team member, cited in the Senate report, said the outside portal was likely not fully isolated from the rest of the network. The attackers move inward.
4. They install RAM-scraping malware on POS (point of sale) terminals: it reads card data from the terminal's working memory (RAM, random-access memory) in plaintext, before it is sent to the payment processor.
5. Card data is gathered on compromised internal servers, then sent to external FTP (file transfer protocol) servers. Over two weeks the attackers collected 11 GB.

**Animation: Attacker and defender timeline (day 1 = 1 November 2013)**
1. The Senate timeline puts the first entry at 12 November (Krebs' sources said 15 November); POS malware is tested from 15 to 28 November.
2. Symantec antivirus flags the activity around 28 November. Data-exfiltration malware goes in on 30 November and Target's FireEye malware detection system raises alerts; more alerts follow upgrades on 2 December, when exfiltration starts.
3. The alerts get no response. Target learns of the breach when the US Department of Justice notifies it on 12 December, removes most malware by 15 December, and confirms publicly on 19 December.

Read the case through this course's tools. On the DFD, Fazio is an **external entity**, and its login is a **flow crossing a trust boundary**. STRIDE per element asks about spoofing for exactly that element. The vendor login was a **stepping-stone asset**: worthless alone, but valuable for where it led. The portal was also part of Target's **attack surface**. A small company held that part, and the Senate report says the company did not appear to follow broadly accepted security practices.

The principles that failed are clear too.

- **Least privilege**: a billing login should reach the billing application and nothing else.
- **Complete mediation** at the boundary: a move from the vendor zone into internal systems should have required fresh checks.

The report also says the attackers may have exploited a default account name from IT management software to move around inside. PCI DSS (Payment Card Industry Data Security Standard) is the card industry's set of security rules. The report notes that PCI DSS requirement 2.1 already called for the removal or change of unneeded default accounts. That gap is a **secure defaults** problem, a cousin of fail-safe defaults. The software shipped with an account that nobody needed, and that account stayed open.

**Defender view.** Prevent:

- Isolate vendor access so that it reaches only the systems the contract needs.
- Require strong authentication for vendor logins.
- Segment the card environment so that the general network cannot reach POS terminals.

Detect: the signals existed. A security operations team watches for exactly these signals: FireEye alerts on each malware installation, Symantec detections, and outbound transfers to unfamiliar FTP servers. Respond: the Senate report says Target's team did not react to the alarms. The team also did not let FireEye delete the malware automatically.

The Senate report lists four missed opportunities along the kill chain:

- the vendor foothold
- the movement inward
- the malware installation warnings
- the exfiltration warnings

Any one of these opportunities, if handled, could have stopped or shortened the breach.

```
# Segmentation as a default-deny policy: which zone may open connections to which
ALLOWED = {
    "vendor-portal": {"billing-app"},
    "billing-app":   {"billing-db"},
    "pos":           {"payment-processor"},
}

def may_connect(src_zone, dst_zone):
    return dst_zone in ALLOWED.get(src_zone, set())   # anything unlisted is refused

print(may_connect("vendor-portal", "billing-app"))   # True
print(may_connect("vendor-portal", "pos"))           # False
```
*A model of the policy, not a firewall. Real networks enforce the policy with firewall rules and separate network segments. The rule is the same: the vendor zone reaches billing and nothing else.*

> **warn:** Compliance is not security. The Senate timeline notes that Target was certified compliant with PCI DSS in September 2013, two months before the breach. An audit checks controls at one moment. A threat model asks how an attacker would get from here to there.

> **key:** Third-party access is a trust boundary that you do not fully control. Give each vendor the narrowest path, and watch that path closely. Assume that the vendor's own computers may already be compromised.

**Quiz:** Which single change would most directly have broken the Target attack path at the start?
A. Encrypting the card database at rest
B. Faster antivirus updates on POS terminals
C. Restricting the vendor login so it could reach only the billing system, not the internal network
D. Requiring Target employees to change passwords monthly

*Answer:* C. Restricting the vendor login so it could reach only the billing system, not the internal network. The vendor credential was the first link. Its access beyond billing let the attackers move inward. Encryption at rest would not stop RAM scraping, because RAM scraping reads data in memory. Employee password rotation was not the entry point.

**Quiz:** FireEye raised alerts on 30 November and 2 December, but data kept leaving until mid-December. What does this gap teach about defence in depth?
A. A detection layer only counts if someone acts on it: detection without response is not a working layer
B. FireEye was the wrong product
C. Detection is useless against skilled attackers
D. Alerts should be turned off to reduce noise

*Answer:* A. A detection layer only counts if someone acts on it: detection without response is not a working layer. The signal was there, but the response process failed. The next lesson shows why layers that share a failure add less protection than they appear to. One ignored alert queue is an example of a shared failure.

## Lesson 12: Defence in depth and zero trust

**Defence in depth** means that you never rely on one control. NIST's glossary quotes the US Committee on National Security Systems. It defines defence in depth as a strategy integrating people, technology and operations to establish variable barriers across multiple layers of the organisation. *Depth* refers to those layers: an attacker who gets past one layer meets the next.

For the notes app, the layers might be:

- login with MFA
- an authorization check on every request
- a least-privilege database role
- encryption of backups
- monitoring that someone does read

Each layer can fail. The bet is that the layers rarely fail together.

**Animation: Chance an attack gets through n layers (simplified model)**
1. If each layer misses an attack 30% of the time and layers fail independently, the chance of getting through falls fast: 0.3, 0.09, 0.027 for 1, 2, 3 layers.
2. Now add a 10% chance of a shared failure that defeats every layer at once (the same stolen admin account, the same ignored alert queue). The curve flattens at 0.1: with 3 layers it is about 0.124, not 0.027.
3. Raise the shared-failure chance to 0.3 and extra layers barely help. Simplified: real layers are neither independent nor equally strong, but the lesson holds. Remove common causes before adding layers.

The plot connects back to two Saltzer and Schroeder principles. A failure common to all layers is a kind of shared mechanism, and least common mechanism warns against shared mechanisms. At Target, several detection tools existed. But all of them fed one response process that did not act, so the layers were not independent.

The traditional network design is the opposite of depth. It puts a hard firewall on the outside and a trusted network inside. People sometimes call this design the castle-and-moat model. Google's BeyondCorp paper (Rory Ward and Betsy Beyer, *;login:* magazine, 2014) states the problem. When an attacker breaches that perimeter, the attacker has relatively easy access to the company's privileged intranet. Google responded by removing the privileged intranet and moving corporate applications to the internet, protected per request.

People now call this idea **zero trust**. NIST SP 800-207 (*Zero Trust Architecture*, August 2020) describes it. Zero trust assumes that no implicit trust is granted to assets or user accounts based solely on their physical or network location. Zero trust also grants no implicit trust based solely on who owns the device.

NIST traces the idea to the 2004 push for *deperimeterisation* by the Jericho Forum, an industry security group hosted by The Open Group. NIST says that John Kindervag coined the term while at Forrester, a research firm. In NIST's framing, the system grants no trust implicitly: each request has to earn access.

NIST lists several tenets. Some of them are:

- All communication is secured, regardless of network location.
- The system grants access to each resource per session, with least privilege.
- A dynamic policy decides access. The policy uses the identity of the user, the state of the device, and other signals.

A **policy decision point** (PDP) makes each decision. A **policy enforcement point** (PEP) sits in front of the resource and enforces the decision.

```
// Before (JavaScript, Express): trust by network location
app.use("/admin", (req, res, next) => {
  if (req.ip.startsWith("10.")) return next();    // "inside" means trusted
  res.sendStatus(403);
});

// After: every request proves who is asking, from what device, for what
app.use("/admin", async (req, res, next) => {
  const session = await verifySessionToken(req.get("Authorization"));
  if (!session) return res.sendStatus(401);
  // the device proves itself on this connection (mutual TLS client certificate)
  const device = await verifyDeviceCert(req.socket.getPeerCertificate());
  if (!device || device.id !== session.deviceId) return res.sendStatus(403);
  const decision = await policy.decide({         // the policy decision point
    user: session.userId, mfa: session.mfa,
    device: device.id, patched: device.patched, resource: req.path, action: req.method,
  });
  if (decision !== "allow") return res.sendStatus(403);
  next();                                          // this middleware is the PEP
});
```
*The first version lets in anyone who reached the 10.x network, such as a phished laptop or a vendor login. The second version ignores location. The device proves itself with its own certificate on the connection (mutual TLS), so a token copied to another machine fails.*

**Animation: A zero trust request, then a stolen token**
1. A managed laptop with a valid session asks for the admin app. The gateway asks the policy engine about this user, this device, this resource.
2. The policy allows this session, so the gateway forwards the request. Nothing about the network location was consulted.
3. A stolen token is replayed from an unknown device. The token alone is not enough: the device check fails and the request is refused, and logged.

> **warn:** Zero trust is not a product, and it does not mean that you trust nothing. It means no trust from network location alone. You still trust identity providers, device management and the policy engine. So those systems become your most valuable assets, and they need the strongest protection.

**Quiz:** Layers A, B and C each miss 20% of attacks independently. All three share one admin account. An attacker who steals that account disables all three layers. The chance of that theft is 5% per year. Roughly what is the yearly chance of getting through?
A. 0.8%
B. About 5.8%
C. 0.05%
D. 60%

*Answer:* B. About 5.8%. Independent part: 0.2 cubed = 0.008. With the shared failure: 0.05 + 0.95 x 0.008 = 0.0576, about 5.8%. The shared account dominates the result. Removing the shared account matters more than a fourth layer.

**Quiz:** Which change best reflects NIST's zero trust tenets for an internal wiki?
A. Move the wiki deeper inside the VPN (virtual private network, the encrypted tunnel into the office network)
B. Add a second firewall in front of the wiki
C. Allow access only from office IP addresses
D. Require an authenticated session and a healthy managed device on every request, regardless of network

*Answer:* D. Require an authenticated session and a healthy managed device on every request, regardless of network. Zero trust grants access per session, based on identity and device state, not location. The other three options still trust network position.

## Lesson 13: Who do you trust? Thompson's compiler and SolarWinds

Every threat model has to stop somewhere. You trust your compiler, your operating system and your vendors' signed updates. Ken Thompson showed how deep that trust goes.

Thompson created Unix with Dennis Ritchie at Bell Labs. Thompson and Ritchie shared the Turing Award for Unix. The Turing Award is the top prize in computing from the ACM (Association for Computing Machinery). Thompson's Turing Award lecture was *Reflections on Trusting Trust*. *Communications of the ACM*, the journal of the ACM, published the lecture in August 1984.

Thompson's argument comes in three stages:

1. A program can print its own source code.
2. A compiler written in its own language can *learn*. Once the compiler binary knows what an escape like `\v` means, the source can say so in terms of itself. After that, only the binary carries the knowledge forward.
3. Put a **Trojan horse** in the compiler. A Trojan horse is a program that looks legitimate but carries hidden hostile code. The name comes from the Greek myth of the wooden horse that smuggled soldiers into Troy.

```
/* Thompson's figure 3.3, idealised C from the 1984 lecture (not runnable) */
compile(s)
char *s;
{
    if (match(s, "pattern1")) {    /* the source of login */
        compile("bug1");           /* also accept one known password */
        return;
    }
    if (match(s, "pattern2")) {    /* the source of the compiler itself */
        compile("bug2");           /* re-insert both bugs */
        return;
    }
    ...                            /* otherwise compile normally */
}
```
*The textbook illustration, exactly as abstract as Thompson published it. bug2 is the part that makes the attack invisible.*

**Animation: What the bugged compiler binary does**
1. Compiling the Unix login program: the first pattern matches, and the output accepts the real password or a known one. In Thompson's words: "I could log into that system as any user."
2. Compiling a clean copy of the compiler's source: the second pattern matches and both bugs are inserted into the new compiler binary.
3. Anything else compiles normally, so nothing looks wrong. The bugs can now be deleted from the source; every future compiler built by this binary still carries them.

Thompson's moral: you can't trust code that you did not totally create yourself. No amount of source-level verification or scrutiny will protect you from using untrusted code. Thompson notes that the same trick works in an assembler, a loader or hardware microcode. The trick gets harder to detect the lower it goes.

For a threat model, the lesson is that the **trust boundary includes your tools**. A review of your program's source is not enough if the tool that turns source into binary is compromised. Thompson credited the idea to an earlier US Air Force evaluation of Multics. Multics was the 1960s time-sharing operating system that Unix was a reaction to.

In 2020, something close to Thompson's attack happened in the real world. **SolarWinds** makes Orion, IT monitoring software with wide access inside customer networks. Attackers put malware on SolarWinds' build server. CrowdStrike, a security firm that investigated, named the malware **SUNSPOT**. SUNSPOT watched for the build process (MsBuild.exe, part of Microsoft Visual Studio). During the build, it swapped one source file, `InventoryManager.cs`, for a backdoored version, then put the original back.

SUNSPOT first checked the file's hash (a fingerprint computed from its bytes), so it swapped only the exact version it expected. A failed build would have prompted troubleshooting and exposed the malware.

The resulting DLL (dynamic-link library, a Windows code module) carried a signature from SolarWinds' real code-signing certificate. SolarWinds shipped the DLL as a normal update. The security firm FireEye discovered the backdoor and named it **SUNBURST**. SUNBURST stayed dormant for up to two weeks. Then it reached its command-and-control (C2) servers by looking up subdomains of avsvmcloud[.]com in DNS (the internet's name lookup). SUNBURST disguised its traffic as Orion's own protocol.

**Animation: SolarWinds: a trusted pipeline carrying an untrusted change**
1. The source repository is clean. A code review of it would find nothing.
2. SUNSPOT on the build server replaces InventoryManager.cs only while MsBuild runs. SolarWinds' timeline: a test in October 2019, malicious builds from 20 February 2020.
3. The output is signed with the legitimate certificate. The signature truthfully says SolarWinds built it; it cannot say what went into the build.
4. SolarWinds' chief executive told NPR (US National Public Radio) about 18,000 customers may have downloaded the code between March and June 2020, and that far fewer were actually affected.
5. After its dormant period the backdoor reaches out over DNS. From here the attackers chose which victims to pursue further.

Why call SolarWinds a **trust-boundary failure**? Customers drew their trust boundary around signed SolarWinds code and treated everything inside as trusted. Then they ran that code with broad network access. About 18,000 customers may have downloaded the bad update, by the chief executive's estimate [given to NPR](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack).

Inside SolarWinds, the build server sat in the trusted zone. But the build server was shared infrastructure that could change every customer's software. That is exactly the kind of common mechanism that Saltzer and Schroeder warned about. A signature is evidence of *who* produced a file, not of *what* the source said.

Thompson's problem has known partial answers. The first is a **reproducible build**. Here is the [Reproducible Builds project's definition](https://reproducible-builds.org/docs/definition/): any party given the same source, environment and instructions can recreate bit-by-bit identical artifacts. If two independent builders get different hashes, something interfered.

David A. Wheeler's **diverse double-compiling** (2005 paper, 2009 dissertation) applies the same idea to compilers:

1. Compile the compiler source with a second, trusted compiler.
2. Compile the source again with that result.
3. Check that the output is bit-for-bit identical to the compiler binary under test.

```
# Two independent builders, different machines and admins, same tagged source
git checkout v2.4.1
./build.sh --output dist-a/                  # builder A
# builder B runs the same steps into dist-b/ on its own machine
sha256sum dist-a/app.tar.gz dist-b/app.tar.gz
# identical hashes: the artifact matches the source on both machines
# different hashes: stop and investigate before signing and publishing
```
*Reproducibility turns a single trusted build server into two servers that must agree. That is separation of privilege applied to builds.*

**Defender view.** Prevent:

- Harden and isolate build servers.
- Make builds reproducible.
- Require independent verification before signing.
- Run vendor software with least privilege and restricted outbound network access.

Detect: watch for Orion servers that suddenly resolve unusual domains or make unexpected outbound connections. The FireEye write-up published indicators for exactly this behaviour. Its authors were FireEye's Mandiant incident response team, now part of Google Cloud.

Respond: CISA, the US Cybersecurity and Infrastructure Security Agency, issued [Emergency Directive 21-01](https://www.cisa.gov/news-events/directives/ed-21-01-mitigate-solarwinds-orion-code-compromise). The directive ordered federal agencies to disconnect or power down affected Orion products.

> **key:** Every threat model rests on things that it trusts without checking. Write these things down. The compiler, the build server and the vendor's signing key belong on the diagram. Put them inside a trust boundary that you chose on purpose.

**Quiz:** Someone has rebuilt Thompson's bugged compiler from clean source many times. Why does a review of the compiler's source code not reveal the backdoor?
A. The backdoor exists only in the compiler binary, which re-inserts it whenever it compiles the compiler
B. The source is encrypted
C. The backdoor is in the login source code
D. Compilers cannot be inspected

*Answer:* A. The backdoor exists only in the compiler binary, which re-inserts it whenever it compiles the compiler. The third stage moves the bug out of the source and into the binary. The binary reproduces the bug in each new compiler. The login source is clean too: the compiler binary adds the backdoor when it compiles login.

**Quiz:** SolarWinds' Orion updates carried valid signatures. What did the signature guarantee in fact?
A. That the code had been reviewed for backdoors
B. That the update was safe to install
C. That the file came from SolarWinds' signing process unmodified after signing, not that the build was clean
D. Nothing, because the certificate was stolen

*Answer:* C. That the file came from SolarWinds' signing process unmodified after signing, not that the build was clean. CISA's advisory says that the legitimate SolarWinds certificate signed the backdoored DLL. Signing proves origin, and integrity after signing. Signing cannot detect tampering that happened before the signature, during the build.

## Lesson 14: A full threat model of a small web app

Time to put everything together on one system: **Notely**, a small notes app. Users sign up, write private notes, attach files, and can share a note with named friends. Staff use an admin console for support. Password resets go out through a third-party email service.

We will answer the four questions in order. We will keep the output small enough to live in the repository next to the code. That output is the shape of a real threat model for a feature or a small product. Large systems repeat it per component.

**Question 1: what are we working on?** The answer is the DFD from lesson 3. It has:

- two external entities that are people (User, Admin)
- one third-party entity (Email service)
- one process (Notes API)
- three data stores (Database, File storage, Audit log)
- seven flows

Trust zones: internet, application, data tier, third party.

**Assets**:

- private notes and attachments (confidentiality)
- user accounts and sessions
- the admin console login (a stepping stone to every note)
- the email-sending API key (it lets you send mail that looks like it comes from Notely)
- the audit log (evidence)

**Adversaries**: credential stuffers replaying leaked passwords, a curious or bribed support agent, a targeted attacker who phishes staff.

**Animation: Notely: diagram, threats, responses**
1. Question 1: the diagram. Colours are trust zones; every edge between colours crosses a trust boundary.
2. Question 2: STRIDE per element gave 43 prompts; filtering left nine threats, placed here on the elements they hit. T3 sits on the F1/F2 flow.
3. Question 3: each threat gets a response, mostly a design principle from lessons 9 and 10 applied to one element. SSO and HSTS are explained in the list below.

**Question 2: what can go wrong?** STRIDE per element gives 43 prompts (lesson 6). We discard the prompts that are already handled or implausible. Nine threats remain:

- **T1 (S)**: replaying leaked passwords against login.
- **T2 (I, E)**: IDOR; a user reads another user's note by changing its id. Lesson 5 filed this threat as I. It is also a bypass of authorization, E.
- **T3 (I)**: session cookies exposed on a plain HTTP request.
- **T4 (I)**: the attachment storage bucket is publicly readable.
- **T5 (R)**: an admin deletes audit entries, then denies their actions.
- **T6 (D)**: huge uploads fill the disk and take the API down.
- **T7 (S)**: a leaked email API key lets attackers send phishing as Notely.
- **T8 (E)**: the admin console is on the internet behind a password only.
- **T9 (T)**: a request body sets `owner_id` and the API saves it.

The attack tree from lesson 7 had the same goal for this system: read another user's note. The tree agrees with this list. Its cheapest branches were T1 (password replay) and T2 (the URL trick). Two different techniques point at the same threats. That agreement is a good sign that the list is not missing the obvious.

**Question 3: what are we going to do about it?**

- T1: MFA plus login rate limits (raises the cheapest attack-tree branch).
- T2 and T9: one central authorization layer loads every note by id and owner. Only an allowlist of fields is writable (complete mediation, fail-safe defaults).
- T3: HTTPS only, plus HSTS (HTTP Strict Transport Security, a header telling browsers never to use plain HTTP for the site). Cookies carry the `Secure` flag (never sent over plain HTTP, which is what fixes T3). They also carry `HttpOnly` (unreadable by page scripts, a separate defence).
- T4: private bucket, short-lived signed download links (least privilege).
- T5: audit log shipped to a separate account the admins cannot write to (separation of privilege).
- T6: upload size limits and per-user quotas; residual risk accepted with an alert on disk usage.
- T7: an email key that can only send from one domain, kept in a secret store (least privilege).
- T8: admin console behind single sign-on (SSO: one central login that every internal app trusts) with MFA and device checks (zero trust).

```
# threats.yaml (excerpt): one row per threat, kept next to the code
- id: T2
  stride: E
  element: Notes API
  threat: user reads or edits another user's note by changing its id
  rating: high            # qualitative, with the reason
  reason: ids are sequential; notes may hold private data
  response: mitigate
  how: central note loader checks owner or share list (router.param)
  test: tests/test_authz.py::test_cannot_read_other_users_note
- id: T6
  stride: D
  element: Notes API
  threat: very large uploads fill the disk
  rating: medium
  response: mitigate, then accept residual
  how: 20 MB upload cap, per-user quota
  residual: accepted; alert when disk is over 80 percent
  owner: platform team
```
*Every row names the element, the response, how the team does it, and the test or owner that keeps it true. Question 4 checks these things.*

**Animation: Risk per threat, before and after (High 3, Medium 2, Low 1)**
1. Before: four High threats. T2 and T8 are High because they need no special skill and expose everything; T1 because leaked passwords are cheap; T4 because a public bucket needs no skill at all.
2. After the responses: everything Low except T6, deliberately accepted at Medium with an alert. Each rating still has a written reason behind it.

**Question 4: did we do a good enough job?** Shostack's checklist asks three things. Does the model match the system you built? Did each threat get the right response? Is there a test? In practice:

- Redraw the DFD from the deployed system (routes, buckets, accounts), not from memory, and compare.
- For each mitigated threat, write a test that fails if someone removes the fix.
- For each accepted threat, check that the owner and the alert exist.
- Put the model in code review. Any change that adds an element, a flow or a trust boundary crossing reopens question 1.

```
# tests/test_authz.py: the test that keeps T2 fixed (Python, pytest)
def test_cannot_read_other_users_note(client, make_user, make_note, login):
    alice, bob = make_user("alice"), make_user("bob")
    note = make_note(owner=alice, body="private")
    login(client, bob)
    for path in (f"/notes/{note.id}", f"/export/{note.id}"):
        resp = client.get(path)
        assert resp.status_code == 404, path    # same answer as a missing note
```
*Answering 404 rather than 403 also avoids confirming that the note exists. The loop covers both routes that take a note id today. The test covers a new route only after you add it to the tuple. So list routes from the router, or add each one here.*

> **key:** A good threat model is small, specific and alive. It has a diagram that matches the system. It has a short list of threats, with a response, a reason and a test for each. And the team has a habit of reopening the model whenever the design changes.

**Quiz:** Notely adds a feature: users can import notes from a URL, and the API fetches that URL. Which threat-model step comes first?
A. Add a firewall rule
B. Return to question 1: add the new outbound flow and the external servers it reaches to the diagram, then run STRIDE on them
C. Score the feature with DREAD
D. Accept the risk because the API already has authentication

*Answer:* B. Return to question 1: add the new outbound flow and the external servers it reaches to the diagram, then run STRIDE on them. A new flow and a new external entity change the diagram, so question 1 reopens. When the API fetches arbitrary URLs from inside your network, that is a new trust boundary crossing. Fixes and scores come after you find the threats.

**Quiz:** Which pair of threats did BOTH the attack tree and the ranked STRIDE threat list flag as the cheapest or most urgent?
A. T5 and T7
B. T4 and T6
C. T8 and T9
D. T1 (password replay) and T2 (IDOR)

*Answer:* D. T1 (password replay) and T2 (IDOR). The attack tree's cheapest branches were password replay (200) and the URL trick (500). The ratings of the STRIDE threat list put both at High. Agreement between two techniques raises confidence that the list covers the obvious threats.

**Practise legally.** Test only systems that you own or have written permission to test (security-basics covers the law). Good next steps:

- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/): a free tool for drawing DFDs with trust boundaries and recording STRIDE threats. Model an app you have built.
- [Elevation of Privilege](https://shostack.org/games/elevation-of-privilege): Adam Shostack's threat modeling card game, organised around STRIDE, for practising question 2 with a team.
- [PortSwigger Web Security Academy, access control](https://portswigger.net/web-security/access-control): free labs where you find the IDOR and missing-check bugs from lessons 7 and 9 in deliberately vulnerable apps.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure shop to run locally. Threat model it first, then check your list against what you find.

## Sources

- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/)
- [Shostack + Associates: Threat modeling and the Four Question Framework](https://shostack.org/resources/threat-modeling)
- [Kohnfelder and Garg (1999): The threats to our products (origin of STRIDE)](https://adam.shostack.org/microsoft/The-Threats-To-Our-Products.docx)
- [Hernan, Lambert, Ostwald, Shostack (2006): Uncover Security Design Flaws Using the STRIDE Approach](https://learn.microsoft.com/en-us/archive/msdn-magazine/2006/november/uncover-security-design-flaws-using-the-stride-approach)
- [Shostack (2008): Experiences Threat Modeling at Microsoft](https://adam.shostack.org/modsec08/Shostack-ModSec08-Experiences-Threat-Modeling-At-Microsoft.pdf)
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process)
- [Schneier (1999): Attack Trees, Dr. Dobb's Journal](https://www.schneier.com/academic/archives/1999/12/attack_trees.html)
- [Microsoft (2003): Improving Web Application Security, Chapter 3 Threat Modeling (DREAD)](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648644(v=pandp.10))
- [Saltzer and Schroeder (1975): The Protection of Information in Computer Systems, design principles](https://web.mit.edu/Saltzer/www/publications/protection/Basic.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [NIST glossary: attack surface](https://csrc.nist.gov/glossary/term/attack_surface)
- [NIST glossary: defense in depth](https://csrc.nist.gov/glossary/term/defense_in_depth)
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Ward and Beyer (2014): BeyondCorp, A New Approach to Enterprise Security](https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/)
- [Flask documentation: Quickstart (debug mode warning)](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Thompson (1984): Reflections on Trusting Trust](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf)
- [Wheeler: Fully Countering Trusting Trust through Diverse Double-Compiling](https://dwheeler.com/trusting-trust/)
- [US Senate Commerce Committee (2014): A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [Krebs on Security (2014): Target Hackers Broke in Via HVAC Company](https://krebsonsecurity.com/2014/02/target-hackers-broke-in-via-hvac-company/)
- [CrowdStrike (2021): SUNSPOT Malware, A Technical Analysis](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)
- [SolarWinds (2021): New Findings From Our Investigation of SUNBURST](https://orangematter.solarwinds.com/2021/01/11/new-findings-from-our-investigation-of-sunburst/)
- [Mandiant: Highly Evasive Attacker Leverages SolarWinds Supply Chain (SUNBURST)](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)
- [CISA AA20-352A: APT Compromise of Government Agencies (SolarWinds)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
