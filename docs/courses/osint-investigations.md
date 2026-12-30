# OSINT: open-source intelligence, done ethically

Open-source investigation for defence, threat intelligence and verification: ethics and law first, collection plans, search operators, metadata, geolocation, shadows, archiving, and the MH17 and Parler cases.

Security · Foundation · 15 lessons · about 175 minutes · https://devdump.katkode.com/courses/osint-investigations

Why it matters: Recon for pentest and TI; SANS SEC497, TraceLabs; OSINT is a named roadmap.sh topic.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain what OSINT is and apply the Berkeley Protocol's open, closed and restricted tests to a source
- Apply legal, authorisation and ethics gates before collecting, and explain why public is not permitted
- Write a collection plan and use search operators and RDAP to map your own organisation's footprint
- Read and strip photo metadata, and verify an image with provenance checks and perceptual hashing
- Geolocate a scene by eliminating candidates, and compute a time window from a shadow's length and direction
- Preserve online evidence with captures, hashes and collection records that survive scrutiny
- Explain how predictable IDs, missing rate limits and metadata enabled the Parler archive, and fix them
- Shrink your own and your organisation's footprint, including breach checks that use k-anonymity

## Lesson 1: What OSINT is, and what it is for

**OSINT** stands for **open-source intelligence**. *Open source* here is the intelligence world's phrase, not the software one: it means information gathered openly, from sources anyone can reach, rather than by secret means. A 2008 Congressional Research Service (CRS, the US Congress's in-house research office) report, *Open Source Intelligence (OSINT): Issues for Congress*, puts it as information "derived from overt, non-clandestine or non-secret, rather than hidden or covert collection".

Tiny example: your company's security team wants to know which of its own servers the whole internet can see. Nobody hacks anything. They read public certificate logs, public DNS and a search engine, and write down what a stranger could learn. That is OSINT, done for defence.

Public information only becomes *intelligence* when it answers a question someone needs answered. The US statutory definition quoted in the CRS report says open-source information becomes intelligence when it is "collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement". An **intelligence requirement** is that question, written down before anyone starts searching.

The idea is old. The CRS report notes that the Foreign Broadcast Information Service (FBIS), which monitored foreign radio and press, provided open-source products to the US government from February 1941; it was folded into a new National Open Source Center in November 2005. It also records the analyst Sherman Kent's estimate that in peacetime 80 percent of what policymakers needed was available publicly.

**Where the line between open and closed sits.** The **Berkeley Protocol on Digital Open Source Investigations** (UN Office of the High Commissioner for Human Rights with the Human Rights Center at UC Berkeley School of Law, 2022) is the main professional standard for this work, and this course leans on it throughout. Its tests:

- **Open source**: anything "any member of the public can observe, purchase or request without requiring special legal status or unauthorized access".
- **Closed source**: restricted or legally protected information, such as records obtained by a court order. Information gathered by *talking to* someone online is also closed source.
- **Leaked or hacked data** is technically public once posted, but "there may nevertheless be legal and ethical restrictions" on using it.

**Animation: Sorting sources with the Berkeley Protocol's tests**
1. The tests run in order. Unauthorised access is checked first because nothing else matters if getting the data would be a crime.
2. An annual report passes every test: anyone can read it. Open source.
3. Court-ordered records need special legal status; chatting to an employee means interacting with a person. Both are closed source.
4. A hacked database posted online is public, but its use is restricted by law and ethics. Guessing a password is unauthorised access, so it is off limits entirely.

**Who uses OSINT, legitimately.**

- **Defenders**: mapping your own organisation's exposure (attack surface discovery) before an attacker does.
- **Threat intelligence analysts**: tracking adversaries' public infrastructure and claims (see the course *Cyber threat intelligence*).
- **Journalists and human rights investigators**: verifying videos and claims, as Bellingcat, an independent investigative collective founded in 2014, did for the downing of flight MH17 (lesson 11).
- **Penetration testers**: the recon phase of an authorised test (see *Penetration testing methodology and recon*).

Attackers use the same techniques for reconnaissance. The difference is not the technique but the purpose, the permission and the harm, which is why the next lesson comes before any technique.

> **warn:** OSINT is not "anything on the internet is fair game". Collecting and combining public facts about a private person to expose, harass or locate them is **doxxing** (publishing documents and personal details about someone) and can be a crime and is always a harm. This course does not teach it.

> **key:** OSINT = public sources + a written question + analysis that answers it. Public does not mean permitted: the Berkeley Protocol separates open, closed, and open-but-restricted information.

**Quiz:** Under the Berkeley Protocol, which of these is closed-source information?
A. A company's published annual report
B. A satellite image anyone can buy from a commercial provider
C. Details an investigator learns by messaging an employee on a social network
D. A public video on a video-sharing site

*Answer:* C. Details an investigator learns by messaging an employee on a social network. The Protocol treats information acquired "through communication with" internet users as closed source. Buying satellite imagery is fine: open source includes what the public can purchase.

**Quiz:** Public information becomes intelligence, in the statutory definition, when it...
A. is collected and delivered to address a specific requirement in time to be useful
B. is classified by a government agency
C. comes from at least three independent sources
D. is gathered with automated tools

*Answer:* A. is collected and delivered to address a specific requirement in time to be useful. The definition ties intelligence to timely delivery to an appropriate audience for a specific requirement. Classification, source counts and automation are not part of it.

## Lesson 2: Ethics and law first: public is not the same as permitted

Before any technique, the limits. Three questions come first, every time: **Is it legal?** **Am I authorised?** **Is it ethical?** The course *Cyber law, ethics and the security researcher* covers the law in depth; this lesson sets out what matters for OSINT.

Tiny example: a colleague asks you to "quickly find out where the customer who left that angry review lives". Every individual fact may be findable. Putting them together for that purpose is profiling a private person with no legitimate reason, and it could put them in danger. The answer is no.

**Data protection law still applies to public data.** The UK regulator, the Information Commissioner's Office (ICO), says plainly: "The fact that personal data is publicly available does not mean that individuals no longer have the right to be informed", and lists social media and Companies House among such sources. Under the GDPR (General Data Protection Regulation, the EU law the UK kept as UK GDPR), collecting personal data needs a purpose and a lawful basis, whatever the source.

The Berkeley Protocol's **legality** principle says the same: "Even though information may be publicly available, it does not mean that there are no privacy implications in its collection and use." It also warns about the **mosaic effect**: pieces that are harmless alone can identify or expose someone when combined. The course *Privacy engineering* shows this mechanism in its linking-attack lessons.

**The Berkeley Protocol's ethical principles**, in short:

- **Dignity**: protect the safety of witnesses, victims and even the accused; do not show more suffering than needed.
- **Humility**: know your limits, and take responsibility for errors: correct them, or report them to those who can limit the harm.
- **Inclusivity**: bring in perspectives beyond your own.
- **Independence**: avoid conflicts of interest.
- **Transparency**: avoid misrepresentation. The Protocol notes that joining closed groups "under false pretences" may violate privacy and taint an investigation.

Its methodological principles add **accuracy** (no overstated conclusions) and **data minimisation**: collect only what is "justified for an articulable purpose", "necessary" and "proportional". So it favours itemised, manual collection over bulk, automated collection, while noting automation may be appropriate in some cases.

**Animation: An ethics gate that runs before any collection**
1. First gate: is there a written requirement? A request with no documented purpose stops here.
2. Mapping your own exposure passes every gate: written purpose, a mandate from the organisation, no private person targeted, no deception.
3. Finding where an ex-customer lives fails at the very first gate. It would also fail the private-person gate: there is no lawful basis to profile them.
4. Verifying a viral video is legitimate, but publishing a wrong verdict could hurt people, so a second reviewer is required first.

**Case: the Boston Marathon bombing and Reddit, April 2013.** After the bombing, users of Reddit (a discussion site) ran a thread to identify the bombers from public photos. As the BBC reported on 23 April 2013, it "wrongly named several people as suspects", including a 17-year-old and a missing 22-year-old. That person's family had to suspend the Facebook page they had set up to find them because of the amount of negative comments they received. Reddit published a public apology saying that some activity on the site "fuelled online witch hunts and dangerous speculation which spiralled into very negative consequences for innocent parties."

Nobody hacked anything. Every input was public. The harm came from identifying people from images without training, without verification and without restraint, which the Berkeley Protocol warns about directly: lay identification of people "can be inaccurate, prejudicial and/or otherwise problematic".

**Animation: How public speculation became harm in 2013**
1. Public photos from a public event: open-source material, nothing wrong yet.
2. A crowd starts matching faces to people with no training and no requirement beyond curiosity.
3. Names get attached to guesses. Without verification, a guess looks like a finding.
4. Amplification spreads the false names faster than corrections; innocent people and their families bear the cost.
5. Where the gates would have stopped it: no mandate to identify anyone, no verification, no review before publishing. Identification belonged with investigators and forensic experts.

> **warn:** Red lines in this course: no locating, profiling or tracking of specific private individuals; no misrepresentation to get access; no use of credentials or data from breaches; no publishing of personal details. Worked examples use your own organisation, a fictional company (Northwind, under the reserved `.example` domain) or public institutions and already-public cases.

> **key:** Ask legal, authorised, ethical before every task. Public data is still personal data; combining it can create a harm none of the pieces had alone.

**Quiz:** Why does the ICO say public availability does not end data protection duties?
A. Because public data is always copyrighted
B. Because individuals keep rights such as being informed even when their data was public
C. Because only governments may collect public data
D. Because the GDPR bans all web searches about people

*Answer:* B. Because individuals keep rights such as being informed even when their data was public. The ICO's guidance: publicly available personal data still carries the right to be informed (unless an exception applies), and collection still needs a lawful basis. It does not ban searching; it regulates processing.

**Quiz:** In the 2013 Reddit case, which missing control would have prevented the harm most directly?
A. A faster website
B. Using more photos
C. Better image resolution
D. Not publishing identifications without a mandate, expert verification and review

*Answer:* D. Not publishing identifications without a mandate, expert verification and review. The harm came from naming people on unverified guesses. More or sharper photos would have produced more confident wrong guesses; the fix is process: mandate, verification by qualified people, review before publication.

## Lesson 3: Requirements and collection plans: decide before you search

Searching without a question produces a pile of facts and a privacy problem. Professionals start with **requirements** (the questions) and a **collection plan** (which sources answer which question, under what legal basis, kept for how long).

