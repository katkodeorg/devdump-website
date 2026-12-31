# Security from zero: assets, threats, vulnerabilities and exploits

The words every security course uses: the CIA triad, risk, CVE, CVSS, KEV, the attack lifecycle and defence in depth. Real cases teach them: the Morris worm, WannaCry, Equifax and Colonial Pipeline.

Security · Foundation · 12 lessons · about 140 minutes · https://devdump.katkode.com/courses/security-basics

Why it matters: Starts at zero: the vocabulary every other security course uses (CIA triad, vulnerability vs exploit, CVE, CVSS, attacker types) and the legal line.

## What you will learn

- Explain confidentiality, integrity and availability, and classify an incident by the property it broke
- Tell apart asset, threat, vulnerability, exploit, payload and risk in a real incident
- Read a CVE record and compute a CVSS v3.1 base score from its vector string
- Rank patches with CVSS, CISA's KEV catalog and EPSS together with exposure
- Map an intrusion onto the kill chain and MITRE ATT&CK tactics and techniques
- Explain why defence in depth fails when layers share a weakness
- Describe the main security job families and what each one does
- State the legal line (CFAA, Computer Misuse Act) and explain how coordinated disclosure works

## Lesson 1: What security protects: assets and the CIA triad

Security starts with a plain question: **what are we trying to keep safe, and from what?** We call the things worth protecting **assets**. NIST (the National Institute of Standards and Technology) publishes the US government's glossary. That glossary defines an asset as anything that provides a service or capability. Its examples are people, physical things and information.

Take a tiny example that we will reuse: a small clinic. Its assets are the patient records database, the booking website patients use, the laptops staff use, and the staff themselves. A laptop is cheap to replace. The records on it are not.

What does "safe" mean for those records? Security people answer with three properties, called the **CIA triad**. Triad means a group of three. CIA is only the initials and has nothing to do with the intelligence agency. The definitions below come from FIPS 200, a US federal security standard (FIPS: Federal Information Processing Standard).

- **Confidentiality**: only authorised people can read the information. A stranger who copies patient records breaks it.
- **Integrity**: nobody changes or destroys the information improperly. Someone who edits a dose from 5 mg to 50 mg breaks it.
- **Availability**: authorised people can get timely, reliable access. If a receptionist cannot open the appointment list, the clinic has lost availability.

Every attack you will study in later courses harms at least one of these three properties.

**Animation: One clinic, three ways to be harmed**
1. The assets: records, the two apps that reach them, and the people who use them. Normal use: staff and patients reach the records only through the apps.
2. Confidentiality lost: an attacker copies the records. Nothing is changed or broken, so nobody inside may notice.
3. Integrity lost: the attacker edits one value. The record still opens and looks normal, which can make this the most dangerous of the three for a clinic.
4. Availability lost: ransomware (malicious software that scrambles data until a ransom is paid) locks the records. Nothing leaks, yet nobody can be treated. WannaCry did this to England's National Health Service (NHS) in 2017 (lesson 7).

Two more properties matter once data travels between people:

- **Authenticity**: the data came from the sender it claims to come from (NIST SP 800-38B; SP means Special Publication). An email that says it is from the clinic's bank should truly be from the bank.
- **Non-repudiation**: a third party can verify who created a piece of data, so the creator cannot later deny it. (To *repudiate* is to deny that something is yours.) NIST's signature standard FIPS 186-5 provides non-repudiation with digital signatures. The signer makes each signature with a private key that only the signer holds.

FIPS 200 counts both properties as part of integrity. That is why you will still see the short "CIA" name everywhere.

**Predict:** Ransomware encrypts a hospital's records. Investigators find no sign that anyone copied a record out. Which CIA property did the hospital lose?

*Answer:* **Availability.** Confidentiality held, because no outsider read anything. Strictly, encryption of the files is also an improper change, so integrity takes a hit too. For that reason, NIST files its ransomware guidance under data integrity (SP 1800-26). But the harm that stopped the hospital was lost access: the attack made the data unusable.

The UK National Audit Office found exactly this pattern in WannaCry's attack on the NHS. The NHS cancelled thousands of appointments. At the same time, NHS Digital said it believed no patient data was compromised or stolen.

Modern ransomware groups often copy data *before* they encrypt it (lesson 4). That adds a confidentiality loss on top.

How do you *check* integrity? A common tool is a **hash function**: a calculation that turns any input into a short fixed-size fingerprint. SHA-256 (Secure Hash Algorithm, 256-bit output) is the one you will meet most. If you change a single character of the input, the fingerprint changes completely. Software download pages publish such fingerprints. You can then confirm that the file you received is the file they released.

The program below checks a payment message in the same way. You do not need to know Python (a popular programming language) to follow it. Step through the figure and read the captions.

**Animation: Checking integrity with a hash**
1. The sender hashed the original message, Pay Ana USD 100, and published the fingerprint somewhere an attacker cannot edit.
2. Somewhere on the way, one character changed: 100 became 900.
3. Hashing what arrived gives a completely different fingerprint. One changed digit flips the whole output, not just one character of it.
4. The comparison fails, so the change is caught.
5. The receiver rejects the message. The hash cannot say what the original was, only that this is not it.

> **warn:** A hash only proves integrity if the expected fingerprint reached you over a channel the attacker cannot touch. If an attacker can change both the message and the published hash, the check passes. The fix for that problem is authenticity: a digital signature (or a keyed hash) that only the real sender can produce. The cryptography course covers these tools.

> **key:** Before you ask "is this secure?", ask "which asset, and which property: confidentiality, integrity or availability?" Different properties need different defences:
> 
> - Encryption (scrambling data so only holders of a secret key can read it) mostly protects confidentiality.
> - Hashes and signatures protect integrity and authenticity.
> - Backups and redundancy protect availability.

**Quiz:** An intruder changes a web shop's product prices, so a laptop sells for USD 1. Customers can still browse and buy, and nobody read customer data. Which property did the intruder violate?
A. Integrity
B. Confidentiality
C. Availability
D. Non-repudiation

*Answer:* A. Integrity. The intruder modified the data improperly, which is an integrity failure. Nobody read anything secret, so confidentiality held. The shop stayed up, so availability held. Non-repudiation is about proof of who created data, and that is not the issue here.

**Quiz:** Why does a download page's published SHA-256 value not protect you if an attacker controls the whole download page?
A. SHA-256 is too short to detect changes
B. Hashes only protect availability
C. The attacker can replace both the file and the published hash, so they still match
D. Anyone can reverse SHA-256 to recover the file

*Answer:* C. The attacker can replace both the file and the published hash, so they still match. A hash detects any change to the input, but it has no secret in it: anyone can compute it. If the same attacker supplies both the file and the expected value, the two will match. That is why signed releases exist: only the real publisher can produce the signature.

## Lesson 2: Threat, vulnerability, exploit, payload and risk

Six words carry most security conversations, and beginners mix them up. Start with a house.

- The **asset** is what is inside: the laptop on the table.
- A **vulnerability** is a weakness: the back window that does not lock.
- A **threat** is something that could use that weakness to cause harm. Examples are a burglar who tries houses along the street, or a storm that blows the window open.
- An **exploit** is the act or tool that takes advantage of the weakness: the climb through that window.
- The **payload** is what the intruder does once inside: the theft of the laptop.
- **Risk** is how worried you should be: how likely the break-in is, times how bad it would be.

The formal definitions say the same thing for computers. FIPS 200 defines a **vulnerability** as a weakness that a threat source could exploit or trigger. The weakness can be in a system, its procedures, internal controls or implementation. It defines a **threat** as any circumstance or event that could harm an organisation through unauthorised access, destruction, disclosure, modification or denial of service. The **threat source** is who or what is behind the threat.

To **exploit** a vulnerability is to use it on purpose. CISA (the US Cybersecurity and Infrastructure Security Agency) describes exploitation as the use of malicious code to take advantage of a vulnerability. CISA calls code written to show that a bug can be exploited a **proof of concept** (PoC).

Lockheed Martin, a US defence contractor, wrote an intrusion study (lesson 9). That study calls the package an attacker delivers a **payload**: the exploit plus the program that runs afterwards. In networking, *payload* means the useful content that a packet (one chunk of data sent over a network) carries. In attacks, the payload is the part that does the attacker's work.

Now a real case from the library. **Mirai** was malware (malicious software) that took over internet-connected cameras, video recorders and routers in 2016. The name is Japanese for "the future", as its analysts at USENIX Security 2017 note. That study describes how each infected device worked:

1. It scanned random internet addresses on the Telnet ports 23 and 2323. A port is a numbered door that a program listens on. Telnet is an old unencrypted remote-login protocol.
2. It tried 10 username and password pairs, drawn from a built-in list of 62 factory defaults.
3. It reported every success to a server.
4. The server then installed Mirai on the new victim.

Mirai built a botnet: a network of hijacked "robot" machines under one controller. The botnet peaked at about 600,000 infections. It launched record-sized **DDoS** attacks (distributed denial of service: floods of traffic from many machines at once). The targets included the Krebs on Security website, the hosting company OVH, and Dyn. Dyn is a provider of DNS (the Domain Name System, which turns names like example.com into addresses).

**Animation: From threat to impact: the Mirai chain**
1. The general chain: someone (threat source) uses an exploit against a weakness (vulnerability) in something you value (asset); the payload then causes harm (impact). Risk summarises how likely and how bad.
2. Mirai filled in every box. The weakness was not a coding bug at all: it was a shared factory password that owners never changed.
3. Defenders break the chain at the vulnerability: no shared default password and no open Telnet port. The same operators and the same exploit then get nothing.
4. Risk is the summary a manager needs: how likely is this chain to run, and how bad is the impact if it does? The next figure shows how NIST turns those two answers into one level.

