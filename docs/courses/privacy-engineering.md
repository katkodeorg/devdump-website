# Privacy engineering: re-identification, differential privacy, PETs

Why removing names fails (GIC, AOL, Netflix, Strava), k-anonymity and its limits, differential privacy with worked noise and the 2020 Census, PSI, secure aggregation, LINDDUN and DPIAs.

Security · Core · 18 lessons · about 220 minutes · https://devdump.katkode.com/courses/privacy-engineering

Why it matters: CyBOK Privacy KA, IAPP CIPT, privacy engineer roles at large tech firms; differential privacy has 0 hits in existing courses.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md)

## What you will learn

- Explain why removing names, hashing identifiers and pseudonyms fail, using the GIC, AOL, Netflix and Strava cases
- Measure uniqueness and k-anonymity of a table, and spot homogeneity, skewness and similarity attacks
- Compute Laplace noise for a query from its sensitivity and epsilon, and track a privacy budget
- Review a differential privacy claim for epsilon, delta, unit of privacy and trust model
- Explain how Diffie-Hellman PSI and secure aggregation hide inputs, and what they still reveal
- Threat-model a design with LINDDUN and apply minimisation and purpose limitation in code
- Decide when a DPIA is required and write one that changes the design
- Build erasure and access handling that reaches every copy of a person's data

## Lesson 1: What privacy engineering protects, beyond keeping secrets

Security asks whether someone who should not have the data can get it. Privacy asks a second question: should *anyone*, including the system's own operators, do this with the data at all?

Tiny example: a running app stores every user's GPS route, encrypted, behind strong access control, and is never breached. One day it publishes a map of everyone's runs, or sells "anonymised" routes to a partner. No attacker was involved and no security control failed, yet people can be harmed: a home address, a daily routine or a secret workplace can be read off the routes. Privacy engineering is the discipline that catches this class of problem in design, before launch.

NIST (the National Institute of Standards and Technology, the US standards agency) gave the field a working definition in **NIST IR 8062** (2017): privacy engineering is "a specialty discipline of systems engineering focused on achieving freedom from conditions that can create problems for individuals with unacceptable consequences that arise from the system as it processes PII".

**PII** (personally identifiable information) is information that can be used to distinguish or trace an individual's identity, alone or combined with other linkable information. NIST calls any system operation on PII a **data action** (collect, store, share, publish, delete), and a **problematic data action** is one that can cause problems for people. Privacy risk is then the likelihood of a problematic data action times its impact, the same likelihood times impact structure you used for a security risk register in *Risk, governance and compliance for engineers*.

NIST IR 8062 also names three **privacy engineering objectives**, meant to sit beside confidentiality, integrity and availability:

- **Predictability**: enabling reliable assumptions by individuals, owners and operators about PII and its processing. People are not surprised by what the system does.
- **Manageability**: the capability for granular administration of PII, including alteration, deletion and selective disclosure. You can actually find, correct and delete one person's data.
- **Disassociability**: enabling the processing of PII or events without association to individuals or devices beyond the operational requirements of the system. The system works without knowing who is who where it does not need to.

**Animation: One run record and the data actions on it**
1. Collect and store: the classic security view. Encrypt in transit and at rest, control access. Nothing here is unusual yet.
2. Use for analytics: authorised, secure, but is it what users expected? Predictability is the objective at stake.
3. Publish an aggregate map: no breach, yet routes in empty places point at individuals. Disassociability is at stake.
4. Share with a partner, then a user asks to be deleted. Can you find every copy? Manageability is at stake. Every arrow is a data action to review.

The law draws the same line. The EU GDPR (General Data Protection Regulation, from *Risk, governance and compliance for engineers*) defines **personal data** in Article 4(1) as any information relating to an identified or **identifiable** natural person, and names "location data" and "an online identifier" among the ways someone can be identified. Recital 26 adds the test that matters for engineers: to decide whether a person is identifiable, account for "all the means reasonably likely to be used, such as singling out", by the controller or anyone else, considering cost, time and available technology. Truly **anonymous** information falls outside the GDPR; **pseudonymised** data (identifiers replaced, but re-linkable with extra information) stays inside it, at least for the holder of the key and anyone who could reasonably obtain it.

Three kinds of attribute appear in every lesson that follows:

- **Direct identifiers** name a person on their own: name, email, phone number, account number.
- **Quasi-identifiers** do not identify alone but do in combination, usually because the same attributes also appear in some other dataset: ZIP code, birth date, sex, a set of locations. Latanya Sweeney, the computer scientist whose work starts the next lesson, credits the term to earlier work by Tore Dalenius, a Swedish statistician who studied disclosure control in official statistics.
- **Sensitive attributes** are what a person would not want linked to them: a diagnosis, a search history, a salary.

Most "anonymisation" removes the first kind and forgets the second.

> **warn:** "Encrypted, access-controlled and never breached" is a security result, not a privacy result. A system can meet every confidentiality control and still harm people through what it does by design with the data: publishing, combining, inferring or keeping it.

> **key:** Privacy engineering reviews every data action, not only every attacker. NIST's objectives give the questions: will people be surprised (predictability), can we find and change or delete one person's data (manageability), and does the system know who is who more than it needs to (disassociability)?

**This course.** Lessons 2 to 5 show why removing names fails, through four real cases (Massachusetts hospital data, AOL search logs, the Netflix Prize and the Strava heatmap). Lessons 6 and 7 cover k-anonymity and its successors. Lessons 8 to 11 teach differential privacy from the definition to the 2020 US Census. Lessons 12 to 18 are design work: minimisation, LINDDUN threat modelling, private set intersection, secure aggregation, impact assessments, data subject rights and a full review.

**Quiz:** A fitness app encrypts all routes, has no breaches, and starts using routes to set prices for a partner insurer without telling users. Which NIST privacy engineering objective is most directly violated?
A. Confidentiality, because the data left the app
B. Predictability, because users cannot reliably anticipate this use of their data
C. Availability, because users lose control of their routes
D. Integrity, because the routes were changed

*Answer:* B. Predictability, because users cannot reliably anticipate this use of their data. Nothing was disclosed to an unauthorised party and nothing was altered or made unavailable. The problem is a use people could not anticipate: predictability. Confidentiality is a security objective about unauthorised access, and the insurer use here is authorised by the operator.

**Quiz:** Under GDPR Recital 26, which dataset is still personal data?
A. A published national count of all runners per year
B. Weather records with no link to people
C. A dataset of one person's data that was deleted
D. A table where names were replaced by random user numbers, with the mapping kept in another database

*Answer:* D. A table where names were replaced by random user numbers, with the mapping kept in another database. Pseudonymised data that can be attributed to a person using additional information (the mapping) is still information on an identifiable person. National yearly counts and weather do not relate to an identifiable person.

## Lesson 2: Linking attacks: ZIP code, birth date and sex

Removing names feels like anonymisation. It is not, because a person can be singled out by a combination of ordinary attributes, and someone else may hold a second dataset with the same attributes *and* the names.

Tiny example: a hospital publishes `(ZIP 02138, born 1945-07-31, male, diagnosis X)`. A public voter list contains `(ZIP 02138, born 1945-07-31, male, name Y)`. If only one man in that ZIP code has that birth date, joining the two tables on the three shared columns attaches the diagnosis to the name. That join is a **linking attack** (also called a linkage attack).

**Case: Massachusetts, 1997.** The Group Insurance Commission (GIC) bought health insurance for Massachusetts state employees and collected patient-level data with nearly one hundred attributes per encounter for about 135,000 employees and their families. Believing the data anonymous, GIC gave a copy to researchers and sold one to industry. Latanya Sweeney bought the Cambridge voter registration list for twenty dollars (name, address, ZIP, birth date and sex of every voter) and linked the two on ZIP, birth date and sex.

William Weld, then governor, lived in Cambridge and the governor's records were in the GIC data. According to Sweeney's account, six people on the voter list shared the governor's birth date, only three of them were men, and only one lived in the governor's 5-digit ZIP code.

