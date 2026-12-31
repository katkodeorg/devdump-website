# OSINT: open-source intelligence, done ethically

Open-source investigation for defence, threat intelligence and verification. Ethics and law come first, then collection plans, search operators, metadata, geolocation, shadows, archiving, and the MH17 and Parler cases.

Security · Foundation · 15 lessons · about 175 minutes · https://devdump.katkode.com/courses/osint-investigations

Why it matters: Recon for pentest and TI; SANS SEC497, TraceLabs; OSINT is a named roadmap.sh topic.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain what OSINT is, and apply the Berkeley Protocol's open, closed and restricted tests to a source
- Apply legal, authorisation and ethics gates before you collect, and explain why public does not mean permitted
- Write a collection plan, and use search operators and RDAP (Registration Data Access Protocol) to map your own organisation's footprint
- Read and strip photo metadata, and verify an image with provenance checks and perceptual hashing
- Geolocate a scene by elimination of candidates, and compute a time window from the length and direction of a shadow
- Preserve online evidence with captures, hashes and collection records that survive scrutiny
- Explain how predictable IDs, missing rate limits and metadata made the Parler archive possible, and fix these flaws
- Shrink your own footprint and your organisation's footprint, including breach checks that use k-anonymity

## Lesson 1: What OSINT is, and what it is for

**OSINT** stands for **open-source intelligence**. Here, *open source* is the intelligence world's phrase, not the software one. It means information that someone gathers openly, from sources anyone can reach, and not by secret means. In 2008, the Congressional Research Service (CRS, the US Congress's in-house research office) wrote a report called *Open Source Intelligence (OSINT): Issues for Congress*. The report describes OSINT as information "derived from overt, non-clandestine or non-secret, rather than hidden or covert collection".

Tiny example: your company's security team wants to know which of its own servers the whole internet can see. Nobody hacks anything. The team reads public certificate logs, public DNS and a search engine. Then the team writes down what a stranger could learn. That work is OSINT, done for defence.

Public information becomes *intelligence* only when it answers a question that someone needs answered. The CRS report quotes the US statutory definition. Under that definition, open-source information becomes intelligence when it is "collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement". An **intelligence requirement** is that question, written down before anyone starts to search.

The idea is old. The Foreign Broadcast Information Service (FBIS) monitored foreign radio and press. The CRS report notes that FBIS provided open-source products to the US government from February 1941. In November 2005, FBIS became part of a new National Open Source Center. The report also records an estimate by the analyst Sherman Kent: in peacetime, 80 percent of what policymakers needed was available publicly.

**Where the line between open and closed sits.** The main professional standard for this work is the **Berkeley Protocol on Digital Open Source Investigations**. The UN Office of the High Commissioner for Human Rights produced it in 2022, with the Human Rights Center at UC Berkeley School of Law. This course uses the Protocol throughout. Its tests:

- **Open source**: anything "any member of the public can observe, purchase or request without requiring special legal status or unauthorized access".
- **Closed source**: restricted or legally protected information, such as records from a court order. Information that you gather by *talking to* someone online is also closed source.
- **Leaked or hacked data** is technically public once someone posts it. But "there may nevertheless be legal and ethical restrictions" on its use.

**Animation: Sorting sources with the Berkeley Protocol's tests**
1. The tests run in order. Unauthorised access is checked first because nothing else matters if getting the data would be a crime.
2. An annual report passes every test: anyone can read it. Open source.
3. Court-ordered records need special legal status; chatting to an employee means interacting with a person. Both are closed source.
4. A hacked database posted online is public, but its use is restricted by law and ethics. Guessing a password is unauthorised access, so it is off limits entirely.

**Who uses OSINT, legitimately.**

- **Defenders**: you map your own organisation's exposure before an attacker does. The name for this work is attack surface discovery.
- **Threat intelligence analysts**: they track the public infrastructure and claims of adversaries (see the course *Cyber threat intelligence*).
- **Journalists and human rights investigators**: they verify videos and claims. Bellingcat, an independent investigative collective founded in 2014, did this work for the downing of flight MH17 (lesson 11).
- **Penetration testers**: they use OSINT in the recon phase of an authorised test (see *Penetration testing methodology and recon*).

Attackers use the same techniques for reconnaissance. The difference is not the technique. The difference is the purpose, the permission and the harm. For that reason, the next lesson comes before any technique.

> **warn:** OSINT is not "anything on the internet is fair game". **Doxxing** means publishing documents and personal details about someone. If you collect and combine public facts about a private person to expose, harass or locate them, that act is doxxing. Doxxing can be a crime, and it is always a harm. This course does not teach it.

> **key:** OSINT = public sources + a written question + analysis that answers it. Public does not mean permitted. The Berkeley Protocol separates open, closed, and open-but-restricted information.

**Quiz:** Under the Berkeley Protocol, which of these is closed-source information?
A. A company's published annual report
B. A satellite image anyone can buy from a commercial provider
C. Details an investigator learns by messaging an employee on a social network
D. A public video on a video-sharing site

*Answer:* C. Details an investigator learns by messaging an employee on a social network. The Protocol treats information that an investigator gets "through communication with" internet users as closed source. Buying satellite imagery is fine, because open source includes what the public can purchase.

**Quiz:** Public information becomes intelligence, in the statutory definition, when it...
A. is collected and delivered to address a specific requirement in time to be useful
B. is classified by a government agency
C. comes from at least three independent sources
D. is gathered with automated tools

*Answer:* A. is collected and delivered to address a specific requirement in time to be useful. The definition ties intelligence to timely delivery to an appropriate audience for a specific requirement. Classification, source counts and automation are not part of the definition.

## Lesson 2: Ethics and law first: public is not the same as permitted

We cover the limits before any technique.

Ask three questions first, every time: **Is it legal? Am I authorised? Is it ethical?** The course *Cyber law, ethics and the security researcher* covers the law in depth. This lesson sets out what matters for OSINT.

Tiny example: a colleague asks you to "quickly find out where the customer who left that angry review lives". You may be able to find every individual fact. But if you put the facts together for that purpose, you profile a private person with no legitimate reason. You could also put that person in danger. The answer is no.

**Data protection law still applies to public data.** The Information Commissioner's Office (ICO) is the UK regulator. The ICO says plainly: "The fact that personal data is publicly available does not mean that individuals no longer have the right to be informed". The ICO lists social media and Companies House among such sources.

The GDPR (General Data Protection Regulation) is the EU law that the UK kept as UK GDPR. Under the GDPR, collection of personal data needs a purpose and a lawful basis, whatever the source.

The Berkeley Protocol's **legality** principle says the same: "Even though information may be publicly available, it does not mean that there are no privacy implications in its collection and use."

The Protocol also warns about the **mosaic effect**: pieces that are harmless alone can identify or expose someone when you combine them. The course *Privacy engineering* shows this mechanism in its linking-attack lessons.

**The Berkeley Protocol's ethical principles**, in short:

- **Dignity**: protect the safety of witnesses, victims and even the accused. Do not show more suffering than needed.
- **Humility**: know your limits, and take responsibility for errors. Correct them, or report them to those who can limit the harm.
- **Inclusivity**: bring in perspectives beyond your own.
- **Independence**: avoid conflicts of interest.
- **Transparency**: avoid misrepresentation. The Protocol notes that if you join closed groups "under false pretences", you may violate privacy and taint an investigation.

The Protocol's methodological principles add **accuracy** (no overstated conclusions) and **data minimisation**. Data minimisation means that you collect only what is "justified for an articulable purpose", "necessary" and "proportional". So the Protocol favours itemised, manual collection over bulk, automated collection. It also notes that automation may be appropriate in some cases.

**Animation: An ethics gate that runs before any collection**
1. First gate: is there a written requirement? A request with no documented purpose stops here.
2. Mapping your own exposure passes every gate: written purpose, a mandate from the organisation, no private person targeted, no deception.
3. Finding where an ex-customer lives fails at the very first gate. It would also fail the private-person gate: there is no lawful basis to profile them.
4. Verifying a viral video is legitimate, but publishing a wrong verdict could hurt people, so a second reviewer is required first.

**Case: the Boston Marathon bombing and Reddit, April 2013.** Reddit is a discussion site. After the bombing, Reddit users ran a thread to identify the bombers from public photos. The BBC reported on 23 April 2013 that the thread "wrongly named several people as suspects". They included a 17-year-old and a missing 22-year-old.

The family of the missing person had set up a Facebook page to find them. The family had to suspend that page because of the amount of negative comments they received. Reddit published a public apology. The apology said that some activity on the site "fuelled online witch hunts and dangerous speculation which spiralled into very negative consequences for innocent parties."