Here is the Mirai-style weakness in code, with its fix. The vulnerable version is short and works perfectly, which is why it shipped. The flaw is that the secret is the same on every device and printed in the manual. So the secret is not a secret.

```
# VULNERABLE: every device of this model ships with the same login
DEFAULT_USER, DEFAULT_PASS = "admin", "admin"

def login(user, password):
    return user == DEFAULT_USER and password == DEFAULT_PASS
```
*Vulnerable: one shared factory login. If you know the model number, you can log in.*

```
# FIXED: no shared default; the owner must set a password on first boot
import hashlib, hmac, os

def set_password(password):
    if len(password) < 12:
        raise ValueError("choose at least 12 characters")
    salt = os.urandom(16)                     # random, different per device
    key = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return salt, key                          # store these, never the password

def check_password(password, salt, key):
    attempt = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return hmac.compare_digest(attempt, key)  # compare without timing leaks
```
*Fixed: each device gets its own password. The device stores the password only as a slow salted hash (scrypt) and compares it in constant time.*

Why does the fix work? An attacker no longer has any value to try on every device of the model. The password is chosen per device, so a list of 62 defaults finds nothing.

The device stores only a salted scrypt hash. The salt is a random value mixed in so that equal passwords hash differently. Scrypt is a hash made deliberately slow, so guesses are expensive. As a result, a stolen settings file does not reveal the password. Also, `hmac.compare_digest` compares the values in a way that does not leak timing hints. The authentication course explains salts and slow hashes in depth.

The **defender view**: a Mirai-style attack appears as many failed logins on ports 23 and 2323 in device or firewall logs. A firewall is a filter that allows or blocks network traffic by rule. The fix has two parts:

- Disable Telnet.
- Force a password change at setup.

**Risk** puts likelihood and impact together. NIST's guide to risk assessments, SP 800-30, defines risk as a function of two things. The first is how likely a threat event is to happen and harm you. The second is how bad that harm would be. The guide gives a lookup table instead of a formula. Teams can rate both factors on a five-point scale and read off a risk level.

**Animation: NIST SP 800-30 risk levels (Table I-2)**
1. Rows are likelihood, columns are impact. Cell values are the risk level: 0 very low, 1 low, 2 moderate, 3 high, 4 very high (copied from the table).
2. An internet-facing camera with a default password, while botnets scan for it all day: very high likelihood. The impact to its owner is moderate, so the risk is moderate (2).
3. A flaw in a hospital system, low likelihood but very high impact: still moderate (2). Rare but severe events are not automatically low risk.
4. Likelihood matters as much as impact: at high impact, very high likelihood gives high (3) but moderate likelihood only moderate (2). NIST says organisations may tailor the table.

> **warn:** A vulnerability is not a risk by itself. A severe bug may carry very little risk if it is in software you do not run, or on a machine with no network connection. A boring weakness can carry a lot of risk if it is on an internet-facing system that attackers already scan for. Lesson 6 turns this idea into a patching order.

> **key:** - Vulnerability = the weakness.
> - Threat = who or what could use the weakness.
> - Exploit = the act or code that uses the weakness.
> - Payload = what runs afterwards.
> - Risk = likelihood times impact.
> 
> You remove risk in three ways: fix vulnerabilities, reduce exposure, or reduce impact. Backups and segmentation reduce impact. Segmentation means you split a network into zones that cannot freely reach each other.

**Quiz:** A researcher publishes code that shows a router bug can be triggered. Nobody has used the code against anyone. Which word fits that code best?
A. A threat source
B. A payload already in the wild
C. A risk
D. A proof-of-concept exploit

*Answer:* D. A proof-of-concept exploit. Code that shows a vulnerability can be exploited is a proof of concept (PoC). A PoC is not yet active exploitation: CISA says PoC code and security research do not count as exploitation in the wild. The threat source is a person or group. Risk is an assessment, not code.

**Quiz:** Use the NIST table. Which change lowers the risk of the internet-facing camera the most?
A. Make the camera's case tamper-proof
B. Remove the default password and turn Telnet off
C. Write a policy that says cameras must be secure
D. Move the camera to a different room

*Answer:* B. Remove the default password and turn Telnet off. Botnets scan for this vulnerability. When you remove it, the likelihood drops from very high to low, and the cell moves from moderate to low. The other options do not touch the path that the attack uses.

## Lesson 3: Attack surface, and the Morris worm's four doors

Every way an attacker can interact with a system is a possible way in. NIST SP 800-53 calls the set of those points the **attack surface**. These are the points on a system's boundary where an attacker can try to enter, cause an effect, or extract data.

Tiny example: your laptop. Its attack surface includes every program that listens on the network, every file or link you open, and every USB port. It also includes you, the person who types the password. An attack on that person is **social engineering**: a trick that makes someone give access. One example is **phishing**, a message that pretends to come from someone trusted to get a click, a password or a payment.

A service you never use but left running is still a door. A smaller attack surface means fewer doors to guard.

Defenders start with a list of their own doors. On Linux, the `ss` tool (socket statistics) shows which programs wait for network connections over TCP. TCP (Transmission Control Protocol) is the standard way programs open connections on the internet.

- `0.0.0.0` means "listening on every network interface". Anyone who can reach the machine can knock.
- `127.0.0.1` is the loopback address. Only programs on the same machine can connect.

```
$ ss -tlnp        # t: TCP, l: listening, n: numeric, p: owning process
State   Recv-Q Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0      128           0.0.0.0:22         0.0.0.0:*      users:(("sshd",pid=812,fd=3))
LISTEN  0      511           0.0.0.0:80         0.0.0.0:*      users:(("nginx",pid=930,fd=6))
LISTEN  0      244         127.0.0.1:5432       0.0.0.0:*      users:(("postgres",pid=701,fd=5))
```
*Illustrative output on your own server. SSH (Secure Shell, encrypted remote login, port 22) and the web server (80) accept connections from the network. The PostgreSQL database (5432) accepts them only from this machine.*

Each line is a decision. If nobody uses SSH from outside, close it or restrict it to an administrators' network. If the database must stay local, keep it bound to 127.0.0.1. Work that shrinks the attack surface is often the cheapest security work there is, because a closed door needs no patching.

Now a case that made the idea famous. On 2 November 1988, a program spread across the young internet. It infected hundreds or thousands of computers and made many of them unusable. That account comes from Donn Seeley, a University of Utah computer scientist, in the analysis below.

A US federal appeals court later summarised the case. Robert Tappan Morris was then a first-year computer science PhD student at Cornell University. Morris wrote a **worm** and released it from a computer at MIT (the Massachusetts Institute of Technology) to hide where it came from. RFC 1135 defines a worm as a program that runs on its own and copies a complete working version of itself to other machines. A virus is different: it needs a host program to run. (An RFC, Request for Comments, is an internet community document.)

**Animation: The four doors the Morris worm used**
1. The court listed four ways in. Each is a different kind of attack surface: two network services with bugs, a trust feature, and people's password choices.
2. Door 1: sendmail, the program that delivered email, had a non-standard debug command (RFC 1135). The worm used it to send itself to the remote machine and start running there.
3. Door 2: fingerd answered questions about users. It read requests with gets() into a 512-byte buffer without checking length; the worm sent a longer one (next figure).
4. Door 3: trusted-hosts files let a user on one machine log in to another without a password. Once on one machine, the worm followed that trust to its neighbours.
5. Door 4: password guessing. RFC 1135 says it tried no password, the user name (also doubled), the nickname, the last name (also reversed), a built-in list of 432 words, and the system dictionary.
6. Then it copied itself onward. To resist fake 'already infected' answers, it reinfected anyway one time in seven; that ratio made machines run many copies and grind to a halt.

Door 2 is the first famous **buffer overflow**. In a buffer overflow, a program writes more data into a fixed-size area of memory (a buffer) than the buffer can hold. The extra bytes overwrite whatever sits next to the buffer.

Donn Seeley's analysis, *A Tour of the Worm*, explains the details. The fingerd program read the request with the C library function `gets()`, which does not check the 512-byte buffer's size. The worm sent a 536-byte request. That request overwrote the saved address that the program would jump back to when the function finished. So the program jumped into the worm's own code.

The memory safety course shows this attack byte by byte. Here is the shape of it.

**Animation: A fixed buffer and the value stored after it (simplified)**
1. Simplified: six cells stand for fingerd's 512-byte buffer, and RET for the saved return address that tells the program where to continue when the function ends.
2. A normal request (a user name) fits. NUL is the zero byte C puts after text to mark where it ends. The rest of the buffer is unused and RET is untouched.
3. gets() keeps copying until it sees a newline. A longer request fills the buffer and spills into RET, so the attacker now decides where the program goes next.
4. fgets() is told the buffer size. It stops one cell early, adds the terminator, and RET survives. Extra input is simply left unread.

```
/* VULNERABLE: the pattern in the 1988 fingerd */
char line[512];
gets(line);            /* reads until newline, however long the input is */

/* FIXED */
char line[512];
if (fgets(line, sizeof line, stdin) == NULL)   /* stops after 511 chars + NUL */
    return 1;
```
*The bug and the fix in C. gets() cannot know the buffer size; fgets() receives it as an argument. The C standard later deprecated gets() and then removed it in C11.*

RFC 1135 lists the **defender response** in 1988:

1. Isolate machines from the network.
2. Turn off mail service, or patch out the sendmail debug command.
3. Shut down or fix fingerd.
4. Require new passwords for every user.

Every item maps to one door.

