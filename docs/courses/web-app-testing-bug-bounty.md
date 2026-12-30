# Web application testing and bug bounty practice

Test web apps like a professional: WSTG as a checklist, a proxy workflow, mapping and recon at scale, systematic auth, session and access tests, chaining, safe harbour, reports and disclosure.

Security · Core · 16 lessons · about 200 minutes · https://devdump.katkode.com/courses/web-app-testing-bug-bounty

Why it matters: Pentest/offensive ads (10%) and appsec ads ask for Burp workflow; OSWA, BSCP (Burp Suite Certified Practitioner), GWAPT; practice evidence (bounty reports) is what employers value per jobs.md 5c.

Prerequisites: [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md), [Server-side attacks: SSRF, deserialization, XXE and file handling](https://devdump.katkode.com/courses/server-side-web-attacks.md), [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Use OWASP WSTG test IDs to plan, track and report coverage of a web application test
- Run an intercepting proxy workflow (scope, history, Repeater, Comparer, Sequencer, OAST) and explain how it reads HTTPS
- Map entry points and filter recon at bounty scale against a written scope, including non-web services found by scans
- Test authentication, sessions and authorization systematically with your own accounts, and explain each fix
- Explain file inclusion and blind SSRF through server-side browsers, using the Shopify Exchange 2018 case
- Chain low findings into demonstrated impact without leaving a programme's rules
- Read a programme policy and safe-harbour terms, and explain from Uber 2016 why authorisation must exist before access
- Write a reproducible, reasoned report and plan coordinated disclosure on a programme's timeline

## Lesson 1: Web testing as work: pentests, disclosure programmes and bounties

This course turns what you know about web bugs into a way of working: a method for testing an application end to end, the tools that carry that method, and the rules, reports and disclosure that make the work legal and useful. Everything in it assumes you test only systems you own, practice platforms, or targets whose owner has given written permission.

Tiny example. Two people find the same broken access check on a shop's order page. One was hired for a two-week test and writes it into a report with twenty other findings. The other found it through the shop's public bug bounty, submits it alone, and is paid only if nobody reported it first. Same bug, two very different jobs.

There are three common ways to be allowed to test a web application:

- **Penetration test.** A contract, a written scope, a fixed window and a client contact, as in the *Penetration testing methodology and recon* course. The deliverable is a report covering everything tested.
- **VDP** (vulnerability disclosure policy, or programme). A public page that invites anyone to report security issues, says what testing is allowed and promises not to pursue good-faith reporters. No payment.
- **Bug bounty.** A VDP that also pays a reward per valid finding. Many run on a **platform** such as HackerOne or Bugcrowd, which hosts the policy, gives researchers a triage team to talk to, and handles payment. GitLab's programme, for example, says it works with "HackerOne Triage Service for quickly identifying valid and impactful reports".

The work feels different in each:

- **Coverage versus first finder.** A pentest is judged on coverage: did you test everything in scope? A bounty pays the first valid report of a root cause. GitLab's policy: for different attack vectors that result in the same mitigation, it "reserves the right to reward the first report that is validated for that fix"; later ones are **duplicates**.
- **Severity decides pay.** Programmes publish reward tables and score findings themselves (GitLab and Shopify both use calculators based on CVSS, the Common Vulnerability Scoring System from *Security from zero*).
- **Outcomes.** On HackerOne a report ends in a state such as *Resolved*, *Duplicate*, *Informative* or *Not Applicable*, and the state decides whether it can later be published.

**Animation: A bounty report from first request to publication**
1. The policy comes first. It is the permission: which assets, which tests, which accounts. Testing anything it does not cover is unauthorised.
2. The researcher tests in scope with their own accounts and submits a report through the official channel only.
3. Platform triage reproduces it, checks for duplicates and rates it before the programme's security team sees it.
4. The security team confirms impact and hands the fix to engineering. The researcher is paid once severity is agreed.
5. After the fix, the report may be published if the programme's disclosure rules allow it. Lesson 16 covers when and how.

**Where the skills are tested.** Several certifications examine exactly this practical work: **BSCP** (Burp Suite Certified Practitioner) from PortSwigger, the company that makes the Burp Suite testing proxy of lesson 3; **OSWA** (OffSec Web Assessor) from OffSec, a security training company, earned through its WEB-200 course; and **GWAPT** (GIAC Web Application Penetration Tester) from GIAC, a certification body whose exams are aligned with training from the SANS Institute, a security training organisation. Their common thread is hands-on testing and clear reporting, which is what the following lessons build: a checklist (lesson 2), a proxy workflow (3), mapping and recon (4 to 6), systematic tests (7 to 11), chaining (12), rules and safe harbour (13 and 14), and reports and disclosure (15 and 16).

**Defender view.** From the organisation's side, bounty traffic is steady background noise from many addresses, mixed in with real attacks. Programmes make it separable: GitLab asks researchers to register test accounts with their HackerOne email alias, which "will help us separate testing from other forms of abuse", and to "keep note of any IP addresses you use". Shopify requires the same alias for test stores. When your SOC (security operations centre, the team that watches alerts) sees an unusual pattern, the first questions are the same as for a pentest: is it an authorised tester, and does it stay inside the published scope? Neither answer makes an unexplained data download harmless.

> **key:** A pentest buys coverage of an agreed scope; a bug bounty buys the first valid report of each root cause; a VDP buys reports without payment. In all three the written rules, published or signed before testing, are what make the work legal.

**Quiz:** You find a bug on a site with a published VDP but no bounty. What does the VDP give you that a site with no policy does not?
A. A stated permission to test within its rules and a way to report
B. Payment for valid reports
C. Permission to test every system the company owns
D. The right to publish immediately

*Answer:* A. A stated permission to test within its rules and a way to report. A VDP states what testing is allowed and how to report, and usually promises not to pursue good-faith reporters. It does not pay (that is a bounty), does not extend beyond its listed scope, and normally asks for time before publication.

**Quiz:** Two researchers report different requests that exploit the same missing check, fixed by one code change. Under GitLab's duplicate rule, what happens?
A. Both are paid in full
B. The first validated report for that fix is rewarded; the other is a duplicate
C. The second is paid half
D. Neither is paid because the bug was found twice

*Answer:* B. The first validated report for that fix is rewarded; the other is a duplicate. GitLab says it may reward the first report validated for a fix and treat later reports addressed by the same mitigation as duplicates, regardless of the attack vector. Bounties pay for root causes, not for variations.

## Lesson 2: OWASP WSTG as a checklist you can prove you followed

A checklist turns "I looked around" into "I ran these tests, on these features, with these results". Without one, testers test what they enjoy and miss the rest.

Tiny example. Two testers each spend a day on a login page. One checks account lockout and session fixation but forgets the password reset link. The other tests the reset flow first and finds that a reset token never expires. A shared checklist would have sent both of them through all three.

The standard checklist for web applications is the **OWASP WSTG** (Web Security Testing Guide) from OWASP, the Open Worldwide Application Security Project, which the prerequisite pentest course introduced. The stable release is version 4.2, and version 5.0 is being developed in the open on GitHub.

Chapter 4 of the guide splits active testing into 12 categories, each with a short code: Information Gathering (INFO), Configuration and Deployment Management (CONF), Identity Management (IDNT), Authentication (ATHN), Authorization (ATHZ), Session Management (SESS), Input Validation (INPV), Error Handling (ERRH), Weak Cryptography (CRYP), Business Logic (BUSL), Client-side (CLNT) and API Testing (APIT).

Every test has an ID made from the category code and a number, so findings and coverage can be written down unambiguously:

- `WSTG-ATHN-03` Testing for Weak Lock Out Mechanism
- `WSTG-ATHN-09` Testing for Weak Password Change or Reset Functionalities
- `WSTG-SESS-03` Testing for Session Fixation
- `WSTG-ATHZ-04` Testing for Insecure Direct Object References
- `WSTG-INPV-19` Testing for Server-Side Request Forgery

Each page states test objectives, how to test and how to fix. The guide also separates two modes. In **passive testing**, "a tester tries to understand the application's logic and explores the application as a user", for example with an HTTP proxy observing every request. **Active testing** then runs the 12 categories of tests.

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
*The same coverage as data: what is done, what is left, what failed. Real output.*

**A floor, not a ceiling.** The guide is candid that "security testing will never be an exact science where a complete list of all possible issues that should be tested can be defined". Use it to make sure nothing standard is skipped, then spend the remaining time on what is specific to this application: its business rules, its odd features, its integrations.

**In a pentest** the checklist is evidence of coverage, and WSTG's reporting chapter asks for a *Limitations* section listing what could not be tested and why. **In a bounty** nobody pays for coverage, but the checklist is still the best source of ideas, filtered by the programme's list of ineligible issues (lesson 13).

**Defender view.** The same IDs work for developers. A team can attach `WSTG-SESS-03` to a regression test that logs in and checks the session cookie changed, so a fixed finding stays fixed. Automated scanners cover only part of the list: ZAP's documentation warns that "logical vulnerabilities, such as broken access control, will not be found by any active or automated vulnerability scanning", so the ATHZ and BUSL rows always need a person.

> **tip:** Keep the checklist as data (a spreadsheet or a small file), keyed by feature and WSTG ID. It drives your day, fills the report's coverage section, and becomes the retest list.

**Quiz:** A client asks why your report lists 'WSTG-BUSL-01 not tested on the refund workflow'. What is the best reason for including that line?
A. WSTG requires every test to appear in every report
B. Business logic tests cannot be performed by people
C. It honestly records a coverage gap so the client knows the refund logic is unassessed
D. It raises the overall severity of the report

*Answer:* C. It honestly records a coverage gap so the client knows the refund logic is unassessed. Listing what was not tested is part of an honest report (WSTG's Limitations section). Business logic is exactly what scanners miss, so the client needs to know that this workflow carries unassessed risk.

**Quiz:** Which statement about using WSTG in a bug bounty is most accurate?
A. It is useless because bounties do not pay for coverage
B. It replaces reading the programme policy
C. It guarantees findings that are not duplicates
D. It is a source of test ideas, filtered by what the programme says is in scope and eligible

*Answer:* D. It is a source of test ideas, filtered by what the programme says is in scope and eligible. Bounties pay for valid, eligible findings, not coverage. The checklist still suggests what to test; the programme's scope and ineligible-issues list decide what is worth reporting.

## Lesson 3: The intercepting proxy: Burp Suite and ZAP as a workflow

A browser hides most of what it sends: cookies, hidden form fields, JSON bodies, headers set by JavaScript. An **intercepting proxy** sits between your browser and the site, shows every request and response, and lets you change and resend them. It is the main tool of web testing.

Tiny example. A shop's checkout page shows a quantity box that only accepts 1 to 10. In the proxy you see the request the page actually sends, `qty=3`, and can ask the real question: what does the server do with `qty=0` or `qty=-1` on your own test order? The browser's limit was never a security control.

Two proxies dominate:

- **Burp Suite** from PortSwigger. Its documentation describes Burp Proxy as operating "as a web proxy server between the browser and target applications" that lets you "intercept, inspect, and modify traffic that passes in both directions". A free Community edition and a paid Professional edition exist.
- **ZAP** (Zed Attack Proxy), free and open source, now published as ZAP by Checkmarx. It does the same core job and adds strong automation for running scans in build pipelines.

Both can open a browser already set up to use them (Burp ships its own Chromium-based browser; ZAP launches your installed Firefox or Chrome), so traffic goes through the proxy without changing system settings.

**How a proxy reads HTTPS.** TLS exists to stop exactly this kind of interception, so the proxy has to break it on purpose. PortSwigger explains that Burp "generates its own TLS certificate for each host, signed by its own Certificate Authority (CA)", and that this CA certificate must be installed "as a trusted root in your browser's trust store". There are then two TLS connections in place of one: browser to proxy (with Burp's certificate) and proxy to server (with the server's real one).

That trust is powerful. Whoever holds that CA's private key can impersonate any site to a browser that trusts it. Keep the CA in a separate testing browser or profile, never in the browser you bank with.

**Animation: One HTTPS request through an intercepting proxy**
1. The browser opens TLS to the proxy, which presents a certificate for shop.example signed by Burp's CA. The browser accepts it only because that CA was installed as trusted.
2. The proxy opens its own TLS connection to the real server and checks the real certificate. Two tunnels now exist, and the proxy sits in plain text between them.
3. The request appears decrypted in the proxy. With interception on, the tester can edit it before forwarding; every request is also kept in the HTTP history.
4. Forwarded and answered. The response is logged too, so it can be searched, compared and sent to other tools later.
5. In Repeater the tester changes one thing (the order id) and resends from the proxy itself, without the browser. The server alone decides what comes back.

**The tools, as one workflow:**

1. **Target scope.** Tell the proxy which hosts and URLs are in scope. PortSwigger notes this can help you "avoid accidentally attacking endpoints or hosts that you don't have permission to test".
2. **Browse and record.** Use the application as each role. The **HTTP history** becomes your map (next lesson). ZAP's **passive scanner** inspects this traffic in the background; it "does not change the messages in any way and is therefore safe to use".
3. **Repeater**: "modify and send an interesting HTTP or WebSocket message over and over", one change at a time.
4. **Comparer**: diff two responses word by word or byte by byte, for example a failed login for a real and a made-up username.
5. **Sequencer**: "analyze the quality of randomness in a sample of tokens" such as session and password reset tokens.
6. **Intruder**: send "the same HTTP request over and over again, inserting different payloads into predefined positions". Powerful, and the tool most likely to break a programme's rate rules.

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
*A request as the proxy records it, then the one edit an access-control test makes. Both orders belong to accounts the tester created.*

**Active scanning is an attack.** ZAP's documentation is blunt: "Active scanning is an attack on those targets. You should NOT use it on web applications that you do not own." Burp's documentation adds a caution for the proxy itself: until you are familiar with it, use it only "against non-production systems". In a bounty, check the policy before any automated scan; GitLab lists "automated scanning reports of any kind" as out of scope.

**Defender view.** Manual proxy testing looks like a normal browser session with odd edits: the same request repeated with one parameter changing, ids from other accounts, parameters the user interface never sends. Scanners look like bursts. ZAP ships a script that adds a header such as `X-ZAP-Initiator` to its traffic so an authorised test can be identified and given a WAF (web application firewall) exception. Ask authorised testers for their source addresses and any identifying header, and alert on the same patterns from anyone else.

**Predict:** You want to check whether 10,000 coupon codes are valid on a bounty target, using Intruder at full speed. What should you check before pressing start?

*Answer:* The programme policy, and then your own judgement about load. GitLab, for example, treats "spam-like or other high volume activity" as disruptive, grounds for disqualification and bans, and encourages such research on your own installation. Many policies cap requests per second or forbid brute forcing outright. If the policy is silent, ask the programme first, and prefer proving the flaw (for example, no rate limit on coupon checks) with a handful of requests over enumerating real codes, which would also touch other customers' data.

> **warn:** A trusted proxy CA in your everyday browser is a standing risk, and a proxy pointed at the wrong host is unauthorised testing. Use a dedicated testing browser, set the target scope before you browse, and turn interception off when you are done.

**Quiz:** Why must Burp's CA certificate be trusted by the browser for HTTPS testing?
A. It speeds up the TLS handshake
B. It lets Burp decrypt traffic recorded earlier
C. Burp presents its own certificate for each site, and the browser would otherwise reject it as an impersonation
D. Servers require it before they accept proxied requests

*Answer:* C. Burp presents its own certificate for each site, and the browser would otherwise reject it as an impersonation. Interception means two TLS connections. The browser's side ends at Burp, which signs a certificate for each host with its own CA. Without that CA in the trust store, the browser correctly warns that something is impersonating the site.

**Quiz:** Which proxy feature is safe to leave running against a bounty target while you browse normally?
A. Passive scanning of the traffic you already send
B. Active scan
C. Intruder with a large wordlist
D. An automated crawler at maximum speed

*Answer:* A. Passive scanning of the traffic you already send. Passive scanning only reads the requests and responses you already generate; ZAP describes it as not changing the messages and safe to use. Active scans, Intruder runs and fast crawls send new traffic that the policy may forbid.

## Lesson 4: Mapping the application: entry points, roles and workflows

Before testing anything, you need a map: every place the application accepts input, who can reach it, and what it does. WSTG makes this its own test, WSTG-INFO-06 (Identify Application Entry Points): "Enumerating the application and its attack surface is a key precursor before any thorough testing can be undertaken."

Tiny example. Clicking through a shop shows a product page, a cart and a checkout. The proxy history shows more: `GET /api/orders/1043`, `PUT /api/users/88/email`, and a JavaScript file that mentions `/api/admin/refunds`. The map is built from what the browser sends, not from what the page shows.

What to record for each entry point, following WSTG-INFO-06 and INFO-07 (Map Execution Paths):

- **Method and path**, with ids replaced by a placeholder so `/orders/1043` and `/orders/1044` count as one endpoint.
- **Every parameter**: query string, body, cookies and headers. WSTG asks testers to note GET versus POST and to make "special note of any hidden" form fields.
- **Which role saw it**: anonymous, normal user, admin, other tenant.
- **Whether it changes state** (creates, updates, deletes, pays) and **whether it carries an object id** (an access-control candidate).
- **Where input comes back**: reflected in a page, stored and shown to others, or used to fetch something (a candidate for SSRF, server-side request forgery).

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
*Turning a proxy history export into an attack-surface table. Real output.*

**Animation: From proxy history to an attack-surface table**
1. Five requests recorded while browsing as one user, including one to a CDN that is not in scope.
2. Numeric path segments become {id}, so two order requests collapse into one endpoint to test.
3. The CDN request is skipped: only the in-scope host goes on the map.
4. Parameter names from query and body are merged per endpoint. The values do not matter yet; the names are what you will test.
5. Three endpoints. Two carry an object id: those are the first access-control tests (lesson 9).

**Look beyond the clicks.** Much of an application's surface is never shown in its interface:

- **JavaScript bundles** often contain every API route the front end might call, including admin routes for features your role cannot see.
- **API descriptions**: an OpenAPI document (a machine-readable list of REST endpoints and parameters) or GraphQL introspection, which the prerequisite API course covered as a risk.
- **Mobile apps and old versions** that call older, less protected endpoints.
- **WSTG-INFO-10 (Map Application Architecture)**: which servers, proxies, CDNs and third-party services sit behind the page. A third-party service is often out of scope even when it sits on the target's domain.

**Roles and workflows.** Register at least two accounts for each role you can obtain, and walk every multi-step flow (sign-up, password reset, checkout, refund, invite a teammate) while the proxy records. Business logic tests (WSTG chapter 4.10, such as "Testing for the Circumvention of Work Flows") are impossible without knowing the intended order of steps. Note where a step's state lives: in the server session, or in a parameter the client sends back.

**Defender view.** This table is the same thing your organisation should already have as an API inventory; the prerequisite API course listed improper inventory management in the OWASP API Top 10. An endpoint that testers find in a JavaScript file but that is missing from your inventory is a finding in itself. Mapping shows in logs as one session touching an unusually broad set of endpoints in a short time, including ones its role never uses.

> **key:** Test the requests, not the pages. Every entry point gets a row: method, path template, parameters, roles, state change, object ids. That table drives everything that follows.

**Quiz:** Why does the script replace numeric path segments with {id}?
A. To hide customer data from the report
B. Because ids are not sent to the server
C. Because WSTG forbids testing numeric parameters
D. So that many requests to the same endpoint count once, while marking it as carrying an object id

*Answer:* D. So that many requests to the same endpoint count once, while marking it as carrying an object id. Ids vary per request but the code path is the same. Collapsing them gives a true count of endpoints, and the {id} placeholder flags each one as a candidate for object-level authorization tests.

**Quiz:** A JavaScript bundle references /api/admin/refunds, which your normal test account never sees in the interface. What is the right next step?
A. Ignore it; hidden features are out of scope
B. Add it to the map and test whether a normal account can reach it, within the policy
C. Report it immediately as a vulnerability
D. Brute force admin credentials to reach it

*Answer:* B. Add it to the map and test whether a normal account can reach it, within the policy. A route in client code is an entry point. Whether a normal user can call it is a function-level authorization test (WSTG-ATHZ-02). Its mere existence is not a vulnerability, and guessing admin passwords is outside any reasonable policy.

## Lesson 5: Recon at bounty scale: wildcards, subdomains and live hosts

A pentest scope is usually a short list. A bounty scope often contains a wildcard such as `*.shop.example`: every subdomain, including ones the company has forgotten. Recon at that scale is a pipeline, and its first stage is deciding what you are allowed to touch.

Tiny example. A wildcard yields 400 candidate names from public sources. Most no longer resolve, some point at a third-party service the policy excludes, and perhaps a dozen are live, in scope and interesting. The skill is getting from 400 to 12 quickly, quietly and inside the rules.

The pipeline, building on the passive recon of the pentest course:

1. **Collect names passively.** Certificate Transparency logs, passive DNS datasets and search engines. **subfinder** (from ProjectDiscovery, a company that publishes open-source recon tools) "returns valid subdomains for websites, using passive online sources"; **Amass**, an OWASP project, "performs network mapping of attack surfaces and external asset discovery", passive and, on request, active.
2. **Filter against scope** before any packet reaches a host (code below).
3. **Probe for live web servers.** **httpx** (ProjectDiscovery's "fast and multi-purpose HTTP toolkit", packaged in Kali Linux, a Linux distribution for security testing, as httpx-toolkit) requests each name and records status, title and technology.
4. **Fingerprint and screenshot** to sort login pages, admin panels, default pages and staging sites.
5. **Queue for manual testing**, most interesting first.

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
*A hostname scope filter. Exclusions are checked first; names are lower-cased and the trailing dot removed. Real output.*

Three details the output shows:

- `*.shop.example` does **not** match `shop.example` itself. Whether the bare domain (the apex) is in scope is a separate line in the policy; never assume.
- `shop.example.evil.test` merely contains the target's name. A filter written as "contains shop.example" would have let it through.
- The exclusion list wins. `status.shop.example` matches the wildcard, but the policy carved it out, typically because a vendor runs it. GitLab's policy, for example, says its subdomains "running third party services are strictly out of scope".

**Scale changes the rules of politeness.** httpx and the template scanner nuclei both default to 150 requests per second, far more than many programmes accept. Set their rate-limit options (`-rl`) to what the policy allows, or ask. Treat scanner output as leads: GitLab states that "sending reports from automated tools without verifying them will immediately disqualify the report".

**Subdomain takeover**, the dangling-record problem from the pentest course (WSTG-CONF-10), is the classic recon-scale finding. Proof must be harmless: GitLab asks for a simple page containing only your handle at a hard-to-guess path, nothing that could fool real users.

**Defender view.** This pipeline is attack surface management, which the pentest course taught as the defender's mirror: run it on your own domains first, monitor CT logs for names you did not issue, delete records pointing at services you no longer use, and expect every published name to be found.

> **warn:** Recon results are candidates, not permission. A name found in a CT log, a JavaScript file or a scanner's output is tested only if the policy's scope covers it, and never if the policy excludes it.

**Quiz:** A policy lists `*.shop.example` in scope. Your recon finds `shop.example` (the bare domain). What should you do?
A. Check whether the policy lists the apex separately, and ask the programme if it is unclear
B. Test it; the wildcard obviously includes it
C. Test it only with automated tools
D. Report it as out of scope

*Answer:* A. Check whether the policy lists the apex separately, and ask the programme if it is unclear. A wildcard covers subdomains; the apex is a different name. Many policies list it explicitly, some do not. When the written scope is ambiguous, ask before testing.

**Quiz:** Why does the scope filter check exclusions before the wildcard?
A. Exclusions are shorter strings
B. Because an excluded host also matches the wildcard, and exclusion must win
C. fnmatch cannot match wildcards otherwise
D. To make the scan faster

*Answer:* B. Because an excluded host also matches the wildcard, and exclusion must win. Excluded hosts usually sit inside the wildcard (a vendor-run status page under the same domain). Checking the wildcard first would mark them in scope. Most specific rule, the exclusion, must win.

## Lesson 6: Beyond port 443: what FTP, SMB, SNMP, LDAP and SMTP give away

Scans of a network scope, or of the addresses behind a wildcard, rarely find only web servers. File shares, management agents, directories and mail servers answer too, and several of them tell an unauthenticated stranger far more than intended. Most bounty programmes list only web assets, so check the policy before touching these; in a pentest with a network scope they are core work.

Tiny example. A scan shows port 21 open. One harmless question, "may I log in as anonymous?", answers "yes", and the directory listing shows a folder anyone can write to. No exploit was needed for that finding.

**NSE** (Nmap Scripting Engine) lets Nmap run small scripts, written in the Lua programming language, against each service it finds. Every script is tagged with categories, and the categories are your safety control:

- **safe**: scripts "which weren't designed to crash services, use large amounts of network bandwidth or other resources, or exploit security holes". Nmap still warns it cannot guarantee they never cause adverse reactions.
- **intrusive**: scripts whose risks "are too high that they will crash the target system, use up significant resources ... or otherwise be perceived as malicious". Its own example is `snmp-brute`, which guesses SNMP passwords.
- **default**: the set run by `-sC` or `-A`.

Nmap accepts Boolean expressions, so `--script "safe and not intrusive"` limits a run to the gentle ones.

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
*Sorting enumeration scripts by their published NSE categories before running anything. Real output.*

What each service tells an unauthenticated client, and the fix:

- **FTP** (File Transfer Protocol, port 21). `ftp-anon` checks for anonymous login and "highlights writeable files". Fix: disable anonymous access; if it must exist, read-only and outside anything sensitive.
- **SMB** (Server Message Block, port 445, Windows file sharing). `smb2-security-mode` reads whether message signing is required. Microsoft says signing "prevents relay attacks"; "enabled but not required" leaves the door open. Older or loosened servers also allow anonymous ("null session") listing of account and share names. Fix: require signing, and enable the policy "Network access: Do not allow anonymous enumeration of SAM accounts and shares".

- **SNMP** (Simple Network Management Protocol, UDP 161, for monitoring devices). In versions 1 and 2c the password is a **community string** sent in clear text; the default is often `public`. Fix: SNMPv3 with authentication and encryption, or turn SNMP off; allow it only from management hosts.
- **LDAP** (Lightweight Directory Access Protocol, port 389). RFC 4512 requires a server to publish information about itself in the **root DSE** (DSA-specific entry; a DSA is a directory system agent, the server), which `ldap-rootdse` reads: domain names, supported versions. RFC 4513 also defines an **anonymous bind** (empty name and password). Fix: allow anonymous binds no further than the root DSE.
- **SMTP** (Simple Mail Transfer Protocol, port 25). The commands **VRFY** (verify) and **EXPN** (expand) can confirm user names and list mailing list members. RFC 5321 says sites "may want to disable either or both of VRFY or EXPN for security reasons". `smtp-commands` shows whether they are offered; `smtp-enum-users` actually guesses names, which is why it is tagged intrusive.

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

**Case: APT28 and SNMP on Cisco routers.** A joint advisory by the UK NCSC (National Cyber Security Centre), the US NSA, CISA (Cybersecurity and Infrastructure Security Agency) and the FBI, published 18 April 2023 as AA23-108, describes how APT28 (APT: advanced persistent threat, a long-running, well-resourced intrusion group), which they attribute to the GRU (Russia's General Staff Main Intelligence Directorate), accessed Cisco routers worldwide in 2021, including about 250 Ukrainian victims. "Weak SNMP community strings, including the default 'public', allowed APT28 to gain access to router information." The routers accepted SNMP v2, which "doesn't support encryption". On some devices APT28 then exploited CVE-2017-6742, an SNMP flaw Cisco had announced and patched on 29 June 2017, to install the Jaguar Tooth malware. Cisco's advisory had offered workarounds such as limiting SNMP to trusted hosts.

**Defender view.** On Windows, anonymous SMB access appears as event 4624 (successful logon) with account ANONYMOUS LOGON in domain NT AUTHORITY and logon type 3 (network). SNMP agents can send authentication-failure traps for wrong community strings. Mail servers log VRFY and EXPN commands. Disabling those two is not the whole fix: `smtp-enum-users` can also guess names with RCPT TO, which every server must answer, so rate-limit recipient attempts and alert on many rejected recipients from one client. Your own regular scans with the same safe scripts are the cheapest detection of all.

> **key:** Enumeration is asking questions a stranger should not get answers to. Use safe scripts, get written approval for intrusive ones, and pair every answer with its configuration fix: anonymous off, signing required, SNMPv3, VRFY disabled.

**Quiz:** Why is `smtp-enum-users` tagged intrusive while `smtp-commands` is tagged safe?
A. smtp-enum-users uses a different port
B. smtp-commands needs a password
C. smtp-enum-users sends many guesses for user names, while smtp-commands only asks the server what it supports
D. Intrusive scripts are newer

*Answer:* C. smtp-enum-users sends many guesses for user names, while smtp-commands only asks the server what it supports. smtp-commands sends EHLO and HELP, normal client behaviour. smtp-enum-users issues VRFY, EXPN or RCPT for a list of names, generating load and looking like an attack, so Nmap tags it intrusive.

**Quiz:** APT28 read router information using the community string 'public' over SNMP v2. Which single change would have blocked that step?
A. Changing the router's hostname
B. Enabling HTTPS on the router's web interface
C. Disabling ICMP replies
D. Moving to SNMPv3 with authentication, or allowing SNMP only from management hosts

*Answer:* D. Moving to SNMPv3 with authentication, or allowing SNMP only from management hosts. The step relied on a default, clear-text community string reachable by the attacker. SNMPv3 requires real authentication, and an access list limits who can ask at all; Cisco's own workaround was to limit SNMP to trusted hosts.

## Lesson 7: Testing authentication: enumeration, lockout, reset and skipped steps

The prerequisite courses showed how authentication is attacked: guessing, stuffing, phishing, weak resets. Testing it is a different task: running a fixed set of checks against every login-related feature, using only accounts you control, and recording evidence for each.

Tiny example. You submit a wrong password for your own test account and get "Wrong password for this account". You submit an address you invented and get "No account uses that email address". Two different answers mean the login form tells anyone which emails are registered.

The WSTG tests that cover the login surface:

- **WSTG-IDNT-04, account enumeration.** Does the application answer differently for existing and non-existing users, through the message, status code, response length, a redirect, or timing?
- **WSTG-ATHN-03, lockout.** WSTG notes "you will need access to an account that you are willing or can afford to lock". That is always your own test account, never a real user's.
- **WSTG-ATHN-09, password change and reset.** Can one user reset another's password, can the process be subverted, is it open to CSRF (cross-site request forgery), are reset links or passwords random and sent only to the registered address? Do reset tokens expire and work only once?
- **WSTG-ATHN-04, bypassing the authentication schema.** Can you skip the login page and call an internal page directly, or tamper with a parameter so the application believes you are authenticated? A common modern form: requesting the page that follows the MFA step without completing it.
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
*Comparing two responses by status, length and a hash of the body, the same job as Burp Comparer. Real output.*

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
*Vulnerable and fixed login. The fix gives one message and does the same slow scrypt work for unknown users, so neither the text nor the time reveals which emails exist. Real output.*

Why the fix works: the message is identical for both failures, and `login_fixed` always runs the deliberately slow key derivation (scrypt, from the prerequisite crypto course), using a dummy record when the user does not exist. Without that, an unknown email would return faster than a known one, and timing would leak what the message no longer does. Registration and password reset forms need the same treatment ("if that address has an account, we have sent an email").

**Bounty reality.** Programmes differ on enumeration. GitLab's policy lists "a response validating that a specific email address is registered" as not accepted unless additional impact is shown. In a pentest it is a normal, usually low, finding. Test it either way; report it where the rules count it.

**Defender view.**

- **Prevent:** uniform messages and timing; rate limits per account and per source; MFA that cannot be skipped because every post-login page checks the session's authentication state, not the page order.
- **Detect:** many failed logins across many accounts from one source (spraying), many attempts on one account (guessing), bursts of reset requests, and requests to post-MFA pages from sessions that never completed MFA.
- **Respond:** lock or step up the targeted accounts, invalidate sessions, and check whether any attempt succeeded.

> **warn:** Lockout and reset tests act on accounts. Run them only on accounts you created. A lockout test against a real user's account is a denial of service against that person.

**Quiz:** Two failed logins return the same message and status, but the response for an existing account takes 120 ms and for an unknown one 3 ms. What does this show?
A. Nothing, since the messages match
B. The server is overloaded
C. Timing reveals which accounts exist, probably because the slow password hash runs only for known users
D. The account is locked

*Answer:* C. Timing reveals which accounts exist, probably because the slow password hash runs only for known users. A consistent timing gap is an enumeration channel. The usual cause is that only known users go through the slow password hash; the fix is to do equivalent work for unknown users, as login_fixed does.

**Quiz:** After entering a password, an app redirects to /mfa. You request /account directly instead and get your account page. Which WSTG test does this fall under?
A. WSTG-ATHN-04 bypassing the authentication schema
B. WSTG-ATHN-03 lockout
C. WSTG-SESS-02 cookie attributes
D. WSTG-IDNT-04 account enumeration

*Answer:* A. WSTG-ATHN-04 bypassing the authentication schema. Skipping a step by calling a later page directly is the forced-browsing case WSTG-ATHN-04 describes. The fix is a server-side check of authentication state on every protected page.

## Lesson 8: Testing sessions: tokens, cookie flags, fixation and logout

After login, the session token *is* the user. Session tests ask whether that token is unpredictable, protected in the browser, replaced at login, and dead after logout.

Tiny example. You log in to your test account, copy the session cookie, click *Log out*, then resend an old request with that cookie from the proxy. If the account page comes back, logging out only cleared the browser, not the server.

The WSTG session tests, in the order a tester usually runs them:

- **WSTG-SESS-01, session management schema.** Are tokens long and random? Burp **Sequencer** collects many tokens and runs randomness tests on them; PortSwigger lists session tokens, anti-CSRF tokens and password reset tokens as its targets.
- **WSTG-SESS-02, cookie attributes**: Secure, HttpOnly, SameSite, Domain, Path and the `__Host-` and `__Secure-` prefixes, all taught in the web security model course.
- **WSTG-SESS-03, session fixation**, which WSTG says is enabled by "preserving the same value of the session cookies before and after authentication"; the fix is "refreshing the session cookies after the authentication process".
- **WSTG-SESS-05, CSRF**, and **SESS-06, logout**, which requires "proper invalidation of server-side session state", and **SESS-07, timeout**.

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
*Auditing Set-Cookie headers copied from the proxy history. Real output.*

**Animation: The logout replay test (WSTG-SESS-06)**
1. Before logging in, note the session cookie the site already set (S0). This is the starting point for the fixation check.
2. Log in with your own test account. A correct application issues a new value (S1). If it still used S0, that is session fixation (SESS-03).
3. Use the session normally and keep one authenticated request in Repeater for later.
4. Log out. The browser forgets S1. The question is whether the server forgot it too.
5. Replay the saved request with S1. A 200 means the server never invalidated the session: anyone who copied S1 earlier keeps access.
6. On a fixed server the same replay is refused, because logout destroyed the server-side session record.

**Predict:** Your session cookie value is identical before and after you log in to your test account. What does this suggest, and what do you check next?

*Answer:* It suggests **session fixation** (WSTG-SESS-03): the application upgrades an existing anonymous session to an authenticated one instead of issuing a new identifier. If an attacker can plant a known session value in a victim's browser before login, they share the victim's session afterwards. Check next whether a cookie value can be set from outside: a subdomain that can write cookies for the parent domain, a URL parameter that sets the session, or plain HTTP that a network attacker could modify. WSTG notes that HSTS (HTTP Strict Transport Security, which makes the browser use only HTTPS for the site) and the `__Host-` prefix close those planting routes.

**Tokens that are not cookies.** Many APIs use bearer JWTs (JSON Web Tokens). The prerequisite API course showed that a self-contained JWT stays valid until it expires unless the server keeps a revocation list, so "logout" may only delete the browser's copy. Test it the same way: replay the token after logout and note how long it keeps working. Long lifetimes with no revocation are a finding; how serious depends on what the token can do.

**Bounty reality.** Several programmes exclude cookie-flag findings on their own. GitLab lists "missing Security Headers (eg. HSTS, CSP) and Missing Secure Flags on Cookies" as out of scope. In a pentest report they belong as low-severity hardening items; in a bounty they matter as one link of a chain (lesson 12).

**Defender view.** Keep sessions server-side, or keep a server-side revocation list for tokens. Regenerate the identifier at login and at every privilege change. On logout, delete the server record and expire the cookie. The two fixes in code (Python):

```
def login(old_sid, user):
    SESSIONS.pop(old_sid, None)          # forget the pre-login id
    sid = secrets.token_urlsafe(32)      # fresh random id (SESS-03)
    SESSIONS[sid] = user
    return sid

def logout(sid):
    SESSIONS.pop(sid, None)              # the server forgets it (SESS-06)
```

For detection, log session creation and destruction with the session id's hash: a request using a session that was destroyed, or one session id used from two very different networks at once, is worth an alert.

> **key:** Four session questions: is the token random, is it protected in the browser, is it replaced at login, and does the server forget it at logout? Each has a WSTG ID and a replay you can run with your own account.

**Quiz:** Which result of the logout replay test indicates a server-side session invalidation bug?
A. The browser shows the login page after logout
B. The logout request returns 302
C. The session cookie has the HttpOnly flag
D. The old session cookie, replayed after logout, still returns the account page

*Answer:* D. The old session cookie, replayed after logout, still returns the account page. The browser's view after logout proves nothing; only the server's response to the old token does. A 200 for the replayed token means the server-side session survived logout.

**Quiz:** An application uses stateless JWTs with a 30-day lifetime and no revocation. A user clicks 'log out' on a shared computer. What is the risk?
A. None, because the browser deleted the token
B. Anyone who copied the token earlier can use it for up to 30 days
C. The token becomes invalid immediately
D. Only the refresh token is affected

*Answer:* B. Anyone who copied the token earlier can use it for up to 30 days. Without server-side revocation, a self-contained token remains valid until it expires. Deleting the browser copy does not help if a copy was already taken.

## Lesson 9: Testing authorization at scale: two accounts and a replay matrix

The access-control course built an authorization matrix from the developer's side: list roles and endpoints, write the expected answer in every cell, let a test loop check them. A tester does the same from outside, without the source code: record every request as one identity, then replay it as every other identity and compare.

Tiny example. As your first test account you open your own document, `GET /docs/1001`, and delete a draft, `DELETE /docs/1001`. Replaying both with your second account's session gives 404 for the read but 200 for the delete. The read was protected; the delete was not.

WSTG frames the questions in WSTG-ATHZ-02 (Bypassing Authorization Schema): for every role and every request, can it be reached without authentication, after logout, by a user with a different role, and can administrative functions be used by a non-admin? WSTG-ATHZ-04 (IDOR) adds the practical advice: "The best way to test for direct object references would be by having at least two (often more) users to cover different owned objects and functions."

Doing this by hand for hundreds of requests is slow, so both proxies automate it:

- **Autorize**, a Burp extension, "monitors traffic from a high-privileged user, automatically replays those requests with low-privileged or unauthenticated credentials, and analyzes responses".
- ZAP's **Access Control Testing** add-on lets you mark each part of the site as allowed, denied or unknown for each user, then requests everything as each user and reports where reality and rules disagree.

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
*The replay idea in miniature: requests captured as the owner or admin are replayed as a second user and with no session. Real output.*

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
*The fix: one ownership check used by every method, and the same 404 whether the document exists or not. Real output.*

Why the fix works: the bug was not a missing feature but a check written inside one branch (`method == "GET"`). Moving it into `can_access` and calling it before any method runs means a new method cannot forget it. Answering 404 for both "not yours" and "does not exist" also stops the replay from revealing which ids exist.

**Bounty rules for authorization tests.** Every identity in your matrix must be yours. Shopify: "Only test against stores you created" and "do not attempt to gain access to, or interact with stores you didn't create". GitLab: "Never test against projects, groups, accounts, or instances you do not own." Shopify also says "IDOR eligibility will be evaluated considering the identifier predictability, the data accessed and overall impact", which matches Bugcrowd's taxonomy: an IDOR on iterable ids that exposes sensitive data rates far higher than one on random UUIDs (universally unique identifiers: 128-bit values that cannot be guessed when randomly generated) or non-sensitive data.

**Defender view.** The signals from the access-control course apply directly: one session requesting many distinct object ids, a high ratio of 403 and 404 answers, ids walked in sequence, admin paths requested by non-admins. Add one more for this lesson's bug: audit-log every state-changing action with both the actor and the owner of the object, and alert when they differ for a non-admin. An authorized tester's replay run looks exactly like an enumeration attack, which is why the programme asks for test accounts on a known alias.

> **warn:** If a replay ever returns another person's real data, stop. Do not page through more records to measure the scale. The disclose.io terms ask researchers to limit data access to the minimum needed for a proof of concept and to cease testing and report immediately when they encounter user data.

**Quiz:** Your replay shows that your second test account can read your first account's invoices by changing the id. What is the strongest evidence to include in the report?
A. The two requests and responses using only your own two accounts, with ids and timestamps
B. Ten other customers' invoices to show the scale
C. A script that downloads all invoices
D. The number of customers on the platform

*Answer:* A. The two requests and responses using only your own two accounts, with ids and timestamps. Your own two accounts prove the missing check completely. Pulling other customers' data adds nothing to the proof, violates the programme rules and may itself be a breach.

**Quiz:** In the toy app, why did GET /docs/1001 pass the replay while DELETE /docs/1001 failed?
A. DELETE requests are not logged
B. The ownership check was written only inside the GET branch
C. ben is an admin
D. 404 and 200 mean the same thing

*Answer:* B. The ownership check was written only inside the GET branch. The check `DOCS[doc] != user` ran only when method was GET. Other methods fell through to `return 200`. Method-specific checks are a classic source of partial authorization.

## Lesson 10: File inclusion: when a path parameter chooses the code that runs

Some pages pick a template or module by name from the request: `index.php?page=about` loads `about.php`. If the name goes straight into the language's include statement, the user is choosing which file the server *runs*, not just which file it reads. That is **file inclusion**.

Tiny example. Path traversal (from the server-side attacks course) on a download endpoint lets someone read `config/db.php` as text. The same `../` trick against an include statement makes the server *execute* `config/db.php`, or any other PHP file it can reach, in the middle of the page.

WSTG covers two forms under Input Validation, code injection (WSTG 4.7.11):

- **LFI** (local file inclusion): "including files, that are already locally present on the server, through the exploiting of vulnerable inclusion procedures". Typical cause: a page that "receives, as input, the path to the file that has to be included" without proper sanitising, so dot-dot-slash sequences walk out of the intended folder.
- **RFI** (remote file inclusion): the input is a URL, and "the remote file is going to be included and any code contained in it is going to be run by the server".

WSTG notes that although "most examples point to vulnerable PHP scripts", the bug also appears in JSP (JavaServer Pages), ASP (Active Server Pages) and other technologies. Its possible outcomes range from disclosing a file to "code execution on the web server".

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
*Vulnerable and fixed include in PHP. The fix never lets user input touch a path: it maps a short key to a file the developer listed.*

**Animation: Where does the include actually point?**
1. Pages live in one folder. The allowlist knows only two names.
2. A normal request: both versions resolve to about.php inside the pages folder.
3. One ../ step and the vulnerable version runs config/db.php, a file that was never meant to be a page. The fixed version has no such key: 404.
4. More steps reach outside the application entirely. If a file upload elsewhere can place a .php file in a known location, inclusion turns it into running code. The fixed version never builds a path from input.

**Why LFI so often becomes code execution.** Inclusion runs whatever PHP code the file contains. On its own, a traversal to an existing file may only expose configuration. Combined with any way to put content on disk, such as an upload feature that stores files under predictable names (the server-side course's upload lesson), it executes attacker-controlled code. This is why WSTG's remedy is structural: "avoid passing user-submitted input to any filesystem/framework API", or keep "an allow list of files" and refer to them by an identifier.

**RFI depends on configuration.** PHP's `allow_url_include` setting decides whether include may fetch URLs at all. The PHP manual lists its default as off (`"0"`) and marks it "deprecated as of PHP 7.4.0". So RFI today mostly means old or deliberately loosened configurations, and it is a good reason to check the PHP settings during a configuration review (WSTG-CONF-02).

**Testing safely.** The goal is to prove the include is user-controlled, not to run code or read secrets. WSTG's classic proof is showing the contents of a harmless, world-readable system file. In a bounty, follow GitLab's rule: "Always choose a non disruptive option to demonstrate the impact. If the only way to demonstrate an impact is a disruptive one then stop and report the issue". Never chain to code execution on a production system to make the point; describe the chain and let the programme confirm it.

**Defender view.**

- **Prevent:** key-to-file maps; no user input in include, require or template-path APIs; `allow_url_include` off; upload folders outside the web root and never executable.
- **Detect:** request parameters containing `../`, encoded dots, `php://` or URLs in parameters named `page`, `file` or `template`; PHP warnings about failed includes in error logs; new `.php` files appearing in writable folders.
- **Respond:** treat confirmed LFI on a server with uploads as possible code execution: check for web shells and unexpected processes.

> **key:** Path traversal reads a file; file inclusion runs it. The fix for both is the same idea: the user picks from a list the server owns, never a path.

**Quiz:** A page uses `include 'views/' . $name . '.php'` and the tester can reach `views/../admin/helpers.php`. Why is this worse than reading that file?
A. It is not worse; reading and including are equivalent
B. Include only works on files in the views folder
C. Include executes the file's PHP code inside the page, so any reachable PHP file, or uploaded content, runs
D. The .php suffix prevents any traversal

*Answer:* C. Include executes the file's PHP code inside the page, so any reachable PHP file, or uploaded content, runs. Inclusion executes code. Reaching other PHP files can trigger their side effects, and combined with a way to plant a file, it becomes arbitrary code execution. The appended suffix narrows which files match but does not stop traversal.

**Quiz:** Which fix removes file inclusion rather than filtering it?
A. Deleting ../ from the input
B. Checking the input does not start with http://
C. URL-decoding the input twice
D. Mapping a short key to a fixed list of files and rejecting anything else

*Answer:* D. Mapping a short key to a fixed list of files and rejecting anything else. Filters are bypassed (nested sequences, encodings, other wrappers). An allowlist of keys means user input never becomes part of a path, which is WSTG's recommended remedy.

## Lesson 11: Blind SSRF, out-of-band checks and server-side browsers

The server-side attacks course taught SSRF when the response comes back to you. Often it does not. The server fetches your URL in the background, for a preview, a webhook, a PDF or a screenshot, and you see nothing. Testing those features needs a different kind of evidence.

Tiny example. A site turns your profile page into a PDF. You cannot see what the PDF generator fetched. But if you put a link to a server you control into the page and that server receives a request from the target's network, you have proof that the generator fetches what the page tells it to.

WSTG-INPV-19 describes both problems. SSRF "may also manifest in a blind manner, because the application may not return anything immediately. Instead, the injected data may be used in other functionality such as PDF reports, invoice or order handling". For PDF generators it suggests checking whether HTML elements and CSS that load resources make the server request internal services.

**OAST** (out-of-band application security testing) is the answer to "blind". Burp **Collaborator** is PortSwigger's OAST service: Burp puts unique subdomains of the Collaborator domain into requests, and "when certain vulnerabilities occur, the target application may use the injected payload to interact with the Collaborator server"; Burp then polls for DNS lookups or HTTP requests. PortSwigger adds a caution that matters for reports: an external interaction "doesn't always indicate a vulnerability", since fetching a URL may be the feature's intended behaviour. The finding is what the fetch can reach, not that it happened.

**Why server-side browsers break URL validation.** A **headless browser** (a real browser engine running without a window, used for screenshots and link previews) and many HTML-to-PDF converters do not fetch one URL. They load the page, then its images, stylesheets, frames and scripts, follow redirects, and run JavaScript that may navigate somewhere else. The application's URL check, the one taught in the server-side course, looks only at the address the user submitted. Every later request comes from inside the target's network, unchecked.

The simulation below shows the gap and the fix: an egress proxy that checks *every* connection the renderer makes, not just the first.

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
*Simplified model: a real renderer makes many requests per page. The point is where the check sits. Real output.*

**Case: Shopify Exchange, 2018 (HackerOne report 341876).** On 22 April 2018 the researcher 0xacb reported that Shopify Exchange, which showed a screenshot of a store when its owner created a listing, rendered the researcher's own test store in a browser running on Shopify's servers. A script on that page navigated the renderer to the Google Cloud metadata service. Google's current documentation says metadata requests must carry the header `Metadata-Flavor: Google` and are denied without it; the report shows that an older metadata API version then still answered without that header.

From the screenshot images the researcher read a service-account access token and the `kube-env` attribute, which held the certificate and private key of the **kubelet** (the agent on each machine of a Kubernetes cluster that runs its containers; Kubernetes schedules containers across machines), and from there showed root access inside containers of that part of Shopify's infrastructure. The report notes deliberately not deleting running pods (a pod: one or more containers run as a unit).

**Animation: Shopify Exchange 2018: how a screenshot became cluster access**
1. The feature: Exchange takes a screenshot of a seller's store, using a browser running on Shopify's servers. The researcher used a store they created.
2. The store page navigated the server-side browser to the cloud metadata service. Nothing checked where the browser went after loading the submitted page.
3. The metadata answers appeared in the screenshot image: an access token and the node's kube-env with Kubernetes credentials.
4. With the node credentials, the researcher reached the cluster and demonstrated root in containers in that infrastructure subset, then stopped and reported.
5. Shopify's fix, per its summary: within an hour the service was disabled; then a metadata concealment proxy and blocked access to internal IP addresses across all subsets.

**Outcome.** Shopify's published summary says that within an hour of the report it "disabled the vulnerable service", then fixed the bug "by deploying a metadata concealment proxy to disable access to metadata information" and "disabled access to internal IPs on all infrastructure subsets". It awarded USD 25,000, rating it as a Shopify Core RCE (remote code execution) because some applications in that subset had access to core data. The report was made public on 23 May 2018, with secrets blacked out.

**Defender view.**

- **Isolate renderers.** Run screenshot and PDF services in a network segment with no route to metadata, internal ranges or admin services; send all their traffic through an egress proxy that checks every connection, as in the simulation.
- **Reduce what they do.** Disable JavaScript and remote resources when a PDF only needs your own HTML; block frames and redirects where you can.
- **Harden metadata.** AWS IMDSv2 with a hop limit of 1 (server-side course), the Google header requirement, and workload identity features that hide node credentials from pods.
- **Detect.** Alert on any connection from renderer hosts to 169.254.169.254 or private ranges, and on DNS lookups for unexpected external domains from those hosts.

> **warn:** OAST proof should stop at the interaction. A DNS lookup or HTTP request to your Collaborator domain proves the fetch; reaching internal services, metadata or credentials on a production target goes beyond proof, and most policies want you to stop and report at that point.

**Quiz:** A link-preview feature validates that submitted URLs resolve to public addresses, then renders them in headless Chrome. Why is that validation insufficient?
A. Headless Chrome ignores the URL
B. Public addresses cannot host web pages
C. The browser follows redirects and loads subresources and scripts, so later requests can reach internal addresses the check never saw
D. DNS cannot be checked from servers

*Answer:* C. The browser follows redirects and loads subresources and scripts, so later requests can reach internal addresses the check never saw. The check covers only the first request. A real browser makes many more, chosen by the page. Only a control on every outbound connection, such as an egress proxy or network isolation, covers them all.

**Quiz:** Burp Collaborator records an HTTP request from the target's servers after you submit a webhook URL. What have you shown so far?
A. That the server fetches attacker-supplied URLs, which may be intended; impact depends on what else it can reach
B. A critical SSRF
C. Remote code execution
D. Nothing, since external requests are normal

*Answer:* A. That the server fetches attacker-supplied URLs, which may be intended; impact depends on what else it can reach. PortSwigger notes an external interaction doesn't always indicate a vulnerability. For a webhook it is the feature. The finding needs impact: reaching internal services, reading responses, or bypassing a restriction.

## Lesson 12: Chaining low findings into real impact

Many findings are harmless alone and serious together. Programmes rate each report by the impact it demonstrates, so a tester who can show how small pieces combine turns three ignored reports into one that gets fixed fast.

Tiny example. An open redirect (a link on the real site that forwards anywhere) is usually low priority. An OAuth login that accepts any redirect path on that same site is a configuration weakness. Together, the authorization code from a victim's login can be carried to an attacker's server: the prerequisite API course showed exactly this path for redirect URIs and open redirectors.

**How programmes rate the pieces.** Bugcrowd's VRT (Vulnerability Rating Taxonomy) gives a baseline "technical severity of the vulnerability on a P1 (Critical) to P5 (Informational) scale", and notes context can change it. In the current release:

- Self-XSS (XSS, cross-site scripting, that runs only in your own account), reflected or stored: **P5**
- Open redirect, GET-based: **P4**
- SSRF, external DNS query only: **P5**
- SSRF, internal secrets exposure: **P2**
- IDOR that views non-sensitive information: **P5**

Shopify's policy states the payoff for chaining: "We reward researchers based on the scenario that yields the highest overall severity score, provided that the scenario is plausible and directly linked to the root issue."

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

Reading the output: account takeover is reachable because each step supplies what the next one needs. The last link matters: PKCE (Proof Key for Code Exchange, from the API course) binds the code to the login attempt that created it, so a stolen code cannot be redeemed without that attempt's secret verifier. The self-XSS stays stranded: it needs the victim to be logged into the attacker's account (a login CSRF), and no finding supplies that. If you later find a login CSRF, rerun the search; the self-XSS may become worth reporting.

**Real chains from this track:**

- **Facebook View As, 2018** (from the prerequisite API course): three bugs in View As and the video uploader combined to put another user's access token into the page.
- **Shopify Exchange, 2018** (last lesson): a rendering feature, a metadata service that answered an old API version, and node credentials in instance attributes.
- **GitLab, 2020** (HackerOne report 827052, CVE-2020-10977): moving an issue between projects copied attached files without validating their path, so a traversal in the file reference copied arbitrary server files into the destination project. NVD (the US National Vulnerability Database) says GitLab 8.5 to 12.9 were affected, and the report's impact section explains why an arbitrary file read is serious: it reaches "tokens, private data, configs" on the server, secrets that open further doors.

**Chaining within the rules.** Each link must be demonstrated on your own accounts and data. Stop at the first step that proves the end state, and describe the rest; GitLab's rule is to stop and report if the only way to show impact is disruptive. With leaked credentials, Shopify allows only authenticating "and then immediately deauthenticating - without exercising any functionality", and GitLab says not to "create additional access credentials using the leaked one", adding: "We will determine impact ourselves and award for the maximum impact we uncover."

**Defender view.** Chains are an argument for fixing cheap, low findings. Every link above was individually unremarkable; removing any one breaks the chain. When triaging a low report, ask what it would *give* an attacker who has other footholds, and fix the cheap ones by default.

> **key:** Rate findings by what they let an attacker do next, and prove chains with your own accounts up to the first step that shows the end state. Defenders: one broken link breaks the chain, so fix the cheap links.

**Quiz:** You found a self-XSS in your own profile and nothing else. How should you treat it in a bounty?
A. Report it as high severity because XSS is serious
B. Exploit it against real users to prove impact
C. Ignore XSS entirely
D. Note it, keep looking for a way to get it into another user's session (such as login CSRF), and report only if a plausible chain exists

*Answer:* D. Note it, keep looking for a way to get it into another user's session (such as login CSRF), and report only if a plausible chain exists. Self-XSS is P5 in the VRT because only you are affected. It becomes meaningful only with a step that delivers it to a victim. Testing that on real users is never acceptable; you demonstrate with two test accounts.

**Quiz:** Why did Shopify pay the Exchange SSRF report as a core remote code execution, even though the screenshot service itself was minor?
A. Because all SSRF is paid at the maximum
B. Because the demonstrated chain reached containers in a subset with access to some core data and systems
C. Because the researcher asked for more
D. Because the report was public

*Answer:* B. Because the demonstrated chain reached containers in a subset with access to some core data and systems. Shopify's summary says it awarded the report as a core RCE since some applications in that subset had access to core data. Rewards follow demonstrated, plausible end states linked to the root issue.

## Lesson 13: Reading a programme policy: scope, rules and safe harbour

In a bounty, the policy page replaces the pentest contract. It says which assets you may test, which kinds of findings count, how you must behave, and what legal protection you get in return. Reading it closely is part of the work, every time, because policies change.

Tiny example. A shop's policy lists `*.shop.example` in scope and, further down, says testing against live merchants is prohibited. A test that changes the price on someone else's store is out of bounds even though the host is in scope. Both lines of the policy apply at once.

The parts of a typical policy, with examples from GitLab's and Shopify's HackerOne policies as published in November 2026:

- **Scope**: assets in and out. GitLab: "All GitLab Inc. products are in scope unless explicitly noted otherwise", but subdomains "running third party services are strictly out of scope".
- **Ineligible findings**: classes the programme will not accept. GitLab's list includes automated scanning reports, missing security headers and cookie flags, "CSRF without any security impact", and most denial of service.
- **Rules of engagement**: GitLab requires test accounts registered with your HackerOne alias, asks you to note your IP addresses, and requires a reproduction artifact (screen capture, video or logs) with every report. Shopify: "Only test against stores you created".
- **Rewards and severity**: how the programme scores (both use CVSS calculators) and pays.
- **Disclosure**: Shopify: "Do not disclose issues publicly before resolution or without permission."

**Safe harbour** is the clause that turns good-faith testing into authorised testing. disclose.io, an open project that publishes model policy text, defines it as language that "lets people acting in good faith, as the recipient defines it, report security issues without fear of legal repercussions". Its bug bounty template says research conducted under the policy is considered:

- "Authorized concerning any applicable anti-hacking laws", with a promise not to "initiate or support legal action against you for accidental, good-faith violations";
- authorised under anti-circumvention laws;
- exempt from the terms of service where they would interfere with research;
- "lawful, helpful to the overall security of the Internet, and conducted in good faith".

In return it expects you to report promptly, avoid privacy violations and disruption, use only official channels, test only in-scope systems, use only accounts you own, limit data access to the minimum needed for a proof of concept, "cease testing and submit a report immediately if you encounter any user data", and "not engage in extortion".

**What safe harbour does not cover.** The template is explicit: it "applies only to legal claims under the control of the organization participating in this policy, and ... the policy does not bind independent third parties". A shop cannot authorise you to test its payment provider, its CDN or the vendor that runs its status page. For vulnerabilities found in out-of-scope systems, the template's advice is to report them "to the appropriate vendor or applicable authority", not to test further.

A **VDP** without rewards should carry the same protections; the course *Secure SDLC, code review and vulnerability management* (lesson "Security champions, bug bounties and disclosure programmes") covers how organisations write one. To find a policy at all, check the site's `security.txt` file (RFC 9116, from *Security from zero*).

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
*The questions a policy answers, in the order to ask them. Seeing user data overrides everything else. Real output.*

**Animation: May I run this test?**
1. Start with the asset: is it listed in scope, and not carved out as vendor-hosted? If not, the answer is no, however interesting it looks.
2. Then the action: is this kind of test, such as denial of service or social engineering, banned by the policy?
3. Then the data: does the test touch only accounts and objects you created? Other users' stores, projects or accounts are off limits.
4. Only then is it a yes. And at any moment, seeing real user data means stop and report, keeping only the minimum that proves the issue.

**Defender view (the programme's side).** A policy is only as good as its clarity. Ambiguous scope produces both out-of-scope testing and good researchers staying away. Publish exactly which assets are in scope, which are third-party, which findings you do not want, a test-account method that lets your SOC recognise researchers, and a safe-harbour clause. Then honour it: the value of safe harbour is the programme's track record of not threatening good-faith reporters.

> **key:** Scope, rules and safe harbour are read together: an in-scope asset tested with a banned method, or with someone else's account, is outside the protection. Safe harbour never extends to third parties the programme does not control.

**Quiz:** A shop's policy has a strong safe-harbour clause. During testing you find its checkout calls a payment provider's API. Does the shop's safe harbour cover testing that API?
A. No; safe harbour covers only claims the shop controls, so the provider's own policy decides
B. Yes, because it is part of the checkout
C. Yes, if you use your own account
D. Only if the bug is critical

*Answer:* A. No; safe harbour covers only claims the shop controls, so the provider's own policy decides. The disclose.io template says safe harbour applies only to legal claims under the participating organisation's control and does not bind independent third parties. The payment provider must authorise testing of its own systems.

**Quiz:** Which of these would most likely void the protection of a disclose.io-style safe harbour?
A. Reporting a bug within a day of finding it
B. Telling the company you will publish the data you downloaded unless they pay
C. Using two test accounts you created
D. Asking the programme whether an asset is in scope

*Answer:* B. Telling the company you will publish the data you downloaded unless they pay. The template's expectations include 'do not engage in extortion' and minimal data access. Demanding payment under threat is outside good faith and outside the policy.

## Lesson 14: Case: Uber 2016, when a bug bounty was used to hide a breach

A bug bounty is a way to *invite* testing before it happens. In 2016 Uber's security leadership used its bounty programme the other way round: to relabel a breach, after the fact, as research. The criminal case that followed is the clearest statement there is of where the line between research and crime sits. The facts here come from the US Court of Appeals for the Ninth Circuit's opinion in *United States v. Sullivan* (amended November 2025).

Tiny example of the line. A researcher who reads one record from their own test account to prove an access bug, then reports it, acted inside a published policy. Someone who downloads millions of records first and then asks for money acted outside any policy, and no later paperwork changes that.

**The facts, per the court.** In 2014 Uber was breached through an AWS key exposed in code on GitHub, and the US Federal Trade Commission (FTC) investigated its data security. Joseph Sullivan became Uber's chief security officer in 2015 and was closely involved in the FTC response, presenting to FTC staff and testifying, including about encryption.

In October 2016 hackers got into Uber's private GitHub account, found AWS keys again and downloaded data, including the names, email addresses and phone numbers of about 57 million riders and drivers and the driver's licence numbers of some 600,000 drivers. No one told the FTC. Instead, Sullivan and a group of staff tracked the hackers down and pressured them into a non-disclosure agreement (NDA) that "purported to re-characterize the hack as 'research' into 'vulnerabilities' under Uber's Bug Bounty Program". Uber paid them USD 100,000 "in exchange for their signatures on an NDA and an agreement to delete the downloaded data". The NDAs were first signed with the hackers' pseudonyms, and later re-signed with their real names.

**Animation: Uber 2016: the breach, the relabelling and the courts**
1. October 2016: hackers use AWS keys found in Uber's private GitHub account to download data. Nobody authorised this access in advance.
2. Uber's security leadership finds the hackers, pays USD 100,000 through the bounty programme and gets an NDA calling the hack 'research'.
3. The FTC, already investigating Uber's data security, is not told.
4. Late 2017: a new CEO learns the truth, fires Sullivan and discloses the breach. The FTC then revises its complaint and withdraws its original consent agreement.
5. October 2022: a jury convicts Sullivan of obstruction and misprision of a felony (concealing a felony).
6. March 2025: the Ninth Circuit affirms (amended November 2025). 29 June 2026: the Supreme Court denies review. The conviction stands.

**Why the bounty label did not work.** Sullivan argued that Uber's later authorisation, through the NDA, made the hackers' access authorised, so there was no felony to conceal. The court rejected this: under the US Computer Fraud and Abuse Act (CFAA), "an actor's authorization, or lack thereof, is assessed at the moment of access", and the hackers' conduct "could not be laundered through Uber's post hoc authorization".

The court also explained why the opposite rule would harm bounty programmes. If terms could change after the fact, "a good-faith researcher who had accessed a computer yesterday while authorized could have that access retroactively deauthorized today", and post hoc authorisation "could encourage extortionary schemes: hackers could download sensitive data, demand a data ransom, and then insist that the company alter its bug bounty program terms to retroactively immunize their conduct."

**Outcome.** Wired reported the guilty verdict in October 2022. The Ninth Circuit affirmed in March 2025 and amended its opinion in November 2025, and the US Supreme Court's docket shows the petition for review denied on 29 June 2026.

**What separates research from extortion**, drawn from the opinion and the disclose.io terms:

- **Permission exists before access**, in a published policy whose scope covers what you touched.
- **Data access is minimal**: enough to prove the bug, never a bulk download.
- **The report comes first and unconditionally.** No demand, no deadline tied to payment, no threat to publish.
- **Payment is the programme's decision** under its published rules, made after validation.

**Defender view.** A bounty programme is not an incident response tool. When someone outside the rules has taken data, it is a breach: it goes to incident response, legal and, where required, regulators and affected people, on the clocks that apply. The prerequisite path did not cover breach-notification law; the course *Risk, governance and compliance for engineers* tells this case from the governance side.

> **warn:** Authorisation is judged at the moment of access. A policy published afterwards, an NDA or a bounty payment cannot make earlier unauthorised access legal, for the person who took the data or for the company that tries to relabel it.

**Quiz:** A person emails a company: 'I downloaded your customer table. Pay me through your bug bounty and I will delete it.' Under the Ninth Circuit's reasoning, would paying them through the bounty make their access authorised?
A. Yes, bounty payments create authorisation
B. Only if they sign an NDA
C. No; authorisation is assessed at the moment of access, and post hoc approval cannot launder it
D. Only if the data is deleted

*Answer:* C. No; authorisation is assessed at the moment of access, and post hoc approval cannot launder it. The court held that authorisation is judged at the time of access and that Uber's post hoc NDA could not retroactively authorise the hackers. This is extortion and a breach, to be handled by incident response and legal.

**Quiz:** Why did the court say retroactive authorisation would also hurt honest researchers?
A. It would make bounties more expensive
B. Researchers would be paid less
C. It would require researchers to sign NDAs
D. If terms could change after the fact, permission a researcher relied on could be withdrawn retroactively, creating legal uncertainty

*Answer:* D. If terms could change after the fact, permission a researcher relied on could be withdrawn retroactively, creating legal uncertainty. The opinion notes that a researcher authorised yesterday could be retroactively deauthorised today, and that this uncertainty could deter participation in bounty programmes.

## Lesson 15: Writing a report that gets triaged, fixed and paid

The report is the only part of your work the programme sees. A triager who cannot reproduce it in a few minutes will ask questions or close it; an engineer who cannot find the cause will patch a symptom; a manager who cannot see the impact will schedule it for later. WSTG's reporting chapter puts it bluntly: "The quality of the technical testing is completely irrelevant if the client can't understand your findings."

Tiny example. "IDOR on /docs" is a title. "Any user can delete another user's documents (DELETE /docs/{id})" is a finding: what, where and why it matters, before anyone opens the body.

WSTG's chapter is built for consultancy reports and says it "may be overkill for internal or bug bounty reports". A bounty report keeps the core of a finding and drops the rest:

- **Title**: impact plus location.
- **Summary**: two or three sentences on the cause.
- **Steps to reproduce**: numbered, exact, with your own accounts, so a triager can repeat them without guessing.
- **Impact**: what an attacker gains, in the programme's terms (whose data, what action, how many users), stated plausibly, not maximally.
- **Evidence**: requests and responses, a screen recording; GitLab now requires a reproduction artifact with every report, citing "an increase in low-quality AI-generated submissions".
- **Severity with reasoning**, and a **suggested fix**.

Public reports follow this shape. GitLab report 827052 (2020) used the headings Summary, Steps to reproduce, Impact, "What is the current bug behavior?" and "What is the expected correct behavior?", plus the output of GitLab's environment checks.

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
*A bounty report for the lesson 9 bug, written to be reproduced from the text alone. Markdown, as most platforms accept it.*

**Animation: Each part of the report answers one reader**
1. The triager reads first and asks one question: can I reproduce this? Steps and evidence answer it.
2. The engineer asks where the cause is. The summary names the endpoint and the missing check; the suggested fix points at the code path.
3. The security lead asks how bad it is. Title, impact and severity with reasoning answer that, and decide priority and reward.

**Severity: argue, do not inflate.** Programmes score findings themselves. GitLab's severity comes from a CVSS calculator applied by a "Bug Bounty Council", and it notes that "any vulnerability that requires an account will not be scored with 'Privilege Required: None'". Give your own CVSS reasoning (from *Security from zero*) and accept that the programme decides. Inflated severity costs trust; under-explained impact costs money.

The Shopify Exchange report shows both sides. The report page records a team-assigned rating of medium (6.9) for that asset, yet Shopify paid USD 25,000 as a core RCE because the researcher demonstrated, carefully and with redacted evidence, what the bug reached.

**What never goes in a report:** other people's personal data (prove with your own); live secrets in clear text (redact, or show only enough characters to identify them, then tell the programme to rotate); and anything that turns the report into a ready-made weapon beyond what reproduction needs. Steps to reproduce should work against the reported bug on your test accounts, not be a mass-exploitation tool.

**Outcomes and duplicates.** Expect states such as Resolved, Duplicate, Informative and Not Applicable. Duplicates are decided by root cause: Shopify closes multiple reports sharing a root cause as Duplicate, and GitLab rewards the first report validated for a fix. Report as soon as you have validated the bug; Shopify's rules require it.

**Defender view (the receiving side).** Publish response targets and keep them. GitLab's programme aims for a first response within 1 business day, triage within 5 business days and bounty payment 5 to 45 business days after triage. A well-written report is also your fastest path from finding to fix: route the summary and suggested fix straight to the owning team's tracker.

**Predict:** Your report's impact section says 'An attacker could take over every account on the platform', but you only showed that your second test account can read your first account's order history. What will a triager do?

*Answer:* Most likely downgrade the severity and trust the rest of the report less. Impact must follow from what you demonstrated plus plausible, stated assumptions: here, reading other users' order histories (with how ids are assigned and what fields are exposed). If you believe a takeover is possible, show the missing link on your own accounts or describe it explicitly as a hypothesis. Shopify's wording is the standard: the highest-severity scenario that is plausible and directly linked to the root issue.

> **key:** Write for three readers: the triager reproduces, the engineer fixes, the lead prioritises. Exact steps with your own accounts, evidence, plausible impact, reasoned severity, a suggested fix, and no one else's data.

**Quiz:** Which step-to-reproduce line is best?
A. Change the id to someone else's and you will see their data
B. Run my script against all ids from 1 to 100000
C. As account B (created with my alias), send GET /api/orders/1044, an order created by my account A; response 200 contains A's address
D. See attached screenshot

*Answer:* C. As account B (created with my alias), send GET /api/orders/1044, an order created by my account A; response 200 contains A's address. It names the identity, the exact request, the object's owner (also you) and the observable result. Changing to 'someone else's' id touches other users, a script over all ids is mass access, and a bare screenshot gives the triager nothing to repeat.

**Quiz:** A programme scores your finding lower than you expected. What is the most effective response?
A. Explain, on the report, the specific impact or CVSS metric you think was misjudged, with evidence, and accept the final decision
B. Publish the bug to pressure them
C. Open a support ticket with the company
D. Submit the same bug again as a new report

*Answer:* A. Explain, on the report, the specific impact or CVSS metric you think was misjudged, with evidence, and accept the final decision. Programmes like GitLab let reporters raise concerns about a metric on the report itself, while the final decision rests with them. Going around the report, publishing or resubmitting breaks the rules.

## Lesson 16: Coordinated disclosure: when and how to publish

After the fix comes the question of telling the world. Publishing helps other defenders learn and builds your reputation; publishing too early, or carelessly, helps attackers. **CVD** (coordinated vulnerability disclosure) is the practice of the finder, the vendor and sometimes a coordinator agreeing on what is published, and when.

Tiny example. Your report on a shop's access bug was resolved on day 47. You would like to write it up. Whether you may, and when, depends on the programme's disclosure setting, not on your wish, and the write-up must not hand anyone a working attack on customers who have not yet updated.

The CERT/CC (the CERT Coordination Center at Carnegie Mellon University's Software Engineering Institute) publishes the *CERT Guide to Coordinated Vulnerability Disclosure*. Its principles include **reduce harm**, **presume benevolence**, **avoid surprise** and **incentivize desired behavior**. It names the roles **finder/reporter**, **vendor**, **deployer** (who must install the fix) and **coordinator**, and the phases: discovery, reporting, validation and prioritization, remediation, public awareness and deployment.

The guide's framing of the whole process: participants keep asking "What actions should I take in response to this knowledge? Who else needs to know what, and when?" until the answers are "nothing, and nobody".

**Timelines in practice:**

- **Bounty platforms.** HackerOne's disclosure guidelines: on programmes with its default setting, "if neither party raises an objection, the contents of the Report will be made public within 30 days if the Report state is 'Resolved'". Reports closed in other states need mutual agreement. As a last resort, if a security team ignores a disclosure request for 180 days despite follow-up at least every 30 days, the reporter may disclose unless the policy forbids it. Any disclosure "cannot include third-party confidential or personal information".
- **Deadline policies.** Google Project Zero (Google's bug-hunting team) has a "Full X" policy: details are published X days after the vendor is notified, "regardless of when the vulnerability is fixed". X was 90 in late 2026, with announced cuts to 60 on 2 February 2027 and 30 on 3 January 2028; vulnerabilities exploited in the wild are disclosed after 7 days.
- **Programme rules win.** Shopify forbids public disclosure "before resolution or without permission"; the disclose.io template asks for at least a stated number of days.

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
3. HackerOne default: the report becomes public within 30 days after it is marked Resolved, here by day 77, unless either side objects.
4. If exploitation in the wild is seen, Project Zero's clock shortens to 7 days: users then need the details to defend themselves.

**Writing it up.** A good public write-up teaches the bug class and the fix. Before publishing: have permission under the programme's rules; give deployers time if the product is installed software rather than a website (GitLab assigns CVE identifiers to vulnerabilities in its products, as *Security from zero* described, so its self-managed customers can track the fix; report 827052 became CVE-2020-10977); redact secrets, internal hostnames and other people's data, as the disclosed Shopify report does with blacked-out tokens and keys; and describe impact without a copy-paste attack on unpatched users.

**Defender view.** Plan disclosure as part of the fix: when the patch ships, publish an advisory with affected versions, fixed versions and detection hints, credit the finder if they agree, and coordinate with any researcher write-up so that deployers hear from you first. That is the CERT principle "avoid surprise" in practice. Some finders announce early: Project Zero lists the vendor, product and report date of each bug soon after reporting, with no details until the deadline.

**Practise this course legally.** Test only systems you own or have written permission to test.

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free labs for every bug class in this course, built for Burp; the path to the [BSCP](https://portswigger.net/web-security/certification) exam.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): run it locally and work through it with the WSTG checklist, a proxy and two accounts.
- [Hack The Box](https://www.hackthebox.com/) and [TryHackMe](https://tryhackme.com/): guided web and enumeration rooms, many free.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF): free challenges from Carnegie Mellon's CyLab.
- Run your own instance of open-source software that has a public bounty: GitLab encourages research on its local GitLab Development Kit, with no rate limits.

For each lab, write one report in the lesson 15 format and one defender note: which log line would have shown your test.

> **key:** Publish when the rules allow, after deployers can protect themselves, with secrets and other people's data removed. The goal of disclosure is to reduce harm, not to prove you were first.

**Quiz:** Your report was marked Resolved on a HackerOne programme with the default disclosure setting, and the programme objects to publication. What now?
A. Publish anyway after 30 days
B. Publish on your own blog instead of HackerOne
C. Wait 7 days and publish
D. Do not publish; under the default setting an objection stops automatic disclosure, so discuss a timeline with the programme

*Answer:* D. Do not publish; under the default setting an objection stops automatic disclosure, so discuss a timeline with the programme. The default makes the report public within 30 days only if neither party objects. With an objection, you negotiate; the 180-day last resort applies only when a team does not respond at all, and only if its policy allows.

**Quiz:** Under a Full 90 policy, a vendor ships a fix on day 20. When are the details published (assuming no exploitation in the wild and no vendor request)?
A. Day 20
B. Day 50
C. Day 90
D. Never

*Answer:* C. Day 90. Full X means publication X days after notification regardless of when the fix ships, so day 90. Earlier publication happens if the vendor requests it, if the bug is exploited in the wild (7 days) or if details become public elsewhere.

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