Tiny example: Northwind's security lead asks, "What could an attacker learn about our VPN from public sources?" That one sentence rules things in (certificate logs, search engines, the company's own documents) and rules things out (employees' private social media, family members, home addresses).

The Berkeley Protocol describes six phases that repeat as new leads appear: **online inquiry** (searching), **preliminary assessment** (is this relevant and reliable enough to keep?), **collection**, **preservation**, **verification** and **investigative analysis**. It asks investigators to "document their activities during each phase".

The intelligence cycle (direction, collection, processing, analysis, dissemination, feedback; the course *Cyber threat intelligence* covers it) is the same loop seen from the customer's side. Here the emphasis is on the investigator's discipline: write the plan, follow it, and record deviations.

**Animation: The Berkeley Protocol's investigation cycle**
1. A written requirement starts the cycle. Everything later is judged against it.
2. Online inquiry finds candidate material; preliminary assessment discards what is irrelevant or unreliable before it is collected (data minimisation).
3. Collection and preservation capture what passed, with hashes and a record of who, when and how (lesson 12).
4. Verification and analysis test the material and answer the requirement. New leads send you back to inquiry, inside the same plan.

**A collection plan** is a table. For each requirement: the sources, the legal basis for using them, what exactly will be kept, and for how long. Writing the legal basis forces the question early. Writing a retention period stops an investigation's evidence folder becoming a permanent dossier.

**Grading what comes back.** Each source gets a reliability judgement and each item a credibility judgement. The course *Cyber threat intelligence* teaches the Admiralty code for this; the Berkeley Protocol adds questions specific to online material, such as whether the source's posting history fits who they claim to be, and whether you have found the *first copy found online* or a later repost.

**Animation: Checking a collection plan before work starts**
1. Two requirements about Northwind's own systems name a legal basis and a retention period.
2. The third asks what data brokers sell about the chief executive. That can be legitimate executive protection, but only with the executive's agreement and a lawful basis, and the plan has neither yet.
3. The check refuses to start until the gap is filled. Cheap to fix now; expensive to explain after the data is collected.

> **tip:** Write stop conditions into the plan: "if a source exposes a private individual's personal details, do not collect them; note the exposure and move on". Deciding this in advance is easier than deciding mid-search.

**Predict:** You are reviewing Northwind's exposure and find a public spreadsheet listing every employee's personal mobile number. Your requirement is about the VPN. What do you collect?

*Answer:* **Only the fact of the exposure, not the data.** Record the URL, the time, that it contains personal phone numbers, and report it to be taken down; do not download or copy the numbers. Data minimisation says collect only what the requirement needs, and the finding here is "this file is exposed", which needs no copy of the contents. Many organisations' rules also require you to report personal data exposure to their privacy or data protection officer.

> **key:** No requirement, no collection. A plan that names sources, legal basis and retention keeps an investigation focused, defensible and small.

**Quiz:** Why does the Berkeley Protocol favour itemised, manual collection over bulk automated collection by default?
A. It follows from data minimisation: collect only what is relevant to the investigation
B. Automated tools are illegal
C. Courts refuse all evidence collected by scripts
D. Manual collection is faster

*Answer:* A. It follows from data minimisation: collect only what is relevant to the investigation. Data minimisation favours collecting only relevant items; the Protocol notes automation "may be appropriate in some cases" and that automated tools must be explainable in court, so it is not banned.

**Quiz:** In the Berkeley Protocol's cycle, what is the preliminary assessment for?
A. Writing the final report
B. Publishing early results
C. Deciding whether found material is relevant and reliable enough to collect at all
D. Hashing collected files

*Answer:* C. Deciding whether found material is relevant and reliable enough to collect at all. Preliminary assessment sits between inquiry and collection so that irrelevant or unreliable material is never collected. Hashing belongs to collection and preservation.

## Lesson 4: Your own footprint while investigating: OPSEC and bias

Every page you open as an investigator is a request to someone else's server, and that server keeps logs. **OPSEC** (operations security, a military term) is defined in the [NIST glossary](https://csrc.nist.gov/glossary/term/operations_security) as a "systematic and proven process by which potential adversaries can be denied information" about capabilities and intentions. For OSINT it means: know what you reveal while you look.

Tiny example: you research a phishing site that targets your company, from your work laptop, logged in to your work browser profile. The phishing operator's server logs your company's IP address and maybe your company intranet name. They now know they have been noticed.

**What a website sees when you visit**:

- Your **IP address** (Internet Protocol address: the number that identifies your connection on the internet), which often maps to your organisation.
- The **User-Agent** header: your browser and operating system.
- **Accept-Language**: your language settings.
- **Cookies** for that site: if you are logged in to it, it knows exactly who you are.
- The **Referer** header (a [misspelling of "referrer"](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referer) that became the official name): the page you came from. Modern browsers default to the `strict-origin-when-cross-origin` policy, which MDN (Mozilla's web developer documentation) [documents](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy) as sending only the origin (for example `https://intranet.northwind.example/`) to other sites, not the full path. Older clients or permissive policies send the full address.

```
# What a website's log sees when someone visits: run a tiny server
from http.server import BaseHTTPRequestHandler, HTTPServer

class Log(BaseHTTPRequestHandler):
    def do_GET(self):
        print("client:", self.client_address[0])
        print("path:  ", self.path)
        for h in ("User-Agent", "Referer", "Accept-Language", "Cookie"):
            print(f"{h}: {self.headers.get(h)}")
        self.send_response(200); self.end_headers()
    def log_message(self, *a): pass

HTTPServer(("127.0.0.1", 8099), Log).handle_request()

# In another terminal, a visit with old-style full Referer:
# curl http://127.0.0.1:8099/careers/job-1234 \
#   -H 'Referer: https://intranet.northwind.example/security/case-0042' ...

# Output:
# client: 127.0.0.1
# path:   /careers/job-1234
# User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)
# Referer: https://intranet.northwind.example/security/case-0042
# Accept-Language: en-GB,en;q=0.9
# Cookie: session=abc123
```
*A tiny local server printing what any site can log. The full Referer leaks the intranet case path; under the modern default policy only the origin would be sent, which still names your intranet.*

**Animation: One visit, seen from the other side**
1. The investigator clicks a link from an internal case page to the site under investigation.
2. The request carries headers the investigator never typed: browser, language, the page they came from.
3. The site writes all of it to its log. Its operator can read the log at leisure.
4. Defensive habit: a separate research browser profile, not logged in anywhere, links opened from a clean page, and work done from the network your organisation designates for it.

**Research environments, not fake people.** The Berkeley Protocol asks organisations to make sure equipment is "properly anonymized and non-attributable" and to run threat and risk assessments before online work. It also discusses **virtual identities** (accounts not tied to the investigator's name) for security, while its transparency principle warns about misrepresentation, such as joining closed groups "under false pretences". In this course: passive viewing of public material from a separate, non-attributable environment is fine; pretending to be someone to get access is out of scope.

**Bias is part of your footprint too.** The Protocol notes that "the browser, search engine, search terms and syntax used may lead to very different results", personalised by location and history. Run important searches in more than one engine, logged out, and record the exact query.

> **tip:** Defender's mirror: your own web logs show researchers and attackers looking at you. Referers from unusual sources, bursts of visits to old documents, or a scraper walking your sitemap are early signals worth a look by the security operations team.

> **key:** Investigating leaves traces. Use a separate, logged-out research environment, expect the other side to read its logs, and record your exact queries because results differ by engine, location and history.

**Quiz:** You open a suspicious site from a link on your company's internal case page in a modern browser with default settings. What does the site most likely receive as Referer?
A. The full internal URL including the case number
B. Nothing at all, ever
C. Your email address
D. Only the origin of the internal page, such as https://intranet.northwind.example/

*Answer:* D. Only the origin of the internal page, such as https://intranet.northwind.example/. MDN documents strict-origin-when-cross-origin as the default: cross-origin requests get only the origin (on HTTPS to HTTPS). The intranet's name still leaks, which is why research links are opened from a clean page.

**Quiz:** Which practice best fits the Berkeley Protocol's transparency principle?
A. Joining a closed group with an invented persona to read its posts
B. Viewing public pages from a non-attributable research environment without pretending to be anyone
C. Messaging staff under a false name to ask about their VPN
D. Logging in with a leaked password to see private posts

*Answer:* B. Viewing public pages from a non-attributable research environment without pretending to be anyone. Non-attribution for security is accepted; misrepresentation to gain access is what the principle warns against, and using leaked credentials is unauthorised access.

## Lesson 5: Search operators: asking a search engine precise questions

A search engine is an index: a crawler has fetched pages and stored their words, and you query the store. **Search operators** are keywords that filter that query. They never touch the target site: you are only asking the search engine what it already holds.

Tiny example: `vpn` returns pages anywhere that mention a VPN. `vpn site:northwind.example filetype:pdf` returns only PDF files on Northwind's own domain that mention it. Two operators turned a haystack into a short list.

Google's own help page, *Refine Google searches*, documents these "popular operators":

- `"exact phrase"`: match the words in that order.
- `site:` limits results to a site or domain (including subdomains).
- `-word` excludes pages containing a word.
- `filetype:` restricts to a file type, such as `pdf`.
- `before:` and `after:` filter by when documents were last updated, for example `after:2026/03/10`.

No space after the colon: `site:nytimes.com` works, `site: nytimes.com` does not. Google's Search Central documentation warns that the list `site:` returns "is not always exhaustive": absence from results is not proof that a page does not exist.

**Animation: How each operator narrows a toy index of Northwind pages**
1. A plain word matches every page that mentions it, including someone else's blog about Northwind.
2. site: keeps only hosts that are northwind.example or end in .northwind.example. The other site's blog drops out.
3. filetype:pdf drops the HTML status page.
4. -press excludes the press release, leaving the one document that matters: an internal VPN guide that should never have been public.

**Animation: Results left after each operator (toy index)**
1. Each operator is a filter applied to the previous result set. Four results, then three, two, one.

**Google hacking, or dorking.** Chaining operators to find specific kinds of sensitive files is called *Google hacking* or *dorking*. The Web Security Testing Guide of OWASP (the Open Worldwide Application Security Project, a nonprofit security community) lists it as a reconnaissance step for authorised testers and mentions collections of such queries, such as the Google Hacking Database (GHDB), whose categories include "Files containing passwords", "Sensitive Directories", "Error Messages" and "Vulnerable Servers". Its remediation advice: consider the sensitivity of design and configuration information before it is posted online, and periodically review what is already there.

That makes those categories a useful defender's checklist: each is a kind of thing that should never be indexed on your domain.

**Defender view.**

- **Prevent**: nothing sensitive in a public web root; authentication on internal documents; a review step before files go on public servers. Note that `robots.txt` asks crawlers not to index paths but protects nothing, and lists the paths for anyone who reads it.
- **Detect**: run the GHDB categories against your own domains with `site:` on a schedule, and alert on new results.
- **Respond**: remove or protect the file first, then ask search engines to refresh or remove the result and check public web archives for copies, then treat anything in it (passwords, internal hostnames) as exposed and rotate or change it.

> **warn:** Run operator searches against your own organisation or a client who has authorised it. Downloading files a search reveals, such as a password list, can itself be unauthorised access or handling of stolen data. Record that the result exists and report it.

> **key:** Operators filter the search engine's copy, not the site. They are cheap and silent, which is why defenders should run them against themselves first.

**Quiz:** A `site:northwind.example filetype:pdf` search returns nothing. What can you conclude?
A. Northwind has no PDF files on any server
B. Google has not shown any indexed PDFs for that query; others may exist or be unindexed
C. Northwind blocks Google entirely
D. The query syntax was wrong

*Answer:* B. Google has not shown any indexed PDFs for that query; others may exist or be unindexed. Google documents that site: results are not always exhaustive. An empty result is evidence about the index, not about the server.

**Quiz:** Why is the GHDB useful to a defender?
A. It lists categories of exposure to search for on your own domains and fix
B. It patches Google's index
C. It blocks dork queries against your site
D. It contains your organisation's leaked passwords

*Answer:* A. It lists categories of exposure to search for on your own domains and fix. Its categories (password files, sensitive directories, error messages) are a checklist of what should never be indexed. It does not change search engines or block anyone.

**Quiz:** You find an indexed spreadsheet of staff passwords on your company's site. What comes first?
A. Open it to check whether the passwords are current
B. Post the finding to the team chat with the link
C. Remove or protect the file, then rotate every credential it might contain
D. Ask Google to remove it, and wait

*Answer:* C. Remove or protect the file, then rotate every credential it might contain. Stop the exposure at the source, then assume the contents are compromised and rotate. Opening it spreads the data; de-indexing alone leaves the file reachable and the passwords valid.

## Lesson 6: Mapping your own organisation's public footprint

The most valuable OSINT work most security teams do is on themselves: what can a stranger learn about us without touching our systems? This is **attack surface discovery** done from the outside, and it is fully in bounds because it is your own organisation (or a client who has authorised it in writing).

Tiny example: Northwind's careers page says "we use Okta and Jira" (Okta is a sign-in service for staff accounts; Jira is a ticket tracker). That one sentence tells a phisher which login page to fake and which ticket notifications staff expect. It is not a vulnerability, but it is a fact about the attack surface someone should decide to publish on purpose.

**The main public sources about an organisation**, and what each reveals:

- **Domain registration data** via RDAP (below): registrar, creation and expiry dates, name servers.
- **DNS** (the Domain Name System): hostnames, mail and service providers.
- **Certificate Transparency (CT) logs**: public, append-only logs of the certificates that prove a website's identity for HTTPS (TLS, Transport Layer Security, is the encryption behind HTTPS). Browsers such as Chrome and Safari require publicly trusted certificates to be logged, so every hostname on one is public.
- **Search engines**: indexed documents and forgotten pages (lesson 5).
- **Code hosts** such as GitHub: configuration files and, too often, secrets in commit history.
- **Job adverts, press releases and staff posts about work**: technology stack, office locations, projects.
- **Published files**: document and photo metadata (lesson 7).

The course *Penetration testing methodology and recon* teaches DNS, CT and code-host recon step by step; this lesson adds registration data and the inventory view.

**RDAP** (Registration Data Access Protocol) replaced the old WHOIS service for registration data. Queries are plain HTTPS addresses (RFC 9082) and answers are JSON (RFC 9083), so they are easy to read with a script. ICANN (the Internet Corporation for Assigned Names and Numbers, which coordinates domain names) announced that from 28 January 2025 RDAP is "the definitive source" for generic top-level domain registration data, in place of the sunsetted WHOIS services. Many country-code domains still run WHOIS.

Personal details of individual registrants are usually redacted, so for an organisation's domains the useful fields are dates, registrar, name servers and status.

```
import json, urllib.request

# RDAP: registration data as JSON over HTTPS (RFC 9082 queries, RFC 9083 replies)
url = "https://rdap.verisign.com/com/v1/domain/example.com"
d = json.load(urllib.request.urlopen(url))

print("domain:     ", d["ldhName"])
for ev in d["events"]:
    if ev["eventAction"] in ("registration", "expiration"):
        print(f"{ev['eventAction']:12s}", ev["eventDate"][:10])
print("nameservers:", ", ".join(n["ldhName"] for n in d["nameservers"]))
print("DNSSEC:     ", d["secureDNS"]["delegationSigned"])
for ent in d["entities"]:
    name = [f[3] for f in ent["vcardArray"][1] if f[0] == "fn"]
    print(f"{ent['roles'][0]:12s}", name[0])

# Output (November 2026):
# domain:      EXAMPLE.COM
# registration 1995-08-14
# expiration   2027-08-13
# nameservers: ELLIOTT.NS.CLOUDFLARE.COM, HERA.NS.CLOUDFLARE.COM
# DNSSEC:      True
# registrar    RESERVED-Internet Assigned Numbers Authority
```
*A real RDAP query for example.com, a domain reserved for documentation (RFC 2606). DNSSEC (DNS Security Extensions: DNS answers signed so they can be checked) True means the zone is signed. For your own domains, watch expiry and name servers.*

**Animation: Northwind's footprint: sources feeding one inventory**
1. Each public source answers a different question about the same organisation.
2. Registration, DNS and certificate logs give names and providers: what exists.
3. Search engines, code hosts and job adverts give context: what leaks and what technology is in use.
4. The inventory is compared with what the organisation thinks it has. Differences become findings with owners.

**Defender view.**

- **Prevent**: one owner and an expiry alert for every domain (a lapsed domain can be registered by someone else, along with the email and trust that pointed at it); a review step for what job adverts and press releases say about internal tools; secret scanning on code hosts.
- **Detect**: run the inventory on a schedule and diff it. A new hostname in CT logs that nobody ordered, or a new public repository, is a signal to investigate.
- **Respond**: give each finding an owner and a deadline. Anything secret that was public is treated as compromised and rotated, not just deleted.

**Predict:** Northwind's RDAP record shows the main domain expires in 40 days and auto-renew is off. Is that a security finding or an admin chore?

*Answer:* **A security finding.** If the domain lapses, its website and email stop working, and someone else may be able to register it. Whoever does then receives email sent to the old addresses (including password resets) and can host pages that customers trust. Give it an owner, renew it, and turn on auto-renew and registrar locks.

> **key:** Point OSINT at yourself first. Registration data, DNS, certificate logs, search engines, code hosts and job adverts together describe what an attacker sees; an inventory diffed on a schedule turns that into findings.

**Quiz:** Why is RDAP easier to automate than the old WHOIS?
A. It requires no internet connection
B. It shows registrants' home addresses
C. Queries are HTTPS addresses and replies are structured JSON
D. It only works for .com domains

*Answer:* C. Queries are HTTPS addresses and replies are structured JSON. RFC 9082 defines queries as HTTP URLs and RFC 9083 defines JSON responses, so a script can parse fields reliably. Personal data is usually redacted, and RDAP serves many top-level domains (TLDs, such as .com or .org).

**Quiz:** A CT log shows a new certificate for `payroll-old.northwind.example` that no team requested. What should the security team do first?
A. Ignore it: certificates are public anyway
B. Treat it as a finding: find who requested it and whether the host should exist
C. Delete the CT log entry
D. Publish the hostname on social media to warn others

*Answer:* B. Treat it as a finding: find who requested it and whether the host should exist. An unexpected certificate means an unmanaged system or a mis-issuing certificate authority. CT logs are append-only, so the entry cannot be deleted; the response is to find the owner.

## Lesson 7: Metadata: what photos and documents say about themselves

**Metadata** is data about data. The Berkeley Protocol lists typical examples: "the creator of a file, its date of creation, upload data, modifications, file size and geodata." Files carry it silently, and whoever downloads the file gets it too.

Tiny example: a staff member photographs the new office kitchen for the company blog. The JPEG file records the camera model, the exact time, and the GPS position of the phone. The blog post is harmless; the file may not be.

Photos use **Exif** (Exchangeable image file format), a standard maintained by CIPA (the Camera & Imaging Products Association, the Japanese camera industry body) together with JEITA (the Japan Electronics and Information Technology Industries Association). The current edition is Exif 3.1 (CIPA DC-008, January 2026).

Inside a JPEG, Exif data sits in tagged directories called IFDs (image file directories): a main one (camera make and model), an Exif IFD (such as `DateTimeOriginal`, when the picture was taken) and a GPS IFD. Latitude and longitude are stored as three numbers (degrees, minutes, seconds) plus a reference letter: N or S, E or W.

Documents carry metadata too: office files record an author and last editor, and PDFs record the software that produced them.

```
from PIL import Image
from PIL.ExifTags import Base, GPS, IFD

# A test photo with made-up metadata (a public landmark, no person)
img = Image.new("RGB", (64, 48), "gray")
exif = Image.Exif()
exif[Base.Make], exif[Base.Model] = "ExampleCam", "X100"
exif.get_ifd(IFD.Exif)[Base.DateTimeOriginal] = "2025:06:21 14:05:09"
gps = exif.get_ifd(IFD.GPSInfo)
gps[GPS.GPSLatitudeRef], gps[GPS.GPSLatitude] = "N", (48.0, 51.0, 30.24)
gps[GPS.GPSLongitudeRef], gps[GPS.GPSLongitude] = "E", (2.0, 17.0, 40.2)
img.save("photo.jpg", exif=exif)

def to_decimal(dms, ref):
    d, m, s = (float(x) for x in dms)
    value = d + m / 60 + s / 3600
    return -value if ref in ("S", "W") else value

# Read it back, as anyone who downloads the file can
e = Image.open("photo.jpg").getexif()
g = e.get_ifd(IFD.GPSInfo)
print("Camera:", e[Base.Make], e[Base.Model])
print("Taken: ", e.get_ifd(IFD.Exif)[Base.DateTimeOriginal])
lat = to_decimal(g[GPS.GPSLatitude], g[GPS.GPSLatitudeRef])
lon = to_decimal(g[GPS.GPSLongitude], g[GPS.GPSLongitudeRef])
print(f"GPS:    {lat:.5f}, {lon:.5f}")

# Strip it, as a publisher should: re-save with empty Exif
Image.open("photo.jpg").save("clean.jpg", exif=b"")
print("After strip:", dict(Image.open("clean.jpg").getexif()))
```
*Runs with Pillow (a Python imaging library). The test photo is made up; the coordinates are the Eiffel Tower.*

```
Camera: ExampleCam X100
Taken:  2025:06:21 14:05:09
GPS:    48.85840, 2.29450
After strip: {}
```
*Real output. Anyone who downloads photo.jpg reads the same three lines; clean.jpg carries no Exif at all.*

**Animation: Turning stored degrees, minutes, seconds into a map position**
1. The GPS IFD stores latitude as three numbers: 48 degrees, 51 minutes, 30.24 seconds, with reference N.
2. A minute is 1/60 of a degree and a second 1/3600, so each part is divided by its unit.
3. 48 + 0.85 + 0.0084 = 48.8584 degrees north. Longitude works the same way: 2 + 17/60 + 40.2/3600 = 2.2945 east. S or W would make the value negative.

**Using metadata as an investigator.** Metadata can support or undermine a claim, but it is easily edited and often missing. The Berkeley Protocol warns that platforms "often transcode uploaded media", so the metadata you see may describe the platform's re-encoded copy, not the original. Treat it as one clue to be corroborated, never as proof on its own. Most large platforms strip location and camera tags on upload, so original metadata usually survives only in files shared directly, downloaded from websites, or posted to platforms that, like Parler, did not strip it.

**Case: Parler, January 2021.** When the Parler social network's public posts were archived in bulk (lesson 13), Gizmodo reported that the site "had no mechanism in place to strip sensitive metadata" from uploaded videos, and used GPS coordinates from 618 Parler videos to show that users had gone deep inside the US Capitol building during the riot of 6 January 2021, then mapped hundreds of posts made near the Capitol that day. A platform's failure to strip metadata turned ordinary uploads into location records. The 2018 leak through the heatmap of Strava (a fitness-tracking app) that showed users' activity, covered in *Privacy engineering*, is the aggregate version of the same lesson.

**Defender view.**

- **Prevent**: strip metadata in the publishing workflow (website uploads, press kits, document exports), using an allowlist of fields to keep rather than a list of fields to remove. Turn off location tagging on work phones' cameras where it is not needed.
- **Detect**: periodically download your own published files and check them for GPS tags, author names and internal paths.
- **Respond**: replace the file, then remember that copies and caches may persist; assume the data was seen.

> **warn:** Stripping Exif is not the only step. Other containers (XMP, Adobe's Extensible Metadata Platform; IPTC fields, from the International Press Telecommunications Council's photo metadata standard; document properties) and the picture itself (a street sign, a view from a window) can reveal location. Look at what the image shows, not only its tags.

> **key:** Files describe themselves. Read metadata as one clue that needs corroboration; remove it from everything you publish.

**Quiz:** A video downloaded from a social platform has a creation date one day after the event it claims to show. What is the best conclusion?
A. The metadata may describe the platform's re-encoded copy; corroborate the date by other means
B. The video is fake
C. The event happened a day later than reported
D. Metadata is always accurate, so the uploader lied

*Answer:* A. The metadata may describe the platform's re-encoded copy; corroborate the date by other means. The Berkeley Protocol notes that platforms transcode uploads, so metadata may reflect the new file, not the original. A date mismatch is a question to investigate, not a verdict.

**Quiz:** Which publishing control best prevents GPS leaks from staff photos on the company website?
A. Asking staff to be careful
B. Removing only the GPSLatitude tag
C. Blurring faces
D. Re-encoding uploads and keeping only an allowlist of safe fields

*Answer:* D. Re-encoding uploads and keeping only an allowlist of safe fields. An allowlist removes everything not explicitly needed, including tags nobody thought of. Removing one tag leaves longitude and other location fields; blurring faces does nothing for metadata.

## Lesson 8: Verifying images and claims: provenance, reposts and hashes

Most false images online are not clever fakes. They are real pictures from another time or place, reposted with a new caption. Verification starts by asking where an image came from and when it first appeared.

Tiny example: a photo of a flooded street goes viral with the caption "this morning in our city". A reverse image search finds the same photo in a news article from four years earlier, in another country. The picture is real; the claim is false. This is what the Berkeley Protocol calls **decontextualisation**.

**The Berkeley Protocol's three angles on any item**:

- **Source analysis**: who posted it, and is that consistent with their history? Find the **provenance**, the earliest known appearance. The Protocol advises saying "first copy found online" rather than "the first copy online", since the original may have been deleted or shared privately first.
- **Technical analysis**: the file itself, including metadata (lesson 7) and signs of editing.
- **Content analysis**: what the picture shows, checked against "objectively verifiable information" such as the weather that day or the location of a building, plus geolocation (lesson 9) and chronolocation (lesson 10).

It also warns about **circular reporting**: five articles that all cite one unverified post are one source, not five.

**How a search engine finds "the same picture".** Cryptographic hashes such as SHA-256 change completely if one pixel changes, so they cannot match a resized repost. **Perceptual hashes** summarise what the picture looks like instead. Neal Krawetz, a forensics researcher, described a simple one called **dHash** (difference hash) on the Hacker Factor blog in 2013: convert to grayscale, shrink to 9x8 pixels, then for each row record whether each pixel is brighter than its right-hand neighbour. Eight comparisons per row times eight rows gives 64 bits.

Two images are compared by **Hamming distance**, the number of bits that differ. Krawetz's thresholds: 0 means the same hash and likely a similar picture, 1 to 10 potentially a variation, over 10 likely a different image.

**Animation: dHash on a 9x8 thumbnail of a made-up skyline**
1. The image shrunk to 9 columns by 8 rows of brightness values (0 black, 255 white). Dark buildings stand against a light sky.
2. Row 2: 214 > 222? no (0). 222 > 110? yes (1). 110 > 140? no (0). Each pair of neighbours gives one bit; this row hashes to 01001100.
3. A repost that is smaller and brighter: almost every value rose by 25 (a few bright cells hit the 255 cap or shifted in resampling). Every comparison between neighbours comes out the same, so all 64 bits match: distance 0.

```
from PIL import Image

def dhash(img):
    # Krawetz's dHash: grayscale, shrink to 9x8, compare neighbours
    small = img.convert("L").resize((9, 8), Image.Resampling.LANCZOS)
    px = list(small.get_flattened_data())
    bits = ""
    for row in range(8):
        for col in range(8):
            left, right = px[row * 9 + col], px[row * 9 + col + 1]
            bits += "1" if left > right else "0"
    return bits                                   # 64 bits

def hamming(a, b):
    return sum(x != y for x, y in zip(a, b))      # bits that differ

# orig: a made-up skyline image, 360x320 pixels
repost  = orig.resize((180, 160)).convert("L").point(lambda v: min(255, v + 25))
cropped = orig.crop((60, 0, 360, 320))
flipped = orig.transpose(Image.Transpose.FLIP_LEFT_RIGHT)
# Output:
# repost (smaller, brighter)  distance  0 / 64
# cropped                     distance 21 / 64
# mirrored                    distance 24 / 64
```
*Condensed from a script run with Pillow (12.1 or later; older versions use getdata()); output is real. Resizing and brightening do not change the hash; cropping and mirroring do.*

**Animation: Hamming distance from the original (64 bits)**
1. Resized and brightened: distance 0. dHash survives the changes reposting usually makes.

**Predict:** A disinformation account mirrors an old photo left to right and crops it before reposting. Will a dHash-style lookup still find the original?

*Answer:* **Probably not.** In the run above, cropping gave distance 21 and mirroring 24, both well past Krawetz's threshold of 10. Real reverse image search engines use more robust features than dHash, but crops and mirrors are still a known way to slip past matching. So try mirroring the image yourself before searching, search distinctive crops, and use more than one engine.

**Content Credentials.** The C2PA (Coalition for Content Provenance and Authenticity) specification lets cameras and editing tools attach a signed **manifest** to a file: **assertions** about how it was made and edited, bound to the content by cryptographic hashes and signed by the tool. A validator can confirm that the manifest is intact and matches the content. The specification states it should not provide value judgements about whether provenance data is "good" or "bad": a valid manifest says who signed what, not that the scene is true. A missing manifest proves nothing either, since most images have none and stripping is easy.

> **key:** Ask where and when an image first appeared before asking whether it was edited. Perceptual hashes find reposts; provenance and corroboration decide the claim.

**Quiz:** Two news articles and three social posts all report the same event, each linking back to one anonymous video. How many independent sources do you have?
A. Five
B. One
C. Three
D. None, since anonymous videos cannot be used

*Answer:* B. One. That is circular reporting: everything traces back to one video. Anonymous material can still be verified on its content, so it is one source to verify, not none and not five.

**Quiz:** Why can a SHA-256 hash not find a resized repost of a photo, while dHash can?
A. SHA-256 is too slow for images
B. dHash uses a secret key
C. SHA-256 changes completely when any byte changes; dHash compares brightness patterns that resizing keeps
D. SHA-256 only works on text

*Answer:* C. SHA-256 changes completely when any byte changes; dHash compares brightness patterns that resizing keeps. Cryptographic hashes are designed so any change gives an unrelated hash. dHash records which neighbour is brighter, a pattern that survives resizing and uniform brightness changes.

## Lesson 9: Geolocation: finding where a picture was taken

**Geolocation**, in the Berkeley Protocol's words, is "the identification or estimation of the location of an object, an activity or the location from which an item was generated", for example by "identifying unique geographic features in a photograph with their actual location on a map". It is how investigators test claims like "this video shows an attack in town X".

Tiny example: a video claims to show a protest outside a city's town hall. The town hall has a clock tower with four windows; the video shows a tower with three. Before any other analysis, the claim is in doubt.

**The method** follows a guide Eliot Higgins, the founder of Bellingcat, published in 2014 on geolocating videos from Libya:

1. **List clues** in the image: landmarks (a minaret, a tower), road features (a central median, lane widths, curves, junctions), building types and heights, vegetation, signs and their language.
2. **Bound the area** using the claim and context: which town, which district.
3. **Search satellite imagery** of that area for the most distinctive clue first. Higgins used a mosque's minaret and dome, then checked the road's curve and the trees opposite.
4. **Eliminate candidates** clue by clue until one place fits everything.
5. **Confirm with something independent**: another feature that appears at the right position, such as an open area at the right point in the video.

The Protocol calls this **spatial analysis** and asks that features be checked "at an appropriate resolution" against satellite images and maps.

**Animation: Eliminating candidate junctions clue by clue (fictional town)**
1. Six junctions in the claimed area were noted from satellite imagery. The video shows four clues; each becomes a yes or no test.
2. A central median rules out J2.
3. The tower must be on the left: J3 has it on the right, J6 has none.
4. The road bends right after the tower: J5 bends left.
5. Single-storey buildings rule out J1. One candidate fits every clue; it still needs an independent confirming feature before it counts as geolocated.

**Animation: The same elimination as a grid of candidates**
1. Six candidates, all possible at the start.
2. After the median and tower clues: J2, J3 and J6 are out.
3. After the bend and building clues: only J4 remains. Order matters for effort, not for the answer: start with the clue that cuts the most.

> **warn:** Geolocate places and events, not private people. Working out where a private individual lives or goes from their photos is stalking, whatever the technique is called. Practise on public landmarks, games built for it, or published case studies.

**Failure modes.**

- **Confirmation bias**: deciding on the answer and then seeing matching features. The Berkeley Protocol's objectivity principle asks for multiple working hypotheses; actively look for features that would *disprove* your match.
- **Old imagery**: satellite and street-level pictures may predate construction or demolition. Note the imagery date.
- **Generic features**: a median strip and a minaret describe thousands of junctions. A match needs a combination nothing else in the area has.

**Defender view.** The same method works against your organisation: photos of a secure site's interior, a badge on a lanyard, or a window view can place a sensitive facility. Review photos before publication for what they show, not only their metadata.

> **key:** List clues, bound the area, eliminate candidates with the most distinctive clue first, then confirm with an independent feature. Report what matched and what could not be checked.

**Quiz:** Your best match fits three of four clues, but a building visible in the video is missing from the satellite image. What is the right next step?
A. Declare the match, since three of four is strong
B. Discard the candidate immediately
C. Ignore the building as noise
D. Check the imagery date; if the building is newer than the imagery, look for more recent imagery to confirm

*Answer:* D. Check the imagery date; if the building is newer than the imagery, look for more recent imagery to confirm. Imagery age is a known failure mode. A missing building can mean the wrong place or old imagery; resolve which before deciding. Declaring or discarding without checking are both premature.

**Quiz:** Why look for features that would disprove your candidate location?
A. To counter confirmation bias, as the Berkeley Protocol's objectivity principle asks
B. Because courts require exactly ten features
C. To make the investigation take longer
D. Because satellite images are always wrong

*Answer:* A. To counter confirmation bias, as the Berkeley Protocol's objectivity principle asks. Investigators tend to see what they expect. Testing for disconfirming evidence and keeping multiple hypotheses is the Protocol's countermeasure.

## Lesson 10: Chronolocation: telling the time from shadows

**Chronolocation** is "the corroboration of the dates and times of the events depicted", for example by "examining the length of the shadows made by sunlight" (Berkeley Protocol). Shadows are a clock anyone can read, because the sun's position at a known place and date can be calculated exactly.

Tiny example: a photo claims to show a rally at 9 in the morning in Paris in June. The shadows are short and point roughly north. In Paris in June the sun is in the east at 9, so shadows point west and are long. Something is wrong with the claim.

**The geometry.** The sun's position is two angles. **Elevation** is its height above the horizon; **azimuth** is its compass direction, measured clockwise from north (90 east, 180 south, 270 west). For an upright object of height $h$ on flat ground, the shadow length $s$ depends only on elevation, and the shadow points directly away from the sun:

$$
\frac{s}{h} = \frac{1}{\tan(\text{elevation})} \qquad \text{shadow azimuth} = \text{sun azimuth} + 180^{\circ}
$$
*Flat ground and an upright object assumed. Slopes and leaning objects need correction.*

The sun's angles for any place and time come from published astronomy equations. The US National Oceanic and Atmospheric Administration (NOAA) documents the ones behind its solar calculator, "based on equations from Astronomical Algorithms, by Jean Meeus". The script below uses them for the Eiffel Tower on the summer solstice, 21 June 2025, with no correction for atmospheric refraction (a small effect except near the horizon). An independent library, astral, gave the same angles to one decimal place.

```
import math
from datetime import datetime, timezone, timedelta
from noaa_sun import sun_position    # NOAA solar calculator equations (Meeus)

LAT, LON = 48.8584, 2.2945           # Eiffel Tower, Paris
CEST = timezone(timedelta(hours=2))  # Paris summer time, UTC+2
for hh in range(8, 21, 2):
    t = datetime(2025, 6, 21, hh, tzinfo=CEST).astimezone(timezone.utc)
    el, az = sun_position(t, LAT, LON)
    ratio = 1 / math.tan(math.radians(el))   # shadow length / height
    print(f"{hh:02d}:00  elev {el:4.1f}  azimuth {az:5.1f}  shadow/height {ratio:.2f}")

# Output:
# 08:00  elev 18.6  azimuth  75.4  shadow/height 2.97
# 10:00  elev 38.2  azimuth  97.5  shadow/height 1.27
# 12:00  elev 56.3  azimuth 128.7  shadow/height 0.67
# 14:00  elev 64.5  azimuth 183.9  shadow/height 0.48
# 16:00  elev 54.3  azimuth 236.1  shadow/height 0.72
# 18:00  elev 35.8  azimuth 265.4  shadow/height 1.39
# 20:00  elev 16.3  azimuth 287.2  shadow/height 3.42
```
*noaa_sun.sun_position implements the equations on NOAA's calculation-details page (about 35 lines, omitted here). Times are Paris summer time.*

**Animation: Shadow length per metre of height, against sun elevation**
1. Low sun, long shadows: at 18.6 degrees (08:00) a 1 m post casts a 2.97 m shadow.
2. At the day's highest point, about 64.6 degrees at 13:53, the ratio bottoms out near 0.48. In Paris it never gets shorter in 2025.
3. A measured ratio of 0.72 needs an elevation of about 54 degrees. The sun passes 54 degrees twice: once before noon and once after.

**Worked example (fictional photo).** A photo said to be from the Champ de Mars on 21 June 2025 shows a 1.8 m lamp post with a 1.3 m shadow pointing roughly northeast.

- Ratio: $1.3 / 1.8 = 0.72$, so elevation is about 54.2 degrees.
- Searching the day minute by minute, the sun reaches that elevation at **11:44** (sun azimuth 123.5, shadow pointing 303.5, northwest) and at **16:01** (sun azimuth 236.4, shadow pointing 56.4, northeast).
- The shadow points northeast, so the photo fits about 16:00, not late morning. Allowing 0.05 of error in the ratio gives a window of 15:47 to 16:14.

Length alone gave two answers; direction picked one. A caption claiming "midday" would not fit.

**Animation: Sun elevation at the Eiffel Tower, 21 June 2025 (degrees)**
1. Elevation rises and falls through the day, peaking near 13:53 local time (solar noon falls late on the clock because Paris keeps UTC+2 in summer while lying about 2 degrees east of Greenwich).
2. The two moments near 54 degrees: just before 12:00 and just after 16:00. Only the afternoon one has shadows pointing northeast.

**Limits.** You need the right date and place first (geolocation comes before chronolocation), an object you can assume is vertical, a known or estimated height, and flat ground. Lens distortion and perspective change apparent lengths, so investigators measure against objects in the same plane or use satellite imagery to find true directions. Report a time *window*, not a minute.

Bellingcat used exactly this reasoning in its 2014 MH17 report: shadows in a photo from Torez put the time at approximately 12:30, which matched timestamped posts reporting a convoy at 12:07, 12:15 and 12:26 (lesson 11).

> **key:** Shadow length gives the sun's elevation, shadow direction gives its azimuth, and an astronomical calculation turns both into a time window for a known place and date.

**Quiz:** A 2 m sign casts a 2 m shadow. What is the sun's elevation?
A. 90 degrees
B. 30 degrees
C. 45 degrees
D. 60 degrees

*Answer:* C. 45 degrees. s/h = 1 means tan(elevation) = 1, so elevation is 45 degrees. Higher sun would give a shorter shadow; 30 degrees would give a ratio of about 1.73.

**Quiz:** Shadow length matches two times of day. What resolves which one?
A. The colour of the sky
B. The shadow's direction, which follows the sun's azimuth
C. The photo's file size
D. Nothing; it can never be resolved

*Answer:* B. The shadow's direction, which follows the sun's azimuth. Before solar noon the sun is in the east and shadows point west; after it, the reverse (in the northern hemisphere, outside the tropics). Direction separates the two times that share an elevation.

## Lesson 11: Case: MH17 and the open-source trail of a missile launcher

On 17 July 2014 Malaysia Airlines flight MH17 was shot down over eastern Ukraine; all 283 passengers and 15 crew, 298 people, were killed. Within hours, photos and videos of a Buk surface-to-air missile launcher (official reports call the self-propelled launcher vehicle a TELAR, short for transporter erector launcher and radar) moving through the region appeared on social media. This lesson follows how open-source investigators, led by Bellingcat, used the methods of lessons 7 to 10 on that public material, and how their findings later compared with official investigators and a court.

It is a public case about a military vehicle, not about private individuals, which is why it is a model for this course.

**What Bellingcat's November 2014 report did** (*Origin of the Separatists' Buk*):

- **Collected** photos and videos posted on VKontakte and Odnoklassniki (Russian social networks), YouTube, Twitter and Instagram, plus press photos.
- **Geolocated** each one: a photo from the French weekly Paris Match to a motorway in Donetsk, a photo in Torez to its exact spot, a Snizhne photo to a street address less than 1 km from a video of the same vehicle, and a video from Luhansk by matching a billboard, contradicting a Russian Defence Ministry claim about the place.
- **Chronolocated** them: shadows in the Donetsk photo were consistent with the publisher's "about 11 am"; shadows in Torez indicated about 12:30, matching timestamped posts at 12:07, 12:15 and 12:26; Snizhne shadows indicated about 1:30 pm.
- **Identified the vehicle** by a "fingerprint" of markings and damage to its side skirts, compared with 16 videos of a convoy moving from Kursk in Russia on 23 to 25 June 2014, linking it to a launcher numbered 3x2 (its middle digit worn off) of Russia's 53rd Anti-Aircraft Missile Brigade.

**Animation: The launcher's route on 17 and 18 July 2014, as geolocated**
1. Morning, 17 July: a photo places the launcher on a low-loader in Donetsk, heading east. Shadows fit the stated time of about 11:00.
2. Torez, about 12:30 by shadows, matching three timestamped posts about a convoy. Snizhne, about 13:30 by shadows: unloaded and driving south.
3. The missile was fired from a field south of Snizhne; the court later placed it at a farm field near Pervomaiskyi.
4. Morning, 18 July: a video filmed in Luhansk, geolocated by a billboard, shows the launcher travelling east.

```
# Sightings on 17 July 2014 as reported by Bellingcat (Nov 2014), local
# time, with what fixed each time.
sightings = [
    ("Donetsk", "11:00", "publisher's stated time"),
    ("Torez",   "12:07", "timestamped posts"),
    ("Torez",   "12:15", "timestamped posts"),
    ("Torez",   "12:26", "timestamped posts"),
    ("Torez",   "12:30", "shadows"),
    ("Snizhne", "13:30", "shadows"),
]
route = ["Donetsk", "Torez", "Snizhne"]          # in order along the road

def minutes(hhmm):
    h, m = hhmm.split(":")
    return int(h) * 60 + int(m)

ok = True
for (p1, t1, _), (p2, t2, _) in zip(sightings, sightings[1:]):
    if minutes(t2) < minutes(t1) or route.index(p2) < route.index(p1):
        ok = False
        print("conflict:", p1, t1, "then", p2, t2)
print("kinds of timing evidence:", sorted({s[2] for s in sightings}))
print("consistent with one trip along the road:", ok)

# Output:
# kinds of timing evidence: ["publisher's stated time", 'shadows', 'timestamped posts']
# consistent with one trip along the road: True
```
*A consistency check of the reported sightings: times only move forward and places only move along the road. Three different kinds of timing evidence agree, which is what makes the timeline strong.*

**How it held up.** On 24 May 2018 the Joint Investigation Team (JIT, the Dutch-led criminal investigation) announced it was convinced the launcher "originates from the 53rd Anti Aircraft Missile brigade", based in Kursk, after finding a combination of features that "can be considered as a fingerprint" on only one launcher, which had travelled in that brigade's convoy from 23 to 25 June 2014.

On 17 November 2022 the District Court of The Hague convicted three defendants of causing the crash and of the murder of all 298 people on board, and acquitted a fourth. The court found the launcher had been moved from Donetsk through Makiivka, Zuhres and Torez to Snizhne and on towards Pervomaiskyi, supported by footage and telephone mast data. Of photos of the missile's smoke trail taken from a balcony in Torez, it said "Nothing indicates any tampering"; of the images of the launcher, that they had been "verified to the extent possible with regard to location and timing".

**Animation: From social media posts to a verdict (years after January 2014)**
1. July 2014: the shootdown, and within days the first public photos and videos of the launcher.
2. November 2014: Bellingcat's report geolocates and chronolocates the route and links the launcher to the June convoy. July 2016: its two-year update finds Russia's published satellite images were manipulated.
3. May 2018: the JIT names the 53rd brigade, using a vehicle fingerprint like the one open-source researchers built.
4. November 2022: the court's verdict, with footage verified for location and timing alongside intercepts and phone data. Open sources were one strand of the evidence, not the whole case.

**Lessons for practice.**

- **Many weak signals, independently checked, make a strong case.** No single photo proved anything; the route, the times and the vehicle fingerprint together did.
- **State limits.** The 2014 report said plainly where a link "has not been possible to establish", and called one similarity "certainly not in any way conclusive".
- **Verify the other side's evidence too.** Bellingcat's 2016 update reported that satellite images released by the Russian Defence Ministry on 21 July 2014 were "so heavily manipulated that it lacks any credibility as evidence", based on forensic image analysis by the James Martin Center for Non-Proliferation Studies (a research centre at the Middlebury Institute of International Studies at Monterey).
- **Hand over to the formal process.** Courts weighed open sources alongside intercepts, witness testimony and forensic evidence.

> **key:** MH17 is the model: geolocate each item, chronolocate it with independent methods, fingerprint the object, state the limits, and let formal investigators test it.

**Quiz:** What made the 17 July timeline in Bellingcat's report persuasive?
A. Several independent kinds of timing evidence (stated times, shadows, timestamped posts) agreed with one route
B. A single high-resolution photo
C. A confession posted online
D. The number of people who shared the photos

*Answer:* A. Several independent kinds of timing evidence (stated times, shadows, timestamped posts) agreed with one route. Independent methods agreeing is what makes a timeline robust. Sharing counts are popularity, not evidence, and no single photo carried the case.

**Quiz:** How did the court treat the open-source photos and videos?
A. It excluded them as unreliable social media
B. It used them as one strand, verified for location and timing and checked for tampering, alongside other evidence
C. It relied on them alone
D. It accepted them without any checks

*Answer:* B. It used them as one strand, verified for location and timing and checked for tampering, alongside other evidence. The judgment describes verifying footage for location and timing, finding no tampering, and weighing it with intercepts and phone data.

## Lesson 12: Archiving: capturing evidence that will still be trusted later

Online material disappears: posts are deleted, accounts suspended, pages edited. The Berkeley Protocol warns that without "timely preservation", once-public information can become unavailable. And a screenshot alone is weak evidence, because anyone can edit one. Preservation means capturing material completely and in a way that proves it has not changed since.

Tiny example: Northwind's status page says the VPN is degraded on Tuesday and normal on Wednesday, with no history. If the incident review needs Tuesday's text, only a capture taken on Tuesday, with a recorded time and a hash, can show what it said.

**What the Berkeley Protocol says to capture**, with the first three as "a minimum standard for providing evidence in court":

1. The **target web address** (URL).
2. The page's **HTML source code**, which holds more than the visible page.
3. A **full-page capture** with the date and time.
4. **Embedded media** such as images and videos, as files.
5. **Embedded metadata** and **contextual data** such as comments and upload details, where relevant.
6. **Collection data**: who collected it, from which machine and IP address, with which virtual identity if any, and when, from a clock synchronised with NTP (Network Time Protocol).
7. A **hash value** for each file at the point of collection, using the currently accepted standard; the Protocol points to NIST for guidance. Keep the hash record where nobody can quietly change it: a separate log, a signed record or a trusted timestamp service.

The course *Incident response and digital forensics* teaches chain of custody; the same idea applies here.

```
import hashlib, json
from datetime import datetime, timezone

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()

record = {
    "url": "https://status.northwind.example/",
    # in practice datetime.now(timezone.utc), from an NTP-synced clock
    "collected_utc": datetime(2026, 11, 20, 9, 14, 3, tzinfo=timezone.utc).isoformat(),
    "collector": "analyst-07",
    "purpose": "REQ-2: exposure review, ticket SEC-118",
    "files": {name: sha256(name) for name in ["page.html", "screenshot.png"]},
}
print(json.dumps(record, indent=2))

# Output:
# {
#   "url": "https://status.northwind.example/",
#   "collected_utc": "2026-11-20T09:14:03+00:00",
#   "collector": "analyst-07",
#   "purpose": "REQ-2: exposure review, ticket SEC-118",
#   "files": {
#     "page.html": "491c710c7ffc060836ff4c5fa712d9cdd5779f47dffd408b5179ac25eeb29ba2",
#     "screenshot.png": "436ed538da8fdb54f6c9979b0a6eb94c0efa35aaff911699b29646f3fd0035a1"
#   }
# }
```
*A capture record for two stand-in files. SHA-256 is used here; anyone can recompute the hashes later and compare.*

**Animation: Capturing a page so the capture can be trusted later**
1. The analyst fetches the page from a research environment, saving the HTML and a full-page screenshot.
2. Optionally, an independent public archive also captures it. A third party's copy is harder to dispute.
3. Files are hashed immediately and stored with the collection record: URL, UTC time, collector, purpose.
4. Months later a reviewer recomputes the hashes. A match shows the files are unchanged since collection, provided the recorded hashes were kept where nobody could quietly change them.

**Predict:** After collection, someone opens page.html and adds a single space at the end. How different is its new SHA-256 hash?

*Answer:* **Completely different.** Running it gave `e8ee6dbf9b0e663b5b74df87cb89ee51a9e6fc2ff4e5e6422b7f82ef5b6319f7` instead of `491c710c...`. That is the point: any change, however small, is detectable, so a matching hash shows nothing changed. The hash cannot show *what* the page said before collection, only that the stored copy has not changed since.

**Tools that do this at scale.** The **WARC** format (Web ARChive, ISO 28500, maintained by the International Internet Preservation Consortium) stores the actual HTTP requests and responses of a crawl as records. Every record must carry a `WARC-Record-ID`, `Content-Length`, `WARC-Date` (UTC) and `WARC-Type`, and may carry digests of its contents:

```
WARC/1.1
WARC-Type: warcinfo
WARC-Date: 2006-09-19T17:20:14Z
WARC-Record-ID: <urn:uuid:d7ae5c10-e6b3-4d27-967d-34780c58ba39>
Content-Type: application/warc-fields
Content-Length: 381
```
*The start of a record, abridged from the WARC 1.1 specification's example. Record types include warcinfo, request, response, resource, metadata and revisit.*

The **Internet Archive's Save Page Now** captures a single page on request and returns a permanent address for the copy; its help page notes it saves the page's images and style sheets but not the pages it links to, and that some sites prohibit crawling. Public archives are good corroboration, but they capture what *their* crawler saw, which may differ from what you saw while logged in or in another country.

**Do not archive what you should not keep.** Data minimisation still applies: archive the post that answers the requirement, not a whole profile of a bystander.

> **key:** Capture URL, source, full-page image and media; record who, when (UTC, synced clock) and why; hash every file at collection; keep a read-only copy.

**Quiz:** Which item is not part of the Berkeley Protocol's minimum standard for court evidence?
A. The URL
B. The HTML source code
C. A full-page capture with date and time
D. The investigator's personal opinion of the poster

*Answer:* D. The investigator's personal opinion of the poster. The minimum three are URL, HTML source and a full-page capture. Opinions belong in analysis, clearly labelled, not in the capture.

**Quiz:** What does a matching SHA-256 hash, recomputed months later, prove?
A. That the web page was truthful
B. That the page never changed online
C. That the stored file is unchanged since its hash was recorded
D. Who wrote the page

*Answer:* C. That the stored file is unchanged since its hash was recorded. A hash proves integrity of the stored copy from the moment it was hashed (provided the recorded hash was protected). Truth, authorship and the live page's history need other evidence.

## Lesson 13: Bulk collection and its ethics: the Parler archive (2021)

Sometimes a whole platform's public content can be copied. Doing so raises two separate questions: a **security** question for the platform (why was that so easy?) and an **ethics** question for the collector (should all of it be kept, by whom, for what?).

Tiny example: a forum numbers its posts 1, 2, 3 in the web address. Anyone who sees post 5000 can guess that 4999 and 5001 exist, and a script can walk through every number.

**What happened.** In January 2021, after the 6 January attack on the US Capitol, Amazon Web Services cut off hosting for Parler, a social network that had been used to plan and coordinate the mob. In the days and hours before the shutdown, a group led by a pseudonymous hacker using the handle @donk_enby archived what Wired (12 January 2021) called "dozens of terabytes" of Parler data to the Internet Archive; @donk_enby said it was about 99 percent of the site's public content.

Wired's account of why it was easy: Parler ordered posts by number in its URLs, "Increase a value in a Parler post url by one, and you'd get the next post"; it did not require authentication to view public posts; and it had no **rate limiting** (a cap on how many requests one client may make in a period). Kenneth White, co-director of the Open Crypto Audit Project, called it an **insecure direct object reference** (IDOR). Parler also had not stripped geolocation metadata from images and videos.

**Precisely what the bug was.** OWASP (the Open Worldwide Application Security Project) defines IDOR as accessing objects "by manipulating identifiers" because of a missing per-object authorisation check. Parler's posts were meant to be public, so the core failure was **enumerability**: predictable IDs plus no limits let anyone copy everything, not only what they were shown. @donk_enby said "Only things that were available publicly via the web were archived"; Wired reported rumours of an administrator-level hack were false.

```
# VULNERABLE: public posts stored under counting IDs, no limits
posts, next_id = {}, 1000

def publish(text, media_meta):
    global next_id
    next_id += 1
    posts[next_id] = {"text": text, "meta": media_meta}  # GPS kept
    return next_id

def get_post(post_id, client):
    return posts.get(post_id)          # anyone, any rate

for i in range(5):
    publish(f"post {i}", {"gps": (12.34, 56.78)})

# A crawler only needs one ID to find all the others
found = [get_post(i, "crawler") for i in range(1001, 1006)]
print(len([p for p in found if p]), "posts fetched;", found[0]["meta"])

# Output:
# 5 posts fetched; {'gps': (12.34, 56.78)}
```
*Vulnerable pattern: counting IDs, no limits, metadata kept. The crawler walks the numbers and gets every post with its location.*

```
import secrets, time

posts = {}
SAFE_KEYS = {"width", "height", "duration"}      # allowlist, not blocklist

def publish(text, media_meta):
    post_id = secrets.token_urlsafe(16)          # 128 random bits
    meta = {k: v for k, v in media_meta.items() if k in SAFE_KEYS}
    posts[post_id] = {"text": text, "meta": meta}
    return post_id

buckets = {}                                     # client -> (tokens, last)
def allow(client, rate=1.0, burst=10):
    tokens, last = buckets.get(client, (burst, time.monotonic()))
    now = time.monotonic()
    tokens = min(burst, tokens + (now - last) * rate)
    if tokens < 1:
        buckets[client] = (tokens, now); return False
    buckets[client] = (tokens - 1, now); return True

def get_post(post_id, client):
    if not allow(client):
        return "429 Too Many Requests"
    return posts.get(post_id)

ids = [publish(f"post {i}", {"gps": (12.34, 56.78), "width": 640})
       for i in range(5)]
print(get_post(ids[0], "reader")["meta"])
print(get_post("1001", "crawler"))               # guessing finds nothing
answers = [get_post(str(n), "crawler") for n in range(1002, 1102)]
print(answers.count("429 Too Many Requests"), "of 100 rapid guesses throttled")

# Output:
# {'width': 640}
# None
# 91 of 100 rapid guesses throttled
```
*Fixed: random 128-bit IDs cannot be guessed, a token bucket allows a burst of 10 and then 1 request per second per client, and an allowlist keeps only safe metadata. After the burst, 91 of 100 rapid guesses are refused.*

**Why each fix works, and its limit.**

- **Random IDs** make walking the ID space hopeless: $2^{128}$ possibilities. OWASP calls them defence in depth only: private objects still need an authorisation check on every request.
- **Rate limiting** turns "copy the site in a night" into "copy it over years", and makes bulk crawling visible. Determined crawlers spread across many addresses, so limits should be paired with detection.
- **Metadata allowlisting** means that even content that is copied carries no location.

**Detect**: alert on clients requesting many distinct objects in sequence, and on traffic to IDs that were never linked anywhere. **Respond**: block or slow the client, and review what was exposed in the meantime.

**Animation: Enumeration before and after the fixes**
1. Vulnerable: the crawler asks for post 1001 and gets it, with GPS.
2. It simply adds one. Every number returns a post; nothing slows it down.
3. Fixed: a guessed ID matches nothing, because real IDs are random.
4. After a burst of 10 requests, the token bucket refuses the rest, and the burst itself is a detection signal for the platform's security team.

**The ethics question.** Public archives of the Parler data let journalists and researchers study the attack; Gizmodo used video GPS data to map posts near the Capitol. The same archive also held, as Kenneth White told Wired, content likely "revealing the GPS coordinates of many of their homes", for users who had nothing to do with the riot. The Berkeley Protocol's data minimisation principle (collect what is justified, necessary and proportional) and its legality principle (persistent monitoring and "systematic collection and long-term retention of personal data" may need extra safeguards) both apply.

For your own work: bulk collection needs a stronger justification, a stated retention limit, access controls, and a plan for the bystanders' data it inevitably includes.

> **key:** Predictable IDs, no rate limits and unstripped metadata let a platform be copied wholesale. Defenders fix all three; collectors still owe the people in the data minimisation and care.

**Quiz:** Parler's posts were public. Why was the design still a security failure?
A. Public posts should never be visible to anyone
B. Predictable IDs and no rate limits let anyone copy everything, including location metadata, in bulk
C. The posts were encrypted badly
D. The two-factor authentication gave administrators away

*Answer:* B. Predictable IDs and no rate limits let anyone copy everything, including location metadata, in bulk. The issue was enumerability at scale plus metadata. Wired reported the administrator-hack rumour was false; public visibility of individual posts was intended.

**Quiz:** After switching to random IDs, what does OWASP say is still required for private objects?
A. An authorisation check on every object access
B. Nothing: random IDs are sufficient
C. Longer URLs
D. Moving to a different cloud provider

*Answer:* A. An authorisation check on every object access. OWASP's IDOR guidance treats unguessable IDs as defence in depth; access control must still be checked per object, since URLs leak.

## Lesson 14: People-search sites, data brokers and protecting your own footprint

Many OSINT courses spend days on finding people. This one deliberately does not, because the same steps that let an investigator trace a fraudster let a stalker trace a victim, and the course has no way to know who is reading. What every security professional does need is to understand the **people-data industry**, the law around it, and how to shrink their own and their colleagues' exposure. The courses *Privacy engineering* and *Cyber law, ethics and the security researcher* go deeper.

Tiny example: a staff member at Northwind's help desk is targeted by a caller who knows their home town and their manager's name. Nothing was hacked; both facts came from a broker profile and a public professional profile.

**Data brokers.** California law defines a data broker as a business that knowingly collects and sells to third parties the personal information of a consumer "with whom the business does not have a direct relationship". People-search sites are the consumer face of this industry: they assemble public records and purchased data into profiles.

California's **Delete Act** (SB 362) created **DROP**, the Delete Request and Opt-out Platform, run by the California Privacy Protection Agency. It opened to California residents in January 2026 and lets one request reach every registered broker; from 1 August 2026 brokers must access it "at least once every 45 days" and process deletion requests. In the EU and UK, the GDPR's rights of access and erasure apply to brokers as to anyone else.

**Why this matters to security teams.** Broker profiles, breach data and public professional profiles are the raw material of social engineering: help-desk impersonation, SIM swaps (talking a mobile carrier into moving someone's phone number to an attacker's SIM card) and targeted phishing (see *Social engineering, human factors and physical security* and *Phishing, social engineering and email security*). Executive protection programmes therefore review what is public about senior staff, **with their agreement**, and help them remove it. That is the defensible form of people-focused OSINT: about yourself or a consenting colleague, aimed at reducing exposure.

**Checking breach exposure without exposing yourself.** Have I Been Pwned (HIBP), a breach notification service run by Troy Hunt, offers a Pwned Passwords API that uses **k-anonymity** (you hide in a group of at least k people who look the same) through a range query designed by Junade Ali at Cloudflare and [launched in February 2018](https://www.troyhunt.com/ive-just-launched-pwned-passwords-version-2/). Your client sends only the first 5 hex characters of the password's SHA-1 hash (an older hash function with a 40-hex-character output); the service returns every hash suffix starting with them, and the comparison happens on your machine. The `Add-Padding` header pads the reply so its size reveals nothing either.

```
import hashlib, urllib.request

def times_seen(password):
    digest = hashlib.sha1(password.encode()).hexdigest().upper()
    prefix, suffix = digest[:5], digest[5:]
    req = urllib.request.Request(
        f"https://api.pwnedpasswords.com/range/{prefix}",
        headers={"Add-Padding": "true", "User-Agent": "course-demo"})
    lines = urllib.request.urlopen(req).read().decode().splitlines()
    print(f"sent {prefix}, got {len(lines)} suffixes back")
    for line in lines:
        s, count = line.split(":")
        if s == suffix:
            return int(count)
    return 0

print("P@ssw0rd seen", times_seen("P@ssw0rd"), "times")

# Output (November 2026; counts grow over time and padding is random):
# sent 21BD1, got 1999 suffixes back
# P@ssw0rd seen 6421554 times
```
*Checks a well-known bad password from Troy Hunt's own example. The service learns only 21BD1, which thousands of different passwords share.*

**Animation: A k-anonymity range query**
1. The client hashes the password locally: SHA-1 of P@ssw0rd is 21BD12DC183F740EE76F27B78EB39C8AD972A757.
2. Only the 5-character prefix leaves the machine.
3. The service returns every suffix with that prefix, with counts, padded with fake entries.
4. The client finds its own suffix in the list. The service never learns which line, or whether any line, was the match.

**Shrinking your own footprint**, a checklist to run on yourself:

- Search your name, usernames and email addresses logged out, in more than one engine, and list what appears.
- Review privacy settings on every social and professional profile; remove home town, birthday and family details from public view.
- Strip location from photos before posting (lesson 7) and post travel afterwards, not during.
- Use separate email addresses for public, work and account-recovery purposes; turn on MFA (multi-factor authentication) everywhere, preferring passkeys (sign-in keys stored on your device that replace passwords and resist phishing).
- Check your own addresses in HIBP and change any reused password.
- Request removal from people-search sites and brokers, through DROP if you live in California or GDPR erasure requests in the EU and UK.

The EFF's (Electronic Frontier Foundation) [Surveillance Self-Defense](https://ssd.eff.org/) guides cover more.

> **warn:** Check only your own accounts, or colleagues' with their consent. Looking up someone else's email in breach data or a broker profile, without a lawful basis, is exactly the profiling this course rules out.

> **key:** Understand the people-data industry so you can defend against it: brokers sell profiles, attackers use them, and you shrink exposure with settings, separation, MFA and removal requests.

**Quiz:** What does the Pwned Passwords service learn when you check a password with the range API?
A. The full password
B. The full SHA-1 hash
C. Only a 5-character hash prefix shared by many passwords
D. Your email address

*Answer:* C. Only a 5-character hash prefix shared by many passwords. Only the prefix is sent; matching happens locally, and padding hides the response size. That is the k-anonymity design.

**Quiz:** Which is the defensible form of people-focused OSINT for a security team?
A. Profiling customers who complain online
B. Finding home addresses of a competitor's staff
C. Checking breach data for any email address you are curious about
D. Reviewing what is public about consenting staff, then helping them remove it

*Answer:* D. Reviewing what is public about consenting staff, then helping them remove it. Consent plus a protective purpose makes it legitimate. The other options profile people without a lawful basis or their agreement.

## Lesson 15: Putting it together: an ethical OSINT review, and where to practise

This lesson runs one engagement end to end: an OSINT review of Northwind's own exposure, requested by its security lead. Every step uses a lesson from this course.

Tiny example of the output: "An internal VPN setup guide is indexed by search engines at docs.northwind.example/vpn-guide.pdf (capture record CR-0007, 20 Nov 2026 10:02 UTC, SHA-256 in the record). Severity high. Fix: remove and protect the file, request de-indexing. Owner: IT operations. Due: 48 hours." One fact, its evidence, why it matters and what to do.

**The engagement, step by step.**

1. **Authorise and plan** (lessons 2 and 3): written requirements from the security lead, a collection plan with legal basis and retention, stop conditions for personal data.
2. **Prepare the environment** (lesson 4): a separate research profile; queries logged.
3. **Collect** (lessons 5 to 7): search operators on own domains, RDAP and certificate logs, code hosts, metadata of published files.
4. **Preserve** (lesson 12): URL, source, capture, hashes, collection record.
5. **Verify** (lessons 8 to 10): is each finding real, current and correctly attributed? Is the host really Northwind's?
6. **Analyse and report**: findings ranked by severity, each with evidence, owner and fix, and a section on what could not be checked.
7. **Remediate and re-check**: the same queries a month later should return nothing.

**Animation: A two-week own-organisation OSINT review**
1. Days 0 to 2: authorisation and the collection plan come first. Nothing is collected before they are signed.
2. Days 2 to 7: collection and preservation run together; each capture is hashed as it is taken.
3. Days 5 to 9: verification overlaps the end of collection; false positives (someone else's host, an old file) are removed.
4. Days 9 to 14: report, fixes by owners, then a re-check with the same queries. Retention ends: working copies are deleted as the plan said.

```
# Turn raw observations from an own-organisation OSINT review into findings
observations = [
    ("CT log", "jira-test.northwind.example", "unknown host, no owner"),
    ("search", "docs.northwind.example/vpn-guide.pdf", "internal guide indexed"),
    ("photo metadata", "press-kit/team.jpg", "GPS in staff photos"),
    ("code host", "public repo northwind/tools", "API key in history"),
    ("RDAP", "northwind.example", "expires in 40 days"),
]
RULES = [("API key", "high", "rotate key, then purge history"),
         ("internal guide", "high", "remove, request de-indexing"),
         ("unknown host", "medium", "find owner or shut down"),
         ("expires", "medium", "renew, enable auto-renew"),
         ("GPS", "low", "strip metadata in publishing workflow")]
ORDER = {"high": 0, "medium": 1, "low": 2}

findings = []
for source, where, what in observations:
    sev, fix = next((s, f) for key, s, f in RULES if key in what)
    findings.append((sev, where, what, fix))
for sev, where, what, fix in sorted(findings, key=lambda f: ORDER[f[0]]):
    print(f"{sev:6s} {where:38s} {fix}")

# Output:
# high   docs.northwind.example/vpn-guide.pdf   remove, request de-indexing
# high   public repo northwind/tools            rotate key, then purge history
# medium jira-test.northwind.example            find owner or shut down
# medium northwind.example                      renew, enable auto-renew
# low    press-kit/team.jpg                     strip metadata in publishing workflow
```
*Turning observations into a ranked findings list. In a real report each line also links to its capture record and hash.*

**Writing it up.** Follow the Berkeley Protocol's accuracy principle: "Analytical conclusions should not be exaggerated or overstated", in "clear, objective, fact-based language". Separate what you observed from what you infer. Say what you could not verify. Keep personal data out of the report unless the finding requires it; describe an exposed staff list rather than reproducing it. The course *Writing and influence for security work* covers making reports people act on.

**Where this leads.** OSINT skills feed threat intelligence, penetration testing, investigations and journalism. The SANS Institute, a security training company, offers a dedicated course, [SEC497 Practical Open-Source Intelligence](https://www.sans.org/cyber-security-courses/practical-open-source-intelligence/), whose syllabus spans OPSEC, search, metadata, geolocation, infrastructure research and a capture-the-flag exercise for a fictional client.

**Where to practise legally and ethically**:

- Bellingcat's [beginner's guide to geolocating videos](https://www.bellingcat.com/resources/how-tos/2014/07/09/a-beginners-guide-to-geolocation/) (lesson 9): the method worked step by step on a public place, ready to repeat on landmarks.
- [GeoGuessr](https://www.geoguessr.com/): a game that drops you at a street-level location to identify; good geolocation practice on public places.
- The [Berkeley Protocol](https://www.ohchr.org/sites/default/files/2024-01/OHCHR_BerkeleyProtocol.pdf) itself, including its investigation plan and data collection templates.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF) and [Blue Team Labs Online](https://blueteamlabs.online/): practice challenges and defensive investigations built for learners.
- Your own organisation, with written permission: the most useful target of all.

> **warn:** Never practise on real private people, including friends who "don't mind". Use public landmarks, fictional scenarios, practice platforms, and your own organisation with written permission.

> **key:** An ethical OSINT engagement is authorised, planned, minimal, preserved, verified and reported with its limits, and it ends with fixes and deleted working data.

**Quiz:** Your report includes a finding that a public spreadsheet lists staff home addresses. How should the report present it?
A. Describe the exposure, location of the file and fix, without reproducing the addresses
B. Paste the spreadsheet into an appendix for completeness
C. Leave it out, since it is not about systems
D. List the addresses of senior staff only

*Answer:* A. Describe the exposure, location of the file and fix, without reproducing the addresses. The finding is the exposure; reproducing personal data spreads it further. It is in scope because it enables social engineering against the organisation.

**Quiz:** One month after fixes, the same queries still find the VPN guide in search results. What does that most likely show?
A. The original finding was wrong
B. The fix is incomplete: the file or a cached copy is still reachable, so remediation continues
C. Search engines are unreliable, so the result can be ignored
D. The re-check step is unnecessary

*Answer:* B. The fix is incomplete: the file or a cached copy is still reachable, so remediation continues. A re-check exists to catch exactly this: a file left in another location, a mirror, or a cache not yet removed. The finding stays open until the re-check is clean.

## Sources

- [OHCHR and UC Berkeley: Berkeley Protocol on Digital Open Source Investigations (2022)](https://www.ohchr.org/sites/default/files/2024-01/OHCHR_BerkeleyProtocol.pdf)
- [Congressional Research Service RL34270: Open Source Intelligence (OSINT): Issues for Congress (2008)](https://www.everycrsreport.com/reports/RL34270.html)
- [ICO: Right to be informed, common issues (publicly available data)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/the-right-to-be-informed/what-common-issues-might-come-up-in-practice/)
- [BBC: Reddit apologises for online Boston 'witch hunt' (2013)](https://www.bbc.com/news/technology-22263020)
- [Google Search Help: Refine Google searches (operators)](https://support.google.com/websearch/answer/2466433)
- [Google Search Central: the site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site)
- [OWASP Web Security Testing Guide: Conduct Search Engine Discovery Reconnaissance for Information Leakage (WSTG-INFO-01)](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage)
- [ICANN: Launching RDAP; Sunsetting WHOIS (January 2025)](https://www.icann.org/en/announcements/details/icann-update-launching-rdap-sunsetting-whois-27-01-2025-en)
- [RFC 9083: JSON Responses for the Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc9083)
- [CIPA standards: Exif Version 3.1 (DC-008)](https://www.cipa.jp/e/std/std-sec.html)
- [Neal Krawetz: Kind of Like That (dHash), Hacker Factor blog (2013)](https://www.hackerfactor.com/blog/index.php?/archives/529-Kind-of-Like-That.html)
- [C2PA: Content Credentials technical specification 2.2](https://spec.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification.html)
- [Bellingcat: A Beginner's Guide to Geolocating Videos (2014)](https://www.bellingcat.com/resources/how-tos/2014/07/09/a-beginners-guide-to-geolocation/)
- [NOAA Global Monitoring Laboratory: solar calculation details](https://gml.noaa.gov/grad/solcalc/calcdetails.html)
- [Bellingcat: Origin of the Separatists' Buk (November 2014)](https://www.bellingcat.com/news/uk-and-europe/2014/11/08/origin-of-the-separatists-buk-a-bellingcat-investigation/)
- [Bellingcat: MH17, the open source investigation two years later (2016)](https://www.bellingcat.com/news/uk-and-europe/2016/07/15/mh17-the-open-source-investigation-two-years-later/)
- [Netherlands Public Prosecution Service: JIT update on the MH17 investigation (24 May 2018)](https://www.prosecutionservice.nl/latest/news/2018/05/24/update-in-criminal-investigation-mh17-disaster)
- [District Court of The Hague: transcript of the MH17 judgment hearing (17 November 2022)](https://www.courtmh17.com/en/summaries-and-news/news/transcript-of-the-mh17-judgment-hearing.htm)
- [IIPC: The WARC Format 1.1](https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/)
- [Internet Archive Help: Save pages in the Wayback Machine](https://help.archive.org/help/save-pages-in-the-wayback-machine/)
- [Wired: An Absurdly Basic Bug Let Anyone Grab All of Parler's Data (2021)](https://www.wired.com/story/parler-hack-data-public-posts-images-video/)
- [Gizmodo: Parler users breached deep inside U.S. Capitol building, GPS data shows (2021)](https://gizmodo.com/parler-users-breached-deep-inside-u-s-capitol-building-1846042905)
- [OWASP: Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [California Privacy Protection Agency: data brokers and DROP](https://cppa.ca.gov/data_brokers/)