The legal ending matters too. A court convicted Morris under the then-new US Computer Fraud and Abuse Act. The sentence was three years of probation, 400 hours of community service and a USD 10,050 fine (lesson 12 returns to this law). The court accepted that the goal had been to show weak security. The act still counted as access without authorisation.

**Predict:** The worm checked whether a machine was already infected before it copied itself. Why did the machines still drown in copies?

*Answer:* Morris worried that administrators could fake the "already infected" answer. So the worm copied itself anyway one time in seven, as the court opinion records. Morris underestimated how often each machine would get the question. The 1-in-7 rule produced far more copies than intended, and machines slowed to a halt.

The damage came as much from **availability** loss as from the break-in itself. The copies used up CPU time (the CPU is the processor that runs programs) and disk space.

> **key:** Attack surface is everything an attacker can touch: services, features, trust relationships and people. The Morris worm used all four kinds at once. The cheapest defence is to remove doors you do not need, such as a debug command in production or an unused service. The next defence is to make each remaining door check its input.

**Quiz:** Your web server also runs a database. Only the web app on the same machine uses the database. Which `ss` line would worry you?
A. LISTEN on 127.0.0.1:5432
B. LISTEN on 0.0.0.0:80
C. LISTEN on 0.0.0.0:5432
D. No line for port 5432 at all

*Answer:* C. LISTEN on 0.0.0.0:5432. 0.0.0.0 means the database accepts connections from any network the machine is on. That adds a door nobody needs. 127.0.0.1 keeps the database local. Port 80 is the web server, which should be reachable.

**Quiz:** Which Morris worm door involved no programming bug at all?
A. Trusted-hosts logins and guessable passwords
B. fingerd reading input with gets()
C. sendmail's debug command
D. None: every door was a coding error

*Answer:* A. Trusted-hosts logins and guessable passwords. Trusted hosts worked exactly as designed, and weak passwords are a human choice. Attack surface includes features and people, not only bugs. The fingerd and sendmail doors were implementation errors.

## Lesson 4: Who attacks and why: criminals, states, insiders, activists

If you know who might attack, you know what they want, how hard they will try and what they will do once inside. NIST SP 800-30 sorts **threat sources** into four types:

- **Adversarial**: individuals, groups, organisations or nation states that deliberately try to harm you. NIST describes them by *capability* (skill and resources), *intent* (what they want) and *targeting* (whether they picked you).
- **Accidental**: mistakes by ordinary users or administrators.
- **Structural**: failures of hardware, software or environmental controls.
- **Environmental**: fires, floods, power and network outages.

Security people spend most of their time on the first type. But the other three types cause plenty of outages, and the same backups protect against all of them.

The adversaries you will meet most often:

- **Cybercriminals** want money: card fraud, stolen data to sell, or access to sell to other criminals.
- **Ransomware groups** are criminals who encrypt victims' data and demand payment. Per CISA, **ransomware** is malicious software that encrypts files, so the files and the systems that rely on them are unusable.
- Many ransomware groups run as **ransomware-as-a-service** (RaaS). CISA explains that developers write the ransomware. They take a share of the proceeds from **affiliates**, the criminals who break in and deploy it.
- Many ransomware groups also practise **double extortion**. They steal data first, then demand a second payment to not publish it.

- **Nation states** want intelligence, influence, sabotage and sometimes money. They have the most resources and patience.
- **Insiders** are people with legitimate access. NIST's definition notes that insiders may cause harm *wittingly or unwittingly*. An insider who sells data and an insider who emails data to the wrong person both count.
- **Hacktivists** attack to promote a political or social cause. They usually seek publicity.

**Animation: Adversaries and what they usually want**
1. Motive predicts behaviour. Money-driven attackers pick targets that can pay and move fast; spies stay hidden for as long as possible.
2. Ransomware: Colonial Pipeline, 2021 (below). The group DarkSide said publicly it preferred targets that can afford large ransoms, according to CISA.
3. States sometimes chase money too. The UK National Cyber Security Centre assessed it highly likely that North Korean actors, the Lazarus Group, were behind WannaCry (lesson 7).
4. Insiders already hold valid access, so perimeter defences do not see them. Logging who reads what, and giving people only the access they need, are the counters.

**Case: Colonial Pipeline, May 2021.** Colonial runs a fuel pipeline of more than 5,500 miles. Its chief executive, Joseph Blount, told the US Senate that the pipeline carries nearly half the fuel consumed on the US East Coast. Blount testified that the criminal group DarkSide hit the company. DarkSide encrypted the company's **IT** (information technology: office and business) systems.

Two terms you need:

- A **VPN** (virtual private network) is an encrypted tunnel. It lets remote users reach an internal network.
- **OT** (operational technology) is the network of computers that physically control the pipeline.

**Animation: Colonial Pipeline, April to June 2021**
1. Blount: the attacker used a legacy VPN profile not meant to be in use; how it got the credentials was still unknown. Mandiant, the response firm, told Bloomberg the break-in was on 29 April, 8 days before the note.
2. DarkSide ransomware encrypted IT systems. CISA's advisory says DarkSide actors encrypt and steal data, then threaten to publish it.
3. Just before 5:00 AM an employee found the ransom note. The control centre ordered a stop to keep the malware from spreading into OT, which may or may not have been reached.
4. Shutdown began about 5:55 AM; by 6:10 AM all 5,500 miles were stopped. The OT network was not shown to be encrypted: the shutdown was a precaution.
5. Colonial contacted the FBI (Federal Bureau of Investigation) and CISA, paid about 75 bitcoin (a digital currency) in ransom and restarted from the evening of 12 May. In June the FBI seized back 63.7 bitcoin.

Notice what the attacker did *not* need: no new bug and no exploit code. An old remote-access account that nobody used was still switched on, and someone had its password. That account was attack surface (lesson 3) that nobody owned.

A defender can hunt for exactly this weakness with a short script over an account export. The script below flags enabled accounts that have never logged in or have been idle for 90 days. Those are the accounts to disable or review.

```
import csv
from datetime import date, datetime

STALE_DAYS = 90
today = date.today()

# export from the VPN or identity system; columns: user,enabled,last_login
with open("vpn_accounts.csv", newline="") as f:
    for row in csv.DictReader(f):
        if row["enabled"] != "yes":
            continue
        if not row["last_login"]:
            print("NEVER USED but enabled:", row["user"])
            continue
        last = datetime.strptime(row["last_login"], "%Y-%m-%d").date()
        if (today - last).days > STALE_DAYS:
            print("STALE:", row["user"], "last login", last)
```
*Defender view: find enabled remote-access accounts that nobody uses. The columns and file name are illustrative; real exports differ by product.*

> **tip:** Detection signals for this kind of entry:
> 
> - a login to a dormant account
> - a VPN login from an unusual country or at an unusual hour
> - a new device for an existing user
> 
> Most VPN and identity products log these events. Someone has to read the log or set an alert on it.

> **key:** Ask "who would want this asset, and what would they do with it?"
> 
> - Criminals want quick money. They reuse easy entry points such as stolen passwords.
> - States want long, quiet access.
> - Insiders already have access.
> 
> The defence emphasis differs for each adversary. But removal of unused access helps against all of them.

**Quiz:** A company's main worry is ransomware affiliates. Which control best reduces that specific threat?
A. A bigger firewall rule set for outbound web traffic only
B. Hiding the company's logo from its website
C. Encrypting the data at rest on servers
D. Offline backups plus removing unused remote-access accounts

*Answer:* D. Offline backups plus removing unused remote-access accounts. Affiliates commonly enter through exposed remote access with stolen credentials. They profit when they make data unavailable. Removal of unused access shrinks their entry points. Offline backups take away their pressure on the victim, and CISA's DarkSide advisory recommends them. Encryption at rest does not stop ransomware from encrypting the data again.

**Quiz:** An employee accidentally shares a folder of customer records publicly. In NIST's taxonomy, what type of threat source is this employee?
A. Adversarial: nation state
B. Accidental: a user's error
C. Structural: hardware failure
D. Environmental: infrastructure outage

*Answer:* B. Accidental: a user's error. NIST classes erroneous actions by people in their everyday work as accidental threat sources. The harm (a confidentiality loss) is real even with no attacker.

## Lesson 5: How a vulnerability becomes public: disclosure, CVE and NVD

A vulnerability has a life story. Someone writes code with a bug. Later, someone finds the bug. The finder can be the vendor's own engineers, an outside researcher, or an attacker. What happens next decides how dangerous the bug is.

A small example: a researcher notices that a router's login page crashes on very long passwords. The researcher can tell the vendor privately, publish the bug immediately, sell it, or use it. Security has words and institutions for each of these paths.

- A **zero-day** is a vulnerability that attackers exploit while it is still unknown to the vendor and the public. The US national security glossary (CNSSI 4009) defines a zero-day attack as one that exploits a previously unknown hardware, firmware or software vulnerability. The defenders have had zero days to fix it.
- **Coordinated vulnerability disclosure** (CVD; older name *responsible disclosure*): the finder reports privately, and the vendor builds a fix. The details are then published with the fix. CISA runs a CVD program for disclosures that involve many vendors.
- **Deadline-based disclosure**: Google's Project Zero is a team that hunts bugs in widely used software. It gives vendors a fixed window and then publishes, fixed or not. The window is 90 days under its [current policy](https://googleprojectzero.blogspot.com/p/vulnerability-disclosure-policy.html), dropping to 60 days on 2 Feb 2027. If a bug is already exploited in the wild, the window is 7 days.
- **Full disclosure**: publishing everything at once, with no fix ready. It pressures vendors but arms attackers first.

