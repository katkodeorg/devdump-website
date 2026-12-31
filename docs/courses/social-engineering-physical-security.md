# Social engineering, human factors and physical security

Why people work around security, warnings and MFA that work, pretexts, deepfakes, help-desk takeovers, SIM swaps, insiders, locks, badges, tailgating, and how to test people ethically.

Security · Foundation · 15 lessons · about 165 minutes · https://devdump.katkode.com/courses/social-engineering-physical-security

Why it matters: CyBOK Human Factors KA, CISSP Domain 7 physical security, Security+ social engineering; widened with usable-security research which no draft course had.

Prerequisites: [Phishing, social engineering and email security](https://devdump.katkode.com/courses/phishing-email-security.md)

## What you will learn

- Use usable-security research to explain why people bypass costly controls, and redesign a control so that the safe path is the default
- Break a pretext into stages and name the process rule that defeats each stage, without the need to spot lies
- Design a help-desk verification policy that rejects facts an attacker can research and needs out-of-band proof for privileged accounts
- Explain how SIM swaps, bribed insiders and deepfake calls bypass people, and which controls remove their value
- Lay out physical zones, explain what locks, master keys and badges prove, and detect tailgating and cloning in access logs
- Write rules of engagement and metrics for authorised social engineering and physical tests that measure processes, not people
- Respond to a reported social engineering success, and build a reporting culture that keeps reports coming

## Lesson 1: Security is a secondary task: why people work around it

Picture an office where the IT policy forces a new password every month. A clerk who must remember six of them writes them on a sticky note under the keyboard. The policy had one goal: to make guessing harder. In practice, the policy put every password on paper.

The phishing course showed that attackers pick people because attackers can talk people into actions. This course starts from the other side: people also *work around* security that costs them too much. Defenders build that gap. Users do not choose it out of carelessness.

The study of this problem is **usable security**: the design of security mechanisms that the people expected to use them can use correctly. A broader name is **human factors** in security. CyBOK (the Cyber Security Body of Knowledge, a structured map of the field) gives Human Factors its own knowledge area, next to the technical ones.

**Case: "Users are not the enemy" (1999).** Anne Adams and Martina Angela Sasse are usable-security researchers. They surveyed 139 people with a web questionnaire. Then they interviewed 30 employees in two organisations about passwords.

Half (50%) of questionnaire respondents wrote their passwords down in one form or another. One employee explained the link directly: "because I was forced into changing it every month I had to write it down."

Another 50% built related passwords (name1, name2, name3) to cope. These related passwords were easier to guess and harder to recall.

Their diagnosis was about communication, not stupidity. Security departments typecast users as "inherently insecure", at worst "the enemy within". The departments told users as little as possible. Users, in turn, saw many mechanisms as obstacles to their work. The paper's conclusion: "Users have to be treated as partners".

**The economics: Herley's "So long, and no thanks for the externalities" (2009).** Cormac Herley, a researcher at Microsoft Research, argued that users' rejection of security advice is "entirely rational from an economic perspective". Advice shields people from the *direct* cost of an attack. That direct cost hits only the few who become victims. But the advice charges *everyone* an indirect cost in effort every day.

An **externality** is a cost that falls on someone other than the party who causes it. Herley's point is that security advice moves its cost onto users' time.

Herley's worked example uses round numbers:

- about 180 million online adults in the US;
- user time valued at twice the US minimum wage (2 x USD 7.25 per hour);
- Herley's own earlier estimate of USD 60 million a year in US phishing losses.

The script below redoes the arithmetic.

```
adults = 180e6          # US online adults (Herley, 2009)
wage = 2 * 7.25         # twice the US minimum wage, USD per hour
losses = 60e6           # Herley's estimate of US annual phishing losses, USD

hour = adults * wage
minute_a_day = hour / 60 * 365
print(f"one hour of everyone's time:  USD {hour/1e9:.2f} billion")
print(f"one minute a day for a year:  USD {minute_a_day/1e9:.1f} billion")
print(f"ratio to phishing losses:     {minute_a_day/losses:.0f}x")
print(f"most a user could save/year:  USD {losses/adults:.2f}")
print(f"break-even at minimum wage:   {losses/adults/7.25*60:.1f} minutes")

# Output:
# one hour of everyone's time:  USD 2.61 billion
# one minute a day for a year:  USD 15.9 billion
# ratio to phishing losses:     265x
# most a user could save/year:  USD 0.33
# break-even at minimum wage:   2.8 minutes
```
*Herley's 2009 arithmetic, recomputed. The inputs are the paper's assumptions. They are not current measurements.*

**Animation: Yearly cost of a daily security chore versus the loss it prevents**
1. The rising line is the cost of asking every US online adult to spend x minutes a day on one security task, valued at twice the minimum wage. The flat line is Herley's estimate of all US phishing losses: USD 0.06 billion a year.
2. At one minute a day the chore costs about USD 15.9 billion a year, roughly 265 times the losses it could at best prevent. This is the 'two orders of magnitude' in Herley's abstract.
3. Value time at the bare minimum wage (USD 7.25) and the gap barely moves: still over 100 times. The conclusion does not hinge on the exact wage; it comes from charging everyone to protect a few.

> **warn:** Misconception: "people ignore security because they do not care". Adams and Sasse found people who invented their own schemes to comply. Herley shows that people who ignore costly advice often make the rational choice. When most people bypass a control, treat the bypass as a design defect in the control.

**Why usable security matters for social engineering.** Attackers work in the gap between the official process and what people do in practice. Here are three examples of places where the secure path costs more than the quick one:

- a help desk that is measured on how fast it closes tickets;
- a finance team with too many payment approvals;
- a receptionist whose instructions say to be welcoming.

The rest of this course follows that gap through warnings, passwords, phone calls, help desks, badges and doors.

**Defender view.** Before you add a rule, take these steps:

1. Estimate who pays for the rule and how often.
2. Prefer controls that work without user effort (blocking, secure defaults).
3. Ask the people who do the work where security slows them down. They will route around security at exactly those places.

> **key:** Every security control spends someone's time and attention. Spend that attention where it buys the most risk reduction. Automate the rest. When workarounds are widespread, treat them as evidence of a badly designed control.

**Quiz:** A company forces monthly password changes. An audit finds many passwords on sticky notes. According to Adams and Sasse's study, what is the main cause?
A. Employees are careless and need stricter penalties
B. Sticky notes are too easy to buy
C. The policy demands more memorisation than people can manage, so they write passwords down to cope
D. Monthly changes are too infrequent

*Answer:* C. The policy demands more memorisation than people can manage, so they write passwords down to cope. The respondents linked written-down passwords directly to forced changes and to having many passwords. Penalties do not reduce the memory load. A change to the policy does.

**Quiz:** Herley argues that people can be rational when they ignore a piece of security advice. Which condition makes that most likely?
A. The advice costs every user effort every day, while the harm it prevents falls on a small fraction of users
B. The advice comes from a government agency
C. The advice protects against a very common attack
D. The advice is free to follow

*Answer:* A. The advice costs every user effort every day, while the harm it prevents falls on a small fraction of users. A daily cost multiplied across everyone easily exceeds a rare loss to a few. Some advice is cheap, or prevents frequent and costly harm. That advice does not fit Herley's argument.

## Lesson 2: Why Johnny can't encrypt: usability is a security property

In 1999 email encryption existed and was free. Few people used it. Was the cause software that looked ugly?

Alma Whitten (Carnegie Mellon University) and J. D. Tygar (University of California, Berkeley) tested a program with a good interface by ordinary standards. They found that ordinary standards were the problem. Their paper, "Why Johnny Can't Encrypt" (USENIX Security Symposium, 1999), started usable security as a research field.

The program was **PGP 5.0** (Pretty Good Privacy, an email encryption tool). PGP uses **public-key cryptography**. Each person has a key pair:

- a public key, which others use to encrypt messages to that person;
- a private key, which only that person holds, to decrypt.

To send Ana a secret, you must encrypt it with *Ana's* public key. You must get that key first.

Whitten and Tygar first defined what "usable" must mean for security software. Security software is usable if the people expected to use it:

1. are reliably made aware of the security tasks they need to do;
2. can find out how to do those tasks successfully;
3. do not make dangerous errors; and
4. are comfortable enough with the interface to continue to use it.

Then they named five properties that make security harder to design for than other software:

- The **unmotivated user property**: "Security is usually a secondary goal", so people will not read manuals or search for hidden controls.
- The **abstraction property**: policies are abstract rules that are alien to most people.
- The **lack of feedback property**: it is hard to show whether a configuration does what the user "really wants".
- The **barn door property**: once a secret has leaked, "there is no way to be sure that it has not already been read".
- The **weakest link property**: one error is enough.

**The test.** Twelve participants got 90 minutes to send a signed and encrypted secret to their "campaign team". All were experienced email users with some college education. None could explain public versus private keys beforehand. Results:

- Only one third (4 of 12) correctly signed and encrypted a message in 90 minutes.
- One quarter (3 of 12) emailed the secret **without encryption** by accident. One of them believed that encryption had happened automatically.
- One could not find how to encrypt at all.
- Eleven could encrypt. Of those eleven, seven encrypted to the team with **their own** public key, so the team could not read the message.
- One generated key pairs for each team member instead of getting the members' keys.

Several participants worried that a click on their key-pair icon would publish their private key.

**Animation: Whitten and Tygar (1999): 12 participants, 90 minutes, PGP 5.0**
1. Out of twelve experienced email users, only four managed the whole task: sign, encrypt to the right keys, send. That is the one third in the paper's conclusion.
2. Seven encrypted with their own public key. The software worked; the person's mental model of the keys did not, and nothing on screen told them.
3. Three sent the secret in plaintext while exploring. That is the barn door property: no later fix can un-send it.
4. One never found how to encrypt at all. The categories overlap (a person can appear in two), so they do not sum to twelve.

**What engineers took from the study.** The errors were not random. They came from a mismatch between the user's mental model and the system's model. The user's model was "a key locks things, so I lock it with my key". Some interfaces are pleasant but let people make silent, irreversible mistakes. Such an interface fails the definition above at points 2 and 3.

Design rules that follow:

- **Make the secure path the default path**, so a forgotten step fails safe.
- **Fail loudly and before the damage**, not after (barn door).
- **Remove decisions** that people cannot make well, such as which key to trust, when software can make them.

```
KEYS = {"ana@corp.example": "ana-public-key"}   # recipients we hold keys for

# Unsafe design: encryption is an option the user must remember to turn on.
def send_v1(to, body, encrypt=False):
    return f"to {to}: {'ENCRYPTED' if encrypt else 'PLAINTEXT'} {body!r}"

# Safer design: the secure path is the only path, and failure is loud.
def send_v2(to, body):
    key = KEYS.get(to)
    if key is None:
        raise ValueError(f"no public key for {to}; message NOT sent")
    return f"to {to}: ENCRYPTED with {key}"

print(send_v1("ana@corp.example", "the secret"))   # forgot the flag
print(send_v2("ana@corp.example", "the secret"))
try:
    send_v2("bo@corp.example", "the secret")
except ValueError as e:
    print("error:", e)

# Output:
# to ana@corp.example: PLAINTEXT 'the secret'
# to ana@corp.example: ENCRYPTED with ana-public-key
# error: no public key for bo@corp.example; message NOT sent
```
*Two API designs for the same feature. In v1, a forgotten flag silently sends plaintext. In v2, the function sends only encrypted messages, and a missing key stops the send.*

> **tip:** The same pattern shows up far from email. Some processes need an extra step for the safe action. Examples are an optional MFA check, a 'please verify' line in a help-desk script, and a door that people must pull shut. People will skip that step under pressure. Make the safe outcome what happens when nobody does anything special.

**Quiz:** In the study, seven participants encrypted messages to their team with their own public key. What kind of failure was this?
A. A bug in PGP's encryption code
B. Participants were not motivated to finish the task
C. The team members' email software was misconfigured
D. A mismatch between the user's mental model of keys and how public-key encryption works, with no feedback that showed the error

*Answer:* D. A mismatch between the user's mental model of keys and how public-key encryption works, with no feedback that showed the error. PGP encrypted exactly as asked. The users misunderstood whose key to use. The interface gave no warning until the team replied that they could not read the message.

**Quiz:** Which of Whitten and Tygar's properties explains why one accidental plaintext email is so serious?
A. The abstraction property
B. The barn door property
C. The unmotivated user property
D. The lack of feedback property

*Answer:* B. The barn door property. After someone sends the secret unprotected, nobody can be sure that nobody read it. Prevention must happen before the mistake, because no fix after the mistake restores secrecy.

## Lesson 3: Warnings people heed: browser warnings and opinionated design

A browser is about to load a page whose TLS certificate does not check out. TLS (Transport Layer Security) is the protocol behind HTTPS. Its older versions had the name SSL (Secure Sockets Layer), which is why research papers say "SSL warnings". TLS should prove that you reached the real site.

Most of the time the cause of a failed check is harmless, such as an expired certificate on a small site. Occasionally the cause is an attacker in the middle. The browser cannot tell which, so it asks the user. The user usually knows even less.

How often do people **click through** (proceed despite) such warnings? And can design change that rate?

**"Alice in Warningland" (2013).** Devdatta Akhawe (UC Berkeley) and Adrienne Porter Felt (Google) used the telemetry of Firefox and Chrome. Telemetry is opt-in usage data that browsers report to their makers. With it, they observed 25,405,944 real warning impressions in May and June 2013. Users continued through:

- malware warnings: 7.2% in Firefox, 23.2% in Chrome;
- phishing warnings: 9.1% in Firefox, 18.0% in Chrome;
- SSL warnings: 33.0% in Firefox, but 70.2% in Chrome.

So the popular belief that "users ignore all warnings" was wrong. Most people heeded malware and phishing warnings. But the same kind of risk, in a different presentation, produced very different behaviour. So the design was doing much of the work.

**Animation: Clickthrough rates in the field, May and June 2013**
1. Malware and phishing warnings: most users stopped. Low clickthrough is the goal, because these warnings rarely fire on safe sites.
2. SSL warnings: a third of Firefox users and 70.2% of Chrome users went on. Different users, but the same kind of risk; the authors conclude a warning's user experience can strongly change behaviour.

**Redesigning the warning (2015).** Felt and colleagues at Google tried to build an SSL warning that people would both *understand* and *follow*. Following the warning means choosing the safe option, which they call adherence. They reported honestly that they "ultimately failed at our goal of a well-understood warning".

Adherence, however, rose by nearly 30 percentage points. They gave the credit to **opinionated design**: "the use of visual design cues to promote a recommended course of action". The safe choice became a bright blue button. The unsafe choice became a dark grey text link, hidden behind an "Advanced" link.

Google released the design as the Chrome 37 warning. After that release, adherence in the field rose from 37% to 62%.

The paper also notes that hurdles (extra clicks to proceed) improve adherence by 2 to 15%, depending on their complexity.

**Predict:** A warning fires on every expired certificate, including on internal test sites that everyone uses daily. After a year, how do people treat the warning during a real attack?

*Answer:* They click through by reflex. A warning that is usually wrong teaches people that to proceed is normal. Herley's 2009 paper made the extreme form of this point. The paper claimed that "fully 100% of certificate error warnings appear to be false positives".

Every unnecessary warning spends the attention that a real warning will need. Fix the noisy cause (renew internal certificates, use an internal certificate authority). Do not train people to ignore the screen.

**The best warning is no decision at all.** When the right answer never depends on the user's judgement, remove the choice. **HSTS** (HTTP Strict Transport Security, [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797)) lets a site tell browsers to reach it only over HTTPS. Some sites have sent this header. For those sites, RFC 6797 says that browsers must handle certificate errors with "no user recourse". The RFC adds that the user "should not be presented with a dialog giving her the option to proceed". By design, the click-through rate becomes zero.

```
HTTP/1.1 200 OK
Strict-Transport-Security: max-age=31536000; includeSubDomains

# max-age: remember this rule for 31,536,000 seconds (one year)
# includeSubDomains: apply it to every subdomain too
# Effect (RFC 6797, 8.4 and 12.1): on any TLS error for this host the
# browser ends the connection and offers no 'proceed anyway' link.
```
*An HSTS response header and what the header does. The site removes the dangerous decision. The site does not ask users to make the decision well.*

**Defender view.** List the security prompts that your own systems show: certificate errors, "enable content" bars, MFA approvals, "external sender" banners. For each prompt, ask three questions:

1. How often is the prompt a false alarm?
2. Could the system decide instead?
3. If a person must decide, is the safe choice the visually obvious one?

Measure adherence where you can. A prompt with 70% clickthrough is not a control.

> **key:** Warnings work when they are rare, specific and opinionated. Warnings fail when they are frequent and neutral. Where the safe answer is always the same, block instead of warning.

**Quiz:** Chrome's 2013 SSL warning had 70.2% clickthrough. Its malware warning had 23.2%. What does Akhawe and Felt's comparison mostly show?
A. Chrome users are more reckless than Firefox users
B. The presentation and context of a warning strongly change behaviour
C. SSL errors are always harmless
D. Malware warnings are shown less often

*Answer:* B. The presentation and context of a warning strongly change behaviour. Chrome users heeded most malware warnings, and Firefox users heeded most SSL warnings. The large difference is for one warning type in one browser. So the difference points at that warning's design and context, not at the users.

**Quiz:** An attacker has a forged certificate for a bank's domain. Which change would most reliably stop users from proceeding to the attacker's site?
A. A longer warning text that explains certificates
B. A warning with a red background
C. The bank sends HSTS, so the browser refuses the connection with no option to proceed
D. Training customers to read certificate details

*Answer:* C. The bank sends HSTS, so the browser refuses the connection with no option to proceed. HSTS removes the decision. For a known HSTS host, the browser must end the connection on any certificate error. Explanations and colours help adherence, but they still leave a click-through path.

## Lesson 4: Password and MFA friction: rules that backfire and rules that work

Here is a tiny example. A site demands a capital letter, a digit and a symbol. The user who wanted "password" types "Password1!", and the password passes the rule. NIST's guidance uses exactly this example.

Research shows that users respond "in very predictable ways" to composition rules (rules about which types of characters a password must contain). So "password" becomes "Password1" and then "Password1!". The rule cost effort and bought almost no security, because attackers guess those predictable patterns first.

**NIST SP 800-63B** is the authentication guideline of the US National Institute of Standards and Technology (SP means Special Publication). Its fourth revision (800-63B-4, July 2025) turned two decades of usable-security findings into rules.

Here is what 800-63B-4 requires of a verifier (the system that checks a password):

- Passwords used alone (single-factor) must be **at least 15 characters**. Passwords used only as part of MFA may be **as short as 8**.
- The verifier **SHALL NOT** impose other composition rules (mixtures of character types).
- The verifier **SHALL NOT** require periodic changes. But the verifier SHALL force a change if there is evidence of compromise.
- The verifier compares new passwords against a **blocklist** of common, expected or compromised values. The verifier shows the reason for a rejection.
- The verifier SHALL allow password managers and autofill. The verifier SHOULD allow at least 64 characters, accept spaces and all printing characters, and permit paste.
- No password hints and no **knowledge-based authentication** (KBA: "What was your first pet's name?" questions).

Notice the direction: fewer rules for the user, more checks by the system.

```
import unicodedata

# Tiny stand-in; a real blocklist holds known-breached and common passwords.
BLOCKLIST = {"password", "password1", "password1!", "qwerty123456789",
             "correcthorsebatterystaple"}

def check(pw, single_factor=True):
    pw = unicodedata.normalize("NFC", pw)    # one code point = one character
    minimum = 15 if single_factor else 8
    if len(pw) < minimum:
        return f"reject: shorter than {minimum}"
    if len(pw) > 64:
        return "reject: longer than our 64-character maximum"
    if pw.lower() in BLOCKLIST:
        return "reject: on the blocklist (choose something less common)"
    return "accept"          # no rules about digits, symbols or case

for pw, sf in [("Password1!", True), ("Password1!", False),
               ("correcthorsebatterystaple", True),
               ("tram lamp under the ninth bridge", True)]:
    print(f"{pw!r:36} single-factor={sf!s:5} {check(pw, sf)}")

# Output:
# 'Password1!'                         single-factor=True  reject: shorter than 15
# 'Password1!'                         single-factor=False reject: on the blocklist (choose something less common)
# 'correcthorsebatterystaple'          single-factor=True  reject: on the blocklist (choose something less common)
# 'tram lamp under the ninth bridge'   single-factor=True  accept
```
*A verifier that follows 800-63B-4: length and a blocklist, no composition rules. A real blocklist holds known-breached and common passwords, not five entries.*

**MFA friction.** **Multi-factor authentication** (MFA) asks for something more than a password. The cheapest form for users is a **push notification**: the phone shows "Approve sign-in?", and one tap answers. That convenience is the weakness.

An attacker who already has the password can trigger prompt after prompt. CISA (the US Cybersecurity and Infrastructure Security Agency) calls this attack **MFA fatigue** or "push bombing". CISA describes it as bombarding a user with prompts "until the user either approves the request by accident or out of annoyance".

**Case: Uber, September 2022.** [Uber's own update](https://www.uber.com/us/en/newsroom/security-update/) said that an external contractor's corporate password was likely bought on the dark web.

The attacker "repeatedly tried to log in". The contractor received a two-factor approval request each time. Uber wrote: "Eventually, however, the contractor accepted one".

**Animation: Push bombing, then the number-matching fix**
1. The attacker has a stolen password and signs in. The identity provider (IdP, the service that checks logins) sends a push prompt to the real user's phone.
2. The user did not start a login and denies it. The attacker simply tries again, and again. Each prompt looks identical to a real one.
3. Tired, distracted or told by a fake IT message to accept, the user taps Approve once. The attacker is in. One tap of consent was all the factor required.
4. Number matching: the login screen shows a number and the phone asks the user to type it. Only the person looking at the real login screen knows it, so a stray prompt cannot be approved by a tap.

[CISA recommends](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf) **phishing-resistant MFA**: security keys and passkeys, which the phishing course showed are bound to the real site. Where phishing-resistant MFA is not yet possible, CISA recommends **number matching** as "one of the best interim" mitigations.

**Friction pushes attackers to recovery.** Stronger login factors move the weakest point to account recovery: what happens when someone loses their phone. 800-63B-4 says that an account recovery event "always causes one or more notifications to be sent to the subscriber". The guideline also expects recovery to be less convenient than authentication. People at a help desk usually run recovery. That is why the next lessons focus on the help desk.

> **warn:** Misconception: "more password rules means more security". Composition rules and forced changes make people choose predictable variants and write them down. The real work comes from four things: length, a blocklist, rate limiting, and MFA bound to the site.

**Quiz:** Under NIST SP 800-63B-4, which policy is allowed for a password used as a single factor?
A. Minimum 15 characters, checked against a blocklist, no composition rules
B. Minimum 8 characters, must contain a digit and a symbol
C. Must be changed every 90 days
D. Must have a hint so users can recover it

*Answer:* A. Minimum 15 characters, checked against a blocklist, no composition rules. Single-factor passwords need at least 15 characters. The guideline prohibits composition rules, periodic changes and hints, all with SHALL NOT statements.

**Quiz:** An attacker bombs a company's push-based MFA with prompts. Which interim change does CISA recommend before phishing-resistant MFA?
A. Lock the account after one denied prompt
B. Send prompts by SMS instead
C. Ask users to approve only during business hours
D. Enable number matching, so that approval requires the user to type the number on the real login screen

*Answer:* D. Enable number matching, so that approval requires the user to type the number on the real login screen. Number matching ties approval to the login screen that the real user is looking at. So blind or accidental approvals stop working. SMS is weaker, and time-of-day rules do not stop a determined attacker.

## Lesson 5: Anatomy of a pretext: how manipulation is built and broken

Picture a phone call to the payroll team. The caller claims to work in IT. They say that an urgent change is due tonight. They ask the employee to read out a one-time code from their phone. Nothing in the call is technical.

Its power comes from four things: a believable story, a role with authority, a deadline and a small, specific request. The call fails against one rule: nobody ever reads codes out to anyone.

That story is a **pretext**: an invented scenario in which the attacker plays a role, so that the target releases information or takes an action. CAPEC (Common Attack Pattern Enumeration and Classification) is MITRE's public catalogue of attack patterns. CAPEC lists pretexting as [pattern 407](https://capec.mitre.org/data/definitions/407.html). It notes that pretexting is "more than just creating a lie": sometimes the attacker builds a whole new identity to sustain the pretext.

Defenders break a social engineering attack into stages. The stages are useful because each stage leaves traces, and defenders can interrupt each one:

1. **Research.** The attacker collects names, roles, reporting lines, internal jargon and processes. Sources are social media, job adverts and earlier calls. CISA's Scattered Spider advisory (AA23-320A) says that the group's first calls are "designed to first learn what steps are needed to conduct password resets". NIST calls this way of gathering organisational facts **social mining**.
2. **Contact and rapport.** The attacker needs a channel (phone, SMS, chat, in person) and a reason to talk. **Elicitation** means drawing out information through conversation without a direct request for it.

3. **The ask.** The attacker requests one action that helps the attacker. Examples: read out a code, reset a password, open a door, install a remote support tool, pay an invoice.
4. **Exit.** The attacker leaves without alarm, often with a reason for the target to keep quiet ("this is confidential").

You met the persuasion levers (authority, urgency, liking) in the phishing course. These levers operate inside stages 2 and 3.

**Animation: The stages of a pretext, and where each one can be broken**
1. Four stages. Most organisations defend only the third one, the moment a person decides, which is where the attacker has the most control.
2. Research: reduce what you publish about internal processes and staff, and treat 'how do resets work here?' calls as reportable events.
3. Contact: the caller controls caller ID, chat display names and email display names. A control that never trusts the inbound channel removes their advantage.
4. The ask: a process rule (call back on a number from the directory; no codes are ever read aloud) decides, so the person does not have to out-argue a skilled caller.
5. Exit: a culture where reporting is quick and thanked turns 'something felt odd' into an early warning for everyone else the attacker is calling.

**How the catalogues name social engineering.** NIST SP 800-53 is the US federal catalogue of security controls. It lists the forms that awareness training should cover: "phishing, pretexting, impersonation, baiting, quid pro quo, thread-jacking, social media exploitation, and tailgating". Three of these terms need a definition:

- **Baiting** leaves a lure, such as a USB stick, for someone to pick up.
- **Quid pro quo** (Latin, "something for something") offers a favour, such as free IT help, in return for an action.
- **Thread-jacking** replies inside a real email thread from a compromised account.

MITRE ATT&CK is the public catalogue of attacker techniques. In 2026 it added a technique called **Social Engineering** (T1684). It moved its impersonation technique there as T1684.001 (the old id was T1656). Phone-based phishing is Spearphishing Voice, T1566.004.

```
# The directory is the only source of numbers. Anything the caller
# offers (a number, a name, a ticket ID) is a claim, not a proof.
DIRECTORY = {"dana.ruiz": "ext 2210", "it.servicedesk": "ext 1000"}

def handle(claimed_identity, request, offered_number=None):
    if claimed_identity not in DIRECTORY:
        return "no such person: end the call, report it"
    number = DIRECTORY[claimed_identity]
    note = " (ignore the number the caller gave)" if offered_number else ""
    return f"hang up, call {number}{note}, then decide on: {request}"

print(handle("dana.ruiz", "read me the code on your phone"))
print(handle("it.servicedesk", "install this remote support tool",
             offered_number="+1 555 0100"))
print(handle("it-helpdesk-team", "reset your password on my page"))

# Output:
# hang up, call ext 2210, then decide on: read me the code on your phone
# hang up, call ext 1000 (ignore the number the caller gave), then decide on: install this remote support tool
# no such person: end the call, report it
```
*The callback rule as code. The person never has to judge whether the voice is genuine. The directory is the only source of numbers.*

**Defender view.** Use three layers:

- **Prevention.** Write process rules that make the decisive step independent of the conversation. Examples: callbacks to directory numbers, no codes read aloud, no software installed at a caller's request. Let staff refuse without penalty.
- **Detection.** Watch for reports of odd calls, especially several on the same day. Watch for chat messages from external accounts with names like "helpdesk". Mandiant advises monitoring for these accounts in collaboration tools such as Microsoft Teams. Also watch for lookalike domains that contain your name plus "helpdesk" or "sso".
- **Response.** Warn the teams that the attacker is calling, because pretext campaigns usually work down a list.

> **key:** Do not ask people to detect lies in real time. Give them a rule that does not depend on the caller's honesty. Make it faster to follow the rule than to argue.

**Quiz:** A caller who claims to be from IT gives a callback number 'in case we get cut off'. How should the employee verify the caller?
A. Call the number given, since that proves the caller answers it
B. Ask the caller three questions that only real IT staff would know
C. Look up the service desk in the company directory and call that number instead
D. Check that caller ID shows the company's name

*Answer:* C. Look up the service desk in the company directory and call that number instead. A number from the caller leads back to the caller. The caller also sets caller ID and display names. Only a number from a source that the caller does not control, such as the directory, verifies anything.

**Quiz:** CISA describes the Scattered Spider group. What was the purpose of the group's first calls to a help desk?
A. To learn the steps for a password reset, so that later calls could follow them convincingly
B. To install ransomware directly
C. To test whether anyone monitored the phones
D. To ask for a job

*Answer:* A. To learn the steps for a password reset, so that later calls could follow them convincingly. AA23-320A says that the group designed the early attempts to learn the reset steps. Later calls then gathered details about a target employee. Research calls give defenders a chance to detect the attack, if staff report them.

**Quiz:** An attacker offers employees free 'priority IT support' if they install a remote access tool. Which form in NIST's list is this?
A. Thread-jacking
B. Quid pro quo
C. Tailgating
D. Baiting

*Answer:* B. Quid pro quo. Quid pro quo offers a service or favour in return for an action. Baiting leaves an object as a lure. Thread-jacking takes over an existing email conversation. Tailgating is physical.

## Lesson 6: Voice clones and deepfake meetings: when seeing is not believing

For years, the advice for a suspicious email was "pick up the phone" or "get on a video call". Hearing and seeing a colleague felt like proof. Generative AI weakened that proof.

A **deepfake** is synthetic media. FinCEN is the US Treasury's Financial Crimes Enforcement Network. FinCEN defines deepfakes as content made with artificial intelligence or machine learning "to create realistic but inauthentic videos, pictures, audio, and text". A **voice clone** is synthetic speech in the voice of a particular person. Software builds a voice clone from recordings of that person.

The defence lesson is the same as for any pretext, but sharper. The more convincing the channel, the less a person's judgement of it should decide anything.

**Case: Arup, Hong Kong, January 2024.** In February 2024, Hong Kong police [described a case](https://edition.cnn.com/2024/02/04/asia/deepfake-cfo-scam-hong-kong-intl-hnk) without naming the company. A finance worker received a message about a secret transaction. The message claimed to come from the firm's UK-based chief financial officer (CFO). The worker first suspected a phishing email.

Then came a video conference with several people. Senior superintendent Baron Chan Shun-ching told the public broadcaster RTHK: "it turns out that everyone [he saw] was fake".

The worker believed the others on the call were real. According to RTHK, citing police, the worker sent a total of HKD 200 million (about USD 25.6 million) in 15 transactions. Nobody discovered the fraud until the worker later checked with the head office.

In May 2024, Arup confirmed to CNN that it was the company. Arup is the London-based design and engineering firm. It said that it had notified Hong Kong police in January, and that "fake voices and images were used".

**Animation: Arup 2024: where the doubt was overcome (simplified order of events)**
1. A message arrives in the CFO's name asking for a secret transaction. The worker's instinct is right: it looks like phishing.
2. The attackers answer the doubt with a richer channel: a video meeting with the CFO and colleagues, all generated. The worker's check was real; the evidence it produced was fake.
3. Fifteen transfers, HKD 200 million in all. Nothing reported shows a check through a channel the requester did not control before the money moved.
4. Discovery comes from an out-of-band check with head office, the step that would have stopped the loss if it had come before the first transfer.

**Predict:** The Arup worker did the 'right' thing: they doubted the email, then saw the CFO on video. What should the payment process have required instead of the worker's judgement?

*Answer:* The process should require a confirmation that does not travel through any channel the requester set up. For example, require a callback to the CFO on a number from the company directory. Also require a second approver for new beneficiaries above a threshold. A video call that the requester arranges is part of the requester's channel, however real it looks. The rule should make **how convincing the request seems** irrelevant to whether money moves.

```
# Numbers come from HR records, never from the request itself.
DIRECTORY = {"cfo": "ext 4471"}

def release(p):
    why = []
    if p["new_beneficiary"] and not p["callback_to"]:
        why.append("new beneficiary not confirmed by callback")
    if p["callback_to"] and p["callback_to"] != DIRECTORY[p["requester"]]:
        why.append("callback used a number supplied by the requester")
    if p["amount"] >= 100_000 and len(p["approvers"]) < 2:
        why.append("needs a second approver")
    return why or ["release"]

# How convincing the request looked is deliberately not an input.
p = {"requester": "cfo", "amount": 1_700_000, "new_beneficiary": True,
     "callback_to": None, "approvers": ["clerk"]}
print(release(p))
p["callback_to"] = "number from the meeting chat"
print(release(p))
p.update(callback_to=DIRECTORY["cfo"], approvers=["clerk", "controller"])
print(release(p))

# Output:
# ['new beneficiary not confirmed by callback', 'needs a second approver']
# ['callback used a number supplied by the requester', 'needs a second approver']
# ['release']
```
*A payment release rule. The video call, the voice and the urgency are not inputs. Only callbacks to directory numbers and a second approver count.*

**Voice impersonation of officials.** In May 2025, the FBI's Internet Crime Complaint Center (IC3) issued a warning. Since April 2025, malicious actors had impersonated senior US officials with text messages and "AI-generated voice messages". The actors used these messages to build rapport, then moved targets to another platform.

The IC3's advice is about process, not perception. Before you respond, "independently identify a phone number for the person and call to verify their authenticity". Someone you know may contact you on a new platform or number. In that case, verify the contact "through a previously confirmed platform or trusted source".

The IC3 lists visual and audio artefacts to look for. But the IC3 also admits that cloned voices "can sound nearly identical". It adds that AI content "is often difficult to identify".

[FinCEN's November 2024 alert](https://www.fincen.gov/system/files/shared/FinCEN-Alert-DeepFakes-Alert508FINAL.pdf) adds a second target. Criminals use altered or synthetic identity documents and images "to circumvent identity verification and authentication methods". Those methods include the video checks that current guidance tells help desks to use (lesson 8). So a video check should never be the only proof.

> **warn:** Misconception: "train people to spot deepfakes". Spotting artefacts is a race that defenders lose as the tools improve. The IC3 itself says that AI content is often hard to identify. Teach the artefacts as a reason to pause. But make the decision depend on an independent channel.

**Defender view.** Prevention:

- Require callbacks to directory numbers for any payment, credential or access change.
- Require two-person approval for new payees.
- For the highest-value requests, agree on internal words or ticket references that never appear in public channels.
- Have executives say in advance: "I will never ask you to bypass this".

Detection: watch for payment-change requests that arrive with secrecy and urgency. Also watch for new beneficiary accounts, and for requests that move the conversation to a new platform.

Response: contact your bank at once to try to recall the transfers. Keep the meeting invitation, recordings and chat logs. Report the fraud to police.

**Quiz:** A manager receives a voice message that sounds exactly like the CEO. It asks for an urgent transfer, and a text from a new number follows. Which response matches the IC3's guidance?
A. Reply to the text with a personal question that only the CEO would know
B. Listen for audio glitches, and proceed if there are none
C. Send the voice message to a deepfake detection website, and proceed if it says genuine
D. Call the CEO on a number already on record, and confirm before doing anything

*Answer:* D. Call the CEO on a number already on record, and confirm before doing anything. The IC3 advises you to find the person's number independently and call to verify. It also advises you to verify new contact details through a previously confirmed channel. Attackers can research the answers to personal questions, and detection is unreliable.

**Quiz:** Why is a video call that the requester arranges weak evidence of identity, even if the faces look right?
A. Because the requester controls that channel, so they can fabricate all of its content
B. Because video calls are always encrypted
C. Because faces cannot be seen clearly on video
D. Because video calls are not recorded

*Answer:* A. Because the requester controls that channel, so they can fabricate all of its content. In the Arup case, every participant except the victim was generated. Evidence from inside a channel that the attacker set up proves nothing about identity. Only an independent channel does.

## Lesson 7: The help desk as an attack surface: MGM, Okta's warning and Clorox

An IT **help desk** (also called a service desk) exists to get locked-out people working again, quickly and politely. An attacker needs exactly that service. A help desk can reset passwords, re-register MFA devices and unlock accounts. So the help desk can hand over any account if someone persuades it that the caller is the owner. As login factors got stronger (lesson 4), attackers moved to the people who are allowed to replace them.

CISA and the FBI describe the pattern in their own words, in advisory **AA23-320A** on Scattered Spider. They first published the advisory in November 2023 and updated it on 29 July 2025. The group "posed as employees to convince IT and/or helpdesk staff to provide sensitive information, reset the employee's password, and transfer the employee's MFA to a device they control".

The pattern also works in reverse. "Impersonating helpdesk personnel", the group directs employees "to run commercial remote access tools". The 2020 Twitter calls from the phishing course used this second direction. Callers who posed as IT persuaded staff to reveal their credentials.

**Animation: The help-desk takeover pattern (from AA23-320A and Okta's report)**
1. Reconnaissance calls: the attacker asks how resets work and what the agent will ask for. Nothing is reset, so nothing is logged as an incident.
2. The real call: the attacker poses as a specific employee, often a privileged one, armed with personal details from research or data for sale.
3. The agent resets the password and registers the attacker's device as the MFA factor. To the identity provider this is an authorised change.
4. The attacker signs in with the new factor, from a new device and often through an anonymising proxy. Every check passes.
5. With an admin account (Okta's cases targeted Super Administrators), the attacker changes the identity system itself, then reaches other applications as other users.

**Okta's warning, 31 August 2023.** Okta is a major identity provider. Okta reported that "multiple US-based Okta customers" had seen "a consistent pattern of social engineering attacks against their IT service desk personnel". The callers tried to get the agent "to reset all Multi-factor Authentication (MFA) factors enrolled by highly privileged users".

The callers appeared to have one of two advantages. Either they already had the privileged users' passwords, or they could manipulate delegated authentication. In delegated authentication, Okta hands password checks to the company's own Active Directory (Microsoft's directory of staff accounts).

With the compromised Super Administrator accounts, the attackers set up a second identity provider that they controlled. They connected it in an **inbound federation** relationship, where one identity system trusts logins from another. The federation let them sign in to applications as other users.

**MGM Resorts, September 2023.** The Financial Times, republished by Ars Technica, reported that Scattered Spider was the likely culprit. The attack shut down large parts of MGM's network on the Las Vegas Strip. The report added that the group uses fraudulent phone calls to employees and help desks. MGM did not comment to the reporters, so the entry method remains reported, not confirmed.

In an October 2023 filing to the US SEC (Securities and Exchange Commission), [MGM estimated](https://lasvegassun.com/news/2023/oct/05/mgm-estimates-losses-at-100-million-from-september/) a negative impact of about USD 100 million. MGM also estimated less than USD 10 million in one-time expenses.

**Clorox and Cognizant (lawsuit filed July 2025).** These are **allegations**, and Cognizant disputes them. Clorox, the US consumer goods maker, sued its former service-desk provider Cognizant for USD 380 million. The lawsuit concerns the August 2023 attack that disrupted Clorox's operations. Clorox says it spent USD 49 million on remediation ([The Record](https://therecord.media/clorox-cyberattack-lawsuit-cognizant-it-contractor)).

The Register reported on the complaint. According to the complaint, Clorox's procedure told agents to guide callers to its self-service reset tool (MyID). If MyID was unavailable, agents had to verify the caller by manager name and MyID username. Then they had to send confirmation emails to the employee and the manager.

The complaint alleges that an agent reset the password "without any further questioning or identity verification". It alleges that the agent reset the Microsoft MFA credentials "multiple times without any identity verification at all". It also says that the agent was asked to change the SMS MFA phone number. Cognizant's response: Clorox "hired Cognizant for a narrow scope of help desk services which Cognizant reasonably performed".

The dispute holds two lessons, whichever side is right. First, a written procedure is a control only if agents follow it under pressure. So you must check the procedure against what agents record in their tickets. Second, even the written procedure relied on facts that an attacker can often research, such as a manager's name and a username. The script below audits ticket logs against the procedure. Lesson 8 designs stronger proofs.

```
# The written procedure: verify identity first, then act,
# then notify the user and their manager.
SENSITIVE = {"reset_password", "reset_mfa", "change_sms_number"}
NOTIFY = {"notify_user", "notify_manager"}

def audit(steps):
    problems, verified = [], False
    for step in steps:
        if step == "verify_identity":
            verified = True
        elif step in SENSITIVE and not verified:
            problems.append(f"{step} with no identity check")
    if set(steps) & SENSITIVE:
        missing = NOTIFY - set(steps)
        if missing:
            problems.append("missing " + ", ".join(sorted(missing)))
    return problems or ["ok"]

tickets = {
    "HD-101": ["verify_identity", "reset_password",
               "notify_user", "notify_manager"],
    "HD-102": ["reset_password", "reset_mfa", "reset_mfa",
               "change_sms_number"],
}
for tid, steps in tickets.items():
    for p in audit(steps):
        print(tid, p)

# Output:
# HD-101 ok
# HD-102 reset_password with no identity check
# HD-102 reset_mfa with no identity check
# HD-102 reset_mfa with no identity check
# HD-102 change_sms_number with no identity check
# HD-102 missing notify_manager, notify_user
```
*This script audits help-desk tickets against the written procedure. Sensitive actions need an earlier identity check, and the agent must notify the user and the manager. HD-102 is shaped like the allegations, not copied from any real log.*

> **key:** The help desk is an authentication system made of people. Design it like a login page: what proof it accepts, what it logs, who it notifies, how you test it. The Bank of England's [2025 CBEST thematic](https://www.bankofengland.co.uk/financial-stability/operational-resilience-of-the-financial-sector/2025-cbest-thematic) lists helpdesks with "limited or no authentication of users" as a finding. The thematic sums up regulated red team tests (authorised, simulated attacks) of UK financial firms.

**Quiz:** Okta's 2023 report described callers who asked help desks to reset all MFA factors for Super Administrators. Why target those accounts specifically?
A. They have weaker passwords
B. Admin accounts can change the identity system itself, which opens every other account and application
C. Help desks cannot see who is an administrator
D. Super Administrators never use MFA

*Answer:* B. Admin accounts can change the identity system itself, which opens every other account and application. Control of the admin role in the identity provider let the attackers add their own identity provider. Then they could sign in as other users. One reset on the right account is worth hundreds on ordinary accounts.

**Quiz:** A help desk procedure requires 'manager name and username' before a reset. What is its main weakness?
A. It takes too long
B. It requires a manager to be online
C. Attackers can often find both facts in public profiles, org charts or earlier calls, so they do not prove identity
D. Usernames are secret by design

*Answer:* C. Attackers can often find both facts in public profiles, org charts or earlier calls, so they do not prove identity. Mandiant's hardening guide warns against the use of publicly available personal data, because the group 'often possesses this information'. The proof must be something that the attacker cannot research or buy.

## Lesson 8: Designing help-desk verification that holds under pressure

Lesson 7 showed what fails: identity checks based on facts that an attacker can research. This lesson builds the replacement. The goal is a help desk where an agent can quickly say yes to a real employee. The same agent can confidently say no to an impostor. The agent should not have to judge anyone's voice or story.

Start from a ranking of proofs by how hard they are for an attacker to get:

- **Weak (knowable):** name, employee ID, date of birth, manager's name, last four digits of a national ID number, a callback number that the caller supplies. NIST 800-63B-4 already bans knowledge-based questions for passwords. Mandiant's guidance says to avoid "publicly available personal data for verification (e.g., DOB, last 4 SSN)".
- **Out-of-band:** a callback to a number already on file, or approval by the manager inside the ticket system. These proofs go through channels that the caller does not control.
- **Strong:** a sign-in with an existing factor (a passkey), or an on-camera or in-person check against the photo ID on file.

**What the guidance asks for.** Mandiant tracks Scattered Spider as UNC3944. Its 2025 hardening guide for this threat says to "positively identify employees before modifying / providing security information (including initial enrollment)". This rule applies at minimum to privileged accounts. Suggested methods include "On-Camera / In-Person verification", "ID Verification" and challenge and response questions. The guide also says:

- Require strong authentication "PRIOR to changing authentication methods".
- Use "Out-of-band verification for high-risk changes".
- Consider temporarily disabling self-service MFA resets "during elevated threat periods".

Okta's list adds three items:

- "Strengthen help desk identity verification processes using visual verification".
- Turn on new-device and suspicious-activity notifications to users.
- "Constrain custom help desk roles", so that agents cannot reset the most privileged administrators at all.

Lesson 6 showed that attackers can fake video. So the design below never lets a video check alone unlock a privileged account.

**Animation: A verification policy for MFA reset calls**
1. Three sets of proofs. Facts an attacker can research or buy are listed only so the policy can name them when it refuses.
2. Call 1: name, employee ID and date of birth. None is strong or out-of-band, so the agent declines and offers the real paths.
3. Call 2: the agent hangs up and calls the number on file; the real employee answers. Good enough for an ordinary account.
4. Call 3: an administrator on camera matches the ID photo on file. One strong proof is not enough for a privileged account, because video can be faked.
5. Call 4: the video match plus the manager approving inside the ticket system. Two independent proofs, so the reset goes ahead, followed by notifications.

Line 11 is the cheapest path of all. A person who can still sign in with a passkey can reset their own password without any agent. The more people can recover through self-service with a strong factor, the fewer calls the help desk must judge.

**After the reset.** Every change should trigger notifications to the old factor and to the user's manager. NIST says that account recovery "always causes one or more notifications". Every change should also trigger an alert to the **SOC** (security operations centre, the team that watches for attacks and responds to them).

Suppose a sign-in from a new device and an unusual location comes within minutes of a reset. That pattern is the signal to investigate. The course "Security operations: alert triage and investigation" builds that detection.

**The people side.** A procedure holds only if agents are allowed to use it. In practice:

- Give agents a short, polite refusal that they can say without escalating: "I can't change that over the phone; here are the two ways I can help."
- Measure agents on correct verifications, not only on speed. A ticket that an impostor gets closed fast is a failure.
- Make "I think this caller is not who they say" a one-click flag that goes to the SOC. Thank agents who use it.
- Apply the same rules to outsourced help desks by contract, and audit their tickets (lesson 7).
- Rehearse: run authorised test calls against the procedure (lesson 14), and fix what breaks.

> **warn:** Misconception: "on-camera verification solves help-desk fraud". On-camera verification makes attacks harder. But attackers already use synthetic video and stolen ID images against identity checks (FinCEN, 2024). For anything privileged, pair the video check with an out-of-band confirmation. Keep the most powerful admin accounts entirely out of reach of the help desk.

**Quiz:** Under the policy above, an ordinary employee calls to reset MFA. They offer only their employee ID and date of birth. What should the agent do?
A. Decline the reset, and offer a callback to the number on file or an in-person check
B. Reset it, since the caller gave two facts
C. Reset it, but only for 24 hours
D. Ask for their manager's name as a third fact

*Answer:* A. Decline the reset, and offer a callback to the number on file or an in-person check. All three facts are researchable, so a third knowable fact changes nothing. The agent should move the caller to a proof that the attacker cannot supply, such as a callback to the number on file.

**Quiz:** Why does the policy require two independent proofs for privileged accounts, even after a successful video check?
A. Video calls are slow
B. Privileged users are more often impostors
C. A single proof can be faked or stolen, and a privileged account can change the identity system itself
D. Managers always approve requests

*Answer:* C. A single proof can be faked or stolen, and a privileged account can change the identity system itself. A wrong decision has the highest impact for admins (Okta's cases). Synthetic video also weakens video checks. With two proofs through different channels, an attacker must defeat both.

**Quiz:** Which change most reduces the number of risky judgement calls that the help desk must make at all?
A. Longer calls with more personal questions
B. Self-service recovery that requires an existing strong factor, such as a passkey
C. Allowing resets by email
D. Publishing the help desk's verification questions

*Answer:* B. Self-service recovery that requires an existing strong factor, such as a passkey. Suppose most people can recover by proving a factor they still hold. Then only the rare cases with no factor left reach an agent. Those cases can get the slow, strong checks.

## Lesson 9: SIM swaps, bribed insiders and people you do not employ

Your phone number is often a key. SMS codes, password-reset texts and "call me to verify" all go to that number. But the number belongs to the mobile carrier. The carrier has its own help desks and retail stores. If an attacker persuades them, the number moves.

The US FCC (Federal Communications Commission) defines the two moves in its [fact sheet](https://docs.fcc.gov/public/attachments/DOC-397990A1.pdf) on the rules:

- **SIM swapping**: a bad actor "convinces a victim's wireless provider to transfer the victim's mobile service and number" to a device that the attacker holds. A **SIM** (subscriber identity module) is the chip or eSIM profile that ties a phone to a number.
- **Port-out fraud**: the attacker poses as the victim and opens an account with another provider. Then the attacker has the number "ported out" to that account.

Either way, every SMS code now goes to the attacker, "without ever gaining physical control of a consumer's phone".

**Animation: One phone number, many doors: how a SIM swap chains into accounts**
1. The attacker never touches the victim's phone. The target is the carrier's process for moving a number.
2. Persuaded, bribed or tricked carrier staff move the number to the attacker's SIM. The victim's phone silently loses service.
3. Every service that trusts SMS for login codes or password resets now sends them to the attacker: email, bank, work single sign-on (SSO, one login that opens many work apps).
4. Defences on both sides: carriers must authenticate before SIM changes and notify customers; your services stop trusting SMS, so the number is no longer a key.

**The FCC's rules.** The FCC published an order in the Federal Register on 8 December 2023. The order required wireless providers to "adopt secure methods of authenticating a customer before redirecting a customer's phone number to a new device or provider". Providers must also "immediately notify customers whenever a SIM change or port-out request is made". The order's fact sheet adds more requirements:

- processes for failed authentication attempts
- employee training on SIM swap fraud
- staff who face customers cannot see account data until the customer is authenticated
- customers can **lock** their accounts against SIM changes and ports

**The insider angle: Lapsus$.** The US Cyber Safety Review Board (CSRB, a body that reviews major incidents) studied Lapsus$ and related groups. These groups hit large companies in 2021 and 2022, sometimes with teenage members. The Board found that some groups "used monetary incentives to recruit employees and contractors of targeted organizations". These insiders handed over credentials, approved MFA requests or acted directly.

For access at telecommunications providers, the group offered "as much as" USD 20,000 per week to conduct SIM swaps. The group also co-opted employees in carrier retail stores. The Board called that tactic hard to counter, because such jobs are "typically lower pay with low-vetted personnel".

The CSRB's conclusion on MFA: one-time codes and pushes delivered "using SMS and voice calls (and even email) are vulnerable to social engineering and SIM swap attacks". Your organisation may still use SMS as a factor or for account recovery. If so, the security of every account rests partly on the weakest store clerk at every carrier your staff use.

**Case: the Tesla employee who said no (2020).** Egor Kriuchkov, a Russian national, tried to recruit an employee at Tesla's Nevada battery plant. Kriuchkov wanted the employee to install malware on the company network, so that data could be stolen for ransom. The employee reported the approach to company officials. Tesla involved the FBI, and Kriuchkov was arrested in August 2020.

At sentencing in May 2021 ([AP via Al Jazeera](https://www.aljazeera.com/economy/2021/5/24/us-to-deport-russian-man-who-tried-to-hack-tesla)), the judge put the offer at USD 500,000. Kriuchkov had pleaded guilty to conspiracy to damage a protected computer. The 10-month sentence amounted to time served, followed by deportation. Federal authorities credited the employee with reporting the approaches.

**Predict:** A bribe to install malware is one of the hardest attacks to stop with technical controls, because the insider has legitimate access. What made the Tesla attempt fail?

*Answer:* A person reported it. The approach happened outside work systems, so no log or filter would have seen it. Two things worked.

An employee knew that reporting an approach was expected and safe. The company took the report to law enforcement quickly. In the end, the defence against insider recruitment is the same reporting culture as for phishing (lesson 15). Add least privilege (each role gets only the access it needs), so that one recruited person cannot do everything.

**Defender view.** Prevention:

- Remove SMS and voice from MFA and recovery for staff, starting with administrators.
- Ask staff to turn on carrier account locks or port-out PINs on work numbers.
- Give every role only the access it needs, so that a recruited insider has limited reach.

Detection:

- An employee's phone suddenly loses service. That loss of service is a SIM-swap symptom, and worth a call to the help desk.
- A sign-in uses SMS shortly after a number change.
- Staff report recruitment approaches, including approaches on social media.

Response: treat a confirmed SIM swap as an account compromise of everything tied to that number.

> **key:** People outside your organisation can be the weak link for your accounts. Examples are carrier staff, outsourced agents and contractors. Design so that no single outside person's mistake or bribe hands over a login. Inside your organisation, make it normal to report approaches.

**Quiz:** Which change removes most of the value of a SIM swap against your employees' work accounts?
A. Asking carriers to train their staff
B. Requiring phishing-resistant MFA and recovery that never relies on SMS or voice
C. Telling employees to keep their phones charged
D. Using longer passwords

*Answer:* B. Requiring phishing-resistant MFA and recovery that never relies on SMS or voice. If codes and resets never go to the phone number, moving the number gains the attacker nothing at work. Carrier rules help, but you cannot control the staff of every carrier.

**Quiz:** The CSRB found that Lapsus$ paid insiders at telecom providers. Why is that hard to counter with technical controls alone?
A. The insider uses legitimate access, so the action looks like normal work
B. Insiders always use encrypted messages
C. Telecom systems have no logs
D. Bribes are legal in some countries

*Answer:* A. The insider uses legitimate access, so the action looks like normal work. An insider who approves an MFA request or does a SIM swap uses tools they are allowed to use. Least privilege, strong customer authentication before sensitive actions, and reporting channels matter more than filters.

## Lesson 10: Physical security in layers: zones, CPTED and access rules

Everything so far assumed the attacker is outside. Now suppose they walk in. A person inside a building can plug a device into a network port, take a laptop or read a whiteboard. They can also photograph papers or sit at an unlocked screen. Physical access defeats many logical controls (software controls such as logins and permissions), so physical security is part of information security. NIST SP 800-53 has a whole family of controls for it (PE, Physical and Environmental Protection).

NIST's basic physical access control (PE-3) asks an organisation to:

- verify individual access authorisations before granting access
- control entry and exit with access control systems or guards
- keep physical access audit logs
- escort visitors
- secure keys, combinations and other access devices
- inventory those devices
- change combinations and keys when they are lost, or when people who hold them leave

**Zones.** Facilities do not rely on one front door to guard everything. Instead, they divide the space into nested areas. Each area requires more proof than the one outside it. NIST SP 800-116 (on the use of government smart cards for building access) uses three levels. Each level maps to the impact of what it protects:

- **Controlled** area: proof of affiliation (any employee or contractor), at least **1** authentication factor.
- **Limited** area: a role or group (a division's wing), at least **2** factors.
- **Exclusion** area: individual authorisation only, at least **3** factors.

A **factor** is something you have (a card), know (a PIN) or are (a fingerprint). The areas are nested, so a door may count factors already proven at outer doors. NIST calls this method authentication "in context". The script checks a path through the zones.

```
# NIST SP 800-116r1, Table 4-3: minimum authentication factors per area.
REQUIRED = {"controlled": 1, "limited": 2, "exclusion": 3}

# Each door checks some factors. Nested areas can count factors
# already proven at the doors on the way in ("authentication in context").
path = [("controlled", {"have"}),          # card with challenge-response
        ("limited",    {"are"}),           # fingerprint
        ("exclusion",  {"know", "have"})]  # PIN plus card again

proven = set()
for area, factors in path:
    proven |= factors
    ok = len(proven) >= REQUIRED[area]
    print(f"{area:10} door checks {sorted(factors)!s:18} "
          f"proven so far {sorted(proven)!s:26} need {REQUIRED[area]}: "
          f"{'ok' if ok else 'NOT ENOUGH'}")

print()
print("Same building, but the limited-area door accepts any badge tap:")
proven = set()
for area, factors in [("controlled", {"have"}), ("limited", {"have"}),
                      ("exclusion", {"know", "have"})]:
    proven |= factors
    print(f"{area:10} proven {sorted(proven)!s:18} need {REQUIRED[area]}: "
          f"{'ok' if len(proven) >= REQUIRED[area] else 'NOT ENOUGH'}")
```

```
controlled door checks ['have']           proven so far ['have']                   need 1: ok
limited    door checks ['are']            proven so far ['are', 'have']            need 2: ok
exclusion  door checks ['have', 'know']   proven so far ['are', 'have', 'know']    need 3: ok

Same building, but the limited-area door accepts any badge tap:
controlled proven ['have']           need 1: ok
limited    proven ['have']           need 2: NOT ENOUGH
exclusion  proven ['have', 'know']   need 3: NOT ENOUGH
```
*Output of the script above. The script checks a route through nested areas against the minimum factors in NIST SP 800-116r1. The second building looks secure door by door. But the limited-area door asks only for the same card again, so the limited and exclusion areas fall short.*

**Animation: Nested areas: each layer adds proof**
1. The public area (lobby, reception) needs no credential. Its job is to observe and route visitors.
2. Controlled area: any badge holder, one factor. Most office floors live here.
3. Limited area: a role-based wing such as finance or the lab, two factors in total.
4. Exclusion area: the server room or vault, named individuals only, three factors. An entry vestibule (lesson 12) stops a second person slipping in behind.
5. Logs from every checkpoint feed one place, so a badge seen where it should not be, or a door held open, becomes an alert (PE-6: monitor physical access and coordinate with incident response).

**CPTED: design the space so misuse is visible.** **Crime Prevention Through Environmental Design** (CPTED) is the idea that the layout of a place can make crime harder and riskier. The name comes from the 1971 book *Crime Prevention Through Environmental Design* by the criminologist C. Ray Jeffery. The book shifted attention from the offender to the circumstances around a crime.

In 1972, the architect Oscar Newman published *Defensible Space*, based on work in St Louis and New York City. *Defensible Space* stressed territoriality and surveillance.

Timothy Crowe and Diane Zahm's 1994 summary names three design approaches:

- **Natural access control**: doors, fences, paths and landscaping that steer people to the intended entrances.
- **Natural surveillance**: windows, lighting and sightlines, so that people can see and be seen.
- **Territorial behaviour**: clear signs of ownership and boundaries, so that an intruder stands out.

In an office, the three approaches look like this:

- one obvious entrance that reception can see
- no hidden side doors propped open for smokers
- glass walls into the server corridor
- good lighting at the loading dock

> **warn:** Misconception: "physical security is the facilities team's job". Many intrusion paths end at a network port or an unlocked laptop. Security engineers should own the requirements together with facilities. The requirements say which zones protect which systems, what gets logged, and how alerts reach the SOC.

**Quiz:** A building has three nested areas. Every door, including the server room, accepts a badge tap alone. Against the table in NIST SP 800-116, what is wrong?
A. Nothing, as long as the badges are encrypted
B. The limited and exclusion areas get only one factor instead of the two and three they need
C. There are too many doors
D. Badges should only be used at the front door

*Answer:* B. The limited and exclusion areas get only one factor instead of the two and three they need. Repeating the same factor at every door proves nothing new. The limited area needs two factors, and the exclusion area needs three: for example, badge plus PIN plus fingerprint.

**Quiz:** A company removes the bushes outside its ground-floor windows and lights the car park. Which CPTED approach is that?
A. Territorial behaviour
B. Natural access control
C. Natural surveillance
D. Target hardening with locks

*Answer:* C. Natural surveillance. Clear sightlines and more light let people see and be seen. That approach is natural surveillance. Access control steers movement, and territorial behaviour marks ownership.

## Lesson 11: What a lock checks: pin tumblers, master keys and key control

Security engineering borrowed its vocabulary from locksmiths: keys, locks, intruders. Matt Blaze, a computer security researcher then at AT&T Labs, turned the comparison around in a 2003 paper. The paper appeared in *IEEE Security and Privacy*, a magazine of the IEEE (the Institute of Electrical and Electronics Engineers). In it, Blaze analysed mechanical locks the way one analyses a cryptographic protocol. His starting point: mechanical locks are the most common access control on doors. Yet computer security people tend to accept claims about physical security with little scepticism.

This lesson explains what a common lock checks and what it cannot do, at the level of mechanism. With that knowledge, you can judge where locks fit among your controls. The lesson does not teach how to open locks.

**The pin tumbler lock.** The most common keyed lock has a **plug** (the part that turns) inside a **shell** (the fixed body). Holes run through both parts. Each hole holds a **pin stack** that a spring pushes down. With no key, the pins sit across the border between plug and shell and block rotation. That border is the **shear line**.

A key's cuts lift each stack to a height. If every stack has a gap exactly at the shear line, the plug turns. Locksmiths call a key's pattern of cut depths its **bitting**. They write the bitting as digits, for example 11111 for five shallow cuts.

**Master keying.** Large buildings want one key per room, plus keys that open many rooms. In the common scheme, each pin stack contains an extra cut. So two different depths per position align at the shear line. One depth is for that room's own **change key**, and the other is for the **master key**. Several levels are possible, up to a **top master key** that opens everything.

**Animation: A master-keyed lock checks each pin separately (after Blaze, 2003)**
1. Each of the five pin stacks has two working depths: 1 (this room's change key) and 4 (the master key). The lock does not know which key is in it; it only checks each position.
2. The change key, bitting 11111: every stack has a gap at the shear line, so the plug turns.
3. The master key, bitting 44444, also aligns every stack. This is the design working as intended.
4. A key mixing the two, such as 14111, also turns the plug: in Blaze's words there is no 'communication' among pins. Each position answers on its own.
5. So the lock leaks information position by position, like an oracle in cryptography. Blaze showed that this lets the holder of one ordinary key and its lock work out the master key. The fix is organisational: limit what one key can unlock.

**Rights amplification.** Blaze called this problem **rights amplification**: someone with legitimate access to one door gains access to all of them. That person can be a tenant, a cleaner or a contractor. His [advisory](https://www.mattblaze.org/masterkey.html) says the attack "requires little skill, leaves behind no evidence". It also says that "virtually all master keyed mechanical lock systems are at least theoretically vulnerable".

The paper also noted that people already knew master keying weakens locks. The master key "represents a very valuable target". And mastered locks are more likely to open with a key that should not open them.

The advisory says there is "no simple or completely effective countermeasure" other than dropping master keying. Designs that resist the attack exist, but they "are not widely used commercially". The practical advice of the advisory is to split functions into separate master systems, so one key reaches less. But the practical lesson for a security engineer is not about pins at all.

**A mechanical key is a bearer credential.** The lock lets in whoever holds the key. The key carries no identity and leaves no log. Nobody can revoke it remotely, and people can copy it. For these reasons, NIST's PE-3 asks organisations to secure and inventory keys and combinations. PE-3 also asks them to **change keys and combinations when keys are lost or when holders leave**.

Rooms that matter usually move to electronic access control for the same reasons. There, the organisation can revoke each person's credential, and the system logs every use (lesson 12).

Also treat any lock as something that slows an intruder, not something that stops one. Pair the lock with a door alarm or sensor that detects forcing or a door left open. Also pair it with someone who responds.

```
# Key register: which physical keys exist, who holds them, what they open.
OPENS = {"K-101": {"room 101"},
         "K-SUB-2": {"room 201", "room 202", "room 203"},     # sub-master
         "K-GM": {"room 101", "room 201", "room 202", "room 203",
                  "server room"}}                            # grand master
issued = [("K-101", "lee", "active"), ("K-SUB-2", "ana", "left 2026-10-30"),
          ("K-GM", "facilities", "active"), ("K-GM", "contractor-7", "lost")]

rekey = set()
for key, holder, status in issued:
    if status != "active":
        print(f"{key} held by {holder}: {status}")
        rekey |= OPENS[key]
print("cylinders to re-key:", ", ".join(sorted(rekey)))

# Output:
# K-SUB-2 held by ana: left 2026-10-30
# K-GM held by contractor-7: lost
# cylinders to re-key: room 101, room 201, room 202, room 203, server room
```
*A key register in a few lines. One lost grand master key means re-keying every cylinder it opens. So few people should hold one, and high-value rooms should not depend on it.*

> **key:** Keys are bearer tokens with no audit trail and no revocation. Keep master keys rare and inventoried. Re-key when keys go missing or holders leave. Put rooms whose access you need to prove or revoke behind electronic access control with logs.

**Quiz:** A contractor who held a grand master key leaves and does not return it. What does PE-3 call for?
A. Nothing, if the contractor signed a non-disclosure agreement
B. Change the locks the key opens, because a lost key stays valid until someone re-keys the cylinders
C. Disable the contractor's network account only
D. Install CCTV at the main entrance

*Answer:* B. Change the locks the key opens, because a lost key stays valid until someone re-keys the cylinders. Nobody can revoke a mechanical key remotely. Until someone re-keys the cylinders it opens, whoever holds the key can use it, and copies may exist. PE-3 asks for changes when someone loses a key or a holder leaves.

**Quiz:** Why does Blaze's finding matter more for an office tower with tenants than for a single-family house?
A. Tower locks are cheaper
B. Houses have no locks
C. Many unrelated people hold change keys in the same master system, so one of them could amplify their access to all doors
D. Towers have more windows

*Answer:* C. Many unrelated people hold change keys in the same master system, so one of them could amplify their access to all doors. The attack starts from a legitimate change key and its lock. A large master-keyed system gives that starting point to many people. Any one of them could derive the master key.

## Lesson 12: Badges, readers and tailgating

Electronic access control replaces keys with credentials. A **physical access control system** (PACS) has three parts: readers at doors, a controller that decides, and a database of who may enter where. Most systems use contactless cards that the reader reads by radio (RFID, radio-frequency identification).

The key question about a card is the same as about a password: **what does it prove?** Here is a tiny example. A card answers every reader with the same number, "4471". That card proves only that someone has the number 4471. Anything that can listen to the card can learn the number. And to the door, anything that can repeat the number is the same card.

**Static identifiers versus challenge and response.** NIST SP 800-116r1 covers US government smart cards (PIV, Personal Identity Verification cards). It says exactly this about the older CHUID mechanism (Card Holder Unique Identifier, a signed but freely readable data object). The CHUID "can be read or cloned easily", so it gives "LITTLE or NO" confidence in the cardholder. NIST has deprecated the CHUID mechanism. NIST calls this change the end of "authentication based on reading a static identifier".

The replacement is **PKI-CAK** (PKI Card Authentication Key). PKI is public key infrastructure: the card holds a private key, and a certificate holds the matching public key. The reader sends a fresh random **challenge**. The card signs the challenge with its private key, which never leaves the chip. A copy of everything the card ever transmitted still cannot answer the next challenge. So the mechanism is "highly resistant to cloning".

**Animation: Why a fixed card number can be copied and a signed challenge cannot**
1. Static identifier: the reader asks, the card answers with its number, the controller looks it up and opens the door.
2. Anyone who reads the card at close range learns 4471, and a device that repeats it is indistinguishable at the door. Nothing in the exchange changes from one use to the next.
3. Challenge and response: the reader sends a fresh random number; the card signs it with a private key kept inside the chip; the reader checks the signature against the card's certificate.
4. A copier that recorded old exchanges has only old signatures. The next challenge is different, so the copy fails.

**Crypto on a card is not enough if the crypto is weak.** In 2008, the MIFARE Classic card from NXP Semiconductors was in wide use for building access and transit tickets. NXP said about 200 million were in use. The card did run a challenge-response protocol. But it used a secret, proprietary cipher called CRYPTO1 with a 48-bit key.

Researchers at Radboud University Nijmegen reverse engineered the cipher (Flavio Garcia and colleagues, at ESORICS 2008, the European Symposium on Research in Computer Security). They showed that an attacker could recover the secret key "from just one or two authentication attempts with a genuine reader in less than a second". The attack "enables an attacker to clone a card".

The lesson: use published, reviewed algorithms with adequate key sizes. Also plan to replace card systems whose cryptography is broken.

**Tailgating: the person behind the badge.** The strongest card does nothing if a second person walks through on the first person's swipe. NIST SP 800-53 calls this problem "piggybacking or tailgating". Common usage often separates the two terms. **Tailgating** is when the badge holder does not notice. **Piggybacking** is when the badge holder knowingly lets the person in.

The SP 800-53 control PE-3(8) is an **access control vestibule** (often called a mantrap). A vestibule is "a space between two sets of interlocking doors". The vestibule limits how many people pass, and holds them while the system checks authorisation. Lighter options are turnstiles, door-held-open alarms and a receptionist who can see the door.

Culture matters as much as hardware. Holding the door is polite, and asking a stranger for their badge feels rude. People need explicit permission to say "please badge in". They also need a way to report without confrontation.

```
# (minute, badge, door, event)  -- a simplified access-control log
log = [
    (480, "B17", "lobby-in",  "granted"),
    (481, "B17", "lab-in",    "granted"),
    (482, "lab", "lab-door",  "held_open_45s"),
    (530, "B22", "lab-out",   "granted"),   # B22 never badged into the lab
    (600, "B31", "hq-in",     "granted"),
    (604, "B31", "depot-in",  "granted"),   # depot is 40 minutes away
    (700, "B09", "lab-in",    "denied"),
    (701, "B09", "lab-in",    "denied"),
    (702, "B09", "lab-in",    "denied"),
]
TRAVEL = {("hq", "depot"): 40}              # minutes between sites

inside, last_seen, denied, alerts = set(), {}, {}, []
for t, who, door, ev in log:
    site, way = door.rsplit("-", 1)
    if ev.startswith("held_open"):
        alerts.append(f"{t}: {site} door {ev}: someone may have followed in")
    elif ev == "denied":
        denied[who] = denied.get(who, 0) + 1
        if denied[who] == 3:
            alerts.append(f"{t}: {who} denied 3 times at {site}")
    elif way == "out" and (who, site) not in inside:
        alerts.append(f"{t}: {who} left {site} without badging in (tailgated?)")
    else:
        if who in last_seen:
            t0, s0 = last_seen[who]
            need = TRAVEL.get((s0, site)) or TRAVEL.get((site, s0)) or 0
            if t - t0 < need:
                alerts.append(f"{t}: {who} at {s0} then {site} in {t - t0} min (cloned?)")
        last_seen[who] = (t, site)
        if way == "in":
            inside.add((who, site))
for a in alerts:
    print(a)
```
*Turning access-control logs into alerts. Each rule here is a simple version. Real systems also handle doors that are exit-only, shared vehicles, and clock skew between sites.*

```
482: lab door held_open_45s: someone may have followed in
530: B22 left lab without badging in (tailgated?)
604: B31 at hq then depot in 4 min (cloned?)
702: B09 denied 3 times at lab
```
*Output of the script above.*

**Defender view.**

- **Prevention:** cards that use challenge-response with current cryptography. A PIN or biometric as a second factor for limited and exclusion areas. Vestibules or turnstiles where tailgating matters. Visitor badges that look different and expire. Visitor records (NIST PE-8: names, organisations, times, purpose, whom they visited).
- **Detection:** the log rules above, plus CCTV (closed-circuit television) at entrances. NIST PE-6 lists CCTV with guards and sensors as ways to monitor physical access.
- **Response:** disable a card the moment it looks cloned or someone reports it lost. Treat a confirmed intruder as an incident that may include digital follow-up (lesson 13).

**Quiz:** An office uses cards that send a fixed number to every reader. Which upgrade addresses cloning directly?
A. Printing photos on the cards
B. Cards that sign a fresh random challenge with a private key that never leaves the chip
C. Longer card numbers
D. Moving readers to the inside of the doors

*Answer:* B. Cards that sign a fresh random challenge with a private key that never leaves the chip. An attacker can read a fixed number once and replay it, however long the number is. Recordings of earlier exchanges cannot produce a signature over a new challenge each time.

**Quiz:** A log shows badge B22 exiting the lab at 08:50 with no entry by B22 that day. What is the most likely explanation to check first?
A. The badge reader's clock is wrong
B. B22 cloned someone else's card
C. B22 followed someone into the lab without badging (tailgating or piggybacking)
D. B22 works from home

*Answer:* C. B22 followed someone into the lab without badging (tailgating or piggybacking). An exit with no matching entry is the classic trace of tailgating. Confirm with CCTV and a conversation. Also check whether the door-held alarm fired around the time B22 must have entered.

## Lesson 13: Dropped USB drives, implants and unattended screens

Physical access is often a means, not an end. The goal is a foothold in the network, and small devices provide that foothold. MITRE ATT&CK lists two physical routes into networks:

- **Replication Through Removable Media** (T1091): malware carried on removable media such as USB drives. This malware can reach even "air-gapped" networks with no internet link.
- **Hardware Additions** (T1200): introducing computer accessories or network devices. Their capabilities include "passive network tapping", "keystroke injection" and "kernel memory reading via DMA" (direct memory access).

**Baiting** is the social engineering version. The attacker leaves a device where someone will pick it up. That person then plugs it in out of helpfulness or curiosity.

**Case: "Users Really Do Plug in USB Drives They Find" (2016).** Matthew Tischer, Zakir Durumeric, Elie Bursztein, Michael Bailey and colleagues ran this study. They came from the University of Illinois Urbana-Champaign, Michigan and Google. In April 2015 they dropped 297 USB flash drives across the Illinois campus. They published the results at the IEEE Symposium on Security and Privacy, 2016.

Every file on the drives was a harmless HTML page. When someone opened the page on an internet-connected computer, the page told the researchers that it had been opened. It also invited the person to a survey. No code ran on anyone's machine.

- People removed 290 of 297 drives (98%) from where the researchers dropped them.
- Someone opened files on 135 drives (45%). This number is a lower bound on how many drives people plugged in.
- Someone opened the first file less than six minutes after a drop. The median time to connection was 6.9 hours.
- No drive appearance raised success. People plugged in drives with a return-address label less often (29% versus 45% for unlabeled ones). This result fits people trying to find the owner.
- Of survey respondents, 68% said they connected the drive to find the owner, and 18% out of curiosity.

**Animation: Tischer et al.: what happened to 297 dropped USB drives**
1. 297 drives dropped in campus locations such as hallways, parking lots and classrooms.
2. 290 (98%) were picked up. People do not leave a lost item lying around.
3. On 135 drives (45%) someone opened a file, which means they plugged it into a computer. A real attacker's drive would not need a file to be opened: some devices act as keyboards the moment they are connected.

Two points from the study change how defenders think. First, most people acted from **altruism**: they tried to return a lost item. So "do not be curious" is the wrong training message. The message "hand found devices to IT or security" gives the helpful instinct a safe outlet.

Second, the people who plugged drives in were "not technically incompetent" but "typical community members", in the paper's words. So the control has to be technical.

**Technical controls.** NIST SP 800-53 MP-7 lets organisations restrict or prohibit removable media. MP-7 also requires prohibiting "portable storage devices in organizational systems when such devices have no identifiable owner". Device control software can allow only approved device types and models.

Some network ports sit in meeting rooms and lobbies. For those ports, **IEEE 802.1X** (an IEEE standard for port-based network access control) makes a device authenticate before the switch port lets it on the network. NIST IA-3 asks for device identification and authentication of this kind.

```
# Device-connection events exported from endpoint management (simplified).
ALLOWED = {("1050", "0407"): "issued security key"}   # (vendor, product) IDs
events = [
    {"host": "fin-07", "user": "pat", "vendor": "1050", "product": "0407",
     "kind": "HID"},
    {"host": "fin-07", "user": "pat", "vendor": "0781", "product": "5583",
     "kind": "storage"},
    {"host": "lab-02", "user": "(locked)", "vendor": "05ac", "product": "024f",
     "kind": "HID"},
]
for e in events:
    name = ALLOWED.get((e["vendor"], e["product"]))
    if name:
        print(f"{e['host']}: ok, {name}")
    elif e["kind"] == "storage":
        print(f"{e['host']}: block unowned storage, ask {e['user']} where it came from")
    else:
        print(f"{e['host']}: ALERT new keyboard-class device while screen is "
              f"{'locked' if e['user'] == '(locked)' else 'in use'}")

# Output:
# fin-07: ok, issued security key
# fin-07: block unowned storage, ask pat where it came from
# lab-02: ALERT new keyboard-class device while screen is locked
```
*Checking device-connection events against an allowlist. HID means human interface device, the class that keyboards and mice use. A keystroke-injection device announces itself as an HID.*

**Unattended screens and papers.** An unlocked laptop in a meeting room is the fastest physical attack of all. NIST AC-11 asks for a **device lock** after a set period of inactivity, or one the user starts before leaving. The device lock stays on "until the user reestablishes access" with normal authentication.

Pair the device lock with a clear desk habit for papers and whiteboards. Add screen privacy filters against **shoulder surfing** (reading a screen or keypad over someone's shoulder). Also use locked shred bins. If someone throws out papers and drives intact, others can recover them from the rubbish (**dumpster diving**).

**Defender view.**

- **Prevention:** block unowned storage, allowlist the devices you issue to staff, and authenticate devices on wired ports. Lock screens quickly, and give people a place to hand in found devices.
- **Detection:** alert on new keyboard-class devices, especially while a screen is locked or no one has badged into the room. Also alert on unknown devices that appear on switch ports.
- **Response:** isolate the host, collect the device as evidence, and check badge logs and CCTV for who was in the area.

> **warn:** Misconception: "it's only dangerous if someone opens a file on the drive". Devices that present themselves as a keyboard can type commands as soon as someone connects them. A network implant needs no user action at all. Controls must act at connection time.

**Quiz:** The USB study found most people plugged in drives to find the owner. Which awareness message follows from that finding?
A. Give found devices to IT or security; they will return them safely
B. Never pick up anything you find
C. Only plug found drives into personal computers
D. Open only the files that look like documents

*Answer:* A. Give found devices to IT or security; they will return them safely. The motivation was helpfulness, so the message should redirect that helpfulness to a safe channel. A found drive in a personal machine still puts the person at risk, and also anything that machine touches.

**Quiz:** A keyboard-class USB device appears on a finance PC at 02:00. The screen is locked, and no one badged into the floor. What should the SOC conclude first?
A. The user bought a new keyboard
B. Device control is working
C. Nothing, as the screen is locked
D. A possible physical intrusion with a hardware addition; isolate the host and check badge logs and CCTV

*Answer:* D. A possible physical intrusion with a hardware addition; isolate the host and check badge logs and CCTV. Together, the time, the locked screen and the missing badge entry point to someone physically present who should not be there. A locked screen does not stop someone from plugging in a device. It also does not stop a network implant from working.

## Lesson 14: Testing the people layer: rules of engagement, ethics and metrics

You cannot know whether your help desk procedure, door culture or reporting habits work until someone tries them. Authorised tests do that: simulated phishing, test calls to the help desk, and physical entry attempts by a contracted team. The course "Adversary emulation, red teaming and purple teaming" covers rules of engagement for red teams in general. Rules of engagement (ROE) are the written rules of what a test may and may not do.

Testing people adds risks of its own. The targets are human beings who did not volunteer. And physical tests happen in places where police may respond.

The test's purpose sets its design. You are testing **processes and controls**: does the procedure stop an impostor, and does anyone report? You are not trying to trap individuals.

**What a people-layer ROE adds:**

- **Authorisation from whoever controls each asset.** Landlords and public buildings may need separate permission. Agree dates and hours in writing, including after-hours entry. Testers carry a letter with contacts who answer at any hour.
- **Law enforcement.** Decide in advance who tells which police. Decide what testers do if police arrive (stop, identify, show the letter, wait).
- **Trusted agents and deconfliction.** Only a few named people know. Staff and the SOC report test calls and strangers through normal channels. A trusted agent answers "ours or not".
- **Off limits.** The Red Team Guide is a reference site by Joe Vest and James Tubberville. Its ROE template bars areas "due to potential loss of life, limb, or eyesight".
- **No attribution.** Report "in a way that does not attribute information or particular activity to an individual".
- **Welfare and legal review.** HR and legal approve lures. No lure may exploit real distress (health, pay, bereavement).
- **Stop conditions** and a named person who can halt the test.

**Case: Coalfire in Iowa, 2019 to 2026.** The Iowa Judicial Branch hired Gary DeMercurio and Justin Wynn of Coalfire Labs for a red team test. Per Ars Technica, the rules of the test permitted "physical attacks" on judicial buildings. Just after midnight on 11 September 2019, an alarm sounded while the two testers were inside the Dallas County Courthouse. Deputies saw their letter and phoned officials named on it (accounts differ on how those calls went).

Then the county sheriff arrived and said the courthouse was under the sheriff's jurisdiction. The sheriff had them arrested for felony burglary.

Prosecutors later dropped all charges. In January 2026, Dallas County agreed to pay the two testers USD 600,000 to settle their lawsuit ([lawyer's statement](https://thecivilrightslawyer.com/wp-content/uploads/2026/02/Marty-Diaz-Settlement-Statement-on-DW.pdf)).

[KrebsOnSecurity](https://krebsonsecurity.com/2020/01/iowa-prosecutors-drop-charges-against-men-hired-to-test-their-security/) reported the ROE gaps: who owned the building, who told the police (no one did), and hours (officials did not expect after-hours testing).

**Case: a lure that hurt (GoDaddy, December 2020).** GoDaddy, a large domain registrar, [sent](https://www.cbsnews.com/news/godaddy-apologizes-insensitive-phishing-email-bonuses-employees/) employees an email during the pandemic. The email promised a USD 650 holiday bonus and asked for personal details. About 500 employees clicked, and the company then told them "you failed our recent phishing test". After criticism, the company apologised, saying employees "felt it was insensitive".

The lure was realistic. But the test spent trust that the security team needs for reporting. That trust is the asset a people-layer test should strengthen.

**What to measure.** Do not measure "who clicked". Better measures describe the organisation:

- the **report rate** (share of recipients who reported)
- **time to first report** (how fast the SOC could start acting)
- clicks that happened before the first report
- how many clickers then reported
- the share of test calls where help-desk agents completed the verification procedure
- the share of physical attempts that someone challenged or reported

```
from statistics import median

# One authorised simulation: minutes after send when each person acted.
# None means they did not do that thing. Names are never reported.
results = [
    {"clicked": 3,    "reported": None},
    {"clicked": None, "reported": 2},
    {"clicked": None, "reported": 4},
    {"clicked": 12,   "reported": 14},   # clicked, then reported it
    {"clicked": None, "reported": None},
    {"clicked": None, "reported": 9},
    {"clicked": 40,   "reported": None},
    {"clicked": None, "reported": None},
    {"clicked": None, "reported": 31},
    {"clicked": None, "reported": None},
]
n = len(results)
clicks = [r["clicked"] for r in results if r["clicked"] is not None]
reports = [r["reported"] for r in results if r["reported"] is not None]
print(f"click rate        {len(clicks)/n:.0%}")
print(f"report rate       {len(reports)/n:.0%}")
print(f"first report      {min(reports)} min after send")
print(f"median report     {median(reports)} min")
print(f"clicks before the first report: "
      f"{sum(c < min(reports) for c in clicks)}")
print(f"clickers who then reported: "
      f"{sum(r['clicked'] is not None and r['reported'] is not None for r in results)}")

# Output:
# click rate        30%
# report rate       50%
# first report      2 min after send
# median report     9 min
# clicks before the first report: 0
# clickers who then reported: 1
```
*Organisation-level metrics from one authorised simulation of ten people. The script stores no names. The useful numbers are about reporting speed, not blame.*

**Animation: Reading the simulation: clicks matter less than reports**
1. Three of ten clicked. A click-rate dashboard stops here and blames three people.
2. Five of ten reported, the first two minutes after sending, before any click. A SOC acting on that report could pull the message from every inbox.
3. One person clicked and then reported. That behaviour is the most valuable in a real attack (it starts the response) and must be thanked, never punished.
4. Three did nothing either way. Making reporting one click and visibly useful is how this bar shrinks.

CISA's own red team advisory [AA23-059A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-059a) shows why report rates belong in results. CISA's assessment of a critical infrastructure organisation included 13 deliberate events. After simulated ransomware, one response that CISA recorded was "Four users reported event to defensive staff". People were one of the few sensors that fired.

> **key:** Test processes, not people. Authorise every site with whoever controls it, and plan for police. Review lures for harm, and report without names. Measure reporting speed and procedure compliance, not click counts.

**Quiz:** Before a physical test of a regional office, which ROE check would most directly have prevented the Iowa arrests?
A. Confirm that the client controls the building and that any other authority with jurisdiction has agreed or been informed
B. Use quieter tools
C. Test only during business hours
D. Wear company uniforms

*Answer:* A. Confirm that the client controls the building and that any other authority with jurisdiction has agreed or been informed. The conflict was about who controlled the courthouse and who knew about the test. Hours and attire matter, but authorisation from every party with control is the foundation.

**Quiz:** A phishing simulation's click rate falls from 12% to 6%. Its report rate falls from 40% to 15%. Which reading is best?
A. The programme is working, since fewer people click
B. Reporting has collapsed, which removes the early warning the SOC depends on; investigate why
C. Click rate is the only metric that matters
D. The lure was too easy

*Answer:* B. Reporting has collapsed, which removes the early warning the SOC depends on; investigate why. Fewer clicks with far fewer reports can mean that people ignore or delete suspicious mail out of fear or fatigue. The report is what lets responders contain a real campaign.

**Quiz:** Which pretext should an HR and legal review reject for a staff phishing test?
A. A fake shared-document notification from a colleague
B. A fake delivery notice
C. A fake invitation to an internal training session
D. A fake announcement of a holiday bonus during a period of financial hardship

*Answer:* D. A fake announcement of a holiday bonus during a period of financial hardship. Lures that exploit real hopes or distress spend trust that the security team needs, as GoDaddy's 2020 apology shows. The other lures are realistic without a promise of money or benefits that people need.

## Lesson 15: A reporting culture, and what to do when someone is fooled

Every lesson so far ended in the same place: a person who notices something and says so. Examples are the employee who reported the Tesla bribe, the users who reported simulated ransomware, and the help-desk agent who flags a strange caller. Reporting is the detection system of the people layer. Whether reporting works depends on **culture**. The UK NCSC (National Cyber Security Centre) defines culture as "the collective understanding of what is normal and valued in the workplace with respect to cyber security".

NCSC published its cyber security culture principles in June 2025. Principle 2 puts it directly: people "need to feel safe from negative repercussions before they will speak up". NCSC borrows the term **psychological safety** from Amy Edmondson, a professor who studies teams. The term means the "belief that one will not be punished or humiliated for speaking up with ideas, questions, concerns or mistakes". Without psychological safety, people cover up mistakes.

What good looks like, in NCSC's words:

- "quick, easy and accessible routes for people to ask questions or report security issues"
- incidents "investigated with a view to learn and improve, not to blame"
- "no punishment for innocent mistakes"
- following up "with reporters to thank them and provide feedback on any action taken"

[NIST SP 800-50 Rev. 1](https://csrc.nist.gov/pubs/sp/800/50/r1/final) (September 2024) covers how to build a cybersecurity and privacy learning programme. It takes the same view: the programme "should encourage behavior change" and lead to "a privacy and security culture". SP 800-50 Rev. 1 includes metrics and evaluation, so the organisation can measure and improve the programme. NIST 800-53's awareness control AT-2(3) specifically asks for training on "recognizing and reporting" social engineering.

**Animation: The reporting loop: each report makes the next one more likely**
1. Someone notices: an odd call, a door held for a stranger, a code they should not have read out. This is the moment culture decides what happens next.
2. Reporting has to be faster than ignoring: one button, one number, one chat channel that is always staffed.
3. The SOC acts: blocks, resets, warns the help desk and the other people the attacker is calling.
4. The reporter hears back and is thanked, including when they made the mistake themselves. This closes the loop.
5. Thanked people report again, and colleagues see that reporting is normal. Punish instead, and the loop breaks at the first step: people stay quiet.

**When someone is fooled: a response outline.** Suppose an employee calls the SOC: "A caller said they were IT and I read them the code from my phone." Speed decides the outcome.

1. **Thank them and get facts.** Ask for the time of the call, the number shown and the name used. Find out exactly what they gave or did (a code, a password, a tool installed).
2. **Contain the account.** Revoke all sessions. Re-secure the factors through a strong path (in person or with a remaining passkey). Check for factors, inbox rules or devices the attacker added.
3. **Scope.** Search identity logs for sign-ins after the call. Look for the same caller pattern against other staff and the help desk.
4. **Warn.** Tell the help desk and the teams likely to get the next calls. Campaigns move down lists of targets.
5. **Fix the process gap.** Was there a rule the person could have used? If not, write one.

For physical events (a tailgater, an unknown person in a restricted area), take these steps:

- Preserve CCTV and badge logs before the system overwrites them.
- Check for devices left behind.
- Review which network ports and screens were in reach.

**Animation: Containing a reported vishing success (illustrative minutes)**
1. Minute 0: the employee reports. Minutes 1 to 6: the analyst revokes sessions and removes any factor added in the last hour.
2. In parallel the SOC searches sign-in logs for the attacker's session and the help desk is warned about callers using the same story.
3. Minute 15: a second employee reports the same caller. The early warning paid off: nothing was given this time.
4. Afterwards: both reporters are thanked and told the outcome, and the process gap (codes read aloud to callers) becomes a written rule.

> **key:** You defend the people layer in three ways:
> 
> - by design: processes that do not depend on spotting lies
> - by technology that makes mistakes harmless
> - by a culture where reporting is fast, safe and thanked
> 
> Blame breaks all three.

**Practise legally.** Work only on systems and people that you have permission to test.

- Run a tabletop exercise (a discussion-based walk-through of a scenario) on a help-desk impersonation or a tailgating incident. Use CISA's free [Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages).
- Read your own organisation's password-reset and MFA-reset procedure. Rate each proof it accepts as knowable, out-of-band or strong, as in lesson 8.
- Investigate phishing and incident cases on [Blue Team Labs Online](https://blueteamlabs.online/), which has free defensive challenges.
- Read CISA's [AA23-320A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a) from start to end. List which of its mitigations your organisation already has.

**Quiz:** An employee admits that two hours ago, they approved an MFA prompt they did not start. What should the first response be?
A. Schedule them for mandatory retraining before anything else
B. Wait to see whether anything bad happens
C. Reset only their password
D. Thank them, revoke their sessions, re-secure their factors and check what the session did

*Answer:* D. Thank them, revoke their sessions, re-secure their factors and check what the session did. The stolen session, not the password, gives the attacker access. So the SOC must revoke sessions and check factors. Thanking the employee keeps reporting alive, while retraining first signals blame.

**Quiz:** According to NCSC's Principle 2, why must people feel safe from negative repercussions?
A. So that the security team can skip investigations
B. Because otherwise they hide mistakes and stop reporting, removing the early warning
C. Because the law requires it
D. So that phishing tests can be harder

*Answer:* B. Because otherwise they hide mistakes and stop reporting, removing the early warning. NCSC says that without psychological safety, people fall into self-preserving behaviour such as covering up mistakes. That behaviour is the opposite of what detection needs.

**Quiz:** Someone spots a tailgater in a restricted area. What should the team preserve first?
A. The visitor sign-in sheet only
B. Nothing, as the person has left
C. CCTV footage and badge logs, before they are overwritten
D. The door hardware

*Answer:* C. CCTV footage and badge logs, before they are overwritten. Systems often overwrite recordings and logs after a set period. The recordings and logs show who entered, when, and where they went, including near network ports and unlocked screens.

## Sources

- [CISA and FBI: Scattered Spider, advisory AA23-320A (updated July 2025)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [Mandiant: Defending Against UNC3944, hardening guidance (2025)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/)
- [Okta Security: Cross-Tenant Impersonation, Prevention and Detection (Aug 2023)](https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection)
- [Ars Technica / Financial Times: A phone call to helpdesk was likely all it took to hack MGM](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/)
- [The Register: Clorox lawsuit against Cognizant (July 2025)](https://www.theregister.com/2025/07/23/lawsuit_clorox_vs_cognizant/)
- [CNN: Arup confirmed as victim of deepfake video-call fraud (May 2024)](https://www.cnn.com/2024/05/16/tech/arup-deepfake-scam-loss-hong-kong-intl-hnk)
- [FBI IC3 PSA: senior US officials impersonated with AI voice messages (May 2025)](https://www.ic3.gov/PSA/2025/PSA250515)
- [Whitten and Tygar: Why Johnny Can't Encrypt (USENIX Security 1999)](https://www.usenix.org/events/sec99/full_papers/whitten/whitten_html/index.html)
- [Akhawe and Felt: Alice in Warningland (USENIX Security 2013)](https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/akhawe)
- [Felt et al.: Improving SSL Warnings, Comprehension and Adherence (CHI 2015)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43265.pdf)
- [Adams and Sasse: Users Are Not the Enemy (CACM 1999)](https://tlseminar.github.io/docs/usersnotenemy.pdf)
- [Herley: So Long, and No Thanks for the Externalities (NSPW 2009)](https://www.andrew.cmu.edu//course/18-330/2022s/reading/CormacSoLongAndNoThanks.pdf)
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls (PE, AT, AC-11, MP-7)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
- [NIST SP 800-116 Rev. 1: PIV Credentials in Facility Access](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-116r1.pdf)
- [Crowe and Zahm: Crime Prevention Through Environmental Design (1994)](https://popcenter.asu.edu/sites/default/files/Responses/closing_streets/PDFs/Crowe_Zahm_1994.pdf)
- [Blaze: Master-Keyed Lock Vulnerability, advisory and defences (2003)](https://www.mattblaze.org/masterkey.html)
- [Garcia et al.: Dismantling MIFARE Classic (ESORICS 2008)](https://link.springer.com/10.1007/978-3-540-88313-5_7)
- [Tischer et al.: Users Really Do Plug in USB Drives They Find (IEEE S&P 2016)](https://zakird.com/papers/usb.pdf)
- [Cyber Safety Review Board: Review of Lapsus$ and related threat groups (2023)](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [FCC: Protecting Consumers from SIM-Swap and Port-Out Fraud (Federal Register, Dec 2023)](https://www.govinfo.gov/content/pkg/FR-2023-12-08/html/2023-26338.htm)
- [Ars Technica: County pays USD 600,000 to pentesters it arrested (Jan 2026)](https://arstechnica.com/security/2026/01/county-pays-600000-to-pentesters-it-arrested-for-assessing-courthouse-security/)
- [NCSC: Cyber security culture principles, Principle 2 (2025)](https://www.ncsc.gov.uk/collection/cyber-security-culture-principles/principle-2)
- [MITRE ATT&CK: Social Engineering, Impersonation (T1684.001)](https://attack.mitre.org/techniques/T1684/001/)
