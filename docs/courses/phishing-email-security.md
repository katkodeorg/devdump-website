# Phishing, social engineering and email security

People are the most attacked surface. Learn persuasion levers, phishing types, how SMTP mail moves, SPF, DKIM and DMARC, header triage, lookalike domains, AiTM, passkeys and BEC.

Security · Foundation · 14 lessons · about 160 minutes · https://devdump.katkode.com/courses/phishing-email-security

Why it matters: People are the most attacked surface: phishing mechanics, SPF, DKIM, DMARC and business email compromise.

Prerequisites: [How networks work, seen by an attacker and a defender](https://devdump.katkode.com/courses/networking-for-security.md)

## What you will learn

- Explain which persuasion levers a lure pulls, and which process rules remove their power
- Trace an email through SMTP and MX records, and distinguish the envelope-from, the header From and the display name
- Read SPF, DKIM and DMARC records, and predict the DMARC verdict for a message
- Triage a reported message from its raw headers, and trust only the results from your own server
- Recognise lookalike and homoglyph domains, malicious links and attachment tricks
- Explain why AiTM phishing beats codes and push prompts but does not beat passkeys
- Describe how BEC and invoice fraud work, and the controls and SOC workflow that stop them

## Lesson 1: Why people are the most attacked surface

Picture a company with patched servers, a firewall and encrypted disks. An attacker who wants its money does not need a software bug. They send one email to the person who pays invoices: "Our bank details changed, please use the new account for this month." If that person believes the email, the money leaves through the company's own payment process. That process works fully.

That attack is **social engineering**. Social engineering means getting a person to do something that helps the attacker. Examples are to reveal a password, open a file, approve a login or send money. The attacker manipulates what the person believes, rather than breaking a machine.

**Phishing** is social engineering delivered by a message. The message is an email, text or call that pretends to come from someone trusted, so that the target hands over something valuable. The name started as "fishing" for passwords on America Online (AOL) in the mid-1990s. Koceilah Rekouche wrote the AOL hacking tool AOHell. In a 2011 paper, Rekouche recalls that the group called the trick "fishing". The group changed the spelling to "phishing" in AOHell, which began automating the trick in January 1995.

Why aim at people? A patch fixes a server bug once, for every user. Nobody can patch a person's willingness to help a colleague, obey a boss or hurry before a deadline. Every employee with an inbox is a door.

**Animation: One email, five steps to a loss**
1. The attacker only needs to reach an inbox. Email is open by design: anyone on the Internet can send a message to any address.
2. The person acts: clicks a link and types a password, opens an attachment, or simply replies. This is the step social engineering targets.
3. The action converts to access: a stolen password, malware running on the laptop, or a conversation the attacker controls.
4. Access converts to the goal: money wired, data stolen, or ransomware. Defences can break the chain at any arrow, not only at the person.
5. Where defenders cut the chain: filtering stops delivery, phishing-resistant logins make stolen passwords useless, payment checks stop the wire. Later lessons cover each.

How big is the problem? The FBI's **IC3** (Internet Crime Complaint Center) is the FBI unit that collects cybercrime reports from victims. IC3 publishes yearly totals. In its 2025 report, "phishing/spoofing" was among the most reported crime types, with 191,561 complaints.

**BEC** (business email compromise) means tricking a business into paying the wrong party by email. Lesson 13 covers BEC. In the same report, BEC had 24,768 complaints, but USD 3,046,598,558 in reported losses.

**Animation: IC3 2025: many phishing reports, few but costly BEC losses**
1. Complaints in thousands. Phishing is reported about eight times as often as BEC, because almost everyone receives it.
2. Reported losses in millions of USD. BEC losses (about 3,047) dwarf the losses filed under phishing itself (about 216).
3. Loss per complaint in thousands of USD: about 1.1 for phishing and 123.0 for BEC, roughly 109 times more. Phishing is usually the door; the loss lands later.

Read these numbers with care. IC3 counts only what victims report. Also, one incident can sit in several categories. For example, a phish that steals a mailbox password and ends in a fake invoice often counts as BEC. Read the numbers as a lower bound and as a picture of where money goes, not as a precise census.

Throughout this course you will read real messages as data. Below is the raw text of a tiny email, in the format that **RFC 5322** defines. An RFC (Request for Comments) is a numbered document in the Internet's official technical series, which includes its standards. The IETF (Internet Engineering Task Force) publishes many RFCs. RFC 5322 is the one that defines the email message format. The lines before the blank line are **header fields**. The rest is the **body**.

```
From: "Accounts Payable" <ap@supplier.example>
To: pat@corp.example
Subject: Updated bank details for invoice 4471
Date: Tue, 10 Mar 2026 09:02:11 +0000
Message-ID: <77f1@supplier.example>

Hi Pat, our bank changed. Please pay invoice 4471
to the new account in the attached letter today.
```
*Five header fields, a blank line, then the body. Nothing in this format proves who wrote the message. Every header is plain text that the sender typed.*

> **key:** The one thing to remember: phishing attacks a decision, not a machine. So defences come in three kinds:
> 
> - Stop the message from arriving.
> - Make the action harmless if the person takes it. One example is passkeys, which are logins that only work on the real site (lesson 12).
> - Make the final step need a second check, for example a call to the supplier on a known number.

> **warn:** Common misconception: "only careless people fall for phishing". The UK NCSC (National Cyber Security Centre) notes that people click for many reasons. Some reasons are situational, such as being busy and stressed. The NCSC also notes that blaming people does not work. Blame also stops people from reporting mistakes, and those reports are the signal defenders need most.

**Quiz:** A company patches every server within a day of each release. Why does that not reduce its phishing risk much?
A. Phishing only works against unpatched browsers
B. Patching makes email filters less accurate
C. Phishing manipulates a person into using legitimate access, so no software flaw needs to exist
D. Phishing only targets home users, not companies

*Answer:* C. Phishing manipulates a person into using legitimate access, so no software flaw needs to exist. A phish succeeds when a person types a password, approves a prompt or sends money through a normal process. Every step uses working software as designed, so patch speed barely matters. Malicious attachments can add a software exploit, but many phish need none.

**Quiz:** IC3 2025 shows about 191,561 phishing complaints and 24,768 BEC complaints. But BEC losses are about 14 times larger. What best explains this difference?
A. Phishing is often the entry step, while BEC is where large wire transfers are lost
B. BEC victims exaggerate their losses
C. Phishing has stopped causing any losses
D. BEC complaints are counted in a different currency

*Answer:* A. Phishing is often the entry step, while BEC is where large wire transfers are lost. Phishing is the common first step: it steals passwords or opens conversations. BEC is the step that makes money, and a single fraudulent wire transfer can move millions. The categories overlap, so the totals are a rough picture, not exact accounting.

## Lesson 2: The persuasion levers every lure pulls

Try this message: "This is Dana (CEO). I need gift cards for a client before my 3 pm meeting, keep it quiet, I will pay you back." The message uses no technology at all. When it works, it works because it presses on shortcuts that every person uses to decide quickly.

Robert Cialdini is a social psychologist who has studied compliance for decades. Cialdini groups these shortcuts into principles of persuasion. Cialdini's site lists seven:

- **reciprocity**: we repay what we were given.
- **scarcity**: we want what is running out.
- **authority**: we follow credible experts and bosses.
- **consistency**: we act in line with what we already said or did.
- **liking**: we say yes to people we like or who resemble us.
- **social proof**: we copy what others like us do.
- **unity**: we favour people we see as part of our group.

Frank Stajano and Paul Wilson studied street scams from the victims' side. Stajano is a security researcher at the University of Cambridge. Wilson is a performer on the BBC programme *The Real Hustle*, who recreated street scams on camera. In a 2009 Cambridge technical report, they drew seven principles from those scams. Three map directly onto phishing:

- **Social compliance**: "society trains people not to question authority". So people obey a fake police officer, IT technician or CEO.
- **Time**: under time pressure, people switch to a decision strategy with less reasoning. Phishing's "urgency" is the time principle.
- **Distraction**: attention goes to the prize or the threat. Meanwhile, the person does not check the details that would expose the trick.

Their point for engineers: these behaviours are not individual failings. They are stable behaviour, so engineers must design systems around them.

**Animation: Which levers do common lures pull?**
1. Rows are real lure styles, columns are levers. A 1 means the lure leans on that lever. Most lures combine two or three.
2. Authority: the CEO wire request and the fake IT help desk call both borrow a boss or expert's standing. In the Twitter 2020 case (next lesson), callers claimed to be internal IT.
3. Urgency (Stajano and Wilson's time principle): deadlines like 'expires in 2 hours' push people into fast, shallow decisions.
4. Scarcity and reciprocity: 'only 3 seats left' and 'here is a free gift card, just fill the survey' create a feeling of loss or debt.
5. Social proof: 'your colleagues have already signed' makes compliance feel normal. The shared-document lure uses it with liking.

```
From: "IT Service Desk" <servicedesk@corp-it.example>   # authority: IT
Subject: [Action required] Password expires in 2 hours   # urgency

Hi Pat,                                                  # liking: uses your name
Your password expires at 11:00 today. 1,204 colleagues   # social proof
have already moved to the new sign-in page.
Re-validate now to keep access to payroll:               # loss of something you value
  https://corp-it.example/sso/renew
Thanks for helping us keep Corp secure!
```
*A typical credential lure, annotated (the # comments are ours). Every line presses a lever. The lure needs no technical exploit.*

**Defender view.** You cannot remove these shortcuts from people. So remove their power over the process:

- **Commit in advance to rules that ignore the lever.** For example: "Bank detail changes are always confirmed by phone on the number in our vendor file, even if the CEO asks." Authority and urgency then have nothing to press on.
- **Make the safe path the fast path.** A one-click report button costs less effort than an investigation.
- **Say the rules out loud.** Suppose leadership says "I will never ask you to buy gift cards or skip a payment check". Then an email that asks for these things contradicts authority instead of borrowing it.

Some detection signals map to levers:

- urgency words in subject lines
- a display name with a title ("CEO") on an external address
- requests for secrecy

> **warn:** Misconception: "spotting bad grammar catches phishing". Spelling mistakes were never the core of a lure. Also, well-written messages are now easy to produce. The FBI's 2025 IC3 report notes that businesses reported over USD 30 million in losses to BEC scams that involved AI. Train people on the levers and the process rules, not on typos.

**Predict:** A finance clerk gets a call from someone who claims to be the CFO. The caller says they are travelling and need an urgent payment approved within 30 minutes. Which two levers does the caller pull? What single process rule defeats both?

*Answer:* Authority (the CFO) and urgency (30 minutes). One rule defeats both: "every new payment or bank change is verified by calling back a number from our own records, and no deadline overrides this". With this rule, the clerk does not have to judge whether the caller is real. The clerk only follows the rule. The FBI's BEC guidance gives the same advice: use secondary channels to verify requests for changes in account information.

**Quiz:** Which pair best matches Stajano and Wilson's 'time' principle and Cialdini's 'authority' principle in a phishing email?
A. 'Your mailbox is 98 percent full' and 'Click to view your photo'
B. 'Thanks for your order' and 'Your colleagues liked this post'
C. 'Unsubscribe here' and 'Sent from my iPhone'
D. 'Reply within 1 hour or your account is closed' and 'Message from the Head of Security'

*Answer:* D. 'Reply within 1 hour or your account is closed' and 'Message from the Head of Security'. The deadline is time pressure, which pushes fast and shallow decisions. A sender who poses as a head of security borrows authority. The other pairs mix weaker cues (curiosity, reciprocity, social proof) or use none.

**Quiz:** Why does a written rule like 'all bank detail changes are confirmed by phone on a number we already hold' work better than training people to judge each request?
A. It makes emails load faster
B. It removes the need for the person to resist authority or urgency in the moment, because the rule decides
C. It stops attackers from sending email
D. It guarantees that the CEO never travels

*Answer:* B. It removes the need for the person to resist authority or urgency in the moment, because the rule decides. Levers work on judgement in the moment. A rule that you commit to in advance takes the decision out of that moment. Also, you call a number you already hold, so the attacker cannot supply the callback number.

## Lesson 3: From mass phishing to help-desk calls

Phishing varies along two dials: **how targeted** the message is, and **which channel** carries the message.

On the targeting dial:

- **Mass phishing**: one generic lure ("Your parcel is held, pay the fee") sent to huge lists. Mass phishing needs only a tiny success rate.
- **Spear phishing**: a lure built for one person or a small group. The attacker uses research, such as role, colleagues and current projects. The UK NCSC uses this name for targeted campaigns. These campaigns use information about employees or the company to be more persuasive.
- **Whaling**: spear phishing aimed at a "big phish", in the NCSC's words. An example target is a board member with access to valuable assets.

On the channel dial:

- **Smishing**: SMS phishing. SMS (Short Message Service) is the text-message system of mobile networks. Smishing = SMS + phishing.
- **Vishing**: voice phishing, by phone call. Vishing = voice + phishing.
- **QR-code phishing** (sometimes "quishing"): a QR code that leads to a malicious site. A QR code (Quick Response code) is a square barcode that a phone camera reads. The FBI [warned in 2022](https://www.ic3.gov/PSA/2022/PSA220118) that criminals tamper with both digital and physical QR codes. One example is a sticker placed on top of a real code.
- **Help-desk social engineering**: the attacker calls the company's IT help desk and pretends to be an employee. The attacker asks for a password reset or a new MFA device. **MFA** (multi-factor authentication) means a login needs a second factor in addition to the password, such as a phone prompt or code.

Channels outside email matter because email has filters and authentication checks (lessons 6 to 8). A phone call has neither.

**Case: Twitter, July 2020.** The New York State Department of Financial Services (NYDFS) is the state's financial regulator. NYDFS investigated how a 17-year-old and accomplices took over celebrity accounts.

On 14 July the attackers phoned several Twitter employees. The attackers claimed to be from the IT help desk, calling about a VPN problem. A VPN (virtual private network) is the encrypted tunnel that remote staff use to reach the internal network. VPN problems were common after the move to remote work, so the story was believable. The attackers directed employees to a phishing site on a similarly named domain. The site looked identical to Twitter's VPN login.

**Animation: Twitter 2020: a phone call plus a relayed login**
1. The call: an 'IT help desk' voice about a real, familiar problem. Authority plus a pretext: an invented but believable reason for the call.
2. The employee is sent to a lookalike VPN login page that the attackers control.
3. The employee types their username and password into the fake page.
4. In real time, the attackers type the same credentials into Twitter's real login.
5. The real site sends the MFA prompt to the employee's phone. The employee, expecting a login, approves it.
6. The session belongs to the attackers. They used it to learn the intranet, then targeted staff with access to account tools.

According to the NYDFS report, the first compromised employee lacked access to the account tools. So the attackers studied the intranet, and on 15 July they targeted staff who had that access. In all, the attackers compromised 130 accounts. They used 45 of those accounts to tweet a "double your bitcoin" scam, and took about USD 118,000 in bitcoin. Some employees did report the calls. At least one employee believed the calls.

The report's main technical lesson: Twitter used app-based MFA. The attackers beat that MFA by getting employees to approve the prompt. The report said a hardware security key "would have stopped the Hackers", and Twitter moved to security keys. Lesson 12 explains why.

**Case: MGM Resorts, September 2023.** MGM is a casino and hotel operator on the Las Vegas Strip. After a breach, MGM shut down large parts of its network. Slot machines and thousands of hotel key cards stopped working.

Researchers attributed the breach to the group called **Scattered Spider**. The Financial Times [reported](https://arstechnica.com/security/2023/09/a-phone-call-to-helpdesk-was-likely-all-it-took-to-hack-mgm/) that this group uses fraudulent phone calls to employees and help desks. Reports named a call to the help desk as the likely way in.

The US cybersecurity agency **CISA** (Cybersecurity and Infrastructure Security Agency) and the FBI describe the pattern in advisory AA23-320A:

1. First, the callers learn how password resets work.
2. Next, they gather details about a target employee.
3. Then, they convince help-desk staff to reset passwords or move MFA to an attacker's device.

```
# Help-desk reset policy (illustrative)
reset_password_or_mfa:
  require:
    - caller_authenticates_with: existing_passkey   # proves they hold the old factor
    - or:
        - video_call_with_photo_id: true
        - manager_approval_via: ticket_system       # second person, separate channel
  never_accept:
    - employee_id_or_date_of_birth_alone            # easy to find or buy
    - callback_number_given_by_caller
  after_reset:
    - notify_user_on: [old_phone, manager]
    - alert_soc_if: new_mfa_device_and_new_location
```
*A help desk policy as YAML (a plain-text configuration format). Mandiant is Google's incident response firm. Its hardening guide for this group recommends positive identity checks, such as on-camera or in-person verification. It also recommends strong authentication before a change to MFA methods.*

**Defender view for voice and help-desk attacks.**

- **Prevention**: use phishing-resistant MFA (security keys or passkeys), so a relayed password and an approved prompt are not enough. Also use reset procedures that need a factor the attacker lacks, as in [Mandiant's hardening guidance](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations/) for this group.
- **Detection**: identity logs that show a password reset or new MFA device, then a login from an unfamiliar location or device. Calls that employees report are also a signal.
- **Response**: revoke the account's sessions, undo the MFA change, and check what the session touched.

**Quiz:** An attacker texts 300 employees 'Your parcel could not be delivered, pay 1.99 to rebook' with a link. Which term fits best?
A. Whaling
B. Mass smishing
C. Spear phishing by voice
D. Help-desk social engineering

*Answer:* B. Mass smishing. The message is generic (mass) and arrives by SMS (smishing). Whaling targets a senior individual. Spear phishing is tailored. Help-desk attacks target IT staff by phone.

**Quiz:** Twitter staff had MFA in July 2020. Why did it not stop the attack?
A. MFA was switched off during remote work
B. The attackers guessed the six-digit codes
C. The attackers relayed the password to the real site at once, and employees approved the resulting MFA prompt
D. MFA only protects email, not VPNs

*Answer:* C. The attackers relayed the password to the real site at once, and employees approved the resulting MFA prompt. The MFA prompt was real. The person who approved it believed they were logging in. App-based approval cannot tell which site the person is looking at. A security key checks the site's domain itself, so the key would not have signed in for the lookalike page.

## Lesson 4: How an email moves: SMTP and MX records

To judge whether an email is forged, you must know how a real email travels. Say Ana at `supplier.example` writes to Pat at `corp.example`. Four kinds of program touch the message:

- Ana writes the message in an **MUA** (mail user agent). An MUA is the app a person reads and writes mail in, such as Outlook or a webmail page.
- Ana's provider's **MTA** (mail transfer agent) accepts the message from Ana's app. An MTA is a server that relays mail toward its destination.
- Pat's provider's MTA receives the message. DNS lists this server for `corp.example`.
- Pat's MUA shows the message from the mailbox.

Servers talk to each other with **SMTP** (Simple Mail Transfer Protocol). RFC 821 first defined SMTP in 1982. Today's version is RFC 5321. Servers listen for SMTP on TCP port 25.

How does Ana's server know where `corp.example` receives mail? The server asks DNS (the Internet's name lookup system, from the networking course) for the domain's **MX records**. MX records (mail exchanger records) name the hosts that accept mail for a domain. Each MX record has a preference number. RFC 5321 says lower numbers are more preferred, and a sender tries the hosts in that order. Here is a real lookup for gmail.com:

```
dig +short MX gmail.com
5 gmail-smtp-in.l.google.com.
10 alt1.gmail-smtp-in.l.google.com.
20 alt2.gmail-smtp-in.l.google.com.
30 alt3.gmail-smtp-in.l.google.com.
40 alt4.gmail-smtp-in.l.google.com.
```
*We ran this query in November 2026 (output sorted by preference). A sender tries the preference-5 host first. If that host is unreachable, the sender falls back to the others.*

**Animation: The path of one message**
1. Ana writes the message in a mail app (MUA) and submits it to the provider's server, after logging in to it.
2. Ana's server asks DNS: who receives mail for corp.example? The MX answer names mx.corp.example.
3. Ana's server opens a TCP connection to mx.corp.example on port 25 and hands over the message with SMTP. No password is involved: any server may deliver to an MX.
4. Each receiving server adds a Received header at the top recording who connected and from which IP. Then the message is stored in Pat's mailbox.
5. Pat's app fetches the message from the mailbox. Pat sees only what the headers claim, unless the receiving server checked them (lessons 6 to 8).

The SMTP conversation itself is plain text. The client sends commands, and the server answers with three-digit reply codes:

- 2xx means success.
- 3xx means "go on".
- 4xx and 5xx are temporary and permanent errors.

Two commands matter for security. `MAIL FROM` names the **envelope sender**, which is where bounces go. `RCPT TO` names each recipient. After `DATA` comes the message itself, headers and body. A line with a single dot ends the message.

By default the session is not encrypted. Servers upgrade the session with the STARTTLS command when both support it. A domain can demand that upgrade with MTA-STS (RFC 8461).

**Animation: One SMTP session, command by command**
1. The server greets with code 220. The client introduces itself with EHLO (extended hello) and a hostname of its choice.
2. MAIL FROM sets the envelope sender. The server records it but, in plain SMTP, does not verify it.
3. RCPT TO names a recipient. The server checks only that it accepts mail for that address.
4. DATA, a 354 'go ahead', then the full message (From:, To:, Subject:, body) ending with a lone dot.
5. The server takes responsibility for delivery (250) and the client says goodbye (221). Nothing in this exchange proved who Ana is.

On arrival, RFC 5321 requires every SMTP server to **prepend** a `Received` header, which means to add it at the top. The server must never change or remove earlier `Received` headers. The header's `from` clause should contain two things. The first is the name the client gave in EHLO. The second is the IP address that the server saw on the actual TCP connection.

The name is a claim. The IP address is what the receiving server observed. The final server also adds `Return-Path` to record the envelope sender. So the headers of a delivered message read like a stack, newest on top:

```
Return-Path: <ana@supplier.example>
Received: from smtp.supplier.example (smtp.supplier.example [192.0.2.25])
        by mx.corp.example with ESMTPS id 7F3A; Tue, 10 Mar 2026 09:02:13 +0000
Received: from [10.1.4.20] (unknown [198.51.100.40])
        by smtp.supplier.example with ESMTPSA id c9e1; Tue, 10 Mar 2026 09:02:12 +0000
From: "Ana Lima" <ana@supplier.example>
To: pat@corp.example
Subject: Invoice 4471
```
*Read Received headers bottom to top to follow the path. Ana's laptop submitted the message to smtp.supplier.example, which relayed it to mx.corp.example. Only the top header came from Pat's own server. ESMTPS: SMTP with extensions over TLS. ESMTPSA: the same, with the client logged in (RFC 3848).*

> **key:** Trust only the Received headers that servers you control added. Someone wrote everything below your own border server's Received line before the message reached you, and that someone may be the attacker.

**Quiz:** A message has three Received headers. Which one did your own receiving server write, and what in it can you trust most?
A. The top one; the IP address your server saw on the TCP connection
B. The bottom one; the EHLO name
C. The middle one; the date
D. Any of them; all Received headers are verified by DNS

*Answer:* A. The top one; the IP address your server saw on the TCP connection. Servers prepend, so your server's header is on top. Its IP address came from the actual connection. The EHLO name is whatever the client chose to say. Anyone could have written the lower headers, including the sender.

**Quiz:** In the SMTP session, which command sets the address that receives bounces?
A. RCPT TO
B. EHLO
C. MAIL FROM
D. The From: header inside DATA

*Answer:* C. MAIL FROM. MAIL FROM sets the envelope sender, also called the reverse-path. Bounce messages go to that address, and the final server records it as Return-Path. The From: header inside DATA is what people see. The From: header can differ from the envelope sender, and the next lesson covers that difference.

## Lesson 5: Envelope, header and display name: why spoofing works

A paper letter has two senders. The return address on the **envelope** is for the post office, which uses it if delivery fails. The letterhead **inside** is for the reader. The post office never checks that the two addresses match. Email copies this design. The SMTP standard itself calls the MAIL FROM and RCPT TO part the "envelope".

So every email carries at least three "from" identities:

1. **Envelope-from** (written RFC5321.MailFrom, after the SMTP standard): the address in `MAIL FROM`. Servers use it for bounces and record it as `Return-Path`. Most people never see it.
2. **Header-from** (RFC5322.From, after the message-format standard): the `From:` header inside the message. Mail apps display this address.
3. **Display name**: the free-text label before the address in the From header, as in `"Dana Ruiz" <dana@corp.example>`. Many apps, especially on phones, show only the display name.

There is also `Reply-To:`. This header tells the app where replies should go, and it may point anywhere.

Plain SMTP verifies none of these identities. The receiving server accepts any text that the client sends after `MAIL FROM`. The From header is only a line inside the DATA. **Spoofing** means putting someone else's identity in these fields. Most of the rest of this course is about adding the checks that SMTP lacks.

The identities can differ for legitimate reasons, so servers cannot demand that they match. For example, take a newsletter sent through a mailing service. Its envelope-from is often at the service, so the service gets the bounces. Its header-from is then at the brand.

**Animation: Three identities, three audiences**
1. The SMTP envelope: MAIL FROM is read by servers and used for bounces. In this newsletter it belongs to the mailing service.
2. The header From is inside the message. Mail apps show it, so this is the identity a person trusts.
3. The display name is free text. A phone app may show only 'Dana Ruiz' and hide the address entirely.
4. Reply-To decides where an answer goes. In fraud it often points to the attacker's mailbox while From looks right.
5. Plain SMTP checks none of the four. SPF (lesson 6) checks the envelope, DKIM (lesson 7) signs headers, DMARC (lesson 8) ties them to the header From.

```
EHLO mail.cheap-host.example
MAIL FROM:<x7@cheap-host.example>      [envelope: attacker's own domain]
RCPT TO:<ap-team@corp.example>
DATA
From: "Dana Ruiz, CEO" <dana.ruiz@corp.example>   [header: forged]
Reply-To: dana.ruiz.ceo@freemail.example          [replies go to attacker]
Subject: Urgent wire before 11:00

Can you process a payment today? I am in meetings, email only.
.
```
*A spoofed CEO message as raw SMTP (the bracketed notes are ours). Without a DMARC check, the receiving server would accept the message and display it as from dana.ruiz@corp.example. SPF alone would pass, for the attacker's own cheap-host.example (lesson 6).*

Attackers use four main forms of spoofing. Each form needs a different defence:

- **Exact-domain spoofing**: the header From uses the real domain (`dana.ruiz@corp.example`). DMARC with an enforcing policy stops this form, as lesson 8 shows.
- **Display-name spoofing**: a real free-mail account with the display name "Dana Ruiz, CEO". The message passes every authentication check, because the attacker owns that address. Only two things help: showing the address, or an "external sender" banner.
- **Lookalike domains**: `corp-example.com`, or a domain with look-alike Unicode letters (lesson 10). This form also passes authentication, for the attacker's own domain.
- **Compromised real accounts**: the attacker logged into a genuine mailbox. Every check passes. Only behaviour reveals the attack (lesson 13).

**Case: John Podesta, March 2016.** A 2018 US indictment charges twelve officers of the GRU, Russia's military intelligence agency. The indictment describes how, on or about 19 March 2016, the officers sent a spearphishing email to the chairman of Hillary Clinton's presidential campaign. The indictment does not give the name, but the chairman was John Podesta.

The officers altered the appearance of the sender address, so the email looked like a **security notification from Google**. That disguise is the indictment's own example of "spoofing". The email told the recipient to change the password through an embedded link. It hid the real destination behind a URL-shortening service. The instructions were followed. On about 21 March the conspirators stole the account's contents: over 50,000 emails.

Note the levers: authority (Google security) and fear of loss (someone has your account). The email also used a link that hid its real target.

> **key:** Authentication checks answer "was this domain's use authorised?". They never answer "is this message honest?". A display-name spoof or a lookalike domain passes these checks cleanly. So defences need both parts: DMARC against exact-domain spoofing, and human-facing cues plus process rules for the rest.

> **tip:** Defender view: external-sender banners ("This message came from outside the organisation") mark display-name spoofs of internal staff. Many gateways also flag inbound mail that has an executive's name as the display name but an external address. A detection signal in mail logs: the header From domain or display name differs from the envelope-from or Reply-To domain.

**Quiz:** An email shows 'From: PayPal Security' on a phone. The underlying address is security@paypal-help.example, and DMARC for paypal-help.example passes. What kind of spoof is this?
A. A display-name spoof combined with a lookalike domain the attacker owns
B. Exact-domain spoofing that DMARC failed to stop
C. A legitimate message, because DMARC passed
D. Envelope-from forgery only

*Answer:* A. A display-name spoof combined with a lookalike domain the attacker owns. The attacker owns paypal-help.example, so authentication for that domain passes. The display name carries the deception. DMARC protects the exact domain paypal.com, not names that only resemble it.

**Quiz:** Why can receiving servers not reject every message whose envelope-from differs from its header From?
A. Because SMTP forbids comparing them
B. Because the header From is encrypted
C. Because envelope-from is always empty
D. Because mailing services legitimately use their own bounce address while sending as a brand's From address

*Answer:* D. Because mailing services legitimately use their own bounce address while sending as a brand's From address. Bulk senders, ticketing systems and forwarders routinely use a different envelope-from to collect bounces. DMARC solves this problem with alignment rules. These rules allow related domains instead of demanding an exact match everywhere.

## Lesson 6: SPF: which servers may send for a domain

The simplest fix for a forged envelope has two parts. Each domain publishes the list of servers that may send its mail. Receivers check the connecting IP against that list. That design is **SPF** (Sender Policy Framework, RFC 7208). In SPF, the sending domain publishes a policy that lists the hosts allowed to send its mail. Receivers check the policy.

The list lives in DNS as a TXT record (a DNS record type that holds free text) at the domain itself. Here is a small example: `corp.example` sends from its own network 192.0.2.0/24 and through a mailing service.

```
corp.example.          TXT "v=spf1 ip4:192.0.2.0/24 include:_spf.mailer.example -all"
_spf.mailer.example.   TXT "v=spf1 ip4:198.51.100.0/24 -all"

; real records, queried November 2026
google.com.            TXT "v=spf1 include:_spf.google.com ~all"
_spf.google.com.       TXT "v=spf1 ip4:74.125.0.0/16 ip4:209.85.128.0/17 ip6:2001:4860:4864::/56 ... ~all"
```
*Zone-file style (lines after ; are comments). The real _spf.google.com record lists more ranges than we show here.*

Read a record from left to right. `v=spf1` marks the record as SPF. Then come **mechanisms**. Each mechanism is a test that matches or does not match:

- `ip4:` / `ip6:` match if the client IP is in the range.
- `include:` runs the whole check against another domain's record. It matches if that check returns pass. You use `include:` to authorise a provider.
- `a` and `mx` match the domain's own address or MX hosts.
- `all` always matches, so it goes last as the default.

Each mechanism may carry a **qualifier**. The qualifier sets the result if the mechanism matches:

- `+` gives pass (the default).
- `-` gives fail.
- `~` gives softfail (a weak statement that the host is probably not authorised).
- `?` gives neutral (no assertion).

If nothing matches, the result is neutral. If there is no SPF record, the result is none.

**Animation: Evaluating SPF for three client IPs**
1. The receiver has the client IP from the TCP connection and the domain from MAIL FROM. It fetches corp.example's record and walks its terms.
2. First term ip4:192.0.2.0/24. 203.0.113.9 is not in that range, so no match; move on.
3. include: costs one DNS lookup (the limit is 10) and evaluates _spf.mailer.example with the same IP.
4. Inside the include, 203.0.113.9 is not in 198.51.100.0/24 and -all returns fail. A fail inside an include just means 'no match' outside.
5. The last term -all matches everything with qualifier '-', so the result is fail: this IP may not send as corp.example.
6. Running all three IPs: the company's own server passes, the mailing service passes through the include, the stranger fails.

We simplified the code: real SPF also handles `a`, `mx`, `redirect`, macros and errors. But the logic matches RFC 7208's `check_host()`. Two rules from the RFC matter in practice:

- **The 10-lookup limit.** Terms that cause DNS queries (`include`, `a`, `mx`, `ptr`, `exists`, `redirect`) may total at most 10. More than 10 gives **permerror** (permanent error), which is not a pass. So mail from any server that the check reaches only after the tenth lookup gets no SPF credit. Evaluation runs left to right, so servers that match earlier still pass. Companies that keep adding `include:` lines for every service break their own SPF this way.
- **Errors are distinct results.** Temperror (temporary DNS failure) and permerror (broken record) are not the same as fail.

**Predict:** An attacker registers cheap-host.example, publishes 'v=spf1 ip4:203.0.113.9 -all', and sends mail from 203.0.113.9 with MAIL FROM x7@cheap-host.example and header From: dana.ruiz@corp.example. What is the SPF result, and does it protect corp.example?

*Answer:* SPF **passes**. The check runs on the envelope domain cheap-host.example, which the attacker owns and authorised. SPF never looks at the header From. So SPF does not check the forged `dana.ruiz@corp.example` that the reader sees. DMARC closes this gap in lesson 8. DMARC requires the SPF-checked domain to align with the header From domain.

SPF has a second weakness: **forwarding**. Suppose Pat forwards mail from `corp.example` to a personal account. The forwarding server connects with its own IP, and that IP is not in corp.example's record. So SPF fails at the final destination, although nothing malicious happened. RFC 7208 discusses this problem.

Forwarding is why SPF alone cannot be the basis for rejecting mail. Forwarding also explains the need for DKIM, which survives forwarding.

**Defender view.** Publish an SPF record for every domain, including domains that never send mail (`v=spf1 -all` says "nobody sends as me"). Keep within 10 lookups. Receivers record the outcome in the `Authentication-Results` header as `spf=pass smtp.mailfrom=...`. Analysts read that header in lesson 9.

> **warn:** Misconception: "SPF pass means the sender is who they claim". An SPF pass means only one thing: the connecting IP may send for the **envelope** domain. That domain may be the attacker's own.

**Quiz:** corp.example's record is 'v=spf1 include:a.example include:b.example ... -all' with 11 include terms. Each include lists only ip4 ranges. Mail arrives from a server listed only in the 11th include. What happens?
A. SPF passes for everyone
B. Evaluation exceeds the DNS lookup limit and returns permerror
C. Only the first 10 includes are used
D. Receivers merge the extra include into the next record

*Answer:* B. Evaluation exceeds the DNS lookup limit and returns permerror. RFC 7208 caps DNS-querying terms at 10 during one evaluation. The 11th include goes over the cap, so the result must be permerror. Permerror is not a pass, so this legitimate server gets no SPF credit. Servers that match earlier still pass.

**Quiz:** Which is the strongest reason SPF alone is not enough to stop a forged CEO email?
A. SPF uses too much bandwidth
B. SPF checks the envelope domain, not the header From the reader sees
C. SPF only works over IPv6
D. SPF requires the recipient to install a plug-in

*Answer:* B. SPF checks the envelope domain, not the header From the reader sees. The deception is in the header From. SPF authenticates only the MAIL FROM (and HELO) domain. The attacker can set that domain to a domain they control.

## Lesson 7: DKIM: a signature over headers and body

SPF ties mail to a server's IP, so SPF breaks when someone forwards the mail. A sturdier idea is to let the sending domain **sign** the message itself. Then the proof travels inside the message, whatever path the message takes.

That idea is **DKIM** (DomainKeys Identified Mail, RFC 6376). DKIM grew from DomainKeys, a design that Mark Delany of Yahoo published as RFC 4870. The first DKIM standard (RFC 4871, 2007) had authors from Yahoo, Cisco, Sendmail and PGP Corporation. The name says what DKIM does: a domain uses keys published in DNS to identify itself as taking responsibility for a message. As RFC 6376 puts it, a person, role or organisation that owns the signing domain can "claim some responsibility for a message".

The mechanism uses a **digital signature**. A digital signature is a value made with a private key. Anyone with the matching public key can check the value, and no one without the private key can forge it. The steps:

1. The sending server computes a **hash** of the body, called `bh=`. A hash is a short fixed-size fingerprint. Any change to the input changes the hash completely.
2. The server hashes a chosen list of headers, named in `h=`. The list must always include From. The server also hashes the DKIM-Signature header itself, with `bh=` filled in.
3. The server signs that hash with the domain's private key and puts the result in `b=`.
4. The receiver fetches the public key from DNS at `<selector>._domainkey.<domain>`. The domain is `d=`. The **selector** `s=` names which key, so a domain can have several keys and rotate them.

```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
    d=corp.example; s=sel2026;
    h=From:To:Subject:Date:Message-ID;
    bh=VNyDarC8YkEJy+BngMFk6o6Pz+FZqizy22SDHwG92S4=;
    b=Jx3k...base64 signature...Q==

; the public key the receiver fetches
sel2026._domainkey.corp.example. TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...IDAQAB"
```
*a = algorithm, c = canonicalization for headers/body, d = signing domain, s = selector, h = signed headers, bh = body hash, b = signature. We shortened the keys and the signature. bh, b and p are Base64: binary bytes written with letters, digits, + and /.*

**Animation: Signing on the way out, verifying on the way in**
1. The sending server hashes the body and the listed headers, signs with corp.example's private key, and adds the DKIM-Signature header.
2. The message travels, perhaps through a forwarder. Unlike SPF, nothing about the path matters.
3. The receiver reads d=corp.example and s=sel2026 and asks DNS for the public key.
4. It recomputes the body hash and checks the signature over the headers. Both match: dkim=pass with header.d=corp.example.

Why does tampering fail? Run the body-hash step yourself. **Canonicalization** converts text to one standard form before hashing, so harmless changes do not break the signature. Here the mode is "simple": the mode reduces trailing empty lines to one line ending. The "relaxed" mode also tolerates changes in whitespace and header-name case.

```
import base64
import hashlib

body = "Invoice attached.\r\n\r\n\r\n"

# "simple" body canonicalization (RFC 6376, 3.4.3):
# drop all empty lines at the end, keep one final CRLF
canon = body.rstrip("\r\n") + "\r\n"
digest = hashlib.sha256(canon.encode()).digest()
print("bh=" + base64.b64encode(digest).decode())

# change one character and hash again
tampered = canon.replace("Invoice", "invoice")
digest2 = hashlib.sha256(tampered.encode()).digest()
print("bh=" + base64.b64encode(digest2).decode())

# Output:
# bh=VNyDarC8YkEJy+BngMFk6o6Pz+FZqizy22SDHwG92S4=
# bh=dfWa9VT/KvXVdMOPhbdgzIDlrChI2L4rmfrhpGKpfIE=
```
*Python standard library only. For this body, relaxed body canonicalization gives the same bytes. So this value is also the bh= in the c=relaxed/relaxed header above. A change of one capital letter produces an unrelated hash. Then the stored bh= no longer matches, and verification fails.*

**Animation: One changed letter, a completely different body hash**
1. The first 24 characters of the body hash for 'Invoice attached.' as the signer computed it.
2. Hash of 'invoice attached.': not one chunk matches. A verifier compares this with bh= in the signature and returns dkim=fail (body hash did not verify).

What DKIM proves and what DKIM does not prove:

- **Proves**: the domain in `d=` signed these headers and this body, and nobody changed them in transit.
- **Does not prove**: that `d=` has any link to the From address. An attacker can sign with `d=attacker.example` and get dkim=pass. DMARC (next lesson) adds that link.
- **Breaks** when an intermediary edits the signed parts. For example, a mailing list adds "[list]" to the Subject or a footer to the body.

RFC 6376 also warns about the optional `l=` tag, which signs only the first N bytes of the body. The `l=` tag lets someone append content after the signed part, which "might allow display of fraudulent content". RFC 6376 tells signers to be "extremely wary" of the tag.

> **tip:** Defender view: sign all outbound mail with a key for your own domain, also when a provider sends for you. Rotate keys by publishing a new selector, and remove the keys of old selectors. In incident triage, `dkim=pass header.d=` tells you which domain vouched for a message. A pass for a domain you have never heard of is not reassurance.

**Quiz:** A forwarded message arrives with SPF fail but DKIM pass for d=corp.example, and the From is corp.example. What is the most likely explanation?
A. Someone forged the message
B. DKIM always passes after forwarding
C. The forwarder's IP is not in corp.example's SPF record, but the signature survived because nobody changed the content
D. SPF and DKIM check the same thing, so one of them has a fault

*Answer:* C. The forwarder's IP is not in corp.example's SPF record, but the signature survived because nobody changed the content. Forwarding changes the connecting IP, which breaks SPF. But forwarding leaves the signed headers and body intact, so DKIM still verifies. That difference is exactly why mail needed DKIM alongside SPF.

**Quiz:** An attacker sends 'From: ceo@corp.example' signed with d=attacker.example using a valid key. What does the receiver's DKIM check report?
A. dkim=pass for attacker.example, which says nothing about corp.example
B. dkim=fail, because the domains differ
C. dkim=none, because the signature does not cover From
D. dkim=pass for corp.example

*Answer:* A. dkim=pass for attacker.example, which says nothing about corp.example. DKIM verifies the signature for the d= domain only. Linking that domain to the From address is DMARC's job, through alignment.

**Quiz:** A mailing list adds '[team]' to every Subject. The original signature listed Subject in h=. What happens to the original DKIM signature?
A. Nothing, Subject is never signed
B. It still verifies because relaxed canonicalization ignores added words
C. It fails, because a signed header changed
D. The original domain re-signs it automatically

*Answer:* C. It fails, because a signed header changed. Relaxed canonicalization tolerates whitespace and header-name case, not new words. A changed signed header means the signature no longer verifies.

## Lesson 8: DMARC: alignment, policy and reports

SPF authenticates the envelope domain. DKIM authenticates the signing domain. Neither looks at the header From, the one address people read. **DMARC** (Domain-based Message Authentication, Reporting, and Conformance) closes that gap. RFC 7489 first published DMARC in 2015. The IETF standard that replaced RFC 7489 is RFC 9989 (May 2026), and RFC 9990 and RFC 9991 define the reports.

DMARC has one core rule: a message **passes DMARC** if SPF or DKIM passes **and** the passing domain **aligns** with the header From domain. DMARC calls the header From domain the Author Domain.

**Alignment** has two modes, and the domain owner chooses one:

- **Relaxed** (the default): the two domains share the same **Organizational Domain**. The Organizational Domain is roughly the registered domain, such as `corp.example`. So `mail.corp.example` aligns with `news.corp.example`. RFC 9989 finds the Organizational Domain with a DNS "tree walk" up the name. Earlier DMARC used a public list of domain suffixes.
- **Strict**: the two domains must be identical.

RFC 9989 explains why DMARC requires alignment. Any domain owner, "even a bad actor", can publish SPF for its own domain and get an SPF pass. Also, a message "can bear a valid signature from any domain". Only a pass tied to the From domain shows that the domain owner authorised this use of the domain.

```
def org(domain):
    # Simplified: last two labels. RFC 9989 finds the real
    # Organizational Domain with a DNS tree walk.
    return ".".join(domain.lower().split(".")[-2:])


def aligned(auth_domain, from_domain, mode="r"):
    if mode == "s":
        return auth_domain.lower() == from_domain.lower()
    return org(auth_domain) == org(from_domain)


def dmarc(from_dom, spf_res, spf_dom, dkim_res, dkim_dom):
    spf_ok = spf_res == "pass" and aligned(spf_dom, from_dom)
    dkim_ok = dkim_res == "pass" and aligned(dkim_dom, from_dom)
    return "pass" if (spf_ok or dkim_ok) else "fail"


cases = [
    ("corp.example", "pass", "corp.example", "pass", "corp.example"),
    ("corp.example", "pass", "bounce.mailer.example", "pass", "corp.example"),
    ("corp.example", "pass", "attacker.example", "pass", "attacker.example"),
    ("corp.example", "fail", "corp.example", "none", ""),
    ("news.corp.example", "pass", "mail.corp.example", "fail", "corp.example"),
]
for c in cases:
    print(c[0], "|", c[1], c[2], "|", c[3], c[4] or "-", "| DMARC", dmarc(*c))

# Output:
# corp.example | pass corp.example | pass corp.example | DMARC pass
# corp.example | pass bounce.mailer.example | pass corp.example | DMARC pass
# corp.example | pass attacker.example | pass attacker.example | DMARC fail
# corp.example | fail corp.example | none - | DMARC fail
# news.corp.example | pass mail.corp.example | fail corp.example | DMARC pass
```
*A simplified DMARC verdict in Python. Each case: header From domain | SPF result and domain | DKIM result and domain.*

**Animation: Five messages through the DMARC rule**
1. Rows are the five cases from the script; 1 means yes. DMARC needs one row where a pass and its alignment are both 1.
2. Newsletter via a mailing service: SPF passes for bounce.mailer.example, which does not align. DKIM passes for corp.example, which does. One aligned pass is enough.
3. Attacker: SPF and DKIM both pass, for attacker.example. Neither aligns with corp.example, so DMARC fails. This is the case SPF and DKIM alone missed.
4. Plain forgery from a stranger's server: SPF fails for corp.example and there is no signature. DMARC fails.
5. Subdomain: news.corp.example with SPF passing for mail.corp.example. Same Organizational Domain, so relaxed alignment passes even though DKIM failed.

The domain owner publishes its **policy** as a TXT record at `_dmarc.<domain>`. The main tags (RFC 9989):

- `v=DMARC1` (required, first). `p=` sets the policy for mail that fails: `none` (no preference; only monitor), `quarantine` (treat as suspicious, usually the spam folder) or `reject` (refuse the mail during SMTP).
- `sp=` sets the policy for existing subdomains. `np=` sets the policy for subdomains that do not exist in DNS (an attacker's favourite: `payroll.corp.example`).
- `adkim=` / `aspf=` set the alignment mode: `r` (relaxed, default) or `s` (strict).
- `rua=` says where to send **aggregate reports**, and `ruf=` says where to send **failure reports**. `fo=` chooses when receivers make failure reports.
- `t=y` turns on test mode: apply one level softer than stated. `t=` replaces the old `pct=` tag. RFC 9989 removed `pct=` because receivers applied percentages inconsistently.

```
_dmarc.corp.example.  TXT "v=DMARC1; p=reject; rua=mailto:dmarc-reports@corp.example"

; real records, queried November 2026
_dmarc.google.com.  TXT "v=DMARC1; p=reject; rua=mailto:mailauth-reports@google.com"
_dmarc.gmail.com.   TXT "v=DMARC1; p=none; sp=quarantine; rua=mailto:mailauth-reports@google.com"
_dmarc.gov.uk.      TXT "v=DMARC1;p=reject;sp=none;np=reject;adkim=s;aspf=s;fo=1;rua=mailto:dmarc-rua@dmarc.service.gov.uk"
```
*gov.uk rejects failing mail, uses strict alignment and rejects mail from non-existent subdomains. Real records change, so query them yourself with dig.*

**Animation: What a receiver does with a DMARC fail**
1. The receiver checks SPF and DKIM, then alignment with the header From. A pass simply joins normal filtering; DMARC pass is not a statement that the mail is safe.
2. On a fail, the receiver fetches _dmarc.corp.example and reads the policy.
3. p=none: deliver as usual but count it in the aggregate report. This is monitoring mode, the safe first step.
4. p=quarantine sends failing mail to spam; p=reject refuses it during the SMTP session, so it never reaches the mailbox.
5. For every message, pass or fail, the receiver can send daily (or more frequent) XML (Extensible Markup Language, a tagged text format) aggregate reports to the rua= address: which IPs sent as your domain, and how they fared.

The standard adds two caveats. First, the policy is a request: RFC 9989 says receivers "can choose to honor" it "but it is not required". DMARC is usually one input to filtering. The UK NCSC tells receivers to do as requested for quarantine and reject.

Second, a pass "does not guarantee" that delivery would be "safe or desirable". A pass says only that the domain owner authorised the use of the domain. Forwarders and mailing lists that edit messages break SPF and DKIM. ARC (Authenticated Received Chain, RFC 8617, still experimental) lets them record the results they saw. A receiver can then choose to trust those results.

**Rollout path.**

1. Start with `p=none` and `rua=`.
2. Read the aggregate reports to find every legitimate service that sends as you.
3. Fix the SPF and DKIM alignment of those services.
4. Move to `quarantine` and then `reject`. You can use `t=y` for a test period.

[Gmail has required](https://support.google.com/a/answer/81126) SPF, DKIM and a DMARC record (even at `p=none`) since February 2024. The rule covers senders of more than 5,000 messages a day to Gmail accounts.

```
<record>
  <row>
    <source_ip>192.0.2.123</source_ip>
    <count>123</count>
    <policy_evaluated>
      <disposition>pass</disposition>
      <dkim>pass</dkim>
      <spf>fail</spf>
    </policy_evaluated>
  </row>
  <identifiers>
    <envelope_from>example.com</envelope_from>
    <header_from>example.com</header_from>
  </identifiers>
</record>
```
*One record of an aggregate report, from RFC 9990's example. It shows 123 messages from 192.0.2.123 that failed SPF but passed DMARC through aligned DKIM. A source IP that you do not recognise and that sends as your domain is either a forgotten vendor or a spoofer.*

> **warn:** Misconception: "we have DMARC, so we are protected from phishing". DMARC at p=reject stops exact-domain spoofing of **your** domain. DMARC does nothing against lookalike domains, display-name spoofs or a compromised real mailbox. And p=none stops nothing at all: p=none only reports.

**Quiz:** corp.example publishes p=reject. A message arrives with From: billing@corp.example. SPF passes for mailer.example, which is not aligned. A DKIM signature from corp.example fails because a gateway edited the body. What is the DMARC result?
A. Fail, because no passing mechanism aligns
B. Pass, because SPF passed
C. Pass, because the DKIM domain aligns
D. None, because the signature was edited

*Answer:* A. Fail, because no passing mechanism aligns. DMARC needs a pass that is also aligned. SPF passed, but for an unaligned domain. DKIM is aligned, but DKIM failed. Neither qualifies, so DMARC fails and p=reject applies. Edits in transit are a known source of legitimate DMARC failures.

**Quiz:** An attacker sends from payroll.corp.example, a subdomain that does not exist in DNS. corp.example's record is 'v=DMARC1; p=reject; sp=none'. Without an np= tag, which policy applies?
A. reject, from p=
B. quarantine by default
C. No policy; receivers skip non-existent domains
D. none, from sp=

*Answer:* D. none, from sp=. RFC 9989: if np= is absent, the sp= policy (if present) applies to non-existent subdomains. Otherwise p= applies. Here that policy is none, so the receiver delivers the spoof. Adding np=reject closes this gap, as gov.uk does.

## Lesson 9: Reading headers to triage a suspicious message

An employee reports: "Dana (our CEO) wants an urgent wire, it feels odd." As an analyst, you open the **raw headers**. In most mail apps, the command is "show original" or "view message source". Everything you learned so far is in the raw headers, if you know which lines to believe.

Receiving servers write their verdicts in one header, **Authentication-Results** (RFC 8601). The header starts with the **authserv-id**, the name of the server that did the checks. Then comes one `method=result` entry per check. Each entry has properties that say what the server checked:

- `smtp.mailfrom` for SPF's envelope domain
- `header.d` for DKIM's signing domain
- `header.from` for DMARC's Author Domain

```
Authentication-Results: mx.corp.example;
 spf=fail smtp.mailfrom=corp.example;
 dkim=none;
 dmarc=fail (p=none) header.from=corp.example
Received: from mail.cheap-host.example (mail.cheap-host.example [203.0.113.9])
 by mx.corp.example with ESMTPS; Tue, 10 Mar 2026 09:14:02 +0000
Authentication-Results: mx.corp.example; spf=pass; dkim=pass; dmarc=pass
Received: from laptop (unknown [198.51.100.77])
 by mail.cheap-host.example with ESMTPSA; Tue, 10 Mar 2026 09:13:58 +0000
From: "Dana Ruiz, CEO" <dana.ruiz@corp.example>
Reply-To: dana.ruiz.ceo@freemail.example
To: ap-team@corp.example
Subject: Urgent wire before 11:00
Date: Tue, 10 Mar 2026 09:13:55 +0000
Message-ID: <a1b2c3@cheap-host.example>

Can you process a payment today? I am in meetings, email only.
```
*The reported message, raw. Two Authentication-Results headers both claim to come from mx.corp.example. Only one can be real.*

Work from the top down, and use what lessons 4 to 8 taught:

1. **Which Authentication-Results is yours?** Your border server prepends its header above its own Received line. The top header says `spf=fail`, `dkim=none`, `dmarc=fail`. The second header sits **below** your server's Received line. So that header was already in the message when the message arrived: the sender wrote it.
2. **Who connected?** Your server's Received line (the top one) saw `203.0.113.9`, which called itself `mail.cheap-host.example`. The lower Received line names a laptop at 198.51.100.77. Someone wrote that line before your server got the message, so the line is a claim.
3. **Do the identities agree?** From is `corp.example`, and Reply-To is `freemail.example`. The Message-ID came from `cheap-host.example`.
4. **What does it ask for?** Urgency, secrecy, money: the BEC pattern of lesson 13.

> **key:** RFC 8601 sets two rules. A border server MUST delete any Authentication-Results header that claims the server's own authserv-id but did not come from a trusted server. Mail apps should ignore these headers unless the hostname is on an explicit trusted list. Trust exactly one header: the topmost one from your own authserv-id.

**Predict:** A junior analyst's script searches the whole message for the text 'dmarc=pass' and marks a message safe if found. What does it say about this message?

*Answer:* It says **safe**. The attacker added `Authentication-Results: mx.corp.example; spf=pass; dkim=pass; dmarc=pass` lower in the headers, so the text is present. A compliant border server would delete that header, but scripts must not rely on that deletion. Parse only the topmost Authentication-Results that carries your own authserv-id, as the script below does.

**Animation: A header triage script, run on the reported message**
1. Parse the raw text with Python's standard email library. policy.default gives structured access to address headers.
2. get_all returns Authentication-Results headers top first. The first one whose authserv-id is ours is the real verdict; the loop returns before reaching the forged one.
3. Every check that is not 'pass' becomes a flag.
4. Reply-To points to a different domain than From: a classic sign that replies are being diverted.
5. The connecting IP comes from the top Received header, written by our own MX. Lower Received lines are claims made before the message reached us.
6. The verdict. The script does not decide alone: it gives the analyst facts that are hard to fake.

Run the script as `python3 triage.py suspect.eml`. The output above is the real output for the message shown. Why did this spoof reach an inbox at all? Look at the top header: `dmarc=fail (p=none)`. corp.example is still in DMARC monitoring mode, so its record expressed no preference. The receiver delivered the failure as normal.

That delivery is the cost of stopping at p=none. (In real systems, internal relays often add Received lines above the line of the border server. Pick the line of your border MTA by its name, not by its position.)

**Defender view.**

- Prevention: move your domain to p=reject. Tag external mail. Flag display names that match executives on external addresses.
- Detection: alert on inbound mail where header From is your own domain and DMARC fails. Once you fix your senders, nobody legitimate should send such mail.
- Response: search all mailboxes for the same sending IP, Message-ID domain and Reply-To address to find other recipients. Then purge those messages (lesson 14).

> **warn:** Do not open links or attachments from a reported message on your own workstation during triage. Read headers as text, and send URLs and files to a sandbox (lesson 11).

**Quiz:** A message has two Authentication-Results headers: the top from mx.corp.example (dmarc=fail) and a lower one from mx.corp.example (dmarc=pass). Which do you trust?
A. The lower one, because it is older and closer to the sender
B. The top one, because your border server added it on arrival
C. Neither; attackers always forge Authentication-Results
D. Both; take the more favourable

*Answer:* B. The top one, because your border server added it on arrival. Your border server prepends its result on arrival. So the top header that carries your own authserv-id is yours. Every lower header existed before your server got the message. RFC 8601 says the border server should delete such forged copies.

**Quiz:** Which header detail is the hardest for an external sender to fake?
A. The display name in From
B. The IP address in the Received header written by your own border server
C. The bottom Received header's IP address
D. The Message-ID

*Answer:* B. The IP address in the Received header written by your own border server. Your own server wrote that line. The server used the address of the TCP connection that it actually accepted. The sender (or a relay) controlled all the other fields as text, including lower Received lines. Behind proxies or relays, the address is the last hop, not the true origin. But the address is a fact, not a claim.

## Lesson 10: Lookalike domains and homoglyphs

Once a company publishes DMARC at p=reject, forging its exact domain stops working. So attackers register a domain that **looks like** the real one. They own that domain, so they can publish valid SPF, DKIM and DMARC for it. Every check then passes.

Common shapes, with `corp.example` as the target:

- **Typo or character swap**: `c0rp.example`, `corp.exarnple` ("rn" reads as "m"). Brian Krebs is an investigative security journalist. Krebs describes BEC crews that register domains "one or two letters off", such as `examp1e.com` with the digit 1 for the letter l.
- **Added words**: `corp-example-billing.com`, `corpexample-support.com`.
- **Different top-level domain**: `corp.example.co`, or the same name under another suffix.
- **Subdomain tricks**: `corp.example.login-verify.net`. Here the real registered domain is `login-verify.net`. Read domains from right to left.

The hardest kind uses **homoglyphs**: characters from other alphabets that fonts draw the same as Latin letters. **Unicode** is the standard that assigns a number to every character of every script. The number is a code point, written U+ and hex. Unicode calls these look-alike characters **confusables**. Unicode publishes lists of them in Unicode Technical Standard 39 (UTS 39, "Unicode Security Mechanisms").

Domain names can contain non-Latin letters through **IDN** (internationalized domain names). But DNS limits host names to ASCII letters, digits and hyphens. ASCII is the basic 128-character Latin set. So software converts each IDN label to ASCII with **Punycode** and adds the prefix `xn--`. RFC 3492 describes Punycode as "a simple and efficient transfer encoding syntax" for IDNA (Internationalizing Domain Names in Applications). As a result, a domain that displays as "apple" can be a completely different name in DNS.

**Animation: Two words that look identical**
1. Top: the Latin word 'apple'. Bottom: five Cyrillic letters. In most fonts the two rows render the same.
2. Their code points differ in every position. To DNS these are unrelated names: apple.com versus xn--80ak6aa92e.com.
3. The 'l' is U+04CF, Cyrillic small letter palochka, and the 'e' is U+0435, Cyrillic small letter ie. UTS 39 lists them as confusable with l and e.

```
import unicodedata

def check(domain):
    label = domain.split(".")[0]
    ace = domain.encode("idna").decode()
    scripts = {unicodedata.name(ch).split()[0] for ch in label}
    flag = "MIXED" if len(scripts) > 1 else ""
    print(f"{ace:20} {sorted(scripts)} {flag}")

check("apple.com")
check("аpple.com")                     # Cyrillic a + Latin pple
check("аррӏе.com")   # every letter Cyrillic

# Output:
# apple.com            ['LATIN'] 
# xn--pple-43d.com     ['CYRILLIC', 'LATIN'] MIXED
# xn--80ak6aa92e.com   ['CYRILLIC']
```
*Python 3 standard library. The idna codec produces the xn-- form. The script guess is crude: it takes the first word of each character's Unicode name, so a digit or hyphen counts as a script. Real tools use the Unicode Script property. Note the last line: all-Cyrillic passes a mixed-script check.*

The script shows why one simple rule is not enough. A **mixed-script** check flags labels that combine Latin and Cyrillic letters. That check catches `xn--pple-43d` but not the all-Cyrillic `xn--80ak6aa92e`. UTS 39 calls the all-Cyrillic case a **whole-script confusable**.

UTS 39's stronger tool is the **skeleton**. To make a skeleton, map every character to a representative look-alike. Two strings are confusable exactly when their skeletons are equal. Compute the skeleton of every domain in incoming mail and links. Compare each skeleton with the skeletons of your own domains and your partners' domains.

**Case: Ubiquiti, 2015.** Ubiquiti Networks is a network-equipment maker. Ubiquiti disclosed to the US SEC (Securities and Exchange Commission) that it lost USD 46.7 million. The loss came through employee impersonation and fraudulent requests from an outside entity that targeted its finance department. Ubiquiti recovered USD 8.1 million.

The company did not say exactly how the attackers fooled it. Krebs's report on the case explains the usual method. The attacker phishes an executive's mailbox, or emails staff from a lookalike domain. Reply-To points to the attacker's domain, so every answer goes to the attacker.

**Defender view.**

- Prevention: register the obvious variants of your own domain. Keep a list of partner domains, and flag mail from close relatives of those domains.
- Detection: use skeleton and edit-distance matching on sender domains and links. Edit distance counts the single-character edits between two names. Also alert on mail from domains registered in the last few days.
- Response: block the domain at the mail gateway and web proxy. Search for other recipients. Report the domain to the registrar.

> **warn:** Misconception: "hover over the link and check the domain" solves this problem. A homoglyph domain can look correct even when you hover. On phones, you often cannot hover. Machine checks (skeletons, domain age) and phishing-resistant logins (lesson 12) do most of the work. Human checks are a backup.

**Quiz:** Whoever registered 'login-verify.net' controls which of these domains?
A. login-verify.corp.example
B. corp.example
C. corp.example.login-verify.net
D. verify.corp.example

*Answer:* C. corp.example.login-verify.net. Read right to left. corp.example.login-verify.net is a subdomain of login-verify.net, so the owner of login-verify.net controls it. The other three are under corp.example.

**Quiz:** A filter flags only domains that mix Latin and Cyrillic letters in one label. Which lookalike of 'apple.com' slips through?
A. xn--80ak6aa92e.com (all five letters Cyrillic)
B. xn--pple-43d.com (Cyrillic a + Latin pple)
C. apple.com
D. None; mixed-script checks catch every homoglyph

*Answer:* A. xn--80ak6aa92e.com (all five letters Cyrillic). All-Cyrillic labels are single-script, so a mixed-script rule passes them. UTS 39 calls this case a whole-script confusable. Skeleton comparison catches it.

## Lesson 11: Malicious links, attachments and HTML smuggling

A lure must make the person do something. Almost always, the lure asks for one of two actions: **follow a link** or **open a file**.

Start with links. In HTML email, the text you see and the place a link goes are separate. In `<a href="X">Y</a>`, the visible text is Y and the destination is X. Y can even look like a URL.

A **credential-harvest page** sits at X: a copy of a real login page whose form sends what you type to the attacker. The domain of this page can be a lookalike (lesson 10) or a hacked legitimate site. The page can also hide behind a **URL shortener**: a service that turns a long address into a short one that redirects. The Podesta email of lesson 5 used a URL shortener.

```
from html.parser import HTMLParser
from urllib.parse import urlsplit


class Links(HTMLParser):
    def __init__(self):
        super().__init__()
        self.href, self.found = None, []

    def handle_starttag(self, tag, attrs):
        if tag == "a":
            self.href = dict(attrs).get("href", "")

    def handle_data(self, text):
        if self.href is not None:
            self.found.append((text.strip(), self.href))
            self.href = None


html = ('<p>Review the invoice at '
        '<a href="https://login.corp-example.test/s/9f2">'
        'https://portal.corp.example/invoices</a></p>')
p = Links()
p.feed(html)
for text, href in p.found:
    shown = urlsplit(text).hostname if "://" in text else None
    real = urlsplit(href).hostname
    print("shown:", shown, "| real:", real,
          "| MISMATCH" if shown and shown != real else "")

# Output:
# shown: portal.corp.example | real: login.corp-example.test | MISMATCH
```
*This Python code uses only the standard library. It finds links whose visible text names one host but whose href goes to another host. Real filters also follow redirects and expand shortened URLs.*

Now files. **Macros** are small programs inside Office documents. Macros use **VBA** (Visual Basic for Applications, the scripting language built into Microsoft Office). When a user clicks "enable content", the macro of the document runs with the rights of that user.

So macro documents became a standard way to deliver malware. Microsoft's documentation calls VBA macros "a common way for malicious actors to gain access to deploy malware and ransomware". Office now blocks macros by default in files from the internet.

How does Office know that a file came from the internet? Windows attaches the **Mark of the Web** (MOTW) to the file. MOTW is a marker that records that a file came from an untrusted location, such as a browser download or an email attachment. Microsoft notes that MOTW only applies to files saved on NTFS (the standard Windows disk file system). This limit is one reason why defenders also block attachment types they do not need, such as disk images, at the gateway.

**Case: RSA, March 2011.** RSA is the security company that made SecurID login tokens. Uri Rivner of RSA described the intrusion in a blog post, "Anatomy of an Attack".

The attackers sent two phishing emails over two days to two small groups of employees. These employees were not especially high-profile. The subject was "2011 Recruitment Plan". One employee retrieved the message **from the Junk folder**. The employee opened the attached spreadsheet, "2011 Recruitment plan.xls".

The spreadsheet contained a **zero-day** in Adobe Flash: a flaw that attackers exploit before the vendor has released a fix. The flaw has the ID CVE-2011-0609. A CVE (Common Vulnerabilities and Exposures) number is the public catalogue ID for one known flaw.

The exploit installed a variant of the Poison Ivy **RAT**. Rivner uses the term remote administration tool for RAT. Others call it a remote access tool: software that lets an attacker control the machine. The RAT connected outward to its controller.

[Wired's 2021 account](https://www.wired.com/story/the-full-story-of-the-stunning-rsa-hack-can-finally-be-told/) reports the final target of the intruders. They wanted the secret "seed" values behind SecurID tokens.

**Animation: RSA 2011: from a spreadsheet to stolen seeds**
1. A targeted email with a plausible HR subject reaches a few staff. The filter did its job: the message landed in Junk.
2. An employee pulls it out of Junk and opens the spreadsheet. The embedded Flash object exploits CVE-2011-0609.
3. A Poison Ivy backdoor is installed. It calls out to the attacker's server, which is harder to spot than an inbound connection.
4. The attackers move to more privileged accounts and servers, stage data internally, and send password-protected archives out over FTP, per Rivner.
5. Wired's 2021 account: the target was the 'seed' values behind SecurID tokens. Defender cuts: block legacy active content, keep Junk quarantined, alert on new outbound beacons.

**HTML smuggling** is a newer way to deliver a malicious file. MITRE ATT&CK lists HTML smuggling as technique T1027.006. MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a public catalogue of attacker techniques. The non-profit MITRE Corporation runs the catalogue, and the name MITRE is not an acronym.

Here is the concept only. The email carries an HTML file or links to a page. JavaScript on the page **builds the malicious file inside the browser** from data embedded in the page. The script uses a Blob (a JavaScript object that holds raw bytes). Or it uses a data URL (a link that carries the bytes of the file inside the address). Then the script triggers a download.

The mail gateway and the web proxy see only ordinary text/html. So content filters that look for a dangerous file never see one.

The browser assembles the file on the endpoint (the user's own device), so defence moves to the endpoint too:

- Block or neutralise HTML attachments from outside.
- Rely on browser and endpoint scanning of the downloaded file. The file still carries MOTW.
- Watch for archives or scripts that the browser creates right after a user opened an HTML attachment.

> **tip:** Defender view for links and files:
> 
> - **URL rewriting**: the gateway replaces each link with a link through its own scanner. So the gateway can block a site that turns malicious after delivery.
> - **Sandboxing**: the system opens attachments and links in an isolated virtual machine. It watches what they do before it releases them.
> - Block macro-enabled and container file types from outside.
> - Raise endpoint alerts when an Office app or a browser starts a script interpreter.

**Quiz:** Why did RSA's spam filter not prevent the 2011 compromise?
A. The filter was disabled
B. The email came from an internal address
C. The email did land in Junk, but an employee retrieved it and opened the attachment
D. Flash files cannot be scanned

*Answer:* C. The email did land in Junk, but an employee retrieved it and opened the attachment. Rivner wrote that the attackers crafted the email well enough to trick an employee into retrieving it from Junk. A filter that moves mail to a folder that users can browse is a soft control. Quarantines that users cannot release on their own are stronger.

**Quiz:** A gateway inspects every attachment's file type and blocks executables. Why does HTML smuggling get past it?
A. JavaScript in the recipient's browser creates the executable, so it never crosses the gateway as a file
B. The gateway cannot read HTML
C. SMTP encrypts HTML attachments
D. Executables inside HTML are always signed

*Answer:* A. JavaScript in the recipient's browser creates the executable, so it never crosses the gateway as a file. The gateway sees only an HTML document. The payload exists as encoded data and becomes a file only on the endpoint. That is why endpoint and browser controls matter here.

## Lesson 12: Adversary-in-the-middle phishing and why passkeys resist it

Many companies answered credential phishing with MFA: a password plus a six-digit code or a phone prompt. Attackers answered with **adversary-in-the-middle (AiTM) phishing**. An AiTM attacker does not use a static fake page. Instead, they run a **reverse proxy**: a server that sits between the victim and the real site and passes every request and response through.

First, one background idea. After you log in, a website gives your browser a **session cookie**. A session cookie is a small random value that the browser sends with every later request, so the site knows it is still you. Whoever holds that cookie is logged in. They do not need the password or MFA again.

MITRE ATT&CK lists the theft of session cookies as technique [T1539](https://attack.mitre.org/techniques/T1539/). MITRE notes that open-source frameworks such as Evilginx2 and Muraena gather session cookies through a malicious proxy in phishing campaigns.

**Animation: An AiTM proxy relays a full login, MFA included**
1. The victim follows a phishing link to the proxy's lookalike domain. The proxy fetches the real login page and shows it, so everything looks genuine.
2. The victim types their password. The proxy forwards it to the real site.
3. The real site asks for the MFA code; the proxy relays the question, and the victim's answer, both ways.
4. Login succeeds. The real site issues a session cookie; the proxy keeps a copy and can now use the account from anywhere, with no further MFA.

Codes and push prompts fail here for the same reason they failed at Twitter (lesson 3): they are **not bound to the site**. A six-digit code works on whichever page the human types it into. An "Approve sign-in?" prompt cannot know which page the person is looking at.

An attacker who already has the password can also send prompt after prompt until a tired user taps Approve. This attack is called MFA fatigue (MITRE ATT&CK T1621). The human is the relay.

**Passkeys** fix exactly that weakness. A passkey is a **WebAuthn** credential: a public/private key pair created for one site. WebAuthn (Web Authentication) is the W3C browser standard. The W3C is the World Wide Web Consortium, the standards body of the web.

The site stores the public key. The private key stays in the device, or in a password manager that syncs it between your own devices with end-to-end encryption. The private key never goes to the site.

CISA calls FIDO (Fast IDentity Online)/WebAuthn "the only widely available phishing-resistant authentication". The FIDO Alliance is the industry group that created the protocol.

Three bindings in the WebAuthn standard defeat the proxy:

1. Each credential belongs to an **RP ID** (relying party ID: the domain of the site, such as `corp.example`). The browser only lets a page use an RP ID that is the page's own domain or a registrable parent of that domain. So a page on `login.corp-example.test` cannot ask for a `corp.example` credential at all. The only exception is an origin that corp.example itself publishes as related. The attacker cannot publish that.
2. The browser, not the page, writes the real **origin** (scheme plus host) into `clientDataJSON`. The authenticator (the device or app that holds the private key) signs a hash of the origin together with a hash of the RP ID. A proxy cannot edit either value without breaking the signature.
3. The server must check that origin and RP ID hash before it accepts the login, as the code below shows.

**Animation: Server-side check: the proxy's origin gives it away**
1. The server knows its own RP ID and origin. These are fixed, not taken from the request.
2. Decode the clientDataJSON the browser produced. Its fields were filled in by the browser and are covered by the signature.
3. Type and challenge match: the challenge is a fresh random value from this login attempt, which stops replay of old responses.
4. The origin is the proxy's domain, not ours. The server rejects. (In practice the browser would already have refused to use a corp.example passkey there.)
5. When the user is really on login.corp.example, origin and RP ID hash match, and the server goes on to verify the signature with the stored public key.

Run the code with `node verify.mjs` (Node.js 18 or later). The code is a sketch of the checks that the WebAuthn spec lists for verifying an assertion:

1. The type is `webauthn.get`.
2. The challenge matches.
3. The origin is the expected one.
4. The RP ID hash matches.
5. Then the signature is valid.

In production, use a maintained WebAuthn library rather than writing these checks yourself.

**What passkeys do not fix.**

- Payment fraud needs no login at all (lesson 13).
- Malware already on the laptop can steal a session cookie after a legitimate login.
- Consent phishing also avoids passkeys. The lure asks the user to approve a request from a malicious app to read their mail. The request goes through OAuth, the standard for delegated app access. The token of the app needs no further login (MITRE ATT&CK T1528). Admins can require admin consent for new apps.
- Account **recovery** becomes the weak point. Suppose that the help desk will reset a passkey account to a password on a phone call. Then the MGM-style attack of lesson 3 still works. NYDFS concluded that hardware security keys would have stopped the Twitter attackers. That conclusion holds only if recovery is equally strict.

> **tip:** Defender view: detect AiTM by its traces. Signs:
> 
> - A session cookie used from a new IP address or country minutes after sign-in.
> - Sign-ins from hosting providers.
> - New inbox rules that hide or forward mail (MITRE T1564.008, a frequent next step toward BEC).
> 
> Respond by revoking all sessions and refresh tokens, not only resetting the password. Refresh tokens are long-lived tokens that get an app new sessions without a new login. The stolen cookie, not the password, gives access.

**Quiz:** A user on an AiTM phishing page enters their password and a correct six-digit TOTP code. TOTP (time-based one-time password) is the code that an authenticator app shows. What does the attacker get?
A. Nothing, because the code expires in 30 seconds
B. Only the password, because MFA stops the login
C. The user's private key
D. A valid session cookie for the real site, obtained by relaying the code in time

*Answer:* D. A valid session cookie for the real site, obtained by relaying the code in time. The proxy forwards the code at once, while the code is still valid. The real site completes the login and issues a session cookie. The proxy keeps that cookie.

**Quiz:** Why can an AiTM proxy not forward a passkey login in the same way?
A. Passkeys are too long to forward
B. The browser binds the credential to the site's domain and signs the real origin, so the proxy's domain gets no usable credential or a signature the server rejects
C. Passkeys only work offline
D. The proxy cannot read HTTPS traffic

*Answer:* B. The browser binds the credential to the site's domain and signs the real origin, so the proxy's domain gets no usable credential or a signature the server rejects. The proxy terminates HTTPS itself, so it can read the traffic. But the proxy cannot make the browser use a corp.example credential on the proxy's own domain. The proxy also cannot change the signed origin. That protection is origin binding.

**Quiz:** After an AiTM incident, the help desk resets the victim's password. Why is that not enough?
A. Passwords cannot be reset remotely
B. The attacker's stolen session cookie may stay valid until sessions are revoked
C. The attacker also needs the new password to keep reading mail
D. Password resets delete the mailbox

*Answer:* B. The attacker's stolen session cookie may stay valid until sessions are revoked. The attacker never needed the password after login: the cookie is the access. Revoke sessions and tokens. Remove the MFA methods and inbox rules that the attacker added. Then reset the password.

## Lesson 13: Business email compromise and invoice fraud

Some of the costliest phishing never steals a password or installs anything. This kind of phishing only asks for money, in the right voice, at the right moment.

The FBI's IC3 defines **business email compromise** (BEC) as a scam that targets businesses and individuals who perform legitimate transfer-of-funds requests. According to the IC3, attackers often carry out the scam by compromising real business or personal email accounts. They compromise these accounts through social engineering or computer intrusion, and then use them to make unauthorised transfers.

The 2024 public service announcement of the IC3 counted 305,033 domestic and international incidents between October 2013 and December 2023. These incidents had USD 55.5 billion in exposed losses. The 2025 annual report alone lists USD 3.05 billion.

The main variants:

- **CEO fraud**: a message that poses as an executive goes to someone who can pay ("urgent wire, keep it quiet"). The message uses display-name spoofs, lookalike domains, or exact-domain spoofs where the domain does not enforce DMARC.
- **Vendor or invoice fraud**: the attacker poses as a supplier and sends a bill or a "new bank details" letter. The amounts look normal because they are copies of normal amounts.
- **Account compromise**: the attacker has logged into a real mailbox, often by AiTM phishing (lesson 12). The attacker reads ongoing threads. The attacker replies inside those threads at the moment an invoice is due. Every authentication check passes, because the mail comes from the real account.
- **Voice cloning**: a call or voicemail in the cloned voice of an executive supports the request. The FBI's 2025 IC3 report says that attackers can use voice cloning to request wire payments. The report counts over USD 30 million in business losses to BEC involving AI. The call-back rule still works, because you dial a number you already hold.

**Case: Evaldas Rimasauskas, 2013 to 2015.** Rimasauskas, a Lithuanian national, posed as Quanta. Quanta is a Taiwanese manufacturer that did in fact build servers and other hardware for Facebook and Google. CyberScoop reports that Rimasauskas created domains spoofing Quanta. They sent fraudulent invoices that directed employees of the two companies to wire money.

The scheme took about USD 99 million from Facebook and USD 23 million from Google. Rimasauskas pleaded guilty. In December 2019, a Manhattan federal court sentenced them to five years in prison. A Lithuanian court order identified the two victims.

The lesson: even companies with large security teams paid. The request came through the normal accounts-payable process. It matched a real supplier relationship. The fraud needed no technical exploit.

**Animation: Anatomy of a mailbox-compromise invoice fraud (illustrative)**
1. Day 0: a supplier's accounts clerk enters their password on an AiTM page. The attacker now has a session in the supplier's real mailbox.
2. Day 1: the attacker adds an inbox rule that moves mail containing 'invoice' or 'bank' to an obscure folder, so the real clerk misses replies.
3. Days 1 to 12: the attacker silently reads threads with customers and waits for a large invoice to come due.
4. Day 12: inside the real thread, from the real address, a reply: 'Our bank changed, please use this account.' The customer's accounts payable (AP) team updates the details and pays on day 14.
5. Day 29: the real supplier asks why the invoice is unpaid. Two weeks have passed; recovery is now much harder. The IC3 stresses that time is of the essence after a fraudulent transfer.
6. The defended version: a call-back on the supplier's known number on day 13 exposes the fraud before any money moves.

**How to detect a compromised mailbox.** Attackers hide their work with mailbox rules. MITRE ATT&CK lists two kinds:

- Email hiding rules (T1564.008): rules that move or delete mail to less noticeable folders, often by keyword.
- Email forwarding rules (T1114.003). MITRE notes that these rules can keep access to the mail of a victim even after a password reset.

A rule audit is cheap. The script below runs over an exported list of rules. We invented the export format for the example.

```
import json

OUR_DOMAINS = {"corp.example"}
WATCH = {"invoice", "payment", "wire", "bank", "remittance"}

rules = json.loads("""[
 {"mailbox": "pat@corp.example", "name": "Newsletters",
  "if_words": ["digest"], "move_to": "Reading", "forward_to": null},
 {"mailbox": "pat@corp.example", "name": ".",
  "if_words": ["invoice", "bank"], "move_to": "RSS Feeds", "forward_to": null},
 {"mailbox": "lee@corp.example", "name": "sync",
  "if_words": [], "move_to": null, "forward_to": "lee.backup@freemail.example"}
]""")


def risky(rule):
    why = []
    hits = WATCH & {w.lower() for w in rule["if_words"]}
    if hits and rule["move_to"] in {"RSS Feeds", "Archive", "Deleted Items"}:
        why.append("hides " + "/".join(sorted(hits)) + " mail")
    fwd = rule["forward_to"]
    if fwd and fwd.split("@")[-1] not in OUR_DOMAINS:
        why.append("forwards to external " + fwd)
    if len(rule["name"].strip(" .")) == 0:
        why.append("blank-looking name")
    return why


for r in rules:
    if why := risky(r):
        print(r["mailbox"], "|", r["name"], "|", "; ".join(why))

# Output:
# pat@corp.example | . | hides bank/invoice mail; blank-looking name
# lee@corp.example | sync | forwards to external lee.backup@freemail.example
```
*This code needs Python 3.8 or later, because it uses :=. It flags rules that hide payment-related mail in quiet folders, rules that forward outside the company, and rules with names chosen to look empty.*

**Defender view.** Prevention is mostly process. That is why prevention works even against a perfect fake:

- **Out-of-band verification**: confirm any new payee or changed bank details by phone. Use a number already on file, never one in the email. The first prevention tip of the IC3 is to use secondary channels to verify requests for changes in account information.
- **Two-person approval** for new payees and for payments above a threshold.
- **Banners and DMARC** to remove the cheap spoofs, and **phishing-resistant MFA** to make mailbox takeover harder.

Detection: look for inbox rules and external forwarding, as above. Also look for sign-ins from unusual places. Watch for a change to the bank details of a payee shortly before a large payment.

Response: call your bank immediately to request a recall. File a complaint at ic3.gov. The IC3 says it may be able to help banks and law enforcement freeze funds. That help only works when the report is fast.

> **key:** BEC defeats technical email security by design: the best version of BEC comes from a real, authenticated account. The control that stops BEC is a payment process that does not trust email for changes to where money goes.

**Predict:** In the Ubiquiti case (lesson 10), money went from a Hong Kong subsidiary to overseas accounts. USD 8.1 million of USD 46.7 million was recovered. Which single factor most affects how much money a victim can recover?

*Answer:* **Speed of reporting.** Banks can sometimes recall or freeze a wire while the funds are still in the receiving account. Once the money has moved through further accounts and countries, recovery gets much harder. That is why the IC3 tells victims to contact their bank immediately and to file a complaint as soon as possible. It is also why detection on the day matters more than detection a month later.

**Quiz:** An attacker compromised the mailbox of a real supplier. The fraudulent 'new bank details' email passes SPF, DKIM and DMARC for the supplier's domain. Which control would most reliably have stopped the payment?
A. Moving your own domain to p=reject
B. Scanning the email's attachments in a sandbox
C. A rule that bank detail changes are confirmed by calling the supplier on a number already on file
D. Blocking all emails that mention 'bank'

*Answer:* C. A rule that bank detail changes are confirmed by calling the supplier on a number already on file. The email is authentic in every technical sense, so authentication and filtering cannot help. Your own DMARC protects your domain, not the domain of the supplier. A call-back on a known number reaches the real supplier, who did not send the request.

**Quiz:** Which mailbox artefact most strongly suggests an account takeover aimed at invoice fraud?
A. A rule named '.' that moves mail containing 'invoice' to RSS Feeds
B. A rule moving newsletters to a 'Reading' folder
C. An out-of-office auto-reply
D. A signature block with a phone number

*Answer:* A. A rule named '.' that moves mail containing 'invoice' to RSS Feeds. The rule moves payment-related mail to a folder that nobody reads. So the real account owner does not see replies about the fraud. The attacker also chose a rule name that looks blank. MITRE lists such hiding rules as T1564.008.

## Lesson 14: Layered defences and the analyst workflow for a reported phish

No single control stops phishing. So the UK NCSC's guidance organises defences in four layers. It asks organisations to cover at least some of each layer:

1. **Make it difficult for attackers to reach your users**. Use DMARC, SPF and DKIM on your domains. Honour the quarantine and reject policies of other domains. Filter and block inbound phishing and malware. Reduce what your website and social media give away for spear phishing.
2. **Help users identify and report suspected phishing**: training, plus an easy way to report.
3. **Protect your organisation from the effects of undetected phishing**: limit what a click can do. Examples are blocked macros, patched devices, phishing-resistant MFA and least privilege (each account gets only the access it needs).
4. **Respond quickly to incidents**: a plan, and people who practise it.

The technical controls you met in this course match those layers:

- **Filtering** at the gateway (reputation, content, authentication results) and **external-sender banners** (layer 1 and 2).
- **URL rewriting** with time-of-click checks, and **sandboxing** of attachments and links (layer 1 and 3).
- A **report button** in the mail client. The button sends the full original message, headers included, to the security team (layer 2 and 4).
- **Phishing-resistant MFA** (passkeys, security keys) and strict account recovery (layer 3).
- **Payment process controls** such as call-backs and two-person approval (layer 3).

**Training that works and training that does not.** Two large field studies are worth knowing:

- Daniele Lain, Kari Kostiainen and Srdjan Capkun ran a 15-month experiment with more than 14,000 employees of one company. Warnings on emails worked well. **Embedded training** is a lesson shown right after someone clicks a simulated phish. Embedded training did not make employees more resilient. It "can have unexpected side effects" that make employees more susceptible. Employee reports of suspicious mail worked as a fast, practical, collective detector.
- A UC San Diego team (Grant Ho, Ariana Mirian, Stefan Savage, Geoffrey Voelker and colleagues) studied over 19,500 healthcare employees for 8 months. They found no significant relationship between recent completion of annual awareness training and failure in a simulation. They found an "extremely low" difference from embedded training. Most users spent minimal time on the training pages.

**Animation: One campaign against the four NCSC layers**
1. A phishing campaign of many messages arrives. Layer 1 (authentication, filtering, a small digital footprint) stops most of it before any person sees it.
2. Some messages reach inboxes. Layer 2: banners and warnings help people pause, and the report button turns the first person who notices into a sensor.
3. Someone still clicks. Layer 3 limits the damage: blocked macros, sandboxed downloads, passkeys that will not sign in on a fake domain, payment call-backs.
4. Layer 4: the early report reaches the security team, which purges the rest of the campaign and revokes any stolen sessions before harm is done.
5. Harm happens only if every layer misses. That is why the NCSC asks for some measures in each layer rather than perfection in one, especially not in user training alone.

> **warn:** The NCSC also warns against punishing people who click simulated phish. Punishment erodes trust and stops people from reporting real mistakes. Punishment also starts to resemble entrapment. Teach the levers and process rules (lesson 2). Make reporting effortless, and celebrate reports.

**The analyst workflow for a reported phish.** A report is an alert with a human attached. A **SOC** (security operations centre, the team that monitors and responds to security alerts) typically handles a report like this:

1. **Acknowledge** the reporter quickly.
2. **Triage** from the raw message. Check the Authentication-Results from your own server and the identities. Check the Received chain (lesson 9) and run lookalike checks (lesson 10).
3. **Analyse** links and attachments in a sandbox, never on your own workstation (lesson 11).
4. **Scope**: search all mailboxes for the same sender, subject, URLs or file hash. Check proxy and sign-in logs for who clicked or logged in.
5. **Contain**: purge the message everywhere. Block the indicators (signs of the attack, such as domains, IPs and file hashes). For anyone who entered credentials, revoke sessions and inspect inbox rules (lessons 12 and 13).
6. **Report back and improve**: tell the reporter the outcome. Tune the filters with what you learned.

**Animation: From one report to a contained campaign**
1. An employee clicks Report. The full original message, headers included, lands in the SOC's queue.
2. Triage reads headers and authentication results. Benign? Release it and explain why to the reporter.
3. Suspicious: detonate URLs and files in a sandbox and pull out indicators: domains, IPs, file hashes, subject lines.
4. Scope: who else got it, who clicked, who logged in. One report often reveals dozens of recipients.
5. Contain: purge, block, revoke sessions for anyone who entered credentials. Then thank the reporter and tune the filters.

```
def respond(verdict, recipients, clicked, entered_creds, opened_file):
    steps = ["thank the reporter and tell them the outcome"]
    if verdict == "benign":
        return steps + ["release the message; note why it was benign"]
    steps += [f"purge the message from all {len(recipients)} mailboxes",
              "block sender domain, URLs and file hashes at gateway and proxy"]
    for user in entered_creds:
        steps += [f"{user}: revoke sessions, reset password, review MFA methods",
                  f"{user}: check inbox rules, forwarding and recent sign-ins"]
    for user in opened_file:
        steps.append(f"{user}: isolate the device and collect endpoint evidence")
    for user in sorted(set(clicked) - set(entered_creds) - set(opened_file)):
        steps.append(f"{user}: check proxy logs for what the browser loaded")
    return steps


for s in respond("malicious", ["pat", "lee", "kim", "ana"],
                 clicked=["lee", "kim"], entered_creds=["kim"], opened_file=[]):
    print("-", s)

# Output:
# - thank the reporter and tell them the outcome
# - purge the message from all 4 mailboxes
# - block sender domain, URLs and file hashes at gateway and proxy
# - kim: revoke sessions, reset password, review MFA methods
# - kim: check inbox rules, forwarding and recent sign-ins
# - lee: check proxy logs for what the browser loaded
```
*The containment step as code: the actions depend on what each recipient did. Real SOCs encode this logic in their ticketing or automation platform.*

**Practise legally.** Analyse only messages that you own or that someone gave you for training. Never test phishing on people without written authorisation from the organisation. Good starting points:

- Query the records of your own domain with `dig TXT _dmarc.yourdomain` and `dig TXT yourdomain`.
- Open "show original" on a newsletter in your own mailbox, and run the triage script on it.
- Try the free challenges on [Blue Team Labs Online](https://blueteamlabs.online/). Its downloadable cases include phishing emails to investigate safely.

**Quiz:** The simulated phishing click rate at your company dropped from 12 percent to 6 percent. But reports of real phish also dropped by half. What does the NCSC's guidance suggest?
A. Celebrate; clicks halved
B. Make the simulations harder until clicks reach zero
C. Investigate: falling reports may mean people fear blame, and reporting is the early-warning signal you need
D. Stop all reporting to reduce noise

*Answer:* C. Investigate: falling reports may mean people fear blame, and reporting is the early-warning signal you need. The NCSC warns that metrics that value the absence of problems incentivise silence. The NCSC recommends measuring how many people report. Fewer reports mean slower detection of the phish that do get through.

**Quiz:** During scoping you find that 40 people received the phish, 5 clicked, and 1 entered a password. Which action is most urgent for that one user?
A. Revoke their sessions and check for attacker-added MFA methods, inbox rules and forwarding
B. Send them extra training
C. Delete their mailbox
D. Wait for the password to expire

*Answer:* A. Revoke their sessions and check for attacker-added MFA methods, inbox rules and forwarding. A user who enters credentials, especially on an AiTM page, can hand over a live session. Revoke sessions first, and remove persistence (ways for the attacker to keep access), such as rules and new MFA devices. Training can wait.

**Quiz:** Lain et al. found one human-centred measure clearly effective at company scale. Which measure was it?
A. Embedded training pages after a simulated click
B. Monthly mandatory quizzes
C. Punishing repeat clickers
D. Employees collectively reporting suspicious emails through a report button

*Answer:* D. Employees collectively reporting suspicious emails through a report button. Crowd-sourced reporting detected new campaigns fast, with an acceptable operational load. Employees stayed active over long periods. Embedded training did not help and could have the opposite effect.

## Sources

- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321)
- [RFC 7208: Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [RFC 6376: DomainKeys Identified Mail (DKIM) Signatures](https://www.rfc-editor.org/rfc/rfc6376)
- [RFC 9989: Domain-Based Message Authentication, Reporting, and Conformance (DMARC)](https://www.rfc-editor.org/rfc/rfc9989)
- [RFC 8601: Message Header Field for Indicating Message Authentication Status](https://www.rfc-editor.org/rfc/rfc8601)
- [Unicode Technical Standard 39: Unicode Security Mechanisms](https://www.unicode.org/reports/tr39/)
- [W3C: Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/)
- [CISA: Implementing Phishing-Resistant MFA (fact sheet)](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)
- [CISA and FBI advisory AA23-320A: Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [NYDFS: Twitter Investigation Report (2020)](https://www.dfs.ny.gov/system/files/documents/2026/07/Twitter-Investigation-Report.pdf)
- [US v. Netyksho et al. indictment (2018), National Security Archive copy](https://nsarchive.gwu.edu/sites/default/files/documents/4599181/Indictment.pdf)
- [Uri Rivner, Anatomy of an Attack (RSA blog, 2011, archived)](https://web.archive.org/web/2011/http://blogs.rsa.com/rivner/anatomy-of-an-attack/)
- [Krebs on Security: Tech Firm Ubiquiti Suffers 46M Cyberheist (2015)](https://krebsonsecurity.com/2015/08/tech-firm-ubiquiti-suffers-46m-cyberheist/)
- [CyberScoop: Man sentenced for Facebook and Google invoice scam (2019)](https://cyberscoop.com/facebook-google-scam-man-sentenced/)
- [FBI IC3: 2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf)
- [FBI IC3 PSA I-091124: Business Email Compromise, The 55 Billion Scam](https://www.ic3.gov/PSA/2024/PSA240911)
- [UK NCSC: Phishing attacks, defending your organisation](https://www.ncsc.gov.uk/guidance/phishing)
- [Lain, Kostiainen, Capkun: Phishing in Organizations, Findings from a Large-Scale and Long-Term Study](https://arxiv.org/abs/2112.07498)
- [Ho, Mirian et al.: Understanding the Efficacy of Phishing Training in Practice (IEEE S&P 2025)](https://sysnet.ucsd.edu/~voelker/pubs/phishtrain-oakland25.pdf)
- [Stajano and Wilson: Understanding scam victims, seven principles for systems security](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-754.pdf)
- [Cialdini: The principles of persuasion (Influence at Work)](https://www.influenceatwork.com/7-principles-of-persuasion/)
- [Rekouche: Early Phishing](https://arxiv.org/abs/1106.4692)
- [MITRE ATT&CK T1027.006: HTML Smuggling](https://attack.mitre.org/techniques/T1027/006/)
- [Microsoft: Macros from the internet are blocked by default in Office](https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked)
