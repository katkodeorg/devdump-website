# A history of hacking: landmark incidents and what they changed

From blue boxes and the Morris worm to SolarWinds and xz: what happened in each landmark incident, why it worked, what it cost, and the laws, institutions and safer defaults it left behind.

Security · Foundation · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/hacking-history-landmark-incidents

Why it matters: Context course; good entry point and feed material; low employer weight.

Prerequisites: [Security from zero: assets, threats, vulnerabilities and exploits](https://devdump.katkode.com/courses/security-basics.md)

## What you will learn

- Explain the mechanism and root pattern behind landmark incidents from 1960 to 2024
- Explain why in-band control, unpatched services, trusted perimeters and trusted suppliers keep recurring
- Compute how doubling time decides whether people can respond to a worm
- Trace how each incident led to a change in law, institutions, defaults or architecture
- Read an incident report and answer what happened, why it worked, what it cost and what changed
- Choose the defences that fit a new incident by matching it to its historical pattern

## Lesson 1: Why old attacks still matter: five eras, five patterns

Why spend time on a whistle from the 1960s or a worm from 1988? Because the same few mistakes keep coming back with new technology, and the fixes people built after each incident are the defaults you now take for granted: a firewall that is on when Windows installs, email that refuses to open a script, a national team you can report a bug to.

A tiny example. In 1960 a student noticed that the phone network let a caller's sound act as a command to the network. In 2021 a logging library let text inside a log message act as a command to the server. Sixty years apart, the bug has the same shape: **data that the system treats as control**.

This course retells landmark **incidents** (events that actually or potentially harmed the confidentiality, integrity or availability of a system, the CIA triad from *Security from zero*). For each one you will learn four things: **what happened**, **why it worked**, **what it cost**, and **what changed afterwards** in law, institutions or engineering.

Two words recur. NIST's glossary defines a **[worm](https://csrc.nist.gov/glossary/term/worm)** as a self-contained program that can propagate itself through computer networks, and a **[virus](https://csrc.nist.gov/glossary/term/virus)** as malicious software that spreads by modifying other programs or files to include a copy of itself, running when the infected program is opened. So a virus lives inside another file and spreads when that file runs; a worm is a standalone program that copies itself. Some worms, like the email worms in lesson 5, still need a person to open them once.

Everything here is told at the level of court records, government reports and journalism, and when an attacker is named the course says on what evidence: a formal government attribution, an indictment, or press reports that no government has confirmed. Exploit details stay out: the point is the mechanism and the lesson.

**Animation: Five eras of incidents (axis: years after 1955)**
1. 1960 to 1976: phone phreaks control long-distance switches with tones, until the network moves its signalling onto a separate channel (lesson 2).
2. 1986 to 1995: a 75-cent accounting gap exposes a spy, the Morris worm slows thousands of research machines to a halt, and Kevin Mitnick shows how far phone calls and lies can go (lessons 3 and 4).
3. 1999 to 2008: email viruses and self-spreading worms hit millions of ordinary PCs. Vendors respond with blocked attachments, firewalls on by default and automatic updates (lessons 5 to 7).
4. 2010 to 2017: state operations become public (Aurora, Stuxnet, NotPetya) and breaches reach tens of millions of records (Target, OPM) (lessons 8 to 11).
5. 2020 to 2024: attackers go through the software people trust and install: a signed update, a logging library, a file-transfer product, a compression library (lessons 12 and 13).

Across the eras, five root patterns explain most of the incidents in this course:

1. **Control mixed with data**: the system lets input act as an instruction (blue boxes, Log4Shell).
2. **A known flaw left open**: a patch existed but was not installed, or a risky feature was left switched on (the Morris worm's sendmail debug mode, Code Red, Slammer, Conficker, WannaCry).
3. **People tricked**: someone is persuaded to reveal a secret or open a file (Mitnick, ILOVEYOU).
4. **A trusted perimeter**: once inside the network, an intruder is trusted (Aurora, Target, OPM).
5. **A trusted supplier**: the attack arrives through software or a company you rely on (NotPetya, SolarWinds, xz).

The short script below is how this course will keep score. It tags each incident with its main pattern.

```
from collections import Counter

# (incident, year, root pattern) as told in this course
incidents = [
    ("Blue boxes", 1960, "control mixed with data"),
    ("Morris worm", 1988, "known flaw left open"),
    ("Mitnick", 1995, "people tricked"),
    ("ILOVEYOU", 2000, "people tricked"),
    ("Code Red", 2001, "known flaw left open"),
    ("Slammer", 2003, "known flaw left open"),
    ("Conficker", 2008, "known flaw left open"),
    ("Aurora", 2010, "trusted perimeter"),
    ("Target", 2013, "trusted perimeter"),
    ("OPM", 2015, "trusted perimeter"),
    ("NotPetya", 2017, "trusted supplier"),
    ("SolarWinds", 2020, "trusted supplier"),
    ("Log4Shell", 2021, "control mixed with data"),
    ("xz-utils", 2024, "trusted supplier"),
]
for pattern, n in Counter(p for _, _, p in incidents).most_common():
    years = [y for _, y, p in incidents if p == pattern]
    print(f"{pattern:28} {n}  first {min(years)}, latest {max(years)}")

# Output:
# known flaw left open         4  first 1988, latest 2008
# trusted perimeter            3  first 2010, latest 2015
# trusted supplier             3  first 2017, latest 2024
# control mixed with data      2  first 1960, latest 2021
# people tricked               2  first 1995, latest 2000
```
*Real output. The tags are this course's simplification: most incidents mix several patterns (the Morris worm also guessed passwords; NotPetya also used a leaked exploit).*

> **warn:** Hindsight makes every incident look obvious. At the time, the engineers involved were usually competent people working with the knowledge and trade-offs of their day. Read each case asking "what would have had to be true for this to be caught?", not "how could they be so careless?"

> **key:** Each incident in this course is told the same way: what happened, why it worked (which pattern), what it cost, and what changed. The changes are the useful part: they are the controls you will be asked to run and defend.

**Quiz:** A 2021 bug let text written into a log message be treated as an instruction by the logging library. Which 1960s problem has the same root pattern?
A. Phone phreaks guessing operator passwords
B. Mainframe users sharing accounts
C. Blue boxes: a caller's tone on the voice line was taken as a command by the switch
D. Stolen magnetic-stripe cards

*Answer:* C. Blue boxes: a caller's tone on the voice line was taken as a command by the switch. Both let data travelling on the normal channel (a sound on the voice line, text in a log message) act as control. The other options are real problems but different patterns: weak secrets, shared accounts and physical theft.

## Lesson 2: Phone phreaking: when the voice line was also the control line

In the 1950s and 1960s AT&T, the US telephone monopoly (nicknamed Ma Bell), ran the long-distance network with automatic switching machines in each city. Phil Lapsley, a historian of phone hacking, explains in IEEE Spectrum how they talked to each other: **with tones on the same line that carried your voice**. On an idle trunk (a long-distance line between two switches), each end sent a steady **2600 Hz** tone meaning "this line is free". When a call started the tone stopped, and the dialled digits were sent as more tones.

Sending control signals inside the voice channel is called **in-band signalling** (the "band" is the range of audio frequencies the call uses). Its weakness: anything that can make a sound on the line can speak the network's control language.

**Phreaking** (Wikipedia: a sensational spelling of *freak* with the *ph* of *phone*) was the culture of people who explored the phone network this way. Lapsley tells of Ralph Barclay, an 18-year-old first-year student at Washington State University, who in late 1960 found an article in the November 1960 *Bell System Technical Journal*, "Signaling Systems for Control of Telephone Switching". It listed the frequencies the switches used. In Lapsley's account Barclay's key insight was that a 2600 Hz tone sent by the caller reset the **far** switch but not the local one, and the local switch did the billing. Barclay built tone generators; a later, improved one was housed in a metal box that happened to be painted blue, which is where the name **blue box** comes from.

The engineers who published the article had not seen the flaw. As Lapsley puts it, once the hole is explained it looks obvious.

**Animation: In-band signalling, simplified**
1. Idle trunk: each switch sends 2600 Hz to the other, meaning 'this line is free'. The tone travels on the same path voices use.
2. A normal call to a free number: the local switch seizes the trunk, sends the digits as tones, and starts billing for that free call.
3. The flaw: a tone the caller plays into the mouthpiece reaches the far switch, which cannot tell it from a switch's own signal and treats the trunk as free for new instructions.
4. The fix (CCIS, from 1976): switches signal over a separate data link that callers cannot reach. Sounds on the voice line are only sounds.

**Animation: Toy switch: in-band versus out-of-band control**
1. The caller's line carries three sounds. In the in-band switch, every sound is inspected for control meaning.
2. The first sound is speech; the state stays 'call to free number', which is what billing sees.
3. The caller's 2600Hz matches the control token, so the switch resets the trunk. Data has become control.
4. The next sound is taken as routing digits.
5. The out-of-band switch only reads its signalling link, which callers cannot write to. The same sounds change nothing.

**Captain Crunch and the Esquire story.** Phreaks discovered that a toy whistle given away in boxes of Cap'n Crunch cereal (in 1963, according to [Draper's Wikipedia biography](https://en.wikipedia.org/wiki/John_Draper)) produced a 2600 Hz tone. John Draper learned of it and took the nickname Captain Crunch. In October 1971 *Esquire* published Ron Rosenbaum's "Secrets of the Little Blue Box", built largely on interviews with Draper. According to the same biography, the article's notoriety led to Draper's arrest by the FBI in May 1972 on wire fraud charges, and the article led Steve Wozniak, then an engineering student at UC Berkeley, to seek Draper out, bringing a friend, Steve Jobs.

**What changed.** The real fix was architectural. Bell Labs records that in May 1976 a new **Common Channel Interoffice Signaling** (CCIS) system linked a toll office in Madison, Wisconsin to one in Chicago: control messages moved to a separate high-speed data channel shared by many trunks (hence *common channel*: one signalling channel controls many voice channels, as [Wikipedia's article](https://en.wikipedia.org/wiki/Common-channel_signaling) puts it). Users had no path into it. The conversion took years: Wikipedia's [history of the blue box](https://en.wikipedia.org/wiki/Blue_box) notes that by the 1980s switches with separate signalling served almost all major exchanges, leaving only corners of the network open to the trick.

> **key:** In-band signalling fails because whoever can send data can also send commands. The durable fix is to separate the control channel from the data channel so the attacker has no way to reach it. You will meet the same idea as parameterised SQL queries and as never evaluating text found inside log messages.

> **warn:** Filtering out the 2600 Hz tone would have been a weak fix: phreaks used many other tones, and a filter on a shared channel is always a race. Removing the attacker's access to the control channel ended the whole class of trick. That separate channel stayed safe only while outsiders could not reach it: its successor, Signalling System No. 7, was later opened to many carriers worldwide, and attackers who gained that access have used it to track phones and intercept text-message login codes.

**Quiz:** Why did a 2600 Hz tone from a caller fool the far switch?
A. The switch could not tell a caller's tone from another switch's control tone, because both arrived on the same voice path
B. The tone carried a password the switch accepted
C. The tone overloaded the switch's power supply
D. The local switch forwarded it as a data packet

*Answer:* A. The switch could not tell a caller's tone from another switch's control tone, because both arrived on the same voice path. In-band signalling means the control language travels in the same audio band as voices. Nothing marked a tone as coming from a switch rather than a person, so the far switch obeyed it.

**Quiz:** Which change ended blue boxing as a class of attack?
A. Arresting John Draper in 1972
B. Publishing fewer technical journals
C. Adding a louder 2600 Hz tone
D. Moving inter-switch signalling to a separate channel (CCIS) that callers could not reach

*Answer:* D. Moving inter-switch signalling to a separate channel (CCIS) that callers could not reach. Arrests and secrecy did not remove the mechanism; plenty of people knew the frequencies. Out-of-band signalling removed the attacker's access to the control channel entirely.

## Lesson 3: A 75-cent gap and the Morris worm: the 1980s internet learns

By the 1980s, universities and laboratories were connected by networks that later merged into the internet. Users were mostly researchers who knew each other, and security relied on that trust.

**The Cuckoo's Egg, 1986.** Clifford Stoll, an astronomer running computers at Lawrence Berkeley National Laboratory (LBNL) in California, was asked to explain a 75-cent discrepancy in the lab's computer-usage accounting. The lab charged scientists for computer time, and two records of usage did not agree. As told in Stoll's 1989 book *The Cuckoo's Egg* (summarised by [Wikipedia](https://en.wikipedia.org/wiki/The_Cuckoo%27s_Egg_%28book%29) and by Red Hat's *Command Line Heroes* podcast), the gap traced to an account with no billing owner, which led to an intruder. Over months Stoll logged the intruder's sessions, and with the FBI, other US agencies and the West German post office (which ran the phone system there) traced the calls to Markus Hess in Hanover, who was selling what Hess found to the Soviet KGB (Committee for State Security, the USSR's main intelligence and security agency).

Two lessons from Stoll's hunt still define detection work. First, **reconcile records that should agree**: a small mismatch between two independent logs is a signal, not rounding noise. Second, **a decoy can make an intruder reveal themselves**: Stoll created a fictitious project account full of convincing but fake documents (the book's "SDInet"), which Wikipedia notes is known today as a **honeypot** (a system or file that has no legitimate users, so any use of it is suspicious).

Here is the reconciliation idea as code. The accounts and amounts are made up; the shape of the check is the point.

```
# Toy reconciliation: two records of the same computer use should agree.
# Amounts in cents; account names and numbers are made up.
system_log = {"alice": 1250, "bob": 830, "chen": 2115, "hunter": 75}
billing    = {"alice": 1250, "bob": 830, "chen": 2115}   # paying accounts only

gap = sum(system_log.values()) - sum(billing.values())
print("unbilled cents:", gap)
for user, cents in system_log.items():
    if user not in billing:
        print("no billing record for account:", user, cents, "cents")

# Output:
# unbilled cents: 75
# no billing record for account: hunter 75 cents
```
*Real output. The same pattern finds intruders today: compare VPN logins against the HR list of staff, or cloud API usage against what the billing team expects.*

**The Morris worm, 2 November 1988.** You met this case in *Security from zero*: a program written by graduate student Robert T. Morris spread through four doors (a sendmail debug feature, a buffer overflow in the `fingerd` service, trusted-host files and password guessing), and Morris was convicted under the then-new US Computer Fraud and Abuse Act.

Why did a program meant to spread quietly bring machines to a halt? Donn Seeley's analysis, *A Tour of the Worm*, describes a "population control" step: when a worm found another copy on the same machine, the two were supposed to negotiate so that one would exit. But a test at the top of that routine made 1 in 7 copies skip the negotiation and become, in Seeley's word, immortal. Reinfections kept adding copies, each consuming processor time.

**Animation: Copies on one machine after repeated reinfection (simplified)**
1. If population control always worked, every new arrival would negotiate with the resident copy and one would exit: one copy per machine, whatever the arrivals.
2. With 1 in 7 arrivals skipping the negotiation, the expected count is 1 + arrivals/7: 2 after 7, 3 after 14, 6 after 35, 11 after 70. Simplified: the real worm's rules had more cases.

**What changed after Morris.**

- **A coordination centre.** The Software Engineering Institute (SEI) at Carnegie Mellon University records that, in the aftermath of the worm, DARPA (the US Defense Advanced Research Projects Agency) asked it to set up a computer emergency response team, which became the **CERT Coordination Center** (CERT/CC; CERT originally stood for Computer Emergency Response Team). It acts as a neutral third party between vulnerability reporters and vendors, and it helped build a network of more than 50 national incident response teams.
- **Shared response.** RFC 1135, a 1989 retrospective, says the Berkeley and MIT teams exchanged code and fixes over informal networks of system administrators and that the worm was eliminated from most computers within 48 to 72 hours.
- **Law in use.** The conviction showed that the 1986 computer crime law applied to self-spreading code.

**Predict:** A defender sees processor load climb on a machine that has already been cleaned once. Using the 1-in-7 rule, why might cleaning one machine at a time never win while its neighbours stay infected?

*Answer:* Because reinfection keeps arriving from neighbours. Each arrival has a chance of leaving an extra immortal copy, so the count on an exposed machine grows with time. RFC 1135 records that once sites patched the sendmail and fingerd holes the worm was stopped and could not reinfect them: removing the way in, not killing processes, is what stops reinfection.

> **key:** 1980s lessons that still hold: reconcile records that should agree; plant decoys that only an intruder would touch; and when something spreads, close the entry points rather than chasing copies. The worm also produced an institution, CERT/CC, which is why there is now a neutral place to report vulnerabilities.

**Quiz:** Why was a 75-cent accounting difference worth investigating?
A. 75 cents was a large sum of money in 1986
B. Two independent records of the same activity disagreed, and the difference came from an account with no legitimate owner
C. Billing systems never make rounding errors
D. Stoll suspected the KGB from the start

*Answer:* B. Two independent records of the same activity disagreed, and the difference came from an account with no legitimate owner. The value of the gap did not matter; the disagreement between two records that should match did. The unbilled account was the intruder's. Stoll did not know who was behind it until months later.

**Quiz:** What made the Morris worm overload machines it had already infected?
A. It encrypted their disks
B. Its population control let 1 in 7 copies skip the check that should make duplicates exit, so reinfections piled up copies
C. It deliberately deleted system files
D. It sent large amounts of email spam

*Answer:* B. Its population control let 1 in 7 copies skip the check that should make duplicates exit, so reinfections piled up copies. Seeley's analysis: a test made 1 in 7 worms skip population control and become immortal. Repeated reinfection therefore multiplied processes. The worm did not encrypt or delete files.

## Lesson 4: Kevin Mitnick: social engineering and the longest sentence of its day

Kevin Mitnick was the most famous intruder of the early 1990s. The clearest record is the US Department of Justice press release of 9 August 1999, which announced Mitnick's sentence of 46 months in federal prison after a plea agreement.

**What happened**, in the government's words: Mitnick pleaded guilty to four counts of wire fraud, two counts of computer fraud and one count of illegally intercepting a wire communication, for a 2.5-year hacking spree that ended with an arrest in North Carolina in February 1995. Mitnick admitted breaking into computer systems and stealing proprietary software belonging to Motorola, Novell, Fujitsu, Sun Microsystems and other companies, and impersonating employees of victim companies, including Nokia Mobile Phones, to try to obtain software under development.

**Why it worked.** The release lists the tools Mitnick admitted using: **social engineering**, cloned cellular telephones, **sniffer** programs placed on victims' computers, and hacker software. Social engineering is manipulating people into giving access or information, for example by phoning as a colleague who needs a file; it works because staff are trained to be helpful and rarely trained to verify. A sniffer is a program that records network traffic passing a machine, which in that era often included passwords sent in clear text.

The common thread is **identity proven by assertion**: a voice on the phone saying "I'm from engineering" was believed. That is pattern 3 from lesson 1, people tricked.

**Animation: A help-desk reset: believing the caller versus calling back**
1. The caller claims to be an employee and asks for a password reset, giving a phone number for the new password.
2. Vulnerable process: the help desk trusts the claim and delivers the new password to the number the caller supplied. The caller now owns the account.
3. Fixed process: the help desk ignores contact details given on the call and looks up the number already on file.
4. The call-back reaches the real employee, who did not ask for a reset. The request is refused and reported as an attempted impersonation.

```
# Help-desk password reset. Directory data is made up.
DIRECTORY = {"j.ortiz": {"phone": "+1-555-0100", "manager": "k.lee"}}

def reset_vulnerable(user, caller_says_phone):
    # trusts whatever the caller says on this call
    return f"reset {user}, new password read out to {caller_says_phone}"

def reset_fixed(user, caller_says_phone):
    rec = DIRECTORY.get(user)
    if rec is None:
        return "refuse: unknown user"
    # never use contact details supplied by the caller: call back the
    # number already on file and notify the manager out of band
    return (f"call back {rec['phone']} (on file, ignoring {caller_says_phone}); "
            f"notify {rec['manager']}; reset only after callback answers")

print(reset_vulnerable("j.ortiz", "+1-555-0199"))
print(reset_fixed("j.ortiz", "+1-555-0199"))

# Output:
# reset j.ortiz, new password read out to +1-555-0199
# call back +1-555-0100 (on file, ignoring +1-555-0199); notify k.lee; reset only after callback answers
```
*Real output. Why the fix works: the attacker controls everything said on the call, but not the directory or the real employee's phone. Verification goes through a channel the caller cannot reach, the same idea as out-of-band signalling.*

**What it cost, and what the court did.** The release says victims reported millions of dollars in losses (lost licensing fees, delays, research and repairs), but Judge Mariana Pfaelzer ordered restitution of only about USD 4,125, citing Mitnick's limited future earnings. With an earlier 22-month term for cloned phones and supervised-release violations, the combined 68 months was described as the longest sentence given to any computer hacker at that time. On release, three years of supervised release would severely restrict Mitnick's access to computers and work in the computer industry; supporters pointed out that more than four years of that time had been spent in custody before trial, the companies' loss figures were disputed, and Mitnick later worked as a security consultant until his death in 2023.

**What changed.** The case put social engineering into security vocabulary and training. Help-desk call-back rules, verification questions that do not rely on publicly known facts, and logging of every reset are its direct descendants. The modern version of the same attack is the caller who persuades a help desk to reset multi-factor authentication; the course *Phishing, social engineering and email security* covers it in depth.

> **warn:** "We'll train staff not to be fooled" is a weak defence on its own: a skilled caller is persuasive and polite, and the help desk is measured on speed. Build the process so that even a fooled agent cannot complete a reset without the out-of-band check.

> **key:** Social engineering attacks the process, not the person. The fix is a process in which identity is proven through a channel the requester does not control (call-back to a number on file, manager approval, in-person check), and every reset is logged and reviewed.

**Quiz:** A caller passes three knowledge questions (date of birth, manager's name, office location) and asks for a reset. Why is this still weak verification?
A. These facts can often be found or guessed by an outsider, so they prove little; a call-back to a number on file does not depend on what the caller knows
B. Knowledge questions are always encrypted
C. Three questions are too many and annoy staff
D. Managers' names are secret by law

*Answer:* A. These facts can often be found or guessed by an outsider, so they prove little; a call-back to a number on file does not depend on what the caller knows. Birthdays, managers and offices often appear on social media or company sites. Proof should come from something the attacker cannot supply on the call, such as the real employee answering the phone number already on file.

**Quiz:** According to the 1999 Justice Department release, which of these did Mitnick NOT list among the tools used?
A. Social engineering
B. Cloned cellular telephones
C. A self-spreading worm
D. Sniffer programs

*Answer:* C. A self-spreading worm. The plea listed social engineering, cloned cell phones, sniffers and hacker software. Mitnick's intrusions were targeted and hands-on; nothing in the plea describes self-spreading code.

## Lesson 5: Melissa and ILOVEYOU: viruses that used your address book

By the late 1990s millions of office PCs ran Microsoft Word and the Outlook email program. Both could run small programs: **macros** in Word (scripts embedded in a document to automate tasks) and **VBScript** files (Visual Basic Scripting Edition) through the Windows Script Host (WSH, the Windows component that runs script files). Outlook also let programs read the address book and send mail. Put together, a document or attachment could mail itself to everyone you know.

**Melissa, 26 March 1999.** The US Attorney's release on the sentencing of its author, David L. Smith, explains: Smith posted an infected Word document to an internet newsgroup, enticing readers to open it. Once opened, the virus lowered Word's macro security settings, infected documents, and, on computers using Outlook, sent an infected email to the first 50 addresses in the user's address book, with the message "Here is that document you asked for ... don't show anyone else;-)".

Melissa spread so fast because each infection fanned out to 50 more mailboxes, from a sender the recipient knew. Smith acknowledged in a plea agreement that it caused more than USD 80 million in damage, mostly by overloading email servers until networks were shut down. Smith was arrested on 1 April 1999 after a tip from America Online and in May 2002 was sentenced to 20 months in federal prison.

The plot shows the arithmetic of a fan-out of 50, ignoring overlap between address books (real spread was smaller because many people share contacts, but still fast).

**Animation: Mailboxes reached per generation with fan-out f (simplified)**
1. Melissa's fan-out of 50: 50 mailboxes after one generation, 2,500 after two, 125,000 after three (if every recipient opened it and nobody overlapped).
2. With a fan-out of 10, three generations reach 1,000. Throttling how many messages a program may send is one way to slow a mailer.
3. With a fan-out of 2, three generations reach only 8. Limits on automatic sending turn an explosion into a trickle that people can notice.

**ILOVEYOU (the Love Letter worm), 4 May 2000.** CERT/CC's advisory CA-2000-04 describes a VBScript program arriving as an attachment named `LOVE-LETTER-FOR-YOU.TXT.VBS`, subject "ILOVEYOU", body "kindly check the attached LOVELETTER coming from me." When run, it mailed itself through Outlook to every entry in every address book, overwrote files such as `.jpg` and `.js` with copies of itself, and spread over IRC (Internet Relay Chat) and shared drives. It is called a worm because it was a standalone script that mailed copies of itself, even though each copy needed someone to open it. By 8 May CERT/CC had reports from more than 650 sites covering more than 500,000 affected systems.

**Why it worked.** With Windows' "Hide extensions for known file types" setting, many people saw only `LOVE-LETTER-FOR-YOU.TXT` and assumed a harmless text file; the real extension, `.VBS`, meant "run this script". The message came from someone they knew. CERT/CC's advice included disabling Windows Script Host and filtering the attachment at the mail server.

```
# Mail-gateway attachment check. Judge the LAST extension (the one Windows
# uses to decide what runs the file) against an allowlist.
ALLOWED = {"pdf", "txt", "jpg", "png", "docx", "xlsx"}

def verdict(filename):
    parts = filename.lower().split(".")
    last = parts[-1] if len(parts) > 1 else ""
    if last not in ALLOWED:
        return f"BLOCK (.{last} not allowed)"
    if len(parts) > 2:
        return "QUARANTINE (two extensions)"
    return "allow"

for name in ["report.txt", "LOVE-LETTER-FOR-YOU.TXT.vbs",
             "photo.jpg.vbs", "invoice.pdf.txt", "minutes.docx"]:
    print(f"{name:28} {verdict(name)}")

# Output:
# report.txt                   allow
# LOVE-LETTER-FOR-YOU.TXT.vbs  BLOCK (.vbs not allowed)
# photo.jpg.vbs                BLOCK (.vbs not allowed)
# invoice.pdf.txt              QUARANTINE (two extensions)
# minutes.docx                 allow
```
*Real output. The check reads the last extension, which is what decides how Windows opens a file, and uses an allowlist: a new dangerous type is blocked by default instead of waiting to be added to a blocklist.*

**What changed.**

- **Email clients stopped trusting attachments and programs.** A Microsoft Outlook tester, writing in a Microsoft blog about [the history of Outlook attachment security](https://learn.microsoft.com/en-us/archive/blogs/kclemson/the-history-of-attachment-security-in-outlook-part-1-1), describes the response that followed ILOVEYOU: Outlook would simply refuse to open certain file types, would ask the user before a program could read addresses, and showed a dialog with a five-second wait before a program could send mail, so a script could not fire off hundreds of messages.
- **Law.** [Wikipedia's account of ILOVEYOU](https://en.wikipedia.org/wiki/ILOVEYOU) notes that its suspected author, in the Philippines, could not be prosecuted because no law covered the act; the Philippines passed the Electronic Commerce Act (Republic Act 8792) in June 2000, too late to apply retroactively.
- **Prosecution worked where law existed.** Melissa's author was convicted under the US computer fraud statute.

> **warn:** A blocklist of bad extensions (what the 2000 patch began with) needs constant updating and misses new types. Gateways today block by default and allow a short list of needed types, open documents in protected sandboxes, and Microsoft Office now [blocks macros in files from the internet](https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked) by default.

> **key:** Mass mailers exploited trust in three things at once: the sender (a friend's address), the file (a hidden extension) and the program (Outlook let scripts read addresses and send mail). Each fix removed one trust: show real extensions, block executable attachments, and make programs ask before using your address book or sending.

**Quiz:** Why did `LOVE-LETTER-FOR-YOU.TXT.VBS` fool so many people?
A. Its text was encrypted
B. It exploited a buffer overflow when previewed
C. It was digitally signed by Microsoft
D. Windows hid the real extension by default, so it looked like a .TXT file, and it came from a known contact

*Answer:* D. Windows hid the real extension by default, so it looked like a .TXT file, and it came from a known contact. Hidden extensions showed only LOVE-LETTER-FOR-YOU.TXT, and the sender was a friend whose machine was infected. Opening it ran a script; no memory-corruption bug was needed.

**Quiz:** Melissa sent itself to 50 contacts. Which control from the post-2000 Outlook changes most directly slows that kind of spread?
A. Asking the user before a program reads the address book, and a forced wait before each programmatic send
B. Encrypting the mailbox at rest
C. A longer password for Outlook
D. Disabling spell checking

*Answer:* A. Asking the user before a program reads the address book, and a forced wait before each programmatic send. Melissa and ILOVEYOU used Outlook's programming interface to collect addresses and send mail. Prompts and delays on those actions break the automatic fan-out.

## Lesson 6: Code Red, Slammer and Blaster: worms faster than people

Between 2001 and 2003 three worms showed that unpatched internet-facing services could be taken over faster than any person could respond. All three used **buffer overflows** (the memory bug from *Security from zero*) in Microsoft services for which patches already existed.

**Code Red, July 2001.** Microsoft bulletin MS01-033 (18 June 2001) fixed a buffer overflow in the IIS (Internet Information Services) web server's indexing extension, reported by the security company eEye. CAIDA (the Center for Applied Internet Data Analysis) records that a first version spread from 12 July with a fixed random-number seed, so every copy scanned the same address list. On 19 July a version with a random seed appeared, and more than 359,000 computers were infected in under 14 hours, peaking at more than 2,000 new hosts a minute. CAIDA notes the name came from eEye's analysts, who were drinking Code Red Mountain Dew while working through the night, and because the worm defaced pages with "Hacked by Chinese".

**Slammer (also called Sapphire), 25 January 2003.** David Moore and colleagues' paper *Inside the Slammer Worm* and their CAIDA report on its spread call it the fastest worm in history: it doubled the infected population about every 8.5 seconds, infected more than 90 percent of vulnerable hosts within 10 minutes and reached at least 75,000 hosts. Its 376 bytes of code fitted in a single 404-byte UDP packet (UDP, the User Datagram Protocol, sends packets with no handshake), aimed at Microsoft SQL Server's resolution service on UDP port 1434. Because one packet was enough, each infected machine sent as fast as its network allowed, over 55 million scans per second in total after about three minutes.

It carried no destructive payload, yet the paper reports cancelled airline flights, ATM failures and disrupted 911 emergency terminals, just from network overload. Microsoft had published the fix, bulletin [MS02-039](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2002/ms02-039), on 24 July 2002, six months earlier, and advised blocking port 1434 at firewalls.

**Animation: Infected hosts over time for a given doubling time (simplified)**
1. Slammer-like doubling every 8.5 s: the curve saturates within a few minutes. A person reading an alert would arrive after the network was already full.
2. Blaster-like doubling of about 9 minutes (from Bailey and colleagues' Blaster study): after an hour only about a hundred hosts, so the line still looks flat here, yet it saturates in roughly two and a half hours, still faster than most change processes.
3. Code Red's doubling of about 37 minutes (Moore and colleagues' Slammer paper): within one hour the infected count is still small. Slower worms leave a window for blocking and patching. Simplified: real worms slow as bandwidth fills.

```
import math

def minutes_to_reach(hosts, doubling_seconds):
    # pure doubling from one host, ignoring saturation (simplified)
    doublings = math.log2(hosts)
    return doublings, doublings * doubling_seconds / 60

for name, hosts, dbl in [("Code Red v2", 359_000, 37 * 60),
                         ("Slammer", 75_000, 8.5)]:
    d, m = minutes_to_reach(hosts, dbl)
    print(f"{name:12} {d:4.1f} doublings  {m:6.1f} minutes")

# Output:
# Code Red v2  18.5 doublings   682.8 minutes
# Slammer      16.2 doublings     2.3 minutes
```
*Real output. Pure doubling gives Code Red about 11.4 hours to 359,000 hosts, close to CAIDA's 'less than 14 hours', and Slammer about 2.3 minutes to 75,000. The model ignores saturation and network limits.*

**Blaster, August 2003.** Microsoft bulletin [MS03-026](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2003/ms03-026), first posted on 16 July 2003, fixed a buffer overflow in the Windows RPC (Remote Procedure Call) interface on TCP port 135. Bailey, Cooke, Jahanian, Watson and Nazario's study *The Blaster Worm: Then and Now* reports a doubling time of about nine minutes early on, at least 100,000 infected Windows systems, and that Microsoft reported that its removal tool cleaned 8 million infected computers in January 2004, months after the patch.

**What changed.**

- On 15 January 2002, after Code Red and other outbreaks, Bill Gates emailed every Microsoft employee making **Trustworthy Computing** the company's highest priority: "when we face a choice between adding features and resolving security issues, we need to choose security."
- **Secure by default.** In Windows XP Service Pack 2 (2004), [Microsoft's documentation](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-xp/bb457029%28v=technet.10%29) says Windows Firewall was enabled by default on all network connections; in earlier XP versions the built-in firewall was off unless a wizard turned it on.

> **warn:** "We patch monthly" did not save anyone from Slammer: the patch was six months old. What matters is whether the patch is actually installed on every exposed system, and whether services that need not face the internet (SQL Server's port 1434, Windows RPC) are reachable at all.

> **key:** At internet speed, the defence has to be in place before the worm arrives: patches installed, unneeded services unreachable, firewalls on by default, and automatic updates for machines without an administrator. Human response time is measured in minutes; Slammer finished in about ten.

**Quiz:** Why did Slammer spread roughly 250 times faster than Code Red?
A. It used a more severe vulnerability
B. It targeted more popular software
C. One UDP packet was enough to infect, so each machine sent packets as fast as its bandwidth allowed instead of waiting for TCP handshakes
D. It exploited weak passwords

*Answer:* C. One UDP packet was enough to infect, so each machine sent packets as fast as its bandwidth allowed instead of waiting for TCP handshakes. The paper explains Slammer's scanner was limited only by bandwidth because a single UDP packet carried the whole worm. TCP-based worms like Code Red spend time waiting for each connection to be set up.

**Quiz:** Slammer's patch had been available for six months. Which change most directly stops a repeat of that situation for home PCs, which have no administrator?
A. Publishing bulletins more often
B. Automatic updates and a firewall that is on by default
C. Teaching users to read bulletins
D. Larger hard drives

*Answer:* B. Automatic updates and a firewall that is on by default. Home users rarely read bulletins. Defaults that install fixes and block unsolicited inbound connections protect people who never configure anything, which is why XP SP2 turned the firewall on.

## Lesson 7: Conficker: the botnet that made the industry organise

A **botnet** ([NIST](https://csrc.nist.gov/glossary/term/botnet): from *robot* and *network*) is a set of infected computers that one controller can command remotely. To receive commands, infected machines must find their controller, and defenders can cut that link by taking the controller's address away.

**Conficker, from November 2008.** Microsoft released bulletin [MS08-067](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2008/ms08-067) on 23 October 2008 for a critical bug in the Windows Server service that allowed remote code execution through a crafted RPC request. [SRI International's analysis](https://www.csl.sri.com/users/vinod/papers/Conficker/) records that Conficker began using it to scan and infect in late November, about a month later. Variant B, from late December, added copying itself to USB drives with an `autorun.inf` file (so it ran when a drive was inserted) and guessing passwords on network shares from a list of over 240 common passwords. SRI counted more than 4.7 million IP addresses (addresses, not the same as machines) affected by variant A and 6.7 million by B. The Conficker Working Group's report says nearly everyone places the peak above five million machines.

**Why it was hard to stop.** Instead of a few fixed control addresses, Conficker used a **domain generation algorithm** (DGA): every day each infected PC computed a list of pseudo-random domain names from the date and tried them for updates. The attacker only needed to register one name on the list; defenders had to block or register all of them. The Working Group's report gives the numbers: early versions generated 250 domains a day, across five top-level domains (TLDs, the last part of a name such as `.com` or `.cn`) for variant A and eight for variant B. From 1 April 2009 variant C generated 50,000 a day across more than 100 TLDs, and tried 500 of them. Variant C also added a peer-to-peer channel, so infected machines could pass updates to each other without any domain at all; blocking names slowed the botnet but could not cut it off completely.

**Animation: Domains defenders had to cover each day**
1. Variants A and B: 250 domains a day, over five TLDs (A) and then eight (B). Registering them all ahead of the attacker was already, in the report's words, an unprecedented effort.
2. Variant C, from 1 April 2009: 50,000 a day across more than 100 TLDs, including many country registries that had never worked together.
3. Each C machine tried only 500 of the 50,000, but defenders could not know which 500, so all had to be covered. The attacker's cost stayed at one registration.

**What the defenders built.** The **Conficker Working Group** (CWG) was an informal coalition of Microsoft, ICANN (the Internet Corporation for Assigned Names and Numbers, which coordinates domain names), domain registries, antivirus vendors and academic researchers. They pre-registered or blocked the generated domains so infected machines could not reach their controller. ICANN told the report's authors it was the first time it had been asked to waive registration fees for security reasons, and it later created a formal process for registries facing such threats.

The report is candid about the outcome: the group saw its biggest failure as the inability to clean infected computers, and millions of A and B infections remained when it was written.

```
import math
from collections import Counter

def entropy(label):
    # Shannon entropy in bits per character of the first DNS label
    counts = Counter(label)
    return -sum(c / len(label) * math.log2(c / len(label)) for c in counts.values())

# DNS queries seen by a resolver; the odd ones are made-up examples
queries = ["mail.google.com", "intranet.example.org", "wikipedia.org",
           "qxkvhzwptb.ws", "jzbmyrcxlq.cn", "microsoft.com"]
for q in queries:
    label = q.split(".")[0]
    h = entropy(label)
    flag = "  <- review" if h > 3.0 and len(label) >= 8 else ""
    print(f"{q:22} {h:4.2f}{flag}")

# Output:
# mail.google.com        2.00
# intranet.example.org   2.50
# wikipedia.org          2.64
# qxkvhzwptb.ws          3.32  <- review
# jzbmyrcxlq.cn          3.32  <- review
# microsoft.com          2.95
```
*Real output. A defender's first look for DGA traffic: random-looking names have higher character entropy. It is only a hint (many legitimate names look random and some DGAs use dictionary words), so in practice it is combined with failed lookups and threat intelligence.*

**What changed.** Beyond the coordination model, Conficker hastened the end of a default. [Computerworld reported in June 2011](https://www.computerworld.com/article/1440578/windows-xp-vista-autorun-update-reduces-malware-infections-by-82-2.html) that Microsoft had offered an update in February 2011, later delivered automatically, that stopped USB drives on Windows XP and Vista from offering to run programs when inserted (Windows 7 already behaved this way). Microsoft's own figures, quoted there, showed infections by AutoRun-abusing malware falling by 62 percent on XP SP3 and 82 percent on Vista SP2 since January 2011.

> **key:** Conficker showed both sides of collective defence: an industry coalition could deny a botnet its control channel at internet scale, but cleaning millions of unmanaged PCs was beyond it. Patching (MS08-067 was a month old) and removing risky defaults (AutoRun) would have prevented most infections.

**Quiz:** Why did a DGA make Conficker expensive to fight?
A. It encrypted the domain names
B. It used IP addresses instead of names
C. It changed the Windows registry
D. Defenders had to block or register every generated name each day, while the attacker needed to register only one

*Answer:* D. Defenders had to block or register every generated name each day, while the attacker needed to register only one. The asymmetry is the point: 50,000 names a day for defenders against one registration for the attacker. Which 500 a given machine tried was unpredictable, so partial coverage was not enough.

**Quiz:** The Working Group called which outcome its biggest failure?
A. Being unable to remediate (clean) infected computers, so millions of infections remained
B. Missing the 1 April 2009 deadline
C. Failing to get ICANN involved
D. Failing to identify that MS08-067 was the bug

*Answer:* A. Being unable to remediate (clean) infected computers, so millions of infections remained. The domain blocking largely denied the main control channel, and ICANN did take part. But blocking the control channel left the infections in place on millions of machines.

## Lesson 8: 2010: Operation Aurora and Stuxnet bring state operations into view

Until 2010 most public incidents were worms, viruses and criminals. Two disclosures that year made **state-sponsored operations** (attacks run or backed by a government's intelligence or military services) a public, named reality.

**Operation Aurora.** On 12 January 2010 Google's chief legal officer, David Drummond, wrote on Google's official blog that in mid-December Google had detected a highly sophisticated and targeted attack on its corporate infrastructure originating from China that resulted in the theft of intellectual property. At least twenty other large companies in the internet, finance, technology, media and chemical sectors had been similarly targeted. A primary goal appeared to be the Gmail accounts of Chinese human rights activists; Google believed only two accounts were accessed, and only account information and subject lines.

**Why it worked.** [Wired's Kim Zetter reported](https://www.wired.com/2010/01/operation-aurora/) that the attackers used a previously unknown hole in Internet Explorer: employees visited a malicious website and their browsers were exploited to install malware silently. Microsoft fixed it in bulletin [MS10-002](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-002) (21 January 2010, CVE-2010-0249) and thanked Google, Adobe, McAfee and others for details of limited, targeted attacks. The antivirus company McAfee named the campaign **Operation Aurora** because the malware referred to a file folder named "Aurora" on an attacker's computer. Wired reported that at least 34 companies were said to have been targeted, with source code a major aim.

The structural lesson was about the network. Once one employee's laptop was compromised, it sat **inside** the corporate network, which trusted it. That is pattern 4, the trusted perimeter.

**Animation: Perimeter trust versus checking every request**
1. A malicious page exploits the browser on an employee laptop that is already inside the firewall.
2. Perimeter model: being inside the network is the credential. The compromised laptop reaches the source code server directly.
3. After Aurora, Google's BeyondCorp design removed the privileged intranet: every request goes through an access proxy that checks the user and the device's state.
4. A device flagged as unhealthy is refused even with a valid login. The attacker must now defeat the device check too, and every request is logged.

```
# Who may open the source-code server? Request data is made up.
def perimeter(req):
    return req["network"] == "corporate"          # inside = trusted

def per_request(req):
    return (req["user_ok"]                          # strong login, right role
            and req["device_managed"]               # known, patched device
            and req["device_healthy"])              # no alert on this device

requests = [
    {"who": "engineer, managed laptop", "network": "corporate",
     "user_ok": True, "device_managed": True, "device_healthy": True},
    {"who": "phished laptop, malware", "network": "corporate",
     "user_ok": True, "device_managed": True, "device_healthy": False},
    {"who": "engineer at home", "network": "internet",
     "user_ok": True, "device_managed": True, "device_healthy": True},
]
for r in requests:
    print(f"{r['who']:26} perimeter={perimeter(r)!s:5} per-request={per_request(r)}")

# Output:
# engineer, managed laptop   perimeter=True  per-request=True
# phished laptop, malware    perimeter=True  per-request=False
# engineer at home           perimeter=False per-request=True
```
*Real output. The perimeter rule lets the compromised laptop in and keeps the honest engineer at home out; the per-request rule gets both right, because it checks the user and the device on every request rather than the network location.*

**What changed after Aurora.** Google went public and named the attack's origin. Google Cloud later wrote that, [in the aftermath of Aurora](https://cloud.google.com/blog/topics/public-sector/accelerating-governments-zero-trust-journey), it decided remote access through VPNs was not sustainable and began BeyondCorp. The 2014 paper *BeyondCorp: A New Approach to Enterprise Security* (Rory Ward and Betsy Beyer, USENIX ;login:) describes removing the requirement for a privileged intranet and moving corporate applications to the internet behind per-request checks. This became the template for **zero trust** architecture (no request is trusted because of where on the network it comes from; each is checked for user and device; NIST Special Publication 800-207 of 2020 is the standard definition), taught in depth in the course *Security architecture and zero trust*.

**Stuxnet.** On 17 June 2010 the antivirus company VirusBlokAda reported new malware that spread using a flaw in how Windows handles shortcut (.lnk) files, for example on USB drives. The security company Symantec's *W32.Stuxnet Dossier* explains its final goal: to reprogram industrial control systems by modifying code on programmable logic controllers (PLCs, the small computers that run machinery), and to hide those changes from the operators. It used several previously unknown Windows vulnerabilities, carried drivers signed with a valid certificate belonging to Realtek Semiconductor, and by late September 2010 about 100,000 hosts were infected, roughly 60 percent of them in Iran.

Ralph Langner, an industrial control system security researcher, later tied Stuxnet's payload to the uranium enrichment centrifuges at Natanz, Iran; it is widely reported to have been a joint US and Israeli operation, which neither government has acknowledged. The course *Industrial control system and OT security* walks through its controller code and how it replayed normal sensor readings to operators. For this history, three consequences matter:

- **Cyber operations could cause physical damage**, not just steal data.
- **Air gaps are not a guarantee**: in Symantec's likely scenario, the last hop to the isolated programming computers was a USB drive carried by a person.
- **Industrial security became its own field**, with its own standards (IEC 62443, and NERC CIP for the North American power grid) and teams.

> **warn:** "It came from a nation state, so nothing could have stopped it" is a common excuse. Aurora still needed an unpatched browser and a flat internal network; Stuxnet most likely relied on removable media to reach isolated engineering computers. Sophisticated attackers raise the bar for detection, but basic controls still remove paths.

> **key:** Aurora showed that a perimeter fails the moment one inside device is compromised, which led to per-request, device-aware access (zero trust). Stuxnet showed that code can break machines and that isolated networks are reached by people carrying media.

**Quiz:** In the perimeter model, why did one compromised laptop matter so much?
A. Laptops have more storage than servers
B. Being inside the corporate network was treated as proof of trust, so the laptop could reach internal systems such as source code servers
C. The firewall forwarded all traffic to attackers
D. Browsers store every password in plain text

*Answer:* B. Being inside the corporate network was treated as proof of trust, so the laptop could reach internal systems such as source code servers. The perimeter model checks where a request comes from, not who and what is making it. Once the attacker controlled an inside device, internal services accepted it. Per-request user and device checks close that gap.

**Quiz:** Which statement about Stuxnet is supported by Symantec's dossier?
A. It mainly stole credit card data
B. It was found in 2015
C. Its goal was to reprogram PLCs and hide the changes from operators
D. It only spread through email attachments

*Answer:* C. Its goal was to reprogram PLCs and hide the changes from operators. The dossier states the final goal was reprogramming industrial control systems by modifying PLC code and hiding the changes. It spread largely by USB and local networks and was reported in June 2010.

## Lesson 9: Target, Sony and OPM: breaches that reached boardrooms and governments

Between 2013 and 2015 three breaches showed the scale and kinds of harm an intrusion could cause: stolen payment data, a destroyed corporate network, and the personal secrets of millions of government employees.

**Target, 2013.** The US Senate Commerce Committee's staff report *A "Kill Chain" Analysis of the 2013 Target Data Breach* records that Target confirmed on 19 December 2013 that some 40 million credit and debit card accounts were exposed, for cards used in its US stores between 27 November and 18 December, and on 10 January 2014 that personal information for up to 70 million customers was also stolen. The attackers reportedly entered with credentials stolen from Fazio Mechanical Services, a heating, ventilation and air-conditioning (HVAC) contractor that had remote access to Target's network for billing and contracts, then installed malware on point-of-sale (POS, the checkout terminals) systems.

**Why it worked.** The report lists missed chances: a vendor with weak security had network access; the network let attackers move from vendor-facing systems to the payment terminals; and Target's FireEye intrusion-detection system raised urgent alerts when the malware was installed, but the security team, according to a Bloomberg Businessweek report cited by the Senate staff, did not act on them. The course *Network attacks and defences* covers the segmentation side in depth.

**Sony Pictures, November 2014.** An FBI agent's 2018 criminal complaint against Park Jin Hyok, a North Korean programmer, describes how on 24 November 2014 Sony Pictures Entertainment employees saw a "Hacked By #GOP" screen (GOP stood for "Guardians of Peace"). The complaint notes the group also targeted people associated with the release of Sony's film *The Interview*. Malware sent to employees (spear phishing: phishing aimed at specific people) had given access; the attackers stole films and confidential data, and a **wiper** (malware meant to destroy data rather than steal it) "effectively rendered thousands of computers inoperable". The complaint ties the same group, which private researchers call the Lazarus Group, to the 2016 USD 81 million Bangladesh Bank theft and to WannaCry.

**Animation: Records taken (millions), from reports cited in this lesson**
1. Target: 40 million payment cards and up to 70 million customer records (Senate Commerce staff report).
2. OPM: 21.5 million people in background-investigation records (OPM, via NPR) and 4.2 million personnel files of current and former employees (Wired).
3. And about 5.6 million fingerprint images. Unlike a card, a fingerprint or a clearance questionnaire cannot be reissued. Size is not the only measure of harm.

**OPM, 2015.** The US Office of Personnel Management runs background investigations for federal security clearances. Brendan Koerner's account in Wired describes a network engineer noticing on 15 April 2015 a beacon-like signal to a look-alike domain, `opmsecurity.org`, which led to hidden malware. Investigators traced the earliest intrusion to an OPM credential issued to a contractor; US intelligence officials called China the leading suspect, but the government made no formal attribution. The attackers took background-check data, personnel files of 4.2 million people and about 5.6 million fingerprint images. [NPR reported](https://www.npr.org/sections/thetwo-way/2015/07/09/421502905/opm-21-5-million-social-security-numbers-stolen-from-government-computers) OPM's figure of 21.5 million people affected in the background-investigation databases, including 1.8 million non-applicants, mainly applicants' spouses and cohabitants.

**What changed.**

- **Federal identity.** In June 2015 the White House ran a 30-day **Cybersecurity Sprint** focused on basic hygiene; Wired reports federal use of smartcards for **multi-factor authentication** (MFA: proving identity with something besides a password) rose by more than 70 percent during it.
- **Sanctions as a response.** On 2 January 2015 the [US Treasury announced sanctions](https://home.treasury.gov/news/press-releases/jl9733) on North Korean government entities under a new executive order, citing the Sony attack.
- **Board-level attention.** Target's breach, explicitly analysed by a Senate committee, made third-party access and alert handling board-level questions; Target's chief executive resigned in May 2014, and the US move to chip (EMV) cards, with its October 2015 liability shift, gained urgency.

```
import csv, io

# Export of remote-access accounts (made-up rows)
export = """user,type,mfa,last_login_days
a.kim,employee,smartcard,1
b.ross,employee,none,3
vendor-hvac,contractor,none,40
c.diaz,contractor,smartcard,2
svc-backup,service,none,0
"""
for row in csv.DictReader(io.StringIO(export)):
    if row["mfa"] != "none":
        continue
    if row["type"] == "service":
        action = "no interactive logins; allow only from backup host"
    elif row["type"] == "contractor":
        action = "HIGH: enforce MFA now; idle " + row["last_login_days"] + " days"
    else:
        action = "enforce MFA"
    print(f"{row['user']:12} {action}")

# Output:
# b.ross       enforce MFA
# vendor-hvac  HIGH: enforce MFA now; idle 40 days
# svc-backup   no interactive logins; allow only from backup host
```
*Real output, made-up rows. A first audit after Target and OPM: list every remote-access account without MFA. Contractor and vendor accounts come first; service accounts cannot do MFA, so restrict where they can be used instead.*

> **warn:** A DHS official told Congress, as [Ars Technica reported](https://arstechnica.com/tech-policy/2015/06/encryption-would-not-have-helped-at-opm-says-dhs-official/), that encryption "would not have helped" at OPM: the attackers had valid credentials, so their queries returned decrypted data (encryption at rest still protects stolen disks and backups). What helps is MFA on every remote login, limiting what each account can read, and acting on alerts. The *Data security* course covers this case.

> **key:** Target and OPM both began with a third party's credentials and both had warnings that went unanswered. The lasting changes were about identity: MFA for everyone who logs in remotely, tight scoping of vendor access, and an alert process that someone actually owns.

**Quiz:** Target's FireEye system alerted when the attackers' data-exfiltration malware was installed. What does the Senate staff report's account say went wrong?
A. The alerts were never generated
B. FireEye was turned off for the holidays
C. The alerts fired, but the security team did not act on them
D. The alerts went to Fazio Mechanical

*Answer:* C. The alerts fired, but the security team did not act on them. The report, citing Bloomberg Businessweek, says urgent alerts triggered with each installation but the team neither reacted nor allowed automatic deletion. Detection without response is the gap.

**Quiz:** Why is the OPM fingerprint theft arguably worse than a card theft of similar size?
A. A card can be cancelled and reissued, but a fingerprint and the personal history in a clearance file cannot be changed
B. Fingerprints are worth more on criminal markets
C. Fingerprints were stored unencrypted
D. Card thefts are never reported

*Answer:* A. A card can be cancelled and reissued, but a fingerprint and the personal history in a clearance file cannot be changed. Harm depends on what was taken, not only how many records. Card numbers are replaced routinely; biometrics and clearance histories are permanent and useful to an intelligence service for years.

## Lesson 10: Leaks: Snowden, the Shadow Brokers and keeping bugs secret

Two leaks a few years apart changed how people thought about intelligence agencies and software security: one exposed what the US National Security Agency (NSA) collected, the other released the NSA's hacking tools.

**Edward Snowden, 2013.** In June 2013 Edward Snowden, a former NSA contractor, carried out what the US House Intelligence Committee's [2016 review](https://documents.theblackvault.com/documents/defenseissues/hpsci_snowden_review_-_unclass_summary_-_final.pdf) calls the largest and most damaging public release of classified information in US intelligence history, removing more than 1.5 million classified documents. The committee found Snowden had obtained colleagues' credentials through misleading means, abused access as a systems administrator, and began unauthorised mass downloading in July 2012. In the committee's view it is mainly an **insider threat** case (harm from someone with legitimate access), covered in depth in the course *Identity governance and privileged access management*.

**What changed for the internet.** In the months after the first publications, the IETF (Internet Engineering Task Force, which writes internet protocol standards) discussed pervasive monitoring at its November 2013 plenary, and in May 2014 published [RFC 7258](https://www.rfc-editor.org/rfc/rfc7258), *Pervasive Monitoring Is an Attack*: a best current practice stating that such monitoring should be mitigated in the design of IETF protocols where possible. Encrypting traffic by default became an explicit design goal, and in June 2015 the USA FREEDOM Act ended the NSA's bulk collection of US phone records under Section 215 of the Patriot Act.

**The Shadow Brokers, 2017.** On 14 April 2017 a group calling itself the Shadow Brokers, which had been leaking stolen tools since August 2016, released a set of working exploits that, as [Microsoft's security team wrote in June 2017](https://web.archive.org/web/20221114162711/https://www.microsoft.com/en-us/security/blog/2017/06/16/analysis-of-the-shadow-brokers-release-and-mitigation-with-windows-10-virtualization-based-security/), were soon used to build the wormable malware WannaCry. WannaCry, which broke out on 12 May 2017, was ransomware that spread itself as a worm using EternalBlue, an exploit for a Windows SMBv1 bug; Europol counted more than 200,000 victims in at least 150 countries, including hospitals in England's National Health Service. The exploit was public, and Microsoft's fix MS17-010 had been released on 14 March. The script below lays out the dates.

```
from datetime import date

patch = date(2017, 3, 14)          # Microsoft MS17-010
events = {"Shadow Brokers leak": date(2017, 4, 14),
          "WannaCry": date(2017, 5, 12),
          "NotPetya": date(2017, 6, 27)}
for name, d in events.items():
    print(f"{name:20} {d}  day {(d - patch).days} after the patch")

# Output:
# Shadow Brokers leak  2017-04-14  day 31 after the patch
# WannaCry             2017-05-12  day 59 after the patch
# NotPetya             2017-06-27  day 105 after the patch
```
*Real output. Each event found many organisations still unpatched. NotPetya (next lesson) arrived more than three months after the fix.*

**Animation: 2017, in days after Microsoft's MS17-010 patch**
1. Day 0, 14 March 2017: Microsoft publishes MS17-010, fixing the SMBv1 bugs.
2. Day 31: the Shadow Brokers publish exploits, including EternalBlue. A patch exists, but now so does free attack code.
3. Day 59 WannaCry and day 105 NotPetya both spread with EternalBlue among other methods.
4. Day 246, 15 November 2017: the US government publishes the charter of its Vulnerabilities Equities Process, the rules for deciding whether to tell a vendor about a bug or keep it.

**The equities question.** When a government agency finds a new vulnerability it faces a trade-off: tell the vendor so everyone is protected, or keep it secret to use for intelligence. The [charter](https://trumpwhitehouse.archives.gov/sites/whitehouse.gov/files/images/External%20-%20Unclassified%20VEP%20Charter%20FINAL.PDF) of the US **Vulnerabilities Equities Process** (VEP), published on 15 November 2017, describes exactly that balance: whether to disseminate the information to the vendor "in the expectation that it will be patched", or temporarily restrict it for national security and law enforcement purposes. Restricted vulnerabilities are reassessed each year.

The leaked tools made the cost of the second choice concrete: a vulnerability kept secret can be stolen, and then everyone running that software is exposed at once.

**Predict:** A government team holds an exploit for an unpatched bug in software that hospitals use. Using the 2017 events, what is the risk of keeping it secret that a simple 'only we know about it' argument misses?

*Answer:* That it may not stay secret. Tools can be stolen or leaked, as in 2017, and then attackers get a working exploit for software that defenders cannot patch because the vendor was never told. Reporting gives the vendor time to fix it; secrecy bets everyone's safety on the secret holding.

> **key:** Leaks change risk calculations. Snowden's disclosures pushed internet standards towards encryption by default (RFC 7258). The Shadow Brokers showed that withheld vulnerabilities can escape, which is why governments now publish their rules for disclosure (the VEP charter) and why defenders treat every critical patch as if exploit code will appear soon, starting with the bugs on CISA's Known Exploited Vulnerabilities catalog (2021).

**Quiz:** What does the 2017 VEP charter mainly govern?
A. Export controls on encryption software
B. How CVE numbers are assigned
C. Bug bounty payments to researchers
D. Whether the US government discloses a newly found vulnerability to the vendor or temporarily keeps it for intelligence and law enforcement use

*Answer:* D. Whether the US government discloses a newly found vulnerability to the vendor or temporarily keeps it for intelligence and law enforcement use. The charter describes balancing equities between dissemination to the vendor (so it gets patched) and temporary restriction for national security purposes, with annual review of restricted items. CVE numbering is run by the CVE Program.

**Quiz:** MS17-010 was released on 14 March 2017. Why did WannaCry still find so many victims 59 days later?
A. The patch did not fix EternalBlue
B. Many organisations had not installed it, and the leak had made a working exploit freely available
C. WannaCry used a different, unpatched bug
D. Microsoft withdrew the patch in April

*Answer:* B. Many organisations had not installed it, and the leak had made a working exploit freely available. MS17-010 fixed the bug EternalBlue used. The gap between patch release and installation is where the damage happened, made worse because the leak handed attackers a free, reliable exploit.

## Lesson 11: NotPetya: a wiper delivered as a software update

**What happened.** On 27 June 2017 destructive malware spread across Ukraine and then the world. CISA's alert TA17-181A states that its delivery mechanism was M.E.Doc, Ukrainian tax-accounting software: attackers had backdoored M.E.Doc's development environment as early as 14 April 2017, and the malware arrived through the software's update process. Because the code resembled an earlier criminal ransomware called Petya but was a different program, researchers named it **NotPetya**.

It displayed a ransom note, but [analysts at Kaspersky, a Russian antivirus company, concluded](https://securelist.com/expetrpetyanotpetya-is-a-wiper-not-ransomware/78902/) the attackers could not decrypt victims' disks even if paid: it was a **wiper** (malware meant to destroy data) pretending to be ransomware. [ESET's analysis](https://www.welivesecurity.com/2017/06/30/telebots-back-supply-chain-attacks-against-ukraine/) of the same campaign reached the same conclusion about its disk-encryption code.

**Why it spread so far.** CISA lists the methods. The first and, in most cases, most effective was a modified version of **Mimikatz** (a tool that reads Windows login credentials from memory; its author, researcher Benjamin Delpy, released it publicly in May 2011 to show Microsoft the problem, and named it from the French slang *mimi*, cute, so 'cute cats', as [Wired reports](https://www.wired.com/story/how-mimikatz-became-go-to-hacker-tool/)) to steal users' credentials, then use them with standard Windows administration tools (WMIC, the Windows Management Instrumentation Command Line, and PsExec, a Microsoft Sysinternals utility) to run on other machines. It also used the leaked EternalBlue and EternalRomance exploits against unpatched SMBv1. So **patched machines fell too**, whenever a stolen administrator credential worked on them. The courses *Windows for security* and *Privilege escalation and lateral movement* explain why credentials stay in memory and how to limit their reuse.

**Animation: Why patching alone did not stop NotPetya (toy network)**
1. The update channel the accounting team trusts delivers the malware to one PC. No vulnerability on the PC was needed.
2. Exploit only: the leaked SMB exploit works on the unpatched PC and nowhere else. If this were the only method, patching would have contained it.
3. Exploit plus stolen credentials: an admin password shared across machines opens the patched PC, the file server and the domain controller (the server that runs Windows logins for the whole organisation).
4. Only lab-pc survives: patched and with its own unique password, it offers neither door. Toy model; the real malware also scanned networks and used other tricks.

```
# Toy network: who can be reached from the accounting PC that took the update?
hosts = {  # name: (patched?, accepts the shared admin password?)
    "acct-pc": (False, True), "pc-2": (True, True), "pc-3": (False, True),
    "file-srv": (True, True), "dc-1": (True, True), "lab-pc": (True, False),
}
links = {"acct-pc": ["pc-2", "pc-3", "file-srv"], "pc-2": ["dc-1"],
         "pc-3": ["lab-pc"], "file-srv": ["dc-1"], "dc-1": [], "lab-pc": []}

def spread(use_credentials):
    hit, todo = {"acct-pc"}, ["acct-pc"]
    while todo:
        for nxt in links[todo.pop()]:
            patched, shared_pw = hosts[nxt]
            if nxt not in hit and (not patched or (use_credentials and shared_pw)):
                hit.add(nxt); todo.append(nxt)
    return sorted(hit)

print("exploit only:      ", spread(False))
print("exploit + creds:   ", spread(True))

# Output:
# exploit only:       ['acct-pc', 'pc-3']
# exploit + creds:    ['acct-pc', 'dc-1', 'file-srv', 'pc-2', 'pc-3']
```
*Real output. Same search as the diagram: credentials, not the exploit, decide how far the damage reaches. Unique local administrator passwords (for example set by Microsoft LAPS, the Local Administrator Password Solution) and fewer machines where admins log in shrink the second list.*

**What it cost.** Andy Greenberg's account in Wired names victims including the shipping giant Maersk, the drug maker Merck, FedEx's European subsidiary TNT Express, Saint-Gobain, Mondelez and Reckitt Benckiser, and quotes a White House assessment of more than USD 10 billion in total damages. Maersk rebuilt 4,000 servers and 45,000 PCs in about ten days; its recovery depended on one domain controller that happened to survive in an office in Ghana. The course *Incident response and digital forensics* uses Maersk's recovery as a worked example.

**What changed.**

- **Attribution.** On 15 February 2018 the [UK government stated](https://www.gov.uk/government/news/foreign-office-minister-condemns-russia-for-notpetya-attacks) that the Russian military was responsible, saying the attack masqueraded as a criminal enterprise but was principally meant to disrupt, with primary targets in Ukraine's financial, energy and government sectors.
- **Supply-chain thinking.** A trusted update channel was the way in, three years before SolarWinds.
- **Recovery planning.** Maersk's recovery hinged on one domain controller that survived by luck, a lesson for keeping offline, tested copies of identity systems as well as data.

> **warn:** "It looked like ransomware, so paying would have restored our data" was wrong here. Kaspersky showed the attackers could not decrypt the disks. Classify destructive incidents by what the code does, not by what the ransom screen says.

> **key:** NotPetya combined three patterns: a trusted supplier's update, a known flaw left open (EternalBlue) and reusable administrator credentials. Patching stopped only one of them. Unique credentials, segmentation and offline backups, including of the identity system, decided who recovered.

**Quiz:** In the toy network, the domain controller was fully patched. Why was it still taken?
A. Stolen administrator credentials that were valid on it let the malware log in and run normally, with no exploit needed
B. The patch for MS17-010 did not install correctly
C. Domain controllers cannot be patched
D. The update server attacked it directly

*Answer:* A. Stolen administrator credentials that were valid on it let the malware log in and run normally, with no exploit needed. Credential reuse is independent of patching. CISA describes Mimikatz-based credential theft plus WMIC or PsExec as the first and usually most effective method.

**Quiz:** NotPetya showed a ransom note. What did Kaspersky's analysis conclude?
A. Paying the ransom always restored files
B. The malware only encrypted backup files
C. The attackers could not decrypt victims' disks even after payment, so it behaved as a wiper
D. It decrypted files after 30 days

*Answer:* C. The attackers could not decrypt victims' disks even after payment, so it behaved as a wiper. Kaspersky found the installation ID needed for decryption was not usable for recovery, so it was a wiper pretending to be ransomware.

## Lesson 12: SolarWinds and Log4Shell: what you install and what you import

Lesson 11 showed an update channel used as a weapon against one country. In December 2020 the same idea reached thousands of organisations through a widely used IT product, and a year later a bug in a free logging library reached millions of systems. Both are **supply chain** incidents: the weakness lies in software you obtained from someone else and trusted.

**SolarWinds, 2020.** SolarWinds sells Orion, software that monitors and manages IT networks and therefore runs with wide access inside them. In December 2020 the security company FireEye (its post now lives on [Google Cloud's Mandiant blog](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)) published that it had found a global intrusion campaign gaining access through **trojanised** updates to Orion (a Trojan horse, after the wooden horse of Greek legend, is a program with a useful-looking function that hides a malicious one, as [NIST](https://csrc.nist.gov/glossary/term/trojan_horse) defines it). Multiple backdoored updates were **digitally signed** by SolarWinds and posted to its update site from March to May 2020. After a dormant period of up to two weeks, the backdoor, which FireEye named SUNBURST, contacted attacker infrastructure, starting with a DNS lookup of a subdomain of an attacker-controlled domain.

**Animation: SolarWinds: trust flowing down a signed update (simplified)**
1. Normal flow: code is built, signed by the vendor and pushed as an update. Customers trust the signature because it proves the update came from the vendor.
2. The attacker gets into the build process. The backdoor is added before signing, so the signature is valid: it proves origin, not innocence.
3. Up to about 18,000 customers may have downloaded affected versions between March and June 2020 (SolarWinds' CEO to NPR). After a quiet period, installed copies beacon out.
4. The attackers chose a small set for hands-on follow-up: the CEO estimated about 100 companies and about a dozen government agencies.

**Response and what changed.** On 13 December 2020 CISA issued [Emergency Directive 21-01](https://www.cisa.gov/news-events/directives/ed-21-01-mitigate-solarwinds-orion-code-compromise) ordering US federal agencies to immediately disconnect or power down affected SolarWinds Orion products; on 15 April 2021 the US government formally attributed the campaign to Russia's Foreign Intelligence Service (SVR). On 12 May 2021 [Executive Order 14028](https://bidenwhitehouse.archives.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/), *Improving the Nation's Cybersecurity*, required agencies to adopt multi-factor authentication and encryption within 180 days, directed them to plan for **zero trust architecture**, called for guidance under which software suppliers give purchasers a **Software Bill of Materials** (SBOM: a list of the components inside a product), and created a **Cyber Safety Review Board** (CSRB) to review major incidents.

The course *Software supply chain security* covers the build compromise in depth. (The customer estimates in the diagram come from SolarWinds' chief executive, speaking to [NPR](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack).)

**Log4Shell, December 2021.** Log4j is a free Java logging library maintained by the Apache Software Foundation (ASF) and built into thousands of applications. The CSRB's first report reconstructs the timeline: on 24 November 2021 a security engineer from Alibaba Cloud reported to the ASF that Log4j's **JNDI lookup** feature (JNDI, the Java Naming and Directory Interface, lets Java look up objects by name, including from remote servers) could be abused; on 9 December the engineer told the ASF that the vulnerability was already being discussed publicly on WeChat, a Chinese messaging platform. The flaw, CVE-2021-44228, let text inside a logged message make Log4j fetch and run code from a remote server: lesson 1's pattern, data treated as control. The course *Server-side attacks: SSRF, deserialization, XXE and file handling* covers the mechanism; the [Apache Log4j security page](https://logging.apache.org/log4j/2.x/security.html) lists affected and fixed versions.

The board's conclusion was blunt: Log4j is an "endemic vulnerability", and vulnerable instances will remain in systems "for many years to come, perhaps a decade or longer", largely because organisations could not quickly find every copy.

```
# Inventory rows: (application, component, version). Made-up data.
inventory = [
    ("billing-api", "log4j-core", "2.14.1"),
    ("search",      "log4j-api",  "2.14.1"),   # API jar alone is not affected
    ("reports",     "log4j-core", "2.17.2"),
    ("legacy-crm",  "log4j-core", "2.15.0"),
]

def v(s):
    return tuple(int(x) for x in s.split("."))

# Java 8+ line (Apache Log4j security page and CVE records):
# CVE-2021-44228 fixed in 2.15.0, but that fix was incomplete
# (CVE-2021-45046, critical, fixed in 2.16.0); last follow-up fixed in 2.17.1
for app, comp, ver in inventory:
    if comp != "log4j-core":
        status = "not affected (no log4j-core)"
    elif v(ver) < (2, 15, 0):
        status = "CRITICAL: CVE-2021-44228, upgrade"
    elif v(ver) < (2, 16, 0):
        status = "CRITICAL: CVE-2021-45046, upgrade"
    elif v(ver) < (2, 17, 1):
        status = "upgrade: later Log4j CVEs"
    else:
        status = "ok"
    print(f"{app:12} {comp:11} {ver:7} {status}")

# Output:
# billing-api  log4j-core  2.14.1  CRITICAL: CVE-2021-44228, upgrade
# search       log4j-api   2.14.1  not affected (no log4j-core)
# reports      log4j-core  2.17.2  ok
# legacy-crm   log4j-core  2.15.0  CRITICAL: CVE-2021-45046, upgrade
```
*Real output, made-up inventory. With an SBOM per application this is a five-minute query; without one, teams spent weeks searching servers. Java 8+ thresholds (Apache security page, CVE records): 2.15.0 for CVE-2021-44228, 2.16.0 for CVE-2021-45046 (2.15.0 was incomplete), 2.17.1 for CVE-2021-44832.*

**A board that came and went.** The CSRB published reviews of Log4j, the `Lapsus$` extortion group and a 2023 Microsoft cloud intrusion. In January 2025, [Cybersecurity Dive reported](https://www.cybersecuritydive.com/news/dhs-disbands-advisory-board-csrb/737976/), the acting Homeland Security secretary ended the memberships of all DHS advisory committees, leaving in question the board's investigation of hacks of US telecom companies attributed to a group called Salt Typhoon. Institutions created after incidents last only as long as someone keeps funding and staffing them.

> **warn:** A valid digital signature does not mean software is safe. It proves who published it and that it was not altered afterwards. If the attacker is inside the publisher's build, the malicious code is signed along with everything else, as with SolarWinds.

> **key:** SolarWinds attacked what you install (a trusted vendor's build), Log4Shell lived in what you import (a free library inside other products). The responses were inventory (SBOMs), verifiable builds (SLSA, Sigstore signing and NIST's Secure Software Development Framework), least privilege for powerful tools like network monitors, and review boards that turn incidents into public lessons.

**Quiz:** Why did SolarWinds customers' signature checks not catch the backdoor?
A. The attackers stole and used a fake certificate
B. Customers had turned off signature checks
C. Orion updates are never signed
D. The backdoor was inserted during the vendor's own build, before signing, so the update carried SolarWinds' valid signature

*Answer:* D. The backdoor was inserted during the vendor's own build, before signing, so the update carried SolarWinds' valid signature. Signatures prove origin and integrity after signing. FireEye found the trojanised updates were digitally signed by SolarWinds because the code was added inside the build process.

**Quiz:** Why did the CSRB call Log4j an 'endemic vulnerability'?
A. Because no patch was ever released
B. Because the library is embedded in so many products that vulnerable copies will persist for years, perhaps a decade or longer
C. Because it only affected one country
D. Because Java cannot be updated

*Answer:* B. Because the library is embedded in so many products that vulnerable copies will persist for years, perhaps a decade or longer. Fixed versions came out within days. The problem was finding and updating every embedded copy across countless products, which is why the board expected vulnerable instances to remain for many years.

## Lesson 13: MOVEit and xz: mass extortion and the backdoor that almost shipped

Two recent cases show where the supply chain story went next: a criminal group turning one product's bug into thousands of breaches, and a patient attacker who nearly placed a backdoor in a core piece of Linux.

**MOVEit Transfer, 2023.** MOVEit Transfer, from Progress Software, is a **managed file transfer** product (software companies use to exchange large files with partners). CISA and the FBI's [joint advisory AA23-158A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a) states that, beginning on 27 May 2023, the Cl0p ransomware gang (also tracked as TA505) exploited a previously unknown **SQL injection** vulnerability (CVE-2023-34362), a bug where input is treated as part of a database command: pattern 1 again. Internet-facing MOVEit servers were infected with a web shell named LEMURLOOT, which was used to steal data from the underlying databases.

**Why it mattered.** Cl0p did not encrypt anything. It stole data from many organisations at once and threatened to publish it: **extortion without encryption**, unlike the ransomware of the same years that locked files, such as the May 2021 attack that shut down Colonial Pipeline, a major US fuel pipeline, for several days. File-transfer servers are attractive because they concentrate sensitive files from many partners in one internet-facing place. [Emsisoft](https://www.emsisoft.com/en/blog/44123/unpacking-the-moveit-breach-statistics-and-analysis/), an antivirus company that tracked public disclosures, counted 2,773 affected organisations and about 95.8 million individuals as of 28 June 2024. The course *Injection: when data becomes code* walks through the bug class and this case.

**The xz-utils backdoor, 2024.** XZ Utils is a compression library and tool found on most Linux systems. Its library, liblzma, was loaded by the OpenSSH server (sshd) on Debian, Ubuntu, Fedora and other Linux distributions that patch sshd to link the systemd library, which in turn links liblzma. So code in liblzma could affect remote logins.

**Animation: xz-utils: a backdoor years in the making (months from January 2021)**
1. Late 2021 to 2022: an account named Jia Tan sends useful patches. In 2022 other new accounts pressure the long-time maintainer, Lasse Collin, to move faster and share the work.
2. March 2023: Jia Tan tags and builds their first release (5.4.2). By then they share maintainership, as the public timeline compiled by software engineer Russ Cox documents.
3. February and March 2024: releases 5.6.0 and 5.6.1, whose release tarballs (source archives, not the public git tree) contain the backdoor's trigger. Debian unstable and Fedora pre-releases (Rawhide, the Fedora 40 beta) pick them up.
4. 28 and 29 March 2024: Andres Freund investigates slow SSH logins, finds the backdoor and reports it. CISA publishes an alert on 29 March and Debian rolls the package back.

**What happened.** Russ Cox's timeline describes how, over more than two years, the account "Jia Tan" became a diligent contributor and then a maintainer, while other new accounts pressured Lasse Collin about slow progress. Lasse Collin's own [incident page](https://tukaani.org/xz-backdoor/) states the facts plainly: XZ Utils 5.6.0 and 5.6.1 release tarballs contain a backdoor, and they were created and signed by Jia Tan. Cox summarises the effect: the backdoor watched for hidden commands at the start of an SSH session, giving unauthenticated remote code execution to whoever held the attacker's key.

**How it was caught.** [LWN reports](https://lwn.net/Articles/967192/) that software engineer Andres Freund noticed that failed SSH logins were taking a lot of CPU time while micro-benchmarking, and tracked the cause back to liblzma. Cox's timeline records the public disclosure on 29 March 2024. [CISA told users](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094) to downgrade to an uncompromised version such as 5.4.6 and to hunt for malicious activity.

```
# Check the xz version string a host reports. The two sample strings are
# what `xz --version` prints; the first line names the xz version.
BACKDOORED = {"5.6.0", "5.6.1"}    # CVE-2024-3094 (CISA, 29 March 2024)

def check(version_output):
    first = version_output.splitlines()[0]        # "xz (XZ Utils) 5.6.1"
    version = first.split()[-1]
    if version in BACKDOORED:
        return f"{version}: affected, downgrade or update per your distro"
    return f"{version}: not one of the backdoored releases"

print(check("xz (XZ Utils) 5.6.1\nliblzma 5.6.1"))
print(check("xz (XZ Utils) 5.4.5\nliblzma 5.4.5"))

# Output:
# 5.6.1: affected, downgrade or update per your distro
# 5.4.5: not one of the backdoored releases
```
*Real output. A fleet check a defender could run on 29 March 2024. `xz --version` prints the xz version at the end of its first line, the format the script parses.*

> **warn:** "Open source is safe because many eyes review it" did not hold: the trigger was only in release tarballs, which few people compare against git, and the payload hid in binary test files. It was caught by one engineer chasing a performance anomaly, not by review.

> **key:** MOVEit showed that one internet-facing product bug can become thousands of data breaches, with no encryption needed for extortion. xz showed a supply chain attack through maintainers themselves. Defences: inventory and fast patching of edge products (file-transfer, VPN and gateway appliances were favourite targets in 2023 and 2024), and for open source, funding and supporting maintainers, comparing release archives with source, and investigating oddities. The course *Software supply chain security* has two lessons on xz.

**Quiz:** Why could reviewers reading the xz git repository miss the backdoor's trigger?
A. The trigger was present in the release tarballs built by Jia Tan, not in the public git tree
B. The repository was private
C. Git hides files larger than 1 MB
D. The code was written in assembly

*Answer:* A. The trigger was present in the release tarballs built by Jia Tan, not in the public git tree. Lasse Collin's page says the 5.6.0 and 5.6.1 release tarballs contain the backdoor, created and signed by Jia Tan. Release archives routinely contain generated build files not in git, so a modified one did not stand out.

**Quiz:** What made the MOVEit campaign 'extortion without encryption'?
A. Cl0p encrypted files but did not ask for money
B. MOVEit encrypted the files itself
C. Victims paid before any data was taken
D. Cl0p stole data through the SQL injection and web shell and threatened to publish it, without encrypting victims' systems

*Answer:* D. Cl0p stole data through the SQL injection and web shell and threatened to publish it, without encrypting victims' systems. The advisory describes data theft through the LEMURLOOT web shell. The leverage was the threat of publication, so backups alone could not help.

## Lesson 14: What the incidents changed: laws, institutions and safer defaults

Step back from the individual cases. Most incidents in this course were followed by one or more lasting changes, of four kinds:

- **Law or courts**: convictions that showed a law applied (Morris, Melissa's author), sentences (Mitnick), new laws (the Philippine Electronic Commerce Act after ILOVEYOU), government attribution and sanctions (Sony, NotPetya), executive orders (14028 after SolarWinds), and breach-notification rules (California's 2003 law, the GDPR's 72-hour notice from 2018, the SEC's 2023 four-business-day disclosure rule).
- **New institutions**: CERT/CC after Morris, the Conficker Working Group, the Cyber Safety Review Board.
- **Safer defaults**: Outlook blocking script attachments, Windows Firewall on by default, AutoRun off for USB drives, Office blocking internet macros, MFA for federal staff.
- **Architecture**: out-of-band signalling after blue boxes, per-request access (BeyondCorp) after Aurora.

**Animation: Which kind of change followed each incident (this course's reading)**
1. Each row is an incident, each column a kind of change described in this course. A filled cell means that kind of change followed. This is a teaching summary, not a complete history.
2. Safer defaults cluster in the mass-internet era (ILOVEYOU to Conficker): vendors learned that most users never change settings, so the default is the security.
3. Architecture changes are rarest but most durable: separating the control channel (CCIS) and removing network-location trust (BeyondCorp) ended whole classes of attack rather than single techniques (for signalling, only while outsiders could not reach the separate channel).
4. xz has no filled cell: as told here, the response was patching and debate about supporting maintainers. Not every incident produces a lasting change, which is why near misses deserve study.

```
from statistics import median

# (incident, year, change it is tied to in this course, year of change)
pairs = [
    ("Morris worm",    1988, "CERT/CC created",               1988),
    ("ILOVEYOU",       2000, "Philippine E-Commerce Act",     2000),
    ("ILOVEYOU",       2000, "Outlook attachment blocking",   2000),
    ("Code Red",       2001, "Trustworthy Computing memo",    2002),
    ("Blaster",        2003, "XP SP2 firewall on by default", 2004),
    ("Conficker",      2008, "AutoRun off for USB (XP/Vista)", 2011),
    ("Aurora",         2010, "BeyondCorp paper",              2014),
    ("OPM",            2015, "Cybersecurity Sprint",          2015),
    ("Shadow Brokers", 2017, "VEP charter published",         2017),
    ("SolarWinds",     2020, "Executive Order 14028",         2021),
]
lags = [c - i for _, i, _, c in pairs]
print("lags in years:", lags)
print("median lag:", median(lags), "years; longest:", max(lags))

# Output:
# lags in years: [0, 0, 0, 1, 1, 3, 4, 0, 0, 1]
# median lag: 0.5 years; longest: 4
```
*Real output. Years between an incident and the change this course ties to it. Fast responses are usually rules and patches; deeper changes to defaults and architecture (AutoRun, BeyondCorp) take years because they break existing habits and products.*

**Five questions to ask of any new incident.** The patterns from lesson 1 become a checklist you can apply to tomorrow's news:

1. Is some input being treated as an instruction? (blue boxes, Log4Shell, MOVEit)
2. Was a fix available but not installed, or a needless service exposed? (Slammer, Conficker, WannaCry)
3. Was a person persuaded to do something? (Mitnick, ILOVEYOU)
4. Did being inside the network or holding one credential grant too much? (Aurora, Target, OPM, NotPetya)
5. Did it arrive through a supplier, update or dependency? (NotPetya, SolarWinds, xz)

Most incidents answer yes to two or three. Each yes points to a family of defences you have now seen in action.

**Predict:** A new incident report says: attackers phoned a company's IT help desk pretending to be an employee, got the employee's multi-factor authentication reset, logged in to a VPN and moved from there to the virtualisation servers. Which of the five questions does it answer yes to?

*Answer:* Question 3 (a person persuaded: the help desk, as in Mitnick's era) and question 4 (one credential plus being on the network gave access to critical servers, as at Target and OPM). The defences follow: call-back verification for resets, MFA that resists phishing (FIDO2 security keys or passkeys), and per-request access with segmentation so a VPN login does not reach the hypervisors.

**Practice.** History is learned by reading primary sources. Pick one incident and read its original report end to end: CISA's advisories (for example [AA23-158A on MOVEit](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a)), the [CERT/CC history](https://www.sei.cmu.edu/history-of-innovation/fostering-growth-in-professional-cyber-incident-management/) or the CSRB's Log4j review, and write down the four answers this course uses: what happened, why it worked, what it cost, what changed. For hands-on investigation of incidents in a legal lab, [Blue Team Labs Online](https://blueteamlabs.online/) offers free investigation challenges, and [CyLab Security Academy](https://cylabacademy.org/) from Carnegie Mellon teaches the fundamentals behind them. Only practise on systems you own or are explicitly allowed to test.

> **key:** Incidents changed security through four channels: law, institutions, defaults and architecture. Defaults and architecture protect people who never read a bulletin, so they matter most. When you meet a new incident, ask the five questions, then ask which of the four channels should change.

**Quiz:** Which kind of change protected the most people who never read a security bulletin?
A. Criminal convictions
B. New review boards
C. Safer defaults such as firewalls on by default, blocked script attachments and AutoRun turned off
D. Government attribution statements

*Answer:* C. Safer defaults such as firewalls on by default, blocked script attachments and AutoRun turned off. Convictions and boards matter, but defaults act on every machine automatically. Most home users never configured anything, so turning protections on by default reached them directly.

**Quiz:** An attacker gets a vendor's support account, signs in remotely, and reaches payment terminals because the network is flat. Which earlier case does this most resemble, and which defence fits?
A. Slammer; block UDP 1434
B. Target; MFA and tight scoping for vendor access plus segmentation of payment systems
C. Melissa; attachment filtering
D. Stuxnet; USB control

*Answer:* B. Target; MFA and tight scoping for vendor access plus segmentation of payment systems. Target's attackers used an HVAC contractor's credentials and reached point-of-sale systems. Vendor accounts with MFA and only the access they need, plus a segmented payment network, address both steps.

## Sources

- [Phil Lapsley: Phreaking out Ma Bell (IEEE Spectrum)](https://spectrum.ieee.org/tech-history/cyberspace/phreaking-out-ma-bell)
- [Nokia Bell Labs: Common Channel Interoffice Signaling, an overview](https://www.nokia.com/bell-labs/publications-and-media/publications/common-channel-interoffice-signaling-an-overview)
- [Red Hat Command Line Heroes: Invisible Intruders (Clifford Stoll)](https://www.redhat.com/en/command-line-heroes/season-9/invisible-intruders)
- [Donn Seeley: A Tour of the Worm](https://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html)
- [SEI: Fostering growth in professional cyber incident management (CERT/CC)](https://www.sei.cmu.edu/history-of-innovation/fostering-growth-in-professional-cyber-incident-management/)
- [RFC 1135: The Helminthiasis of the Internet](https://www.rfc-editor.org/rfc/rfc1135)
- [US DOJ (1999): Kevin Mitnick sentenced to nearly four years (archived)](https://web.archive.org/web/20001213003500/http://www.usdoj.gov/criminal/cybercrime/mitnick.htm)
- [US DOJ (2002): Creator of Melissa computer virus sentenced](https://www.justice.gov/archive/criminal/cybercrime/press-releases/2002/melissaSent.htm)
- [SEI: 2000 CERT Advisories (CA-2000-04 Love Letter Worm)](https://insights.sei.cmu.edu/library/2000-cert-advisories/)
- [CAIDA: Analysis of the Code-Red worm](https://www.caida.org/archive/code-red/)
- [Moore et al.: Inside the Slammer Worm (IEEE Security and Privacy)](https://cseweb.ucsd.edu/~savage/papers/IEEESP03.pdf)
- [Bailey et al.: The Blaster Worm: Then and Now](https://vhosts.eecs.umich.edu/fjgroup/pubs/blaster-ieeesp.pdf)
- [Wired: Bill Gates' Trustworthy Computing memo (2002)](https://www.wired.com/2002/01/bill-gates-trustworthy-computing/)
- [Conficker Working Group: Lessons Learned (2010)](https://cyberwar.nl/d/Conficker_Working_Group_Lessons_Learned_17_June_2010_final.pdf)
- [Google: A new approach to China (12 January 2010)](https://googleblog.blogspot.com/2010/01/new-approach-to-china.html)
- [Symantec: W32.Stuxnet Dossier](https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en)
- [US Senate Commerce: A Kill Chain Analysis of the 2013 Target Data Breach](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883)
- [Wired: Inside the Cyberattack That Shocked the US Government (OPM)](https://www.wired.com/2016/10/inside-cyberattack-shocked-us-government/)
- [FBI criminal complaint: United States v. Park Jin Hyok (Sony, 2018)](https://www.justice.gov/opa/press-release/file/1092091/download)
- [CISA TA17-181A: Petya ransomware (NotPetya)](https://www.cisa.gov/news-events/alerts/2017/07/01/petya-ransomware)
- [Wired: The Untold Story of NotPetya](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [Mandiant: SolarWinds supply chain attack uses SUNBURST backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor/)
- [Cyber Safety Review Board: Review of the December 2021 Log4j Event](https://www.cisa.gov/sites/default/files/publications/CSRB-Report-on-Log4-July-11-2022_508.pdf)
- [Russ Cox: Timeline of the xz open source attack](https://research.swtch.com/xz-timeline)
