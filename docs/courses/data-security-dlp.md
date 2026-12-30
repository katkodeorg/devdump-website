# Data security: classification, DLP, databases and insider risk

Follow data from discovery to destruction: classification, retention, encryption layers, tokens and masks, database grants and auditing, DLP, insider risk and NIST SP 800-88 sanitisation, with real cases.

Security · Core · 15 lessons · about 175 minutes · https://devdump.katkode.com/courses/data-security-dlp

Why it matters: CISSP Domain 2 Asset Security (classification, retention, sanitisation), Security+ data protection; DLP and 800-88 have 0 hits in existing courses.

Prerequisites: [Risk, governance and compliance for engineers](https://devdump.katkode.com/courses/risk-governance-compliance.md), [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md)

## What you will learn

- Find sensitive data with patterns, checksums, context and exact data match, and explain why precision decides DLP
- Classify data by impact (FIPS 199, high-water mark) and turn levels into handling, retention and disposal rules
- Choose between disk, TDE, field-level, deterministic and enclave encryption by who can still cause decryption
- Use tokens, masks, least-privilege grants and views correctly, avoiding the column-revoke and masking inference traps
- Audit database reads and detect stage-and-export theft like the 2024 Snowflake intrusions
- Explain where DLP can and cannot act, and run an insider risk programme with HR, legal and privacy
- Sanitise media with clear, purge, destroy and cryptographic erase, and run disposal with certificates and reconciliation

## Lesson 1: Seeing security from the data's side: copies, states and stages

Most security courses start from a system: a server, a network, an app. This one starts from the **data** and follows it around. The questions change: what is this information, where are all its copies, who can read each copy, how can it leave, and when does it stop existing?

A tiny example. A customer uploads a photo of their passport to verify an account.

1. The photo crosses the internet to your API (**in transit**).
2. It is written to a storage bucket (**at rest**).
3. A support agent opens it in a browser to check it (**in use**).
4. The agent pastes a screenshot into a support ticket: a second copy, in a different system with different access rules.
5. The nightly backup copies the bucket: a third copy.
6. Six months later the account is closed. Which copies get deleted?

One upload became three copies in three systems within a day. Data security is the work of knowing about every one of them and protecting each for as long as it exists.

**The three states.** Data is **at rest** when it sits on storage (disks, buckets, databases, backups), **in transit** (also called *in motion*) when it moves over a network, and **in use** when a program or person has it open in memory or on screen. Microsoft's documentation for DLP (data loss prevention: tools that spot sensitive data and stop it leaving, taught in lesson 10) uses the same three words: its policies cover "data at rest, data in use and data in motion". Each state needs different controls: encryption and access rules for rest, TLS for transit (covered in *How networks work, seen by an attacker and a defender*), and for use, the harder problem of what someone with legitimate access does next.

**The stages.** This course follows data through six stages, one or more lessons each: *find* it (inventory and discovery), *label* it (classification), *keep less* of it (minimisation and retention), *protect* it (encryption, tokens, masks, database controls), *watch* it leave (auditing, DLP, insider risk) and *destroy* it (media sanitisation).

**Animation: One upload, many copies: where the data actually lives**
1. The customer's photo arrives through the API and lands in one bucket. So far there is one copy at rest, protected by the bucket's access policy.
2. A support agent views it (data in use) and pastes a screenshot into the ticket system. The ticket copy has the ticket system's access rules, not the bucket's.
3. The nightly backup and an analytics export add two more copies. Nobody decided to create them for this photo; they are side effects of normal operations.
4. The account closes and the bucket object is deleted. Three copies remain. Each stage of this course closes one of these gaps: find, label, keep less, protect, watch, destroy.

**Case: Pegasus Airlines, 2022.** Researchers at SafetyDetectives, a security comparison website, found an AWS storage bucket left open to the internet on 28 February 2022 and traced it to the Electronic Flight Bag (EFB) software of Pegasus Airlines, a Turkish low-cost carrier. An EFB is the software crews use for flight reference material. According to [Infosecurity Magazine's report](https://www.infosecurity-magazine.com/news/turkish-airline-exposes-flight/), the bucket held almost 23 million files, about 6.5 TB: more than three million files of flight data (charts, insurance documents, pre-flight check issues, crew shifts), over 1.6 million files with crew personal data including photos and signatures, and EFB source code containing plain-text passwords and secret keys. The researchers notified the airline on 1 March and the exposure was fixed about three weeks later. There was no indication anyone malicious found it first.

**Reading Pegasus from the data's side.** Every stage of this course had a gap:

- *Find*: one bucket mixed flight data, personal data and source code. A discovery scan would have reported personal data and credentials in a place where neither belonged.
- *Label*: crew photos and signatures are personal data; passwords and keys are secrets. Either label should have forced a stricter storage rule than "a bucket the EFB team uses".
- *Keep less*: secrets do not belong in source code at all, and old crew records need a deletion date.
- *Protect*: the account-wide public access guardrail (lesson *Storage exposure: public buckets, Block Public Access and SAS tokens* in *Cloud security and IAM*) stops one bucket policy from making data public.
- *Watch*: the owner did not notice; outsiders did. You want your own scans to find it first.

The Microsoft AI research SAS token of 2023, taught in that same Cloud security lesson, is the same story with a different storage service: one over-broad link exposed 38 TB.

```
# One dataset, every known copy: who owns it and when it dies
inventory = {
    "id_photos": [
        {"where": "s3://kyc-uploads",     "owner": "identity team", "delete_after_days": 30},
        {"where": "ticketing attachments", "owner": None,           "delete_after_days": None},
        {"where": "nightly backup",        "owner": "platform team", "delete_after_days": 35},
        {"where": "analytics export",      "owner": None,           "delete_after_days": None},
    ],
}

for dataset, copies in inventory.items():
    for c in copies:
        gaps = [k for k in ("owner", "delete_after_days") if c[k] is None]
        status = "OK" if not gaps else "GAP: no " + " and no ".join(gaps)
        print(f"{dataset:9} | {c['where']:22} | {status}")
```
*Python 3, run as shown. Output: the bucket and the backup are `OK`; `ticketing attachments` and `analytics export` each report `GAP: no owner and no delete_after_days`. An inventory that lists copies, not just systems, makes the gaps visible.*

> **key:** Start every data security question from the data: what is it, where are *all* its copies (including tickets, exports and backups), who can read each one, how can it leave, and when will each copy be destroyed.

**Quiz:** A team encrypts its production database and restricts access to three engineers. Which copy of the same customer data is most likely to be forgotten?
A. The database's own data files
B. A CSV export an analyst saved to a shared drive for a one-off report
C. The database's encryption key in the key management service
D. The TLS session between the app and the database

*Answer:* B. A CSV export an analyst saved to a shared drive for a one-off report. Exports, tickets, screenshots and backups are side-effect copies. They inherit none of the database's controls and usually have no owner or deletion date. The data files are what the team protected; the key and the TLS session are not copies of customer data.

**Quiz:** In the Pegasus case, which finding shows the bucket held more than personal data?
A. It contained over 1.6 million crew files
B. It was open from February 2022
C. It was fixed three weeks after notification
D. Its source code contained plain-text passwords and secret keys, which could unlock other systems

*Answer:* D. Its source code contained plain-text passwords and secret keys, which could unlock other systems. Credentials in a leaked bucket extend the exposure beyond the bucket itself: SafetyDetectives warned the keys could let someone tamper with flight data. Personal data and dates matter, but they do not show the leak reaching other systems.

## Lesson 2: Finding sensitive data: inventories, patterns, checksums and context

You cannot protect data you do not know you have. A **data inventory** (also called a data map) is a list of every place sensitive data lives: the system, what kinds of data it holds, who owns it, where it is hosted, who can read it and when it must be deleted. Writing the first version by asking teams is useful, but it is always incomplete, because of the side-effect copies from lesson 1.

So organisations also run **discovery**: tools that open files, objects and database rows and look for sensitive content. Examples: **Amazon Macie**, which AWS describes as discovering sensitive data in S3 "by using machine learning and pattern matching"; **Microsoft Purview**, Microsoft's data security and compliance product family, whose built-in *sensitive information types* (SITs) recognise things like card numbers and national identifiers; and **Google Sensitive Data Protection**. They all work in the same basic way, and the same detectors power the DLP tools in lessons 10 and 11.

**How a detector recognises a card number.** Microsoft documents its credit card SIT precisely, and it shows the four ingredients every good detector uses:

1. **Pattern**: 14 to 19 digits, formatted or not, matching the number formats of the major card brands.
2. **Checksum**: the digits must pass the Luhn test (below).
3. **Context**: supporting evidence within 300 characters, such as a keyword like "cvv2" or "security code", a cardholder-name keyword, or an expiry date.
4. **Confidence**: pattern plus checksum alone gives *low* confidence (level 65); pattern plus checksum plus one piece of context gives *high* confidence (level 85).

Microsoft also notes the type does not flag reserved test numbers that banks use for testing. A detector built this way is cheap to run over millions of files and wrong in predictable ways, which you will see below.

**The Luhn check.** Hans Peter Luhn, working for IBM, filed a patent in January 1954 (granted 1960) for a ["computer for verifying numbers"](https://patents.google.com/patent/US2950048A/en). Its purpose was catching copying mistakes, such as two swapped digits, in long part numbers: a check digit is appended so that a simple sum comes out to a multiple of 10. Card numbers use the same scheme. It is not a security feature; it is a typo detector. For a discovery tool it is a cheap filter: random digit strings mostly fail it.

The rule: starting from the rightmost digit, double every second digit; if doubling gives more than 9, subtract 9; add everything up. The number passes if the total is divisible by 10.

$$
\sum_{i=0}^{n-1} f_i(d_{n-1-i}) \equiv 0 \pmod{10}, \qquad f_i(d)=\begin{cases} d & i \text{ even} \\ 2d \text{ or } 2d-9 \text{ if } 2d>9 & i \text{ odd}\end{cases}
$$
*Digits are counted from the right (i = 0 is the last digit). Every odd position is doubled, with 9 subtracted from results above 9.*

**Animation: The Luhn check on two 16-digit numbers**
1. The well-known test card number 4111 1111 1111 1111. Positions counted from the right: the last digit is position 0, so the first digit is position 15.
2. Every second digit from the right (positions 1, 3, 5 ... 15) is doubled. The leading 4 becomes 8; each 1 in a doubled position becomes 2. Undoubled digits stay as they are.
3. The sum is 8 + 7 x 2 + 8 x 1 = 30, divisible by 10: the number passes. A detector would now look for context nearby.
4. Change only the last digit to 2 (a typo). The sum becomes 31, not divisible by 10: the check fails, and a detector drops the match before looking at context.

```
import re

CARD = re.compile(r"\b(?:\d[ -]?){13,18}\d\b")    # 14 to 19 digits
KEYWORDS = ("cvv", "cvc", "security code", "expiry", "card")

def luhn_ok(digits: str) -> bool:
    total = 0
    for i, ch in enumerate(reversed(digits)):
        d = int(ch)
        if i % 2 == 1:          # every second digit from the right
            d *= 2
            if d > 9:
                d -= 9
        total += d
    return total % 10 == 0

def scan(text: str):
    for m in CARD.finditer(text):
        digits = re.sub(r"\D", "", m.group())
        if not luhn_ok(digits):
            continue                         # random 16 digits: dropped
        window = text[max(0, m.start() - 300): m.end() + 300].lower()
        near = any(k in window for k in KEYWORDS)
        yield digits[-4:], "high" if near else "low"

samples = {
    "order note": "Order 4111111111111112 shipped",
    "chat":       "my card is 4111 1111 1111 1111, cvv on the back",
    "log line":   "trace_id=7305918264095522 status=200",
}
for name, text in samples.items():
    print(f"{name:10}: {list(scan(text))}")
```
*Python 3, run as shown. Output: `order note: []`, `chat: [('1111', 'high')]`, `log line: [('5522', 'low')]`. A simplified model of Microsoft's documented rule (real SITs also check card-brand prefixes and skip test numbers).*

**Predict:** Roughly what fraction of random 16-digit strings pass the Luhn check, and what does that mean for a scanner looking at log files full of long numeric IDs?

*Answer:* About **1 in 10**. For any 15 leading digits there is exactly one last digit that makes the sum divisible by 10. So a log with a million random 16-digit trace IDs contains around 100,000 that pass Luhn. That is why the third sample above matched: `trace_id=7305918264095522` passes the checksum but is not a card. The checksum removes 90% of noise; context and confidence levels have to handle the rest.

> **warn:** A match is evidence, not proof. Pattern plus checksum gives low confidence; only context (keywords, expiry dates, nearby names) raises it. Tune discovery and DLP rules to act on high confidence and review the low-confidence bucket, rather than blocking on every 16-digit number.

**Defender view.** Run discovery on a schedule over every data store you know about, and over the places where copies appear: file shares, ticket attachments, chat exports, storage buckets, data warehouses. Feed the results into the inventory, so a bucket that "only holds logs" but contains card numbers becomes a finding with an owner. Treat a discovery hit in an unexpected place as an incident to investigate: how did it get there, and who could read it?

**Quiz:** A Purview-style rule finds a Luhn-valid 16-digit number with no keywords or dates within 300 characters. What should the confidence be?
A. Low: pattern and checksum without supporting context
B. High: the checksum proves it is a card
C. None: without a keyword it is discarded
D. High, because test numbers are excluded

*Answer:* A. Low: pattern and checksum without supporting context. In Microsoft's documented definition, pattern plus checksum alone is the low-confidence pattern (65). High confidence (85) needs one of the context conditions. About 1 in 10 random numbers pass Luhn, so the checksum alone proves little.

**Quiz:** Why is the Luhn check useful in a discovery tool even though it offers no security?
A. It can only be computed by the card issuer
B. It encrypts the number
C. It cheaply discards about 90% of random digit strings before more expensive context checks
D. It identifies the card's owner

*Answer:* C. It cheaply discards about 90% of random digit strings before more expensive context checks. Luhn was designed to catch transcription errors. Any 15 digits have exactly one valid check digit, so random strings pass only about 10% of the time: a cheap filter that cuts noise before the detector looks for keywords and dates.

## Lesson 3: Classification: levels, impact and the high-water mark

Discovery tells you what data exists. **Classification** decides how much protection each kind deserves, so that the strongest (and most expensive, most annoying) controls go where the damage would be worst. A **classification scheme** is a short list of levels with a rule for assigning them and a handling rule for each.

Tiny example: a company with three kinds of data. Its marketing brochure can be public. Its org chart can leak without real harm but should stay internal. Its payroll file would hurt people if it leaked. Treating all three the same means either over-protecting the brochure or under-protecting payroll.

**Government classification.** US national security information is classified under Executive Order 13526 (2009) at three levels, defined by the damage unauthorised disclosure "reasonably could be expected to cause" to national security:

- **Top Secret**: "exceptionally grave damage"
- **Secret**: "serious damage"
- **Confidential**: "damage"

Each must be damage that the classifying official "is able to identify or describe". The order also builds in an end date: information is normally marked for declassification 10 years from the original decision, or up to 25 years when its sensitivity requires.

**Business classification.** Companies write their own schemes. A common shape is four levels, for example *Public*, *Internal*, *Confidential* and *Restricted*, but names and counts vary; what matters is that each level has a damage-based definition and a concrete handling rule.

**Rating impact on three axes: FIPS 199.** NIST's FIPS 199 (Federal Information Processing Standard 199, 2004), used by US federal agencies, rates each *information type* separately for confidentiality, integrity and availability (the CIA triad from *Security from zero*), each as **LOW** (a "limited adverse effect"), **MODERATE** ("serious") or **HIGH** ("severe or catastrophic"). It writes the result as a security category:

`SC investigative information = {(confidentiality, HIGH), (integrity, MODERATE), (availability, MODERATE)}`

FIPS 199's own example for public information has confidentiality *NOT APPLICABLE*: nothing is lost if it is disclosed, but tampering still matters. For a whole **system**, FIPS 199 takes the **high-water mark**: the highest value for each objective among all the information types the system holds. One sensitive dataset raises the whole system.

**Animation: FIPS 199 high-water mark for an HR system**
1. Three information types in one HR system, rated separately (0 = not applicable, 1 = LOW, 2 = MODERATE, 3 = HIGH). Simplified example; ratings are illustrative.
2. Confidentiality: the highest value among the types is HIGH, from background checks. The whole system's confidentiality becomes HIGH.
3. Integrity is HIGH because of payroll (a tampered salary is serious harm), availability MODERATE. The system row is the column-wise maximum.
4. Move background checks to their own system (their row now shows zeros) and this system's confidentiality drops to MODERATE. Separating data shrinks the area that needs the strictest controls.

```
LEVEL = {"NA": 0, "LOW": 1, "MODERATE": 2, "HIGH": 3}
NAME = {v: k for k, v in LEVEL.items()}

# Security category of each information type the HR system holds (C, I, A)
info_types = {
    "public job ads":       ("NA",       "MODERATE", "LOW"),
    "payroll records":      ("MODERATE", "HIGH",     "MODERATE"),
    "background checks":    ("HIGH",     "MODERATE", "LOW"),
}

# FIPS 199 high-water mark: the system takes the highest value per objective
system = [max(LEVEL[t[i]] for t in info_types.values()) for i in range(3)]
print("SC HR system = {(confidentiality, %s), (integrity, %s), (availability, %s)}"
      % tuple(NAME[v] for v in system))
```
*Python 3, run as shown. Output: `SC HR system = {(confidentiality, HIGH), (integrity, HIGH), (availability, MODERATE)}`. For systems FIPS 199 allows only LOW, MODERATE or HIGH.*

**Who decides, and how the label travels.** The **data owner**, the business person accountable for a dataset, decides its classification; the teams that run the systems apply the handling rules. A classification is only useful if it travels with the data. Tools do this with **labels**: Microsoft Purview *sensitivity labels*, for example, are attached to documents and emails, can apply encryption and visible markings (headers, footers, watermarks), and can restrict what specified people may do with the content. DLP rules (lessons 10 and 11) can then key on the label rather than re-detecting the content every time.

**A handling matrix** turns levels into rules engineers can follow. For each level, state: where it may be stored, whether encryption at the field level is required, who may approve access, whether it may leave the company and by which channel, how long it is kept, and how media holding it is sanitised. NIST SP 800-88 explicitly ties sanitisation choices to the FIPS 199 confidentiality level (lesson 13).

> **key:** Classify by the damage of disclosure (and of tampering or loss), not by how the data looks. Rate each information type, take the high-water mark for systems, and attach the result as a label that tools can read.

**Quiz:** A system stores public product photos (confidentiality not applicable, integrity LOW, availability LOW) and customer support chats (confidentiality MODERATE, integrity LOW, availability LOW). What is its FIPS 199 confidentiality?
A. NOT APPLICABLE, because most of its data is public
B. LOW, the average
C. MODERATE, the highest value among its information types
D. HIGH, because it is customer-facing

*Answer:* C. MODERATE, the highest value among its information types. FIPS 199 uses the high-water mark: the system's value for each objective is the highest among its information types. Volume and averages do not matter; the support chats set confidentiality to MODERATE.

**Quiz:** Under Executive Order 13526, what distinguishes Secret from Confidential?
A. The expected damage from disclosure: serious damage for Secret, damage for Confidential
B. Secret covers foreign information only
C. Who wrote the document
D. Secret information can never be declassified

*Answer:* A. The expected damage from disclosure: serious damage for Secret, damage for Confidential. The three levels are defined by the damage unauthorised disclosure could reasonably be expected to cause to national security: exceptionally grave (Top Secret), serious (Secret), damage (Confidential). Declassification dates apply to all levels.

## Lesson 4: Keep less: minimisation, retention schedules and legal holds

The cheapest data to protect is data you never collected or already deleted. It cannot leak, be stolen, be subpoenaed or need a breach notice. This is a security control, not just a privacy courtesy.

Tiny example: an app verifies age by asking users to upload a photo ID. Once a person has been verified, the app needs one bit (*verified: yes, on this date*). Keeping the ID photo afterwards adds nothing to the product and creates a store of identity documents that attackers would love.

**The law says it too.** The EU's General Data Protection Regulation (GDPR, introduced in *Risk, governance and compliance for engineers*) lists principles in Article 5. Two of them are this lesson:

- **Data minimisation** (Article 5(1)(c)): personal data must be "adequate, relevant and limited to what is necessary in relation to the purposes for which they are processed".
- **Storage limitation** (Article 5(1)(e)): kept "in a form which permits identification of data subjects for no longer than is necessary" for those purposes (with exceptions for archiving and research under safeguards).

Article 25, data protection by design and by default, asks controllers to build such measures, pseudonymisation among them, into processing from the start.

**Case: Tea, July 2025.** Tea is a dating-safety app on which women run background checks on men and share warnings about men they have dated. In July 2025 it confirmed "unauthorised access" to 72,000 images submitted by users, [reported by BBC News](https://www.bbc.com/news/articles/c7vl57n74pqo). Some were images of women holding photo identification for verification, which Tea's own privacy policy said were "deleted immediately" after authentication. Tea said the breach affected members who signed up before February 2024 and came from a legacy data storage system; about 13,000 of the images were verification selfies and identity documents, and about 59,000 came from posts, comments and direct messages.

From the data's side: the purpose (verification) was finished, the policy promised deletion, and the copies still existed. A written retention rule only protects people if a job actually enforces it, in every place the data was copied.

**A retention schedule** says, for each kind of record: how long to keep it, what event starts the clock (creation, verification, account closure, end of contract), why (a law, a contract, a business need) and what happens at the end (delete, anonymise, archive). Engineers turn each line into a job that runs every day.

**Legal holds.** When litigation or an investigation is expected, lawyers place a hold on the relevant records, and deletion must stop for them until the hold is released. Tools encode this priority: in Microsoft Purview, the first principle of retention is that "retention wins over deletion", and holds for legal cases (eDiscovery holds; eDiscovery means finding and preserving electronic records for legal proceedings) also block deletion. Purview even has a separate *priority cleanup* feature that can override such holds, for cases like data that spilled where it should never have been.

```
import sqlite3
from datetime import date, timedelta

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE id_photos (id INTEGER PRIMARY KEY, user_id INT,
                        verified_on TEXT, legal_hold INT DEFAULT 0);
INSERT INTO id_photos (user_id, verified_on, legal_hold) VALUES
  (11, '2023-11-02', 0), (12, '2024-01-20', 1),
  (13, '2026-11-20', 0), (14, '2026-11-21', 0);
""")

RETAIN = timedelta(days=30)             # schedule: delete 30 days after verification
today = date(2026, 11, 22)
cutoff = (today - RETAIN).isoformat()

held = db.execute("SELECT COUNT(*) FROM id_photos WHERE verified_on < ? AND legal_hold = 1",
                  (cutoff,)).fetchone()[0]
cur = db.execute("DELETE FROM id_photos WHERE verified_on < ? AND legal_hold = 0", (cutoff,))
print("cutoff:", cutoff)
print("deleted:", cur.rowcount, "| kept by legal hold:", held)
print("left:", db.execute("SELECT user_id, verified_on FROM id_photos").fetchall())
```
*Python 3 with the built-in sqlite3 module, run as shown. Output: `cutoff: 2026-10-23`, `deleted: 1 | kept by legal hold: 1`, `left: [(12, '2024-01-20'), (13, '2026-11-20'), (14, '2026-11-21')]`.*

**Animation: One ID photo under a 30-day retention rule**
1. Day 0: the user verifies and the photo is stored. The schedule says: delete 30 days after verification. Scale is in days.
2. Day 1: the nightly backup copies the photo. This copy is kept 35 days (to day 36); every later nightly backup also holds the photo for 35 days, so copies can outlive the primary by up to five weeks.
3. Day 30: the job deletes the primary. The day-1 backup expires on day 36, but every nightly backup up to day 29 also holds the photo, so the last copy lives to day 64. Exposure lasts as long as the longest copy.
4. Same photo, but a legal hold arrives on day 20. The job skips it: retention wins over deletion until the hold is released, and the lawyers own that decision.
5. The broken version (the Tea pattern): the policy says delete, but no job runs. The photo stays indefinitely, in every copy.

> **warn:** Deleting the primary copy is not deletion. Exports, tickets, caches, logs and backups each need their own retention, and backups usually expire last. Lesson 13 shows a way to make old backups unreadable all at once: encrypt them and destroy the key.

> **key:** Collect only what the purpose needs, give every record type a retention period and a trigger, enforce it with a job (not a policy document), and make legal holds the only thing that stops the job.

**Quiz:** An app keeps ID photos 'until verification is complete', but the deletion job only runs on the main bucket. Which copy most extends the exposure window?
A. The main bucket
B. The user's phone
C. The TLS session used for upload
D. The backup set with its own longer retention, plus any copies in tickets or exports

*Answer:* D. The backup set with its own longer retention, plus any copies in tickets or exports. Exposure lasts as long as the longest-lived copy. Backups and side-effect copies have their own retention, and nobody deletes them when the main record goes. The upload session is gone in seconds; the phone is outside the company's control and is not a copy the company holds.

**Quiz:** A deletion job meets a record that is under a legal hold and past its retention date. What should it do?
A. Delete it, because retention dates are mandatory
B. Skip it and log that it was skipped because of the hold
C. Anonymise it instead
D. Ask the user

*Answer:* B. Skip it and log that it was skipped because of the hold. Holds override deletion until legal releases them (Purview's 'retention wins over deletion'). Deleting held records can be a serious legal problem; changing them by anonymising is also a change. The job should skip and record why, so the record is deleted once the hold ends.

## Lesson 5: Encryption at rest, layer by layer: disk, database, field

"Is it encrypted?" is the wrong question. The useful one is: **who can cause it to be decrypted?** Every encryption-at-rest layer protects against people who hold the storage but not the key path. Anyone who can make the system decrypt for them, because the system does it automatically for an authorised caller, is not stopped at all.

You know the building blocks already: AES-GCM and associated data from *Cryptography for engineers*, and KMS envelope encryption and SSE-KMS from the lesson *Secrets and keys: KMS, envelope encryption and secret stores* in *Cloud security and IAM*. This lesson is about **where** in the stack you apply them.

**The layers, from the bottom up.**

- **Full disk encryption (FDE)**: NIST SP 800-111 (Guide to Storage Encryption Technologies for End User Devices) describes it as encrypting all the data on a disk, usually with **pre-boot authentication**: the user proves who they are before the operating system loads. Once the machine is running and unlocked, every program sees plaintext. Volume, virtual disk and file/folder encryption are narrower variants of the same idea.
- **Storage service encryption**: a cloud provider encrypting objects or volumes (SSE-KMS). Same property: an authorised API call gets plaintext.

Higher up, inside the database and the application:

- **Database encryption**: **TDE** (transparent data encryption) in SQL Server encrypts the data and log files at page level: pages are encrypted before they are written to disk and decrypted when read into memory. It is "transparent" because, in Microsoft's words, it works "without changing existing applications". Microsoft's stated threat: someone who steals drives or backup tapes and restores the database elsewhere. TDE does not encrypt traffic, and every query by a permitted user returns plaintext.
- **Application-level (field-level) encryption**: the application encrypts individual values, such as a national ID number (in the US, the Social Security number or SSN), before sending them to the database. The database, its administrators and its backups hold only ciphertext; only code with access to the key sees plaintext.

**Animation: Which layer stops which threat (1 = stops it)**
1. Simplified model of a database server. Rows are threats, columns are layers. Pulling the physical disk is stopped by every layer, which is why 'encrypted at rest' sounds so reassuring.
2. A backup file copied to another server: FDE protected only the original disk, so it does nothing. TDE stops it if the certificate is not copied with it. Field-level values stay ciphertext.
3. A database administrator, or anyone with SELECT, reads the table. FDE and TDE decrypt automatically for them. Only field-level encryption, with keys outside the database, keeps the values unreadable.
4. An attacker logs in with the application's own stolen credentials. Every layer decrypts for the app, so none helps. This was the OPM situation: identity and detection controls matter here, not encryption.

**Case: OPM, 2015.** The US Office of Personnel Management (OPM) lost sensitive personnel and background-investigation data on millions of US government employees and contractors. At a June 2015 congressional hearing, OPM's director, Katherine Archuleta, was asked why the data had not been encrypted and said encryption was "not feasible to implement on networks that are too old"; the chief information officer (CIO), Donna Seymour, said some systems were over 20 years old and written in COBOL, a decades-old business programming language. But Andy Ozment, then Assistant Secretary for Cybersecurity at the Department of Homeland Security (DHS), testified that encryption would "not have helped in this case", because the attackers had valid user credentials and there was no multi-factor authentication, [as Ars Technica reported](https://arstechnica.com/tech-policy/2015/06/encryption-would-not-have-helped-at-opm-says-dhs-official/). That is the bottom row of the matrix.

**Field-level encryption done right.** Encrypt each sensitive value with an AEAD cipher (AES-GCM) under a data key from your KMS, and pass **associated data** that names the cell: table, row id and column. The associated data is not secret and not stored in the ciphertext, but decryption fails if it differs. That stops an insider with write access from copying an encrypted value from one row into another (for example, moving someone else's bank account number into their own record) without being detected.

```
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

key = AESGCM.generate_key(bit_length=256)   # in production: a data key from KMS
aead = AESGCM(key)

def seal(row_id: int, column: str, value: str) -> bytes:
    nonce = os.urandom(12)
    aad = f"customers:{row_id}:{column}".encode()     # binds ciphertext to its cell
    return nonce + aead.encrypt(nonce, value.encode(), aad)

def open_(row_id: int, column: str, blob: bytes) -> str:
    aad = f"customers:{row_id}:{column}".encode()
    return aead.decrypt(blob[:12], blob[12:], aad).decode()

ana = seal(1, "ssn", "123-45-6789")
kim = seal(2, "ssn", "987-65-4321")
print("stored bytes:", len(ana))   # 12 nonce + 11 ciphertext + 16 tag
print("row 1 reads:", open_(1, "ssn", ana))

# An insider with write access copies Ana's ciphertext into Kim's row
try:
    print("row 2 reads:", open_(2, "ssn", ana))
except InvalidTag:
    print("row 2 reads: InvalidTag (ciphertext was moved between rows)")
```
*Python 3 with the `cryptography` package, run as shown. Output: `stored bytes: 39`, `row 1 reads: 123-45-6789`, `row 2 reads: InvalidTag (ciphertext was moved between rows)`.*

**The costs of field-level encryption.** The database can no longer index, sort, search or join on the plaintext; every consumer needs key access and a library; key rotation means re-encrypting values. Lesson 6 covers the techniques that give some of that back. Use it for the few fields where the bottom-two-rows threats are real: national IDs, bank details, health conditions, secrets.

**Defender view.** Keys belong in a KMS or an HSM (hardware security module: a tamper-resistant device that holds keys and uses them without letting them out), never in the same database or repository as the data. Every decrypt is a logged API call, so a spike in `Decrypt` calls by one role is a detection signal, and denying `Decrypt` to analytics roles is a real control.

> **warn:** "Encrypted at rest" in a compliance checklist usually means disk, storage or TDE encryption. It answers stolen hardware and copied backups. It does nothing against SQL access, application bugs or stolen credentials, which is how most data is actually taken.

**Quiz:** Which control keeps a database administrator from reading customers' national ID numbers?
A. Field-level encryption in the application, with keys in a KMS the DBA cannot use
B. Full disk encryption on the database server
C. TDE with the certificate in the master database
D. TLS between the application and the database

*Answer:* A. Field-level encryption in the application, with keys in a KMS the DBA cannot use. FDE and TDE decrypt automatically for anyone the database lets in, including administrators. TLS protects data in transit only. Field-level encryption keeps values as ciphertext inside the database, so only code with key access sees them.

**Quiz:** Why bind the row id and column name as associated data when encrypting a field?
A. It makes the ciphertext shorter
B. It hides the row id
C. Decryption fails if an encrypted value is moved to another row or column, so swaps are detected
D. It removes the need for a nonce

*Answer:* C. Decryption fails if an encrypted value is moved to another row or column, so swaps are detected. Associated data is authenticated but not encrypted. Decrypting with different associated data raises InvalidTag, as the demo shows. It does not hide or shorten anything, and AES-GCM still needs a unique nonce per encryption.

## Lesson 6: Searching encrypted data: deterministic encryption and enclaves

Field-level encryption with a random nonce means the same national ID encrypts to different bytes every time. Secure, but the database cannot answer `WHERE ssn = '123-45-6789'`, cannot join two tables on it, cannot group by it. Products restore some of these abilities, and each one gives back a little information. This lesson shows exactly what.

Tiny example: a `region` column with three possible values. If equal plaintexts always produce equal ciphertexts, anyone who can see the column can count how many rows share each ciphertext, even without the key.

**Always Encrypted** (Microsoft SQL Server and Azure SQL) is a concrete design. An Always Encrypted-enabled client driver encrypts sensitive columns before sending them and decrypts results, rewriting queries automatically. Two keys: a **column encryption key** encrypts the data in a column; a **column master key** encrypts the column encryption keys and is kept outside the database, in Azure Key Vault, the Windows certificate store or a hardware security module. Microsoft's documentation states that the database engine "doesn't store or use any keys in plaintext".

It offers two kinds of encryption:

- **Deterministic**: the same plaintext always gives the same ciphertext. That allows point lookups, equality joins, grouping and indexing. Microsoft's warning: unauthorised users "might guess information about encrypted values by examining patterns in the encrypted column, especially if there's a small set of possible encrypted values, such as True/False, or North/South/East/West region".
- **Randomized**: identical inputs give different outputs; no searching, grouping, indexing or joining on the column without enclaves.

```
import hmac, hashlib, os
from collections import Counter

key = os.urandom(32)

def det_token(value: str) -> str:            # deterministic: same in, same out
    return hmac.new(key, value.encode(), hashlib.sha256).hexdigest()[:8]

regions = ["North"] * 6 + ["South"] * 3 + ["East"] * 1
column = [det_token(r) for r in regions]      # what the database stores

counts = Counter(column).most_common()
print("distinct tokens:", len(counts))
print("token counts:   ", [n for _, n in counts])
# Public knowledge: most customers live in the North, fewest in the East.
guess = dict(zip([t for t, _ in counts], ["North", "South", "East"]))
right = sum(guess[t] == r for t, r in zip(column, regions))
print("rows decoded by frequency alone:", right, "of", len(regions))
```
*Python 3, run as shown. Output: `distinct tokens: 3`, `token counts: [6, 3, 1]`, `rows decoded by frequency alone: 10 of 10`. HMAC stands in for any deterministic scheme: the leak comes from determinism, not from the algorithm.*

**Animation: Frequency analysis of a deterministically encrypted column**
1. What an attacker with read access sees: three distinct ciphertexts and how many rows carry each. No key is involved.
2. What the attacker already knows from public statistics: most customers are in the North, fewer in the South, fewest in the East (shown as rows out of 10).
3. Match the two rankings: A is North, B is South, C is East. All 10 rows are decoded. Randomized encryption shows ten different ciphertexts and defeats this.

**Enclaves: computing inside protected hardware.** The Confidential Computing Consortium, an industry group, defines **confidential computing** as "the protection of data in use using hardware-based, attested Trusted Execution Environments". A **trusted execution environment** (TEE) is an environment that provides data confidentiality, data integrity and code integrity, so that, in the Consortium's words, unauthorised entities, including "the host operating system and hypervisor, system administrators, service providers, and the infrastructure owner", cannot read or change what happens inside. **Attestation** is how a client checks, before trusting it, that the enclave is genuine and runs the expected code.

Always Encrypted *with secure enclaves* applies this to the database. The engine processes encrypted data inside a **secure enclave**, a protected memory region: Intel SGX (Software Guard Extensions), a CPU feature, or Windows virtualization-based security (VBS), which is software built on the Windows hypervisor and needs no special hardware. Either kind of enclave allows pattern matching, comparisons, sorting and in-place encryption on randomized columns; SQL Server supports only VBS enclaves, and Microsoft ends support for SGX enclaves in Azure SQL on 31 October 2027. Its attestation verifies that the enclave is genuine and runs the Microsoft-signed enclave library; Microsoft calls it a defence-in-depth check that can help detect administrators tampering with the enclave or its environment.

**Animation: Always Encrypted: where the keys and the plaintext live**
1. The client driver holds access to the column master key in a key store. It encrypts the SSN before the query leaves the application.
2. The database stores and returns only ciphertext. Administrators and backups see ciphertext. Equality lookups work only on deterministic columns.
3. With a secure enclave, the driver checks the enclave through an attestation service and then lets it use the keys, so the server can compare and sort randomized values inside the enclave.
4. What you now trust: the driver, the key store, the enclave and its attestation. The DBA is outside that set. The host OS is outside it only with Intel SGX; VBS enclaves give no protection against privileged accounts on the host.

**Other ways to compute on protected data.** The Consortium's white paper compares hardware TEEs with **homomorphic encryption** (mathematics that lets a server compute on ciphertext without ever decrypting it) and with secure elements such as a TPM (Trusted Platform Module, a security chip on the computer), which protect keys only. The paper's comparison table credits homomorphic encryption with data confidentiality but not code integrity: the server computes on ciphertext, but nothing proves it ran the computation you asked for.

**Choosing.** Randomized encryption for fields nobody searches; deterministic only for high-cardinality identifiers you must look up by equality (account numbers, not booleans or regions); enclaves when you need range queries or sorting on protected columns and can accept trusting the hardware vendor and attestation chain.

> **key:** Every query ability you add to encrypted data leaks something: deterministic encryption leaks equality and frequency, so never use it on low-cardinality columns. Enclaves add order: randomized columns that support range queries leak the order of values to anyone who can scan the index. They move trust from the administrator to the enclave and its attestation, and only SGX keeps out the host OS.

**Quiz:** A team wants to encrypt an `is_vip` boolean column but still filter on it. Why is deterministic encryption a poor choice?
A. Deterministic encryption cannot encrypt booleans
B. It is slower than randomized encryption
C. It requires a secure enclave
D. With only two values, each ciphertext appears in many rows, and counting them (plus any known fact about one row) reveals every row's value

*Answer:* D. With only two values, each ciphertext appears in many rows, and counting them (plus any known fact about one row) reveals every row's value. Deterministic encryption maps each plaintext to one ciphertext. With two possible values, there are two ciphertexts; knowing the VIP rate or one VIP customer decodes all rows. Microsoft's documentation warns about exactly this for True/False columns.

**Quiz:** What does attestation give a client of a secure enclave?
A. Encryption of data in transit
B. Evidence, checked before any keys are shared, that the enclave is genuine and runs the expected code
C. A backup of the column master key
D. A guarantee that no side channel exists

*Answer:* B. Evidence, checked before any keys are shared, that the enclave is genuine and runs the expected code. Attestation is how the client decides the enclave is genuine and runs the expected code. It is not transport encryption or key backup, and it does not prove the hardware is free of side-channel weaknesses.

## Lesson 7: Tokens and masks: taking real values out of systems

The strongest protection for a value in a system is for the system not to have it. **Tokenisation** replaces a sensitive value with a stand-in, a **token**, that is useless on its own; the real value lives in one tightly controlled place. **Masking** shows a partly hidden version (`************1111`) to people and systems that do not need the whole value.

Tiny example: an online shop needs to show customers "Visa ending 1111", issue refunds and spot repeat buyers. None of that needs the full card number in the orders database. Only the payment step does.

**Vault tokenisation.** A token service generates a **random** token for each value and stores the mapping. Because the token is random, there is no mathematics linking it to the value: stealing the orders table gives tokens, and only the vault can map back (**detokenise**). The vault becomes the one system that needs the strongest controls, logging and audits, and everything that holds only tokens can shrink its compliance scope. You saw the payment version, card entry through the payment provider so that you store only tokens, in the PCI DSS lesson of *Risk, governance and compliance for engineers*.

```
import secrets

class TokenVault:
    """Toy vault: the only place the real numbers live."""
    def __init__(self):
        self._by_token, self._by_value = {}, {}

    def tokenize(self, pan: str) -> str:
        if pan in self._by_value:                  # same card, same token
            return self._by_value[pan]
        token = "tok_" + secrets.token_hex(8)      # random: no maths links it to pan
        self._by_token[token], self._by_value[pan] = pan, token
        return token

    def detokenize(self, token: str, caller: str) -> str:
        if caller != "refund-service":            # policy check, and log it
            raise PermissionError(f"{caller} may not detokenize")
        return self._by_token[token]

vault = TokenVault()
t1 = vault.tokenize("4111111111111111")
t2 = vault.tokenize("4111111111111111")
print("same token for same card:", t1 == t2, "| length:", len(t1))
print("orders table stores:", t1[:4] + "...")
print("refund service sees last 4:", vault.detokenize(t1, "refund-service")[-4:])
try:
    vault.detokenize(t1, "analytics-job")
except PermissionError as e:
    print("PermissionError:", e)
```
*Python 3, run as shown. Output: `same token for same card: True | length: 20`, `orders table stores: tok_...`, `refund service sees last 4: 1111`, `PermissionError: analytics-job may not detokenize`. A toy: a real vault is a hardened service with its own database, HSM-backed keys and audit log.*

**Animation: Who may turn a token back into a card number**
1. Checkout sends the card number to the vault once. The vault returns a random token.
2. The orders database stores only the token. A breach of this database exposes tokens, which are meaningless outside the vault.
3. An analytics job reads orders and asks the vault to detokenise. Policy says no; the denial is logged and is itself a signal worth reviewing.
4. The refund service is allowed: it detokenises, and the vault logs who asked, when and why. Analytics still works on tokens, because the same card always gets the same token (which, like deterministic encryption, reveals equal values and their counts).

**Vaultless (cryptographic) tokens.** Instead of a lookup table, a key turns the value into the token. Google's Sensitive Data Protection documents three methods, all keyed:

- **Deterministic encryption with AES-SIV** (SIV: synthetic initialization vector, a mode from [RFC 5297](https://www.rfc-editor.org/rfc/rfc5297) designed to be deterministic safely): reversible with the key, keeps referential integrity, does not preserve format.
- **Format-preserving encryption, FPE-FFX** (FFX is a Feistel-based FPE design, where a Feistel network splits the input into two halves and mixes them over several keyed rounds; NIST says the X marks its flexible parameter sets, and FF1 is one instance of it): output has the same length and alphabet as the input, so a 16-digit number stays 16 digits and fits existing columns and validators. Reversible with the key.
- **HMAC-SHA-256**: one-way; equal inputs give equal outputs for joins and counts, but there is no way back.

FPE has a cautionary history. NIST approved two methods, FF1 and FF3, in SP 800-38G (2016). After attacks on small input domains and on FF3's tweak schedule, the 2019 draft revision makes a minimum domain of one million values a requirement and patches FF3 into FF3-1; after a further weakness in the tweak schedule of FF3-1, the second draft (February 2025) drops FF3 entirely. Use FF1 from a maintained library, never on small domains such as a 4-digit PIN.

**Pseudonymised is still personal.** GDPR defines **pseudonymisation** (Article 4(5)) as processing so that data "can no longer be attributed to a specific data subject without the use of additional information", provided that information is kept separately and protected. Recital 26 adds that pseudonymised data which could be attributed to a person using that additional information "should be considered to be information on an identifiable natural person". Tokens reduce risk and scope; they do not take data outside data protection law.

**Masking.** *Static* masking writes a permanently altered copy, for example a production database copied into a test environment with names replaced and card numbers reduced to the last four digits; masking like this is not anonymisation, so the copy usually stays personal data. *Dynamic* masking hides values at query time while the stored data stays real.

```
import re

def mask_email(e: str) -> str:
    user, _, domain = e.partition("@")
    return user[0] + "***@" + domain

def mask_pan(p: str) -> str:
    digits = re.sub(r"\D", "", p)
    return "*" * (len(digits) - 4) + digits[-4:]

def mask_phone(ph: str) -> str:
    return re.sub(r"\d(?=(?:\D*\d){4})", "X", ph)   # keep last 4 digits

print(mask_email("ana.ruiz@example.com"))
print(mask_pan("4111 1111 1111 1111"))
print(mask_phone("555.123.1234"))
```
*Python 3, run as shown. Output: `a***@example.com`, `************1111`, `XXX.XXX.1234`. Static masking functions of this kind run when copying production data to test environments.*

**Dynamic data masking and its limit.** SQL Server's dynamic data masking applies a mask function to a column (`default()`, `email()`, `random()`, `partial()`) for users without the `UNMASK` permission; administrators with `CONTROL` always see real values. Microsoft's own documentation is blunt about what it is for: it "doesn't aim to prevent database users from connecting directly to the database and running exhaustive queries", and users with ad hoc query rights can infer real values. The documented example: with `Salary` masked, a user runs a query that *filters* on the real value even though it *displays* zeros:

`SELECT ID, Name, Salary FROM Employees WHERE Salary > 99999 and Salary < 100001;`

The rows that come back reveal everyone whose salary is exactly 100,000. Repeat with other ranges and the column is recovered. Microsoft's advice: use masking to prevent accidental exposure, and use auditing (lesson 9) wherever ad hoc access is granted.

> **warn:** Dynamic masking changes what is displayed, not what can be queried. Against anyone who can write their own WHERE clauses it is not a security boundary; use column permissions (lesson 8), tokens or encryption there.

**Quiz:** An attacker steals the full orders database of a shop that uses vault tokenisation. What do they get for card numbers?
A. The card numbers, because the token is an encoding of them
B. Random tokens that only the vault can map back to card numbers
C. Card numbers, but only the last four digits
D. Encrypted card numbers they can brute-force offline

*Answer:* B. Random tokens that only the vault can map back to card numbers. Vault tokens are random and the mapping lives only in the vault, so there is nothing to decode or brute-force in the stolen table. Vaultless tokens (FPE, AES-SIV) are different: anyone with the key can reverse them.

**Quiz:** Why is FPE a poor fit for tokenising 4-digit PINs?
A. With only 10,000 possible inputs the domain is far below NIST's proposed one-million minimum, where attacks on FPE work
B. FPE cannot handle digits
C. The output would be longer than 4 digits
D. FPE is one-way, so PINs could never be recovered

*Answer:* A. With only 10,000 possible inputs the domain is far below NIST's proposed one-million minimum, where attacks on FPE work. FPE preserves the alphabet and length, so it handles digits fine and keeps 4 digits. The problem is domain size: known attacks exploit small domains, and NIST's draft revision requires at least one million possible values. FPE is reversible with the key.

## Lesson 8: Database security I: accounts, grants, views and the revoke trap

Most data theft from databases does not break the database. It uses an account that was allowed to read too much. So the first database control is boring and decisive: **separate accounts, each with the least it needs**.

Tiny example: one web app, one analyst, one migration tool. If all three share a single superuser login, then a SQL injection in the app (*Injection: when data becomes code*) can drop tables and read every column, the analyst's laptop holds a credential that can do the same, and the audit log cannot tell who did what.

**A role layout that holds up:**

- **Owner/migration role**: owns the tables and runs schema changes from the deployment pipeline. No human uses it day to day; the application never connects with it.
- **Application role**: exactly the statements the app issues, on exactly its tables. Often `SELECT, INSERT, UPDATE` and no `DELETE` (use a soft-delete flag, and let a separate retention job with its own role do the real deletion, lesson 4), and never DDL (statements like `CREATE` and `DROP`).
- **Analyst role**: read-only, on views or on specific columns, never on raw restricted columns.
- **Break-glass admin**: a separate, monitored account for emergencies.

Passwords come from a secret store at runtime (the Cloud security course), the database is not reachable from the internet (private endpoints, the same course), and row-level security keeps tenants apart (lesson *Multi-tenant isolation: tenant ids everywhere, row-level security* in *Broken access control and authorization design*).

```
-- run as the database owner (an admin role), never as the app
-- a literal password lands in logs and psql history; set it with \password
CREATE ROLE app_rw LOGIN PASSWORD 'from-secret-store';
CREATE ROLE analyst LOGIN PASSWORD 'from-secret-store';

CREATE TABLE customers (
  id         int PRIMARY KEY,
  name       text,
  email      text,
  ssn        text,          -- Restricted
  created_at date
);
INSERT INTO customers VALUES
  (1, 'Ana Ruiz',  'ana@example.com',  '123-45-6789', '2024-03-01'),
  (2, 'Kim Park',  'kim@example.net',  '987-65-4321', '2025-07-15');

REVOKE ALL ON customers FROM PUBLIC;
GRANT SELECT, INSERT, UPDATE ON customers TO app_rw;      -- no DELETE, no DDL
GRANT SELECT (id, name, created_at) ON customers TO analyst; -- columns only

CREATE VIEW customers_masked AS
  SELECT id, name,
         regexp_replace(email, '^[^@]+', '***') AS email,
         '***-**-' || right(ssn, 4)            AS ssn_last4
  FROM customers;
GRANT SELECT ON customers_masked TO analyst;
```
*PostgreSQL 17. Run as the owner. `REVOKE ALL ... FROM PUBLIC` is belt and braces (PostgreSQL grants nothing on tables to PUBLIC by default) and removes any grant added later by mistake; the analyst gets three columns plus a masked view.*

```
-- connected as analyst
SELECT id, name, created_at FROM customers;   -- 2 rows
SELECT ssn FROM customers;
-- ERROR:  permission denied for table customers
SELECT * FROM customers_masked;
--  id |   name   |      email      |  ssn_last4
--   1 | Ana Ruiz | ***@example.com | ***-**-6789
--   2 | Kim Park | ***@example.net | ***-**-4321
DELETE FROM customers WHERE id = 2;
-- ERROR:  permission denied for table customers
-- connected as app_rw
DELETE FROM customers WHERE id = 2;
-- ERROR:  permission denied for table customers
```
*Real output from PostgreSQL 17, trimmed to the lines that matter.*

**Why the view works.** In PostgreSQL, by default "access to the underlying base relations referenced in the view is determined by the permissions of the view owner". The analyst has no right to the `ssn` column, but the view's owner does, and the view only ever returns the last four digits. That makes views a clean way to publish a reduced, masked shape of a table. If you want the opposite, a view that checks the *caller's* rights, current PostgreSQL versions offer the `security_invoker` option.

Unlike SQL Server's dynamic masking in lesson 7, the analyst cannot filter on the real `ssn`: the view never exposes it, and the base table refuses them.

**Predict:** A DBA wants an intern to read everything in `customers` except `ssn`. They run `GRANT SELECT ON customers TO intern;` then `REVOKE SELECT (ssn) ON customers FROM intern;`. What happens when the intern selects `ssn`?

*Answer:* The intern **can still read it**. Real run on PostgreSQL 17:

```
SET ROLE intern;
SELECT name, ssn FROM customers WHERE id = 1;
   name   |     ssn
----------+-------------
 Ana Ruiz | 123-45-6789
```

PostgreSQL's GRANT documentation explains: a user may access a column if they hold the privilege for that column *or the whole table*, and "granting the privilege at the table level and then revoking it for one column will not do what one might wish". Grant the allowed columns explicitly instead.

**Animation: Three roles, three different views of one table**
1. The owner role owns the table and runs migrations from the pipeline. Nobody connects with it at runtime.
2. The app role can SELECT, INSERT and UPDATE on the table, but not DELETE or change the schema. A SQL injection in the app inherits only these rights.
3. The analyst reads three plain columns directly and the rest only through the masked view, which runs with its owner's rights and returns the last four SSN digits.
4. The trap: a table-level grant plus a column-level revoke. The table grant still covers ssn, so the intern reads every column.

**Defender view.** Review grants as code: keep the `GRANT` statements in the repository and alert when the live database differs. Query the catalog for risky grants regularly: roles with table-level `SELECT` on tables holding restricted columns, roles that can log in and own objects, and any grant to `PUBLIC`. Rotate the application password through the secret store, and make sure each human and service has its own login, so lesson 9's audit log can name who did what.

> **key:** Separate owner, application, analyst and admin roles; grant explicit columns or views rather than whole tables; never rely on revoking one column from a table-level grant; and keep grants in version control so drift is visible.

**Quiz:** The app connects with a role that has SELECT, INSERT and UPDATE on `orders` but no DELETE and no DDL. An attacker finds SQL injection in the app. What do these grants limit?
A. Nothing: injection bypasses database permissions
B. The attacker can read only the masked view
C. The attacker can still read and change orders through the app's rights, but cannot delete rows or drop tables
D. Injection is impossible because of the grants

*Answer:* C. The attacker can still read and change orders through the app's rights, but cannot delete rows or drop tables. Injected SQL runs with the application's database role, so it gets exactly the app's rights: still serious (read and modify), but no DELETE or DROP. Grants limit damage; parameterised queries prevent the injection itself.

**Quiz:** How should a DBA let a role read every column of `customers` except `ssn` in PostgreSQL?
A. GRANT SELECT on the table, then REVOKE SELECT (ssn)
B. GRANT SELECT on the table and tell users not to query ssn
C. Rename the ssn column
D. GRANT SELECT (id, name, email, created_at) on the table, listing only the allowed columns

*Answer:* D. GRANT SELECT (id, name, email, created_at) on the table, listing only the allowed columns. A table-level grant covers every column, and a column-level revoke does not subtract from it, as PostgreSQL's documentation warns and the demo shows. List the allowed columns, or publish a view.

## Lesson 9: Database security II: auditing reads and the Snowflake thefts

Grants say what an account *may* do. An audit log says what it *did*. When data is stolen through a valid login, the audit log is often the only place the theft is visible: the account was allowed to read the table; it just had never read four million rows at 3 a.m. before.

Tiny example: an analyst account normally runs 20 queries a day that return a few hundred rows. Today the same account lists every table, then exports the largest one. No permission was violated. Only a record of reads, compared with what is normal for that account, shows something is wrong.

**What PostgreSQL offers.** The built-in setting `log_statement = all` writes every statement to the server log. pgAudit, an open-source PostgreSQL extension, explains why that is not enough for an audit: the standard log "shows what the user requested, while pgAudit focuses on the details of what happened while the database was satisfying the request". Its **session** audit logging takes classes of statements: `READ` (SELECT and COPY from a table), `WRITE`, `FUNCTION`, `ROLE` (GRANT, REVOKE, role changes), `DDL`, `MISC`. Its **object** audit logging uses the permission system to pick exactly which tables or **columns** to log: grant the audit role `SELECT` on one column, and only statements that read that column are logged.

Each entry is a comma-separated record: audit type, statement and sub-statement ids, class, command, object type, object name, the statement and (optionally) its parameters. pgAudit's own caveat: audit logging is "best-effort and not transactional", so ship logs off the server quickly and alert if they stop.

```
# postgresql.conf (session logging of reads, writes, role changes, DDL)
shared_preload_libraries = 'pgaudit'
pgaudit.log = 'read, write, role, ddl'
pgaudit.log_relation = on      # one entry per table touched
log_line_prefix = '%m %u %d [%p]: '   # time, user, database, pid

-- SQL, as a superuser: object logging of every read of customers.ssn
CREATE EXTENSION pgaudit;
CREATE ROLE auditor NOLOGIN;
-- and in postgresql.conf: pgaudit.role = 'auditor'
GRANT SELECT (ssn) ON customers TO auditor;

-- shape of an entry, from pgAudit's documentation:
-- AUDIT: SESSION,2,1,READ,SELECT,,,select *
```
*Configuration following pgAudit's README (not run here). The auditor role never logs in; its grants only select what gets audited. Column-level grants to it mean queries that never touch ssn produce no object-audit entries.*

**Case: Snowflake customer thefts, 2024, from the database side.** *Cloud security and IAM* covered why this happened: credentials stolen by infostealer malware, some from as far back as 2020, no MFA and no network allow lists. Here is what the intruders did once logged in, as Mandiant (Google's incident response firm) documented for the group it tracks as UNC5537, with about 165 potentially exposed organisations notified:

1. `SHOW TABLES` to list every database and table.
2. `SELECT * FROM` tables of interest.
3. `CREATE TEMPORARY STAGE`: a **stage** in Snowflake is a named location for files being loaded or unloaded; a temporary one is deleted when the session ends.
4. `COPY INTO @stage FROM (SELECT * ...)` with GZIP compression, to unload whole tables into files.
5. `GET @stage file:///...` to download the files.

Nothing here is an exploit. Every step is a normal command a data engineer might run, which is exactly why detection must look at the *sequence* and the *account*.

**Animation: One theft session, as the query log records it**
1. Illustrative session built from the command sequence Mandiant published; times are invented. Login comes from a VPN address the account has never used.
2. Reconnaissance: SHOW TABLES across databases, and a few SELECTs to look at contents. Each line lands in query history.
3. Staging: a temporary stage is created and whole tables are unloaded into it as compressed files with COPY INTO.
4. Download: GET pulls the files out. When the session ends the temporary stage disappears, but the query history keeps every statement.
5. Where controls cut in: MFA or a network policy stops the login; PREVENT_UNLOAD_TO_INTERNAL_STAGES blocks this COPY (rows can still be read with SELECT, so it slows theft, not stops it); a sequence rule on query history raises an alert.

```
import re

# Simplified rows shaped like a query-history export: (session, user, query_text)
history = [
    (901, "etl_svc", "COPY INTO sales FROM @landing/2026-11-21/"),
    (902, "j.doe",   "SHOW TABLES"),
    (902, "j.doe",   "CREATE TEMPORARY STAGE crm.public.s1"),
    (902, "j.doe",   "COPY INTO @crm.public.s1/out FROM (SELECT * FROM crm.public.customers) FILE_FORMAT=(COMPRESSION=GZIP)"),
    (902, "j.doe",   "GET @crm.public.s1/out file:///tmp/"),
    (903, "analyst", "SELECT region, COUNT(*) FROM crm.public.customers GROUP BY 1"),
]
STEPS = [r"^SHOW TABLES", r"^CREATE TEMP(ORARY)? STAGE", r"^COPY INTO @", r"^GET @"]

sessions = {}
for sid, user, q in history:
    for i, pat in enumerate(STEPS):
        if re.search(pat, q, re.I):
            sessions.setdefault((sid, user), set()).add(i)

for (sid, user), seen in sessions.items():
    verdict = "ALERT: stage-and-download pattern" if len(seen) == len(STEPS) else "ok"
    print(sid, user, sorted(seen), verdict)
```
*Python 3, run as shown. Output: `902 j.doe [0, 1, 2, 3] ALERT: stage-and-download pattern`. Sessions 901 and 903 match no step and print nothing: the ETL (extract, transform, load) job's COPY loads into a table (COPY INTO sales), it does not unload to a stage.*

**Controls in Snowflake terms.** A **network policy** has an allowed list and a blocked list of network rules, and blocks always win. The account or user parameter `PREVENT_UNLOAD_TO_INTERNAL_STAGES`, when TRUE, prevents "unloading data from Snowflake tables to any internal stage, including user stages, table stages, or named internal stages"; it defaults to FALSE ([parameter reference](https://docs.snowflake.com/en/sql-reference/parameters)). For detection, the `ACCOUNT_USAGE.QUERY_HISTORY` view keeps 365 days of queries with their text, but Snowflake notes its latency "may be up to 45 minutes", so near-real-time alerting needs another feed.

**Database activity monitoring** (DAM) is the general name for tools that collect database audit records or traffic and alert on them, the database equivalent of the log pipelines you met in the cloud course. Whatever you use, the questions are the same: which accounts read restricted columns, how many rows, from where, and does that match their history?

> **key:** Log reads of restricted data, not just changes: pgAudit object logging on sensitive columns, warehouse query history, cloud data events. Alert on sequences (list everything, stage, export, download) and on volume compared with the same account's normal.

**Quiz:** Why could a rule that alerts only on failed logins and permission errors miss the Snowflake thefts entirely?
A. The intruders used valid credentials and ran commands their accounts were allowed to run, so nothing failed
B. Snowflake does not log failed logins
C. The intruders deleted the audit logs
D. Temporary stages hide queries from the query history

*Answer:* A. The intruders used valid credentials and ran commands their accounts were allowed to run, so nothing failed. Every step used a valid password and permitted commands, so there were no failures to alert on. The query history still recorded each statement; the temporary stage disappears at session end, but the COPY and GET statements remain in history.

**Quiz:** In pgAudit, how do you log only the statements that read `customers.ssn`?
A. Set pgaudit.log = 'all'
B. Set pgaudit.role to an audit role and GRANT SELECT (ssn) ON customers to that role
C. Set log_statement = 'all'
D. Revoke SELECT on ssn from everyone

*Answer:* B. Set pgaudit.role to an audit role and GRANT SELECT (ssn) ON customers to that role. Object audit logging uses the audit role's permissions as a selector: a column grant to the auditor means statements touching that column are logged. Session logging with 'all' or log_statement logs everything, which is noisier and harder to search.

## Lesson 10: How DLP recognises sensitive content

**DLP** (data loss prevention) is the family of tools and policies that recognise sensitive data and stop or flag it when it moves somewhere it should not: an email to an outside address, a USB stick, a personal cloud drive, a public share. "Loss" here means losing control of the data, not deleting it. Microsoft describes Purview DLP as monitoring and protecting against "oversharing", and says it covers data at rest, in use and in motion across email, file storage, chat, devices and more.

Every DLP decision has two halves: **is this content sensitive?** (this lesson) and **is this action allowed for this person, here?** (lesson 11). The first half reuses everything from lessons 2 and 3.

**Four ways to recognise content:**

- **Labels**: if a document carries a sensitivity label (lesson 3), the rule can act on the label without reading the content.
- **Patterns with checksums and context**: the sensitive information types of lesson 2. Broad: they find *any* card number, including ones that are not yours.
- **Exact data match (EDM)**: matching against *your* actual records. In Purview, you upload a table of real values (Microsoft says it can hold up to 100 million rows and be refreshed daily), but only as salted one-way hashes, "so your sensitive data is never in the open". A **primary element**, such as an SSN, must first be found by a pattern; EDM then checks its hash against the table and looks for **secondary elements** (name, date of birth) from the same row nearby. The aim, in Microsoft's words, is to "result in fewer false positives".
- **Fingerprints and trained classifiers**: matching documents derived from a known template, or machine-learning models trained on examples of a category such as contracts.

```
import hashlib, re, secrets

SALT = secrets.token_bytes(16)          # kept with the hashed table, not public

def h(value: str) -> str:
    return hashlib.sha256(SALT + value.encode()).hexdigest()

# 1. The data owner hashes the real customer table and uploads only hashes.
customers = [("123-45-6789", "Ruiz"), ("987-65-4321", "Park")]
table = {h(ssn): h(last.lower()) for ssn, last in customers}

SSN = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")      # the primary element's pattern

def edm_scan(text: str):
    words = {h(w.lower()) for w in re.findall(r"[A-Za-z]+", text)}
    for m in SSN.finditer(text):
        row = table.get(h(m.group()))
        if row is None:
            yield m.group()[-4:], "pattern only, not our customer"
        elif row in words:
            yield m.group()[-4:], "EXACT: our customer, name nearby"
        else:
            yield m.group()[-4:], "EXACT: our customer"

print(list(edm_scan("Refund for A. Ruiz, SSN 123-45-6789")))
print(list(edm_scan("Form example: 900-12-3456")))
```
*Python 3, run as shown. Output: `[('6789', 'EXACT: our customer, name nearby')]` then `[('3456', 'pattern only, not our customer')]`. A simplified model of EDM: only salted hashes of the customer table are needed at scan time.*

**The base-rate problem.** Suppose a mail gateway scans 200,000 outbound emails a day, and 1 in 1,000 (200 emails) really contains customer data going somewhere it should not. A detector that catches 95% of them (190) and wrongly flags just 1% of the clean ones flags about 1,998 clean emails. Of roughly 2,188 alerts, only 190 are real: a **precision** of about 9%. The analysts drown, users learn to click "override", and the policy gets switched to audit-only.

Because true leaks are rare, the false positive rate dominates. That is why EDM and context-based high confidence matter: cutting false positives from 1% to 0.1% lifts precision to about 49%, and to 0.01% lifts it to about 90%, with the same recall.

$$
\text{precision} = \frac{r\,p}{r\,p + f\,(1-p)}
$$
*p is the share of messages that truly contain a leak (prevalence), r the detector's recall, f its false positive rate. With p = 0.001, r = 0.95, f = 0.01: 0.00095 / (0.00095 + 0.00999) = 0.087.*

**Animation: Precision of a DLP rule as its false positive rate falls**
1. Prevalence 1 in 1,000 and recall 95%. At a 1% false positive rate (right side) fewer than 1 alert in 10 is real.
2. Same detector, but leaks are ten times rarer (1 in 10,000); the dots keep the 1 in 1,000 values. Precision collapses: rarer events need even lower false positive rates.
3. Back to 1 in 1,000. Moving from pattern matching (say 1%) to exact data match (say 0.01%; illustrative rates) is what takes a rule from noise to something analysts can act on.

**Predict:** Your card-number DLP rule fires on 40 emails a day, and almost all are internal test data containing the standard test card 4111 1111 1111 1111. What is the best fix?

*Answer:* Exclude known test numbers (Microsoft's built-in card type already does), and require **high confidence**, meaning a card number plus context such as an expiry date or a CVV keyword. Do *not* widen the rule into an allowlist for the whole test team's mailbox: that would also exempt a real leak from those mailboxes. Fix the detector's precision, not the scope.

> **key:** DLP is only as good as its detector's precision. Prefer labels and exact data match over generic patterns where you can; require context for high confidence; and measure precision on real traffic before turning on blocking. Hashed SSNs are not anonymous: with about a billion possible values, anyone holding the salt can hash them all, so guard the EDM hash file and salt as Restricted data.

**Quiz:** What does exact data match add over a pattern-based SSN detector?
A. It finds SSNs in images
B. It encrypts the SSN before sending
C. It confirms the number is one of your own records (via salted hashes) and can check for matching fields from the same row nearby
D. It removes the need for a pattern

*Answer:* C. It confirms the number is one of your own records (via salted hashes) and can check for matching fields from the same row nearby. EDM compares hashes of found values against hashes of your table, and then looks for secondary fields from the same record, which cuts false positives sharply. It still needs a pattern-based type to find the primary element first.

**Quiz:** A DLP rule has 95% recall and a 1% false positive rate. Real leaks are 1 in 1,000 messages. Roughly what share of its alerts are real?
A. About 9%
B. About 95%
C. About 50%
D. About 1%

*Answer:* A. About 9%. Per 200,000 messages: 190 true alerts and about 1,998 false ones, so 190 / 2,188 is about 8.7%. Recall is 95%, but precision is low because clean messages vastly outnumber leaks.

## Lesson 11: Where DLP acts: endpoints, email, web and cloud

Recognising sensitive content is half the job. The other half is being **in the path** when someone tries to move it, and deciding what to do. DLP tools sit at four kinds of places, and each sees different things.

Tiny example: an employee wants a customer list at home. They could email it to a personal address, upload it to a personal cloud drive in the browser, copy it to a USB stick, print it, or paste it into a chat. Each route passes a different control point, or none.

**Endpoint DLP** runs an agent on the laptop and sees what the user does with files. Microsoft's endpoint DLP documents activities it can audit, warn on or block, including:

- copy to a USB removable device, or to a network share;
- print;
- paste into a restricted site in a supported browser (the pasted content itself is checked, so a public AI chat site can be put on the restricted list);
- copy to clipboard from a protected file;
- upload to a restricted cloud service domain, or access from an "unallowed" browser (the upload is blocked and the user redirected to Microsoft Edge, which enforces the policy);
- copy using unallowed Bluetooth apps, or over a remote desktop (RDP) session.

**Email DLP** inspects outgoing messages and attachments in the mail service, for example blocking messages with customer data to external recipients.

**Cloud DLP** scans and controls files at rest in cloud storage and SaaS apps through their APIs: for data at rest, Microsoft notes sensitive items can be locked and moved to a quarantine location.

**Network and web DLP** inspects traffic leaving the network through a proxy. Almost all of that traffic is HTTPS, and TLS hides content from anything in the middle (*How networks work, seen by an attacker and a defender*). To inspect it, the proxy must perform what CISA's alert TA17-075A calls "a man-in-the-middle (MiTM) attack on the connection": it terminates TLS, inspects, and re-encrypts to the real server, which requires installing the proxy's certificate as trusted on every client. CISA warned in 2017 that many such products did not properly verify server certificates before re-encrypting, weakening the protection HTTPS gives, and advised organisations to weigh the trade-offs before deploying ([CISA TA17-075A](https://www.cisa.gov/news-events/alerts/2017/03/16/https-interception-weakens-tls-security)). Endpoint agents and managed browsers avoid that trade-off in a different way: they see the content on the device, before it is encrypted for the network.

**Animation: One outbound email through DLP: tip, override, audit**
1. A user attaches a spreadsheet and addresses it to a personal Gmail account. The mail client checks the draft against policy.
2. The classifier finds 340 card numbers with expiry dates (high confidence). The policy for external recipients is 'block with override'.
3. The user sees a policy tip explaining why. They may cancel, or override with a business justification.
4. The user overrides with 'working from home'. The message goes, and the event, justification and file details go to the audit log.
5. An analyst reviews overrides daily. A single override is a conversation; a pattern of overrides by a departing employee is an insider risk signal (lesson 12).

**Actions, from gentle to strict.** Microsoft lists the range: audit only; show a **policy tip** warning the user; **block with override**, capturing the user's justification; block without override; and for data at rest, quarantine. All DLP activity goes to the audit log by default.

**Roll out in simulation first.** Microsoft recommends deploying policies in **simulation mode**, where actions are not applied, measuring what would have happened, tuning, then moving to tips, then blocking. A blocking rule with poor precision (lesson 10) breaks real work and teaches people to route around it.

**What DLP cannot see.** Content it cannot read: files encrypted by the user, data typed by hand into a personal device, a phone camera pointed at the screen. Channels with no control point: an unmanaged laptop, a personal phone on mobile data. DLP is excellent at stopping mistakes and slowing casual leaks; against a determined insider it mainly creates evidence, which is why lesson 12 exists.

```
# Toy policy engine: what happens when content meets a channel
POLICY = {   # (detector confidence, destination): action
    ("high", "external_email"): "block_with_override",
    ("high", "usb"):            "block",
    ("high", "personal_cloud"): "block",
    ("low",  "external_email"): "policy_tip",
    ("low",  "usb"):            "audit",
}

def decide(confidence: str, destination: str, simulation: bool) -> str:
    action = POLICY.get((confidence, destination), "allow")
    if simulation and action not in ("allow", "audit"):
        return "audit (simulation: would " + action + ")"
    return action

events = [("high", "external_email"), ("high", "usb"), ("low", "usb"), ("low", "intranet")]
for sim in (True, False):
    print("simulation" if sim else "enforced  ", [decide(c, d, sim) for c, d in events])
```
*Python 3, run as shown. Output: `simulation ['audit (simulation: would block_with_override)', 'audit (simulation: would block)', 'audit', 'allow']` then `enforced ['block_with_override', 'block', 'audit', 'allow']`. A toy model of how a policy maps confidence and destination to an action.*

> **warn:** Every exception is a hole. Allowlisting a whole team, a whole domain or a whole application because one rule was noisy removes protection from every future leak through that path. Fix the detector, then make narrow, reviewed exceptions with an expiry date.

**Quiz:** A company wants to stop customer data being uploaded to personal cloud drives. Its web proxy does not decrypt TLS. Where can it still enforce this?
A. Nowhere: TLS makes uploads invisible
B. At the destination cloud provider's servers
C. In the email gateway
D. In the endpoint DLP agent and managed browser, which see the file before it is encrypted for upload

*Answer:* D. In the endpoint DLP agent and managed browser, which see the file before it is encrypted for upload. Without TLS interception the proxy cannot see content, but the endpoint agent sees the file and the upload attempt on the device itself, before TLS. That is the 'upload to restricted cloud service domain' activity in Microsoft's endpoint DLP.

**Quiz:** Why deploy a new DLP blocking rule in simulation mode first?
A. Simulation mode is faster
B. Because blocking rules are illegal in some countries
C. To measure how often it would fire and on what, and tune precision, before it blocks legitimate work
D. Simulation mode encrypts the data

*Answer:* C. To measure how often it would fire and on what, and tune precision, before it blocks legitimate work. Simulation applies no actions but records matches, so you can measure false positives on real traffic and fix the detector or scope. Turning blocking on first usually breaks business processes and drives users to unmonitored channels.

## Lesson 12: Insider risk: definitions, the Tesla files and running a programme

*Security from zero* listed insiders among the people who attack. This lesson treats them as a data security problem: the person already has legitimate access, so most controls in this course are, by design, letting them through.

**CISA's definitions.** An **insider** is "any person who has or had authorized access to or knowledge of an organization's resources". **Insider threat** is "the threat that an insider will use their authorized access, intentionally or unintentionally, to do harm". CISA sorts insider threats into *unintentional* (negligent: knows the rules and ignores them; accidental: mistypes an email address and sends a document to a competitor) and *intentional* (malicious: for gain or revenge), plus **collusive** (insiders working with an outside actor) and **third-party** (contractors and vendors with access). Many programmes and tools say **insider risk** instead, to cover mistakes as well as malice; Microsoft's product, for example, is called Insider Risk Management.

**Case: Tesla, 2023.** In May 2023 the German newspaper Handelsblatt reported it had received the "Tesla Files": more than 23,000 internal documents, about 100 gigabytes, including employee personal data, customer bank details, production secrets and customer complaints. In a data breach notice to Maine's attorney general in August 2023, Tesla said an investigation found that two former employees had leaked the data, including names, addresses, phone numbers, employment records and Social Security numbers of 75,735 current and former employees. Tesla sued the two, which led to the seizure of their devices, and obtained court orders forbidding further use or sharing of the data, [as TechCrunch reported](https://techcrunch.com/2023/08/21/tesla-breach-employee-insider/).

The data left with people who had or had had access. No password was cracked and no vulnerability exploited. Detection and response here are about behaviour and evidence, not malware.

**Signals an insider risk programme combines.** No single event means much; sequences do.

- **Context from HR**: a resignation or termination date, a poor review. Microsoft Purview Insider Risk Management's *Data theft by departing users* template uses resignation and termination dates from an HR connector (or Entra account deletion) for this reason.
- **Data activity**: unusual volume of downloads compared with the person's own history; access to repositories outside their role.
- **Exfiltration routes**: DLP events from lesson 11 (USB copies, uploads to personal cloud, overrides with weak justifications, emails to personal addresses).
- **Attempts to avoid controls**: disabling security tools, renaming or compressing many files.

The CERT Division of Carnegie Mellon's Software Engineering Institute publishes the *Common Sense Guide to Mitigating Insider Threats*; its seventh edition (2022) gives 22 best practices drawn from more than 3,000 insider cases, written for management, HR, legal, physical security, IT, information security, data owners and software engineers.

```
from datetime import date

# (day, user, event, detail) from HR, file audit and endpoint DLP logs
events = [
    (date(2026, 9, 1),  "u17", "resignation", "last day 2026-09-19"),
    (date(2026, 9, 3),  "u17", "download",    "412 files from /eng/battery"),
    (date(2026, 9, 4),  "u17", "usb_copy",    "380 files, 2.1 GB"),
    (date(2026, 9, 3),  "u42", "download",    "35 files from /eng/battery"),
    (date(2026, 9, 10), "u42", "usb_copy",    "2 files, 4 MB"),
]
BASELINE_FILES_PER_DAY = {"u17": 20, "u42": 30}   # each user's own normal

def risk(user: str) -> int:
    score, resigned = 0, None
    for day, u, ev, detail in sorted(e for e in events if e[1] == user):
        if ev == "resignation":
            resigned = day
        elif ev == "download":
            n = int(detail.split()[0])
            if n > 5 * BASELINE_FILES_PER_DAY[u]:
                score += 30                    # unusual volume for this person
        elif ev == "usb_copy":
            score += 20
        if resigned and ev != "resignation":
            score += 25                        # activity inside the departure window
    return score

for u in ("u17", "u42"):
    print(u, risk(u), "review" if risk(u) >= 70 else "no alert")
```
*Python 3, run as shown. Output: `u17 100 review` and `u42 20 no alert`. A toy score: real tools weight many indicators, but the structure (a triggering event, then activity measured against the person's own baseline) is the same.*

**Animation: Two users, the same events, different stories**
1. User u17 resigns on day 1 with a last day of 19 September. Until now nothing about their behaviour has changed. Scale is in days of September.
2. Day 3: u17 downloads 412 files from the battery engineering share, about 20 times their daily normal. Inside a notice period this is weighted heavily.
3. Day 4: 380 files go to a USB stick. Endpoint DLP logs it. Combined with the resignation and the download spike, u17 scores 100 and goes to review.
4. User u42 reads 35 files from the same share (normal for their role) and copies two small files to USB a week later. One USB event alone scores 20: no alert.

**Running it fairly.** Insider risk monitoring watches colleagues, so it needs rules of its own:

- **Proportion and law**: monitoring employees is regulated (in the EU, GDPR applies to employee data), so legal and HR sign off on what is collected and why, and staff are told that monitoring exists.
- **Privacy by design**: Purview, for example, pseudonymises users by default, so analysts see "user 17" until there is a reason to reveal a name, with role-based access and audit logs on the analysts themselves.
- **Response with HR and legal**: the outcome of a review is usually a conversation, retrieval of data, or access removal, coordinated with HR and legal, as in Tesla's case where lawsuits led to device seizure and court orders.
- **Prevention beats detection**: least privilege (lesson 8), fast removal of access on departure, and labels with DLP make the risky path harder in the first place.

> **key:** Insiders already have access, so the programme rests on context (HR events, role), behaviour against the person's own baseline, and exfiltration routes, combined as sequences. Build it with HR, legal and privacy from the start, and pseudonymise until there is cause.

**Quiz:** Under CISA's definitions, which of these is an insider threat?
A. An external attacker scanning the company's VPN
B. A contractor with valid access who mistakenly emails a customer file to the wrong external address
C. A phishing email arriving from outside
D. A public vulnerability report about the company's product

*Answer:* B. A contractor with valid access who mistakenly emails a customer file to the wrong external address. An insider is anyone who has or had authorised access; the threat can be unintentional. A contractor is a third-party insider, and a misdirected email is CISA's own example of an accidental insider threat. The others are external events.

**Quiz:** Why does an insider risk tool want an HR connector for departing users?
A. Because a resignation or termination date is the triggering context that makes download spikes and USB copies meaningful
B. To read employees' performance reviews in full
C. To revoke access automatically on the first day of employment
D. Because HR systems contain the DLP policies

*Answer:* A. Because a resignation or termination date is the triggering context that makes download spikes and USB copies meaningful. Departure is the context in which unusual data activity is most significant; Purview's 'Data theft by departing users' template takes that trigger from an HR connector (or from Entra account deletion). It does not need full reviews, and access removal is a separate identity process.

## Lesson 13: Media sanitisation: clear, purge and destroy (NIST SP 800-88 Rev. 2)

Every copy of data eventually sits on a physical device that will be reused, returned, sold or thrown away. **Media sanitisation** is making the data on it unrecoverable before that happens. The first surprise is that *deleting* does not do it.

Tiny example, run for real: SQLite (a small database library embedded inside many applications) is told to `DELETE` a row holding an SSN. The database no longer returns it. Are the bytes still in the file?

```
import os, sqlite3

def trial(path: str, secure: bool) -> bool:
    if os.path.exists(path):
        os.remove(path)
    db = sqlite3.connect(path)
    db.execute(f"PRAGMA secure_delete = {'ON' if secure else 'OFF'}")
    db.execute("CREATE TABLE t (ssn TEXT)")
    db.execute("INSERT INTO t VALUES ('123-45-6789')")
    db.commit()
    db.execute("DELETE FROM t")
    db.commit()
    db.close()
    with open(path, "rb") as f:
        return b"123-45-6789" in f.read()      # is the 'deleted' value still on disk?

print("secure_delete OFF, bytes still in file:", trial("a.db", False))
print("secure_delete ON,  bytes still in file:", trial("b.db", True))
```
*Python 3 with SQLite 3.54, run as shown. Output: `secure_delete OFF, bytes still in file: True` then `secure_delete ON,  bytes still in file: False`.*

**Why.** Deleting a row, like deleting a file, marks space as free and removes the pointer to it; the old bytes stay until something overwrites them. SQLite documents this: when `secure_delete` is on, "SQLite overwrites deleted content with zeros"; it is normally off for performance, and applications "that wish to avoid leaving forensic traces" should enable it or run `VACUUM`. Filesystems behave the same way, one layer down. And even overwriting may not reach the physical cells, as the rest of this lesson shows.

**NIST SP 800-88 Rev. 2** (*Guidelines for Media Sanitization*, September 2025, replacing the 2014 Rev. 1) defines three methods:

- **Clear**: logical techniques over the normal interface (overwriting all user-addressable locations, or a factory reset where rewriting is not supported) that protect against "simple, non-invasive data recovery techniques". The device stays usable.
- **Purge**: physical or logical techniques that make recovery "infeasible using state-of-the-art laboratory techniques" while leaving the device potentially reusable: dedicated device sanitise commands (overwrite, block erase, cryptographic erase), or degaussing for magnetic media.
- **Destroy**: recovery infeasible with laboratory techniques *and* the device can no longer store data: disintegrate, incinerate, melt, pulverise, shred.

The standard says organisations should prefer purge to clear when possible, and choose based on the FIPS 199 confidentiality level of the data (lesson 3), whether the device will be reused, and whether it is leaving the organisation's control.

**What Rev. 2 changed.** It drops the old multi-pass overwrite habit: the 2025 text states that the clear method does not need multiple passes, countering "the obsolete DoD 5220.22-M language" (DoD 5220.22-M was a US Defense Department manual whose multi-pass overwrite patterns many wiping programs implemented; the Department removed overwriting specifications from it in 2006). Degaussing (erasing magnetic media with a strong reverse magnetic field) "should not be used for non-magnetic ISM (e.g., flash storage, such as SSDs)", and is not considered an approved destroy technique even when it leaves a drive inoperable. Device-specific techniques are delegated to IEEE 2883, a standard for sanitising storage from the IEEE (Institute of Electrical and Electronics Engineers). *ISM*, information storage media, is Rev. 2's new term, chosen to include cloud storage.

**Animation: Why overwriting a file on an SSD can leave the old data**
1. Simplified flash translation layer (FTL). The OS sees logical blocks A to D. Block A, holding an SSN, is stored in physical flash page 0.
2. A wiping tool overwrites block A with zeros. Flash cannot be rewritten in place, so the FTL writes the zeros to a fresh page (4) and remaps A there.
3. The OS reads zeros and reports success. Page 0 is only marked stale: the SSN is still in the chips until garbage collection (the drive's own background clean-up of stale pages) erases it, which the user cannot control or verify.
4. Cryptographic erase: the drive always encrypted every page with an internal key. Sanitising the key leaves every page, stale ones included, as unreadable ciphertext.

**The evidence.** Michael Wei, Laura Grupp, Frederick Spada and Steven Swanson at UC San Diego tested this in 2011 by writing patterns to SSDs, sanitising them, then reading the flash chips directly ([*Reliably Erasing Data From Flash-Based Solid State Drives*](https://www.usenix.org/legacy/event/fast11/tech/full_papers/Wei.pdf), USENIX FAST 2011, the File and Storage Technologies conference). Their conclusions: built-in sanitise commands are effective, "but manufacturers sometimes implement them incorrectly" (on some drives the command reported success while all data remained); overwriting the entire visible address space twice is "usually, but not always" sufficient; and none of the tested single-file overwrite techniques worked: between 4% and 75% of a file's contents remained. Degaussing individual flash chips left the data intact in every case.

**Cryptographic erase (CE).** If everything on a device was always encrypted, destroying the key is enough. Rev. 2 calls CE a purge technique, notable because it is fast, and for cloud storage, where you never touch the physical disks, "CE may be the only viable purge sanitization technique option". Its conditions:

- No sensitive data was ever stored on the device in plaintext (CE only sanitises what was encrypted).
- Every copy of the key can be destroyed; CE is not trustworthy if keys were backed up or escrowed somewhere you cannot reach.
- Strong, validated cryptography (at least 128-bit security; ECB mode not allowed).
- Long-lived secrets: if future cryptanalysis or quantum computing could recover keys, CE "may not be an acceptable sanitization technique". Where the keys are wrapped with public-key algorithms, note that [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (October 2026) plans the move off quantum-vulnerable RSA and elliptic-curve schemes (deprecated after 2030, disallowed after 2035).

This is also how you make backups and old copies (lesson 4) unreadable at once: encrypt each dataset under its own key, and destroy the key when the data's retention ends.

> **warn:** On SSDs and flash, never trust file shredders or multi-pass overwrites. Use the drive's sanitise command or cryptographic erase (and verify the result), or physically destroy it. In the cloud, crypto erase of keys you control is usually the only purge you can perform.

**Quiz:** A laptop SSD was encrypted with full disk encryption from the day it was issued. Under SP 800-88 Rev. 2, what is a fast purge option before reissuing it?
A. Run a single-file shredder on sensitive folders
B. Degauss the drive
C. Delete the user profile
D. Cryptographic erase: sanitise the encryption key, provided no copy of it survives elsewhere

*Answer:* D. Cryptographic erase: sanitise the encryption key, provided no copy of it survives elsewhere. Because nothing was ever stored in plaintext, sanitising every copy of the key purges the data. Shredders fail on SSDs (Wei et al.), degaussing does not work on flash, and deleting a profile only removes pointers.

**Quiz:** Why did single-file overwrite tools fail on SSDs in the 2011 UCSD study?
A. SSDs refuse write commands
B. The flash translation layer writes new data to fresh pages and leaves old pages holding the original until garbage collection
C. The tools used the wrong patterns
D. SSDs encrypt everything automatically

*Answer:* B. The flash translation layer writes new data to fresh pages and leaves old pages holding the original until garbage collection. Flash cannot be rewritten in place, so 'overwriting' a logical block writes elsewhere and remaps it; the old physical page keeps the data. Between 4% and 75% of file contents remained. Patterns do not matter when the write never reaches the old cells.

## Lesson 14: Disposal as a process: Morgan Stanley's drives and the certificate

Sanitisation techniques fail less often than sanitisation *programmes*. Devices go to vendors, vendors use subcontractors, paperwork says "destroyed", and nobody checks that each serial number that left the building has a matching record of what happened to it.

**Case: Morgan Stanley, 2016 to 2022.** In 2016 Morgan Stanley decommissioned two Wealth Management data centres and hired a moving and storage company, which, the SEC (US Securities and Exchange Commission) said, "had no experience with, or expertise in, providing such data destruction services", to remove and wipe thousands of devices. According to the SEC's order, the moving company stopped using its e-waste partner and sold about 4,900 IT assets, including unwiped hard drives, to another firm, which resold them; some ended up on an internet auction site. In October 2017 an IT consultant in Oklahoma who had bought some of the drives emailed the bank to say they could access its data.

**The paperwork failure.** The contract required certificates of destruction. Instead, the buyer issued *certificates of indemnification*, which only said it had taken possession and the risk of loss. The moving company forwarded them calling them certificates of destruction, and the SEC found the bank did not review them; had it done so, it would have seen an unvetted sub-vendor and that the drives were not being wiped. The moving company also invoiced for wiping and degaussing that was never done.

**A second failure, in encryption.** Servers decommissioned from local branch offices were missing, 42 of them potentially holding unencrypted customer data. The devices had encryption capability, but it was not activated until 2018, and then, because of a manufacturer flaw, encrypted only newly written data. That is exactly the precondition for cryptographic erase from lesson 13: data written in plaintext before encryption is turned on stays plaintext.

**Outcome.** In July 2020 the bank notified about 15 million customers. The OCC (Office of the Comptroller of the Currency, a US bank regulator) assessed a USD 60 million penalty on 8 October 2020 for failures including vendor oversight and keeping an "appropriate inventory of customer data stored on the decommissioned hardware devices". The SEC added USD 35 million on 20 September 2022.

**Animation: Where the chain of custody broke**
1. Morgan Stanley hands thousands of devices to the moving company, under a contract that requires wiping and certificates of destruction.
2. At first the mover works with an e-waste firm that wipes or destroys drives and issues real certificates of destruction.
3. Then the mover switches to selling unwiped drives to another firm. That firm issues certificates of indemnification, which say nothing about wiping.
4. The mover forwards them labelled as certificates of destruction, and invoices for wiping. Nobody at the bank reads them.
5. Drives are resold online. A buyer finds the bank's data and emails the bank in October 2017, which prompts the bank's investigation.

**What a programme needs** (SP 800-88 Rev. 2 and the case together):

- **Inventory of data-bearing assets** by serial number, with the classification of the data each held. You cannot reconcile what you never listed.
- **A decision per asset**: reuse inside, reuse outside, return, or dispose; Rev. 2 treats devices that will not come back (warranty exchanges, resale, recycling) as leaving organisational control, and the choice of method must account for that.
- **Vendor oversight**: vetted vendors, no unapproved subcontractors, on-site sanitisation or tracked transport for high-sensitivity media.
- **A certificate per device**. Rev. 2 lists what it should record: manufacturer, model, serial number, media type and source, method (clear, purge, destroy), technique (for example crypto erase or degauss), tool and version, verification method, and the people who performed the verification and validation.
- **Reconciliation**: every serial number that left must match a certificate, and a missing or unsigned one is a potential breach to investigate.

```
import csv, io

inventory = io.StringIO("""serial,asset,holds_customer_data
ZA1K9,db-01 disk 1,yes
ZA1L2,db-01 disk 2,yes
ZA7Q4,file-02 disk 1,yes
TP-0091,backup tape 91,yes
SW-33,core switch,no
""")
certificates = io.StringIO("""serial,method,technique,verified_by
ZA1K9,purge,crypto erase,R. Diaz
ZA1L2,purge,crypto erase,R. Diaz
TP-0091,destroy,incinerate,
""")

certs = {row["serial"]: row for row in csv.DictReader(certificates)}
for row in csv.DictReader(inventory):
    if row["holds_customer_data"] != "yes":
        continue
    c = certs.get(row["serial"])
    if c is None:
        print(f"MISSING  {row['serial']:8} {row['asset']}: no certificate, treat as lost")
    elif not c["verified_by"]:
        print(f"UNVERIFIED {row['serial']:6} {row['asset']}: {c['method']} claimed, nobody verified")
```
*Python 3, run as shown. Output: `MISSING  ZA7Q4    file-02 disk 1: no certificate, treat as lost` and `UNVERIFIED TP-0091 backup tape 91: destroy claimed, nobody verified`. The switch has no customer data and is skipped.*

> **key:** Disposal is a chain of custody: inventory by serial number, sanitise to the data's classification, use vetted vendors, require a per-device certificate naming method, tool and verifier, and reconcile every serial. Read the certificates.

**Quiz:** A vendor returns a PDF titled 'Certificate of Destruction' listing a batch number but no serial numbers or method. What should the asset owner do?
A. Accept it: the title says destruction
B. File it and close the ticket
C. Reject it until it lists each device's serial number, the sanitisation method and technique, and who verified it, then reconcile against the inventory
D. Ask the vendor to add a company logo

*Answer:* C. Reject it until it lists each device's serial number, the sanitisation method and technique, and who verified it, then reconcile against the inventory. A certificate is only evidence if it can be matched device by device to the inventory and says what was done and by whom (SP 800-88 Rev. 2's list). In Morgan Stanley's case, documents that were not certificates of destruction at all went unreviewed.

**Quiz:** Branch servers had disk encryption switched on years after deployment, and the product encrypted only newly written data. Why does a later cryptographic erase not sanitise them?
A. The data written before encryption was enabled is still plaintext on the disks, and destroying the key does nothing to it
B. Crypto erase never works on servers
C. The keys were too short
D. Crypto erase needs internet access

*Answer:* A. The data written before encryption was enabled is still plaintext on the disks, and destroying the key does nothing to it. Cryptographic erase only removes access to what was encrypted. SP 800-88 Rev. 2 makes 'no sensitive data previously stored in plaintext' a precondition, and the SEC order describes exactly this flaw.

## Lesson 15: Putting it together: a data security programme, and practice

Each lesson closed one gap from lesson 1's picture of copies. A programme runs all of them continuously, for every dataset, with owners and measurements. Here is the loop, with the question each stage answers and the case that showed what happens without it:

- **Find** (lesson 2): where is it? *Pegasus*: one bucket mixed crew data, source code and secrets and was open to the internet until outsiders found it.
- **Label** (3): how bad is disclosure? Classification by damage, high-water mark, labels tools can read.
- **Keep less** (4): do we need it? *Tea*: ID photos promised to be deleted were still there.
- **Protect** (5 to 8): who can cause decryption, see real values, run which SQL? *OPM*: encryption cannot stop valid logins.
- **Watch** (9 to 12): who read it, where is it going, does behaviour fit? *Snowflake* and *Tesla*: valid access, abnormal use.
- **Destroy** (13, 14): is it really gone from every device? *Morgan Stanley*: drives sold with data on them.

**Animation: The data security loop, and where each control sits**
1. Discovery feeds the inventory; classification turns each inventory entry into a label and handling rules.
2. Labels drive minimisation (retention schedules) and protection (encryption layer, tokens, masks, grants) per class.
3. Monitoring uses the same labels and detectors: audit logs on restricted columns, DLP on outbound channels, insider risk combining both with HR context.
4. At end of retention or end of device life, data is destroyed by deletion jobs, crypto erase or physical destruction, with certificates.
5. Findings loop back: every DLP hit or audit alert in an unexpected place is a discovery result that updates the inventory.

**Measures that tell you the programme works** (each should have an owner and a trend):

- Share of known data stores scanned by discovery in the last 30 days, and the number of restricted findings in unexpected places.
- Share of Restricted fields with field-level encryption or tokenisation; number of roles with table-level access to restricted columns.
- Retention jobs: records past their deletion date that still exist, per store, including backups.
- DLP: precision of each blocking rule on reviewed samples, override rate, and overrides per user.
- Insider risk: alerts reviewed within the agreed time; departures with access fully removed by the last day.
- Disposal: devices retired versus certificates received and reconciled; anything unmatched is open.

```
# Monthly programme measures from exported counts (illustrative numbers)
stores_known, stores_scanned_30d = 140, 112
dlp_blocks, dlp_overrides = 420, 63
reviewed_alerts, true_alerts = 200, 58
devices_retired, certs_reconciled = 96, 91
records_past_retention = {"crm": 0, "tickets": 18250, "backups": 0}

print(f"discovery coverage      {stores_scanned_30d / stores_known:.0%}")
print(f"DLP override rate       {dlp_overrides / dlp_blocks:.0%}")
print(f"DLP precision (sampled) {true_alerts / reviewed_alerts:.0%}")
print(f"disposal reconciled     {certs_reconciled}/{devices_retired}, open: {devices_retired - certs_reconciled}")
print("past retention          " + ", ".join(f"{k}={v}" for k, v in records_past_retention.items() if v))
```
*Python 3, run as shown, on illustrative counts. Output: `discovery coverage 80%`, `DLP override rate 15%`, `DLP precision (sampled) 29%`, `disposal reconciled 91/96, open: 5`, `past retention tickets=18250`. The last two lines are open findings, not statistics.*

**Where to practise (legally).** Use only systems you own or have written permission to test.

- [PortSwigger Web Security Academy: Information disclosure](https://portswigger.net/web-security/information-disclosure) has free labs on data leaking through error messages, backups and debug pages.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) is a deliberately insecure shop; its guide has a [Sensitive Data Exposure](https://pwning.owasp-juice.shop/companion-guide/latest/part2/sensitive-data-exposure.html) chapter of challenges. Run it locally and find what it leaks.
- [CyLab Security Academy](https://cylabacademy.org/) (free challenges from Carnegie Mellon University's CyLab) and the free rooms on [TryHackMe](https://tryhackme.com/) and [Blue Team Labs Online](https://blueteamlabs.online/) cover log analysis and investigations like lessons 9 and 12.
- Build your own: initialise a local PostgreSQL, recreate lesson 8's roles and the revoke trap, and write the lesson 14 reconciliation for your own home devices before you sell one.

> **key:** Data security is a loop: find, label, keep less, protect, watch, destroy, with each finding feeding back into the inventory. Measure each stage, and judge controls by who can still cause the data to be read.

**Quiz:** A company encrypts every database with TDE, runs DLP on email, and has never run discovery. Which lesson-1 gap remains widest?
A. Data in transit
B. The databases' backups
C. Side-effect copies (exports, tickets, shares, buckets) that nobody knows exist, so no control is applied to them
D. Outbound email

*Answer:* C. Side-effect copies (exports, tickets, shares, buckets) that nobody knows exist, so no control is applied to them. TDE protects the known databases and their backups against stolen media, and email DLP covers one channel. Without discovery, copies elsewhere are unprotected and unmonitored: the Pegasus pattern.

**Quiz:** Which pairing of case and missing control is right?
A. Tea 2025: no TLS on uploads
B. Snowflake 2024: no field-level encryption
C. OPM 2015: no data classification
D. Morgan Stanley: no per-device certificate review or serial reconciliation

*Answer:* D. Morgan Stanley: no per-device certificate review or serial reconciliation. Morgan Stanley's failures were vendor oversight, unreviewed certificates and missing inventory. Tea's was retention not enforced; the Snowflake thefts used valid credentials without MFA or network allow lists; at OPM, officials said encryption would not have stopped attackers with valid credentials.

## Sources

- [NIST SP 800-88 Rev. 2: Guidelines for Media Sanitization (2025)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf)
- [Wei, Grupp, Spada, Swanson: Reliably Erasing Data From Flash-Based Solid State Drives (FAST 2011)](https://www.usenix.org/legacy/event/fast11/tech/full_papers/Wei.pdf)
- [OCC: USD 60 million civil money penalty against Morgan Stanley (2020)](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-134.html)
- [SEC: Morgan Stanley Smith Barney charged with failing to protect customer data (2022)](https://www.sec.gov/newsroom/press-releases/2022-168)
- [SEC order in the matter of Morgan Stanley Smith Barney LLC (34-95832)](https://www.sec.gov/files/litigation/admin/2022/34-95832.pdf)
- [NIST FIPS 199: Standards for Security Categorization](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.199.pdf)
- [Executive Order 13526: Classified National Security Information](https://www.archives.gov/isoo/policy-documents/cnsi-eo.html)
- [GDPR, Regulation (EU) 2016/679 (Publications Office)](http://publications.europa.eu/resource/cellar/3e485e15-11bd-11e6-ba9a-01aa75ed71a1.0006.03/DOC_1)
- [NIST SP 800-111: Guide to Storage Encryption Technologies for End User Devices](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-111.pdf)
- [Microsoft Learn: Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption)
- [Microsoft Learn: Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine)
- [Microsoft Learn: Always Encrypted with secure enclaves](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves)
- [Microsoft Learn: Dynamic data masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking)
- [Google Cloud Sensitive Data Protection: Pseudonymization](https://cloud.google.com/sensitive-data-protection/docs/pseudonymization)
- [NIST SP 800-38G Rev. 1 (2nd public draft): format-preserving encryption](https://csrc.nist.gov/pubs/sp/800/38/g/r1/2pd)
- [PostgreSQL documentation: GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
- [pgAudit: PostgreSQL audit extension (README)](https://github.com/pgaudit/pgaudit)
- [Mandiant: UNC5537 targets Snowflake customer instances (2024)](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
- [Microsoft Purview: credit card number entity definition](https://learn.microsoft.com/en-us/purview/sit-defn-credit-card-number)
- [Microsoft Purview: exact data match sensitive information types](https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits)
- [Microsoft Purview: Learn about endpoint DLP](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about)
- [CISA: Defining insider threats](https://www.cisa.gov/topics/physical-security/insider-threat-mitigation/defining-insider-threats)
- [SEI CERT: Common Sense Guide to Mitigating Insider Threats, 7th ed. (2022)](https://www.sei.cmu.edu/library/common-sense-guide-to-mitigating-insider-threats-seventh-edition/)
- [Confidential Computing Consortium: Hardware-based trusted execution (white paper)](https://confidentialcomputing.io/wp-content/uploads/sites/10/2023/03/CCC_outreach_whitepaper_updated_November_2022.pdf)
