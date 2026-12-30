# Broken access control and authorization design

The number one OWASP risk from the ground up: IDOR, missing function checks, mass assignment and tenant leaks, with real breaches, fixes in Express, Flask and Django, and central policy.

Security · Foundation · 13 lessons · about 143 minutes · https://devdump.katkode.com/courses/access-control-authz

Why it matters: The top OWASP risk: IDOR, missing checks and tenant isolation, and how to enforce authorization in one place.

Prerequisites: [The browser security model](https://devdump.katkode.com/courses/web-security-model.md), [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md)

## What you will learn

- Explain why being logged in is not authorization, using complete mediation and deny by default
- Spot IDOR, missing function-level checks, mass assignment and client-trusted input in Express, Flask and Django code, and fix them
- Explain why random ids stop guessing but never replace an authorization check
- Isolate tenants with scoped queries and PostgreSQL row-level security
- Choose between ACL, RBAC, ABAC and ReBAC (Zanzibar) for a product's access rules
- Enforce authorization centrally with deny-by-default middleware or a policy engine such as OPA or Cedar
- Write a per-role authorization test matrix and detect id enumeration in access logs
- Use First American, Parler, USPS, Peloton and Optus to explain how these bugs happen, are found and are punished

## Lesson 1: Who are you, and what may you do: authentication vs authorization

Picture a hotel. At the front desk you show a passport and get a key card: that is **authentication**, proving who you are. The key card opens room 412 and not room 413: that is **authorization**, deciding what you may do. A hotel whose cards open every door has perfect check-in and no security at all.

On the web the split is the same. The authentication course (a prereq) covered how a server learns who sent a request: a login, then a session cookie or token on every later request. This course is about the second question, asked on every request after that: **is this user allowed to perform this action on this object?**

A few words used all course:

- **Authorization** is "the process of verifying that a requested action or service is approved for a specific entity", the NIST (National Institute of Standards and Technology, the US standards body) definition quoted by the OWASP Authorization Cheat Sheet.
- **Access control** is the mechanism that enforces those decisions. PortSwigger's Web Security Academy describes it as depending on authentication (who you are) and session management (which later requests are yours).
- A **principal** or **subject** is who is asking (a user, a service). An **object** or **resource** is what they ask for (an invoice, a file, an admin function). An **action** is what they want to do (read, update, delete).
- A **policy** is the set of rules that maps (subject, action, object) to allow or deny.

```
POST /login                  # server checks the password: authentication
Set-Cookie: sid=7f3a...      # session record says: this is user 7

GET /api/invoices/1002
Cookie: sid=7f3a...          # server now knows: user 7 is asking
                             # it must still ask: may user 7 read
                             # invoice 1002? That is authorization.
```
*Authentication answers once who user 7 is. Authorization has to be answered again for every object user 7 asks for.*

**Animation: Where the authorization check sits in a request**
1. A request arrives. Authentication turns the session cookie into a user: the server now knows this is user 7.
2. The handler loads invoice 1002 and returns it. Nothing asked whether user 7 may see it: knowing who someone is was treated as permission.
3. The fix puts an authorization step between identity and data. It sees the user, the action (read) and the object (invoice 1002) and answers allow or deny.
4. On deny, the request stops before any data is read, and the denial is logged. Every route, every object, every time: that is complete mediation.

The rules for getting this right are fifty years old. In 1975 Jerome Saltzer and Michael Schroeder, computer scientists, published *The Protection of Information in Computer Systems*, which lists design principles still quoted today. Three matter most here:

- **Complete mediation**: "Every access to every object must be checked for authority."
- **Fail-safe defaults**: "Base access decisions on permission rather than exclusion", so a forgotten case fails by refusing, which someone notices, instead of by allowing, which nobody notices. Today this is called **deny by default**.
- **Least privilege**: "Every program and every user of the system should operate using the least set of privileges necessary to complete the job."

Every bug in this course breaks at least one of them.

> **key:** Being logged in is not a permission. Authentication tells the server *who* is asking; it says nothing about *which* objects and functions that person may touch. Each request needs both answers.

> **warn:** A common misconception: "the user can only reach this page through a link we show them, so it is protected". The server receives raw HTTP requests. Anyone can type any URL, edit any parameter and replay any request with tools like curl. Hiding a link is not access control.

**Quiz:** A support ticket API checks that a valid session cookie is present, then returns `/tickets/:id` for any id. Which principle does this break?
A. Open design
B. Complete mediation: the access to this specific ticket is never checked for authority
C. Psychological acceptability
D. Nothing: the cookie check is the authorization

*Answer:* B. Complete mediation: the access to this specific ticket is never checked for authority. The cookie check is authentication. Complete mediation says every access to every object must be checked: the server must ask whether this user may read this ticket, not only whether some user is logged in.

**Quiz:** Under deny by default, what happens when a new endpoint is added and the developer forgets to write any rule for it?
A. Every logged-in user can call it until a rule is added
B. Only admins can call it
C. The framework guesses a rule from the URL
D. Nobody can call it until a rule grants access, so the mistake shows up as a bug report, not a breach

*Answer:* D. Nobody can call it until a rule grants access, so the mistake shows up as a bug report, not a breach. Fail-safe defaults turn a missing rule into a refusal. Saltzer and Schroeder's point is that this failure is quickly detected, while a mistake in a default-allow system fails open and may go unnoticed.

## Lesson 2: Why broken access control is OWASP's number one risk

**OWASP** (the Open Worldwide Application Security Project, a nonprofit foundation started in 2001) publishes the **OWASP Top 10**, a ranked awareness list of the most critical web application security risks, rebuilt every few years from testing data and a community survey. In the 2025 edition, **A01 Broken Access Control** keeps the number one position it also held in 2021.

The A01 page describes access control as enforcing "policy such that users cannot act outside of their intended permissions" and says failures lead to unauthorized disclosure, modification or destruction of data, or performing a business function outside the user's limits.

Each Top 10 category groups many **CWEs** (Common Weakness Enumeration entries: MITRE's numbered catalogue of software weakness types, such as CWE-639 for authorization bypass through a user-controlled key). For 2025 the OWASP team reports:

- A01 maps **40 CWEs**, the cap they set per category.
- It had the highest number of occurrences in the contributed data: **1,839,701**, and the second highest number of related CVEs (32,654).
- The average incidence rate across its 40 weaknesses is 3.74%, and the A01 page states that every application tested had at least one form of broken access control.
- **SSRF** (server-side request forgery: tricking a server into making requests on the attacker's behalf, CWE-918) was a separate category in 2021 and "has been rolled into this category" in 2025. CSRF (cross-site request forgery, CWE-352) was already in A01 in 2021.

Why is it so common? Access control is not a library you install once. It is business logic: which customer owns which invoice, which role may refund, which tenant sees which rows. Scanners cannot know those rules, so they rarely find these bugs, and every new endpoint is a new place to forget a check. The OWASP API Security Top 10 (a sister list for APIs) explains why APIs suffer most: the server "relies more on parameters like object IDs, that are sent from the client to decide which objects to access".

One way to see why SSRF now sits here: the attacker uses the server's own network position and permissions to reach things they could not reach themselves, which is an authorization failure at the network level. SSRF is taught in depth in the server-side attacks course; this course stays with application authorization.

**Animation: The family of access control failures in this course**
1. Everything here is one question answered wrongly: may this subject perform this action on this object? The branches differ in which part of the question was skipped.
2. Object level: the user may use the endpoint, but not for every object. IDOR and BOLA (lessons 3 to 5), path and parameter tampering (lesson 7).
3. Function level: the user may not use the endpoint at all, such as an admin function. Lesson 6, with vertical privilege escalation.
4. Trusting the client: hidden fields, role cookies, client-only checks (lesson 7), and property level, where extra fields are written or returned: mass assignment (lesson 8).
5. Tenant isolation: one customer company seeing another's data in a shared system (lesson 10).
6. Also mapped to A01 but taught elsewhere: CORS misconfiguration and CSRF (browser security courses) and SSRF, rolled into A01 in 2025 (server-side attacks course).

The A01 page's own prevention list is a good preview of the defensive half of this course:

- Enforce access control only in trusted server-side code, where the attacker cannot modify the check.
- Except for public resources, **deny by default**.
- Implement access control mechanisms **once** and reuse them across the application.
- Enforce **record ownership** in the model rather than letting users create, read, update or delete any record.
- **Log** access control failures and alert on repeated failures; **rate limit** APIs to slow automated tools.
- Include functional access control in unit and integration **tests**.

> **tip:** When you read any vulnerability report, ask: which of the three parts (subject, action, object) did the server fail to check? That one question sorts almost every A01 bug into the right lesson of this course.

**Quiz:** Why do automated vulnerability scanners find relatively few broken access control bugs, even though the category is the most common?
A. Scanners do not know the business rules, such as which user owns which invoice, so a 200 response looks normal to them
B. Access control bugs only exist in compiled languages
C. Scanners are not allowed to send authenticated requests
D. Access control bugs only appear under heavy load

*Answer:* A. Scanners do not know the business rules, such as which user owns which invoice, so a 200 response looks normal to them. A response that returns someone else's invoice is a perfectly valid-looking 200 OK. Only something that knows the intended policy (a tester with two accounts, or a test matrix) can tell it is wrong.

**Quiz:** In the 2025 OWASP Top 10, what happened to SSRF?
A. It was removed from the list
B. It became A10 on its own
C. It was rolled into A01 Broken Access Control
D. It was merged with Injection

*Answer:* C. It was rolled into A01 Broken Access Control. The 2025 introduction says SSRF has been rolled into A01. CWE-918 is among the notable CWEs listed on the A01 page.

## Lesson 3: IDOR and BOLA: changing one number in the URL

Here is the most common access control bug in one sentence: the client sends the id of an object, and the server returns that object without checking that it belongs to the client.

- **IDOR** (insecure direct object reference) is the classic name. A *direct object reference* is when a request names an internal object directly, such as a database primary key (the value that uniquely identifies a row, often a counter) in `/invoices/1002`; it is *insecure* when the server does not check access to the object named. PortSwigger notes the term was popularized by the OWASP Top 10 of 2007, where it was category A4.
- **BOLA** (broken object level authorization) is the name the OWASP API Security Top 10 has used since 2019 (API1). It stresses the cause: the check at the level of each object is broken or missing. MITRE files both under **CWE-639**, authorization bypass through a user-controlled key.

A tiny example. Ana is user 7. The shop has five invoices:

- 1001 and 1003 belong to Ana (user 7)
- 1002 and 1005 belong to user 9
- 1004 belongs to user 12

Ana views invoice 1001 at `/api/invoices/1001`. The number is right there in the address bar. What happens if Ana types 1002?

```
// Express, vulnerable: any logged-in user can read any invoice
app.get('/api/invoices/:id', requireLogin, (req, res) => {
  const invoice = db.prepare('SELECT * FROM invoices WHERE id = ?')
                    .get(req.params.id)
  if (!invoice) return res.sendStatus(404)
  res.json(invoice)        // never asks: is this req.user's invoice?
})
```
*requireLogin only proves someone is logged in. The id comes straight from the URL, which the client controls.*

**Animation: Ana (user 7) walks invoice ids against both handlers**
1. Five invoices exist. Ana owns 1001 and 1003 (green). The vulnerable handler is about to be asked for each id in turn.
2. id 1001: Ana's own invoice. 200 OK, correct.
3. id 1002 belongs to user 9. The vulnerable handler still returns it: 200 OK. This is the bug: horizontal access to a peer's data.
4. Ana keeps adding one. Every invoice that exists comes back; only 1006, which does not exist, is a 404. The ids are sequential, so walking them is trivial.
5. The fixed handler adds owner_id = user to the query. Ana's own invoices still work; every other id answers 404, exactly like an id that does not exist.

```
// Express, fixed: the query itself is scoped to the requester
app.get('/api/invoices/:id', requireLogin, (req, res) => {
  const invoice = db.prepare(
      'SELECT * FROM invoices WHERE id = ? AND owner_id = ?')
    .get(req.params.id, req.user.id)     // user id from the session, not the client
  if (!invoice) return res.sendStatus(404)  // same answer: missing or not yours
  res.json(invoice)
})
```
*Run against the five invoices above as user 7, this returns 200 for 1001 and 1003 and 404 for 1002, 1004, 1005 and 1006, and 401 with no session.*

Why the fix works: the user id comes from the server-side session, which the client cannot edit, and the database only returns a row when both the id and the owner match. There is no code path that loads someone else's invoice and then has to remember to refuse it.

The OWASP IDOR Prevention Cheat Sheet recommends this **scoped lookup** (its example, in Ruby on Rails, a Ruby web framework, is `current_user.projects.find(params[:id])`), or an explicit ownership check after loading. It also notes the choice of status code: a post-fetch check can tell "missing" from "not yours", but if even the existence of an object is sensitive, answer both with the same 404 so the response does not confirm which ids exist.

**Predict:** The fixed handler answers 404 for invoice 1002, which exists. Some teams prefer 403 Forbidden there. What does each choice reveal to Ana?

*Answer:* A **403** tells Ana that invoice 1002 exists but is not Ana's, so Ana can still map which ids are real. A **404** for both "does not exist" and "not yours" reveals nothing. Either is a correct authorization decision; the difference is information leakage. Use 404 when existence is sensitive (documents, accounts), and 403 when the user is expected to know the object exists, such as a shared document they lost access to.

> **warn:** The OWASP API Security Top 10 warns that comparing the session's user id with an id parameter covers only a small subset of BOLA cases. Objects are often shared (a team folder, a manager viewing a report), so the real question is "may this user perform this action on this object under our policy", which lessons 11 and 12 turn into one reusable check.

**Defender view.** *Prevent*: scope every lookup to what the requester may see, or call one authorization function before returning any object. *Detect*: one session requesting many different object ids in a short time, especially in increasing order, with a high share of 404 or 403 answers; log every authorization denial with user, action and object id (lesson 13). *Respond*: confirm in logs which objects were returned to which accounts, fix the check, then treat every object served to the wrong account as a data exposure.

**Quiz:** Which change actually fixes the vulnerable handler?
A. Switching the route from GET to POST so the id is in the body
B. Adding owner_id = the session user's id to the query, and returning 404 when no row matches
C. Encrypting the id in the URL
D. Adding a CAPTCHA before showing invoices

*Answer:* B. Adding owner_id = the session user's id to the query, and returning 404 when no row matches. Moving the id into the body or encrypting it changes where the id travels, not whether the server checks it. Only an ownership condition based on the server-side session makes a foreign id return nothing.

**Quiz:** BOLA and BFLA (broken function level authorization: calling a function your role should not reach, lesson 6) are both API authorization bugs. Which one is it when a normal user can call `GET /api/orders/{id}` (an endpoint they are meant to use) for orders that are not theirs?
A. BOLA, because the endpoint is allowed but the specific object is not
B. BFLA, because a function was called
C. Neither; it is an authentication bug
D. Both equally

*Answer:* A. BOLA, because the endpoint is allowed but the specific object is not. OWASP draws the line exactly here: with BOLA the user is meant to reach the endpoint, and the violation is at the object level. If they reach an endpoint they should not reach at all, such as an admin function, it is BFLA (lesson 6).

## Lesson 4: Case: First American Financial and 885 million documents (2019)

**First American Financial** is a large US title insurance company. In a US home sale, a title insurer checks that the seller really owns the property and runs the closing, where buyer and seller sign the paperwork and money changes hands. So it collects exactly the documents fraudsters want: bank statements, Social Security numbers, wire transfer receipts, driver's licence images.

On 24 May 2019 Brian Krebs, an investigative security journalist who runs KrebsOnSecurity, [reported](https://krebsonsecurity.com/2019/05/first-american-financial-corp-leaked-hundreds-of-millions-of-title-insurance-records/) that First American's website exposed about **885 million** such files, going back to 2003. No login was needed. Ben Shoval, a real estate developer in Washington state who had found the problem and had little luck getting a response from the company, showed Krebs how it worked.

Shoval had received a link to a document from a recent transaction. The link contained a **nine-digit record number**. Changing that number up or down by one returned other people's documents from around the same date and time, which suggested the numbers were issued **sequentially**. The earliest number that worked, 000000075, was a 2003 transaction, and the numbers ran forward to documents for closings that had not happened yet.

This is lesson 3's bug with nothing else in front of it: no authentication at all, a direct object reference in the URL, sequential ids, and no check that the person holding the link was a party to that deal. By 2 p.m. US Eastern time that Friday, the company had disabled the site serving the records.

**Animation: How one shared link opened every document**
1. First American gives a buyer a link to their closing document. The link carries the document's record number.
2. The buyer opens it. The site serves the document with no login: possession of the link is the only check.
3. Anyone who changes the number by one gets a stranger's document. The server never asks who is asking or whether they are a party to that deal.
4. Because the numbers are sequential, a simple loop reaches every record back to 2003. Simplified: numbers shown are illustrative, not real record numbers.

The technical bug is simple. What makes this case worth studying is what regulators found afterwards.

In July 2020 the New York State Department of Financial Services (NYDFS, the state's banking and insurance regulator) [filed charges](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202007221), the first under its Cybersecurity Regulation (23 NYCRR Part 500: Part 500 of Title 23 of the New York Codes, Rules and Regulations). It alleged that an **internal penetration test** (an authorized simulated attack by the company's own testers) had found the exposure in **December 2018**, five months before Krebs's story, and that First American then:

- misclassified it as **"low" severity** despite the size of the exposure;
- reviewed only **10** of the millions of exposed documents, grossly underestimating it;
- did not investigate within the time its own policy required, and did not follow its security team's recommendation to investigate further.

**Animation: First American: from exposure to penalties**
1. Documents were reachable without login for years. Archive.org copies show documents served back to at least March 2017; NYDFS alleges the exposure lasted several years.
2. December 2018: the company's own penetration test finds the flaw. It is rated low and left unfixed for about five months.
3. 24 May 2019: Krebs publishes; the site is disabled that afternoon. The company files a Form 8-K (a report of major events) with the SEC (the US securities regulator) on 28 May.
4. Regulators follow: NYDFS charges (July 2020), an SEC settlement of USD 487,616 (June 2021) and an NYDFS settlement of USD 1 million (November 2023).

The **SEC** (US Securities and Exchange Commission, which regulates public companies' disclosures to investors) settled with First American Financial in June 2021 for USD 487,616, without the company admitting or denying the findings. Its [press release](https://www.sec.gov/newsroom/press-releases/2021-102) says the executives who approved the company's public statements in May 2019 had not been told that the security staff had found the vulnerability months earlier and had not fixed it as company policy required. The charge was a failure of **disclosure controls**: the process that gets material facts to the people who speak for the company.

In November 2023 NYDFS [settled](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202311281) for USD 1 million. Its release names the application, **EaglePro**, and says anyone with the link to their own documents could also reach documents from unrelated transactions, without authentication.

```
// Vulnerable shape: the link IS the record number, and nothing else is checked
// https://docs.example/view?doc=000000076
app.get('/view', (req, res) => {
  res.sendFile(pathForDoc(req.query.doc))        // no login, no party check
})

// Safer shape: a share is its own record, created when the document is sent.
// token = crypto.randomBytes(32).toString('base64url')
app.get('/share/:token', requireLogin, (req, res) => {
  const share = db.prepare(
    `SELECT doc_id FROM shares
      WHERE token = ? AND recipient_id = ? AND expires_at > ?`)
    .get(req.params.token, req.user.id, Date.now())
  if (!share) return res.sendStatus(404)
  res.sendFile(pathForDoc(share.doc_id))
})
```
*The fix is not only a random token: the share names one document, one recipient who must log in, and an expiry. The random token makes guessing useless; the recipient check makes a forwarded or leaked link useless.*

> **key:** First American had two failures. The code failure was a missing object-level check. The process failure was treating a confirmed exposure of hundreds of millions of sensitive documents as low severity. Severity comes from what the bug exposes, not from how simple the bug is.

**Defender view.** *Prevent*: object-level checks on every document fetch; sharing links that are random, scoped to one document and recipient, and expiring. *Detect*: the flaw was found by an internal test, which is the detection working; the failure was in **triage** (deciding severity and urgency). Rate severity by data sensitivity and record count, and sample enough records to know the scope. *Respond*: disable the endpoint first, as the company did within hours of Krebs's call; preserve logs to establish which documents were fetched; make sure the people writing public statements know the full internal history, which is what the SEC found missing.

**Quiz:** NYDFS said First American reviewed only 10 of millions of exposed documents after its pen test. Why does that matter for the severity decision?
A. It does not; severity depends only on the CVSS score of the bug class
B. Reviewing more documents would itself have been a breach
C. Ten documents is the standard sample size
D. Sampling so few documents hid how much sensitive personal data was exposed, so the finding was rated far lower than it deserved

*Answer:* D. Sampling so few documents hid how much sensitive personal data was exposed, so the finding was rated far lower than it deserved. The bug class (an IDOR) sounds routine. Its severity came from scale and content: hundreds of millions of documents with bank and identity data. An investigation that never measured the content could not rate it correctly.

**Quiz:** A colleague proposes fixing a First American style document viewer by switching from sequential numbers to random 128-bit ids, with no other change. What is still wrong?
A. Nothing; random ids are unguessable so the problem is solved
B. Random ids are slower to look up
C. Any link that is forwarded, logged or leaked still opens the document for anyone, because nothing checks who is asking
D. 128 bits is too short

*Answer:* C. Any link that is forwarded, logged or leaked still opens the document for anyone, because nothing checks who is asking. Random ids stop guessing, but a link still acts as the only credential. Emails get forwarded, URLs land in logs and browser history. An authorization check tied to a logged-in recipient is what limits who can open it (next lesson).

## Lesson 5: Sequential vs random ids, and why random ids are not authorization

If sequential numbers made First American so easy to walk, should every id just be random? Random ids help, and this lesson measures by how much. But they answer a different question from authorization, and the standards body behind UUIDs says so explicitly.

Two kinds of id:

- A **sequential id** comes from a counter: 1001, 1002, 1003. Database primary keys are usually like this. Knowing one id tells you its neighbours, and roughly how many objects exist.
- A **random id** is drawn from a huge space, so neighbours do not exist. The common format is the **UUID** (universally unique identifier), a 128-bit value written as 32 hex digits, now specified in RFC 9562 (an IETF Request for Comments, the series that publishes internet standards). A **version 4 UUID** fills 122 of its bits with random data.

**Real case: Parler (January 2021).** Parler was a social network that was taken offline when Amazon Web Services stopped hosting it, after it was used to plan and coordinate the January 2021 attack on the US Capitol. Before it went dark, a pseudonymous researcher known as @donk_enby led a group that archived what they said was 99 percent of its public posts, photos and videos.

Andy Greenberg, a WIRED security journalist, [explained](https://www.wired.com/story/parler-hack-data-public-posts-images-video/) that rumours of a sophisticated hack were wrong. Kenneth White, codirector of the Open Crypto Audit Project, called Parler's main flaw an insecure direct object reference: posts were numbered in order, so adding one to the value in a post URL gave the next post. Public posts needed no authentication, and there was no **rate limiting** (a cap on how many requests one client may make per unit of time). Parler also had not stripped GPS location metadata from uploaded images and videos.

**Animation: Walking ids: sequential neighbours exist, random neighbours do not**
1. Sequential post ids. Every id between the first and the newest is a real post, so the walker never wastes a request.
2. id + 1, + 1, + 1: every request is a hit. With no rate limit, the only cost of copying the whole site is bandwidth.
3. Random ids (shortened here). Knowing one id says nothing about the next. Guessing a neighbour is a miss, almost every time.
4. Each guess near a known id is a 404. Enumeration by guessing fails, but any id that leaks (in a shared link, a log, another API response) still opens its object unless the server checks access.

How much harder is guessing? If $N$ valid ids are spread over a space of $2^b$ possible values and the attacker picks ids at random, each guess hits with probability $N / 2^b$. With First American's numbers, about 885 million documents in a nine-digit space (one billion values, close to $2^{30}$), about 885 guesses in every 1,000 hit (the plot below uses $2^{30}$, about 1.07 billion, so it shows about 824 per 1,000). With 885 million version 4 UUIDs, a guess hits with probability about $1.7 \times 10^{-28}$: a billion guesses a second for a century would still almost surely find nothing.

**Animation: Valid hits per million random guesses, by size of the id space**
1. 885 million objects. At 30 bits (close to a nine-digit counter) the curve gives about 824,000 hits per million guesses: enumeration is free.
2. A 64-bit random id already pushes hits to about 0.00005 per million guesses. UUIDv4 (122 random bits) is around 1.7e-22: guessing is hopeless.
3. Even with a billion objects nothing changes the shape: every extra random bit halves the hit rate. Guessing stops; leaked ids still work.

So why is a random id not authorization? Because ids do not stay secret. They appear in shared links, emails, browser history, server and proxy logs, analytics tools, and other API responses. PortSwigger's access control guide notes that GUIDs (globally unique identifiers, Microsoft's name for UUIDs) belonging to other users are often disclosed elsewhere in the same application, such as in messages or reviews.

RFC 9562's security section is blunt: implementations "SHOULD NOT assume that UUIDs are hard to guess" and they "MUST NOT be used as security capabilities (identifiers whose mere possession grants access)". It also warns that **version 7 UUIDs** begin with a 48-bit millisecond timestamp and carry 74 random bits, so they reveal creation order and time, and recommends version 4 where security is involved.

```
// Defense in depth: random public ids AND an authorization check
import { randomUUID } from 'node:crypto'

// at creation: keep the integer primary key internal, expose a v4 UUID
db.prepare('INSERT INTO posts (public_id, owner_id, body) VALUES (?, ?, ?)')
  .run(randomUUID(), req.user.id, req.body.body)

// on read: the random id finds the row, the policy decides who may see it
const post = db.prepare('SELECT * FROM posts WHERE public_id = ?').get(req.params.id)
if (!post || !canRead(req.user, post)) return res.sendStatus(404)
```
*The OWASP IDOR Prevention Cheat Sheet recommends exactly this order: an access check on every object, with complex random identifiers only as an additional layer. It advises against encrypting ids, which is hard to do securely.*

> **warn:** Parler's public posts were meant to be readable one at a time. Sequential ids plus no rate limit turned "anyone can read a post" into "anyone can copy the entire site, with GPS locations". Authorization decides who may read an object; rate limits and unpredictable ids decide how cheaply someone can read all of them. You need both.

**Defender view.** *Prevent*: an authorization check on every object; random v4 UUIDs (or other long random values) for public identifiers; strip metadata such as GPS EXIF tags (Exchangeable Image File Format, the metadata cameras and phones embed in photos) from uploads; rate limit per account and per client. *Detect*: a client whose requested ids increase by one for long runs, or that requests far more distinct objects per minute than any person could read. *Respond*: throttle or block the client, then work out which objects it fetched from the access logs.

**Quiz:** A team replaces sequential order ids with UUIDv4 and removes the ownership check, reasoning that nobody can guess a UUID. Which statement is correct?
A. This is safe because RFC 9562 guarantees UUIDs are unguessable
B. This is unsafe because ids leak through links, logs and other responses, and RFC 9562 says UUIDs must not be used as security capabilities
C. This is unsafe because UUIDv4 is predictable from timestamps
D. This is safe as long as the ids are sent in POST bodies

*Answer:* B. This is unsafe because ids leak through links, logs and other responses, and RFC 9562 says UUIDs must not be used as security capabilities. Guessing is no longer practical, but possession of a leaked id would open the object. RFC 9562 explicitly forbids using UUIDs as identifiers whose mere possession grants access. Keep the ownership check.

**Quiz:** Parler's public posts needed no login by design. Which control would most directly have stopped the bulk archive while keeping posts public?
A. A stronger password policy
B. Moving posts from GET to POST
C. HTTPS everywhere
D. Rate limiting plus non-sequential ids, so one client could not cheaply fetch every post in order

*Answer:* D. Rate limiting plus non-sequential ids, so one client could not cheaply fetch every post in order. The posts were meant to be public, so an access check alone would not stop reading them. The bulk copy relied on predictable ids and unlimited requests; rate limits and random ids raise the cost of enumeration.

## Lesson 6: Missing function-level checks and privilege escalation

So far the user was allowed to use the endpoint, just not for every object. Now the user should not be able to call the function at all.

PortSwigger's guide splits access control into two directions:

- **Horizontal** access control keeps users of the same level apart: a banking customer sees their own accounts, not another customer's. Breaking it is **horizontal privilege escalation**. IDOR is the classic example.
- **Vertical** access control keeps functions for higher roles away from lower ones: an administrator can delete user accounts, an ordinary user cannot. Breaking it is **vertical privilege escalation**.

**Privilege escalation** means gaining abilities beyond those you were granted.

The OWASP API Security Top 10 calls the vertical bug **BFLA** (broken function level authorization, API5:2023). Its examples are depressingly simple:

- An API returns all users at `GET /api/admin/v1/users/all` and never checks the caller's role. Someone who guesses the path gets everyone's details.
- During invite-only sign-up, the app calls `GET /api/invites/{invite_guid}`. An attacker changes the method and path to `POST /api/invites/new`, an admin-console endpoint that has no role check, invites themselves as an admin, and creates an admin account.

The examples below use **Flask**, a small Python web framework, and **Django**, a larger one (named after the jazz guitarist Django Reinhardt). OWASP's advice: do not assume an endpoint is regular or administrative from its URL path, because admin functions often live beside ordinary ones.

**Animation: A member calls an admin function the UI never showed them**
1. Ana is an ordinary member. The page Ana gets has no Delete user button: the template only draws it for admins.
2. But the admin JavaScript bundle, or a guess, reveals the endpoint name. Ana sends the request directly.
3. The vulnerable route only checks login. Ana is logged in, so user 9 is deleted: vertical privilege escalation.
4. The fixed route checks the role on the server for this exact function. Ana gets 403 and the attempt is logged; the admin function never runs.

```
# Flask: vulnerable. Any logged-in user reaches an admin function.
@app.post("/v1/admin/users/<int:uid>/delete")
@login_required
def v1_delete_user(uid):
    delete_user(uid)
    return jsonify(deleted=uid)

# Flask: fixed. The server checks the role for this exact function.
def role_required(role):
    def deco(f):
        @wraps(f)
        def inner(*a, **kw):
            if g.user is None:
                abort(401)               # not logged in
            if g.user["role"] != role:
                abort(403)               # logged in, but not allowed
            return f(*a, **kw)
        return inner
    return deco

@app.post("/v2/admin/users/<int:uid>/delete")
@role_required("admin")
def v2_delete_user(uid):
    delete_user(uid)
    return jsonify(deleted=uid)
```
*Run with Flask's test client: v1 returns 200 for a member; v2 returns 403 for a member and 200 for an admin. g.user is set from the server-side session, never from the request body.*

Four ways function-level checks get skipped even when they exist, all from PortSwigger's guide:

- **Security by obscurity**: hiding the admin panel at an odd URL such as `/administrator-panel-yb556`. The URL still leaks, for example in JavaScript that every user downloads, or in `robots.txt` (the file that asks search engines not to index certain paths).
- **Method mismatch**: a rule blocks `POST /admin/deleteUser`, but the framework also accepts `GET` for the same action.
- **Path matching differences**: the access rule matches `/admin/deleteUser` exactly, but the router also accepts `/ADMIN/DELETEUSER`, a trailing slash, or (in Spring, a Java web framework, before 5.3, where `useSuffixPatternMatch` was on by default) `/admin/deleteUser.anything`.
- **URL override headers**: some frameworks honour headers such as `X-Original-URL` that swap in another path after a front-end rule checked the first one.

The common fix is to attach the check to the handler itself, not to a pattern in front of it, and to deny any route that has no declared rule.

Horizontal and vertical bugs chain. PortSwigger notes that a horizontal bug can become vertical when the account it exposes belongs to an admin: if Ana can read or reset any user's account page by id, Ana can target an administrator's page, which may let Ana change that admin's password or use privileged functions.

**Django note.** Django's `@permission_required("app.view_document")` checks a *model-level* permission: may this user view documents at all? Django's docs say its permission framework has a foundation for object permissions but no implementation in core. So a user holding `view_document` can read every document unless the view also scopes the lookup, as in `get_object_or_404(Document, pk=pk, owner=request.user)`. Function-level and object-level checks are both needed.

> **key:** Every function has an owner question (which roles may call it) and every object has one (which users may touch it). A request must pass both. Hiding buttons and URLs answers neither.

**Defender view.** *Prevent*: role or permission checks on the server for every function, applied by default to whole route groups such as everything under `/admin`, plus tests that call each admin endpoint as a non-admin. *Detect*: 403s on admin paths from non-admin accounts are high-signal, because normal users never see those URLs; log them with user, path and method. *Respond*: review what the account did, check whether any admin action succeeded, and rotate anything an exposed admin page revealed.

**Quiz:** A member can open another member's profile page by changing `?id=` in the URL. Which escalation is this, and how could it become worse?
A. Horizontal; if an admin's id is used and the page allows a password change, it becomes vertical
B. Vertical; it cannot become worse
C. Neither; it is a CSRF bug
D. Vertical; it becomes horizontal when another member is targeted

*Answer:* A. Horizontal; if an admin's id is used and the page allows a password change, it becomes vertical. Reading a peer's page is horizontal. If the same bug works on an administrator's profile and that page can change credentials or exposes privileged actions, the attacker gains admin power: vertical escalation.

**Quiz:** A Django view has `@permission_required("docs.view_document")` and then `Document.objects.get(pk=pk)`. A user with that permission requests another user's document. What happens?
A. Django refuses because the permission is per object
B. Django returns 404 automatically
C. The document is returned, because the permission is model-level and the lookup is not scoped to the user
D. The decorator raises an error because pk is missing

*Answer:* C. The document is returned, because the permission is model-level and the lookup is not scoped to the user. Model permissions answer "may this user view documents?", not "this document". Django core has no object-level permission implementation, so the view must scope the query, for example `get_object_or_404(Document, pk=pk, owner=request.user)`.

## Lesson 7: Client-side-only checks, tampering, and trusting what the client sends

Everything that arrives in an HTTP request was written by the client, and the client may be an attacker with an intercepting proxy such as Burp Suite (a tool that sits between browser and server and lets the user read and edit every request). So the rule is: **the server may use client input to know what is being asked for, never to decide whether it is allowed.**

The OWASP Top 10 gives the simplest example. An app hides its admin page with JavaScript running in the browser, so the menu never shows it. The attacker just runs `curl https://example.com/app/admin_getappInfo` from the command line. The browser check was never in the path.

The places where apps wrongly trust the client, from the OWASP cheat sheets and PortSwigger's guide:

- **Hidden form fields**: `<input type="hidden" name="user_id" value="12345">` on a profile form. Change the value and update someone else's profile.
- **Role or permission flags in client-controlled places**: a cookie such as `role=admin`, a hidden field, or a query string parameter such as `?admin=true`, set at login and trusted afterwards.
- **The Referer header**: an app protects `/admin` properly but lets `/admin/deleteUser` through whenever the Referer header (the browser's note of which page linked here) contains `/admin`. The attacker sets any Referer they like.
- **Multi-step flows**: steps 1 and 2 of an admin wizard are checked, step 3 assumes you only arrive after them. Send step 3 directly.
- **Prices, quantities and states** in request bodies that should be read from the server's own records.

**Animation: The trust boundary: what the server may and may not rely on**
1. Everything on the left travels inside the request, so the client controls it. Everything on the right lives on the server.
2. A hidden user_id field or a role cookie is just text the attacker can edit. Using it to pick whose data to change, or which role applies, is a broken check.
3. A Referer header and a JavaScript check are the same: the client decides what they say, or whether they run at all.
4. Even headers meant for internal use arrive from outside. Next.js trusted one and skipped its middleware checks entirely (CVE-2025-29927).
5. The fix: identity comes from the server-side session, roles and ownership from the database, and the policy uses only those. Client input only names what is requested.

**Real case: Next.js middleware bypass, CVE-2025-29927 (March 2025).** Next.js is a popular web framework from the company Vercel, built on React (a JavaScript library for building user interfaces). Its **middleware** is code that runs before a request reaches a page, and many apps used it to check login state and block routes. Vercel's postmortem explains that Next.js used an internal header, `x-middleware-subrequest`, to mark requests that middleware had already handled so it would not run twice. A client that sent that header itself made self-hosted servers skip middleware completely, and with it the auth checks.

Patches shipped in 15.2.3, 14.2.25, 13.5.9 and 12.3.5; the fix validates the header and drops it otherwise. Vercel's own advice in the [postmortem](https://vercel.com/blog/postmortem-on-next-js-middleware-bypass): "We do not recommend Middleware to be the sole method of protecting routes in your application."

**Path and parameter tampering** is the same mistake applied to file names and other references. If a download endpoint takes a file name from the query string, an attacker can name a file that belongs to someone else (an IDOR on files) or climb out of the upload folder with `../` sequences (**path traversal**, CWE-22, which OWASP maps to A01). Files served without passing through your code at all, from a static folder or a cloud storage bucket, need their own access rule too: the OWASP Authorization Cheat Sheet warns this is often overlooked. Watch the vulnerable handler build its path:

**Animation: How a client-chosen file name escapes the upload folder**
1. The handler takes the file name straight from the query string. The client chose it.
2. os.path.join just glues strings. The result still contains the ../ that the client sent.
3. The operating system resolves .. as the parent folder, so the real target is outside uploads entirely.
4. send_file serves it. No owner check, no folder check: any logged-in user reads server secrets or other users' files.

```
# Flask, vulnerable: client picks the file name; no owner check, no path check
@app.get("/v1/download")
@login_required
def v1_download():
    return send_file(os.path.join(UPLOADS, request.args["name"]))

# Flask, fixed: client sends an id; server checks the owner, then serves
# the name it stored itself, through send_from_directory
@app.get("/v2/download/<file_id>")
@login_required
def v2_download(file_id):
    rec = FILES.get(file_id)                      # server-side record
    if rec is None or rec["owner_id"] != g.user["id"]:
        abort(404)
    return send_from_directory(UPLOADS, rec["stored_name"])
```
*Tested with Flask's test client: v1 returned another user's file and the config file outside the folder (200); v2 returned 200 for the owner's file and 404 for another user's file and for a traversal attempt. Flask documents send_from_directory as using safe_join to keep paths inside the folder.*

> **key:** Client input may say *what* is being requested. Only server-side state (the session, the database, the policy) may say *whether* it is allowed. If a value that decides access can be edited in the browser, the check is broken.

**Defender view.** *Prevent*: derive the acting user from the session, never from a body field; read roles from the server; strip or reject internal-only headers at the edge; check access in the handler or data layer, not only in middleware; store files under server-generated names and resolve them through an owned record. *Detect*: requests with `../` or encoded variants such as `%2e%2e%2f` in parameters, step 3 of a flow without steps 1 and 2 in the same session, and internal headers arriving from the internet are all clear signals in web server or WAF (web application firewall) logs. *Respond*: patch the trust, then check logs for which files or records were returned.

**Quiz:** A Next.js app's only login check is in middleware. Which lesson from CVE-2025-29927 applies to every framework?
A. Middleware should be removed entirely
B. Do not let one layer be the sole authorization check; verify access again where the data is read
C. Use a longer session cookie
D. Block all requests with a Referer header

*Answer:* B. Do not let one layer be the sole authorization check; verify access again where the data is read. The bug let clients skip the middleware layer. Apps that also checked authorization in their route handlers or data access were not exposed by that skip. Vercel itself advises not to rely on middleware alone.

**Quiz:** A profile form posts `user_id=12345` in a hidden field and the server runs `UPDATE profiles SET email = ? WHERE user_id = ?` with that value. What is the minimal correct fix?
A. Ignore the posted user_id and use the user id from the server-side session in the WHERE clause
B. Make the field read-only in HTML
C. Validate that user_id is a number
D. Encrypt the hidden field value

*Answer:* A. Ignore the posted user_id and use the user id from the server-side session in the WHERE clause. Read-only HTML and encryption still leave the client in control of a value that decides whose row changes. Taking the id from the session removes the client's say entirely, which is what the IDOR Prevention Cheat Sheet recommends.

## Lesson 8: Mass assignment and property-level authorization

Object-level checks ask whether you may touch this invoice. **Property-level** checks ask which *fields* of it you may read or write. A user may edit their own display name; they may not edit their own `isAdmin` flag or account balance.

Web frameworks make it easy to skip that second question. Many can copy every parameter in a request onto an object in one line. **Mass assignment** is the vulnerability that follows: the attacker adds fields the form never showed, and the framework writes them. CWE-915 records that "mass assignment" is named after a Ruby on Rails feature for setting many attributes at once, and that Spring MVC and ASP.NET MVC (Java and Microsoft .NET web frameworks) call the same idea **autobinding**. The OWASP API Security Top 10 groups the write side (mass assignment) and the read side (**excessive data exposure**, returning fields the user should not see) as **API3:2023 Broken Object Property Level Authorization**.

**Real case: GitHub, 4 March 2012.** GitHub's [incident post](https://github.blog/news-insights/the-library/public-key-security-vulnerability-and-mitigation/) explains that at 8:49 a.m. Pacific time a user exploited the form that updates a public key (the SSH key that lets an account push code) to add their own key to the **rails** organization, the account that hosts Ruby on Rails itself, and pushed a file as a demonstration. GitHub deployed a fix at 9:53 a.m. and found three accounts affected.

The post names the root cause as "a failure to properly check incoming form parameters, a problem known as the mass-assignment vulnerability". In other words, the form accepted and saved parameters it should never have let a user set.

```
// Express, vulnerable: copies EVERY field the client sent onto the user
app.patch('/api/users/me', requireLogin, (req, res) => {
  Object.assign(req.user, req.body)
  saveUser(req.user)
  res.json(req.user)
})

// Express, fixed: an allowlist of fields a user may edit about themselves
const EDITABLE = ['name', 'email']
app.patch('/api/users/me', requireLogin, (req, res) => {
  for (const key of EDITABLE)
    if (key in req.body) req.user[key] = String(req.body[key])
  saveUser(req.user)
  // and return an explicit view, not the whole record
  res.json({ id: req.user.id, name: req.user.name, email: req.user.email })
})
```
*Tested with Express 5: sending {"name": "Ana B", "isAdmin": true} made the stored isAdmin true through the first handler and left it false through the second.*

**Animation: What Object.assign does with one extra field**
1. Ana's stored record before the request. isAdmin is false, set by the server when the account was created.
2. The request body has the field the form shows (name) plus one the attacker added (isAdmin). Nothing filters it.
3. Object.assign copies every own property of body (the parsed request body) onto the user, including isAdmin. One line, two writes.
4. The record is saved. Ana is now an administrator, through a form that only ever showed a name field.

Django has the same trap in its **ModelForm**, a form class generated from a database model. Its documentation says: "It is strongly recommended that you explicitly set all fields that should be edited in the form using the fields attribute. Failure to do so can easily lead to security problems, such as unintentionally exposing newly added model fields or allowing users to change which object is updated when an editable primary key field is included in the form." The shortcut `fields = "__all__"` includes every model field, including ones added next year.

```
# Django: vulnerable. Every Profile field is editable, including plan
# and is_verified, and any field someone adds to the model later.
class ProfileFormBad(forms.ModelForm):
    class Meta:
        model = Profile
        fields = "__all__"

# Django: fixed. An explicit allowlist of user-editable fields.
class ProfileForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ["display_name", "bio"]
```
*Tested with Django: posting plan=enterprise and is_verified=on through ProfileFormBad saved both; through ProfileForm the extra fields were ignored and only display_name changed.*

The fix works because the set of writable fields is decided on the server, per operation, before any data arrives. OWASP's Mass Assignment Cheat Sheet recommends dedicated input objects (often called **DTOs**, data transfer objects: plain classes holding only the fields a caller may send) or explicit allowlists, and warns against blocklists of forbidden fields, because a new sensitive field is writable until someone remembers to block it. It adds a line worth memorising: allowlists "do not replace authorization for the requested object and operation". Mass assignment fixes decide *which fields*; you still need lesson 3's check for *which object*.

The read side is the mirror image. OWASP's API3 example is a dating app whose report-user call returned the reported person's full name and recent location. Return an explicit view of the fields this caller may see, not the whole database row.

> **warn:** Field lists rot in one direction: new fields. A blocklist that forbids `isAdmin` today silently allows `isOwner` added next quarter. An allowlist forgets a new field by leaving it read-only, which fails safe.

**Defender view.** *Prevent*: per-operation input schemas or DTOs; explicit `fields` lists; explicit response views; and a test that sends unexpected fields (`isAdmin`, `role`, `ownerId`, `price`) and asserts they are ignored. *Detect*: log and alert on requests containing fields that are not in the endpoint's schema; changes to roles or ownership by anyone other than an admin workflow. *Respond*: audit which records had sensitive fields changed and by whom, as GitHub did with its database and log analysis, then review the codebase for the same pattern.

**Quiz:** Which change stops mass assignment in the vulnerable Express handler without breaking normal profile edits?
A. Deleting req.body.isAdmin before Object.assign
B. Checking that req.body is valid JSON
C. Making isAdmin a hidden field in the form
D. Copying only an allowlist of editable fields (name, email) from req.body

*Answer:* D. Copying only an allowlist of editable fields (name, email) from req.body. Deleting one known field is a blocklist: the next sensitive field slips through. An allowlist copies only what users may edit, so any field the developer did not intend is ignored by construction.

**Quiz:** A ModelForm uses `fields = "__all__"`. Today the model only has display_name and bio. Next month a teammate adds `is_staff_reviewed`. What happens?
A. Nothing; Django ignores new fields in existing forms
B. Django raises an error until the form is updated
C. The new field becomes user-editable through the form without anyone touching the form code
D. The new field is shown but cannot be saved

*Answer:* C. The new field becomes user-editable through the form without anyone touching the form code. `__all__` means all fields at the time the form class is built, so new model fields join automatically. That is exactly the risk Django's docs warn about when they recommend listing fields explicitly.

## Lesson 9: Cases: USPS, Peloton and Optus, APIs that trusted too much

An **API** (application programming interface) is the set of endpoints a program calls instead of a person clicking pages. Mobile apps and single-page web apps talk to the server almost entirely through APIs, so every object id and every function is one request away from anyone who reads the traffic. Three real cases show the same failure at growing scale.

**USPS Informed Visibility (November 2018).** Brian Krebs [reported](https://krebsonsecurity.com/2018/11/usps-site-exposed-data-on-60-million-users/) that an API behind the US Postal Service's Informed Visibility program, which gives bulk mailers near real-time tracking data, let **any logged-in usps.com user** query account details of other users: email, username, user ID, account number, street address, phone number and more, for about 60 million users. Many calls accepted **wildcard** search parameters that returned whole data sets. The API also accepted account change requests for other users; some fields, such as email, required a confirmation click. An anonymous researcher had reported the problem more than a year earlier without response; USPS fixed it after Krebs contacted them.

Nicholas Weaver, a researcher at the International Computer Science Institute, summed it up: "It seems like the only access control they had in place was that you were logged in at all."

**Peloton (January to May 2021).** Jan Masters of Pen Test Partners, a UK security consultancy, [found](https://www.pentestpartners.com/security-blog/tour-de-peloton-exposed-user-data/) that Peloton's API and GraphQL endpoints (GraphQL is a query language that lets a client ask an API for exactly the fields it wants) returned user data to **unauthenticated** requests: user and instructor ids, group membership, location, workout stats, gender and age. Setting a profile to **private** did not stop it.

The timeline is the lesson. Reported 20 January 2021 and acknowledged the same day; then silence. On 2 February one endpoint was "silently and partly resolved": it now required an account, but anyone can register one, so the same data went to any of the roughly 3 million authenticated users. After 90 days Pen Test Partners asked a journalist to contact Peloton; its new CISO (chief information security officer) got in touch, and the issues were largely fixed within 7 days.

**Animation: Peloton: a partial fix that changed who, not whether**
1. Before February 2021: a request with no session asks for another rider's details and gets them, private profile or not.
2. The silent partial fix: the endpoint now demands a login. The anonymous request fails.
3. But accounts are free to create. Any new account gets the same private data: authentication was added, authorization was not.
4. The real fix checks the target's privacy setting and the requester's relationship to them for each object. Simplified: Peloton's exact fix was not published.

**Optus (September 2022).** Optus is a major Australian telecommunications company. In September 2022 an attacker pulled customer records through an internet-facing API endpoint. Early reports described the endpoint as needing no authentication at all. In a court filing summarised by [iTnews](https://www.itnews.com.au/news/optus-breach-allegedly-enabled-by-access-control-coding-error-608985), the ACMA (Australian Communications and Media Authority, the telecoms regulator) alleges that Optus had access controls on that API, but a code change around 2018 weakened one so it could be bypassed. Optus found and fixed the same coding error on its main website in August 2021 but, the ACMA alleges, not on the API's subdomain, despite at least three chances. The endpoint had been "dormant and not in use" for a long time, yet still reachable. It was taken offline on 21 September 2022.

In August 2025 the OAIC (Office of the Australian Information Commissioner, the privacy regulator) [sued too](https://ia.acs.org.au/article/2025/information-commissioner-sues-optus-over-2022-data-breach.html), alleging Optus failed to protect the personal information of about **9.5 million** Australians. Optus said the attacker rotated through tens of thousands of IP addresses to evade detection. Both cases were before the court in the reports cited here.

**Animation: Five cases, which failures each one had (1 = reported in sources)**
1. Rows are cases, columns are failures named in the sources. No case had just one problem.
2. No login at all: First American, Peloton (before its partial fix) and the Optus endpoint as first reported (the ACMA says a weakened access control was bypassed). Parler's posts needed no login by design, which turned into a failure once they could be fetched in bulk.
3. Logged in was the only check: USPS throughout, and Peloton after its partial fix. Authentication added, authorization still missing.
4. Slow or partial fixes: First American's months-old pen test finding, USPS's year-old report, Peloton's silent partial fix, the Optus error fixed on one domain only.

> **key:** Adding a login in front of an endpoint is not the fix for broken authorization. Peloton's partial fix and USPS's whole design show the result: every registered user, and anyone can register, gets everyone's data.

The other thing these cases share is how they were found: outsiders reported them, and the companies did not act until a journalist got involved (First American, USPS, Peloton) or the data was already gone (Optus). For Optus, ACS Information Age (the news site of the Australian Computer Society) also quotes Edward Kost of the security firm UpGuard, who pointed to customer identifiers that incremented, making the scrape faster and larger than unique identifiers would have.

**Defender view.** *Prevent*: an inventory of every API endpoint, including dormant and old ones, each with a declared authorization rule; retire endpoints nobody uses. When a bug is fixed in one place, search for the same pattern everywhere. *Detect*: unusual volume of distinct records per client, sequential id access, and many source IPs hitting one endpoint with the same request shape. *Respond*: a working vulnerability disclosure process with real deadlines, so reports reach engineers in days, not after a reporter calls.

**Quiz:** Peloton's first fix made an endpoint require login. Why did Pen Test Partners still call it unfixed?
A. Because the login page itself was vulnerable
B. Because anyone can create an account, so the same private data still went to any authenticated user
C. Because GraphQL cannot be secured
D. Because the endpoint used POST instead of GET

*Answer:* B. Because anyone can create an account, so the same private data still went to any authenticated user. The data exposure was an authorization problem: the API never checked whether the requester may see this rider's details. Requiring authentication only changed the audience from everyone to everyone with a free account.

**Quiz:** The ACMA alleges Optus fixed an access control coding error on its main site in 2021 but not on an API subdomain. Which practice most directly addresses that failure?
A. Longer passwords for customers
B. Moving the API to a different cloud provider
C. Using POST for every request
D. When a bug is found, search every codebase and endpoint, including dormant ones, for the same flaw, and keep an inventory of what is exposed

*Answer:* D. When a bug is found, search every codebase and endpoint, including dormant ones, for the same flaw, and keep an inventory of what is exposed. The same error lived in two places. A fix applied to one domain leaves the other exploitable. Variant analysis (looking for the same bug elsewhere) plus an endpoint inventory is how teams catch the second copy.

## Lesson 10: Multi-tenant isolation: tenant ids everywhere, row-level security

Most business software is **multi-tenant**: one deployment and one database serve many customer companies, each called a **tenant** (an analogy: like tenants sharing a building, customers share the infrastructure but must not walk into each other's flats). Acme and Globex both use the same invoicing app, and their invoices sit in the same `invoices` table.

That makes one forgotten `WHERE` clause a cross-customer breach. Inside a tenant, an IDOR exposes a colleague's record. Across tenants, it exposes a competitor's entire business. The OWASP Authorization Cheat Sheet notes that plain role-based access control is poorly suited to this, because roles say what kind of user you are, not which organisation's data you belong to.

Three rules for tenant isolation at the application layer:

1. **Every tenant-owned table has a `tenant_id` column**, and every query on it filters by tenant.
2. **The tenant comes from the server**, from the session's verified membership, never from a header, subdomain or body field alone. If the URL says `globex.app.example`, check that this user really belongs to Globex.
3. **Make the filter impossible to forget**: route all data access through a helper that adds the tenant condition, so a handler cannot query the raw table.

```
// Express: one helper owns the tenant filter; handlers never see raw tables
function tenantDb(req) {
  const tenant = req.user.tenantId          // from the session, verified at login
  return {
    invoice: id => db.prepare(
      'SELECT * FROM invoices WHERE id = ? AND tenant_id = ?').get(id, tenant),
    invoices: () => db.prepare(
      'SELECT * FROM invoices WHERE tenant_id = ?').all(tenant),
  }
}

app.get('/api/invoices/:id', requireLogin, (req, res) => {
  const inv = tenantDb(req).invoice(req.params.id)
  if (!inv || !canRead(req.user, inv)) return res.sendStatus(404)
  res.json(inv)
})
```
*The tenant filter and the per-user check are separate layers: the helper keeps Acme out of Globex's rows, and canRead decides which Acme rows this Acme user may see.*

Application code can still slip: a new report query, a hand-written admin script, an ORM (object-relational mapper, a library that turns database rows into objects) call that skips the helper. A database can enforce the same rule underneath. **Row-level security** (RLS) in PostgreSQL lets a table carry **policies**, SQL conditions checked for every row. Its documentation spells out the behaviour that matters:

- When RLS is enabled on a table, all normal access must be allowed by a policy; **if no policy exists, a default-deny policy is used**, so no rows are visible.
- A policy's `USING` expression filters which existing rows are visible; `WITH CHECK` limits which rows may be written.
- **Superusers, roles with BYPASSRLS, and normally the table's owner skip RLS.** The app must connect as a separate, ordinary role, or the owner must opt in with `FORCE ROW LEVEL SECURITY`.

```
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
  USING      (tenant_id = current_setting('app.tenant_id', true))
  WITH CHECK (tenant_id = current_setting('app.tenant_id', true));

-- the web app connects as app_user, not as the table owner
GRANT SELECT, INSERT, UPDATE ON invoices TO app_user;

-- per request, inside the request's transaction:
BEGIN;
SELECT set_config('app.tenant_id', 'acme', true);  -- = SET LOCAL; app code passes the session's tenant as a bind parameter
SELECT id, tenant_id FROM invoices; -- a query that forgot WHERE tenant_id
COMMIT;
```
*Run on PostgreSQL 17 as app_user: with no tenant set, 0 rows; with acme set, only acme rows, even without a WHERE clause; inserting a globex row failed with "new row violates row-level security policy"; the table owner still saw every row.*

**Animation: The same buggy query, with and without row-level security**
1. Six invoices from three tenants share one table. The session belongs to an Acme user.
2. A new report runs SELECT * FROM invoices and forgets the tenant filter. Without RLS, all six rows come back: Globex and Initech data leak to Acme.
3. Same query with RLS on and app.tenant_id = acme. The database adds the policy condition to every row: only Acme's three rows are visible.
4. If the app forgets to set the tenant at all, the setting is empty and the policy matches nothing: zero rows. With this policy, a missing step fails closed.
5. Writes are checked too: an Acme session inserting a row labelled globex is rejected by WITH CHECK, so a tenant cannot plant data in another.

> **warn:** Two RLS traps. First, if the app connects as the table owner or a superuser, the policies are silently skipped. Second, with a connection pool (open database connections the app reuses across requests), set the tenant with `set_config(..., true)` or `SET LOCAL` inside the request's transaction so it cannot leak into the next request that reuses the connection.

**Defender view.** *Prevent*: tenant id on every tenant-owned row; tenant derived from verified membership; one data-access helper; RLS (or separate schemas or databases for high-value tenants) as a second layer; tests that log in as tenant A and request tenant B's ids. *Detect*: any response containing rows whose tenant differs from the session's tenant is a critical alert; add that assertion to logging or a response filter in staging. *Respond*: identify every tenant whose data crossed, because each is a separate customer to notify.

**Quiz:** An app uses RLS with the policy above, but connects to PostgreSQL as the user that created the tables. A handler forgets its tenant filter. What happens?
A. All tenants' rows are returned, because the table owner normally bypasses row security
B. RLS filters the rows anyway
C. The query fails with a permission error
D. Only the first tenant's rows are returned

*Answer:* A. All tenants' rows are returned, because the table owner normally bypasses row security. PostgreSQL's docs say table owners normally bypass row security, as do superusers. Either connect as a separate app role or use ALTER TABLE ... FORCE ROW LEVEL SECURITY.

**Quiz:** A multi-tenant API takes the tenant from an `X-Tenant` request header and trusts it. Which attack does this allow?
A. None, headers cannot be changed by users
B. Only a denial of service
C. A logged-in Acme user sets X-Tenant: globex and reads Globex's data, unless the server checks membership
D. Session fixation

*Answer:* C. A logged-in Acme user sets X-Tenant: globex and reads Globex's data, unless the server checks membership. Headers are client input like any other (lesson 7). A header may *select* a tenant for users who belong to several, but the server must verify membership before using it.

## Lesson 11: Access control models: ACL, RBAC, ABAC and ReBAC (Google Zanzibar)

So far every fix was an ad hoc check: owner equals user, role equals admin, tenant matches. As a product grows, those checks need a model: a consistent way to say who may do what. Picture one big table with users as rows, objects as columns and permissions in the cells. Every model below is a different way of storing and computing that table.

Saltzer and Schroeder already described the two classic storage choices in 1975. An **access control list** (ACL) is "a list of principals that are authorized to have access to some object": the table stored column by column, attached to each object. A **capability** is a ticket held by the user that names an object and what it allows: the table stored row by row. They called ACL systems list-oriented and capability systems ticket-oriented.

Two more classic terms: in **DAC** (discretionary access control) the owner of an object decides who else may use it, as when you share a document; in **MAC** (mandatory access control) a central authority sets the rules and owners cannot change them, as with military classification levels.

**Animation: One permission table, four models (0 none, 1 read, 2 write)**
1. Rows are users, columns are objects. Every model is a way to answer one cell: may this user do this to this object?
2. An ACL stores one column with each object: readme's list says Ana and Dee may write, Bo and Cy may read. A document's share list is an ACL.
3. RBAC: Ana and Dee hold the editor role, so their rows are identical. Change the role's permissions and every member changes at once.
4. ABAC computes cells from attributes: the payroll sheet is readable only by the finance department during working hours, so Cy's cell depends on the clock.
5. ReBAC computes cells from relationships: Cy can read the readme because it sits in folder A, which the eng group may view, and Cy is in eng. The next figure walks that path.

**RBAC** (role-based access control) assigns permissions to roles and users to roles, so administrators manage a few roles instead of thousands of individual grants. NIST's project page credits David Ferraiolo and Rick Kuhn with formalising it in 1992; the NIST model became the ANSI/INCITS 359 standard (from the American National Standards Institute's IT standards committee) in 2004. RBAC fits function-level checks well: only the admin role may delete users.

RBAC struggles with object-level and contextual rules. The OWASP Authorization Cheat Sheet warns of **role explosion** (one role per combination of team, region and customer) and recommends that applications generally prefer ABAC and ReBAC.

**ABAC** (attribute-based access control) is defined in NIST SP 800-162 as granting or denying requests "based on assigned attributes of the subject, assigned attributes of the object, environment conditions, and a set of policies". The cheat sheet's example: a sales representative may read the customer database from the internal network during working hours, but not from home at midnight.

**ReBAC** (relationship-based access control) grants access through relationships between users and objects: you may edit this post because you *created* it; you may view this photo because the owner *follows* you; you may read this file because it is *in a folder shared with a group you are a member of*.

The best-known large system is **Zanzibar**, described by Ruoming Pang and colleagues at Google in a paper at USENIX ATC 2019 (the Annual Technical Conference of USENIX, a computing systems association). It stores access control as **relation tuples** of the form `object#relation@user`, where the user can itself be a set, such as all members of a group. Zanzibar serves Calendar, Cloud, Drive, Maps, Photos and YouTube; the paper reports trillions of ACLs, millions of authorization checks per second, 95th-percentile latency under 10 milliseconds and availability above 99.999% over three years.

```
doc:readme#owner@10                  # user 10 is an owner of doc:readme
doc:readme#viewer@group:eng#member    # members of group:eng are viewers
doc:readme#parent@folder:A#...        # doc:readme is in folder:A

# namespace config (simplified): relations that imply other relations
relation owner
relation editor  = this + owner        # every owner is an editor
relation viewer  = this + editor       # every editor is a viewer
                 + viewer of parent    # viewers of the folder see its docs
```
*The first three lines are tuples from the Zanzibar paper's Table 1. The lower part paraphrases its userset rewrite rules (computed_userset, tuple_to_userset) in pseudocode, not the real config syntax.*

**Animation: A Zanzibar-style check: is user cy a viewer of doc:readme?**
1. A different store from the paper's table: doc:readme is in folder:A, folder:A's viewers are the members of group:eng, and cy is in group:eng. The check starts at doc:readme.
2. No tuple names cy on the doc directly. The rewrite rule says viewers of the parent folder are viewers too, so follow parent to folder:A.
3. folder:A has a viewer tuple pointing at a set: members of group:eng. Follow it.
4. group:eng has member cy. The path exists, so the answer is allow. Removing any one tuple would turn it into deny.
5. Bo has no path to doc:readme through any relation, so Bo's check is deny: the default when nothing grants access.

```
ACL = {"doc:readme": {"ana": {"read", "write"}, "bo": {"read"}}}
def acl_can(user, action, doc):
    return action in ACL.get(doc, {}).get(user, set())

ROLES = {"ana": {"editor"}, "bo": {"viewer"}}
PERMS = {"editor": {"read", "write"}, "viewer": {"read"}}
def rbac_can(user, action, doc):
    return any(action in PERMS[r] for r in ROLES.get(user, ()))

def abac_can(user, action, doc, env):
    return (action == "read" and user["dept"] == doc["dept"]
            and doc["classification"] != "secret" and 8 <= env["hour"] < 18)

TUPLES = {("doc:readme", "parent", "folder:A"),
          ("folder:A", "viewer", "group:eng#member"),
          ("group:eng", "member", "cy")}
def rebac_viewer(user, obj):
    for (o, rel, subj) in TUPLES:
        if o != obj:
            continue
        if rel in ("viewer", "owner") and subj == user:
            return True
        if rel == "viewer" and subj.endswith("#member"):
            if (subj.split("#")[0], "member", user) in TUPLES:
                return True
        if rel == "parent" and rebac_viewer(user, subj):
            return True
    return False
```
*Toy versions of each model in Python. Run: Bo cannot write under ACL or RBAC; a sales user at 23:00 is denied by ABAC; cy is a viewer of doc:readme through the folder and group, bo is not. Note every function returns False when nothing matches.*

> **tip:** Real systems mix models. A typical SaaS (software as a service: software rented and used over the web) app uses RBAC for functions (admins manage billing), ReBAC or ownership for objects (who can see this document), tenant attributes for isolation, and ABAC conditions for context (require MFA for exports). Pick the model per question, but evaluate them all in one place (next lesson).

**Quiz:** A file-sharing product needs: files inherit sharing from folders, folders can be shared with groups, groups contain users. Which model fits most naturally?
A. RBAC with one role per folder
B. ReBAC, which computes access by following relationships such as parent folder and group membership
C. A single global ACL for the whole product
D. ABAC based only on time of day

*Answer:* B. ReBAC, which computes access by following relationships such as parent folder and group membership. Inheritance through folders and groups is a graph of relationships, which is exactly what ReBAC and Zanzibar's tuples and rewrite rules express. One role per folder is the role explosion OWASP warns about.

**Quiz:** A hospital wants: doctors may read a patient record only while they are assigned to that patient and only from hospital networks. Which model expresses that directly?
A. ABAC: it combines attributes of the subject, the object and the environment
B. RBAC: a doctor role
C. An ACL on each hospital network
D. Capabilities given to patients

*Answer:* A. ABAC: it combines attributes of the subject, the object and the environment. A doctor role says nothing about which patient or which network. ABAC policies combine the user's assignment, the record's patient and the request's network, the kind of rule NIST SP 800-162 describes.

## Lesson 12: Enforce authorization in one place: deny by default, policy engines

Every bug so far was one missing check in one handler. With hundreds of handlers, "remember to check" will fail somewhere. The OWASP Top 10 says to implement access control mechanisms once and reuse them; the Authorization Cheat Sheet says permission checks should allow "global, application-wide configuration rather than needing to be applied individually to every method or class", because "an attacker only needs to find one way in".

NIST SP 800-162 uses the standard names for the parts:

- **PEP** (policy enforcement point): the code that intercepts the request and enforces the decision, such as middleware.
- **PDP** (policy decision point): the component that evaluates policy and answers allow or deny.
- **PIP** (policy information point): where attributes come from, such as the user database.
- **PAP** (policy administration point): where policies are written and managed.

**Animation: Enforcement and decision, separated**
1. Every request passes through one enforcement point before any handler runs. Handlers do not decide access themselves.
2. The PEP asks the decision point a structured question: user, action, resource. It never builds its own yes.
3. The PDP evaluates the policy, loading attributes it needs (roles, owners, tenant) from the information point.
4. Allow: the handler runs. The data layer still filters by tenant (RLS) as a second line, in case a route was wired wrong.
5. No matching rule, unknown action, or an error: deny. The denial is logged with user, action and object, and the handler never runs.

```
// The only place that says yes. Unknown action or no user: deny.
const RULES = {
  'doc:read':  (u, d) => !!d && d.tenant === u.tenant &&
                         (d.ownerId === u.id || u.role === 'admin'),
  'user:list': (u)    => u.role === 'admin',
}
function can(user, action, resource) {
  const rule = RULES[action]
  if (!user || !rule) return false
  return rule(user, resource) === true
}

// Enforcement: every route must declare its action to be reachable.
function authorize(action, load = () => undefined) {
  return (req, res, next) => {
    const resource = load(req)
    if (can(req.user, action, resource)) return next()
    log.warn({ event: 'authz_denied', user: req.user?.id ?? null, action, path: req.path })
    res.sendStatus(req.user ? 404 : 401)
  }
}

app.get('/docs/:id', authorize('doc:read', req => DOCS[req.params.id]), sendDoc)
app.get('/admin/users', authorize('user:list'), listUsers)
app.get('/admin/export', authorize('user:export'), exportAll)  // no rule yet: denied
```
*Tested: /admin/export, whose rule nobody wrote, returns 401 or 404 for everyone including the admin. A forgotten rule fails closed. The !!d guard makes a missing document deny instead of crash. Denials answer 404, so alert on the authz_denied log event, not on 403s.*

For larger systems the decision point is often a separate **policy engine**, so that policy lives in one reviewed place instead of being scattered through code.

- **OPA** (Open Policy Agent, pronounced "oh-pa") is an open source, general-purpose policy engine. Its docs say it "decouples policy decision-making from policy enforcement": your service sends a JSON input and OPA evaluates it against policies written in **Rego** (pronounced "ray-go"), its declarative policy language. The same engine is used to admit workloads to Kubernetes (which runs containers across many machines), in CI/CD (continuous integration and delivery) pipelines and between microservices (small services that together form one app).
- **Cedar** is an open source policy language and evaluation engine from Amazon whose docs describe the same separation: the application asks "Is this request authorized?" and acts on allow or deny. Amazon Verified Permissions, an AWS managed service, uses Cedar. Cedar's rules are **default deny** (nothing is allowed unless a permit policy matches) and **forbid overrides permit**.

```
# OPA / Rego: deny unless a rule says allow
package app.authz

default allow := false

allow if {
	input.action == "doc:read"
	input.resource.tenant == input.user.tenant
	input.resource.owner_id == input.user.id
}

allow if {
	input.action == "doc:read"
	input.user.role == "admin"
	input.resource.tenant == input.user.tenant
}
```
*Written against the Rego syntax in OPA's docs (default allow := false, rules with if). Two allow rules are OR-ed; the lines inside one rule are AND-ed.*

```
// Cedar: owners may edit their photos; nobody but the owner sees Private ones
permit (
  principal,
  action == Action::"editPhoto",
  resource
)
when { resource.owner == principal };

forbid (
  principal,
  action == Action::"viewPhoto",
  resource
)
when { resource.tags.contains("Private") }
unless { principal == resource.owner };
```
*Both policies follow examples in Cedar's documentation. The forbid is a guardrail: no permit policy written later can override it.*

**Predict:** A Cedar policy set has a permit saying Jane may perform any action on the photo vacation.jpg, plus the forbid above. The photo is owned by Kevin and tagged Private. Jane asks to view it. What is the decision?

*Answer:* **Deny.** Cedar's documented algorithm: if any forbid policy is satisfied, the result is Deny; otherwise Allow if any permit is satisfied; otherwise Deny. The forbid matches (the photo is tagged Private and Jane is not the owner), so it overrides the permit that names Jane explicitly. This is the worked example in Cedar's authorization docs. Forbid policies act as guardrails that later permits cannot cross.

> **warn:** Central does not mean single. Next.js apps that checked access only in middleware were exposed when CVE-2025-29927 let requests skip middleware (lesson 7). Decide policy in one place, but enforce it at more than one layer: at the route, and again at the data (scoped queries, RLS).

**Defender view.** *Prevent*: one decision function or engine; every route declares its action; unknown routes and actions deny; policies reviewed like code and tested (next lesson); a data-layer backstop. *Detect*: the PEP is the ideal place to log every denial in one consistent format, and to count them per user and per action. *Respond*: a policy change in one place fixes every route at once, which is the payoff for centralising.

**Quiz:** Why does `authorize('user:export')` deny everyone, including admins, when no `user:export` rule exists?
A. Because admins are never allowed to export
B. Because Express blocks routes under /admin
C. Because the route has no load function
D. Because can() returns false when it finds no rule for the action: deny by default

*Answer:* D. Because can() returns false when it finds no rule for the action: deny by default. The policy has no opinion about user:export, so the safe answer is no. The team discovers the missing rule when an admin reports a 404, instead of discovering it when an attacker exports everything.

**Quiz:** In Cedar, a request matches one permit policy and one forbid policy. What is the decision?
A. Allow, because permits are checked first
B. It depends on the order the policies were written
C. Deny, because forbid overrides permit
D. An error is returned

*Answer:* C. Deny, because forbid overrides permit. Cedar's documented rules: any satisfied forbid means Deny; otherwise any satisfied permit means Allow; otherwise Deny. Policy order does not matter.

## Lesson 13: Testing authorization with role matrices, and detecting enumeration

Authorization bugs are invisible to ordinary tests: a feature test logs in as the owner, fetches their invoice, and passes. Nobody tested what *another* user gets. OWASP's Authorization Testing Automation Cheat Sheet observes that most authorization problems appear when features are added or changed in later releases without checking the effect on permissions, and recommends testing authorizations automatically on every release.

Its tool is the **authorization matrix**: a table whose dimensions are the **feature** (endpoint or action) and the **logical role** that calls it, optionally with a third dimension for the data. Each cell states the expected result. The matrix lives in a file that both humans and tests read, so the tests regenerate when the matrix changes.

Build the matrix like this:

1. List every role or point of view, including **anonymous** and users from **another tenant**.
2. List every endpoint and method, including admin, export and bulk endpoints.
3. For object endpoints, create objects owned by each test user, then request user A's objects as user B, as the IDOR Prevention Cheat Sheet suggests, for every operation: read, create, update, delete, export.
4. Write the expected status in every cell, then let a test loop make every request and compare.

A cell that says 200 where the design says 404 is a bug, whatever the feature tests say.

```
// [path,            anon, member7, member9, admin1]   (7, 1, doc 1001: acme; 9, doc 1002: globex)
const MATRIX = [
  ['/docs/1001',      401,  200,     404,     200],
  ['/docs/1002',      401,  404,     200,     404],
  ['/docs/9999',      401,  404,     404,     404],
  ['/admin/users',    401,  404,     404,     200],
  ['/admin/export',   401,  404,     404,     404],
]
const WHO = [undefined, 7, 9, 1]

test('authorization matrix', async () => {
  for (const [path, ...expected] of MATRIX) {
    for (const [i, user] of WHO.entries()) {
      const res = await request(app).get(path).set(user ? { 'x-test-user': String(user) } : {})
      expect([path, user, res.status]).toEqual([path, user, expected[i]])
    }
  }
})
```
*Run against the lesson 12 app: all 20 cells matched. request(app) is the supertest library; x-test-user is a login stub for tests only, never a header production code may trust (lesson 7). Include the path and user in the assertion so a failure names the exact cell.*

**Animation: Authorization matrix (2 allowed, 1 denied, 0 not logged in)**
1. Rows are endpoints, columns are points of view. The brightest cells, value 2, are where access is expected; everything else must be refused.
2. Object rows: each member reaches only their own document; the acme admin cannot read globex's doc 1002. That cell is the tenant isolation test.
3. Function rows: only the admin column is allowed on /admin/users. The anonymous column must be 401 on every row.
4. The export row has no rule, so it is denied for everyone. When the feature ships, the matrix changes first and the test enforces it.

**Detection.** Tests catch bugs before release; logs catch people looking for the ones you missed. OWASP's Logging Cheat Sheet lists **authorization (access control) failures** among the events to always log, and the A01 page adds: alert admins on repeated failures, and rate limit APIs to slow automated tools. Useful signals, per user, session or API key in a time window:

- **Distinct objects requested**: a person reads a handful of invoices; a script reads thousands.
- **Denial ratio**: an IDOR hunter against a fixed app sees mostly 404 and 403.
- **Sequential walking**: requested ids going up by exactly one, again and again.
- **Admin paths from non-admins**: normal users never see those URLs, so every denial there is interesting.

Key the counters by account or token, not only by IP address. Optus said, as reported by iTnews, that its attacker rotated through tens of thousands of IP addresses; per-IP thresholds alone would see each address as quiet.

```
import json
from collections import defaultdict

def flag_enumeration(lines, max_ids=50, max_denied=10, max_run=20):
    """lines: JSON access-log events from one time window."""
    ids, denied = defaultdict(set), defaultdict(int)
    last, run, best = {}, defaultdict(int), defaultdict(int)
    for line in lines:
        e = json.loads(line)
        who = e["user"] or e["ip"]            # fall back to IP if anonymous
        ids[who].add(e["object_id"])
        if e["status"] in (401, 403, 404):
            denied[who] += 1
        if last.get(who) is not None and e["object_id"] == last[who] + 1:
            run[who] += 1                     # id went up by exactly one
        else:
            run[who] = 0
        best[who] = max(best[who], run[who])
        last[who] = e["object_id"]
    return {w: (len(ids[w]), denied[w], best[w]) for w in ids
            if len(ids[w]) > max_ids or denied[w] > max_denied
            or best[w] > max_run}
```
*Run on a sample log where user 7 walks ids 1001 to 1060 (owning two) and user 9 opens two invoices, one of them twice: it flags only user 7, with 60 distinct ids, 58 denials and a run of 59 consecutive +1 steps. Thresholds are illustrative; tune them on your own traffic.*

**Animation: Signals for two users in the same ten minutes (sample log)**
1. User 9 opened two of their own invoices, one twice. Nothing about this looks automated.
2. User 7 walked 60 ids, was refused 58 times, and the ids went up by one 59 times in a row. Each signal alone is suspicious; together they are an enumeration.

**Respond.** When the alert fires: throttle or suspend the account or key; pull every response it received to learn which objects were actually returned (200s matter more than denials); fix the check and add the missing cell to the matrix so it cannot come back; and if data crossed accounts or tenants, treat it as a breach. The cases in this course show the cost of the last step going wrong: NYDFS and the SEC acted on First American's handling, and two Australian regulators took Optus to court.

**Practise legally.** Only test systems you own or have written permission to test. Good free places for this course's skills:

- [PortSwigger Web Security Academy: access control](https://portswigger.net/web-security/access-control) and its [IDOR section](https://portswigger.net/web-security/access-control/idor), with free labs.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately insecure shop with broken access control challenges, run on your own machine.

> **key:** Authorization is tested by asking the wrong user. For every endpoint, decide in advance what anonymous users, other users, other tenants and admins should get, write it down as a matrix, and make the build fail when reality differs.

**Quiz:** Feature tests pass for an invoices endpoint: the owner can read their invoice. What additional test catches an IDOR?
A. Request the same invoice as the owner twice
B. Log in as a different user (and a user from another tenant) and request the owner's invoice id, expecting 404 or 403
C. Request an invoice id that does not exist
D. Load-test the endpoint

*Answer:* B. Log in as a different user (and a user from another tenant) and request the owner's invoice id, expecting 404 or 403. IDOR is about the wrong user getting an object. Only a test that uses a second identity against the first user's object exercises the object-level check.

**Quiz:** An enumeration alert keyed only on source IP never fires, even though one account downloaded 200,000 records. What is the most likely reason?
A. The account used HTTPS
B. Denials were logged as 404s
C. The records were returned as JSON
D. Requests were spread across many IP addresses, so no single IP crossed the threshold; counters should also be keyed by account or token

*Answer:* D. Requests were spread across many IP addresses, so no single IP crossed the threshold; counters should also be keyed by account or token. Spreading requests over many addresses defeats per-IP counting, which is what Optus said its attacker did. Count distinct objects and denials per account, session or API key as well.

**Quiz:** Which log signal most strongly suggests someone is walking sequential ids?
A. A long run of requests where each object id is the previous one plus one, mostly answered 404
B. Many requests with status 200 for the user's own objects
C. A single 500 error
D. Logins from a new device

*Answer:* A. A long run of requests where each object id is the previous one plus one, mostly answered 404. Sequential +1 steps with a high denial ratio is the fingerprint of an IDOR scan against a fixed endpoint. Against an unfixed one, the same pattern shows up with 200s, which is worse.

## Sources

- [OWASP Top 10:2025, A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)
- [OWASP Top 10:2025, Introduction (SSRF rolled into A01)](https://owasp.org/Top10/2025/0x00_2025-Introduction/)
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [OWASP API Security Top 10 2023: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- [OWASP Authorization Testing Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Saltzer and Schroeder: The Protection of Information in Computer Systems (1975)](https://www.cs.virginia.edu/~evans/cs551/saltzer/)
- [MITRE CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
- [KrebsOnSecurity: First American Financial Corp. leaked hundreds of millions of title insurance records (2019)](https://krebsonsecurity.com/2019/05/first-american-financial-corp-leaked-hundreds-of-millions-of-title-insurance-records/)
- [NYDFS: Cybersecurity charges against First American (2020)](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202007221)
- [KrebsOnSecurity: USPS site exposed data on 60 million users (2018)](https://krebsonsecurity.com/2018/11/usps-site-exposed-data-on-60-million-users/)
- [Pen Test Partners: Tour de Peloton, exposed user data (2021)](https://www.pentestpartners.com/security-blog/tour-de-peloton-exposed-user-data/)
- [WIRED: An absurdly basic bug let anyone grab all of Parler's data (2021)](https://www.wired.com/story/parler-hack-data-public-posts-images-video/)
- [iTnews: Optus breach allegedly enabled by access control coding error (2024)](https://www.itnews.com.au/news/optus-breach-allegedly-enabled-by-access-control-coding-error-608985)
- [RFC 9562: Universally Unique IDentifiers (UUIDs)](https://www.rfc-editor.org/rfc/rfc9562.html)
- [Pang et al.: Zanzibar, Google's Consistent, Global Authorization System (USENIX ATC 2019)](https://www.usenix.org/conference/atc19/presentation/pang)
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://csrc.nist.gov/pubs/sp/800/162/upd2/final)
- [Cedar docs: How Cedar authorization works](https://docs.cedarpolicy.com/auth/authorization.html)
- [PostgreSQL docs: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
