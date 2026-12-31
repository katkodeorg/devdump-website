# Server-side attacks: SSRF, deserialization, XXE and file handling

How attackers turn a server's own network position, credentials, parsers and disk against it. Covers SSRF and cloud metadata, XXE, deserialization, Log4Shell, path traversal, uploads and request smuggling.

Security · Core · 15 lessons · about 210 minutes · https://devdump.katkode.com/courses/server-side-web-attacks

Why it matters: The bug classes behind Capital One, Log4Shell and Equifax, and the egress and parsing controls that stop them.

Prerequisites: [Injection: when data becomes code](https://devdump.katkode.com/courses/injection-attacks.md), [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md)

## What you will learn

- Explain the confused deputy pattern behind SSRF, XXE, deserialization, traversal and upload bugs
- Trace the Capital One SSRF to metadata credentials, and explain how IMDSv2 tokens and the hop limit help
- Write outbound URL checks with allowlists, resolved-IP checks and pinned connections, and support them with egress rules
- Disable DTDs to stop XXE, and replace native deserialization with JSON plus a schema
- Explain Log4Shell from start to end, and name the fixed releases and the signals that show exploitation
- Join paths safely in Python, Node and Java, and store uploads by file signature, new name and location
- Describe request smuggling and the ProxyLogon attack chain at the concept level
- Choose logs and alerts that detect each class of server-side attack

## Lesson 1: The server as a confused deputy

A web server has things you do not. It sits **inside** the network. So it can reach databases, admin panels and other internal services that the internet cannot reach. It holds **credentials**: a database password, a cloud role, service accounts. It can read and write its own **disk**. And it runs **parsers** (code that turns bytes into structured data) for XML, images, serialized objects and log templates.

Every attack in this course works the same way. The attacker sends the server a *name*: a URL, a file name, a class name inside a blob of bytes, or a lookup inside a log line. The server then uses its own authority to act on that name. The attacker never touches the internal service, the file or the credentials directly. The server does it for them.

Norm Hardy named this pattern in a 1988 paper, [*The Confused Deputy*](http://cap-lore.com/CapTheory/ConfusedDeputy.html). Hardy was a computer scientist who worked on capability-based operating systems such as KeyKOS. In these systems, a program's authority comes from unforgeable tokens it holds, called capabilities.

The story happened at Tymshare, a timesharing company. A compiler had permission to write files in its own system directory, so it could record usage statistics. Users could also name a file to receive debugging output. One user named the billing file. The compiler wrote debugging output over the billing file. The operating system allowed the write because a program with permission to write there made the request.

A **deputy** acts on someone else's behalf. A deputy becomes **confused** when it cannot tell whose authority it uses: the caller's, or its own. Hardy's point was that the compiler code was correct. The code became wrong the moment it held authority from two sources at once.

**Animation: What the server can reach that the attacker cannot**
1. Normal use. A user talks to the web app; the app talks to the database. The firewall only lets the internet reach the web app.
2. The attacker cannot reach internal services directly: the network blocks them. This is the trust boundary the server sits on.
3. SSRF: the attacker hands the app a URL that names an internal admin panel. The app fetches it with its own network position.
4. Cloud metadata: the same trick aimed at the instance metadata service hands back the server's cloud credentials.
5. Path traversal and uploads: a file name or uploaded file makes the app read or write somewhere on its own disk it never meant to.
6. XXE, deserialization and Log4Shell: the bytes themselves tell a parser inside the app what to fetch or which code to run.

```
import os, pickle, urllib.request

FILES = "/srv/app/files"

def preview(url):        # SSRF: the user picks where the server connects
    return urllib.request.urlopen(url, timeout=5).read(500)

def download(name):      # path traversal: the user picks which file opens
    return open(os.path.join(FILES, name), "rb").read()

def restore(blob):       # deserialization: the bytes pick which code runs
    return pickle.loads(blob)
```
*Three ordinary-looking helpers. Each one lets input name something that the server then touches with its own authority. Later lessons fix each helper.*

This course builds on the two courses before it. In **injection** you saw data become code inside an interpreter (SQL, a shell, a template). In **access control** you saw that the server must check *who* is asking before it acts. Server-side attacks combine the two ideas. The interpreter is often a library that you did not know was an interpreter, such as an XML parser or a logger. And the access check passes because the request comes *from the server itself*.

The plan for the course:

- SSRF and cloud metadata (lessons 2 to 6)
- XML external entities (7)
- deserialization (8)
- Log4Shell (9 and 10)
- framework expression bugs at Equifax and Spring (11)
- path traversal (12)
- file uploads (13)
- request smuggling and ProxyLogon (14)
- a defence and detection map (15)

> **key:** The server's network, its cloud account and its own disk all trust the server. Some features let input choose *what the server touches*: a host, a path, a class or a lookup. Any such feature lends that trust to the attacker. Defence means taking the choice away, or shrinking what the server can touch.

**Quiz:** A PDF export feature renders a user-supplied HTML page on the server. The renderer also loads any images that the HTML references. Which confused-deputy risk does this feature create most directly?
A. Cross-site scripting in the user's browser
B. The server fetches image URLs the user chose, so the user can point it at internal hosts (SSRF)
C. SQL injection in the PDF library
D. None: PDFs are static files

*Answer:* B. The server fetches image URLs the user chose, so the user can point it at internal hosts (SSRF). The renderer fetches every URL that the HTML names, from the server's network position. That behavior is SSRF, through a feature that does not look like a URL fetcher. OWASP's SSRF cheat sheet gives user-supplied image URLs and webhooks as typical entry points. A document renderer that loads remote images follows the same pattern.

**Quiz:** In Hardy's story, what made the compiler a confused deputy?
A. The compiler used its own write permission to act on a file name chosen by the user
B. A buffer overflow in the compiler
C. The user stole the administrator's password
D. The billing file had no permissions at all

*Answer:* A. The compiler used its own write permission to act on a file name chosen by the user. The compiler held authority from two sources: the user's request and its own licence to write in its home directory. The compiler applied its own authority to a name that the user supplied. The code had no bug in the usual sense.

## Lesson 2: SSRF: making the server send your request

**SSRF** stands for **server-side request forgery**. The attacker *forges* a request, and the *server* sends it. The name contrasts with CSRF (cross-site request forgery), where the deputy is the victim's browser. In SSRF the deputy is your own server. So the request leaves from inside your network, with your server's address and credentials.

MITRE's weakness catalogue lists SSRF as CWE-918 (CWE: Common Weakness Enumeration, a numbered list of bug classes). SSRF is number 22 in the 2025 CWE Top 25. The OWASP Top 10:2025 folds SSRF into A01 Broken Access Control, because a confused deputy is an access-control failure.

A tiny example. A chat app shows a preview card when you paste a link. The server fetches the URL to read its title. You paste `http://10.0.0.5:8080/admin` instead of a news article. Now the server, not you, talks to an internal admin page.

Some features fetch URLs on the server. OWASP's SSRF cheat sheet names image import, webhooks and internal service calls. Link previews and renderers work the same way:

- **Avatar or image import**: you "paste an image URL", and the server downloads it.
- **Webhooks**: the user registers a callback URL, and the server calls it when events happen.
- **Link previews, PDF and document renderers, feed readers, "import from URL".**
- **Internal service calls** that include part of the user's input in the URL.

OWASP also warns that SSRF does not stop at HTTP. A client library may follow other schemes such as `file://`, `ftp://` or `gopher://`. Gopher is a pre-web document protocol. Its URLs let the caller write raw bytes to any port. That ability makes Gopher a favourite for reaching non-HTTP internal services.

```
# Python: VULNERABLE avatar import
from urllib.request import urlopen

def import_avatar(url):
    with urlopen(url, timeout=5) as r:      # any scheme, any host, any port
        return r.read(1_000_000)

# urlopen also speaks file:// so this reads a local file:
# import_avatar("file:///srv/app/config.ini")
```
*Tested with Python 3.15: urlopen reads file:// URLs, so the bug reads local files as well as internal web pages.*

```
// Node.js (18+, global fetch): VULNERABLE link preview with Express
app.get('/preview', async (req, res) => {
  const r = await fetch(req.query.url)      // any host, any port
  const html = await r.text()
  res.json({ title: html.match(/<title>(.*?)<\/title>/)?.[1] })
})
```
*Node's built-in fetch rejects file:// URLs (tested on Node 22). But the fetch still reaches any http or https host that the server can reach.*

**Animation: One request in, a different request out**
1. Normal use: the user asks for a preview of a public page, and the app fetches it from the internet.
2. The attacker submits an internal address instead. The firewall never sees a request from the attacker to the admin panel.
3. The app connects from inside the network. Many internal services trust any caller on the internal network or on localhost.
4. The admin page answers the server, and the app hands the response back to the attacker inside the preview. The firewall was never crossed.

Why do internal services trust the server? PortSwigger's Web Security Academy gives common reasons. (The Academy is free training from the makers of the Burp Suite testing proxy.) The reasons are:

- The access check lives in a front-end component, and a request from the server itself skips that component.
- The service allows admin access from `localhost` for recovery. Localhost is the machine's own loopback address, 127.0.0.1.
- The admin interface listens on a port that the internet cannot reach.

Often only the network around them protects internal systems, so they tend to have weaker authentication. The access-control course warned about the same broken assumption: *where a request comes from is not who sent it.*

In **blind SSRF**, the server makes the request but does not show you the response. Blind SSRF is still dangerous. The attacker can:

- learn which internal hosts and ports exist, from differences in timing and errors
- trigger internal endpoints that *act* on a simple GET
- sometimes reach code execution on back-end systems, as PortSwigger notes

Testers detect blind SSRF with **out-of-band** interaction. They submit a URL on a server they control. Then they watch for an incoming DNS lookup or HTTP request. Defenders can use the same idea in reverse. An outbound connection from your app to an unexpected host is the signal.

**Predict:** A webhook feature only ever replies "delivered" or "failed" and never shows the response body. A teammate says SSRF is therefore harmless here. What can an attacker still learn or do?

*Answer:* A lot. "Delivered" versus "failed" tells the attacker whether an internal host and port answer, and so does how long each reply takes. So the webhook becomes an **internal port scanner**.

The attacker can also **trigger** any internal endpoint that changes state on a GET or POST: restart a job, clear a cache, approve something. And the target may be a metadata service or another service that returns secrets. Then a later bug that leaks responses turns the blind SSRF into a full read.

Blind SSRF still needs the same fixes: restrict destinations and filter egress.

**Quiz:** Which input is the root cause in every SSRF?
A. A user-supplied value that decides the destination (scheme, host or port) of a request the server sends
B. Any HTTP request that contains a URL in its body
C. A missing CSRF token
D. An outdated TLS version

*Answer:* A. A user-supplied value that decides the destination (scheme, host or port) of a request the server sends. SSRF exists when user input controls where the server connects. A URL in a request body is harmless if the server never fetches it. And CSRF tokens protect browsers, not server-side fetches.

## Lesson 3: Why cloud metadata is the prize: Capital One 2019

Cloud virtual machines need to know about themselves: their ID, their network settings and, above all, the **credentials** for the cloud role attached to them. On Amazon Web Services (AWS), these facts come from the **Instance Metadata Service (IMDS)** on every EC2 instance. (EC2 is Elastic Compute Cloud, the AWS service for virtual machines.) IMDS answers plain HTTP at the **link-local** address `169.254.169.254`.

A link-local address comes from the 169.254.0.0/16 block. It is valid only on the local network link, and routers never forward it. On EC2, IMDS answers this address only for the instance itself.

AWS describes the design goal. Software does not hardcode keys on servers. Instead, it asks IMDS and receives **temporary, frequently rotated credentials** for the instance's IAM role. (IAM is Identity and Access Management, the AWS permission system.) That design is a good idea. But one HTTP GET from the right place returns working cloud keys. And an SSRF *is* a GET from the right place.

**Capital One, 2019.** Capital One, a large US bank, ran a web application firewall on EC2. A web application firewall (WAF) is a filter in front of web apps that blocks known attack patterns. Brian Krebs, a security journalist, cited a source in the investigation. According to Krebs, the WAF was ModSecurity, an open-source WAF. Its configuration was wrong, and an attacker could trick it into **relaying requests** to the metadata service.

The role attached to that WAF instance had far more permission than a firewall needs. The role could list and read files in the bank's S3 storage buckets (S3: Simple Storage Service).

Capital One says the access happened on **22 and 23 March 2019**. An outside researcher reported the configuration vulnerability through Capital One's responsible disclosure program on **17 July**. The bank confirmed the intrusion on **19 July**.

**Animation: Capital One 2019: from one relayed request to S3 data**
1. The attacker hid their address behind Tor (a network that relays traffic through volunteers' servers) and a VPN service (MIT case study, citing the FBI), then sent a request the misconfigured WAF would relay inward.
2. The WAF, acting as a confused deputy, forwarded the request to the metadata service on its own instance. IMDSv1 needs no token: any GET is answered.
3. IMDS returned temporary keys for the WAF's IAM role. They travelled back through the WAF to the attacker.
4. From the attacker's own machine, the keys worked against the S3 API: first a listing of buckets, which the role was allowed to see.
5. Then a sync copied the data out. The MIT case study, citing the FBI complaint, puts it at nearly 30 GB of credit application data.

**Impact.** Capital One gives these numbers for the people affected:

- about 100 million people in the US and about 6 million in Canada
- about 140,000 US Social Security numbers
- about 80,000 linked bank account numbers
- about 1 million Canadian Social Insurance Numbers

The attacker was a former Amazon Web Services employee. The FBI arrested them in July 2019. In August 2020, the [Office of the Comptroller of the Currency](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html) (OCC) fined Capital One USD 80 million. The OCC is a US bank regulator. The fine was for weak risk management of the bank's move to the cloud.

AWS gave a statement to Krebs: a misconfiguration of the WAF caused the intrusion, not the underlying infrastructure. Both things can be true. The bug was Capital One's, and the response from AWS (next lesson) changed how the metadata service works for everyone.

> **key:** Two failures made one breach. The SSRF (a WAF that relayed requests inward) gave a single credential read. The **over-permissioned role** (a firewall that could list and read every bucket) turned that read into 100 million records. Least privilege on the role would have made the same SSRF far less damaging.

> **warn:** "It is in a private subnet" does not protect a role's credentials. Temporary credentials from IMDS work from anywhere on the internet unless a policy restricts where they can be used. The attacker used them from their own machine.

**Defender view.** What could have caught this attack?

- **AWS CloudTrail** is the log of every AWS API call. CloudTrail records the `ListBuckets` and object reads made with the WAF role's keys, with the source IP address. A firewall role that calls S3 from an address outside AWS is a strong anomaly.
- **Amazon GuardDuty** is the managed threat detection service of AWS. Today it raises a [finding](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html) called `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. GuardDuty raises it when someone uses credentials created for an EC2 instance from an external IP address.
- **Data volume**: tens of gigabytes read by a role that normally reads nothing.

**Quiz:** Capital One's WAF role could list and read every bucket. Which single change would have limited the damage most, even if the SSRF still worked?
A. Moving the WAF to a different AWS region
B. Rotating the role's credentials every hour instead of every few hours
C. Giving the WAF role only the permissions a firewall needs, with no S3 read access
D. Encrypting the HTTP traffic between the WAF and IMDS

*Answer:* C. Giving the WAF role only the permissions a firewall needs, with no S3 read access. Least privilege bounds what stolen credentials can do. Faster rotation still leaves minutes to hours of valid keys. The region changes nothing. And IMDS traffic never leaves the instance, so encryption of that traffic would not stop a relayed request.

## Lesson 4: IMDSv2: session tokens, PUT and a hop limit of 1

In November 2019, four months after Capital One disclosed the breach, AWS released **IMDSv2**. Colm MacCarthaigh of AWS wrote it up. The original service, now called IMDSv1, is a plain request and response: any GET to the right path returns data.

IMDSv2 is **session-oriented**. The steps are:

1. Software opens a session with an HTTP **PUT** request.
2. IMDS gives back a secret **token**.
3. Software sends that token in a header on every GET.

The token lives from 1 second up to 6 hours (21,600 seconds). IMDS never stores the token, and the token only works on the instance that created it. When the instance requires tokens, IMDS answers **401 Unauthorized** to requests without a valid token.

```
# On the instance: open a session (PUT), then use the token (GET). From the AWS blog.
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl http://169.254.169.254/latest/meta-data/profile \
  -H "X-aws-ec2-metadata-token: $TOKEN"

# Require IMDSv2 on an existing instance and keep the hop limit at 1.
aws ec2 modify-instance-metadata-options --instance-id i-0123456789abcdef0 \
  --http-tokens required --http-put-response-hop-limit 1
```
*The instance ID is a placeholder. --http-tokens accepts optional or required; the hop limit accepts 1 to 64 (AWS CLI reference).*

The AWS blog names four kinds of bug that IMDSv2 aims to blunt. Each kind has its own layer of defence:

1. **Open WAFs** relay requests transparently. But AWS found that the vast majority of WAF products and misconfigurations do not pass HTTP **PUT**. No PUT, no token.
2. **Open reverse proxies** usually add an `X-Forwarded-For` header, which carries the original caller's IP address. IMDSv2 **refuses to issue a token** to any PUT that carries that header.
3. **SSRF bugs** often let the attacker choose only the URL, and sometimes headers too. A static secret header would stop the first kind. In AWS's analysis, a required PUT *and* token stop the vast majority.
4. **Instances misconfigured as routers, VPNs or NAT devices** (NAT: network address translation). IMDS sends the PUT response that carries the token with an IP **TTL of 1**, explained below.

**Animation: IMDSv1 versus IMDSv2 under SSRF**
1. Legitimate software on the instance opens a session with PUT and gets a token back.
2. It sends the token on each GET and receives the role credentials. Nothing changes for well-behaved software using a current AWS SDK.
3. An SSRF that only controls the URL makes the app send a plain GET with no token. With tokens required, IMDS answers 401.
4. An open reverse proxy tries the PUT but adds X-Forwarded-For, as proxies normally do. IMDSv2 refuses to issue a token.

**The hop limit.** Every IP packet carries a **TTL** (time to live). The TTL is a counter. Each router decrements the counter when it forwards the packet, and discards the packet when the counter reaches 0. The TTL exists so packets cannot circle forever in a routing loop. Normal packets start at a value like 64.

IMDSv2 sends the token response with TTL **1**. A process on the instance receives the response directly, so nothing decrements the TTL. Now suppose the instance acts as a router or NAT device for an attacker. To forward the packet onward, the instance must take the TTL to 0. So the instance drops the packet before it leaves. AWS calls this setting the **response hop limit**.

Containers on the instance sit one network hop further away. So AWS notes that some container setups need a bigger hop limit. A bigger hop limit is a trade-off, not a free setting.

**Animation: Why a TTL of 1 keeps the token on the instance**
1. IMDS sends the token response with TTL 1. A process on the same instance receives it without any forwarding hop.
2. An instance misconfigured as an open router tries to forward the response to an outside caller. Forwarding decrements TTL from 1 to 0.
3. A packet with TTL 0 is discarded. The token never reaches the attacker, even though every other defence was bypassed.

**Moving to v2.** By default, an instance accepts both versions. AWS recommends that you require v2. You can also set IMDSv2 as the account-level default for new instances in each Region, so new launches start safe. Two aids help:

- Amazon CloudWatch is the metrics and monitoring service of AWS. Its metric **MetadataNoToken** counts successful IMDSv1 calls on an instance. When the metric stays at zero through boot and normal work, you can require tokens safely. After that, **MetadataNoTokenRejected** counts v1 calls that IMDS refused. That count is both a breakage alarm and a possible attack signal.
- Credentials now carry the IAM condition key `ec2:RoleDelivery`: `1.0` for v1, `2.0` for v2. An IAM policy or an AWS Organizations service control policy can use this key. The policy can refuse API calls made with credentials that came from v1.

> **warn:** IMDSv2 is defence in depth, not a fix for SSRF. IMDSv2 does nothing once the attacker runs code on the instance, because code can send its own PUT. An SSRF that lets the attacker choose method and headers may also still reach IMDS. Fix the SSRF, restrict the role, and require v2.
> 
> Other clouds use a different guard. Google Cloud requires the header `Metadata-Flavor: Google`. Azure requires `Metadata: true` and rejects requests that carry X-Forwarded-For.

**Quiz:** An attacker has remote code execution on an EC2 instance. The instance requires IMDSv2 with a hop limit of 1. Can the attacker read the role credentials?
A. No: the token requirement blocks them
B. No: the TTL of 1 drops the token
C. Only if the instance has a public IP address
D. Yes: code on the instance can send its own PUT, receive the token directly and use it

*Answer:* D. Yes: code on the instance can send its own PUT, receive the token directly and use it. IMDSv2 protects against requests that something else relays: WAFs, proxies, SSRF, routers. Code that runs on the instance is exactly the legitimate client that IMDS exists to serve. So role permissions must still follow least privilege.

**Quiz:** Why does IMDSv2 refuse to issue a token to a PUT that carries an X-Forwarded-For header?
A. The header is how open reverse proxies normally mark relayed requests, so its presence means the request probably came from outside
B. The header makes the token too long
C. AWS SDKs never send any headers
D. It prevents IPv6 requests

*Answer:* A. The header is how open reverse proxies normally mark relayed requests, so its presence means the request probably came from outside. Reverse proxies add X-Forwarded-For to tell the back end who the original caller was. Legitimate local software has no reason to send the header. So the header is a cheap and reliable sign that something relayed the request.

## Lesson 5: Validating outbound URLs in code

OWASP's SSRF cheat sheet splits the problem into two cases.

**Case 1: the app only needs to reach known destinations**, such as a payment API or a partner's image server. Use an **allowlist**: an explicit list of permitted hosts. Reject everything else. Better still, do not accept a URL at all. Accept an identifier ("partner A"), and build the request yourself from a fixed scheme, host, port and path.

**Case 2: the app must reach arbitrary external hosts**, such as webhooks to customer servers. No allowlist is possible. So the app must block private and internal addresses, and it must check the resolved IP, not the name. The network must also support the check.

```
# Python: FIXED destination check (Case 1: allowlist plus public-IP check)
import ipaddress, socket
from urllib.parse import urlsplit

ALLOWED_HOSTS = {"images.partner.example"}

def check_destination(url, resolve=socket.getaddrinfo):
    parts = urlsplit(url)
    if parts.scheme != "https":
        raise ValueError("scheme not allowed")
    if parts.hostname not in ALLOWED_HOSTS:
        raise ValueError("host not on allowlist")
    ips = {info[4][0] for info in resolve(parts.hostname, 443)}
    for ip in ips:
        if not ipaddress.ip_address(ip).is_global:
            raise ValueError(f"{ip} is not a public address")
    return parts.hostname, sorted(ips)

# Then connect to one of the returned IPs (not a fresh DNS lookup), keep the
# hostname for TLS and the Host header, and turn off redirect following.
```
*Exact logic tested with Python 3.15 and a stubbed resolver. ipaddress.is_global is False for private, loopback, link-local and documentation ranges.*

**Animation: Tracing check_destination on four inputs**
1. A normal request. The scheme is https and the host is on the allowlist, so both early checks pass.
2. The name resolves to a public address, so the fetch may go ahead, pinned to that IP.
3. Same host but plain http: rejected before any DNS lookup. Fixing the scheme also rules out file:// and other schemes the client library might speak.
4. A host that is not on the list is rejected. The allowlist does the heavy lifting; the IP check is a second layer.
5. An allowed name that suddenly resolves to the metadata address (a hijacked or rebound DNS record) is still refused, because the check runs on the resolved IP.

**URL parser confusion.** A URL looks simple, but its grammar has corners: user information before an `@`, ports, fragments after `#`, percent-encoding and backslashes. Orange Tsai is a researcher at the security firm DEVCORE. At Black Hat USA 2017 (a major security conference), Tsai showed that libraries in popular languages disagree about which part is the host.

Your *validator* and your *HTTP client* may use different parsers. Then an attacker can craft one string that the validator reads as an allowed host. The client sends the same string somewhere else.

OWASP's cheat sheet gives one such string and the rules that follow from it:

- **Treat parser disagreement as a rejection.**
- Parse once.
- Build the outgoing request yourself from the parsed parts. Do not pass the original string on.

```
# The same string, two standard parsers (placeholder hosts):
#   "http://allowed.example\@other.example/x"
#
# Python 3.15  urllib.parse.urlsplit(u).hostname  ->  'other.example'
# Node 22      new URL(u).hostname                 ->  'allowed.example'
```
*Python takes everything after the @ as the host. Node follows the WHATWG URL Standard, which treats the backslash as a path separator. The fix, from OWASP: parse once, reject a URL whose host the parsers read differently, and build the request from the parsed parts.*

Two more traps defeat a correct-looking check:

- **Redirects.** The allowed host answers with a redirect to an internal address, and the HTTP client follows it. OWASP says: disable redirect following in the client. If you must follow redirects, run the full check again on every hop.
- **DNS rebinding.** You resolve the name and see a public IP. Then the client resolves the name again to connect. This time, the attacker's DNS server answers with a private IP. OWASP says: connect to the IP that you validated. Keep the original name only for the Host header and TLS certificate checks.

> **key:** Validate the *destination*, not the *string*. That means:
> 
> - a fixed scheme
> - an allowlisted host
> - a resolved IP, checked against private ranges
> - a connection pinned to that IP
> - no automatic redirects
> 
> Then assume that the check will one day fail, and limit what the network lets the server reach.

**Quiz:** A developer blocks SSRF by rejecting any URL whose text contains "169.254" or "localhost". Why is this check weak?
A. It is too slow for production
B. It blocks legitimate AWS API calls
C. Python cannot search strings for dots
D. A string check misses other spellings of the same address, DNS names that resolve to internal IPs, and redirects; the check must run on the resolved destination

*Answer:* D. A string check misses other spellings of the same address, DNS names that resolve to internal IPs, and redirects; the check must run on the resolved destination. Addresses have many textual forms. Any domain can point at an internal IP. And a public URL can redirect inward. OWASP's approach validates the resolved IP and pins the connection to that IP, on top of an allowlist where possible.

**Quiz:** Your validator uses Python's urlsplit. A separate Node service does the fetch, and it receives the original URL string. What is the most robust fix?
A. Add more characters to a denylist
B. Run both parsers and accept if either says the host is allowed
C. Have the validator pass on only the parsed, allowlisted host (or an ID) and let the fetcher build the URL itself from fixed parts
D. Lowercase the URL first

*Answer:* C. Have the validator pass on only the parsed, allowlisted host (or an ID) and let the fetcher build the URL itself from fixed parts. A URL string can cross a boundary, and a second parser then reads it again. The two parsers can disagree. If you pass structured, already-validated parts (or an identifier for an allowlisted destination), the second parse goes away entirely.

## Lesson 6: Egress filtering, isolation and detecting SSRF

Code checks fail. A new feature forgets the helper, a library follows a redirect, or a parser surprises you. So the second layer of defense is the network.

**Egress filtering** means control of *outbound* traffic (egress: traffic that goes out). Egress filtering is the opposite of the usual firewall job, which is to filter inbound connections. Take an app server that only needs a database and one partner API. That server should be *unable* to open a connection anywhere else.

OWASP recommends two things: define the legitimate flows at a firewall, and segregate the vulnerable application. Then only allowed routes exist.

**Animation: Putting the URL fetcher in a box**
1. Before: the app that fetches user URLs sits in the same network as everything else and can reach all of it, including the metadata address.
2. Step 1: move fetching into a separate fetcher service with no credentials and no route to internal subnets.
3. Step 2: all its outbound traffic goes through an egress proxy that allows only public destinations (or an allowlist) and logs every decision.
4. A forged request for an internal host or 169.254.169.254 is refused at the proxy, and the denial is a high-value log line for the security team.

Practical egress rules for server-side request risks:

- **Default deny outbound** from app subnets. Allow only the ports and destinations that each service needs.
- **Block the metadata address** from containers and processes that do not need cloud credentials. For example, use host firewall rules. Or require IMDSv2 with a hop limit of 1, so that containers cannot get a token.
- **Route required internet access through a proxy** that logs the destination host. Then you can answer "who called what" later.
- **Give fetchers nothing worth stealing**: no IAM role, no database password, no route to internal services.
- **Least privilege on cloud roles** limits what any stolen credential can do. This rule is the lesson from Capital One.

**How to detect SSRF.** These signals are worth collecting:

- **Egress proxy and firewall logs**: connections from web tiers to private ranges, to link-local addresses, or to unusual ports. Denials are the loudest signal you will get.
- **The metadata service is not in VPC Flow Logs.** Flow logs are records of IP traffic in a virtual private cloud (VPC). AWS documents that flow logs do not capture traffic to and from 169.254.169.254. Instead, use the **MetadataNoToken** and **MetadataNoTokenRejected** CloudWatch metrics, host-level monitoring, and the credential-use signals below.
- **Cloud audit logs**: CloudTrail calls made with an instance's role from an unexpected IP. Also GuardDuty's InstanceCredentialExfiltration findings.
- **WAF and app logs**: request parameters that contain URLs, especially with private or link-local addresses, unusual schemes or unusual ports. Also spikes in fetch errors and timeouts from probing.

**Predict:** Your team requires IMDSv2 everywhere. Next week, MetadataNoTokenRejected jumps from 0 to 400 on one web server. Name two very different explanations. What would you check to tell them apart?

*Answer:* 1. **Breakage**: a deploy shipped an old SDK, agent or script that still uses IMDSv1. Check what changed on that host (deploy history, package versions). Also check whether the calls come from a local process at boot or on a schedule.
2. **Attack**: someone uses an SSRF bug in the web app to send requests to the metadata address, and the token requirement refuses them. Check web and WAF logs at the same timestamps for requests that carry URLs or internal addresses. Also check the egress proxy for other probing from the same source.

Either way, the metric did its job. In the second case, the metric is evidence of a live SSRF that still needs a fix.

**Quiz:** Why is an alert on VPC Flow Logs records for 169.254.169.254 not a working detection for metadata SSRF on AWS?
A. AWS encrypts flow logs
B. AWS documents that flow logs do not record traffic to and from the instance metadata address at all
C. Flow logs only exist for IPv6
D. The metadata service uses UDP

*Answer:* B. AWS documents that flow logs do not record traffic to and from the instance metadata address at all. Metadata traffic never appears in flow logs, so an alert on it can never fire. Instead, use the IMDS CloudWatch metrics, host-level monitoring and credential-use signals (CloudTrail, GuardDuty).

**Quiz:** A webhook feature must call arbitrary customer URLs (OWASP Case 2). Which combination fits best?
A. Block private, loopback and link-local destinations on the resolved IP, run the sender in an isolated network with no internal routes and no credentials, and log egress
B. An allowlist of customer domains, updated by hand
C. Trust any URL that uses https
D. Only allow port 443 and nothing else

*Answer:* A. Block private, loopback and link-local destinations on the resolved IP, run the sender in an isolated network with no internal routes and no credentials, and log egress. Case 2 cannot use an allowlist. So the app blocks internal destinations on the resolved address, and the network makes internal targets unreachable anyway. https alone says nothing about the destination. Port filtering alone still allows internal web services on 443.

## Lesson 7: XML, entities and XXE

**XML** (Extensible Markup Language, a W3C standard for structured text) wraps data in tags: `<order><item>book</item></order>`. XML is *extensible* because you invent your own tag names. XML still travels in these places:

- SOAP web services (an older XML-based API style; SOAP began as Simple Object Access Protocol)
- office documents (a DOCX file is a zip of XML files)
- SVG images (Scalable Vector Graphics, an XML image format)
- many configuration files

XML has **entities**: named pieces of text that the parser substitutes for you. XML predefines five entities so that you can write reserved characters, for example `&lt;` for `<` and `&amp;` for `&`. A document can also declare its own entities in a **DTD** (Document Type Definition: an optional grammar for the document). The DTD sits in a `<!DOCTYPE ...>` block at the top. An *internal* entity is plain text. Declare `shop` as "Ana's Books", and every `&shop;` becomes that text.

The XML specification also defines **external entities**. A document declares an external entity with the keyword `SYSTEM` and a URI. The parser fetches that URI and substitutes the *contents*. Point the URI at a local file, and the file's text appears inside the document. Point the URI at an internal URL, and the parser makes an HTTP request.

**XXE** (XML eXternal Entity injection; CWE-611) happens when an application parses XML from a user with external entities enabled. PortSwigger explains why XXE is so common: the dangerous features are part of the standard. Standard parsers support these features even when the application never uses them.

**Animation: What a parser does with an external entity**
1. The parser meets a DOCTYPE block. The application expected only an order, but the sender has supplied their own grammar with two entity declarations.
2. An internal entity: plain text, harmless. The parser records that &shop; means "Ana's Books".
3. An external entity. Its value is whatever the parser finds at that URI, read with the application's own file permissions.
4. Expanding &shop; substitutes the text. This is the feature working as designed.
5. Expanding &note; opens the file and substitutes its contents. If the app echoes the item ("Unknown item: ..."), the secret goes back to the sender.
6. With DTDs disabled, parsing stops at line 2. No entity is ever declared, so nothing is fetched. OWASP's first rule: disable DTDs whenever possible.

```
// Java: VULNERABLE. The JDK's default DocumentBuilderFactory expands external entities.
DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
Document doc = dbf.newDocumentBuilder().parse(request.getInputStream());

// Java: FIXED. Refuse any DOCTYPE, so no entity can be declared.
DocumentBuilderFactory safe = DocumentBuilderFactory.newInstance();
safe.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
Document doc2 = safe.newDocumentBuilder().parse(request.getInputStream());
```
*We tested this on OpenJDK 25 with a placeholder file. The default parser returned the file's contents. With the feature set, parsing failed with "DOCTYPE is disallowed".*

```
# Python with lxml: VULNERABLE when entity resolution is switched on
from lxml import etree
parser = etree.XMLParser(resolve_entities=True)
item = etree.fromstring(body, parser).findtext("item")   # file contents

# Python: FIXED. defusedxml rejects entity declarations and, here, any DTD
import defusedxml.ElementTree as DET
root = DET.fromstring(body, forbid_dtd=True)   # raises DTDForbidden
```
*We tested this with lxml 6.1 (libxml2 2.14) and defusedxml 0.7.1. lxml's default no longer loads external entities. The standard library parser raised "undefined entity" on the same input. But OWASP recommends defusedxml for untrusted XML.*

PortSwigger lists these places where XXE hides:

- **Endpoints that accept XML even when they normally receive form data or JSON.** Some frameworks parse whatever the Content-Type header says.
- **File uploads**: SVG images and office documents are XML inside. So an image or document processor may run an XML parser on user files.
- **XInclude**, another XML feature, which loads other documents. XInclude works even when the attacker controls only one value inside a larger document that the server builds.
- **Blind XXE**: the app echoes nothing back. But the attacker can still make the parser send data to an outside server or reveal it in error messages.

XXE is also a route to **SSRF**: an external entity with an `http://` URI makes the *parser* fetch an internal URL.

Entity expansion can also exhaust memory, without any external fetch. The classic **billion laughs** document nests entities so that each level expands to many copies of the level below. The name comes from the result: the entities expand to about a billion copies of the string "lol".

**Animation: XXE turning a parser into an SSRF client**
1. The attacker posts an XML order containing a DOCTYPE with an external entity whose URI is an internal address.
2. The app hands the body to its XML parser, which reads the DTD before the application code ever sees a field.
3. To expand the entity, the parser itself requests the internal URL, from inside the network, with the server's identity.
4. The response becomes the entity's text in a field, and the app's error message echoes it back to the attacker.

> **key:** If you turn off DTDs (DOCTYPE declarations), you remove the whole feature. With no DTD, there are no entity declarations, so there is no external entity fetch and no billion laughs. OWASP's first rule is to disable DTDs whenever possible. OWASP also says to keep XInclude off, because XInclude loads documents without any DTD. If a format truly needs DTDs, disable external entities and external DTD loading explicitly. Also keep the parser library up to date.

**Defender view.** Prevention is parser configuration. So put the configuration in one shared factory or helper, and ban direct parser construction in code review. Static analysis tools have rules for parsers created without the DOCTYPE feature.

Detection signals:

- `<!DOCTYPE` or `<!ENTITY` in request bodies to endpoints that never need them. This pattern is a high-signal WAF rule.
- XML parser errors about entities or DTDs in application logs.
- Outbound connections from XML-processing services (the same egress logs as for SSRF).

**Quiz:** An image service accepts PNG and JPEG uploads and also, through its imaging library, SVG. Why does that matter for XXE?
A. SVG files are always larger
B. SVG is XML, so the library may run an XML parser with entity support on user-supplied files
C. SVG cannot contain text
D. Browsers block SVG

*Answer:* B. SVG is XML, so the library may run an XML parser with entity support on user-supplied files. SVG is an XML format. If the imaging library accepts SVG, user uploads reach an XML parser. That parser is hidden XXE attack surface, even though the API never mentions XML. Restrict accepted formats and harden the parser.

**Quiz:** Which change most completely removes XXE and billion-laughs risk in a Java service that never uses DTDs?
A. Block requests containing the word ENTITY
B. Return generic error messages
C. Set disallow-doctype-decl to true on the parser factory
D. Validate the XML against a schema after parsing

*Answer:* C. Set disallow-doctype-decl to true on the parser factory. Without a DOCTYPE, a document cannot declare entities. So neither external fetches nor expansion bombs are possible. Generic errors only hide the output, and blind XXE still works. Keyword filters are fragile. Schema validation happens after the parser has already expanded entities.

## Lesson 8: Insecure deserialization: when loading data runs code

**Serialization** turns an in-memory object into bytes, so that a program can store or send the object. **Deserialization** rebuilds the object from those bytes.

JSON is a serialization format that carries only *data*: strings, numbers, lists, maps. Many languages also have **native** formats that carry *objects*. In a native format, the bytes name a class. The runtime creates an instance of that class and sets its fields. Java's `ObjectInputStream`, PHP's `unserialize()` and Python's `pickle` work this way.

That design is the problem. If the bytes come from a user, **the user chooses which classes get created**. And the creation of some classes runs code:

- Java calls a class's `readObject` method.
- PHP calls `__wakeup` or `__unserialize`.
- pickle data can tell the loader to call any function at all.

This bug class is CWE-502, deserialization of untrusted data.

```
import pickle, json

class Surprise:
    def __reduce__(self):                 # "to rebuild me, call this function"
        return (print, ("called during loads: PLACEHOLDER",))

blob = pickle.dumps(Surprise())           # 72 bytes an attacker could send

pickle.loads(blob)        # VULNERABLE: prints "called during loads: PLACEHOLDER"

# FIXED: a data-only format plus a schema check, then build the object yourself
d = json.loads('{"theme": "dark"}')
assert set(d) == {"theme"} and d["theme"] in {"dark", "light"}
```
*We ran this with Python 3.15. The harmless print takes the place of any callable. Python's docs warn that unpickling can execute arbitrary code, and that you should never unpickle data you do not trust.*

**Animation: Inside pickle.loads: a tiny stack machine**
1. A pickle is a program for a small stack-based virtual machine. Simplified: the FRAME and MEMOIZE bookkeeping opcodes that pickletools also shows are left out. The first opcode declares protocol 5.
2. Two strings are pushed: a module name and an attribute name. Nothing has run yet.
3. STACK_GLOBAL imports the module and looks up the name. The bytes, not the program, chose which function to fetch.
4. The argument string is pushed and wrapped into a one-element tuple.
5. REDUCE calls the function with the tuple as arguments. This is the moment code runs, before your program gets any object back.
6. STOP returns the top of the stack. The caller expected a settings object and got None, but the call has already happened.

```
import java.io.*;

// A class that happens to be on the classpath. Its readObject has a side effect.
class CacheEntry implements Serializable {
    String onLoad;
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        System.out.println("readObject ran, would act on: " + onLoad);
    }
}

// VULNERABLE: the stream decides the class; the cast comes too late
Object o = new ObjectInputStream(request.getInputStream()).readObject();
Cart cart = (Cart) o;          // ClassCastException, after readObject already ran

// FIXED (Java 9+): an allowlist filter rejects other classes before they are built
ObjectInputStream in = new ObjectInputStream(request.getInputStream());
in.setObjectInputFilter(ObjectInputFilter.Config.createFilter("com.shop.Cart;java.lang.*;!*"));
Cart safe = (Cart) in.readObject();   // CacheEntry: InvalidClassException, REJECTED
```
*We tested this on OpenJDK 25 with a CacheEntry blob. The plain stream printed the readObject line. The filtered stream threw InvalidClassException (filter status REJECTED) and did not run readObject.*

**Gadget chains.** Real applications rarely contain a class whose `readObject` does something dangerous on its own. But applications carry hundreds of library classes, and the attacker can build an object graph from any of them. A **gadget** is a class whose deserialization hooks (or methods those hooks call) do something useful to an attacker. A **gadget chain** links gadgets together:

1. Class A's `readObject` calls a method on a field.
2. The attacker sets that field to class B, whose method calls something on class C.
3. The chain continues until a step reaches a powerful operation, such as reflection or running a process.

Security researchers Chris Frohoff and Gabriel Lawrence showed this technique at OWASP AppSec California in January 2015. Their talk, *Marshalling Pickles*, showed how such chains turn deserialization of untrusted data into remote code execution.

The key insight for defenders: **the vulnerable line is your `readObject` call, but the dangerous code lives in libraries you did not write.** If you remove one library, you only remove one chain.

**Animation: A gadget chain, at the level of ideas**
1. The application calls readObject on bytes from a request, expecting a harmless Cart.
2. The bytes name gadget A, a library class. Its readObject runs automatically and calls a method on one of its fields.
3. That field holds gadget B, so B's method runs, and it in turn calls into gadget C. Each step is legitimate library code.
4. The last link reaches a sink: a method that runs a command or loads code. The cast to Cart never happens; the work is already done.
5. An allowlist filter stops the chain at the first step: only Cart may be built, so gadget A is rejected before its readObject runs.

**Fixes, in order of strength** (from the OWASP Deserialization Cheat Sheet and the language docs):

1. **Do not deserialize untrusted native formats.** Use JSON (or another data-only format). Validate the data against a schema such as JSON Schema or a typed model. Then construct your own objects from the validated fields.
2. **If a native format is unavoidable**, sign the bytes with an HMAC (hash-based message authentication code: a keyed hash, as the pickle docs suggest). Then the app accepts only data that your server produced. Also restrict classes. In Java, use serialization filters (`ObjectInputFilter`, added by [JEP 290](https://openjdk.org/jeps/290) (JDK Enhancement Proposal) in Java 9) with an allowlist and limits on depth and size. In PHP, use the `allowed_classes` option, though PHP's manual still says never to pass untrusted input to `unserialize()`. In Python, use `yaml.safe_load` instead of unsafe loaders. Since .NET 9, BinaryFormatter throws on use: it cannot be made secure.

**Fix 3: watch JSON libraries with polymorphic typing.** You can configure some of these libraries to let the JSON name a class, which recreates the same problem.

**Defender view.** Serialized Java objects start with the bytes `AC ED 00 05`, which is `rO0` in Base64 encoding. Apps sometimes send them with the Content-Type `application/x-java-serialized-object`. OWASP suggests that you look for these markers in traffic. Pickles of protocol 2 and later start with the byte `0x80`. Either marker in cookies, hidden form fields or API bodies is a finding by itself.

At run time, a deserialization exploit usually ends in a process that the app never starts. One example is a shell that the Java or Python process spawns. Endpoint detection (EDR: endpoint detection and response) can flag that process.

**Quiz:** A Java service checks `if (!(obj instanceof Cart)) throw ...` right after `readObject()`. Why does this not stop a gadget chain?
A. instanceof is slow
B. The chain runs inside readObject while readObject builds the object graph, before the check executes
C. Gadget chains only affect PHP
D. Cart must implement Externalizable

*Answer:* B. The chain runs inside readObject while readObject builds the object graph, before the check executes. Deserialization hooks run as readObject rebuilds each object. By the time readObject returns and your check runs, any side effect has already happened. Filters must act before construction, and ObjectInputFilter works that way.

**Quiz:** Which design removes the deserialization risk entirely for a session cookie that stores a user's theme and language?
A. Store JSON with two fields, validate both against allowed values, and sign it with an HMAC
B. Pickle the settings and Base64-encode them
C. Pickle the settings but rename the cookie
D. Use Java serialization with a longer key

*Answer:* A. Store JSON with two fields, validate both against allowed values, and sign it with an HMAC. JSON parsing creates only data. The allowlist check bounds the values, and the HMAC stops tampering. Base64 or a new cookie name changes nothing about what pickle.loads will execute.

## Lesson 9: Log4Shell: how logging a string ran code

**Log4j** is an open-source logging library for Java. The Apache Software Foundation (ASF) maintains Log4j. Thousands of products embed version 2 (first alpha 2012, first stable release July 2014).

Log4j 2 has **lookups**: placeholders of the form `${prefix:name}` that Log4j replaces when it writes a line. The prefix picks a lookup plugin. With prefix `java` and name `version`, you get the Java version. With prefix `env`, you get an environment variable. The intended use of lookups is in configuration files, for example to put the host name in every log line.

The bug: in Log4j 2 before 2.15.0, Log4j also resolved lookups **inside the log message and its parameters**, as Apache's release notes put it. Apps usually build a log message from user input: a username, a User-Agent header (the browser's self-description), a search term. So user input could contain lookups, and the logger would evaluate them.

This bug is CVE-2021-44228 (CVE: Common Vulnerabilities and Exposures, the public list of IDs for known security bugs). The bug has a widely known nickname: **Log4Shell**.

```
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

public class LogDemo {
  private static final Logger log = LogManager.getLogger(LogDemo.class);
  public static void main(String[] args) {
    String username = args[0];                          // attacker-controlled
    log.error("Login failed for user {}", username);    // looks perfectly safe
  }
}
```
*A real run with harmless lookups only. The input was the name ana followed by a java:version lookup and an env:DEMO_SECRET lookup. With log4j-core 2.14.1, the log line read "Login failed for user ana Java version 25 hunter2". With 2.17.1, Log4j printed the input unchanged.*

**Animation: How a lookup is substituted (simplified)**
1. The formatter scans the finished message for the lookup marker. Simplified model of Log4j's substitution, not its real source.
2. It takes the text between the braces and splits off the prefix, which selects a lookup plugin.
3. The java lookup returns a harmless value. The message now contains data the user never typed.
4. Had the message held an env lookup instead, the env plugin would read an environment variable: secrets such as cloud keys often live there, so they leak into logs and anywhere the line is sent.
5. A jndi lookup in the message would not return local data: it asks a directory server, named in the input, for an object. That network call is the start of Log4Shell.
6. The substituted text is written to the log. Logging, normally an output, has become an interpreter for user input.

**JNDI** (Java Naming and Directory Interface) is a Java API from the late 1990s. Programs use JNDI to find objects by name in a directory service. One of the directories that JNDI can talk to is **LDAP** (Lightweight Directory Access Protocol, a protocol for directory services such as corporate address books). A JNDI name can be a full LDAP URL, so the server that the name points to can be anywhere on the internet.

In July 2013, Log4j accepted a community patch that added a `jndi` lookup (issue LOG4J2-313). The lookup shipped in 2.0-beta9. John Graham-Cumming, then CTO of Cloudflare (a content delivery network and security company), explains the result. When the key contains a colon, Log4j adds no safe prefix. So a lookup whose name is an LDAP URL makes Log4j **connect to that server and retrieve a Java object**. Depending on what the server returns, the JVM (Java virtual machine) can load and run code that the server's owner chose.

Security researchers Alvaro Munoz and Oleksandr Mirosh had shown at Black Hat USA 2016 how attacker-controlled JNDI names lead to remote code execution (RCE).

**Animation: The Log4Shell request path, end to end**
1. The attacker sends an ordinary request whose User-Agent header contains a jndi lookup naming an LDAP server they control. No login needed.
2. The app logs the header, as many apps do for every request. Log4j sees the lookup marker in the message and evaluates it.
3. Log4j opens an outbound LDAP connection to the server named in the header. This first callback alone confirms the bug and can carry leaked data.
4. The attacker's server answers with a reference to a Java class or a serialized object instead of plain directory data.
5. The JVM loads and runs the attacker's code with the app's privileges. Egress filtering would have blocked step 3, and patching removes step 2.

Cloudflare's write-up explains why the bug spread so far. Any data that a system logs can carry the string, not only data at the first web server. For example, a back-end indexing system written in Java can receive a User-Agent header and log the header. A customer's first name can travel through a database into a billing system, which logs the name days later. Systems that never face the internet were exploitable because data reached them.

Apache's advisory scored CVE-2021-44228 at **10.0**, the maximum CVSS (Common Vulnerability Scoring System) score: network reachable, low complexity, no privileges, no user interaction.

> **key:** Log4Shell is injection in a place that nobody thought was an interpreter. Apps log user input, and that practice is normal and correct. But the library silently treated part of that input as template syntax with network access. Recall the injection course: whenever a program evaluates data, the evaluator is the attack surface.

> **warn:** The bug affects only `log4j-core` 2.x. The bug does not affect applications that have only `log4j-api`. Log4j 1.x has no lookups (its separate JMSAppender issue is CVE-2021-4104). But Log4j is often a *transitive* dependency: a library that you use brings Log4j into your app. So "we do not use Log4j" needs a check, not an assumption.

**Quiz:** An internal Java reporting service never receives traffic from the internet. Was it at risk from Log4Shell?
A. No: only internet-facing servers could be attacked
B. Only if it ran on Windows
C. Only if it used LDAP for logins
D. Yes, if it logged any data that originally came from outside, such as names or headers passed along by other systems

*Answer:* D. Yes, if it logged any data that originally came from outside, such as names or headers passed along by other systems. The trigger is a logged string, wherever the logging happens. Data from a public site can travel through queues and databases. An internal Java service can then log that data later, which is exactly the path Cloudflare described.

## Lesson 10: Log4Shell response: versions, mitigations and detection

This timeline comes from the Cyber Safety Review Board (CSRB, a US board that reviews major cyber incidents; Log4j was its inaugural review).

- On **24 November 2021**, a security engineer at Alibaba Cloud reported the bug to the ASF by email, with a proof of concept.
- The Log4j team worked on a fix in public pull requests. The team committed the fix on 5 December and tagged a release candidate on 6 December.
- On **9 December**, the reporter warned that people were discussing the bug on WeChat (a Chinese messaging app). Public exploitation followed.
- ASF released **2.15.0 on 10 December**. Apache's release notes date the release 6 December, the day the team tagged the release candidate.

A technology company later reported the earliest known exploitation on 1 December.

Fixes then came in several rounds, as researchers examined the same code more closely.

**Animation: Log4j, 24 November to 28 December 2021 (days from first report)**
1. Day 0: Alibaba's engineer reports the JNDI bug to Apache privately. Apache judges an embargo impractical given how widely Log4j is used.
2. Days 5 to 12: review in public pull requests, fix committed (day 11), release candidate tagged (day 12). The earliest known exploitation, on day 7, predates disclosure.
3. Days 15 and 16: the bug becomes public on WeChat and Twitter; Apache ships 2.15.0, the CVE is published, and CISA issues guidance the same day.
4. Days 19 to 33: follow-up releases. 2.16.0 on 13 December (CVE-2021-45046), 2.17.0 on 17 December (CVE-2021-45105, a denial of service), 2.17.1 on 27 December (CVE-2021-44832).

Apache's [release notes](https://logging.apache.org/log4j/2.x/release-notes.html) list what each release changed:

- **2.15.0**: message lookups off by default. JNDI restricted to the java, ldap and ldaps protocols, and remote LDAP servers need an allowlist.
- **2.16.0**: message lookups **removed completely**, and JNDI off by default. The release fixes CVE-2021-45046, which showed that 2.15.0 was incomplete in some non-default configurations.
- **2.17.0**: fixes infinite recursion in lookups (CVE-2021-45105). JNDI limited to the `java` protocol, with LDAP removed.
- **2.17.1**: the JDBC appender's JNDI use also off by default (CVE-2021-44832, which needs write access to the logging configuration). The JDBC appender is the component that writes log events to a database through JDBC (Java Database Connectivity).

Older Java lines got their own fixed releases: the 2.12.x line for Java 7 and the 2.3.x line for Java 6. Today the answer is the current 2.x release.

```
# Find every copy, including ones bundled inside other applications
find / -name 'log4j-core-*.jar' 2>/dev/null

# Check whether a jar still contains the JNDI lookup class
unzip -l log4j-core-2.14.1.jar | grep JndiLookup.class

# Emergency mitigation from Apache's 2.15.0 guidance, for builds you cannot upgrade yet
zip -q -d log4j-core-*.jar org/apache/logging/log4j/core/lookup/JndiLookup.class
```
*We ran the unzip check on 2.14.1 and 2.17.1. Both jars contain the class (2.17.1 only disables it), so the presence of the class alone is not proof of exposure. The version is what matters.*

**Mitigations that people used in practice**, as the CSRB lists them:

- egress filtering from systems that run vulnerable Log4j
- deletion of `JndiLookup.class` from the jar
- WAF rules
- upgrades

Egress filtering is worth stressing. The exploit needs the server to open an outbound LDAP connection to the attacker. Another protocol that JNDI can use also works, such as RMI (Java Remote Method Invocation). A server that cannot connect out to arbitrary hosts breaks the chain at step 3, even before anyone patches the server.

Patching was slow because Log4j was usually a **transitive dependency**, buried inside other libraries and vendor products. The CSRB concluded that Log4j has become an **endemic vulnerability** that attackers will exploit for years. The CSRB recommended that organisations keep accurate inventories of the software they run. One example of an inventory is an SBOM (software bill of materials: a list of every component and version inside a product).

**Detection signals:**

- **Outbound connections** from Java servers to unfamiliar hosts on LDAP (port 389), RMI or other unusual ports. Also DNS lookups for unfamiliar domains named in lookups. These connections are the callback in step 3. Denied egress attempts are the clearest evidence.
- **Lookup syntax in requests**: headers, form fields and URLs that contain a dollar sign followed by a brace. Cloudflare deployed WAF rules for this pattern. Cloudflare kept refining the rules as attackers obfuscated the string, so WAF rules are a delay, not a fix.
- **Logs themselves**: search historical web and application logs for the lookup marker to find attempts. Treat any server that made a matching outbound connection as compromised.
- **Process activity**: the Java process starts shells or downloaders.

**Quiz:** It is 15 December 2021. A Java 8 service runs Log4j 2.15.0, which you deployed in a hurry on 11 December. What should you do?
A. Upgrade to 2.16.0 or later, since 2.15.0 was found incomplete in some configurations (CVE-2021-45046), and keep egress filtering in place
B. Nothing: 2.15.0 fixed CVE-2021-44228
C. Downgrade to Log4j 1.x
D. Remove log4j-api and keep log4j-core

*Answer:* A. Upgrade to 2.16.0 or later, since 2.15.0 was found incomplete in some configurations (CVE-2021-45046), and keep egress filtering in place. CVE-2021-45046, published 14 December, showed that attackers could still exploit 2.15.0 in some non-default configurations. 2.16.0 removed message lookups entirely. Log4j 1.x is end of life with its own issues, and log4j-core is the vulnerable part.

**Quiz:** A server running a vulnerable Log4j sits behind a firewall that denies all outbound connections except to its database. An attacker sends the lookup string. What is the most likely result?
A. Full remote code execution as usual
B. The lookup triggers an outbound connection attempt that the firewall denies, so the chain breaks and the denied connection shows up in firewall logs
C. The database is compromised instead
D. Nothing at all is logged anywhere

*Answer:* B. The lookup triggers an outbound connection attempt that the firewall denies, so the chain breaks and the denied connection shows up in firewall logs. The classic chain needs an outbound connection to the attacker's directory server. Default-deny egress breaks the chain and produces a denial log entry, which is excellent evidence. Patch anyway: lookups that read local data, such as environment variables, can still leak that data into logs.

## Lesson 11: Equifax and Spring4Shell: when the framework evaluates input

The injection course showed server-side template injection: the template engine evaluates user text that becomes part of a template. Java web frameworks have the same risk in their own **expression languages**. The frameworks use these languages internally to read and set object properties. Sometimes a code path evaluates text from a request by accident. Then the request becomes code.

Apache Struts 2 is an open-source Java framework for building web applications. Struts uses **OGNL** (Object-Graph Navigation Language), an expression language that gets and sets properties of Java objects. OGNL is the background to the Equifax breach.

**CVE-2017-5638 (Struts advisory S2-045).** Struts' Jakarta Multipart parser handles file uploads. The advisory explains the bug. If the `Content-Type` header is not valid, the parser throws an exception. Struts then **uses the exception to display an error message**. That error handling evaluated the header's content as an expression.

NVD (the US National Vulnerability Database) describes the bug as incorrect exception handling and error-message generation. The bug lets remote attackers run arbitrary commands through a crafted Content-Type header.

- Reporter: Nike Zheng.
- Affected: Struts 2.3.5 to 2.3.31 and 2.5 to 2.5.10.
- Fixed: **2.3.32 and 2.5.10.1**.

The suggested workaround was a servlet filter that rejects any Content-Type that is not `multipart/form-data`.

**Animation: The bug pattern in S2-045 (simplified model)**
1. Simplified model of the bug class, not Struts source. A normal upload has a valid multipart Content-Type and never reaches the error path.
2. The attacker sends a Content-Type that is not multipart at all: an expression in the framework's syntax, shown here as a placeholder.
3. The parser builds an error message that includes the header text. So far this is just a string.
4. The error path passes the message through code that evaluates expressions inside it. The attacker's header is now OGNL running on the server.
5. Fixed pattern: reject the header early, and put user text into messages only as a parameter that is never evaluated.

**Animation: Equifax 2017: from patch to discovery (days after 7 March)**
1. Day 0, 7 March: Apache announces CVE-2017-5638 and releases the patch. Day 1: US-CERT (US Computer Emergency Readiness Team) alerts Equifax. Day 2: Equifax emails 400+ staff to patch within 48 hours.
2. Day 3: first evidence of attackers exploiting the bug on servers connected to Equifax's network. Day 8: Equifax's scans miss the vulnerable ACIS dispute portal.
3. Day 67, 13 May: attackers break in through ACIS and stay for 76 days, dropping web shells (backdoor scripts on a web server) and finding a file of unencrypted credentials.
4. Day 144, 29 July: Equifax renews a certificate on its traffic inspection device, expired for 19 months, and immediately sees suspicious traffic. Day 145: ACIS is taken offline.

**Equifax, from the US House Oversight Committee report.** Equifax is a US credit reporting agency. Equifax ran Struts in ACIS (Automated Consumer Interview System), a dispute portal built in the 1970s. Equifax did not apply the patch to ACIS.

After the attackers got in, they used web shells (small backdoor scripts placed on a web server) for remote control. They found unencrypted credentials and reached **48 unrelated databases**. They ran about **9,000 queries** and found personal data 265 times. Nobody saw the data leave, because the device that monitored ACIS traffic had an **expired certificate for 19 months**. The breach affected **148 million** people.

The bug was a framework flaw. The breach was a patching and monitoring failure. The patch existed 67 days before the break-in.

**Spring4Shell (CVE-2022-22965), March 2022.** The infosec community nicknamed the bug SpringShell or Spring4Shell. Spring is a widely used Java framework. Its **data binding** fills an object from request parameters. A parameter `email` sets `form.setEmail(...)`. A dotted name like `address.city` walks into nested objects.

A property path can also walk into things that the developer never meant to expose.

In 2010 (CVE-2010-1622), Spring blocked the path from an object to its class loader with a denylist. Unit 42 is the threat research team of the security company Palo Alto Networks. Unit 42 explained the gap. On JDK 9 and later, the Java module system added a new route (class, then module, then class loader). The denylist did not cover that route.

On Apache Tomcat (a widely used open-source Java web server), the class loader leads to Tomcat's own access-log settings. The public exploit changed those settings through request parameters. The new settings made Tomcat write the log as a **JSP file** inside the web root. (JSP: Jakarta Server Pages, formerly JavaServer Pages, are scripts that Tomcat executes.) So the log file became a web shell.

**Animation: Spring4Shell: a property path that walks too far**
1. Intended binding: a form field name maps to a property of the form object. Simplified; real parameter names are not shown.
2. Every Java object can reach its Class. The 2010 fix blocked going from the Class straight to its class loader.
3. JDK 9 added modules: Class to Module to class loader was a route the 2010 denylist did not cover.
4. On Tomcat, the class loader exposes server objects, including the configuration of Tomcat's access log.
5. Rewritten settings make Tomcat write its log as a .jsp file in the web root. Requesting that file runs it: a web shell.

Spring's announcement lists the conditions for the published exploit:

- JDK 9 or later.
- An app packaged as a traditional **WAR** (web application archive) on a standalone servlet container such as Tomcat. A servlet container is a server that runs Java web components called servlets.
- The spring-webmvc or spring-webflux module.

Spring Boot's default executable jar was not exploitable that way. Spring Framework **5.3.18 and 5.2.20** fixed the bug. Tomcat 10.0.20, 9.0.62 and 8.5.78 closed the Tomcat route. VMware, which maintained Spring, received the bug report. Details leaked online before the fix shipped.

The general lesson for binding (sometimes called *mass assignment*): bind only the fields that the form has.

```
@Controller
public class ProfileController {

    // FIXED: allowlist the fields this form may set. Nothing else is bound,
    // so no property path can walk into class, module or classLoader.
    @InitBinder
    void initBinder(WebDataBinder binder) {
        binder.setAllowedFields("displayName", "email");
    }

    @PostMapping("/profile")
    String save(@ModelAttribute ProfileForm form) {
        profiles.update(currentUser(), form.getDisplayName(), form.getEmail());
        return "redirect:/profile";
    }
}
```
*Spring's own emergency workaround was a denylist through setDisallowedFields. An allowlist is stronger, because new routes cannot appear in it. Upgrading Spring remains the real fix.*

> **key:** Equifax, Spring4Shell, ProxyLogon (lesson 14) and MOVEit all ended the same way: a **web shell** written into a directory that the web server executes. Two cheap controls work against all of these cases:
> 
> - Make web roots read-only to the app's own user.
> - Alert on new script files that appear in web roots.

**Quiz:** Why did the 2010 fix for CVE-2010-1622 not prevent Spring4Shell?
A. It blocked specific known paths to the class loader (a denylist). JDK 9 added a new path through modules that the list did not include.
B. It was never released
C. It only applied to Python
D. Spring4Shell used SQL injection

*Answer:* A. It blocked specific known paths to the class loader (a denylist). JDK 9 added a new path through modules that the list did not include.. Denylists fail open when the platform changes underneath them. The module system created a new route to the class loader. Binding allowlists, as in the fixed code, do not have the same weakness.

**Quiz:** Equifax had the Struts patch for 67 days before the attackers broke in. According to the House report, which failure also let the attack run for 76 days unseen?
A. No firewall at all
B. Equifax used Log4j
C. The attackers used IMDSv1
D. An expired certificate left the device that inspected ACIS traffic inactive for 19 months

*Answer:* D. An expired certificate left the device that inspected ACIS traffic inactive for 19 months. The device that monitored ACIS traffic stayed inactive while it had an expired certificate. Equifax renewed the certificate on 29 July 2017 and spotted suspicious traffic immediately. Monitoring that silently stops working is a classic failure.

## Lesson 12: Path traversal and safe path joins

A **path** names a file by walking directories: `/srv/app/files/report.txt`. Every directory has two special names. `.` means "this directory". `..` means "the parent directory".

So `/srv/app/files/../config` is the same file as `/srv/app/config`. **Normalisation** turns a path into its simplest form by resolving those steps.

**Path traversal** (also called directory traversal; CWE-22) happens when user input becomes part of a file path. The input uses `..` steps, or an absolute path, to *traverse* out of the directory that the developer intended. PortSwigger gives an example. An image endpoint appends a file name to `/var/www/images/`. A name made of several `../` steps reaches files anywhere on the disk, with the server's permissions.

**Animation: Normalising /srv/app/files + ../../db.cfg**
1. The app joins its base directory with the user's name. Each segment is processed left to right onto a stack of directories.
2. Ordinary names are pushed: srv, app, files. This is the base directory the developer meant to stay inside.
3. A .. pops the top directory. files is gone: the path has left the base directory after one step.
4. A second .. pops app as well. Now the path points at /srv, two levels above where the app keeps user files.
5. db.cfg is pushed. The normalised result is /srv/db.cfg: outside the base, so a safe join must reject it.

```
import os

BASE = os.path.realpath("/srv/app/files")

def open_vuln(name):
    return open(os.path.join(BASE, name), "rb")      # VULNERABLE

def open_safe(name):
    target = os.path.realpath(os.path.join(BASE, name))
    if os.path.commonpath([BASE, target]) != BASE:   # FIXED: compare whole components
        raise PermissionError("outside base directory")
    return open(target, "rb")

# os.path.join(BASE, "../../db.cfg")  ->  /srv/app/files/../../db.cfg  (opens /srv/db.cfg)
# os.path.join(BASE, "/etc/hosts")    ->  /etc/hosts   (an absolute part discards BASE!)
```
*We checked the outputs with Python 3.15. realpath also resolves symbolic links (symlinks). So the check also catches a symlink inside the base that points outside.*

```
// Node.js: FIXED
const path = require('path')
const BASE = path.resolve('/srv/app/files')

function safePath(name) {
  const target = path.resolve(BASE, name)            // absolute and normalised
  if (target !== BASE && !target.startsWith(BASE + path.sep)) throw new Error('outside base')
  return target
}
// Without "+ path.sep", /srv/app/files-old/x would pass a startsWith check.

// Java: FIXED. Path.startsWith compares whole path components.
Path base = Path.of("/srv/app/files");
Path p = base.resolve(name).normalize();
if (!p.startsWith(base)) throw new SecurityException("outside base");
```
*We tested both with report.txt (allowed), ../../db.cfg, /etc/hosts and ../files-old/x (all rejected). Unlike realpath, these functions normalise text only. To also catch a symlink that points out, compare fs.realpathSync or Path.toRealPath.*

> **warn:** Common broken fixes:
> 
> - Deleting `../` from the input once. Nested sequences reassemble after the deletion.
> - Checking before URL-decoding. Encoded dots get past the check.
> - Checking that the string starts with the base. `/srv/app/files-old` passes.
> - Forgetting that on Windows the backslash form `..\` works too.
> 
> Normalise first, then compare whole path components.

PortSwigger gives its advice in order. Best: **do not pass user input to filesystem APIs at all**. Store files under generated IDs. Keep a database table that maps each ID to a path. If you must use user input, follow these steps:

1. Validate the input against an allowlist (for example, only letters and digits).
2. Join the input to the base directory.
3. Normalise the result with the platform's own function.
4. Check that the result is still inside the base directory.

A detail shows why the server cannot rely on clients. By default, even curl, the command-line HTTP tool, normalises `/../` in URLs before it sends them. Its `--path-as-is` option exists to send the path unchanged. Attackers use raw tools. Your server sees whatever bytes they choose.

**Case: Citrix ADC, CVE-2019-19781.** Citrix ADC (Application Delivery Controller) and Citrix Gateway are network appliances. They sit at the edge of many corporate networks and provide VPN and load balancing.

In 2023, the products took back the names NetScaler ADC and NetScaler Gateway. On 17 December 2019, Citrix published bulletin CTX267027 for versions 10.5 to 13.0. NVD classifies the bug as directory traversal.

The [CERT/CC note](https://kb.cert.org/vuls/id/619785) explains the bug. CERT/CC is the CERT Coordination Center, a vulnerability coordination team. A traversal let **unauthenticated** users reach Perl scripts under `/vpns/` that should have required a login. So Citrix's mitigation blocked requests that contained `/../` and requests to the `/vpns/` directory.

One published technique wrote a file through the traversal. The Perl Template Toolkit then processed the file, which gave code execution. Attackers exploited the bug in the wild. Fixed firmware shipped between 19 and 24 January 2020, according to [CISA's alert](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-020a).

**Animation: Citrix CVE-2019-19781, at the level of the advisories**
1. The appliance's web server is supposed to let only logged-in VPN users reach the scripts under /vpns/.
2. Per CERT/CC, a request that starts under an allowed path and steps back up with ../ reached the /vpns/ scripts without any login.
3. Per CERT/CC, one technique used this to write a file, then had the Perl Template Toolkit process it, running attacker-chosen code on the appliance.
4. Citrix's interim mitigation was a responder policy at the front: answer 403 to any request containing /../ or aimed at /vpns/ unless it is a real VPN session.

**Defender view.** Watch for these signals:

- `../` or encoded dots in paths or parameters in web server and WAF logs, especially when the response is 200.
- Requests to directories that should require a login.
- New files that appear in web or template directories.

For Citrix, CISA published a tool to check whether firmware was vulnerable. Citrix and FireEye Mandiant released an indicator-of-compromise scanner on 22 January 2020. They released the scanner because defenders had already seen exploitation in the wild. Patching alone does not remove what attackers left behind.

**Quiz:** `safe = os.path.join(BASE, name); if not safe.startswith(BASE): reject`. Which input still escapes?
A. report.txt
B. subdir/report.txt
C. An empty string
D. ../files-backup/secret.txt when BASE is /srv/app/files

*Answer:* D. ../files-backup/secret.txt when BASE is /srv/app/files. join does not normalise. But even after normalisation, /srv/app/files-backup/secret.txt starts with the string /srv/app/files. String prefixes are not path prefixes. Compare whole components: commonpath in Python, Path.startsWith in Java, or BASE plus a separator in Node.

**Quiz:** What is the strongest design for a "download your invoice" endpoint?
A. Accept a file name and strip every dot and slash
B. Accept an invoice ID, check the user owns it, look up the stored path server-side, and never put user text in a path
C. Accept a full path but only allow paths ending in .pdf
D. Accept a file name and URL-decode it twice before checking

*Answer:* B. Accept an invoice ID, check the user owns it, look up the stored path server-side, and never put user text in a path. If user input never reaches the filesystem API, there is nothing to traverse. The ownership check also closes the IDOR (insecure direct object reference) hole from the access-control course. Extension checks and character stripping both have known bypasses.

## Lesson 13: File uploads: names, types, storage and execution

An upload gives the server a whole file *and* a name for it. OWASP's File Upload Cheat Sheet lists what can go wrong. The file can:

- be a **script the web server will execute** (a web shell);
- **overwrite** an existing file through its name;
- exploit the **parser** that processes it (image libraries, XML inside SVG and office files);
- **fill the disk** (huge files, zip bombs);
- attack **other users** when the server serves it back (HTML or SVG with scripts).

Tiny example. A PHP site saves avatars to `/var/www/html/uploads/` under the name that the user chose. Someone uploads `avatar.php`, which contains PHP code. The web server runs any `.php` file under its document root. So a visit to `/uploads/avatar.php` runs the attacker's code.

```
import os, uuid

def store_vuln(filename, content_type, data):
    if content_type != "image/png":                  # header chosen by the client
        raise ValueError("not an image")
    return os.path.join("static/uploads", filename)  # web root, user's own name

PNG_SIGNATURE = b"\x89PNG\r\n\x1a\n"

def store_safe(data, max_bytes=5_000_000):
    if len(data) > max_bytes:
        raise ValueError("too large")
    if not data.startswith(PNG_SIGNATURE):           # check the content itself
        raise ValueError("not a PNG")
    name = uuid.uuid4().hex + ".png"                 # server-chosen name
    return os.path.join("/srv/uploads", name)        # outside the web root

# store_vuln("cat.php", "image/png", b"<?php PLACEHOLDER ?>")  ->  static/uploads/cat.php
# store_safe(b"<?php PLACEHOLDER ?>")                        ->  ValueError: not a PNG
```
*We tested both with Python 3.15. The vulnerable version accepts a PHP file because the client said image/png. The fixed version checks the bytes, renames the file, and stores it outside the web root.*

Why each change in `store_safe` matters:

- **Content-Type is a claim, not a fact.** The client writes the header, so OWASP says never trust it for security. **MIME types** (Multipurpose Internet Mail Extensions: labels such as `image/png`, invented for email attachments) only describe what the sender says the file is.
- **Magic bytes** (a file signature: fixed bytes at the start of a format) are a better check. Per the PNG specification, every PNG starts with the 8 bytes `89 50 4E 47 0D 0A 1A 0A`. OWASP warns that you must not use signature checks alone, because bypassing them is common and easy. So for images, OWASP recommends decoding and re-encoding.
- **Rename** with a server-generated name such as a UUID (universally unique identifier, a 128-bit ID; version 4 UUIDs are random). A generated name means no traversal, no overwrite and no attacker-chosen extension.
- **Store outside the web root** (or on another host). Serve files through a handler that maps an ID to a file, so nothing uploaded ever runs.

**Animation: Bytes, not labels: checking the file signature**
1. The first 8 bytes of every valid PNG, in hex. The PNG specification fixes them so readers can recognise the format.
2. A real PNG upload: its first 8 bytes match the signature exactly, whatever the Content-Type header said.
3. A PHP script labelled image/png: its first bytes are the characters of an opening PHP tag. The very first byte already fails, so it is rejected.

**Animation: Where an upload lands decides whether it can run**
1. Vulnerable: the file keeps the user's name and lands in a directory the web server serves and executes.
2. The attacker then requests the file by URL, and the web server runs it as code: a web shell.
3. Fixed: the app checks size and signature, may scan the file, renames it, and stores it outside the web root.
4. Downloads go through a handler that looks up the ID and returns bytes with a fixed type. The storage directory is never executed.

More from OWASP's list:

- **Allowlist extensions** after you decode the file name. Denylists miss alternatives: double extensions, case changes, and other extensions mapped to the same interpreter.
- **Block server configuration files** such as `.htaccess` or `web.config`. These files can change how the server handles a directory. Turn off per-directory overrides on upload directories.
- **Limit size, including after decompression**, and avoid ZIP archives where you can. When you must extract, check every entry name with the safe join from the last lesson. An entry named with `../` writes outside the target directory (Snyk named this attack Zip Slip in 2018). For this reason, Python 3.14's tarfile applies a `data` filter by default.
- **Scan** with antivirus or a sandbox. For PDF and office files, consider CDR (content disarm and reconstruction: rebuilding the file from its safe parts).
- **Authenticate uploaders**, and give stored files least-privilege permissions.

**Recall: MOVEit, 2023.** The injection course covered MOVEit Transfer, a file transfer product. A SQL injection in MOVEit Transfer (CVE-2023-34362) let the Cl0p group in. What they did next is the theme of this lesson.

CISA and the FBI describe a web shell known as **LEMURLOOT**. LEMURLOOT is a C# program for the MOVEit platform, and the attackers used it to download files from the platform. The same end state appeared at Equifax (web shells), with Spring4Shell (a JSP file in the web root) and with ProxyLogon (next lesson).

**Defender view.** Raise alerts on these signals:

- New executable files (`.php`, `.jsp`, `.aspx`) that appear in web directories. A file integrity monitor or EDR can raise this alert.
- Uploads whose signature does not match their claimed type.
- Requests to files in upload directories that return dynamic output.

**Quiz:** An upload endpoint checks that the Content-Type header is image/jpeg and the file name ends in .jpg. Then it saves the file to the web root under the original name. Which is the most serious remaining problem?
A. Both checks trust values that the attacker controls, and the name and location still let the server serve or execute a crafted file from the web root
B. JPEG files can be large
C. The check should accept image/jpg too
D. JPEG has no magic bytes

*Answer:* A. Both checks trust values that the attacker controls, and the name and location still let the server serve or execute a crafted file from the web root. The client writes the header and chooses the name. Check the content, generate the name, and store outside the web root. Then even a file that gets past the checks can never run.

**Quiz:** Why does OWASP say to apply the size limit after decompression for archives?
A. Compressed files are always safe
B. Decompression changes the file signature
C. Archives cannot contain executable files
D. A small compressed file can expand to an enormous size (a zip bomb) and fill disk or memory when the server unpacks it

*Answer:* D. A small compressed file can expand to an enormous size (a zip bomb) and fill disk or memory when the server unpacks it. Compression ratios can be extreme, so a few kilobytes can become gigabytes. Limit the expanded size. Use safe extraction code that counts bytes as it goes.

## Lesson 14: When front end and back end disagree: smuggling and ProxyLogon

Most sites put a **front end** in front of their **back-end** application servers. The front end is a load balancer, a CDN (content delivery network) or a reverse proxy. A reverse proxy is a server that receives requests on behalf of other servers. For speed, the front end sends the requests of many users one after another over the same reused back-end connection. Each server must find where one request ends and the next request begins.

HTTP/1.1 has two ways to say how long a request body is. **Content-Length** gives the size in bytes. **Transfer-Encoding: chunked** sends the body in chunks. Each chunk starts with its size in hexadecimal. A zero-size chunk ends the body.

A request can carry both headers. If the two servers believe different headers, they disagree about the boundary.

The back end then reads the leftover bytes as the **start of the next request**, which may belong to another user. That attack is **HTTP request smuggling**: the attacker smuggles a partial request inside their own.

**Animation: One connection, two different readings**
1. Simplified model: one reused connection carries the attacker's request A, then a victim's request B. Cells are pieces of bytes, not real syntax.
2. The front end trusts one length header and reads A as header, body and an extra piece X. It forwards all three, then later forwards B.
3. The back end trusts the other length header. For it, A ends after the body. X is left in the buffer, waiting.
4. When B arrives, the back end reads X followed by B's header as one request. The victim's request now begins with bytes the attacker chose.

PortSwigger lists the consequences:

- bypassing front-end security controls (the front end checked A, not X);
- capturing the requests of other users;
- poisoning caches.

Researchers at Watchfire, a web security company, first documented the technique in 2005. James Kettle, director of research at PortSwigger, revived the technique in 2019 in *HTTP Desync Attacks*.

**Defences.** [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112.html) is the HTTP/1.1 standard. It says a server MAY reject a request with both headers or use Transfer-Encoding alone. The server MUST close the connection after it responds to such a request. In practice, you have three options:

- Make the front end **normalise or reject** ambiguous requests.
- Use **HTTP/2 end to end**. HTTP/2 framing has one length mechanism, so PortSwigger notes that HTTP/2 is immune to this ambiguity. But a front end that downgrades HTTP/2 to HTTP/1 brings the ambiguity back.
- Stop reusing back-end connections, at a performance cost.

**Case: ProxyLogon, 2021.** Microsoft Exchange is the email server that many organisations run themselves. Exchange has two parts: a front-end proxy and back-end services. The front end authenticates to the back end **as the Exchange server itself**.

For that login, the front end uses Kerberos, a ticket-based network login protocol from MIT, named after the three-headed dog that guards Hades. Orange Tsai of DEVCORE found that someone could point this proxy at the wrong place. DEVCORE named the bug after Exchange's *Proxy* architecture and *Logon* mechanism.

Google Project Zero is a Google bug-hunting team. Its root-cause analysis of CVE-2021-26855 explains the flaw. Exchange routed requests for static-looking resources to a back-end server named in a **cookie**. The URL builder joined that cookie value by plain string concatenation. So an unauthenticated request could make the front end call **any back-end endpoint, with the server's own credentials**. The bug was SSRF and a confused deputy at once.

CVE-2021-27065 is an arbitrary file write available after authentication. Chained together, the two bugs gave code execution through port 443 alone.

**Animation: ProxyLogon at the level of ideas**
1. The attacker sends an unauthenticated request for what looks like a static file, with a routing cookie whose value names a back-end endpoint.
2. The front end builds the back-end URL from the cookie by string concatenation and forwards the request, authenticated as the Exchange server.
3. The back end trusts the front end's identity, so the attacker can act with administrator-level access: an authentication bypass.
4. The second bug, a post-authentication arbitrary file write, is used to place a web shell in a directory the server executes.
5. From then on the attacker runs commands through the web shell. Patching later does not remove it, which is why responders hunted for web shells.

**What happened.** [Volexity](https://www.volexity.com/blog/2021/03/02/active-exploitation-of-microsoft-exchange-zero-day-vulnerabilities/), a security firm, saw exploitation from early January 2021. Volexity noticed the attacks through an egress signal. Its network monitoring showed a large amount of data going from two customers' Exchange servers to unknown IP addresses.

Microsoft released fixes in early March 2021. Brian Krebs reported that attackers hacked at least 30,000 US organisations in the days that followed. CISA's [Emergency Directive 21-02](https://www.cisa.gov/news-events/directives/ed-21-02-mitigate-microsoft-exchange-premises-product-vulnerabilities) required federal agencies to forensically triage and patch their Exchange servers.

The pattern across this lesson: **two components that parse or trust the same request differently**. Smuggling is a disagreement about where a request ends. ProxyLogon is a front end that trusts a value the user supplied, and a back end that trusts the front end. The fix is the same for both. Make each component validate what it receives, not what it assumes the other component checked.

> **key:** Whenever one server forwards to another, ask two questions. Do both servers agree on what the request *is* (its boundaries, its host, its path)? Does the back end trust the front end's identity for actions that the original user was never allowed to do?

**Quiz:** Which architecture change removes the classic Content-Length versus Transfer-Encoding ambiguity?
A. Adding a second HTTP/1.1 proxy
B. Increasing the Content-Length limit
C. Speaking HTTP/2 from the client all the way to the back end
D. Turning on gzip compression

*Answer:* C. Speaking HTTP/2 from the client all the way to the back end. HTTP/2 frames carry their own lengths, so there is one way to find the end of a request. A front end that downgrades to HTTP/1.1 for the back end brings the ambiguity back. Newer variants of the attack live in that downgrade.

**Quiz:** In ProxyLogon, why did the back end perform privileged actions for an unauthenticated attacker?
A. The attacker cracked an admin password
B. Exchange had no back end
C. The front end forwarded the attacker-routed request using the Exchange server's own Kerberos identity, which the back end trusted
D. The attacker used request smuggling

*Answer:* C. The front end forwarded the attacker-routed request using the Exchange server's own Kerberos identity, which the back end trusted. The front end lent its own credentials to a request whose destination the attacker chose: SSRF with a confused deputy. The fix validated the routing value as a host name. The fix also stopped the front end from authenticating such requests as itself.

## Lesson 15: Detecting server-side attacks and the defence map

Every attack in this course makes the server do something that it normally never does:

- connect somewhere new;
- read a file outside its directory;
- load a class that it never uses;
- write a script into its web root;
- call a cloud API from an unusual place.

Detection means collecting the logs where those actions appear. It also means knowing which signal each attack produces. Prevention means taking the choice away from input and reducing what the server can touch.

**Animation: Which log lights up for which attack**
1. The log sources. Front-door logs see the attacker's request; the others see what the server did because of it.
2. SSRF to cloud metadata: odd URL parameters at the WAF, egress denials, IMDS metric changes, then CloudTrail calls with the role's keys from a new IP.
3. XXE: DOCTYPE in request bodies at the WAF, entity or DTD errors in app logs, and outbound fetches from the XML service.
4. Log4Shell: lookup syntax in headers, outbound LDAP and odd DNS names from Java servers, and the Java process spawning shells.
5. Deserialization, uploads, Spring4Shell, ProxyLogon: new script files in web directories and unusual child processes on the host.
6. Path traversal: ../ and encoded dots in requests, 200 responses for files outside the app, and reads of unusual files by the web process.

**The defence map**, one line per bug class:

- **SSRF**: no full URLs from users; allowlist and resolved-IP checks; no redirects; isolated fetchers; default-deny egress; IMDSv2 with hop limit 1; least-privilege roles.
- **XXE**: disable DTDs in every XML parser (one shared factory); defusedxml in Python; restrict formats that hide XML.
- **Deserialization**: JSON plus schema; never native formats from users; class allowlist filters and HMAC signing if unavoidable.
- **Lookups and expression languages (Log4Shell, OGNL, binding)**: patch fast with an SBOM; never evaluate user text; binding allowlists; egress filtering as the safety net.
- **Path traversal**: IDs not names; normalise then compare whole components.
- **Uploads**: check bytes, rename, store outside the web root, scan, limit size.
- **Smuggling and proxy trust**: reject ambiguous requests; HTTP/2 end to end; back ends validate, not assume.

> **tip:** Two controls appear in almost every row. **Egress filtering** breaks the SSRF, XXE and Log4Shell chains at the network. **Least privilege** for the server's own identity would have limited Capital One's role, the databases that Equifax's stolen credentials reached, and every web shell. Both controls work against bugs that you have not found yet.

**Predict:** Your web app's egress proxy logs a denied connection at 03:12. The connection went from the Java order service to an unknown host on port 389. Nothing else looks wrong. What is your first hypothesis, and what are your next two checks?

*Answer:* Port 389 is LDAP. A Java service that connects to an unknown LDAP server is the classic Log4Shell callback (or another JNDI injection). Next checks:

1. **What that service and the systems that feed it logged immediately before 03:12.** Search for lookup syntax in headers, form fields and stored data passed to the service.
2. **Which Log4j versions are inside that service**, including transitive dependencies (dependency tree, SBOM, or the jar search from lesson 10).

The denial means the chain probably broke at the network. But upgrade anyway, and check for other outbound attempts that the proxy allowed.

**Practice, legally.** Only test systems that you own or have written permission to test. These free, legal labs match this course:

- PortSwigger Web Security Academy: [SSRF](https://portswigger.net/web-security/ssrf), [XXE](https://portswigger.net/web-security/xxe), [insecure deserialization](https://portswigger.net/web-security/deserialization), [path traversal](https://portswigger.net/web-security/file-path-traversal), [file upload](https://portswigger.net/web-security/file-upload) and [request smuggling](https://portswigger.net/web-security/request-smuggling).
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately insecure shop app. Its challenges include XXE and upload flaws.
- On your own machine, the harmless demos in this course. They are the Log4j 2.14.1 versus 2.17.1 lookup test, the JDK XXE test and the pickle stack trace, all with placeholder data.

**Quiz:** A team can do only one thing this quarter. Which control reduces the impact of the widest range of server-side attacks, including ones not yet discovered?
A. Default-deny egress from application servers, with an allowlist and logging
B. A WAF rule for each new CVE
C. Renaming admin URLs
D. Disabling HTTP/2

*Answer:* A. Default-deny egress from application servers, with an allowlist and logging. Egress control breaks SSRF to internal hosts, XXE and Log4Shell callbacks, and many exfiltration paths. Its denials are also evidence. WAF rules lag behind each new variant. Renaming URLs is obscurity, not control.

**Quiz:** CloudTrail shows the EC2 role of your image-resizing service listing S3 buckets from an IP address outside AWS. What does this most likely mean?
A. Normal behaviour for resizing images
B. CloudTrail is misconfigured
C. The bucket is public
D. The instance's temporary credentials were stolen, for example through SSRF to the metadata service, and are being used elsewhere

*Answer:* D. The instance's temporary credentials were stolen, for example through SSRF to the metadata service, and are being used elsewhere. Only the instance should use its role credentials. GuardDuty's InstanceCredentialExfiltration.OutsideAWS finding flags use from an external IP. Revoke the role's sessions, find the SSRF, and check what the attacker read.

## Sources

- [OWASP Cheat Sheet: Server Side Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf)
- [AWS Security Blog: defence in depth with IMDSv2 (MacCarthaigh, 2019)](https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/)
- [AWS EC2 User Guide: Instance Metadata Service and IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-v2-how-it-works.html)
- [AWS VPC User Guide: flow log limitations](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-limitations.html)
- [Capital One: 2019 cyber incident facts](https://www.capitalone.com/digital/facts2019/)
- [Krebs on Security: What we can learn from the Capital One hack](https://krebsonsecurity.com/2019/08/what-we-can-learn-from-the-capital-one-hack/)
- [MIT CISL: A Case Study of the Capital One Data Breach](https://web.mit.edu/smadnick/www/wp/2020-16.pdf)
- [OWASP Cheat Sheet: XML External Entity Prevention](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: XXE](https://portswigger.net/web-security/xxe)
- [OWASP Cheat Sheet: Deserialization](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- [Python docs: pickle (security warning and opcodes)](https://docs.python.org/3/library/pickle.html)
- [Apache Log4j: security vulnerabilities](https://logging.apache.org/log4j/2.x/security.html)
- [Cloudflare: Inside the Log4j2 vulnerability (Graham-Cumming)](https://blog.cloudflare.com/inside-the-log4j2-vulnerability-cve-2021-44228/)
- [Cyber Safety Review Board: Review of the December 2021 Log4j Event](https://www.cisa.gov/sites/default/files/publications/CSRB-Report-on-Log4-July-11-2022_508.pdf)
- [Apache Struts security bulletin S2-045](https://cwiki.apache.org/confluence/display/WW/S2-045)
- [US House Oversight Committee: The Equifax Data Breach](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [Spring: Spring Framework RCE, Early Announcement](https://spring.io/blog/2022/03/31/spring-framework-rce-early-announcement)
- [Unit 42: CVE-2022-22965 (SpringShell) analysis](https://unit42.paloaltonetworks.com/cve-2022-22965-springshell/)
- [PortSwigger Web Security Academy: path traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP Cheat Sheet: File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: HTTP request smuggling](https://portswigger.net/web-security/request-smuggling)
- [Google Project Zero: CVE-2021-26855 root cause analysis](https://googleprojectzero.github.io/0days-in-the-wild/0day-RCAs/2021/CVE-2021-26855.html)
- [DEVCORE: ProxyLogon](https://proxylogon.com/)