Once a bug is public, people need one shared name for it. The **CVE** system (Common Vulnerabilities and Exposures) gives that name. CISA explains the system: a CVE ID is a unique identifier for a publicly known vulnerability. CISA sponsors the CVE Program, and The MITRE Corporation runs it. MITRE is a US non-profit that operates federally funded research centres.

A **CNA** (CVE Numbering Authority) assigns the IDs. A CNA is an organisation authorised to number bugs within its own scope. Examples are a software vendor, a coordination centre, a bug bounty platform, or an open-source project (software whose source code anyone may read and reuse). A bug bounty platform is a service through which companies pay outside researchers for reported bugs.

A CVE record has one of three states:

- *Reserved*: the ID is set aside.
- *Published*: the record has a description and at least one public reference.
- *Rejected*: the ID should not be used.

An ID looks like `CVE-2017-0144`: the prefix, a year, and a sequence number. The digits say nothing about severity.

**Animation: From private report to public record (coordinated disclosure)**
1. The finder reports privately, usually to a security contact the vendor publishes (lesson 12 shows the security.txt file for this).
2. Big vendors are their own CNA. Microsoft reserved CVE-2017-0144 on 9 Sep 2016, months before the bug was public, so the year in an ID is not a disclosure date.
3. Fix and advisory ship together. For CVE-2017-0144 the fix was bulletin MS17-010 on 14 Mar 2017; the CVE record was published on 17 Mar.
4. NIST's National Vulnerability Database mirrors every CVE and, for those it gets to, adds a CVSS score, product names and a weakness type. Since 2024 a backlog leaves many records Deferred or Awaiting Analysis.
5. Now the race begins: defenders must patch before attackers turn the advisory into working attacks. Lessons 7 and 8 show what happens when they lose it.

NIST maintains the **NVD** (National Vulnerability Database). CISA describes the NVD like this: it is synchronised with the CVE List and adds impact metrics, product names and other analysis. You will see two of those additions everywhere:

- **CVSS**: a severity score from 0 to 10 (next lesson).
- **CWE** (Common Weakness Enumeration): a catalogue of bug types. One example is CWE-755, improper handling of exceptional conditions. NVD assigns CWE-755 to the Struts bug behind the Equifax breach.

The NVD has a public API (application programming interface: a way for programs to ask for data). A defender checks this API first when a CVE ID appears in the news. If NVD has not analysed a record yet, use the score that the CNA put in the CVE record itself.

```
# Ask the NVD API for one CVE and keep the fields a defender reads first
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2017-5638" \
  | jq '.vulnerabilities[0].cve | {id, published,
        score: .metrics.cvssMetricV31[0].cvssData.baseScore,
        kev_added: .cisaExploitAdd}'

# output when this course was written
{
  "id": "CVE-2017-5638",
  "published": "2017-03-11T02:59:00.150",
  "score": 9.8,
  "kev_added": "2021-11-03"
}
```
*Look up a CVE from the command line with curl (a tool that fetches a web address). jq (a JSON query tool) picks the fields. kev_added says when CISA listed the CVE as exploited in the wild (next lesson).*

**Predict:** A vendor learns of a bug from a researcher on day 0. The vendor ships a fix on day 47. Under a 90-day deadline policy like Project Zero's, when are the details published?

*Answer:* **On day 90**, not day 47. Project Zero's policy uses a fixed window. Project Zero publishes the details at the end of the window, whether the fix came early or not at all. The fixed window gives users time to install the patch before the full technical details are out. If attackers were already exploiting the bug in the wild, the window would be 7 days instead.

> **warn:** "Zero-day" describes the defenders' situation (no fix existed). The term does not describe how clever the attack is. Most real breaches use **known** vulnerabilities, with patches available for weeks or years. Equifax (lesson 8) is the standard teaching example.

> **key:** The path of a vulnerability has these steps:
> 
> 1. Someone finds the bug.
> 2. The finder reports the bug.
> 3. The vendor fixes the bug.
> 4. A CNA gives the bug a CVE number.
> 5. The vendor publishes the bug with a patch.
> 6. NVD enriches the record (CVSS, CWE, products).
> 7. Users install the patch.
> 
> Attackers can enter at any point. Most damage happens in the gap between patch release and patch install.

**Quiz:** Why does the security world need CVE IDs at all?
A. They give every publicly known vulnerability one shared name that scanners, advisories and people can refer to
B. They encrypt vulnerability details so that attackers cannot read them
C. They rate how dangerous a bug is
D. They prove that the vendor has fixed the bug

*Answer:* A. They give every publicly known vulnerability one shared name that scanners, advisories and people can refer to. A CVE ID is an identifier, nothing more. CVSS gives the severity. KEV (next lesson) gives the exploitation status. The vendor advisory gives the fix status. With one shared name, you can match a scanner report, a vendor bulletin and a news story.

**Quiz:** Attackers exploit a flaw in a VPN appliance before the vendor knows that the flaw exists. What is this attack called?
A. Coordinated disclosure
B. A CNA
C. A zero-day attack
D. An n-day patch

*Answer:* C. A zero-day attack. An attack on a previously unknown vulnerability is a zero-day attack: the vendor has had zero days to produce a fix. Coordinated disclosure is the opposite path, where the vendor hears about the bug first.

## Lesson 6: Scoring and prioritising: CVSS, KEV and EPSS

A large company may have thousands of unpatched CVEs at any moment. The company cannot fix them all today, so it needs an order. Three public tools help, and each tool answers a different question:

- **CVSS**: how severe is this bug in general?
- **KEV**: is anyone exploiting the bug?
- **EPSS**: how likely is the bug to be exploited soon?

FIRST (Forum of Incident Response and Security Teams) owns **CVSS** (Common Vulnerability Scoring System). FIRST is a non-profit for incident response teams. The CVSS **base score** describes the built-in characteristics of a vulnerability on a scale of 0 to 10. Each base score comes with a **vector string** that records every input, for example `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`.

Read that vector from left to right. The first metrics measure exploitability:

- **AV**, attack vector: N network, A adjacent network, L local, P physical.
- **AC**, attack complexity: L low, H high.
- **PR**, the privileges that the attacker needs first: N none, L low, H high.
- **UI**, user interaction: N none, R required.
- **S**, scope: U unchanged (the damage stays in the vulnerable component) or C changed (the damage reaches other components).

The impact metrics are **C**, **I** and **A**, the CIA triad from lesson 1. Each one is H high, L low or N none.

The CVSS v3.1 specification turns these values into numbers with fixed constants (network 0.85, low complexity 0.77, high impact 0.56, and so on). For scope unchanged, the specification uses these formulas:

$$
\text{ISS} = 1-(1-C)(1-I)(1-A), \qquad \text{Impact} = 6.42 \times \text{ISS}
$$
*ISS is the impact sub-score. Bugs with scope changed use a different impact formula and a 1.08 multiplier.*

$$
\text{Base} = \text{Roundup}\big(\min(\text{Impact} + 8.22 \times AV \times AC \times PR \times UI,\ 10)\big)
$$
*Roundup rounds up to one decimal place (4.02 becomes 4.1). The appendix of the spec gives an integer method to avoid floating-point surprises.*

