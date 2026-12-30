# Edge devices and exposure management: VPNs, firewalls and appliances

Why VPNs, firewalls and gateways became a favourite way in, five real appliance breaches at advisory level, and how to inventory, prioritise, watch, rebuild and retire what you expose.

Security · Core · 12 lessons · about 165 minutes · https://devdump.katkode.com/courses/edge-device-exposure-management

Why it matters: Edge devices dominate CISA KEV and Mandiant M-Trends initial access; vulnerability/exposure management in 48% of postings. Renamed to make the exposure-management half explicit.

Prerequisites: [Network attacks and defences](https://devdump.katkode.com/courses/network-attacks-defenses.md), [Penetration testing methodology and recon](https://devdump.katkode.com/courses/pentest-methodology-recon.md)

## What you will learn

- Explain why internet-facing appliances became a leading way in, using KEV, Mandiant and NCSC evidence
- Describe the bug class behind the Pulse, FortiOS, Citrix Bleed, Ivanti and PAN-OS breaches, and why each fix works
- Explain why patching an exploited appliance does not evict an intruder or revoke stolen passwords and sessions
- Run exposure management: outside-in discovery, inventory with owners, and a KEV watch list for edge products
- Apply BOD 26-04 deadlines and BOD 23-02 management interface rules to real cases
- Detect appliance compromise from outside the box with forwarded logs, session anomalies and outbound traffic
- Respond to a compromised appliance: preserve evidence, rebuild, rotate every secret it held, and hunt
- Decide when to harden, replace or retire an edge device, including end-of-support devices under BOD 26-02

## Lesson 1: Edge devices: the doors attackers now try first

Ana works from home. Ana's laptop connects to `vpn.example.com`, the company's VPN gateway (recall from *How networks work*: a VPN, virtual private network, carries private traffic through an encrypted tunnel across a public network). Before Ana has typed a password, the gateway has already accepted the laptop's TCP connection, finished a TLS handshake and parsed its first HTTP request.

So has every other machine on the internet that connects to it. That one fact explains most of this course: the gateway runs code for strangers, and it sits on the line between outside and inside.

An **edge device** is, in the words of the Canadian Centre for Cyber Security (CCCS, Canada's national cyber security agency), a network hardware or software component that bridges "internally managed networks and external, untrusted networks such as the internet". The US government's binding directive on old edge devices (BOD 26-02, lesson 12) lists load balancers, firewalls, routers, switches, wireless access points and network security appliances.

The families you meet in this course:

- **SSL VPN gateways**: VPNs that run over TLS (named after SSL, Secure Sockets Layer, the protocol TLS replaced), so they work through a browser on port 443.
- **Firewalls**, including next-generation firewalls (recall from *Network attacks and defences*), which often include an SSL VPN.
- **ADCs** (application delivery controllers): load balancers that also terminate TLS and log users in.
- **Gateways** for email and file transfer.

Most of these are **appliances**: sealed products, hardware or a virtual machine image, running the vendor's own operating system. You configure them through the vendor's menus but cannot install your own software on them or read every file.

Why attackers aim here was put plainly in a February 2024 blog post by Dave Chismon of the UK's National Cyber Security Centre (NCSC), [Products on your perimeter considered harmful (until proven otherwise)](https://www.ncsc.gov.uk/blog-post/products-on-your-perimeter). Client software such as browsers and Office has had "a decade of being put through the fire", so phishing a laptop got harder. Attackers turned to "products on the network perimeter (such as file transfer applications, firewalls and VPNs)", where many bugs "are well-understood classes of web vulnerability", and where products "typically don't have decent logging".

**Animation: Where an edge appliance sits, and what it can reach**
1. Every request from outside meets the appliance first, from Ana and from strangers alike. The code that parses requests before login is the appliance's pre-authentication attack surface.
2. After Ana logs in, the appliance checks the password against Active Directory (the Windows directory of company accounts) and forwards Ana inside. It holds a service account and sees each password typed into it.
3. Take over the appliance and you inherit its position: reach inside plus credentials. In one case CISA found Volt Typhoon used a domain admin account stored on an unpatched FortiGate firewall.
4. The SOC (security operations centre) watches laptops and servers with EDR agents. The appliance runs no agent, so what happens on it is invisible unless its logs leave the box.

Two terms from that figure. **EDR** (endpoint detection and response) is an agent installed on each computer that records processes, files and network connections and can stop suspicious ones. Mandiant (Google Cloud's incident response firm, more below) notes in its M-Trends 2026 report that espionage groups "deliberately target edge and core network devices, such as virtual private networks (VPNs) and routers, that typically lack standard endpoint detection and response (EDR) telemetry".

**MFA** (multi-factor authentication) asks for a second proof besides the password, such as a code from a phone app.

**Volt Typhoon** is the name US agencies use for a People's Republic of China state-sponsored group. Advisory AA24-038A from CISA (the US Cybersecurity and Infrastructure Security Agency, February 2024) describes how it "likely obtained initial access by exploiting CVE-2022-42475 in a network perimeter FortiGate 300D firewall that was not patched", then "compromised a domain admin account stored inappropriately on the device".

**How big is the problem?** Mandiant publishes M-Trends every year from its investigations. In [M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026), exploits were the most common initial infection vector "for the sixth consecutive year, accounting for 32% of intrusions" in 2025 (33% in 2024). Verizon's 2026 [Data Breach Investigations Report](https://www.verizon.com/business/resources/reports/dbir/) (DBIR) found that 31% of breaches now start with exploited software vulnerabilities, overtaking stolen passwords as the top way in.

A **zero-day** is a vulnerability exploited before a patch exists; an **n-day** is one first exploited after the patch is out (Mandiant's definitions).

You can measure part of this yourself. KEV (recall from *Security from zero*: CISA's Known Exploited Vulnerabilities catalogue) is published as JSON. The script counts entries for seven edge product lines.

```
import json, urllib.request
URL = "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json"
kev = json.load(urllib.request.urlopen(urllib.request.Request(URL, headers={"User-Agent": "kev-demo"})))

# (label, vendor, words that must appear in the product name)
LINES = [
    ("Ivanti/Pulse Connect Secure", ("Ivanti", "Pulse Secure"), ("Connect Secure",)),
    ("Cisco ASA / FTD",             ("Cisco",),   ("Adaptive Security", "Firepower")),
    ("Fortinet FortiOS/FortiProxy", ("Fortinet",), ("FortiOS", "FortiProxy")),
    ("Citrix NetScaler ADC/Gateway",("Citrix",),  ("NetScaler", "Application Delivery")),
    ("Palo Alto PAN-OS",            ("Palo Alto Networks",), ("PAN-OS",)),
    ("SonicWall SMA/SonicOS",       ("SonicWall",), ("SMA", "SonicOS", "Remote Access")),
    ("F5 BIG-IP",                   ("F5",),      ("BIG-IP",)),
]
print("KEV catalog", kev["catalogVersion"], "entries:", kev["count"])
for label, vendors, words in LINES:
    hits = [v for v in kev["vulnerabilities"]
            if v["vendorProject"] in vendors and any(w in v["product"] for w in words)]
    ransom = sum(v["knownRansomwareCampaignUse"] == "Known" for v in hits)
    print(f"{label:29} {len(hits):3}  ransomware-linked: {ransom}")
```
*Runs as is with Python 3 and internet access. It matches vendor names exactly and product names by keyword, a simple rule you can tighten.*

```
# output on 13 Nov 2026
KEV catalog 2026.11.13 entries: 1781
Ivanti/Pulse Connect Secure    17  ransomware-linked: 8
Cisco ASA / FTD                14  ransomware-linked: 3
Fortinet FortiOS/FortiProxy    15  ransomware-linked: 12
Citrix NetScaler ADC/Gateway   21  ransomware-linked: 4
Palo Alto PAN-OS               13  ransomware-linked: 6
SonicWall SMA/SonicOS          17  ransomware-linked: 10
F5 BIG-IP                       8  ransomware-linked: 4
```
*Seven edge product lines hold 105 of the 1,781 KEV entries. For scale, the largest single vendor in KEV, Microsoft, has 391 entries across all its products.*

**Animation: KEV entries for seven edge product lines (13 Nov 2026)**
1. All KEV entries per product line: each is a vulnerability CISA has reliable evidence was exploited in the wild.
2. Entries KEV marks as known to be used in ransomware campaigns. FortiOS: 12 of 15. Edge bugs are not only a nation-state problem; criminals use them to get in too.

> **warn:** A common misconception: "it is a security product, so it is secure". Firewalls and VPNs are software written under the same pressures as any other, and they run on the most exposed spot you have. KEV counts measure exploitation that was found and reported, which also depends on how widely a product is deployed; they are not a ranking of code quality.

> **key:** An edge appliance combines the three things attackers want most: anyone can talk to it before logging in, it holds credentials with reach inside, and it is usually the least observed computer you own.

**Quiz:** Why is a VPN gateway often a more valuable target than an employee laptop?
A. It usually has a faster processor
B. Laptops cannot be attacked over the network
C. VPN traffic is not encrypted
D. Anyone can reach it before login, it holds credentials with reach inside, and it usually runs no EDR

*Answer:* D. Anyone can reach it before login, it holds credentials with reach inside, and it usually runs no EDR. The three properties together: pre-authentication exposure, a privileged position (passwords, service accounts, routes inside) and little monitoring. A laptop typically has EDR and must first be reached through phishing.

**Quiz:** FortiOS/FortiProxy has 15 KEV entries (12 ransomware-linked); F5 BIG-IP has 8. What can you conclude from these counts alone?
A. BIG-IP is about twice as secure as FortiOS
B. FortiOS should be banned
C. Little about code quality: KEV records exploitation that was found and reported, which also depends on how common and attractive a product is
D. KEV only covers network products

*Answer:* C. Little about code quality: KEV records exploitation that was found and reported, which also depends on how common and attractive a product is. KEV is evidence of exploitation in the wild, not a defect rate. Deployment size, attacker interest and who investigates all affect the count. Use it to decide what to watch and patch fastest, not to grade vendors on its own.

## Lesson 2: Why appliances are hard to defend: patches, logs and trust

Compare two machines. On a Linux web server you run, you can install an EDR agent, read any file, keep logs for a year and update one package at a time. On a VPN appliance you usually get a vendor web console and a restricted command line. You cannot add an agent. An update replaces the whole **firmware** (here: the complete operating system image the vendor ships for the device) and needs a reboot. The appliance keeps a small log on its own disk.

Each difference opens a gap. This lesson names three: the patch gap, the telemetry gap and the trust gap.

**The patch gap.** Rebooting the VPN disconnects everyone working remotely, so upgrades wait for a change window. When Fortinet reported in September 2021 that credentials for 87,000 FortiGate SSL VPN devices had been leaked from devices still unpatched against a May 2019 bug (lesson 3), it listed reasons customers defer patching: "the inability to take critical systems offline", "onerous testing requirements for new updates" and "understaffed or inexperienced security teams".

Sometimes there is no patch to apply. Ivanti's January 2024 zero-days had only a temporary mitigation for three weeks (lesson 5), and old devices past their support date get no patches at all (lesson 12).

**The telemetry gap.** Telemetry is the stream of logs and measurements a system produces about itself. Mandiant's Citrix Bleed investigation (lesson 4) found that NetScaler's web server "does not record requests (or errors) to the vulnerable endpoint", and that the default log rotation keeps "25 files per log type (e.g., ns.log) and 100 Kilobytes per log, therefore recording 2.5 megabytes in total". In most cases that "will not have enough space to cover the full period of an investigation".

The script turns 2.5 MB into hours of history. The line size is an assumption; change it to match your logs.

**Predict:** The default rotation keeps 2.5 MB of logs. If the appliance writes one 300-byte line per second, about how many hours of history does the box hold?

*Answer:* About 2.3 hours: 2,500,000 bytes divided by 300 bytes a second is about 8,333 seconds. A busier gateway keeps even less.

```
# NetScaler default log rotation, per Mandiant: 25 files x 100 KB = 2.5 MB
capacity = 25 * 100_000                        # bytes kept on the box
line = 300                                     # assumed bytes per log line
for per_sec in (0.1, 1, 5, 20):
    hours = capacity / (per_sec * line) / 3600
    print(f"{per_sec:5} lines/s: oldest line is {hours:6.2f} hours old")

# output
  0.1 lines/s: oldest line is  23.15 hours old
    1 lines/s: oldest line is   2.31 hours old
    5 lines/s: oldest line is   0.46 hours old
   20 lines/s: oldest line is   0.12 hours old
```
*Busy gateways write many lines per second, so the on-box history can be shorter than a lunch break. Only logs forwarded off the box survive.*

**Animation: Hours of history a 2.5 MB on-box log holds**
1. At 300 bytes per line, 1 line per second fills 2.5 MB in about 2.3 hours. Every tenfold rise in traffic cuts the history tenfold.
2. At 1 line per second or more, even a hundred times more local space gives days, not months. Attackers stay far longer: M-Trends 2026 reports BRICKSTORM backdoors on appliances with dwell times of nearly 400 days.

Worse, a capable intruder can erase what little there is. When the security firm Volexity examined a hacked Ivanti VPN in December 2023, it found "its logs had been wiped and logging had been disabled". M-Trends 2026 advises forwarding "critical network device logs" to central storage and keeping them "well beyond standard 90-day windows". That central store is usually a **SIEM** (security information and event management system: a server that collects, keeps and searches logs from many sources), fed by **syslog**, the standard protocol network devices use to send log lines to another machine.

**The trust gap.** Appliances are trusted with secrets. CISA (the US Cybersecurity and Infrastructure Security Agency) showed in advisory AA20-107A that a Pulse Secure file-read bug leaked "plaintext Active Directory credentials" and even the password of the domain administrator used to join the device to the domain. In AA24-060B it found Ivanti appliances could reveal "domain administrator cleartext credentials, if saved" during setup.

You also cannot easily check what code the appliance runs: the vendor's image is closed, often encrypted, and any integrity tool runs on the box it is checking (lesson 5).

The UK NCSC, with partner agencies, published [minimum forensic and logging features](https://www.ncsc.gov.uk/guidance/guidance-on-digital-forensics-protective-monitoring) buyers should demand from network device makers. A few that close these gaps:

- near-real-time remote logging over TLS, in a documented format;
- logs of logins, configuration changes, firmware updates and "attempts to clear, rotate, or manipulate log files";
- timestamps in UTC with milliseconds, and loud alerts when time sync fails;
- a heartbeat message that includes a "SHA256 digest of current configuration";
- a way to collect memory and full storage for investigation.

None of these is exotic on a server. On many appliances they are missing or off by default.

> **key:** Treat an appliance as a server you cannot see into. Get its logs out as they are written, limit the secrets it holds, and plan in advance for the day you must rebuild it.

**Quiz:** A NetScaler writes about 5 lines per second of roughly 300 bytes, with the default 2.5 MB of local logs, and nothing is forwarded. Investigators arrive the next morning. What history is on the box?
A. About the last half hour; older lines have rotated away
B. The last 90 days
C. Everything since the last reboot
D. Nothing; NetScaler does not log at all

*Answer:* A. About the last half hour; older lines have rotated away. 2,500,000 / (5 x 300) is about 1,667 seconds, roughly 28 minutes. Without forwarding to a SIEM, the night's activity is gone. Mandiant warned exactly this for Citrix Bleed investigations.

**Quiz:** Which feature from the NCSC forensic guidance most directly lets you notice that an appliance's configuration was changed while its own logs were wiped?
A. A larger local disk
B. Disabling time synchronisation
C. A web console in more languages
D. A heartbeat sent off the box that carries a SHA256 digest of the current configuration

*Answer:* D. A heartbeat sent off the box that carries a SHA256 digest of the current configuration. The digest leaves the device regularly, so a change shows up in the SIEM even if the device's local log is later cleared. A larger disk still lives on the box the intruder controls.

## Lesson 3: Pulse Secure and FortiOS, 2019: file reads that leaked passwords

A web server maps the path in a URL to a file under one folder, its **web root**. In a path, `..` means "the parent folder". **Path traversal** is the bug where the server joins the request's path onto the web root without checking where the result ends up, so a path full of `..` climbs out and reads any file the server process can read.

MITRE's CWE (Common Weakness Enumeration, a catalogue of software weakness types) calls it CWE-22, "Improper Limitation of a Pathname to a Restricted Directory". Both bugs in this lesson are CWE-22 in KEV, and both were in SSL VPNs.

**The research.** In 2019 Orange Tsai and Meh Chang of the DEVCORE Security Research Team reported pre-authentication bugs in several leading SSL VPNs and presented them at the Black Hat USA conference on 7 August 2019.

**FortiOS** (the operating system of Fortinet's FortiGate firewalls). Fortinet's advisory FG-IR-18-384, published 24 May 2019, describes CVE-2018-13379: "a path traversal vulnerability in the FortiOS SSL VPN web portal may allow an unauthenticated attacker to download FortiOS system files". Affected: 5.4.6 to 5.4.12, 5.6.3 to 5.6.7 and 6.0.0 to 6.0.4, only with SSL VPN enabled; fixed in 5.4.13, 5.6.8, 6.0.5 and 6.2.0. The only workaround was to turn the SSL VPN off. The advisory warns that exploit code "to obtain the credentials of logged in SSL VPN users was disclosed", and that two-factor authentication stops stolen passwords from being enough.

**Pulse Connect Secure** (Pulse Secure's SSL VPN, known today as Ivanti Connect Secure). Pulse Secure published advisory SA44101 with fixes on 24 April 2019 for CVE-2019-11510, a pre-authentication arbitrary file read. CISA's explanation of the root cause is one sentence: "directory traversal is hard coded to be allowed if the path contains" one particular folder used for HTML5 remote access. Requesting a cache file through it could "leak plaintext credentials of enterprise users".

The toy server below has the same shape of mistake: a `..` rule with an exception based on what the raw text contains. Paths and files are made up.

```
import posixpath

ROOT = "/opt/portal/web"
OPEN_DIR = "/assets/html5/"          # files anyone may fetch before login

def vulnerable(path):
    # Rule: refuse "..", except under the open assets folder (it needs it).
    if ".." in path and OPEN_DIR not in path:
        return "403 refused"
    return "200 serves " + posixpath.normpath(ROOT + path)

def fixed(path):
    # Normalise first, then check where the path really points.
    full = posixpath.normpath(posixpath.join(ROOT, path.lstrip("/")))
    if not full.startswith(ROOT + "/"):
        return "403 refused"
    return "200 serves " + full

tests = ["/assets/html5/app.js",
         "/../../../etc/passwd",
         "/assets/html5/../../../../data/sessions.db"]
for t in tests:
    print(t)
    print("  vulnerable:", vulnerable(t))
    print("  fixed:     ", fixed(t))

# output
/assets/html5/app.js
  vulnerable: 200 serves /opt/portal/web/assets/html5/app.js
  fixed:      200 serves /opt/portal/web/assets/html5/app.js
/../../../etc/passwd
  vulnerable: 403 refused
  fixed:      403 refused
/assets/html5/../../../../data/sessions.db
  vulnerable: 200 serves /opt/data/sessions.db
  fixed:      403 refused
```
*Vulnerable and fixed checks side by side. The fix normalises the path first, then tests where it really points. Real servers should also resolve symbolic links (os.path.realpath) before the test.*

**Predict:** The vulnerable check refuses any path that contains a parent-folder step, unless the path also contains the open HTML5 folder. A request starts in that folder and climbs four parent folders up to the session database. Is it served?

*Answer:* Yes. The check reads the raw text, finds the open folder's name and skips the refusal. Only then is the path resolved, and it lands on the session database outside the web root.

**Animation: One request through both checks**
1. The request contains '..', which should be refused. But it also contains the open folder's name.
2. The exception fires: '..' is present, but so is OPEN_DIR, so the condition is false and no refusal happens.
3. Only now is the path resolved, and it lands outside the web root: the session database is served.
4. The fixed check resolves first. The four '..' climb past /opt/portal/web, so the result no longer starts with the root.
5. Refused. The test is on where the path ends up, not on what text it contains, so no spelling of the path can get around it.

**Why string rules fail.** A check on the raw text has to predict every way to spell a path: exceptions, URL encoding, doubled slashes. Normalising first and comparing the final location removes the guessing. Better still, do not build file paths from user input at all: map request names to files through a fixed list.

**What happened next.** By 24 August 2019, researchers at Bad Packets counted over 14,500 Pulse servers still unpatched. In January 2020 CISA warned of continued exploitation, noting media reports of criminals installing REvil ransomware through unpatched Pulse servers. In April 2020 CISA added the twist this lesson is about.

**Animation: Stolen before the patch, used after it (CISA AA20-107A)**
1. Before the patch: one unauthenticated file read returns a cache holding users' plaintext Active Directory passwords.
2. The admin applies the April 2019 fix. The hole is closed, and the scanner now reports the device as clean.
3. Months later the attacker logs in with a real user's password, from Tor (an anonymising network) or a rented server. The VPN asks Active Directory, which says yes.
4. Inside, the attacker moves with remote services and stolen accounts. CISA: EDR "did not detect this type of activity because the threat actors used legitimate credentials and remote services".

CISA's alert AA20-107A (April 2020) reported incidents "where compromised Active Directory credentials were used months after the victim organization patched their VPN appliance". In one case an actor tried to sell the credentials after failing to get back in to deploy ransomware; CISA had seen the same actor drop ransomware at hospitals and US government entities.

FortiOS followed the same path. In November 2020 Fortinet wrote that over 18 months after the advisory, "a large number of devices" were still unpatched and their IP addresses were reportedly being sold. On 8 September 2021 it reported that an actor had published "SSL-VPN access information to 87,000 FortiGate SSL-VPN devices", adding that devices patched since remained at risk "if the passwords were not reset". Both CVEs entered KEV on 3 November 2021, the day the catalogue was created.

**Defender view.**

- *Prevent*: patch internet-facing VPNs within days of an advisory; require MFA on VPN logins, which Fortinet named as the mitigation for stolen passwords.
- *Detect*: CISA told Pulse owners to turn on logging of unauthenticated requests (and forward it, since it can overwrite local logs), search for traversal sequences in requested paths, review sessions from unexpected locations, and run its free IOC (indicator of compromise) scanner. A network IDS that sees the VPN's outside interface can also flag traversal requests.
- *Respond*: if exploitation is possible, change the passwords of all Active Directory accounts, including administrators and service accounts (CISA's advice, since the device could leak even the domain administrator's password), and look for new scheduled tasks and remote-access tools on internal hosts.

> **key:** Patching closes the hole. It does not un-leak what already leaked. After any file-read bug on an edge device, rotate every secret the device held and every password typed through it.

**Quiz:** In the toy server, why is '/assets/html5/../../../../data/sessions.db' served by the vulnerable check?
A. Python's normpath has a bug
B. The file is inside the web root
C. The rule tests the raw text for an allowed folder name, and only resolves the path after deciding
D. The '..' characters are removed automatically

*Answer:* C. The rule tests the raw text for an allowed folder name, and only resolves the path after deciding. The decision is made on the text, which contains OPEN_DIR, so the '..' refusal is skipped. The fixed version decides on the resolved location, which is outside the root.

**Quiz:** An organisation patched its Pulse appliance in May 2019 and saw no alerts afterwards. In 2020 an attacker logs in through it as a real employee. What was missing?
A. A second firmware upgrade
B. Resetting every password that could have been read from the appliance before the patch, and requiring MFA
C. A reboot after patching
D. A stronger TLS cipher

*Answer:* B. Resetting every password that could have been read from the appliance before the patch, and requiring MFA. The patch stopped new file reads. Passwords already copied stayed valid until changed, and without MFA a password alone was enough to log in. This is exactly CISA's AA20-107A finding.

## Lesson 4: Citrix Bleed, 2023: a length bug that leaked logged-in sessions

When you log in to a website, the server gives your browser a **session cookie**: a long random token it stores next to your identity (recall cookies from *How networks work*). Every later request carries the cookie, and whoever presents it is treated as you. If the login included **MFA** (multi-factor authentication: a second proof besides the password, such as a code from a phone app), the cookie is only issued after both checks.

So a stolen cookie skips the password and the MFA. Citrix Bleed handed attackers other people's cookies through a **buffer over-read**: a program sends more bytes than it filled, so whatever lies next in memory leaks out with the reply.

**The facts.** NetScaler ADC and NetScaler Gateway are application delivery and remote access appliances from Cloud Software Group, the parent of NetScaler and Citrix. On 10 October 2023 it released fixed builds for CVE-2023-4966, a "sensitive information disclosure" found by its own team, with no known exploitation at the time. Only appliances set up as a gateway (for example a VPN virtual server or RDP proxy) or as an AAA virtual server were affected (AAA: authentication, authorization and accounting). Its score: CVSS 9.4. There was no workaround, and signatures for web application firewalls (WAFs, filters for HTTP requests) could not fix it.

On 17 October Mandiant reported "zero-day exploitation of this vulnerability in the wild beginning in late August 2023", and that "the session takeovers bypassed password and multi-factor authentication". CISA added it to KEV on 18 October.

**The bug class.** After the fix shipped, researchers at Assetnote compared old and new firmware (patch diffing) and [published the cause](https://www.assetnote.io/resources/research/citrix-bleed-leaking-session-tokens-with-cve-2023-4966). A function built a small JSON reply with `snprintf` into a buffer of 0x20000 bytes (131,072), inserting the host name taken from the request's `Host` header. It then sent as many bytes as `snprintf` returned.

In C, `snprintf(buf, size, ...)` writes at most `size - 1` characters plus a terminating zero, and "returns how many bytes it would have written to the buffer if the buffer was big enough", not how many it did write. A long enough host name made the return value larger than the buffer, and the appliance sent the buffer plus the memory after it. The patch sends the reply only if the return value is less than 0x20000. Edge devices have had many memory-safety bugs like this one: the FortiOS SSL VPN bugs CVE-2022-42475 (lesson 1) and CVE-2024-21762 were a heap overflow and an out-of-bounds write. Input checks do not prevent this class, which is why CISA's secure-by-design guidance urges vendors to move to memory-safe languages.

The model below shrinks the buffer to 40 bytes and places a fake session token right after it.

**Predict:** The normal reply is 36 bytes long and fits the 40-byte buffer. With a host name 20 characters longer, what will snprintf return, and what will the vulnerable code send?

*Answer:* `snprintf` returns 56, the length the full reply would have had. Only 39 characters and a zero fit in the buffer, but the code sends 56 bytes: the 40 buffer bytes and then the first 16 bytes of the neighbouring token, `sess=9F2C41A7E0B`. The fixed version sees 56 >= 40 and refuses to send anything.

```
#include <stdio.h>
#include <string.h>

/* Simplified model: one block of memory. The response buffer is the first
   40 bytes; another user's session token happens to sit right after it. */
static char memory[80];
#define BUFSZ 40

static void send_bytes(const char *p, int n) {  /* show what goes out */
    for (int i = 0; i < n; i++) putchar(p[i] ? p[i] : '.');
    putchar('\n');
}

static void reply(const char *host, int checked) {
    int n = snprintf(memory, BUFSZ, "{\"issuer\":\"https://%s\"}", host);
    printf("snprintf returned %d (buffer holds %d)\n", n, BUFSZ);
    if (checked && (n < 0 || n >= BUFSZ)) { puts("refused: too long"); return; }
    send_bytes(memory, n);               /* BUG when n >= BUFSZ */
}

int main(void) {
    strcpy(memory + BUFSZ, "sess=9F2C41A7E0B3D58C6E1F");
    reply("vpn.example.com", 0);                     /* normal         */
    reply("vpn.example.com.aaaaaaaaaaaaaaaaaaa", 0); /* long: leaks    */
    reply("vpn.example.com.aaaaaaaaaaaaaaaaaaa", 1); /* with the check */
    return 0;
}
```
*Compile with cc -Wall -Wextra bleed.c. Simplified model: real heap layouts differ, but the mistake is the same: trusting snprintf's return value as a length. Memory is one array here so the demo itself stays within bounds.*

```
# output (a zero byte is printed as a dot)
snprintf returned 36 (buffer holds 40)
{"issuer":"https://vpn.example.com"}
snprintf returned 56 (buffer holds 40)
{"issuer":"https://vpn.example.com.aaaa.sess=9F2C41A7E0B
snprintf returned 56 (buffer holds 40)
refused: too long
```

**Animation: Sending n bytes from a 40-byte buffer (each cell is 4 bytes)**
1. Simplified memory: cells 0 to 9 are the 40-byte reply buffer. Cells 10 to 13 hold the start of another user's session token, which happens to be next.
2. Normal host name: snprintf writes 36 bytes plus a zero and returns 36. The code sends 36 bytes, cells 0 to 8. Correct, by luck of the length.
3. Long host name: the buffer fills (39 characters and a zero) and snprintf returns 56. The code sends 56 bytes: the whole buffer and 16 bytes of the token.
4. Fixed: compare the return value with the buffer size first. 56 >= 40, so nothing is sent. NetScaler's patch added exactly this comparison.

**Animation: From leaked memory to a hijacked session**
1. Ana logs in with a password and an MFA code. NetScaler issues a session cookie and keeps it in memory.
2. The attacker sends unauthenticated requests with an over-long Host header. Some replies carry memory that includes a valid session cookie.
3. The attacker presents Ana's cookie. NetScaler treats the request as Ana's session: no password and no MFA are asked, because both already happened.
4. The admin patches. The leak stops, but the stolen session is still valid. Only killing all active and persistent sessions, as NetScaler advised, ends it.

**Real impact.** CISA's joint advisory AA23-325A (21 November 2023) describes LockBit 3.0 affiliates using Citrix Bleed to get initial access to Boeing Distribution Inc., the parts and distribution business of Boeing, which shared what it saw. LockBit 3.0 is a ransomware family; "affiliates" are the criminal groups who break into victims and deploy it. With a hijacked session, the advisory says, actors "harvest credentials, move laterally, and access data and resources".

The same advisory asked organisations to patch internet-facing systems "within 24 to 48 hours of vulnerability disclosure", and, if compromise is suspected, to "assume that threat actors hold full administrative access".

**Defender view.**

- *Prevent*: install the fixed build, then kill all active and persistent sessions so stolen ones die with the old ones.
- *Detect*: hard. The appliance's web server did not log requests to the vulnerable endpoint, so Mandiant pointed to logs from WAFs or other devices in front of it. In NetScaler's `ns.log`, an SSL VPN session whose `Client_ip` (where the session began) differs from `Source` (where this connection comes from), or one address using several accounts within hours, deserves a look (lesson 10 turns this into code). Memory **core dumps** (a copy of a process's memory written to disk) of exploited appliances held human-readable strings over 120,000 characters long, more than 99% of them the character 0.
- *Respond*: treat every session and every credential used through the appliance during the exposure window as stolen; reset passwords and hunt on internal systems those users reached.

> **warn:** MFA protects the login, not the session. Anything that leaks or steals a session token after login bypasses MFA completely, which is why session lifetime, session binding and killing sessions after an incident matter.

**Quiz:** snprintf(buf, 40, ...) returns 56. What does 56 mean?
A. 56 bytes were written into buf, overflowing it
B. It is an error code
C. The full output would have been 56 bytes; only 39 characters and a terminating zero were written
D. It is the address of the buffer

*Answer:* C. The full output would have been 56 bytes; only 39 characters and a terminating zero were written. snprintf truncates safely but reports the length it would have needed. Using that number as a send length is the bug; comparing it with the buffer size is the fix.

**Quiz:** You installed the NetScaler fix on 11 October 2023, the day after it shipped. Why could an attacker still be using your gateway on 20 October?
A. The fix did not install
B. A session cookie stolen before the fix stayed valid until sessions were killed
C. The fix turned off MFA
D. NetScaler cannot be patched

*Answer:* B. A session cookie stolen before the fix stayed valid until sessions were killed. Exploitation began in late August. The fix stops new leaks but does not invalidate tokens already taken; NetScaler's guidance was to kill all active and persistent sessions after updating.

## Lesson 5: Ivanti Connect Secure, 2024: chained zero-days and a fooled checker

An **exploit chain** links bugs that are limited on their own. A bug that lets you skip login but only reach harmless pages, plus a bug that runs commands but only for logged-in administrators, together give command execution for anyone on the internet.

That is what hit Ivanti Connect Secure, the same SSL VPN product line as Pulse Connect Secure in lesson 3, under its new name. The tools used to check whether a device had been compromised turned out to be part of the story too.

**Discovery.** In the second week of December 2023, Volexity saw lateral movement (an intruder hopping between machines inside a network) at a customer whose network it monitored, and **webshells** on internal and external web servers (a webshell is a small script planted on a web server that runs the commands sent to it). The trail led to the customer's internet-facing Ivanti VPN, whose "logs had been wiped and logging had been disabled". Suspicious activity went back to 3 December.

From memory images of the appliance, Volexity recovered two zero-days: CVE-2023-46805, an authentication bypass (CVSS 8.2), and CVE-2024-21887, a command injection (CVSS 9.1). Volexity tracked the actor as UTA0178 and believed it to be a Chinese nation-state-level actor.

**The bug classes, at advisory level.** The analysis by Rapid7, a security company, found that the front-end web server decided whether a request needed login by comparing only the start of its path with a public endpoint (a C `strncmp` on the first characters). Anything after that prefix, including `..` segments, was passed on to an internal REST API (Representational State Transfer: an HTTP interface that programs call) meant for administrators. One of its endpoints placed a parameter into a shell command: command injection (recall *OS command injection: the shell is an interpreter too*).

It is lesson 3's mistake again: the security decision is made on the raw text, and the path is interpreted afterwards. The toy below uses made-up routes.

```
import posixpath
PUBLIC = {"/api/public/help"}          # the only route open before login

def vulnerable(path):
    if path.startswith("/api/public/help"):   # prefix test on raw path
        return "no login, handled by " + posixpath.normpath(path)
    return "401 login required"

def fixed(path):
    route = posixpath.normpath(path)          # resolve first
    if route in PUBLIC:                       # then exact match
        return "no login, handled by " + route
    return "401 login required"

p = "/api/public/help/../../admin/run"
print(vulnerable(p))
print(fixed(p))

# output
no login, handled by /api/admin/run
401 login required
```
*Decide on the resolved route, by exact match, never on a prefix of the raw path. Real frameworks should also refuse paths that contain '..' after URL decoding.*

**Animation: The chain, as Volexity and Rapid7 described it**
1. The front end lets any path that starts with a public endpoint through without login.
2. Because only the prefix was checked, '..' later in the path reached admin API endpoints without login: CVE-2023-46805, the authentication bypass.
3. One endpoint put a parameter into a shell command: CVE-2024-21887. Chained, anyone on the internet could run commands on the VPN.
4. Volexity saw the next steps: a backdoored CGI script, login page JavaScript changed to capture typed passwords, then those passwords used over RDP, SMB and SSH inside.

**Timeline.** Ivanti disclosed both CVEs on 10 January 2024 with a temporary mitigation but no patch; CISA added them to KEV the same day. On 15 January Volexity reported evidence of compromise on "over 1,700 devices worldwide" and other actors joining in. CISA issued Emergency Directive 24-01 on 19 January (an emergency directive is an order US federal civilian agencies must follow, for urgent threats). The first patches came on 31 January and 1 February, and CISA's supplemental direction of 31 January ordered agencies to disconnect every Ivanti Connect Secure and Policy Secure device by 2 February.

Volexity's warning from day one applies to every case in this course: "a mitigation does not remedy a past or ongoing compromise".

**The integrity checker.** Ivanti shipped an **Integrity Checker Tool** (ICT): an internal version that runs periodically on the appliance, and an external version you download and run on demand. Both compare the files on the device with the vendor's list of known-good files and report changed or new ones. Volexity used it, but also found entries the attacker had added to the checker's exclusions list, "designed to evade the In-build Integrity Checker Tool". CISA's AA24-060B later described an attacker script that "creates a series of entries into files associated with the In-build Integrity Checker Tool to evade detection when periodic scans are run".

The toy checker below shows why that works. Its known-good hashes are fine; the problem is that it runs on the box, reading its skip list from the box.

```
import hashlib

def h(data):
    return hashlib.sha256(data).hexdigest()[:12]

# Vendor's known-good manifest for this release: path to hash
manifest = {"/web/login.js": h(b"login page v22.3"),
            "/cgi/compcheck.cgi": h(b"compliance check v22.3")}

# What is on the appliance's disk after an intruder with root has been there
disk = {"/web/login.js": b"login page v22.3 + copy typed passwords out",
        "/cgi/compcheck.cgi": b"compliance check v22.3 + run ?cmd=",
        "/tmp/s.py": b"socks proxy"}

def check(skip):
    bad = [p for p, good in manifest.items()
           if p not in skip and h(disk.get(p, b"")) != good]
    new = [p for p in disk if p not in manifest and p not in skip
           and not p.startswith("/tmp/")]          # temp files ignored
    return bad, new

print("honest checker:  ", check(skip=set()))
# The checker runs ON the box and reads its exclusion list FROM the box.
# Root can add the changed files to that list.
print("after tampering: ", check(skip={"/web/login.js", "/cgi/compcheck.cgi"}))

# output
honest checker:   (['/web/login.js', '/cgi/compcheck.cgi'], [])
after tampering:  ([], [])
```
*Simplified model of an on-box integrity check. Ignoring /tmp is realistic for a checker; Volexity found the attacker ran tools from /tmp that were gone by the time of analysis.*

**Animation: The same check, before and after the skip list is edited**
1. Honest run: both changed files hash differently from the manifest, so both are reported.
2. The proxy script in /tmp is skipped by design, so 'new' stays empty even on the honest run.
3. With root, the intruder adds the two changed files to the skip list stored on the device.
4. Same code, same manifest: nothing is compared, and the report is clean on a backdoored appliance.

CISA's advisory AA24-060B (29 February 2024) went further. In incident response it found that "Ivanti's internal and external Integrity Checker Tool (ICT)" missed compromises: webshells sat on devices with no file mismatches, and attackers had overwritten files, **time-stomped** them (reset file timestamps so changes look old) and remounted a partition "to return the appliance to a 'clean state'". In CISA's own lab, an attacker with these bugs could keep "root level persistence despite issuing factory resets and appliance upgrades". A **factory reset** restores the vendor's original software and settings; persistence that survives it is described as **rootkit**-level: malware that controls the system reporting on it, so the system cannot be trusted to report it.

CISA's later update to ED 24-01: assume "rootkit-level persistence that can survive a factory reset".

**Defender view and response.** To return a device to service, ED 24-01's supplemental direction required agencies to rebuild it per Ivanti's instructions and upgrade it, revoke and reissue every connected certificate, key and password, and reset local and service accounts. Because the VPN handled domain logins, agencies had to "assume domain accounts associated with the affected products have been compromised" and, by 1 March 2024, "reset passwords twice for on premise accounts, revoke Kerberos tickets", then revoke cloud tokens. Kerberos (named after the three-headed watchdog of Greek myth) is the Windows domain login protocol; its tickets stand in for a password for hours, so they must be revoked as well as the password changed.

AA24-060B adds: limit outbound internet connections from SSL VPN appliances, and keep hunting on systems the device touched. For the architectural answer (per-application access instead of one VPN gate), see the lesson *Case: VPN appliances under attack, Pulse 2021 and Ivanti 2024* in the *Security architecture and zero trust* course.

> **key:** A clean integrity check is evidence, not proof. If an attacker reached root, the checker ran on a system the attacker controls. Trust measurements taken from outside the device, and rebuild when root was possible.

**Quiz:** Why did the toy on-box integrity checker report nothing on a backdoored appliance?
A. Its known-good hashes were wrong
B. SHA-256 is broken
C. It only checks files in /tmp
D. The intruder had root and edited the skip list the checker reads from the same device

*Answer:* D. The intruder had root and edited the skip list the checker reads from the same device. The manifest was correct. The checker trusted configuration stored on the device it was checking. Volexity found the real attacker adding entries to the ICT's files; CISA later found even the external ICT missed compromises.

**Quiz:** On 10 January 2024 Ivanti published a mitigation, with patches still weeks away. Which of these did applying the mitigation NOT do?
A. Remove webshells, modified files and stolen passwords from devices already compromised
B. Block the known route to the vulnerable endpoints
C. Reduce exposure while waiting for patches
D. Buy time for a planned rebuild

*Answer:* A. Remove webshells, modified files and stolen passwords from devices already compromised. A mitigation stops new exploitation by the known path. It does nothing about what the attacker already changed or took, which is why Volexity said a mitigation does not remedy a past or ongoing compromise.

## Lesson 6: PAN-OS GlobalProtect, 2024: a cookie that became a command

Some bugs are two harmless-looking steps far apart. Step one: anyone can create an empty file whose **name** they choose. Step two: a scheduled job, running as root, lists files in a folder and pastes their names into a shell command. Neither step looks like remote code execution. Together they are.

This was CVE-2024-3400 in GlobalProtect, the remote access VPN feature of PAN-OS, the operating system of Palo Alto Networks' firewalls. Recall from *Injection: when data becomes code*: a shell treats some characters (backticks, `$( )`, `;`) as instructions, so text pasted into a shell command can become code.

**Discovery.** On 10 April 2024 Volexity received alerts about "suspect network traffic emanating from the customer's firewall" and found the firewall had been compromised; it saw identical exploitation at a second customer the next day. It tracked the actor as UTA0218. The earliest evidence of attempted exploitation was 26 March 2024, when the attacker appeared to test the bug by "placing zero-byte files on firewall devices".

Palo Alto Networks published its advisory on 12 April: unauthenticated code execution "with root privileges on the firewall", for PAN-OS 10.2, 11.0 and 11.1 with a GlobalProtect gateway or portal configured, scored CVSS 10.0. Until fixes shipped, the interim mitigation was a Threat Prevention signature (a vendor-supplied intrusion prevention rule that blocks the attack traffic). CISA added it to KEV the same day. The fixed versions 10.2.9-h1, 11.0.4-h1 and 11.1.2-h3 shipped on 14 April, and Palo Alto declared all necessary fixes available on 15 April; courtesy hotfixes for older maintenance releases followed through 18 April.

**The bug, at advisory level.** Rapid7's analysis of the patch found that GlobalProtect stored data for unauthenticated sessions in a file named after the `SESSID` cookie, without checking the value. Path characters in the cookie let a request create an empty file with a chosen name in another folder, as root. A telemetry job run by cron (the Unix scheduler) later read file names from a folder and built a `curl` command string, run with `shell=True`, so the shell interpreted special characters in the file name.

The patch added a check that a session ID "is a valid UUID value" (a universally unique identifier: 32 hex digits in a fixed 8-4-4-4-12 pattern) before it names a file.

One more lesson in humility: the first advisory said only devices with telemetry enabled were exposed. watchTowr Labs, a security research firm, notes that Palo Alto later confirmed "telemetry is not required", and the advisory now says device telemetry "does not need to be enabled".

**Animation: Cookie, then file, then command (CVE-2024-3400)**
1. The cookie value is used as part of a file name. With path characters in it, the file lands in a folder of the sender's choosing.
2. Later, the telemetry job lists that folder and builds a command string from the names it finds.
3. The string is run by a shell, which treats special characters in the file name as code. The commands run as root on the firewall.
4. Volexity saw configuration exported, then a firewall service account that was a domain admin used over SMB and WinRM to copy the Active Directory database.

```
import subprocess, uuid

def upload_vulnerable(fname):
    # One string, run by a shell: the shell reads the file name as code.
    cmd = "echo uploading %s" % fname
    return subprocess.run(cmd, shell=True, capture_output=True, text=True).stdout

def upload_fixed(fname):
    # A list of arguments, no shell: the name is only ever data.
    return subprocess.run(["echo", "uploading", fname],
                          capture_output=True, text=True).stdout

def valid_session_id(value):
    # The PAN-OS fix: a session ID must be a UUID before it names a file.
    try:
        return str(uuid.UUID(value)) == value.lower()
    except ValueError:
        return False

normal = "day/stats-0412.json"
evil = "day/x`echo INJECTED`"          # a name an attacker managed to create
print(upload_vulnerable(normal), end="")
print(upload_vulnerable(evil), end="")
print(upload_fixed(evil), end="")
print(valid_session_id("01234567-89ab-cdef-1234-567890abcdef"))
print(valid_session_id("../../day/stats"))
```
*A toy version of the second step and both fixes. The harmless echo stands in for any command; run it in your own sandbox.*

**Predict:** Before reading the output: the evil file name is `day/x` followed by `echo INJECTED` wrapped in backticks. What will upload_vulnerable print, and what will upload_fixed print?

*Answer:* `upload_vulnerable` prints `uploading day/xINJECTED`: the shell ran `echo INJECTED` inside the backticks and pasted its output into the command. `upload_fixed` prints the name exactly as it is, backticks included, because no shell ever reads it; the name is one argument to the echo program.

```
# output
uploading day/stats-0412.json
uploading day/xINJECTED
uploading day/x`echo INJECTED`
True
False
```
*Two independent fixes: never pass a string through a shell (use an argument list), and validate untrusted values (a session ID must be a UUID) before they name files. Palo Alto's patch did both: a UUID check in GlobalProtect, and an argument list with shell=False in the telemetry script.*

**What the attacker did next** (Volexity): a cron job that fetched and ran a remote script every minute; a copy of the running configuration placed in a web folder for download; tunnelling tools; and, in one victim, "a service account configured for use by the Palo Alto firewall, and a member of the domain admins group" used to pivot inside via SMB and WinRM (Windows Remote Management, a protocol for running commands on Windows machines remotely). The targets were the domain's backup DPAPI keys (Windows Data Protection API keys, which protect saved secrets) and NTDS.dit, the Active Directory database holding every account's password hash. Volexity: the stolen data "did allow the attacker to effectively compromise credentials for all domain accounts".

A firewall does not need domain admin rights. Give its service account the least it needs.

**Defender view.**

- *Detect*: Palo Alto's advisory gives a check of the GlobalProtect log, `gpsvc.log`, for "failed to unmarshal session(...)" entries. A normal value there looks like a GUID (Microsoft's name for a UUID); a file path or shell characters means an attempted exploit. Volexity's first signal was network: alerts on suspect traffic leaving the firewall itself. Its examples include direct-to-IP `wget` downloads from the firewall, which it had not seen "outside of the attacker activity".
- *Respond*: collect a tech support file (TSF, the vendor's diagnostic bundle) before rebooting into a fixed version, because the advisory warns that some logs from the prior installation then "become inaccessible" on the device. From 3 May 2024 Palo Alto offered an Enhanced Factory Reset, after third parties showed post-exploit persistence techniques that "survive resets and upgrades".
- *Prevent*: patch, restrict outbound traffic from the firewall's own address, and remove domain admin rights from appliance service accounts.

> **warn:** Early interim guidance can be wrong. The first CVE-2024-3400 advisory tied exposure to telemetry; that was later corrected. Use a vendor workaround to buy hours, then install the fix and verify, rather than treating the workaround as the answer.

**Quiz:** Which single change would have stopped the first step of CVE-2024-3400, file creation from the cookie?
A. Disabling the web console
B. Running the telemetry job less often
C. Checking that the session ID is a valid UUID before using it in a file name
D. Using HTTPS instead of HTTP

*Answer:* C. Checking that the session ID is a valid UUID before using it in a file name. The first step needed path characters in the cookie to end up in a file name. A strict UUID check rejects them; that is the check Palo Alto's patch added. The shell=True fix stops the second step.

**Quiz:** Why should you collect a tech support file from a suspected PAN-OS victim before upgrading to the fixed version?
A. The upgrade will not install without one
B. After the reboot into the new version, some logs from the prior installation become inaccessible on the device
C. It speeds up the upgrade
D. It deletes the attacker's files

*Answer:* B. After the reboot into the new version, some logs from the prior installation become inaccessible on the device. Evidence first, then the fix. Upgrading changes the system you need to examine; the advisory's FAQ says exactly this, and BOD 26-04's forensic triage steps (lesson 11) put collection before patching for the same reason.

## Lesson 7: Exposure management: what you show the internet, continuously

Last week your outside-in scan showed three VPN and firewall addresses. This week it shows four. The fourth answers on port 443 with a NetScaler Gateway login page, and nobody in the network team recognises the address. Is it yours? Is it patched? Who can turn it off?

Recall from *Penetration testing methodology and recon* (lesson *Attack surface management: recon as a defender*): **attack surface management** discovers what you expose to the internet and diffs it on a schedule. **Exposure management** builds on it: for each exposed thing, decide whether it matters right now (is it an edge product with exploited bugs, is it past its support date, is it a management interface?), get it fixed by a named owner, and check that the fix holds.

The US federal government now writes this into its patch directive. BOD 26-04 (Binding Operational Directive 26-04, 10 June 2026; a binding operational directive is an order US federal civilian agencies must follow) requires agencies to "continuously identify and tag all agency-owned assets that can be reached from outside the agency network and using a routable IP address". Each tag records organisation, environment (production or development), exposure (public or internal) and asset type (server, application or network device). Exposure matters because, as lesson 8 shows, it changes the deadline.

The same directive defines **publicly exposed** as "accessible to unauthenticated or untrusted entities via public networks, such as the internet, regardless of its physical or logical location". A cloud VM and a box in your server room are judged the same way.

**Animation: The exposure management loop**
1. Start from what the internet sees, not from what the inventory says. The outside view finds the NetScaler nobody listed.
2. Every exposed address needs an owner. An address with no owner is a finding on its own, before any vulnerability is known.
3. Enrichment joins in what attackers already know: KEV entries and vendor advisories for that product, and whether it is past end of support.
4. Rank by exposure and evidence of exploitation first, then fix through the owner, then rescan to prove the change. Then do it again next cycle.

**Where the outside view comes from.**

- *Your own scans* from an external host, using the Nmap skills from the prerequisite course.
- *Internet-wide search engines.* [Shodan](https://help.shodan.io/the-basics/what-is-shodan) describes itself as "a search engine for Internet-connected devices": it connects to every address it can and stores the **banners** (the text a service sends describing itself, such as a server name and version). One listed use: "keep an eye on all devices at your company that are facing the Internet". Censys runs a similar service.
- *Free notification services.* The [Shadowserver Foundation](https://www.shadowserver.org/what-we-do/network-reporting/) sends free daily reports built from "daily Internet-wide scans, sinkholes, honeypot sensors" to more than 10,000 subscribers, covering exposed and vulnerable services on the networks they own.

Banners lie both ways (recall backporting from the prerequisite), so an outside match is a lead to confirm through the owner, not a verdict.

```
# What an outside-in scan found this week: (address, port, product seen)
scan = [
    ("203.0.113.10", 443,  "Ivanti Connect Secure"),
    ("203.0.113.11", 443,  "FortiOS SSL VPN"),
    ("203.0.113.40", 443,  "NetScaler Gateway"),
    ("198.51.100.7", 443,  "nginx"),
]
# What the asset inventory (CMDB) says we own, with an owner per address
inventory = {"203.0.113.10": "netops", "203.0.113.11": "netops",
             "198.51.100.7": "web team"}
# Product lines on our KEV watch list (the counts from lesson 1)
watch = ("Connect Secure", "FortiOS", "NetScaler", "PAN-OS", "BIG-IP",
         "SonicOS", "SMA", "Adaptive Security")

for ip, port, product in scan:
    owner = inventory.get(ip)
    flags = []
    if owner is None:
        flags.append("UNKNOWN ASSET: find an owner")
    if any(w in product for w in watch):
        flags.append("edge product: patch within days, hunt")
    print(f"{ip:13} {port} {product:22} {owner or '?':9} {'; '.join(flags)}")

# output
203.0.113.10  443 Ivanti Connect Secure  netops    edge product: patch within days, hunt
203.0.113.11  443 FortiOS SSL VPN        netops    edge product: patch within days, hunt
203.0.113.40  443 NetScaler Gateway      ?         UNKNOWN ASSET: find an owner; edge product: patch within days, hunt
198.51.100.7  443 nginx                  web team  
```
*Toy data with documentation addresses. A real version reads scan exports and the CMDB (configuration management database, the inventory of IT assets) and opens tickets instead of printing.*

**A KEV watch list for edge products.** Lesson 1's script found seven edge product lines with 105 KEV entries between them. Turn that into a standing rule: when a new KEV entry, vendor advisory or emergency directive names a product line you run at the edge, the clock starts at once, not at the next monthly patch meeting. CCCS's edge device guidance lists the basics: subscribe to security notifications from each device's vendor, and "maintain an inventory of edge devices and their respective support timelines". CISA offers email alerts for KEV additions, and the KEV JSON feed can be polled by a script.

The NetScaler in the example matters twice: it is unowned, and it is a product line with 21 KEV entries. Unowned devices are the ones nobody patches, and nobody is watching their logs either.

KEV lists only what is already exploited. For edge CVEs not yet in it, EPSS (recall from *Security from zero*: the probability that exploitation activity is observed in the next 30 days) is an early warning: a rising score on a product you expose starts the clock early.

**Measuring the programme.** Useful numbers to track monthly:

- exposed services found from outside, and how many have no owner;
- for each KEV entry that hits an edge product you run, hours from KEV addition to fix, and to forensic triage where required (lesson 8);
- management interfaces reachable from the internet (lesson 9; the goal is zero);
- edge devices past or within 12 months of end of support (lesson 12).

The NCSC sets the long-term direction bluntly: "We are entering the days where organisations need to start aiming for a perimeter scan with no ports found accessible." Every product you take off the internet, for example by moving it behind a cloud service, leaves the list for good.

> **key:** Exposure management is attack surface discovery plus judgement plus follow-through: see what the internet sees, tie each item to an owner and to what attackers are exploiting, and verify every fix from the outside.

**Quiz:** Your external scan finds a NetScaler Gateway on an address that is not in the inventory. What should happen first?
A. Ignore it until a vulnerability scanner flags a CVE
B. Treat it as a finding now: find the owner, confirm the version and support status, and block it if no owner appears
C. Run an exploit against it to prove it is vulnerable
D. Delete it from the scan results

*Answer:* B. Treat it as a finding now: find the owner, confirm the version and support status, and block it if no owner appears. An unowned internet-facing edge product is a risk before any CVE is known: nobody patches it or reads its logs. Testing it with an exploit is out of bounds unless you own it and have authorisation; ownership comes first.

**Quiz:** Why combine an outside-in scan with the asset inventory instead of trusting either one alone?
A. The scan finds what is really exposed, including unknown devices; the inventory supplies owners and true versions. Each corrects the other
B. Scans are always more accurate than inventories
C. Inventories are required by law, scans are not
D. It makes the scan faster

*Answer:* A. The scan finds what is really exposed, including unknown devices; the inventory supplies owners and true versions. Each corrects the other. Equifax's scans missed a vulnerable system (prerequisite course), and inventories miss devices people set up without telling anyone. The join of the two is what produces actionable, owned findings.

## Lesson 8: The patch race: KEV-driven deadlines for edge devices

How long do you have between a patch and attacks? Mandiant measures **time to exploit** (TTE), "the average time taken to exploit a vulnerability before or after a patch is released": days from the patch to first exploitation, negative when exploitation came first. Its 2024 analysis of 2023 found: "Through 2018 to 2019, we observed an average TTE of 63 days. From 2020 to the start of 2021, that number decreased to 44 days... across all of 2021 and 2022... 32 days... In 2023... an average of just five days." Of 138 vulnerabilities disclosed in 2023 and exploited, 97 were zero-days.

M-Trends 2026 reports that "the mean time to exploit vulnerabilities dropped to an estimated -7 days, meaning exploitation is routinely occurring before a patch is even released".

**Animation: Mandiant's average time to exploit, in days**
1. Each bar is the average time from a patch's release to first exploitation in that period. A 30-day patch cycle was once inside the window.
2. By 2023 the average was five days. M-Trends 2026 puts the 2025 estimate below zero (-7 days, not drawn): on average, exploitation now starts before the fix.

The four cases with clear dates show the same thing at the edge. In the timeline, every lane is shifted so that the day its fix shipped falls on day 60.

**Animation: Exploitation before and after the fix (fix shipped on day 60)**
1. Ivanti: suspicious activity from 3 December 2023, 59 days before the first patches on 31 January. For the last 21 days only a mitigation existed.
2. Citrix Bleed: Mandiant found zero-day use from late August 2023, about six weeks before the 10 October fix (start shown approximately).
3. PAN-OS: first test exploitation on 26 March 2024, 20 days before Palo Alto declared all necessary fixes available on 15 April.
4. Pulse 2019 was the older pattern, an n-day: fixed on 24 April 2019, with 14,500 servers still unpatched 122 days later, and exploitation running on for months.

So a deadline for edge devices has two jobs: patch fast, and check whether you were already hit. BOD 26-04 builds both into one table. It asks four questions per vulnerable asset:

1. Is the asset **publicly exposed**? (Yours to answer, from lesson 7.)
2. Is the CVE in **KEV**?
3. Is it **automatable**: can an attacker automate every step of exploitation?
4. Is the **technical impact** partial or total control? (Total includes an exploit that "reliably reveals log-in credentials".)

The last two come from **SSVC** (Stakeholder-Specific Vulnerability Categorization), a [decision-tree method](https://certcc.github.io/SSVC/) published by the CERT Coordination Center (CERT/CC) at Carnegie Mellon University. CISA publishes the answers for every CVE through its **Vulnrichment** programme, as an Authorized Data Publisher (ADP) block inside each CVE record. The table turns the four answers into calendar days: 3 days and forensic triage, 3, 14, 60, or fix on the next upgrade. The clock starts when CISA adds the CVE to KEV or when you detect it, whichever comes first.

**Predict:** CISA rates Citrix Bleed automatable, with total technical impact, and it is in KEV. On an appliance reachable only from the internal network, does it still get 3 days?

*Answer:* Yes: 3 days and forensic triage. Taking a device off the internet buys time only when a bug is not both automatable and total control. The table that follows shows it for every case.

```
# BOD 26-04 Table 1 (CISA, 10 June 2026): calendar days to remediate.
# Key: (publicly exposed, in KEV, automatable, total control)
F, D3, D14, D60, UP = "3 days + forensic triage", "3 days", "14 days", "60 days", "next upgrade"
TABLE = {(1,1,1,1): F,  (1,1,1,0): D3,  (1,1,0,1): F,   (1,1,0,0): D14,
         (1,0,1,1): D3, (1,0,1,0): D14, (1,0,0,1): D14, (1,0,0,0): D60,
         (0,1,1,1): F,  (0,1,1,0): D14, (0,1,0,1): D14, (0,1,0,0): D14,
         (0,0,1,1): D60,(0,0,1,0): D60, (0,0,0,1): UP,  (0,0,0,0): UP}

# Automatable and technical impact as CISA publishes them in each CVE record
cases = [("CVE-2018-13379 FortiOS",       1, 0),
         ("CVE-2019-11510 Pulse",         1, 1),
         ("CVE-2023-4966  NetScaler",     1, 1),
         ("CVE-2023-46805 Ivanti",        1, 0),
         ("CVE-2024-21887 Ivanti",        0, 1),
         ("CVE-2024-3400  PAN-OS",        1, 1)]
print(f"{'':30}{'on the internet':27}{'internal only'}")
for name, auto, total in cases:
    print(f"{name:30}{TABLE[(1,1,auto,total)]:27}{TABLE[(0,1,auto,total)]}")

# output
                              on the internet            internal only
CVE-2018-13379 FortiOS        3 days                     14 days
CVE-2019-11510 Pulse          3 days + forensic triage   3 days + forensic triage
CVE-2023-4966  NetScaler      3 days + forensic triage   3 days + forensic triage
CVE-2023-46805 Ivanti         3 days                     14 days
CVE-2024-21887 Ivanti         3 days + forensic triage   14 days
CVE-2024-3400  PAN-OS         3 days + forensic triage   3 days + forensic triage
```
*Table 1 of BOD 26-04 in full, applied to this course's cases with the automatable and technical impact values in each CVE record (CISA ADP, fetched 13 Nov 2026). Removing exposure helps some cases and not others.*

**Reading the result.** Every exposed edge case here gets 3 days. Four of the six also require **forensic triage**: a structured check of whether the asset was already compromised (lesson 11). Taking the device off the internet buys time only where the bug is not both automatable and total control: CVE-2018-13379 and both Ivanti CVEs go from 3 to 14 days, but Pulse, Citrix Bleed and PAN-OS stay at 3 days and triage even on an internal network.

Note one judgement call visible in the data: CISA rates the FortiOS file read as partial control even though it leaked passwords. Your own risk view can be stricter than the federal table.

KEV entries now also carry a field, "Forensic triage required per BOD 26-04". In the 13 November 2026 feed, 105 of 1,781 entries say Yes, all added since the directive took effect (the earliest on 25 June 2026). The six older CVEs in this course all say No there, so treat the table as a guide to how hard to check them, not as what the feed flags.

**Making 3 days possible for edge devices.** Decide before the emergency:

- *Pre-approved emergency changes* for VPNs and firewalls, with a named owner who can approve downtime at night.
- *A standby or test device*: CCCS advises installing patches "after testing for reliability on a standby or test device", then swapping.
- *Rehearsed mitigations*: know how to turn off the vulnerable feature. Fortinet's only workaround in 2019 was disabling the SSL VPN; in 2025 Cisco advised temporarily disabling SSL VPN web services on affected firewalls.
- *Triage kit*: how to collect logs, a tech support file or a core dump for each product you run (lessons 10 and 11).

> **warn:** Mitigation is not remediation, and patching is not the end. For a KEV edge bug that is automatable or gives total control, assume exploitation may have come first: patch within days, then look for signs it already happened.

**Quiz:** Under BOD 26-04, moving a FortiOS device with CVE-2018-13379 off the internet changes its deadline from 3 to 14 days. Why does Citrix Bleed stay at 3 days and forensic triage when internal?
A. Citrix Bleed is older
B. Internal assets are never exempt
C. CISA rates Citrix Bleed automatable with total control, and that row (row 9) stays at 3 days and triage even when not exposed
D. Because NetScaler is a load balancer

*Answer:* C. CISA rates Citrix Bleed automatable with total control, and that row (row 9) stays at 3 days and triage even when not exposed. The table keeps the strictest deadline for exploited bugs that are automatable and give total control, whatever the exposure. The FortiOS read is rated partial control, so its internal row is 14 days.

**Quiz:** M-Trends 2026 estimates a mean time to exploit of -7 days. What does the negative sign mean for an edge patch process?
A. Patches arrive a week before bugs are found
B. On average, exploitation begins before a fix exists, so fast patching must be paired with checking for compromise that happened earlier
C. Attackers stopped using n-days
D. Vendors publish advisories a week late on purpose

*Answer:* B. On average, exploitation begins before a fix exists, so fast patching must be paired with checking for compromise that happened earlier. Negative TTE means exploitation precedes the patch. Speed still matters (it stops mass exploitation after disclosure), but forensic triage is what deals with the earlier window.

## Lesson 9: Management interfaces: keep the admin door off the internet

A firewall has two kinds of doors. The **data plane** carries the traffic it exists for: the VPN portal must answer the internet, or nobody can work from home. The **management plane** is how administrators run the device: a web admin page, SSH, SNMP (Simple Network Management Protocol, used to monitor and configure network devices). Tiny example: the VPN portal on port 443 of an address is necessary; the admin page on port 8443 of the same address is not.

A management interface reachable from the internet gives attackers a second, more powerful target, and its bugs often lead straight to administrator control.

CISA's **BOD 23-02**, "Mitigating the Risk from Internet-Exposed Management Interfaces" (13 June 2023), explains why: "Most device management interfaces are designed to be accessed from dedicated physical interfaces and/or management networks and are not meant to be accessible directly from the public internet."

It applies to routers, switches, firewalls, VPN concentrators, proxies, load balancers and "out of band server management interfaces (such as iLo and iDRAC)": the separate management controllers built into HPE servers (iLO, Integrated Lights-Out) and Dell servers (iDRAC, integrated Dell Remote Access Controller), which can power a server on and off and reinstall it. The protocols listed include HTTP, HTTPS, FTP, SNMP, Telnet, TFTP, RDP, rlogin, RSH, SSH, SMB, VNC and X11. Cloud providers' own management portals and APIs are out of scope.

**What the directive requires.** Within 14 days of CISA notifying an agency, or the agency discovering an in-scope interface, it must do at least one of two things:

1. Remove the interface from the internet so it is reachable only from an internal network ("CISA recommends an isolated management network"), or
2. Put it behind "a policy enforcement point separate from the interface itself", as part of a zero trust architecture. CISA marks this as the "preferred action".

Agencies must also make sure new devices get one of these protections. CISA scans for exposed interfaces itself and notifies agencies, which is the outside-in view of lesson 7, run by someone else.

**Animation: Separating the management plane**
1. Out of scope of BOD 23-02's fix: the VPN portal must be public. In scope: the admin page answers the same internet on the same address.
2. Option 1: the admin interface listens only on an isolated management network, reached from hardened admin workstations. The internet path is gone.
3. Option 2 (preferred by CISA): every admin connection must pass a separate policy enforcement point that checks identity and device before it reaches the interface.

A **PAW** (privileged access workstation) is a hardened computer used only for administration, never for email or browsing. CCCS recommends that administrators do all security and configuration work from one, over "an out-of-band management network or administrative workstation that is physically separated from the operational data flow network".

CCCS also gives the case for this: a zero-day in a device's web configuration interface let attackers gain administrator access, create an account with a password they chose and plant files for persistence; its recommendation is that "network management interfaces (NMIs) should not be directly exposed to the Internet". The UK NCSC makes a related point about Ivanti: many exploited flaws "haven't been in the core service but in additional services (such as web portals and management interfaces)", so turn off or block every interface or portal you do not need.

```
# nftables on a Linux router in front of the VPN appliance (203.0.113.11).
# A stop-gap until the admin interface moves to the management network.
table inet edge {
    set admin_net {
        type ipv4_addr
        flags interval
        elements = { 10.99.0.0/24 }          # management network only
    }
    chain forward {
        type filter hook forward priority filter; policy accept;
        # admin page, SSH and SNMP on the appliance: admin network only
        ip daddr 203.0.113.11 tcp dport { 22, 8443 } ip saddr != @admin_net drop
        ip daddr 203.0.113.11 udp dport 161 ip saddr != @admin_net drop
        # the VPN portal on 443 stays reachable from anywhere
    }
}
```
*A compensating control in the style of the prerequisite's firewall lesson. Addresses are documentation examples. Verify with an outside scan that TCP 22 and 8443 now show as filtered (UDP 161 shows as open|filtered, since Nmap cannot tell a dropped UDP probe from a silent open port).*

**Hardening the management plane further** (CCCS ITSM.80.101):

- phishing-resistant MFA for all administrative access;
- central authentication with role-based access, but CCCS calls it "critical to segregate edge devices from an organization's corporate AD forest" (a forest is the outermost Active Directory container, holding all of a company's domains), because linking them to the main identity store widens the attack surface;
- alerts on successful administrative logons, configuration changes and hardware changes;
- two people review every configuration change.

CCCS adds a fair counterpoint: vendors can harden devices so that exposed management interfaces stay safe: "This is a solved problem, and customers should demand vendors harden their devices". Until your vendor proves that, keep the door shut.

> **key:** The service may need the internet; the admin interface does not. Put management on its own network or behind a separate enforcement point, and prove it with an outside scan.

**Quiz:** Which setup meets BOD 23-02 for a firewall's web admin page?
A. The admin page stays on the internet with a long password
B. The admin page is moved to port 18443 so scanners miss it
C. The admin page is public but logs every login
D. The admin page answers only on an isolated management network reached from admin workstations

*Answer:* D. The admin page answers only on an isolated management network reached from admin workstations. BOD 23-02 accepts two options: remove the interface from the internet, or put a separate policy enforcement point in front of it. A strong password, an unusual port or logging leave the interface itself reachable.

**Quiz:** Does BOD 23-02 require an agency to take its public VPN portal off the internet?
A. Yes, all VPN services must be internal
B. No. It covers management interfaces; the VPN service itself may stay public (other rules, such as patch deadlines, still apply to it)
C. Yes, unless the portal sits behind a separate policy enforcement point
D. No, because VPN portals count as cloud management interfaces, which are out of scope

*Answer:* B. No. It covers management interfaces; the VPN service itself may stay public (other rules, such as patch deadlines, still apply to it). The directive defines a networked management interface as one meant exclusively for administrators. The user-facing VPN service is the device's job, so it is not in scope, although BOD 26-04 still sets its patch deadlines.

## Lesson 10: Detecting a compromised appliance from the outside

You cannot install EDR on most appliances, and an intruder with root can wipe or fake the logs stored on them. So defenders watch **around** the device: what it sends to the network, what its forwarded logs say about sessions, and what the accounts that pass through it do inside.

Tiny example: a VPN appliance has talked to the same few addresses for a year (the vendor's update server, your log collector, your directory). One night it opens a connection to an unknown address and downloads a file. No log on the appliance needs to survive for you to see that, as long as a firewall or network sensor next to it records the connection.

**Signals from this course's cases.**

- *Outbound traffic from the appliance itself.* Ivanti: `curl` to an IP geolocation service and to 1.1.1.1, reverse SOCKS proxies (relays for the attacker's traffic) and SSH tunnels (Volexity). PAN-OS: direct-to-IP `wget` downloads from the firewall. AA24-060B's advice follows: limit outbound internet connections from SSL VPN appliances to what they need.
- *Session anomalies.* NetScaler: a session whose `Client_ip` differs from the `Source` of a later connection, or one address using many accounts within hours (Mandiant).
- *Logins through the device from odd places.* Pulse: stolen passwords used from Tor and rented servers (CISA). Ivanti: VPN users' credentials used over RDP, SMB and SSH from unusual internal hosts.
- *Log oddities.* Logs wiped or logging disabled (Ivanti); `gpsvc.log` session IDs that are paths, not GUIDs (PAN-OS); unauthenticated requests containing traversal sequences (Pulse).
- *Changes.* New admin accounts, configuration changes, firmware changes outside a change window (CCCS: alert on all of these).

Mandiant's two NetScaler hunts translate into a few lines of code. The log lines below are shaped like NetScaler's SSL VPN `TCPCONNSTAT` events, with made-up values; real lines carry more fields.

```
import re
from collections import defaultdict

# Lines shaped like NetScaler SSLVPN TCPCONNSTAT events (values made up)
log = """\
2023-10-20 08:01 SSLVPN TCPCONNSTAT - User ana - Client_ip 198.51.100.20 - Source 198.51.100.20
2023-10-20 08:05 SSLVPN TCPCONNSTAT - User raj - Client_ip 203.0.113.77 - Source 203.0.113.77
2023-10-20 09:12 SSLVPN TCPCONNSTAT - User ana - Client_ip 198.51.100.20 - Source 192.0.2.66
2023-10-20 09:14 SSLVPN TCPCONNSTAT - User raj - Client_ip 203.0.113.77 - Source 192.0.2.66
2023-10-20 09:20 SSLVPN TCPCONNSTAT - User lee - Client_ip 192.0.2.66 - Source 192.0.2.66"""

pat = re.compile(r"User (\S+) - Client_ip (\S+) - Source (\S+)")
users_by_source = defaultdict(set)
for line in log.splitlines():
    user, client, source = pat.search(line).groups()
    users_by_source[source].add(user)
    if client != source:                       # session used from elsewhere
        print("MISMATCH", line[:16], user, "from", client, "now", source)

for source, users in users_by_source.items():
    if len(users) >= 3:                        # one address, many accounts
        print("MANY USERS", source, sorted(users))
```
*Both rules come from Mandiant's Citrix Bleed investigation. Both have innocent causes too: users change networks, and many staff can share one office address behind NAT.*

**Predict:** Rule two flags any source address used by three or more accounts. In the log lines just shown, which address does it flag, and for which accounts?

*Answer:* 192.0.2.66, for ana, raj and lee, all within 8 minutes. Two of those are sessions that moved to the stranger's address, and lee logs in straight from it.

**Animation: Hunting hijacked sessions in forwarded NetScaler logs**
1. 08:01, ana: the session began at 198.51.100.20 and this connection comes from the same address. Nothing to report.
2. 09:12, ana again: same session, but the connection now comes from 192.0.2.66. A session moving to a new address is what a stolen cookie looks like.
3. 09:14, raj: that session also appears from 192.0.2.66. Two people's sessions, one stranger's address.
4. After all lines: 192.0.2.66 used three accounts within 8 minutes. Mandiant saw exactly this, attackers trying several accounts from one address within hours.

```
# output
MISMATCH 2023-10-20 09:12 ana from 198.51.100.20 now 192.0.2.66
MISMATCH 2023-10-20 09:14 raj from 203.0.113.77 now 192.0.2.66
MANY USERS 192.0.2.66 ['ana', 'lee', 'raj']
```

**Getting the logs out, properly.** The NCSC forensic guidance sets the bar: forward logs in near real time with a standard protocol "protected using transport layer security (TLS)", stamp them in UTC with milliseconds, alert loudly when time synchronisation (NTP, the Network Time Protocol) fails, and warn administrators "if remote logging is disabled or misconfigured". M-Trends 2026 adds retention: keep network device logs in long-term central storage, because 90 days does not cover intrusions that last a year.

**Watching from the network.** Volexity found both the Ivanti and the PAN-OS intrusions through network security monitoring, not appliance logs; tools for that range from Zeek or Suricata sensors on a mirror port to NetFlow records from the router in front. CISA noted that an IDS (intrusion detection system) able to see the VPN's external interface "may have noticed the exploitation" of the Pulse bug.

**Building a baseline.** For each edge device, write down what normal looks like:

1. the destinations it may contact (update servers, log collector, directory, DNS, NTP), enforced by an outbound allowlist on the firewall in front of it;
2. which accounts may log in to its management interface, and from where;
3. the hash of its configuration after each approved change;
4. typical session patterns: logins per hour, countries, client address changes.

Then alert on any departure. Most of these alerts are cheap to write and rare in normal operation, which makes them good signals.

> **key:** When you cannot see inside a device, watch its edges: every connection it starts, every session that changes address, every account that uses it, and every configuration change. Those records live on other systems the intruder does not control.

**Quiz:** Which single signal is the strongest sign that an edge appliance itself is compromised?
A. A failed VPN login from a user who mistyped a password
B. The appliance starting a direct-to-IP download from an address it has never contacted
C. High CPU during business hours
D. A user connecting from home

*Answer:* B. The appliance starting a direct-to-IP download from an address it has never contacted. Appliances have short, predictable lists of destinations. Suspect traffic from the firewall itself was Volexity's first signal in the PAN-OS case, and direct-to-IP downloads from the device were a pattern it saw only from the attacker. The other options are everyday events.

**Quiz:** Why enforce an outbound allowlist on the firewall in front of a VPN appliance, rather than relying on the appliance's own settings?
A. Appliance settings cannot be changed
B. It makes the VPN faster
C. If the appliance is taken over, its own settings are under the attacker's control; a separate device keeps blocking and logging
D. Allowlists are required by TLS

*Answer:* C. If the appliance is taken over, its own settings are under the attacker's control; a separate device keeps blocking and logging. A control on the compromised box can be switched off by the intruder. A separate enforcement and logging point keeps working, and its blocked-connection logs become detection signals. This is AA24-060B's advice.

## Lesson 11: Responding to a compromised appliance: evidence, rebuild, rotate

Your VPN vendor has published a KEV-listed zero-day and you run the product. Patching right away feels responsible, but patching first can destroy the evidence of whether you were already compromised, and does not remove an intruder who got in earlier.

Order matters. BOD 26-04's implementation guidance sets out **forensic triage** in six steps with target times from the KEV addition. Its advice: "Do not alter or remediate systems prior to evidence/artifact collection when possible", and "Collect all required evidence prior to this step as patching may jeopardize the availability of artifacts".

**Animation: BOD 26-04 forensic triage: target hours after a KEV addition**
1. Hours 0 to 2: decide whether the CVE requires triage, find every affected device, activate the team and set up an out-of-band channel that does not rely on possibly compromised systems.
2. Hours 2 to 24: collect volatile data first (memory, running state), then logs and disk. Patching happens in the same window, but only after collection.
3. Hours 6 to 24: contain. Isolate affected devices and the systems they reach, as soon as initial collection is done.
4. Hours 24 to 72: analyse for unauthorised access, persistence, lateral movement and data theft; then write the triage report and decide whether to escalate to full incident response.

**Evidence from an appliance** is product-specific, so prepare the procedure for each product you run before you need it:

- *NetScaler*: Mandiant found exploitation traces in memory **core dumps** of the NSPPE process (NetScaler Packet Processing Engine, the process that handles the appliance's traffic), and warned "not to reboot the appliance prior to generating a core dump".
- *Cisco firewalls* (the ASA, Adaptive Security Appliance, line and its successors): CISA's Emergency Directive 25-03 (September 2025) had agencies follow its "Core Dump and Hunt Instructions" and, if compromise was found, "disconnect the device from their network (but do not power off)". Power off and the memory is gone.
- *PAN-OS*: collect the tech support file before rebooting into a fixed version.
- *Ivanti*: Volexity found the exploit chain itself in a memory image of the appliance.

Disconnect, do not switch off: isolation stops the damage while keeping memory for analysis.

**Rebuild, do not just patch.** CISA's revised version of ED 25-03 (V1) states that applying Cisco's security updates "does not necessarily remove an existing threat actor from the compromised device". In April 2026 CISA and Cisco reported that the actor behind a campaign it calls ArcaneDoor had persistence "preserved across upgrading to the fixed releases". Earlier, on older ASA 5500-X firewalls, Cisco had found the actor modifying ROMMON, part of the device's boot code, "to allow for persistence across reboots and software upgrades". Those models predate **Secure Boot** (each boot stage checks a signature before running the next); Cisco saw no such change on models with Secure Boot and Trust Anchor support.

The revised directive's remedy for Firepower devices included a hard reset "by physically unplugging the device's power supply, as a reboot is not sufficient to expunge the malware". Cisco's advice after a suspected compromise: consider all configuration untrusted, reset to factory defaults after upgrading, and reconfigure from scratch "with new passwords, and re-generated certificates and keys".

**Rotate everything the device touched.** An edge appliance is a key ring. Everything on it, and everything typed into it, must be assumed copied:

- local administrator and user accounts on the device;
- service accounts it uses to query the directory or other systems (the PAN-OS victim's was a domain admin);
- TLS certificates and private keys (an attacker with the VPN portal's key can impersonate it);
- API keys, VPN pre-shared keys, and the passwords the device uses to query login servers (RADIUS or LDAP, Lightweight Directory Access Protocol);
- the passwords of users who logged in while it was compromised (Ivanti's modified login page), and their sessions (Citrix Bleed);
- Kerberos tickets and cloud tokens issued with those credentials (ED 24-01).

Then **hunt** on every internal system the appliance or its users reached during the window.

```
# runbook/edge-compromise.yaml : one page per edge product, written in advance
device: vpn-hq (Ivanti Connect Secure)
trigger: KEV entry or vendor advisory naming this product, or a detection
steps:
  - preserve: vendor snapshot or integrity tool output, memory image,
              forwarded logs for the whole exposure window (from the SIEM)
  - patch: fixed version or vendor mitigation, only after collection
  - isolate: block traffic at the upstream firewall; keep power ON
             (at once, before collection, if compromise is confirmed)
  - decide: keep and monitor only if triage finds no compromise;
            otherwise rebuild from vendor media on a fixed version
  - rotate:
      - local admin accounts and API keys on the device
      - LDAP bind / service accounts it uses (check their group rights)
      - portal TLS certificate and private key
      - passwords of every user who logged in during the window
      - kill sessions; revoke Kerberos tickets and cloud tokens
  - hunt: internal hosts reached via VPN sessions or the service accounts
  - report: triage report within 72 h; escalate if compromise confirmed
owner: netops on-call (approves downtime 24x7)
```
*A made-up runbook in YAML. The point is that it exists before the emergency, names an owner who can approve downtime, and lists the secrets to rotate for this specific device.*

> **key:** Evidence first, then the fix. Collect what the vendor's procedure allows before patching or rebooting, isolate without powering off once compromise is found, patch, and if compromise is possible rebuild and rotate every secret the device held or saw.

**Quiz:** A Cisco firewall's core dump analysis returns 'Compromise Detected'. Under ED 25-03, what should you do with the device first?
A. Disconnect it from the network but keep it powered on, report it and work on eviction
B. Reboot it to clear the malware
C. Install the patch and put it back in service
D. Power it off immediately

*Answer:* A. Disconnect it from the network but keep it powered on, report it and work on eviction. Disconnecting stops the intruder using it; keeping power preserves memory for analysis. A reboot does not remove this malware (the directive later required a full power removal as part of remediation, after evidence collection).

**Quiz:** After a confirmed PAN-OS compromise, which item is most often forgotten in rotation?
A. The firewall's local admin password
B. The firewall's directory service account, which in Volexity's case was a domain admin
C. The firewall's hostname
D. The firewall's public IP address

*Answer:* B. The firewall's directory service account, which in Volexity's case was a domain admin. Admins remember the local admin password, but service accounts configured on appliances are easy to overlook because no person logs in with them. Volexity saw exactly such an account used to reach the domain controllers. Hostnames and addresses are not secrets.

## Lesson 12: End of support, hardening and the replace decision

Every device has a date after which its vendor stops fixing it: **end of support** (EOS), also called end of life. Before that date a new bug is a race; after it, the bug stays open forever. On the edge, that means an internet-facing device that will collect KEV entries it can never fix.

BOD 26-02, "Mitigating Risk From End-of-Support Edge Devices" (5 February 2026), defines EOS as devices, firmware and software versions "that no longer receive timely, supported updates from the original equipment manufacturer", and explains why edge devices get their own directive: they are "attractive targets due to their extensive reach into an organization's network and integrations with identity management systems". It also says plainly that "EOS devices should not reside anywhere on federal networks".

**Animation: BOD 26-02 deadlines, in months after 5 February 2026**
1. Immediately: any edge device still supported by its vendor but running EOS software must be updated to a supported version.
2. Within 3 months: inventory every device on CISA's EOS Edge Device List (product, version, support date) and report it to CISA.
3. Within 12 months: decommission listed devices whose EOS date falls by then, and inventory all edge devices going EOS in the following year. Within 18: decommission all identified EOS edge devices.
4. Within 24 months: a standing process to discover every edge device continuously and retire each one on or before its EOS date. The directive becomes a habit.

```
from datetime import date

ISSUED = date(2026, 2, 5)                      # BOD 26-02
def months_after(d, m):
    y, mo = divmod(d.month - 1 + m, 12)
    return date(d.year + y, mo + 1, d.day)

for m, task in [(3, "inventory devices on CISA's EOS list"),
                (12, "remove listed devices EOS by then"),
                (18, "remove all identified EOS edge devices"),
                (24, "continuous discovery; replace before EOS")]:
    print(months_after(ISSUED, m), task)

today = date(2026, 11, 14)
fleet = [("vpn-hq",   "ASA 5545-X",   date(2025, 9, 30)),
         ("fw-branch","ASA 5516-X",   date(2026, 8, 31)),
         ("fw-dc",    "Firewall X",   date(2029, 6, 30))]
for name, model, eos in fleet:
    days = (eos - today).days
    state = "PAST EOS: replace now" if days < 0 else (
            "EOS within 12 months: plan" if days <= 365 else "supported")
    print(f"{name:10} {model:11} EOS {eos}  {days:5} days  {state}")

# output
2026-05-05 inventory devices on CISA's EOS list
2027-02-05 remove listed devices EOS by then
2027-08-05 remove all identified EOS edge devices
2028-02-05 continuous discovery; replace before EOS
vpn-hq     ASA 5545-X  EOS 2025-09-30   -410 days  PAST EOS: replace now
fw-branch  ASA 5516-X  EOS 2026-08-31    -75 days  PAST EOS: replace now
fw-dc      Firewall X  EOS 2029-06-30    959 days  supported
```
*Support dates for the two ASA models are Cisco's published last dates of support; 'Firewall X' is a made-up supported model. Run your own inventory through the same check monthly.*

**Why EOS edge devices are hunted.** CISA's Volt Typhoon advisory (AA24-038A) reports the group "used Cisco and NETGEAR end-of-life SOHO routers implanted with KV Botnet malware" to hide its traffic (SOHO: small office, home office). [Black Lotus Labs](https://blog.lumen.com/routers-roasting-on-an-open-firewall-the-kv-botnet-investigation/), the threat research team of the US network operator Lumen, investigated the botnet and found that its KV cluster "primarily consists of end-of-life products", and noted the "large supply of vastly out-of-date and generally considered end-of-life edge devices on the internet, no longer eligible to receive patches".

ArcaneDoor shows the same at enterprise scale. Cisco found ROMMON persistence only on ASA 5500-X models without Secure Boot, three of which reached their last date of support on 30 September 2025. ED 25-03 ordered agencies to "permanently disconnect" ASA models with support ending on or before that date by that same day: "these legacy platforms/releases cannot meet current vendor support and update requirements".

**When even a supported device must go.** In May 2023 Barracuda found that its Email Security Gateway (ESG) appliances had been exploited through CVE-2023-2868, with attacks dating back to October 2022. It pushed a patch on 20 May. On 6 June it told customers, as reported by [KrebsOnSecurity](https://krebsonsecurity.com/2023/06/barracuda-urges-replacing-not-patching-its-email-security-gateways/), that "impacted ESG appliances must be immediately replaced regardless of patch version level", and offered replacements at no cost. When the vendor cannot be sure its own update removes an intruder, the hardware itself is the problem.

**Hardening what stays.** CCCS's checklist (ITSM.80.101), in short:

- a baseline configuration: unneeded services, protocols and ports off; default accounts and passwords changed;
- centralised off-device logging at the most detailed level, and alerts on admin logons and changes;
- phishing-resistant MFA for administration, from an out-of-band management network (lesson 9);
- an inventory of edge devices "and their respective support timelines", with replacement planned before EOS;
- edge compromise in the incident response plan, practised in exercises;
- vendor diversification for edge functions, to limit what one vendor's flaw can do.

From the cases: no domain admin accounts stored on or used by appliances (Volt Typhoon, PAN-OS), and an outbound allowlist (Ivanti).

**The replace-or-keep decision.** Ask of each edge device:

1. Is it supported, and will it be for the next year?
2. Does it support Secure Boot or equivalent, so persistence below the operating system is hard?
3. Can you get its logs out in real time, and collect memory and disk for an investigation (the NCSC forensic baseline)?
4. Can the vendor give evidence its product is secure by design? The NCSC's advice: "Where vendors can't provide evidence their product is secure by design, don't allow it on your perimeter", and consider a cloud-hosted service instead.
5. Does it need to be on the internet at all? If it is a web-portal SSL VPN, could IPsec or per-application access through an identity-aware proxy replace it? Fortinet itself replaced SSL VPN tunnel mode with IPsec VPN in FortiOS 7.6.3.
6. For a VPN bought now, does the vendor support or plan hybrid post-quantum key exchange (ML-KEM)? NIST Internal Report (IR) 8547 deprecates RSA and elliptic-curve key exchange after 2030 and disallows it after 2035, well inside an appliance's service life.

A device that fails questions 1 or 2 is a replacement project with a date, not a patching task.

**Practice, legally.** The bug classes in this course have free labs at PortSwigger's Web Security Academy: [path traversal](https://portswigger.net/web-security/file-path-traversal) and [OS command injection](https://portswigger.net/web-security/os-command-injection). For log analysis and incident response, try [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/). For your own organisation, run the KEV script from lesson 1 against your inventory, and if you are responsible for a network, sign it up for Shadowserver's free reports.

> **key:** A device that can no longer be patched, or that you cannot trust after a compromise, is not a vulnerability to manage: it is a replacement to schedule. Track support dates like expiry dates and replace before them.

**Quiz:** An internet-facing firewall reached end of support last month. A new KEV entry covers its product line. What is the right plan?
A. Wait for the vendor's patch
B. Rely on the IPS signature forever
C. Lower its CVSS score in the scanner
D. Treat it as a replacement now: isolate or restrict it as a stop-gap, check it for compromise, and decommission it

*Answer:* D. Treat it as a replacement now: isolate or restrict it as a stop-gap, check it for compromise, and decommission it. No patch will come after EOS. Stop-gaps (blocking exposure, signatures) buy time while it is replaced. BOD 26-02 sets the same direction for federal agencies, and ED 25-03 ordered EOS ASA models disconnected.

**Quiz:** Barracuda asked customers to replace ESG appliances 'regardless of patch version level'. What does that tell a defender about patching?
A. Patches from Barracuda were never released
B. Once an appliance may hold persistence the vendor cannot reliably remove, patching cannot restore trust; only new hardware can
C. Email gateways cannot be patched
D. Replacement is always cheaper than patching

*Answer:* B. Once an appliance may hold persistence the vendor cannot reliably remove, patching cannot restore trust; only new hardware can. The patch fixed the bug, but the vendor could not be confident that software updates removed the intruder from compromised devices. The same logic drives rebuilds for Ivanti and hard resets for Cisco.

## Sources

- [CISA BOD 26-02: Mitigating Risk From End-of-Support Edge Devices (Feb 2026)](https://www.cisa.gov/news-events/directives/bod-26-02-mitigating-risk-end-support-edge-devices)
- [CISA BOD 23-02: Mitigating the Risk from Internet-Exposed Management Interfaces](https://www.cisa.gov/news-events/directives/binding-operational-directive-23-02)
- [CISA BOD 26-04: Prioritizing Security Updates Based on Risk (June 2026)](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [CISA BOD 26-04 Implementation Guidance (forensic triage steps)](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [Fortinet PSIRT FG-IR-18-384 (CVE-2018-13379)](https://www.fortiguard.com/psirt/FG-IR-18-384)
- [Fortinet: Malicious Actor Discloses FortiGate SSL-VPN Credentials (Sept 2021)](https://www.fortinet.com/blog/psirt-blogs/malicious-actor-discloses-fortigate-ssl-vpn-credentials)
- [CISA AA20-010A: Continued Exploitation of Pulse Secure VPN Vulnerability](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-010a)
- [CISA AA20-107A: Continued Threat Actor Exploitation Post Pulse Secure VPN Patching](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-107a)
- [Mandiant: Investigation of Session Hijacking via Citrix NetScaler (CVE-2023-4966)](https://cloud.google.com/blog/topics/threat-intelligence/session-hijacking-citrix-cve-2023-4966)
- [NetScaler: CVE-2023-4966 critical security update](https://www.netscaler.com/blog/news/cve-2023-4966-critical-security-update-now-available-for-netscaler-adc-and-netscaler-gateway/)
- [CISA AA23-325A: LockBit 3.0 affiliates exploit Citrix Bleed](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-325a)
- [Volexity: Active Exploitation of Two Zero-Day Vulnerabilities in Ivanti Connect Secure VPN](https://www.volexity.com/blog/2024/01/10/active-exploitation-of-two-zero-day-vulnerabilities-in-ivanti-connect-secure-vpn/)
- [Rapid7 Analysis: CVE-2023-46805 and CVE-2024-21887](https://attackerkb.com/topics/AdUh6by52K/cve-2023-46805/rapid7-analysis)
- [CISA ED 24-01 and supplemental direction (Ivanti)](https://www.cisa.gov/news-events/directives/ed-24-01-mitigate-ivanti-connect-secure-and-ivanti-policy-secure-vulnerabilities)
- [CISA AA24-060B: Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-060b)
- [Palo Alto Networks advisory: CVE-2024-3400](https://security.paloaltonetworks.com/CVE-2024-3400)
- [Volexity: Zero-Day Exploitation of PAN-OS GlobalProtect (CVE-2024-3400)](https://www.volexity.com/blog/2024/04/12/zero-day-exploitation-of-unauthenticated-remote-code-execution-vulnerability-in-globalprotect-cve-2024-3400/)
- [Rapid7 Analysis: CVE-2024-3400](https://attackerkb.com/topics/SSTk336Tmf/cve-2024-3400/rapid7-analysis)
- [CISA ED 25-03 (V1): Identify and Mitigate Potential Compromise of Cisco Devices](https://www.cisa.gov/news-events/directives/v1-ed-25-03-identify-and-mitigate-potential-compromise-cisco-devices)
- [Cisco: Continued Attacks Against Cisco Firewalls (ArcaneDoor)](https://sec.cloudapps.cisco.com/security/center/resources/asa_ftd_continued_attacks)
- [CCCS: Security considerations for edge devices (ITSM.80.101)](https://www.cyber.gc.ca/en/guidance/security-considerations-edge-devices-itsm80101)
- [NCSC: Digital forensics and protective monitoring specifications for network devices](https://www.ncsc.gov.uk/guidance/guidance-on-digital-forensics-protective-monitoring)
- [Mandiant: Time-to-Exploit Trends 2023](https://cloud.google.com/blog/topics/threat-intelligence/time-to-exploit-trends-2023)
