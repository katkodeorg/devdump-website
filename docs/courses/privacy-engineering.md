# Privacy engineering: re-identification, differential privacy, PETs

Why removing names fails (GIC, AOL, Netflix, Strava). Then k-anonymity and its limits, differential privacy with worked noise and the 2020 Census, private set intersection, secure aggregation, LINDDUN and DPIAs.

Security · Core · 18 lessons · about 220 minutes · https://devdump.katkode.com/courses/privacy-engineering

Why it matters: CyBOK Privacy KA, IAPP CIPT, privacy engineer roles at large tech firms; differential privacy has 0 hits in existing courses.

Prerequisites: [Cryptography for engineers: primitives and how they fail](https://devdump.katkode.com/courses/crypto-building-blocks.md), [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md)

## What you will learn

- Explain why removing names, hashing identifiers and pseudonyms fail, using the GIC, AOL, Netflix and Strava cases
- Measure the uniqueness and k-anonymity of a table, and spot homogeneity, skewness and similarity attacks
- Compute Laplace noise for a query from its sensitivity and epsilon, and track a privacy budget
- Review a differential privacy claim for epsilon, delta, unit of privacy and trust model
- Explain how Diffie-Hellman PSI (private set intersection) and secure aggregation hide inputs, and what they still reveal
- Threat-model a design with LINDDUN, and apply minimisation and purpose limitation in code
- Decide when a DPIA (data protection impact assessment) is required, and write a DPIA that changes the design
- Build erasure and access handling that reaches every copy of the data of a person

## Lesson 1: What privacy engineering protects, beyond keeping secrets

Security asks one question: can someone who should not have the data get it? Privacy asks a second question. Should *anyone*, including the system's own operators, do this with the data at all?

Tiny example: a running app stores the GPS route of every user. The app encrypts the routes and keeps them behind strong access control. Nobody ever breaches the app. One day the app publishes a map of everyone's runs. Or it sells "anonymised" routes to a partner.

No attacker was involved, and no security control failed. But people can still be harmed: someone can read a home address, a daily routine or a secret workplace from the routes.

Privacy engineering is the discipline that catches this class of problem in design, before launch.

NIST (the National Institute of Standards and Technology, the US standards agency) gave the field a working definition in **NIST IR 8062** (2017). Privacy engineering is "a specialty discipline of systems engineering focused on achieving freedom from conditions that can create problems for individuals with unacceptable consequences that arise from the system as it processes PII".

**PII** (personally identifiable information) is information that can distinguish or trace the identity of an individual. PII can do so alone or combined with other linkable information. NIST calls any system operation on PII a **data action** (collect, store, share, publish, delete). A **problematic data action** is one that can cause problems for people. Privacy risk is then the likelihood of a problematic data action times its impact. You used the same likelihood times impact structure for a security risk register in *Risk, governance and compliance for engineers*.

NIST IR 8062 also names three **privacy engineering objectives**. NIST meant them to sit beside confidentiality, integrity and availability:

- **Predictability**: individuals, owners and operators can make reliable assumptions about PII and its processing. People are not surprised by what the system does.
- **Manageability**: the system has the capability for granular administration of PII, including alteration, deletion and selective disclosure. You can actually find, correct and delete the data of one person.
- **Disassociability**: the system can process PII or events without association to individuals or devices beyond its operational requirements. The system works without knowing who is who where it does not need to.

**Animation: One run record and the data actions on it**
1. Collect and store: the classic security view. Encrypt in transit and at rest, control access. Nothing here is unusual yet.
2. Use for analytics: authorised, secure, but is it what users expected? Predictability is the objective at stake.
3. Publish an aggregate map: no breach, yet routes in empty places point at individuals. Disassociability is at stake.
4. Share with a partner, then a user asks to be deleted. Can you find every copy? Manageability is at stake. Every arrow is a data action to review.

The law draws the same line. The EU GDPR (General Data Protection Regulation, from *Risk, governance and compliance for engineers*) defines **personal data** in Article 4(1). Personal data is any information relating to an identified or **identifiable** natural person. Article 4(1) names "location data" and "an online identifier" among the ways to identify someone.

Recital 26 adds the test that matters for engineers. To decide whether a person is identifiable, account for "all the means reasonably likely to be used, such as singling out". Count the means of the controller and of anyone else, and consider cost, time and available technology. Truly **anonymous** information falls outside the GDPR. **Pseudonymised** data stays inside the GDPR: someone replaced the identifiers, but extra information can link the data to people again.

Three kinds of attribute appear in every lesson that follows:

- **Direct identifiers** name a person on their own: name, email, phone number, account number.
- **Quasi-identifiers** do not identify a person alone, but they do in combination. Usually the reason is that the same attributes also appear in some other dataset. Examples are ZIP code, birth date, sex and a set of locations. Latanya Sweeney is the computer scientist whose work starts the next lesson. Sweeney credits the term to earlier work by Tore Dalenius, a Swedish statistician who studied disclosure control in official statistics.
- **Sensitive attributes** are facts that a person would not want linked to them: a diagnosis, a search history, a salary.

Most "anonymisation" removes the first kind and forgets the second.

> **warn:** "Encrypted, access-controlled and never breached" is a security result, not a privacy result. A system can meet every confidentiality control and still harm people. The harm comes from what the system does with the data by design: publishing, combining, inferring or keeping it.

> **key:** Privacy engineering reviews every data action, not only every attacker. NIST's objectives give the questions:
> 
> - Will people be surprised? (predictability)
> - Can we find the data of one person, and change or delete it? (manageability)
> - Does the system know who is who more than it needs to? (disassociability)

**This course.** Lessons 2 to 5 show why removing names fails. They use four real cases: Massachusetts hospital data, AOL search logs, the Netflix Prize and the Strava heatmap. Lessons 6 and 7 cover k-anonymity and its successors.

Lessons 8 to 11 teach differential privacy, from the definition to the 2020 US Census. Lessons 12 to 18 are design work: minimisation, LINDDUN threat modelling, private set intersection, secure aggregation, impact assessments, data subject rights and a full review.

**Quiz:** A fitness app encrypts all routes and has no breaches. The app starts to use routes to set prices for a partner insurer, without telling users. Which NIST privacy engineering objective does the app most directly violate?
A. Confidentiality, because the data left the app
B. Predictability, because users cannot reliably anticipate this use of their data
C. Availability, because users lose control of their routes
D. Integrity, because the routes were changed

*Answer:* B. Predictability, because users cannot reliably anticipate this use of their data. Nobody disclosed the data to an unauthorised party. Nobody altered the data or made it unavailable. The problem is a use that people could not anticipate: predictability. Confidentiality is a security objective about unauthorised access. Here the operator authorises the insurer use.

**Quiz:** Under GDPR Recital 26, which dataset is still personal data?
A. A published national count of all runners per year
B. Weather records with no link to people
C. A dataset of one person's data that was deleted
D. A table with random user numbers instead of names, and the mapping in another database

*Answer:* D. A table with random user numbers instead of names, and the mapping in another database. Pseudonymised data is still information on an identifiable person if additional information (the mapping) can attribute the data to a person. National yearly counts and weather records do not relate to an identifiable person.

## Lesson 2: Linking attacks: ZIP code, birth date and sex

Removing names feels like anonymisation. It is not. A combination of ordinary attributes can single out a person. And someone else may hold a second dataset with the same attributes *and* the names.

Tiny example: a hospital publishes `(ZIP 02138, born 1945-07-31, male, diagnosis X)`. A public voter list contains `(ZIP 02138, born 1945-07-31, male, name Y)`. Suppose only one man in that ZIP code has that birth date. Then a join of the two tables on the three shared columns attaches the diagnosis to the name. That join is a **linking attack** (also called a linkage attack).

**Case: Massachusetts, 1997.** The Group Insurance Commission (GIC) bought health insurance for Massachusetts state employees. GIC collected patient-level data for about 135,000 employees and their families, with nearly one hundred attributes per encounter. GIC believed the data was anonymous. So GIC gave a copy to researchers and sold one to industry.

Latanya Sweeney bought the Cambridge voter registration list for twenty dollars. The list held the name, address, ZIP, birth date and sex of every voter. Sweeney linked the two datasets on ZIP, birth date and sex.

William Weld, then governor, lived in Cambridge, and the governor's records were in the GIC data. Sweeney's account gives these numbers:

- Six people on the voter list shared the governor's birth date.
- Only three of them were men.
- Only one lived in the governor's 5-digit ZIP code.

This result was not luck. Sweeney used 1990 US Census summary data to estimate how many people are unique. The estimate: 87 percent of the US population (216 million of 248 million) was likely unique on only {5-digit ZIP, sex, date of birth}.

A [2019 study](https://www.nature.com/articles/s41467-019-10933-3) in *Nature Communications* looked at samples. Luc Rocher, Julien Hendrickx and Yves-Alexandre de Montjoye modelled re-identification from incomplete samples. They estimated that 99.98 percent of Americans would be correctly re-identified in any dataset using 15 demographic attributes. So a release of only a sample does not save you.

The code below shows the effect on 1,000 synthetic people in four ZIP codes. Many people share each attribute alone. The combination is almost always unique.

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
*Synthetic data, with a fixed seed so that the output is reproducible. 'Unique' means no other row has the same values on those columns.*

**Animation: Share of 1,000 synthetic people who are unique**
1. Four ZIP codes and two sexes make only 8 groups: nobody is alone. This is why each attribute feels harmless.
2. Add birth year: 8 x 60 = 480 possible groups for 1,000 people, and 12.5 percent are already alone.
3. Full birth date alone: about 20,000 possible values for 1,000 people, so 92.5 percent are unique.
4. ZIP, sex and birth date together: 99.2 percent unique. Anyone holding a list with these columns and names can attach a name to almost every row.

**Why combinations identify: counting bits.** Suppose a fraction $p$ of people share an attribute value. That value carries $\log_2(1/p)$ bits of identifying information (its **surprisal**). Bits from independent attributes add up.

For example, sex is about 1 bit. A birth date within a 60-year span is about 14 bits. A 5-digit ZIP code is many more. Together they carry more bits than you need to single out one person in a country.

Browser **fingerprinting** is the same arithmetic on the web. Peter Eckersley of the EFF (Electronic Frontier Foundation, a digital rights group) measured 470,161 browsers in 2010, through the EFF's Panopticlick site. The fingerprint is a set of browser features: fonts, plugins, screen size, the user agent string (in which the browser names itself), and so on.

Eckersley found that the fingerprint carried at least 18.1 bits. So a random browser shared its fingerprint with at best one in 286,777 others. And 83.6 percent of browsers were unique. Linking visits needs no cookie.

$$
I(v) = \log_2 \frac{1}{p(v)} \qquad 2^{18.1} \approx 281{,}000
$$
*Surprisal of a value v that a fraction p(v) of people share. Eckersley reports 18.1 bits and 1 in 286,777. The small gap comes from rounding of the 18.1.*

**Predict:** A data team argues: 'We removed names, emails and phone numbers, and every remaining column is something thousands of people share.' What should you ask before you agree that the data is anonymous?

*Answer:* Ask about **combinations** and **auxiliary data**. Which columns, taken together, are unique? Which of those columns also exist in another dataset that has names? Examples are voter lists, social profiles, a data broker or a leaked database. That each column is common says nothing about the combination. Lesson 6's k-anonymity measures exactly this combination risk.

**Defender's view.** Before any release, follow these steps:

1. List every attribute that could appear in someone else's data. Such an attribute is a quasi-identifier.
2. Measure how many records are unique on those columns, as the code does.
3. Think about the recipient. A researcher, a partner and the public have different auxiliary data.
4. Coarsen the data (birth year instead of date, 3-digit ZIP), drop columns, or move to aggregate statistics with the protections of lessons 8 to 11.

According to NIST SP 800-226, Massachusetts stopped releasing de-identified medical records after the GIC case. SP 800-226 is NIST's 2025 set of guidelines for evaluating differential privacy. Lesson 10 uses it again.

> **warn:** Removing direct identifiers is not anonymisation. The GDPR test (Recital 26) asks whether anyone could identify a person with means reasonably likely to be used. In 1997, a twenty-dollar voter list was enough.

**Quiz:** A dataset contains ZIP code, sex and full birth date but no names. What makes it re-identifiable?
A. The combination is unique for most people and the same columns appear with names in other datasets
B. The three columns are each rare
C. The data was not encrypted
D. The dataset was too small to be anonymous

*Answer:* A. The combination is unique for most people and the same columns appear with names in other datasets. Each column is common on its own. The risk has two parts. First, the combination is unique for most people (87 percent of the 1990 US population, by Sweeney's estimate). Second, voter lists and similar records contain the same columns next to names. So a join attaches names.

**Quiz:** 1 in 1,024 people share one attribute value. How many bits of identifying information does that value carry?
A. 10 bits
B. 1 bit
C. 1,024 bits
D. It depends on encryption

*Answer:* A. 10 bits. Surprisal is log2(1/p) = log2(1024) = 10 bits. Bits from independent attributes add up. That is why a few ordinary attributes together single people out.

## Lesson 3: Pseudonyms and hashes are not anonymity: AOL 2006

A **pseudonym** replaces a name with a stand-in, such as a random user number. A pseudonym hides *who* the person is. But it keeps all the records of one person linked together. And the records themselves may say who the person is.

Tiny example: user 7 searched for "pizza near 14 Elm Street", for their own name, and for their dentist's name. No field says "this is Ana", but the content does.

**Case: AOL search logs, August 2006.** AOL was an internet company that, like Google and Yahoo, compiled the search queries of its users. AOL released about 20 million web search queries on the internet. The queries were three months of searches by about 657,000 Americans. AOL hoped to help academic researchers.

AOL gave each user a number. *The New York Times* reported that the number "was assigned by the company to protect the searcher's anonymity". AOL removed the data from its site over the weekend and apologised, calling the release unauthorised. But copies continued to circulate online.

On 9 August 2006, *The New York Times* (Michael Barbaro and Tom Zeller Jr.) followed user No. 4417749. The queries of that user included:

- "landscapers in Lilburn, Ga"
- several people with the last name Arnold
- "homes sold in shadow lake subdivision gwinnett county georgia"

The reporters needed little investigation to reach Thelma Arnold, a 62-year-old widow in Lilburn, Georgia. Arnold told the reporter "Those are my searches."

**Animation: User 4417749: one pseudonym, many clues**
1. The pseudonym hides the name but ties every query by the same person together. That linkage is the point of the dataset, and the risk.
2. A place: the searcher cares about one small town.
3. A surname appears repeatedly among searched names.
4. A neighbourhood narrows it further. Combined, the clues pointed reporters to one person, who confirmed the searches were theirs.

**An unkeyed hash repeats the same mistake in cryptographic form.** Teams often replace an email or phone number with its SHA-256 hash. Then they call the result anonymous. But a hash (from *Cryptography for engineers*) is a deterministic public function. Anyone can hash every candidate value and compare.

Signal, the messaging app, explained this weakness in a 2017 post about its old contact discovery. The old method sent truncated SHA-256 hashes of phone numbers. Signal wrote that "the hash of a user identifier can almost always be inverted". The identifier can be a phone number, a user name or an email address. In each case the keyspace "of all possible identifiers is too small". The code shows the attack on one telephone exchange of 10,000 numbers.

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
*A textbook illustration on made-up numbers. An unkeyed hash of a small space is a lookup table. Without the key, nobody can enumerate the keyed HMAC at the end.*

**The fix, and its limit.** A keyed **HMAC** (hash-based message authentication code) gives a pseudonym that outsiders cannot enumerate. The secret key stays apart from the data. To compute the pseudonym of a candidate, you need the key.

The keyed pseudonym is **pseudonymisation** in the GDPR sense. Whoever holds the key can still re-link the records, so the result is still personal data. And the content problem (AOL's queries) stays untouched.

The stronger fixes are design choices. Do not release per-person records at all when the purpose only needs statistics. Release statistics through differential privacy (lessons 8 to 11). AOL also shows that nobody can recall a release: the *Times* article ran after AOL had removed the file.

**Defender's view.**

- Prevent: run a release review that asks what each record links together, not only which columns the team removed. Allow no unkeyed hashes of emails, phones or IPs in exports.
- Detect: scan exports for joinable identifiers. For example, hash lengths such as 64 hex characters next to user-level rows are a signal.
- Respond: after publication, assume that copies exist. Notify people, and rotate any keys or pseudonyms that the release exposed.

> **warn:** A hash of an identifier is an identifier. Anyone who can guess the input space (all phone numbers, all emails in a leaked list) can reverse the hash. Use a keyed HMAC for pseudonyms. Remember that pseudonymised data is still personal data.

> **key:** Pseudonyms protect the name, not the person. A pseudonym links all the records of one person. Those records (queries, routes, purchases) can identify the person by their content. Ask what a released record says, not only which field you deleted.

**Quiz:** An analytics export replaces the email of each customer with SHA-256(email). An attacker has a leaked list of 50 million emails. What can the attacker do?
A. Nothing, SHA-256 is preimage resistant
B. Only learn the email domain
C. Decrypt the hashes with a rainbow table key
D. Hash all 50 million emails and match them to the export, re-identifying every customer on the list

*Answer:* D. Hash all 50 million emails and match them to the export, re-identifying every customer on the list. Preimage resistance protects inputs that are unpredictable. Emails on a leaked list are known candidates. So the attacker hashes each email and compares. A keyed HMAC with a secret key prevents this attack, but a hash does not.

**Quiz:** AOL replaced usernames with random numbers. Why did the numbers not protect Thelma Arnold?
A. The pseudonym linked all of one person's queries, and the queries themselves pointed to a town, a surname and a neighbourhood
B. The random numbers were guessable
C. The data was not encrypted at rest
D. AOL included IP addresses

*Answer:* A. The pseudonym linked all of one person's queries, and the queries themselves pointed to a town, a surname and a neighbourhood. The number did its job: it hid the username. But the number grouped hundreds of queries from one person. The content of those queries (place, surname, neighbourhood) identified Arnold. Content can be a quasi-identifier.

## Lesson 4: Sparse data: how a few ratings re-identified Netflix users

Lesson 2's attack joined on columns that both datasets share. Behavioural data (ratings, purchases, places visited) has thousands of possible columns, and each person fills only a few. So every record is a nearly unique pattern, even with no demographic fields at all.

Tiny example: among a million shoppers, many bought milk. Few bought one obscure poetry book. Almost nobody bought that book *and* a particular camping stove in the same month. Knowledge of two rare purchases can point to one record.

**Case: the Netflix Prize.** On 2 October 2006, Netflix, then a DVD rental service, announced a USD 1 million prize for improvements to its recommendations. Netflix released 100,480,507 ratings by 480,189 subscribers, made between December 1999 and December 2005. Netflix removed names and left only movie, rating and date. Its FAQ said: "No, all customer identifying information has been removed; all that remains are ratings and dates."

Arvind Narayanan and Vitaly Shmatikov, computer scientists at the University of Texas at Austin, showed otherwise. Their results:

- Suppose an attacker knows 8 movie ratings, of which 2 may be completely wrong, and dates only within 14 days. That knowledge could uniquely identify 99 percent of records.
- For 68 percent of records, two ratings and dates within 3 days were enough.

The researchers matched the public reviews of a few dozen IMDb (Internet Movie Database) users. They found the Netflix records of two users, with very strong matches. From one full viewing history, they could infer strong guesses about political and religious views.

**How the matching works.** The attacker has **auxiliary information** (aux): a few (movie, rating, date) facts about the target, possibly noisy. The attack gives every released record a score. Rare movies count for more, because a match on an obscure film says far more than a match on a blockbuster. The paper's weight for movie $i$ is $1/\log|\text{supp}(i)|$, where $|\text{supp}(i)|$ is the number of subscribers who rated movie $i$.

The attack declares a match only if the best score **stands out**. The **eccentricity** measures this: the gap between the best and second-best score, divided by the standard deviation of all scores. The eccentricity must reach a threshold $\phi$ (1.5 in the paper).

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
*A toy version of the paper's scoring on four records. Sigma is the population standard deviation. The weights, scales and threshold follow the paper.*

**Animation: Scores of four anonymised records against the attacker's knowledge**
1. Attacker knows only one fact: the target rated a blockbuster 5 stars around day 20. Scores 0.141, 0.145, 0.103, 0: nothing stands out (eccentricity 0.07), so no match is declared.
2. Add a cult film and an obscure film. Their weights (0.147 and 0.271) dwarf the blockbuster's 0.082, and only r2 matches them. r2 scores 0.881.
3. Eccentricity (0.881 minus 0.178, divided by the spread) is 2.12, above 1.5: r2 is declared the target, and every other rating in r2 is now attributed to that person.

**Predict:** Run the toy again, with the attacker knowing only the blockbuster rating. Will the algorithm name a record?

*Answer:* No. The scores become 0.141, 0.145, 0.103 and 0.0, and the eccentricity is 0.07, far below 1.5. Popular items carry almost no identifying weight. The **rare** items in the history of a person identify them. In a sparse dataset, almost everyone has some rare items.

**Why the usual fixes fail here.** The paper notes that k-anonymity (lesson 6) "completely fails on high-dimensional datasets". To make each record look like k others across thousands of movies, you would have to generalise away nearly all the data.

Netflix's FAQ also argued that Netflix released only a sample and that the sample was perturbed. That argument did not help either. The paper reports that the ratings appear not to have been perturbed significantly. And the algorithm of the paper can tell when the target is not in the sample.

**Defender's view.** Treat behavioural histories as identifying by default. Before you release them, ask whether you could meet the purpose (training a recommender) without releasing records at all. Options include:

- a hosted evaluation server that runs the code of contestants
- aggregates with differential privacy
- synthetic data whose privacy is measured, not assumed

> **key:** In sparse, high-dimensional data, every person is an outlier. A handful of rare facts, even noisy ones, is enough to find a record. Then the attacker sees the whole record.

**Quiz:** Why does the Netflix attack weight each movie by 1 / log(number of people who rated it)?
A. To normalise ratings between 1 and 5
B. Because matching on a rarely rated movie is much stronger evidence of identity than matching on a popular one
C. To make the algorithm faster
D. Because popular movies have more rating errors

*Answer:* B. Because matching on a rarely rated movie is much stronger evidence of identity than matching on a popular one. A match on a film that 40 people rated narrows the candidates far more than a match on a film that 200,000 people rated. The weight turns that intuition into a score, so rare items dominate.

**Quiz:** The best record scores 0.50, and the second best scores 0.48. The standard deviation of the scores is 0.10. With phi = 1.5, what does the algorithm conclude?
A. Match, since 0.50 is the highest
B. Match, since the gap is positive
C. The data is k-anonymous
D. No match: eccentricity is 0.2, so the best record does not stand out

*Answer:* D. No match: eccentricity is 0.2, so the best record does not stand out. (0.50 - 0.48) / 0.10 = 0.2, far below 1.5. The eccentricity test protects the attacker from false matches. The test declares a match only when one record clearly stands out.

## Lesson 5: Location traces and aggregate maps: Strava 2018

Location is the most identifying data that most apps collect. Where you sleep, work and run is a short list that few others share. Others can also observe that list easily from the outside.

Tiny example: two points usually identify one person in a city: "most nights near this house" and "most weekdays near this office". Add a third point (the gym at 6 am) and there is rarely any doubt.

**How few points it takes.** Yves-Alexandre de Montjoye and colleagues studied the mobile phone location data of one and a half million people over fifteen months. They published the study as *Unique in the Crowd* (Scientific Reports, 2013). The data gave each location hourly, at the resolution of the carrier's antennas. At that level, **four spatio-temporal points** (a place and a time each) were enough to uniquely identify 95 percent of individuals. Coarser data helped only slowly: uniqueness decayed about as the 1/10 power of the resolution.

For this reason, a GPS trace is personal data under the GDPR, even with every name removed. GDPR Article 4(1) names "location data".

**Case: the Strava global heatmap.** Strava, a fitness tracking app, released an updated global heatmap in November 2017. According to the company, the map came from 1 billion activities uploaded through September 2017, more than 3 trillion GPS points. In late January 2018, Nathan Ruser noticed that "US Bases are clearly identifiable and mappable" (*The Guardian*, 28 January 2018). Ruser is an analyst with the Institute for United Conflict Analysts.

In places such as Afghanistan, Djibouti and Syria, Strava's users appeared to be almost exclusively foreign military personnel. So their exercise loops traced the bases and routes in otherwise dark regions.

Strava suggested that military users opt out of the heatmap. In August 2018, Deputy Defense Secretary Patrick Shanahan issued a memo. The memo prohibited US Department of Defense personnel from using geolocation features in operational areas, unless commanders grant an exception. The memo cited the exposure of "personal information, locations, routines, and numbers of DoD personnel" (NPR).

**Animation: Distinct users per 1 km cell (simplified map)**
1. A city (top left) lights up with thousands of users per cell. There, the aggregate genuinely hides individuals: removing any one person changes nothing visible.
2. In the desert, one cell holds 25 users running the same laps. On the map it is faint next to the city, but its existence is the secret: someone exercises here every day.
3. A threshold of 10 distinct users per cell removes the lone hiker (bottom left) but keeps the base: 25 is above 10. Thresholds protect single people, not small groups.
4. Only removing sparse regions, requiring opt-in, or bounding each person's contribution and adding calibrated noise (lesson 10) changes what the map reveals about small groups.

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
*A minimum-users threshold, a common first defence. The threshold drops the single hiker but publishes the 25 people at the base.*

**Why aggregates leak.** An aggregate hides individuals only when two conditions hold. Each output must depend on many people, *and* the existence of the group must not itself be sensitive. A heatmap cell in a city mixes thousands of people, but a cell in a desert is a small, specific group. The release protected names but disclosed the location and routine of a **group**. LINDDUN (lesson 13) calls this disclosure linking through group profiling.

**Defences, in order of strength.**

1. Private by default. GDPR Article 25(2) requires that, by default, personal data are not made accessible to an indefinite number of people without the individual's intervention. That rule argues for opt-in, not opt-out, for a public map.
2. Exclude or blur sparse regions and the areas around homes.
3. Bound how much any one person contributes (one visit per cell per day, say), and add differential privacy noise (lesson 10).
4. Put any public aggregate of location data through an impact assessment (lesson 16). The assessment asks "what does this reveal in the emptiest places?"

**Defender's view.**

- Prevent: review aggregate releases at their sparsest points, not their busiest.
- Detect: before and after you publish, search your own output for isolated clusters, regular shapes and activity in low-population areas, as Ruser did.
- Respond: you cannot unpublish screenshots. So remove the layer quickly and publish what changed. Let affected groups (here, militaries) issue their own guidance, as the Pentagon memo did.

> **warn:** "It's only aggregate data" fails when the crowd is small. A count of 25 is not one person. But it is 25 identifiable people at a place that they did not mean to reveal.

**Quiz:** A team adds a rule: publish a heatmap cell only if at least 10 distinct users were there. Why does this rule not fix the Strava problem?
A. Ten is too high and hides useful data
B. Thresholds only work on encrypted data
C. GPS is too imprecise for thresholds to matter
D. A small group's presence in an otherwise empty place is itself the secret, and groups larger than the threshold still appear

*Answer:* D. A small group's presence in an otherwise empty place is itself the secret, and groups larger than the threshold still appear. The threshold stops single-person cells, but a base with 25 joggers passes it. The harm is the disclosure of the location and routine of a group. That harm needs opt-in, exclusion of sparse areas, or noise with bounded contributions.

**Quiz:** de Montjoye and colleagues found that four hourly, antenna-level points identify 95 percent of people. What does a coarser location resolution do?
A. Makes traces anonymous after one step
B. Reduces uniqueness only slowly, roughly as the 1/10 power of the resolution
C. Increases uniqueness
D. Has no effect

*Answer:* B. Reduces uniqueness only slowly, roughly as the 1/10 power of the resolution. The paper reports that uniqueness decays about as the 1/10 power of resolution. Coarser data helps, but not enough on its own. So location needs stronger tools than rounding.

## Lesson 6: k-anonymity: generalise and suppress so each person hides in a group

One answer to a unique combination of quasi-identifiers is to blur those columns until the combination is not unique. **k-anonymity** makes this idea precise. Latanya Sweeney's 2002 paper defines it. A release provides k-anonymity if the information for each person "cannot be distinguished from at least k-1 individuals whose information also appears in the release". The name is only the parameter: everyone hides in a group of at least k.

Tiny example: the two rows `(13053, 28, Flu)` and `(13068, 29, Heart)` are each unique on ZIP and age. Write them as `(130**, under 30)`, and they become identical on those columns. They now form a group of 2.

Three terms:

- An **equivalence class** is a set of records with identical quasi-identifier values after blurring. k is the size of the smallest class.
- **Generalisation** replaces a value with a less specific one: ZIP `13053` to `130**`, age 28 to the band `<30`, a date to a year.
- **Suppression** removes a value or a whole record. The target is typically an outlier that would need too much generalisation (the only 97-year-old in a region).

The sensitive attribute (here, the condition) stays unchanged, because researchers need that value.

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

**Choosing what to blur is the hard part.** k-anonymity protects only the columns that you declare as quasi-identifiers. Sweeney's definition assumes that the data holder can identify those columns. Every generalisation step loses detail that researchers wanted: age bands hide age effects, and 3-digit ZIPs merge towns. So tools search for the least generalisation that reaches the target k. The choice of k is a policy decision, usually written into a data sharing agreement.

Sweeney's paper also warns that releases that are each k-anonymous are still open to attack:

- **Unsorted matching**: if released rows keep the original row order, an attacker can line up two differently generalised releases row by row.
- **Complementary release**: a later release from the same data, generalised differently, can be joined to the first release. The join can undo the blurring.
- **Temporal attack**: data changes over time, and an attacker can combine releases of different versions.

**Predict:** A hospital publishes a 5-anonymous table in January (ages as 10-year bands, full ZIP). In March it publishes a different 5-anonymous table from the same patients (exact ages, 3-digit ZIP). Is the combination still 5-anonymous?

*Answer:* Not necessarily. This is Sweeney's **complementary release** attack. A join of the two releases can recover exact age *and* full ZIP for some patients, which undoes both generalisations. You must check each release against everything already published. That is why later lessons prefer guarantees that compose by design.

> **warn:** k-anonymity is a property of one table against one declared set of quasi-identifiers. It says nothing about columns you forgot or about other releases. It also says nothing about what the sensitive values in a class reveal.

> **key:** k-anonymity means that every combination of quasi-identifier values appears at least k times. You reach it by generalisation and suppression. Its strength depends entirely on two things: the right choice of quasi-identifiers, and every other release made from the same data.

**Quiz:** A table's equivalence classes have sizes 7, 5, 12 and 3. What k-anonymity does it satisfy?
A. k = 27, the total
B. k = 7, the first class
C. k = 3, the smallest class
D. k = 12, the largest class

*Answer:* C. k = 3, the smallest class. k is the guarantee for the person in the worst position. So k is the size of the smallest equivalence class: 3.

**Quiz:** Which change raises k without changing the sensitive column?
A. Encrypting the condition column
B. Adding a random row ID
C. Replacing exact birth dates with birth years
D. Sorting rows by ZIP code

*Answer:* C. Replacing exact birth dates with birth years. Generalisation of a quasi-identifier merges records into larger equivalence classes. Encryption does not change the quasi-identifiers. A row ID adds a unique column. Sorting by a quasi-identifier can even help the unsorted matching attack.

## Lesson 7: When k-anonymity fails: l-diversity and t-closeness

k-anonymity stops an attacker from finding *your row*. It does not stop them from learning *your secret*, because everyone in your equivalence class may share that secret.

Tiny example: you know that your neighbour is 26, lives in ZIP 47601 and is in a 3-anonymous hospital release. Their class `476**, 2*` has three rows, and all three say Heart. You never found their row, and you do not need to.

Ashwin Machanavajjhala, Daniel Kifer, Johannes Gehrke and Muthuramakrishnan Venkitasubramaniam (Cornell University) named two attacks. Their paper is *l-Diversity: Privacy Beyond k-Anonymity* (journal version in ACM TKDD, the Association for Computing Machinery's Transactions on Knowledge Discovery from Data, 2007).

- **Homogeneity attack**: the sensitive values in a class have too little diversity, as in the tiny example.
- **Background knowledge attack**: the attacker knows something that rules out values. In the authors' example, a person's ethnic background makes one condition in the class very unlikely. Only one plausible value remains.

Their fix is **l-diversity**. It requires that the sensitive values in every class are "well-represented" by at least l values. The name is the parameter, like k. The simplest version, *distinct* l-diversity, counts distinct values. Stronger versions use entropy (a measure of how evenly the values are spread).

Ninghui Li, Tiancheng Li and Suresh Venkatasubramanian (Purdue University and AT&T Labs) then showed that l-diversity is not enough either. Their paper is *t-Closeness* (ICDE 2007, the International Conference on Data Engineering).

- **Skewness attack**: suppose 1 percent of all patients test positive. A class that is half positive is 2-diverse, but it raises everyone in it from 1 percent to 50 percent. A class with 49 positive and 1 negative is also 2-diverse, and it implies 98 percent.
- **Similarity attack**: values can be distinct but close in meaning. If the three conditions in a class are three different stomach diseases, you learn that the person has a stomach problem.

**t-closeness** compares each class with the whole table. In each class, the distribution of the sensitive attribute must be within distance t of its distribution in the whole table. So the class teaches little beyond the population statistics.

The paper uses the Earth Mover's Distance: the least work needed to turn one distribution into the other by moving probability mass. When every pair of categories is equally far apart, this distance reduces to the formula below.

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

**The pattern to notice.** Each definition patched the previous attack. Each one is a *property of the published table*, checked against a model of what the attacker knows. The Netflix paper adds that all of them collapse on high-dimensional data (data with many columns per record). On such data, no useful generalisation makes records look alike. And none of them says what happens when a data holder releases the same data twice, or when someone combines it with a dataset you never imagined.

That gap is the motivation for differential privacy. Differential privacy is a guarantee about the *process* that produced the output. The guarantee holds whatever auxiliary data the attacker has, and it adds up predictably over many releases. These syntactic definitions (rules about the form of the published table) are still used in practice, for example in data sharing agreements and small-cell suppression rules. You need to know their failure modes to review such releases.

> **warn:** l-diversity and t-closeness reduce attribute disclosure (learning a person's sensitive value) in one table under one attacker model. They do not compose across releases. They give no guarantee against unanticipated background knowledge.

> **key:** k-anonymity protects against finding a row. l-diversity protects against learning a value because a class is uniform. t-closeness protects against a class whose distribution differs from the population. All three are properties of a table, not of the process. Differential privacy fills that gap.

**Quiz:** A class has 10 records: 9 'HIV positive' and 1 'HIV negative'. The whole table is 2 percent positive. Which property does this class satisfy, and why is it still a problem?
A. It fails k-anonymity because k must exceed 10
B. It satisfies t-closeness because both values appear
C. It is safe because no row can be identified
D. It is distinct 2-diverse, but membership raises the estimate from 2 to 90 percent (a skewness attack)

*Answer:* D. It is distinct 2-diverse, but membership raises the estimate from 2 to 90 percent (a skewness attack). Two distinct values make the class distinct 2-diverse. But the class distribution (90 percent) is far from the table's (2 percent), so t-closeness fails. If you know that someone is in the class, you know that they are very likely positive.

**Quiz:** All three conditions in an equivalence class are different, but all are cancers of the digestive system. Which attack does this enable?
A. Homogeneity
B. Unsorted matching
C. Similarity
D. Complementary release

*Answer:* C. Similarity. The values are distinct, so l-diversity holds. But the values are similar in meaning, so the attacker learns the category. Li, Li and Venkatasubramanian call this the similarity attack.

## Lesson 8: Differential privacy: a promise about one person

Lessons 2 to 7 judged a *published table* against attacks that someone thought of. Differential privacy (DP) judges the *process* that publishes the table, and DP makes one promise. Cynthia Dwork and Aaron Roth state the promise in their textbook *The Algorithmic Foundations of Differential Privacy*: "You will not be affected, adversely or otherwise, by allowing your data to be used in any study or analysis, no matter what other studies, data sets, or information sources, are available."

Tiny example: a survey reports "30.4 percent of respondents said yes". Suppose that number would come out almost equally likely whether or not you took part. Then the number reveals almost nothing about you, whatever else the reader knows.

Cynthia Dwork, Frank McSherry, Kobbi Nissim and Adam Smith gave the definition in 2006. Dwork and Roth credit the term "differential privacy" to Michael Schroeder.

- Two datasets are **neighbours** if they differ in the data of one individual (the wording of NIST SP 800-226, a guide from the US National Institute of Standards and Technology). Your record is in one dataset and not the other, or your record is changed.
- A **mechanism** $M$ is a randomised algorithm. It takes a dataset and returns a noisy answer.
- $\varepsilon$ (epsilon, the **privacy-loss parameter**) bounds how much the probability of any output may change between neighbours. A smaller $\varepsilon$ is more private.

$M$ is $\varepsilon$-differentially private if, for every pair of neighbours $x, y$ and every set of outputs $S$:

$$
\Pr[M(x) \in S] \le e^{\varepsilon} \, \Pr[M(y) \in S] + \delta
$$
*Dwork and Roth, Definition 2.4. With delta = 0 this is pure epsilon-DP. Delta allows a small probability of failure (lesson 10).*

**Reading $\varepsilon$.** The ratio of probabilities is at most $e^{\varepsilon}$. That bound is about 1.105 for $\varepsilon = 0.1$, 2.718 for $\varepsilon = 1$ and 148 for $\varepsilon = 5$. An observer who sees the output can multiply their odds that you were in the data by at most that factor. The bound holds whatever they knew beforehand. The prediction exercise at the end of this lesson works one example.

Three properties make DP an engineering tool rather than a one-off check (Dwork and Roth):

- **Post-processing**: anything computed from a DP output, without access to the data again, is still DP with the same $\varepsilon$. Rounding, plotting or training on the output costs nothing.
- **Composition**: mechanisms with $\varepsilon_1, \dots, \varepsilon_k$, run on the same data, are $(\sum \varepsilon_i)$-DP together. Privacy loss adds up, so you can budget it.
- **Group privacy**: for a group of k people, the bound becomes $k\varepsilon$.

**Animation: How much one person can shift the odds**
1. For one person (k = 1) the bound e^epsilon grows slowly at first: epsilon = 1 allows outputs to be up to 2.7 times likelier with you than without you.
2. Randomized response, below, sits at epsilon = ln 3, ratio exactly 3. Past epsilon of about 3 the ratio is 20 and the promise is weak.
3. Group privacy: for a household of 3 the bound is e^(3 epsilon). Data about families or repeated events needs this in mind (lesson 10's unit of privacy).

**The oldest DP mechanism is four decades older than DP.** Stanley L. Warner, a statistician, proposed *randomized response* in 1965. The method lets a survey ask an embarrassing question. Each respondent follows two steps:

1. Flip a coin. Tails: answer truthfully.
2. Heads: flip a second coin. Answer "Yes" for heads and "No" for tails.

Any single "Yes" may come from a coin, so each person has **plausible deniability**. Pr[Yes | truth Yes] is 1/2 + 1/4 = 3/4, and Pr[Yes | truth No] is 1/4. The ratio is 3, so the mechanism is $\ln 3$-differentially private (Dwork and Roth, Claim 3.5). The analyst still learns the population rate, because they can solve Pr[Yes] = p/2 + 1/4 for p.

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
*The code simulates 10,000 respondents with a true rate of 30 percent. It recovers the estimate from noisy answers that individually say almost nothing.*

**Predict:** In that survey the true 'yes' rate is 30 percent. You see that one respondent answered 'Yes'. How likely is it that their true answer is yes?

*Answer:* Use Bayes' rule (the chance of a cause given what you saw = chance of seeing it given that cause x prior chance of the cause / total chance of seeing it). Pr[truth Yes | answered Yes] = (3/4 x 0.3) / (3/4 x 0.3 + 1/4 x 0.7) = 0.225 / 0.4 = **0.5625**. Before you saw the answer, you believed 30 percent. Afterwards, you believe 56 percent. The odds moved from 0.43 to 1.29. That is exactly the factor of 3 that $\varepsilon = \ln 3$ allows, and no more.

> **warn:** DP does not promise that nobody can learn anything about you. If a study shows that smoking causes cancer, a smoker's insurer learns something. DP promises that the result would be about the same whether or not *your* data was in the study.

> **key:** Differential privacy is a property of the mechanism. Take any two datasets that differ in one person: every output is at most e^epsilon times likelier on one than on the other. The guarantee survives post-processing and any auxiliary data. Epsilons add up across releases.

**Quiz:** A mechanism is 0.5-DP. You run it three times on the same data and publish all three answers. What guarantee do the three answers together have?
A. 0.5-DP, since each answer is 0.5-DP
B. 0.167-DP, since the noise averages out
C. No guarantee at all
D. 1.5-DP, by composition

*Answer:* D. 1.5-DP, by composition. Basic composition adds the epsilons: 0.5 + 0.5 + 0.5 = 1.5. An average of the three answers is post-processing of that combined release. So the average is also 1.5-DP, not better.

**Quiz:** Why is randomized response ln 3-DP and not 0-DP?
A. Because the coins are not fair
B. Because the analyst can recover p
C. Because a true 'Yes' gives answer 'Yes' with probability 3/4 but a true 'No' gives it with probability 1/4, a ratio of 3
D. Because some people lie

*Answer:* C. Because a true 'Yes' gives answer 'Yes' with probability 3/4 but a true 'No' gives it with probability 1/4, a ratio of 3. The answer still depends on the truth: 3/4 versus 1/4. The worst-case ratio of 3 gives epsilon = ln 3. Recovery of the population rate is allowed, and it is the point of the mechanism.

## Lesson 9: The Laplace mechanism: calibrating noise, worked

Randomized response protects one bit per person. For numeric questions ("how many?", "what total?"), the standard tool adds random noise to the true answer. The noise scale depends on how much one person could change the answer.

Tiny example: "How many patients at this clinic have condition X?" The answer is 42 with Bob's record and 41 without it. Suppose you publish the exact count. Then anyone who also knows the count without Bob (from an earlier report, say) learns Bob's diagnosis. That subtraction is a **differencing attack**.

Now publish 42 plus noise that often moves the answer by several units. Then 41 and 42 become hard to tell apart.

**Sensitivity.** The $\ell_1$-sensitivity $\Delta f$ of a query $f$ is the most its answer can change between neighbouring datasets (Dwork and Roth, Definition 3.1). The name says $\ell_1$ because, for answers with several numbers, the measure adds up the absolute changes of each number. For a count, one person changes the answer by at most 1, so $\Delta f = 1$.

For a sum of salaries, one person could add any amount. So you first **clamp** each value to a range, say 0 to 100,000. Then $\Delta f$ = 100,000.

**The Laplace mechanism** (due to Dwork, McSherry, Nissim and Smith) adds noise from the Laplace distribution, with scale $b = \Delta f / \varepsilon$. The Laplace distribution is a symmetric two-sided exponential distribution. The mechanism is $\varepsilon$-DP (Dwork and Roth, Theorem 3.6).

$$
M(x) = f(x) + Y, \quad Y \sim \text{Lap}(b), \quad \text{Lap}(y \mid b) = \frac{1}{2b} e^{-|y|/b}, \quad b = \frac{\Delta f}{\varepsilon}
$$
*Noise scale grows with sensitivity and shrinks as epsilon grows. The variance is 2b squared.*

**Worked numbers.** Take a count query with $\Delta f = 1$ and $\varepsilon = 0.5$, so $b = 2$.

- At any output $z$, the density with Bob is $\frac{1}{4}e^{-|z-42|/2}$. Without Bob, the density is $\frac{1}{4}e^{-|z-41|/2}$. The two exponents differ by at most $|42 - 41|/2 = 0.5$. So their ratio is at most $e^{0.5} \approx 1.649$: the DP bound, at every point.
- Accuracy: for Laplace noise, $\Pr[|Y| > t] = e^{-t/b}$. Set this probability to 0.05, and you get $t = b \ln 20 \approx 5.99$. So 95 percent of released counts are within about 6 of the truth.

An error of six people is large for a count of 42 and negligible for a count of 42,000. DP works best on large aggregates.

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
*The code draws Laplace noise as the difference of two exponentials, a standard identity. The seed makes the run reproducible. Real systems need a vetted sampler (lesson 10).*

**Reading the run.** Without noise, the two counts differ by exactly 1, and the difference reveals Bob's diagnosis. With noise, the two released answers differ by -2.9. They are 36.0 and 38.8 as printed, and 35.96 and 38.83 unrounded. That difference would even suggest that the count *rose* when Bob was removed. The attacker can no longer tell.

**But both answers spent budget.** Each query was 0.5-DP, so the pair is 1.0-DP by composition. Suppose the attacker could ask the same question 1,000 times and average the answers. The noise would shrink, but composition says that the total $\varepsilon$ would be 500: no protection.

So a DP system keeps a **privacy budget** per dataset. The system charges each query its $\varepsilon$, and it refuses queries once the budget is spent. (Or it answers repeated questions from a cache, which is free post-processing.)

> **warn:** Never let users re-run a noisy query for free. Users can average repeated noisy answers, and composition counts every answer. Cache answers or charge each run to the budget.

> **key:** Laplace mechanism: add noise with scale sensitivity / epsilon. For counts, that scale is 1 / epsilon, and 95 percent of answers fall within about 3 / epsilon of the truth. Every query spends epsilon from a finite budget.

**Quiz:** You must release the average salary of 10,000 employees with epsilon = 1. You clamp salaries to 0 to 200,000 and release the noisy sum (the count is public). What Laplace scale do you use for the sum?
A. 1
B. 20
C. 200,000
D. 10,000

*Answer:* C. 200,000. The sensitivity of a clamped sum is the largest change one person can make: 200,000. Scale = 200,000 / 1. Then divide the noisy sum by 10,000 (post-processing). The result is the average, with noise of scale 20.

**Quiz:** An analyst asks for the same noisy count 100 times, each at epsilon = 0.1, and averages the answers. What is the privacy cost?
A. 0.1, because it is the same question
B. 10, because composition adds the epsilons
C. 0.001, because averaging reduces noise
D. Zero, because the answers are noisy

*Answer:* B. 10, because composition adds the epsilons. Each independent noisy answer spends 0.1, so 100 answers spend 10. The average improves accuracy exactly because it removes the protection. Serve repeats from a cache instead.

## Lesson 10: Differential privacy in real systems: units, trust and hazards

The definition says "neighbouring datasets differ in one individual". Real deployments go wrong in the gap between that sentence and the data. Three questions matter: what counts as one individual, who holds the raw data, and how the system computes the noise.

Tiny example: a coffee chain releases a DP count of pumpkin spice lattes sold in October. The chain treats each *sale* as the unit. A customer who bought 30 lattes changes the count by 30, not 1. So the guarantee for that customer is far weaker than the stated $\varepsilon$. NIST SP 800-226 uses this example.

**The unit of privacy.** NIST SP 800-226 (*Guidelines for Evaluating Differential Privacy Guarantees*, March 2025) calls this choice the **unit of privacy**. NIST lists the unit, together with $\varepsilon$, as the most direct measure of a guarantee's strength.

- **Event-level** (row-level) privacy treats neighbours as differing in one event. NIST names a privacy hazard here: event-level privacy "protects events, rather than people, and can result in surprisingly weak privacy guarantees".
- **User-level** privacy treats neighbours as differing in everything one person contributed.

The usual way to get user-level privacy is **bounding contributions**: keep at most k events per person (or per person per day). This bound multiplies the sensitivity by k. So the system needs more noise for the same $\varepsilon$, and you should choose k to keep most of the data.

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
*Bounding contributions: one heavy user logged 60 runs in this cell. The code keeps at most 3 runs per person. Then the count's sensitivity is 3, and the noise scale is 3 / epsilon.*

**Who you must trust.** NIST SP 800-226 compares deployment models:

- **Central model**: individuals send raw data to a **trusted curator**, who adds noise to answers. This model needs the least noise, but the curator must not be hacked or misused.
- **Local model**: each person randomises their own data before sending it, as in randomized response. So the curator is not trusted. The model needs much more noise for the same accuracy.
- **Shuffle model** and **secure computation**: intermediate designs. They spread noise or aggregation over several parties, so that no single curator sees raw data (lesson 15's secure aggregation is one building block).

A real local-model example is **RAPPOR** (Randomized Aggregatable Privacy-Preserving Ordinal Response). Úlfar Erlingsson and Vasyl Pihur (Google) and Aleksandra Korolova (University of Southern California) published it in ACM CCS 2014. RAPPOR applied randomized response to Bloom filters (compact bit arrays that represent a set of strings). Chrome used RAPPOR for opted-in users, about 14 million daily respondents. The goal was to learn the distribution of homepage settings, which malware often hijacks.

**Animation: Central vs local model: where the noise is added**
1. Central model: raw values flow to the curator, which adds noise once to each answer. Accurate, but the curator holds everything and must be trusted.
2. If the curator is breached or misused, the DP guarantee is meaningless: NIST's hazard is that trust assumptions must hold in the real world.
3. Local model: each person randomises on their own device. The curator only ever sees noisy reports, so a breach reveals little.
4. The price: noise is added once per person instead of once per answer, so local DP needs many more people for the same accuracy, which is why RAPPOR relied on millions of reports.

**Hazards that NIST SP 800-226 lists.** An engineer can check each one in a design review:

- **Large $\varepsilon$** "may not provide meaningful privacy". NIST sets no threshold, which is an open research question. NIST gives loose pointers: 0.1 is generally strong, and below 1 is reasonable. Above 1, you should evaluate the real risk of the release.
- **$\delta$ too large.** With $(\varepsilon, \delta)$-DP, a mechanism may release one person's full record and still qualify if $\delta > 1/n$. NIST's advice: set $\delta \le 1/n^2$.
- **Floating-point arithmetic.** Computers cannot represent every real number. Suppose the system adds noise to a floating-point value. The set of possible noisy outputs depends on the true value, so the output can leak that value. Ilya Mironov showed this in 2012. Do not write your own sampler.
- **Side channels** (indirect leaks) such as timing, and **trust assumptions** that do not match reality.

Use a maintained library such as OpenDP (an open-source project hosted at Harvard) or Google's open-source differential privacy libraries. These libraries handle sampling and accounting.

> **warn:** "We use differential privacy" is not a guarantee until you know three things: epsilon (and delta), the unit of privacy, and who sees the raw data. A large epsilon at event level with a trusted curator can protect very little.

> **key:** Check four things in every DP claim:
> 
> - its unit of privacy (event or user)
> - its trust model (central, local or in between)
> - its epsilon and delta (delta at most 1 / n squared)
> - its implementation (a vetted library, not hand-written noise)

**Quiz:** A DP analytics product counts page views per day at epsilon = 1, with each page view as the unit. One user views a sensitive page 50 times a day. What is the effective protection for that user's daily total?
A. epsilon = 1, as advertised
B. Stronger, because the user is lost in many views
C. Zero risk, because counts are aggregated
D. Much weaker: by group privacy about 50 x epsilon = 50, unless contributions are bounded

*Answer:* D. Much weaker: by group privacy about 50 x epsilon = 50, unless contributions are bounded. Event-level privacy protects one view. Fifty views from one person behave like a group of 50, so the bound becomes about 50 epsilon. If you bound views per user per day, you restore a user-level guarantee at the cost of more noise.

**Quiz:** Why does the local model need more people than the central model for the same accuracy?
A. Because local devices are slower
B. Because local DP uses a larger epsilon
C. Because every person adds their own noise, so the noise in a total grows with the number of people instead of being added once
D. Because the curator discards local reports

*Answer:* C. Because every person adds their own noise, so the noise in a total grows with the number of people instead of being added once. In the central model, the curator adds noise once to the aggregate. In the local model, each report is noisy, and those noises accumulate in the total. So only very large populations give useful estimates.

## Lesson 11: Case: the 2020 US Census adopts differential privacy

A national census publishes billions of numbers from one confidential dataset. These numbers are counts by block, age, sex, race and ethnicity, in table after table. Each table looks harmless. Together, the tables can form a system of equations. The only solution to those equations can be the confidential records.

Tiny example: one block has three residents. The tables say: 2 females and 1 male, mean female age 24, mean male age 42, and median age of everyone 30. The code checks every possible combination of ages.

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
*A reconstruction by brute force on made-up tables. Real attacks use integer programming over many tables. Integer programming solvers search for whole-number values that satisfy many equations at once. The principle is the same.*

Exactly one block fits: a female aged 18, a female aged 30 and a male aged 42. Nobody published microdata (records about individuals), yet the records came back.

Irit Dinur and Kobbi Nissim proved in 2003 that this result is general. Suppose a system answers too many queries too accurately, with error well below the square root of the number of people. Then an attacker can reconstruct almost the whole database. Dwork and Roth call the consequence the **Fundamental Law of Information Recovery**: "overly accurate answers to too many questions will destroy privacy in a spectacular way."

**The Census Bureau tested its own 2010 data.** Abowd and colleagues ran a simulated attack (posted 2023, published 2025). Bureau researchers reconstructed person records for block, sex, age, race and ethnicity. They used only the published 2010 tables.

They report these results:

- The attack reconstructed 97 million person records exactly, with provable certainty. These records were every resident in 70 percent of all census blocks.
- Within those perfectly reconstructed blocks, an attacker could correctly infer the race and ethnicity responses of 3.4 million vulnerable population uniques, with 95 percent accuracy. A vulnerable population unique is a person whose race and ethnicity differ from the most common one in their block.

People debate the result. Krish Muralidhar [argued](https://arxiv.org/abs/2205.03939) in 2022 about the Bureau's earlier presentation of the attack. Their argument: a practically infinite number of reconstructions fit the tables, so claims based on one reconstruction are suspect.

As a reviewer, notice both points. Reconstruction works on toy blocks for certain. How far reconstruction scales is an empirical question.

**What changed.** The 2010 census and earlier ones protected data mainly by **swapping** (exchanging records between areas). The Bureau's June 2021 press release gives the reason for the change. Recent research confirmed that modern computing had rendered those methods ineffective against reidentification attacks. The Bureau's TopDown Algorithm paper adds a second problem. The Bureau cannot publish the parameters and details of swapping without compromising the protection.

The 2020 **Disclosure Avoidance System** (DAS) uses the **TopDown Algorithm**. The algorithm works in two stages:

1. It computes noisy versions of key queries, called **measurements**. It works down the geographic hierarchy, from the nation through states to blocks. It accounts for privacy loss with zero-concentrated DP, a variant of the definition in lesson 8.
2. It post-processes the measurements into one consistent record-level file. This step also uses a few **invariants**: values that the Bureau decided, as policy, to exclude from the privacy accounting. The Bureau produces all the tables from this file.

The privacy-loss budget is public.

**Animation: From demonstration data to the final privacy-loss budget**
1. October 2019: first 'beta' version of the DAS released so data users can test it on 2010 data.
2. 2020: demonstration data products in May, September and November, each followed by feedback from data users and outside experts.
3. April 2021: demonstration data with a total epsilon of 12.2. Users report accuracy problems for tribal areas and other small geographies.
4. 9 June 2021: the Data Stewardship Executive Policy Committee sets the production budget at epsilon 19.61 for the redistricting data, ahead of delivery to states by 16 August.

**The numbers.** The June 2021 settings apply to the redistricting data. This data is the PL 94-171 product, named after Public Law 94-171 of 1975, which requires it. States use it to draw voting districts.

The settings gave a total privacy-loss budget of $\varepsilon = 19.61$: 17.14 for the persons file and 2.47 for housing units. The parameter that the Bureau budgets with is the zero-concentrated DP parameter ($\rho = 2.63$ in total). Each epsilon figure is an $(\varepsilon, \delta)$ conversion of that parameter, at $\delta = 10^{-10}$. The Bureau allocated the increase over April's 12.2 mainly to two kinds of counts: total population, and race by ethnicity. These counts are at the block group level and above.

By lesson 8's arithmetic, $e^{19.61}$ is a very large ratio. So the guarantee for any single statistic is weak in the worst case. The Bureau chose the value after years of accuracy feedback. The value is public, so people can debate it. Swapping never allowed that debate.

**Animation: Privacy-loss budget (epsilon) for 2020 redistricting data**
1. The final budget splits into 17.14 for persons and 2.47 for housing units, summing to 19.61 by composition.
2. Compared with April's 12.2 the final budget is higher, meaning less noise and more accuracy, spent mainly where data users found errors.

> **warn:** A published epsilon is a starting point for review, not a verdict. Ask three questions:
> 
> - What is the unit of privacy?
> - How does the release split the budget across tables and geographies?
> - What error can users tolerate?
> 
> The Census case shows that privacy and accuracy are both political choices as well as technical ones.

> **key:** Many accurate statistics from one dataset can reconstruct that dataset. This is Dinur and Nissim's result, the Fundamental Law of Information Recovery. The 2020 Census answered with a public, budgeted epsilon instead of secret swapping. The Bureau traded some accuracy for a guarantee that people can reason about.

**Quiz:** The 2010 Census published only aggregate tables. Why could the tables still leak individual records?
A. The tables were sent unencrypted
B. Swapping published the original records
C. The tables included names
D. Many exact, overlapping tables form a system of constraints that only a few (sometimes one) sets of records satisfy

*Answer:* D. Many exact, overlapping tables form a system of constraints that only a few (sometimes one) sets of records satisfy. Each exact table is a constraint. Enough constraints pin down the records, as the three-person block shows. Noise with a budget limits how much the constraints can reveal. The other options do not explain the leak: the tables were aggregates, with no names and no original records.

**Quiz:** The persons file used epsilon 17.14 and the housing file used 2.47. By basic composition, what is the guarantee for the release as a whole?
A. 17.14, the larger one
B. 19.61, the sum
C. 9.8, the average
D. 2.47, the smaller one

*Answer:* B. 19.61, the sum. Epsilons of mechanisms on the same population add: 17.14 + 2.47 = 19.61. This sum is the total budget that the Bureau announced. The larger value alone is wrong, because each file spends part of the budget.

## Lesson 12: Designing for less: data minimisation and purpose limitation

Every technique so far tries to make data safer to use or publish. The strongest privacy control comes earlier: do not collect, keep or pass on data that the purpose does not need. Data that does not exist cannot be linked, reconstructed, subpoenaed or breached.

Tiny example: a running app shows each user their own routes and the city where they run. Analytics wants "how many runs per city per week". Analytics does not need routes. So the analytics pipeline should never receive routes. Telling the pipeline not to look at them is not enough.

[GDPR Article 5(1)](https://gdpr-info.eu/art-5-gdpr/) makes two of its principles into design requirements:

- **Purpose limitation** (5(1)(b)): personal data must be "collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes".
- **Data minimisation** (5(1)(c)): "adequate, relevant and limited to what is necessary in relation to the purposes for which they are processed".

[Article 25](https://gdpr-info.eu/art-25-gdpr/) turns these principles into engineering duties:

- **Data protection *by design*** (25(1)): implement measures, such as pseudonymisation, that put principles like minimisation into effect. The duty applies both when you design the system and during processing.
- **Data protection *by default*** (25(2)): by default, process only the data necessary for each specific purpose. The duty covers the amount you collect, the extent of processing, the storage period and accessibility.

**Design patterns that implement these principles**, cheapest first:

1. **Do not collect.** Ask, field by field, which purpose needs the field. A birth year often does the job of a birth date.
2. **Coarsen at the edge.** Reduce precision where data enters. For analytics, use the city instead of GPS. Use a /24 network prefix instead of a full IP address, and an age band instead of an age.
3. **Compute where the data lives.** Send a result ("3 runs this week") instead of the raw data, or aggregate on the device.
4. **Separate identity from content.** Keep the account table apart from activity data. Join them by a pseudonym whose key only one service holds.
5. **Bind data to purposes in code.** Tag fields with the purposes you collected them for. Enforce the tags at the access layer.
6. **Private by default.** New features start with the least sharing. Users opt in.

The Security course *Data security: classification, DLP, databases and insider risk* covers the time dimension, **storage limitation** (Article 5(1)(e)). It builds storage limitation with retention schedules, deletion jobs and legal holds.

```
# Vulnerable: the analytics job reads whole user rows "for flexibility"
def weekly_city_report(db):
    rows = db.execute("SELECT * FROM users JOIN runs USING (user_id)").fetchall()
    # every route, email and IP now sits in the analytics environment,
    # its logs and its notebooks, for a report that only needs city counts
    ...
```
*The common failure: a document states the purpose, but the code pulls everything. Review cannot see any new use of those copies.*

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
*Fixed: fields carry the purposes we collected them for, and the access layer refuses other purposes. The code also coarsens the IP before storage.*

**Why the fix works.** The check sits in the one function that every pipeline must call. So a new use of a field needs a schema change that a reviewer sees, instead of a quiet query. The code coarsens the IP at collection, so the full address never reaches storage. No later bug or request can expose the full address.

**The limit of the fix.** A code-level check only binds code that uses the check. Back the check with database permissions, so the analytics role physically cannot read the routes table. This is least privilege, from *Thinking like an attacker: threat models and security principles*. Also keep logs of who read what, for which declared purpose.

**Animation: Before and after: what reaches analytics**
1. Before: analytics reads accounts and raw routes. Emails and GPS traces are copied into a system whose purpose needs neither.
2. Pattern 5: the access layer refuses route reads for the analytics purpose, and database grants back it up.
3. Pattern 3: the app sends a weekly summary (city, run count) instead. Analytics gets exactly what the report needs and nothing to leak.

> **warn:** "We might need it later" is not a purpose. Data collected without a specified purpose fails GDPR Article 5(1)(b). That data becomes an unreviewed liability in every copy.

> **key:** Minimise by architecture:
> 
> - Collect less.
> - Coarsen at the edge.
> - Compute on the device.
> - Separate identity from content.
> - Enforce purposes in the access layer and in database grants.
> - Default to the least sharing.

**Quiz:** A product team wants to store full birth dates 'to personalise birthday offers'. The offer only needs the month. What does data minimisation imply?
A. Store the full date but encrypt it
B. Store the full date and delete it after one year
C. Store only the birth month, since the purpose does not need more
D. Ask users for consent to store the full date

*Answer:* C. Store only the birth month, since the purpose does not need more. Minimisation means limited to what is necessary for the purpose. The month achieves the purpose. The full date is a strong quasi-identifier with no use here. Encryption or consent do not make unnecessary data necessary.

**Quiz:** Why is a purpose check in application code not enough on its own?
A. Because Python is not secure
B. Because the check does not bind anyone with direct database access, or code that bypasses the access function
C. Because purposes cannot be expressed in code
D. Because the GDPR forbids code checks

*Answer:* B. Because the check does not bind anyone with direct database access, or code that bypasses the access function. The check binds only the callers that use it. Database grants that physically deny the analytics role access close the bypass, together with access logs. The other options are wrong: code can express purposes, and the problem is not the language.

## Lesson 13: Privacy threat modelling with LINDDUN

You already threat-model with STRIDE over a data flow diagram (*Thinking like an attacker: threat models and security principles*). STRIDE's six categories are violations of security properties. So STRIDE misses harms that need no security failure, such as a public map that reveals a routine. **LINDDUN** is the privacy counterpart. The DistriNet research group at KU Leuven, Belgium, created LINDDUN and publishes it free at linddun.org.

Tiny example: a read receipt in a chat app is a feature in STRIDE terms, because it supports non-repudiation. In LINDDUN terms, the read receipt is a threat. It is evidence that a person opened a message, The person may not be able to deny that they opened it.

The name is an acronym of its seven threat types. linddun.org defines them as follows:

- **Linking**: learning more about an individual or a group by associating data items or user actions, even without knowing who they are.
- **Identifying**: learning the identity of an individual, through leaks, deduction or inference.
- **Non-repudiation**: being able to attribute a claim or action to an individual, losing their plausible deniability.
- **Detecting**: deducing someone's involvement by observation; merely knowing that data exists can be enough.
- **Data disclosure**: excessively collecting, storing, processing or sharing personal data.
- **Unawareness and unintervenability**: insufficiently informing, involving or empowering individuals in the processing of their data.
- **Non-compliance**: deviating from security and data management best practices, standards and legislation.

Two letters invert security thinking.

**Non-repudiation** is a security *goal* in STRIDE and a privacy *threat* in LINDDUN. LINDDUN's own guidance notes that the two need not conflict. The reason: a part of a system that requires non-repudiation for security should not need deniability for the same data. Decide per data flow which property applies. An audit log of administrator actions should be non-repudiable. A whistleblowing channel should not.

**Detecting** needs no content at all. linddun.org lists three sources: observing communication flows, application side effects (temporary files) and system responses. One example of a system response is a service that reveals that a record exists. Picture a sign-up form on a sensitive service, such as a clinic or a dating site. The form answers "this email is already registered". That answer tells anyone that a person uses the service.

**Animation: LINDDUN over the running app's data flow diagram**
1. The diagram you would draw for STRIDE: an external entity, processes, a store and flows. LINDDUN walks the same elements with privacy threat types.
2. Linking and identifying: traces in the store link all of one runner's activity, and a trace that starts and ends at one house identifies its owner.
3. Detecting: the public map reveals that someone exercises in an empty area at all. Non-repudiation: a timestamped trace is evidence of where a person was.
4. Data disclosure: the followers feed posts full maps by default, including the start point at home. Unawareness: runners may not know their routes feed the public map.
5. Non-compliance: no impact assessment was done for the public map, and deletion does not reach map tiles. Each badge becomes a threat entry with a mitigation.

**From threats to mitigations.** Each threat gets an entry, like a STRIDE finding. The fixes come from the privacy patterns of lesson 12 and the techniques of lessons 6 to 11:

- Linking and identifying in the store: by default, hide the first and last few hundred metres of each trace. Separate account identity from traces.
- Detecting through the map: make the map opt-in only. Exclude sparse areas. Bound contributions per person and add DP noise.
- Data disclosure in the feed: make activity posts private by default, with clear controls.
- Unawareness: give a plain explanation at the point of collection. Add a switch that truly removes the data from the map.
- Non-compliance: run an impact assessment (lesson 16) before launch.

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
*A threat register entry in YAML. The format is illustrative. LINDDUN does not mandate a format.*

**Lean or thorough.** linddun.org offers several methods:

- **LINDDUN GO** is a card deck for a lean, workshop-style session. Each card describes a threat to look for.
- More systematic flavours walk every element of the data flow diagram against threat trees.

Teams new to privacy threat modelling usually start with GO cards at design review.

> **warn:** Do not treat LINDDUN as a compliance checklist. Its value is the same as the value of STRIDE. You ask of each element and flow: "how could this hurt the people in the data?" You ask before the team fixes the design.

> **key:** LINDDUN stands for Linking, Identifying, Non-repudiation, Detecting, Data disclosure, Unawareness and unintervenability, and Non-compliance. Apply LINDDUN to the same data flow diagram as STRIDE. LINDDUN finds harms that need no attacker and no security failure.

**Quiz:** A mental health app has a password reset page. For unknown emails, the page says 'No account found for this email'. Which LINDDUN threat type does this response most directly create?
A. Data disclosure
B. Non-compliance
C. Unawareness
D. Detecting

*Answer:* D. Detecting. The response reveals whether a person has an account at all. On a mental health service, that fact is sensitive. The threat is detecting through system responses. A uniform response ('If an account exists, we sent an email') removes the threat. Data disclosure is the tempting answer, but the page does not collect or share extra personal data. The harm comes from what the response lets an observer deduce.

**Quiz:** Why is non-repudiation a threat in LINDDUN when it is a security goal in STRIDE?
A. LINDDUN disagrees with STRIDE about logging
B. Because for users, undeniable evidence of what they did or said can harm them, for example read receipts or signed records of a vote
C. Because non-repudiation requires encryption
D. Because GDPR forbids audit logs

*Answer:* B. Because for users, undeniable evidence of what they did or said can harm them, for example read receipts or signed records of a vote. Evidence that protects a system, such as an admin audit log, can harm an individual where deniability matters. The designer decides per flow which property applies. LINDDUN does not reject logging: an admin audit log should stay non-repudiable.

## Lesson 14: Private set intersection: comparing lists without sharing them

Many features need the overlap of two sets that different parties hold. Which of my contacts use this app? Is my password in a breach corpus? Which of our customers are also on a partner's list? The naive way sends one whole list to the other side.

**Private set intersection** (PSI) protocols let two parties learn the common items, and nothing more about each other's sets. PSI is one of the **privacy-enhancing technologies** (PETs). PETs are techniques that let you use data for a purpose while revealing less of it. Lesson 15 covers another PET.

Tiny example: Ana's phone has 300 contacts. The messaging server has millions of registered numbers. Ana should learn which of those 300 contacts are registered. The server should not learn Ana's address book.

**Why hashing is not enough.** Signal's 2017 post on contact discovery describes its older design. The app sent truncated SHA-256 hashes of every phone number in the address book, and the server returned the matches. Lesson 3 showed that phone numbers are a small space. So the server, or anyone who breaks into it, can invert the hashes.

Signal's answer at the time was not a PSI protocol. It was an **enclave**: isolated hardware memory. Contact discovery runs inside Intel SGX (Software Guard Extensions). Clients use **remote attestation** to verify that the enclave runs the published code. Only then do they send their contacts.

The post lists private set intersection among the options that did not work for Signal at its scale. Both approaches move trust off the operator. They differ in what you must trust instead.

**PSI from Diffie-Hellman.** Recall from *Cryptography for engineers* that exponentiation modulo a prime commutes: $(g^a)^b = (g^b)^a$. Replace $g$ with the hash of an item. Then each party's secret exponent becomes a **blinding** key. The protocol has three steps:

1. Ana sends $H(x)^a$ for each of Ana's items. The server cannot undo $a$.
2. The server raises each value to $b$, giving $H(x)^{ab}$. It returns them in the same order. It also sends its own items as $H(y)^b$.
3. Ana raises the server's values to $a$, giving $H(y)^{ba}$. Equal items give equal values. So Ana sees which positions match.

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
*Simplified: the code uses a Mersenne prime group and a plain hash for readability. Real deployments use elliptic curve groups and hash-to-curve functions.*

**What PSI hides and what it does not.** Each side learns the size of the other's set. Ana learns the intersection. A dishonest client could put a guess ("is my ex registered?") into its set. So deployments cap set sizes and rate-limit queries.

Also, when the server's set is huge, sending all of $H(y)^b$ is impractical. So real systems combine PSI with bucketing.

**Case: Google's Password Checkup.** Kurt Thomas and colleagues at Google and Stanford built a breach alerting protocol (the USENIX Security Symposium, 2019). The protocol covers more than 4 billion breached usernames and passwords. It works in three steps:

1. The client hashes the credential with Argon2, a deliberately slow password hash.
2. The client sends a short hash prefix. The prefix places the credential in a large **anonymity set** (a k-anonymity bucket).
3. The two sides compare blinded values, using the commutative property of elliptic curve Diffie-Hellman. This step is a PSI.

The team ran a Chrome extension study with nearly 670,000 users and 21 million logins. In that study, 1.5 percent of logins used breached credentials. Also, 26 percent of warnings led users to change to a new password.

> **warn:** PSI reveals set sizes and the intersection. PSI cannot stop a party from choosing what goes into its own set. Cap sizes and rate-limit. Log query volumes per client to detect enumeration.

> **key:** Diffie-Hellman PSI works because blinded exponentiation commutes: H(x)^(ab) = H(x)^(ba). Each side blinds with a secret that it never reveals. So only matching items line up. Hashing alone is not PSI, because an attacker can invert hashes of small identifier spaces.

**Quiz:** In the DH-PSI protocol, why can the server not learn Ana's contacts from H(x)^a?
A. Because H(x)^a is encrypted with TLS
B. Because the server deletes the values
C. Because SHA-256 cannot be inverted
D. Because it can hash any guessed number, but comparing H(guess) with H(x)^a needs Ana's secret a, and finding a from the values it sees is a discrete logarithm problem

*Answer:* D. Because it can hash any guessed number, but comparing H(guess) with H(x)^a needs Ana's secret a, and finding a from the values it sees is a discrete logarithm problem. The server could hash every phone number. But the server cannot compare those hashes to H(x)^a without knowing a. That difference separates PSI from plain hashing, because a server can test guesses against plain hashes. SHA-256 alone does not help here: the space of phone numbers is small.

**Quiz:** Which of these does a basic PSI protocol still reveal?
A. Nothing at all
B. The other party's full set
C. The sizes of the two sets, and the intersection to the receiving party
D. The other party's secret exponent

*Answer:* C. The sizes of the two sets, and the intersection to the receiving party. The number of blinded values shows each set size. The receiving party learns the common items by design. Padding sets and rate limits reduce what these facts leak.

## Lesson 15: Secure aggregation: a server that learns only the sum

Some systems need only a total over many users. One example is the sum of model updates in federated learning (training a shared model while data stays on phones). Another is a count of how many users saw a crash. **Secure aggregation** lets a server compute the sum of users' values without seeing any individual value.

Tiny example: three phones hold 5, 3 and 9. The server should learn 17 and nothing else. Suppose each phone adds a random-looking mask, and the masks cancel when added up. Then the server sees three random numbers that sum to 17.

Keith Bonawitz and colleagues at Google described a practical protocol: *Practical Secure Aggregation for Federated Learning on User-Held Data* (2016, with a full paper in 2017). Its first step is **masking with one-time pads**. Recall from *Cryptography for engineers* that a random pad hides a value perfectly. The masking works like this:

- Each pair of users $u < v$ agrees on a random value $s_{u,v}$.
- User $u$ adds $s_{u,v}$ for every partner with a higher id. User $u$ subtracts the pair value for every partner with a lower id. All arithmetic is modulo $R$.
- Each pair's value appears once with a plus and once with a minus. So in the server's sum, the pair values cancel.

$$
y_u = x_u + \sum_{v > u} s_{u,v} - \sum_{v < u} s_{v,u} \pmod R, \qquad \sum_u y_u = \sum_u x_u \pmod R
$$
*One user adds each pair secret and the other user subtracts it. In the full protocol, pairs derive s from a Diffie-Hellman key agreement and a pseudorandom generator.*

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
*Three phones, modulus 1000. The server sees 854, 317 and 846. These values reveal nothing on their own. Their sum mod 1000 is the true total, 17.*

**Animation: Pairwise masks cancelling in the sum (mod 1000)**
1. Phones 1, 2 and 3 hold 5, 3 and 9. Pairs agreed secrets: s12 = 243, s13 = 606, s23 = 557.
2. Net masks: phone 1 adds 243 + 606 = 849; phone 2 adds 557 and subtracts 243, so 314; phone 3 subtracts 606 + 557, so -1163.
3. Each phone sends value plus mask mod 1000: 854, 317, 846. Each looks uniformly random to the server.
4. The masks sum to 849 + 314 - 1163 = 0, so 854 + 317 + 846 = 2017, which is 17 mod 1000: the true total, and only the total.

**Predict:** Phone 3 loses its connection before sending. The server adds the two values it received. What does the server get?

*Answer:* 854 + 317 = 1171, which is 171 mod 1000: garbage. The masks that phones 1 and 2 share with phone 3 (606 and 557) no longer cancel. The protocol must survive users who drop out. The next step does that job.

**Dropouts and a dishonest server.** The paper adds two refinements:

- **Secret sharing for dropouts.** Each user splits its mask secrets with **Shamir's secret sharing** and gives shares to the others. In Shamir's scheme (Adi Shamir, 1979), a secret splits into n shares: any t of them rebuild the secret, but fewer reveal nothing. If a user drops out, the survivors send shares. The server then rebuilds that user's pair masks and removes them.
- **Double masking.** Secret sharing creates a risk. A server could falsely claim that an honest user dropped out, collect the shares, and unmask that user's value. So each user also adds a second, self-chosen mask $b_u$, also secret-shared. For each user, an honest participant releases shares of either the pair masks (user dropped) or $b_u$ (user survived), never both.

Pair secrets come from a Diffie-Hellman key agreement, expanded with a pseudorandom generator. So each user only shares one key instead of one secret per partner.

**What secure aggregation does not protect.** The server still learns the sum, and a sum can reveal a person. With two contributors, each contributor can subtract their own value and learn the other value. So production systems take two steps:

- They set a minimum number of contributors per round.
- They add differential privacy noise to the sum when the output itself must not reveal any one user (lesson 10's secure computation trust model).

Related tools:

- **Homomorphic encryption** lets a server compute on ciphertexts without decrypting them, at a higher computational cost.
- **Trusted execution environments**, such as Signal's enclave in lesson 14, move trust to hardware and its attestation instead.

> **key:** Secure aggregation has three parts:
> 
> - Pairwise masks that cancel in the sum hide each value from the server.
> - Secret sharing handles dropouts.
> - Double masking stops a server from faking dropouts.
> 
> The protocol still reveals the total. So require many contributors, and add DP noise when the total must not identify anyone.

**Quiz:** In the pairwise masking scheme, why does the server learn nothing from a single masked value y_u?
A. Because y_u includes uniformly random pair secrets the server does not know, which act as a one-time pad on x_u
B. Because y_u is encrypted with TLS
C. Because the server deletes y_u after summing
D. Because x_u is always small

*Answer:* A. Because y_u includes uniformly random pair secrets the server does not know, which act as a one-time pad on x_u. Adding a uniformly random value mod R is a one-time pad: y_u is uniformly distributed whatever x_u is. Only the sum, where the pads cancel, carries information.

**Quiz:** A round of secure aggregation has exactly two participants. One of them is curious. What can that participant learn?
A. The other participant's exact value, by subtracting their own from the published sum
B. Nothing, secure aggregation hides all inputs
C. Only the other participant's mask
D. Only the number of participants

*Answer:* A. The other participant's exact value, by subtracting their own from the published sum. Secure aggregation hides inputs from the server, not from the meaning of the output. With two inputs, the sum minus your own value is the other value. That is why systems use minimum cohort sizes and DP noise on the output.

## Lesson 16: Data protection impact assessments that change the design

A **DPIA** (data protection impact assessment) is the privacy counterpart of a security design review. It is a documented assessment that you do *before* processing starts. It records what could go wrong for the people in the data, and what the design does about each risk. A good DPIA changes the design. A bad one describes a finished system.

Tiny example: the team plans to launch the public heatmap. Before launch, they write down what the heatmap does and why it is needed. They also record who could suffer harm and how, and which mitigations reduce each risk. The lesson 13 threat list feeds directly into the DPIA.

**When a DPIA is required.** GDPR Article 35(1) sets the rule. Some processing, "in particular using new technologies", is likely to result in a high risk to the rights and freedoms of natural persons. For that processing, the controller must assess its impact **before the processing starts**. The controller is the organization that decides why and how personal data is processed. Article 35(3) makes a DPIA mandatory for:

- systematic and extensive evaluation of personal aspects by automated processing, including profiling, that is the basis for decisions with legal or similarly significant effects;
- large-scale processing of special categories of data (such as health) or of criminal convictions data;
- systematic monitoring of a publicly accessible area on a large scale.

The Article 29 Working Party was the EU regulators' group set up under Article 29 of the earlier Data Protection Directive 95/46/EC. Its guidelines WP248 (revised October 2017) gave nine criteria. The group wrote that processing that meets two of the criteria requires a DPIA in most cases. Sometimes processing that meets only one criterion requires a DPIA too.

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
*A screening helper that uses the WP248 criteria. Deciding which criteria a feature meets is a judgement. The code only makes the judgement explicit and keeps a record of it.*

**What a DPIA must contain.** Article 35(7) lists the minimum content:

1. a systematic description of the processing and its purposes;
2. an assessment of the **necessity and proportionality** of the processing in relation to those purposes (could less data or a less intrusive method meet the purpose?);
3. an assessment of the risks to the rights and freedoms of **data subjects** (the people the data is about);
4. the measures that address those risks, including safeguards and security measures.

The controller must ask its data protection officer (DPO) for advice, where the controller has designated one (35(2)). Where appropriate, the controller must also seek the views of data subjects or their representatives (35(9)). Sometimes the DPIA shows a high risk that the controller's measures do not reduce. Then Article 36 requires **prior consultation** with the supervisory authority before processing. The authority has up to eight weeks to give written advice, and can extend this period by six weeks.

**A practical process.** The ICO (Information Commissioner's Office) is the UK regulator. Its DPIA guidance has seven steps:

1. Decide whether a DPIA is needed.
2. Describe the processing.
3. Consider consultation.
4. Assess necessity and proportionality.
5. Identify and assess risks.
6. Identify measures to mitigate the risks.
7. Conclude and record the outcome.

The ICO notes that this guidance is under review after the UK's Data (Use and Access) Act 2025, which amends UK data protection law. Teams usually score each risk by the likelihood and severity of harm *to individuals*. The grid is the same as in a security risk register, but the victim is different.

**Animation: Heatmap DPIA: risk scores before and after measures (illustrative)**
1. Before measures, scored 1 to 3 for likelihood and severity of harm to people. Revealing a group's location (the Strava case) is likely and severe: 9.
2. Opt-in by default, excluding sparse regions and bounding contributions with DP noise cut the group-location likelihood to 1: score 3.
3. Hiding route start and end points by default cuts the home-address risk; separating identity from traces cuts re-identification; a clear notice cuts unawareness.
4. Residual risks are recorded and signed off. Severity often stays high (location harms are serious); the measures work on likelihood. If any stayed high, Article 36 consultation would apply.

> **warn:** Some DPIAs miss the point: one written after launch, or one whose risk section lists only security threats to the company. A DPIA must happen before processing. It must assess necessity and score harm to the individuals in the data.

> **key:** DPIA: required before processing that is likely to be high risk (GDPR Art. 35). Under WP248, meeting two of the nine criteria usually means a DPIA is needed. A DPIA must describe the processing, test necessity and proportionality, assess risks to people and record measures. If a high risk stays unmitigated, the controller must consult the regulator first (Art. 36).

**Quiz:** A team launches a feature. Three months later, they write a DPIA 'for the file'. What is the main problem?
A. Lawyers must write every DPIA
B. A DPIA expires after three months
C. Only regulators may write a DPIA
D. Article 35 requires the assessment before the processing, so its findings can still change the design

*Answer:* D. Article 35 requires the assessment before the processing, so its findings can still change the design. The duty applies before processing starts. The goal is to change the design while a change is still cheap. A DPIA written after launch can still help, but the launch did not comply with Article 35.

**Quiz:** Under Article 35(7), which question belongs in a DPIA but not in a typical security review?
A. Is the data encrypted at rest?
B. Which CVEs affect the servers?
C. Is this processing necessary and proportionate to its purpose, or would less data do?
D. Is multi-factor authentication enabled?

*Answer:* C. Is this processing necessary and proportionate to its purpose, or would less data do?. Necessity and proportionality ask whether the processing should happen at this scale at all. Encryption, patching and MFA are security measures. A DPIA may list them, but they do not answer that question.

## Lesson 17: Rights in code: access and erasure across every copy

Privacy law gives people rights over their data. Each right is an engineering requirement on every system that holds the data. Two rights hurt most if the architecture ignores them: access (give me a copy of everything you hold about me) and erasure (delete it).

Tiny example: a user asks you to delete their data. Their row disappears from the accounts table. But their runs stay in object storage, and their pseudonym stays in analytics. Their email stays in five support tickets, and their data stays in last night's backup. The team has answered the request, but has not fulfilled it.

**What the GDPR asks.**

- **Article 15, right of access**: the person gets confirmation of whether the controller processes their data, and a copy. They also get the purposes, the categories of data, the recipients, the retention period or the criteria for it, and the existence of the other rights.
- **Article 17, right to erasure** ("right to be forgotten"): the controller must erase data without undue delay on certain grounds. The grounds include that the data is no longer necessary for its purposes, or that the person withdrew consent. There are exceptions, such as legal claims (17(3)(e)). This exception is why a legal hold pauses erasure.

- [Article 12(3)](https://gdpr-info.eu/art-12-gdpr/), **the clock**: act on a request without undue delay, and in any event within **one month** of receipt. For complex requests or many requests, the controller can extend this by two further months, but must tell the person within the first month.
- **Article 30**: controllers keep a **record of processing activities** (purposes, categories of data and people, recipients). This record is the starting point for knowing where data lives.

**The engineering core is a data map.** Manageability (lesson 1) means you can find all of one person's data. For that, you need three facts about every system that holds personal data:

- which key finds a person there (user id, email, pseudonym);
- how to export from the system;
- how to erase from the system.

Without the map, each request becomes a manual search that misses copies.

**Backups.** The [ICO's erasure guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/) says erasure must also reach backups. But the ICO accepts that data may remain in a backup until the backup cycle overwrites it, under these conditions:

- the data is **beyond use**: nobody uses it for any other purpose;
- you hold it only until an established schedule replaces it;
- you tell the person clearly what happens to it.

Every restore must then re-apply pending erasures. Another answer is crypto-shredding: encrypt data under per-dataset or per-person keys, then destroy the key. The data security course shows crypto-shredding for backups.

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
*A data map drives the erasure plan. The team can find the analytics pseudonym only because the service that holds the pseudonym key can compute it.*

**Animation: One erasure request against the one-month clock**
1. Day 0: the request arrives through any channel (support email counts). The one-month clock starts on receipt.
2. If there is doubt about who is asking, the ICO allows asking for proportionate proof of identity; the request need not be fulfilled until it arrives.
3. The data map fans the request out: accounts, runs, analytics by pseudonym, support tickets, partners the data was shared with.
4. Backups are put beyond use until they expire; the reply explains this. Done well inside one month, with evidence of each step kept for audit.

**Defender's view: rights requests are an attack surface.** An access request is a way to get someone's full data, so an impostor who can pass as the user gets everything. Verify identity in proportion to what you hold. A request from inside a logged-in session with recent re-authentication is strong evidence. An email from a new address that claims to be the user is weak evidence. Log every request and export, alert on bursts of requests, and send the export only to a verified channel.

**Design payoff.** Everything you minimised in lesson 12 is something you never have to find, export or erase. Truly anonymous outputs, such as DP statistics, are not personal data and need no erasure. Pseudonymised data does need erasure.

> **warn:** Deleting the primary row is not erasure. Without a data map, copies survive in analytics, tickets, partners and backups. Then the reply you sent the user is false.

> **key:** Rights are requirements on every copy of the data. Build a data map (system, lookup key, export method, erase method). Meet the one-month clock (Art. 12(3)). Put backups beyond use, and notify recipients. Verify identity in proportion to what you would hand over.

**Quiz:** A user's erasure request arrives on 3 March. There is no extension. By when must the controller act on the request under Article 12(3)?
A. Within 72 hours
B. Within three months
C. Within one year, at the next retention review
D. Within one month of receipt, so by early April

*Answer:* D. Within one month of receipt, so by early April. Article 12(3) says: without undue delay and in any event within one month of receipt. The controller can extend this by two further months for complex requests or many requests, if it tells the person within the first month. 72 hours is the breach notification clock.

**Quiz:** An attacker emails support from a lookalike address. They ask for 'all data you hold about me' for a victim's account. Which control matters most?
A. Encrypting the export
B. Verifying the requester's identity in proportion to the data, for example by requiring the request from the authenticated account
C. Replying within one month
D. Deleting the data instead

*Answer:* B. Verifying the requester's identity in proportion to the data, for example by requiring the request from the authenticated account. The risk is disclosure to an impostor. Two controls prevent it: proportionate identity verification, and delivery to a verified channel. The ICO allows you to ask for the information you need to confirm identity. Encryption does not help if you send the export to the attacker.

## Lesson 18: Putting it together: a privacy review, and where to practise

This lesson applies the whole course to one feature, the public heatmap. We follow the order a privacy engineer would use.

1. **Map the data actions** (lesson 1): collect GPS traces, store them, aggregate them, publish tiles. Two objectives are at risk. Predictability: do runners expect the heatmap? Disassociability: can someone tie tiles to people or groups?
2. **Threat-model with LINDDUN** (lesson 13): linking and identifying in the store, detecting through sparse tiles, data disclosure in feeds, and unawareness of the map.
3. **Screen and run a DPIA** (lesson 16): the feature is large scale, uses location data and combines datasets, so it needs a DPIA. Necessity: does the map need every runner, or only those who opt in?

4. **Choose techniques by what must leave the system** (lessons 2 to 11):
   - Individual records to outsiders? Avoid them. Removing names, hashes, pseudonyms and k-anonymity all failed in this course's cases (GIC, AOL, Netflix).
   - Aggregates? Use differential privacy with user-level bounds and a recorded budget. Check the trust model and use a vetted library.
   - A comparison between two parties' sets? Use PSI. A sum across many devices? Use secure aggregation, with a minimum cohort and DP on the result.
5. **Minimise by design** (lesson 12): make the feature opt-in, coarsen the data, hide trace endpoints, bind fields to purposes, and enforce with grants.
6. **Plan for rights** (lesson 17): the tiles are DP aggregates and need no per-person erasure, but the traces do need it.
7. **Test the release** before and after launch. Look at the emptiest places on your own map, as Nathan Ruser did.

**Animation: Choosing a privacy technique for a data release**
1. Start from what must leave the system, not from the data you have. Most features need far less than full records.
2. Records about individuals: removing names, hashing and k-anonymity all failed in this course's cases. Minimise, or share under contract in a controlled environment.
3. Statistics: differential privacy with a user-level unit, a public budget and a vetted library, as the 2020 Census did.
4. Comparisons and sums: PSI and secure aggregation keep inputs hidden, but their outputs (overlap, total) still need limits and sometimes DP.

**Where to read next.** CyBOK (the Cyber Security Body of Knowledge, a free reference curriculum) has a Privacy and Online Rights knowledge area. In NIST's words, the NIST Privacy Framework is a voluntary tool to help organizations identify and manage privacy risk. The framework sits beside the NIST CSF from *Risk, governance and compliance for engineers*. Version 1.1 of the framework is in draft. NIST SP 800-226 is the reference for reviewing differential privacy claims.

**Practise legally, on your own data and tools:**

- Study the [OpenDP documentation](https://docs.opendp.org/en/stable/). Release DP counts and means from a public dataset. Compare the errors at several epsilons with this course's 95 percent formula.
- Read the examples in [Google's differential privacy libraries](https://github.com/google/differential-privacy) and find where the code bounds contributions.
- Run a LINDDUN session on an app you build. Use the [LINDDUN GO cards](https://linddun.org/linddun-go/) and the [threat types](https://linddun.org/threat-types/).
- Map one of your projects to the [NIST Privacy Framework](https://www.nist.gov/privacy-framework) and the [CyBOK knowledge base](https://www.cybok.org/).
- Re-run this course's code (uniqueness, k-anonymity, Laplace noise, PSI, secure aggregation) on synthetic data, and change the parameters.

Re-identification research on real people's data needs an ethics review and the data holder's permission. Never test linking attacks on data about other people unless someone has authorised you to study that data.

> **key:** A privacy review asks these questions in order:
> 
> 1. What data actions happen?
> 2. How could the data actions hurt people (LINDDUN)?
> 3. Is the processing necessary (DPIA)?
> 4. What must leave the system, and which technique matches it (DP, PSI, secure aggregation, or not releasing)?
> 5. How does the design minimise data?
> 6. How do rights reach every copy?

**Quiz:** A partner asks for 'anonymised' per-user listening histories to build a recommender. Which response follows this course best?
A. Hash user IDs and send the histories
B. Avoid releasing records: offer DP aggregates, or let the partner's code run in a controlled environment on your side
C. k-anonymise the histories at k = 5 and send them
D. Remove names and send a 10 percent sample

*Answer:* B. Avoid releasing records: offer DP aggregates, or let the partner's code run in a controlled environment on your side. Sparse behavioural histories are re-identifiable even without identifiers (Netflix). Hashing is reversible on known IDs (lesson 3). k-anonymity fails on high-dimensional data, and sampling did not help Netflix. Releasing no records is the robust option.

**Quiz:** Which pair of facts should a reviewer always ask for when a team says a release is differentially private?
A. The encryption algorithm and key size
B. The number of rows and columns
C. The epsilon (and delta) and the unit of privacy, plus who sees raw data
D. The DPIA author's name

*Answer:* C. The epsilon (and delta) and the unit of privacy, plus who sees raw data. Epsilon and delta give the strength of the guarantee. The unit of privacy says whom it protects (events or people). The trust model says whether a curator could leak raw data anyway. Without these facts, 'DP' is a label, not a guarantee.

## Sources

- [Sweeney, k-anonymity: a model for protecting privacy (2002)](https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf)
- [NIST IR 8062, Privacy Engineering and Risk Management in Federal Systems](https://csrc.nist.gov/pubs/ir/8062/final)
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
