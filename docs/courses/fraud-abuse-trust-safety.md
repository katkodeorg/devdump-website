# Fraud, abuse and trust-and-safety engineering

Defending features that work: credential stuffing, scraping, bots, fake accounts and rings, promo abuse, card fraud and chargebacks, risk scores, metrics, enforcement, appeals, privacy and fairness.

Security · Core · 21 lessons · about 231 minutes · https://devdump.katkode.com/courses/fraud-abuse-trust-safety

Why it matters: Abuse/fraud/trust-and-safety in 19% of postings (jobs.md 5c), common at consumer and fintech firms; payments alone was too narrow.

Prerequisites: [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md), [API security, OAuth and JWT](https://devdump.katkode.com/courses/api-oauth-jwt.md)

## What you will learn

- Explain why abuse uses valid features, and name the OWASP automated threat behind an attack
- Compute an attacker's profit per attempt and say which control moves cost, success or value
- Build velocity counters and union-find rings from shared identifiers, and weight weak links
- Explain card authorisation, EMV cryptograms, card testing, 3-D Secure and the chargeback lifecycle
- Set allow, step-up and block thresholds from expected cost, and measure precision, recall and friction
- Design enforcement with reasons and appeals, and check risk models for privacy and group fairness

## Lesson 1: Fraud, abuse and trust and safety: what these teams defend

Most of the attacks in the prerequisite courses break something: a missing check, a forgeable token, a weak password hash. This course is about attacks that break nothing. A script signs up 5,000 accounts through your real signup form, logs in with real passwords leaked from another site, buys every ticket at the posted price, or uses your "find friends" feature exactly as designed, a million times.

Three overlapping words name the work:

- **Fraud**: deception for gain, usually money. A stolen card used at checkout, a fake refund claim.
- **Abuse**: using legitimate features against the platform or its users. Spam, scraping, fake accounts, farming sign-up bonuses.
- **Trust and safety** (T&S): the wider function that keeps users safe from harmful content and conduct, and decides what to do about the people who cause it: rules, reviews, enforcement, appeals.

OWASP (the Open Worldwide Application Security Project, met in the API course) gives these attacks a shared vocabulary in its **Automated Threats to Web Applications** project. Its starting point: web applications suffer unwanted automated usage every day, and these events usually *misuse valid functionality* rather than exploit a bug, so most of them are "not listed in any OWASP Top Ten or other top issue list" (the 2023 API Security Top 10 entry API6, met in lesson 5, is the closest exception). It defines 21 threats, each with an id such as **OAT-008 Credential Stuffing** (OAT: OWASP Automated Threat).

A few you will meet in this course, in OWASP's own words: OAT-019 Account Creation, "create multiple accounts for subsequent misuse"; OAT-011 Scraping, "collect application content and/or other data for use elsewhere"; OAT-005 Scalping, "obtain limited-availability and/or preferred goods/services by unfair methods"; OAT-001 Carding, "multiple payment authorisation attempts used to verify the validity of bulk stolen payment card data".

**Animation: One user journey, one automated threat at each step**
1. A normal user walks left to right. Every step is a feature the business wants used, so none of them can simply be switched off.
2. Automation attacks the first two steps: thousands of accounts created by a script, and leaked password pairs tried at login.
3. The middle steps are abused for data and reach: scraping copies what the site shows, spamming floods what users see.
4. Money steps attract fraud: stolen cards are checked at checkout, and gains are cashed out as refunds, rewards or resold goods.
5. Each threat uses a working feature. The defence is not a patch but a decision, at each step, about who is likely real and what friction they should meet.

Because the features work as built, the defender's job is different from patching:

1. **Raise the attacker's cost** per attempt until the attack stops paying (lesson 2).
2. **Collect signals** that tell real customers from scripts and fraudsters: network, device, behaviour, history and links between accounts (lessons 6 to 10).
3. **Decide** for each event: allow, add friction (a challenge or extra authentication), hold for review, or block (lesson 16).
4. **Measure** both sides: the fraud you missed *and* the honest customers you hurt (lesson 17).
5. **Enforce fairly**: explain decisions, allow appeals, and protect privacy (lessons 19 and 20).

This work is common at consumer apps, marketplaces and fintech (financial technology) companies.

```
# Start of an abuse inventory: each flow, the threat, what a script gains,
# and which lever (cost c, success s, value v) the first control moves.
FLOWS = [
    ("signup",   "OAT-019", "accounts to spend limits", "phone check", "c"),
    ("login",    "OAT-008", "taken-over accounts",       "MFA",         "s"),
    ("search",   "OAT-011", "bulk personal data",        "per-account cap", "c"),
    ("checkout", "OAT-001", "list of live stolen cards", "server-verified challenge", "c"),
    ("referral", "OAT-019", "reward per fake friend",    "120-day hold", "v"),
]
for flow, oat, gain, control, lever in FLOWS:
    print(f"{flow:9} {oat}  gains: {gain:26} first control: {control} ({lever})")
# output:
# signup    OAT-019  gains: accounts to spend limits   first control: phone check (c)
# login     OAT-008  gains: taken-over accounts        first control: MFA (s)
# search    OAT-011  gains: bulk personal data         first control: per-account cap (c)
# checkout  OAT-001  gains: list of live stolen cards  first control: server-verified challenge (c)
# referral  OAT-019  gains: reward per fake friend     first control: 120-day hold (v)
```
*The first artefact of a fraud programme: a list of abusable flows. The last column names the lever each control pulls: attacker cost (c), success rate (s) or value per success (v), explained in lesson 2.*

> **warn:** Do not call it "just a business problem". Account takeover, scraping and carding cause data breaches and regulatory fines (you will see a EUR 265 million one in lesson 4), and the same signals and models also stop intrusions. Most fraud teams sit with, or next to, security.

> **key:** Fraud and abuse use features that work. You cannot patch them away; you make them expensive for attackers and cheap for honest users, and you measure both.

**Quiz:** A script uses your public search page to download every seller's name, city and phone number, one page at a time, staying under your per-IP limit. No code is broken. Which OWASP automated threat is this?
A. OAT-008 Credential Stuffing
B. OAT-019 Account Creation
C. OAT-011 Scraping
D. OAT-001 Carding

*Answer:* C. OAT-011 Scraping. Scraping (OAT-011) collects application content or data for use elsewhere. Nothing is exploited: the search page works as designed, and the harm comes from volume and purpose. That is why abuse needs its own vocabulary outside bug lists.

**Quiz:** Why does OWASP say these automated threats rarely appear in Top Ten style vulnerability lists?
A. They misuse valid functionality rather than exploit an unmitigated vulnerability
B. They only affect small sites
C. They are illegal, so they are not security issues
D. They are always denial of service attacks

*Answer:* A. They misuse valid functionality rather than exploit an unmitigated vulnerability. OWASP's project notes that the events usually relate to misuse of inherent valid functionality. Excess traffic is sometimes mistaken for denial of service, but the DoS is a side effect, not the goal.

## Lesson 2: Abuse economics: make every attempt cost more than it earns

Fraud and abuse at scale are businesses. A person running a credential stuffing campaign buys lists of leaked pairs, rents network addresses, pays for tools and pays to get past challenges. They keep going only while the expected payout beats the cost. That gives the defender a precise target.

Tiny example, all numbers synthetic: 100,000 login attempts, each costing the attacker USD 0.0005 in rented bandwidth and tools. With no defences, 0.2% succeed (200 accounts), and each taken account is worth USD 2 when resold or drained.

$$
\text{profit} = N\,(s\,v - c)
$$
*N attempts, success rate s, value per success v, cost per attempt c. The campaign is worth running only while s v > c.*

```
def campaign(attempts, cost_per_try, success_rate, value_per_hit):
    hits = attempts * success_rate
    revenue = hits * value_per_hit
    cost = attempts * cost_per_try
    return round(hits), round(revenue, 2), round(cost, 2), round(revenue - cost, 2)

# Synthetic numbers for one credential-stuffing campaign of 100,000 tries
base = dict(attempts=100_000, cost_per_try=0.0005, value_per_hit=2.0)
print("no defences   ", campaign(success_rate=0.002, **base))
# A challenge on risky logins adds about USD 0.001 per try (solving cost)
print("+ challenge   ", campaign(success_rate=0.002,
                                 **{**base, "cost_per_try": 0.0015}))
# MFA on most accounts cuts the hit rate tenfold
print("+ MFA         ", campaign(success_rate=0.0002, **base))
# output columns: (accounts taken, revenue, cost, profit) in USD
# output:
# no defences    (200, 400.0, 50.0, 350.0)
# + challenge    (200, 400.0, 150.0, 250.0)
# + MFA          (20, 40.0, 50.0, -10.0)
```
*Synthetic campaign. A challenge that costs the attacker money per attempt shrinks profit; cutting the success rate tenfold turns it into a loss.*

Read the three rows. A challenge that adds USD 0.001 per attempt (lesson 8 shows why that is roughly what outsourced solving has cost) cuts profit from 350 to 250: helpful, but the attack still pays. Requiring MFA (multi-factor authentication) on most accounts cuts the success rate tenfold, and the campaign now loses money.

The lesson generalises. Every control acts on one of three levers:

- **Cost per attempt (c)**: challenges, proof of work, rate limits, phone or payment verification at signup.
- **Success rate (s)**: MFA, breached-password checks, risk scoring that blocks or challenges the likely-bad attempts.
- **Value per success (v)**: holds on payouts, limits on what a new account can do, fast detection so a taken account is recovered before it is drained.

**Animation: Attacker profit per attempt: where the campaign stops paying**
1. No defences: s = 0.002, v = USD 2, c = USD 0.0005. Profit is s v minus c, about USD 0.0035 per attempt. The break-even line sits at s = c/v = 0.00025.
2. A challenge raises c to USD 0.0015. The break-even rate moves right to 0.00075, but at s = 0.002 the campaign still pays.
3. Back to c = USD 0.0005. MFA drops s to 0.0002, which is left of the break-even line: every attempt now loses money on average.
4. Lower value per success also works: payout holds and new-account limits that cut v to USD 0.5 push break-even to s = 0.001.

**The defender has costs too.** Every control also lands on honest users. A challenge on every login loses some real customers who give up; blocking a whole country of IP addresses blocks the people who live there. The defender's total cost is roughly:

- **fraud losses** that get through,
- plus **friction**: good users slowed, challenged, blocked or driven away,
- plus **operations**: analysts reviewing cases, support handling complaints, appeals.

Good fraud engineering minimises the sum, not just the first term. A rule that cuts fraud by USD 10,000 a month but blocks USD 50,000 of honest orders is a loss. Lessons 16 and 17 turn this into thresholds you can compute.

**Predict:** An attacker's success rate is 0.1% and each success is worth USD 5. Your new control adds USD 0.002 to the cost of every attempt, on top of their USD 0.001. Does the campaign still pay?

*Answer:* Break-even is $s = c/v$. Before: 0.001 / 5 = 0.0002, and 0.001 is well above it. After: c = 0.003, so break-even is 0.003 / 5 = 0.0006. The success rate of 0.001 is still above 0.0006, so it still pays (profit 0.001 x 5 minus 0.003 = USD 0.002 per attempt). Cost controls help most when they are paired with a control that cuts success or value.

> **key:** Profit per attempt is $s\,v - c$. Every control you add should be able to say which of the three it moves, and by how much, and what it costs honest users.

**Quiz:** Which control acts mainly on the value per success (v) rather than cost or success rate?
A. A proof-of-work puzzle on the login form
B. Holding referral rewards for 120 days before paying them out
C. Requiring MFA
D. Blocking hosting provider IP ranges

*Answer:* B. Holding referral rewards for 120 days before paying them out. A payout hold does not stop the account being created or the referral being claimed; it reduces what a success is worth, because many fraudulent referrals are caught (or charged back, meaning the cardholder's bank reverses the payment) before the money leaves. Proof of work raises cost; MFA cuts success; IP blocking mainly raises cost (the attacker rents other addresses).

**Quiz:** A new rule cuts fraud losses by USD 8,000 a month. It also declines orders from honest customers worth USD 30,000 in profit a month. What is the right reading?
A. Ship it: fraud is down
B. Ship it, because declined customers will retry
C. It cannot be judged without the attacker's costs
D. Do not ship it as is: total cost went up by USD 22,000 a month

*Answer:* D. Do not ship it as is: total cost went up by USD 22,000 a month. The defender minimises fraud loss plus friction plus operations. Here friction rose by 30,000 while fraud fell by 8,000. Some declined customers will retry, but you must measure that, not assume it.

## Lesson 3: Credential stuffing at scale, and 23andMe's relatives

The authentication course separated brute force, spraying and **credential stuffing** (leaked username and password pairs from one site tried on another) and gave the basic controls: MFA, breached-password checks, rate limits. Here we look at stuffing as an operation, at the scale a fraud team sees it.

OWASP's definition (OAT-008): mass login attempts used to verify the validity of stolen username and password pairs. It involves no guessing; it only tests whether people reused credentials. The pairs come from breaches of other sites, traded and dumped in bulk. OWASP's cheat sheet adds what makes modern campaigns hard to see: tools with built-in proxy networks spread attempts over a large number of unique IP addresses, so the volume per address stays low "even on high volume attacks".

Per-IP counters therefore miss the attack. Look at **population signals** instead, measured across all logins in a time window:

- **Success rate** drops. Most real users type their own password correctly; a list of pairs from another site mostly fails.
- **Unknown-username rate** jumps. A stuffing list was collected from someone else's users, so a large share of its usernames do not exist on your site at all. Real users rarely mistype a username that does not exist.
- **Distinct usernames per device or connection fingerprint** jumps (lesson 6).

The code computes the first two for a normal 10-minute window and one with a synthetic attack mixed in.

```
# Synthetic login log for two 10-minute windows: (username, outcome)
# outcome: "ok", "bad_pw" (real user, wrong password), "no_user" (unknown)
normal = ["ok"] * 940 + ["bad_pw"] * 55 + ["no_user"] * 5
attack = normal + ["ok"] * 12 + ["bad_pw"] * 2900 + ["no_user"] * 6100

def window_stats(outcomes):
    n = len(outcomes)
    return {
        "attempts": n,
        "success_rate": round(outcomes.count("ok") / n, 3),
        "unknown_user_rate": round(outcomes.count("no_user") / n, 3),
    }

print("normal:", window_stats(normal))
print("attack:", window_stats(attack))
# output:
# normal: {'attempts': 1000, 'success_rate': 0.94, 'unknown_user_rate': 0.005}
# attack: {'attempts': 10012, 'success_rate': 0.095, 'unknown_user_rate': 0.61}
```
*Synthetic login outcomes. The attack hides among real logins but moves the population rates dramatically.*

**Animation: Login outcomes in a 10-minute window, normal vs under attack**
1. Normal window: 1,000 logins, 94% succeed, only 0.5% name a user who does not exist.
2. Same window with a stuffing run mixed in: 10,012 attempts, success falls to 9.5%, and 61% of attempts name users you never had. Either rate alone is a strong alarm.

**Real case: 23andMe, 2023.** 23andMe, a consumer genetic testing company, said an attacker logged in to roughly 14,000 accounts (about 0.1% of its 14 million customers) through credential stuffing. Through those accounts the attacker reached a feature called **DNA Relatives**, which shows opted-in customers information about their genetic matches, and a Family Tree feature: about 5.5 million DNA Relatives profiles and 1.4 million Family Tree profiles in all ([23andMe's statement](https://blog.23andme.com/articles/addressing-data-security-concerns)). Fourteen thousand logins exposed data on nearly 7 million people, about 490 profiles per account.

The UK Information Commissioner's Office (ICO, the UK data protection regulator) and Canada's privacy commissioner investigated jointly. The ICO fined 23andMe GBP 2.31 million in June 2025, finding 155,592 UK residents affected and no mandatory MFA, no extra verification to download raw genetic data, and weak monitoring.

**Animation: 23andMe 2023: attack waves, noticed late (per the ICO)**
1. April 2023: credential stuffing begins. May: the first period of intense activity.
2. July: the company runs isolated investigations into unauthorised activity, without connecting them. August: a claim of data theft is dismissed as a hoax.
3. September: another wave. October: an employee finds the stolen data advertised for sale online, and only then does a full investigation start.

Two lessons from 23andMe go beyond "turn on MFA":

- **Features multiply blast radius.** A sharing feature turned each taken account into a window onto hundreds of other people. When you design a feature that shows one user's data to others, ask what one compromised account can read through it, and rate-limit and monitor that path separately.
- **Population signals must reach a human.** The waves were visible months before the data appeared for sale. Alerts on success-rate and unknown-user-rate shifts, with an owner and a runbook, are what turn signals into response.

23andMe then required a password reset for every customer and two-step verification for all accounts; passkeys go further (with no reusable password there is nothing to stuff), while one-time codes sent by text message help less, because attackers can take over a phone number.

**Breached-password checks without sending the password.** NIST and OWASP recommend refusing passwords known from breaches. The free Have I Been Pwned service (run by security researcher Troy Hunt) offers a **range API** built on k-anonymity: you hash the password with SHA-1, send only the first 5 hex characters, and get back every known hash suffix with that prefix, then compare locally. The [API documentation](https://haveibeenpwned.com/API/v3) notes there are 1,048,576 possible prefixes, so a prefix reveals almost nothing about which password you checked.

```
import hashlib

def range_query_parts(password):
    h = hashlib.sha1(password.encode()).hexdigest().upper()
    return h[:5], h[5:]          # send only the 5-char prefix

prefix, suffix = range_query_parts("password123")
print("sent to API:", prefix)

# The API answers with every known suffix for that prefix and a count.
# Shortened, made-up response (real ones have hundreds of lines):
response = f"""0018A45C4D1DEF81644B54AB7F969B88D65:3
{suffix}:1000
00D4F6E8FA6EECAD2A3AA415EEC418D38EC:2"""

def breached_count(response_text, suffix):
    for line in response_text.splitlines():
        s, count = line.split(":")
        if s == suffix:          # match is checked locally
            return int(count)
    return 0

print("seen in breaches:", breached_count(response, suffix) > 0)
# output:
# sent to API: CBFDA
# seen in breaches: True
```
*Only the 5-character prefix leaves your server. The response here is shortened and made up.*

**Quiz:** During an incident your login success rate falls from 94% to 30%, but no single IP made more than 3 attempts. What does that most likely mean?
A. A distributed credential stuffing run through many proxies
B. Your password hashing is broken
C. A denial of service attack
D. Users forgot their passwords after a holiday

*Answer:* A. A distributed credential stuffing run through many proxies. Low per-IP volume with a collapse in the population success rate is the fingerprint OWASP describes: proxy networks spread attempts over many addresses. Check the unknown-username rate too; if it rose, you are looking at a list collected elsewhere.

**Quiz:** What made the 23andMe incident so much larger than 14,000 accounts?
A. The attacker cracked the password database
B. An API returned all users' data without authentication
C. A sharing feature let each taken account read data about many relatives
D. The attacker bribed an employee

*Answer:* C. A sharing feature let each taken account read data about many relatives. Per the company, about 14,000 accounts were accessed by credential stuffing, and through DNA Relatives and Family Tree they reached about 6.9 million profiles. Feature design set the blast radius.

## Lesson 4: Scraping and enumeration: Facebook's 530 million phone numbers

**Scraping** means collecting data from a site automatically, usually by requesting pages or API responses and keeping the content. Some scraping is welcome (search engines). The abusive kind takes data users did not expect to be collected in bulk.

The most dangerous version is **enumeration**: a feature that answers a yes or no question about an identifier. "Is this phone number on the service? Whose account is it?" If an attacker can ask that question millions of times, they can turn a list of every possible phone number into a list of people. The login course met a small version of this (login forms that reveal which usernames exist). Here the oracle is a friendly feature.

**Real case: Facebook contact importer, 2019 to 2021.** In April 2021 a data set covering more than 530 million Facebook users circulated online. Meta (Facebook's parent company) [said](https://about.fb.com/news/2021/04/facts-on-news-reports-about-facebook-data/) it was scraped before September 2019 using the **contact importer**, a feature that helps people find friends by uploading their phone's address book. Attackers used software to imitate Meta's app and upload large sets of phone numbers to see which ones matched Facebook users, getting back limited public profile information for each match. Meta changed the feature in 2019.

Ireland's Data Protection Commission (DPC, the lead EU regulator for Meta) opened an inquiry in April 2021 into Facebook Search and the Messenger and Instagram contact importers between 25 May 2018 and September 2019. In November 2022 it found infringements of GDPR (the EU General Data Protection Regulation) Article 25, **data protection by design and by default**, and fined Meta EUR 265 million.

Why is a phone number oracle so effective? Phone numbers are a small, dense space. Take a synthetic country with 100 million possible mobile numbers. At 1,000 lookups per second (easy for a script spread over many accounts and proxies), checking every one takes 100,000,000 / 1,000 = 100,000 seconds, about **27.8 hours**. Every hit is a phone number tied to a name.

Now cap each account at 500 numbers a day, generous for a real address book. The same sweep needs 100,000,000 / 500 = **200,000 account-days**. The attack is now a fake-account problem (lesson 9), which costs far more.

**Animation: A contact lookup feature, used as designed and abused**
1. Intended use: a new user uploads their 300 contacts once; the service suggests the friends who are on it.
2. Abuse: a script imitating the app uploads numbers it generated, not contacts it has. Each batch returns who owns which number.
3. Fixed: per-account daily caps, matches only for users who allow lookup by phone, and a minimal reply. The bulk upload is refused and logged.

```
from collections import defaultdict

USERS = {  # synthetic phone -> profile
    "+15550001": {"name": "Ana", "id": 1, "findable_by_phone": True},
    "+15550002": {"name": "Ben", "id": 2, "findable_by_phone": False},
}

# VULNERABLE: any caller can upload any number of phone numbers and
# gets a name and id back for every match: a phone-to-person oracle.
def match_contacts_bad(caller, phones):
    return {p: USERS[p] for p in phones if p in USERS}

DAILY_CAP = 500                      # far above a real address book upload
uploaded = defaultdict(int)          # caller -> numbers checked today

def match_contacts(caller, phones):
    uploaded[caller] += len(phones)
    if uploaded[caller] > DAILY_CAP:
        raise PermissionError("contact upload limit")   # log + review
    out = {}
    for p in phones:
        u = USERS.get(p)
        if u and u["findable_by_phone"]:   # respect the user's setting
            out[p] = {"id": u["id"]}       # minimal: a friend suggestion
    return out

print(match_contacts_bad("bot", ["+15550001", "+15550002"]))
print(match_contacts("bot", ["+15550001", "+15550002"]))
try:
    match_contacts("bot", [f"+1555{n:07d}" for n in range(1000)])
except PermissionError as e:
    print("blocked:", e)
# output:
# {'+15550001': {'name': 'Ana', 'id': 1, 'findable_by_phone': True}, '+15550002': {'name': 'Ben', 'id': 2, 'findable_by_phone': False}}
# {'+15550001': {'id': 1}}
# blocked: contact upload limit
```
*The vulnerable version is a phone-to-person oracle. The fixed version caps volume per account, honours a discoverability setting and returns the minimum.*

**Defender view.**

- *Prevent*: per-account and per-device caps on lookups; make discoverability a user setting (and default to the narrower choice, the "by default" in Article 25); return the minimum (a suggestion, not a profile); require that the client is the real app, using platform attestation (a signed statement from the phone's operating system that the request came from your genuine app) where available; treat any search by phone or email as a sensitive endpoint, not a convenience.
- *Detect*: hit-rate and volume distributions per account (real address books have a typical size and match rate; sequential or random number lists do not), new accounts doing lookups and little else, clients whose connection fingerprint does not match the app they claim to be.
- *Respond*: disable or throttle the feature path, invalidate the accounts, and assess the exposure as a personal data breach. "No system was hacked" does not mean no breach.

> **warn:** "The data was public anyway" was not a defence. Each field may be visible on a profile, but linking a phone number to a name at scale creates a new data set the users never published. Regulators judge the feature design, not just whether a password was stolen.

> **key:** Any feature that answers "is this identifier on the service, and whose is it" is an enumeration oracle. Cap it, gate it on consent, minimise its answer and watch its traffic.

**Quiz:** Your app's 'find friends by email' endpoint returns full profiles for matches and has a 10,000 per hour limit per IP address. What is the most important change?
A. Raise the per-IP limit so real users are not blocked
B. Hash the email addresses before uploading
C. Switch the response to XML
D. Cap lookups per account, return only a suggestion, and honour a discoverability setting

*Answer:* D. Cap lookups per account, return only a suggestion, and honour a discoverability setting. Per-IP limits fall to proxies, and hashing emails does not stop matching (the server still answers per identifier). The structural fixes limit volume per identity, minimise what a match reveals, and let users opt out of being found.

**Quiz:** Under the DPC's November 2022 decision, which GDPR principle did Meta's lookup features infringe?
A. Right to erasure (Article 17)
B. Data protection by design and by default (Article 25)
C. Breach notification within 72 hours (Article 33)
D. Lawfulness of processing (Article 6)

*Answer:* B. Data protection by design and by default (Article 25). The DPC recorded infringements of Articles 25(1) and 25(2) GDPR and fined Meta EUR 265 million. The finding was about how the features were designed and what they did by default.

## Lesson 5: Bots in business flows: ticket scalping and the BOTS Act

Some abuse needs no stolen data at all. A **scalper** buys limited goods (concert tickets, game consoles, limited sneakers) at face value to resell at a markup. Doing it by hand is slow; doing it with **bots** (scripts that act like shoppers) beats every human to the checkout. OWASP calls this OAT-005 Scalping, and the API course listed it as API6, unrestricted access to a sensitive business flow.

The bot is not exploiting a bug. It holds many accounts, many payment cards and many network addresses, so that a posted limit such as "4 tickets per customer" applies to each fake customer separately.

**The law.** The US **Better Online Ticket Sales Act** (BOTS Act, 2016, codified at [15 U.S.C. 45c](https://www.law.cornell.edu/uscode/text/15/45c)) makes it unlawful to circumvent a security measure, access control system or other technological control that a ticket issuer uses to enforce posted purchasing limits, and to sell tickets obtained that way if the seller took part or should have known. The Federal Trade Commission (FTC) enforces it, and state attorneys general can sue too. The Act exempts security research meant to find and analyse flaws in those controls.

**Real case: the first BOTS Act cases, January 2021.** The FTC announced settlements with three New York ticket brokers who, it alleged, used automated ticket-buying software, software to hide their IP addresses, and hundreds of fictitious Ticketmaster accounts and credit cards to get around ticket limits, buying more than 150,000 tickets. Judgments totalled over USD 31 million, partly suspended because the brokers could not pay; they were to pay about USD 3.7 million.

**Real case: Ticketmaster and the Eras Tour presale, November 2022.** Ticketmaster used **Verified Fan**, a pre-registration system meant to identify real humans and keep bots out of queues. In its [own account](https://business.ticketmaster.com/press-release/taylor-swift-the-eras-tour-onsale-explained/), over 3.5 million people pre-registered and about 1.5 million were sent codes. On sale day, bot attacks plus fans without codes drove **3.5 billion system requests, four times its previous peak**; it slowed and rescheduled sales, and estimated about 15% of interactions had problems.

The gate still did its job on resale: Ticketmaster said under 5% of the tour's tickets had appeared on the secondary market, against the 20 to 30% it typically sees for sales without Verified Fan. The verification step decided who got in; the traffic it repelled still had to be absorbed.

**Animation: Gating a high-demand sale: verify people before the queue**
1. Before the sale, people register and are reviewed. Only accepted registrants get a code tied to their account, so a code is useless to anyone else.
2. On sale day, verified users enter the queue at login and must still enter their code at checkout.
3. Bots without codes still hammer the site. Ticketmaster saw 3.5 billion requests, 4x its previous peak, so the edge must shed load without slowing real fans.
4. At checkout the limit counts per identity (account, card, address), not per account, so many accounts sharing one card still share one limit.

```
from collections import defaultdict

LIMIT = 4   # posted limit: 4 tickets per customer per event
orders = [  # synthetic: (account, card_fingerprint, delivery_address, qty)
    ("acct-a", "card-1", "addr-9", 4),
    ("acct-b", "card-1", "addr-9", 4),
    ("acct-c", "card-2", "addr-9", 4),
    ("acct-d", "card-3", "addr-5", 2),
]

# VULNERABLE: the limit is counted per account, so N accounts buy 4N.
def allowed_per_account(orders):
    bought = defaultdict(int)
    for acct, card, addr, qty in orders:
        ok = bought[acct] + qty <= LIMIT
        bought[acct] += qty if ok else 0
        print(acct, "ok" if ok else "refused")

# FIXED: count against every identifier the order carries, so accounts
# that share a card or an address share one limit.
def allowed_per_identity(orders):
    bought = defaultdict(int)
    for acct, card, addr, qty in orders:
        keys = [("acct", acct), ("card", card), ("addr", addr)]
        ok = all(bought[k] + qty <= LIMIT for k in keys)
        if ok:
            for k in keys:
                bought[k] += qty
        print(acct, "ok" if ok else "refused")

allowed_per_account(orders); print("--")
allowed_per_identity(orders)
# output:
# acct-a ok
# acct-b ok
# acct-c ok
# acct-d ok
# --
# acct-a ok
# acct-b refused
# acct-c refused
# acct-d ok
```
*Counting a limit per account lets one buyer with N accounts buy 4N. Counting per identifier (account, card fingerprint, delivery address) makes linked accounts share one limit.*

A **card fingerprint** in the code is an identifier your payment provider derives from the card number, so you can tell two orders used the same card without storing the number yourself (lesson 12 explains why you must not).

**Defender view.**

- *Prevent*: verify people before scarce sales (registration, phone, history), bind access codes to accounts, enforce limits across linked identifiers, and add business rules such as named tickets or delayed delivery of transferable tickets.
- *Detect*: checkout speed no human could reach, many accounts sharing cards or addresses (lesson 10), accounts created just before a sale, traffic from hosting ranges and residential proxies.
- *Respond*: cancel orders that broke the limit, keep evidence (the FTC cases relied on records of accounts, cards and addresses), and report patterns to the payment provider.

> **key:** Limits that count per account are limits per fake account. Count against every scarce identifier an order carries, and decide who may enter before the rush, not during it.

**Quiz:** An attacker holds 50 accounts but only 3 payment cards and ships everything to 2 addresses. Your limit is 4 tickets per customer. With per-identity counting across account, card and address, at most how many tickets can they buy for one event?
A. 8
B. 200
C. 12
D. 4

*Answer:* A. 8. Each order must fit under the limit for every identifier it carries. Cards allow 3 x 4 = 12, but addresses allow only 2 x 4 = 8, and the tighter constraint wins. Per-account counting would have allowed 50 x 4 = 200.

**Quiz:** Which statement about the BOTS Act is correct?
A. It bans all automated software on ticketing sites
B. It makes reselling any ticket above face value a federal crime
C. It applies only to sporting events
D. It makes circumventing controls that enforce posted ticket limits unlawful, enforced by the FTC and state attorneys general

*Answer:* D. It makes circumventing controls that enforce posted ticket limits unlawful, enforced by the FTC and state attorneys general. 15 U.S.C. 45c targets circumvention of security measures and access controls used to enforce posted purchasing limits or order rules, and selling tickets obtained that way. It is treated as an unfair or deceptive practice under the FTC Act; states can also sue.

## Lesson 6: Network and device signals: IPs, proxies and fingerprints

To decide whether an event is risky you need **signals**: facts about the request that differ, on average, between honest users and attackers. The cheapest come from the network and the device.

**IP intelligence.** The networking course showed that every IP address belongs to an ASN (autonomous system number, the network operator's ID). Classifying the operator is useful: a login from a cloud hosting provider is unusual for a consumer app, while one from a home broadband or mobile network is normal. OWASP suggests raising or lowering thresholds by IP classification (residential vs hosting) and geolocation, and keeping each account's login IP history so that an address later found abusive can trigger a review.

Attackers know this, so they rent **residential proxies**: services that route traffic through ordinary home connections so it looks residential. Xianghang Mi and colleagues measured these services for the 2019 IEEE Symposium on Security and Privacy ([paper](https://cse.buffalo.edu/faculty/xmi/files/resi_paper.pdf)) and found about 6 million residential proxy IPs in over 230 countries, many apparently on compromised hosts including IoT (Internet of Things) devices.

So an IP address is a weak signal on its own. It is still worth collecting, because it is cheap and combines well with others.

**Connection fingerprints.** OWASP also points to fingerprinting how a client connects: the details of its TLS handshake, its HTTP/2 settings, the order of its HTTP headers. These come from the software, not from what the client claims. OWASP's example: if the User-Agent header says a mobile browser but the connection fingerprint looks like a Python script, the request is likely suspect.

**Device fingerprints.** A browser reveals many small facts: screen size, time zone, language, installed fonts, graphics details. Each alone is shared by many people; together they can be close to unique. Peter Eckersley of the EFF (Electronic Frontier Foundation, a digital rights nonprofit) measured this in 2010 in "How Unique Is Your Web Browser?". In a sample of 470,161 browsers, 83.6% had a unique fingerprint (94.2% of those with Flash or Java enabled), and the distribution carried at least 18.1 bits of entropy: pick a browser at random and at best one in 286,777 others share its fingerprint (a 2018 study of about 2 million fingerprints from a large French website, by Gómez-Boix, Laperdrix and Baudry, found only about a third unique and mobile ones far less often, so treat a fingerprint as a strong hint, not an identity).

**Entropy** measures how much a signal narrows things down, in **bits**: each bit halves the crowd. A value that one visitor in 8 has carries $\log_2 8 = 3$ bits of *surprisal* (how surprising that value is); entropy is the average surprisal over all visitors.

$$
I(x) = -\log_2 p(x) \qquad H = \sum_x p(x)\,\bigl(-\log_2 p(x)\bigr)
$$
*Surprisal of one value, and entropy (average surprisal) of an attribute. For independent attributes, bits add.*

```
from math import log2

# Synthetic share of visitors with each value of three attributes
timezone = {"UTC+1": 0.40, "UTC+0": 0.30, "UTC-5": 0.20, "UTC+9": 0.10}
screen   = {"1920x1080": 0.50, "1440x900": 0.25, "2560x1440": 0.125,
            "1366x768": 0.125}
fonts    = {f"set{i}": 1 / 64 for i in range(64)}   # 64 equally common sets

def entropy(dist):            # average surprisal, in bits
    return sum(-p * log2(p) for p in dist.values())

for name, d in [("timezone", timezone), ("screen", screen), ("fonts", fonts)]:
    print(f"{name:9} {entropy(d):.2f} bits")

# One visitor: UTC+9, 2560x1440, font set 7 (attributes assumed independent)
p = timezone["UTC+9"] * screen["2560x1440"] * fonts["set7"]
print(f"this visitor: surprisal {-log2(p):.2f} bits, about 1 in {1/p:,.0f}")
# output:
# timezone  1.85 bits
# screen    1.75 bits
# fonts     6.00 bits
# this visitor: surprisal 12.32 bits, about 1 in 5,120
```
*Synthetic attribute distributions. Three ordinary attributes already put this visitor in a crowd of about 1 in 5,120.*

**Animation: Bits of identifying information per attribute (synthetic)**
1. Average entropy per attribute: time zone 1.85 bits, screen 1.75, fonts 6.00. Fonts vary most, so they identify most.
2. This visitor has rare values (UTC+9: 1 in 10, 2560x1440: 1 in 8, one font set: 1 in 64). Their surprisals add to 12.32 bits: about 1 in 5,120.
3. Eckersley's real browsers carried at least 18.1 bits. Every extra bit halves the crowd, which is why a fingerprint can recognise a device returning without a cookie.

**How defenders use fingerprints.** Not as a password but as one input:

- **Known device or new device?** A login from a device this account has used before is lower risk; a new one may justify a step-up challenge (OWASP notes users have several devices, so a mismatch should challenge, not block).
- **Many accounts, one device.** Ten signups or fifty card numbers from one device in an hour is a strong signal (lesson 7).
- **Consistency checks.** Do the claimed browser, the connection fingerprint and the JavaScript-reported features agree?

**Limits.** Everything a client reports can be spoofed; some attributes trivially. Fingerprints also drift (browser updates, new monitors), and privacy-focused browsers deliberately make them uniform. And fingerprinting is tracking: lesson 20 covers the legal rules that apply in the EU.

> **warn:** Never trust a device signal you did not verify. A header or a JavaScript value is a claim made by the client. Use it to raise suspicion when claims disagree or repeat across many accounts, not to grant trust on its own.

> **key:** Single signals are weak: IPs can be rented, fingerprints spoofed. Value comes from combining them and from relationships: the same device across many accounts, or claims that contradict each other.

**Quiz:** Two attributes are independent. One visitor's value of the first is shared by 1 in 4 visitors, and their value of the second by 1 in 16. How many bits of surprisal do the two carry together?
A. 4 bits
B. 6 bits
C. 20 bits
D. 64 bits

*Answer:* B. 6 bits. Surprisal is $-\log_2 p$: 2 bits for 1 in 4, 4 bits for 1 in 16. For independent attributes bits add, giving 6 bits, the same as 1 in 64 (4 x 16).

**Quiz:** A login claims to be Safari on an iPhone, from a residential IP, but its TLS handshake matches a common HTTP library used by scripts. What should the risk system do?
A. Allow it: the IP is residential
B. Block the whole residential ASN
C. Treat the contradiction as a strong risk signal and challenge or step up
D. Ignore TLS details, they are not about the user

*Answer:* C. Treat the contradiction as a strong risk signal and challenge or step up. A residential IP is cheap to rent. The contradiction between the claimed client and how it actually connects is the stronger signal, exactly OWASP's example. Blocking an ASN would hit many honest users.

## Lesson 7: Behaviour and velocity: counting what happens over time

Many of the best fraud signals are **counts over a time window**, called **velocity features** (how fast something is happening). Examples:

- distinct cards tried on one device in the last hour,
- signups from one IP range in the last day,
- failed payments for one card across all merchants in the last 10 minutes,
- password resets requested for one account this week.

A single card attempt says little. Nine different cards from one device in 20 minutes is card testing (lesson 14). The question for engineers is how to count "in the last hour" for millions of keys without storing every event forever.

The common answer is **buckets**: chop time into fixed slices (say 5 minutes), keep a small summary per slice, and answer "last hour" by combining the last 12 slices plus the current one. Old slices fall off the end. Payment provider Stripe documents exactly this trade-off for its Radar fraud rules: an "hourly" velocity attribute uses 5-minute buckets and so may cover up to 3,900 seconds, one hour plus one bucket, and a "daily" one uses 1-hour buckets ([rules reference](https://docs.stripe.com/radar/rules/reference)). Slightly fuzzy edges buy a large saving in memory.

```
from collections import defaultdict

BUCKET = 300          # 5-minute buckets
WINDOW = 12           # 12 buckets: the last hour (plus the current bucket)

class Velocity:
    """Distinct values seen per key in the last hour, e.g. cards per device."""
    def __init__(self):
        self.buckets = defaultdict(lambda: defaultdict(set))  # key -> b -> set

    def add(self, key, value, t):
        self.buckets[key][t // BUCKET].add(value)

    def distinct(self, key, t):
        now = t // BUCKET
        seen = set()
        for b, vals in self.buckets[key].items():
            if now - WINDOW <= b <= now:
                seen |= vals
        return len(seen)

cards_per_device = Velocity()
# Synthetic: device D1 tries 9 different cards in 20 minutes, then waits
for i, t in enumerate(range(0, 1200, 135)):
    cards_per_device.add("D1", f"card-{i}", t)
for t in (1200, 3600, 3900, 4500, 4800):   # queries after the burst
    print(f"t={t:>4}s  distinct cards on D1 in last hour:",
          cards_per_device.distinct("D1", t))
# output:
# t=1200s  distinct cards on D1 in last hour: 9
# t=3600s  distinct cards on D1 in last hour: 9
# t=3900s  distinct cards on D1 in last hour: 6
# t=4500s  distinct cards on D1 in last hour: 2
# t=4800s  distinct cards on D1 in last hour: 0
```
*Distinct cards per device over the last hour, with 5-minute buckets. Counts expire a whole bucket at a time.*

**Animation: Five-minute buckets for device D1: the window slides**
1. Nine card attempts land in buckets 0 to 3 (times 0 to 1,080 s). At t = 1,200 s (bucket 4) the window covers buckets 0 to 4: 9 distinct cards.
2. At t = 3,600 s the current bucket is 12, and the window still reaches back to bucket 0: the count stays 9, nearly an hour after the burst.
3. At t = 3,900 s the window is buckets 1 to 13. Bucket 0's three cards fall out at once, so the count drops to 6.
4. At t = 4,500 s (window 3 to 15) only bucket 3 remains: 2 cards. By 4,800 s the window is 4 to 16 and the count is 0.

**Behavioural signals** describe *how* someone uses the page rather than what they send:

- time from page load to form submit (a signup completed in 1 second was not typed by a person),
- whether fields were typed, pasted or filled by a password manager,
- the path through the site (straight to checkout with no browsing),
- pointer and touch movement, and the rhythm of typing.

They work because scripts optimise for speed and repeat the same path. They fail in two ways. Attackers record and replay human-looking traces, so they must not be trusted alone. And honest users vary: people using screen readers, keyboard navigation or password managers look "non-human" by naive measures. OWASP warns that requiring JavaScript or blocking unusual clients can shut out screen reader users, which may breach equality law in some places.

> **warn:** Before a behavioural rule blocks anyone, test it against users of assistive technology and password managers. "Typed too fast" and "never moved the mouse" describe many legitimate users.

**Predict:** Your rule flags any device that tries more than 3 distinct cards in an hour. A family shares one tablet and four people each add their own card on the same evening. What happens, and how would you soften the rule?

*Answer:* The rule fires on the family: 4 distinct cards on one device. Softening options: require the cards to also fail (card testing produces mostly declines; a family's cards mostly succeed), weigh tiny amounts more heavily, or step up (ask for 3-D Secure, lesson 14) instead of blocking. Velocity counts are strongest combined with outcome and amount.

> **key:** Velocity turns weak single events into strong patterns. Store counts in time buckets per key, combine them with outcomes (declines, failures), and expect honest edge cases at every threshold.

**Quiz:** Why does Stripe's 'hourly' velocity attribute sometimes include events from up to 65 minutes ago?
A. It uses 5-minute buckets, so the window is the last hour plus the current partial bucket
B. Clock skew between data centres
C. It deliberately adds random noise
D. Events are delivered late by card networks

*Answer:* A. It uses 5-minute buckets, so the window is the last hour plus the current partial bucket. Bucketing trades precision for memory: a window of whole buckets plus the current one can stretch to 3,900 seconds, as Stripe's rules reference states.

**Quiz:** Which behavioural signal is most likely to produce false positives against honest users?
A. Signups completed 200 ms after page load
B. Hundreds of signups following the identical click path
C. No pointer movement before submitting a form
D. Tens of accounts created from one device in an hour

*Answer:* C. No pointer movement before submitting a form. Keyboard and screen reader users, and many mobile users, never move a pointer. The other three describe automation far more specifically.

## Lesson 8: CAPTCHAs, their limits and privacy-preserving tokens

A **CAPTCHA** (Completely Automated Public Turing test to tell Computers and Humans Apart, from the authentication course) is a challenge people can pass and programs cannot. Luis von Ahn, Manuel Blum, Nicholas Hopper and John Langford formalised the idea in 2003 ([paper](https://www.cs.cmu.edu/~biglou/captcha_crypt.pdf); three at Carnegie Mellon University, Langford at IBM Research): base the test on a hard artificial intelligence problem, so that either the test works or breaking it advances AI. The paper calls a CAPTCHA an automated Turing test: a program that can generate and grade tests that most humans pass and current programs cannot, with its code publicly available.

In abuse economics a CAPTCHA is a **cost per attempt**, not a wall. Two things set that cost.

**Human solvers.** Marti Motoyama and colleagues studied the CAPTCHA-solving business for USENIX Security 2010 ([paper](https://www.usenix.org/legacy/events/sec10/tech/full_papers/Motoyama.pdf)). Services forwarded challenges to low-paid human workers and sold solutions with retail prices as low as USD 1 per thousand; wages had fallen from as much as USD 10 per thousand in 2007 to around USD 1 per thousand by mid-2009. That is the USD 0.001 per attempt used in lesson 2. Those are 2009 to 2010 prices, so treat the figure as an order of magnitude, not a current quote.

**Machine solvers.** As image and audio recognition improved, many puzzle types became machine-solvable. OWASP's cheat sheet sums it up: CAPTCHAs are not perfect, and tools or services often break them with a reasonably high success rate; monitor solve rates.

So modern systems mostly use **risk-based** challenges: invisible scoring of the request first, and a visible puzzle only when risk is high.

**Server-side verification is the part people get wrong.** Payment provider Stripe's card testing guidance lists it first: make sure the challenge is validated on every request that can validate a card or make a payment, and that you verify it on the server. A challenge whose result the browser reports by itself ("challenge_passed=true") stops nothing, because a script can send that field without ever seeing the puzzle.

The fix: the challenge service returns a signed token; your server checks the signature, that the token is for this action, that it is fresh, and that it has not been used before.

```
import hmac, hashlib, time

SECRET = b"server-side-only"          # shared with the challenge service
used = set()

def issue_token(action, t):           # what the challenge service returns
    msg = f"{action}|{t}".encode()     # after the user solves the challenge
    sig = hmac.new(SECRET, msg, hashlib.sha256).hexdigest()
    return f"{action}|{t}|{sig}"

# VULNERABLE: the browser reports the result itself.
def checkout_bad(form):
    return "charged" if form.get("challenge_passed") == "true" else "refused"

# FIXED: the server verifies the token: signature, action, age, single use.
def checkout(form, now):
    try:
        action, t, sig = form["challenge_token"].split("|")
    except (KeyError, ValueError):
        return "refused"
    good = hmac.new(SECRET, f"{action}|{t}".encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(sig, good): return "refused: bad signature"
    if action != "checkout":               return "refused: wrong action"
    if now - int(t) > 120:                 return "refused: expired"
    if sig in used:                        return "refused: replayed"
    used.add(sig)
    return "charged"

print(checkout_bad({"challenge_passed": "true"}))      # a script sends this
tok = issue_token("checkout", 1000)
print(checkout({"challenge_token": tok}, now=1030))
print(checkout({"challenge_token": tok}, now=1031))
print(checkout({"challenge_token": issue_token("login", 1000)}, now=1030))
# output:
# charged
# charged
# refused: replayed
# refused: wrong action
```
*Vulnerable: trusting a field the client sets. Fixed: verify a signed, action-bound, short-lived, single-use token on the server. The signing key is simplified to a shared secret.*

**Animation: Verifying a challenge token on the server**
1. A fresh token for 'checkout', issued at t = 1,000, arrives at t = 1,030. The server recomputes the signature with its own secret.
2. Signature matches, action matches, age is 30 s (under 120). The token is recorded as used and the payment goes ahead.
3. A script replays the same token one second later. Every check passes until the used-set check: refused.
4. A token solved on the login page is sent to checkout. The signature is genuine, but the action is wrong: refused. Binding tokens to actions stops one solve unlocking everything.

**Privacy-preserving tokens.** Puzzles cost every honest user time and fail people with visual or motor impairments. The **Privacy Pass** architecture, published by the IETF (Internet Engineering Task Force) as the informational [RFC 9576](https://www.rfc-editor.org/rfc/rfc9576.html) in June 2024, separates the jobs. An **attester** checks something about the client (for example that it is a genuine device that solved a challenge recently), an **issuer** gives the client cryptographic tokens, and an **origin** (the website) challenges the client to present one. The origin verifies the token "without learning any specific information about the Client". Apple's Private Access Tokens, [introduced in 2022](https://developer.apple.com/videos/play/wwdc2022/10077/) for iPhones and Macs, are built on this Privacy Pass work.

The win is that a real device can skip puzzles without the website learning who it is. The limit is the same as all challenges: a token proves a scarce thing (a real device, a recent solve), so attackers who control real devices can still obtain some.

**Animation: Privacy Pass in outline: prove once, present unlinkable tokens**
1. The website asks the client for a token instead of showing a puzzle.
2. The client proves something to an attester (a genuine device, a recent check) and gets tokens from the issuer. The attester does not learn which site will see them.
3. The client presents a token. The website verifies it and learns only that it is valid, not who the client is.

> **key:** A CAPTCHA is a price, not a wall. Verify it on the server, bind it to the action, make it single use, show it only when risk is high, and watch its solve rate for signs it has been broken.

**Quiz:** Your signup form shows a CAPTCHA, but bot signups did not fall at all. The browser sends `captcha_ok=1` after a successful solve. What is the most likely flaw?
A. The puzzle is too easy
B. Bots are using residential proxies
C. The CAPTCHA is not localised
D. The server trusts a client-set field instead of verifying a token with the challenge service

*Answer:* D. The server trusts a client-set field instead of verifying a token with the challenge service. Scripts never load the puzzle; they post `captcha_ok=1` directly. The server must verify a token server-side, as Stripe's guidance stresses. Easy puzzles or proxies would reduce effectiveness, not eliminate it entirely.

**Quiz:** At USD 1 per thousand solves, how much does a CAPTCHA on every attempt add to a 100,000-attempt campaign?
A. USD 1
B. USD 100
C. USD 10
D. USD 1,000

*Answer:* B. USD 100. 100,000 / 1,000 x USD 1 = USD 100. Compare that with the campaign's revenue (lesson 2): a challenge alone often only trims profit.

## Lesson 9: Fake accounts and Sybil attacks

Almost every abuse in this course gets easier with more accounts: more limits to spend (tickets, coupons, lookups), more voices (reviews, votes, spam), and a fresh account after every ban. OWASP's OAT-019 Account Creation is "create multiple accounts for subsequent misuse".

Computer science has a name for the general problem. John Douceur of Microsoft Research called it the **Sybil attack** in 2002 ([paper](https://www.freehaven.net/anonbib/cache/sybil.pdf)): one entity forging many identities to gain influence in a system. He credits Brian Zill with suggesting the term, and cites *Sybil*, Flora Rheta Schreiber's 1973 book about the treatment of a woman, given that pseudonym, for what was then called multiple personality disorder. His central result: without a logically centralised authority vouching for a one-to-one link between identities and real entities, Sybil attacks are always possible except under extreme and unrealistic assumptions.

That result frames the whole defence. You cannot *prove* two accounts are different people. You can only make each additional identity **cost** something scarce, and **detect** identities that behave as a group. Common costs at signup, from cheap to strong:

- **Email verification**: nearly free for attackers (disposable domains, catch-all domains). Useful mainly for contact.
- **Phone verification**: costs more (a number per account), but virtual and rented numbers exist, and it shuts out people without a stable phone.
- **A payment instrument**: a card or bank account is scarcer still, and links accounts (lesson 10).
- **Identity verification** (a document check): strongest, slowest, and the most intrusive; reserve it for high-risk actions such as selling or withdrawing money.

**Signup scoring** combines cheap signals (lessons 6 and 7) into a decision. Rules are a good start because they are easy to explain. The code returns an action and the reasons behind it.

Notice the middle outcome: **allow with limited features**. New accounts can be given less power (lower sending limits, no payouts, no lookups by phone) and **earn trust** through history. This is the cheapest friction there is: honest users rarely notice, and fake accounts become worth less, which lowers the attacker's value per success.

```
DISPOSABLE = {"mailinator.example", "tempbox.example"}  # synthetic list

def signup_risk(s):
    reasons = []
    if s["email_domain"] in DISPOSABLE:     reasons.append("disposable email")
    if s["signups_from_device_24h"] >= 3:   reasons.append("device velocity")
    if s["seconds_on_form"] < 3:            reasons.append("form filled in <3 s")
    if s["ip_type"] == "hosting":           reasons.append("hosting IP")
    score = len(reasons)
    action = ("allow" if score == 0 else
              "allow, limited features" if score == 1 else
              "verify phone first" if score == 2 else "block")
    return action, reasons

alice = dict(email_domain="mail.example", signups_from_device_24h=0,
             seconds_on_form=41, ip_type="residential")
farm = dict(email_domain="tempbox.example", signups_from_device_24h=7,
            seconds_on_form=1.2, ip_type="hosting")
shared = dict(email_domain="mail.example", signups_from_device_24h=3,
              seconds_on_form=35, ip_type="residential")   # a family PC
for s in (alice, farm, shared):
    print(signup_risk(s))
# output:
# ('allow', [])
# ('block', ['disposable email', 'device velocity', 'form filled in <3 s', 'hosting IP'])
# ('allow, limited features', ['device velocity'])
```
*Synthetic signup rules with reasons. One weak signal limits features; two ask for a costly verification; more block.*

**Animation: Cost to create N accounts, by verification required (synthetic prices)**
1. Email-only signup: 1,000 accounts cost about USD 10. If each account is worth more than a cent to the attacker, the farm pays.
2. Adding phone verification multiplies the cost: about USD 510 for 1,000 accounts at these synthetic prices.
3. Requiring a usable payment card for a feature (selling, payouts) adds the scarcest resource. Ask for it where an account's value to an attacker is highest, not at every signup.

> **warn:** Each verification step also costs honest people: those without a phone of their own, without a bank card, or without the right documents. Put the expensive steps in front of the high-value actions they protect, and offer an alternative path.

> **key:** You cannot prove two accounts are two people (Douceur). Make each identity cost something scarce, give new accounts limited power until they earn trust, and look for accounts that act as a group.

**Quiz:** According to Douceur's 2002 paper, what is the only general way to prevent Sybil attacks?
A. A logically centralised authority that vouches for a one-to-one mapping of identities to entities
B. Proof-of-work puzzles at signup
C. Machine learning on account behaviour
D. Requiring strong passwords

*Answer:* A. A logically centralised authority that vouches for a one-to-one mapping of identities to entities. Douceur shows that without a trusted authority vouching for one identity per entity, Sybil attacks are always possible except under unrealistic assumptions. Everything else raises cost or detects groups; it does not prevent.

**Quiz:** A marketplace lets any new account list items for sale and receive payouts immediately. Fake sellers keep appearing. Which change best follows this lesson?
A. Require a CAPTCHA at signup
B. Ban email domains you have not heard of
C. Let new accounts buy freely, but require payout details and verification before selling, and hold early payouts
D. Require 16-character passwords

*Answer:* C. Let new accounts buy freely, but require payout details and verification before selling, and hold early payouts. Put the costly checks in front of the valuable action (selling and getting paid), and reduce value per success with holds. A CAPTCHA adds little cost; banning unknown domains hurts honest users.

## Lesson 10: Finding rings with graphs: shared devices, cards and addresses

A fraudster with 40 accounts usually leaves links between them: the same device for several accounts, a card reused, one delivery address, one phone number recycled. Each account may look harmless; the **group** does not. Fraud teams call such groups **rings**.

The natural model is a **graph**: accounts are nodes, and an edge joins two accounts that share an identifier. A ring then shows up as a **connected component**: a set of nodes where you can walk from any one to any other along edges.

Tiny example, synthetic: eight accounts. u1 and u2 share device A; u2 and u3 share card 2; u3 and u4 share address 7. No single pair looks alarming, but u1 to u4 form one component of four accounts. Meanwhile u7 and u8 share only an IP address that belongs to a mobile carrier's **CGNAT** (carrier-grade NAT, network address translation run by the carrier, where thousands of subscribers share one public IP). That link means nothing.

The algorithm most used to find components incrementally is **union-find** (also called disjoint set union): every node starts in its own set; for each shared identifier, merge the sets of the two accounts; at the end, accounts with the same set representative are one component. With the standard optimisations (path compression, merging by size) each operation takes near-constant amortised time (proved by Robert Tarjan: the inverse Ackermann function, below 5 for any practical input), so it scales to very large graphs.

```
from collections import defaultdict

# Synthetic accounts and the identifiers they used
accounts = {
    "u1": {"dev-A", "card-1"},          "u2": {"dev-A", "card-2"},
    "u3": {"card-2", "addr-7"},         "u4": {"addr-7", "dev-B"},
    "u5": {"dev-C", "card-5"},          "u6": {"dev-D", "card-6"},
    "u7": {"dev-D", "ip-shared-cgnat"}, "u8": {"ip-shared-cgnat", "dev-E"},
}
WEAK = {"ip-shared-cgnat"}   # shared by thousands of honest users: no link

parent = {a: a for a in accounts}
def find(a):
    while parent[a] != a:
        parent[a] = parent[parent[a]]   # path halving
        a = parent[a]
    return a
def union(a, b):
    parent[find(a)] = find(b)

owner = {}                               # identifier -> first account seen
for acct, ids in accounts.items():
    for i in ids - WEAK:
        if i in owner: union(acct, owner[i])
        else: owner[i] = acct

rings = defaultdict(list)
for a in accounts:
    rings[find(a)].append(a)
for members in rings.values():
    print(sorted(members), "REVIEW" if len(members) >= 3 else "")
# output:
# ['u1', 'u2', 'u3', 'u4'] REVIEW
# ['u5'] 
# ['u6', 'u7'] 
# ['u8'] 
```
*Union-find over shared identifiers. Identifiers shared by huge numbers of honest users (a CGNAT address) are excluded as links.*

**Animation: Accounts linked by shared identifiers**
1. Eight accounts. Looked at one by one, none has done anything wrong yet.
2. Add an edge for each shared identifier. Each edge alone is ordinary: families share devices, couples share cards.
3. The CGNAT edge is dropped: thousands of honest phones share that address, so it links strangers. Weak identifiers must not join components.
4. Union-find leaves components {u1, u2, u3, u4}, {u6, u7}, {u5}, {u8}. A chain of four accounts linked by device, card and address goes to review.

**Edges need weights.** An identifier shared by two accounts is a strong link; one shared by 50,000 accounts (a CGNAT address, a university Wi-Fi, a popular phone model's default fingerprint) is no link at all. A simple weight is inverse frequency: the rarer the identifier, the stronger the edge. Unbounded chaining is dangerous too: in a big graph, everyone is a few weak hops from everyone. Teams cap component size, require strong edges, or look for **dense** groups (many links among few accounts) rather than long chains.

**Trust propagation.** Social graphs allow a second approach. **SybilRank**, by Qiang Cao and colleagues at Duke University and Telefonica with the Spanish social network Tuenti (NSDI 2012, the USENIX Symposium on Networked Systems Design and Implementation; [paper](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final42_2.pdf)), spreads trust from known-good seed accounts through short random walks on the friendship graph. Fake accounts connect mostly to each other and have few links to real users, so little trust reaches them and they rank lowest.

**SybilRank in practice.** On Tuenti (11 million users), about 90% of the 200,000 lowest-ranked accounts warranted suspension, against about 5% of accounts reviewed from user reports.

> **key:** Fraud hides in groups. Link accounts by rare shared identifiers, drop identifiers that honest crowds share, and review dense components rather than single accounts.

**Quiz:** Adding 'same /16 IP block' as a link type suddenly merges 2 million accounts into one component. What went wrong?
A. Union-find has a bug with large inputs
B. A very common, weak identifier was treated as a strong link, so chaining connected strangers
C. The attackers are using IPv6
D. The graph needs to be directed

*Answer:* B. A very common, weak identifier was treated as a strong link, so chaining connected strangers. A /16 block holds 65,536 addresses and often a whole provider's customers. Weak identifiers must be weighted down or excluded, or every component grows until it means nothing.

**Quiz:** Why did SybilRank's ranking do so much better than user reports on Tuenti?
A. Fake accounts have few links to real users, so trust spread from real seeds rarely reaches them
B. It used stronger passwords
C. It read private messages
D. It blocked all new accounts

*Answer:* A. Fake accounts have few links to real users, so trust spread from real seeds rarely reaches them. Short random walks from trusted seeds keep most trust inside the well-connected real region of the graph. Sybils, attached by few edges, receive little and rank low. About 90% of the 200,000 lowest-ranked accounts were fake, versus about 5% of reported accounts.

## Lesson 11: Promotion and referral abuse: multi-accounting and holds

Promotions pay people to act: a sign-up bonus, a first-order discount, a reward for referring a friend. Every one is an offer of money per account, which makes it a target for **multi-accounting** (one person, many accounts) and **self-referral** (referring your own second account).

The course *Race conditions and business logic flaws* covers the code-level bugs (a coupon applied twice, a reward claimed by parallel requests). This lesson is about the identity question: the code works, but is the "new customer" new, and is the "friend" a different person?

A typical abuse loop, at the level a defender needs:

1. Create accounts cheaply (lesson 9).
2. Refer each from a main account, or redeem the first-order discount on each.
3. Make the minimum qualifying action, sometimes with a stolen card (lesson 14), so the qualifying payment is later charged back (the cardholder's bank reverses it, lesson 15).
4. Cash out: resell goods, or move reward credit to the main account.

Controls follow the economics. Make the reward depend on something scarce (a new payment instrument, a new verified phone), check links between referrer and referee (shared device, card, address), and **hold** the reward until the qualifying payment can no longer be disputed. Card networks typically allow cardholders to dispute within 120 days, longer in some cases (lesson 15), so a hold of about that length means most stolen-card referrals are caught before any reward is paid.

```
HOLD_DAYS = 120      # outlast the usual dispute window on the first payment

def referral_decision(referrer, referee, today):
    shared = referrer["ids"] & referee["ids"]
    if shared:
        return f"deny: self-referral, shares {sorted(shared)}"
    if referee["first_paid_order_day"] is None:
        return "pending: referee has not paid yet"
    if referee["disputed"]:
        return "deny: referee payment disputed"
    age = today - referee["first_paid_order_day"]
    if age < HOLD_DAYS:
        return f"pending: hold {HOLD_DAYS - age} more days"
    return "pay reward"

ana = {"ids": {"dev-1", "card-1"}}
ben = {"ids": {"dev-2", "card-2"}, "first_paid_order_day": 10, "disputed": False}
alt = {"ids": {"dev-1", "card-9"}, "first_paid_order_day": 11, "disputed": False}
cy  = {"ids": {"dev-3", "card-3"}, "first_paid_order_day": 12, "disputed": True}

print(referral_decision(ana, ben, today=40))
print(referral_decision(ana, ben, today=130))
print(referral_decision(ana, alt, today=130))
print(referral_decision(ana, cy, today=130))
# output:
# pending: hold 90 more days
# pay reward
# deny: self-referral, shares ['dev-1']
# deny: referee payment disputed
```
*A referral reward is denied when referrer and referee share an identifier, denied when the referee's payment is disputed, and otherwise held for 120 days.*

**Animation: A referral reward held past the dispute window**
1. Day 10: the referred friend makes a first paid order. Without a hold, the reward would be paid the same day.
2. The card network's dispute window runs about 120 days from the payment. A stolen card used for the order is usually reported inside it.
3. With a hold, the reward is pending until day 130. A dispute in the window cancels it; no money has left.
4. Day 130: no dispute, no shared identifiers. The reward is paid. Honest referrers wait, so tell them up front why.

**Design choices that cut abuse without a detector:**

- Give rewards as **credit to spend on your service**, not cash: it is worth less to a reseller.
- **Cap** rewards per referrer per month; real people have a limited number of friends.
- Make the qualifying action **meaningful** (a delivered order kept past the return period, not a sign-up).
- Pay rewards to the **same instrument** that paid, rather than to a new one.

**Defender view.** *Detect*: referral trees that are deep and fast, referees sharing devices or addresses with the referrer, many first orders to one address, reward redemptions clustered just after promotions launch. *Respond*: cancel pending rewards (holds make this painless), close the linked accounts, and adjust the promotion's terms rather than only the detector.

> **key:** Every promotion is a price per account. Tie it to a scarce identity, check the link between referrer and referee, and hold the payout until the qualifying payment can no longer be reversed.

**Quiz:** Why does a reward hold of about 120 days help against referrals that use stolen cards?
A. Fraudsters lose interest after a month
B. Banks delete card data after 120 days
C. It is a legal requirement
D. Card networks typically allow disputes within 120 days, so most stolen-card payments are disputed before the reward would be paid

*Answer:* D. Card networks typically allow disputes within 120 days, so most stolen-card payments are disputed before the reward would be paid. The hold covers the period in which the real cardholder typically disputes the charge. The dispute then cancels the pending reward, so the attacker's value per success drops toward zero.

**Quiz:** A referrer and referee have different emails and phones but share a device and a delivery address. The code in this lesson would:
A. Pay the reward immediately
B. Hold the reward for 120 days
C. Deny it as a self-referral, citing the shared identifiers
D. Ask the referee for a CAPTCHA

*Answer:* C. Deny it as a self-referral, citing the shared identifiers. The first check intersects the two accounts' identifier sets; any overlap denies the reward and records which identifiers matched, which also gives a reviewer the reason.

## Lesson 12: Card payments from zero: who is who, and where fraud lands

To defend payments you need the map. A card payment involves five parties, often called the **four-party model** (the network sits in the middle and is not counted as a "party" to the sale):

- **Cardholder**: the person paying.
- **Issuer**: the cardholder's bank, which issued the card and decides whether to approve each payment.
- **Merchant**: the business selling.
- **Acquirer**: the merchant's bank (it "acquires" the merchant's card payments). Payment providers such as Stripe sit on this side.
- **Card network** (Visa, Mastercard and others): routes messages between acquirers and issuers and sets the rules, including who pays for fraud.

A purchase happens in three steps. **Authorisation**: the merchant asks, through the acquirer and network, whether the issuer approves this amount on this card; the issuer replies approve or decline in about a second. **Capture**: the merchant confirms it wants the money (immediately, or when it ships). **Settlement**: money actually moves between banks, usually a day or more later.

Card data you will hear about:

- **PAN** (primary account number): the long number on the card.
- **CVV2 / CVC2** (card verification value 2 at Visa, card validation code 2 at Mastercard): the 3 or 4 digits printed on the card, asked for online as weak evidence that the buyer has the card in hand.
- **AVS** (address verification service): the issuer checks whether the billing postcode or address matches its records.

**Animation: Authorising a card payment**
1. The cardholder enters card details at checkout. The merchant (or its payment provider) sends an authorisation request to its acquirer.
2. The acquirer passes it to the card network, which routes it to the issuer that owns the card's number range.
3. The issuer runs its own fraud checks and replies. Approve means funds are reserved, not yet moved.
4. Later the merchant captures, and settlement moves money. If the real cardholder never made this purchase, the dispute (lesson 15) runs back along the same path.

**Card present vs card not present.** In a shop the card is physically there (card present, CP); the terminal can read a chip (lesson 13). Online or by phone, the merchant only sees typed numbers (card not present, CNP). In CNP fraud the issuer approved a payment the cardholder never made, and when the cardholder disputes it, the default rule is that the **merchant** bears the loss, unless the payment was strongly authenticated, for example with 3-D Secure (lesson 14).

**Storing card data.** The PCI DSS (Payment Card Industry Data Security Standard, maintained by the [PCI Security Standards Council](https://www.pcisecuritystandards.org/standards/pci-dss/) that the card brands founded) sets the security rules for anyone who stores, processes or transmits card data. The course *Risk, governance and compliance for engineers* has a lesson on its scope. The practical rule: keep raw card numbers out of your own systems. Use your provider's hosted fields and work with **tokens** and **card fingerprints** (stable identifiers your provider derives for a card) for velocity and linking.

A common misconception is that a number that "checks out" is a real card. Card numbers end in a check digit computed with the **Luhn algorithm**, a public checksum formula that catches single-digit typos and most swapped digits. It is public arithmetic, not a secret, so it says nothing about whether the card exists or who holds it.

```
def luhn_ok(pan: str) -> bool:
    total = 0
    for i, ch in enumerate(reversed(pan)):
        d = int(ch)
        if i % 2 == 1:          # double every second digit from the right
            d *= 2
            if d > 9:
                d -= 9
        total += d
    return total % 10 == 0

print(luhn_ok("4242424242424242"))   # a public test number: passes
print(luhn_ok("4242424242424243"))   # one digit mistyped: fails
# The check digit is public arithmetic: passing it proves nothing about
# whether the card exists, has funds, or belongs to the person typing it.
# output:
# True
# False
```
*The Luhn check catches typing errors. Use it to give a fast 'check your card number' message, never as a fraud signal.*

> **warn:** Never log, store or send card numbers through your own analytics, logs or support tools to "help fraud analysis". Work with your provider's card fingerprint instead: it links repeat use of a card without bringing the card data into PCI DSS scope.

> **key:** The issuer approves, the network sets the rules, and for card-not-present fraud the merchant usually pays when the cardholder disputes, unless the payment was strongly authenticated.

**Quiz:** A stolen card number is used on your online shop. The issuer approved it. Two months later the real cardholder disputes it. Without 3-D Secure, who usually bears the loss?
A. The merchant
B. The issuer, because it approved the payment
C. The card network
D. The cardholder

*Answer:* A. The merchant. For card-not-present fraud the default rules put the loss on the merchant through the chargeback. Authentication such as 3-D Secure can shift that liability to the issuer (lesson 14).

**Quiz:** A developer proposes 'block any card number that fails the Luhn check, and treat Luhn-valid numbers as low risk'. What is wrong?
A. Nothing, Luhn proves the card exists
B. Luhn only detects typos; a valid check digit says nothing about whether the card is real, funded or the user's own
C. Luhn is only for debit cards
D. Luhn checks are illegal under PCI DSS

*Answer:* B. Luhn only detects typos; a valid check digit says nothing about whether the card is real, funded or the user's own. The check digit is public arithmetic designed to catch typing errors. Rejecting failures early is fine for usability, but passing it carries no risk information.

## Lesson 13: EMV chips, the 2015 liability shift, and fraud moving online

For decades cards carried their data on a **magnetic stripe**: the same static bytes every time. Anyone who copied them (with a **skimmer**, a hidden reader on a terminal or ATM, or by stealing a retailer's stored stripe data) could write them onto a blank card and use it in shops. That is **counterfeit fraud**.

**EMV** chips fix this. The name [came from](https://www.emvco.com/why-emv/) Europay, Mastercard and Visa, the three companies that developed the original specifications (Europay is now part of Mastercard); the standard is managed by EMVCo, collectively owned by American Express, Discover, JCB, Mastercard, UnionPay and Visa. The chip holds a secret key and, for each purchase, computes a **cryptogram**: a short code derived from the key, the amount, a transaction counter and other data. Visa describes this as the cryptographic message that makes each transaction unique, "dynamic authentication data". Copying one transaction's data does not let you make another.

```
import hmac, hashlib

# Simplified model, NOT the real EMV algorithm: the chip holds a secret key
# shared with the issuer and signs each transaction with a counter.
CARD_KEY = b"secret inside the chip"
last_counter_seen = 0                       # kept by the issuer

def chip_sign(amount, counter):
    msg = f"{amount}|{counter}".encode()
    return hmac.new(CARD_KEY, msg, hashlib.sha256).hexdigest()[:16]

def issuer_authorise(amount, counter, cryptogram):
    global last_counter_seen
    if not hmac.compare_digest(cryptogram, chip_sign(amount, counter)):
        return "decline: bad cryptogram"
    if counter <= last_counter_seen:
        return "decline: replayed counter"
    last_counter_seen = counter
    return "approve"

# A magnetic stripe sends the same static data every time, so a copy of
# that data works anywhere. The chip's answer changes every time:
ac = chip_sign(25_00, counter=41)
print(issuer_authorise(25_00, 41, ac))      # genuine card in a terminal
print(issuer_authorise(25_00, 41, ac))      # skimmed data replayed
print(issuer_authorise(900_00, 42, ac))     # replayed with a new amount
# output:
# approve
# decline: replayed counter
# decline: bad cryptogram
```
*Simplified model, not the real EMV algorithm: a per-transaction code from a secret key and a counter. Replays and altered amounts fail.*

**The US liability shift, 1 October 2015.** The US moved to chips late. To push both sides, the card networks changed who pays. In [Visa's words](https://usa.visa.com/content/dam/VCOM/download/merchants/Tap-Into-Power-Merchant-Chip-8-08-14.pdf), from 1 October 2015 the party that is the cause of a chip transaction not occurring, either the issuer (no chip card) or the merchant's acquirer (no chip terminal), is held financially liable for resulting card-present counterfeit fraud losses. No law required chips; the rules about who pays did the work. The shift covered counterfeit card-present fraud, not online fraud.

What happened next is the classic **displacement** effect: block one path and the fraud moves to the next cheapest.

**Animation: US card fraud before and after the chip shift (USD billions)**
1. 2015, the year of the shift: counterfeit card fraud USD 3.0 billion, in-person fraud 3.7 billion, remote fraud 3.4 billion. Chip was used for just 3.2% of in-person payment value.
2. 2016: chip share of in-person value jumps to 26.4%. Counterfeit falls to 2.6 billion and in-person fraud to 2.9 billion. Remote fraud rises to 4.6 billion: the fraud moved online.

The figures come from the [Federal Reserve Payments Study](https://www.federalreserve.gov/newsevents/pressreleases/other20181016a.htm) (October 2018), which surveyed the card networks. Total card payments fraud still rose, from USD 7.1 billion in 2015 to 7.5 billion in 2016, even though the fraud *rate* by value stayed nearly flat. The study also put card fraud at less than one-tenth of a percent of all card payments: fraud is rare in proportion and large in total, a fact that matters for measurement (lesson 17).

**Tokenisation** applies the same idea online. EMVCo's **payment tokenisation** specification replaces the card number with a **payment token** that is useless outside the device, merchant or channel it was issued for, and mobile wallets add a per-transaction cryptogram similar to the chip's. A stolen token cannot be replayed elsewhere. For the remaining typed-card payments, the defence is authentication and risk scoring at checkout, the next lesson.

**Predict:** A retailer still runs only magnetic stripe terminals in 2016. A customer's chip card is skimmed elsewhere and the counterfeit is swiped in this shop. Under the liability shift, who bears the counterfeit loss?

*Answer:* The merchant's side (through its acquirer). The issuer did its part by issuing a chip card; the transaction fell back to the stripe because the merchant's terminal could not read the chip, so the merchant is the party that caused the chip transaction not to occur. Had the issuer issued only a stripe card, the loss would stay with the issuer.

> **key:** A chip makes each transaction's data single use, so copying it is worthless. The 2015 US liability shift used fraud costs to force adoption, and fraud moved to the channel still using static data: card-not-present.

**Quiz:** Why does a recorded EMV chip transaction not let a criminal make a new purchase?
A. The chip encrypts the card number
B. Chip cards have no card number
C. The terminal photographs the cardholder
D. Each transaction carries a cryptogram computed from a secret key in the chip and changing data such as a counter and amount

*Answer:* D. Each transaction carries a cryptogram computed from a secret key in the chip and changing data such as a counter and amount. The cryptogram depends on a key the chip never reveals plus per-transaction data, so old cryptograms fail when replayed or when the amount changes. The card number is still present and readable.

**Quiz:** Between 2015 and 2016, according to the Federal Reserve, what happened to remote (card-not-present) card fraud in the US?
A. It fell from 4.6 to 3.4 billion USD
B. It stayed flat
C. It rose from 3.4 to 4.6 billion USD
D. It disappeared because of chips

*Answer:* C. It rose from 3.4 to 4.6 billion USD. Remote card fraud grew from USD 3.4 billion to 4.6 billion while in-person fraud fell from 3.7 to 2.9 billion: displacement from the hardened channel to the open one.

## Lesson 14: Card testing, 3-D Secure and strong customer authentication

Stolen card numbers are sold in bulk, and many are dead (cancelled, expired, wrong security code). Before using or reselling them, criminals **test** them: they try small payments or "save this card" requests on some merchant's checkout and keep the ones that get approved. OWASP names this OAT-001 **Carding**, and the related OAT-010 **Card Cracking** (identifying missing start or expiry dates and security codes). Stripe's documentation also calls it card testing, account testing or card checking.

For the victim merchant, the cost is real even if every attempt is declined. [Stripe lists](https://docs.stripe.com/disputes/prevention/card-testing): disputes and fees from the attempts that succeed; a high decline rate that makes issuers and networks see the business as riskier, raising declines for *legitimate* customers even after the attack stops; authorisation fees; load on infrastructure; and fake "customers" polluting growth numbers.

**Detecting it.** Stripe says most card testing shows as a significant increase in failed authorisations and payments, often with low amounts and nonsensical customer names and emails. The detector below compares each hour with a learnt baseline. It requires two signals to agree, so a busy sale hour alone does not page anyone.

```
# Synthetic hourly checkout stats: (hour, attempts, declined, median_amount)
hours = [(9, 120, 6, 42.0), (10, 131, 8, 39.5), (11, 118, 5, 44.0),
         (12, 940, 801, 1.0), (13, 1210, 1066, 1.0), (14, 125, 7, 41.0)]

BASE_DECLINE = 0.06          # learnt from the previous four weeks

def card_testing_alert(attempts, declined, median_amount):
    rate = declined / attempts
    signals = []
    if rate > 3 * BASE_DECLINE: signals.append(f"decline rate {rate:.0%}")
    if attempts > 4 * 125:      signals.append(f"{attempts} attempts/h")
    if median_amount <= 2:      signals.append("tiny amounts")
    return signals

for h, a, d, m in hours:
    s = card_testing_alert(a, d, m)
    print(f"{h:02d}:00", "ALERT " + ", ".join(s) if len(s) >= 2 else "ok")
# output:
# 09:00 ok
# 10:00 ok
# 11:00 ok
# 12:00 ALERT decline rate 85%, 940 attempts/h, tiny amounts
# 13:00 ALERT decline rate 88%, 1210 attempts/h, tiny amounts
# 14:00 ok
```
*Synthetic hourly checkout stats. An alert needs two of: a decline rate far above baseline, a volume spike, tiny amounts.*

**Animation: Decline rate by hour: card testing in a synthetic day**
1. A normal morning: about 5 to 6% of payment attempts are declined (insufficient funds, typos, expired cards).
2. 12:00 to 14:00: a script runs stolen cards at USD 1. Decline rate jumps to 85% and 88%, attempts rise to 940 and 1,210 an hour.
3. After a server-verified challenge on the payment endpoint and a per-IP limit on new customers, 14:00 is back to 5.6%.

**Stopping it.** Stripe's guidance, in short: use an integration with built-in protection; require a CAPTCHA, verified on the server, on *every* request that can validate a card or pay; make the payment form harder to reach (require login or a valid session; CSRF tokens also help); add rate limits shaped to the attack, for example a cap on new customers created from one IP address per day; combine them, so a first payment from an address is easy but repeats need a challenge; and do not keep retrying cards saved by fraudulent customers afterwards, which repeats the attack. Refund suspicious small payments that got through, to avoid disputes.

Card testers can also call the provider directly with your **publishable key**, which is public by design, so limits must live in your server and the provider's controls, not in the key's secrecy.

**3-D Secure.** **EMV 3DS** (EMV 3-D Secure, the version of the 3-D Secure protocol specified by EMVCo) lets the issuer authenticate the cardholder during an online payment. [EMVCo](https://www.emvco.com/emv-technologies/3-d-secure/) describes it as a data exchange between merchant and issuer about the transaction, payment method and device. Most payments are **frictionless**: the issuer judges the data low risk and approves silently. Risky ones get a **challenge**, such as approval in the bank's app.

In the EU and UK, **SCA** (strong customer authentication), required by **PSD2** (the second Payment Services Directive), makes this mandatory for most customer-initiated online payments: two of knowledge (something you know), possession (something you have) and inherence (something you are). The merchant can request an exemption for a low-risk payment, and the issuer decides whether to grant it. Per [Stripe](https://stripe.com/guides/strong-customer-authentication), a successfully authenticated payment can shift fraud-dispute liability away from the business; an exemption keeps it with the business.

**Animation: 3-D Secure at checkout: frictionless or challenged**
1. Before authorising, the merchant sends 3DS data (amount, device, shipping address, account age) through the network to the issuer's authentication service.
2. Frictionless: the issuer recognises the device and pattern and authenticates without asking the cardholder anything.
3. Challenge: for a risky payment the issuer asks the cardholder to confirm in their banking app. A thief with only the card number fails here.
4. Only then does normal authorisation run. A fraud dispute on an authenticated payment is generally the issuer's loss, not the merchant's.

> **key:** Card testing costs you even when every attempt is declined. Protect every endpoint that can touch a card with server-verified challenges and shaped rate limits, and use 3-D Secure to move risky card-not-present payments onto the issuer's authentication.

**Quiz:** During card testing almost every attempt is declined. Why does the merchant still suffer?
A. Declines are free and harmless
B. A high decline rate makes issuers and networks treat the business as riskier, raising declines for real customers; fees and disputes from the few that succeed add up
C. Declines delete customer accounts
D. The card network bans the merchant on the first attack

*Answer:* B. A high decline rate makes issuers and networks treat the business as riskier, raising declines for real customers; fees and disputes from the few that succeed add up. Stripe lists reputation with issuers, fees, disputes on successful tests, load and polluted metrics. The decline-rate damage can outlast the attack.

**Quiz:** Your checkout already shows a CAPTCHA, verified on the server. Card testing continues through the 'save card for later' endpoint. What is the most likely gap?
A. The challenge is not required on every request that can validate a card, so attackers use the unprotected one
B. The CAPTCHA is too hard
C. Card testers solve CAPTCHAs by hand
D. 3-D Secure is enabled

*Answer:* A. The challenge is not required on every request that can validate a card, so attackers use the unprotected one. Stripe's first check is that the challenge covers all requests that enable card validation or payment. Card setup is a favourite because validations there often do not show on statements.

## Lesson 15: Chargebacks, disputes and the true cost of a fraudulent order

A **dispute** is a cardholder contesting a payment with their issuer. When the issuer takes the money back from the merchant through the card network, that is a **chargeback** (the charge is sent back). Reasons include fraud ("I did not make this purchase") and commercial problems (not received, not as described). For fraud teams, the fraud chargeback is the main **label**: the moment you learn, for certain, that a payment was bad.

**Friendly fraud** is the awkward case: the real cardholder disputes a purchase they did make, or that a family member made. It looks like fraud in the data and is labelled as fraud, but no stolen card was involved, so models and rules trained on it learn the wrong lesson unless you separate it.

Stripe's [description of the lifecycle](https://docs.stripe.com/disputes/how-disputes-work):

- **Early fraud warnings** (EFWs) come from issuers' fraud reports on the Visa, Mastercard and JCB networks (Visa TC40 and Mastercard SAFE reports). A significant share of Visa and Mastercard EFWs become fraud disputes if you do not refund, and the share varies by network and amount.
- **Inquiries** (used mostly by American Express and Discover) ask for clarification first; ignoring one can escalate to a chargeback you likely cannot win.
- A **chargeback** debits the amount plus a dispute fee straight away. Cardholders can typically dispute within **120 days** of the payment, longer in some cases, and for future events and services the window starts on the event date.
- The merchant can submit **evidence**; the issuer then usually decides within 60 to 75 days. The full cycle often takes 2 to 3 months.

**Animation: One fraudulent order, from payment to a lost dispute (synthetic dates)**
1. Day 0: the order is approved and shipped. To every system it looks like a good sale.
2. Day 12: the real cardholder reports the charge to their bank; the issuer files a fraud report, which reaches the merchant as an early fraud warning.
3. Day 35: the chargeback arrives; amount and fee are debited. Day 42: the merchant submits evidence.
4. About day 110: the issuer rules for the cardholder. Only now is the label final, months after the model scored the order. Most of the delay is invisible to a model in training.

**What a fraudulent order really costs.** The payment is pulled back, so you never keep the revenue. But the goods are gone, the shipping is spent, and the dispute fee is charged. Using synthetic numbers for a USD 80 order:

```
# Synthetic order economics (all USD; fee is illustrative, it varies)
price, goods_cost, shipping, dispute_fee = 80.0, 50.0, 8.0, 15.0

margin_good_order = price - goods_cost - shipping
# A fraudulent order: the payment is pulled back by the chargeback,
# the goods are gone, shipping was paid, and the dispute fee is charged.
loss_fraud_order = goods_cost + shipping + dispute_fee

print("margin on a good order :", margin_good_order)
print("loss on a fraud order  :", loss_fraud_order)
print("good orders to recover one fraud:",
      round(loss_fraud_order / margin_good_order, 1))

# Refunding a flagged order yourself avoids the fee and a dispute on your
# record, but the goods and shipping are already gone:
print("loss if refunded before a dispute:", goods_cost + shipping)
# output:
# margin on a good order : 22.0
# loss on a fraud order  : 73.0
# good orders to recover one fraud: 3.3
# loss if refunded before a dispute: 58.0
```
*Synthetic order economics. One fraudulent order wipes out the margin on more than three good ones.*

That ratio drives everything downstream: losing USD 73 to fraud costs as much as turning away about 3.3 honest USD 80 orders. Lesson 16 uses exactly these two numbers to set thresholds.

**Dispute rates are monitored.** The card networks run [monitoring programmes](https://docs.stripe.com/disputes/monitoring-programs) with fees and, at worst, loss of card acceptance. Visa's VAMP (Visa Acquirer Monitoring Program) counts early fraud warnings even if refunded, and separately counts card testing ("enumeration") attempts, approved or declined. That is why card testing and friendly fraud matter even when each amount is small.

**Defender view.** *Prevent*: clear billing descriptors (so customers recognise the charge), easy refunds and responsive support (many "fraud" disputes are confused customers), 3-D Secure where risky. *Detect*: track EFWs and dispute rates daily, by product and channel. *Respond*: refund EFWs where Stripe's analysis says it pays (it suggests mainly on charges at or below your dispute fee), fight disputes you can document, and feed every outcome back as a label.

> **warn:** Do not train on chargebacks as if they arrived on the day of the payment. Recent payments look clean simply because their disputes have not arrived yet; a model trained on last week's data learns that last week had no fraud.

> **key:** Chargebacks are the fraud label, and they arrive weeks to months late. A fraudulent order costs goods, shipping and fees, several good orders' worth of margin.

**Quiz:** A model is retrained every Monday on all orders up to the previous Sunday, using 'has a fraud chargeback' as the label. What bias does this create?
A. None, chargebacks are exact
B. Recent orders are labelled good because their disputes have not arrived, so the model underestimates fraud in fresh patterns
C. The model will overestimate fraud on old orders
D. It only affects debit cards

*Answer:* B. Recent orders are labelled good because their disputes have not arrived, so the model underestimates fraud in fresh patterns. Disputes typically arrive over up to 120 days or more. Train on orders old enough for labels to mature, or model label delay explicitly.

**Quiz:** With goods cost USD 50, shipping USD 8, price USD 80 and dispute fee USD 15, how much does one fraudulent order lose, and how many good orders' margin does that equal?
A. USD 80; one order
B. USD 15; less than one order
C. USD 73; about 3.3 orders
D. USD 58; about 2.6 orders

*Answer:* C. USD 73; about 3.3 orders. Goods 50 + shipping 8 + fee 15 = 73. A good order earns 80 - 50 - 8 = 22. 73 / 22 is about 3.3. USD 58 is the loss if you refund before a dispute, avoiding the fee.

## Lesson 16: From risk score to decision: rules, models, step-up and review

All the signals so far feed one question per event: **what do we do now?** Most systems compute a **risk score** and map it to actions. Stripe's Radar, for example, gives each payment a score from 0 to 99; [by default](https://docs.stripe.com/radar/risk-evaluation) 65 or above is "elevated" risk (allowed, but can be sent to manual review) and 75 or above is "high" risk (blocked).

The usual menu of actions, from least to most friction:

1. **Allow**.
2. **Step up**: ask for more proof. At login, MFA; at checkout, 3-D Secure; at signup, phone verification.
3. **Review**: hold the action for a human analyst.
4. **Block**.

**Rules or models?** A **rule** is a hand-written condition ("block if more than 5 cards on this device in an hour"). Rules are fast to write, easy to explain and good for a known attack this week. A **model** (logistic regression, gradient-boosted trees, neural networks) learns weights over hundreds of signals from labelled history; Stripe says Radar's model uses hundreds of risk factors and learns from feedback when payments are marked fraudulent. Models catch subtler patterns but need labels, monitoring and explanation tools. Real systems use both: a model score, plus rules that use the score, plus rules for new attacks the model has not seen.

**Where to put thresholds.** Turn the score into a probability $p$ that the event is fraud (a **calibrated** score means that among events scored 0.2, about 20% are fraud). Then compare the expected cost of each action, using the numbers from lesson 15.

$$
\begin{aligned} C_{\text{allow}} &= p\,L \\ C_{\text{block}} &= (1-p)\,G \\ C_{\text{step}} &= p\,(1-c)\,L + (1-p)\,d\,G \end{aligned}
$$
*L: loss on a fraudulent order (73). G: margin on a good order (22). A step-up catches a share c of fraud (0.9) and loses a share d of good customers who abandon it (0.1).*

```
# p = model's probability that the order is fraud (synthetic, calibrated)
LOSS_IF_FRAUD = 73.0      # from the chargeback lesson
MARGIN_IF_GOOD = 22.0
STEP_UP_DROP = 0.10       # 10% of good customers abandon a challenge
STEP_UP_CATCH = 0.90      # a challenge stops 90% of fraud

def expected_costs(p):
    allow = p * LOSS_IF_FRAUD
    block = (1 - p) * MARGIN_IF_GOOD                     # good sales lost
    step_up = (p * (1 - STEP_UP_CATCH) * LOSS_IF_FRAUD
               + (1 - p) * STEP_UP_DROP * MARGIN_IF_GOOD)
    return {"allow": allow, "step_up": step_up, "block": block}

for p in (0.01, 0.05, 0.20, 0.50, 0.80):
    c = expected_costs(p)
    best = min(c, key=c.get)
    print(f"p={p:.2f}", {k: round(v, 2) for k, v in c.items()}, "->", best)
# output:
# p=0.01 {'allow': 0.73, 'step_up': 2.25, 'block': 21.78} -> allow
# p=0.05 {'allow': 3.65, 'step_up': 2.45, 'block': 20.9} -> step_up
# p=0.20 {'allow': 14.6, 'step_up': 3.22, 'block': 17.6} -> step_up
# p=0.50 {'allow': 36.5, 'step_up': 4.75, 'block': 11.0} -> step_up
# p=0.80 {'allow': 58.4, 'step_up': 6.28, 'block': 4.4} -> block
```
*Expected cost per order for each action, synthetic numbers. The cheapest action changes with p.*

**Animation: Expected cost per order of allow, step up and block**
1. With only allow and block, the lines cross at p = G/(L+G) = 22/95, about 0.23: block above it, allow below.
2. Add step-up. It is cheapest from p about 0.032 to about 0.73. A good challenge replaces most blocks and many allows.
3. If the challenge drives away 30% of good customers (d = 0.3), step-up only wins from about 0.09 to about 0.68: friction has a price.
4. For a cheap digital item where fraud loses little (L = 25), the allow region grows: thresholds are per product, not universal.

**Manual review** is expensive and slow, so it belongs where a human adds information: the middle band, large amounts, or new patterns. Give reviewers the reasons behind a score (which signals fired) and record their decisions as labels.

**Explainability.** Every decision should carry **reason codes**: the rule that fired or the top contributing signals. You need them for reviewers, for support conversations, for appeals (lesson 19) and for debugging. "The model said 81" is not a reason anyone can act on.

> **warn:** A score is only a probability if it is calibrated. Raw scores from many models are not; a "0.8" may mean 30% fraud. Calibrate on recent labelled data before you plug scores into expected-cost thresholds.

> **key:** Pick actions by expected cost: allow when $pL$ is small, block when $(1-p)G$ is small, and step up in between when the challenge catches more fraud than it costs in lost customers.

**Quiz:** With L = 73 and G = 22 and no step-up option, above what probability of fraud should you block?
A. 0.5
B. About 0.77
C. 0.05
D. About 0.23

*Answer:* D. About 0.23. Block when $(1-p)G < pL$, which gives $p > G/(L+G) = 22/95$, about 0.23. Because fraud costs more than a good sale earns, you block well below 50%.

**Quiz:** A new 3-D Secure flow loses 40% of good customers who face it. What happens to the range of scores where step-up is the best action?
A. It narrows, because each challenge now costs more in lost good orders
B. It widens
C. It is unchanged
D. Step-up becomes best everywhere

*Answer:* A. It narrows, because each challenge now costs more in lost good orders. The step-up cost term $(1-p)dG$ grows with d, so step-up beats allow only at higher p and beats block only at lower p. Measuring abandonment is part of measuring a control.

## Lesson 17: Measuring it: precision, recall, friction and the missing labels

A fraud control makes two kinds of mistake. It lets fraud through (a **false negative**), and it stops an honest user (a **false positive**). Count them in a **confusion matrix** on events whose true label you know:

- **TP** (true positive): fraud, and the control fired.
- **FP** (false positive): good, but the control fired. The rate at which good users are hit is sometimes called the **insult rate**, because that is how it feels to the customer.
- **FN** (false negative): fraud that got through.
- **TN** (true negative): good, and left alone.

$$
\text{precision} = \frac{TP}{TP+FP} \qquad \text{recall} = \frac{TP}{TP+FN} \qquad \text{FPR} = \frac{FP}{FP+TN}
$$
*Precision: of what you stopped, how much was fraud. Recall: of all fraud, how much you stopped. FPR (false positive rate): of all good users, how many you hit.*

**Base rates make this hard.** Fraud is rare: the Federal Reserve put US card fraud at under one-tenth of a percent of all card payments (lesson 13). When the bad class is that small, even a tiny false positive rate on the huge good class produces more false positives than there is fraud to catch.

The code simulates 100,000 synthetic orders with 0.5% fraud and a decent model, then measures three thresholds.

```
import random
random.seed(7)

# Synthetic month: 100,000 orders, 0.5% fraud. Scores: fraud tends high.
orders = []
for _ in range(100_000):
    fraud = random.random() < 0.005
    score = random.betavariate(5, 2) if fraud else random.betavariate(1.2, 6)
    orders.append((score, fraud))

def metrics(threshold):
    tp = sum(1 for s, f in orders if s >= threshold and f)
    fp = sum(1 for s, f in orders if s >= threshold and not f)
    fn = sum(1 for s, f in orders if s < threshold and f)
    tn = len(orders) - tp - fp - fn
    return dict(tp=tp, fp=fp, fn=fn, tn=tn,
                precision=round(tp / (tp + fp), 3),
                recall=round(tp / (tp + fn), 3),
                good_users_blocked=round(fp / (fp + tn), 4))

for t in (0.5, 0.7, 0.85):
    print(t, metrics(t))
# output:
# 0.5 {'tp': 463, 'fp': 2152, 'fn': 55, 'tn': 97330, 'precision': 0.177, 'recall': 0.894, 'good_users_blocked': 0.0216}
# 0.7 {'tp': 299, 'fp': 118, 'fn': 219, 'tn': 99364, 'precision': 0.717, 'recall': 0.577, 'good_users_blocked': 0.0012}
# 0.85 {'tp': 115, 'fp': 1, 'fn': 403, 'tn': 99481, 'precision': 0.991, 'recall': 0.222, 'good_users_blocked': 0.0}
```
*Synthetic scores; seed fixed so the numbers repeat. Low thresholds catch most fraud but mostly hit good users.*

**Animation: Confusion matrix of 100,000 orders at three thresholds**
1. Threshold 0.5. Top row is the 518 fraud orders: 463 caught, 55 missed (recall 0.89). Bottom row is the good orders: 2,152 blocked. Precision is 463 / 2,615 = 0.18.
2. Threshold 0.7. Recall falls to 0.58 (299 caught), but blocked good orders fall to 118. Precision is 0.72.
3. Threshold 0.85. Almost no false positives (1), precision 0.99, but recall 0.22: 403 frauds go through.

Which threshold is best? Not the highest precision or the highest recall: the lowest total cost. With L = 73 per missed fraud and G = 22 per blocked good order (lesson 15), cost is $73\,FN + 22\,FP$:

- 0.5: 73 x 55 + 22 x 2,152 = **USD 51,359**
- 0.7: 73 x 219 + 22 x 118 = **USD 18,583**
- 0.85: 73 x 403 + 22 x 1 = **USD 29,441**

The middle threshold wins by a wide margin (these scores are raw, not calibrated: among orders scored above 0.5 only 18% were fraud, so lesson 16's 0.23 rule, which needs calibrated probabilities, does not apply; calibrate first, or pick the threshold by total cost as here). Track these alongside the classic metrics: **fraud loss rate** (loss as a share of sales), **dispute rate**, **approval rate** for good customers, challenge pass and abandonment rates, and review queue size and time.

**The missing labels.** Two problems make even these numbers hard to get.

**Delay.** The fraud label is usually a chargeback, which arrives weeks or months late (lesson 15). Metrics for last week are not final; report them as "matured" only after the dispute window.

**Selection bias.** You never learn the truth about events you blocked: a blocked order is never shipped, so it can never be charged back. Your measured false positives are therefore guesses, and a model retrained only on allowed events never sees the area it blocks. The standard fix is a small **holdout**: let a tiny random share of events bypass a control and observe what happens. Stripe [says it does this](https://docs.stripe.com/radar/risk-evaluation): for a small subset of payments it modifies the reported risk score so it can measure model performance and keep false positive rate and recall within desirable ranges. The holdout costs a little fraud; it buys the only unbiased estimate you have.

**Predict:** Your new rule blocks 1,000 orders a week. Ops says 'none were charged back, so the rule has perfect precision'. What is wrong with that argument?

*Answer:* Blocked orders are never shipped or captured, so they cannot be charged back: the absence of chargebacks is guaranteed whether they were fraud or not. To estimate precision you need evidence about blocked events themselves: a random holdout that lets a small share through, analyst review of a sample, or customer complaints and retries. Otherwise you are measuring nothing.

> **warn:** "Fraud went down" can mean the control worked, the attackers moved elsewhere, or labels have not arrived yet. Always read loss together with friction (approval rate, insult rate) and with label maturity.

> **key:** Choose thresholds by total cost, not by precision or recall alone. Wait for labels to mature, and keep a small random holdout, because blocked events never tell you whether they were fraud.

**Quiz:** At a threshold your control has precision 0.18 and recall 0.89 on a base rate of 0.5%. What does precision 0.18 mean for customers?
A. 18% of fraud is caught
B. Of the orders you blocked, 82% were from good customers
C. 18% of good customers are blocked
D. The model is wrong 18% of the time

*Answer:* B. Of the orders you blocked, 82% were from good customers. Precision is TP / (TP + FP). At 0.18, only 18% of blocked orders were fraud; the other 82% were honest customers. With rare fraud, even a small false positive rate creates this.

**Quiz:** Why does a fraud team keep a small random holdout that bypasses the model?
A. To save computing costs
B. Because regulators require it
C. Blocked events never get labels, so a random unblocked sample is needed to measure false positives and recall without bias
D. To confuse attackers

*Answer:* C. Blocked events never get labels, so a random unblocked sample is needed to measure false positives and recall without bias. Selection bias: you only observe outcomes for allowed events. A random holdout gives an unbiased view of what the control would have stopped, at a small, known cost. Stripe describes doing this for a small subset of payments.

## Lesson 18: Fake reviews and content abuse

Platforms that show user content (reviews, posts, listings, messages) face abuse of what people *see*. Two big families:

- **Inauthentic content**: fake reviews and ratings, bought followers and likes, coordinated campaigns. The harm is deception: people choose products or believe claims because of fake signals.
- **Harmful content**: spam (OWASP OAT-017 Spamming), scams, harassment, and illegal material. The harm is to the people who see it or are depicted in it.

Both meet the same engineering pattern: detect at upload or after, decide, enforce, allow appeal (lesson 19), and learn from the outcomes.

**Fake reviews are now explicitly illegal in the US.** The FTC's **Rule on the Use of Consumer Reviews and Testimonials** ([16 CFR Part 465, Federal Register](https://www.federalregister.gov/documents/2024/08/22/2024-18519/trade-regulation-rule-on-the-use-of-consumer-reviews-and-testimonials)), effective 21 October 2024, prohibits among other things: creating, selling or buying fake consumer reviews or testimonials; buying reviews conditioned on their sentiment; undisclosed reviews by company insiders; company-controlled "independent" review sites; certain review suppression; and selling or buying fake indicators of social media influence such as bought followers. The FTC noted reports that generative AI makes fake reviews easier to write.

For platforms this means fake-review detection protects users *and* gives evidence for enforcement against sellers and brokers.

**Detection signals for fake reviews:**

- **Text similarity**: templates and lightly edited copies. Compare reviews with **shingles** (overlapping word sequences) and **Jaccard similarity** (shared items divided by all distinct items).
- **Bursts**: many five-star reviews for one product in hours, often right after launch or after a bad review.
- **Lockstep groups**: the same set of reviewers reviewing the same set of products, a dense block in the reviewer by product matrix, like the rings of lesson 10.
- **Reviewer history**: new accounts, no purchases, reviews only for one seller's products.
- **Verified purchase**: a review tied to a real, completed order costs the faker a purchase.

```
def shingles(text, k=3):
    w = text.lower().split()
    return {" ".join(w[i:i + k]) for i in range(len(w) - k + 1)}

def jaccard(a, b):
    return len(a & b) / len(a | b)

reviews = {  # synthetic
    "r1": "great blender works perfectly and the shipping was super fast",
    "r2": "great blender works perfectly and shipping was super fast too",
    "r3": "the lid cracked after two weeks but support replaced it quickly",
}
s = {k: shingles(v) for k, v in reviews.items()}
print("r1~r2", round(jaccard(s["r1"], s["r2"]), 2))
print("r1~r3", round(jaccard(s["r1"], s["r3"]), 2))

# Perceptual hashes (like PDQ's 256 bits; 16 bits here) of three images.
# Similar images give hashes that differ in few bits.
known_bad = 0b1011001110001111
upload_a  = 0b1011001110001101       # a re-encoded copy
upload_b  = 0b0100110001110010       # an unrelated image
for name, h in (("a", upload_a), ("b", upload_b)):
    d = bin(known_bad ^ h).count("1")  # Hamming distance
    print(name, "distance", d, "MATCH" if d <= 2 else "")
# output:
# r1~r2 0.45
# r1~r3 0.0
# a distance 1 MATCH
# b distance 15 
```
*Near-duplicate text by 3-word shingles and Jaccard similarity, and near-duplicate images by Hamming distance between perceptual hashes. All data synthetic; the 16-bit hashes are shortened for display.*

**Animation: Reviewers by products: a lockstep block stands out**
1. Each 1 is a five-star review. Real reviewers (r1, r2, r6) review scattered products at different times.
2. Reviewers r3, r4 and r5 all reviewed the same four products (p3 to p6). A dense block like this is the signature of a review ring.
3. Inside the block: twelve reviews from three accounts over four products. Add timing (same day) and new accounts, and the case for review is strong.

**Known harmful media: hash matching.** For material already identified as illegal, platforms compare uploads against shared hash lists. A cryptographic hash (SHA-256) changes completely if one pixel changes, so these systems use **perceptual hashes**, which give similar hashes for images that look similar, compared by **Hamming distance** (the number of differing bits).

- **PhotoDNA**, developed by Microsoft with Dartmouth College in 2009, hashes images to find copies of known child sexual exploitation images; [Microsoft](https://www.microsoft.com/en-us/photodna) notes the hash cannot recreate the image. Providers report matches to NCMEC (the US National Center for Missing and Exploited Children).
- **PDQ**, open-sourced by Meta in its [ThreatExchange repository](https://github.com/facebook/ThreatExchange/tree/main/pdq), is a 256-bit perceptual hash ([write-up](https://raw.githubusercontent.com/facebook/ThreatExchange/main/hashing/hashing.pdf)) based on a discrete cosine transform; its docs suggest starting with a match threshold of Hamming distance 31 or less.

> **warn:** Never build your own collection of illegal material to test a detector. Work with the hash lists, tools and legal reporting channels that exist for this purpose, and route matches to trained staff under your legal team's procedures.

> **key:** Inauthentic content shows as copies and groups: near-duplicate text, bursts, and lockstep reviewer sets. Known harmful media is matched with perceptual hashes against shared lists, never by collecting it yourself.

**Quiz:** Two images differ in 1 bit of their perceptual hashes; their SHA-256 hashes differ in about half their bits. What does this tell you?
A. The images look almost the same (for example a re-encoded copy); a cryptographic hash is designed to change completely on any change
B. The images are unrelated
C. SHA-256 is broken
D. Perceptual hashes are cryptographic

*Answer:* A. The images look almost the same (for example a re-encoded copy); a cryptographic hash is designed to change completely on any change. Perceptual hashes keep similar inputs close in Hamming distance; cryptographic hashes are designed so any change scrambles the output. That is why matching known media uses perceptual hashes.

**Quiz:** Which of these does the FTC's 2024 consumer review rule prohibit?
A. Showing only verified-purchase reviews
B. Responding publicly to negative reviews
C. Asking all customers for honest reviews
D. Buying positive reviews or paying for reviews conditioned on their sentiment

*Answer:* D. Buying positive reviews or paying for reviews conditioned on their sentiment. The rule bans creating, buying or selling fake reviews and buying reviews conditioned on their sentiment, among other practices. Asking every customer for an honest review, or responding to reviews, is not prohibited.

## Lesson 19: Enforcement, explanations and appeals

Detection decides that something is wrong. **Enforcement** decides what happens to the account, and it is where fraud and abuse systems touch people's livelihoods: a seller's shop, a creator's audience, a user's access to their own photos. Good enforcement is **proportionate** (matched to severity and history), **explained** (the user can see what rule and what facts), **reversible** (mistakes can be undone) and **consistent** (similar cases get similar outcomes).

A common structure is an **enforcement ladder**: warn, then limit features for a time, then suspend, then ban, with severe violations (for example selling stolen cards, or child exploitation) going straight to the top.

```
LADDER = ["warn", "limit features 7d", "suspend 30d", "ban"]

def enforce(account, violation, detected_by, history):
    step = min(len(history), len(LADDER) - 1)
    if violation["severity"] == "severe":
        step = len(LADDER) - 1                  # skip straight to the top
    return {                                     # the statement of reasons
        "account": account,
        "action": LADDER[step],
        "rule": violation["rule"],               # which policy, quoted
        "facts": violation["facts"],             # what was seen, not how
        "detected_by": detected_by,
        "decided_by": "person" if step >= 2 else "automated",
        "appeal": "in-app, reviewed by a different person",
    }

v = {"rule": "Spam 2.1: bulk unsolicited messages", "severity": "normal",
     "facts": "412 identical messages to non-contacts on 3 Nov"}
r = enforce("u42", v, "automated", history=[])
print(r["action"], "|", r["decided_by"], "|", r["facts"])
r = enforce("u42", v, "automated", history=["warn", "limit"])
print(r["action"], "|", r["decided_by"])
# output:
# warn | automated | 412 identical messages to non-contacts on 3 Nov
# suspend 30d | person
```
*A ladder with a record of reasons. Automated decisions are allowed at the low rungs; suspensions and bans get a person before they take effect.*

**The law increasingly requires this.** In the EU, the **Digital Services Act** (DSA) requires hosting services to tell users about content moderation decisions and the reasons behind them, in a **statement of reasons**; online platforms submit these statements to the public [DSA Transparency Database](https://transparency.dsa.ec.europa.eu/), which tracks moderation decisions in almost real time. Users can [appeal](https://digital-strategy.ec.europa.eu/en/policies/digital-services-act) a moderation decision through the platform itself or through an out-of-court dispute settlement body. Platforms with over 45 million monthly users in the EU have extra duties to assess and reduce systemic risks.

Data protection law adds a second layer. Under the EU GDPR **Article 22**, people have extra protection from decisions based **solely on automated processing** that have legal or similarly significant effects on them. The UK replaced its copy of Article 22 with Articles 22A to 22D in the Data (Use and Access) Act 2025, in force from February 2026: such decisions are allowed in more cases, but [only with safeguards](https://www.gov.uk/guidance/data-use-and-access-act-2025-data-protection-and-privacy-changes): telling people about significant decisions, letting them make representations and challenge them, and letting them obtain human intervention.

**Animation: From detection to a fair outcome, and back to the model**
1. A rule or model flags an account, and the ladder picks an action based on severity and history.
2. The user gets a statement of reasons: which policy, what was observed, whether automation was involved, and how to appeal.
3. On appeal, a person who did not make the first decision reviews it with the evidence.
4. Either outcome is a label. A rule whose decisions are often reversed on appeal is a precise measure of false positives in the wild.

**How much to say.** There is a real tension. Users need to know what they did wrong to fix it or contest it, and the law requires reasons. But telling a fraudster "blocked because more than 5 cards on this device in an hour" teaches them to use 4. The usual balance: state the **policy** and the **observed behaviour** ("bulk messages to people who are not your contacts on 3 November"), not the **detector's internals** (thresholds, features, weights).

**Appeals are a measurement tool.** The **overturn rate** per rule or model (share of appealed decisions reversed) is one of the few ground-truth signals you get on false positives, and it covers exactly the cases people cared enough to contest. A rule with a high overturn rate is costing honest users; fix it rather than the appeals queue.

> **key:** Enforce on a proportionate ladder, give a statement of the policy and behaviour (not the detector's thresholds), let a different person review appeals, and treat overturns as labels.

**Quiz:** A user's seller account is banned automatically by a model, with no explanation and no way to reach a person. Which problem is this under EU and UK rules?
A. None, models may decide anything
B. Lack of a statement of reasons and an appeal route (DSA), and a solely automated decision with significant effects without a way to get human intervention (GDPR Article 22; UK Articles 22A to 22D)
C. It breaks PCI DSS
D. Only a problem if the user is in the US

*Answer:* B. Lack of a statement of reasons and an appeal route (DSA), and a solely automated decision with significant effects without a way to get human intervention (GDPR Article 22; UK Articles 22A to 22D). The DSA requires reasons and complaint routes for moderation decisions on platforms; Article 22 protections apply to solely automated decisions with legal or similarly significant effects, which losing a seller account can be.

**Quiz:** Which statement of reasons best balances the user's right to understand with not teaching attackers?
A. 'Your account violated our policies.'
B. 'Blocked: risk score 0.91 > threshold 0.85 from features device_cards_1h=6, ip_type=hosting.'
C. 'Suspended for 30 days under Payments policy 3.2 (use of payment cards that are not yours): 6 different cards were added to your account on 3 Nov and declined. You can appeal here.'
D. No message; silent bans prevent evasion

*Answer:* C. 'Suspended for 30 days under Payments policy 3.2 (use of payment cards that are not yours): 6 different cards were added to your account on 3 Nov and declined. You can appeal here.'. It names the policy and the observed behaviour and gives an appeal route, without exposing the score threshold or feature names an attacker could tune against. The first says nothing useful; the second leaks the detector.

## Lesson 20: Privacy and fairness of risk models

Fraud systems collect a lot about people: devices, locations, behaviour, links between accounts. That creates two duties that are easy to forget under attack pressure.

**Privacy.** Device fingerprinting is tracking. In the EU, the ePrivacy Directive's Article 5(3) governs storing or accessing information on a user's device; the European Data Protection Board (EDPB, the body of EU data protection authorities) [Guidelines 2/2023](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en) on its technical scope recall that the Article 29 Working Party (the EDPB's predecessor) already clarified, in Opinion 9/2014, that fingerprinting falls within that article. Whether consent is needed or an exemption applies (for example, a service the user explicitly requested) is a legal question for your counsel; the engineering duties are clear either way.

**Engineering for privacy in fraud systems:**

- **Minimise**: collect the signals that measurably improve decisions, not everything a browser exposes. Lesson 6's entropy view helps: a few high-entropy attributes often do the job.
- **Separate purpose**: data collected for fraud prevention should not quietly flow into advertising.
- **Limit retention**: keep raw signals for the label window plus investigation time, then aggregate or delete.
- **Pseudonymise carefully**: hashing a phone number or email does not anonymise it (the space is small and can be enumerated, lesson 4); the course *Privacy engineering* covers why.
- **Restrict access**: risk data reveals movements and relationships; log who looks at it.

**Fairness.** A risk model can hurt some groups of honest users far more than others, even with no protected attribute (such as ethnicity or nationality) among its inputs, because other signals act as **proxies** (stand-ins) for it. Network signals are a classic example: users on **CGNAT** mobile networks or in shared places (campuses, libraries) share IP addresses with many strangers, so "many accounts per IP" fires on them. If such users are concentrated in particular countries or income groups, the burden lands there.

Moritz Hardt, Eric Price and Nathan Srebro formalised one fairness criterion in "[Equality of Opportunity in Supervised Learning](https://arxiv.org/abs/1610.02413)" (2016): equal true positive rates across groups (their stricter criterion, **equalized odds**, also asks for equal false positive rates). For fraud friction, the mirror image is usually the one to watch: **equal false positive rates**, meaning honest users in every group face a similar chance of being blocked or challenged.

```
# Synthetic login-challenge outcomes for GOOD users only, split by how they
# connect. A false positive here is a legitimate user who was blocked.
groups = {
    # group: (good users, good users blocked)
    "home broadband":          (50_000, 150),
    "mobile carrier (CGNAT)":  (30_000, 840),
    "shared library/campus":   (5_000, 260),
}
for g, (n, blocked) in groups.items():
    print(f"{g:24} false positive rate {blocked / n:.2%}")
# output:
# home broadband           false positive rate 0.30%
# mobile carrier (CGNAT)   false positive rate 2.80%
# shared library/campus    false positive rate 5.20%
```
*Synthetic false positive rates for honest users, by how they connect. Same model, very different burden.*

**Animation: Honest users blocked, by connection type (synthetic)**
1. One rule, three groups of honest users. Home broadband: 0.30% blocked.
2. Mobile users behind CGNAT: 2.80%, more than nine times higher, because the 'accounts per IP' signal counts their neighbours.
3. Shared campus or library connections: 5.20%. The overall rate (about 1.5%) hides that one group carries most of the friction.
4. An illustrative target after replacing raw IP counts with weighted links (lesson 10) and stepping up instead of blocking: 0.30%, 0.45% and 0.60%.

**What to do:**

- **Measure by group**: false positive, challenge and appeal-overturn rates by country, language, device type, network type and, where lawful and available, by protected group.
- **Fix the signal, not only the threshold**: weight shared identifiers, and avoid features that encode where someone lives or what they can afford unless they truly predict fraud.
- **Prefer step-up to block** where groups are disproportionately hit, and make sure the step-up works for them (an SMS code is no help without a stable phone).
- **Document** each model's purpose, inputs, group metrics and review dates, so the next person can audit it.

> **key:** Collect what measurably helps, keep it only as long as needed, and keep it out of other uses. Then measure who your false positives are: an acceptable average can hide an unacceptable burden on one group.

**Quiz:** A rule's overall false positive rate is 1.5%. By group it is 0.3% for home broadband users and 5.2% for users on shared campus networks. What is the best next step?
A. Nothing, 1.5% is acceptable
B. Find which signal drives the gap (likely shared IP counts), weight or replace it, and consider step-up instead of block for that pattern
C. Block campus networks entirely
D. Raise the threshold for everyone until the average is below 1%

*Answer:* B. Find which signal drives the gap (likely shared IP counts), weight or replace it, and consider step-up instead of block for that pattern. The average hides a group burden. Fixing the proxy signal removes the cause; raising the threshold for everyone costs recall and may leave the gap in place; blocking networks makes it worse.

**Quiz:** Your team proposes storing SHA-256 hashes of users' phone numbers 'so the data is anonymous'. Why is that not enough?
A. Phone numbers come from a small space, so anyone with the hashes can hash every possible number and match them
B. SHA-256 is broken
C. Hashes are larger than phone numbers
D. Hashing is illegal under GDPR

*Answer:* A. Phone numbers come from a small space, so anyone with the hashes can hash every possible number and match them. Lesson 4's arithmetic applies: about 100 million candidates can be hashed quickly, reversing every hash. Hashed identifiers are pseudonymous personal data, not anonymous data.

## Lesson 21: Adaptive adversaries: shadow mode, response and running the programme

Fraud is a game against people who watch your defences and change. The chip shift (lesson 13) moved fraud online; a per-IP limit moves attackers onto proxies; a 4-card rule teaches them to use 3. Every control has a half-life. Three habits keep a programme ahead.

**1. Ship rules carefully: shadow mode first.** A new rule runs in **shadow mode** (it evaluates and logs, but does not act) long enough to measure how often it would fire and how many of those were fraud, once labels mature. Then it goes live, often first on a small share of traffic. This avoids the classic outage of fraud teams: a rule that blocks 10% of good customers on a Friday night.

```
# A new rule runs in shadow mode: it is evaluated and logged, never enforced.
def new_rule(e):
    return e["cards_per_device_1h"] >= 4 and e["amount"] < 5

events = [  # synthetic week; label arrives later (chargeback or not)
    {"cards_per_device_1h": 6, "amount": 1, "label": "fraud"},
    {"cards_per_device_1h": 5, "amount": 2, "label": "fraud"},
    {"cards_per_device_1h": 4, "amount": 3, "label": "good"},   # a family
    {"cards_per_device_1h": 1, "amount": 2, "label": "good"},
    {"cards_per_device_1h": 7, "amount": 40, "label": "fraud"},
    {"cards_per_device_1h": 1, "amount": 60, "label": "good"},
]
fired = [e for e in events if new_rule(e)]
tp = sum(e["label"] == "fraud" for e in fired)
total_fraud = sum(e["label"] == "fraud" for e in events)
print(f"would have fired {len(fired)} times, precision {tp}/{len(fired)},"
      f" recall {tp}/{total_fraud}")
# output:
# would have fired 3 times, precision 2/3, recall 2/3
```
*Shadow-mode evaluation of a new rule against later labels. It would have caught two of three frauds and hit one family sharing a tablet.*

**2. Watch for adaptation.** OWASP recommends that each defence produce volume metrics (detected and mitigated) so you can see failures and new attacks. Typical tells that attackers have adapted: a drop in a rule's hits without a drop in losses, losses moving to another product or payment method, attempts clustering just under a threshold, challenge solve rates rising suddenly. Some teams add **friction that does not reveal itself**: a delayed or randomised response, or a "pending review" status instead of an instant decline, so probing teaches less.

**3. Treat big attacks as incidents.** A credential stuffing wave, a card testing run or a promotion being farmed needs the same discipline as an intrusion: an owner, a channel, a timeline, containment, and a post-incident review.

**Animation: An abuse incident: card testing on a Saturday (synthetic)**
1. Hour 0: a script starts testing cards on the 'save card' endpoint. Hour 1: the decline-rate alert (lesson 14) pages the on-call fraud engineer.
2. Hours 2 to 3: contain. Turn on a server-verified challenge for that endpoint and a per-IP limit on new customers. The attack falls away by hour 6.
3. Hours 6 to 24: recover. Refund the small payments that succeeded, stop retries on the fraudulent saved cards, tell the payment provider.
4. Hours 24 to 48: review. Why was that endpoint unprotected? Add it to the endpoint inventory, a test that fails if any card endpoint lacks a challenge, and a shadow rule for the pattern.

**Running the programme.** A mature fraud and abuse function usually has:

- **An inventory of abusable flows** (signup, login, recovery, lookups, checkout, card setup, promotions, payouts, reviews, messaging), each with its owner, controls and metrics. Lesson 1's map is the start.
- **A signal platform**: velocity counters, device and network intelligence, the identity graph.
- **A decision layer**: model scores, rules with reason codes, shadow mode, per-flow thresholds set by expected cost.
- **Operations**: review queues, enforcement ladder, appeals, support playbooks.
- **Measurement**: matured loss, friction and group metrics, holdouts, overturn rates.
- **Partners**: payment providers, card networks, other platforms, law enforcement, and regulators when a data breach results.

**Practice, legally.** Use deliberately vulnerable applications and labs, never a real service's checkout, login or signup:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security), free online labs; its business logic and authentication topics cover flawed limits, discounts, workflows and brute-force protection.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately insecure shop you run yourself; for its coupon, review and feedback challenges, write the server-side check and the detection signal that would have stopped each.
- Build the detectors in this course on your own synthetic logs: the success-rate and unknown-user monitor (lesson 3), bucketed velocity (lesson 7), union-find rings (lesson 10) and the cost-based thresholds (lessons 16 and 17).

For reading next: the [OWASP Automated Threats project](https://owasp.org/www-project-automated-threats-to-web-applications/) and Stripe's [card testing guide](https://docs.stripe.com/disputes/prevention/card-testing).

> **key:** Every control has a half-life. Launch in shadow mode, watch for adaptation through volume and loss metrics, run large attacks as incidents, and keep an inventory of every flow an attacker could farm.

**Quiz:** A new rule looks great in a backtest. What is the safest way to launch it?
A. Turn it on for all traffic at once to stop fraud quickly
B. Launch it only on weekends
C. Run it in shadow mode to measure would-be hits against maturing labels, then enable it gradually
D. Announce the rule publicly as a deterrent

*Answer:* C. Run it in shadow mode to measure would-be hits against maturing labels, then enable it gradually. Shadow mode measures false positives on live traffic without harming anyone; a gradual rollout limits damage if the backtest missed something.

**Quiz:** A month after your 4-cards-per-device rule launched, its hits fell 90%, but fraud losses are unchanged and many devices now try exactly 3 cards. What does this indicate?
A. The rule solved the problem
B. Card networks changed their rules
C. A data pipeline bug
D. Attackers adapted to the threshold; losses, not rule hits, measure success

*Answer:* D. Attackers adapted to the threshold; losses, not rule hits, measure success. Clustering just under a threshold with flat losses is classic adaptation. Combine the count with outcomes and amounts, avoid revealing exact thresholds, and track loss as the ground truth.

## Sources

- [OWASP Automated Threats to Web Applications](https://owasp.org/www-project-automated-threats-to-web-applications/)
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- [ICO: 23andMe fined GBP 2.31 million (June 2025)](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2025/06/23andme-fined-for-failing-to-protect-uk-users-genetic-data/)
- [23andMe: Addressing data security concerns](https://blog.23andme.com/articles/addressing-data-security-concerns)
- [Meta: The facts on news reports about Facebook data (April 2021)](https://about.fb.com/news/2021/04/facts-on-news-reports-about-facebook-data/)
- [Data Protection Commission: Facebook data scraping inquiry decision (Nov 2022)](https://www.dataprotection.ie/en/news-media/press-releases/data-protection-commission-announces-decision-in-facebook-data-scraping-inquiry)
- [Ticketmaster: The Eras Tour onsale explained (Nov 2022)](https://business.ticketmaster.com/press-release/taylor-swift-the-eras-tour-onsale-explained/)
- [15 U.S.C. 45c, the BOTS Act (Cornell LII)](https://www.law.cornell.edu/uscode/text/15/45c)
- [Visa: Tap into the power of chip (liability shift, 2014)](https://usa.visa.com/content/dam/VCOM/download/merchants/Tap-Into-Power-Merchant-Chip-8-08-14.pdf)
- [Federal Reserve Payments Study: payments fraud (Oct 2018)](https://www.federalreserve.gov/newsevents/pressreleases/other20181016a.htm)
- [Stripe: Card testing](https://docs.stripe.com/disputes/prevention/card-testing)
- [Stripe: How disputes work](https://docs.stripe.com/disputes/how-disputes-work)
- [Stripe: Strong Customer Authentication guide](https://stripe.com/guides/strong-customer-authentication)
- [Stripe Radar: Risk evaluation](https://docs.stripe.com/radar/risk-evaluation)
- [EMVCo: EMV 3-D Secure](https://www.emvco.com/emv-technologies/3-d-secure/)
- [Eckersley (2010): How Unique Is Your Web Browser?](https://coveryourtracks.eff.org/static/browser-uniqueness.pdf)
- [von Ahn, Blum, Hopper, Langford (2003): CAPTCHA](https://www.cs.cmu.edu/~biglou/captcha_crypt.pdf)
- [Motoyama et al. (2010): CAPTCHA-solving services in an economic context](https://www.usenix.org/legacy/events/sec10/tech/full_papers/Motoyama.pdf)
- [RFC 9576: The Privacy Pass Architecture](https://www.rfc-editor.org/rfc/rfc9576.html)
- [Douceur (2002): The Sybil Attack](https://www.freehaven.net/anonbib/cache/sybil.pdf)
- [Cao et al. (NSDI 2012): SybilRank](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final42_2.pdf)
- [FTC rule on consumer reviews and testimonials (Federal Register, 2024)](https://www.federalregister.gov/documents/2024/08/22/2024-18519/trade-regulation-rule-on-the-use-of-consumer-reviews-and-testimonials)
- [EDPB Guidelines 2/2023 on the technical scope of Art. 5(3) ePrivacy](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en)
- [Hardt, Price, Srebro (2016): Equality of Opportunity in Supervised Learning](https://arxiv.org/abs/1610.02413)
