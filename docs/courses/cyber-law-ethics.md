# Cyber law, ethics and the security researcher

The legal and ethical line in security work, from the CFAA after Van Buren, the Computer Misuse Act and Budapest to DMCA 1201, export controls, evidence, ethics codes and whistleblowing.

Security · Foundation · 14 lessons · about 165 minutes · https://devdump.katkode.com/courses/cyber-law-ethics

Why it matters: CISSP Domain 1 (legal, regulatory, ethics), CyBOK Law and Regulation KA, every university syllabus has an ethics/law unit; existing coverage is one lesson in security-basics and EU law in risk-governance. Foundation because it is needed before any offensive course.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain the CFAA's access, damage and loss provisions and apply Van Buren's gates-up-or-down test to an insider case
- Classify conduct under the Computer Misuse Act sections and explain who can give consent and when UK law reaches abroad
- Explain how the Budapest Convention handles dual-use tools, data preservation and cross-border evidence
- Decide when DMCA 1201, trade secret law or export controls affect a research project, and what the exemptions cover
- Design security monitoring and evidence handling that respects interception law and survives challenge in court
- Apply the ISC2 and ACM codes and the Menlo principles to a research or disclosure dilemma
- Choose a lawful escalation path when your own organisation conceals a breach, using the Uber and Twitter cases

## Lesson 1: Three questions before you touch a system: law, permission, ethics

*Security from zero* ended with one rule: authorisation is the line. This course looks at that line closely, because the people who get into trouble are rarely criminals who knew they were crossing it. They are reporters, students, employees and researchers who thought they were on the right side.

Tiny example. You are hired to test a shop's website. During the test you notice the shop's payment page is served by a separate company. You could test it, technically. Should you? Three different questions decide, and they have three different sources of answers.

1. **Is it legal?** Answered by **law**: statutes (laws passed by a parliament or congress, such as the US Computer Fraud and Abuse Act) and court decisions that interpret them. Breaking criminal law can mean prosecution by the state; breaking civil law can mean being sued by the person you harmed.
2. **Is it authorised?** Answered by the **owner of the system**, usually through a **contract** or written policy: a statement of work, rules of engagement, a bug bounty's published scope. Most computer crime laws make lack of authorisation the core of the offence, so this question feeds straight back into the first.
3. **Is it right?** Answered by **ethics**: the duties you owe to people affected, set out in professional codes and research guidelines. Something can be legal and authorised and still cause harm you should not cause.

In the shop example the answer to question 2 is no: your client cannot authorise testing of a system it does not own, so the payment provider is out of scope until that provider agrees.

**Animation: Three gates between an idea and an action**
1. Every action you plan in security work passes three separate checks. They come from different places, so one answer never settles the other two.
2. Law: computer misuse statutes make unauthorised access a crime in most countries. Courts decide what words like 'authorization' mean (lessons 2 to 6).
3. Permission: only the owner of a system can authorise you, and only within the scope they set. Your client does not own the payment provider's servers.
4. Ethics: professional codes ask whether the action could harm people who never agreed to it, such as the provider's other customers (lessons 12 and 13).
5. Only when all three gates pass do you act, and you keep a record that shows they did. Here the scope has to be extended in writing first.