Nobody hacked anything. Every input was public. The harm came from people who identified others from images without training, without verification and without restraint. The Berkeley Protocol warns about this kind of identification directly: lay identification of people "can be inaccurate, prejudicial and/or otherwise problematic".

**Animation: How public speculation became harm in 2013**
1. Public photos from a public event: open-source material, nothing wrong yet.
2. A crowd starts matching faces to people with no training and no requirement beyond curiosity.
3. Names get attached to guesses. Without verification, a guess looks like a finding.
4. Amplification spreads the false names faster than corrections; innocent people and their families bear the cost.
5. Where the gates would have stopped it: no mandate to identify anyone, no verification, no review before publishing. Identification belonged with investigators and forensic experts.

> **warn:** This course has these red lines:
> 
> - No locating, profiling or tracking of specific private individuals.
> - No misrepresentation to get access.
> - No use of credentials or data from breaches.
> - No publishing of personal details.
> 
> Worked examples use your own organisation, a fictional company (Northwind, under the reserved `.example` domain), or public institutions and already-public cases.

> **key:** Ask legal, authorised, ethical before every task. Public data is still personal data. When you combine public data, you can create a harm that none of the pieces had alone.

**Quiz:** Why does the ICO say public availability does not end data protection duties?
A. Because public data is always copyrighted
B. Because individuals keep rights such as being informed even when their data was public
C. Because only governments may collect public data
D. Because the GDPR bans all web searches about people

*Answer:* B. Because individuals keep rights such as being informed even when their data was public. The ICO's guidance says that publicly available personal data still carries the right to be informed (unless an exception applies). Collection still needs a lawful basis. The guidance does not ban searching; it regulates processing.

**Quiz:** In the 2013 Reddit case, which missing control would have prevented the harm most directly?
A. A faster website
B. Using more photos
C. Better image resolution
D. Not publishing identifications without a mandate, expert verification and review

*Answer:* D. Not publishing identifications without a mandate, expert verification and review. The harm came from naming people on unverified guesses. More photos or sharper photos would have produced more confident wrong guesses. The fix is process: a mandate, verification by qualified people, and review before publication.

## Lesson 3: Requirements and collection plans: decide before you search

If you search without a question, you get a pile of facts and a privacy problem. Professionals start with **requirements** (the questions) and a **collection plan**. A collection plan says which sources answer which question, under what legal basis, and how long you keep the results.

Tiny example: Northwind's security lead asks, "What could an attacker learn about our VPN from public sources?"

That one question includes some sources: certificate logs, search engines and the company's own documents. It excludes others: employees' private social media, family members and home addresses.

The Berkeley Protocol describes six phases. The phases repeat as new leads appear:

1. **Online inquiry** (searching).
2. **Preliminary assessment** (is this material relevant and reliable enough to keep?).
3. **Collection**.
4. **Preservation**.
5. **Verification**.
6. **Investigative analysis**.

The Protocol asks investigators to "document their activities during each phase".

The intelligence cycle is the same loop, seen from the customer's side. Its stages are direction, collection, processing, analysis, dissemination and feedback. The course *Cyber threat intelligence* covers that cycle. Here we focus on the investigator's discipline: write the plan, follow it, and record deviations.

**Animation: The Berkeley Protocol's investigation cycle**
1. A written requirement starts the cycle. Everything later is judged against it.
2. Online inquiry finds candidate material; preliminary assessment discards what is irrelevant or unreliable before it is collected (data minimisation).
3. Collection and preservation capture what passed, with hashes and a record of who, when and how (lesson 12).
4. Verification and analysis test the material and answer the requirement. New leads send you back to inquiry, inside the same plan.

**A collection plan** is a table. For each requirement, the plan lists the sources, the legal basis for their use, what exactly you will keep, and for how long. When you write the legal basis, you must face that question early. When you write a retention period, you stop the evidence folder of an investigation from becoming a permanent dossier.

**How to grade what comes back.** Each source gets a reliability judgement, and each item gets a credibility judgement. The course *Cyber threat intelligence* teaches the Admiralty code for this grading. The Berkeley Protocol adds questions specific to online material. For example, does the source's posting history fit who they claim to be? And have you found the *first copy found online*, or a later repost?

**Animation: Checking a collection plan before work starts**
1. Two requirements about Northwind's own systems name a legal basis and a retention period.
2. The third asks what data brokers sell about the chief executive. That can be legitimate executive protection, but only with the executive's agreement and a lawful basis, and the plan has neither yet.
3. The check refuses to start until the gap is filled. Cheap to fix now; expensive to explain after the data is collected.

> **tip:** Write stop conditions into the plan. For example: "if a source exposes a private individual's personal details, do not collect them; note the exposure and move on". A decision made in advance is easier than a decision in the middle of a search.

**Predict:** You review Northwind's exposure and find a public spreadsheet. It lists every employee's personal mobile number. Your requirement is about the VPN. What do you collect?

*Answer:* **Only the fact of the exposure, not the data.** Record the URL, the time, and the fact that the file contains personal phone numbers. Report the file so that someone can take it down. Do not download or copy the numbers.

Data minimisation says that you collect only what the requirement needs. Here the finding is "this file is exposed", and that finding needs no copy of the contents. Many organisations' rules also require you to report an exposure of personal data to their privacy or data protection officer.

> **key:** No requirement, no collection. A plan that names sources, legal basis and retention keeps an investigation focused, defensible and small.

**Quiz:** Why does the Berkeley Protocol favour itemised, manual collection over bulk automated collection by default?
A. It follows from data minimisation: collect only what is relevant to the investigation
B. Automated tools are illegal
C. Courts refuse all evidence collected by scripts
D. Manual collection is faster

*Answer:* A. It follows from data minimisation: collect only what is relevant to the investigation. Data minimisation favours collection of only relevant items. The Protocol notes that automation "may be appropriate in some cases". It also says that automated tools must be explainable in court. So automation is not banned.

**Quiz:** In the Berkeley Protocol's cycle, what is the preliminary assessment for?
A. Writing the final report
B. Publishing early results
C. Deciding whether found material is relevant and reliable enough to collect at all
D. Hashing collected files

*Answer:* C. Deciding whether found material is relevant and reliable enough to collect at all. Preliminary assessment sits between inquiry and collection, so that you never collect irrelevant or unreliable material. Hashing belongs to collection and preservation.

## Lesson 4: Your own footprint while investigating: OPSEC and bias

Every page you open as an investigator is a request to someone else's server. That server keeps logs. **OPSEC** (operations security) is a military term. The [NIST glossary](https://csrc.nist.gov/glossary/term/operations_security) defines it as a "systematic and proven process by which potential adversaries can be denied information" about capabilities and intentions. For OSINT, OPSEC means that you know what you reveal while you look.

Tiny example: you research a phishing site that targets your company. You use your work laptop, and you are logged in to your work browser profile. The server of the phishing operator logs your company's IP address and maybe the name of your company intranet. The operator now knows that someone has noticed their site.

**What a website sees when you visit**:

