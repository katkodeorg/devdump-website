# Web application testing and bug bounty practice

Test web apps like a professional: WSTG as a checklist, a proxy workflow, mapping and recon at scale, systematic tests of authentication, sessions and access, chaining, safe harbour, reports and disclosure.

Security · Core · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/web-app-testing-bug-bounty

Why it matters: Pentest/offensive ads (10%) and appsec ads ask for Burp workflow; OSWA, BSCP (Burp Suite Certified Practitioner), GWAPT; practice evidence (bounty reports) is what employers value per jobs.md 5c.

Prerequisites: [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md), [Server-side attacks: SSRF, deserialization, XXE and file handling](https://devdump.katkode.com/courses/server-side-web-attacks.md), [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Use OWASP WSTG test IDs to plan, track and report the coverage of a web application test
- Run a workflow with an intercepting proxy (scope, history, Repeater, Comparer, Sequencer, OAST), and explain how the proxy reads HTTPS
- Map entry points and filter recon at bounty scale against a written scope, including non-web services that scans find
- Test authentication, sessions and authorization systematically with your own accounts, and explain each fix
- Explain file inclusion and blind SSRF through server-side browsers, with the Shopify Exchange 2018 case
- Chain low findings into demonstrated impact, and stay inside the rules of the programme
- Read a programme policy and its safe-harbour terms, and explain from Uber 2016 why authorisation must exist before access
- Write a report that others can reproduce and that gives reasons, and plan coordinated disclosure on the timeline of the programme

## Lesson 1: Web testing as work: pentests, disclosure programmes and bounties

This course turns what you know about web bugs into a way of working. It gives you a method to test an application from end to end. It shows the tools that carry that method. It also covers the rules, reports and disclosure that make the work legal and useful. The whole course assumes that you test only systems you own, practice platforms, or targets whose owner gave written permission.

Tiny example. Two people find the same broken access check on the order page of a shop. One person was hired for a two-week test. They write the bug into a report with twenty other findings.

The other person found the bug through the public bug bounty of the shop. They submit the bug alone, and the shop pays them only if nobody reported it first. The bug is the same, but the two jobs are very different.

There are three common ways to get permission to test a web application:

- **Penetration test.** You get a contract, a written scope, a fixed time window and a client contact, as in the *Penetration testing methodology and recon* course. The deliverable is a report that covers everything you tested.
- **VDP** (vulnerability disclosure policy, or programme). A VDP is a public page that invites anyone to report security issues. It says which tests are allowed. It promises not to pursue good-faith reporters. It gives no payment.
- **Bug bounty.** A bug bounty is a VDP that also pays a reward for each valid finding. Many bounties run on a **platform** such as HackerOne or Bugcrowd. The platform hosts the policy and handles payment. It also gives researchers a triage team (people who check and sort incoming reports) to talk to. For example, GitLab's programme says it works with "HackerOne Triage Service for quickly identifying valid and impactful reports".

The work feels different in each type:

- **Coverage versus first finder.** A pentest is judged on coverage: did you test everything in scope? A bounty pays for the first valid report of a root cause. GitLab's policy covers different attack vectors that result in the same mitigation. For those, GitLab "reserves the right to reward the first report that is validated for that fix". Later reports are **duplicates**.
- **Severity decides pay.** Programmes publish reward tables and score findings themselves. GitLab and Shopify both use calculators based on CVSS, the Common Vulnerability Scoring System from *Security from zero*.
- **Outcomes.** On HackerOne a report ends in a state such as *Resolved*, *Duplicate*, *Informative* or *Not Applicable*. The state decides whether the report can be published later.

**Animation: A bounty report from first request to publication**
1. The policy comes first. It is the permission: which assets, which tests, which accounts. Testing anything it does not cover is unauthorised.
2. The researcher tests in scope with their own accounts and submits a report through the official channel only.
3. Platform triage reproduces it, checks for duplicates and rates it before the programme's security team sees it.
4. The security team confirms impact and hands the fix to engineering. The researcher is paid once severity is agreed.
5. After the fix, the report may be published if the programme's disclosure rules allow it. Lesson 16 covers when and how.

**Where the skills are tested.** Several certifications examine exactly this practical work:

- **BSCP** (Burp Suite Certified Practitioner) from PortSwigger. PortSwigger makes Burp Suite, the testing proxy of lesson 3.
- **OSWA** (OffSec Web Assessor) from OffSec, a security training company. You earn OSWA through its WEB-200 course.
- **GWAPT** (GIAC Web Application Penetration Tester) from GIAC, a certification body. GIAC exams align with training from the SANS Institute, a security training organisation.

All three share a focus on hands-on testing and clear reporting. The following lessons build those skills:

- a checklist (lesson 2) and a proxy workflow (3)
- mapping and recon (4 to 6) and systematic tests (7 to 11)
- chaining (12), rules and safe harbour (13 and 14)
- reports and disclosure (15 and 16)

**Defender view.** For the organisation, bounty traffic is steady background noise from many addresses. That noise mixes with real attacks. Programmes give ways to separate the two.

GitLab asks researchers to register test accounts with their HackerOne email alias, which "will help us separate testing from other forms of abuse". GitLab also asks them to "keep note of any IP addresses you use". Shopify requires the same alias for test stores.

Your SOC (security operations centre, the team that watches alerts) may see an unusual pattern. Then the first questions are the same as for a pentest. Is the source an authorised tester? Does the traffic stay inside the published scope? Neither answer makes an unexplained data download harmless.

> **key:** A pentest buys coverage of an agreed scope. A bug bounty buys the first valid report of each root cause. A VDP buys reports without payment. In all three, the written rules make the work legal. Those rules are published or signed before testing starts.

**Quiz:** You find a bug on a site with a published VDP but no bounty. What does the VDP give you that a site with no policy does not give?
A. A stated permission to test within its rules, and a way to report
B. Payment for valid reports
C. Permission to test every system the company owns
D. The right to publish immediately

*Answer:* A. A stated permission to test within its rules, and a way to report. A VDP states which tests are allowed and how to report. It usually promises not to pursue good-faith reporters. A VDP does not pay: payment is what makes a programme a bounty. A VDP does not extend beyond its listed scope. It normally asks for time before publication.

**Quiz:** Two researchers report different requests. Both requests exploit the same missing check, and one code change fixes it. Under GitLab's duplicate rule, what happens?
A. Both researchers are paid in full
B. The first validated report for that fix gets the reward, and the other is a duplicate
C. The second researcher is paid half
D. Neither is paid, because two people found the bug

*Answer:* B. The first validated report for that fix gets the reward, and the other is a duplicate. GitLab says it may reward the first report that is validated for a fix. It may treat later reports that the same mitigation addresses as duplicates, whatever the attack vector. Bounties pay for root causes, not for variations.

## Lesson 2: OWASP WSTG as a checklist you can prove you followed

A checklist turns "I looked around" into "I ran these tests, on these features, with these results". Without a checklist, testers test what they enjoy and miss the rest.

Tiny example. Two testers each spend a day on a login page. One tester checks account lockout and session fixation but forgets the password reset link. The other tester tests the reset flow first. They find that a reset token never expires. A shared checklist would send both testers through all three areas.

The standard checklist for web applications is the **OWASP WSTG** (Web Security Testing Guide). It comes from OWASP, the Open Worldwide Application Security Project, which the prerequisite pentest course introduced. The stable release is version 4.2. Version 5.0 is in open development on GitHub.

Chapter 4 of the guide splits active testing into 12 categories. Each category has a short code:

- Information Gathering (INFO)
- Configuration and Deployment Management (CONF)
- Identity Management (IDNT)
- Authentication (ATHN)
- Authorization (ATHZ)
- Session Management (SESS)
- Input Validation (INPV)
- Error Handling (ERRH)
- Weak Cryptography (CRYP)
- Business Logic (BUSL)
- Client-side (CLNT)
- API Testing (APIT)

Every test has an ID made from the category code and a number. With these IDs you can write down findings and coverage without ambiguity:

- `WSTG-ATHN-03` Testing for Weak Lock Out Mechanism
- `WSTG-ATHN-09` Testing for Weak Password Change or Reset Functionalities
- `WSTG-SESS-03` Testing for Session Fixation
- `WSTG-ATHZ-04` Testing for Insecure Direct Object References
- `WSTG-INPV-19` Testing for Server-Side Request Forgery

Each test page states the test objectives, how to test and how to fix. The guide also separates two modes. In **passive testing**, "a tester tries to understand the application's logic and explores the application as a user". For example, the tester uses an HTTP proxy that observes every request. **Active testing** then runs the 12 categories of tests.

**Animation: Coverage: which WSTG tests ran on which feature**
1. Three features, six tests. 0 = does not apply, 1 = applies but not yet run. Before testing, every applicable cell is 1.
2. After a day: 2 = ran and passed, 3 = ran and failed (a finding). The login keeps the same session id across login (SESS-03), and the reset flow fails ATHN-09.
3. The 1s left over are the honest answer to 'what did you not test?'. They belong in the report's limitations section, or in tomorrow's plan.

```
APPLIES = {   # which WSTG tests apply to which feature
    "login":          ["WSTG-ATHN-03", "WSTG-SESS-03", "WSTG-SESS-06"],
    "password reset": ["WSTG-ATHN-09", "WSTG-ATHZ-02"],
    "orders API":     ["WSTG-ATHZ-02", "WSTG-ATHZ-04", "WSTG-SESS-06"],
}
log = {       # (feature, test) -> result recorded so far
    ("login", "WSTG-ATHN-03"): "pass",
    ("login", "WSTG-SESS-03"): "FAIL",
    ("login", "WSTG-SESS-06"): "pass",
    ("password reset", "WSTG-ATHN-09"): "FAIL",
    ("orders API", "WSTG-ATHZ-04"): "pass",
}

cells = [(f, t) for f, tests in APPLIES.items() for t in tests]
todo = [c for c in cells if c not in log]
print(f"done {len(log)}/{len(cells)} = {len(log)/len(cells):.0%}")
for f, t in todo:
    print("todo:", f, t)
print("findings:", [f"{f} {t}" for (f, t), r in log.items() if r == "FAIL"])

# Output:
# done 5/8 = 62%
# todo: password reset WSTG-ATHZ-02
# todo: orders API WSTG-ATHZ-02
# todo: orders API WSTG-SESS-06
# findings: ['login WSTG-SESS-03', 'password reset WSTG-ATHN-09']
```
*The same coverage as data: what is done, what is left and what failed. Real output.*

**A minimum, not a maximum.** The guide is candid that "security testing will never be an exact science where a complete list of all possible issues that should be tested can be defined". Use the guide to make sure that you skip nothing standard. Then spend the remaining time on what is specific to this application: its business rules, its odd features and its integrations.

**In a pentest** the checklist is evidence of coverage. The reporting chapter of WSTG asks for a *Limitations* section. That section lists what you could not test and why. **In a bounty** nobody pays for coverage. But the checklist is still the best source of ideas. Filter those ideas by the programme's list of ineligible issues (lesson 13).

**Defender view.** Developers can use the same IDs. A team can attach `WSTG-SESS-03` to a regression test. The test logs in and checks that the session cookie changed, so a fixed finding stays fixed.

Automated scanners cover only part of the list. ZAP's documentation warns that "logical vulnerabilities, such as broken access control, will not be found by any active or automated vulnerability scanning". So the ATHZ and BUSL rows always need a person.

> **tip:** Keep the checklist as data, such as a spreadsheet or a small file. Key each entry by feature and WSTG ID. The checklist drives your day, fills the coverage section of the report, and becomes the retest list.

**Quiz:** A client asks why your report lists 'WSTG-BUSL-01 not tested on the refund workflow'. What is the best reason to include that line?
A. WSTG requires every test to appear in every report
B. People cannot perform business logic tests
C. It honestly records a coverage gap, so the client knows the refund logic is unassessed
D. It raises the overall severity of the report

*Answer:* C. It honestly records a coverage gap, so the client knows the refund logic is unassessed. An honest report lists what was not tested (WSTG's Limitations section). Business logic is exactly the area that scanners miss. So the client needs to know that this workflow carries unassessed risk.

**Quiz:** Which statement about the use of WSTG in a bug bounty is most accurate?
A. It is useless because bounties do not pay for coverage
B. It replaces reading the programme policy
C. It guarantees findings that are not duplicates
D. It is a source of test ideas, filtered by what the programme says is in scope and eligible

*Answer:* D. It is a source of test ideas, filtered by what the programme says is in scope and eligible. Bounties pay for valid, eligible findings, not for coverage. The checklist still suggests what to test. The programme's scope and its list of ineligible issues decide what is worth reporting.

## Lesson 3: The intercepting proxy: Burp Suite and ZAP as a workflow

A browser hides most of what it sends: cookies, hidden form fields, JSON bodies and headers that JavaScript sets. An **intercepting proxy** sits between your browser and the site. It shows every request and response, and you can change and resend them. The intercepting proxy is the main tool of web testing.

Tiny example. The checkout page of a shop shows a quantity box that accepts only 1 to 10. In the proxy you see the real request that the page sends: `qty=3`.

Now you can ask the real question. What does the server do with `qty=0` or `qty=-1` on your own test order? The limit in the browser was never a security control.

Two proxies are dominant:

- **Burp Suite** from PortSwigger. Its documentation describes Burp Proxy as operating "as a web proxy server between the browser and target applications". The documentation says that Burp Proxy lets you "intercept, inspect, and modify traffic that passes in both directions". Burp has a free Community edition and a paid Professional edition.
- **ZAP** (Zed Attack Proxy) is free and open source. ZAP is now published as ZAP by Checkmarx. ZAP does the same core job. It adds strong automation to run scans in build pipelines.

Both proxies can open a browser that is already set up to use them. Burp ships its own Chromium-based browser, and ZAP launches your installed Firefox or Chrome. So traffic goes through the proxy, and you do not change system settings.

**How a proxy reads HTTPS.** TLS exists to stop exactly this kind of interception, so the proxy must break TLS on purpose. PortSwigger explains that Burp "generates its own TLS certificate for each host, signed by its own Certificate Authority (CA)". You must install this CA certificate "as a trusted root in your browser's trust store". Then there are two TLS connections in place of one:

- browser to proxy, with Burp's certificate
- proxy to server, with the real certificate of the server

The trust in that CA is powerful. Whoever holds the private key of that CA can impersonate any site to a browser that trusts the CA. Keep the CA in a separate testing browser or profile. Never put the CA in the browser you bank with.

**Animation: One HTTPS request through an intercepting proxy**
1. The browser opens TLS to the proxy, which presents a certificate for shop.example signed by Burp's CA. The browser accepts it only because that CA was installed as trusted.
2. The proxy opens its own TLS connection to the real server and checks the real certificate. Two tunnels now exist, and the proxy sits in plain text between them.
3. The request appears decrypted in the proxy. With interception on, the tester can edit it before forwarding; every request is also kept in the HTTP history.
4. Forwarded and answered. The response is logged too, so it can be searched, compared and sent to other tools later.
5. In Repeater the tester changes one thing (the order id) and resends from the proxy itself, without the browser. The server alone decides what comes back.

**The tools, as one workflow:**

1. **Target scope.** Tell the proxy which hosts and URLs are in scope. PortSwigger notes that scope can help you "avoid accidentally attacking endpoints or hosts that you don't have permission to test".
2. **Browse and record.** Use the application as each role. The **HTTP history** becomes your map (next lesson). ZAP's **passive scanner** inspects this traffic in the background. The scanner "does not change the messages in any way and is therefore safe to use".
3. **Repeater**: "modify and send an interesting HTTP or WebSocket message over and over", one change at a time.
4. **Comparer**: compare two responses word by word or byte by byte. Example: a failed login for a real username and for a made-up username.
5. **Sequencer**: "analyze the quality of randomness in a sample of tokens", such as session tokens and password reset tokens.
6. **Intruder**: send "the same HTTP request over and over again, inserting different payloads into predefined positions". Intruder is powerful. It is also the tool most likely to break the rate rules of a programme.

```
GET /api/orders/1043 HTTP/2
Host: shop.example
Cookie: sid=8f3a91c2
Accept: application/json

HTTP/2 200 OK
Content-Type: application/json

{"id": 1043, "owner": 7, "total": "19.90", "status": "paid"}

# In Repeater: change one thing and send it again.
# 1044 is an order created by your SECOND test account;
# the cookie is still your FIRST account's session.
GET /api/orders/1044 HTTP/2
Host: shop.example
Cookie: sid=8f3a91c2
```
*A request as the proxy records it, then the one edit that an access-control test makes. Both orders belong to accounts that the tester created.*

**Active scanning is an attack.** ZAP's documentation is blunt: "Active scanning is an attack on those targets. You should NOT use it on web applications that you do not own." Burp's documentation adds a caution for the proxy itself. Until you are familiar with the proxy, use it only "against non-production systems".

In a bounty, check the policy before any automated scan. GitLab lists "automated scanning reports of any kind" as out of scope.

**Defender view.** Manual proxy testing looks like a normal browser session with odd edits:

- the same request, repeated with one parameter changing
- ids from other accounts
- parameters that the user interface never sends

Scanners look like bursts. ZAP ships a script that adds a header such as `X-ZAP-Initiator` to its traffic. With that header, you can identify an authorised test and give the test a WAF (web application firewall) exception. Ask authorised testers for their source addresses and any identifying header. Alert on the same patterns from anyone else.

**Predict:** You want to check whether 10,000 coupon codes are valid on a bounty target. You plan to use Intruder at full speed. What should you check before you press start?

*Answer:* Check the programme policy, and then use your own judgement about load. For example, GitLab treats "spam-like or other high volume activity" as disruptive. GitLab makes such activity grounds for disqualification and bans, and encourages such research on your own installation. Many policies cap requests per second or forbid brute forcing (trying many values until one works) completely.

If the policy is silent, ask the programme first. Prefer to prove the flaw with a handful of requests, for example by showing that coupon checks have no rate limit. That approach is better than enumerating real codes, which would also touch the data of other customers.

> **warn:** A trusted proxy CA in your everyday browser is a constant risk. A proxy pointed at the wrong host is unauthorised testing. Use a dedicated testing browser, and set the target scope before you browse. Turn interception off when you are done.

**Quiz:** Why must the browser trust Burp's CA certificate for HTTPS testing?
A. It speeds up the TLS handshake
B. It lets Burp decrypt traffic recorded earlier
C. Burp presents its own certificate for each site, and the browser would otherwise reject it as an impersonation
D. Servers require it before they accept proxied requests

*Answer:* C. Burp presents its own certificate for each site, and the browser would otherwise reject it as an impersonation. Interception means two TLS connections. On the browser side, the connection ends at Burp. Burp signs a certificate for each host with its own CA. Without that CA in the trust store, the browser correctly warns that something impersonates the site.

**Quiz:** Which proxy feature is safe to leave running against a bounty target while you browse normally?
A. Passive scanning of the traffic you already send
B. Active scan
C. Intruder with a large wordlist
D. An automated crawler at maximum speed

*Answer:* A. Passive scanning of the traffic you already send. Passive scanning only reads the requests and responses that you already generate. ZAP describes passive scanning as safe to use, because it does not change the messages. Active scans, Intruder runs and fast crawls send new traffic, and the policy may forbid that traffic.

## Lesson 4: Mapping the application: entry points, roles and workflows

Before you test anything, you need a map. The map shows every place where the application accepts input (an entry point), who can reach it, and what it does. WSTG makes mapping its own test, WSTG-INFO-06 (Identify Application Entry Points): "Enumerating the application and its attack surface is a key precursor before any thorough testing can be undertaken."

Tiny example. When you click through a shop, you see a product page, a cart and a checkout. The proxy history shows more: `GET /api/orders/1043`, `PUT /api/users/88/email`, and a JavaScript file that mentions `/api/admin/refunds`. You build the map from what the browser sends, not from what the page shows.

Record these items for each entry point, as WSTG-INFO-06 and INFO-07 (Map Execution Paths) describe:

- **Method and path**. Replace ids with a placeholder, so `/orders/1043` and `/orders/1044` count as one endpoint.
- **Every parameter**: query string, body, cookies and headers. WSTG asks testers to note GET versus POST and to make "special note of any hidden" form fields.
- **Which role saw it**: anonymous, normal user, admin, other tenant.
- **Whether it changes state** (creates, updates, deletes, pays) and **whether it carries an object id**. An object id makes the endpoint an access-control candidate.
- **Where input comes back**: reflected in a page, stored and shown to others, or used to fetch something. The last case is a candidate for SSRF (server-side request forgery).

```
import re
from urllib.parse import urlsplit, parse_qsl

history = [  # (method, url, body) exported from the proxy's HTTP history
    ("GET",  "https://shop.example/api/orders/1043?expand=items", ""),
    ("GET",  "https://shop.example/api/orders/1044", ""),
    ("POST", "https://shop.example/api/cart", "sku=A7&qty=1"),
    ("GET",  "https://cdn.example.net/app.js", ""),
    ("PUT",  "https://shop.example/api/users/88/email", "email=a%40b.example"),
]

def template(path):
    return re.sub(r"/\d+(?=/|$)", "/{id}", path)   # 1043 and 1044 are one endpoint

surface = {}
for method, url, body in history:
    u = urlsplit(url)
    if u.hostname != "shop.example":                 # stay in scope
        continue
    key = (method, template(u.path))
    params = {k for k, _ in parse_qsl(u.query)} | {k for k, _ in parse_qsl(body)}
    surface.setdefault(key, set()).update(params)

for (method, path), params in sorted(surface.items()):
    print(f"{method:4} {path:26} {sorted(params)}")

# Output:
# GET  /api/orders/{id}           ['expand']
# POST /api/cart                  ['qty', 'sku']
# PUT  /api/users/{id}/email      ['email']
```
*A script turns a proxy history export into an attack-surface table. Real output.*

**Animation: From proxy history to an attack-surface table**
1. Five requests recorded while browsing as one user, including one to a CDN that is not in scope.
2. Numeric path segments become {id}, so two order requests collapse into one endpoint to test.
3. The CDN request is skipped: only the in-scope host goes on the map.
4. Parameter names from query and body are merged per endpoint. The values do not matter yet; the names are what you will test.
5. Three endpoints. Two carry an object id: those are the first access-control tests (lesson 9).

**Look beyond the clicks.** Much of the attack surface of an application never appears in its interface:

- **JavaScript bundles** often contain every API route that the front end might call. These routes include admin routes for features your role cannot see.
- **API descriptions**: an OpenAPI document (a machine-readable list of REST endpoints and parameters) or GraphQL introspection. The prerequisite API course covered GraphQL introspection as a risk.
- **Mobile apps and old versions** that call older, less protected endpoints.
- **WSTG-INFO-10 (Map Application Architecture)**: which servers, proxies, CDNs and third-party services sit behind the page. A third-party service is often out of scope, even when it sits on the domain of the target.

**Roles and workflows.** Register at least two accounts for each role that you can get. Then complete every multi-step flow while the proxy records: sign-up, password reset, checkout, refund, invite a teammate. Business logic tests are impossible if you do not know the intended order of steps. WSTG chapter 4.10 holds these tests, such as "Testing for the Circumvention of Work Flows". Note where the state of each step lives: in the server session, or in a parameter that the client sends back.

**Defender view.** Your organisation should already have this same table as an API inventory. The prerequisite API course listed improper inventory management in the OWASP API Top 10. Testers may find an endpoint in a JavaScript file that is missing from your inventory. That missing endpoint is a finding in itself.

In logs, mapping shows as one session that touches an unusually broad set of endpoints in a short time. The set includes endpoints that the role of the session never uses.

> **key:** Test the requests, not the pages. Every entry point gets a row: method, path template, parameters, roles, state change and object ids. That table drives everything that follows.

**Quiz:** Why does the script replace numeric path segments with {id}?
A. To hide customer data from the report
B. Because ids are not sent to the server
C. Because WSTG forbids testing numeric parameters
D. So that many requests to the same endpoint count once, while marking it as carrying an object id

*Answer:* D. So that many requests to the same endpoint count once, while marking it as carrying an object id. Ids change from request to request, but the code path stays the same. When you collapse the ids, you get a true count of endpoints. The {id} placeholder also flags each endpoint as a candidate for object-level authorization tests.

**Quiz:** A JavaScript bundle references /api/admin/refunds. Your normal test account never sees this route in the interface. What is the right next step?
A. Ignore it; hidden features are out of scope
B. Add it to the map and test whether a normal account can reach it, within the policy
C. Report it immediately as a vulnerability
D. Brute force admin credentials to reach it

*Answer:* B. Add it to the map and test whether a normal account can reach it, within the policy. A route in client code is an entry point. A function-level authorization test (WSTG-ATHZ-02) checks whether a normal user can call the route. The existence of the route alone is not a vulnerability. Guessing admin passwords is outside any reasonable policy.

## Lesson 5: Recon at bounty scale: wildcards, subdomains and live hosts

A pentest scope is usually a short list. A bounty scope often contains a wildcard such as `*.shop.example`. The wildcard covers every subdomain, including ones the company has forgotten. Recon at that scale is a pipeline. Its first stage is to decide what the policy lets you touch.

Tiny example. A wildcard gives 400 candidate names from public sources. Most of the names no longer resolve. Some point at a third-party service that the policy excludes. Perhaps a dozen are live, in scope and interesting. The skill is to get from 400 to 12 quickly, quietly and inside the rules.

The pipeline builds on the passive recon of the pentest course:

1. **Collect names passively.** Use Certificate Transparency (CT) logs (public logs of issued TLS certificates), passive DNS datasets and search engines. ProjectDiscovery is a company that publishes open-source recon tools. Its tool **subfinder** "discovers valid subdomains for websites by using passive online sources". **Amass**, an OWASP project, does "in-depth DNS enumeration and network mapping". Amass works passively and, on request, actively.
2. **Filter against scope** before any packet reaches a host (code below).
3. **Probe for live web servers.** **httpx** is ProjectDiscovery's "fast and multi-purpose HTTP toolkit". Kali Linux, a Linux distribution for security testing, packages it as httpx-toolkit. httpx requests each name and records status, title and technology.
4. **Fingerprint and screenshot** the live hosts. Sort them into login pages, admin panels, default pages and staging sites.
5. **Queue the hosts for manual testing**, most interesting first.

**Animation: A recon pipeline for one wildcard (illustrative counts)**
1. One wildcard from the policy is the only seed. Everything else must be traced back to it.
2. Passive sources (CT logs, passive DNS) return candidate names without touching the target. Counts here are illustrative.
3. The scope filter runs next. Excluded hosts and names outside the wildcard are dropped before any probe.
4. Only in-scope names are probed, at a rate the policy allows. Many no longer resolve or serve anything.
5. Fingerprints and screenshots pick the hosts worth a person's time: a staging site, an old admin panel, an unusual API.

```
from fnmatch import fnmatch

IN_SCOPE = ["*.shop.example", "api.example.com"]
OUT_OF_SCOPE = ["status.shop.example", "*.cdn.shop.example"]

def scope(host):
    host = host.lower().rstrip(".")
    if any(fnmatch(host, p) for p in OUT_OF_SCOPE):
        return "out of scope"
    if any(fnmatch(host, p) for p in IN_SCOPE):
        return "in scope"
    return "not listed"

for h in ["admin.shop.example", "shop.example", "img.cdn.shop.example",
          "status.shop.example", "shop.example.evil.test", "API.example.com"]:
    print(f"{h:24} {scope(h)}")

# Output:
# admin.shop.example       in scope
# shop.example             not listed
# img.cdn.shop.example     out of scope
# status.shop.example      out of scope
# shop.example.evil.test   not listed
# API.example.com          in scope
```
*A hostname scope filter. The filter checks exclusions first. It lower-cases each name and removes the trailing dot. Real output.*

The output shows three details:

- `*.shop.example` does **not** match `shop.example` itself. People call the bare domain the apex. Whether the apex is in scope is a separate line in the policy. Never assume.
- `shop.example.evil.test` only contains the target's name. A filter written as "contains shop.example" would let it through.
- The exclusion list wins. `status.shop.example` matches the wildcard, but the policy removes it from scope. The usual reason is that a vendor runs it. For example, GitLab's policy says its subdomains "running third party services are strictly out of scope".

**Scale changes the rules of politeness.** httpx and the template scanner nuclei both have a default rate limit of 150 requests per second. That rate is far more than many programmes accept. Set their rate-limit options (`-rl`) to what the policy allows, or ask. Treat scanner output as leads. GitLab states that "sending reports from automated tools without verifying them will immediately disqualify the report".

**Subdomain takeover** is the classic finding at recon scale. It is the dangling-record problem from the pentest course (WSTG-CONF-10). The proof must be harmless. GitLab asks for a simple page that contains only your handle, at a hard-to-guess path. The page must contain nothing that could fool real users.

**Defender view.** This pipeline is attack surface management. The pentest course taught it as the defender's mirror of recon. Use the pipeline like this:

- Run it on your own domains first.
- Monitor CT logs for names you did not issue.
- Delete records that point at services you no longer use.
- Expect someone to find every name you publish.

> **warn:** Recon results are candidates, not permission. You might find a name in a CT log, a JavaScript file or a scanner's output. Test that name only if the policy's scope covers it. Never test it if the policy excludes it.

**Quiz:** A policy lists `*.shop.example` in scope. Your recon finds `shop.example` (the bare domain). What should you do?
A. Check whether the policy lists the apex separately, and ask the programme if it is unclear
B. Test it; the wildcard surely includes it
C. Test it only with automated tools
D. Report it as out of scope

*Answer:* A. Check whether the policy lists the apex separately, and ask the programme if it is unclear. A wildcard covers subdomains. The apex is a different name. Many policies list the apex explicitly, and some do not. When the written scope is unclear, ask before you test.

**Quiz:** Why does the scope filter check exclusions before the wildcard?
A. Exclusions are shorter strings
B. Because an excluded host also matches the wildcard, and exclusion must win
C. fnmatch cannot match wildcards otherwise
D. To make the scan faster

*Answer:* B. Because an excluded host also matches the wildcard, and exclusion must win. Excluded hosts usually sit inside the wildcard, for example a vendor-run status page under the same domain. If the filter checked the wildcard first, it would mark those hosts in scope. The most specific rule, the exclusion, must win.

## Lesson 6: Beyond port 443: what FTP, SMB, SNMP, LDAP and SMTP give away

Scans of a network scope, or of the addresses behind a wildcard, rarely find only web servers. File shares, management agents, directories and mail servers answer too. Several of them tell an unauthenticated stranger far more than intended. Most bounty programmes list only web assets, so check the policy before you touch these services. In a pentest with a network scope, they are core work.

Tiny example. A scan shows port 21 open. You ask one harmless question: "may I log in as anonymous?" The server answers "yes". The directory listing shows a folder that anyone can write to. The finding needed no exploit.

**NSE** (Nmap Scripting Engine) lets Nmap run small scripts against each service it finds. The scripts use the Lua programming language. Nmap tags every script with categories, and the categories are your safety control:

- **safe**: scripts "which weren't designed to crash services, use large amounts of network bandwidth or other resources, or exploit security holes". Nmap still warns that it cannot guarantee they never cause adverse reactions.
- **intrusive**: scripts whose risks "are too high that they will crash the target system, use up significant resources ... or otherwise be perceived as malicious". Nmap's own example is `snmp-brute`, which guesses SNMP passwords.
- **default**: the set that `-sC` or `-A` runs.

Nmap accepts Boolean expressions. So `--script "safe and not intrusive"` limits a run to the gentle scripts.

```
CATEGORIES = {   # from each script's page on nmap.org/nsedoc
    "ftp-anon":           {"default", "auth", "safe"},
    "smb2-security-mode": {"safe", "discovery", "default"},
    "smb-enum-shares":    {"discovery", "intrusive"},
    "snmp-sysdescr":      {"default", "discovery", "safe"},
    "ldap-rootdse":       {"discovery", "safe"},
    "smtp-commands":      {"default", "discovery", "safe"},
    "smtp-enum-users":    {"auth", "external", "intrusive"},
}
# the same rule Nmap applies to: --script "safe and not intrusive"
run_now = sorted(s for s, c in CATEGORIES.items()
                 if "safe" in c and "intrusive" not in c)
ask_first = sorted(set(CATEGORIES) - set(run_now))
print("run within scope:", ", ".join(run_now))
print("needs written approval:", ", ".join(ask_first))

# Output:
# run within scope: ftp-anon, ldap-rootdse, smb2-security-mode, smtp-commands, snmp-sysdescr
# needs written approval: smb-enum-shares, smtp-enum-users
```
*We sort enumeration scripts by their published NSE categories before we run anything. Real output.*

Each service below tells an unauthenticated client something. Each entry also gives the fix:

- **FTP** (File Transfer Protocol, port 21). `ftp-anon` checks for anonymous login and "highlights writeable files". Fix: disable anonymous access. If anonymous access must exist, make it read-only and keep it outside anything sensitive.
- **SMB** (Server Message Block, port 445, Windows file sharing). `smb2-security-mode` reads whether the server requires message signing. Microsoft says signing "prevents relay attacks". A server with signing "enabled but not required" leaves the server open to relay attacks. Older or loosened servers also allow anonymous listing of account and share names (a "null session"). Fix: require signing, and enable the policy "Network access: Do not allow anonymous enumeration of SAM accounts and shares".

- **SNMP** (Simple Network Management Protocol, UDP 161, for monitoring devices). In versions 1 and 2c, the password is a **community string** that travels in clear text. The default is often `public`. Fix: use SNMPv3 with authentication and encryption, or disable SNMP. Allow SNMP only from management hosts.
- **LDAP** (Lightweight Directory Access Protocol, port 389). RFC 4512 requires a server to publish information about itself in the **root DSE**. DSE means DSA-specific entry, and a DSA is a directory system agent: the server. `ldap-rootdse` reads the root DSE, for example domain names and supported versions. RFC 4513 also defines an **anonymous bind** (empty name and password). Fix: allow anonymous binds no further than the root DSE.

- **SMTP** (Simple Mail Transfer Protocol, port 25). The commands **VRFY** (verify) and **EXPN** (expand) can confirm user names and list mailing list members. RFC 5321 says sites "may want to disable either or both of VRFY or EXPN for security reasons". `smtp-commands` shows whether the server offers them. `smtp-enum-users` goes further and guesses names, which is why Nmap tags it intrusive.

```
# Example output from the script pages on nmap.org/nsedoc
PORT   STATE SERVICE
21/tcp open  ftp
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| drwxr-srwt   2 1170  924  2048 Jul 19 18:48 incoming [NSE: writeable]
|_drwxr-sr-x   2 1170  924  1024 Aug  5  2004 pub

| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled but not required

| snmp-sysdescr: HP ETHERNET MULTI-ENVIRONMENT,ROM A.25.80,JETDIRECT,...
|_  System uptime: 28 days, 17:18:59 (248153900 timeticks)

| ldap-rootdse:
|       namingContexts: DC=cqure,DC=net
|       defaultNamingContext: DC=cqure,DC=net

25/tcp open smtp
| smtp-commands: ... VRFY ...
|_ This server supports the following commands: HELO EHLO STARTTLS RCPT DATA RSET MAIL QUIT HELP AUTH TURN ETRN BDAT VRFY
```
*What the safe scripts report, quoted from Nmap's own documentation pages (not a live scan). Each line is a finding with a configuration fix.*

**Animation: Unauthenticated questions, and what each service answers**
1. SMB: a negotiate request is enough to read the security mode. Signing enabled but not required means a relayed session would be accepted.
2. SNMP v2c: the community string travels in clear text. If the device still uses the default, it answers with its description and uptime.
3. LDAP: the root DSE is readable by design and names the directory's domain. Anything beyond it should demand a real bind.
4. SMTP: EHLO lists the commands on offer. VRFY in the list means the server may confirm user names.
5. Hardened: SNMPv3 rejects the unauthenticated request, and VRFY is disabled: RFC 5321 says the server must then answer 252, which neither confirms nor denies the name.

**Case: APT28 and SNMP on Cisco routers.** Four agencies published a joint advisory, AA23-108, on 18 April 2023. They were the UK NCSC (National Cyber Security Centre), the US NSA, CISA (Cybersecurity and Infrastructure Security Agency) and the FBI.

The advisory describes how APT28 accessed Cisco routers worldwide in 2021, including about 250 Ukrainian victims. APT means advanced persistent threat: a long-running, well-resourced intrusion group. The agencies attribute APT28 to the GRU (Russia's General Staff Main Intelligence Directorate).

The advisory says: "Weak SNMP community strings, including the default 'public', allowed APT28 to gain access to router information." The routers accepted SNMP v2, which "doesn't support encryption". On some devices, APT28 then exploited CVE-2017-6742 to install the Jaguar Tooth malware. CVE-2017-6742 is an SNMP flaw that Cisco announced and patched on 29 June 2017. Cisco's advisory had offered workarounds, such as limiting SNMP to trusted hosts.

**Defender view.** On Windows, anonymous SMB access appears as event 4624 (successful logon). The event shows account ANONYMOUS LOGON in domain NT AUTHORITY, with logon type 3 (network). SNMP agents can send authentication-failure traps for wrong community strings. Mail servers log VRFY and EXPN commands.

Disabling VRFY and EXPN is not the whole fix. `smtp-enum-users` can also guess names with RCPT TO, and every server must answer RCPT TO. So rate-limit recipient attempts, and alert on many rejected recipients from one client. Your own regular scans with the same safe scripts are the cheapest detection of all.

> **key:** Enumeration means asking questions that a stranger should not get answers to. Use safe scripts. Get written approval for intrusive ones. Pair every answer with its configuration fix: anonymous off, signing required, SNMPv3, VRFY disabled.

**Quiz:** Why is `smtp-enum-users` tagged intrusive while `smtp-commands` is tagged safe?
A. smtp-enum-users uses a different port
B. smtp-commands needs a password
C. smtp-enum-users sends many guesses for user names, while smtp-commands only asks the server what it supports
D. Intrusive scripts are newer

*Answer:* C. smtp-enum-users sends many guesses for user names, while smtp-commands only asks the server what it supports. smtp-commands sends EHLO and HELP, which is normal client behaviour. smtp-enum-users sends VRFY, EXPN or RCPT for a list of names. That traffic creates load and looks like an attack, so Nmap tags the script intrusive.

**Quiz:** APT28 used the community string 'public' over SNMP v2 to read router information. Which single change would have blocked that step?
A. Changing the router's hostname
B. Enabling HTTPS on the router's web interface
C. Disabling ICMP replies
D. Moving to SNMPv3 with authentication, or allowing SNMP only from management hosts

*Answer:* D. Moving to SNMPv3 with authentication, or allowing SNMP only from management hosts. The step relied on a default, clear-text community string that the attacker could reach. SNMPv3 requires real authentication. An access list limits who can ask at all. Cisco's own workaround was to limit SNMP to trusted hosts.

## Lesson 7: Testing authentication: enumeration, lockout, reset and skipped steps

The prerequisite courses showed how attackers attack authentication: guessing, stuffing, phishing and weak resets. Testing authentication is a different task. You run a fixed set of checks against every login-related feature. You use only accounts you control, and you record evidence for each check.

Tiny example. You submit a wrong password for your own test account. The answer is "Wrong password for this account". Then you submit an address you invented. The answer is "No account uses that email address". The two different answers mean that the login form tells anyone which emails are registered.

These WSTG tests cover the login surface:

- **WSTG-IDNT-04, account enumeration.** Does the application answer differently for existing and non-existing users? Look at the message, status code, response length, a redirect or timing.
- **WSTG-ATHN-03, lockout.** WSTG notes "you will need access to an account that you are willing or can afford to lock". That account is always your own test account, never a real user's.
- **WSTG-ATHN-09, password change and reset.** Can one user reset another user's password? Can someone subvert the process? Is the process open to CSRF (cross-site request forgery)? Are reset links or passwords random, and does the application send them only to the registered address? Do reset tokens expire and work only once?

- **WSTG-ATHN-04, bypassing the authentication schema.** Can you skip the login page and call an internal page directly? Can you tamper with a parameter so that the application believes you are authenticated? A common modern form: you request the page after the MFA (multi-factor authentication) step without completing that step.
- **WSTG-ATHN-02 and ATHN-01**: default credentials, and credentials sent only over encrypted channels.

```
import hashlib

def fingerprint(status, body):
    digest = hashlib.sha256(body.encode()).hexdigest()[:8]
    return (status, len(body), digest)

def compare(name, a, b):
    same = fingerprint(*a) == fingerprint(*b)
    print(f"{name}: {'same' if same else 'DIFFERENT'}",
          fingerprint(*a), fingerprint(*b))

# your own test account (exists) vs a made-up address (does not)
before = ((200, "Wrong password for this account."),
          (200, "No account uses that email address."))
after = ((200, "Email or password is incorrect."),
         (200, "Email or password is incorrect."))

compare("before fix", *before)
compare("after fix ", *after)

# Output:
# before fix: DIFFERENT (200, 32, '537d1c8f') (200, 35, '345412f4')
# after fix : same (200, 31, '58b48355') (200, 31, '58b48355')
```
*This code compares two responses by status, length and a hash of the body. Burp Comparer does the same job. Real output.*

**Animation: Is the difference visible to a stranger?**
1. A fingerprint of a response: status code, body length and a short hash of the body. Any one differing is enough to tell the cases apart.
2. Before the fix: your own account with a wrong password, and an invented address. Same status 200, but 32 versus 35 bytes and different text.
3. After the fix: one message for both cases. Identical fingerprints, so the message no longer leaks. Timing still has to be checked separately.

```
import hashlib, hmac, os

def kdf(password, salt):
    return hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)

SALT = os.urandom(16)
USERS = {"ana@shop.example": (SALT, kdf("correct horse", SALT))}
DUMMY = (os.urandom(16), kdf("unused", SALT))   # for unknown users

def login_vulnerable(email, password):
    if email not in USERS:
        return "No account uses that email address."      # reveals existence
    salt, stored = USERS[email]
    if not hmac.compare_digest(kdf(password, salt), stored):
        return "Wrong password for this account."
    return "ok"

def login_fixed(email, password):
    salt, stored = USERS.get(email, DUMMY)   # same slow work either way
    good = hmac.compare_digest(kdf(password, salt), stored)
    if email in USERS and good:
        return "ok"
    return "Email or password is incorrect."  # one message for both cases

print(login_vulnerable("nobody@shop.example", "x"))
print(login_fixed("nobody@shop.example", "x"))
print(login_fixed("ana@shop.example", "correct horse"))

# Output:
# No account uses that email address.
# Email or password is incorrect.
# ok
```
*A vulnerable login and a fixed login. The fix gives one message. It also does the same slow scrypt work for unknown users. So neither the text nor the time reveals which emails exist. Real output.*

The fix works for two reasons. First, the message is identical for both failures. Second, `login_fixed` always runs the deliberately slow key derivation (scrypt, from the prerequisite crypto course). When the user does not exist, the function uses a dummy record. Without that dummy work, an unknown email would return faster than a known one. Timing would then leak what the message no longer does.

Registration and password reset forms need the same treatment ("if that address has an account, we have sent an email").

**Bounty reality.** Programmes differ on enumeration. GitLab's policy lists "a response validating that a specific email address is registered" as not accepted unless the reporter shows additional impact. In a pentest, enumeration is a normal finding, usually low. Test it either way. Report it where the rules count it.

**Defender view.**

- **Prevent:** use uniform messages and timing. Set rate limits per account and per source. Make MFA impossible to skip: every post-login page checks the session's authentication state, not the page order.
- **Detect:** watch for many failed logins across many accounts from one source (spraying) and many attempts on one account (guessing). Also watch for bursts of reset requests, and for requests to post-MFA pages from sessions that never completed MFA.
- **Respond:** lock or step up the targeted accounts, and invalidate sessions. Check whether any attempt succeeded.

> **warn:** Lockout and reset tests act on accounts. Run them only on accounts you created. A lockout test against a real user's account is a denial of service against that person.

**Quiz:** Two failed logins return the same message and status. The response for an existing account takes 120 ms, and for an unknown one 3 ms. What does this show?
A. Nothing, since the messages match
B. The server is overloaded
C. Timing reveals which accounts exist, probably because the slow password hash runs only for known users
D. The account is locked

*Answer:* C. Timing reveals which accounts exist, probably because the slow password hash runs only for known users. A consistent timing gap is an enumeration channel. The usual cause is that only known users go through the slow password hash. The fix is to do equivalent work for unknown users, as login_fixed does.

**Quiz:** After you enter a password, an app redirects to /mfa. You request /account directly instead and get your account page. Which WSTG test covers this?
A. WSTG-ATHN-04 bypassing the authentication schema
B. WSTG-ATHN-03 lockout
C. WSTG-SESS-02 cookie attributes
D. WSTG-IDNT-04 account enumeration

*Answer:* A. WSTG-ATHN-04 bypassing the authentication schema. WSTG-ATHN-04 describes this forced-browsing case: you skip a step by calling a later page directly. The fix is a server-side check of authentication state on every protected page.

## Lesson 8: Testing sessions: tokens, cookie flags, fixation and logout

After login, the session token *is* the user. Session tests ask four things. Is the token unpredictable? Is it protected in the browser? Does the application replace it at login? Is it dead after logout?

Tiny example. You log in to your test account and copy the session cookie. You click *Log out*. Then you resend an old request with that cookie from the proxy. If the account page comes back, logging out only cleared the browser, not the server.

The WSTG session tests, in the order a tester usually runs them:

- **WSTG-SESS-01, session management schema.** Are tokens long and random? Burp **Sequencer** collects many tokens and runs randomness tests on them. PortSwigger lists session tokens, anti-CSRF tokens and password reset tokens as its targets.
- **WSTG-SESS-02, cookie attributes**: Secure, HttpOnly, SameSite, Domain, Path and the `__Host-` and `__Secure-` prefixes. The web security model course taught all of them.
- **WSTG-SESS-03, session fixation.** WSTG says that "preserving the same value of the session cookies before and after authentication" enables fixation. The fix is "refreshing the session cookies after the authentication process".
- **WSTG-SESS-05, CSRF.**
- **WSTG-SESS-06, logout.** Logout requires "proper invalidation of server-side session state".
- **WSTG-SESS-07, timeout.**

```
from http.cookies import SimpleCookie

def audit(set_cookie):
    c = SimpleCookie()
    c.load(set_cookie)
    for name, m in c.items():
        issues = []
        if not m["secure"]:
            issues.append("no Secure")
        if not m["httponly"]:
            issues.append("no HttpOnly")
        if m["samesite"].lower() not in ("lax", "strict"):
            issues.append("SameSite not Lax/Strict")
        if name.startswith("__Host-") and (m["domain"] or m["path"] != "/"):
            issues.append("__Host- needs Path=/ and no Domain")
        print(f"{name:12} {', '.join(issues) or 'ok'}")

audit("sid=8f3a; Path=/")
audit("__Host-sid=c71e; Path=/; Secure; HttpOnly; SameSite=Lax")

# Output:
# sid          no Secure, no HttpOnly, SameSite not Lax/Strict
# __Host-sid   ok
```
*We audit Set-Cookie headers copied from the proxy history. Real output.*

**Animation: The logout replay test (WSTG-SESS-06)**
1. Before logging in, note the session cookie the site already set (S0). This is the starting point for the fixation check.
2. Log in with your own test account. A correct application issues a new value (S1). If it still used S0, that is session fixation (SESS-03).
3. Use the session normally and keep one authenticated request in Repeater for later.
4. Log out. The browser forgets S1. The question is whether the server forgot it too.
5. Replay the saved request with S1. A 200 means the server never invalidated the session: anyone who copied S1 earlier keeps access.
6. On a fixed server the same replay is refused, because logout destroyed the server-side session record.

**Predict:** Your session cookie value is identical before and after you log in to your test account. What does this suggest, and what do you check next?

*Answer:* It suggests **session fixation** (WSTG-SESS-03). The app upgrades an existing anonymous session to an authenticated one instead of issuing a new identifier. Suppose an attacker can plant a known session value in a victim's browser before login. After login, the attacker shares the victim's session.

Next, check if someone can set a cookie value from outside:

- a subdomain that can write cookies for the parent domain
- a URL parameter that sets the session
- plain HTTP that a network attacker could modify

WSTG notes two controls that close those routes. One is HSTS (HTTP Strict Transport Security, which makes the browser use only HTTPS for a site). The other is the `__Host-` prefix.

**Tokens that are not cookies.** Many APIs use bearer JWTs (JSON Web Tokens). The prerequisite API course showed that a self-contained JWT stays valid until it expires, unless the server keeps a revocation list. So "logout" may only delete the browser's copy. Test JWTs the same way: replay the token after logout, and note how long it keeps working.

Long lifetimes with no revocation are a finding. How serious the finding is depends on what the token can do.

**Bounty reality.** Several programmes exclude cookie-flag findings when they stand alone. GitLab lists "missing Security Headers (eg. HSTS, CSP) and Missing Secure Flags on Cookies" as out of scope. In a pentest report, cookie-flag findings belong as low-severity hardening items. In a bounty, they matter as one link of a chain (lesson 12).

**Defender view.** Keep sessions server-side, or keep a server-side revocation list for tokens. Regenerate the identifier at login and at every privilege change. On logout, delete the server record and expire the cookie. Here are the two fixes in code (Python):

```
def login(old_sid, user):
    SESSIONS.pop(old_sid, None)          # forget the pre-login id
    sid = secrets.token_urlsafe(32)      # fresh random id (SESS-03)
    SESSIONS[sid] = user
    return sid

def logout(sid):
    SESSIONS.pop(sid, None)              # the server forgets it (SESS-06)
```

For detection, log session creation and destruction with the hash of the session id. Two cases are worth an alert:

- a request that uses a session that was destroyed
- one session id used from two very different networks at once

> **key:** Ask four session questions. Is the token random? Is it protected in the browser? Does the application replace it at login? Does the server forget it at logout? Each question has a WSTG ID and a replay that you can run with your own account.

**Quiz:** Which result of the logout replay test shows that the server did not invalidate the session?
A. The browser shows the login page after logout
B. The logout request returns 302
C. The session cookie has the HttpOnly flag
D. The old session cookie, replayed after logout, still returns the account page

*Answer:* D. The old session cookie, replayed after logout, still returns the account page. The browser's view after logout proves nothing. Only the server's response to the old token proves something. A 200 for the replayed token means that the server-side session survived logout.

**Quiz:** An application uses stateless JWTs with a 30-day lifetime and no revocation. A user clicks 'log out' on a shared computer. What is the risk?
A. None, because the browser deleted the token
B. Anyone who copied the token earlier can use it for up to 30 days
C. The token becomes invalid immediately
D. Only the refresh token is affected

*Answer:* B. Anyone who copied the token earlier can use it for up to 30 days. Without server-side revocation, a self-contained token stays valid until it expires. Deleting the browser copy does not help if someone already took a copy.

## Lesson 9: Testing authorization at scale: two accounts and a replay matrix

The access-control course built an authorization matrix from the developer's side. The developer lists roles and endpoints, writes the expected answer in every cell and lets a test loop check them. A tester does the same from outside, without the source code. The tester records every request as one identity. Then the tester replays each request as every other identity and compares the answers.

Here is a tiny example. With your first test account, you open your own document, `GET /docs/1001`. You also delete a draft, `DELETE /docs/1001`. Then you replay both requests with the session of your second account. The read gives 404, but the delete gives 200. The app protected the read but not the delete.

WSTG frames the questions in WSTG-ATHZ-02 (Bypassing Authorization Schema). For every role and every request, ask these questions:

- Can someone reach the request without authentication?
- Can someone reach the request after logout?
- Can a user with a different role reach the request?
- Can a non-admin use administrative functions?

WSTG-ATHZ-04 covers IDOR (insecure direct object reference: the app returns an object by its id and does not check that you may access it). It adds practical advice: "The best way to test for direct object references would be by having at least two (often more) users to cover different owned objects and functions."

A manual replay of hundreds of requests is slow, so both proxies automate the replay:

- **Autorize**, a Burp extension, "monitors traffic from a high-privileged user, automatically replays those requests with low-privileged or unauthenticated credentials, and analyzes responses".
- ZAP's **Access Control Testing** add-on lets you mark each part of the site as allowed, denied or unknown for each user. Then the add-on requests everything as each user. It reports where the real answers disagree with your rules.

```
DOCS = {1001: "ana", 1002: "ben"}            # document id: owner
ADMINS = {"root"}

def app(user, method, path):                 # toy app with one missing check
    if user is None:
        return 401
    if path == "/admin/users":
        return 200 if user in ADMINS else 403
    doc = int(path.rsplit("/", 1)[1])
    if doc not in DOCS:
        return 404
    if method == "GET" and DOCS[doc] != user and user not in ADMINS:
        return 404
    return 200                                # BUG: DELETE skips the owner check

# requests captured while browsing as ana (owner) and root (admin)
captured = [("ana", "GET", "/docs/1001"), ("ana", "DELETE", "/docs/1001"),
            ("root", "GET", "/admin/users")]

for owner, method, path in captured:
    row = {who: app(who, method, path) for who in (owner, "ben", None)}
    flag = "  ** ben got 200" if row["ben"] == 200 else ""
    print(f"{method:6} {path:13} {owner}={row[owner]} ben={row['ben']} "
          f"anon={row[None]}{flag}")

# Output:
# GET    /docs/1001    ana=200 ben=404 anon=401
# DELETE /docs/1001    ana=200 ben=200 anon=401  ** ben got 200
# GET    /admin/users  root=200 ben=403 anon=401
```
*The replay idea in a small model. We capture requests as the owner or the admin. Then we replay them as a second user and with no session. Real output.*

**Animation: Replaying captured requests as other identities (1 = allowed)**
1. Expected results, written before replaying: only the owner (or admin) gets each request. Every other cell should be 0.
2. Replaying, first the rows that match: the GET is refused for ben (404) and anonymous (401), and the admin page is refused too (403, 401). The DELETE row is checked next.
3. The DELETE replayed with ben's session returns 200. One cell differs from the expectation: that is the finding, a missing owner check on one method.

```
DOCS = {1001: "ana", 1002: "ben"}
ADMINS = {"root"}

def can_access(user, doc):                    # one check, every method
    return DOCS[doc] == user or user in ADMINS

def app(user, method, path):
    if user is None:
        return 401
    if path == "/admin/users":
        return 200 if user in ADMINS else 403
    doc = int(path.rsplit("/", 1)[1])
    if doc not in DOCS or not can_access(user, doc):
        return 404                            # same answer as "does not exist"
    return 200

for method in ("GET", "DELETE"):
    print(method, "ana", app("ana", method, "/docs/1001"),
          "ben", app("ben", method, "/docs/1001"))

# Output:
# GET ana 200 ben 404
# DELETE ana 200 ben 404
```
*The fix: every method uses one ownership check. The app also gives the same 404 whether the document exists or not. Real output.*

The fix works because of where the check sits. The bug was not a missing feature. The bug was a check written inside one branch (`method == "GET"`). The fix moves the check into `can_access` and calls `can_access` before any method runs. So a new method cannot forget the check.

The app also answers 404 for both "not yours" and "does not exist". So the replay cannot reveal which ids exist.

**Bounty rules for authorization tests.** Every identity in your matrix must be yours. Shopify says: "Only test against stores you created" and "do not attempt to gain access to, or interact with stores you didn't create". GitLab says: "Never test against projects, groups, accounts, or instances you do not own."

Shopify also says "IDOR eligibility will be evaluated considering the identifier predictability, the data accessed and overall impact". Bugcrowd's taxonomy agrees. An IDOR on iterable ids that exposes sensitive data rates far higher than an IDOR on random UUIDs or on non-sensitive data. UUIDs (universally unique identifiers) are 128-bit values that cannot be guessed when they are randomly generated.

**Defender view.** The signals from the access-control course apply directly:

- one session that requests many distinct object ids
- a high ratio of 403 and 404 answers
- ids requested in sequence
- admin paths requested by non-admins

Add one more signal for the bug in this lesson. Write an audit-log entry for every state-changing action, with both the actor and the owner of the object. Alert when the actor and the owner differ for a non-admin. A replay run by an authorized tester looks exactly like an enumeration attack. For this reason, the programme asks for test accounts on a known alias.

> **warn:** If a replay ever returns real data of another person, stop. Do not read more records to measure the scale. The disclose.io terms ask researchers to limit data access to the minimum needed for a proof of concept. The terms also ask researchers to stop testing and report immediately when they find user data.

**Quiz:** Your second test account can read the invoices of your first account when you change the id. What is the strongest evidence to include in the report?
A. The two requests and responses, using only your own two accounts, with ids and timestamps
B. The invoices of 10 other customers, to show the scale
C. A script that downloads all invoices
D. The number of customers on the platform

*Answer:* A. The two requests and responses, using only your own two accounts, with ids and timestamps. Your own two accounts prove the missing check completely. Data from other customers adds nothing to the proof. Access to that data also breaks the programme rules, and it may itself be a breach.

**Quiz:** In the toy app, why did GET /docs/1001 pass the replay while DELETE /docs/1001 failed?
A. DELETE requests are not logged
B. The ownership check was written only inside the GET branch
C. ben is an admin
D. 404 and 200 mean the same thing

*Answer:* B. The ownership check was written only inside the GET branch. The check `DOCS[doc] != user` ran only when the method was GET. Other methods reached `return 200` with no check. Method-specific checks are a classic source of partial authorization.

## Lesson 10: File inclusion: when a path parameter chooses the code that runs

Some pages pick a template or module by name from the request. For example, `index.php?page=about` loads `about.php`. Sometimes the name goes straight into the include statement of the language. Then the user chooses which file the server *runs*, not only which file it reads. This bug is **file inclusion**.

Here is a tiny example. Path traversal (from the server-side attacks course) uses `../` steps in a file name to leave the intended folder. On a download endpoint, path traversal lets someone read `config/db.php` as text. The same `../` trick against an include statement makes the server *execute* `config/db.php` in the middle of the page. The server can also execute any other PHP file it can reach.

WSTG covers two forms under Input Validation, in code injection (WSTG 4.7.11):

- **LFI** (local file inclusion): "including files, that are already locally present on the server, through the exploiting of vulnerable inclusion procedures". A typical cause is a page that "receives, as input, the path to the file that has to be included" without proper sanitising. Then dot-dot-slash sequences leave the intended folder.
- **RFI** (remote file inclusion): the input is a URL, and "the remote file is going to be included and any code contained in it is going to be run by the server".

WSTG notes that "most examples point to vulnerable PHP scripts". But the bug also appears in JSP (JavaServer Pages), ASP (Active Server Pages) and other technologies. The possible outcomes range from disclosure of a file to "code execution on the web server".

```
<?php
// VULNERABLE: the request chooses which file PHP runs
include 'pages/' . $_GET['page'] . '.php';

// FIXED: the request chooses a key; the server chooses the file
$pages = ['home' => 'home.php', 'about' => 'about.php'];
$key = $_GET['page'] ?? 'home';
if (!is_string($key) || !array_key_exists($key, $pages)) {
    http_response_code(404);
    exit;
}
include __DIR__ . '/pages/' . $pages[$key];
```
*A vulnerable and a fixed include in PHP. In the fix, user input never touches a path. The input is a short key, and a list that the developer wrote maps the key to a file.*

**Animation: Where does the include actually point?**
1. Pages live in one folder. The allowlist knows only two names.
2. A normal request: both versions resolve to about.php inside the pages folder.
3. One ../ step and the vulnerable version runs config/db.php, a file that was never meant to be a page. The fixed version has no such key: 404.
4. More steps reach outside the application entirely. If a file upload elsewhere can place a .php file in a known location, inclusion turns it into running code. The fixed version never builds a path from input.

**Why LFI so often becomes code execution.** Inclusion runs any PHP code that the file contains. On its own, a traversal to an existing file may only expose configuration. Now add any way to put content on disk. One example is an upload feature that stores files under predictable names (the upload lesson of the server-side course). Together, the traversal and the stored file make the include execute code that the attacker controls.

For this reason, the WSTG remedy is structural: "avoid passing user-submitted input to any filesystem/framework API". The other option is to keep "an allow list of files" and refer to each file by an identifier.

**RFI depends on configuration.** The PHP setting `allow_url_include` decides whether include can fetch URLs at all. The PHP manual lists its default as off (`"0"`) and marks it "deprecated as of PHP 7.4.0". So RFI today mostly means old or deliberately loosened configurations. RFI is also a good reason to check the PHP settings during a configuration review (WSTG-CONF-02).

**Testing safely.** The goal is to prove that the user controls the include, not to run code or read secrets. The classic WSTG proof shows the contents of a harmless, world-readable system file. In a bounty, follow the GitLab rule: "Always choose a non disruptive option to demonstrate the impact. If the only way to demonstrate an impact is a disruptive one then stop and report the issue".

Never chain to code execution on a production system to prove the point. Describe the chain and let the programme confirm it.

**Defender view.**

- **Prevent:** use key-to-file maps. Put no user input in include, require or template-path APIs. Keep `allow_url_include` off. Keep upload folders outside the web root, and never make them executable.
- **Detect:** watch for request parameters with `../`, encoded dots, `php://` or URLs in parameters named `page`, `file` or `template`. Watch error logs for PHP warnings about failed includes. Watch for new `.php` files in writable folders.
- **Respond:** treat confirmed LFI on a server with uploads as possible code execution. Check for web shells and unexpected processes.

> **key:** Path traversal reads a file. File inclusion runs the file. The fix for both uses the same idea: the user picks from a list that the server owns, never a path.

**Quiz:** A page uses `include 'views/' . $name . '.php'`. The tester can reach `views/../admin/helpers.php`. Why is this worse than a read of that file?
A. It is not worse; reading and including are equivalent
B. Include only works on files in the views folder
C. Include executes the file's PHP code inside the page, so any reachable PHP file, or uploaded content, runs
D. The .php suffix prevents any traversal

*Answer:* C. Include executes the file's PHP code inside the page, so any reachable PHP file, or uploaded content, runs. Inclusion executes code. Other PHP files that the tester reaches can trigger their side effects. With a way to plant a file, inclusion becomes arbitrary code execution. The appended suffix narrows which files match, but the suffix does not stop traversal.

**Quiz:** Which fix removes file inclusion rather than filtering it?
A. Deleting ../ from the input
B. Checking that the input does not start with http://
C. URL-decoding the input twice
D. Mapping a short key to a fixed list of files and rejecting anything else

*Answer:* D. Mapping a short key to a fixed list of files and rejecting anything else. Attackers bypass filters with nested sequences, encodings and other wrappers. With an allowlist of keys, user input never becomes part of a path. The allowlist is the remedy that WSTG recommends.

## Lesson 11: Blind SSRF, out-of-band checks and server-side browsers

The server-side attacks course taught SSRF (server-side request forgery: you make the server fetch a URL you choose) when the response comes back to you. Often the response does not come back. The server fetches your URL in the background, for a preview, a webhook, a PDF or a screenshot. You see nothing. Tests of those features need a different kind of evidence.

Here is a tiny example. A site turns your profile page into a PDF. You cannot see what the PDF generator fetched. But you can put a link to a server you control into the page. If that server receives a request from the network of the target, you have proof. The generator fetches what the page tells it to fetch.

WSTG-INPV-19 describes both problems. SSRF "may also manifest in a blind manner, because the application may not return anything immediately. Instead, the injected data may be used in other functionality such as PDF reports, invoice or order handling". For PDF generators, WSTG suggests a check. Do HTML elements and CSS that load resources make the server request internal services?

**OAST** (out-of-band application security testing) is the answer to "blind". Burp **Collaborator** is the OAST service of PortSwigger. Burp puts unique subdomains of the Collaborator domain into requests. PortSwigger explains: "when certain vulnerabilities occur, the target application may use the injected payload to interact with the Collaborator server". Burp then polls for DNS lookups or HTTP requests.

PortSwigger adds a caution that matters for reports: an external interaction "doesn't always indicate a vulnerability". A URL fetch may be the intended behaviour of the feature. The finding is what the fetch can reach, not the fact that the fetch happened.

**Why server-side browsers break URL validation.** A **headless browser** is a real browser engine running without a window. Screenshot and link-preview services use one. Headless browsers and many HTML-to-PDF converters do not fetch only one URL. They load the page and then its images, stylesheets, frames and scripts. They also follow redirects and run JavaScript that may navigate somewhere else.

The URL check of the application (the one from the server-side course) looks only at the address the user submitted. Every later request comes from inside the network of the target, and nothing checks it.

The simulation below shows the gap and the fix. The fix is an egress proxy (a proxy that all outbound traffic must pass through) that checks *every* connection the renderer makes, not only the first.

```
import ipaddress

INTERNAL = [ipaddress.ip_network(n) for n in
            ("10.0.0.0/8", "127.0.0.0/8", "169.254.0.0/16",
             "172.16.0.0/12", "192.168.0.0/16")]
DNS = {"store.example": "203.0.113.10",         # page the user submits
       "metadata.internal": "169.254.169.254"}  # cloud metadata service
NEXT = {"store.example": "metadata.internal"}   # the page's script navigates on

def internal(host):
    ip = ipaddress.ip_address(DNS[host])
    return any(ip in net for net in INTERNAL)   # real code: not ip.is_global

def render(host, egress_proxy):
    hops = [host]
    while hops[-1] in NEXT:                     # a real browser follows it
        hops.append(NEXT[hops[-1]])
    for h in hops:
        if egress_proxy and internal(h):
            return f"blocked at {h}"
    return "fetched " + " then ".join(hops)

submitted = "store.example"
print("app check on submitted URL:", "reject" if internal(submitted) else "allow")
print("no egress control:", render(submitted, egress_proxy=False))
print("with egress proxy:", render(submitted, egress_proxy=True))

# Output:
# app check on submitted URL: allow
# no egress control: fetched store.example then metadata.internal
# with egress proxy: blocked at metadata.internal
```
*A simplified model: a real renderer makes many requests per page. The point is where the check sits. Real output.*

**Case: Shopify Exchange, 2018 (HackerOne report 341876).** The researcher 0xacb reported the bug on 22 April 2018. Shopify Exchange showed a screenshot of a store when its owner created a listing. A browser on Shopify's servers rendered the researcher's own test store for that screenshot. A script on that page navigated the renderer to the Google Cloud metadata service.

Current Google documentation says metadata requests must carry the header `Metadata-Flavor: Google`. Google denies requests without the header. The report shows that an older version of the metadata API still answered without that header at the time.

The researcher read two items from the screenshot images: a service-account access token and the `kube-env` attribute. The `kube-env` attribute held the certificate and private key of the **kubelet**. The kubelet is the agent on each machine of a Kubernetes cluster that runs its containers. (Kubernetes schedules containers across machines.)

With those credentials, the researcher showed root access inside containers of that part of Shopify's infrastructure. The report notes that the researcher deliberately did not delete running pods. A pod is one or more containers run as a unit.

**Animation: Shopify Exchange 2018: how a screenshot became cluster access**
1. The feature: Exchange takes a screenshot of a seller's store, using a browser running on Shopify's servers. The researcher used a store they created.
2. The store page navigated the server-side browser to the cloud metadata service. Nothing checked where the browser went after loading the submitted page.
3. The metadata answers appeared in the screenshot image: an access token and the node's kube-env with Kubernetes credentials.
4. With the node credentials, the researcher reached the cluster and demonstrated root in containers in that infrastructure subset, then stopped and reported.
5. Shopify's fix, per its summary: within an hour the service was disabled; then a metadata concealment proxy and blocked access to internal IPs across all subsets.

**Outcome.** Shopify's published summary describes the response. Within an hour of the report, Shopify "disabled the vulnerable service". Then it fixed the bug "by deploying a metadata concealment proxy to disable access to metadata information". It also "disabled access to internal IPs on all infrastructure subsets".

Shopify awarded USD 25,000 and rated the bug as a Shopify Core RCE (remote code execution). The reason: some applications in that subset had access to core data. The report became public on 23 May 2018, with secrets blacked out.

**Defender view.**

- **Isolate renderers.** Run screenshot and PDF services in a network segment with no route to metadata, internal ranges or admin services. Send all their traffic through an egress proxy that checks every connection, as in the simulation.
- **Reduce what renderers do.** Disable JavaScript and remote resources when a PDF needs only your own HTML. Block frames and redirects where you can.
- **Harden metadata.** Use AWS IMDSv2 with a hop limit of 1 (server-side course) and the Google header requirement. Use workload identity features that hide node credentials from pods.
- **Detect.** Alert on any connection from renderer hosts to 169.254.169.254 or private ranges. Also alert on DNS lookups for unexpected external domains from those hosts.

> **warn:** OAST proof should stop at the interaction. A DNS lookup or HTTP request to your Collaborator domain proves the fetch. On a production target, access to internal services, metadata or credentials goes beyond proof. Most policies want you to stop and report at that point.

**Quiz:** A link-preview feature checks that submitted URLs resolve to public addresses. Then it renders them in headless Chrome. Why is that check not enough?
A. Headless Chrome ignores the URL
B. Public addresses cannot host web pages
C. The browser follows redirects and loads subresources and scripts, so later requests can reach internal addresses the check never saw
D. DNS cannot be checked from servers

*Answer:* C. The browser follows redirects and loads subresources and scripts, so later requests can reach internal addresses the check never saw. The check covers only the first request. A real browser makes many more requests, and the page chooses them. Only a control on every outbound connection covers them all, such as an egress proxy or network isolation.

**Quiz:** You submit a webhook URL. Then Burp Collaborator records an HTTP request from the servers of the target. What have you shown so far?
A. That the server fetches attacker-supplied URLs, which may be intended; impact depends on what else it can reach
B. A critical SSRF
C. Remote code execution
D. Nothing, since external requests are normal

*Answer:* A. That the server fetches attacker-supplied URLs, which may be intended; impact depends on what else it can reach. PortSwigger notes that an external interaction doesn't always indicate a vulnerability. For a webhook, the fetch is the feature. The finding needs impact: access to internal services, responses you can read, or a bypass of a restriction.

## Lesson 12: Chaining low findings into real impact

Many findings are harmless alone and serious together. Programmes rate each report by the impact it shows. A tester who shows how small pieces combine turns three ignored reports into one that gets a fast fix.

Here is a tiny example. An open redirect (a link on the real site that forwards anywhere) is usually low priority. OAuth is a standard for delegated access, and many sites use it for "log in with" buttons.An OAuth login that accepts any redirect path on that same site has a configuration weakness. Together, the two bugs let an attacker carry the authorization code from a victim's login to the attacker's server. The prerequisite API course showed exactly this path for redirect URIs and open redirectors.

**How programmes rate the pieces.** Bugcrowd's VRT (Vulnerability Rating Taxonomy) gives a baseline "technical severity of the vulnerability on a P1 (Critical) to P5 (Informational) scale". The VRT notes that context can change the rating. In the current release:

- Self-XSS (XSS, cross-site scripting, that runs only in your own account), reflected or stored: **P5**
- Open redirect, GET-based: **P4**
- SSRF, external DNS query only: **P5**
- SSRF, internal secrets exposure: **P2**
- IDOR that views non-sensitive information: **P5**

Shopify's policy states the reward for chaining: "We reward researchers based on the scenario that yields the highest overall severity score, provided that the scenario is plausible and directly linked to the root issue."

**Animation: Same bug class, different demonstrated impact (Bugcrowd VRT)**
1. Bar height is 6 minus the VRT priority, so P1 would be 5 and P5 is 1. Each piece alone sits near the bottom.
2. The same SSRF rated by what it reached: a DNS lookup only is P5; exposing internal secrets is P2. The bug did not change; the evidence did.
3. Chains are not rows in the table. Programmes rate the end state: the open redirect (highlighted) stays P4 alone, but in an OAuth takeover chain the report is judged as the takeover.

```
from collections import deque

FINDINGS = {  # name: (what it needs, what it gives)
    "open redirect":         (set(),             {"redirect"}),
    "loose redirect_uri":    ({"redirect"},      {"victim code"}),
    "no PKCE on client":     ({"victim code"},   {"account takeover"}),
    "self-XSS in bio":       ({"login CSRF"},    {"script in victim"}),
}

def chain(goal):
    queue = deque([(frozenset(), [])])
    seen = set()
    while queue:
        have, path = queue.popleft()
        if goal in have:
            return path
        for name, (needs, gives) in FINDINGS.items():
            if name not in path and needs <= have:
                nxt = have | gives
                if nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, path + [name]))
    return None

print("account takeover:", chain("account takeover"))
print("script in victim:", chain("script in victim"))

# Output:
# account takeover: ['open redirect', 'loose redirect_uri', 'no PKCE on client']
# script in victim: None
```
*Chaining as a search: each finding needs some capabilities and gives others. Real output.*

The output shows that account takeover is reachable. Each step supplies what the next step needs. The last link matters. PKCE (Proof Key for Code Exchange, from the API course) binds a code to the app that started the login. Where PKCE is enforced, a stolen code is useless.

The self-XSS stays unreachable. It needs the victim to be logged into the attacker's account (a login CSRF), and no finding supplies that step. If you later find a login CSRF, run the search again. The self-XSS may then become worth reporting.

**Real chains from this track:**

- **Facebook View As, 2018** (from the prerequisite API course): three bugs in View As and the video uploader combined. Together they put another user's access token into the page.
- **Shopify Exchange, 2018** (last lesson): a rendering feature, a metadata service that answered an old API version, and node credentials in instance attributes.
- **GitLab, 2020** (HackerOne report 827052, CVE-2020-10977): when a user moved an issue between projects, GitLab copied the attached files without validating their path. So a traversal in the file reference copied arbitrary server files into the destination project. NVD (the US National Vulnerability Database) says GitLab 8.5 to 12.9 were affected. The impact section of the report explains why an arbitrary file read is serious. The read reaches "tokens, private data, configs" on the server, and those secrets open further doors.

**Chaining within the rules.** Show each link on your own accounts and data. Stop at the first step that proves the end state, and describe the rest. The GitLab rule is to stop and report if the only way to show impact is disruptive.

For leaked credentials, Shopify allows only authenticating "and then immediately deauthenticating - without exercising any functionality". GitLab says not to "create additional access credentials using the leaked one". GitLab adds: "We will determine impact ourselves and award for the maximum impact we uncover."

**Defender view.** Chains are an argument to fix cheap, low findings. Every link above was unremarkable alone. If you remove any one link, the chain breaks. When you triage a low report, ask what the finding would *give* an attacker who has other footholds. Fix the cheap ones by default.

> **key:** Rate findings by what they let an attacker do next. Prove chains with your own accounts, up to the first step that shows the end state. Defenders: one broken link breaks the chain, so fix the cheap links.

**Quiz:** You found a self-XSS in your own profile and nothing else. How should you treat it in a bounty?
A. Report it as high severity because XSS is serious
B. Exploit it against real users to prove impact
C. Ignore XSS entirely
D. Note it, keep looking for a way to get it into another user's session (such as login CSRF), and report only if a plausible chain exists

*Answer:* D. Note it, keep looking for a way to get it into another user's session (such as login CSRF), and report only if a plausible chain exists. Self-XSS is P5 in the VRT because it affects only you. It becomes meaningful only with a step that delivers it to a victim. A test of that step on real users is never acceptable. You show the step with two test accounts.

**Quiz:** The Exchange screenshot service itself was minor. Why did Shopify pay the SSRF report as a core remote code execution?
A. Because all SSRF is paid at the maximum
B. Because the demonstrated chain reached containers in a subset with access to some core data and systems
C. Because the researcher asked for more
D. Because the report was public

*Answer:* B. Because the demonstrated chain reached containers in a subset with access to some core data and systems. Shopify's summary says it awarded the report as a core RCE because some applications in that subset had access to core data. Rewards follow demonstrated, plausible end states that link to the root issue.

## Lesson 13: Reading a programme policy: scope, rules and safe harbour

In a bounty, the policy page replaces the pentest contract. The policy says which assets you may test and which kinds of findings count. It also says how you must behave, and what legal protection you get in return. A close reading of the policy is part of the work. Read it every time, because policies change.

Tiny example. A shop's policy lists `*.shop.example` in scope. Further down, the policy says that you must not test against live merchants. A test that changes the price on someone else's store is out of bounds, even though the host is in scope. Both lines of the policy apply at the same time.

The parts of a typical policy are below. The examples come from GitLab's and Shopify's HackerOne policies, as published in November 2026.

- **Scope**: the assets in and out. GitLab: "All GitLab Inc. products are in scope unless explicitly noted otherwise", but subdomains "running third party services are strictly out of scope".
- **Ineligible findings**: classes of finding that the programme will not accept. GitLab's list includes automated scanning reports, missing security headers and cookie flags, "CSRF without any security impact", and most denial of service.
- **Rules of engagement**: GitLab requires test accounts that you register with your HackerOne alias. It asks you to note your IP addresses. It also requires a reproduction artifact (screen capture, video or logs) with every report. Shopify: "Only test against stores you created".
- **Rewards and severity**: how the programme scores findings (both use CVSS calculators) and how it pays.
- **Disclosure**: Shopify: "Do not disclose issues publicly before resolution or without permission."

**Safe harbour** is the clause that turns good-faith testing into authorised testing. disclose.io is an open project that publishes model policy text. It defines safe harbour as language that "lets people acting in good faith, as the recipient defines it, report security issues without fear of legal repercussions". Its bug bounty template treats research under the policy as:

- "Authorized concerning any applicable anti-hacking laws", with a promise not to "initiate or support legal action against you for accidental, good-faith violations";
- authorised under anti-circumvention laws;
- exempt from the terms of service where they would interfere with research;
- "lawful, helpful to the overall security of the Internet, and conducted in good faith".

In return, the template expects you to do these things:

- Report promptly.
- Avoid privacy violations and disruption.
- Use only official channels.
- Test only in-scope systems.
- Use only accounts you own.
- Limit data access to the minimum needed for a proof of concept.
- "cease testing and submit a report immediately if you encounter any user data".
- "not engage in extortion".

**What safe harbour does not cover.** The template is explicit about its limit. Safe harbour "applies only to legal claims under the control of the organization participating in this policy, and ... the policy does not bind independent third parties". So a shop cannot authorise you to test its payment provider, its CDN or the vendor that runs its status page. You may find vulnerabilities in out-of-scope systems. For those, the template advises you to report them "to the appropriate vendor or applicable authority", not to test further.

A **VDP** without rewards should carry the same protections. The course *Secure SDLC, code review and vulnerability management* covers how organisations write one, in the lesson "Security champions, bug bounties and disclosure programmes". To find a policy at all, check the site's `security.txt` file (RFC 9116, from *Security from zero*).

```
BANNED = {"dos", "social engineering", "unverified scanner report"}

def may_i(in_scope, vendor_hosted, action, my_accounts_only, saw_user_data):
    if saw_user_data:
        return "STOP: report now, keep only what proves it"
    if not in_scope or vendor_hosted:
        return "no: out of scope (tell the owner, do not test)"
    if action in BANNED:
        return "no: banned by the policy"
    if not my_accounts_only:
        return "no: use your own test accounts"
    return "yes, within the rules"

print(may_i(True, False, "idor check", True, False))
print(may_i(True, True, "idor check", True, False))
print(may_i(True, False, "dos", True, False))
print(may_i(True, False, "idor check", False, False))
print(may_i(True, False, "idor check", True, True))

# Output:
# yes, within the rules
# no: out of scope (tell the owner, do not test)
# no: banned by the policy
# no: use your own test accounts
# STOP: report now, keep only what proves it
```
*The questions that a policy answers, in the order to ask them. Seeing user data overrides everything else. Real output.*

**Animation: May I run this test?**
1. Start with the asset: is it listed in scope, and not carved out as vendor-hosted? If not, the answer is no, however interesting it looks.
2. Then the action: is this kind of test, such as denial of service or social engineering, banned by the policy?
3. Then the data: does the test touch only accounts and objects you created? Other users' stores, projects or accounts are off limits.
4. Only then is it a yes. And at any moment, seeing real user data means stop and report, keeping only the minimum that proves the issue.

**Defender view (the programme's side).** A policy is only as good as its clarity. Ambiguous scope causes two problems: out-of-scope testing, and good researchers who stay away. Publish these things:

- exactly which assets are in scope;
- which assets are third-party;
- which findings you do not want;
- a test-account method that lets your SOC recognise researchers;
- a safe-harbour clause.

Then honour the policy. The value of safe harbour is the programme's track record of not threatening good-faith reporters.

> **key:** Read scope, rules and safe harbour together. Suppose you test an in-scope asset with a banned method, or with someone else's account. That test is outside the protection. Safe harbour never extends to third parties that the programme does not control.

**Quiz:** A shop's policy has a strong safe-harbour clause. During testing, you find that its checkout calls a payment provider's API. Does the shop's safe harbour cover tests of that API?
A. No; safe harbour covers only claims the shop controls, so the provider's own policy decides
B. Yes, because the API is part of the checkout
C. Yes, if you use your own account
D. Only if the bug is critical

*Answer:* A. No; safe harbour covers only claims the shop controls, so the provider's own policy decides. The disclose.io template says that safe harbour applies only to legal claims under the participating organisation's control. It does not bind independent third parties. So the payment provider must authorise tests of its own systems.

**Quiz:** Which of these would most likely void the protection of a disclose.io-style safe harbour?
A. Reporting a bug within a day of finding it
B. Telling the company you will publish the data you downloaded unless they pay
C. Using two test accounts you created
D. Asking the programme whether an asset is in scope

*Answer:* B. Telling the company you will publish the data you downloaded unless they pay. The template's expectations include 'do not engage in extortion' and minimal data access. A demand for payment under threat is outside good faith and outside the policy.

## Lesson 14: Case: Uber 2016, when a bug bounty was used to hide a breach

A bug bounty is a way to *invite* testing before it happens. In 2016, Uber's security leadership used its bounty programme the other way round. They used it to relabel a breach as research, after the fact. The criminal case that followed is the clearest statement there is of where the line between research and crime sits. The facts here come from the opinion of the US Court of Appeals for the Ninth Circuit in *United States v. Sullivan* (amended November 2025).

Tiny example of the line. A researcher reads one record from their own test account to prove an access bug, then reports it. That researcher acted inside a published policy. Another person downloads millions of records first and then asks for money. That person acted outside any policy, and no later paperwork changes the fact.

**The facts, per the court.** In 2014, attackers breached Uber through an AWS key exposed in code on GitHub. The US Federal Trade Commission (FTC) then investigated Uber's data security. Joseph Sullivan became Uber's chief security officer in 2015. Sullivan was closely involved in the FTC response. Sullivan presented to FTC staff and testified, including about encryption.

In October 2016, hackers got into Uber's private GitHub account and found AWS keys again. They downloaded data, including the names and driver's licence numbers of some 600,000 people. No one told the FTC.

Instead, Sullivan and a group of staff located the hackers. They pressured the hackers into a non-disclosure agreement (NDA). The NDA "purported to re-characterize the hack as 'research' into 'vulnerabilities' under Uber's Bug Bounty Program". Uber paid them USD 100,000 "in exchange for their signatures on an NDA and an agreement to delete the downloaded data". The hackers first signed the NDAs with their pseudonyms. Later, they signed the NDAs again with their real names.

**Animation: Uber 2016: the breach, the relabelling and the courts**
1. October 2016: hackers use AWS keys found in Uber's private GitHub account to download data. Nobody authorised this access in advance.
2. Uber's security leadership finds the hackers, pays USD 100,000 through the bounty programme and gets an NDA calling the hack 'research'.
3. The FTC, already investigating Uber's data security, is not told.
4. Late 2017: a new CEO learns the truth, fires Sullivan and discloses the breach. The FTC then revises its complaint and withdraws its original consent agreement.
5. October 2022: a jury convicts Sullivan of obstruction and misprision of a felony (concealing a felony).
6. March 2025: the Ninth Circuit affirms (amended November 2025). 29 June 2026: the Supreme Court denies review. The conviction stands.

**Why the bounty label did not work.** Sullivan argued that Uber's later authorisation, through the NDA, made the hackers' access authorised. So, in Sullivan's argument, there was no felony to conceal. The court rejected this argument. Under the US Computer Fraud and Abuse Act (CFAA), "an actor's authorization, or lack thereof, is assessed at the moment of access". The hackers' conduct "could not be laundered through Uber's post hoc authorization".

The court also explained why the opposite rule would harm bounty programmes. Suppose terms could change after the fact. Then "a good-faith researcher who had accessed a computer yesterday while authorized could have that access retroactively deauthorized today". Post hoc authorisation also "could encourage extortionary schemes: hackers could download sensitive data, demand a data ransom, and then insist that the company alter its bug bounty program terms to retroactively immunize their conduct."

**Outcome.** Wired reported the guilty verdict in October 2022. The Ninth Circuit affirmed the verdict in March 2025. It amended its opinion in November 2025. The docket of the US Supreme Court shows that the court denied the petition for review on 29 June 2026.

**What separates research from extortion.** These points come from the opinion and the disclose.io terms:

- **Permission exists before access**, in a published policy whose scope covers what you touched.
- **Data access is minimal**: enough to prove the bug, never a bulk download.
- **The report comes first and unconditionally.** No demand, no deadline tied to payment, no threat to publish.
- **Payment is the programme's decision** under its published rules, made after validation.

**Defender view.** A bounty programme is not an incident response tool. When someone outside the rules has taken data, the event is a breach. The breach goes to incident response, legal and, where required, regulators and affected people, on the clocks that apply. The prerequisite path did not cover breach-notification law. The course *Risk, governance and compliance for engineers* tells this case from the governance side.

> **warn:** The law judges authorisation at the moment of access. A policy published afterwards, an NDA or a bounty payment cannot make earlier unauthorised access legal. This rule holds for the person who took the data. It also holds for the company that tries to relabel the access.

**Quiz:** A person emails a company: 'I downloaded your customer table. Pay me through your bug bounty and I will delete it.' Under the Ninth Circuit's reasoning, would a bounty payment make their access authorised?
A. Yes, bounty payments create authorisation
B. Only if they sign an NDA
C. No; the law assesses authorisation at the moment of access, and post hoc approval cannot launder it
D. Only if the data is deleted

*Answer:* C. No; the law assesses authorisation at the moment of access, and post hoc approval cannot launder it. The court held that the time of access decides authorisation. Uber's post hoc NDA could not retroactively authorise the hackers. The email is extortion and a breach, and incident response and legal must handle it.

**Quiz:** Why did the court say that retroactive authorisation would also hurt honest researchers?
A. It would make bounties more expensive
B. Researchers would be paid less
C. It would require researchers to sign NDAs
D. If terms could change after the fact, permission a researcher relied on could be withdrawn retroactively, creating legal uncertainty

*Answer:* D. If terms could change after the fact, permission a researcher relied on could be withdrawn retroactively, creating legal uncertainty. The opinion notes that a researcher authorised yesterday could be retroactively deauthorised today. This uncertainty could deter participation in bounty programmes.

## Lesson 15: Writing a report that gets triaged, fixed and paid

The report is the only part of your work that the programme sees. A weak report fails each of its readers:

- A triager who cannot reproduce the report in a few minutes will ask questions or close it.
- An engineer who cannot find the cause will patch a symptom.
- A manager who cannot see the impact will schedule the fix for later.

WSTG's reporting chapter says it bluntly: "The quality of the technical testing is completely irrelevant if the client can't understand your findings."

Tiny example. "IDOR on /docs" is a title. "Any user can delete another user's documents (DELETE /docs/{id})" is a finding. The finding says what, where and why it matters, before anyone opens the body.

The WSTG chapter targets consultancy reports. The chapter itself says that its format "may be overkill for internal or bug bounty reports". A bounty report keeps the core of a finding and drops the rest:

- **Title**: impact plus location.
- **Summary**: two or three sentences on the cause.
- **Steps to reproduce**: numbered and exact, with your own accounts, so that a triager can repeat them without guessing.
- **Impact**: what an attacker gains, in the programme's terms (whose data, what action, how many users). State the impact plausibly, not maximally.
- **Evidence**: requests and responses, and a screen recording. GitLab now requires a reproduction artifact with every report, citing "an increase in low-quality AI-generated submissions".
- **Severity with reasoning**, and a **suggested fix**.

Public reports follow this shape. GitLab report 827052 (2020) used the headings Summary, Steps to reproduce, Impact, "What is the current bug behavior?" and "What is the expected correct behavior?". The report also included the output of GitLab's environment checks.

```
## Any user can delete another user's documents (DELETE /docs/{id})

**Summary**
DELETE /docs/{id} does not check that the caller owns the document.
GET on the same path does (404 for other users), so the check is missing
for one method only.

**Steps to reproduce** (two accounts I created with my platform alias)
1. As account A, create a document. Note its id (here 1001).
2. As account B, send: DELETE /docs/1001 with B's session cookie.
3. Response: 200. As account A, GET /docs/1001 now returns 404.
Video of steps 1-3 attached. Only my own documents were touched.

**Impact**
Any logged-in user can delete any document whose id they know or
guess. Ids are sequential, so every document on the platform is exposed
to deletion. No user data was read.

**Severity (my assessment)**  High: integrity loss for all users,
low privileges required. Happy to align with your scoring.

**Suggested fix**
Run the ownership check for every method, before the handler.
Return the same 404 for "not yours" and "does not exist".
```
*A bounty report for the lesson 9 bug. A triager can reproduce the bug from the text alone. The format is Markdown, which most platforms accept.*

**Animation: Each part of the report answers one reader**
1. The triager reads first and asks one question: can I reproduce this? Steps and evidence answer it.
2. The engineer asks where the cause is. The summary names the endpoint and the missing check; the suggested fix points at the code path.
3. The security lead asks how bad it is. Title, impact and severity with reasoning answer that, and decide priority and reward.

**Severity: argue, do not inflate.** Programmes score findings themselves: at GitLab, a "Bug Bounty Council" applies a CVSS calculator to set the severity. GitLab notes that "any vulnerability that requires an account will not be scored with 'Privilege Required: None'". Give your own CVSS reasoning (from *Security from zero*), and accept that the programme decides. Inflated severity costs trust, and under-explained impact costs money.

The Shopify Exchange report shows both sides. The report page records a rating of medium (6.9) that the team assigned for that asset. Yet Shopify paid USD 25,000 for the bug as a core RCE. Shopify paid that amount because the researcher demonstrated, carefully and with redacted evidence, what the bug reached.

**What never goes in a report:**

- other people's personal data (prove the bug with your own data);
- live secrets in clear text (redact them, or show only enough characters to identify them, then tell the programme to rotate them);
- anything that turns the report into a ready-made weapon beyond what reproduction needs.

Your steps to reproduce should work against the reported bug on your test accounts. They should not be a mass-exploitation tool.

**Outcomes and duplicates.** Expect states such as Resolved, Duplicate, Informative and Not Applicable. Programmes decide duplicates by root cause. Shopify closes multiple reports that share a root cause as Duplicate. GitLab rewards the first report validated for a fix. Report as soon as you have validated the bug, as Shopify's rules require.

**Defender view (the receiving side).** Publish response targets and keep them. GitLab's programme aims for these targets:

- a first response within 1 business day;
- triage within 5 business days;
- bounty payment 5 to 45 business days after triage.

A well-written report is also your fastest path from finding to fix. Route the summary and suggested fix straight to the tracker of the owning team.

**Predict:** Your report's impact section says 'An attacker could take over every account on the platform'. But you only showed that your second test account can read your first account's order history. What will a triager do?

*Answer:* Most likely, the triager will downgrade the severity and trust the rest of the report less. Impact must follow from what you demonstrated, plus plausible assumptions that you state. Here, the impact is reading other users' order histories (with how the app assigns ids and which fields it exposes). If you believe a takeover is possible, show the missing link on your own accounts. Or describe the takeover explicitly as a hypothesis. Shopify's wording is the standard: the highest-severity scenario that is plausible and directly linked to the root issue.

> **key:** Write for three readers. The triager reproduces, the engineer fixes, and the lead prioritises. Give exact steps with your own accounts, evidence, plausible impact, reasoned severity and a suggested fix. Include no one else's data.

**Quiz:** Which step-to-reproduce line is best?
A. Change the id to someone else's and you will see their data
B. Run my script against all ids from 1 to 100000
C. As account B (created with my alias), send GET /api/orders/1044, an order created by my account A; response 200 contains A's address
D. See attached screenshot

*Answer:* C. As account B (created with my alias), send GET /api/orders/1044, an order created by my account A; response 200 contains A's address. The best line names the identity, the exact request, the object's owner (also you) and the observable result. A change to 'someone else's' id touches other users. A script over all ids is mass access. A bare screenshot gives the triager nothing to repeat.

**Quiz:** A programme scores your finding lower than you expected. What is the most effective response?
A. Explain, on the report, the specific impact or CVSS metric you think was misjudged, with evidence, and accept the final decision
B. Publish the bug to pressure them
C. Open a support ticket with the company
D. Submit the same bug again as a new report

*Answer:* A. Explain, on the report, the specific impact or CVSS metric you think was misjudged, with evidence, and accept the final decision. Programmes like GitLab let reporters raise concerns about a metric on the report itself. The final decision rests with the programme. Going around the report, publishing or resubmitting breaks the rules.

## Lesson 16: Coordinated disclosure: when and how to publish

After the fix comes the question of telling the world. Publishing helps other defenders learn, and it builds your reputation. Publishing too early, or carelessly, helps attackers. **CVD** (coordinated vulnerability disclosure) is a practice in which the finder, the vendor and sometimes a coordinator agree on what to publish, and when.

Tiny example. The programme resolved your report on a shop's access bug on day 47. You would like to publish a write-up. The programme's disclosure setting decides whether you may publish, and when, not your wish. Also, the write-up must not hand anyone a working attack on customers who have not yet updated.

The CERT/CC is the CERT Coordination Center at Carnegie Mellon University's Software Engineering Institute. It publishes the *CERT Guide to Coordinated Vulnerability Disclosure*. Its principles include **reduce harm**, **presume benevolence**, **avoid surprise** and **incentivize desired behavior**. The guide names the roles **finder/reporter**, **vendor**, **deployer** (who must install the fix) and **coordinator**. It also names the phases: discovery, reporting, validation, prioritization, remediation, preparing for public awareness, publication and deployment.

The guide frames the whole process with two questions: "What actions should I take in response to this knowledge? Who else needs to know what, and when?" Participants keep asking these questions until the answers are "nothing, and nobody".

**Timelines in practice:**

- **Bounty platforms.** HackerOne's disclosure guidelines say this for programmes with its default setting: "if neither party raises an objection, the contents of the Report will be made public within 30 days if the Report state is 'Resolved'". Reports closed in other states need mutual agreement. Suppose a security team ignores a disclosure request for 180 days, despite follow-up at least every 30 days. As a last resort, the reporter may then disclose, unless the policy forbids it. Any disclosure "cannot include third-party confidential or personal information".

- **Deadline policies.** Google Project Zero (Google's bug-hunting team) has a "Full X" policy. Project Zero publishes details X days after it notifies the vendor, "regardless of when the vulnerability is fixed". X is currently 90. X moves to 60 on 2 February 2027 and to 30 on 3 January 2028. For vulnerabilities exploited in the wild, Project Zero discloses after 7 days.
- **Programme rules win.** Shopify forbids public disclosure "before resolution or without permission". The disclose.io template asks for at least a stated number of days.

```
from datetime import date, timedelta

reported = date(2026, 3, 2)
patched = reported + timedelta(days=47)           # vendor ships a fix on day 47

full_90 = reported + timedelta(days=90)           # Project Zero "Full 90"
print("patched:        ", patched)
print("Full 90 publish:", full_90, "(fixed or not)")

resolved = patched                                # HackerOne default setting:
h1_default = resolved + timedelta(days=30)        # public 30 days after Resolved
print("H1 default:     ", h1_default, "unless either side objects")

# Output:
# patched:         2026-04-18
# Full 90 publish: 2026-05-31 (fixed or not)
# H1 default:      2026-05-18 unless either side objects
```
*The same report under two disclosure regimes. Real output.*

**Animation: Two disclosure clocks for one report (days after the report)**
1. Day 0: report. Day 47: the vendor ships a fix. Both regimes start from the same facts.
2. Project Zero's Full 90: publication on day 90 whatever happened, so a fix on day 47 still waits until day 90.
3. HackerOne default: the report becomes public 30 days after it is marked Resolved, here day 77, unless either side objects.
4. If exploitation in the wild is seen, Project Zero's clock shortens to 7 days: users then need the details to defend themselves.

**Writing it up.** A good public write-up teaches the bug class and the fix. Before you publish, check these points:

- Have permission under the programme's rules.
- Give deployers time if the product is installed software rather than a website. GitLab assigns CVE identifiers to vulnerabilities in its products, as *Security from zero* described. Its self-managed customers can then track the fix. Report 827052 became CVE-2020-10977.
- Redact secrets, internal hostnames and other people's data. The disclosed Shopify report does this with blacked-out tokens and keys.
- Describe impact without a copy-paste attack on unpatched users.

**Defender view.** Plan disclosure as part of the fix. When the patch ships, publish an advisory with affected versions, fixed versions and detection hints, and credit the finder if they agree. Coordinate with any researcher write-up so that deployers hear from you first, which is the CERT principle "avoid surprise" in practice. Some finders announce early: Project Zero lists the vendor, product and report date of each bug soon after reporting, with no details until the deadline.

**Practise this course legally.** Test only systems that you own or have written permission to test.

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free labs for every bug class in this course, built for Burp. The labs are the path to the [BSCP](https://portswigger.net/web-security/certification) exam.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): run it locally. Work through it with the WSTG checklist, a proxy and two accounts.
- [Hack The Box](https://www.hackthebox.com/) and [TryHackMe](https://tryhackme.com/): guided web and enumeration rooms, many of them free.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF): free challenges from Carnegie Mellon's CyLab.
- Run your own instance of open-source software that has a public bounty. GitLab encourages research on its local GitLab Development Kit, with no rate limits.

For each lab, write one report in the lesson 15 format. Also write one defender note: which log line would have shown your test.

> **key:** Publish when the rules allow, and after deployers can protect themselves. Remove secrets and other people's data first. The goal of disclosure is to reduce harm, not to prove you were first.

**Quiz:** A HackerOne programme with the default disclosure setting marked your report Resolved. The programme objects to publication. What now?
A. Publish anyway after 30 days
B. Publish on your own blog instead of HackerOne
C. Wait 7 days and publish
D. Do not publish; under the default setting an objection stops automatic disclosure, so discuss a timeline with the programme

*Answer:* D. Do not publish; under the default setting an objection stops automatic disclosure, so discuss a timeline with the programme. The default makes the report public within 30 days only if neither party objects. After an objection, you negotiate. The 180-day last resort applies only when a team does not respond at all, and only if its policy allows.

**Quiz:** Project Zero's current policy is Full 90. A vendor ships a fix on day 20. When does Project Zero publish the details (assuming no exploitation in the wild and no vendor request)?
A. Day 20
B. Day 50
C. Day 90
D. Never

*Answer:* C. Day 90. Full X means publication X days after notification, regardless of when the fix ships. So the answer is day 90. Publication comes earlier if the vendor requests it, if attackers exploit the bug in the wild (7 days), or if details become public elsewhere.

## Sources

- [OWASP Web Security Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/v42/)
- [WSTG-INPV-19: Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/19-Testing_for_Server-Side_Request_Forgery)
- [WSTG 4.7.11.1: Testing for Local File Inclusion](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion)
- [WSTG-ATHZ-04: Testing for Insecure Direct Object References](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)
- [PortSwigger: Burp Proxy documentation](https://portswigger.net/burp/documentation/desktop/tools/proxy)
- [PortSwigger: Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate)
- [PortSwigger: Burp Collaborator](https://portswigger.net/burp/documentation/collaborator)
- [ZAP: Active Scan](https://www.zaproxy.org/docs/desktop/start/features/ascan/)
- [Autorize (Burp extension)](https://portswigger.net/bappstore/f9bbac8c4acf4aefa4d7dc92a991af2f)
- [Nmap: NSE usage and script categories](https://nmap.org/book/nse-usage.html)
- [CISA AA23-108: APT28 exploits known vulnerability on Cisco routers (2023)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-108)
- [HackerOne report 341876: SSRF in Shopify Exchange (2018)](https://hackerone.com/reports/341876)
- [HackerOne report 827052: GitLab arbitrary file read (2020)](https://hackerone.com/reports/827052)
- [GitLab security release 12.9.1 (archived), CVE-2020-10977](https://web.archive.org/web/2020/https://about.gitlab.com/releases/2020/03/26/security-release-12-dot-9-dot-1-released/)
- [GitLab bug bounty policy on HackerOne](https://hackerone.com/gitlab)
- [Shopify bug bounty policy on HackerOne](https://hackerone.com/shopify)
- [disclose.io dioterms: model policy and safe-harbour terms](https://github.com/disclose/dioterms)
- [Bugcrowd Vulnerability Rating Taxonomy](https://github.com/bugcrowd/vulnerability-rating-taxonomy)
- [United States v. Sullivan, Ninth Circuit amended opinion (2025)](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)
- [Supreme Court docket 25-1082 (Sullivan v. United States)](https://www.supremecourt.gov/docket/docketfiles/html/public/25-1082.html)
- [Wired: Uber's former security chief found guilty (October 2022)](https://www.wired.com/story/uber-joe-sullivan-conviction/)
- [HackerOne disclosure guidelines](https://www.hackerone.com/disclosure-guidelines)
- [Google Project Zero vulnerability disclosure policy](https://projectzero.google/vulnerability-disclosure-policy.html)
- [CERT Guide to Coordinated Vulnerability Disclosure](https://certcc.github.io/CERT-Guide-to-CVD/)
