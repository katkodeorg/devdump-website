# Deception: honeypots, honeytokens and canaries

Decoys that no one should touch: low to high interaction honeypots, canary tokens over HTTP and DNS, decoy AWS keys, honey records, honeywords and honey SPNs, placement, fidelity, law and measured value.

Security · Core · 13 lessons · about 165 minutes · https://devdump.katkode.com/courses/deception-honeypots

Why it matters: Niche but high-fidelity detection; covered in GCIA/defender courses.

Prerequisites: [Logging and detection engineering](https://devdump.katkode.com/courses/logging-detection-engineering.md)

## What you will learn

- Explain why a decoy's alerts are rare and meaningful, and why that does not make them perfect
- Choose between low, medium and high interaction honeypots and contain the risky ones
- Build and read a localhost honeypot and HTTP and DNS canary tokens, and say what each alert can and cannot tell you
- Deploy decoy cloud keys, honey records, honeywords and Active Directory honey accounts and SPNs with matching detections
- Place decoys on the attack path, triage benign triggers without blinding yourself, and resist fingerprinting
- State the legal, privacy and safety limits of deception and measure a programme's value with evidence

## Lesson 1: An alarm nobody should trip: why deception detects

Most detection looks for bad behaviour hidden among millions of good events. **Deception** flips the problem: you plant things that have no legitimate use, so any interaction with them is suspicious by definition.

Tiny example. You put a spreadsheet called `passwords-2026.xlsx` on the finance file share. No employee needs it, no backup job should open it, and its contents are fake. The day it is opened, you get an alert, and the question is no longer "is this weird?" but "who is in our network?"

The vocabulary, defined once:

- **Honeypot**: a decoy system. Niels Provos, then at Google, defined it in the 2004 Honeyd paper as "a closely monitored computing resource that we intend to be probed, attacked, or compromised".
- **Honeytoken**: a decoy piece of data rather than a whole system: a fake credential, file, database row, URL or email address.
- **Canary token**: a honeytoken that reports its own use, usually by contacting a server you watch. The name comes from canaries carried into coal mines as an early warning of toxic gas. *Canarytokens* is also the name of a free service from Thinkst, a security company that sells the commercial Thinkst Canary.
- **Decoy**, **lure** and **breadcrumb**: MITRE's Engage framework (MITRE's public guide to planning deception and adversary engagement, covered in lesson 10) groups them as "deceptive systems and artifacts intended to serve as decoys, breadcrumbs, or bait". A breadcrumb is a pointer on a real machine (a saved connection, a script with a password) that leads an intruder to a decoy.