- Your **IP address** (Internet Protocol address: the number that identifies your connection on the internet). Your IP address often maps to your organisation.
- The **User-Agent** header: your browser and operating system.
- **Accept-Language**: your language settings.
- **Cookies** for that site: if you are logged in to the site, the site knows exactly who you are.
- The **Referer** header: the page you came from. The name is a [misspelling of "referrer"](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referer) that became official. Modern browsers use the `strict-origin-when-cross-origin` policy by default. MDN (Mozilla's web developer documentation) [documents](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy) that this policy sends only the origin to other sites, not the full path. An example origin is `https://intranet.northwind.example/`. Older clients or permissive policies send the full address.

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
*A tiny local server prints what any site can log. The full Referer leaks the path of the intranet case. Under the modern default policy, the browser sends only the origin, and the origin still names your intranet.*

**Animation: One visit, seen from the other side**
1. The investigator clicks a link from an internal case page to the site under investigation.
2. The request carries headers the investigator never typed: browser, language, the page they came from.
3. The site writes all of it to its log. Its operator can read the log at leisure.
4. Defensive habit: a separate research browser profile, not logged in anywhere, links opened from a clean page, and work done from the network your organisation designates for it.

**Research environments, not fake people.** The Berkeley Protocol asks organisations to make sure that equipment is "properly anonymized and non-attributable". Non-attributable means that nobody can trace the equipment back to the investigator or their organisation. The Protocol also asks organisations to run threat and risk assessments before online work. It discusses **virtual identities** (accounts not tied to the investigator's name) for security. But its transparency principle warns about misrepresentation, such as joining closed groups "under false pretences".

The rule in this course: passive viewing of public material from a separate, non-attributable environment is fine. Pretending to be someone to get access is out of scope.

**Bias is part of your footprint too.** The Protocol notes that "the browser, search engine, search terms and syntax used may lead to very different results". Location and history personalise those results. Run important searches in more than one engine, while logged out, and record the exact query.

> **tip:** Defender's mirror: your own web logs show researchers and attackers who look at you. Some early signals deserve a look by the security operations team: Referers from unusual sources, bursts of visits to old documents, or a scraper that walks your sitemap.

> **key:** Investigation leaves traces. Use a separate, logged-out research environment. Expect the other side to read its logs. Record your exact queries, because results differ by engine, location and history.

**Quiz:** You open a suspicious site from a link on your company's internal case page. You use a modern browser with default settings. What does the site most likely receive as Referer?
A. The full internal URL including the case number
B. Nothing at all, ever
C. Your email address
D. Only the origin of the internal page, such as https://intranet.northwind.example/

*Answer:* D. Only the origin of the internal page, such as https://intranet.northwind.example/. MDN documents strict-origin-when-cross-origin as the default. Under this policy, cross-origin requests get only the origin (on HTTPS to HTTPS). The intranet's name still leaks. For that reason, open research links from a clean page.

**Quiz:** Which practice best fits the Berkeley Protocol's transparency principle?
A. Joining a closed group with an invented persona to read its posts
B. Viewing public pages from a non-attributable research environment without pretending to be anyone
C. Messaging staff under a false name to ask about their VPN
D. Logging in with a leaked password to see private posts

*Answer:* B. Viewing public pages from a non-attributable research environment without pretending to be anyone. The principle accepts non-attribution for security. The principle warns against misrepresentation to gain access. Use of leaked credentials is unauthorised access.

## Lesson 5: Search operators: asking a search engine precise questions

A search engine is an index. A crawler has fetched pages and stored their words, and you query that store. **Search operators** are keywords that filter your query. They never touch the target site. You only ask the search engine what it already holds.

Tiny example: `vpn` returns pages anywhere that mention a VPN. `vpn site:northwind.example filetype:pdf` returns only PDF files on Northwind's own domain that mention a VPN. Two operators turned many results into a short list.

Google's own help page, *Refine Google searches*, documents these "popular operators":

- `"exact phrase"`: match the words in that order.
- `site:` limits results to a site or domain (including subdomains).
- `-word` excludes pages that contain a word.
- `filetype:` restricts results to a file type, such as `pdf`.
- `before:` and `after:` filter by the date when documents were last updated, for example `after:2026/03/10`.

Do not put a space after the colon: `site:nytimes.com` works, but `site: nytimes.com` does not. Google's Search Central documentation warns that the list from `site:` "is not always exhaustive". So if a page is absent from the results, that absence is not proof that the page does not exist.

**Animation: How each operator narrows a toy index of Northwind pages**
1. A plain word matches every page that mentions it, including someone else's blog about Northwind.
2. site: keeps only hosts that are northwind.example or end in .northwind.example. The other site's blog drops out.
3. filetype:pdf drops the HTML status page.
4. -press excludes the press release, leaving the one document that matters: an internal VPN guide that should never have been public.

**Animation: Results left after each operator (toy index)**
1. Each operator is a filter applied to the previous result set. Four results, then three, two, one.

**Google hacking, or dorking.** *Google hacking* or *dorking* means chaining operators to find specific kinds of sensitive files. OWASP is the Open Worldwide Application Security Project, a nonprofit security community. Its Web Security Testing Guide lists dorking as a reconnaissance step for authorised testers. The guide also mentions collections of such queries, such as the Google Hacking Database (GHDB). GHDB categories include "Files containing passwords", "Sensitive Directories", "Error Messages" and "Vulnerable Servers".

The guide's remediation advice: consider how sensitive design and configuration information is before you post it online. Also review what is already online at regular intervals.

So those categories make a useful checklist for defenders. Each category is a kind of thing that a search engine should never index on your domain.

**Defender view.**

- **Prevent**: keep nothing sensitive in a public web root. Put authentication on internal documents. Add a review step before files go on public servers. Note that `robots.txt` asks crawlers not to index paths, but it protects nothing. It also lists those paths for anyone who reads it.
- **Detect**: run the GHDB categories against your own domains with `site:` on a schedule. Alert on new results.
- **Respond**: first remove or protect the file. Then ask search engines to drop the cached copy. Then treat anything in the file (passwords, internal hostnames) as exposed, and rotate or change it.

> **warn:** Run operator searches against your own organisation, or against a client who has authorised the searches. A download of files that a search reveals, such as a password list, can itself be unauthorised access or handling of stolen data. Record that the result exists, and report it.

> **key:** Operators filter the search engine's copy, not the site. They are cheap and silent. For that reason, defenders should run them against themselves first.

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

*Answer:* A. It lists categories of exposure to search for on your own domains and fix. The GHDB categories (password files, sensitive directories, error messages) are a checklist of what a search engine should never index. The GHDB does not change search engines or block anyone.

**Quiz:** You find an indexed spreadsheet of staff passwords on your company's site. What comes first?
A. Open it to check whether the passwords are current
B. Post the finding to the team chat with the link
C. Remove or protect the file, then rotate every credential it might contain
D. Ask Google to remove it, and wait

*Answer:* C. Remove or protect the file, then rotate every credential it might contain. Stop the exposure at the source. Then assume that the contents are compromised, and rotate the credentials. If you open the file, you spread the data. De-indexing alone leaves the file reachable and the passwords valid.

## Lesson 6: Mapping your own organisation's public footprint

Most security teams do their most valuable OSINT work on themselves. The question is: what can a stranger learn about us without touching our systems? This work is **attack surface discovery** done from the outside. It is fully in bounds because the organisation is your own (or a client who has authorised the work in writing).

Tiny example: Northwind's careers page says "we use Okta and Jira". Okta is a sign-in service for staff accounts, and Jira is a ticket tracker. That one sentence tells a phisher which login page to fake and which ticket notifications staff expect. The sentence is not a vulnerability. But it is a fact about the attack surface, and someone should decide on purpose to publish it.

**The main public sources about an organisation**, and what each shows:

- **Domain registration data** from RDAP (below): registrar, creation and expiry dates, name servers.
- **DNS** (the Domain Name System): hostnames, mail and service providers.
- **Certificate Transparency (CT) logs**: public, append-only logs of certificates. A certificate proves a website's identity for HTTPS (TLS, Transport Layer Security, is the encryption behind HTTPS). Browsers such as Chrome and Safari require publicly trusted certificates to be in CT logs. So every hostname on such a certificate is public.
- **Search engines**: indexed documents and forgotten pages (lesson 5).
- **Code hosts** such as GitHub: configuration files and, too often, secrets in commit history.
- **Job adverts, press releases and staff posts about work**: technology stack, office locations, projects.
- **Published files**: document and photo metadata (lesson 7).

The course *Penetration testing methodology and recon* teaches DNS, CT and code-host recon step by step. This lesson adds registration data and the inventory view.

**RDAP** (Registration Data Access Protocol) replaced the old WHOIS service for registration data. RDAP queries are plain HTTPS addresses (RFC 9082), and the answers are JSON (RFC 9083). So a script can read them easily. ICANN (the Internet Corporation for Assigned Names and Numbers) coordinates domain names. ICANN announced that from 28 January 2025, RDAP is "the definitive source" for the registration data of generic top-level domains. RDAP takes the place of the sunsetted WHOIS services.

Many country-code domains still run WHOIS. The personal details of individual registrants are usually redacted. So for an organisation's domains, the useful fields are dates, registrar, name servers and status.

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
*A real RDAP query for example.com, a domain reserved for documentation (RFC 2606). DNSSEC (DNS Security Extensions) signs DNS answers so that they can be checked. True means the zone is signed. For your own domains, watch expiry and name servers.*

**Animation: Northwind's footprint: sources feeding one inventory**
1. Each public source answers a different question about the same organisation.
2. Registration, DNS and certificate logs give names and providers: what exists.
3. Search engines, code hosts and job adverts give context: what leaks and what technology is in use.
4. The inventory is compared with what the organisation thinks it has. Differences become findings with owners.

**Defender view.**

- **Prevent**: give every domain one owner and an expiry alert. Someone else can register a lapsed domain, and with it the email and trust that pointed at it. Add a review step for what job adverts and press releases say about internal tools. Turn on secret scanning on code hosts.
- **Detect**: run the inventory on a schedule and diff it. A new hostname in CT logs that nobody ordered is a signal to investigate. So is a new public repository.
- **Respond**: give each finding an owner and a deadline. Treat anything secret that was public as compromised. Rotate it, do not only delete it.

**Predict:** Northwind's RDAP record shows the main domain expires in 40 days and auto-renew is off. Is that a security finding or an admin chore?

*Answer:* **A security finding.** If the domain lapses, its website and email stop working. Someone else may then be able to register the domain. The new owner receives email sent to the old addresses, including password resets. They can also host pages that customers trust. Give the domain an owner, renew it, and turn on auto-renew and registrar locks.

> **key:** Point OSINT at yourself first. Together, registration data, DNS, certificate logs, search engines, code hosts and job adverts describe what an attacker sees. Diff an inventory of them on a schedule to turn that view into findings.

**Quiz:** Why is RDAP easier to automate than the old WHOIS?
A. It requires no internet connection
B. It shows registrants' home addresses
C. Queries are HTTPS addresses and replies are structured JSON
D. It only works for .com domains

*Answer:* C. Queries are HTTPS addresses and replies are structured JSON. RFC 9082 defines queries as HTTP URLs, and RFC 9083 defines JSON responses. So a script can parse the fields reliably. Personal data is usually redacted. RDAP also serves many top-level domains (TLDs, such as .com or .org), not only .com.

**Quiz:** A CT log shows a new certificate for `payroll-old.northwind.example` that no team requested. What should the security team do first?
A. Ignore it: certificates are public anyway
B. Treat it as a finding: find who requested it and whether the host should exist
C. Delete the CT log entry
D. Publish the hostname on social media to warn others

*Answer:* B. Treat it as a finding: find who requested it and whether the host should exist. An unexpected certificate means an unmanaged system or a certificate authority that issued a certificate wrongly. CT logs are append-only, so nobody can delete the entry. The right response is to find the owner.

## Lesson 7: Metadata: what photos and documents say about themselves

**Metadata** is data about data. The Berkeley Protocol lists typical examples: "the creator of a file, its date of creation, upload data, modifications, file size and geodata." Files carry metadata silently, and whoever downloads a file gets its metadata too.

Tiny example: a staff member photographs the new office kitchen for the company blog. The JPEG file records the camera model, the exact time and the GPS position of the phone. The blog post is harmless. The file may not be.

Photos use **Exif** (Exchangeable image file format). CIPA (the Camera & Imaging Products Association, the Japanese camera industry body) maintains the Exif standard. CIPA does this together with JEITA (the Japan Electronics and Information Technology Industries Association). The current edition is Exif 3.1 (CIPA DC-008, January 2026).

Documents carry metadata too. Office files record an author and a last editor. PDFs record the software that produced them.

Inside a JPEG, Exif data sits in tagged directories called IFDs (image file directories). The directories include:

- a main IFD (camera make and model)
- an Exif IFD (for example `DateTimeOriginal`, the time the camera took the picture)
- a GPS IFD.

Latitude and longitude are each stored as three numbers (degrees, minutes, seconds). Each also has a reference letter: N or S, E or W.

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
*Runs with Pillow (a Python imaging library). The test photo is made up. The coordinates are those of the Eiffel Tower.*

```
Camera: ExampleCam X100
Taken:  2025:06:21 14:05:09
GPS:    48.85840, 2.29450
After strip: {}
```
*Real output. Anyone who downloads photo.jpg reads the same three lines. The file clean.jpg carries no Exif at all.*

**Animation: Turning stored degrees, minutes, seconds into a map position**
1. The GPS IFD stores latitude as three numbers: 48 degrees, 51 minutes, 30.24 seconds, with reference N.
2. A minute is 1/60 of a degree and a second 1/3600, so each part is divided by its unit.
3. 48 + 0.85 + 0.0084 = 48.8584 degrees north. Longitude works the same way: 2 + 17/60 + 40.2/3600 = 2.2945 east. S or W would make the value negative.

**Using metadata as an investigator.** Metadata can support a claim or undermine it. But metadata is easy to edit, and it is often missing. The Berkeley Protocol warns that platforms "often transcode uploaded media", which means that they re-encode it. So the metadata you see may describe the platform's re-encoded copy, not the original. Treat metadata as one clue that you must corroborate (confirm with independent evidence), never as proof on its own.

**Case: Parler, January 2021.** Parler was a social network. Its public posts were archived in bulk (lesson 13). Gizmodo reported that the site "had no mechanism in place to strip sensitive metadata" from uploaded videos. Gizmodo used GPS coordinates from 618 Parler videos to place hundreds of them near the US Capitol during the riot of 6 January 2021.

The platform did not strip metadata, so ordinary uploads became location records. The 2018 leak through the Strava heatmap is the aggregate version of the same lesson. Strava is a fitness-tracking app, and its heatmap showed users' activity. The course *Privacy engineering* covers that case.

**Defender view.**

- **Prevent**: strip metadata in the publishing workflow (website uploads, press kits, document exports). Use an allowlist of fields to keep, not a list of fields to remove. Turn off location tagging in the cameras of work phones where nobody needs it.
- **Detect**: at regular intervals, download your own published files. Check them for GPS tags, author names and internal paths.
- **Respond**: replace the file. Then remember that copies and caches may persist. Assume that someone saw the data.

> **warn:** Stripping Exif is not the only step. Other containers can also reveal location:
> 
> - XMP (Adobe's Extensible Metadata Platform)
> - IPTC fields (from the photo metadata standard of the International Press Telecommunications Council)
> - document properties.
> 
> The picture itself can reveal location too, for example a street sign or a view from a window. Look at what the image shows, not only its tags.

> **key:** Files describe themselves. Read metadata as one clue that needs corroboration. Remove metadata from everything you publish.

**Quiz:** A video downloaded from a social platform has a creation date one day after the event it claims to show. What is the best conclusion?
A. The metadata may describe the platform's re-encoded copy; corroborate the date by other means
B. The video is fake
C. The event happened a day later than reported
D. Metadata is always accurate, so the uploader lied

*Answer:* A. The metadata may describe the platform's re-encoded copy; corroborate the date by other means. The Berkeley Protocol notes that platforms transcode uploads. So the metadata may describe the new file, not the original. A date mismatch is a question to investigate, not a verdict.

**Quiz:** Which publishing control best prevents GPS leaks from staff photos on the company website?
A. Asking staff to be careful
B. Removing only the GPSLatitude tag
C. Blurring faces
D. Re-encoding uploads and keeping only an allowlist of safe fields

*Answer:* D. Re-encoding uploads and keeping only an allowlist of safe fields. An allowlist removes everything that is not explicitly needed, including tags that nobody thought of. Removing one tag leaves longitude and other location fields. Blurring faces does nothing for metadata.

## Lesson 8: Verifying images and claims: provenance, reposts and hashes

Most false images online are not clever fakes. They are real pictures from another time or place, reposted with a new caption. Verification starts with two questions: where did the image come from, and when did it first appear?

Tiny example: a photo of a flooded street spreads widely online with the caption "this morning in our city". A reverse image search takes a picture as the query and finds matching pictures. Here, it finds the same photo in a news article from four years earlier, in another country. The picture is real, but the claim is false. The Berkeley Protocol calls this pattern **decontextualisation**.

**The Berkeley Protocol's three angles on any item**:

- **Source analysis**: who posted the item, and does the post fit their history? Find the **provenance**, the earliest known appearance. The Protocol advises the phrase "first copy found online" rather than "the first copy online". The original may have been deleted, or shared privately first.
- **Technical analysis**: the file itself, including metadata (lesson 7) and signs of editing.
- **Content analysis**: what the picture shows. Check the content against "objectively verifiable information", such as the weather that day or the location of a building. Geolocation (lesson 9) and chronolocation (lesson 10) are part of content analysis too.

The Protocol also warns about **circular reporting**. Five articles that all cite one unverified post are one source, not five.

**How a search engine finds "the same picture".** Cryptographic hashes such as SHA-256 change completely if one pixel changes. So they cannot match a resized repost. **Perceptual hashes** summarise what the picture looks like instead.

Neal Krawetz, a forensics researcher, described a simple perceptual hash called **dHash** (difference hash). Krawetz published it on the Hacker Factor blog in 2013. The steps are:

1. Convert the image to grayscale.
2. Shrink it to 9x8 pixels.
3. For each row, record whether each pixel is brighter than its right-hand neighbour.

Eight comparisons per row times eight rows gives 64 bits.

You compare two images by their **Hamming distance**, the number of bits that differ. Krawetz's thresholds:

- 0 means the same hash, and likely a similar picture.
- 1 to 10 means potentially a variation.
- Over 10 means likely a different image.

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
*Condensed from a script that we ran with Pillow. The output is real. Resizing and brightening do not change the hash. Cropping and mirroring do.*

**Animation: Hamming distance from the original (64 bits)**
1. Resized and brightened: distance 0. dHash survives the changes reposting usually makes.

**Predict:** A disinformation account mirrors an old photo left to right and crops it before reposting. Will a dHash-style lookup still find the original?

*Answer:* **Probably not.** In the run above, cropping gave a distance of 21 and mirroring gave 24. Both are well past Krawetz's threshold of 10. Real reverse image search engines use more robust features than dHash. But crops and mirrors are still a known way to escape matching. So mirror the image yourself before you search, search distinctive crops, and use more than one engine.

**Content Credentials.** The C2PA (Coalition for Content Provenance and Authenticity) specification lets cameras and editing tools attach a signed **manifest** to a file. The manifest holds **assertions** about how the file was made and edited. Cryptographic hashes bind the assertions to the content, and the tool signs them. A validator can confirm that the manifest is intact and matches the content.

The specification states that it should not provide value judgements about whether provenance data is "good" or "bad". A valid manifest says who signed what. It does not say that the scene is true. A missing manifest proves nothing either. Most images have no manifest, and stripping a manifest is easy.

> **key:** Ask where and when an image first appeared before you ask whether someone edited it. Perceptual hashes find reposts. Provenance and corroboration decide the claim.

**Quiz:** Two news articles and three social posts all report the same event, each linking back to one anonymous video. How many independent sources do you have?
A. Five
B. One
C. Three
D. None, since anonymous videos cannot be used

*Answer:* B. One. This pattern is circular reporting: everything traces back to one video. You can still verify anonymous material on its content. So you have one source to verify, not none and not five.

**Quiz:** Why can a SHA-256 hash not find a resized repost of a photo, while dHash can?
A. SHA-256 is too slow for images
B. dHash uses a secret key
C. SHA-256 changes completely when any byte changes; dHash compares brightness patterns that resizing keeps
D. SHA-256 only works on text

*Answer:* C. SHA-256 changes completely when any byte changes; dHash compares brightness patterns that resizing keeps. Cryptographic hashes are designed so that any change gives an unrelated hash. dHash records which neighbour is brighter. That brightness pattern survives resizing and uniform changes in brightness.

## Lesson 9: Geolocation: finding where a picture was taken

**Geolocation**, in the Berkeley Protocol's words, is "the identification or estimation of the location of an object, an activity or the location from which an item was generated". One example is "identifying unique geographic features in a photograph with their actual location on a map". Investigators use geolocation to test claims like "this video shows an attack in town X".

Tiny example: a video claims to show a protest outside a city's town hall. The town hall has a clock tower with four windows, but the video shows a tower with three. Before any other analysis, the claim is in doubt.

**The method** follows a guide by Eliot Higgins, the founder of Bellingcat. Higgins published the guide in 2014, on how to geolocate videos from Libya.

1. **List clues** in the image. Look for landmarks (a minaret, a tower) and road features (a central median, lane widths, curves, junctions). Also note building types and heights, vegetation, and signs and their language.
2. **Bound the area** with the claim and the context: which town, which district.
3. **Search satellite imagery** of that area for the most distinctive clue first. Higgins used a mosque's minaret and dome. Higgins then checked the road's curve and the trees opposite.
4. **Eliminate candidates** clue by clue, until one place fits everything.
5. **Confirm with something independent**: another feature at the right position. An example is an open area at the right point in the video.

The Protocol calls this method **spatial analysis**. It asks investigators to check features "at an appropriate resolution" against satellite images and maps.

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

> **warn:** Geolocate places and events, not private people. If you find where a private individual lives or goes from their photos, that is stalking, whatever the technique is called. Practise on public landmarks, on games built for geolocation practice, or on published case studies.

**Failure modes.**

- **Confirmation bias**: you decide on the answer and then see matching features. The Berkeley Protocol's objectivity principle asks for multiple working hypotheses. Actively look for features that would *disprove* your match.
- **Old imagery**: satellite and street-level pictures may predate construction or demolition. Note the imagery date.
- **Generic features**: a median strip and a minaret describe thousands of junctions. A match needs a combination that nothing else in the area has.

**Defender view.** The same method works against your organisation. Photos of a secure site's interior, a badge on a lanyard or a window view can place a sensitive facility. Review photos before publication for what they show, not only for their metadata.

> **key:** List clues and bound the area. Eliminate candidates, with the most distinctive clue first. Then confirm with an independent feature. Report what matched and what you could not check.

**Quiz:** Your best match fits three of four clues, but a building visible in the video is missing from the satellite image. What is the right next step?
A. Declare the match, since three of four is strong
B. Discard the candidate immediately
C. Ignore the building as noise
D. Check the imagery date; if the building is newer than the imagery, look for more recent imagery to confirm

*Answer:* D. Check the imagery date; if the building is newer than the imagery, look for more recent imagery to confirm. Imagery age is a known failure mode. A missing building can mean the wrong place or old imagery, so resolve which one before you decide. To declare the match or to discard it without a check is premature in both cases.

**Quiz:** Why look for features that would disprove your candidate location?
A. To counter confirmation bias, as the Berkeley Protocol's objectivity principle asks
B. Because courts require exactly ten features
C. To make the investigation take longer
D. Because satellite images are always wrong

*Answer:* A. To counter confirmation bias, as the Berkeley Protocol's objectivity principle asks. Investigators tend to see what they expect. The Protocol's countermeasure is to test for disconfirming evidence and to keep multiple hypotheses.

## Lesson 10: Chronolocation: telling the time from shadows

**Chronolocation** is "the corroboration of the dates and times of the events depicted", for example by "examining the length of the shadows made by sunlight" (Berkeley Protocol). Shadows are a clock that anyone can read. The reason is that you can calculate the sun's position exactly for a known place and date.

Tiny example: a photo claims to show a rally at 9 in the morning in Paris in June. The shadows are short and point roughly north. But in Paris in June the sun is in the east at 9, so shadows point west and are long. Something is wrong with the claim.

**The geometry.** The sun's position is two angles. **Elevation** is the sun's height above the horizon. **Azimuth** is its compass direction, measured clockwise from north (90 east, 180 south, 270 west). Take an upright object of height $h$ on flat ground. The shadow length $s$ depends only on elevation, and the shadow points directly away from the sun:

$$
\frac{s}{h} = \frac{1}{\tan(\text{elevation})} \qquad \text{shadow azimuth} = \text{sun azimuth} + 180^{\circ}
$$
*We assume flat ground and an upright object. Slopes and leaning objects need correction.*

Published astronomy equations give the sun's angles for any place and time. The US National Oceanic and Atmospheric Administration (NOAA) documents the equations behind its solar calculator, "based on equations from Astronomical Algorithms, by Jean Meeus". The script below uses them for the Eiffel Tower on the summer solstice, 21 June 2025. The script makes no correction for atmospheric refraction, which is a small effect except near the horizon. An independent library, astral, gave the same angles to one decimal place.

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

**Worked example (fictional photo).** A photo is said to come from the Champ de Mars on 21 June 2025. It shows a 1.8 m lamp post with a 1.3 m shadow that points roughly northeast.

- Ratio: $1.3 / 1.8 = 0.72$, so the elevation is about 54.2 degrees.
- We search the day minute by minute. The sun reaches that elevation at **11:44** (sun azimuth 123.5, shadow pointing 303.5, northwest). The sun reaches the same elevation again at **16:01** (sun azimuth 236.4, shadow pointing 56.4, northeast).
- The shadow points northeast, so the photo fits about 16:00, not late morning. If we allow an error of 0.05 in the ratio, the window is 15:47 to 16:14.

Length alone gave two answers, and direction picked one. A caption that claims "midday" would not fit.

**Animation: Sun elevation at the Eiffel Tower, 21 June 2025 (degrees)**
1. Elevation rises and falls through the day, peaking near 13:53 local time (solar noon falls late on the clock because Paris keeps UTC+2 in summer while lying about 2 degrees east of Greenwich).
2. The two moments near 54 degrees: just before 12:00 and just after 16:00. Only the afternoon one has shadows pointing northeast.

**Limits.** Chronolocation needs these things:

- the right date and place first (geolocation comes before chronolocation)
- an object that you can assume is vertical
- a known or estimated height
- flat ground.

Lens distortion and perspective change apparent lengths. So investigators measure against objects in the same plane, or use satellite imagery to find true directions. Report a time *window*, not a minute.

Bellingcat used exactly this reasoning in its 2014 MH17 report. Shadows in a photo from Torez put the time at about 12:30. That time matched timestamped posts that reported a convoy at 12:07, 12:15 and 12:26 (lesson 11).

> **key:** Shadow length gives the sun's elevation, and shadow direction gives its azimuth. For a known place and date, an astronomical calculation turns both angles into a time window.

**Quiz:** A 2 m sign casts a 2 m shadow. What is the sun's elevation?
A. 90 degrees
B. 30 degrees
C. 45 degrees
D. 60 degrees

*Answer:* C. 45 degrees. s/h = 1 means tan(elevation) = 1, so the elevation is 45 degrees. A higher sun would give a shorter shadow. At 30 degrees, the ratio would be about 1.73.

**Quiz:** Shadow length matches two times of day. What resolves which one?
A. The colour of the sky
B. The shadow's direction, which follows the sun's azimuth
C. The photo's file size
D. Nothing; it can never be resolved

*Answer:* B. The shadow's direction, which follows the sun's azimuth. Before noon the sun is in the east, and shadows point west. After noon the reverse is true. Direction separates the two times that share an elevation.

## Lesson 11: Case: MH17 and the open-source trail of a missile launcher

On 17 July 2014, Malaysia Airlines flight MH17 was shot down over eastern Ukraine. All 283 passengers and 15 crew, 298 people, were killed. Within hours, photos and videos appeared on social media. They showed a Buk surface-to-air missile launcher moving through the region. Official reports call the self-propelled launcher vehicle a TELAR, short for transporter erector launcher and radar.

This lesson follows how open-source investigators, led by Bellingcat, used the methods of lessons 7 to 10 on that public material. It also shows how their findings later compared with the work of official investigators and a court.

The case is public and is about a military vehicle, not about private individuals. That is why the case is a model for this course.

**What Bellingcat's November 2014 report did** (*Origin of the Separatists' Buk*):

- **Collected** photos and videos posted on VKontakte and Odnoklassniki (Russian social networks), YouTube, Twitter and Instagram. It also collected press photos.
- **Geolocated** each one. It placed a photo from the French weekly Paris Match on a motorway in Donetsk. It placed a photo in Torez at its exact spot. It placed a Snizhne photo at a street address less than 1 km from a video of the same vehicle. It placed a video from Luhansk by matching a billboard. That result contradicted a Russian Defence Ministry claim about the place.

**How the report fixed the times and identified the vehicle:**

- **Chronolocated** the items. Shadows in the Donetsk photo were consistent with the publisher's "about 11 am". Shadows in Torez indicated about 12:30, which matched timestamped posts at 12:07, 12:15 and 12:26. Snizhne shadows indicated about 1:30 pm.
- **Identified the vehicle** by a "fingerprint" of markings and damage to its side skirts. Bellingcat compared the fingerprint with 16 videos of a convoy that moved from Kursk in Russia on 23 to 25 June 2014. The match linked the vehicle to a launcher numbered 3x2 (its middle digit worn off) of Russia's 53rd Anti-Aircraft Missile Brigade.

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
*A consistency check of the reported sightings. Times only move forward, and places only move along the road. Three different kinds of timing evidence agree, and that agreement makes the timeline strong.*

**How it held up.** On 24 May 2018, the Joint Investigation Team (JIT, the Dutch-led criminal investigation) made an announcement. The JIT was convinced the launcher "originates from the 53rd Anti Aircraft Missile brigade", based in Kursk. It had found a combination of features that "can be considered as a fingerprint". Those features appeared on only one launcher. That launcher had travelled in the brigade's convoy from 23 to 25 June 2014.

On 17 November 2022, the District Court of The Hague gave its verdict. It convicted three defendants of causing the crash and of the murder of all 298 people on board. It acquitted a fourth defendant.

The court found that the launcher had been moved from Donetsk through Makiivka, Zuhres and Torez to Snizhne, and on towards Pervomaiskyi. Footage and telephone mast data supported that route. The court also commented on two sets of images:

- Photos of the missile's smoke trail, taken from a balcony in Torez: "Nothing indicates any tampering".
- The images of the launcher: they had been "verified to the extent possible with regard to location and timing".

**Animation: From social media posts to a verdict (years after January 2014)**
1. July 2014: the shootdown, and within days the first public photos and videos of the launcher.
2. November 2014: Bellingcat's report geolocates and chronolocates the route and links the launcher to the June convoy. July 2016: its two-year update finds Russia's published satellite images were manipulated.
3. May 2018: the JIT names the 53rd brigade, using a vehicle fingerprint like the one open-source researchers built.
4. November 2022: the court's verdict, with footage verified for location and timing alongside intercepts and phone data. Open sources were one strand of the evidence, not the whole case.

**Lessons for practice.**

- **Many weak signals, each checked independently, make a strong case.** No single photo proved anything. The route, the times and the vehicle fingerprint proved it together.
- **State limits.** The 2014 report said plainly where a link "has not been possible to establish". It called one similarity "certainly not in any way conclusive".
- **Verify the other side's evidence too.** Bellingcat's 2016 update examined satellite images that the Russian Defence Ministry released on 21 July 2014. It reported that they were "so heavily manipulated that it lacks any credibility as evidence". The finding came from forensic image analysis by the James Martin Center for Non-Proliferation Studies. That research centre is at the Middlebury Institute of International Studies at Monterey.
- **Hand over to the formal process.** Courts weighed open sources alongside intercepts, witness testimony and forensic evidence.

> **key:** MH17 is the model. Geolocate each item, and chronolocate it with independent methods. Fingerprint the object and state the limits. Then let formal investigators test the findings.

**Quiz:** What made the 17 July timeline in Bellingcat's report persuasive?
A. Several independent kinds of timing evidence (stated times, shadows, timestamped posts) agreed with one route
B. A single high-resolution photo
C. A confession posted online
D. The number of people who shared the photos

*Answer:* A. Several independent kinds of timing evidence (stated times, shadows, timestamped posts) agreed with one route. Independent methods that agree make a timeline robust. Sharing counts measure popularity, not evidence. No single photo carried the case.

**Quiz:** How did the court treat the open-source photos and videos?
A. It excluded them as unreliable social media
B. It used them as one strand, verified for location and timing and checked for tampering, alongside other evidence
C. It relied on them alone
D. It accepted them without any checks

*Answer:* B. It used them as one strand, verified for location and timing and checked for tampering, alongside other evidence. The judgment describes three things. The footage was verified for location and timing, and the court found no tampering. The court weighed the footage with intercepts and phone data.

## Lesson 12: Archiving: capturing evidence that will still be trusted later

Online material disappears. Posts are deleted, accounts are suspended, and pages are edited. The Berkeley Protocol warns that without "timely preservation", once-public information can become unavailable. A screenshot alone is weak evidence, because anyone can edit one. **Preservation** means capturing material completely, in a way that proves it has not changed since.

Tiny example: Northwind's status page says the VPN is degraded on Tuesday. On Wednesday the page says the VPN is normal, and it keeps no history. Suppose the incident review needs Tuesday's text. Only a capture taken on Tuesday, with a recorded time and a hash, can show what the page said.

A **hash** is a short fingerprint that a hash function, such as SHA-256, computes from the bytes of a file.

**What the Berkeley Protocol says to capture.** The Protocol calls the first three items "a minimum standard for providing evidence in court":

1. The **target web address** (URL).
2. The page's **HTML source code**. The source holds more than the visible page.
3. A **full-page capture** with the date and time.
4. **Embedded media** such as images and videos, as files.
5. **Embedded metadata** and **contextual data** such as comments and upload details, where relevant.
6. **Collection data**: who collected it, from which machine and IP address, and with which virtual identity, if any. Collection data also includes when it was collected, from a clock synchronised with NTP (Network Time Protocol).
7. A **hash value** for each file at the point of collection, using the currently accepted standard. The Protocol points to NIST for guidance.

The course *Incident response and digital forensics* teaches chain of custody (a record of who held the evidence, and when). The same idea applies here.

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
*A capture record for two stand-in files. The record uses SHA-256. Anyone can recompute the hashes later and compare them.*

**Animation: Capturing a page so the capture can be trusted later**
1. The analyst fetches the page from a research environment, saving the HTML and a full-page screenshot.
2. Optionally, an independent public archive also captures it. A third party's copy is harder to dispute.
3. Files are hashed immediately and stored with the collection record: URL, UTC time, collector, purpose.
4. Months later a reviewer recomputes the hashes. A match shows the files are unchanged since collection.

**Predict:** After collection, someone opens page.html and adds a single space at the end. How different is the new SHA-256 hash?

*Answer:* **Completely different.** A test run gave `e8ee6dbf9b0e663b5b74df87cb89ee51a9e6fc2ff4e5e6422b7f82ef5b6319f7` instead of `491c710c...`. That difference is the point: any change, however small, is detectable. So a matching hash shows that nothing changed. The hash cannot show *what* the page said before collection. It shows only that the stored copy has not changed since.

**Tools that do this at scale.** The **WARC** format (Web ARChive, ISO 28500) stores the actual HTTP requests and responses of a crawl as records. The International Internet Preservation Consortium maintains the format. Every record must carry a `WARC-Record-ID`, `Content-Length`, `WARC-Date` (UTC) and `WARC-Type`. A record may also carry digests of its contents:

```
WARC/1.1
WARC-Type: warcinfo
WARC-Date: 2006-09-19T17:20:14Z
WARC-Record-ID: <urn:uuid:d7ae5c10-e6b3-4d27-967d-34780c58ba39>
Content-Type: application/warc-fields
Content-Length: 381
```
*The start of a record, abridged from the example in the WARC 1.1 specification. Record types include warcinfo, request, response, resource, metadata and revisit.*

The **Internet Archive's Save Page Now** captures a single page on request. It returns a permanent address for the copy. Its help page notes two limits. Save Page Now saves the page's images and style sheets, but not the pages it links to. Also, some sites prohibit crawling.

Public archives are good corroboration. But they capture what *their* crawler saw. That view may differ from what you saw while logged in or in another country.

**Do not archive what you should not keep.** Data minimisation still applies. Archive the post that answers the requirement, not a whole profile of a bystander.

> **key:** Capture the URL, the source, a full-page image and the media. Record who, when (UTC, from a synced clock) and why. Hash every file at collection, and keep a read-only copy.

**Quiz:** Which item is not part of the Berkeley Protocol's minimum standard for court evidence?
A. The URL
B. The HTML source code
C. A full-page capture with date and time
D. The investigator's personal opinion of the poster

*Answer:* D. The investigator's personal opinion of the poster. The minimum three items are the URL, the HTML source and a full-page capture. Opinions belong in the analysis, clearly labelled, not in the capture.

**Quiz:** What does a matching SHA-256 hash, recomputed months later, prove?
A. That the web page was truthful
B. That the page never changed online
C. That the stored file is unchanged since its hash was recorded
D. Who wrote the page

*Answer:* C. That the stored file is unchanged since its hash was recorded. A hash proves the integrity of the stored copy: the copy is unchanged from the moment someone hashed it. Truth, authorship and the history of the live page need other evidence.

## Lesson 13: Bulk collection and its ethics: the Parler archive (2021)

Sometimes someone can copy all the public content of a platform. Such a copy raises two separate questions:

- A **security** question for the platform: why was the copy so easy?
- An **ethics** question for the collector: should anyone keep all of it? If so, who, and for what?

Tiny example: a forum numbers its posts 1, 2, 3 in the web address. Anyone who sees post 5000 can guess that posts 4999 and 5001 exist. A script can walk through every number.

**What happened.** In January 2021, after the 6 January attack on the US Capitol, Amazon Web Services stopped hosting Parler. Parler was a social network that people had used to plan and coordinate the mob.

In the days and hours before the shutdown, a group archived Parler data to the Internet Archive. A pseudonymous hacker with the handle @donk_enby led the group. Wired (12 January 2021) called the amount "dozens of terabytes". @donk_enby said the archive held about 99 percent of the site's public content.

**Why the copy was easy, in Wired's account:**

- Parler ordered posts by number in its URLs: "Increase a value in a Parler post url by one, and you'd get the next post".
- Parler did not require authentication to view public posts.
- Parler had no **rate limiting** (a cap on how many requests one client may make in a period).

Kenneth White, co-director of the Open Crypto Audit Project, called the flaw an **insecure direct object reference** (IDOR). Parler also had not stripped geolocation metadata from images and videos.

**Precisely what the bug was.** OWASP (the Open Worldwide Application Security Project) defines IDOR as accessing objects "by manipulating identifiers". The cause is a missing authorisation check for each object. Parler meant its posts to be public. So the core failure was **enumerability**: predictable IDs plus no limits let anyone copy everything, not only the posts the site showed them.

The hacker @donk_enby said "Only things that were available publicly via the web were archived". Wired reported that rumours of an administrator-level hack were false.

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
*The vulnerable pattern: counting IDs, no limits, and metadata kept. The crawler walks the numbers and gets every post with its location.*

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
*The fixed version. Nobody can guess random 128-bit IDs. A token bucket allows a burst of 10, then 1 request per second per client. An allowlist keeps only safe metadata. After the burst, the server refuses 91 of 100 rapid guesses.*

**Why each fix works, and its limit.**

- **Random IDs** make walking the ID space hopeless: there are $2^{128}$ possibilities. OWASP calls random IDs defence in depth only (an extra layer, not the main control). Private objects still need an authorisation check on every request.
- **Rate limiting** turns "copy the site in a night" into "copy it over years". It also makes bulk crawling visible. Determined crawlers spread their requests across many addresses, so pair limits with detection.
- **Metadata allowlisting** keeps only listed safe fields. So even copied content carries no location.

**Detect**: alert on clients that request many distinct objects in sequence. Also alert on traffic to IDs that the site never linked anywhere. **Respond**: block or slow the client. Then review what the site exposed in the meantime.

**Animation: Enumeration before and after the fixes**
1. Vulnerable: the crawler asks for post 1001 and gets it, with GPS.
2. It simply adds one. Every number returns a post; nothing slows it down.
3. Fixed: a guessed ID matches nothing, because real IDs are random.
4. After a burst of 10 requests, the token bucket refuses the rest, and the burst itself is a detection signal for the platform's security team.

**The ethics question.** Public archives of the Parler data let journalists and researchers study the attack. For example, Gizmodo used video GPS data to map posts near the Capitol. The same archive also held content from users who had nothing to do with the riot. As Wired put it, that content was likely "revealing the GPS coordinates of many of their homes".

Two principles of the Berkeley Protocol apply:

- **Data minimisation**: collect what is justified, necessary and proportional.
- **Legality**: persistent monitoring and "systematic collection and long-term retention of personal data" may need extra safeguards.

For your own work, bulk collection needs four things:

- a stronger justification
- a stated retention limit
- access controls
- a plan for the bystanders' data that bulk collection inevitably includes

> **key:** Predictable IDs, no rate limits and unstripped metadata let anyone copy a whole platform. Defenders fix all three. Collectors still owe the people in the data minimisation and care.

**Quiz:** Parler's posts were public. Why was the design still a security failure?
A. Public posts should never be visible to anyone
B. Predictable IDs and no rate limits let anyone copy everything, including location metadata, in bulk
C. The platform encrypted the posts badly
D. The two-factor authentication gave administrators away

*Answer:* B. Predictable IDs and no rate limits let anyone copy everything, including location metadata, in bulk. The issue was enumerability at scale, plus metadata. Wired reported that the administrator-hack rumour was false. Parler intended individual posts to be public.

**Quiz:** After switching to random IDs, what does OWASP say is still required for private objects?
A. An authorisation check on every object access
B. Nothing: random IDs are enough
C. Longer URLs
D. Moving to a different cloud provider

*Answer:* A. An authorisation check on every object access. OWASP's IDOR guidance treats unguessable IDs as defence in depth. The server must still check access control for each object, because URLs leak.

## Lesson 14: People-search sites, data brokers and protecting your own footprint

Many OSINT courses spend days on finding people. This course deliberately does not. The same steps that let an investigator trace a fraudster also let a stalker trace a victim. And the course has no way to know who is reading.

What every security professional does need is:

- an understanding of the **people-data industry**
- knowledge of the law around that industry
- ways to shrink their own exposure and their colleagues' exposure

The courses *Privacy engineering* and *Cyber law, ethics and the security researcher* go deeper.

Tiny example: a caller targets a staff member at Northwind's help desk. The caller knows the staff member's home town and their manager's name. Nothing was hacked. Both facts came from a broker profile and a public professional profile.

**Data brokers.** California law defines a data broker as a business that knowingly collects and sells personal information to third parties. The information belongs to a consumer "with whom the business does not have a direct relationship". People-search sites are the consumer face of this industry. They assemble public records and purchased data into profiles.

California's **Delete Act** (SB 362) created **DROP**, the Delete Request and Opt-out Platform. The California Privacy Protection Agency runs DROP. DROP opened to California residents in January 2026. It lets one request reach every registered broker. From 1 August 2026, brokers must access DROP "at least once every 45 days" and process deletion requests. In the EU and UK, the GDPR's rights of access and erasure apply to brokers, as to anyone else.

**Why this matters to security teams.** Broker profiles, breach data and public professional profiles are the raw material of social engineering. Examples are help-desk impersonation, SIM swaps and targeted phishing. In a SIM swap, an attacker persuades a mobile carrier to move someone's phone number to the attacker's SIM card. See *Social engineering, human factors and physical security* and *Phishing, social engineering and email security*.

So executive protection programmes review what is public about senior staff, **with their agreement**. Then the programmes help the staff remove it. That review is the defensible form of people-focused OSINT. It is about yourself or a consenting colleague, and it aims to reduce exposure.

**Checking breach exposure without exposing yourself.** Have I Been Pwned (HIBP) is a breach notification service run by Troy Hunt. It offers a Pwned Passwords API that uses **k-anonymity** (you hide among at least k others who look the same). Junade Ali at Cloudflare proposed the model, and it [launched in February 2018](https://www.troyhunt.com/ive-just-launched-pwned-passwords-version-2/).

The check works in three steps:

1. Your client sends only the first 5 hex characters of the password's SHA-1 hash. SHA-1 is an older hash function with a 40-hex-character output.
2. The service returns every hash suffix starting with those characters.
3. The comparison happens on your machine.

The `Add-Padding` header pads the reply, so the size of the reply reveals nothing either.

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
*The code checks a well-known bad password from Troy Hunt's own example. The service learns only 21BD1, a prefix that thousands of different passwords share.*

**Animation: A k-anonymity range query**
1. The client hashes the password locally: SHA-1 of P@ssw0rd is 21BD12DC183F740EE76F27B78EB39C8AD972A757.
2. Only the 5-character prefix leaves the machine.
3. The service returns every suffix with that prefix, with counts, padded with fake entries.
4. The client finds its own suffix in the list. The service never learns which line, or whether any line, was the match.

**Shrinking your own footprint**: run this checklist on yourself.

- Search your name, usernames and email addresses while logged out, in more than one engine. List what appears.
- Review privacy settings on every social and professional profile. Remove home town, birthday and family details from public view.
- Strip location from photos before you post them (lesson 7). Post about travel afterwards, not during the trip.
- Use separate email addresses for public, work and account-recovery purposes.
- Turn on MFA (multi-factor authentication) everywhere. Prefer passkeys: sign-in keys stored on your device that replace passwords and resist phishing.
- Check your own addresses in HIBP, and change any reused password.
- Request removal from people-search sites and brokers. Use DROP if you live in California, or GDPR erasure requests in the EU and UK.

The [Surveillance Self-Defense](https://ssd.eff.org/) guides from the EFF (Electronic Frontier Foundation) cover more.

> **warn:** Check only your own accounts, or your colleagues' accounts with their consent. Without a lawful basis, do not look up someone else's email in breach data or a broker profile. That lookup is exactly the profiling this course rules out.

> **key:** Understand the people-data industry so you can defend against it. Brokers sell profiles, and attackers use them. You shrink exposure with settings, separation, MFA and removal requests.

**Quiz:** What does the Pwned Passwords service learn when you check a password with the range API?
A. The full password
B. The full SHA-1 hash
C. Only a 5-character hash prefix shared by many passwords
D. Your email address

*Answer:* C. Only a 5-character hash prefix shared by many passwords. Your client sends only the prefix, and the matching happens locally. Padding hides the response size. Together, these steps are the k-anonymity design.

**Quiz:** Which is the defensible form of people-focused OSINT for a security team?
A. Profiling customers who complain online
B. Finding home addresses of a competitor's staff
C. Checking breach data for any email address you are curious about
D. Reviewing what is public about consenting staff, then helping them remove it

*Answer:* D. Reviewing what is public about consenting staff, then helping them remove it. Consent plus a protective purpose makes the review legitimate. The other options profile people without a lawful basis or their agreement.

## Lesson 15: Putting it together: an ethical OSINT review, and where to practise

This lesson runs one engagement from start to finish. The engagement is an OSINT review of Northwind's own exposure, which its security lead requested. Every step uses a lesson from this course.

Tiny example of the output:

"An internal VPN setup guide is indexed by search engines at docs.northwind.example/vpn-guide.pdf (capture record CR-0007, 20 Nov 2026 10:02 UTC, SHA-256 in the record). Severity high. Fix: remove and protect the file, request de-indexing. Owner: IT operations. Due: 48 hours."

The example gives one fact, its evidence, why it matters and what to do.

**The engagement, step by step.**

1. **Authorise and plan** (lessons 2 and 3). Get written requirements from the security lead. Write a collection plan with a legal basis and retention. Set stop conditions for personal data.
2. **Prepare the environment** (lesson 4). Use a separate research profile, and log your queries.
3. **Collect** (lessons 5 to 7). Use search operators on the organisation's own domains, RDAP and certificate logs, code hosts, and metadata of published files.
4. **Preserve** (lesson 12). Record the URL, source, capture, hashes and collection record.
5. **Verify** (lessons 8 to 10). Is each finding real, current and correctly attributed? Is the host really Northwind's?
6. **Analyse and report**. Rank findings by severity, each with evidence, owner and fix. Add a section on what you could not check.
7. **Remediate and re-check**. The same queries a month later should return nothing.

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
*The code turns observations into a ranked findings list. In a real report, each line also links to its capture record and hash.*

**Writing it up.** Follow the accuracy principle of the Berkeley Protocol: "Analytical conclusions should not be exaggerated or overstated". Use "clear, objective, fact-based language".

Separate what you observed from what you infer. Say what you could not verify. Keep personal data out of the report unless the finding requires it. For example, describe an exposed staff list, but do not reproduce it.

The course *Writing and influence for security work* covers how to write reports that people act on.

**Where this leads.** OSINT skills feed threat intelligence, penetration testing, investigations and journalism. The SANS Institute, a security training company, offers a dedicated course: [SEC497 *Practical Open-Source Intelligence*](https://www.sans.org/cyber-security-courses/practical-open-source-intelligence/). Its syllabus spans OPSEC, search, metadata, geolocation and infrastructure research. It also includes a capture-the-flag exercise (a set of challenges with hidden answers to find) for a fictional client.

**Where to practise legally and ethically**:

- Bellingcat's [beginner's guide to geolocating videos](https://www.bellingcat.com/resources/how-tos/2014/07/09/a-beginners-guide-to-geolocation/) (lesson 9). The guide works through the method step by step on a public place. You can repeat the method on landmarks.
- [GeoGuessr](https://www.geoguessr.com/): a game that places you at a street-level location for you to identify. The game is good geolocation practice on public places.
- The [Berkeley Protocol](https://www.ohchr.org/sites/default/files/2024-01/OHCHR_BerkeleyProtocol.pdf) itself, including its templates for an investigation plan and for data collection.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF) and [Blue Team Labs Online](https://blueteamlabs.online/). Both offer practice challenges and defensive investigations built for learners.
- Your own organisation, with written permission. Your organisation is the most useful target of all.

> **warn:** Never practise on real private people, including friends who "don't mind". Use public landmarks, fictional scenarios, practice platforms, and your own organisation with written permission.

> **key:** An ethical OSINT engagement is authorised, planned, minimal, preserved, verified and reported with its limits. It ends with fixes and with deleted working data.

**Quiz:** Your report includes a finding that a public spreadsheet lists staff home addresses. How should the report present it?
A. Describe the exposure, location of the file and fix, without reproducing the addresses
B. Paste the spreadsheet into an appendix for completeness
C. Leave it out, since it is not about systems
D. List the addresses of senior staff only

*Answer:* A. Describe the exposure, location of the file and fix, without reproducing the addresses. The finding is the exposure. Reproducing the personal data spreads it further. The finding is in scope because the exposure enables social engineering against the organisation.

**Quiz:** One month after fixes, the same queries still find the VPN guide in search results. What does that most likely show?
A. The original finding was wrong
B. The fix is incomplete: the file or a cached copy is still reachable, so remediation continues
C. Search engines are unreliable, so the result can be ignored
D. The re-check step is unnecessary

*Answer:* B. The fix is incomplete: the file or a cached copy is still reachable, so remediation continues. A re-check exists to catch exactly this case: a file left in another location, a mirror, or a cache that nobody has removed yet. The finding stays open until the re-check is clean.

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