**Animation: Computing the base score of CVE-2017-5638 (Equifax's Struts bug)**
1. NVD's v3.1 vector for the Apache Struts bug: reachable over the network, easy, no account, no user click, full impact on all three properties.
2. The vector is split into a dictionary of metric to value.
3. 1 minus (1 - 0.56) cubed = 1 - 0.0852 = 0.9148. Three high impacts compound, but ISS can never exceed 1.
4. Impact = 6.42 x 0.9148.
5. Exploitability = 8.22 x 0.85 x 0.77 x 0.85 x 0.85. Every 'easiest' choice at once gives the maximum, 3.887.
6. The sum is 9.7602, below the cap of 10. Roundup lifts it to the next tenth.
7. 9.8: Critical (the spec's bands are Low 0.1 to 3.9, Medium 4.0 to 6.9, High 7.0 to 8.9, Critical 9.0 to 10.0). This matches NVD's published score.

**Animation: How single metrics move the base score (computed with the code above)**
1. All five keep C:H/I:H/A:H and UI:N, so only exploitability changes. The Struts vector scores 9.8.
2. NVD scores the EternalBlue bug, CVE-2017-0144, as needing low privileges (8.8). Microsoft's bulletin says an unauthenticated attacker could exploit it, and WannaCry did. Vectors are judgement calls.
3. Needing physical access drops the same impact to 6.8, Medium. Distance from the attacker matters as much as the damage.

The specification itself warns that the base score is a severity, not your risk. The base score assumes the reasonable worst case. Consumers should add their own context, such as how many customers depend on the system.

The newer **CVSS v4.0** has four metric groups: Base, Threat, Environmental and Supplemental. CVSS v3.1 had three: Base, Temporal and Environmental. FIRST notes that databases such as NVD typically publish only the base score.

**KEV** (Known Exploited Vulnerabilities) is a catalogue that CISA runs. Binding Operational Directive 22-01 created KEV on 3 November 2021. A binding operational directive is an order that US federal agencies must follow.

A KEV entry needs three things: a CVE ID, reliable evidence of exploitation in the wild, and a clear fix.

CISA explained the reason for KEV in 22-01. By its study, fewer than 4% of all CVEs had been exploited in the wild. So if you patch the exploited ones first, you get the most protection per hour.

BOD 26-04 (10 June 2026) has since revoked 22-01. BOD 26-04 now sets the federal deadlines and carries the KEV criteria forward.

**EPSS** (Exploit Prediction Scoring System) also comes from FIRST. EPSS is a machine-learning model. It estimates the probability that a published CVE will be exploited in the next 30 days. The model recalculates the probability daily for every CVE. When this course was written, both CVEs above had an EPSS score above 0.99. They are old, famous and still attacked.

A sensible order for a beginner's patch queue:

1. KEV entries on internet-facing systems.
2. High-EPSS and critical-CVSS bugs on exposed systems.
3. The rest, by CVSS and asset value.

**Predict:** Bug A: CVSS 9.1, on an internal test server, not in KEV, EPSS 0.01. Bug B: CVSS 7.5, on your public login portal, listed in KEV. Which bug do you patch first?

*Answer:* **Bug B.** Real attackers are exploiting Bug B right now (KEV), and Bug B sits on your most exposed system. Bug A is more severe on paper. But nobody is known to use Bug A, and Bug A is hard to reach.

CISA's reasoning for KEV is exactly this: a small share of vulnerabilities cause most of the harm. So exploitation evidence beats raw severity. Patch Bug A soon too: "later" is not "never".

> **key:** - CVSS: how bad a bug is in theory.
> - KEV: attackers use the bug now.
> - EPSS: attackers are likely to use the bug soon.
> 
> Combine these signals with what *your* asset is and how exposed it is. A score without context is not a priority.

**Quiz:** A vector changes from UI:N to UI:R (a user must click something). Everything else stays the same. What happens to the base score?
A. It goes up, because users are unreliable
B. It stays the same, because UI is an impact metric
C. It drops to 0
D. It goes down, because the exploitability term shrinks (0.85 becomes 0.62)

*Answer:* D. It goes down, because the exploitability term shrinks (0.85 becomes 0.62). UI is an exploitability metric. Required interaction makes the attack harder. So the multiplier falls from 0.85 to 0.62, and the base score drops. The impact does not change.

**Quiz:** Which statement about KEV is correct?
A. Every critical CVSS bug is in KEV
B. A KEV entry needs a CVE ID, reliable evidence of exploitation in the wild, and a clear remediation
C. A public proof-of-concept is required for KEV
D. KEV replaces CVSS scores in the NVD

*Answer:* B. A KEV entry needs a CVE ID, reliable evidence of exploitation in the wild, and a clear remediation. These are CISA's three criteria. CISA says that a public PoC is not required. Many critical bugs are never exploited, so KEV never lists them. NVD still publishes CVSS scores alongside the KEV date.

## Lesson 7: EternalBlue and WannaCry: a patch, a leak and a worm

This case shows the whole vulnerability life cycle in one spring. The case also shows why "a patch exists" is not the end of the story.

Some vocabulary first:

- **SMB** (Server Message Block) is the protocol that Windows uses for file and printer sharing. Other machines reach SMB over TCP port 445.
- **SMBv1** is the oldest version of SMB.
- The **NSA** is the US National Security Agency.
- **EternalBlue** is the name of a leaked exploit for a bug in the Windows SMBv1 server. The bug is tracked as CVE-2017-0144.

Microsoft's description: an attacker could send a specially crafted packet to an SMBv1 server and run code on it, in most cases without authenticating.

**Animation: Spring 2017, in days after the patch**
1. Day 0 (14 Mar 2017): Microsoft publishes bulletin MS17-010, rated Critical, fixing several SMBv1 bugs in supported Windows versions.
2. Day 31 (14 Apr): a group calling itself the Shadow Brokers dumps tools it says were stolen from the NSA, including EternalBlue. Ars Technica's update: none were zero-days against supported, patched Windows.
3. Many organisations have still not patched. Every day of this window, a free, working exploit is public.
4. Day 59 (12 May): WannaCry ransomware spreads by itself using EternalBlue. CISA cited reports of tens of thousands of infections in over 150 countries, spreading over several hours.
5. Day 60 (13 May): Microsoft also releases fixes for Windows XP, Windows 8 and Server 2003 (per CISA), versions the March bulletin, written for supported releases, had not covered.

WannaCry was **ransomware that behaved like a worm**. CISA's analysis describes what WannaCry did once it was running:

1. It installed itself as a Windows service.
2. It scanned the local network for machines that answered on SMB ports.
3. It used the MS17-010 vulnerability to copy itself to each machine that it could reach.

No one had to click anything on the second machine. That behaviour is what **wormable** means: a bug that lets malicious code spread from machine to machine with no human help.

WannaCry also carried a **kill switch**. CISA: before doing anything, WannaCry tried to reach a long, unregistered web domain. If the connection succeeded, WannaCry quit.

UK researcher Marcus Hutchins, writing as MalwareTech, registered that domain to track infections. [Hutchins' own write-up](https://www.malwaretech.com/2017/05/how-to-accidentally-stop-a-global-cyber-attacks.html) explains the story. The registration stopped new infections from encrypting. The National Audit Office says that the attack would have caused more disruption without the registration.

**Animation: Why patching and SMBv1 settings decided who was hit**
1. One infected machine scans its neighbours over SMB. What happens next depends only on each neighbour's state, not on anyone's behaviour.
2. The unpatched PC is taken over and becomes a scanner itself, reaching the unpatched server. Spread is exponential inside flat networks.
3. The patched PC receives the same packets and nothing happens. A machine with SMBv1 removed has no vulnerable code to reach at all.
4. Once the kill-switch domain answered, newly started copies exited before encrypting. Machines already encrypted stayed encrypted: the switch did not undo damage.

**The NHS.** The UK National Audit Office (NAO) found that the attack affected at least 81 of the 236 hospital trusts in England. Hospital trusts are the NHS bodies that run hospitals. The attack also affected 603 primary care and other NHS organisations, including 595 GP (general practitioner, family doctor) practices. NHS England identified 6,912 cancelled appointments and estimated over 19,000 in total.

The NAO's conclusion was blunt:

- Infected organisations had unpatched or unsupported Windows.
- NHS Digital had issued critical alerts to patch in March and April 2017.
- The attack was relatively unsophisticated, and basic IT security practice could have prevented it.

**Who did it.** The UK National Cyber Security Centre assessed it highly likely that North Korean actors known as the Lazarus Group were behind WannaCry. The US government made the same public attribution.

**Defender view.** CISA's guidance was, in order:

1. Apply MS17-010.
2. If you cannot, disable SMBv1 and block SMB at the network boundary (TCP 445, plus TCP 139 and UDP 137 to 138).
3. Keep tested backups.
4. Segment networks.

Two signals help with detection:

- One workstation suddenly opens many connections on port 445.
- A new service appears. CISA names the WannaCry service, `mssecsvc2.0`.

Microsoft's documentation shows how to check for SMBv1 and remove it safely.

```
# Run in an elevated PowerShell on Windows (from Microsoft's SMB guidance)

# 1. Is the SMBv1 server enabled?
Get-SmbServerConfiguration | Select EnableSMB1Protocol

# 2. Find who still uses it before you remove it: logs Event ID 3000 in
#    Microsoft-Windows-SMBServer/Audit for every SMBv1 connection attempt
Set-SmbServerConfiguration -AuditSmb1Access $true

# 3. Remove the SMBv1 feature entirely
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```
*PowerShell is the command shell and scripting language of Windows. These commands come from Microsoft's guide to detecting and disabling SMBv1. Audit first, so that you learn which old devices still need SMBv1. Then remove the feature.*

**Predict:** A hospital runs only supported Windows versions. The hospital patched every machine on 20 March 2017 but left SMBv1 enabled. Is the hospital safe from WannaCry's EternalBlue spreading?

*Answer:* **From EternalBlue spreading, yes.** MS17-010 fixed the vulnerable code, so the same packets do nothing. SMBv1 is still worth removing: it is old, and other bugs may follow. But WannaCry's network spread depended on the unpatched bug. CISA treated two steps as the fallbacks for organisations that *could not* patch: disabling SMBv1 and blocking port 445.

> **warn:** The leak did not create the vulnerability. The leak created a free, reliable exploit. By the time WannaCry hit, the patch had existed for 59 days. Treat every critical advisory as if working exploit code will be public soon, because sometimes the code is already public.

> **key:** WannaCry combined four things:
> 
> - one wormable bug,
> - a patch two months old,
> - a leaked exploit,
> - organisations that had not patched or could not patch old systems.
> 
> The fixes were basic: patch, remove legacy protocols, filter port 445, segment, back up.

**Quiz:** Why did WannaCry spread so much faster than ordinary ransomware sent by email?
A. It used a zero-day that no patch could fix
B. It encrypted files faster
C. It exploited a network service directly, so each infected machine infected others with no user action
D. It targeted only hospitals

*Answer:* C. It exploited a network service directly, so each infected machine infected others with no user action. The SMBv1 bug was reachable over the network without authentication, so WannaCry behaved like a worm. MS17-010 had already fixed the bug. So the bug was not a zero-day for patched systems.

**Quiz:** An organisation cannot patch an old Windows Server this week. Which CISA fallback reduces the risk most?
A. Disable SMBv1 and block SMB ports at the network boundary
B. Turn off Windows Update
C. Rename the server
D. Pay for a larger internet connection

*Answer:* A. Disable SMBv1 and block SMB ports at the network boundary. CISA recommended two steps when an organisation could not apply the patch: disable SMBv1, and block TCP 445 and related ports at the boundary. These steps remove or hide the vulnerable code path.

## Lesson 8: Equifax 2017: a known bug and a missed patch

Equifax is a consumer credit reporting agency: it collects data about people's borrowing and sells credit reports. In 2017 attackers stole personal data on 148 million people. The US House Oversight Committee's report calls this number nearly half the US population. The committee's verdict: the breach was entirely preventable.

In 2020 the US Department of Justice charged four members of China's People's Liberation Army (PLA), its military, with the intrusion. Charges are allegations, not proof.

The bug was in **Apache Struts**, an open-source framework (ready-made building blocks) for writing Java web applications. The bug is CVE-2017-5638. In NVD's words: the Jakarta Multipart parser in Struts 2.3.x before 2.3.32 and 2.5.x before 2.5.10.1 mishandles errors during file uploads, which lets remote attackers run arbitrary commands through a crafted `Content-Type` HTTP header.

The `Content-Type` header tells a server what kind of data a request carries. HTTP (Hypertext Transfer Protocol) is how browsers and web servers talk. Apache's advisory, S2-045, rated the bug Critical and said: upgrade.

**Animation: Equifax 2017, in days after Apache's fix (House Oversight report)**
1. Day 0 (7 Mar): Apache discloses CVE-2017-5638 and releases fixed versions. Day 1: US-CERT (the US Computer Emergency Readiness Team) alerts Equifax.
2. Day 2: Equifax's vulnerability team emails over 400 people asking anyone running Struts to patch within 48 hours. Day 3: first evidence of attackers exploiting the bug on servers connected to Equifax's network.
3. Day 8: a scan for the vulnerability finds nothing on external systems. But ACIS (Automated Consumer Interview System), a dispute portal from the 1970s, still ran vulnerable Struts. Nobody had it on a list.
4. Day 67 (13 May): attackers enter through ACIS and install web shells (web pages that act as a remote control). They find a file of unencrypted passwords and query 48 databases about 9,000 times.
5. The device that inspected ACIS traffic had been blind for 19 months because its security certificate had expired. Day 144 (29 Jul): the certificate is renewed and suspicious traffic is seen at once.
6. Day 145: ACIS is taken offline, ending the attack. Day 184 (7 Sep): Equifax announces the breach, first counting 143 million people, later 148 million.

The patch existed for 67 days before the break-in. So why did the patch fail to protect Equifax? The committee's answer is the most important lesson in vulnerability management: **you cannot patch what you do not know you run.**

Equifax's patch policy relied on each system owner to know the software and versions inside their applications. The executive responsible for ACIS told investigators that, when the breach was announced, they had not even been aware that Struts ran in that environment. Witnesses described separate inventory lists that different teams kept.

Then each later layer failed too:

- The scan missed the system.
- The monitoring device was silently off for 19 months.
- Passwords sat unencrypted in a file.
- One compromised application could reach 48 unrelated databases.

An **asset inventory** is a list of every system and the software and versions it runs. An asset inventory turns an advisory into a to-do list. The script below is the core of what a software inventory tool does with an advisory like S2-045. The script compares every recorded version against the first fixed version for its branch. The application names are made up.

**Animation: Turning an advisory into a patch list**
1. From the advisory: each release branch has a first fixed version. Versions are compared as tuples of numbers, not as text (as text, 2.3.4 would sort after 2.3.32).
2. careers-site runs exactly the fixed version.
3. Not vulnerable.
4. dispute-portal is one release behind on the 2.3 branch: vulnerable. In 2017, this is the line that never printed for ACIS, because ACIS was not in the inventory.
5. intranet is behind on the 2.5 branch: vulnerable too. Internal systems still need the patch, because attackers who get in anywhere can reach them.

**Defender view.**

- Prevent: keep a single, automatically built inventory of software and versions. Later courses call this inventory an SBOM (software bill of materials). Track patch deadlines to completion, not by email. Use network segmentation, so that one application cannot reach 48 databases.
- Detect: use outbound traffic inspection that alerts when the inspection stops working. An expired certificate should page someone, not fail silently. Also alert on large or unusual database queries.
- Respond: the moment the monitor worked again, Equifax noticed the suspicious traffic immediately.

**Predict:** Equifax's 15 March scan found no vulnerable external systems. Give two reasons why a scan can miss a vulnerable application.

*Answer:* Any two of these:
1. **It never scanned that system.** The target list came from an incomplete inventory.
2. **The scanner could not see the version.** An application can bundle a library deep inside it. A scan from outside may not reach the code path that reveals the version.
3. **The scan was misconfigured**, or it checked the wrong ports or URLs.

For Equifax, the House report names one cause. Equifax's interim security chief said that an open-source component scan missed Struts. It ran on the root directory, not on the subdirectory where Struts was listed (reason 3).

The general lesson: a clean scan is evidence, not proof. Pair scans with an inventory built from the systems themselves.

> **key:** Equifax failed at the boring basics: inventory, patch tracking, credential storage, segmentation and monitoring health. No single failure caused the breach: every layer had a hole. That pattern is the subject of lesson 10.

**Quiz:** Struts 2.5.10 is installed. Is it vulnerable to CVE-2017-5638?
A. No: 2.5.10 is newer than 2.3.32
B. No: only 2.3.x was affected
C. It depends on the CVSS score
D. Yes: on the 2.5 branch the first fixed version is 2.5.10.1

*Answer:* D. Yes: on the 2.5 branch the first fixed version is 2.5.10.1. NVD lists 2.5.x before 2.5.10.1 as affected. A classic mistake is to compare across branches (2.5.10 against 2.3.32). Compare within the branch instead.

**Quiz:** Which single fix would have let Equifax see the attack months earlier?
A. A longer password policy
B. Keeping the traffic-inspection device's certificate valid, with an alert when it is not
C. Changing the dispute portal's colour scheme
D. Encrypting the database backups

*Answer:* B. Keeping the traffic-inspection device's certificate valid, with an alert when it is not. The House report says that Equifax noticed suspicious traffic immediately after it renewed the expired certificate on 29 July. The monitoring device had been blind for 19 months.

## Lesson 9: The attack lifecycle: kill chain and MITRE ATT&CK

An attack is not one event. Before Equifax's data left the building, the attackers had to do several things. They found a weak system and broke in. They kept their access, found passwords, searched databases and moved the data out. Each step gives defenders a chance to notice or stop them. Two models give names to those steps.

Eric Hutchins, Michael Cloppert and Rohan Amin of Lockheed Martin, a US defence contractor, published the **intrusion kill chain**. They took the term from military targeting doctrine. In that doctrine, a kill chain is the sequence find, fix, track, target, engage, assess. People call it a chain because any one broken link interrupts the whole process. Their seven phases for computer intrusions follow.

**Animation: Lockheed Martin's intrusion kill chain**
1. Seven phases, as defined in the paper. The attacker must complete every one; the defender needs to stop only one.
2. Reconnaissance: research and pick targets, for example by crawling websites for email addresses. Weaponization: couple an exploit with a remote-access program into a deliverable payload.
3. Delivery: get the payload to the target (the paper's most common vectors were email attachments, websites and USB drives). Exploitation: trigger the attacker's code, usually through a vulnerability.
4. Installation: a backdoor gives persistence. Command and control (C2): the victim machine calls out to the attacker's server, giving hands-on-keyboard access.
5. Actions on objectives: only now does the attacker reach the goal, typically stealing data, or harming integrity or availability.
6. Equifax on the chain: the Struts bug (exploit), web shells (install), 76 days of access (C2) and 9,000 queries (actions). Monitoring could have cut it at C2; patching at exploit.

The paper's key claim, in its words: in a kill chain model, just one mitigation breaks the chain and thwarts the adversary. Defenders should plan a detection or a block for every phase, not only the first.

The kill chain is good for strategy, but it is coarse. **MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge) is the detailed version. MITRE started ATT&CK in 2013 to document how real attackers behave inside Windows enterprise networks. ATT&CK now covers cloud, mobile and industrial systems too. It has two key ideas:

- A **tactic** is the attacker's goal at a step, the *why*. Examples are Initial Access, Persistence, Credential Access, Lateral Movement (moving from one machine to the next), Exfiltration (moving data out), Impact, and so on. The current Enterprise matrix lists 15 tactics. MITRE revises the list between versions.
- A **technique** is *how* the attacker reaches the goal, with a stable ID: T1190 Exploit Public-Facing Application, T1078 Valid Accounts, T1486 Data Encrypted for Impact.

```
# Equifax 2017 mapped to ATT&CK (a simplified reading of the House report)
- step: Exploited Apache Struts on the ACIS portal
  tactic: Initial Access
  technique: T1190 Exploit Public-Facing Application
- step: Installed web shells to keep remote control
  tactic: Persistence
  technique: T1505.003 Web Shell
- step: Found a file of unencrypted usernames and passwords
  tactic: Credential Access
  technique: T1552.001 Credentials In Files
- step: Ran about 9,000 queries on 48 databases
  tactic: Collection
  technique: T1213.006 Data from Information Repositories: Databases
- step: Compressed and split the stolen files, then downloaded them
  tactic: Collection, then Exfiltration
  technique: T1560 Archive Collected Data (per the DOJ indictment)
```
*The Equifax intrusion in ATT&CK terms, written as YAML (a plain-text data format). The technique names are ATT&CK's own. The mapping is our reading of the report.*

Why map an attack at all? Each technique comes with documented detections and mitigations, so a mapping becomes a checklist. For Equifax, the checklist looks like this:

- Patch and scan internet-facing applications (T1190).
- Alert when new script files appear in web directories (T1505.003).
- Keep credentials in a secrets manager instead of files (T1552.001).
- Alert on unusual query volume (T1213).
- Watch outbound traffic.

Security teams describe threat groups in the same way. ATT&CK's entry for WannaCry lists techniques such as Windows Service creation, Remote System Discovery, Exploitation of Remote Services and Data Encrypted for Impact. These techniques match what CISA saw in lesson 7.

**Predict:** Colonial Pipeline's attacker logged in through a legacy VPN account with valid credentials. Which ATT&CK tactic is that step, and why is the step hard to detect?

*Answer:* It is **Initial Access**, through techniques such as T1133 External Remote Services and T1078 Valid Accounts. The step is hard to detect because the attacker exploits nothing. The VPN sees a correct username and password, which looks like an employee logging in. So detection has to rely on context. Examples are an account that nobody has used for months, a new location or device, or a login at an odd hour.

ATT&CK lists Valid Accounts under several tactics at once, because a valid account also gives persistence and privilege. This range of uses is part of why stolen passwords are so valuable.

> **warn:** Real attacks do not walk through the phases neatly in order. Attackers loop (discover, move, discover again). They skip steps: a stolen password needs no weaponization. They also run phases in parallel. Use the models as a vocabulary and a checklist, not as a script.

> **key:** Kill chain: seven phases, and breaking any link stops the intrusion. ATT&CK: tactics (why) and techniques (how) with IDs. ATT&CK is the shared language of detection rules and threat reports.

**Quiz:** In ATT&CK, what is the difference between a tactic and a technique?
A. A tactic is the attacker's goal at that step; a technique is a specific way to reach that goal
B. Tactics are for Windows, techniques for Linux
C. Tactics are legal, techniques are illegal
D. There is no difference; they are synonyms

*Answer:* A. A tactic is the attacker's goal at that step; a technique is a specific way to reach that goal. MITRE describes tactics as the why, for example Credential Access. Techniques are the how, for example T1552.001 Credentials In Files. One tactic has many techniques.

**Quiz:** Why do defenders like the kill chain's idea that 'one mitigation breaks the chain'?
A. It means only the first phase needs defending
B. It means attacks are impossible
C. It means a detection or block at any later phase can still stop the intrusion before its objective
D. It means attackers must use malware

*Answer:* C. It means a detection or block at any later phase can still stop the intrusion before its objective. Every phase is a chance to stop the attacker. So defences deep inside the network still matter, even after the initial break-in. Equifax's traffic monitor is an example, had it worked.

## Lesson 10: Defence in depth: layers, and why they must be independent

No single control is perfect. Patches arrive late, people click links, and monitoring breaks. **Defence in depth** is the answer to this problem: stack several different barriers, so that an attacker who beats one barrier still meets the next. NIST's glossary describes defence in depth as a strategy that combines people, technology and operations. The strategy puts barriers across multiple layers of an organisation.

Tiny example: a bank vault has a locked front door, guards, cameras, a vault door, a time lock and insurance. A thief must beat all of them. The bank needs only one to work.

Layers are easier to understand when you sort them by *when* they act. The NIST Cybersecurity Framework (CSF) 2.0 came out in February 2024. The CSF organises all security outcomes into six functions:

- **Govern**: strategy, roles, policy and oversight of the other functions.
- **Identify**: understand your assets and risks (Equifax's missing inventory belongs here).
- **Protect**: safeguards such as access control, training, data security and patching.
- **Detect**: find attacks and anomalies (Equifax's blind traffic monitor).
- **Respond**: contain and handle an incident (Colonial's shutdown).
- **Recover**: restore normal operations (backups, rebuilds).

A design with only Protect layers fails silently on the day that one of them breaks.

Why do layers help so much, and when do they stop helping? A simple model answers both questions. Suppose each layer independently stops a fraction $s$ of attacks. An attack must get past all $n$ layers, so the chance that the attack succeeds is $(1-s)^n$.

Now add one realistic complication. With probability $q$, a shared weakness disables every layer at once. An example is one stolen administrator password that unlocks every system. Then the pass rate is $q + (1-q)(1-s)^n$.

**Animation: Attack success rate versus number of layers (simplified model)**
1. Layers that each stop half of attacks: one layer lets 50% through, three let 12.5% through. Independent layers multiply.
2. Good layers (s = 0.9): three of them let through 0.1%, one attack in a thousand. This is the promise of defence in depth.
3. Add a 10% chance that one shared weakness disables everything: three layers now let through about 10.1%, and six layers barely help. The floor is q.
4. Simplified: real layers are never fully independent and attackers adapt. The lesson holds anyway: remove shared failure points before adding more layers.

```
# Chance that an attack gets through every layer, under a simple model:
# each layer independently stops a fraction s of attacks, and with
# probability q a shared weakness switches all layers off at once.
def pass_rate(s, n, q=0.0):
    return q + (1 - q) * (1 - s) ** n

print(round(pass_rate(0.5, 1), 4))         # one mediocre layer: 0.5
print(round(pass_rate(0.9, 3), 4))         # three good layers: 0.001
print(round(pass_rate(0.9, 3, q=0.1), 4))  # plus a shared flaw: 0.1009
print(round(pass_rate(0.9, 6, q=0.1), 4))  # doubling the layers: 0.1
```
*The same model in Python, with the numbers from the figure.*

Real shared failures look like this:

- the same password on every server
- one administrator account that can reach backups *and* production, so ransomware deletes both
- a monitoring device that dies without telling anyone (Equifax)
- every layer bought from one vendor with one bug

Now replay **Colonial Pipeline** as a layered design:

- Identify: an inventory of remote-access accounts would have flagged a legacy VPN profile that nobody should use.
- Protect: disabling the profile removes the door. A second factor at login would mean that a password alone was not enough. Multi-factor authentication (MFA) asks for something besides the password, such as a code from a phone app or a hardware key.
- Detect: an alert when a dormant account logs in.
- Respond: Colonial did isolate OT quickly.
- Recover: CISA's DarkSide advisory stresses offline backups for both IT and OT networks, because ransomware cannot encrypt what it cannot reach.

**Animation: Layers between a stolen password and the pipeline**
1. A hypothetical layered design for the Colonial scenario. Each layer works differently, so one trick rarely beats them all.
2. Testimony says the profile existed and the attacker had working credentials: the first two layers were missing or did not apply.
3. Response that did work: staff stopped the pipeline within about 70 minutes of finding the note to protect OT. A dormant-login alert could have fired on 29 April, eight days before the encryption.

> **key:** Defence in depth means several *different* layers across Identify, Protect, Detect, Respond and Recover. With such layers, one failure does not mean total failure. The math works only when layers fail independently. So first find and remove shared passwords, shared admin accounts and silent monitoring.

**Quiz:** Three layers each stop 90% of attacks, independently. What fraction of attacks get through all three?
A. 30%
B. 10%
C. 1%
D. 0.1%

*Answer:* D. 0.1%. Each layer lets 10% through. Independence means that the fractions multiply: 0.1 x 0.1 x 0.1 = 0.001, which is 0.1%.

**Quiz:** A company has a firewall, antivirus and monitoring. One administrator password manages all three, and the company also uses that password for email. What is the main weakness?
A. Too few layers
B. A shared failure point: one stolen password disables every layer
C. Antivirus is obsolete
D. Firewalls slow the network

*Answer:* B. A shared failure point: one stolen password disables every layer. In the model, the shared password is q. If an attacker steals it, all layers fail together, and more layers do not lower the floor. Separate, strongly protected admin credentials restore independence.

## Lesson 11: Who does security work: the job families

Security is not one job. NIST's [NICE](https://www.nist.gov/itl/applied-cybersecurity/nice/about) Workforce Framework for Cybersecurity exists to give the field a common language for its many kinds of work. NICE was once short for National Initiative for Cybersecurity Education. The program now goes only by the acronym. For a beginner, five families cover most roles. Each family lines up with parts of the CSF functions from the last lesson.

- **Offence (offensive security)**: penetration testers and red teams attack systems *with permission* to find weaknesses first. NIST defines a **red team** as a group authorised to emulate a potential adversary's attack against an organisation. The red team shows the impact of real attacks and what works for the defenders, the **blue team**. Vulnerability researchers find new bugs and report them (lesson 5). Their work sits near offence.
- **Defence (security operations)**: SOC analysts (SOC: security operations centre) triage alerts, which means they decide which alerts are real and urgent. Detection engineers write the rules that create alerts. Incident responders contain and clean up attacks. Threat intelligence analysts track who is attacking whom.

- **Application security (AppSec)**: engineers who make software secure while the team builds it. They use design review, code review and testing tools, and they fix bug classes.
- **Cloud security**: engineers who secure cloud accounts, identity and permissions, and configuration.
- **GRC (governance, risk and compliance)**: people who run risk assessments (lesson 2's table), policies, audits and frameworks such as the CSF.

**Animation: Job families and the CSF functions they mostly serve**
1. A rough map, not a rulebook: every family touches several functions. It shows where each family spends most of its time.
2. Offence feeds Identify: a pentest or red team exercise finds the weaknesses and the paths through them before a real attacker does, and reports them.
3. AppSec and cloud security build Protect: secure code, safe defaults, least-privilege permissions. Their work prevents whole classes of bugs.
4. SOC, detection and incident response own Detect, Respond and Recover: noticing the attack, containing it, and restoring service.
5. GRC owns Govern: deciding which risks matter, who is responsible, and proving controls actually work. In the Equifax report, missing governance of patching was a core finding.

What do these jobs have in common? They all need three skills: read code and logs, write small scripts to automate checks, and explain risk to people who are not security specialists. A typical first task in a SOC is to answer a simple question from logs. On Linux servers, the SSH login service (sshd; SSH means Secure Shell) records failed logins. A short pipeline of standard tools answers "who is guessing passwords here?".

**Animation: Counting failed SSH logins by source address**
1. Two failed attempts and one success, from IP ranges reserved for documentation. Debian 12 and later no longer install rsyslog by default, so there the same lines come from journalctl -u ssh instead of auth.log.
2. grep keeps only the failed attempts. Successful logins are dropped.
3. grep -o prints only the matching part. Matching on 'from' plus an address works whether or not the line says 'invalid user'.
4. awk prints the second word: the address alone.
5. sort groups identical lines, uniq -c counts them, sort -rn puts the biggest count first, head keeps the top five. On a real internet server this list is usually long.

> **tip:** The real skill is what the analyst does next. Are these guesses for accounts that exist? Did any address succeed later? Does the server need password login at all, or can it accept keys only? Answering those questions is triage. Turning the answers into a rule that alerts automatically is detection engineering.

> **key:** There are five families: offence, defence (SOC, detection, IR), AppSec, cloud security and GRC. All five need the same foundations that this track teaches: how systems work, how attacks work, and how to read, script and explain.

**Quiz:** A company hires people to break into its own systems, with written permission, so the defenders can practise. What is this group called in NIST's terms?
A. A blue team
B. A GRC team
C. A red team
D. A CNA

*Answer:* C. A red team. NIST defines a red team as a group authorised to emulate a potential adversary's attack. The blue team defends against that attack.

**Quiz:** In the SSH pipeline, why match `from [0-9.]+` instead of taking a fixed word position with awk on the whole line?
A. Because lines for nonexistent users contain two extra words ('invalid user'), so the address is not always in the same position
B. Because grep is faster than awk
C. Because awk cannot read log files
D. Because IP addresses are encrypted in the log

*Answer:* A. Because lines for nonexistent users contain two extra words ('invalid user'), so the address is not always in the same position. The 'invalid user' variant shifts every later field by two. A match on the text right after 'from' finds the address in both formats.

## Lesson 12: The legal and ethical line: authorisation and disclosure

You can use everything in this track to protect or to harm. The difference, legally and ethically, is **authorisation**: permission from the owner of the system. Testing a system that you own is security work. So is testing a system whose owner has given you written permission. The same actions without permission can be a crime, even if you mean well and even if you change nothing.

Tiny example: your gym's member website shows your account at a web address that ends in `id=1001`. You might change it to `1002` to "see if it is vulnerable". That change means you deliberately look at someone else's data. Do not do it. Report what you noticed instead.

**United States: the Computer Fraud and Abuse Act (CFAA)**, 18 U.S.C. 1030. The CFAA covers several offences. One of them covers anyone who intentionally accesses a computer *without authorization* or *exceeds authorized access*, and by doing so gets information. The CFAA's 1986 amendments added the provision under which Robert Morris was later convicted. Morris said the aim was to show security weaknesses. The appeals court still held that releasing the worm counted as access without authorisation.

In 2021 the US Supreme Court narrowed "exceeds authorized access" in [*Van Buren v. United States*](https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf). A person exceeds authorised access when they enter parts of a computer that are off-limits to them, such as files, folders or databases. Misuse of data that they had permission to see is not enough. Accessing someone else's records by changing an ID is the off-limits kind.

**United Kingdom: the [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents)**. The act defines several offences:

- Section 1: making a computer perform any function with intent to access a program or data, when you know the access is unauthorised.
- Section 2: doing so to commit further crimes.
- Section 3: unauthorised acts that impair a computer's operation.
- Section 3ZA: acts that cause serious damage.
- Section 3A: making, supplying or obtaining any "article" with intent that someone uses it for an offence under section 1, 3 or 3ZA. An "article" includes programs and data. Supplying one while you believe it is likely to be used that way is also an offence.

Section 3A is why the *intent* and *context* around security tools matter.

Other countries have similar laws. This lesson is orientation, not legal advice.

> **warn:** Simple rules that keep you on the right side of the line:
> 
> - Test only systems that you own or have written permission to test.
> - Stay inside the agreed scope (systems, dates, methods).
> - Stop and report the moment you see other people's data.
> - Never keep or share that data.
> 
> A bug bounty programme's published rules are a form of written permission, but only for what they list.

When you do find a problem, use **coordinated disclosure** (lesson 5). Tell the owner privately, give them time to fix the problem, and publish only afterwards. To make disclosure easy, organisations publish a **security.txt** file at a fixed address on their website. RFC 9116 defines the file. The file has two required fields:

- `Contact`: how to report a vulnerability.
- `Expires`: a date after which the file is stale. The RFC recommends a date less than a year ahead.

Optional fields include a link to the disclosure `Policy`. The policy says what researchers may and may not do.

```
# Served at https://example.com/.well-known/security.txt  (RFC 9116)
Contact: mailto:security@example.com
Expires: 2027-06-30T00:00:00Z
Policy: https://example.com/vulnerability-disclosure-policy
Preferred-Languages: en
```
*A minimal security.txt. Before reporting, a researcher reads the file. Before publishing one, a company makes sure that someone does read that mailbox.*

**Animation: Doing it right: from finding to fix**
1. You notice something odd while using the service normally. You stop there and do not probe further without permission.
2. You look up the contact and policy. If there is a bug bounty or disclosure policy, its scope tells you what testing, if any, is allowed.
3. You report privately with enough detail to reproduce it, and without other users' data.
4. They fix it and protect users, then everyone can talk about it. If a vendor ignores you, coordinators such as CISA's CVD program can help.

**Predict:** A friend runs a small online shop and says over chat: 'Sure, test my site.' Is that enough before you start to scan the site?

*Answer:* **Get it in writing, with a scope.** A chat message is better than nothing. But a short written agreement should say which systems, which dates, which methods, and who to call if something breaks. Your friend may not own the hosting platform or the payment provider, and cannot authorise tests of those. Professional penetration tests always start with this agreement, usually called rules of engagement. If the site runs on a third-party platform, that platform's own policy also applies.

**Where to practise legally.** These platforms exist so that you can attack things on purpose, with permission built in:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free web-security labs.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure web shop you run yourself.
- [CyLab Security Academy](https://cylabacademy.org/) (formerly picoCTF, Carnegie Mellon University): beginner capture-the-flag puzzles across all topics.
- [OverTheWire](https://overthewire.org/wargames/): Linux and security wargames; start with Bandit.
- [pwn.college](https://pwn.college/): structured systems and exploitation practice.
- [TryHackMe](https://tryhackme.com/) and [Hack The Box](https://www.hackthebox.com/): guided rooms and labs, many free.
- [Blue Team Labs Online](https://blueteamlabs.online/): defensive investigations from logs and evidence.

> **key:** Authorisation is the line. Own the system, or get written, scoped permission. Stop at other people's data. Report privately and give owners time to fix the problem. Practise on platforms built for practice.

**Quiz:** Under the Supreme Court's reading in Van Buren, which act is the clearest case of 'exceeds authorized access'?
A. An employee reads a report that they have permission to read, for a personal reason
B. A user forgets to log out
C. A researcher reads a public security.txt file
D. A logged-in user changes an ID in a URL to open another customer's records that are off-limits to them

*Answer:* D. A logged-in user changes an ID in a URL to open another customer's records that are off-limits to them. The Court tied 'exceeds authorized access' to entering areas of a computer that are off-limits to you, such as files or databases. Reading another customer's records fits this test. Misuse of data that you may see is the case that the Court excluded.

**Quiz:** Which two security.txt fields does RFC 9116 require?
A. Policy and Hiring
B. Contact and Expires
C. Encryption and Canonical
D. Preferred-Languages and Policy

*Answer:* B. Contact and Expires. RFC 9116 says that Contact must always be present. Expires must always be present too, exactly once. The other fields are optional.

## Sources

- [NIST glossary: confidentiality, integrity, availability (FIPS 200)](https://csrc.nist.gov/glossary/term/confidentiality)
- [NIST glossary: vulnerability](https://csrc.nist.gov/glossary/term/vulnerability)
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf)
- [NIST Cybersecurity Framework 2.0 (CSWP 29)](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
- [RFC 1135: The Helminthiasis of the Internet](https://www.rfc-editor.org/rfc/rfc1135)
- [United States v. Morris, 928 F.2d 504 (2d Cir. 1991)](https://static.case.law/f2d/928/cases/0504-01.json)
- [Donn Seeley: A Tour of the Worm](https://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html)
- [Antonakakis et al.: Understanding the Mirai Botnet (USENIX Security 2017)](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf)
- [CISA: Known Exploited Vulnerabilities, criteria and CVE background](https://www.cisa.gov/known-exploited-vulnerabilities)
- [CISA BOD 22-01: Reducing the Significant Risk of Known Exploited Vulnerabilities](https://www.cisa.gov/news-events/directives/bod-22-01-reducing-significant-risk-known-exploited-vulnerabilities)
- [FIRST: CVSS v3.1 Specification Document](https://www.first.org/cvss/v3.1/specification-document)
- [FIRST: CVSS v4.0 Specification Document](https://www.first.org/cvss/v4.0/specification-document)
- [FIRST: Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/)
- [NVD: CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638)
- [Microsoft Security Bulletin MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)
- [CISA: Indicators Associated With WannaCry Ransomware](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware)
- [UK NAO: Investigation, WannaCry cyber attack and the NHS](https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/)
- [Microsoft: How to detect, enable and disable SMBv1, SMBv2 and SMBv3](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3)
- [US House Oversight Committee: The Equifax Data Breach (2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [Testimony of Joseph Blount, Colonial Pipeline, US Senate (8 June 2021)](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/Testimony-Blount-2021-06-08.pdf)
- [CISA advisory AA21-131A: DarkSide Ransomware](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-131a)
- [Hutchins, Cloppert, Amin: Intelligence-Driven Computer Network Defense (Lockheed Martin)](https://www.lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf)
- [MITRE ATT&CK: Frequently Asked Questions](https://attack.mitre.org/resources/faq/)
- [18 U.S.C. 1030 (Computer Fraud and Abuse Act), Cornell LII](https://www.law.cornell.edu/uscode/text/18/1030)