This was not luck. Using 1990 US Census summary data, Sweeney estimated that 87 percent of the US population (216 million of 248 million) was likely unique on just {5-digit ZIP, sex, date of birth}. A [2019 study](https://www.nature.com/articles/s41467-019-10933-3) by Luc Rocher, Julien Hendrickx and Yves-Alexandre de Montjoye in *Nature Communications* modelled re-identification from incomplete samples and estimated that 99.98 percent of Americans would be correctly re-identified in any dataset using 15 demographic attributes, so releasing only a sample does not save you.

The code below shows the effect on 1,000 synthetic people in four ZIP codes. Each attribute alone is shared by many; the combination is almost always unique.

```
import random
from collections import Counter

random.seed(7)
people = []
for _ in range(1000):                       # 1,000 synthetic residents
    y, m, d = random.randint(1940, 1999), random.randint(1, 12), random.randint(1, 28)
    people.append({"zip": random.choice(["02138", "02139", "02140", "02141"]),
                   "sex": random.choice("FM"),
                   "year": str(y),
                   "dob": f"{y}-{m:02d}-{d:02d}"})

def share_unique(keys):
    combos = Counter(tuple(p[k] for k in keys) for p in people)
    alone = sum(1 for p in people if combos[tuple(p[k] for k in keys)] == 1)
    return alone / len(people)

for keys in (["zip", "sex"], ["zip", "sex", "year"], ["dob"], ["zip", "sex", "dob"]):
    print(f"{'+'.join(keys):14} {share_unique(keys):6.1%} unique")

# Output:
# zip+sex          0.0% unique
# zip+sex+year    12.5% unique
# dob             92.5% unique
# zip+sex+dob     99.2% unique
```
*Synthetic data, seeded so the output is reproducible. 'Unique' means no other row has the same values on those columns.*

**Animation: Share of 1,000 synthetic people who are unique**
1. Four ZIP codes and two sexes make only 8 groups: nobody is alone. This is why each attribute feels harmless.
2. Add birth year: 8 x 60 = 480 possible groups for 1,000 people, and 12.5 percent are already alone.
3. Full birth date alone: about 20,000 possible values for 1,000 people, so 92.5 percent are unique.
4. ZIP, sex and birth date together: 99.2 percent unique. Anyone holding a list with these columns and names can attach a name to almost every row.

**Why combinations identify: counting bits.** An attribute value shared by a fraction $p$ of people carries $\log_2(1/p)$ bits of identifying information (its **surprisal**). Independent attributes add their bits. Sex is about 1 bit, a birth date within a 60-year span about 14 bits, a 5-digit ZIP code many more; together they exceed what is needed to single out one person in a country.

Browser **fingerprinting** is the same arithmetic on the web. Peter Eckersley of the EFF (Electronic Frontier Foundation, a digital rights group) measured 470,161 browsers through the EFF's Panopticlick site in 2010: the fingerprint (fonts, plugins, screen size, the user agent string in which the browser names itself, and so on) carried at least 18.1 bits, so a random browser shared its fingerprint with at best one in 286,777 others, and 83.6 percent were unique. No cookie is needed to link visits.

$$
I(v) = \log_2 \frac{1}{p(v)} \qquad 2^{18.1} \approx 281{,}000
$$
*Surprisal of a value v that a fraction p(v) of people share. Eckersley reports 18.1 bits and 1 in 286,777; the small gap is rounding of the 18.1.*

**Predict:** A data team argues: 'We removed names, emails and phone numbers, and every remaining column is something thousands of people share.' What question should you ask before agreeing the data is anonymous?

*Answer:* Ask about **combinations** and **auxiliary data**: which columns, taken together, are unique, and which of those columns also exist in another dataset that has names (voter lists, social profiles, a data broker, a leaked database). Each column being common says nothing about the combination; lesson 6's k-anonymity measures exactly this.

**Defender's view.** Before any release, list every attribute that could appear in someone else's data (that makes it a quasi-identifier), then measure how many records are unique on those columns, as the code does. Remember the recipient: a researcher, a partner and the public have different auxiliary data. Coarsen (birth year instead of date, 3-digit ZIP), drop, or move to aggregate statistics with the protections of lessons 8 to 11. After the GIC case, NIST SP 800-226 (NIST's 2025 guidelines for evaluating differential privacy, used again in lesson 10) notes, Massachusetts stopped releasing de-identified medical records.

> **warn:** Removing direct identifiers is not anonymisation. The GDPR's test (Recital 26) is whether anyone could identify a person with means reasonably likely to be used, and a twenty-dollar voter list was enough in 1997.

**Quiz:** A dataset contains ZIP code, sex and full birth date but no names. What makes it re-identifiable?
A. The combination is unique for most people and the same columns appear with names in other datasets
B. The three columns are each rare
C. The data was not encrypted
D. The dataset was too small to be anonymous

*Answer:* A. The combination is unique for most people and the same columns appear with names in other datasets. Each column is common on its own. The risk is that the combination is unique (87 percent of the 1990 US population by Sweeney's estimate) and that voter lists or similar records contain the same columns next to names, so a join attaches names.

**Quiz:** One attribute value is shared by 1 in 1,024 people. How many bits of identifying information does it carry?
A. 10 bits
B. 1 bit
C. 1,024 bits
D. It depends on encryption

*Answer:* A. 10 bits. Surprisal is log2(1/p) = log2(1024) = 10 bits. Bits from independent attributes add, which is why a few ordinary attributes together single people out.

## Lesson 3: Pseudonyms and hashes are not anonymity: AOL 2006

A **pseudonym** replaces a name with a stand-in, such as a random user number. It hides *who* but keeps all of one person's records linked together, and the records themselves may say who it is.

Tiny example: user 7 searched for "pizza near 14 Elm Street", their own name, and their dentist's name. No field says "this is Ana", but the content does.

**Case: AOL search logs, August 2006.** AOL, an internet company that, like Google and Yahoo, compiled its users' search queries, released about 20 million web search queries on the internet, three months of searches by about 657,000 Americans, hoping to help academic researchers. Each user was given a number, which *The New York Times* reported "was assigned by the company to protect the searcher's anonymity". AOL removed the data from its site over the weekend and apologised, calling the release unauthorised, but copies continued to circulate online.

On 9 August 2006 *The New York Times* (Michael Barbaro and Tom Zeller Jr.) followed user No. 4417749. Queries included "landscapers in Lilburn, Ga", several people with the last name Arnold, and "homes sold in shadow lake subdivision gwinnett county georgia". It did not take much investigating to reach Thelma Arnold, a 62-year-old widow in Lilburn, Georgia, who told the reporter "Those are my searches."

**Animation: User 4417749: one pseudonym, many clues**
1. The pseudonym hides the name but ties every query by the same person together. That linkage is the point of the dataset, and the risk.
2. A place: the searcher cares about one small town.
3. A surname appears repeatedly among searched names.
4. A neighbourhood narrows it further. Combined, the clues pointed reporters to one person, who confirmed the searches were theirs.

**Hashing is the same mistake in a cryptographic costume.** Teams often replace an email or phone number with its SHA-256 hash and call the result anonymous. But a hash (from *Cryptography for engineers*) is a deterministic public function: anyone can hash every candidate value and compare. Signal, the messaging app, explained in a 2017 post why its old contact discovery (sending truncated SHA-256 hashes of phone numbers) was weak: "the hash of a user identifier can almost always be inverted", because whether it is a phone number, a user name or an email address, the keyspace "of all possible identifiers is too small". The code shows it on one telephone exchange of 10,000 numbers.

```
import hashlib, hmac, secrets

def sha(s):
    return hashlib.sha256(s.encode()).hexdigest()[:16]

# A "de-identified" export: phone numbers replaced by unkeyed hashes
export = {sha("+16175550142"): "clinic visit", sha("+16175559911"): "pharmacy"}

# Anyone can hash every number in the space and compare
guesses = 0
for n in range(10_000):                        # one exchange: +1 617 555 0000-9999
    guesses += 1
    phone = f"+1617555{n:04d}"
    if sha(phone) in export:
        print("recovered", phone, "->", export[sha(phone)])
print("guesses:", guesses)

# Keyed pseudonym: without the key, enumeration is useless
key = secrets.token_bytes(32)                 # kept in a key management service, apart from the data
def pseudonym(s):
    return hmac.new(key, s.encode(), hashlib.sha256).hexdigest()[:16]
print(pseudonym("+16175550142") == sha("+16175550142"))

# Output:
# recovered +16175550142 -> clinic visit
# recovered +16175559911 -> pharmacy
# guesses: 10000
# False
```
*A textbook illustration on made-up numbers: an unkeyed hash of a small space is a lookup table. The keyed HMAC at the end cannot be enumerated without the key.*

**The fix, and its limit.** A keyed **HMAC** (hash-based message authentication code) with a secret key kept apart from the data gives a pseudonym that outsiders cannot enumerate, because computing a candidate's pseudonym needs the key. This is **pseudonymisation** in the GDPR sense (EDPB Guidelines 01/2025 on pseudonymisation are the current reference): whoever holds the key can still re-link, so the result is still personal data, and the content problem (AOL's queries) is untouched.

The stronger fixes are design choices: do not release per-person records at all when the purpose only needs statistics, and release statistics through differential privacy (lessons 8 to 11). AOL also shows that a release cannot be recalled: the *Times* article ran after AOL had taken the file down.

**Defender's view.** Prevent: a release review that asks what each record links together, not only which columns are removed; no unkeyed hashes of emails, phones or IP addresses in exports. Detect: scan exports for joinable identifiers (hash lengths such as 64 hex characters next to user-level rows are a signal). Respond: once published, assume copies exist; notify, and rotate any keys or pseudonyms that the release exposed.

> **warn:** A hash of an identifier is an identifier. Anyone who can guess the input space (all phone numbers, all emails in a leaked list) can reverse it. Use a keyed HMAC for pseudonyms, and remember that pseudonymised data is still personal data.

> **key:** Pseudonyms protect the name, not the person. They link all of one person's records, and those records (queries, routes, purchases) can identify them by content. Ask what a released record says, not only what field was deleted.

**Quiz:** An analytics export replaces each customer's email with SHA-256(email). An attacker has a leaked list of 50 million emails. What can they do?
A. Nothing, SHA-256 is preimage resistant
B. Only learn the email domain
C. Decrypt the hashes with a rainbow table key
D. Hash all 50 million emails and match them to the export, re-identifying every customer on the list

*Answer:* D. Hash all 50 million emails and match them to the export, re-identifying every customer on the list. Preimage resistance protects inputs that are unpredictable. Emails on a leaked list are known candidates, so the attacker hashes each and compares. A keyed HMAC with a secret key prevents this; a hash does not.

**Quiz:** AOL replaced usernames with random numbers. Why did that not protect Thelma Arnold?
A. The pseudonym linked all of one person's queries, and the queries themselves pointed to a town, a surname and a neighbourhood
B. The random numbers were guessable
C. The data was not encrypted at rest
D. AOL included IP addresses

*Answer:* A. The pseudonym linked all of one person's queries, and the queries themselves pointed to a town, a surname and a neighbourhood. The number did its job of hiding the username. But it grouped hundreds of queries from one person, and their content (place, surname, neighbourhood) identified them. Content can be a quasi-identifier.

## Lesson 4: Sparse data: how a few ratings re-identified Netflix users

Lesson 2's attack joined on columns that both datasets share. Behavioural data (ratings, purchases, places visited) has thousands of possible columns, and each person fills only a few. That makes every record a nearly unique pattern, even with no demographic fields at all.

Tiny example: among a million shoppers, many bought milk, few bought one obscure poetry book, and almost nobody bought that book *and* a particular camping stove in the same month. Knowing two rare purchases can point to one record.

**Case: the Netflix Prize.** On 2 October 2006 Netflix, then a DVD rental service, announced a 1-million-dollar prize for improving its recommendations and released 100,480,507 ratings by 480,189 subscribers made between December 1999 and December 2005, with names removed and only movie, rating and date left. Its FAQ said: "No, all customer identifying information has been removed; all that remains are ratings and dates."

Arvind Narayanan and Vitaly Shmatikov, computer scientists at the University of Texas at Austin, showed otherwise. With 8 movie ratings, of which 2 may be completely wrong, and dates known only within 14 days, 99 percent of records could be uniquely identified; for 68 percent, two ratings and dates within 3 days were enough. Matching a few dozen public IMDb (Internet Movie Database) users' reviews, they found two users' Netflix records with very strong matches, and from one full viewing history could infer strong guesses about political and religious views.

**How the matching works.** The attacker has **auxiliary information** (aux): a few (movie, rating, date) facts about the target, possibly noisy. Every released record gets a score, and rare movies count for more, because matching on an obscure film says far more than matching on a blockbuster. The paper's weight for movie $i$ is $1/\log|\text{supp}(i)|$, where $|\text{supp}(i)|$ is how many subscribers rated it. A match is declared only if the best score **stands out**: the gap between the best and second-best score, divided by the standard deviation of all scores, the **eccentricity**, must reach a threshold $\phi$ (1.5 in the paper).

$$
\text{Score}(aux, r) = \sum_{i \in aux} \frac{1}{\log |\text{supp}(i)|}\left(e^{-|\rho_i - \rho'_i|/\rho_0} + e^{-|d_i - d'_i|/d_0}\right), \quad \frac{\max - \max_2}{\sigma} \ge \phi
$$
*rho is a rating and d a date, from aux and from candidate record r. The paper used rho_0 = 1.5 stars, d_0 = 30 days and phi = 1.5.*

```
import math, statistics

# How many subscribers rated each film (popular films say little about you)
support = {"Blockbuster": 200_000, "Hit": 90_000, "Cult": 900, "Obscure": 40}
wt = {m: 1 / math.log(n) for m, n in support.items()}

# Anonymised records: film -> (stars, day number)
records = {
    "r1": {"Blockbuster": (5, 10), "Hit": (4, 40)},
    "r2": {"Blockbuster": (5, 12), "Cult": (2, 95), "Obscure": (4, 130)},
    "r3": {"Blockbuster": (4, 11), "Hit": (4, 41), "Cult": (3, 300)},
    "r4": {"Hit": (5, 200), "Obscure": (1, 20)},
}
# What the attacker knows from public reviews: approximate stars and dates
aux = {"Blockbuster": (5, 20), "Cult": (2, 100), "Obscure": (4, 120)}

def score(rec):
    s = 0.0
    for film, (stars, day) in aux.items():
        if film in rec:
            s2, d2 = rec[film]
            s += wt[film] * (math.exp(-abs(stars - s2) / 1.5) + math.exp(-abs(day - d2) / 30))
    return s

scores = {r: round(score(rec), 3) for r, rec in records.items()}
print(scores)
top, second = sorted(scores.values(), reverse=True)[:2]
ecc = (top - second) / statistics.pstdev(scores.values())
print("eccentricity", round(ecc, 2), "-> match" if ecc >= 1.5 else "-> no match")

# Output:
# {'r1': 0.141, 'r2': 0.881, 'r3': 0.178, 'r4': 0.046}
# eccentricity 2.12 -> match
```
*A toy version of the paper's scoring on four records. Population standard deviation is used for sigma; the weights, scales and threshold follow the paper.*

**Predict:** Re-run the toy with the attacker knowing only the blockbuster rating. Will the algorithm name a record?

*Answer:* No. The scores become 0.141, 0.145, 0.103 and 0.0, and the eccentricity is 0.07, far below 1.5. Popular items carry almost no identifying weight; it is the **rare** items in a person's history that identify them. In a sparse dataset almost everyone has some rare items.

**Animation: Scores of four anonymised records against the attacker's knowledge**
1. Attacker knows only one fact: the target rated a blockbuster 5 stars around day 20. Scores 0.141, 0.145, 0.103, 0: nothing stands out (eccentricity 0.07), so no match is declared.
2. Add a cult film and an obscure film. Their weights (0.147 and 0.271) dwarf the blockbuster's 0.082, and only r2 matches them. r2 scores 0.881.
3. Eccentricity (0.881 minus 0.178, divided by the spread) is 2.12, above 1.5: r2 is declared the target, and every other rating in r2 is now attributed to that person.

**Why the usual fixes fail here.** The paper notes that k-anonymity (lesson 6) "completely fails on high-dimensional datasets": to make each record look like k others across thousands of movies you would have to generalise away nearly all the data. Netflix's FAQ argument that only a sample was released and that it was perturbed did not help either; the paper reports the ratings appear not to have been perturbed significantly, and its algorithm can tell when the target is not in the sample.

**Defender's view.** Treat behavioural histories as identifying by default. Before releasing them, ask whether the purpose (training a recommender) could be met without releasing records at all: a hosted evaluation server that runs contestants' code, aggregates with differential privacy, or synthetic data whose privacy is measured, not assumed.

> **key:** In sparse, high-dimensional data, every person is an outlier. A handful of rare facts, even noisy ones, is enough to find a record, and then the whole record is exposed.

**Quiz:** Why does the Netflix attack weight each movie by 1 / log(number of people who rated it)?
A. To normalise ratings between 1 and 5
B. Because matching on a rarely rated movie is much stronger evidence of identity than matching on a popular one
C. To make the algorithm faster
D. Because popular movies have more rating errors

*Answer:* B. Because matching on a rarely rated movie is much stronger evidence of identity than matching on a popular one. A match on a film rated by 40 people narrows the candidates far more than a match on one rated by 200,000. The weight turns that intuition into a score; rare items dominate.

**Quiz:** The best-scoring record has score 0.50, the second best 0.48, and the scores' standard deviation is 0.10. With phi = 1.5, what does the algorithm conclude?
A. Match, since 0.50 is the highest
B. Match, since the gap is positive
C. The data is k-anonymous
D. No match: eccentricity is 0.2, so the best record does not stand out

*Answer:* D. No match: eccentricity is 0.2, so the best record does not stand out. (0.50 - 0.48) / 0.10 = 0.2, far below 1.5. The eccentricity test protects the attacker from false matches; it declares a match only when one record clearly stands out.

## Lesson 5: Location traces and aggregate maps: Strava 2018

Location is the most identifying data most apps collect. Where you sleep, work and run is a short list that few others share, and it is easy to observe from the outside.

Tiny example: two points, "most nights near this house" and "most weekdays near this office", usually identify one person in a city. Add a third (the gym at 6 am) and there is rarely any doubt.

**How few points it takes.** Yves-Alexandre de Montjoye and colleagues studied fifteen months of mobile phone location data for one and a half million people (*Unique in the Crowd*, Scientific Reports, 2013). With location known hourly at the resolution of the carrier's antennas, **four spatio-temporal points** were enough to uniquely identify 95 percent of individuals. Coarsening the data helped only slowly: uniqueness decayed approximately as the 1/10 power of the resolution.

That is why a GPS trace is personal data under the GDPR (Article 4(1) names "location data") even with every name removed.

**Case: the Strava global heatmap.** Strava, a fitness tracking app, released an updated global heatmap in November 2017 drawn from 1 billion activities uploaded through September 2017, more than 3 trillion GPS points according to the company. In late January 2018 Nathan Ruser, an analyst with the Institute for United Conflict Analysts, noticed that "US Bases are clearly identifiable and mappable" (*The Guardian*, 28 January 2018). In places such as Afghanistan, Djibouti and Syria, Strava's users appeared to be almost exclusively foreign military personnel, so their exercise loops traced the bases and routes in otherwise dark regions.

Strava suggested military users opt out of the heatmap. In August 2018 Deputy Defense Secretary Patrick Shanahan issued a memo prohibiting US Department of Defense personnel from using geolocation features in operational areas unless commanders grant an exception, citing exposure of "personal information, locations, routines, and numbers of DoD personnel" (NPR).

**Animation: Distinct users per 1 km cell (simplified map)**
1. A city (top left) lights up with thousands of users per cell. There, the aggregate genuinely hides individuals: removing any one person changes nothing visible.
2. In the desert, one cell holds 25 users running the same laps. On the map it is faint next to the city, but its existence is the secret: someone exercises here every day.
3. A threshold of 10 distinct users per cell removes the lone hiker (bottom left) but keeps the base: 25 is above 10. Thresholds protect single people, not small groups.
4. Only removing sparse regions or requiring opt-in changes what the map reveals about small groups; bounded contributions with calibrated noise (lesson 10) protect each person, not the group.

```
from collections import defaultdict

# (user, grid cell) pairs from uploaded runs; cells are 1 km squares
runs = [(f"city{u}", ("C", u % 5)) for u in range(5000)]       # a city: 5 busy cells
runs += [(f"base{u}", ("D", 0)) for u in range(25)]             # 25 people jog laps in a desert
runs += [("hiker1", ("D", 7))]                                  # one hiker elsewhere

users_per_cell = defaultdict(set)
for user, cell in runs:
    users_per_cell[cell].add(user)

K = 10                                                          # publish a cell only if >= K distinct users
published = {cell: len(u) for cell, u in users_per_cell.items() if len(u) >= K}
for cell, n in sorted(published.items()):
    print(cell, n)

# Output:
# ('C', 0) 1000
# ('C', 1) 1000
# ('C', 2) 1000
# ('C', 3) 1000
# ('C', 4) 1000
# ('D', 0) 25
```
*A minimum-users threshold, a common first defence. It drops the single hiker but publishes the 25 people at the base.*

**Why aggregates leak.** An aggregate hides individuals only when each output depends on many people *and* the existence of the group is not itself sensitive. A heatmap cell in a city mixes thousands; a cell in a desert is a small, specific group. The release protected names but disclosed a **group's** location and routine, which LINDDUN (lesson 13) classes as linking: learning about a group by associating data.

**Defences, in order of strength.** Private by default: GDPR Article 25(2) requires that by default personal data are not made accessible without the individual's intervention to an indefinite number of people, which argues for opt-in rather than opt-out for a public map. Exclude or blur sparse regions and the areas around homes; these two steps are what hide a group. Bound how much any one person contributes (one visit per cell per day, say) and add differential privacy noise (lesson 10): that hides one person, such as a lone runner's home loop. It does not hide a group: differential privacy protects 25 people at a base only at 25 times epsilon (lesson 8), so the base still shows. And put any public aggregate of location data through an impact assessment (lesson 16) that asks "what does this reveal in the emptiest places?"

**Defender's view.** Prevent: review aggregate releases at their sparsest points, not their busiest. Detect: before and after publishing, search your own output for isolated clusters, regular shapes and activity in low-population areas, as Ruser did. Respond: you cannot unpublish screenshots, so remove the layer quickly, publish what changed, and let affected groups (here, militaries) issue their own guidance, as the Pentagon memo did.

> **warn:** "It's only aggregate data" fails when the crowd is small. A count of 25 is not one person, but it is 25 identifiable people at a place they did not mean to reveal.

**Quiz:** A team adds a rule: publish a heatmap cell only if at least 10 distinct users were there. Why does this not fix the Strava problem?
A. Ten is too high and hides useful data
B. Thresholds only work on encrypted data
C. GPS is too imprecise for thresholds to matter
D. A small group's presence in an otherwise empty place is itself the secret, and groups larger than the threshold still appear

*Answer:* D. A small group's presence in an otherwise empty place is itself the secret, and groups larger than the threshold still appear. The threshold stops single-person cells, but a base with 25 joggers passes it. The harm is disclosure of a group's location and routine, which needs opt-in or exclusion of sparse and sensitive areas; noise protects individuals, not the group.

**Quiz:** de Montjoye and colleagues found that four hourly, antenna-level points identify 95 percent of people. What does coarsening the location resolution do?
A. Makes traces anonymous after one step
B. Reduces uniqueness only slowly, roughly as the 1/10 power of the resolution
C. Increases uniqueness
D. Has no effect

*Answer:* B. Reduces uniqueness only slowly, roughly as the 1/10 power of the resolution. The paper reports uniqueness decaying approximately as the 1/10 power of resolution: coarser data helps, but not enough on its own. That is why location needs stronger tools than rounding.

## Lesson 6: k-anonymity: generalise and suppress until you hide in a crowd

If the problem is that a combination of quasi-identifiers is unique, one answer is to blur those columns until it is not. **k-anonymity** makes that precise. Latanya Sweeney's 2002 paper defines it: a release provides k-anonymity if the information for each person "cannot be distinguished from at least k-1 individuals whose information also appears in the release". The name is just the parameter: everyone hides in a group of at least k.

Tiny example: two rows `(13053, 28, Flu)` and `(13068, 29, Heart)` are each unique on ZIP and age. Written as `(130**, under 30)` they become identical on those columns, a group of 2.

Three terms:

- An **equivalence class** is a set of records with identical quasi-identifier values after blurring. k is the size of the smallest class.
- **Generalisation** replaces a value with a less specific one: ZIP `13053` to `130**`, age 28 to the band `<30`, a date to a year.
- **Suppression** removes a value or a whole record, typically an outlier that would need too much generalisation (the only 97-year-old in a region).

The sensitive attribute (here, the condition) is left unchanged, since that is what researchers need.

**Animation: Generalising an 8-row table to 4-anonymity**
1. Raw: every (ZIP, age) pair is unique, so k = 1. A neighbour who knows your ZIP and age finds your row and your condition.
2. Generalise ZIP to its first three digits. Two ZIP groups appear, but ages still differ inside each group.
3. Generalise age to bands. Now there are two equivalence classes of four identical rows each: k = 4.
4. The conditions are untouched. Anyone who places a person in the second class knows only that they have one of Cancer, Heart, Flu, Cancer. Lesson 7 shows when that is still too much.

```
from collections import Counter

rows = [  # zip, age, condition
    ("13053", 28, "Flu"),    ("13068", 29, "Heart"), ("13068", 21, "Flu"),
    ("13053", 23, "Asthma"), ("14853", 50, "Cancer"), ("14853", 55, "Heart"),
    ("14850", 47, "Flu"),    ("14850", 49, "Cancer"),
]

def k_of(table):
    groups = Counter(qi for qi, _ in table)        # size of each equivalence class
    return min(groups.values()), groups

raw = [((z, a), c) for z, a, c in rows]
print("raw k =", k_of(raw)[0])

def generalise(z, a):
    band = "<30" if a < 30 else "30-39" if a < 40 else ">=40"
    return (z[:3] + "**", band)

gen = [(generalise(z, a), c) for z, a, c in rows]
k, groups = k_of(gen)
print("generalised k =", k)
for qi, n in groups.items():
    print(qi, n, [c for q, c in gen if q == qi])

# Output:
# raw k = 1
# generalised k = 4
# ('130**', '<30') 4 ['Flu', 'Heart', 'Flu', 'Asthma']
# ('148**', '>=40') 4 ['Cancer', 'Heart', 'Flu', 'Cancer']
```
*Computing k as the size of the smallest equivalence class, before and after generalisation.*

**Choosing what to blur is the hard part.** k-anonymity only protects the columns you declare as quasi-identifiers; Sweeney's definition assumes the data holder can identify them. Every generalisation step loses detail researchers wanted (age bands hide age effects, 3-digit ZIPs merge towns), so tools search for the least generalisation that reaches the target k. Choosing k is a policy decision, usually written into a data sharing agreement.

Sweeney's paper also warns that releases which are each k-anonymous can still be attacked:

- **Unsorted matching**: if released rows keep the original row order, two differently generalised releases can be lined up row by row.
- **Complementary release**: a later release generalised differently from the same data can be joined to the first and undo the blurring.
- **Temporal attack**: data changes over time, and releases of different versions can be combined.

**Predict:** A hospital publishes a 5-anonymous table in January (ages as 10-year bands, full ZIP) and a different 5-anonymous table from the same patients in March (exact ages, 3-digit ZIP). Is the combination still 5-anonymous?

*Answer:* Not necessarily. This is Sweeney's **complementary release** attack: joining the two releases can recover exact age *and* full ZIP for some patients, undoing both generalisations. Each release must be checked against everything already published, which is why later lessons prefer guarantees that compose by design.

> **warn:** k-anonymity is a property of one table against one declared set of quasi-identifiers. It says nothing about columns you forgot, other releases, or what the sensitive values in a class reveal.

> **key:** k-anonymity: every combination of quasi-identifier values appears at least k times, achieved by generalising and suppressing. Its strength depends entirely on choosing the right quasi-identifiers and on every other release made from the same data.

**Quiz:** A table's equivalence classes have sizes 7, 5, 12 and 3. What k-anonymity does it satisfy?
A. k = 27, the total
B. k = 7, the first class
C. k = 3, the smallest class
D. k = 12, the largest class

*Answer:* C. k = 3, the smallest class. k is the guarantee for the worst-placed person, so it is the size of the smallest equivalence class: 3.

**Quiz:** Which change raises k without changing the sensitive column?
A. Encrypting the condition column
B. Adding a random row ID
C. Replacing exact birth dates with birth years
D. Sorting rows by ZIP code

*Answer:* C. Replacing exact birth dates with birth years. Generalising a quasi-identifier merges records into larger equivalence classes. Encryption does not change the quasi-identifiers; a row ID adds a unique column; sorting by a quasi-identifier can even help the unsorted matching attack.

## Lesson 7: When k-anonymity fails: l-diversity and t-closeness

k-anonymity stops an attacker from finding *your row*. It does not stop them learning *your secret*, because everyone in your equivalence class may share it.

Tiny example: you know your neighbour, aged 26, lives in ZIP 47601 and is in a 3-anonymous hospital release. Their class `476**, 2*` has three rows, and all three say Heart. You never found their row, and you do not need to.

Ashwin Machanavajjhala, Daniel Kifer, Johannes Gehrke and Muthuramakrishnan Venkitasubramaniam (Cornell University) named two attacks in *l-Diversity: Privacy Beyond k-Anonymity* (journal version in ACM TKDD, the Association for Computing Machinery's Transactions on Knowledge Discovery from Data, 2007):

- **Homogeneity attack**: the sensitive values in a class have too little diversity, as in the tiny example.
- **Background knowledge attack**: the attacker knows something that rules out values. Their example: a person's ethnic background makes one condition in the class very unlikely, leaving only one plausible value.

Their fix, **l-diversity**, requires that the sensitive values in every class are "well-represented" by at least l values (the name is the parameter, like k). The simplest version, *distinct* l-diversity, counts distinct values; stronger versions use entropy.

Ninghui Li, Tiancheng Li and Suresh Venkatasubramanian (Purdue University and AT&T Labs) then showed in *t-Closeness* (ICDE 2007, the International Conference on Data Engineering) that l-diversity is not enough either:

- **Skewness attack**: if 1 percent of all patients test positive, a class that is half positive is 2-diverse but raises everyone in it from 1 percent to 50 percent. A class with 49 positive and 1 negative is also 2-diverse, and implies 98 percent.
- **Similarity attack**: values can be distinct but semantically close. If the three conditions in a class are three different stomach diseases, you learn the person has a stomach problem.

**t-closeness** requires that the distribution of the sensitive attribute in each class is within distance t of its distribution in the whole table, so seeing the class teaches little beyond the population statistics. The paper uses the Earth Mover's Distance (the least work needed to turn one distribution into the other by moving probability mass); when every pair of categories is equally far apart, it reduces to the formula below.

$$
D[P, Q] = \frac{1}{2} \sum_{i=1}^{m} |p_i - q_i|
$$
*Equal-distance Earth Mover's Distance between the class distribution P and the whole-table distribution Q over m categories (Li, Li and Venkatasubramanian, 2007).*

```
from collections import Counter

# A 3-anonymous release: (generalised quasi-identifier, condition)
release = [
    ("476**, 2*", "Heart"),  ("476**, 2*", "Heart"),  ("476**, 2*", "Heart"),
    ("4790*, >=40", "Flu"),  ("4790*, >=40", "Heart"), ("4790*, >=40", "Cancer"),
    ("476**, 3*", "Cancer"), ("476**, 3*", "Cancer"), ("476**, 3*", "Flu"),
]
overall = Counter(c for _, c in release)
n = len(release)

for qi in dict.fromkeys(q for q, _ in release):
    cls = [c for q, c in release if q == qi]
    counts = Counter(cls)
    l = len(counts)                                   # distinct l-diversity
    # equal-distance EMD = half the total variation distance
    t = 0.5 * sum(abs(counts[v] / len(cls) - overall[v] / n) for v in overall)
    print(f"{qi:12} k={len(cls)} l={l} t={t:.2f} {dict(counts)}")

# Output:
# 476**, 2*    k=3 l=1 t=0.56 {'Heart': 3}
# 4790*, >=40  k=3 l=3 t=0.11 {'Flu': 1, 'Heart': 1, 'Cancer': 1}
# 476**, 3*    k=3 l=2 t=0.44 {'Cancer': 2, 'Flu': 1}
```
*Measuring k, distinct l and t for each class of a 3-anonymous release.*

**Animation: Condition shares: whole table vs each class**
1. Whole table: 4 of 9 Heart (44 percent), 2 Flu (22 percent), 3 Cancer (33 percent). This is what anyone learns from the population alone.
2. Class 476**, 2*: k = 3 but l = 1, every row is Heart. Homogeneity attack: membership alone reveals the condition. t = 0.56.
3. Class 476**, 3*: l = 2, yet 67 percent Cancer against 33 percent overall. Diverse, but membership still doubles the estimate. t = 0.44.
4. Class 4790*, >=40: one of each, t = 0.11. Close to the table's distribution, so membership teaches little. This is what t-closeness asks of every class.

**The pattern to notice.** Each definition patched the previous attack, and each is a *property of the published table* checked against a model of what the attacker knows. The Netflix paper adds that all of them collapse on high-dimensional data, where no useful generalisation makes records look alike. And none of them says what happens when the same data is released twice, or combined with a dataset you never imagined.

That is the motivation for differential privacy: a guarantee about the *process* that produced the output, which holds whatever auxiliary data the attacker has and adds up predictably over many releases. These syntactic definitions are still used in practice (data sharing agreements, small-cell suppression rules), and knowing their failure modes is part of reviewing such releases.

> **warn:** l-diversity and t-closeness reduce attribute disclosure in one table under one attacker model. They do not compose across releases and they give no guarantee against unanticipated background knowledge.

> **key:** k-anonymity protects against finding a row; l-diversity against learning a value because a class is uniform; t-closeness against a class whose distribution differs from the population. All are properties of a table, not of the process, which is the gap differential privacy fills.

**Quiz:** A class has 10 records: 9 'HIV positive' and 1 'HIV negative'. The whole table is 2 percent positive. Which property does this class satisfy, and why is it still a problem?
A. It fails k-anonymity because k must exceed 10
B. It satisfies t-closeness because both values appear
C. It is safe because no row can be identified
D. It is distinct 2-diverse, but membership raises the estimate from 2 to 90 percent (a skewness attack)

*Answer:* D. It is distinct 2-diverse, but membership raises the estimate from 2 to 90 percent (a skewness attack). Two distinct values make it distinct 2-diverse, but the class distribution (90 percent) is far from the table's (2 percent), so t-closeness fails. Knowing someone is in the class tells you they are very likely positive.

**Quiz:** All three conditions in an equivalence class are different, but all are cancers of the digestive system. Which attack does this enable?
A. Homogeneity
B. Unsorted matching
C. Similarity
D. Complementary release

*Answer:* C. Similarity. The values are distinct (so l-diversity holds) but semantically similar, so the attacker learns the category. Li, Li and Venkatasubramanian call this the similarity attack.

## Lesson 8: Differential privacy: a promise about one person

Lessons 2 to 7 judged a *published table* against attacks someone thought of. Differential privacy (DP) judges the *process* that publishes it, and it makes one promise. Cynthia Dwork and Aaron Roth state it in their textbook *The Algorithmic Foundations of Differential Privacy*: "You will not be affected, adversely or otherwise, by allowing your data to be used in any study or analysis, no matter what other studies, data sets, or information sources, are available."

Tiny example: a survey reports "30.4 percent of respondents said yes". If that number would have come out almost equally likely whether or not you took part, then the number reveals almost nothing about you, whatever else the reader knows.

The definition is due to Cynthia Dwork, Frank McSherry, Kobbi Nissim and Adam Smith (2006); Dwork and Roth credit the term "differential privacy" to Michael Schroeder.

- Two datasets are **neighbours** if they differ in the data of one individual (NIST SP 800-226's wording): your record is in one and not the other, or changed.
- A **mechanism** $M$ is a randomised algorithm: it takes a dataset and returns a noisy answer.
- $\varepsilon$ (the **privacy-loss parameter**) bounds how much any output's probability may change between neighbours. Smaller is more private.

$M$ is $\varepsilon$-differentially private if, for every pair of neighbours $x, y$ and every set of outputs $S$:

$$
\Pr[M(x) \in S] \le e^{\varepsilon} \, \Pr[M(y) \in S] + \delta
$$
*Dwork and Roth, Definition 2.4. With delta = 0 this is pure epsilon-DP. Delta allows a tiny chance, say one in a billion, that the epsilon bound does not hold (lesson 10).*

**Reading $\varepsilon$.** The ratio of probabilities is at most $e^{\varepsilon}$: about 1.105 for $\varepsilon = 0.1$, 2.718 for $\varepsilon = 1$, 148 for $\varepsilon = 5$. An observer who sees the output can multiply their odds that you were in the data by at most that factor, whatever they knew beforehand (the predict at the end of this lesson works one example).

Three properties make DP an engineering tool rather than a one-off check (Dwork and Roth):

- **Post-processing**: anything computed from a DP output, without touching the data again, is still DP with the same $\varepsilon$. Rounding, plotting or training on it costs nothing.
- **Composition**: running mechanisms with $\varepsilon_1, \dots, \varepsilon_k$ on the same data is $(\sum \varepsilon_i)$-DP. Privacy loss adds up, so it can be budgeted.
- **Group privacy**: for a group of k people the bound becomes $k\varepsilon$.

**Animation: How much one person can shift the odds**
1. For one person (k = 1) the bound e^epsilon grows slowly at first: epsilon = 1 allows outputs to be up to 2.7 times likelier with you than without you.
2. Randomized response, below, sits at epsilon = ln 3, ratio exactly 3. Past epsilon of about 3 the ratio is 20 and the promise is weak.
3. Group privacy: for a household of 3 the bound is e^(3 epsilon). Data about families or repeated events needs this in mind (lesson 10's unit of privacy).

**The oldest DP mechanism predates DP by four decades.** Stanley L. Warner, a statistician, proposed *randomized response* in 1965; it lets a survey ask an embarrassing question. Each respondent:

1. Flips a coin. Tails: answer truthfully.
2. Heads: flip a second coin and answer "Yes" for heads, "No" for tails.

Any single "Yes" may be a coin, so each person has **plausible deniability**. Pr[Yes | truth Yes] is 1/2 + 1/4 = 3/4 and Pr[Yes | truth No] is 1/4, a ratio of 3, so the mechanism is $\ln 3$-differentially private (Dwork and Roth, Claim 3.5). The analyst still learns the population rate, because Pr[Yes] = p/2 + 1/4 can be solved for p.

```
import random, math

def randomized_response(truth: bool) -> bool:
    if random.random() < 0.5:          # first coin: tails, answer truthfully
        return truth
    return random.random() < 0.5       # heads: answer with a second coin

random.seed(1)
n, true_rate = 10_000, 0.30
answers = [randomized_response(random.random() < true_rate) for _ in range(n)]
observed = sum(answers) / n
# P(yes) = 0.5 * p + 0.25, so p = 2 * (observed - 0.25)
estimate = 2 * (observed - 0.25)
print(f"observed yes {observed:.3f}, estimated true rate {estimate:.3f}")
print(f"epsilon = ln 3 = {math.log(3):.3f}")

# Output:
# observed yes 0.398, estimated true rate 0.296
# epsilon = ln 3 = 1.099
```
*10,000 simulated respondents with a true rate of 30 percent. The estimate is recovered from noisy answers that individually say almost nothing.*

**Predict:** In that survey the true 'yes' rate is 30 percent. You see that one respondent answered 'Yes'. How likely is it that their true answer is yes?

*Answer:* Bayes' rule (the chance of a cause given what you saw = chance of seeing it given that cause x prior chance of the cause / total chance of seeing it): Pr[truth Yes | answered Yes] = (3/4 x 0.3) / (3/4 x 0.3 + 1/4 x 0.7) = 0.225 / 0.4 = **0.5625**. Before seeing the answer you believed 30 percent; afterwards 56 percent. The odds moved from 0.43 to 1.29, exactly the factor of 3 that $\varepsilon = \ln 3$ allows, and no more.

> **warn:** DP does not promise that nothing can be learned about you. If a study shows smoking causes cancer, a smoker's insurer learns something. DP promises that the result would have been about the same whether or not *your* data was in it.

> **key:** Differential privacy is a property of the mechanism: on any two datasets differing in one person, every output is at most e^epsilon times likelier on one than the other. It survives post-processing and any auxiliary data, and epsilons add up across releases.

**Quiz:** A mechanism is 0.5-DP. You run it three times on the same data and publish all three answers. What guarantee do the three answers together have?
A. 0.5-DP, since each answer is 0.5-DP
B. 0.167-DP, since the noise averages out
C. No guarantee at all
D. 1.5-DP, by composition

*Answer:* D. 1.5-DP, by composition. Basic composition adds the epsilons: 0.5 + 0.5 + 0.5 = 1.5. Averaging the three answers is post-processing of that combined release, so it is also 1.5-DP, not better.

**Quiz:** Why is randomized response ln 3-DP and not 0-DP?
A. Because the coins are not fair
B. Because the analyst can recover p
C. Because a true 'Yes' gives answer 'Yes' with probability 3/4 but a true 'No' gives it with probability 1/4, a ratio of 3
D. Because some people lie

*Answer:* C. Because a true 'Yes' gives answer 'Yes' with probability 3/4 but a true 'No' gives it with probability 1/4, a ratio of 3. The answer still depends on the truth: 3/4 versus 1/4. The worst-case ratio of 3 gives epsilon = ln 3. Recovering the population rate is allowed and is the point of the mechanism.

## Lesson 9: The Laplace mechanism: calibrating noise, worked

Randomized response protects one bit per person. For numeric questions ("how many?", "what total?"), the standard tool adds random noise to the true answer, scaled to how much one person could change it.

Tiny example: "How many patients at this clinic have condition X?" The answer is 42 with Bob's record and 41 without it. Publish exactly, and anyone who also knows the count without Bob (from an earlier report, say) learns Bob's diagnosis: that subtraction is a **differencing attack**. Publish 42 plus noise that often moves the answer by several units, and 41 or 42 become hard to tell apart.

**Sensitivity.** The $\ell_1$-sensitivity $\Delta f$ of a query $f$ ($\ell_1$ because, for answers with several numbers, it adds up the absolute changes of each) is the most its answer can change between neighbouring datasets (Dwork and Roth, Definition 3.1). For a count, one person changes the answer by at most 1, so $\Delta f = 1$. For a sum of salaries, one person could add any amount, so you first **clamp** each value to a range, say 0 to 100,000; then $\Delta f$ = 100,000.

**The Laplace mechanism** (due to Dwork, McSherry, Nissim and Smith) adds noise from the Laplace distribution, a symmetric two-sided exponential distribution, with scale $b = \Delta f / \varepsilon$. It is $\varepsilon$-DP (Dwork and Roth, Theorem 3.6).

$$
M(x) = f(x) + Y, \quad Y \sim \text{Lap}(b), \quad \text{Lap}(y \mid b) = \frac{1}{2b} e^{-|y|/b}, \quad b = \frac{\Delta f}{\varepsilon}
$$
*Noise scale grows with sensitivity and shrinks as epsilon grows. The variance is 2b squared.*

**Worked numbers.** Count query, $\Delta f = 1$, $\varepsilon = 0.5$, so $b = 2$.

- At any output $z$, the density with Bob is $\frac{1}{4}e^{-|z-42|/2}$ and without Bob $\frac{1}{4}e^{-|z-41|/2}$. The two exponents differ by at most $|42 - 41|/2 = 0.5$, so their ratio is at most $e^{0.5} \approx 1.649$: the DP bound, at every point.
- Accuracy: for Laplace noise, $\Pr[|Y| > t] = e^{-t/b}$. Setting this to 0.05 gives $t = b \ln 20 \approx 5.99$. So 95 percent of released counts are within about 6 of the truth.

Six people of error is large for a count of 42 and negligible for a count of 42,000. DP works best on large aggregates.

**Animation: Output densities with and without Bob**
1. epsilon = 0.5, scale 2. The curves almost overlap: whatever count is released, it was nearly as likely without Bob. Their ratio never exceeds 1.649.
2. epsilon = 0.1, scale 10: flatter, wider curves. Stronger privacy, but 95 percent of answers now land within about 30 of the truth.
3. epsilon = 1, scale 1: sharper peaks, more accuracy, and up to a 2.7x likelihood ratio. Choosing epsilon is choosing a point on this tradeoff.

```
import math, random

def laplace(scale: float) -> float:
    # difference of two exponentials with mean `scale` is Laplace(0, scale)
    return random.expovariate(1 / scale) - random.expovariate(1 / scale)

def noisy_count(true_count: int, epsilon: float, sensitivity: float = 1.0) -> float:
    return true_count + laplace(sensitivity / epsilon)

random.seed(8)
with_bob, without_bob = 42, 41      # neighbouring datasets: Bob in or out
eps = 0.5
print("exact difference:", with_bob - without_bob)       # a differencing attack, no noise
a, b = noisy_count(with_bob, eps), noisy_count(without_bob, eps)
print(f"noisy answers: {a:.1f} and {b:.1f}, difference {a - b:.1f}")

scale = 1 / eps
print(f"scale b = {scale}, 95% of noise within +/-{scale * math.log(1 / 0.05):.2f}")
print(f"max density ratio e^eps = {math.exp(eps):.3f}")

# Output:
# exact difference: 1
# noisy answers: 36.0 and 38.8, difference -2.9
# scale b = 2.0, 95% of noise within +/-5.99
# max density ratio e^eps = 1.649
```
*Laplace noise drawn as the difference of two exponentials, a standard identity. Seeded for reproducibility; real systems need a vetted sampler (lesson 10).*

**Reading the run.** Without noise, the two counts differ by exactly 1 and Bob's diagnosis is revealed. With noise, the two released answers (36.0 and 38.8 as printed, 35.96 and 38.83 unrounded) differ by -2.9, which would even suggest the count *rose* when Bob was removed. The attacker can no longer tell.

**But both answers spent budget.** Each query was 0.5-DP, so the pair is 1.0-DP by composition. If the attacker could ask the same question 1,000 times and average, the noise would shrink, but composition says the total $\varepsilon$ would be 500: no protection. A DP system therefore keeps a **privacy budget** per dataset, charges each query its $\varepsilon$, and refuses queries once the budget is spent (or answers repeated questions from a cache, which is free post-processing).

> **warn:** Never let users re-run a noisy query for free. Repeated noisy answers can be averaged; composition counts every one. Cache answers or charge each run to the budget.

> **key:** Laplace mechanism: add noise with scale sensitivity / epsilon. For counts that is 1 / epsilon, and 95 percent of answers fall within about 3 / epsilon of the truth. Every query spends epsilon from a finite budget.

**Quiz:** You must release the average salary of 10,000 employees with epsilon = 1. You clamp salaries to 0 to 200,000 and release the noisy sum (the count is public). What Laplace scale do you use for the sum?
A. 1
B. 20
C. 200,000
D. 10,000

*Answer:* C. 200,000. Sensitivity of a clamped sum is the largest change one person can make: 200,000. Scale = 200,000 / 1. Dividing the noisy sum by 10,000 (post-processing) gives the average with noise of scale 20.

**Quiz:** An analyst asks for the same noisy count 100 times, each at epsilon = 0.1, and averages the answers. What is the privacy cost?
A. 0.1, because it is the same question
B. 10, because composition adds the epsilons
C. 0.001, because averaging reduces noise
D. Zero, because the answers are noisy

*Answer:* B. 10, because composition adds the epsilons. Each independent noisy answer spends 0.1; 100 of them spend 10. Averaging improves accuracy exactly because it removes the protection. Serve repeats from a cache instead.

## Lesson 10: Differential privacy in real systems: units, trust and hazards

The definition says "neighbouring datasets differ in one individual". Real deployments go wrong in the gap between that sentence and the data: what counts as one individual, who holds the raw data, and how the noise is computed.

Tiny example: a coffee chain releases a DP count of pumpkin spice lattes sold in October, treating each *sale* as the unit. A customer who bought 30 lattes changes the count by 30, not 1, so the guarantee for that customer is far weaker than the stated $\varepsilon$. NIST SP 800-226 uses this example.

**The unit of privacy.** NIST SP 800-226 (*Guidelines for Evaluating Differential Privacy Guarantees*, March 2025) calls this choice the **unit of privacy** and lists it with $\varepsilon$ as the most direct measure of a guarantee's strength.

- **Event-level** (row-level) privacy treats neighbours as differing in one event. NIST's privacy hazard: it "protects events, rather than people, and can result in surprisingly weak privacy guarantees".
- **User-level** privacy treats neighbours as differing in everything one person contributed.

The usual way to get user-level privacy is **bounding contributions**: keep at most k events per person (or per person per day). This multiplies the sensitivity by k, so more noise is needed for the same $\varepsilon$, and k should be chosen to keep most of the data.

```
import random
from collections import defaultdict

def laplace(scale):
    return random.expovariate(1 / scale) - random.expovariate(1 / scale)

# Runs logged in one grid cell this month: (user, run_id)
events = [("u1", i) for i in range(60)] + [(f"u{n}", 0) for n in range(2, 12)]

def user_level_count(events, k, epsilon):
    per_user = defaultdict(int)
    kept = 0
    for user, _ in events:
        if per_user[user] < k:             # keep at most k runs per person
            per_user[user] += 1
            kept += 1
    # one person can now change the count by at most k: sensitivity = k
    return kept, kept + laplace(k / epsilon)

random.seed(2)
print("raw runs:", len(events))
kept, noisy = user_level_count(events, k=3, epsilon=1.0)
print(f"after bounding: {kept}, released: {noisy:.1f}")

# Output:
# raw runs: 70
# after bounding: 13, released: 13.5
```
*Bounding contributions: one heavy user logged 60 runs in this cell. After keeping at most 3 runs per person, the count's sensitivity is 3, and the noise scale is 3 / epsilon.*

**Who must be trusted.** NIST SP 800-226 compares deployment models:

- **Central model**: individuals send raw data to a **trusted curator**, who adds noise to answers. Least noise, but the curator must not be hacked or misused.
- **Local model**: each person randomises their own data before sending it, as in randomized response, so the curator is not trusted. Much more noise is needed for the same accuracy.
- **Shuffle model** and **secure computation**: intermediate designs where noise or aggregation is spread over parties so that no single curator sees raw data (lesson 15's secure aggregation is one building block).

A real local-model example: **RAPPOR** (Randomized Aggregatable Privacy-Preserving Ordinal Response), by Úlfar Erlingsson and Vasyl Pihur (Google) and Aleksandra Korolova (University of Southern California) in ACM CCS 2014, applied randomized response to Bloom filters (compact bit arrays representing a set of strings). Chrome used it for opted-in users, about 14 million daily respondents, to learn the distribution of homepage settings, which malware often hijacks.

**Animation: Central vs local model: where the noise is added**
1. Central model: raw values flow to the curator, which adds noise once to each answer. Accurate, but the curator holds everything and must be trusted.
2. If the curator is breached or misused, the DP guarantee is meaningless: NIST's hazard is that trust assumptions must hold in the real world.
3. Local model: each person randomises on their own device. The curator only ever sees noisy reports, so a breach reveals little.
4. The price: noise is added once per person instead of once per answer, so local DP needs many more people for the same accuracy, which is why RAPPOR relied on millions of reports.

**Hazards NIST SP 800-226 lists** that an engineer can check in a design review:

- **Large $\varepsilon$** "may not provide meaningful privacy". NIST sets no threshold (an open research question) but gives loose pointers: 0.1 is generally strong, below 1 reasonable, and above 1 the release's real risk should be evaluated.
- **$\delta$ too large.** With $(\varepsilon, \delta)$-DP a mechanism may release one person's full record and still qualify if $\delta > 1/n$. NIST's advice: set $\delta \le 1/n^2$.
- **Floating-point arithmetic.** Computers cannot represent every real number; when noise is added to a floating-point value, which noisy outputs are possible depends on the true value, so the output can leak it. This was shown by Ilya Mironov in 2012. Do not write your own sampler.
- **Side channels** such as timing, and **trust assumptions** that do not match reality.

Use a maintained library such as OpenDP (an open-source project hosted at Harvard) or Google's open-source differential privacy libraries, which handle sampling and accounting.

> **warn:** "We use differential privacy" is not a guarantee until you know three things: epsilon (and delta), the unit of privacy, and who sees the raw data. A large epsilon at event level with a trusted curator can protect very little.

> **key:** Check every DP claim for its unit of privacy (event or user), its trust model (central, local or in between), its epsilon and delta (delta at most 1 / n squared), and its implementation (a vetted library, not hand-written noise).

**Quiz:** A DP analytics product counts page views per day at epsilon = 1, treating each page view as the unit. One user views a sensitive page 50 times a day. What is the effective protection for that user's daily total?
A. epsilon = 1, as advertised
B. Stronger, because the user is lost in many views
C. Zero risk, because counts are aggregated
D. Much weaker: by group privacy about 50 x epsilon = 50, unless contributions are bounded

*Answer:* D. Much weaker: by group privacy about 50 x epsilon = 50, unless contributions are bounded. Event-level privacy protects one view. Fifty views from one person behave like a group of 50, so the bound becomes about 50 epsilon. Bounding views per user per day restores a user-level guarantee at the cost of more noise.

**Quiz:** Why does the local model need more people than the central model for the same accuracy?
A. Because local devices are slower
B. Because local DP uses a larger epsilon
C. Because every person adds their own noise, so the noise in a total grows with the number of people instead of being added once
D. Because the curator discards local reports

*Answer:* C. Because every person adds their own noise, so the noise in a total grows with the number of people instead of being added once. In the central model noise is added once to the aggregate. In the local model each report is noisy, and those noises accumulate in the total, so only very large populations give useful estimates.

## Lesson 11: Case: the 2020 US Census adopts differential privacy

A national census publishes billions of numbers from one confidential dataset: counts by block, age, sex, race and ethnicity, in table after table. Each table looks harmless. Together they can be a system of equations whose only solution is the confidential records.

Tiny example: one block, three residents. The tables say: 2 females and 1 male, mean female age 24, mean male age 42, median age of everyone 30. The code checks every possible combination of ages.

```
from itertools import combinations_with_replacement as cwr
from statistics import median

# Published tables for one census block (no microdata released):
#   2 females, 1 male; mean female age 24; mean male age 42; median age 30
solutions = []
for f1, f2 in cwr(range(0, 101), 2):          # every possible pair of female ages
    for m in range(0, 101):                    # every possible male age
        if (f1 + f2) / 2 == 24 and m == 42 and median([f1, f2, m]) == 30:
            solutions.append(((f1, "F"), (f2, "F"), (m, "M")))
print(len(solutions), "consistent block(s):", solutions)

# Output:
# 1 consistent block(s): [((18, 'F'), (30, 'F'), (42, 'M'))]
```
*A reconstruction by brute force on made-up tables. Real attacks use integer programming (solvers that search for whole-number values satisfying many equations at once) over many tables, but the principle is the same.*

Exactly one block fits: a female aged 18, a female aged 30 and a male aged 42. No microdata (records about individuals) was published, yet the records came back. Irit Dinur and Kobbi Nissim proved in 2003 that this is general: answering too many queries too accurately (with error well below the square root of the number of people) allows reconstruction of almost the whole database. Dwork and Roth call the consequence the **Fundamental Law of Information Recovery**: "overly accurate answers to too many questions will destroy privacy in a spectacular way."

**The Census Bureau tested its own 2010 data.** In a simulated attack (Abowd and colleagues, posted 2023, published 2025), Bureau researchers reconstructed person records for block, sex, age, race and ethnicity from the published 2010 tables alone. They report that 97 million person records, every resident in 70 percent of all census blocks, were exactly reconstructed with provable certainty, and that, within those perfectly reconstructed blocks, an attacker could correctly infer the race and ethnicity responses of 3.4 million vulnerable population uniques (people whose race and ethnicity differ from the most common one in their block) with 95 percent accuracy.

The result is debated. Krish Muralidhar [argued](https://arxiv.org/abs/2205.03939) (2022, about the Bureau's earlier presentation of the attack) that a practically infinite number of reconstructions fit the tables, so claims based on one reconstruction are suspect. As a reviewer, notice both: reconstruction works on toy blocks for certain, and how far it scales is an empirical question.

**What changed.** The 2010 census and earlier ones protected data mainly by **swapping** (exchanging records between areas). The Bureau's June 2021 press release says recent research confirmed that modern computing had rendered those methods ineffective against reidentification attacks. Its TopDown Algorithm paper adds that swapping's parameters and details cannot be published without compromising the protection.

The 2020 **Disclosure Avoidance System** (DAS) uses the **TopDown Algorithm**. It computes noisy versions of key queries (**measurements**), accounting privacy loss with zero-concentrated DP (a variant of the definition in lesson 8), working down the geographic hierarchy from the nation through states to blocks. It then post-processes the measurements, together with a few **invariants** that the Bureau decided as policy to exclude from the privacy accounting, into one consistent record-level file from which all the tables are produced. The privacy-loss budget is public.

**Animation: From demonstration data to the final privacy-loss budget**
1. October 2019: first 'beta' version of the DAS released so data users can test it on 2010 data.
2. 2020: demonstration data products in May, September and November, each followed by feedback from data users and outside experts.
3. April 2021: demonstration data with a total epsilon of 12.2. Users report accuracy problems for tribal areas and other small geographies.
4. 9 June 2021: the Data Stewardship Executive Policy Committee sets the production budget at epsilon 19.61 for the redistricting data, ahead of delivery to states by 16 August.

**The numbers.** The June 2021 settings for the redistricting data (the PL 94-171 product, named after Public Law 94-171 of 1975, which requires it; states use it to draw voting districts) gave a total privacy-loss budget of $\varepsilon = 19.61$: 17.14 for the persons file and 2.47 for housing units. Each figure is an $(\varepsilon, \delta)$ conversion, at $\delta = 10^{-10}$, of the zero-concentrated DP parameter the Bureau actually budgets with ($\rho = 2.63$ in total). The increase over April's 12.2 was allocated mainly to total population and race-by-ethnicity counts at the block group level and above. By lesson 8's arithmetic $e^{19.61}$ is a very large ratio, so the guarantee for any single statistic is weak in the worst case; the Bureau chose it after years of accuracy feedback, and the value is public, so it can be debated, which swapping never allowed.

**Animation: Privacy-loss budget (epsilon) for 2020 redistricting data**
1. The final budget splits into 17.14 for persons and 2.47 for housing units, summing to 19.61 by composition.
2. Compared with April's 12.2 the final budget is higher, meaning less noise and more accuracy, spent mainly where data users found errors.

> **warn:** A published epsilon is a starting point for review, not a verdict. Ask what the unit of privacy is, how the budget is split across tables and geographies, and what error users can tolerate. The Census case shows that both privacy and accuracy are political as well as technical choices.

> **key:** Many accurate statistics from one dataset can reconstruct it (Dinur and Nissim's result, the Fundamental Law of Information Recovery). The 2020 Census answered with a public, budgeted epsilon instead of secret swapping, trading some accuracy for a guarantee that can be reasoned about.

**Quiz:** Why could the 2010 Census tables leak individual records even though only aggregate tables were published?
A. The tables were sent unencrypted
B. Swapping published the original records
C. The tables included names
D. Many exact, overlapping tables form a system of constraints that only a few (sometimes one) sets of records satisfy

*Answer:* D. Many exact, overlapping tables form a system of constraints that only a few (sometimes one) sets of records satisfy. Each exact table is a constraint. Enough constraints pin down the records, as the three-person block shows. Noise with a budget limits how much the constraints can reveal.

**Quiz:** The persons file used epsilon 17.14 and the housing file 2.47. What is the guarantee for the release as a whole, by basic composition?
A. 17.14, the larger one
B. 19.61, the sum
C. 9.8, the average
D. 2.47, the smaller one

*Answer:* B. 19.61, the sum. Epsilons of mechanisms on the same population add: 17.14 + 2.47 = 19.61, the total budget the Bureau announced.

## Lesson 12: Designing for less: data minimisation and purpose limitation

Every technique so far tries to make data safer to use or publish. The strongest privacy control is earlier: do not collect, keep or pass on what the purpose does not need. Data that does not exist cannot be linked, reconstructed, subpoenaed or breached.

Tiny example: a running app shows each user their own routes and the city where they run. Analytics wants "how many runs per city per week". It does not need routes, so the analytics pipeline should never receive them, not merely be told not to look.

[GDPR Article 5(1)](https://gdpr-info.eu/art-5-gdpr/) makes two of its principles into design requirements:

- **Purpose limitation** (5(1)(b)): personal data must be "collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes".
- **Data minimisation** (5(1)(c)): "adequate, relevant and limited to what is necessary in relation to the purposes for which they are processed".

[Article 25](https://gdpr-info.eu/art-25-gdpr/) turns them into engineering duties. Data protection *by design* (25(1)): implement measures, such as pseudonymisation, that put principles like minimisation into effect, both when designing and during processing. Data protection *by default* (25(2)): by default, process only the data necessary for each specific purpose, which covers the amount collected, the extent of processing, the storage period and accessibility.

**Design patterns that implement them**, cheapest first:

1. **Do not collect.** Ask, field by field, which purpose needs it. A birth year often does the job of a birth date.
2. **Coarsen at the edge.** Reduce precision where data enters: city instead of GPS for analytics, a /24 network prefix instead of a full IP address, an age band instead of an age.
3. **Compute where the data lives.** Send a result ("3 runs this week") instead of the raw data, or aggregate on the device.
4. **Separate identity from content.** Keep the account table apart from activity data, joined by a pseudonym whose key only one service holds.
5. **Bind data to purposes in code.** Tag fields with the purposes they were collected for and enforce the tags at the access layer.
6. **Private by default.** New features start with the least sharing; users opt in.

The time dimension, **storage limitation** (Article 5(1)(e)), is built with retention schedules, deletion jobs and legal holds in the Security course *Data security: classification, DLP, databases and insider risk*.

```
# Vulnerable: the analytics job reads whole user rows "for flexibility"
def weekly_city_report(db):
    rows = db.execute("SELECT * FROM users JOIN runs USING (user_id)").fetchall()
    # every route, email and IP now sits in the analytics environment,
    # its logs and its notebooks, for a report that only needs city counts
    ...
```
*The common failure: purpose is stated in a document, but the code pulls everything. Any new use of those copies is invisible to review.*

```
import ipaddress

# Each field records the purposes it was collected for
SCHEMA = {
    "email":     {"account", "billing"},
    "route_gps": {"show_my_runs"},
    "city":      {"show_my_runs", "product_analytics"},
    "ip_prefix": {"fraud"},
}

class PurposeError(Exception):
    pass

def read(record: dict, fields: list, purpose: str) -> dict:
    for f in fields:
        if purpose not in SCHEMA[f]:
            raise PurposeError(f"{f} was not collected for {purpose}")
    return {f: record[f] for f in fields}

def coarsen_ip(ip: str) -> str:                       # minimise at the point of collection
    return str(ipaddress.ip_network(ip + "/24", strict=False))

user = {"email": "ana@example.org", "route_gps": [(42.37612, -71.11638)],
        "city": "Cambridge", "ip_prefix": coarsen_ip("203.0.113.77")}

print(read(user, ["city"], "product_analytics"))
print(user["ip_prefix"])
try:
    read(user, ["route_gps"], "product_analytics")
except PurposeError as e:
    print("blocked:", e)

# Output:
# {'city': 'Cambridge'}
# 203.0.113.0/24
# blocked: route_gps was not collected for product_analytics
```
*Fixed: fields carry the purposes they were collected for, the access layer refuses other purposes, and the IP address is coarsened before storage.*

**Why the fix works.** The check sits in the one function every pipeline must call, so a new use of a field needs a schema change that a reviewer sees, instead of a quiet query. Coarsening the IP address at collection means the full address never reaches storage, so no later bug or request can expose it.

**Its limit.** A code-level check only binds code that uses it. Back it with database permissions so the analytics role physically cannot read the routes table (least privilege, from *Thinking like an attacker: threat models and security principles*), and with logs of who read what for which declared purpose.

**Animation: Before and after: what reaches analytics**
1. Before: analytics reads accounts and raw routes. Emails and GPS traces are copied into a system whose purpose needs neither.
2. Pattern 5: the access layer refuses route reads for the analytics purpose, and database grants back it up.
3. Pattern 3: the app sends a weekly summary (city, run count) instead. Analytics gets exactly what the report needs and nothing to leak.

> **warn:** "We might need it later" is not a purpose. Data collected without a specified purpose fails GDPR Article 5(1)(b) and becomes an unreviewed liability in every copy.

> **key:** Minimise by architecture: collect less, coarsen at the edge, compute on the device, separate identity from content, enforce purposes in the access layer and in database grants, and default to the least sharing.

**Quiz:** A product team wants to store full birth dates 'to personalise birthday offers', but the offer only needs the month. What does data minimisation imply?
A. Store the full date but encrypt it
B. Store the full date and delete it after one year
C. Store only the birth month, since the purpose does not need more
D. Ask users for consent to store the full date

*Answer:* C. Store only the birth month, since the purpose does not need more. Minimisation means limited to what is necessary for the purpose. The month achieves the purpose; the full date is a strong quasi-identifier with no use here. Encryption or consent do not make unnecessary data necessary.

**Quiz:** Why is a purpose check in application code not enough on its own?
A. Because Python is not secure
B. Because anyone with direct database access, or code that bypasses the access function, is not bound by it
C. Because purposes cannot be expressed in code
D. Because the GDPR forbids code checks

*Answer:* B. Because anyone with direct database access, or code that bypasses the access function, is not bound by it. The check binds callers that use it. Database grants that physically deny the analytics role access, plus access logs, close the bypass.

## Lesson 13: Privacy threat modelling with LINDDUN

You already threat-model with STRIDE over a data flow diagram (*Thinking like an attacker: threat models and security principles*). STRIDE's six categories are violations of security properties, so it misses harms that need no security failure, such as a public map that reveals a routine. **LINDDUN** is the privacy counterpart, created by the DistriNet research group at KU Leuven, Belgium, and published free at linddun.org.

Tiny example: a read receipt in a chat app is a feature in STRIDE terms (it supports non-repudiation). In LINDDUN terms it is a threat: it is evidence that a person opened a message, which they may not be able to deny.

The name is an acronym of its seven threat types, as linddun.org defines them:

- **Linking**: learning more about an individual or a group by associating data items or user actions, even without knowing who they are.
- **Identifying**: learning the identity of an individual, through leaks, deduction or inference.
- **Non-repudiation**: being able to attribute a claim or action to an individual, losing their plausible deniability.
- **Detecting**: deducing someone's involvement by observation; merely knowing that data exists can be enough.
- **Data disclosure**: excessively collecting, storing, processing or sharing personal data.
- **Unawareness and unintervenability**: insufficiently informing, involving or empowering individuals in the processing of their data.
- **Non-compliance**: deviating from security and data management best practices, standards and legislation.

Two letters invert security thinking. **Non-repudiation** is a security *goal* in STRIDE and a privacy *threat* in LINDDUN; LINDDUN's own guidance notes the two need not conflict, because a part of a system that requires non-repudiation for security should not need deniability for the same data. Decide per data flow which one applies: an audit log of administrator actions should be non-repudiable; a whistleblowing channel should not.

**Detecting** needs no content at all. linddun.org lists observing communication flows, application side effects (temporary files) and system responses, such as a service revealing that a record exists. A sign-up form that answers "this email is already registered" on a sensitive service (a clinic, a dating site) tells anyone that a person uses it.

**Animation: LINDDUN over the running app's data flow diagram**
1. The diagram you would draw for STRIDE: an external entity, processes, a store and flows. LINDDUN walks the same elements with privacy threat types.
2. Linking and identifying: traces in the store link all of one runner's activity, and a trace that starts and ends at one house identifies its owner.
3. Detecting: the public map reveals that someone exercises in an empty area at all. Non-repudiation: a timestamped trace is evidence of where a person was.
4. Data disclosure: the followers feed posts full maps by default, including the start point at home. Unawareness: runners may not know their routes feed the public map.
5. Non-compliance: no impact assessment was done for the public map, and deletion does not reach map tiles. Each badge becomes a threat entry with a mitigation.

**From threats to mitigations.** Each threat gets an entry, like a STRIDE finding, with the privacy patterns from lesson 12 and the techniques of lessons 6 to 11 as fixes:

- Linking and identifying in the store: hide the first and last few hundred metres of each trace by default; separate account identity from traces.
- Detecting via the map: opt-in only and exclude sparse areas, which hide a group; bound contributions per person and add DP noise, which protects each runner.
- Data disclosure in the feed: private-by-default activity posts; clear controls.
- Unawareness: a plain explanation at the point of collection, and a switch that actually removes the data from the map.
- Non-compliance: an impact assessment (lesson 16) before launch.

```
# One LINDDUN threat entry, kept in the repository next to the design doc
- id: PRIV-007
  element: heatmap builder (process) and public tiles (flow)
  type: Detecting
  threat: >
    Activity in sparsely used areas reveals that a small group regularly
    exercises there (for example at a military site or a shelter).
  likelihood: high      # tiles are public and easy to inspect
  impact: high          # physical safety of a group
  mitigations:
    - heatmap participation is opt-in (default off)
    - cells need >= 100 distinct users over 90 days, and sparse regions are excluded
    - at most one contribution per person per cell per day, plus DP noise
  owner: maps-team
  status: open
```
*A threat register entry in YAML. The format is illustrative; LINDDUN does not mandate one.*

**Lean or thorough.** linddun.org offers several methods: **LINDDUN GO**, a card deck for a lean, workshop-style session in which each card describes a threat to look for, and more systematic flavours that walk every element of the data flow diagram against threat trees. Teams new to privacy threat modelling usually start with GO cards at design review.

> **warn:** Do not treat LINDDUN as a compliance checklist. Its value is the same as STRIDE's: asking each element and flow "how could this hurt the people in the data?" before the design is fixed.

> **key:** LINDDUN: Linking, Identifying, Non-repudiation, Detecting, Data disclosure, Unawareness and unintervenability, Non-compliance. Apply it to the same data flow diagram as STRIDE; it finds harms that need no attacker and no security failure.

**Quiz:** A mental health app's password reset page says 'No account found for this email' for unknown emails. Which LINDDUN threat type does this most directly create?
A. Data disclosure
B. Non-compliance
C. Unawareness
D. Detecting

*Answer:* D. Detecting. The response reveals whether a person has an account at all, which on a mental health service is sensitive. That is detecting through system responses. A uniform response ('If an account exists, we sent an email') removes it.

**Quiz:** Why is non-repudiation a threat in LINDDUN when it is a security goal in STRIDE?
A. LINDDUN disagrees with STRIDE about logging
B. Because for users, undeniable evidence of what they did or said can harm them, for example read receipts or signed records of a vote
C. Because non-repudiation requires encryption
D. Because GDPR forbids audit logs

*Answer:* B. Because for users, undeniable evidence of what they did or said can harm them, for example read receipts or signed records of a vote. Evidence that protects a system (an admin audit log) can harm an individual where deniability matters. The designer decides per flow which property applies.

## Lesson 14: Private set intersection: comparing lists without sharing them

Many features need the overlap of two sets held by different parties. Which of my contacts use this app? Is my password in a breach corpus? Which of our customers are also on a partner's list? The naive way sends one whole list to the other side. **Private set intersection** (PSI) protocols let two parties learn the common items, and nothing more about each other's sets. PSI is one of the **privacy-enhancing technologies** (PETs): techniques that let data be used for a purpose while revealing less of it. Lesson 15 covers another.

Tiny example: Ana's phone has 300 contacts; the messaging server has millions of registered numbers. Ana should learn which of those 300 are registered; the server should not learn Ana's address book.

**Why hashing is not enough.** Signal's 2017 post on contact discovery describes its older design: the app sent truncated SHA-256 hashes of every phone number in the address book, and the server returned the matches. As lesson 3 showed, phone numbers are a small space, so the server (or anyone who breaks into it) can invert the hashes. Signal's answer at the time was not a PSI protocol but an **enclave**: contact discovery runs inside Intel SGX (Software Guard Extensions), isolated hardware memory, and clients use **remote attestation** to verify that the enclave runs the published code before sending their contacts. The post lists private set intersection among the options that did not work for Signal. Both approaches move trust off the operator; they differ in what you must trust instead.

**PSI from Diffie-Hellman.** Recall from *Cryptography for engineers* that exponentiation modulo a prime commutes: $(g^a)^b = (g^b)^a$. Replace $g$ with the hash of an item, and each party's secret exponent becomes a **blinding** key:

1. Ana sends $H(x)^a$ for each of Ana's items. The server cannot undo $a$.
2. The server returns each value raised to $b$, giving $H(x)^{ab}$, in the same order, and sends its own items as $H(y)^b$.
3. Ana raises the server's values to $a$, giving $H(y)^{ba}$. Equal items give equal values, so Ana sees which positions match.

**Animation: Diffie-Hellman PSI between a phone and a server**
1. Ana blinds each contact with a secret exponent a. To the server these are random-looking numbers.
2. The server adds its own blinding b and returns the values in the same order. It still learns nothing about which numbers they are.
3. The server sends its registered users blinded with b. Without b, Ana cannot read the server's list.
4. Ana raises those to a and compares with the doubly blinded list: matches are the intersection. Each side learns the other's set size, and Ana learns the overlap.

```
import hashlib, secrets

P = 2**127 - 1                       # a prime; real systems use elliptic curves

def h(item: str) -> int:             # hash an item to a number mod P
    return int.from_bytes(hashlib.sha256(item.encode()).digest(), "big") % P

ana_contacts = ["+15550001", "+15550002", "+15550003"]
server_users   = ["+15550002", "+15550003", "+15550009", "+15550010"]

a = secrets.randbelow(P - 2) + 1     # Ana's secret exponent
b = secrets.randbelow(P - 2) + 1     # server's secret exponent

# 1. Ana blinds each item: H(x)^a
msg1 = [pow(h(x), a, P) for x in ana_contacts]
# 2. Server raises them to b (same order) and sends its own items blinded: H(y)^b
msg2 = [pow(v, b, P) for v in msg1]
msg3 = {pow(h(y), b, P) for y in server_users}
# 3. Ana raises the server's values to a: (H(y)^b)^a == (H(x)^a)^b when x == y
server_double = {pow(v, a, P) for v in msg3}
found = [x for x, v in zip(ana_contacts, msg2) if v in server_double]
print("in both sets:", found)

# Output:
# in both sets: ['+15550002', '+15550003']
```
*Simplified: a Mersenne prime group and a plain hash for readability. Real deployments use elliptic curve groups and hash-to-curve functions.*

**What it hides and what it does not.** Each side learns the size of the other's set; Ana learns the intersection. A dishonest client could put a guess ("is my ex registered?") into its set, so deployments cap set sizes and rate-limit queries. And when the server's set is huge, sending all of $H(y)^b$ is impractical, so real systems combine PSI with bucketing.

**Case: Google's Password Checkup.** Kurt Thomas and colleagues at Google and Stanford (the USENIX Security Symposium, 2019) built a breach alerting protocol over more than 4 billion breached usernames and passwords. The client hashes the credential with Argon2 (a deliberately slow password hash), sends a short hash prefix that places it in a large **anonymity set** (a k-anonymity bucket), and the two sides compare blinded values using the commutative property of elliptic curve Diffie-Hellman, a PSI. In their Chrome extension study, from nearly 670,000 users and 21 million logins, 1.5 percent of logins used breached credentials, and 26 percent of warnings led users to change to a new password.

> **warn:** PSI reveals set sizes and the intersection, and it cannot stop a party from choosing what goes into its own set. Cap sizes, rate-limit, and log query volumes per client to detect enumeration.

> **key:** Diffie-Hellman PSI works because blinded exponentiation commutes: H(x)^(ab) = H(x)^(ba). Each side blinds with a secret it never reveals, so only matching items line up. Hashing alone is not PSI, because hashes of small identifier spaces can be inverted.

**Quiz:** In the DH-PSI protocol, why can the server not learn Ana's contacts from H(x)^a?
A. Because H(x)^a is encrypted with TLS
B. Because the server deletes the values
C. Because SHA-256 cannot be inverted
D. Because it can hash any guessed number, but comparing H(guess) with H(x)^a needs Ana's secret a

*Answer:* D. Because it can hash any guessed number, but comparing H(guess) with H(x)^a needs Ana's secret a. The server could hash every phone number, but it cannot compare those hashes to H(x)^a without knowing a: doing so is the decisional Diffie-Hellman problem, believed hard in these groups. That is the difference from plain hashing, which a server can test guesses against.

**Quiz:** Which of these does a basic PSI protocol still reveal?
A. Nothing at all
B. The other party's full set
C. The sizes of the two sets, and the intersection to the receiving party
D. The other party's secret exponent

*Answer:* C. The sizes of the two sets, and the intersection to the receiving party. Set sizes are visible from the number of blinded values, and the receiving party learns the common items by design. Padding sets and rate limits reduce what this leaks.

## Lesson 15: Secure aggregation: a server that learns only the sum

Some systems need only a total over many users: the sum of model updates in federated learning (training a shared model while data stays on phones), or a count of how many users saw a crash. **Secure aggregation** lets a server compute the sum of users' values without seeing any individual value.

Tiny example: three phones hold 5, 3 and 9. The server should learn 17 and nothing else. If each phone adds a random-looking mask, and the masks are designed to cancel when added up, the server sees three random numbers that sum to 17.

Keith Bonawitz and colleagues at Google described a practical protocol (*Practical Secure Aggregation for Federated Learning on User-Held Data*, 2016, with a full paper in 2017). Its first step, **masking with one-time pads** (from *Cryptography for engineers*: a random pad hides a value perfectly):

- Each pair of users $u < v$ agrees on a random value $s_{u,v}$.
- User $u$ adds $s_{u,v}$ for every partner with a higher id and subtracts it for every partner with a lower id, all modulo $R$.
- Each pair's values appear once with a plus and once with a minus, so in the server's sum they cancel.

$$
y_u = x_u + \sum_{v > u} s_{u,v} - \sum_{v < u} s_{v,u} \pmod R, \qquad \sum_u y_u = \sum_u x_u \pmod R
$$
*Each pair secret is added by one user and subtracted by the other. In the full protocol pairs derive s from a Diffie-Hellman key agreement and a pseudorandom generator.*

```
import random

R = 1000                                   # all arithmetic is mod R
x = {1: 5, 2: 3, 3: 9}                     # each phone's private value
random.seed(3)
# each pair (u < v) agrees on a shared random value s[u, v]
# (in the real protocol: from a Diffie-Hellman key agreement and a PRG)
s = {(u, v): random.randrange(R) for u in x for v in x if u < v}
print("pair secrets:", s)

def masked(u):
    y = x[u]
    for (a, b), secret in s.items():
        if u == a: y += secret             # the lower id adds
        if u == b: y -= secret             # the higher id subtracts
    return y % R

y = {u: masked(u) for u in x}
print("server receives:", y)
print("sum of masked values:", sum(y.values()) % R, "true sum:", sum(x.values()))
print("if phone 3 drops out:", (y[1] + y[2]) % R)

# Output:
# pair secrets: {(1, 2): 243, (1, 3): 606, (2, 3): 557}
# server receives: {1: 854, 2: 317, 3: 846}
# sum of masked values: 17 true sum: 17
# if phone 3 drops out: 171
```
*Three phones, modulus 1000. The server sees 854, 317 and 846, which reveal nothing on their own, and their sum mod 1000 is the true total 17.*

**Animation: Pairwise masks cancelling in the sum (mod 1000)**
1. Phones 1, 2 and 3 hold 5, 3 and 9. Pairs agreed secrets: s12 = 243, s13 = 606, s23 = 557.
2. Net masks: phone 1 adds 243 + 606 = 849; phone 2 adds 557 and subtracts 243, so 314; phone 3 subtracts 606 + 557, so -1163.
3. Each phone sends value plus mask mod 1000: 854, 317, 846. Each looks uniformly random to the server.
4. The masks sum to 849 + 314 - 1163 = 0, so 854 + 317 + 846 = 2017, which is 17 mod 1000: the true total, and only the total.

**Predict:** Phone 3 loses its connection before sending. The server adds the two values it received. What does it get?

*Answer:* 854 + 317 = 1171, which is 171 mod 1000: garbage. Phone 1 and 2's masks with phone 3 (606 and 557) no longer cancel. The protocol must survive users dropping out, which is the job of the next step.

**Dropouts and a dishonest server.** The paper adds two refinements:

- **Secret sharing for dropouts.** Each user splits its mask secrets with **Shamir's secret sharing** (Adi Shamir, 1979: a secret split into n shares so that any t of them rebuild it, but fewer reveal nothing) and gives shares to the others. If a user drops out, the survivors send shares so the server can rebuild that user's pair masks and remove them.
- **Double masking.** That creates a risk: a server could falsely claim an honest user dropped out, collect the shares, and unmask that user's value. So each user also adds a second, self-chosen mask $b_u$, also secret-shared. For each user, an honest participant will release shares of either the pair masks (user dropped) or $b_u$ (user survived), never both.

Pair secrets come from a Diffie-Hellman key agreement, expanded with a pseudorandom generator, so each user only shares one key instead of one secret per partner.

**What secure aggregation does not protect.** The server still learns the sum, and a sum can reveal a person: with two contributors, each can subtract their own value and learn the other's. So production systems set a minimum number of contributors per round, and add differential privacy noise to the sum (lesson 10's secure computation trust model) when the output itself must not reveal any one user.

Related tools: **homomorphic encryption** lets a server compute on ciphertexts without decrypting them, at a higher computational cost; trusted execution environments (Signal's enclave in lesson 14) instead move trust to hardware and its attestation.

> **key:** Secure aggregation: pairwise masks that cancel in the sum hide each value from the server; secret sharing handles dropouts; double masking stops a server from faking dropouts. The total is still revealed, so require many contributors and add DP noise when the total must not identify anyone.

**Quiz:** In the pairwise masking scheme, why does the server learn nothing from a single masked value y_u?
A. Because y_u includes uniformly random pair secrets the server does not know, which act as a one-time pad on x_u
B. Because y_u is encrypted with TLS
C. Because the server deletes y_u after summing
D. Because x_u is always small

*Answer:* A. Because y_u includes uniformly random pair secrets the server does not know, which act as a one-time pad on x_u. Adding a uniformly random value mod R is a one-time pad: y_u is uniformly distributed whatever x_u is. Only the sum, where the pads cancel, carries information.

**Quiz:** A round of secure aggregation has exactly two participants. One of them is curious. What can they learn?
A. The other participant's exact value, by subtracting their own from the published sum
B. Nothing, secure aggregation hides all inputs
C. Only the other participant's mask
D. Only the number of participants

*Answer:* A. The other participant's exact value, by subtracting their own from the published sum. Secure aggregation hides inputs from the server, not from the meaning of the output. With two inputs, the sum minus your own value is the other's value. Hence minimum cohort sizes and DP noise on the output.

## Lesson 16: Data protection impact assessments that change the design

A **DPIA** (data protection impact assessment) is the privacy counterpart of a security design review: a documented assessment, done *before* processing starts, of what could go wrong for the people in the data and what the design does about it. A good DPIA changes the design; a bad one describes a finished system.

Tiny example: before launching the public heatmap, the team writes down what it does, why it is needed, who could be harmed and how, and which mitigations reduce each risk. The lesson 13 threat list feeds straight into it.

**When it is required.** GDPR Article 35(1): where processing, "in particular using new technologies", is likely to result in a high risk to the rights and freedoms of natural persons, the controller must assess its impact **prior to the processing**. Article 35(3) makes it mandatory for:

- systematic and extensive evaluation of personal aspects based on automated processing, including profiling, on which decisions with legal or similarly significant effects are based;
- large-scale processing of special categories of data (such as health) or of criminal convictions data;
- systematic monitoring of a publicly accessible area on a large scale.

The Article 29 Working Party (the EU regulators' group set up under Article 29 of the earlier Data Protection Directive 95/46/EC) gave nine criteria in its guidelines WP248 (revised October 2017), and wrote that in most cases processing meeting two of them requires a DPIA, and sometimes even one does.

```
WP248_CRITERIA = [
    "evaluation or scoring", "automated decision with legal or similar effect",
    "systematic monitoring", "sensitive or highly personal data",
    "large scale", "matching or combining datasets",
    "vulnerable data subjects", "innovative technology",
    "prevents exercising a right or using a service",
]

def screen(feature: str, met: set) -> str:
    unknown = met - set(WP248_CRITERIA)
    assert not unknown, unknown
    n = len(met)
    verdict = "DPIA in most cases" if n >= 2 else "judge case by case, record why"
    return f"{feature}: {n} criteria -> {verdict}"

print(screen("global heatmap of all runs",
             {"large scale", "sensitive or highly personal data",
              "matching or combining datasets", "systematic monitoring"}))
print(screen("dark-mode preference sync", set()))

# Output:
# global heatmap of all runs: 4 criteria -> DPIA in most cases
# dark-mode preference sync: 0 criteria -> judge case by case, record why
```
*A screening helper using the WP248 criteria. Which criteria a feature meets is a judgement; the code only makes the judgement explicit and recorded.*

**What a DPIA must contain** (Article 35(7)), at least:

1. a systematic description of the processing and its purposes;
2. an assessment of the **necessity and proportionality** of the processing in relation to those purposes (could less data or a less intrusive method do?);
3. an assessment of the risks to the rights and freedoms of **data subjects** (the people the data is about);
4. the measures to address those risks, including safeguards and security measures.

The controller must seek the advice of its data protection officer (DPO), where one is designated (35(2)), and where appropriate the views of data subjects or their representatives (35(9)). If the DPIA shows high risk that the controller's measures do not reduce, Article 36 requires **prior consultation** with the supervisory authority before processing; the authority has up to eight weeks to give written advice, extendable by six.

**A practical process.** The UK regulator, the ICO (Information Commissioner's Office), structures its DPIA guidance in seven steps: decide whether a DPIA is needed; describe the processing; consider consultation; assess necessity and proportionality; identify and assess risks; identify measures to mitigate them; conclude and record the outcome. (The ICO notes that this guidance is under review after the UK's Data (Use and Access) Act 2025, which amends UK data protection law.) Risks are usually scored by likelihood and severity of harm *to individuals*, the same grid as a security risk register but with a different victim.

**Animation: Heatmap DPIA: risk scores before and after measures (illustrative)**
1. Before measures, scored 1 to 3 for likelihood and severity of harm to people. Revealing a group's location (the Strava case) is likely and severe: 9.
2. Opt-in by default and excluding sparse regions cut the group-location likelihood to 1: score 3.
3. Hiding route start and end points by default cuts the home-address risk; separating identity from traces and bounding contributions with DP noise cut re-identification; a clear notice cuts unawareness.
4. Residual risks are recorded and signed off. Severity often stays high (location harms are serious); the measures work on likelihood. If any stayed high, Article 36 consultation would apply.

> **warn:** A DPIA written after launch, or one whose risk section lists only security threats to the company, misses the point. It must be done before processing, assess necessity, and score harm to the individuals in the data.

> **key:** DPIA: required before likely high-risk processing (GDPR Art. 35; WP248: two of nine criteria usually means yes). It must describe the processing, test necessity and proportionality, assess risks to people and record measures; unmitigated high risk goes to the regulator first (Art. 36).

**Quiz:** A team launches a feature, then writes a DPIA three months later 'for the file'. What is the main problem?
A. DPIAs must be written by lawyers
B. DPIAs expire after three months
C. Only regulators may write DPIAs
D. Article 35 requires the assessment prior to the processing, so its findings can still change the design

*Answer:* D. Article 35 requires the assessment prior to the processing, so its findings can still change the design. The duty applies before processing starts, and the point is to change the design while that is cheap. An after-the-fact DPIA can still help, but the launch was out of line with Article 35.

**Quiz:** Under Article 35(7), which question belongs in a DPIA but not in a typical security review?
A. Is the data encrypted at rest?
B. Which CVEs affect the servers?
C. Is this processing necessary and proportionate to its purpose, or would less data do?
D. Is multi-factor authentication enabled?

*Answer:* C. Is this processing necessary and proportionate to its purpose, or would less data do?. Necessity and proportionality ask whether the processing should happen at this scale at all. Encryption, patching and MFA are security measures that a DPIA may list, but they do not answer that question.

## Lesson 17: Rights in code: access and erasure across every copy

Privacy law gives people rights over their data, and each right is an engineering requirement on every system that holds it. The two that hurt most if the architecture ignores them are access (give me a copy of everything you hold about me) and erasure (delete it).

Tiny example: a user asks to be deleted. Their row disappears from the accounts table. Their runs stay in object storage, their pseudonym in analytics, their email in five support tickets and their data in last night's backup. The request has been answered, and not fulfilled.

**What the GDPR asks.**

- **Article 15, right of access**: confirmation of whether data is processed and a copy, plus the purposes, the categories of data, the recipients, the retention period or the criteria for it, and the existence of the other rights.
- **Article 17, right to erasure** ("right to be forgotten"): erase without undue delay on grounds including that the data is no longer necessary for its purposes or that consent was withdrawn, with exceptions such as legal claims (17(3)(e)), which is why a legal hold pauses erasure.
- [Article 12(3)](https://gdpr-info.eu/art-12-gdpr/), **the clock**: act on a request without undue delay and in any event within **one month** of receipt, extendable by two further months for complex or numerous requests, telling the person within the first month.
- **Article 30**: controllers keep a **record of processing activities** (purposes, categories of data and people, recipients), which is the starting point for knowing where data lives.

**The engineering core is a data map.** Manageability (lesson 1) means you can find all of one person's data. That needs, for every system holding personal data: which key finds a person there (user id, email, pseudonym), how to export from it, and how to erase from it. Without the map, each request becomes a manual search that misses copies.

**Backups.** The [ICO's erasure guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/) says erasure must also reach backups, but accepts that data may remain there until overwritten if it is put **beyond use**: not used for any other purpose and held only until replaced on an established schedule, and the person must be told clearly what happens to it. Restores must then re-apply pending erasures. Another answer is crypto-shredding: encrypt data under per-dataset or per-person keys and destroy the key (the data security course shows it for backups).

```
# Data map: every system that holds personal data, and how to erase from it
SYSTEMS = {
    "accounts_db":  {"key": "user_id", "erase": "delete row"},
    "runs_bucket":  {"key": "user_id", "erase": "delete objects"},
    "analytics":    {"key": "pseudonym", "erase": "delete by pseudonym"},
    "support_desk": {"key": "email", "erase": "redact tickets"},
    "backups":      {"key": None, "erase": "expires with backup cycle"},
}

def erasure_plan(user: dict) -> list:
    plan = []
    for name, s in SYSTEMS.items():
        if s["key"] is None:
            plan.append(f"{name}: beyond use: {s['erase']}, re-apply erasures after any restore")
        else:
            plan.append(f"{name}: {s['erase']} where {s['key']} = {user[s['key']]}")
    return plan

for step in erasure_plan({"user_id": 812, "pseudonym": "p_9f3a", "email": "ana@example.org"}):
    print(step)

# Output:
# accounts_db: delete row where user_id = 812
# runs_bucket: delete objects where user_id = 812
# analytics: delete by pseudonym where pseudonym = p_9f3a
# support_desk: redact tickets where email = ana@example.org
# backups: beyond use: expires with backup cycle, re-apply erasures after any restore
```
*A data map drives the erasure plan. The analytics pseudonym can only be found because the service that holds the pseudonym key can compute it.*

**Animation: One erasure request against the one-month clock**
1. Day 0: the request arrives through any channel (support email counts). The one-month clock starts on receipt.
2. If there is doubt about who is asking, the ICO allows asking for proportionate proof of identity; the request need not be fulfilled until it arrives.
3. The data map fans the request out: accounts, runs, analytics by pseudonym, support tickets, partners the data was shared with.
4. Backups are put beyond use until they expire; the reply explains this. Done well inside one month, with evidence of each step kept for audit.

**Defender's view: rights requests are an attack surface.** An access request is a way to obtain someone's full data, so an impostor who can pass as the user gets everything. Verify identity in proportion to what you hold: a request from inside a logged-in session with recent re-authentication is strong; an email from a new address claiming to be the user is weak. Log every request and export, alert on bursts of requests, and send the export only to a verified channel.

**Design payoff.** Everything minimised in lesson 12 is something you never have to find, export or erase. Outputs that are anonymous in the Recital 26 sense (DP statistics can be, with a small enough epsilon and user-level bounds, a judgement to record in the impact assessment) are not personal data and need no erasure; pseudonymised data does.

> **warn:** Deleting the primary row is not erasure. Without a data map, copies in analytics, tickets, partners and backups survive, and the reply you sent the user is false.

> **key:** Rights are requirements on every copy: build a data map (system, lookup key, export method, erase method), meet the one-month clock (Art. 12(3)), put backups beyond use, notify recipients, and verify identity in proportion to what you would hand over.

**Quiz:** A user's erasure request arrives on 3 March. Absent an extension, by when must the controller act on it under Article 12(3)?
A. Within 72 hours
B. Within three months
C. Within one year, at the next retention review
D. Within one month of receipt, so by early April

*Answer:* D. Within one month of receipt, so by early April. Article 12(3): without undue delay and in any event within one month of receipt, extendable by two further months for complex or numerous requests if the person is told within the first month. 72 hours is the breach notification clock.

**Quiz:** An attacker emails support from a lookalike address asking for 'all data you hold about me' for a victim's account. What control matters most?
A. Encrypting the export
B. Verifying the requester's identity in proportion to the data, for example by requiring the request from the authenticated account
C. Replying within one month
D. Deleting the data instead

*Answer:* B. Verifying the requester's identity in proportion to the data, for example by requiring the request from the authenticated account. The risk is disclosure to an impostor. Proportionate identity verification (the ICO allows asking for information needed to confirm identity) and delivery to a verified channel prevent it; encryption does not help if you send it to the attacker.

## Lesson 18: Putting it together: a privacy review, and where to practise

This lesson runs the whole course on one feature, the public heatmap, in the order a privacy engineer would.

1. **Map the data actions** (lesson 1): collect GPS traces, store, aggregate, publish tiles. The objectives at risk: predictability (do runners expect this?) and disassociability (can tiles be tied to people or groups?).
2. **Threat-model with LINDDUN** (lesson 13): linking and identifying in the store, detecting through sparse tiles, data disclosure in feeds, unawareness of the map.
3. **Screen and run a DPIA** (lesson 16): large scale, location data, combining datasets; it is needed. Necessity: does the map need every runner, or only those who opt in?

4. **Choose techniques by what must be released** (lessons 2 to 11):
   - Individual records to outsiders? Avoid. Names removed, hashes, pseudonyms and k-anonymity all failed in this course's cases (GIC, AOL, Netflix).
   - Aggregates? Use differential privacy with user-level bounds and a recorded budget, and exclude sparse regions; check the trust model and use a vetted library.
   - A comparison between two parties' sets? PSI. A sum across many devices? Secure aggregation, with a minimum cohort and DP on the result.
5. **Minimise by design** (lesson 12): opt-in, coarsen, hide trace endpoints, purpose-bind fields, enforce with grants.
6. **Plan for rights** (lesson 17): the tiles can count as anonymous with a small enough epsilon and user-level bounds (record that judgement in the DPIA), so they need no per-person erasure; the raw traces must go.
7. **Test the release** before and after launch: look at the emptiest places on your own map, as Nathan Ruser did.

**Animation: Choosing a privacy technique for a data release**
1. Start from what must leave the system, not from the data you have. Most features need far less than full records.
2. Records about individuals: removing names, hashing and k-anonymity all failed in this course's cases. Minimise, or share under contract in a controlled environment.
3. Statistics: differential privacy with a user-level unit, a public budget and a vetted library, as the 2020 Census did.
4. Comparisons and sums: PSI and secure aggregation keep inputs hidden, but their outputs (overlap, total) still need limits and sometimes DP.

**Where to read next.** CyBOK (the Cyber Security Body of Knowledge, a free reference curriculum) has a Privacy and Online Rights knowledge area. The NIST Privacy Framework is, in NIST's words, a voluntary tool to help organizations identify and manage privacy risk; it sits beside the NIST CSF from *Risk, governance and compliance for engineers*, and version 1.1 (final, December 2026) is the current release. NIST SP 800-226 is the reference for reviewing differential privacy claims.

**Practise legally, on your own data and tools:**

- Work through the [OpenDP documentation](https://docs.opendp.org/en/stable/) and release DP counts and means from a public dataset; compare errors at several epsilons with this course's 95 percent formula.
- Read the examples in [Google's differential privacy libraries](https://github.com/google/differential-privacy) and find where contributions are bounded.
- Run a LINDDUN session on an app you build, using the [LINDDUN GO cards](https://linddun.org/linddun-go/) and the [threat types](https://linddun.org/threat-types/).
- Map one of your projects to the [NIST Privacy Framework](https://www.nist.gov/privacy-framework) and the [CyBOK knowledge base](https://www.cybok.org/).
- Re-run this course's code (uniqueness, k-anonymity, Laplace noise, PSI, secure aggregation) on synthetic data and change the parameters.

Re-identification research on real people's data needs an ethics review and the data holder's permission; never test linking attacks on data about others you have not been authorised to study.

> **key:** A privacy review asks, in order: what data actions happen, how they could hurt people (LINDDUN), whether the processing is necessary (DPIA), what must leave the system and the matching technique (DP, PSI, secure aggregation, or not releasing), how the design minimises, and how rights reach every copy.

**Quiz:** A partner asks for 'anonymised' per-user listening histories to build a recommender. Which response best follows this course?
A. Hash user IDs and send the histories
B. Avoid releasing records: offer DP aggregates, or let the partner's code run in a controlled environment on your side
C. k-anonymise the histories at k = 5 and send them
D. Remove names and send a 10 percent sample

*Answer:* B. Avoid releasing records: offer DP aggregates, or let the partner's code run in a controlled environment on your side. Sparse behavioural histories are re-identifiable even without identifiers (Netflix), hashing is reversible on known IDs (lesson 3), k-anonymity fails on high-dimensional data, and sampling did not help Netflix. Releasing no records is the robust option.

**Quiz:** Which pair of facts should a reviewer always ask for when a team says a release is differentially private?
A. The encryption algorithm and key size
B. The number of rows and columns
C. The epsilon (and delta) and the unit of privacy, plus who sees raw data
D. The DPIA author's name

*Answer:* C. The epsilon (and delta) and the unit of privacy, plus who sees raw data. Epsilon and delta give the strength, the unit of privacy says whom it protects (events or people), and the trust model says whether a curator could leak raw data anyway. Without these, 'DP' is a label, not a guarantee.

## Sources

- [Sweeney, k-anonymity: a model for protecting privacy (2002)](https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf)
- [NIST IR 8062, An Introduction to Privacy Engineering and Risk Management in Federal Systems](https://csrc.nist.gov/pubs/ir/8062/final)
- [NIST SP 800-226, Guidelines for Evaluating Differential Privacy Guarantees (2025)](https://csrc.nist.gov/pubs/sp/800/226/final)
- [Barbaro and Zeller, A Face Is Exposed for AOL Searcher No. 4417749 (NYT, 2006; EFF copy)](https://w2.eff.org/Privacy/AOL/exhibit_d.pdf)
- [Rocher, Hendrickx and de Montjoye, Estimating the success of re-identifications in incomplete datasets (2019)](https://www.nature.com/articles/s41467-019-10933-3)
- [Narayanan and Shmatikov, How To Break Anonymity of the Netflix Prize Dataset](https://arxiv.org/abs/cs/0610105)
- [The Guardian, Fitness tracking app Strava gives away location of secret US army bases (2018)](https://www.theguardian.com/world/2018/jan/28/fitness-tracking-app-gives-away-location-of-secret-us-army-bases)
- [NPR, Pentagon Restricts Fitness And GPS Trackers For Deployed Personnel (2018)](https://www.npr.org/2018/08/07/636274330/pentagon-restricts-fitness-and-gps-trackers-for-deployed-personnel)
- [de Montjoye et al., Unique in the Crowd (Scientific Reports, 2013)](https://www.nature.com/articles/srep01376)
- [Eckersley, How Unique Is Your Web Browser? (2010)](https://coveryourtracks.eff.org/static/browser-uniqueness.pdf)
- [Machanavajjhala et al., l-Diversity: Privacy Beyond k-Anonymity](https://www.cs.rochester.edu/u/muthuv/ldiversity-TKDD.pdf)
- [Li, Li and Venkatasubramanian, t-Closeness (ICDE 2007)](https://www.cs.purdue.edu/homes/ninghui/papers/t_closeness_icde07.pdf)
- [Dwork and Roth, The Algorithmic Foundations of Differential Privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf)
- [US Census Bureau, Census Bureau Sets Key Parameters to Protect Privacy in 2020 Census Results (2021)](https://www.census.gov/newsroom/press-releases/2021/2020-census-key-parameters.html)
- [Abowd et al., A Simulated Reconstruction and Reidentification Attack on the 2010 U.S. Census](https://arxiv.org/abs/2312.11283)
- [Abowd et al., The 2020 Census Disclosure Avoidance System TopDown Algorithm](https://arxiv.org/abs/2204.08986)
- [Signal, Technology preview: Private contact discovery for Signal (2017)](https://signal.org/blog/private-contact-discovery/)
- [Thomas et al., Protecting accounts from credential stuffing with password breach alerting (USENIX Security 2019)](https://www.usenix.org/system/files/sec19-thomas.pdf)
- [Bonawitz et al., Practical Secure Aggregation for Federated Learning on User-Held Data](https://arxiv.org/abs/1611.04482)
- [Erlingsson, Pihur and Korolova, RAPPOR (ACM CCS 2014)](https://arxiv.org/abs/1407.6981)
- [LINDDUN privacy threat types (KU Leuven)](https://linddun.org/threat-types/)
- [GDPR Article 35, Data protection impact assessment](https://gdpr-info.eu/art-35-gdpr/)
- [Article 29 Working Party, Guidelines on DPIA (wp248rev.01)](https://ec.europa.eu/newsroom/article29/items/611236)
- [ICO, Data Protection Impact Assessments (DPIAs)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/)