Permission is precise, so treat it as data. Professional testers turn the written scope into a check that runs before every tool does. The script below encodes a scope from a signed agreement: one address block, one excluded host (the client's payment gateway, which belongs to someone else), and a time window. The addresses are from ranges reserved for documentation ([RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)), so they reach no real system.

```
import ipaddress
from datetime import datetime, timezone

# From the signed rules of engagement (documentation addresses)
SCOPE = [ipaddress.ip_network("203.0.113.0/28")]
EXCLUDE = [ipaddress.ip_address("203.0.113.5")]   # client's payment gateway
WINDOW = (datetime(2026, 12, 1, 9, tzinfo=timezone.utc),
          datetime(2026, 12, 5, 17, tzinfo=timezone.utc))

def allowed(target, when):
    ip = ipaddress.ip_address(target)
    if ip in EXCLUDE:
        return "NO: explicitly excluded"
    if not any(ip in net for net in SCOPE):
        return "NO: not in scope"
    if not (WINDOW[0] <= when <= WINDOW[1]):
        return "NO: outside the agreed window"
    return "yes"

now = datetime(2026, 12, 2, 14, tzinfo=timezone.utc)
for t in ["203.0.113.4", "203.0.113.5", "203.0.113.20"]:
    print(t, allowed(t, now))
print("203.0.113.4", allowed("203.0.113.4", datetime(2026, 12, 6, 10, tzinfo=timezone.utc)))

# Output:
# 203.0.113.4 yes
# 203.0.113.5 NO: explicitly excluded
# 203.0.113.20 NO: not in scope
# 203.0.113.4 NO: outside the agreed window
```
*Run with Python 3. The same host is allowed on 2 December and refused on 6 December: permission has dates.*

**Where the law comes from changes with where you stand.** CyBOK, the Cyber Security Body of Knowledge (a reference that maps the field into knowledge areas), separates three kinds of jurisdiction (a state's legal reach): *prescriptive* (which conduct a state's laws claim to cover), *juridical* (which courts may decide a case) and *enforcement* (who can actually arrest or fine you). Its Law and Regulation chapter notes that a person in one country who attacks a computer in another may break the criminal law of both. A test that is legal where you sit can be a crime where the server sits (lesson 6).

This course explains the law so you can recognise risk and ask the right questions. It is not legal advice; for a real decision, ask a lawyer in the relevant country.

> **warn:** "It was public, so it was allowed" is the most common mistake. The ACM Code of Ethics says it directly: "A system being publicly accessible is not sufficient grounds on its own to imply authorization." Lesson 4 shows the opposite mistake too: officials calling ordinary viewing of a public page a crime.

> **key:** Ask three questions every time: is it legal (law), is it authorised (the owner, in writing, in scope), is it right (harm to others). Keep evidence of each answer before you start.

**Quiz:** A client signs a test agreement covering 'all our cloud servers'. One server in the list is actually run by a hosting company on shared hardware. What is the right move?
A. Test it: the client listed it, so it is in scope
B. Confirm ownership and get the hosting provider's terms or consent before testing anything that is not the client's to authorise
C. Test it gently, at night, so nobody notices
D. Skip the agreement and rely on the bug bounty rules of the hosting company

*Answer:* B. Confirm ownership and get the hosting provider's terms or consent before testing anything that is not the client's to authorise. Only someone entitled to control a system can authorise access to it. A client's list proves what the client believes, not what it owns. Many cloud providers publish their own testing policies; read them and keep the result with the agreement.

**Quiz:** Which of these is an ethics question rather than a legal or authorisation question?
A. Does section 1 of the Computer Misuse Act cover this scan?
B. Did the client sign the rules of engagement?
C. Should we publish a technique that is legal and authorised but would let others hurt patients before hospitals can patch?
D. Is the target address inside the agreed range?

*Answer:* C. Should we publish a technique that is legal and authorised but would let others hurt patients before hospitals can patch?. The first is law, the second and fourth are authorisation. Whether to publish a lawful finding, and when, turns on the harm it could do to people outside the contract, which is the subject of professional ethics codes and of coordinated disclosure.

## Lesson 2: The CFAA: access, authorisation, damage and loss

The US **Computer Fraud and Abuse Act** (CFAA, 18 U.S.C. 1030) is the law most often quoted to security people, because it covers almost any computer you will touch. The Supreme Court explained in *Van Buren* (next lesson) that its main prohibition now applies, at a minimum, to all information from all computers that connect to the internet, through the definition of a **protected computer**: one used in or affecting interstate or foreign commerce or communication.

Tiny example. Someone guesses a former colleague's password and reads their email. Someone else floods a shop's site until it falls over. Someone else threatens to leak a database unless paid. All three are CFAA offences, but different sections, with different elements and penalties.

The sections a security practitioner meets most:

- **1030(a)(2)**: intentionally accessing a computer **without authorization** or **exceeding authorized access**, and thereby obtaining information. Penalties range from misdemeanours (minor crimes, at most a year in US federal law) to felonies of up to 5 years when aggravated, and 10 for a repeat offence.
- **1030(a)(5)**: knowingly transmitting a program, code or command and intentionally causing **damage** without authorisation; or accessing without authorisation and recklessly causing damage, or causing damage and loss.
- **1030(a)(7)**: with intent to extort money, sending threats to damage a computer or to obtain or reveal its information.

The CFAA also lets victims **sue** (1030(g)), but only if the conduct involves one of the listed harms, most often a **loss** of at least USD 5,000 in a one-year period. The suit must start within two years of the act or of discovering the damage.

Three definitions carry the weight:

- **Exceeds authorized access** (1030(e)(6)): to access a computer with authorisation and use that access to obtain or alter information the accesser "is not entitled so to obtain or alter". The meaning of those words was fought over for decades.
- **Damage** (1030(e)(8)): any impairment to the integrity or availability of data, a program, a system or information. Note the CIA words from *Security from zero*: confidentiality is protected by (a)(2), integrity and availability by (a)(5).
- **Loss** (1030(e)(11)): any reasonable cost to any victim, including responding to the offence, assessing the damage, restoring data or systems, and revenue lost or costs incurred because service was interrupted.

The Supreme Court noted that damage and loss both focus on **technological harms** to data and systems, which is part of why it read the statute narrowly.

Because loss decides whether a civil suit is possible, incident responders keep cost records from the first hour. The script below adds up loss items the way 1030(e)(11) describes them: response time, restoration, and revenue lost while a service was down. The numbers are invented for a small shop.

**Animation: Adding up CFAA loss for a small incident**
1. The civil remedy needs loss of at least USD 5,000 in one year (other listed harms, such as physical injury or a threat to public health or safety, also qualify, but this is the common one).
2. Responding to the offence counts as loss: 18 hours of an incident responder's time at 150 per hour is 2,700.
3. Restoring the database to its condition before the offence also counts: total 3,600.
4. Revenue lost because checkout was interrupted counts too, and the total reaches exactly 5,000.
5. Threshold met. Without the time records, the shop could not show this; responders' notes become legal evidence (lesson 11).

**Predict:** A researcher runs a scanner against a company's website without permission. Nothing is read and nothing breaks, but the company spends USD 6,000 of staff time investigating the alarms. Which CFAA idea makes this costly for the researcher?

*Answer:* **Loss.** Under 1030(e)(11), the reasonable cost of responding to an offence counts as loss even when no data was damaged, and USD 5,000 in a year is enough for a civil suit, if the conduct is a CFAA violation in the first place. Whether touching a public site without permission is itself a violation is not fully settled: in *hiQ Labs v. LinkedIn* (2022) the Ninth Circuit reasoned that public web pages likely have no gate to be 'without authorization' for, but other courts and laws differ; what is certain is that unrequested testing creates costs that someone may try to recover. The safe route is the same as always: written permission, or a published programme whose scope covers it.

> **warn:** Two failure modes for beginners: thinking "no damage, no crime" ((a)(2) only needs access plus obtaining information), and thinking "no money taken, no loss" (response costs are loss).

**Defender view.** For an organisation, the CFAA is a tool as well as a risk. Logs that show exactly which areas an intruder reached support the *access* element; preserved cost records support *loss*; clear access rules (which roles may open which data) make the *authorization* question answerable. Banners and terms matter less than you might expect, as the next lesson shows.

> **key:** CFAA in one line each: (a)(2) access without or beyond authorisation that obtains information; (a)(5) causing damage; (a)(7) extortion; (g) civil suits, usually needing USD 5,000 of loss in a year. Damage means impaired integrity or availability; loss includes the cost of responding.

**Quiz:** Which cost is clearly 'loss' under 18 U.S.C. 1030(e)(11)?
A. The price of the attacker's laptop
B. The time staff spent responding to the intrusion and restoring the system
C. The company's future marketing budget
D. Nothing, unless data was deleted

*Answer:* B. The time staff spent responding to the intrusion and restoring the system. The definition lists responding to an offence, conducting a damage assessment, restoring data and systems, and revenue lost or costs incurred because of an interruption of service. It does not require deleted data.

**Quiz:** An insider uses their own valid login to copy files they are allowed to read, then sells them. Which CFAA phrase is the main legal question?
A. Whether they 'exceeded authorized access'
B. Whether the files caused 'damage'
C. Whether the act was 'extortion' under (a)(7)
D. Whether the computer was 'protected'

*Answer:* A. Whether they 'exceeded authorized access'. The login was valid, so 'without authorization' is unlikely; the question is whether obtaining those files exceeded authorised access. That is exactly the question Van Buren answered in 2021, next lesson.

## Lesson 3: Van Buren (2021): gates up or down, not good or bad motives

Before 2021, US appeals courts disagreed about "exceeds authorized access". Some read it to cover anyone who broke a rule about *why* they used data (a **purpose** limit). Others read it to cover only people who got into data they were not allowed to open at all (an **access** limit). Under the first reading, millions of people who check the news on a work computer against company policy would be committing a federal crime.

Tiny example. A bank clerk may look up any customer's balance. One evening the clerk looks up a neighbour's balance out of curiosity. The bank's policy forbids it. Is that a computer crime, or a job violation for the bank to punish?

**The facts**, from the Supreme Court's opinion. Nathan Van Buren was a police sergeant in Georgia. A man named Andrew Albo, who was secretly working with the FBI (Federal Bureau of Investigation), asked Van Buren to search a state law enforcement database for a licence plate, for around USD 5,000. Van Buren used his own valid credentials in the patrol car to run the search. Department training forbade using the database for any personal use, so Van Buren knew the search broke policy.

The government charged a felony under 1030(a)(2): the search, it argued, exceeded authorised access because its purpose was improper. A jury convicted, the court sentenced Van Buren to 18 months in prison, and the Eleventh Circuit (the federal appeals court for Georgia) affirmed.

**The decision**, 3 June 2021, written by Justice Amy Coney Barrett for six justices. The holding: a person "exceeds authorized access" when they access a computer with authorisation but then obtain information located in particular areas of the computer, such as files, folders or databases, that are off-limits to them. It does not cover people who have improper motives for obtaining information that is otherwise available to them.

The Court called this a **gates-up-or-down** inquiry: you either can or cannot access a system ("without authorization"), and you either can or cannot access certain areas inside it ("exceeds authorized access"). Purpose does not enter into either. The Court added that the government's reading "would attach criminal penalties to a breathtaking amount of commonplace computer activity". Justice Clarence Thomas, joined by two others, dissented, arguing that "entitled" depends on the circumstances of access.

**Animation: Gates up or down: the same database, three people**
1. One database, two areas. The system lets officers into the plates area and keeps the personnel area closed to them.
2. Van Buren's search: valid login, plates area, which was open to him. Gate up, gate up. The bribe made the purpose improper, but under the holding that is not what 'exceeds authorized access' measures.
3. Officer B, same login type, gets into the personnel area that is off-limits to officers. That is the 'exceeds authorized access' kind: an area their access does not extend to.
4. An outsider with no login who gets in at all is the 'without authorization' kind: the first gate was down for them.
5. The Court left one question open (footnote 8): whether the gates must be built in code, or can also be drawn by contracts or policies. Prosecutors' own policy now leans to code (below).

In code, the gate is whatever the system's authorisation check enforces. The function below is the database's view of the world: it knows roles and areas, and nothing about motives. Van Buren passed this check; the bribe was invisible to it.

```
# What the database itself enforces: which areas each role may open
GATES = {
    "officer":  {"plates", "warrants"},
    "hr_admin": {"plates", "warrants", "personnel"},
}

def can_open(role, area):
    return area in GATES[role]      # the code never asks "why?"

# Van Buren: an officer runs a plate search for a bribe
print("plates:", can_open("officer", "plates"))
# a different case: an officer opens the personnel files
print("personnel:", can_open("officer", "personnel"))

# Output:
# plates: True
# personnel: False
```
*If an officer somehow obtained personnel records despite the False (a bug, a borrowed session), they would be inside an area their access does not extend to.*

**What prosecutors do now.** In May 2022 the US Department of Justice revised its charging policy for the CFAA (Justice Manual 9-48.000). Two parts matter to you:

- Prosecutors **should decline** when the evidence shows the conduct consisted of, and the defendant intended, **good-faith security research**: accessing a computer solely for good-faith testing, investigation or correction of a security flaw, in a manner designed to avoid harm, with the results used mainly to promote security. Research done "to extort the owners" is called research but is not in good faith.
- The Department will not bring "exceeds authorized access" cases on the theory that a **contract, terms of service or policy** limited what the defendant could open, except where such a document entirely prohibits access to particular areas. For exceeding authorised access it looks for a division established "through computer code or configuration".

A policy is not a law: it binds federal prosecutors, not states and not civil plaintiffs.

The UK courts met the same question decades earlier. The Crown Prosecution Service's guidance describes *DPP v Bignell* (1998; DPP is the Director of Public Prosecutions, who brought the case): two police officers who were allowed to request data from the Police National Computer for policing purposes had an operator fetch data for personal use, and the court held they had not committed the section 1 unauthorised access offence. In *R v Bow Street Magistrates' Court, ex parte Allison* (House of Lords, 1999), an employee authorised to access some client accounts was guilty for opening accounts they knew they were not authorised to access; the CPS (Crown Prosecution Service) guidance draws from it that the employer must clearly define the limits of the employee's authority. Lesson 5 covers that Act.

> **warn:** Van Buren is not a licence. Misusing data you may open can still be fraud, a privacy violation, a breach of contract, a firing offence or a state crime (lesson 4). And it says nothing about getting past a gate that is down: guessing a password or exploiting a bug to reach an area is still the off-limits kind.

> **key:** After Van Buren: 'without authorization' asks whether you may enter the system at all; 'exceeds authorized access' asks whether you entered an area your access does not extend to. Motive is not the test. DOJ policy adds: decline good-faith research, and do not charge contract-only theories.

**Quiz:** A support engineer may read every customer ticket. They read a celebrity's ticket out of curiosity, against company policy. Under Van Buren's holding, is that 'exceeds authorized access'?
A. Yes, because the purpose violated policy
B. Yes, because celebrities' data is special
C. No, because the ticket area was open to them; it may still be a firing offence or break other laws
D. No, because the CFAA only covers outsiders

*Answer:* C. No, because the ticket area was open to them; it may still be a firing offence or break other laws. The information sat in an area the engineer's access extended to, and Van Buren says improper motive is not the test. The CFAA also covers insiders (exceeding authorised access is the insider clause), and other laws and policies can still apply.

**Quiz:** Why did the Court mention 'damage' and 'loss' when reading the statute?
A. Both focus on technological harms to data and systems, which fits a law aimed at hacking, not at misuse of information people may legitimately see
B. They prove Van Buren caused USD 5,000 of loss
C. They define the purpose test the government wanted
D. They only apply to civil cases, so they are irrelevant

*Answer:* A. Both focus on technological harms to data and systems, which fits a law aimed at hacking, not at misuse of information people may legitimately see. The opinion reasons from the statute's structure: the civil remedy's definitions of damage and loss address technological harm, which would be 'ill fitted' to remedying misuse of information employees permissibly access.

## Lesson 4: View source is not hacking: the Missouri teachers' SSNs (2021)

Every browser can show the **source** of a page: the HTML (Hypertext Markup Language) the server sent, including parts the page does not display. Pressing a key to view it reads what you were already given. In October 2021 a state governor called doing exactly that a crime.

Tiny example. A school's website shows you a teacher's name and subjects. The server also sends the teacher's Social Security number (SSN, the US national identity number widely used for credit and tax), tucked into the page in a field the layout hides. You never asked for it, and you broke no gate to see it: it is in your browser's memory already.

**The case**, from the US Press Freedom Tracker and the Missouri Independent's report published by KCUR (Kansas City public radio). Josh Renaud, a reporter at the St. Louis Post-Dispatch, found that a public search tool of Missouri's Department of Elementary and Secondary Education (DESE) placed educators' Social Security numbers in the HTML source of its pages; the Press Freedom Tracker puts the exposure at about 100,000 educators. Renaud confirmed three numbers by contacting the teachers, reported the flaw to the state, and the paper held its story until the numbers were removed.

Governor Mike Parson then called the reporter a hacker, said the case had been referred to the county prosecutor and the State Highway Patrol, and said "we will not let this crime against Missouri teachers go unpunished". KCUR reports that an FBI agent had told the department the incident "is not an actual network intrusion".

**Animation: Missouri, October 2021 to February 2022**
1. The reporter uses the public teacher search like anyone else. The server's reply contains more than the page shows.
2. Viewing the source shows a Base64 string; decoding it gives an SSN. Three teachers confirm the numbers are theirs.
3. The flaw is reported to the state, and the paper waits until the numbers are removed before publishing.
4. The governor calls the reporter a hacker and refers the case to the county prosecutor and the Highway Patrol.
5. On 11 February 2022 the Cole County prosecutor declines to file charges, saying the issues were resolved through non-legal means.

**What "decoded" meant.** The Register reports that the SSNs were encoded in **Base64**, a standard way of writing any bytes using 64 printable characters ([RFC 4648](https://www.rfc-editor.org/rfc/rfc4648)). Encoding is reversible by anyone, with no key; encryption is not. The sketch below is a simplified illustration of the pattern, not DESE's actual code, using a made-up number.

```
import base64

teacher = {"name": "A. Example", "cert": "Mathematics 5-9",
           "ssn": "900-12-3456"}          # made-up number

# VULNERABLE: the server puts the SSN in the page "for later",
# Base64-encoded, and only hides it from the visible layout
def render_vulnerable(t):
    blob = base64.b64encode(t["ssn"].encode()).decode()
    return (f'<td>{t["name"]}</td><td>{t["cert"]}</td>'
            f'<input type="hidden" name="k" value="{blob}">')

# FIXED: the server never sends what the page does not display
def render_fixed(t):
    return f'<td>{t["name"]}</td><td>{t["cert"]}</td>'

html = render_vulnerable(teacher)
print(html)
hidden = html.split('value="')[1].split('"')[0]
print("decoded:", base64.b64decode(hidden).decode())   # no key needed
print(render_fixed(teacher))

# Output:
# <td>A. Example</td><td>Mathematics 5-9</td><input type="hidden" name="k" value="OTAwLTEyLTM0NTY=">
# decoded: 900-12-3456
# <td>A. Example</td><td>Mathematics 5-9</td>
```
*The fix is on the server: never send data the page should not show. Hiding a field, encoding it or minifying the page changes nothing about who received it.*

**Why there was still legal risk.** Missouri's statute on tampering with computer data (RSMo 569.095; RSMo is the Revised Statutes of Missouri) is broader than the CFAA. Among other things it covers a person who, without authorisation or reasonable grounds to believe they have it, "accesses a computer ... and intentionally examines information about another person", or who discloses or takes data. The basic offence is a class A misdemeanour. Prosecutor Locke Thompson said, as KCUR reports, that "there is an argument to be made" that the law had been violated, but declined, citing the resources a misdemeanour prosecution would need.

So the lesson is double. Viewing source is not breaking a gate, and the CFAA's gates test would struggle to call it unauthorised. But US states have their own computer crime laws, some written broadly, and a powerful official can make your life hard long before any court decides.

**Predict:** Renaud verified the finding by checking three numbers with the teachers. A colleague suggests downloading all 100,000 to measure the scale for the story. What should happen instead?

*Answer:* **Do not collect more than you need to prove the flaw.** Three confirmed records show the flaw is real; bulk collection adds legal exposure (Missouri's statute covers taking data and examining information about other people) and creates a second copy of sensitive data that you now must protect. Estimate scale from the system's own counts or ask the owner. The same minimal-access rule appears in disclosure policies and in the ACM Code's duty to avoid harm (lesson 12).

**Defender view.** The vulnerability is a classic *excessive data exposure*: the server returned fields the client did not need. Prevent it by building responses from an explicit list of fields for each view, reviewing API and page responses in tests for sensitive patterns such as SSNs, and treating anything sent to a browser as public. Detect it by scanning your own pages and API responses for identifiers. Respond the way the reporter made possible: remove the data, check logs for bulk retrieval, notify the people affected if the law requires it, and thank the reporter. Attacking the messenger tells every future finder to stay silent or go public first.

> **key:** Reading what a server sends you is not breaking in, but laws differ by state and country, and accusations can come anyway. Collect the minimum to prove a flaw, report it privately, keep records, and wait for the fix.

**Quiz:** Which statement about Base64 is correct?
A. It is a weak form of encryption that needs a short key
B. It is an encoding that anyone can reverse without a key, so it protects nothing
C. It is a hash, so the original cannot be recovered
D. It is only used for images

*Answer:* B. It is an encoding that anyone can reverse without a key, so it protects nothing. Base64 (RFC 4648) maps bytes to 64 printable characters so they survive text channels. Decoding needs no secret. When officials said the reporter had 'unencrypted the source code' or 'decoded the HTML source code', they made an ordinary step sound like an attack.

**Quiz:** A reporter views page source on a public US state website and finds exposed personal data. Which risk does the Missouri case show remains even after Van Buren?
A. None: Van Buren makes all viewing of public pages legal everywhere
B. Only copyright claims
C. Only a civil CFAA suit
D. A broader state computer crime statute and public accusations, even if no gate was broken

*Answer:* D. A broader state computer crime statute and public accusations, even if no gate was broken. Van Buren interprets one federal statute. State laws such as Missouri's 569.095 use different words, including 'intentionally examines information about another person'. The prosecutor declined, but the case shows the risk is real.

## Lesson 5: The UK Computer Misuse Act, section by section

The UK's **Computer Misuse Act 1990** (CMA) is shorter than the CFAA, and its basic offence is drawn more widely: it needs no information obtained and no damage, only an act aimed at getting access you know is unauthorised. *Security from zero* listed its sections; here we read them closely and see how they apply to security work.

Tiny example. A student tries three passwords on a friend's account "as a joke" and fails every time. Under the CFAA, nothing was obtained, so the completed (a)(2) offence is missing, although 1030(b) separately punishes attempts. Under CMA section 1, the main offence itself may already be complete, because it is about causing a computer to perform a function *with intent* to secure unauthorised access.

The offences, from [legislation.gov.uk](https://www.legislation.gov.uk/ukpga/1990/18/contents):

- **[Section 1](https://www.legislation.gov.uk/ukpga/1990/18/section/1)**: causing a computer to perform any function with intent to secure (or enable) access to any program or data, where the access is unauthorised and you know it. The intent need not be aimed at any particular computer or data. Up to **2 years** on indictment (in a Crown Court).
- **Section 2**: section 1 committed with intent to commit or facilitate a further serious offence, such as fraud. Up to **5 years**.

- **[Section 3](https://www.legislation.gov.uk/ukpga/1990/18/section/3)**: any unauthorised act that you know is unauthorised, intending (or reckless as to) impairing a computer's operation, hindering access to data, or impairing a program or the reliability of data. Up to **10 years**. The CPS notes it covers DDoS (distributed denial of service) attacks, and impairment can be temporary.
- **[Section 3ZA](https://www.legislation.gov.uk/ukpga/1990/18/section/3ZA)** (added 2015): an unauthorised act causing, or creating a significant risk of, serious damage to human welfare, the environment, the economy or national security. Up to **14 years**, or **life** where the damage is to human life, health or national security.
- **[Section 3A](https://www.legislation.gov.uk/ukpga/1990/18/section/3A)**: making, adapting, supplying or obtaining an *article* (which includes any program or data) for use in a section 1, 3 or 3ZA offence (lesson 7).

**Animation: Maximum prison terms on indictment, Computer Misuse Act**
1. The two offences security people worry about most, unauthorised access and supplying tools, both carry up to 2 years.
2. Access with intent to commit a further offence such as fraud raises the maximum to 5 years.
3. Impairing a system, for example a DDoS or a destructive script, carries up to 10 years, whether the impairment was intended or reckless.
4. Serious damage to welfare, environment, economy or security: 14 years. Where the damage is to human life, health or national security the maximum is life imprisonment, which this chart cannot draw.

**What "unauthorised" means.** [Section 17](https://www.legislation.gov.uk/ukpga/1990/18/section/17) defines it twice. Access is unauthorised if you are not yourself entitled to control that kind of access, and you do not have consent to that kind of access from someone who is (17(5)). An act is unauthorised if you are not a person responsible for the computer and entitled to decide whether it may be done, and you do not have consent from such a person (17(8)).

Two consequences for testers. Consent must come from someone **entitled to control** the system, which is why a client cannot consent for its cloud provider. And consent is about **the kind** of access: permission to log in as a user is not permission to read the administrator's files.

**Distance does not help.** [Section 4](https://www.legislation.gov.uk/ukpga/1990/18/section/4) requires at least one "significant link" with the home country, and [section 5](https://www.legislation.gov.uk/ukpga/1990/18/section/5) says either is enough for section 1: the accused was in the country when acting, *or* the target computer was there. Since 2015, a UK national abroad can also be prosecuted if the act was an offence where it happened.

**No small-harm exception.** CyBOK notes that an EU directive only requires criminalising attacks that are "not minor", but the UK legislation contains no such de minimis exception (de minimis: too small for the law to care about).

**Reform is promised, not passed.** Researchers have long argued that section 1 criminalises routine work such as checking whether a server is exposed. According to Recorded Future News (May 2026), security minister Dan Jarvis pledged in December 2025 a statutory defence for researchers who meet certain safeguards, and the King's Speech in May 2026 included reform; its sources described the planned safeguards as narrow, tied to accreditation with the UK Cyber Security Council. Until Parliament passes new text, the 1990 Act applies as written.

**Predict:** A UK tester has a signed scope for a client's web app. Mid-test, the tester finds the admin panel's password in a public code repository and logs in as admin. The scope said 'authenticated testing as a standard user'. Is the admin login authorised?

*Answer:* **Probably not, and it is not worth finding out in court.** Section 17(5) makes consent specific to *the kind of access*. The scope granted standard-user access; admin access is a different kind. The right move is to stop, record the finding (a leaked admin credential is a critical issue by itself), and ask the client in writing whether testing with it is wanted. Many rules of engagement say exactly this: report credential finds, do not use them, unless agreed.

```
# Rules of engagement (extract): make 'the kind of access' explicit
authorised_by: "J. Okafor, CTO, Example Ltd (owner of all listed systems)"
scope:
  - app.shop.example           # web app, standard-user accounts only
  - 203.0.113.0/28
out_of_scope:
  - payments.psp.example       # third party: not Example Ltd's to authorise
access_kind: "authenticated as test users T1, T2; no admin functions"
found_credentials: "report immediately; do not use without written approval"
window: "2026-12-01T09:00Z to 2026-12-05T17:00Z"
emergency_contact: "+44 20 7946 0000 (24/7)"
```
*Section 17 asks who is entitled to consent and to what kind of access. A good scope answers both in writing, including what to do with credentials found mid-test. Names, domains and numbers here are fictional or reserved for examples.*

> **warn:** Under section 1 a failed attempt can be enough: the offence is about intent and knowledge, not success. 'I didn't get in' is not a defence to trying.

> **key:** CMA: s1 knowingly unauthorised access attempt (2 years); s2 with intent to commit a further offence (5); s3 unauthorised impairment (10); s3ZA serious damage (14 or life); s3A tools for those offences (2). Authorisation must come from someone entitled to control that kind of access.

**Quiz:** Under CMA section 5, which fact alone gives a section 1 offence a significant link to England and Wales?
A. The accused speaks English
B. The target server was in England at the time, even if the accused was abroad
C. The website uses a .uk domain name
D. The victim company is listed on the London Stock Exchange

*Answer:* B. The target server was in England at the time, even if the accused was abroad. Section 5(2) gives two links for section 1: the accused was in the home country when acting, or the computer containing the targeted program or data was. A domain name or a listing is not on the list.

**Quiz:** Which CMA section is most directly concerned with a DDoS attack that takes a council's website offline for an afternoon?
A. Section 3
B. Section 1
C. Section 3A
D. Section 17

*Answer:* A. Section 3. Section 3 covers unauthorised acts intended to impair, or reckless as to impairing, a computer's operation or access to data. The CPS guidance names DDoS and notes impairment can be temporary. Section 1 needs an intent to secure access; section 17 is definitions.

## Lesson 6: Crossing borders: the Budapest Convention and jurisdiction

Packets ignore borders; police do not. A researcher in Lisbon scans a server in Ohio owned by a Singapore company and hosted by a German provider. Which country's law applies, who can investigate, and how does evidence get from one country to another?

The answer starts with CyBOK's point from lesson 1: an act aimed at a computer in another country may be a crime in both countries. Making that workable needs countries to agree on what is a crime and how to help each other. That is what the **Budapest Convention** does.

Its formal name is the Council of Europe **Convention on Cybercrime** (European Treaty Series No. 185). It is called the Budapest Convention because it was signed in Budapest: the United States signed it there on 23 November 2001; the Council of Europe is an organisation of European states (separate from the EU), but the treaty is open to others. The US Senate's treaty document (Treaty Doc. 108-11) summarises it in three parts:

1. **Crimes** every party must have: illegal access (Article 2), illegal interception (3), data interference (4), system interference (5) and misuse of devices (6), plus computer-related forgery, fraud, child sexual abuse material and copyright infringement (7 to 10).
2. **Procedural powers** for investigators, such as preserving stored data quickly, collecting traffic data and intercepting content, with safeguards.
3. **International cooperation**: assistance between countries, including preserving data for another country and a 24/7 contact network.

Two details matter to security researchers.

- **Article 6 and dual use.** Programs can be used for good or for crime. The Convention only requires criminalising devices *designed or adapted primarily* for committing Article 2 to 5 offences, and only with the *intent* that they be used for them, and states that it "shall not be interpreted" to impose liability for the **authorized testing or protection** of a computer system.
- **Room for national choices.** Parties may add elements. The US declared that, under US law, illegal access includes an additional requirement of intent to obtain computer data, matching 1030(a)(2). That is why the same act can be a crime in one party's law and not in another's.

**Animation: Getting evidence across a border before it disappears**
1. A company in country B is attacked from a server hosted in country A. It reports to its own police, with log extracts and timestamps.
2. Logs at the provider may be deleted within days. Country B's investigators call country A's 24/7 point of contact (Article 35).
3. Under Article 29, country A orders the provider to preserve the specified data. Preservation is not disclosure: nothing is handed over yet.
4. Country B now has at least 60 days to send a formal mutual legal assistance request, which country A's courts process under its own law.
5. Only after that process is the evidence disclosed. Fast preservation, slow disclosure: that split is the Convention's answer to volatile data.

The timings are calculable. Article 16 lets a country order domestic preservation for up to 90 days (countries may allow renewal); under Article 29, data preserved at another party's request is kept for at least 60 days so that party can submit its **MLA** (mutual legal assistance: a formal request from one country's authorities to another's for evidence). The US Senate document notes the 24/7 network was inspired by one the G8 group of major industrialised countries created in 1998, and that the US contact is the Justice Department's Computer Crime and Intellectual Property Section.

```
from datetime import date, timedelta

# Budapest Convention, as summarised in US Senate Treaty Doc. 108-11:
# Art. 29: data preserved for another country is kept for at least
#          60 days, so that country can send a formal MLA request.
# Art. 16: a national preservation order may run up to 90 days
#          (countries may allow renewal).
preserved_on = date(2026, 3, 2)

print("data preserved:          ", preserved_on)
print("kept at least until:     ", preserved_on + timedelta(days=60))
print("90-day order would end:  ", preserved_on + timedelta(days=90))

# Output:
# data preserved:           2026-03-02
# kept at least until:      2026-05-01
# 90-day order would end:   2026-05-31
```
*Incident responders use dates like these to ask law enforcement early: a provider's logs often roll over before a formal request could arrive.*

**A second, global treaty.** The United Nations Convention against Cybercrime was adopted by the UN General Assembly on 24 December 2024 and opened for signature in Hanoi, Viet Nam, on 25 October 2025, according to UNODC (the UN Office on Drugs and Crime). It enters into force 90 days after the 40th ratification. Check its current status before relying on it.

**Defender view.** If your logs might become evidence abroad, keep them long enough to survive a preservation request, record time zones, and know your national reporting route (a CERT, computer emergency response team, or police cyber unit) before the incident.

> **warn:** Testing a system abroad from home does not put you under only your own country's law. Both CMA section 5 and CyBOK's analysis point the same way: the target's location can be enough.

> **key:** Budapest Convention (2001): common offences (Articles 2 to 6, with a carve-out for authorised testing), procedural powers, and cooperation: fast preservation (up to 90 days domestically; at least 60 days for a foreign request) and a 24/7 contact network.

**Quiz:** What does an Article 29 preservation request achieve on its own?
A. It hands the data to the requesting country immediately
B. It extradites the suspect
C. It stops the data being deleted while the formal mutual legal assistance request is prepared
D. It makes the conduct a crime in both countries

*Answer:* C. It stops the data being deleted while the formal mutual legal assistance request is prepared. Preservation freezes the data; disclosure needs a separate, formal request processed under the requested country's law. The Senate summary describes at least sixty days to submit that request after preservation.

**Quiz:** A security tool has many legitimate uses. Under Article 6, what generally has to be shown for its distribution to be a Convention offence?
A. Only that it could be misused by someone
B. That it was distributed for free
C. That it was written in a European country
D. That it was designed or adapted primarily for committing offences, and distributed with intent that it be used for them

*Answer:* D. That it was designed or adapted primarily for committing offences, and distributed with intent that it be used for them. Article 6 deliberately avoids criminalising dual-use tools: it requires the 'designed or adapted primarily' test plus intent, and excludes authorised testing and protection. Lesson 7 shows how national laws apply the same idea.

## Lesson 7: Writing and selling tools: Marcus Hutchins and dual-use code

In May 2017 Marcus Hutchins, a British malware researcher who blogged as MalwareTech, registered the web domain that WannaCry checked before encrypting, and new infections stopped encrypting (*Security from zero*, lesson 7). Three months later, as Hutchins was leaving the DEF CON hacking conference in Las Vegas, the FBI arrested him at the airport. The charges had nothing to do with WannaCry.

Tiny example of the question the case raises. A student writes a program that records keystrokes, to learn how keyloggers work, and posts it online. Another person writes the same program and sells it on a criminal forum. Same code. Is either a crime?

**The case**, from KrebsOnSecurity's reading of the plea agreement and the sentencing reports of The Register and [CyberScoop](https://cyberscoop.com/marcus-hutchins-sentenced-kronos-wannacry/). Prosecutors in the Eastern District of Wisconsin said that between July 2012 and September 2015 Hutchins helped create and sell **Kronos**, banking malware that stole online banking credentials from browsers, and a related program called **UPAS Kit**, while another person advertised and sold Kronos. In April 2019 Hutchins pleaded guilty to 2 of the 10 counts: a conspiracy charge and a violation of [18 U.S.C. 2512](https://www.law.cornell.edu/uscode/text/18/2512), which prohibits making, selling or advertising devices whose design makes them "primarily useful for the purpose of the surreptitious interception" of communications. Each count carried up to five years.

On 26 July 2019 Judge J.P. Stadtmueller sentenced Hutchins to **time served and one year of supervised release**, citing the young age at which the code was written and the years of defensive work done afterwards, before Hutchins knew of the investigation.

**Animation: Marcus Hutchins: offence, fame, prosecution (years from January 2012)**
1. Prosecutors' timeline: Kronos and UPAS Kit work between July 2012 and September 2015, the young age the judge later weighed.
2. May 2017: the WannaCry kill switch. By then Hutchins was a well-known defensive researcher.
3. August 2017: arrest in Las Vegas after DEF CON. Hutchins then waited about two years in the US for the case to end.
4. April 2019 guilty plea to two counts; July 2019 sentence of time served and one year of supervised release.

**How the law separates tools from crimes.** All three systems in this course look at *design* and *intent*, not at what code could theoretically do:

- **US 2512** asks whether the device's design makes it *primarily useful* for surreptitious interception, and whether the person knew or had reason to know that.
- **Budapest Article 6** (lesson 6): designed or adapted *primarily* for offences, plus intent; authorised testing excluded.
- **CMA section 3A**: supplying an article *intending* it to be used for an offence, or *believing* it is *likely* to be. The CPS guidance tells prosecutors to consider whether it was circulated to "a closed and vetted list of IT security professionals" or posted openly; whether it was developed "primarily, deliberately and for the sole purpose" of committing an offence; whether it is sold commercially through legitimate channels; and whether it is widely used for legitimate purposes. For 3A(2), "mere suspicion is not enough".

CyBOK sums it up: the law tends to criminalise producing or distributing testing tools only when the state can prove intent to facilitate other violations.

**Defender view: the sinkhole.** The kill switch worked because WannaCry contacted one domain; once a defender owned it, every infected machine that called it showed up in the defender's logs. Such a domain is a **sinkhole**: a destination that draws malicious traffic away from attackers and toward defenders. The log is also personal data about victims (their IP addresses), so it should be shared with CERTs and network owners for clean-up, not published. The script counts infected addresses in a tiny made-up sinkhole log, using documentation-range addresses.

```
import csv, io
from collections import Counter

# A sinkhole: the defender owns a domain the malware contacts,
# so every infected machine shows up in the defender's web log.
log = io.StringIO("""time,src_ip,host
2026-11-02T10:00:01Z,198.51.100.7,kill-switch.example
2026-11-02T10:00:03Z,198.51.100.7,kill-switch.example
2026-11-02T10:00:09Z,203.0.113.44,kill-switch.example
2026-11-02T10:01:15Z,192.0.2.81,kill-switch.example
2026-11-02T10:02:40Z,203.0.113.44,kill-switch.example
""")
hits = Counter(row["src_ip"] for row in csv.DictReader(log))
print("requests:", sum(hits.values()))
print("distinct infected addresses:", len(hits))
for ip, n in hits.most_common():
    print(f"  {ip:15} {n}")

# Output:
# requests: 5
# distinct infected addresses: 3
#   198.51.100.7    2
#   203.0.113.44    2
#   192.0.2.81      1
```
*Count distinct sources, not requests: one infected machine retrying several times is still one victim to notify.*

**Predict:** You write an open-source port scanner, publish it on GitHub with documentation for network administrators, and later learn someone used it in a break-in. Using the CPS factors, how would a prosecutor likely view your release under section 3A?

*Answer:* **On the CPS factors, a prosecution looks unlikely.** Section 3A needs intent that the tool be used for a CMA offence, or a *belief* that it is *likely* to be; suspicion is not enough. The CPS factors point your way: a general-purpose tool, widely used for legitimate purposes, documented for administrators. Compare Kronos: built to steal banking credentials and sold through a criminal channel. What would change the picture: advertising it for breaking into others' systems, selling it to people you know are criminals, or adding features whose only use is evading victims' defences.

> **warn:** A good later career does not erase earlier conduct. Hutchins' defensive work counted heavily at sentencing, but the plea still followed. Statutes of limitation are long, and chat logs last.

> **key:** Writing security tools is legal almost everywhere. Laws target tools designed primarily for crime and people who supply them intending, or believing likely, criminal use. Context is evidence: who you sell to, how you advertise, what the features are for.

**Quiz:** Which fact would most strengthen a prosecution under CMA section 3A(2) for supplying a tool?
A. The tool is open source
B. The tool is also used by penetration testers
C. The supplier sold it in a forum for stolen credentials after buyers said they wanted to empty bank accounts
D. The tool is written in Python

*Answer:* C. The supplier sold it in a forum for stolen credentials after buyers said they wanted to empty bank accounts. 3A(2) turns on the supplier's belief that the article is likely to be used for an offence. Buyers announcing criminal plans in a criminal forum is strong evidence of that belief. Open source and legitimate use point the other way.

**Quiz:** Why is a sinkhole log sensitive even though it only contains infected machines' IP addresses?
A. IP addresses are encrypted keys
B. It identifies victims, who can be located and exploited by others before they clean up
C. It contains the malware's source code
D. It is not sensitive at all

*Answer:* B. It identifies victims, who can be located and exploited by others before they clean up. A list of infected addresses is a list of vulnerable, compromised machines. Shared with network owners and CERTs it speeds clean-up; published openly it is a target list. It is also personal data under laws such as the GDPR (General Data Protection Regulation, the EU's data protection law).

## Lesson 8: Copyright and trade secrets: DMCA section 1201 and Megamos Crypto

Computer misuse laws are about *systems*. A second set of laws is about *works*: software is copyrighted, and some algorithms are trade secrets. Security research often means opening up exactly those things, for example decrypting a router's firmware (the software built into a device) to look for bugs.

Tiny example. You buy a smart lock. Its firmware is encrypted so that only the lock can run it. You never touch anyone else's lock or server. No computer misuse law is obviously involved. But to read the code you must get around the encryption, and in the US that act has its own law.

**Section 1201** of US copyright law was added by the **DMCA** (Digital Millennium Copyright Act, enacted 28 October 1998). Its core sentence ([17 U.S.C. 1201(a)(1)(A)](https://www.law.cornell.edu/uscode/text/17/1201)): "No person shall circumvent a technological measure that effectively controls access to a work protected under this title." To **circumvent** means to descramble, decrypt, or otherwise avoid, bypass, remove, deactivate or impair such a measure without the copyright owner's authority. A **technological protection measure** (TPM) is the lock: encrypted firmware, a licence check, a secure boot chain.

Two things make this unusual. It applies even if you never copy anything, and sections 1201(a)(2) and 1201(b) separately ban trafficking in circumvention tools. Doing it wilfully for commercial advantage or private financial gain is a crime under section 1204: up to USD 500,000 and 5 years for a first offence.

**The exemptions.** Every three years the Librarian of Congress, on the US Copyright Office's recommendation, grants temporary exemptions for uses that the ban would harm. The current security research exemption, [37 CFR 201.40(b)(18)](https://www.ecfr.gov/current/title-37/chapter-II/subchapter-A/part-201/section-201.40), (CFR: the Code of Federal Regulations, where US agency rules are published) permits circumventing computer programs on a **lawfully acquired device**, or on a computer whose owner or operator authorised it, **solely for good-faith security research**: testing, investigating or correcting a flaw, carried out in an environment designed to avoid harm, with the information used primarily to promote security and not used or kept in a way that facilitates infringement.

Its history shows steady widening. [Rapid7](https://www.rapid7.com/blog/post/2021/11/15/thawing-out-the-chilling-effect-of-dmca-section-1201/), a security company that testified in the proceedings, describes the first, limited exemption in 2015 and a large expansion of covered devices in 2018. GitHub's policy team explains that in 2021 the Office removed the condition that the research must not violate any other law. The Copyright Office has now started the tenth proceeding, for exemptions running October 2027 to October 2030.

**Animation: Does the security research exemption cover this firmware project?**
1. A researcher decrypts the firmware of a router they bought, in a lab, to find bugs and report them. They also plan to post the decrypted firmware image online.
2. Lawfully acquired device, purpose is security research, environment designed to avoid harm: the first three conditions pass.
3. The findings go to the vendor and then to the public to promote security: passes.
4. Posting the vendor's full decrypted firmware for anyone to download is distributing copies of a copyrighted work, so the use 'facilitates infringement'.
5. One failed condition is enough. Publish the findings and the minimum snippets needed to explain them, not the whole image.

> **warn:** The exemption itself says it is "not a safe harbor from, or defense to" other laws, naming the CFAA. Circumventing a TPM on someone else's server can be legal under 1201 and still be unauthorised access. And the exemption covers the act of circumvention, not distributing circumvention tools.

**Trade secrets: Megamos Crypto.** CyBOK's Law and Regulation chapter describes a case from the UK. Megamos Crypto is a chip used in car engine immobilisers (the system that stops a car starting without its key). Academic researchers Roel Verdult and Flavio Garcia recovered its secret algorithm, not from the chip itself, but by reverse engineering third-party software, the Tango Programmer, that implemented it, and planned to publish their analysis. In *Volkswagen v Garcia* (2013), the English High Court issued an interim injunction against publication: the court seemed to accept that recovering the algorithm from the chip itself would have raised no case, but found the third-party software may have existed only because of trade secret misappropriation, and that the researchers should have been aware of this. The case settled; the researchers later published a version with a component of the algorithm redacted.

CyBOK's lesson: consider the **source** of what you study. Reverse engineering a product you bought is generally uncontroversial; analysing software of suspicious provenance that embodies someone's secret can restrict what you may publish.

**Predict:** A researcher legally buys an internet-connected (IoT, Internet of Things) camera, dumps its encrypted firmware, decrypts it in a lab, finds a hard-coded password and reports it to the vendor. Which law is the exemption in 37 CFR 201.40(b)(18) about, and which law does it not touch?

*Answer:* **It is about DMCA section 1201** (circumventing the firmware encryption, a technological measure controlling access to a copyrighted program). The device was lawfully acquired and the work was solely good-faith research in a controlled setting, so the exemption is designed for exactly this. **It does not touch computer misuse law**, which the exemption text says it is no defence to. Here that is fine, because only the researcher's own device was accessed. If the researcher next logs into *other people's* cameras with the hard-coded password to 'confirm' it, that is a separate question under the CFAA or the CMA, and the answer is no.

**Defender and vendor view.** Legal threats push research away from coordination: CyBOK notes that some finders skip private disclosure because they fear that engaging with the developer will prompt legal action to stop publication. Vendors who want reports should publish a disclosure policy that authorises research on devices people own, promises not to bring DMCA or computer misuse claims against good-faith researchers who follow it, and gives a contact (*Security from zero* covered security.txt). Model language for such promises is published by the [disclose.io](https://disclose.io/) project.

> **key:** DMCA 1201 bans circumventing access controls on copyrighted works even without copying; the security research exemption (renewed every three years) covers good-faith research on devices you lawfully own, but not other laws or tool trafficking. Trade secret law cares about where your copy of a secret came from.

**Quiz:** Which change did the 2021 rulemaking make to the security research exemption, according to GitHub's summary?
A. It made circumvention tools legal to sell
B. It removed the condition that the research must not violate any other law
C. It ended the exemption
D. It extended the exemption to servers you do not own without permission

*Answer:* B. It removed the condition that the research must not violate any other law. GitHub explains that before 2021 a violation of another law such as the CFAA could also cost you the DMCA exemption. The Office recommended removing that condition, while noting researchers must still consider other laws themselves.

**Quiz:** In Volkswagen v Garcia, what mainly concerned the court, as CyBOK describes it?
A. That the researchers had sliced the chip
B. That the algorithm was weak
C. That the algorithm was recovered from third-party software that may have existed through trade secret misappropriation
D. That the paper was written in English

*Answer:* C. That the algorithm was recovered from third-party software that may have existed through trade secret misappropriation. CyBOK notes the court seemed to accept that recovering the algorithm from the chip itself would raise no case. The problem was the provenance of the software the researchers used.

## Lesson 9: Export controls: Wassenaar and 'intrusion software'

Some security tools are treated like weapons parts: you may need a government licence to send them abroad. **Export controls** are laws that restrict sending certain goods, software and technical knowledge to other countries or to certain people. For security work they matter in two places: surveillance and exploitation tools, and cryptography.

Tiny example. A US company sells a platform that lets customers deliver exploits to targets' phones and control them afterwards. A UK university team emails a proof-of-concept exploit to a vendor in Japan so it can fix the bug. Both send exploit-related knowledge across a border. The law tries very hard to treat these two differently.

The **Wassenaar Arrangement** is the international club behind most of these lists. It is named after Wassenaar, the town in the Netherlands where agreement to establish it was reached in December 1995; its control lists took effect from November 1996 ([wassenaar.org](https://www.wassenaar.org/)). Its 42 participating states (per its own FAQ) agree lists of dual-use goods and technologies and then implement them in national law.

In **2013** Wassenaar added cybersecurity items, including a definition of **intrusion software**: software specially designed or modified to avoid detection by monitoring tools or to defeat protective countermeasures, that either extracts or modifies data on a computer or network-capable device, or modifies a program's standard execution path so that externally provided instructions run. The controls hit the systems that generate, operate, deliver or command intrusion software, and technology for developing it.

**The research community's objection.** When the US Bureau of Industry and Security (BIS, the Commerce Department office that runs US export controls) proposed US rules on 20 May 2015, it received almost 300 comments. Its own 2021 summary of them: the entries were overly broad and technically inaccurate; they would impose heavy, unnecessary licensing on transactions that contribute to security; and the control on technology for *developing* intrusion software "could cripple legitimate cybersecurity research", since exploit development is how vulnerabilities get proven and fixed.

The US did not finalise that rule. It went back to Wassenaar in 2016 and 2017, and in December 2017 the controls changed: tighter wording around command and control, a note **excluding technology exchanged for vulnerability disclosure or cyber incident response**, and an exclusion for products limited to ordinary software updates.

**Animation: Simplified: does a US cybersecurity export need a licence?**
1. Start with the item. This is a simplified map of the 2021 US rule; real classification needs the regulations or counsel.
2. Software and technology published in the public domain under EAR section 734.7 are not subject to the EAR (Export Administration Regulations) at all.
3. Sharing a vulnerability with whoever is responsible for fixing it, or incident details with whoever is remediating, falls under the defined terms 'vulnerability disclosure' and 'cyber incident response', which a note excludes from control.
4. Other cybersecurity items may go to most destinations under License Exception ACE (Authorized Cybersecurity Exports).
5. But not to countries in groups E:1 and E:2, to certain government end users, or when you know or have reason to know the item will be used without authorisation of the system's owner.

**The US rule today.** BIS published its interim final rule on 21 October 2021; after a 45-day delay it took effect on **7 March 2022**, and a final rule in May 2022 adjusted License Exception ACE. It controls cybersecurity items for national security and anti-terrorism reasons and creates **License Exception ACE** (Authorized Cybersecurity Exports), which allows exports to most destinations, except destinations in Country Groups E:1 and E:2 of the EAR, with further limits for certain government end users. It defines **vulnerability disclosure** as identifying, reporting or communicating a vulnerability to, or analysing it with, people responsible for remediation, for the purpose of resolving it; and **cyber incident response** as exchanging necessary information on an incident with those conducting or coordinating remediation. ACE is not available if you know or have reason to know the item will be used to affect the confidentiality, integrity or availability of systems without the owner's authorisation.

**Lists of people, not just items.** On 4 November 2021 BIS added four companies to the **Entity List** (a list of parties that need a licence for almost any US export): Israel's NSO Group and Candiru, for developing and supplying spyware to foreign governments that used it to target "government officials, journalists, businesspeople, activists, academics, and embassy workers"; and Russia's Positive Technologies and Singapore's Computer Security Initiative Consultancy, which BIS said "traffic in cyber exploits". In the EU, the Dual-Use Regulation 2021/821 adds a rule for unlisted **cyber-surveillance items**: an export authorisation is required if the authorities inform the exporter that items are or may be intended for internal repression or serious human rights violations, and an exporter whose own due diligence identifies such a risk must notify them ([European Commission](https://policy.trade.ec.europa.eu/news/commission-publishes-guidelines-cyber-surveillance-exporters-2024-10-16_en), which published guidelines for that screening in October 2024).

Cryptography has its own export rules in most countries; the same idea applies: published material is treated differently from products, and the destination and end user matter.

```
# Release record for exploit details (keep with the advisory)
finding: "pre-auth remote code execution (RCE) in ExampleRouter 4.2 web UI"
recipients:
  - org: ExampleRouter PSIRT (vendor security team, abroad)
    purpose: vulnerability disclosure    # defined term in the 2021 BIS rule
    material: [report, proof-of-concept]
  - org: national CERT (coordinator)
    purpose: vulnerability disclosure
    material: [report]
public_release:
  date: after fix + 30 days
  material: [advisory, root cause]       # no working exploit published
not_shared_with: [brokers, buyers, anyone who is not fixing it]
```
*Writing down who receives what, and why, shows the exchange stayed inside the vulnerability disclosure purpose. This is good practice, not a legal classification; real export questions go to an export compliance team.*

> **warn:** "It's only code" is not an export defence. Sending exploit technology abroad can need a licence, and US rules also cover releasing controlled technology to foreign persons at home (a "deemed export", which the 2021 rule names). Disclosure to the people who will fix the bug is the carved-out case; selling capability is not.

> **key:** Wassenaar (2013, amended 2017) controls intrusion software platforms and development technology, with carve-outs for vulnerability disclosure and incident response. The US implements it through BIS's 2021 rule and License Exception ACE; destination, end user and intended unauthorised use decide when a licence is needed.

**Quiz:** A researcher in the US emails exploit details for a router bug to the router vendor's security team abroad, so they can fix it. Which concept in the 2021 BIS rule fits best?
A. Deemed export to an E:1 country
B. Vulnerability disclosure
C. Entity List designation
D. Intrusion software production

*Answer:* B. Vulnerability disclosure. The rule defines vulnerability disclosure as identifying, reporting or communicating a vulnerability to people responsible for remediating it, to resolve it. The 2017 Wassenaar change excluded such technology exchanges from the development-technology control.

**Quiz:** Why did BIS add NSO Group and Candiru to the Entity List in November 2021?
A. They failed to patch their own systems
B. They exported encryption without a licence
C. They published vulnerability research
D. Investigative information showed they developed and supplied spyware that foreign governments used to target officials, journalists, activists and others

*Answer:* D. Investigative information showed they developed and supplied spyware that foreign governments used to target officials, journalists, activists and others. The Federal Register notice gives that reason under EAR section 744.11. It is an example of export law reaching the market for offensive capability rather than the research that finds bugs.

## Lesson 10: Monitoring, interception and privacy law in security work

Defenders watch. A SOC (security operations centre) records logins, a network sensor captures packets, a mail gateway reads attachments, a honeypot (a decoy system built to attract attackers) logs everything an intruder types. All of that is data about people, and some of it is the *content* of their communications. Interception and privacy laws decide which of it you may collect, how, and for how long.

Tiny example. An administrator runs a packet capture on the office network to find malware traffic. The capture also contains a colleague's messages to their doctor. Was capturing it lawful? What may the administrator do with it?

**United States: the Wiretap Act.** [18 U.S.C. 2511](https://www.law.cornell.edu/uscode/text/18/2511) makes it a crime to intentionally intercept wire, oral or electronic communications, with exceptions that security teams rely on:

- **Provider exception** (2511(2)(a)(i)): employees or agents of a communication service provider may intercept in the normal course of employment when it is a necessary incident to providing the service or to **protecting the rights or property** of the provider.
- **Consent** (2511(2)(d)): interception is lawful where you are a party or one party has given prior consent, unless the purpose is a criminal or tortious act. This is why login banners say "use of this system may be monitored".
- **Computer trespasser** (2511(2)(i)): someone acting under colour of law (police) may intercept a trespasser's communications if the system's owner authorises it, they are lawfully investigating, the content is relevant, and nothing beyond the trespasser's traffic is acquired.

**United Kingdom.** Interception by businesses is authorised by the [2018 Investigatory Powers regulations](https://www.legislation.gov.uk/uksi/2018/356/regulation/3/made) when done by or with the consent of the **system controller** for listed purposes, including establishing facts, preventing or detecting crime, investigating unauthorised use of the system, and securing its effective operation. [Regulation 4](https://www.legislation.gov.uk/uksi/2018/356/regulation/4/made) adds a condition: the controller must have made **all reasonable efforts to inform every person who may use the system** that communications may be intercepted.

**EU and UK GDPR.** [Recital 49](https://gdpr-info.eu/recitals/no-49/) says processing personal data to the extent **strictly necessary and proportionate** for network and information security is a legitimate interest of the controller, for example to prevent unauthorised access and stop denial of service attacks. The core GDPR duties are covered in *Risk, governance and compliance for engineers*.

**Animation: One packet capture, three legal questions**
1. Question 1, authority: who controls the network and authorised the monitoring? On your employer's network, the system controller or provider; on a client's, only with the client's written consent.
2. Question 2, notice and consent: were users told communications may be intercepted? UK regulation 4 requires reasonable efforts to inform them; US consent banners rely on 2511(2)(d).
3. Question 3, necessity: full content is the most intrusive option. Metadata often answers 'which machine talks to the malware server' without reading anyone's messages.
4. Capture content only where needed (a suspected host, for a limited time), keep the rest as flow logs, pseudonymise identifiers, and delete on a schedule.

**Privacy by design for security logs.** Investigations need to link events by the same source; they rarely need to know who that source is until an alert fires. A keyed hash (HMAC, hash-based message authentication code) turns each IP address into a stable **pseudonym**: equal inputs give equal outputs, so correlation works, but nobody can reverse it without the key, which the security team holds. Under GDPR, pseudonymised data is still personal data ([Recital 26](https://gdpr-info.eu/recitals/no-26/)), but the risk drops.

```
import hmac, hashlib

# Key held by the security team only, rotated e.g. every 90 days
KEY = b"demo-key-from-a-secrets-manager"

def pseudonym(ip):
    tag = hmac.new(KEY, ip.encode(), hashlib.sha256).hexdigest()
    return "ip_" + tag[:12]

events = [("198.51.100.7", "failed login"),
          ("198.51.100.7", "failed login"),
          ("192.0.2.81",   "login ok")]
for ip, what in events:
    print(pseudonym(ip), what)

# Output:
# ip_706444b26cca failed login
# ip_706444b26cca failed login
# ip_1ad04242e30e login ok
```
*A plain unkeyed hash would not do: there are only about 4.3 billion IPv4 addresses, so anyone could hash them all and reverse the table. The key is what makes the pseudonym safe.*

**Predict:** During an investigation an analyst's capture shows an employee's private messages that have nothing to do with the incident. The analyst's manager asks for a copy 'just in case'. What should happen?

*Answer:* **Decline and minimise.** The interception was justified for a security purpose; using unrelated content for another purpose breaks the necessity and purpose limits in GDPR and the purposes listed in the UK regulations, and may expose the company under interception law. Record that unrelated content was seen, exclude it from the case file, and keep only what the incident needs. The *Security operations: alert triage and investigation* course gives the SOC version of this ethic: access only for the case, accountability for your own queries.

> **warn:** Login banners are not magic. They support consent and notice, but they do not authorise intercepting people who never saw them (a visitor on guest Wi-Fi, the other party to an email), and they do not override necessity and retention limits.

> **key:** Before monitoring: who authorised it, were users informed, and is this the least intrusive data that answers the question? Prefer metadata to content, pseudonymise identifiers, limit retention, and never repurpose what you saw.

**Quiz:** Why does the pseudonymisation code use HMAC with a secret key rather than plain SHA-256 of the IP address?
A. HMAC is faster
B. Plain SHA-256 cannot be computed for IP addresses
C. With so few possible IPv4 addresses, an unkeyed hash can be reversed by hashing them all; the key prevents that
D. HMAC encrypts the address so it can be decrypted later

*Answer:* C. With so few possible IPv4 addresses, an unkeyed hash can be reversed by hashing them all; the key prevents that. The input space is small (about 4.3 billion IPv4 addresses), so a dictionary of all hashes is easy. A keyed HMAC is still one-way and still stable, but only the key holder can produce or check pseudonyms.

**Quiz:** Under the US Wiretap Act, which exception most directly lets a company's security team inspect traffic on its own email service to protect the service?
A. The provider exception for protecting the rights or property of the provider
B. The computer trespasser exception
C. Section 1201 of the DMCA
D. There is no exception; all inspection is illegal

*Answer:* A. The provider exception for protecting the rights or property of the provider. 2511(2)(a)(i) covers employees or agents of a communication service provider intercepting in the normal course of employment as a necessary incident to the service or to protect the provider's rights or property. The trespasser exception is for people acting under colour of law.

## Lesson 11: Evidence in court: authenticity, hearsay and chain of custody

Security work ends in court more often than people expect: a prosecution of an intruder, a lawsuit over a breach, an employment dispute, a regulator's case. Then your logs, disk images and notes stop being working files and become **evidence**, and a lawyer on the other side will try to show they cannot be trusted.

Tiny example. You hand over a CSV (comma-separated values) export of VPN logins showing an ex-employee logged in after being fired. The defence asks: how do we know this file is what you say it is? Who made it, by what process, and who could have edited it between the server and this courtroom? The rules of evidence turn those questions into requirements, and the hash-chained custody log later in this lesson shows one way to meet them.

Using the US **Federal Rules of Evidence** (FRE) as the worked example:

- **Authenticity** ([Rule 901](https://www.law.cornell.edu/rules/fre/rule_901)): the side offering an item must produce evidence "sufficient to support a finding that the item is what the proponent claims it is". One listed way, 901(b)(9), is evidence describing a process or system and showing that it produces an accurate result: how the VPN records logins.
- **Self-authentication** ([Rule 902](https://www.law.cornell.edu/rules/fre/rule_902)): since 2017, 902(13) covers records generated by an electronic process shown by a qualified person's certification to produce an accurate result, and 902(14) covers data copied from a device, storage medium or file if authenticated by a process of digital identification, which in practice means matching hashes.

- **Hearsay** ([Rule 801](https://www.law.cornell.edu/rules/fre/rule_801)): a statement made outside the current trial, offered to prove the truth of what it asserts. Hearsay is generally excluded, but [Rule 803(6)](https://www.law.cornell.edu/rules/fre/rule_803) admits **records of a regularly conducted activity**, made at or near the time, kept in the regular course of business, where making them was regular practice, unless the circumstances indicate a lack of trustworthiness. Rule 801(a) defines a statement as a *person's* assertion, so many courts treat purely machine-generated log entries as not hearsay at all; they must still be authenticated.
- **Original** ([Rule 1001](https://www.law.cornell.edu/rules/fre/rule_1001)): for electronically stored information, any printout or other readable output that accurately reflects the information counts as an original.

Each rule maps to an engineering habit. Logs produced automatically and routinely, by a system whose behaviour you can describe, fit 803(6) and 901(b)(9). Logs someone assembled by hand after the incident fit badly. A hash recorded at collection and matched later supports 902(14). And the **chain of custody**, which [NIST defines](https://csrc.nist.gov/glossary/term/chain_of_custody) as a process that tracks the movement of evidence through collection, safeguarding and analysis by documenting each person who handled it, the date and time it was collected or transferred, and the purpose of the transfer, answers the question "who could have changed it?".

CyBOK observes that admitting electronic data as evidence, once viewed with suspicion by courts, is now commonplace; the fights are usually about how much *weight* it deserves. The collection procedure itself (hashing, imaging, order of volatility) is taught in *Incident response and digital forensics*, lesson "Hashing evidence and keeping a chain of custody".

A custody record is itself evidence, so it should be **tamper-evident**: an edit made later should be detectable. One simple design links each entry to the one before it with a hash, so changing any entry changes every seal after it. The script below seals a three-entry custody log, then someone rewrites who received the laptop.

```
import hashlib, json

def entry_hash(entry, prev):
    data = prev + json.dumps(entry, sort_keys=True)
    return hashlib.sha256(data.encode()).hexdigest()

def seal(entries):
    prev, out = "GENESIS", []
    for e in entries:
        prev = entry_hash(e, prev)
        out.append(prev)
    return out

def verify(entries, seals):
    return [s == c for s, c in zip(seals, seal(entries))]

log = [
  {"t": "2026-11-02T09:14Z", "who": "R. Diaz", "act": "imaged laptop LT-07",
   "image_sha256": "9f2c...e1"},
  {"t": "2026-11-02T11:40Z", "who": "R. Diaz", "act": "handed to K. Osei"},
  {"t": "2026-11-03T08:05Z", "who": "K. Osei", "act": "checked into locker 4"},
]
seals = seal(log)
print([s[:8] for s in seals])
log[1]["act"] = "handed to M. Park"          # someone edits history
print(verify(log, seals))

# Output:
# ['5aa108cc', 'be879362', 'd7940954']
# [True, False, False]
```
*The seals only help if they are stored where the editor cannot also rewrite them: printed and signed, emailed to a third party, or kept in an append-only system.*

**Animation: A hash-chained custody log, before and after an edit**
1. Three custody entries: the laptop is imaged, handed over, checked into a locker. Each stored seal (first 6 hex digits shown) hashes the entry plus the previous seal.
2. Recomputing from the log reproduces every stored seal, so the record is unchanged since sealing.
3. Someone edits entry 1 to name a different recipient. Recomputing gives aaf4c1 instead of be8793.
4. Entry 2 was never touched, yet its seal fails too, because it includes entry 1's seal. That is what makes quiet rewriting hard.

**Predict:** Your SOC's only record of an attacker's commands is a spreadsheet an analyst typed up from memory two days later. Why is that weak evidence, and what would have been strong?

*Answer:* **Weak:** it is an out-of-court statement offered for its truth (hearsay) that was not made at or near the time, was not a regular practice, and cannot be shown to come from an accurate process, so it fails both the business-records route and the process route to authenticity. It also has no custody history. **Strong:** the system's own command logs (for example shell history or EDR, endpoint detection and response, telemetry) exported by a documented procedure, hashed at export, with the export method described, plus contemporaneous analyst notes with timestamps.

> **warn:** Do not 'clean up' logs before handing them over, even to remove noise. Any edit you cannot explain undermines everything else. Produce the original export and do analysis on a copy.

> **key:** Courts ask: is it what you say it is (authenticity), was it made routinely at the time (business records), and who could have changed it (chain of custody)? Automatic logs, hashes at collection and a tamper-evident custody record answer all three.

**Quiz:** Which FRE rule most directly supports admitting a disk image whose SHA-256 matches the hash recorded when it was copied, with a qualified person's certification?
A. Rule 801(c)
B. Rule 803(6)
C. Rule 1001(d)
D. Rule 902(14)

*Answer:* D. Rule 902(14). 902(14) makes data copied from an electronic device, storage medium or file self-authenticating if authenticated by a process of digital identification and certified, which in practice is a hash comparison.

**Quiz:** In the hash-chained log, why does editing entry 1 also break entry 2's seal?
A. Because entry 2's seal is computed over entry 2 plus entry 1's seal
B. Because SHA-256 is slow
C. Because entry 2 was also edited
D. Because JSON sorting changed

*Answer:* A. Because entry 2's seal is computed over entry 2 plus entry 1's seal. Each seal includes the previous seal. Change any entry and its seal changes, which changes the input to every later seal. Only rewriting all later seals hides the edit, which is why seals must be stored out of the editor's reach.

## Lesson 12: Professional ethics: ISC2, ACM, the Menlo Report and the UMN patches

Laws set the floor. Professional **codes of ethics** describe what a trustworthy practitioner does above it, and some come with teeth. CyBOK explains why the field needs them: practitioners hold positions of trust and special skills that give them "asymmetric power" over clients and the public, often working away from public scrutiny, and "compliance with the law, on its own, may be insufficient to guide a practitioner to ethical action".

Tiny example. A tester finds the client's CEO's personal photos on a file share during an authorised test. Legal? Inside scope, yes. Ethical to open them? No: nothing in the test requires it.

**ISC2** (originally the International Information System Security Certification Consortium, founded in 1989, which awards the CISSP, Certified Information Systems Security Professional) makes its [Code of Ethics](https://www.isc2.org/ethics) a condition of certification. Its preamble names society and the common good, duty to principals (employers and clients) and duty to each other. Its four canons:

1. Protect society, the common good, necessary public trust and confidence, and the infrastructure.
2. Act honorably, honestly, justly, responsibly, and legally.
3. Provide diligent and competent service to principals.
4. Advance and protect the profession.

Members who knowingly violate it face a peer review panel that may revoke certification; complaints must be sworn and name the canon breached. Who may complain depends on the canon: anyone for I and II, principals for III, other certified professionals for IV.

The **ACM** (Association for Computing Machinery) [Code of Ethics](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf), adopted on 22 June 2018, is longer and more specific. Four principles security people quote most:

- **1.2 Avoid harm**, with an obligation to undo or mitigate unintended harm.
- **1.6 Respect privacy**: use personal information only for legitimate ends, and take precautions against re-identification.
- **2.5 Give comprehensive and thorough evaluations** of systems and their risks, reporting issues that might result in major risk.
- **2.8 Access computing and communication resources only when authorized or when compelled by the public good**: "A system being publicly accessible is not sufficient grounds on its own to imply authorization."

For research, the **Menlo Report** (2012, funded by the US Department of Homeland Security, and named after the city of Menlo Park, where much of its working group's meetings took place) adapts the 1979 Belmont Report (the US guide to ethics in biomedical and behavioural research, named after the conference centre where it was drafted) to computing: **respect for persons** (informed consent), **beneficence** (balance risks and benefits), **justice** (fair distribution of burdens), and a fourth, **respect for law and public interest**.

**Case: the University of Minnesota 'hypocrite commits' (2020 to 2021).** Researchers Qiushi Wu and Kangjie Lu studied whether bug-introducing patches can slip through open source review. Their own [FAQ](https://www-users.cse.umn.edu/~kjlu/papers/clarifications-hc.pdf) describes the experiment: they built three incorrect minor patches to the Linux kernel that would complete "immature vulnerabilities", emailed them to maintainers, and once a maintainer replied, told them of the bug and supplied a correct patch. They wrote that the university's IRB (institutional review board, the committee that reviews research involving people) determined it was not human research, but that they had not consulted it beforehand.

Kernel maintainers saw it differently: the reviewers were unwitting human subjects whose time was used without consent. [LWN.net](https://lwn.net/Articles/854645/), a Linux news site, reports that in April 2021 Greg Kroah-Hartman, a senior kernel maintainer, proposed reverting UMN's commits, the paper was withdrawn, and a review of 190 UMN patches marked 42 for reversion, while most of the reviewed patches turned out to be acceptable.

**Animation: The UMN experiment against the Menlo principles**
1. The experiment tested people (reviewers), not just code. Each Menlo principle asks a different question of it.
2. Respect for persons: the maintainers were not asked and did not consent. This was the core objection from the kernel community.
3. Beneficence: the authors limited harm (stopping patches before merge), but the risk of a missed step was real, and trust in a whole university's contributions was the cost.
4. Justice: volunteer maintainers bore the cost; the researchers got the paper. Respect for law and public interest (transparency): the review board was consulted only afterwards.
5. A design that respects persons: agree the study with project leadership, so some reviewers know, and debrief everyone. The question can still be studied.

What is an "immature vulnerability" made complete by a patch? A generic illustration in C, not one of the actual patches: a function that frees an object on an error path looks like a leak fix, but its caller still uses the object. AddressSanitizer (a compiler feature that detects memory errors at run time) catches it; a busy reviewer reading only the patch might not.

```
/* "Fix" for a leak: free the request if setup fails */
struct req { char name[16]; };
int setup(struct req *r, int fail) {
    if (fail) {
        free(r);            /* the patch adds this line */
        return -1;
    }
    return 0;
}
/* ...but the caller still uses r on the error path: */
if (setup(r, 1) < 0)
    printf("setup failed for %s\n", r->name);

/* clang -fsanitize=address output (excerpt):
   ERROR: AddressSanitizer: heap-use-after-free
   READ of size 2 ...                                    */

/* FIXED: one owner frees. setup() never frees; the caller
   frees r once, after its last use. ASan reports nothing. */
```
*Reviewing a patch means reading its callers too. Ownership rules (exactly one place frees an object) prevent this bug class.*

> **warn:** "The IRB said it was not human research" and "no bug was merged" did not end the matter. Ethics review is a floor, like law. If your study manipulates people's behaviour, they are participants, whatever the form says.

> **key:** ISC2: four canons, enforced through certification. ACM: avoid harm, respect privacy, report risks, access only when authorised. Menlo: respect for persons, beneficence, justice, respect for law and public interest. Ask before you experiment on people, including code reviewers.

**Quiz:** Under the ISC2 complaint procedure, who may complain that a member breached Canon III (diligent and competent service to principals)?
A. Any member of the public
B. Only principals, meaning those with an employer or contractor relationship with the member
C. Only other certified professionals
D. Nobody: Canon III is advisory

*Answer:* B. Only principals, meaning those with an employer or contractor relationship with the member. ISC2's procedure says anyone may complain about Canons I or II, only principals about Canon III, and only other professionals who subscribe to a code of ethics about Canon IV.

**Quiz:** Which Menlo principle most directly captures the kernel maintainers' main objection to the UMN experiment?
A. Justice
B. Respect for law and public interest
C. Respect for persons
D. Beneficence

*Answer:* C. Respect for persons. Respect for persons is operationalised through informed consent. The maintainers were unwitting subjects of an experiment on their review behaviour.

## Lesson 13: Cover-ups and whistleblowing: Uber's CSO and Twitter's security lead

The hardest ethical moments in security are not technical. They come when the people you work for want something hidden: a breach, a failed control, a misleading statement to a regulator. Two US cases show the two directions this can go, and the law behind each.

Tiny example. Your manager asks you to change an incident ticket's category from "data breach" to "security research" because "the person agreed to delete the data". It is one dropdown. It may also be a step in concealing a crime.

**Case 1: Joseph Sullivan, Uber.** The facts come from the Ninth Circuit's opinion in *United States v. Sullivan* (amended November 2025). Sullivan, a former federal prosecutor in a computer hacking unit, was Uber's chief security officer from 2015 to 2017, while the FTC (Federal Trade Commission, the US consumer protection regulator) was investigating a 2014 breach in which attackers used an AWS (Amazon Web Services) key found in code on GitHub. Sullivan testified to the FTC in that investigation.

In late 2016 hackers again found AWS keys, this time in Uber's private GitHub account, and downloaded data on about 57 million users, including some 600,000 driver's licence numbers. No one told the FTC. Sullivan and a group of staff tracked down the hackers, and Uber paid them USD 100,000 "in ostensible exercise of the Bug Bounty Program" for signing a non-disclosure agreement (NDA) and agreeing to delete the data. When a new chief executive, Dara Khosrowshahi, arrived in 2017, Sullivan's account omitted and misrepresented key details; Khosrowshahi fired Sullivan and disclosed the breach publicly.

**The law.** A jury convicted Sullivan of **obstruction** of an FTC proceeding (18 U.S.C. 1505) and **misprision of a felony** (18 U.S.C. 4): knowing that a felony was actually committed and concealing it rather than making it known to a judge or other authority as soon as possible. Misprision required proof that the hackers committed a CFAA felony, and the court rejected the argument that the bounty payment made it authorised: "Their illegal conduct could not be laundered through an NDA". In May 2023 Sullivan was sentenced to three years of probation and 200 hours of community service, according to The Register. The Supreme Court declined to review the case on 29 June 2026.

The bug bounty side of this case, why authorisation must exist before access, is the subject of *Web application testing and bug bounty practice*, lesson "Case: Uber 2016, when a bug bounty was used to hide a breach". Here the point is the security leader's own duty: the cover-up, not the breach, is what became a crime.

**Case 2: Peiter "Mudge" Zatko, Twitter.** Zatko, a security researcher since the 1990s who later ran cyber programmes at DARPA (the US Defense Advanced Research Projects Agency), was Twitter's head of security from November 2020 to January 2022. In written testimony to the US Senate Judiciary Committee on 13 September 2022, Zatko said that on joining he found "10 years of overdue critical security issues", repeatedly disclosed the failures "to the highest levels of the Company", and only after those reports went unheeded submitted disclosures to government agencies and regulators, alleging that leadership had misled its board, regulators and the public.

Those are allegations by one side, not findings of a court. What the testimony shows is the *process*: document, escalate internally, then go to the bodies with legal authority, using lawful channels and lawyers.

**Animation: Escalation: two paths from the same problem**
1. Same starting point: you know something your organisation would rather not reveal.
2. The concealment path, as the court described Uber 2016: relabel the breach, pay for an NDA, keep the regulator and even the company's own lawyers uninformed.
3. The escalation path Zatko described: record the facts, raise them internally to the top, and only then go outside.
4. Outside means bodies with legal authority (a regulator, law enforcement, a legislature), through lawful channels with legal advice, not a dump of confidential data online.

**Protections and duties.** Laws protect some whistleblowers. The UK government's guidance, for example, says you are protected as a worker if you report certain wrongdoing in the public interest, including a criminal offence or someone covering up wrongdoing, to your employer, a lawyer or a **prescribed person or body** (an official regulator listed for that purpose), and that a confidentiality clause cannot stop such a protected disclosure ([GOV.UK](https://www.gov.uk/whistleblowing)). The guidance lists whom you can tell; check it before choosing a channel.

Codes of ethics pull in the same direction with a caution. CyBOK notes that the ACM Code adds an "obligation to report any signs of system risks that might result in harm", and that it also warns that "capricious or misguided reporting of risks can itself be harmful", so assess carefully first. And it describes a real tension for consultants: duties of confidentiality to a client can conflict with disclosure to police, CERTs or victims when no law requires it.

```
# Decision record: keep one for every disclosure decision
incident: INC-2026-0412
date: 2026-11-03T16:20Z
facts_known: "export of 600k licence records from storage bucket by unknown party"
legal_review: "counsel A. Ngata informed 2026-11-03T17:05Z"
notification_duties_checked: [regulator, state_laws, contracts]
decision: "treat as breach; notify per counsel's timeline"
who_decided: [CISO, General Counsel]
dissent: "none recorded"
```
*A record like this protects honest people: it shows what was known, who was told, and when. Its absence, or a record that was later rewritten, is what investigators look for.*

**Predict:** A third party who downloaded your customers' data offers to delete it and sign an NDA in return for a 'bounty'. Your CISO (chief information security officer) likes the idea. What makes this different from a real bug bounty, and what should happen?

*Answer:* **Timing and consent.** A real bounty authorises testing *before* access, within published rules; this person accessed and took data without permission, and the court in *Sullivan* held that later paperwork cannot launder that. Treat it as a breach: incident response, legal counsel, notification duties (regulators, affected people, any regulator already investigating you), and law enforcement as counsel advises. Any payment decision is for counsel and leadership with full facts, never a way to avoid telling those who must be told. If you are overruled, record your objection and use the internal and external channels above.

> **warn:** "Nobody asked me directly" is weak protection. Misprision is about *active concealment* of a known felony, and obstruction can be committed by causing others not to disclose. Changing records, drafting the NDA and signing statements you know mislead are acts, not silence.

> **key:** When the problem is your own organisation: record the facts, escalate internally to the top, take legal advice, and use lawful external channels (regulators, law enforcement) if ignored. Never relabel a breach, pay for silence, or mislead an investigator.

**Quiz:** Why could Sullivan be convicted of misprision of a felony?
A. Because Uber's bug bounty programme was illegal
B. Because a security officer must publish every bug
C. Because the evidence showed the hackers committed a CFAA felony, Sullivan knew it, and took steps to conceal it instead of reporting it
D. Because the hackers were from another country

*Answer:* C. Because the evidence showed the hackers committed a CFAA felony, Sullivan knew it, and took steps to conceal it instead of reporting it. The Ninth Circuit explained that misprision needs a completed felony by the principal (here unauthorised access under the CFAA), knowledge of it, and concealment. The NDA could not retroactively authorise the access.

**Quiz:** According to Zatko's Senate testimony, what did he do before going to government agencies and regulators?
A. Repeatedly disclosed the security failures to the highest levels of the company
B. Published Twitter's source code
C. Sold the information to a journalist
D. Nothing; he went to regulators first

*Answer:* A. Repeatedly disclosed the security failures to the highest levels of the company. The written testimony says it was only after internal reports went unheeded that disclosures were submitted to government agencies and regulators. Escalating internally first is often wise and is what codes of ethics encourage, but many laws, such as the UK's, also protect going straight to a listed regulator. Check which route your law protects.

## Lesson 14: Putting it together: a researcher's decision checklist

This lesson turns the course into a habit you can run in a minute, then tests it on situations that look alike but are not.

Tiny example. Three people find the same exposed database of customer records. One was hired to test that company. One stumbled on it with a search engine for exposed services. One is the company's own engineer. The facts on screen are identical. Their rights and duties are not.

**The checklist.** Before any action that touches a system or data that is not entirely yours:

1. **Owner and authority.** Who owns this system? Do I have permission from someone entitled to give it, in writing, covering this kind of access (CMA 17(5); CFAA gates)? Is it in scope and in the time window?
2. **Jurisdiction.** Where am I, where is the system, where is the owner? Could a state or foreign law be broader than the one I know (Missouri 569.095; CMA section 5)?
3. **Minimum data.** What is the least I need to see to prove the issue? Stop at other people's data.
4. **Other laws.** Am I circumventing a protection (DMCA 1201)? Using material of doubtful provenance (Megamos)? Sending controlled technology abroad (export rules)? Intercepting communications (Wiretap Act, UK 2018 regulations)?
5. **Harm and people.** Who could be harmed, including people outside any contract? Am I experimenting on people who have not agreed (Menlo)?
6. **Record and report.** Am I keeping notes good enough for a court? Do I know who to tell, privately, and what to do if they do not listen?

```
# A personal preflight: every question must have a recorded answer
QUESTIONS = [
    ("authority",    "Written permission from the owner, covering this kind of access?"),
    ("jurisdiction", "Checked the law where I am and where the system is?"),
    ("minimum",      "Plan to see only what proves the issue?"),
    ("other_laws",   "Circumvention, provenance, export, interception considered?"),
    ("harm",         "Nobody outside the agreement can be harmed or experimented on?"),
    ("record",       "Notes, hashes and a reporting contact ready?"),
]

def preflight(answers):
    missing = [key for key, _ in QUESTIONS if not answers.get(key)]
    return "GO" if not missing else "STOP: " + ", ".join(missing)

stranger = {"jurisdiction": True, "minimum": True, "other_laws": True,
            "harm": True, "record": True}          # no authority
tester = dict(stranger, authority=True)
print("stranger:", preflight(stranger))
print("tester:  ", preflight(tester))

# Output:
# stranger: STOP: authority
# tester:   GO
```
*The script cannot answer the questions for you; it only refuses to let an unanswered one pass. GO means each question has an answer, not that a lawyer has cleared it. The stranger has done everything right except the one thing that decides legality.*

**Animation: Same exposed database, three finders**
1. One exposed database. The checklist's first question, who authorised what, gives three different answers.
2. The hired tester has written authority for this kind of access. Prove the exposure with the minimum (a record count, one redacted row), stop, and tell the client's emergency contact now, not in the final report.
3. The stranger has no authority. Seeing that a service is exposed is one thing; logging in or downloading records is access. Report what is visible, privately, to the owner or a national CERT, and keep a note of what you did and when, but none of the data.
4. The engineer is authorised but now has a duty: this is a potential breach. Close the exposure, preserve logs (who else accessed it?), and escalate to incident response and legal, whose clocks may already be running.

**Hack-back is never on the list.** It is tempting, when attacked, to strike the attacking server. CyBOK's verdict: hack-back "falls squarely within the definition of crimes against information systems", may be prosecuted by the country you are in, the countries whose machines you use and the country of the target, and if aggressive enough can even justify countermeasures by another state. The attacking machine is often an innocent victim's. Defend your own systems, preserve evidence, and go to law enforcement or the provider hosting the attacker.

**Predict:** You run a scan of the whole internet for a vulnerable version string, as several research projects do, and publish statistics. A server's owner complains that your scan was unauthorised access. Using the course, what reduces your legal and ethical risk?

*Answer:* Reading only what services announce to anyone (banners, version strings) rather than logging in or exploiting; a clear, reachable explanation of the project (a web page on the scanning addresses, and reverse DNS that names the project); an easy opt-out that you honour; rate limits that avoid impairment (CMA section 3, CFAA damage); no storage of personal data beyond need; aggregated results; and private notification to affected owners or CERTs before publishing details. This does not make every jurisdiction comfortable (the UK has no de minimis exception), so research groups take legal advice, and some countries' reform debates are about exactly this activity.

**Practise legally.** The labs below give permission by design, so the checklist's first question has a clear answer:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) and [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) (run it yourself): web testing on targets built to be attacked.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University) and [OverTheWire](https://overthewire.org/wargames/): challenges and wargames.
- [TryHackMe](https://tryhackme.com/), [Hack The Box](https://www.hackthebox.com/) and [Blue Team Labs Online](https://blueteamlabs.online/): offensive and defensive labs, many free.

For the law and ethics side, read real policies before you test anything: the safe-harbour terms published by [disclose.io](https://github.com/disclose/dioterms), [HackerOne's disclosure guidelines](https://www.hackerone.com/disclosure-guidelines), and the security.txt file and disclosure policy of a service you use. Practise writing the report you would send, and the decision record you would keep.

> **warn:** Every lesson's cases share one pattern: the person in trouble had a story that made sense to them ('it was public', 'they agreed afterwards', 'it's only code', 'nothing was merged'). The checklist exists because your own story is the hardest one to see past.

> **key:** Authority, jurisdiction, minimum data, other laws, harm to people, records and reporting. Run all six before you touch what is not yours, and keep the evidence that you did.

**Quiz:** A company is under attack from a server in another country. An engineer proposes logging into that server with a leaked password to delete the stolen data. What does the course say?
A. It is lawful self-defence
B. It is lawful if the data is the company's own
C. It is lawful if done quickly
D. It is unauthorised access in probably several jurisdictions, and the server may belong to another victim; preserve evidence and go to law enforcement or the host

*Answer:* D. It is unauthorised access in probably several jurisdictions, and the server may belong to another victim; preserve evidence and go to law enforcement or the host. CyBOK describes hack-back as squarely within crimes against information systems, open to prosecution in several countries. Recovering your own data does not authorise access to someone else's computer.

**Quiz:** A stranger finds an exposed database of customer records through a search engine for internet-exposed services. Which action best follows the checklist?
A. Download a full copy to prove the scale
B. Report privately to the owner (or a national CERT) what is visible, without logging in or keeping data
C. Post the address publicly so the owner is forced to act
D. Log in once to check whether the data is real

*Answer:* B. Report privately to the owner (or a national CERT) what is visible, without logging in or keeping data. No authority means no access beyond what is openly visible. Minimal data, private reporting and keeping none of the data protect both the people in the database and the finder.

**Quiz:** Which pair of ideas from the course explains why a researcher's code being legal to write does not settle whether sending it to a buyer abroad is legal?
A. Tool laws look at intent and belief about use (CMA 3A, 2512), and export rules look at destination, end user and use (Wassenaar, BIS)
B. Copyright and hearsay
C. Van Buren and the Menlo Report
D. Chain of custody and pseudonymisation

*Answer:* A. Tool laws look at intent and belief about use (CMA 3A, 2512), and export rules look at destination, end user and use (Wassenaar, BIS). Writing code is rarely the offence. Supplying it with intent or belief that it will be used for crime, or exporting controlled technology to restricted destinations or end users, are separate questions with separate laws.

## Sources

- [Van Buren v. United States, 593 U.S. (2021), opinion of the Court](https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf)
- [18 U.S.C. 1030, Computer Fraud and Abuse Act (Cornell LII)](https://www.law.cornell.edu/uscode/text/18/1030)
- [US DOJ Justice Manual 9-48.000: Computer Fraud and Abuse Act charging policy](https://www.justice.gov/jm/jm-9-48000-computer-fraud)
- [Missouri RSMo 569.095: Tampering with computer data](https://revisor.mo.gov/main/OneSection.aspx?section=569.095)
- [US Press Freedom Tracker: Missouri governor labels reporter a hacker](https://pressfreedomtracker.us/all-incidents/missouri-governor-labels-reporter-a-hacker-threatens-criminal-prosecution/)
- [KCUR / Missouri Independent: prosecutor won't press charges against reporter (Feb 2022)](https://www.kcur.org/politics-elections-and-government/2022-02-14/missouri-prosecutor-wont-press-charges-against-reporter-who-found-flaw-in-state-website)
- [The Register: Missouri HTML 'hacking' (Feb 2022)](https://www.theregister.com/2022/02/15/missouri_html_hacking/)
- [Computer Misuse Act 1990 (legislation.gov.uk)](https://www.legislation.gov.uk/ukpga/1990/18/contents)
- [Crown Prosecution Service: Computer Misuse Act legal guidance](https://www.cps.gov.uk/legal-guidance/computer-misuse-act)
- [Recorded Future News: UK plans for Computer Misuse Act reform (May 2026)](https://therecord.media/uk-plans-for-cybercrime-law-reform-limited-protections)
- [US Senate Treaty Doc. 108-11: Council of Europe Convention on Cybercrime](https://www.govinfo.gov/content/pkg/CDOC-108tdoc11/pdf/CDOC-108tdoc11.pdf)
- [UNODC: United Nations Convention against Cybercrime](https://www.unodc.org/unodc/en/cybercrime/convention/home.html)
- [CyBOK Law and Regulation Knowledge Area v1.0.2 (Robert Carolina)](https://www.cybok.org/wp-content/uploads/Law_Regulation_v1.0.2.pdf)
- [KrebsOnSecurity: Marcus Hutchins pleads guilty (April 2019)](https://krebsonsecurity.com/2019/04/marcus-malwaretech-hutchins-pleads-guilty-to-writing-selling-banking-malware/)
- [The Register: Hutchins sentenced to time served (July 2019)](https://www.theregister.co.uk/2019/07/26/hutchins_sentencing/)
- [37 CFR 201.40: DMCA section 1201 exemptions (eCFR)](https://www.ecfr.gov/current/title-37/chapter-II/subchapter-A/part-201/section-201.40)
- [GitHub: The Copyright Office expands your security research rights (2021)](https://github.blog/2021-11-23-copyright-office-expands-security-research-rights)
- [BIS interim final rule: Information Security Controls, Cybersecurity Items (2021)](https://www.federalregister.gov/documents/2021/10/21/2021-22774/information-security-controls-cybersecurity-items)
- [BIS: Addition of Certain Entities to the Entity List (NSO Group, Candiru, 2021)](https://www.federalregister.gov/documents/2021/11/04/2021-24123/addition-of-certain-entities-to-the-entity-list)
- [Federal Rules of Evidence, Rule 902 (Cornell LII)](https://www.law.cornell.edu/rules/fre/rule_902)
- [ACM Code of Ethics and Professional Conduct (2018)](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf)
- [The Menlo Report: Ethical Principles Guiding ICT Research (2012)](https://www.dhs.gov/sites/default/files/publications/CSD-MenloPrinciplesCORE-20120803_1.pdf)
- [United States v. Sullivan, Ninth Circuit amended opinion (2025)](https://cdn.ca9.uscourts.gov/datastore/opinions/2025/11/12/23-927.pdf)
- [Peiter Zatko, written testimony to the Senate Judiciary Committee (13 Sep 2022)](https://www.judiciary.senate.gov/download/testimony_-zatko_-2022-09-13)