**Case: Lawrence Berkeley Laboratory, 1986 to 1987.** Clifford Stoll (the paper's subtitle calls Stoll an "astronomer-turned-sleuth") was tracing an intruder who came in from Germany over X.25 (a data network of the time). The intruder's connections were too short for the phone companies to finish a trace. Stoll's paper *Stalking the Wily Hacker* (Communications of the ACM, May 1988) describes the fix: "We baited the intruder by creating several files of fictitious text" that looked like memos about computers supporting the Strategic Defense Initiative (SDI), plus a mailing list and form letters from a nonexistent secretary.

The files were readable only by their owner and the system manager, with alarms set to show who read them. The intruder found them and "spent more than an hour reading them", long enough for the trace. Months later a letter arrived, addressed to the nonexistent secretary, asking to be added to the fictitious SDI mailing list. The full investigation is told in *Threat hunting*, lesson "What threat hunting is, and the hunt that started at 75 cents".

**Animation: Stoll's bait: fake files that bought time and evidence**
1. The intruder connects in short bursts. Each session is too brief for the telephone technicians to trace the call back to one line.
2. LBL plants files of invented memos about SDI computing, protected so only the owner and system manager can read them, with alarms on access.
3. The intruder, who searched for words like "sdi" and "norad", finds the files and reads them for more than an hour. The read itself fires the alarm.
4. The long session gives the technicians time to complete the trace. Months later a letter asks to join the fictitious mailing list: the bait also revealed intent.

Why does this work so well? In 2003, on a mailing list about intrusion detection, Lance Spitzner of the Honeynet Project (a non-profit security research organisation, founded in 1999, that studies attacks with honeypots) put it plainly: "for honeypots, everything is an anamoly [sic]. The concept of a honeypot is it has no production or authorized activity." Spitzner estimated that where a network sensor produced 5,000 alerts a day, a honeypot "could only generate 5 or 10 alerts a day, alerts you most likely need to take action on."

Recall the base-rate trap from *Logging and detection engineering*: when benign events vastly outnumber attacks, even a 1% false positive rate buries the real alerts. A decoy escapes the trap differently. It does not judge millions of events; it only sees the handful of things that touch it.

```
def report(name, true_alerts, false_alerts):
    total = true_alerts + false_alerts
    print(f"{name}: {total:,.1f} alerts/year, "
          f"{true_alerts:,.1f} real, precision {true_alerts / total:.1%}")

# Rule from the prerequisite course: 1,000,000 events a day, 10 of
# them attacks; 99% of attacks caught, 1% of benign events flagged.
days = 365
report("rule ", 10 * 0.99 * days, (1_000_000 - 10) * 0.01 * days)

# Decoy file: nothing legitimate should open it. Over a year, say
# 2 intrusions reach that server and 1 of them opens the file; a
# nosy admin and a misconfigured indexer open it by mistake.
report("decoy", 1, 2)
```
*Toy numbers: the behaviour rule from the prerequisite course next to one decoy file. The decoy's false triggers are an assumption, made explicit.*

```
rule : 3,653,577.0 alerts/year, 3,613.5 real, precision 0.1%
decoy: 3.0 alerts/year, 1.0 real, precision 33.3%
```
*Output. Precision of 33% sounds bad, but the decoy produces three alerts a year, so each one gets full attention.*

Read the second line carefully: the decoy is not magic. Accidental touches happen, and a decoy only fires if an intruder happens to touch it, so it misses most intrusions (low recall). What it changes is **volume**. Three alerts a year can each get a senior analyst's full attention; three and a half million cannot. Deception complements behaviour detection; it never replaces it.

> **key:** A decoy has no legitimate users, so the number of things that touch it is tiny. That, not cleverness, is where its signal comes from. Every design choice in this course protects that property.

> **warn:** Deception is not "hacking back" or trapping people into crimes. Decoys sit inside your own systems and only watch. What you may do with what they record is covered in lesson 12.

**Quiz:** A behaviour rule and a decoy file both have some false positives. Why can the decoy still be the better alert?
A. Decoys never produce false positives, so precision is always 100%
B. Its alert volume is tiny because only things that touch it are judged, so each alert can be investigated fully
C. Decoys detect every intrusion, so recall is perfect
D. Decoy alerts are encrypted, so attackers cannot suppress them

*Answer:* B. Its alert volume is tiny because only things that touch it are judged, so each alert can be investigated fully. Accidental touches do happen (option A is wrong), and a decoy only fires if the intruder touches it (option C is wrong). Its value is a very small, mostly meaningful stream of alerts.

**Quiz:** Which item is a honeytoken rather than a honeypot?
A. A virtual machine running a fake SSH service
B. A whole subnet of decoy servers
C. A fake AWS access key left in a deployment script
D. A real server with extra logging

*Answer:* C. A fake AWS access key left in a deployment script. A honeytoken is decoy data (a credential, file, record or URL). A fake service or a network of decoy machines is a honeypot or honeynet; a real server with logging is just monitoring.

## Lesson 2: Honeypots by interaction: low, medium and high

The first question about any honeypot is **how much can the visitor do?** That is its *interaction level*.

Tiny example: three decoys on port 23 (Telnet, the old unencrypted remote login). The first prints `login:`, records whatever is typed and always says "Login incorrect". The second lets the visitor "log in" to a fake shell that answers `ls` and `uname` from a script. The third is a real Linux virtual machine with a weak password. All three see the same scanner; they learn very different amounts, at very different risk.

Provos's Honeyd paper (Honeyd is the open-source daemon it describes, which simulates many virtual honeypots on one machine) gives the standard definitions:

- A **high-interaction** honeypot "simulates all aspects of an operating system" (in practice it usually *is* a real one) and "can be compromised completely, allowing an adversary to gain full access to the system and use it to launch further network attacks."
- A **low-interaction** honeypot "simulates only some parts, for example the network stack" and only "services that cannot be exploited to get complete access". It is cheap, safe and good for learning "about network probes or worm activity".

Many tools sit in between. **Cowrie**, an open-source SSH and Telnet honeypot, describes itself as "medium to high interaction": by default it emulates a UNIX shell and file system in Python, and in proxy mode it forwards sessions to a real system to watch what attackers do there. Provos also distinguishes **physical** honeypots (a real machine with its own address) from **virtual** ones simulated by another machine.

**Animation: Three interaction levels, one attacker**
1. Low interaction: the decoy only records credentials and probes. Nothing real can be exploited, so the risk is tiny, and so is what you learn.
2. Medium interaction: a scripted shell lets the visitor run commands and download files into a fake file system. You learn their next steps; the emulation can be spotted if it is imperfect.
3. High interaction: a real operating system. You see real exploits and real tools, but the intruder truly owns the box and can use it to attack others.
4. So a high-interaction honeypot needs data control: a gateway that lets you collect logs but stops the compromised decoy from reaching other victims.

Two more axes. **Research** honeypots sit on the Internet to learn what attackers do in general. **Production** honeypots sit inside your network to detect intruders in it. MITRE's D3FEND knowledge base of defensive techniques ([its FAQ](https://d3fend.mitre.org/faq/) expands the name as Detection, Denial, and Disruption Framework Empowering Network Defense) splits decoy environments by connection: an *integrated honeynet* places decoys inside production, a *connected honeynet* is attached to the enterprise network without exposing production systems, and a *standalone honeynet* is not connected to production at all. A **honeynet** is simply a network of honeypots.

At the far low end is the **network telescope** (also called a darknet): a block of unused addresses that nobody should ever contact. It answers nothing and records every packet that arrives, which is why it measures scanning and worms so well.

**Case: Mirai, 2016.** Mirai was a botnet that took over Internet of Things (IoT) devices such as cameras and routers by logging in with default passwords. A study by Manos Antonakakis (Georgia Tech) and others (USENIX Security 2017) combined several decoys:

- A **network telescope** of 4.7 million addresses run by Merit, a US research network. Mirai's scanner set every probe's TCP sequence number equal to the destination address, a 1 in $2^{32}$ coincidence, so its probes could be counted exactly: 116.2 billion probes from 55.4 million addresses.
- **Telnet honeypots** on Amazon EC2 (cloud) servers that "presented a BusyBox shell and IoT-consistent device banner" (BusyBox: a tiny Unix toolset) and kept binaries fetched with `wget` or `tftp`. To avoid collateral damage, the team "blocked all other outgoing requests". From 2 November 2016 to 28 February 2017 they logged 80,000 connection attempts from 54,000 addresses and collected 151 binaries, 141 of them Mirai.

Together with banner scans and attack logs, this showed the botnet's growth to a peak of about 600,000 infected devices.

> **warn:** "High interaction" is not "better". It is more informative and more dangerous. Choose the lowest level that answers your question: for internal detection, a decoy that only needs to notice a login attempt does not need a real shell.

**Quiz:** You want to know the moment anyone on your internal network tries to log in to a fake database server. Which honeypot fits best?
A. A high-interaction database server with real data, so the intruder stays longer
B. A network telescope on the Internet
C. A low-interaction decoy that answers the database port and logs every connection and login attempt
D. A medium-interaction shell honeypot exposed to the Internet

*Answer:* C. A low-interaction decoy that answers the database port and logs every connection and login attempt. Detection inside your network needs only the attempt, and a low-interaction decoy gives that at almost no risk. Real data in a decoy is a breach waiting to happen; Internet-facing decoys answer a different question.

**Quiz:** Why could the Mirai researchers count scanning probes in their telescope so precisely?
A. Mirai's probes had a TCP sequence number equal to the destination address, which random traffic almost never does
B. The telescope completed a handshake with every scanner
C. Mirai used a unique source port
D. Every probe carried the word Mirai in its payload

*Answer:* A. Mirai's probes had a TCP sequence number equal to the destination address, which random traffic almost never does. The paper fingerprinted Mirai by that stateless-scanning artifact: a random 32-bit sequence number equals the destination address with probability 1 in 2^32. A telescope never answers, so it sees only first packets.

## Lesson 3: Build a low-interaction honeypot on localhost

The fastest way to understand a honeypot is to write one. Ours imitates a Telnet login prompt, records every username and password typed, never lets anyone in, and writes one JSON (JavaScript Object Notation) event per action, the same shape a SIEM ingests.

Two safety rules for every lab in this course. First, bind to `127.0.0.1` (loopback: reachable only from the same computer), never to `0.0.0.0` (every interface). Second, ask the operating system for a free port (port 0) instead of using 23, which on Linux needs root. The "visitor" is a tiny client in the same script standing in for a bot.

```
import asyncio, json
EVENTS = []

async def fake_telnet(reader, writer):
    ip = writer.get_extra_info("peername")[0]
    EVENTS.append({"eventid": "session.connect", "src_ip": ip})
    for _ in range(3):                       # 3 tries, then hang up
        writer.write(b"login: "); await writer.drain()
        user = (await reader.readline()).decode(errors="replace").strip()
        writer.write(b"Password: "); await writer.drain()
        pw = (await reader.readline()).decode(errors="replace").strip()
        EVENTS.append({"eventid": "login.failed", "username": user,
                       "password": pw, "src_ip": ip})
        writer.write(b"Login incorrect\n")   # never lets anyone in
    EVENTS.append({"eventid": "session.closed", "src_ip": ip})
    writer.close()

async def visitor(port, tries):              # stands in for a bot
    r, w = await asyncio.open_connection("127.0.0.1", port)
    for user, pw in tries:
        await r.readuntil(b"login: "); w.write(f"{user}\n".encode())
        await r.readuntil(b"Password: "); w.write(f"{pw}\n".encode())
    await r.read(); w.close()

async def main():
    # bind to localhost only, on a free port the OS picks
    srv = await asyncio.start_server(fake_telnet, "127.0.0.1", 0)
    port = srv.sockets[0].getsockname()[1]
    await visitor(port, [("root", "root"), ("admin", "admin"),
                         ("root", "12345")])
    srv.close(); await srv.wait_closed()
    for e in EVENTS:
        print(json.dumps(e))

asyncio.run(main())
```
*A toy low-interaction honeypot and a fake visitor, both on 127.0.0.1. Python 3.9 or later, standard library only.*

```
{"eventid": "session.connect", "src_ip": "127.0.0.1"}
{"eventid": "login.failed", "username": "root", "password": "root", "src_ip": "127.0.0.1"}
{"eventid": "login.failed", "username": "admin", "password": "admin", "src_ip": "127.0.0.1"}
{"eventid": "login.failed", "username": "root", "password": "12345", "src_ip": "127.0.0.1"}
{"eventid": "session.closed", "src_ip": "127.0.0.1"}
```
*Real output. Every keystroke the visitor typed became an event; nothing it typed was ever executed.*

**Animation: One visit, line by line**
1. A connection arrives. Before any login, the honeypot already has the source address: the connection itself is the first signal.
2. It sends a prompt and waits. The visitor cannot tell yet whether a real service is listening.
3. The password is read and logged with the username. The decoy never checks it against anything, so no password can work.
4. Always "Login incorrect". After three tries the session ends. Real login programs also hang up after a few failures, though the number varies.
5. The close is logged too. Real honeypots also timestamp every event (Cowrie does), so session length and attempt count help separate a fast bot from a person typing.

Compare a real tool. Cowrie writes the same kind of record: its JSON events carry an `eventid` such as `cowrie.session.connect`, `cowrie.login.failed`, `cowrie.login.success`, `cowrie.command.input` ("a command line entered by the attacker") and `cowrie.session.file_download`, which stores any file the attacker fetched "named after its checksum" and records the SHA-256 hash. Every event also carries `timestamp` (UTC), `session`, `src_ip` and `sensor`.

Cowrie can also *accept* logins. Its example user database file, `userdb.example`, refuses `root` with the password `root`, `123456` or anything matching `/honeypot/i`, and accepts any other password for root. Letting some logins succeed is what turns a credential logger into a shell honeypot: you get to see the commands that follow.

**From log line to alert.** Inside a company network the honeypot's events go to your SIEM like any other log source (pipeline, schema and rule writing are covered in *Logging and detection engineering*). For an internal decoy the rule is the simplest you will ever write: *any* `session.connect` is an alert, because nobody has a reason to connect. Enrich it with the source host's owner, then page someone.

> **tip:** Change defaults before deploying any off-the-shelf honeypot. Cowrie's shipped configuration file sets `hostname = svr04`; a decoy that looks like every other default install is easy to recognise (lesson 11).

**Predict:** Our honeypot answers "Login incorrect" instantly, every time, for every username. A careful intruder connects and tries five usernames. What might give the decoy away?

*Answer:* Real login services behave less uniformly. Many add a delay after a failed password, some disconnect or lock out, and banners, timing and protocol details differ from one implementation to another. A decoy that answers identically and instantly to everything can be distinguished by behaviour, not by content. Researchers have fingerprinted whole families of honeypots this way (lesson 11). For internal detection it matters less: the intruder already fired the alert by connecting.

**Quiz:** Why does the lab bind the honeypot to 127.0.0.1 and not 0.0.0.0?
A. 127.0.0.1 is faster
B. Binding to 0.0.0.0 is not allowed in Python
C. 0.0.0.0 would expose it on every interface
D. 127.0.0.1 hides the honeypot from the operating system

*Answer:* C. 0.0.0.0 would expose it on every interface. 0.0.0.0 means all interfaces, including your Wi-Fi or office LAN. A lab honeypot should only be reachable by the test client on the same machine.

## Lesson 4: What Internet honeypots see: noise, bots and reused passwords

Put any machine on a public address and it receives traffic it never asked for, from tens of thousands of addresses a day. GreyNoise, a company that runs listening sensors, describes "tens of thousands of devices" scanning the Internet constantly: search engines and researchers measuring exposure, and criminals looking for weak logins and unpatched services. Security people call this **Internet background noise**.

For an Internet-facing honeypot, almost everything it sees is this noise. That makes it a poor *alarm* (it would fire all day) and a good *instrument*: it tells you which passwords bots try, which vulnerabilities are being scanned for this week, and which addresses are mass scanners you can de-prioritise in your own logs.

**Case: what the passwords say.** The SANS Internet Storm Center runs **DShield**, a community sensor network in which volunteers run honeypots based on Cowrie. In September 2023 handler Jesse La Grew compared the 247,799 unique passwords submitted to one DShield honeypot against two public breach lists: Have I Been Pwned's password list (a free service that collects passwords seen in public data breaches; about 866 million hashes) and RockYou (a list of about 14 million passwords from an old, widely circulated breach).

- 66.2% of the honeypot's passwords were in Have I Been Pwned's data.
- 31.57% were in RockYou.
- The most common length was 8 characters. Many very long "passwords" were not passwords at all but commands and HTTP requests sent to the wrong protocol.

The lesson for defenders: bots mostly replay passwords from earlier breaches and default lists. Rejecting known-breached passwords removes most of what they try.

**Animation: DShield honeypot passwords found in breach lists (La Grew, 2023)**
1. Two in three of the 247,799 unique passwords bots tried on one honeypot were already in the Have I Been Pwned breach corpus.
2. About a third were in the much older RockYou list, which is still a staple of guessing lists.
3. Almost none (0.01%) were in RockYou but not in Have I Been Pwned: the bigger corpus covers the older one.

You can do the same analysis on your own lab honeypot's log with **stacking** (counting how often each value occurs, then reading the top and the bottom). La Grew's pipeline was `jq` (a command-line JSON processor) piped into `sort` and `uniq`; here it is in Python on a few made-up Cowrie events.

```
import json
from collections import Counter

# Toy Cowrie-style JSON lines (made up; real files have thousands)
log = """\
{"eventid":"cowrie.login.failed","src_ip":"198.51.100.7","username":"root","password":"123456"}
{"eventid":"cowrie.login.failed","src_ip":"198.51.100.7","username":"root","password":"admin"}
{"eventid":"cowrie.login.failed","src_ip":"203.0.113.20","username":"admin","password":"admin"}
{"eventid":"cowrie.login.failed","src_ip":"203.0.113.20","username":"root","password":"123456"}
{"eventid":"cowrie.login.failed","src_ip":"192.0.2.99","username":"ubuntu","password":"ubuntu"}
{"eventid":"cowrie.login.success","src_ip":"192.0.2.99","username":"root","password":"Passw0rd"}
{"eventid":"cowrie.command.input","src_ip":"192.0.2.99","input":"uname -a"}
{"eventid":"cowrie.login.failed","src_ip":"198.51.100.7","username":"pi","password":"raspberry"}"""

events = [json.loads(line) for line in log.splitlines()]
logins = [e for e in events if e["eventid"].startswith("cowrie.login")]
print("sources:  ", len({e["src_ip"] for e in events}))
print("users:    ", Counter(e["username"] for e in logins).most_common(3))
print("passwords:", Counter(e["password"] for e in logins).most_common(3))
print("commands: ", [e["input"] for e in events
                     if e["eventid"] == "cowrie.command.input"])

breached = {"123456", "admin", "raspberry"}       # stand-in for a breach list
unique = {e["password"] for e in logins}
print(f"in breach list: {len(unique & breached)}/{len(unique)}")
```
*Stacking a toy Cowrie log: sources, top usernames and passwords, commands, and overlap with a breach list.*

```
sources:   3
users:     [('root', 4), ('admin', 1), ('ubuntu', 1)]
passwords: [('123456', 2), ('admin', 2), ('ubuntu', 1)]
commands:  ['uname -a']
in breach list: 3/5
```
*Output. The one session that got in ran `uname -a`, the classic first look at what system this is.*

**Case: Log4Shell, December 2021.** When the Log4j vulnerability (Log4Shell, a remote code execution flaw in a widely used Java logging library) was disclosed on 9 December 2021, scanning started almost at once. The US Cyber Safety Review Board's report records Cloudflare seeing 400 exploitation attempts per second five days later, and says many organisations "were unable to distinguish attackers from bona fide researchers". It points to GreyNoise's free community portal, built from its sensors, which labels known malicious and known benign scanners. That is the research honeypot's main job in a crisis: separating the background from what is aimed at you.

> **key:** Internet-facing honeypots produce intelligence, internal decoys produce alerts. Never page someone for a hit on a generic Internet honeypot; feed its data into enrichment and blocklists instead. The exception is a decoy only your attackers would know about, such as one that receives your own usernames or planted credentials.

**Quiz:** Your new Internet-facing SSH honeypot logged 20,000 login attempts overnight. What is the right conclusion?
A. You are being targeted by a skilled group and should start incident response
B. Bots only try SSH, so other services are safe
C. The honeypot is misconfigured, since nobody knows its address
D. This is normal background noise; analyse it for trends rather than treating it as an incident

*Answer:* D. This is normal background noise; analyse it for trends rather than treating it as an incident. Any public address is scanned constantly by automated tools. Volume alone says nothing about targeting; patterns, new exploits and overlap with your own logs do.

**Quiz:** Two thirds of the passwords bots tried were already in a breach corpus. Which defence does this support most directly?
A. Rejecting passwords that appear in known breach lists
B. Forcing password changes every 30 days
C. Hiding the SSH banner
D. Moving SSH to a different port

*Answer:* A. Rejecting passwords that appear in known breach lists. Bots mostly replay leaked and default passwords. Blocking breached passwords removes them; forced periodic changes and port moves do little against list-based guessing.

## Lesson 5: Honeytokens and canary tokens: data that phones home

A honeypot is a whole machine. Often you only need a tripwire inside something that already exists: a file, a password, a link. The idea has a name and a date. On 21 February 2003, in the same mailing-list thread as Spitzner's quote, Augusto Paes de Barros, a security professional, wrote: "Why use only honeypots 'hosts' or 'nets', when whe [sic] can use accounts, documents, info, etc? I was developing an idea that I call 'honeytokens'", which the post described as "information that shouldn't be flowing over the network".

Tiny example: a link in an email you leave unread in your own inbox. You never click it. If someone steals your mailbox and reads it, the click tells you.

Most canary tokens work the same way: the token is a **unique URL or hostname**, and something about the decoy makes the attacker's software contact it. Thinkst's documentation lists many forms:

- **Web bug** (HTTP token): a unique URL; any request to it, or to any path under it, alerts.
- **Word document**: alerts "whenever it is opened in Microsoft Office on Windows or macOS"; the [open-source generator](https://github.com/thinkst/canarytokens) writes the token URL into the document (its own example URL is an image), so Office fetches it.
- **PDF**: forces the reader "to do a DNS lookup on a unique address".
- **Windows folder**: a `desktop.ini` file whose icon path points to a network location named after the token, so browsing the folder triggers a DNS lookup.
- **Database and file decoys**: a MySQL dump that calls home when imported, a SQL Server table that alerts on any read or write, a kubeconfig file (credentials for Kubernetes, a container platform) for a fake cluster, even an MCP (Model Context Protocol) config file for AI coding tools.

**Animation: How an HTTP canary token turns a file open into an alert**
1. The intruder, browsing a share, finds `salaries.docx` and opens it. Nothing looks unusual to them.
2. The document contains a reference to an image at a unique URL. To render the page, Office fetches it.
3. The token server looks up the unique part of the URL, finds the memo written when the token was made, and returns a harmless image.
4. The alert carries the memo, the source address and the user agent. The memo is what makes it actionable: you know exactly which decoy was touched.

```
import secrets, threading, urllib.request, urllib.error
from http.server import BaseHTTPRequestHandler, HTTPServer

TOKENS = {}                                  # token -> memo (where you put it)
def new_token(memo):
    t = secrets.token_hex(8)                 # unguessable, unique per placement
    TOKENS[t] = memo
    return t

class Canary(BaseHTTPRequestHandler):
    def do_GET(self):
        parts = self.path.strip("/").split("/")
        memo = TOKENS.get(parts[0])
        if memo:                             # any path under the token fires
            print(f"ALERT token={parts[0][:6]}.. memo='{memo}' "
                  f"from={self.client_address[0]} ua='{self.headers['User-Agent']}'")
        self.send_response(200 if memo else 404)
        self.send_header("Content-Type", "image/gif"); self.end_headers()
        self.wfile.write(b"GIF89a")          # looks like a harmless image
    def log_message(self, *a): pass          # keep stdout to alerts only

srv = HTTPServer(("127.0.0.1", 0), Canary)   # localhost only
threading.Thread(target=srv.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{srv.server_port}"

t = new_token("salaries.docx on the HR file share, 2026-11-20")
for path in [f"/{t}/spacer.gif", f"/{t}/passwords.zip", "/not-a-token/x"]:
    req = urllib.request.Request(base + path, headers={"User-Agent": "demo/1.0"})
    try:
        print(path[:12] + "...", urllib.request.urlopen(req).status)
    except urllib.error.HTTPError as e:
        print(path[:12] + "...", e.code)
srv.shutdown()
```
*A minimal HTTP canary server on 127.0.0.1: unique tokens, a memo per placement, any path under a token fires.*

```
ALERT token=1903ca.. memo='salaries.docx on the HR file share, 2026-11-20' from=127.0.0.1 ua='demo/1.0'
/1903cabf154... 200
ALERT token=1903ca.. memo='salaries.docx on the HR file share, 2026-11-20' from=127.0.0.1 ua='demo/1.0'
/1903cabf154... 200
/not-a-token... 404
```
*Real output (the token is random, so its value differs on every run). The request to a non-token path is answered 404 and raises nothing.*

Three design details from that code are the same in real services. **Unguessable tokens**: if tokens were sequential, an attacker could probe neighbours. **Any path fires**: Thinkst's guide notes that `.../spacer.gif`, `.../admin.asp` and `.../anything-really` under one token all trigger, so the token can be dressed up as any file. **The memo**: the guide warns that "nothing sucks more than having a Canarytoken fire an alert that reads 'test' - and not knowing where you placed it." Write where it is, when you placed it and who to call. And test each token in the software your staff really use: Thinkst notes the PDF token fires only in "reasonably compliant PDF readers".

> **warn:** A hosted token service sees your alerts: the alert, including the triggering address, goes to whoever runs the token server. For sensitive placements, run your own. Thinkst publishes the Canarytokens server as open source and recommends its Docker image for self-hosting.

**Quiz:** A Word canary token sits on a file share. Which of these would NOT trigger it?
A. An intruder opening the file in Microsoft Word on Windows
B. A colleague opening it in Word on macOS
C. An intruder copying the file to their own machine and opening it there in Word while online
D. An intruder listing the share's file names without opening anything

*Answer:* D. An intruder listing the share's file names without opening anything. The Word token fires when Office opens the document and fetches its remote resource, which a copied file opened in Office while online still does, unless Protected View or offline viewing blocks the fetch. Listing names does not open the file. (A desktop.ini folder token is the type that fires on browsing.)

## Lesson 6: DNS canaries: tripwires that escape locked-down networks

Many servers cannot reach the Internet at all: a firewall blocks every outbound web connection. Yet almost all of them can still resolve names, because they ask an internal DNS resolver, which forwards questions outward. (Resolution end to end is covered in *How networks work, seen by an attacker and a defender*.) A **DNS canary** exploits that path: the token is a hostname inside a zone whose authoritative name server *you* run, so the lookup itself arrives at your server.

Thinkst's PDF token documentation puts the trade-off in one line: DNS tokens are "great to get a beacon out from a heavily filtered network, but lack the granularity of some other Canarytokens."

**Animation: A DNS canary: the question reaches you, the asker does not**
1. Malware or an intruder on a server with no web access opens a decoy that names `k3v9q2.canary.example.net`. The server asks its internal resolver.
2. The internal resolver does not know the name, so it forwards the question; the outbound DNS path is open even though web traffic is blocked.
3. The query is delegated to the authoritative server for `canary.example.net`, which you run. It recognises the token label and fires.
4. But the packet that reaches you comes from a resolver, not from FIN-DB2. The alert proves the token was used; your own resolver logs say which host asked.

That last scene is the fidelity limit. Thinkst's SQL Server token, which uses DNS underneath, warns: "the Source IP will be that of a DNS server, not the DB server." Two consequences:

1. **Keep resolver query logs.** The canary says *what* was touched; the internal resolver's log, joined on the token hostname and time, says *which host* asked.
2. **Caching hides repeats.** Resolvers keep an answer for its time to live (TTL). A second lookup soon after the first may be answered from cache and never reach you, so the first alert is the one that counts.

A DNS token can also carry a little data. Thinkst documents the scheme: Base32-encode the data (Base32 uses only letters and the digits 2 to 7, which are safe in hostnames), drop the `=` padding, split it into labels of at most 63 characters (the DNS limit per label), then add a marker label `G` plus two random digits, then the token hostname. The whole name must stay under 253 bytes, so about 125 bytes fit.

```
import base64, re

ZONE = "canary.example.net"           # a zone whose name server you run
TOKENS = {"k3v9q2": "PDF in finance share, 2026-11-20"}

def encode(data: bytes, token: str) -> str:
    """Thinkst's documented scheme: base32, no '=', a dot every 63
    chars, then a G<2 digits> marker, then the token hostname."""
    b32 = base64.b32encode(data).decode().rstrip("=")
    labels = re.findall(".{1,63}", b32)
    return ".".join(labels + ["G42", token])

def on_query(qname: str, resolver_ip: str):
    """Runs on the authoritative name server for ZONE."""
    labels = qname.lower().rstrip(".").split(".")
    tok = labels[-len(ZONE.split(".")) - 1]
    if tok not in TOKENS:
        return
    extra = ""
    if len(labels) > 4 and labels[-5].startswith("g"):  # data present
        b32 = "".join(labels[:-5]).upper()
        b32 += "=" * (-len(b32) % 8)
        extra = base64.b32decode(b32).decode()
    print(f"ALERT {TOKENS[tok]!r} via resolver {resolver_ip}"
          + (f" data={extra!r}" if extra else ""))

on_query(f"k3v9q2.{ZONE}", "10.0.0.53")
on_query(encode(b"host=FIN-LT-07", f"k3v9q2.{ZONE}"), "10.0.0.53")
on_query(f"www.{ZONE}", "10.0.0.53")             # not a token: silent
print(encode(b"host=FIN-LT-07", f"k3v9q2.{ZONE}"))
```
*The authoritative side of a DNS canary, simulated in-process (no network), using Thinkst's documented encoding. `example.net` is a name reserved for documentation.*

```
ALERT 'PDF in finance share, 2026-11-20' via resolver 10.0.0.53
ALERT 'PDF in finance share, 2026-11-20' via resolver 10.0.0.53 data='host=FIN-LT-07'
NBXXG5B5IZEU4LKMKQWTANY.G42.k3v9q2.canary.example.net
```
*Output. The second lookup carried the host name; the last line shows what that encoded query looks like on the wire.*

**Defender view.** The same mechanism is a classic exfiltration channel: malware can smuggle data out in DNS labels exactly like this (*Network attacks and defences* covers DNS tunnelling as a signal). Long, random-looking labels under one domain are worth alerting on in your own resolver logs, whoever is doing it.

> **key:** A DNS canary trades detail for reach: it fires from almost anywhere, but tells you only that the token was resolved and which resolver asked. Pair it with internal resolver logs to find the host.

**Quiz:** A DNS canary alert shows source address 8.8.8.8 (a public resolver). What does that tell you?
A. The attacker is at Google
B. The token's hostname was resolved through that public resolver; the host that asked is elsewhere, and your resolver or egress logs must identify it
C. The alert is a false positive because public resolvers never forward
D. The attacker used DNS over HTTPS, which cannot be detected

*Answer:* B. The token's hostname was resolved through that public resolver; the host that asked is elsewhere, and your resolver or egress logs must identify it. Authoritative servers see the last resolver in the chain, not the client. Use your own DNS logs (or firewall logs if the host went straight to 8.8.8.8) to find the asker.

**Quiz:** Why might a second lookup of the same token, ten seconds after the first, produce no alert?
A. The resolver answered from its cache, so the question never reached your name server
B. DNS canaries only work once
C. The token expired
D. DNS is unreliable and drops half of all queries

*Answer:* A. The resolver answered from its cache, so the question never reached your name server. Resolvers cache answers for the record's TTL. Low TTLs help, but the first lookup is the reliable signal.

## Lesson 7: Decoy cloud keys: the AWS key canary and the Grafana catch

Credentials are what intruders want most, and they look for them in files: MITRE ATT&CK lists this as [T1552.001](https://attack.mitre.org/techniques/T1552/001/), *Unsecured Credentials: Credentials In Files*. A cloud access key in a config file, a CI secret (a value stored for the continuous integration pipeline that builds and tests code) or a laptop's `~/.aws/credentials` is irresistible: Thinkst calls AWS keys "about the juiciest bait you can dangle in front of adversaries", because an attacker who finds one has to try it to know what it opens.

An AWS key has two halves: an **access key ID** (public part, starting `AKIA` for a long-term user key) and a **secret access key**. Every API call is signed with the pair, and AWS's audit log, **CloudTrail**, records which key made the call. Keys belong to users in **IAM** (Identity and Access Management, AWS's service for users and permissions); **STS** (Security Token Service) answers identity questions about a key.

How Thinkst built its AWS key token, from its 2017 write-up:

1. When you ask for a token, a serverless function (AWS Lambda) "creates a new user with no privileges" in Thinkst's own AWS account and returns that user's key pair.
2. CloudTrail logs every logged API call by that user. A **subscription filter** in CloudWatch Logs, `{$.userIdentity.type = IAMUser}`, sends matching records to a second Lambda.
3. That Lambda trips the token, and you get an alert with the API called, the source address and the user agent.

The key can do nothing, and it is not in your account. Alerts are not instant: the documentation warns of "a delay of between 2 and 30 minutes" while records pass through AWS's logging.

**Animation: Anatomy of a decoy AWS key alert**
1. The intruder copies secrets from a CI system, including the decoy key you placed there.
2. To learn what the key opens, their tool signs an API call with it. The call fails or returns almost nothing: the user has no permissions.
3. AWS records the call in CloudTrail, including which access key signed it, from which address, with which user agent.
4. A filter on the log stream matches the decoy user and hands the record to code that raises the alert. The delay is AWS's log delivery.

Two refinements matter. First, the call attackers make first is usually **sts:GetCallerIdentity** ("who am I?"). AWS documents that "no permissions are required to perform this operation", so it works even on a powerless key, and it is logged. Second, Thinkst found that a few AWS endpoints do *not* log to CloudTrail, a blind spot a careful attacker could use to test keys quietly. Its "safety net" (2022) also reads the [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html), a CSV that records each key's last use and service. The report can be generated only once every four hours and has no IP address, but it means every use is eventually seen.

In your own AWS organisation you can build the same thing: one decoy IAM user with no policies per placement, and a detection on its key in CloudTrail. In Sigma, the rule format from the prerequisite course, it is one selection:

```
title: Use of a Decoy AWS Access Key
id: 5d0c7a3e-2f4b-4e61-9a8d-1b7e3c9f0a42
status: test
description: Any API call made with a decoy key. The keys belong to an
  IAM user with no permissions that no workload uses.
references:
  - https://blog.thinkst.com/2017/09/canarytokens-new-member-aws-api-key.html
author: DevDump course example
date: 2026-11-23
tags:
  - attack.credential-access
  - attack.t1552.001
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    userIdentity.accessKeyId:
      - AKIAIOSFODNN7EXAMPLE   # ci: org secret AWS_DEPLOY_KEY
      - AKIAI44QH8DHBEXAMPLE   # laptop image ~/.aws/credentials
  condition: selection
falsepositives:
  - A scheduled test of the decoy by your own team (log each test)
level: critical
```
*A Sigma rule for decoy key use; it parses and converts with pySigma. Both key IDs are AWS's documentation examples.*

```
# Decoy keys you created yourself: an IAM user with no permissions,
# one key per placement, so the key tells you where it leaked from.
DECOYS = {
    "AKIAIOSFODNN7EXAMPLE": "ci: org secret AWS_DEPLOY_KEY (GitHub)",
    "AKIAI44QH8DHBEXAMPLE": "laptop image: ~/.aws/credentials",
}

# Simplified CloudTrail records (real ones carry many more fields)
records = [
  {"eventSource": "s3.amazonaws.com", "eventName": "ListBuckets",
   "userIdentity": {"type": "IAMUser", "accessKeyId": "AKIA2REALKEYEXAMPLE"},
   "sourceIPAddress": "10.20.0.15", "userAgent": "aws-cli/2.x"},
  {"eventSource": "sts.amazonaws.com", "eventName": "GetCallerIdentity",
   "userIdentity": {"type": "IAMUser", "accessKeyId": "AKIAIOSFODNN7EXAMPLE"},
   "sourceIPAddress": "203.0.113.66", "userAgent": "TruffleHog"},
  {"eventSource": "s3.amazonaws.com", "eventName": "ListBuckets",
   "userIdentity": {"type": "IAMUser", "accessKeyId": "AKIAIOSFODNN7EXAMPLE"},
   "sourceIPAddress": "203.0.113.66", "userAgent": "aws-cli/2.x",
   "errorCode": "AccessDenied"},
]

for r in records:
    key = r["userIdentity"].get("accessKeyId")
    if key in DECOYS:
        print(f"ALERT decoy key from {DECOYS[key]!r}: "
              f"{r['eventName']} from {r['sourceIPAddress']} "
              f"({r['userAgent']}) {r.get('errorCode', 'ok')}")

# Output:
# ALERT decoy key from 'ci: org secret AWS_DEPLOY_KEY (GitHub)': GetCallerIdentity from 203.0.113.66 (TruffleHog) ok
# ALERT decoy key from 'ci: org secret AWS_DEPLOY_KEY (GitHub)': ListBuckets from 203.0.113.66 (aws-cli/2.x) AccessDenied
```
*The same logic in Python over simplified CloudTrail records, with its real output. One key per placement makes the alert say where the leak happened.*

**Case: Grafana Labs, April 2025.** On 26 April a vulnerable GitHub Actions workflow gave an unauthorised user a limited number of tokens, which led to access to secrets in five public repositories. Grafana had put AWS key canary tokens in organisation and repository GitHub secrets. Its August 2025 write-up says the attacker ran **TruffleHog**, an open-source secret scanner, on the stolen secrets to check which were live; its `sts:GetCallerIdentity` call on a canary key fired the alert. Grafana called the canaries "the primary signal that told us an attacker was inside".

The post also warns that free canarytokens.org keys "are automatically detected by TruffleHog without calling the AWS API". [TruffleHog's source](https://github.com/trufflesecurity/trufflehog) lists the AWS account numbers behind public canary services, and AWS's [GetAccessKeyInfo](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetAccessKeyInfo.html) operation returns the account that owns any access key ID. A decoy key that lives in a well-known canary account can be recognised without ever being used.

> **warn:** Decoy keys must have no permissions and must never be real keys you "retired". For high-value placements, create them in an account you control whose number is not on public lists. Do not publish decoy keys in public repositories: AWS may react to publicly exposed keys by attaching an `AWSCompromisedKeyQuarantine` managed policy (the version number changes; V4 is current) and opening a support case.

**Quiz:** Why does a decoy key with no permissions still produce a useful alert?
A. AWS emails the account owner whenever a powerless key is used
B. The secret key contains a tracking pixel
C. Keys without permissions are rejected before reaching AWS, which triggers an alarm
D. The attacker's very first test call, such as GetCallerIdentity, needs no permissions and is recorded in CloudTrail

*Answer:* D. The attacker's very first test call, such as GetCallerIdentity, needs no permissions and is recorded in CloudTrail. The attacker must use the key to learn what it opens. GetCallerIdentity works for any valid key and is logged, so the attempt itself is the signal.

**Quiz:** Free canarytokens.org keys can be spotted by TruffleHog without being used; Grafana's keys were not, which is why the attacker's check fired them. What is the defender's fix?
A. Stop using canary keys
B. Give the decoy key real permissions so it looks genuine
C. Use decoy keys from an account that is not publicly known to belong to a canary service
D. Put the keys in a public repository so more attackers find them

*Answer:* C. Use decoy keys from an account that is not publicly known to belong to a canary service. TruffleHog recognises keys owned by known canary-service accounts. Keys from your own, unlisted account must be used to be judged, which is what fires the alert. Real permissions would make the decoy dangerous.

## Lesson 8: Honey records and honeywords: decoys inside your data

Some thefts never touch a decoy file or key: the attacker dumps a database and leaves. You can still plant a tripwire *inside the data*. A **honey record** is a fake row that nobody legitimate will ever read in full, send mail to, or charge.

Tiny example: a fake customer, "Cora Lindqvist", with an email address only you receive mail for. Thinkst's documentation suggests exactly this for its unique email token: "place the token in a database with a USERS table, drop a fake record in there with this email address. If it gets triggered you know someone has accessed your data." Its credit card token is the same idea for payment data: "If you ever get an alert from it, you know that the datastore has been compromised."

```
import sqlite3, json

db = sqlite3.connect(":memory:")
db.execute("create table customers(id integer primary key, name, email, card)")
db.executemany("insert into customers(name, email, card) values (?,?,?)", [
    ("Ana Ruiz",    "ana@example.com",         "4111********1111"),
    ("Ben Okafor",  "ben@example.org",         "5555********4444"),
    # honey record: a person who does not exist, with an address
    # that only you receive mail for and nothing should ever email
    ("Cora Lindqvist", "c.lindqvist.7f3a@trap.example.net", "4000********0002"),
])
HONEY = ["c.lindqvist.7f3a@trap.example.net", "Cora Lindqvist"]

def egress_check(payload: str, dest: str):
    """Data-loss check on outbound transfers: honey value leaving = alarm."""
    hits = [h for h in HONEY if h in payload]
    if hits:
        print(f"ALERT honey record leaving to {dest}: {hits[0]}")

def inbound_mail(to: str, sender_ip: str):
    """Mail server for trap.example.net: any message here is an alarm."""
    if to in HONEY:
        print(f"ALERT mail to honey address from {sender_ip}: table was copied")

# Normal app query: reads one customer by id, honey row untouched
row = db.execute("select * from customers where id = 1").fetchone()
egress_check(json.dumps(row), "crm-sync")

# Attacker dumps the whole table and sends it out
dump = json.dumps(db.execute("select * from customers").fetchall())
egress_check(dump, "203.0.113.66")
# ...weeks later, the stolen list is used for spam or phishing
inbound_mail("c.lindqvist.7f3a@trap.example.net", "198.51.100.23")
```
*A honey row in SQLite and two places it can fire: an outbound data check, and mail arriving at the trap address weeks later.*

```
ALERT honey record leaving to 203.0.113.66: c.lindqvist.7f3a@trap.example.net
ALERT mail to honey address from 198.51.100.23: table was copied
```
*Output. The normal one-row query raised nothing; the full dump and the later spam both did.*

Honey records detect *late* but detect what nothing else can: a copy of your data being used somewhere you will never see. They also help scope a breach. Place a different honey record in each copy of the data (production, analytics, the backup set, the vendor extract) and the one that fires tells you which copy leaked. Keep them believable (realistic names, plausible dates) and exclude them from billing, mailings and reports so your own systems never touch them.

**Honeywords** apply the idea to password hashes. Ari Juels (RSA Laboratories) and Ronald Rivest (MIT) proposed them at ACM CCS 2013. The server stores, for each user, $k$ hashes, called **sweetwords**: the real password and $k-1$ decoys, the honeywords. A thief who cracks the hash file gets $k$ plausible passwords and cannot tell which is real. A separate hardened server, the **honeychecker**, stores only the index of the real one. The paper recommends $k = 20$ and notes that if honeywords are generated well, an attacker's chance of picking the real one is no better than $1/k$. Logging in with a honeyword proves the hash file was stolen and cracked.

**Animation: Honeywords: one real password hidden among decoys**
1. The login server keeps five hashes for user ana, in shuffled order. It does not know which is the real password.
2. A thief steals the file and cracks all five. Each looks like a password ana might choose.
3. The thief must guess. With k = 5 and well-made honeywords the chance of picking the real one is 1 in 5; with the paper's k = 20 it is 1 in 20.
4. The login matches stored hash 1. The honeychecker, asked "is index 1 the real one for ana?", says no: alarm. Only it knows the real index (here 3).

```
import hashlib, hmac, secrets

def H(pw, salt):
    return hashlib.pbkdf2_hmac("sha256", pw.encode(), salt, 600_000)  # OWASP minimum

# --- login server: stores k hashes per user, not which one is real ----
salt = secrets.token_bytes(16)
sweetwords = ["blue42horse", "green17horse", "blue42house",
              "red42horse", "blue24horse"]        # k = 5 (paper suggests 20)
real_index = 0                                    # chosen at random in practice
shuffled = sweetwords[:]                          # stored in shuffled order
secrets.SystemRandom().shuffle(shuffled)
USERS = {"ana": (salt, [H(w, salt) for w in shuffled])}

# --- honeychecker: separate hardened box, stores ONLY the index -------
_CHECKER = {"ana": shuffled.index(sweetwords[real_index])}
def honeychecker(user, i):                        # a tiny network API
    return _CHECKER[user] == i

def login(user, pw):
    salt, hashes = USERS[user]
    h = H(pw, salt)
    for i, stored in enumerate(hashes):
        if hmac.compare_digest(h, stored):
            if honeychecker(user, i):
                return "ok"
            return "ALARM: honeyword used, hash file is probably stolen"
    return "wrong password"

print(login("ana", "blue42horse"))
print(login("ana", "red42horse"))
print(login("ana", "hunter2"))
```
*A toy honeyword login with PBKDF2 (Password-Based Key Derivation Function 2) hashing, salted and slow as stored passwords should be, and a separate honeychecker.*

```
ok
ALARM: honeyword used, hash file is probably stolen
wrong password
```
*Output: the real password works, a honeyword raises the alarm, and a random wrong password is just wrong.*

> **warn:** Our toy honeywords are small edits of the real password, which a smart attacker can often see through. The paper spends much of its length on generating decoys that are as likely as real user choices ("flatness"). Weak generation lets an attacker pick the real password far more often than 1 in $k$.

**Quiz:** Why must the honeychecker be a separate system from the login server?
A. So that stealing the login server's hash file does not also reveal which sweetword is real
B. Because PBKDF2 needs its own server
C. To make logins faster
D. Because honeywords are stored in plaintext

*Answer:* A. So that stealing the login server's hash file does not also reveal which sweetword is real. If the index lived next to the hashes, the thief would steal both and know the real password. Juels and Rivest suggest running the two in separate administrative domains.

**Quiz:** You put a different honey record in each of four copies of a customer table. A trap address from the analytics copy starts receiving spam. What do you learn?
A. Nothing, honey records only show that some breach happened
B. That the analytics copy (or something it was exported to) leaked
C. That the production database is compromised
D. That the spam filter has failed

*Answer:* B. That the analytics copy (or something it was exported to) leaked. Unique records per copy turn a late alert into a scoping clue: the leak path runs through the copy that held that record.

## Lesson 9: Deception in Active Directory: honey accounts and honey SPNs

Once inside a Windows domain, intruders map it. Any signed-in user can query Active Directory (AD) over LDAP (Lightweight Directory Access Protocol) for accounts, groups and services; MITRE ATT&CK calls this T1087.002, *Account Discovery: Domain Account*. Domains and Kerberos were introduced in *Windows for security*, lesson "First look at domains and Active Directory". That mapping step is a perfect place for decoys, because the intruder reads the directory wholesale while normal users and programs only ever touch what they use.

Tiny example: an account named `adm-legacy` that has not been used in years, is in no real group and has a long random password. Nobody should sign in as it. Any sign-in attempt, from anywhere, is an alert: on a domain controller a wrong password for it writes event 4771 (Kerberos pre-authentication failed), an NTLM attempt writes 4776.

**Honey SPNs and Kerberoasting.** A **service principal name** (SPN) is the name under which a service account is registered in Kerberos, such as `MSSQLSvc/sql01.corp.example.com:1433` (a principal is any identity Kerberos issues tickets for). Any domain user may request a **service ticket** for any SPN, and part of it is encrypted with a key derived from the service account's password. **Kerberoasting** (ATT&CK T1558.003) is requesting those tickets and cracking them offline, which works when service account passwords are weak. The full attack is in *Active Directory and Kerberos attacks*.

Sean Metcalf, an AD security researcher, described the decoy in 2017: create an account with a fake SPN that "isn't linked to any real application", so "there is no reason for anyone to every [sic] request a Kerberos TGS service ticket for this". Each request writes event [4769](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769) on the domain controller, naming the requesting account and its address.

```
# Run by a domain admin, in a lab or with change approval.
# 1. A decoy account: unused, attractive name, long random password.
New-ADUser -Name "svc-sqlbackup" -SamAccountName "svc-sqlbackup" `
  -Description "SQL backup service (legacy)" `
  -AccountPassword (Read-Host -AsSecureString "Long random password") `
  -Enabled $true

# 2. A unique SPN that no real server or client uses.
Set-ADUser "svc-sqlbackup" `
  -ServicePrincipalNames @{Add="MSSQLSvc/sqlbak02.corp.example.com:1433"}

# 3. Look privileged (adminCount=1 marks accounts that were in
#    protected admin groups). It grants no rights by itself.
Set-ADUser "svc-sqlbackup" -Replace @{adminCount=1}

# 4. On domain controllers, enable "Audit Kerberos Service Ticket
#    Operations" so every service ticket request writes event 4769.
```
*Creating a decoy service account with PowerShell's ActiveDirectory module (Set-ADUser's -ServicePrincipalNames takes @{Add=...}). Shown for a lab domain.*

**Animation: A honey SPN turns a noisy event into a one-line rule**
1. The intruder asks the directory for every account with an SPN and an admin-looking flag. The decoy svc-sqlbackup is in the answer, looking old and privileged.
2. They ask the DC's ticket-granting service (TGS) for a ticket to every SPN, the decoy's too, hoping to crack weak passwords offline. RC4 tickets crack faster than AES ones; since the April 2026 updates, DCs default to AES unless RC4 is explicitly allowed.
3. The domain controller (DC) writes event 4769 for each request. Real services generate millions of these, which is why plain Kerberoasting detection is hard.
4. But no real client ever asks for this SPN, so the rule is simply ServiceName equals the decoy. One event, one alert, with the requesting account and address.

```
# Decoy service account svc-sqlbackup: real AD user, fake SPN
# MSSQLSvc/sqlbak02.corp.example.com:1433 that no server or client uses.
DECOY_SERVICES = {"svc-sqlbackup"}
DECOY_USERS = {"svc-sqlbackup", "adm-legacy"}      # also honey logons

# Simplified DC Security events. 4769 = service ticket requested;
# 4768 = TGT requested; 4771 = Kerberos pre-auth failed (a wrong
# password, the usual case for a decoy). Also watch 4776 (NTLM).
events = [
  {"EventID": 4769, "TargetUserName": "dana@CORP.EXAMPLE.COM",
   "ServiceName": "svc-crm", "TicketEncryptionType": "0x12",
   "IpAddress": "::ffff:10.1.4.22"},
  {"EventID": 4769, "TargetUserName": "joe@CORP.EXAMPLE.COM",
   "ServiceName": "svc-sqlbackup", "TicketEncryptionType": "0x17",
   "IpAddress": "::ffff:10.1.9.140"},
  {"EventID": 4771, "TargetUserName": "adm-legacy",
   "IpAddress": "::ffff:10.1.9.140"},
]

for e in events:
    ip = e["IpAddress"].removeprefix("::ffff:")
    if e["EventID"] == 4769 and e["ServiceName"] in DECOY_SERVICES:
        rc4 = " (RC4)" if e["TicketEncryptionType"] == "0x17" else ""
        print(f"ALERT {e['TargetUserName']} asked for a ticket to decoy "
              f"{e['ServiceName']} from {ip}{rc4}")
    elif e["EventID"] in (4768, 4771) and e["TargetUserName"] in DECOY_USERS:
        print(f"ALERT logon attempt ({e['EventID']}) as decoy "
              f"{e['TargetUserName']} from {ip}")

# Output:
# ALERT joe@CORP.EXAMPLE.COM asked for a ticket to decoy svc-sqlbackup from 10.1.9.140 (RC4)
# ALERT logon attempt (4771) as decoy adm-legacy from 10.1.9.140
```
*Matching simplified domain controller events against decoys (field names as in the 4769 XML: TargetUserName, ServiceName, TicketEncryptionType 0x17 = RC4, IpAddress). A decoy account with a long random password mostly produces 4771 (pre-authentication failed), not 4768.*

**Built-in support.** Microsoft Defender for Identity, Microsoft's sensor for domain controllers, lets you tag users and devices as **honeytokens**. Microsoft's guidance: honeytoken accounts "should be left unused while having an attractive name to lure attackers (for example, SQL-Admin)". Tagged accounts raise dedicated alerts: *Honeytoken authentication activity*, *Honeytoken was queried via LDAP*, *Honeytoken user attributes modified* and *Honeytoken group membership changed*.

Metcalf's post also suggests giving the decoy an easy password to watch logons. A safer choice is a long random password: the ticket request alone already proves Kerberoasting, and a crackable decoy only helps the intruder if it is ever misconfigured with real rights.

> **warn:** Your own tools will touch decoys: vulnerability scanners, identity-governance jobs that read every account, auditors' scripts, and secret scanners that verify the keys they find (TruffleHog's check calls sts:GetCallerIdentity, which fires a decoy AWS key). List them before go-live and route their hits to a review queue, not to silence. A decoy that a weekly script trips is a decoy everyone learns to ignore.

**Quiz:** Why is "any 4769 event where ServiceName is the decoy" a far better rule than "many 4769 events with RC4"?
A. RC4 tickets are never requested legitimately
B. Event 4769 is only logged for decoys
C. No legitimate client ever requests the fake SPN, so the decoy rule has almost no benign matches, while RC4 requests have legitimate sources such as old systems
D. The decoy rule also blocks the request

*Answer:* C. No legitimate client ever requests the fake SPN, so the decoy rule has almost no benign matches, while RC4 requests have legitimate sources such as old systems. Metcalf notes some systems and trusts still use RC4, so the volume rule needs tuning. The decoy turns "potential" into "definite" because only an enumerating intruder asks for it. It detects; it does not block.

**Quiz:** Which property should a honey account NOT have?
A. An attractive name such as SQL-Admin
B. A long random password
C. No legitimate use
D. Membership in a real privileged group so it looks authentic

*Answer:* D. Membership in a real privileged group so it looks authentic. Real privileges turn the decoy into a real target. Make it look privileged (names, adminCount, fake groups) without granting anything.

## Lesson 10: Placement and the deception story: where decoys earn their keep

A decoy nobody finds is a cost with no benefit. The rule for placement is **put decoys on the path an intruder already walks.** That path is well documented. After getting in, intruders look for credentials in files (ATT&CK T1552.001), list domain accounts (T1087.002) and scan for services (T1046, *Network Service Discovery*). Each of those steps is a place to meet them.

Tiny example. A file server holds `\\fs01\it\scripts`. You add `backup-db.ps1` with a decoy database password, and a decoy database server that the password "works" for. The script is a **breadcrumb**: it leads anyone who reads it to the decoy, and the decoy alerts on the connection.

MITRE's **Engage** framework, for planning cyber deception and adversary engagement, gives the vocabulary. Its three engagement goals are **Expose** ("reveal the presence of ongoing adversary operations"), **Affect** ("negatively impact the adversaries operations") and **Elicit** ("learn about adversaries tactics, techniques, and procedures"). Most organisations start with Expose. Engage activities worth knowing:

- **Lures**: decoys, breadcrumbs and bait.
- **Pocket litter**: "data used to support the engagement narrative", such as realistic documents and history on a decoy.
- **Storyboarding**: "plan and create the deception story", so names, dates and contents agree with each other.
- **Isolation** and **Gating criteria**: containing the engagement, and deciding in advance what makes you stop (lesson 12).

How many decoys are enough? A simple model helps: an intruder touches $n$ hosts picked at random from $N$ real hosts plus $m$ decoys. The chance they touch no decoy is the chance that all $n$ picks are real hosts. The code computes the result below for a 50-host network, the size used in the Tularosa study of lesson 13.

$$
P(\text{at least one decoy}) = 1 - \frac{\binom{N}{n}}{\binom{N+m}{n}}
$$
*The binomial coefficient counts the ways to choose n hosts: from the real ones only (top) and from all hosts (bottom).*

```
from math import comb

def p_hit(real, decoys, touched):
    """Chance an intruder who touches `touched` hosts picked at random
    (no repeats) touches at least one decoy."""
    total = real + decoys
    return 1 - comb(real, touched) / comb(total, touched)

for decoys in (1, 5, 10, 50):
    row = [f"{p_hit(50, decoys, n):.1%}" for n in (3, 5, 10)]
    print(f"50 real + {decoys:2d} decoys, touch 3/5/10 hosts:", " ".join(row))
```
*Chance that an intruder touching hosts at random hits at least one decoy.*

```
50 real +  1 decoys, touch 3/5/10 hosts: 5.9% 9.8% 19.6%
50 real +  5 decoys, touch 3/5/10 hosts: 25.3% 39.1% 64.9%
50 real + 10 decoys, touch 3/5/10 hosts: 42.7% 61.2% 86.4%
50 real + 50 decoys, touch 3/5/10 hosts: 87.9% 97.2% 99.9%
```
*Output. One decoy among 50 hosts is rarely picked by chance; one per five real hosts catches most intruders who look at ten machines.*

**Animation: Chance of touching a decoy as an intruder explores**
1. With 5 decoys, an intruder touching 5 hosts has a 39% chance of hitting one, by the exact count in the code.
2. With 1 decoy the curve barely rises: about 20% after 10 hosts. A single decoy that must be chosen is easy to miss.
3. With 10 decoys, ten hosts touched gives about 86%. The curve allows repeat picks, so it sits slightly below these exact values.
4. With as many decoys as real hosts, as in the Tularosa study, almost any exploration hits one. Real intruders are not random, which is why placement beats count.

The model assumes intruders pick the hosts they work on at random. A network sweep is different: it touches every address, so even one decoy that logs any connection catches the sweep itself, and the model matters for decoys that must be chosen, like files, accounts and keys. And intruders do not pick at random: they follow names, admin hints and breadcrumbs. That cuts both ways. A decoy called `test123` in an empty subnet will be skipped; a decoy whose name matches your naming scheme (`fin-sql-03` next to `fin-sql-01` and `-02`) and that a breadcrumb points to will be visited first. Thinkst's 2025 [AWS infrastructure token](https://blog.thinkst.com/2025/09/introducing-the-aws-infrastructure-canarytoken.html) takes this approach: it reads only the *names* of your existing S3 (Simple Storage Service) buckets, queues, secrets and tables, and proposes decoys with similar names.

Good placements, matched to the steps above:

- **Credential stores**: decoy keys in CI secrets, `.aws/credentials` on admin laptops, a fake password in a script on a share.
- **Directory**: a honey account and a honey SPN (lesson 9).
- **Network**: a few low-interaction decoys in each server subnet, answering the ports real servers there use.
- **Data**: honey records in each copy of sensitive tables (lesson 8).

> **key:** Count matters less than plausibility and position. A few decoys that fit your naming scheme and sit where credentials and maps lead will outperform many generic ones.

**Quiz:** You have budget for ten decoys. Which deployment is likely to detect more intruders?
A. Ten identical decoys named honeypot01 to honeypot10 in an unused subnet
B. Decoys named like real servers in the busiest server subnets, with breadcrumbs (saved connections, script credentials) on admin hosts pointing to them
C. Ten decoys on the Internet edge
D. One decoy with ten times the logging

*Answer:* B. Decoys named like real servers in the busiest server subnets, with breadcrumbs (saved connections, script credentials) on admin hosts pointing to them. Intruders follow names and pointers. Decoys that fit the environment and are linked from places intruders search sit on the attack path; isolated, obviously named decoys do not.

## Lesson 11: Alert fidelity: false triggers, fingerprinting and upkeep

A decoy's value is that alerts are rare and meaningful. Two things erode that: **benign triggers** (something legitimate touches the decoy) and **fingerprinting** (the intruder recognises the decoy and steps around it).

Tiny example of the first: you email yourself a canary link as bait. Within seconds of delivery it fires, from an address you do not recognise. Not an intruder: your mail security service fetched the link to check it. Microsoft's documentation for Defender for Office 365 Safe Links describes URL scanning of inbound email "during mail flow" and a recommended setting under which "Messages that contain URLs are held until scanning is finished."

**Animation: Which benign activity can trip which decoy (by mechanism)**
1. 1 means the mechanism allows a benign trigger. Simplified: based on how each token fires, not on measured rates. Mail scanners fetch links and may resolve names they contain.
2. Files are opened or parsed by antivirus and search indexers; whether that fetches the remote resource depends on the product, so test each placement.
3. Your own vulnerability scanners and identity-governance jobs touch decoy servers and accounts. These are the most common avoidable false alerts.
4. Every decoy can be touched by a curious colleague. That is still worth knowing, which is one reason not to silence it.

The answer is **enrichment, not suppression**. In *Logging and detection engineering* you met allowlists and why a broad one blinds you. With decoys, never drop an alert because of where it came from; label it, and keep the next hit loud. A mail scanner fetching a link once on delivery is expected; the same link fetched again a week later from somewhere else is not.

```
from ipaddress import ip_address, ip_network

# Context you maintain (made-up example ranges)
MAIL_SCANNER = ip_network("192.0.2.0/24")      # your mail filter's link checker
INTERNAL     = ip_network("10.0.0.0/8")
TEST_WINDOW  = {("decoy-hr-docx", "2026-11-20")}   # scheduled self-tests

alerts = [
  {"token": "decoy-hr-docx",   "day": "2026-11-20", "src": "10.3.3.3",
   "how": "doc opened"},
  {"token": "decoy-mail-link", "day": "2026-11-21", "src": "192.0.2.14",
   "how": "url fetched"},
  {"token": "decoy-mail-link", "day": "2026-11-21", "src": "198.51.100.9",
   "how": "url fetched"},
  {"token": "decoy-aws-ci",    "day": "2026-11-22", "src": "203.0.113.66",
   "how": "api call"},
]

for a in alerts:
    src = ip_address(a["src"])
    if (a["token"], a["day"]) in TEST_WINDOW:
        label = "expected: scheduled self-test (confirm the test ran)"
    elif src in MAIL_SCANNER:
        label = "likely benign: mail link scanner, but check for a 2nd hit"
    elif src in INTERNAL:
        label = "INVESTIGATE: insider or compromised internal host"
    else:
        label = "INVESTIGATE NOW: used from outside"
    print(f"{a['token']:16} {a['src']:13} {label}")
```
*Triage that labels decoy alerts with context instead of discarding them. Ranges are documentation examples.*

```
decoy-hr-docx    10.3.3.3      expected: scheduled self-test (confirm the test ran)
decoy-mail-link  192.0.2.14    likely benign: mail link scanner, but check for a 2nd hit
decoy-mail-link  198.51.100.9  INVESTIGATE NOW: used from outside
decoy-aws-ci     203.0.113.66  INVESTIGATE NOW: used from outside
```
*Output: one expected self-test, one probable scanner hit kept for review, two that need a person now.*

**Fingerprinting.** Alexander Vetterl and Richard Clayton of the University of Cambridge showed at the USENIX Workshop on Offensive Technologies (WOOT) in 2018 that low- and medium-interaction honeypots built on off-the-shelf protocol libraries respond subtly differently from the systems they imitate. With "just one packet" they identified 7,605 honeypot instances across nine implementations for SSH, Telnet and HTTP, and found that 27% of the SSH honeypots had not been updated within 31 months. They called it a "class break" that trivial patches cannot fix.

The same lesson applies to tokens: lesson 7 showed public canary keys being recognised offline. Defences: keep honeypot software current, change every default (hostnames, banners, file contents), prefer decoys that are real systems with nothing on them for high-value placements, and use your own infrastructure for tokens where an attacker might check.

> **tip:** Upkeep is a schedule, not a hope: re-test each decoy (does it still fire, does the alert still reach a person), refresh contents so file dates do not freeze in 2023, and remove decoys whose story no longer fits the environment.

**Quiz:** A canary link in a bait email fires two seconds after delivery from your mail provider's address range. What should you do?
A. Delete the token; it is broken
B. Add the provider's range to a filter that drops all alerts from it
C. Label the alert as a probable link-scanner fetch, keep it, and treat any later fetch from elsewhere as high priority
D. Declare an incident: someone read the email in two seconds

*Answer:* C. Label the alert as a probable link-scanner fetch, keep it, and treat any later fetch from elsewhere as high priority. Link scanners detonate URLs on delivery, so the first hit is expected. Dropping that range would also hide an attacker who uses the same service later; labelling keeps the signal.

**Quiz:** Vetterl and Clayton could spot thousands of honeypots with one packet. What made that possible?
A. The honeypots used off-the-shelf protocol libraries that behave slightly differently from the real servers they imitate
B. Every honeypot had the word honeypot in its banner
C. Honeypots always run on port 2222
D. The honeypots were listed in a public directory

*Answer:* A. The honeypots used off-the-shelf protocol libraries that behave slightly differently from the real servers they imitate. Protocol implementation differences are a structural giveaway, which is why the authors called it a class break. Changing banners alone does not fix it.

## Lesson 12: Legal, ethical and safety limits of deception

Decoys raise three questions: **may I record this?**, **could my decoy hurt someone else?** and **what may I do with what I learn?** This is not legal advice; it is the map for asking counsel the right questions.

Tiny example: your Internet-facing high-interaction honeypot is compromised, and the intruder uses it to scan other networks and host a phishing page. The victims see attacks coming from *your* address. Your monitoring worked, and you are still part of the harm.

Standards already expect care. NIST SP 800-53, the US government's catalogue of security controls, has control **SC-26 Decoys**: "Include components within organizational systems specifically designed to be the target of malicious attacks for detecting, deflecting, and analyzing such attacks." Its guidance adds that decoys need "supporting isolation measures" and that "consultation with the Office of the General Counsel before deployment may be needed."

**Recording.** A honeypot that captures sessions intercepts communications. In the US the Wiretap Act, 18 U.S.C. 2511, makes interception a crime but has exceptions: a provider's staff may intercept as "a necessary incident to" providing service or "to the protection of the rights or property of the provider", and a party, or someone with a party's prior consent, may intercept unless the purpose is criminal or tortious. Whether either fits a given honeypot is a question for counsel. EU and UK rules differ: see *Cyber law, ethics and the security researcher*, lesson "Monitoring, interception and privacy law in security work".

**Entrapment** is rarely the real issue. Cornell's [Legal Information Institute](https://www.law.cornell.edu/wex/entrapment) defines it as a defence where "law enforcement or a state agent induced" someone to commit a crime they otherwise would not have. It concerns state agents, so it rarely fits a company's own decoy; ask counsel if police are involved. The real risks:

- **Harm to others**: a compromised decoy used against third parties. The Mirai researchers let attackers download binaries into their Telnet honeypots but "blocked all other outgoing requests".
- **Privacy**: decoys must hold no real personal data, and what you collect about attackers is itself sensitive. Limit access and retention.
- **Hacking back**: a canary alert gives you an address. Accessing that system without authorisation is exactly what computer misuse laws forbid (security basics, "The legal and ethical line"). Hand it to incident response and, where appropriate, law enforcement.
- **Employees**: internal decoys will sometimes catch colleagues. Agree with HR and legal in advance how to handle that.

**Animation: Data control: a decoy that records everything and harms no one**
1. Inbound connections are allowed through the gateway so the decoy can be found and used.
2. The only outbound path the decoy has is to ship its logs to a collector it cannot change (data capture).
3. Connections from the decoy into production are denied, so a compromised decoy is not a bridge into the real network.
4. Outbound traffic to the rest of the world is dropped and logged as attacker activity (data control). Decide in advance what makes you shut the decoy down.

```
from ipaddress import ip_address, ip_network

LAB_LISTEN = "127.0.0.1"                   # lab rule: loopback only
LOG_COLLECTOR = ip_network("10.9.9.10/32")  # the only allowed way out

def check_listen(host):
    if not ip_address(host).is_loopback:
        raise SystemExit(f"refusing to listen on {host}: lab is loopback only")
    return f"listen ok on {host}"

def egress_allowed(dst, port):
    """Data control: the honeypot may ship logs, nothing else.
    Everything an intruder starts from the decoy is dropped and logged."""
    ok = ip_address(dst) in LOG_COLLECTOR and port == 6514  # syslog over TLS
    print(f"{'ALLOW' if ok else 'DROP '} {dst}:{port}"
          + ("" if ok else "  (logged as attacker activity)"))
    return ok

print(check_listen(LAB_LISTEN))
egress_allowed("10.9.9.10", 6514)        # log shipping
egress_allowed("198.51.100.80", 80)      # intruder downloads a tool
egress_allowed("203.0.113.5", 23)        # intruder scans the next victim
try:
    check_listen("0.0.0.0")
except SystemExit as e:
    print(e)
```
*Two guard rails as code: the lab refuses to listen beyond loopback, and a decoy's egress policy allows only log shipping (syslog over TLS uses TCP port 6514).*

```
listen ok on 127.0.0.1
ALLOW 10.9.9.10:6514
DROP  198.51.100.80:80  (logged as attacker activity)
DROP  203.0.113.5:23  (logged as attacker activity)
refusing to listen on 0.0.0.0: lab is loopback only
```
*Output: log shipping allowed, the intruder's download and onward scan dropped and logged, and a non-loopback listen refused.*

> **key:** Before deploying a decoy, write down: who approved it, what it records, who can see that data and for how long, how it is contained, and the conditions under which it is switched off. Engage calls the last part gating criteria.

**Quiz:** A canary token fires and shows an external address. A colleague suggests scanning that address to learn more about the attacker. What is the right response?
A. Scan it; defenders are allowed to investigate attackers
B. Launch a denial of service to stop the attack
C. Scan it only if it is in another country
D. Do not access or scan systems you are not authorised to test; record the address, investigate your own side and escalate to incident response or law enforcement

*Answer:* D. Do not access or scan systems you are not authorised to test; record the address, investigate your own side and escalate to incident response or law enforcement. Computer misuse laws protect the attacker's (often hijacked) machine too. Your authority covers your systems; use it there.

**Quiz:** Which control most directly addresses the risk that a high-interaction honeypot is used to attack other networks?
A. A login banner
B. Outbound containment (data control) at a gateway in front of the decoy
C. A longer log retention period
D. Naming the decoy like a production server

*Answer:* B. Outbound containment (data control) at a gateway in front of the decoy. Banners address consent for monitoring and naming addresses believability. Only egress containment stops the decoy from being used against third parties.

## Lesson 13: Measuring value: the Tularosa study, metrics and practice

Does deception actually change what attackers do? Most evidence is anecdote. One of the largest controlled experiments is the **Tularosa Study**, analysed by Kimberly Ferguson-Walter and colleagues at USENIX Security 2021 (*Examining the Efficacy of Decoy-based and Psychological Cyber Deception*). More than 130 professional red teamers (people paid to attack systems with permission) each got an identical copy of a simulated network with 25 Windows and 25 Linux hosts and the same task: gather as much as possible.

They were randomly assigned to four conditions: decoys absent or present, and told or not told that "There may be deception on the network." Where present, 50 lightweight decoys (25 Windows, 25 Linux) answered scans almost exactly like real hosts but did not respond to anything else, so exploits against them always failed.

**Animation: Tularosa: what decoys did to attacker progress (means per participant)**
1. Without decoys, participants targeted about 32 real machines on average.
2. With decoys present, they targeted about 23 real machines: effort went to decoys instead. In decoy conditions 35% of packets went to decoys.
3. Reported exploit successes dropped from 6.5 to 1.4 on average when decoys were present.

Other findings worth knowing:

- **Early warning**: "every participant in a Present condition triggered a decoy alert prior to reporting any successful exploitation of real machines."
- **Telling them backfired on delay, helped on progress**: participants told about deception hit their first decoy *sooner* (11.74 minutes on average versus 20.59), apparently hunting for it, yet on the study's measure of forward progress the decoys-and-informed group advanced least.
- **Limits**: the decoys were low fidelity, the network was a lab, and nothing was at stake for the participants. The authors expect higher-fidelity decoys to be harder to avoid. Treat the numbers as evidence of direction, not as a forecast for your network.

**Metrics for your own programme.** Borrow the habits of detection engineering (*Logging and detection engineering*, "Proving it works: purple teams, emulation and metrics"): a decoy that was never tested is a hypothesis.

- **Coverage**: which attack-path zones (credential stores, directory, server subnets, data copies) have at least one decoy.
- **Test freshness**: share of decoys whose alert was tested end to end, to a person, recently.
- **Precision and volume**: alerts per decoy per quarter and the share that were real. Volume should stay tiny.
- **Time from use to alert**: measured in tests and real incidents. It includes delays you do not control, such as CloudTrail's minutes.
- **What you learned**: for research honeypots, new techniques, passwords and scanners fed into your defences.

```
from datetime import date

today = date(2026, 11, 23)
# One row per placed decoy: where, last successful self-test, alerts seen
decoys = [
  {"id": "aws-ci-org",  "zone": "CI secrets",   "tested": date(2026, 11, 2),
   "alerts": [("tp", 4)]},           # (verdict, minutes from use to alert)
  {"id": "hr-docx",     "zone": "file share",   "tested": date(2026, 6, 1),
   "alerts": [("fp", 0)]},
  {"id": "honey-spn",   "zone": "AD",           "tested": date(2026, 10, 15),
   "alerts": []},
  {"id": "db-honeyrow", "zone": "customer DB",  "tested": None,
   "alerts": []},
]
zones = {"CI secrets", "file share", "AD", "customer DB", "cloud console"}

fresh = [d for d in decoys if d["tested"] and (today - d["tested"]).days <= 90]
alerts = [a for d in decoys for a in d["alerts"]]
tp = [m for v, m in alerts if v == "tp"]
print(f"zones with a decoy: {len({d['zone'] for d in decoys})}/{len(zones)}")
print(f"decoys tested in last 90 days: {len(fresh)}/{len(decoys)}")
print(f"alerts: {len(alerts)}, true positives: {len(tp)}, "
      f"precision {len(tp) / len(alerts):.0%}")
print(f"minutes from use to alert (true positives): {tp}")
print("overdue or never tested:", [d["id"] for d in decoys if d not in fresh])
```
*Computing simple programme metrics from a decoy inventory (toy data).*

```
zones with a decoy: 4/5
decoys tested in last 90 days: 2/4
alerts: 2, true positives: 1, precision 50%
minutes from use to alert (true positives): [4]
overdue or never tested: ['hr-docx', 'db-honeyrow']
```
*Output: one zone has no decoy, half the decoys are overdue for a test, and the only real alert arrived four minutes after use.*

> **key:** Judge deception by evidence: decoys placed on attack paths, tested regularly, alerts that reach a person fast and are mostly real, and at least one detection you would otherwise have missed.

**Where to practise, legally.** Deploy decoys only on systems you own or are authorised to change.

- [Canarytokens.org](https://canarytokens.org/): create free tokens and trigger them yourself on your own machine to see the alert content.
- [OpenCanary](https://opencanary.readthedocs.io/en/latest/): Thinkst's open-source multi-protocol honeypot daemon; run it in a lab virtual machine bound to a host-only network.
- [Cowrie installation guide](https://docs.cowrie.org/en/latest/INSTALL.html): run Cowrie in a lab VM on a host-only network (its shipped config listens on 0.0.0.0, every interface), log in to it yourself, and send its JSON to a local SIEM.
- [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/): defensive investigation labs for the triage side.

**Quiz:** In the Tularosa Study, what does "every participant in a Present condition triggered a decoy alert before reporting a successful exploit of a real machine" imply for defenders?
A. Decoy alerts gave warning before the real damage, which is the time a response team needs
B. Decoys prevented all exploitation
C. Participants recognised every decoy
D. Telling attackers about deception makes decoys useless

*Answer:* A. Decoy alerts gave warning before the real damage, which is the time a response team needs. The decoys did not stop every attack (exploit successes fell but were not zero); they consistently fired first, which is the early warning deception promises.

**Quiz:** Your decoy dashboard shows zero alerts in a year. Which follow-up question matters most?
A. Should we remove the decoys to save money?
B. Did we test each decoy end to end in that year, and did the test alerts reach a person?
C. Can we make the decoys produce more alerts?
D. Are the decoys on the Internet?

*Answer:* B. Did we test each decoy end to end in that year, and did the test alerts reach a person?. Silence is only good news if the decoys demonstrably work. Untested decoys may have been broken for months.

## Sources

- [Clifford Stoll: Stalking the Wily Hacker (Communications of the ACM, May 1988)](https://nsarchive.gwu.edu/sites/default/files/documents/5626281/Clifford-Stoll-Communications-of-the-ACM.pdf)
- [Niels Provos: A Virtual Honeypot Framework (USENIX Security 2004)](https://www.usenix.org/legacy/event/sec04/tech/provos.html)
- [Antonakakis et al.: Understanding the Mirai Botnet (USENIX Security 2017)](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/antonakakis)
- [Cowrie SSH and Telnet honeypot (GitHub)](https://github.com/cowrie/cowrie)
- [Cowrie documentation: output event code reference](https://docs.cowrie.org/en/latest/OUTPUT.html)
- [SANS ISC: What is the origin of passwords submitted to honeypots? (Jesse La Grew, 2023)](https://isc.sans.edu/diary/30182)
- [GreyNoise: How Internet noise makes security harder](https://www.greynoise.io/blog/internet-background-noise)
- [Cyber Safety Review Board: Review of the December 2021 Log4j Event](https://www.cisa.gov/sites/default/files/publications/CSRB-Report-on-Log4-July-11-2022_508.pdf)
- [Augusto Paes de Barros and Lance Spitzner on honeypots and honeytokens (focus-ids list, Feb 2003)](https://seclists.org/focus-ids/2003/Feb/95)
- [Canarytokens documentation (Thinkst)](https://docs.canarytokens.org/guide/)
- [Thinkst: Canarytokens' new member, the AWS API key Canarytoken (2017)](https://blog.thinkst.com/2017/09/canarytokens-new-member-aws-api-key.html)
- [Thinkst: A safety net for AWS Canarytokens (2022)](https://blog.thinkst.com/2022/02/a-safety-net-for-aws-canarytokens.html)
- [Grafana Labs: Canary tokens, the unsung heroes of security (2025)](https://grafana.com/blog/canary-tokens-learn-all-about-the-unsung-heroes-of-security-at-grafana-labs/)
- [AWS STS API reference: GetCallerIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetCallerIdentity.html)
- [Juels and Rivest: Honeywords, making password-cracking detectable (CCS 2013)](https://people.csail.mit.edu/rivest/pubs/JR13.pdf)
- [Sean Metcalf: Creating a Kerberoast service account honeypot (2017)](https://adsecurity.org/?p=3513)
- [Microsoft Learn: Defender for Identity security alerts (honeytoken alerts)](https://learn.microsoft.com/en-us/defender-for-identity/alerts-mdi-classic)
- [MITRE Engage data (goals and activities)](https://github.com/mitre/engage)
- [MITRE D3FEND: Deceive tactic](https://d3fend.mitre.org/tactic/d3f:Deceive/)
- [Vetterl and Clayton: Bitter Harvest, fingerprinting honeypots at Internet scale (WOOT 2018)](https://www.usenix.org/conference/woot18/presentation/vetterl)
- [Ferguson-Walter et al.: Examining the Efficacy of Decoy-based and Psychological Cyber Deception (USENIX Security 2021)](https://www.usenix.org/conference/usenixsecurity21/presentation/ferguson-walter)
- [NIST SP 800-53 Rev. 5 (control SC-26 Decoys)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [18 U.S.C. 2511: Interception of communications (Cornell LII)](https://www.law.cornell.edu/uscode/text/18/2511)
- [Microsoft Learn: Safe Links in Defender for Office 365](https://learn.microsoft.com/en-us/defender-office-365/safe-links-about)
