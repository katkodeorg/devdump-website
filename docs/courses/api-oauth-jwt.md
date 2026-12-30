# API security, OAuth and JWT

How APIs know who is calling: the OWASP API Top 10, rate limits, OAuth 2.0 with PKCE, OpenID Connect, JWT validation and its classic bugs, GraphQL, and real token breaches.

Security · Core · 17 lessons · about 170 minutes · https://devdump.katkode.com/courses/api-oauth-jwt

Why it matters: Modern apps are APIs: OAuth flows, token validation mistakes and the OWASP API Top 10.

Prerequisites: [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md), [Broken access control and authorization design](https://devdump.katkode.com/courses/access-control-authz.md)

## What you will learn

- Classify API flaws with the OWASP API Security Top 10 (2023) and design per-caller, cost-aware rate limits
- Explain the OAuth 2.0 roles and walk the authorization code flow with PKCE, state and exact redirect URI matching
- Explain why the implicit and password grants are retired and when client credentials fits
- Tell an ID token from an access token and validate each for its own audience
- Decode a JWT by hand and validate one correctly: pinned algorithm, issuer key, iss, aud, exp, nbf
- Recognise alg none, RS256 to HS256 confusion, kid and jku abuse, and fix them
- Choose token storage, lifetimes and revocation for browser apps, and detect token abuse in logs
- Use Storm-0558, Facebook View As and Salesloft Drift to explain how token systems fail

## Lesson 1: APIs from zero: REST, GraphQL and what a request carries

An **API** (application programming interface: the set of operations one program offers to other programs, the surface you program against) is how almost every modern app talks to its server. A weather app on your phone does not download web pages. It sends a short request such as `GET /forecast?city=Leeds` and gets back data, usually **JSON** (JavaScript Object Notation, text made of nested keys and values), which the app draws however it likes.

The access control course met APIs as the endpoints behind mobile and single-page apps. This course is about how those endpoints know **who is calling** and **what the caller may do**, and about the standards built for that: API keys, OAuth 2.0, OpenID Connect and JWTs.

Every API call is an **HTTP** (HyperText Transfer Protocol) request with four parts:

- a **method**, the verb: `GET` reads, `POST` creates, `PUT` or `PATCH` change, `DELETE` removes;
- a **path**, the thing acted on, such as `/orders/17`;
- **headers**, labelled metadata, including `Authorization`, which carries the caller's credential;
- an optional **body**, usually JSON.

The response has a **status code**. The ones that matter here: `200` OK, `401` (named Unauthorized, but it really means *not authenticated*: no valid credential), `403` Forbidden (authenticated, but not allowed), `404` Not Found, and `429` Too Many Requests.

```
GET /orders/17 HTTP/1.1
Host: api.shop.example
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json

{"id": 17, "status": "shipped", "total": "42.50", "owner": "user-42"}
```
*One API call and its answer. The Authorization header carries a token that says who is calling; lesson 2 covers what that token is.*

**REST** (Representational State Transfer) is the most common style. Roy Fielding, a computer scientist and one of the authors of the HTTP/1.1 specification, defined it in a 2000 PhD dissertation. Fielding explains the name: a well-designed Web application is a network of pages (states), and following a link transfers a *representation* of the next state to you. In practice a "REST API" names each **resource** with a URL (`/orders/17`) and uses the HTTP methods as verbs.

**GraphQL**, which its official site describes as a query language for APIs, was originally developed at Facebook and is now run by the GraphQL Foundation. It usually has one endpoint, `POST /graphql`, and the client writes a query naming exactly the fields it wants, including nested objects, in one round trip.

```
# REST: one URL per resource, the server decides the fields
GET /users/42
GET /users/42/orders?limit=10

# GraphQL: one endpoint, the client chooses fields and nesting
POST /graphql
{"query": "{ user(id: 42) { name orders(first: 10) { id total } } }"}
```
*The same data asked for in the two styles. GraphQL's flexibility is also its risk: lesson 16 covers queries built to be expensive.*

**Animation: One API request, checked twice before data leaves**
1. The app asks for order 17 and sends its token in the Authorization header.
2. Check one, authentication: is the token genuine, unexpired and meant for this API? If not, 401.
3. The API loads the order. Check two, authorization: does order 17 belong to this caller? If not, 403 or 404.
4. Both checks passed, so the data goes back. Skipping either check is one of the top API risks (lesson 3).
5. Without a token the first check fails at once: 401 and nothing is loaded.

**Why APIs are a big attack surface.** A web page shows a user a few buttons. An API exposes every operation and every parameter directly, often with object IDs in the URL. Anyone can call it without your app: with `curl` (a command-line HTTP client), or through an intercepting proxy such as Burp Suite (a web security testing tool from PortSwigger) that shows and edits every request the app makes. So the server must check everything itself, on every request.

> **warn:** Misconception: "Only our app calls this API, so it is private." The app's traffic can be read and replayed by anyone who installs it, and API keys built into an app can be extracted from it. Treat every request as if a stranger typed it by hand.

> **key:** An API request carries two questions: who is calling (authentication, answered by a credential in the request) and may they do this to this object (authorization, answered by the server on every request).

**Quiz:** A request arrives with a valid token for user A, asking for user B's invoice. Which response is right?
A. 401 Unauthorized, because the token is bad
B. 200 OK, because the token is valid
C. 403 Forbidden (or 404 to hide that it exists), because authentication passed but authorization failed
D. 429 Too Many Requests

*Answer:* C. 403 Forbidden (or 404 to hide that it exists), because authentication passed but authorization failed. The token is fine, so authentication passed and 401 would be wrong. The caller is just not allowed this object. 403 says so; many APIs answer 404 so they do not reveal that invoice B exists.

**Quiz:** Your mobile app only shows the 'Delete account' button to admins. Is the API safe?
A. Yes, because users cannot see the button
B. Only if the API itself checks that the caller is an admin, since anyone can send the DELETE request directly
C. Yes, if the app is obfuscated
D. Yes, if the API uses HTTPS

*Answer:* B. Only if the API itself checks that the caller is an admin, since anyone can send the DELETE request directly. Hiding a button is a user interface choice. The DELETE request can be written by hand or replayed from a proxy, so the server must check the role. HTTPS protects the connection, not the decision.

## Lesson 2: API keys, bearer tokens and session cookies

A caller can prove who it is in three common ways, and they answer slightly different questions.

- A **session cookie** (from the authentication course) identifies a logged-in *person* in a browser. The browser sends it automatically.
- An **API key** identifies a calling *program or project*, usually a server talking to another company's API. It is a long random string, often sent in a header such as `X-API-Key`.
- An **access token** says a specific client may do specific things, often *on behalf of* a user, for a limited time. It travels in the `Authorization: Bearer` header.

**Bearer tokens.** RFC 6750 (an RFC, Request for Comments, is a numbered Internet standard document from the IETF, the Internet Engineering Task Force) defines a bearer token as one where *any party in possession of the token (a "bearer") can use the token*. No proof of anything else is needed, like cash or a concert ticket. That is why its advice is strict: send bearer tokens only over TLS, keep them short-lived (it suggests one hour or less), and never put them in page URLs, because URLs end up in browser history, server logs and `Referer` headers.

API keys are bearer credentials too. Their extra weaknesses: they usually never expire, they often grant everything the account can do, and they leak into source code repositories and mobile app files.

Tokens come in two shapes:

- An **opaque token** is a random string with no meaning. The API asks the issuer about it, through a database lookup or the **token introspection** endpoint of RFC 7662, which answers whether the token is `active` and what it allows.
- A **self-contained token**, usually a **JWT** (JSON Web Token, lesson 11), carries its own claims (user, audience, expiry, scope) and a signature. The API checks the signature with the issuer's public key and needs no lookup.

The trade: self-contained tokens are fast and work across many services, but you cannot easily take one back before it expires. Opaque tokens cost a lookup but can be revoked instantly.

**Animation: Two ways an API can check an access token**
1. The client sends a bearer token. Whoever holds it is treated as the caller, so the API must decide quickly whether to trust it.
2. Opaque token: the API asks the issuer on every request (or caches briefly). Revoking means deleting one row, effective at once.
3. Self-contained JWT: the API verifies the signature with keys it fetched once from the issuer. No per-request call, so a stolen token works until its expiry.
4. Many systems mix them: short-lived JWT access tokens checked locally, with long-lived refresh tokens kept opaque and revocable at the issuer.

```
import hashlib, hmac, secrets

KEYS = {}   # key id maps to its hash, owner and scopes (a database)

def issue_key(owner: str, scopes: list[str]) -> str:
    key_id = secrets.token_hex(4)                 # public part, safe to log
    secret = secrets.token_urlsafe(32)            # 256 random bits
    KEYS[key_id] = {"hash": hashlib.sha256(secret.encode()).hexdigest(),
                    "owner": owner, "scopes": scopes}
    return f"sk_{key_id}_{secret}"                # shown to the customer once

def check_key(presented: str, needed_scope: str):
    try:
        _, key_id, secret = presented.split("_", 2)
    except ValueError:
        return None
    rec = KEYS.get(key_id)
    if rec is None:
        return None
    digest = hashlib.sha256(secret.encode()).hexdigest()
    if not hmac.compare_digest(digest, rec["hash"]):
        return None
    return rec["owner"] if needed_scope in rec["scopes"] else None

k = issue_key("shop-backend", ["orders:read"])
print(check_key(k, "orders:read"))        # shop-backend
print(check_key(k, "orders:write"))       # None: key lacks that scope
print(check_key("sk_" + k.split("_")[1] + "_guess", "orders:read"))  # None
```
*An API key done carefully: a non-secret key id plus 256 random bits, only a hash of the secret stored, a constant-time compare, and a scope check. Run it: the wrong scope and a wrong secret both fail.*

> **tip:** Where each credential belongs: browser sessions in a `Secure; HttpOnly; SameSite` cookie (the web security model course); API keys and access tokens in the `Authorization` header over HTTPS; neither in a URL, a log line, or a public repository.

> **warn:** An API key in a mobile app or a web page is public. Anyone can unpack the app and read it. Keys that must stay secret belong on servers; a client that runs on the user's device needs a per-user token instead. Defender view: a fixed prefix like `sk_` lets secret scanners find leaked keys in code; log the key id (never the secret) per request and revoke on any leak.

**Quiz:** A partner sends you their access token as `GET /report?access_token=...`. Which risk does RFC 6750 warn about?
A. The token is too short
B. URLs are stored in browser history and server logs and leak in Referer headers, so the token spreads to places that are not protected
C. Query strings are not encrypted by TLS
D. GET requests cannot carry tokens

*Answer:* B. URLs are stored in browser history and server logs and leak in Referer headers, so the token spreads to places that are not protected. TLS does encrypt the query string on the wire. The problem is everywhere the URL is kept afterwards: logs, proxies, history, analytics, Referer headers. The header or body is the right place.

**Quiz:** Security wants to cut off a stolen token within seconds. Which design makes that easiest?
A. Long-lived self-contained JWTs with no lookup
B. API keys that never expire
C. Putting the token in a cookie
D. Opaque tokens checked against the issuer (introspection), or very short-lived JWTs backed by a revocable refresh token

*Answer:* D. Opaque tokens checked against the issuer (introspection), or very short-lived JWTs backed by a revocable refresh token. A token that is looked up can be deleted. A self-contained token stays valid until its exp unless every API checks a revocation list, which removes most of its advantage. Short lifetimes shrink that window.

## Lesson 3: The OWASP API Security Top 10 (2023), item by item

OWASP (the Open Worldwide Application Security Project, a nonprofit that publishes free application security guidance) keeps a separate Top 10 for APIs, because APIs fail in their own ways. The first list came out in 2019; the current edition is **2023**. Each item has an id like `API1:2023`. This lesson walks all ten with an example of each, so you can name what you find.

**Animation: The OWASP API Security Top 10, 2023 edition**
1. Ten risks, ordered by OWASP's ranking. They fall into a few families, highlighted one at a time next.
2. Authorization, three of the top five: per object (API1), per field (API3), per function (API5). The access control course covered these in depth.
3. Authentication (API2): weak login protection, unchecked tokens, credentials in URLs. Lessons 5 to 15 of this course live here.
4. Abuse by volume: resources (API4) and business flows (API6), such as scalping stock or draining paid SMS credit. Lesson 4.
5. The API as a client of others: fetching user-supplied URLs (API7) and trusting partner APIs (API10).
6. Operations: settings left unsafe (API8) and endpoints nobody remembers exist (API9).

**API1, Broken Object Level Authorization (BOLA)**: the API takes an object id from the caller and never checks the caller may touch that object. It is IDOR (insecure direct object reference) in API form. **API3, Broken Object Property Level Authorization**: per-field mistakes, combining *excessive data exposure* (returning fields the caller should not see) and *mass assignment* (accepting fields the caller should not set). **API5, Broken Function Level Authorization**: a normal user can call an admin operation. The access control course worked through all three, and through the Peloton (2021) and Optus (2022) API exposures, so here we only recall them.

**API2, Broken Authentication.** OWASP's example: a login mutation is limited to three attempts per minute, but GraphQL lets one HTTP request carry many queries, so an attacker sends hundreds of password guesses per request. Other cases: sensitive changes (email, password) without asking for the password again, tokens accepted without checking signature or expiry, and credentials in URLs.

**API4, Unrestricted Resource Consumption.** OWASP's example: a forgot-password flow sends an SMS through a paid provider at USD 0.05 a message; a script calls it tens of thousands of times and the company loses thousands in minutes. Limits must cover money and third-party calls, not just CPU.

**API6, Unrestricted Access to Sensitive Business Flows.** Nothing is broken in the code, but a flow is harmful when automated: bots buying a whole stock of consoles to resell, or scripts creating accounts to farm referral credit.

**API7, Server Side Request Forgery (SSRF)**: the API fetches a URL the user supplied (a profile picture *from URL*, a webhook) without validation, so an attacker makes the server request internal addresses it can reach and they cannot.

**API8, Security Misconfiguration**: verbose error messages with stack traces, missing TLS, permissive CORS (Cross-Origin Resource Sharing, the cross-origin rules from the web security model course), unneeded HTTP methods left on.

**API9, Improper Inventory Management.** OWASP's example: rate limiting lived in a gateway in front of `api.socialnetwork.owasp.org`, but a forgotten `beta.api.socialnetwork.owasp.org` host ran the same code without it, so 6-digit reset codes could be brute-forced there. Old versions (`/v1`), debug endpoints and dormant hosts all count. The Optus endpoint was dormant but reachable.

**API10, Unsafe Consumption of APIs**: trusting data from partner APIs more than user input, for example following a partner's redirect blindly. Inbound webhooks count too: verify each one's HMAC signature and timestamp before acting on it.

```
import requests

PARTNER = "https://records.partner.example/store"

def store_record_bad(record: dict):
    # VULNERABLE: follows any redirect, no timeout, trusts whatever comes back
    r = requests.post(PARTNER, json=record)
    return r.json()

def store_record(record: dict):
    r = requests.post(PARTNER, json=record, timeout=5,
                      allow_redirects=False)       # a 3xx is an error here
    if r.status_code != 200:
        raise RuntimeError(f"partner returned {r.status_code}")
    data = r.json()
    if not isinstance(data.get("id"), str) or len(data["id"]) > 64:
        raise ValueError("unexpected partner response")  # validate like user input
    return {"id": data["id"]}                      # keep only what you need
```
*API10 in code. In OWASP's scenario a compromised partner answers 308 Permanent Redirect; the vulnerable version follows it and re-sends the same body (tested: the requests library repeats a POST body on 308). The fix refuses redirects, sets a timeout, and validates the response like user input.*

> **key:** Most of the API Top 10 is not exotic. It is a missing check (who owns this, who may call this, how many times), a forgotten endpoint, or misplaced trust in another system.

**Quiz:** A researcher finds `beta.api.example.com` serving the same reset-password endpoint as production, without the rate limit production has. Which item is this mainly?
A. API9 Improper Inventory Management, with API4 as the consequence
B. API1 BOLA
C. API7 SSRF
D. API3 Broken Object Property Level Authorization

*Answer:* A. API9 Improper Inventory Management, with API4 as the consequence. This is OWASP's own API9 scenario: an unmanaged host runs old or duplicate code without the controls production has. The missing rate limit (API4) is the impact, but the root cause is not knowing what is deployed.

**Quiz:** An API endpoint `POST /avatar` takes `{"url": "..."}` and downloads the image server-side. Which risk should you test first?
A. API6 business flows
B. API7 server-side request forgery: the server could be made to fetch internal addresses
C. API2 broken authentication
D. API9 inventory

*Answer:* B. API7 server-side request forgery: the server could be made to fetch internal addresses. Any time the server fetches a caller-chosen URL, the caller borrows the server's network position. Allowlist schemes and hosts, block internal ranges after DNS resolution, and do not return raw responses.

## Lesson 4: Rate limits, quotas and resource exhaustion

Every request costs something: CPU, memory, database time, bandwidth, and sometimes real money when the API calls a paid service (SMS, email, maps, AI models). **Rate limiting** caps how many requests a caller may make per unit of time. Without it, one script can cause a **denial of service** (DoS: legitimate users are denied because resources are used up), run up a bill, or brute-force a code.

RFC 6585 defines the status code for it: `429 Too Many Requests`, optionally with a `Retry-After` header saying how long to wait.

The most common algorithm is the **token bucket** (the "tokens" here are permits, not credentials). Each caller has a bucket holding up to *capacity* tokens. Each request spends one; the bucket refills at a steady *rate*. A full bucket allows a short burst, and the long-run average can never exceed the refill rate.

Tiny example: capacity 5, refill 1 token per second. A script fires 8 requests in the first 0.7 seconds, then 2 more at 3.0 and 3.1 seconds.

**Predict:** With capacity 5 and a refill of 1 per second, how many of the first 8 requests (sent between 0.0 and 0.7 s) succeed?

*Answer:* **Five.** The bucket starts full, so the first five pass, each taking one token (with a little refill in between: 4, then 3.1, 2.2, 1.3, 0.4 left). Requests 6 to 8 arrive while fewer than 1 token is left, so they get 429. By 3.0 s the bucket has refilled to 3.0 tokens (0.7 plus 2.3 seconds of refill), so the last two pass.

**Animation: Token bucket, capacity 5, refill 1 per second**
1. Ten requests from one API key, at the times shown. The bucket starts full with 5 tokens.
2. The burst: each request spends a token while 0.1 s of refill adds back 0.1. Five pass, leaving 0.4.
3. Requests 6 to 8 find less than one token. They are refused with 429 and spend nothing, so the bucket keeps refilling (0.5, 0.6, 0.7).
4. After 2.3 quiet seconds the bucket holds 3.0 tokens, so both late requests pass. The average stays at most 1 per second plus the burst of 5.

```
import time

class TokenBucket:
    """Allow bursts up to `capacity`, refilling at `rate` tokens per second."""
    def __init__(self, capacity: float, rate: float):
        self.capacity, self.rate = capacity, rate
        self.tokens, self.last = capacity, 0.0

    def allow(self, now: float, cost: float = 1.0) -> bool:
        elapsed = now - self.last
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False                      # caller answers 429 Too Many Requests

buckets = {}                              # one bucket per API key or account

def check(caller_id: str, now: float, cost: float = 1.0) -> int:
    b = buckets.setdefault(caller_id, TokenBucket(capacity=5, rate=1))
    return 200 if b.allow(now, cost) else 429

# A script sends 8 requests in the first second, then 2 more at t = 3 s
times = [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 3.0, 3.1]
print([check("key-A", t) for t in times])
# [200, 200, 200, 200, 200, 429, 429, 429, 200, 200]
```
*The same bucket in Python, one per caller id. Running it prints exactly the statuses in the figure. In production the counters live in a shared store such as Redis (an in-memory key-value database) so every server instance sees the same bucket.*

**What to key the limit on.** Per IP address alone fails twice: attackers spread requests over many addresses (Optus said its attacker rotated through tens of thousands), and many honest users share one address behind a company or mobile carrier gateway. Limit per account, per API key or per token, and per IP for anonymous endpoints such as login and signup.

**Charge by cost, not just count.** Sending an SMS should cost more than reading a profile; a GraphQL query should cost by the work it asks for (lesson 16). Also cap page sizes (`limit=1000000` should become 100), request body sizes, upload sizes and execution time, and set spending caps with paid providers.

> **warn:** Limits enforced only at one gateway disappear on any path that skips the gateway: a beta host, an internal route, an old API version. Apply the limit in the service, or make sure every route goes through the gateway.

**Business flows (API6)** need more than counting, because a scalper's bots can each stay under the limit. Defences OWASP lists include device fingerprinting (refusing unexpected clients such as headless browsers), human detection such as a CAPTCHA, spotting non-human patterns (add to cart and checkout in under a second), and blocking Tor exit nodes and well-known proxies. Business rules such as one unit per customer help too.

**Defender view.** Log every 429 with the key it was counted against. Alert on spikes of 429s, on one account touching many objects, and on spend with paid providers rising faster than signups. Respond by tightening the specific limit, blocking the key or account, and checking whether codes or data were obtained before the limit hit.

**Quiz:** Login is limited to 5 attempts per minute per IP address. An attacker has 10,000 IP addresses. What is the most useful extra limit?
A. A per-account limit on failed logins (with care not to let attackers lock out real users)
B. A lower per-IP limit of 1 per minute
C. Blocking all IPv6 addresses
D. Returning 404 instead of 401

*Answer:* A. A per-account limit on failed logins (with care not to let attackers lock out real users). Spread across 10,000 addresses, each IP stays under any per-IP limit. Counting failures per target account (and watching global failure rates) catches the attack. Prefer slowing down or step-up checks over hard lockout, which attackers can abuse.

**Quiz:** Your API calls an SMS provider for password resets. Which control most directly stops a cost attack?
A. Gzip the response
B. Use a JWT instead of a session
C. A strict per-phone-number and per-account limit on reset SMS, plus a spending cap and alert with the provider
D. Return 429 only after 10,000 requests

*Answer:* C. A strict per-phone-number and per-account limit on reset SMS, plus a spending cap and alert with the provider. OWASP's API4 example is exactly this: each request triggers a paid message. Limiting per target and capping spend bounds the damage even if one limit is bypassed.

## Lesson 5: OAuth 2.0: delegated access without sharing a password

Picture 2007. A photo printing website wants to print the pictures you keep on a photo-sharing site. The easy way: ask for your photo-site username and password, log in as you, and download. The OAuth 2.0 specification (RFC 6749) opens with exactly this example and lists what goes wrong:

- the printing site stores your password, usually in clear text, for later;
- it gets *everything* your account can do, not just reading photos, for as long as it likes;
- you cannot cut off just this one site without changing your password for all of them;
- if the printing site is breached, your password and all your data go with it.

**OAuth** grew out of that problem. According to oauth.net's history, it started in November 2006 when Blaine Cook, working on Twitter's OpenID implementation (OpenID: an older standard for signing in to many sites with one identity), looked for a way to use OpenID with the Twitter API to delegate authentication; a small group wrote a proposal for an *open protocol*, and the OAuth Core 1.0 final draft was released on 3 October 2007. OAuth 1.0 became RFC 5849 in April 2010, and **OAuth 2.0**, a redesign that is not backward compatible, became RFC 6749 in October 2012.

The idea: instead of your password, the printing site gets an **access token**, which RFC 6749 describes as a string denoting a specific scope, lifetime and other access attributes, issued with your approval. That is **delegated access**: you let one app act for you, a little, for a while.

OAuth names four **roles**:

- **Resource owner**: who can grant access. Usually you, the end user.
- **Client**: the application asking for access, here the printing site. "Client" says nothing about where it runs; a server, a phone app or JavaScript in a browser can all be clients.
- **Authorization server**: the server that authenticates you, asks for your consent and issues tokens. Here, the photo site's login service.
- **Resource server**: the API holding the data, here the photo API, which accepts access tokens.

A **scope** is a named slice of permission, such as `photos.read`. The client asks for scopes, you approve them, and the token carries them.

**Animation: Password sharing versus OAuth delegation**
1. The old way: you hand the printing site your password and it logs in as you, with full power, indefinitely.
2. OAuth: you log in at the photo site's own authorization server, never at the printing site, and approve one scope.
3. The authorization server issues an access token to the client: scoped to reading photos and short-lived.
4. The client calls the API with the token. You can revoke this one client later without changing your password.

```
# What the client finally receives from the authorization server (RFC 6749, 5.1)
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"access_token": "2YotnFZFEjr1zCsicMWpAA",
 "token_type": "Bearer",
 "expires_in": 3600,
 "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA",
 "scope": "photos.read"}

# And how it uses the access token at the resource server
GET /photos HTTP/1.1
Host: photos.example
Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA
```
*A token response and its use. expires_in is in seconds; the refresh token (lesson 9) gets new access tokens later. Cache-Control: no-store keeps tokens out of caches. Token values are RFC 6749's examples.*

**Clients come in two types** (RFC 6749, section 2.1). A **confidential client** can keep a secret, such as a client secret or private key, because it runs on a server you control. A **public client** cannot: a mobile app or a single-page JavaScript app ships to the user's device, where anything inside it can be read. This difference drives much of the rest of this course, because a public client cannot prove its identity with a secret at the token endpoint.

> **key:** OAuth is about **authorization**: letting a client act on a user's behalf with limited scope. The access token is meant for the resource server, not for the client to learn who the user is. Logging users in needs OpenID Connect (lesson 10).

> **warn:** Misconception: "Sign in with X" means OAuth logged you in. Plain OAuth only says some client got a token. Building login on raw access tokens has caused real impersonation bugs; OpenID Connect adds the missing pieces.

**Quiz:** Which problem does OAuth delegation solve that sharing a password does not?
A. It makes the user's password longer
B. It encrypts the photos
C. It removes the need for any login
D. The client gets a limited, revocable token for chosen scopes instead of the user's full credentials

*Answer:* D. The client gets a limited, revocable token for chosen scopes instead of the user's full credentials. This is RFC 6749's opening argument: scoped, time-limited, individually revocable tokens instead of the password with full power. The user still logs in, at the authorization server.

**Quiz:** A single-page app written in JavaScript, served to browsers, wants to use OAuth. What client type is it?
A. Confidential, because it uses HTTPS
B. Public, because any secret shipped to the browser can be read by the user
C. Confidential, if the secret is minified
D. Neither; browsers cannot use OAuth

*Answer:* B. Public, because any secret shipped to the browser can be read by the user. Anything delivered to the browser is visible, so it cannot hold a client secret. Public clients rely on PKCE (next lesson), or on a backend that acts as a confidential client (lesson 15).

## Lesson 6: The authorization code flow with PKCE, step by step

A **grant** is a way of obtaining a token. The one to know is the **authorization code grant**. It uses two addresses on the authorization server: the **authorization endpoint**, where the browser is sent to log in and consent, and the **token endpoint**, where the client collects tokens. Its trick is to keep the token out of the browser's address bar: the browser carries only a short-lived, single-use **authorization code**, and the client swaps that code for tokens in a direct call (from its server or, for a mobile or browser app, from the app itself) to the **token endpoint**.

RFC 6749 says a code must expire shortly after it is issued, recommends at most 10 minutes, and says it must not be used more than once.

That swap has a weakness. RFC 7636 describes the **authorization code interception attack** on phones: the redirect back to a mobile app often uses a custom URL scheme like `photoprint://callback`, and a malicious app can register the same scheme and receive the code. A public client, an app on the user's device, cannot keep a secret, so whoever holds the code can redeem it.

The fix is **PKCE** (Proof Key for Code Exchange, which RFC 7636 says is pronounced "pixy"). Before redirecting, the client invents a random secret, the **code verifier**, keeps it, and sends only its SHA-256 hash, the **code challenge**. At the token endpoint it must show the verifier itself. A thief who intercepts the code never saw the verifier, and cannot work it back out of the hash.

**Animation: Authorization code flow with PKCE**
1. You click Connect photos. The client creates a random code verifier and a random state value and remembers both for this browser session.
2. The client redirects the browser to the authorization endpoint with its client_id, redirect_uri, scope, state and code_challenge (the verifier's hash), never the verifier.
3. The authorization server checks the redirect_uri against the registered list, authenticates you (password, MFA, passkey) and shows a consent screen for photos.read.
4. It redirects back to the registered redirect_uri with a one-time code and the same state. The client checks that state matches what it stored.
5. Back channel: the client posts the code and the original verifier to the token endpoint. The server hashes the verifier and compares it with the stored challenge.
6. Match: the code is burned and tokens are issued directly to the client, never through the browser's address bar.
7. The client calls the API with the access token.

```
import base64, hashlib, hmac, secrets

def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")

def new_verifier() -> str:
    # 32 random bytes become 43 base64url characters (RFC 7636, section 4.1)
    return b64url(secrets.token_bytes(32))

def s256(verifier: str) -> str:
    # code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))
    return b64url(hashlib.sha256(verifier.encode("ascii")).digest())

# 1. Client, before redirecting: keep the verifier, send only the challenge
verifier = new_verifier()
challenge = s256(verifier)
print(len(verifier), len(challenge))          # 43 43

# 2. Authorization server, at the token endpoint: recompute and compare
def check(stored_challenge: str, presented_verifier: str) -> bool:
    return hmac.compare_digest(s256(presented_verifier), stored_challenge)

print(check(challenge, verifier))             # True: the real client
print(check(challenge, new_verifier()))       # False: a thief with only the code

# The worked example from RFC 7636, Appendix B
print(s256("dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"))
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
```
*PKCE in Python: 32 random bytes become a 43-character verifier; the S256 challenge is the base64url of its SHA-256. The last line reproduces RFC 7636's own Appendix B example exactly.*

**Animation: Why an intercepted code is useless with PKCE**
1. The real app starts the flow with a challenge and keeps the verifier in its own memory.
2. The redirect comes back as photoprint://cb?code=... but a malicious app registered the same scheme and the OS delivers the code to it.
3. The thief redeems the code, but has to guess a verifier that hashes to E9Me... It cannot, so the token endpoint refuses.

**PKCE everywhere.** It was designed for mobile apps, but RFC 9700 (the OAuth 2.0 Security Best Current Practice, published January 2025) says public clients **must** use PKCE and recommends it for confidential clients too, because it also blocks *code injection*: an attacker pushing a stolen code into a victim's session. It says to use the `S256` method, since the alternative `plain` method sends the verifier itself, and that servers must stop a downgrade by refusing a `code_verifier` when no challenge was sent.

**Defender view.** Authorization servers should log every token request with client_id, whether PKCE was used, and failures. A spike of `invalid_grant` errors for one client, or a code redeemed twice (RFC 6749 says to deny the second use and revoke tokens issued from that code), points at interception or replay.

> **key:** The code travels through the browser, so assume it can leak. PKCE ties redeeming it to a secret that never left the client that started the flow.

**Quiz:** Why does the client send the challenge (a hash) in the first redirect and the verifier only at the token endpoint?
A. The front-channel redirect can be observed or intercepted, so it carries only a value that cannot be reversed; the secret goes only on the direct TLS call
B. Hashes are shorter, so URLs stay under length limits
C. The token endpoint cannot compute SHA-256
D. To make the flow faster

*Answer:* A. The front-channel redirect can be observed or intercepted, so it carries only a value that cannot be reversed; the secret goes only on the direct TLS call. Anything in the browser redirect may leak (malicious apps, logs, history). SHA-256 cannot be inverted, so seeing the challenge does not reveal the verifier. Only the party that created the verifier can complete the exchange.

**Quiz:** An authorization server receives a token request with a valid code and a code_verifier, but no challenge was sent when that code was requested. What should it do?
A. Accept: the verifier proves possession
B. Accept, but log a warning
C. Reject: RFC 9700 says to accept a code_verifier only if a code_challenge was present, to stop PKCE downgrade
D. Ask the user to log in again

*Answer:* C. Reject: RFC 9700 says to accept a code_verifier only if a code_challenge was present, to stop PKCE downgrade. If servers accepted a verifier with no challenge on record, an attacker could start the flow without PKCE and still look PKCE-compliant later. The verifier means nothing without the earlier commitment.

## Lesson 7: Redirect URIs, the state parameter and OAuth CSRF

The code (or, in older flows, the token) is delivered to whatever **redirect URI** the authorization request names. If the authorization server can be talked into redirecting to an attacker's address, the attacker receives the code. So each client **registers** its redirect URIs in advance, and the server compares.

The question is how strictly. RFC 9700 describes a client that registered the pattern `https://*.somesite.example/*`, meaning any subdomain, and a naive server that treated `*` as "any characters", which also matches `https://attacker.example/.somesite.example`. Its rule now: authorization servers **must use exact string matching** of redirect URIs (the only exception is the port number for native apps using a localhost address).

```
from urllib.parse import urlsplit

CLIENTS = {"photoprint": {"site": "https://photoprint.example",
                          "redirect_uris": ["https://photoprint.example/cb"]}}

def redirect_ok_bad(client_id: str, redirect_uri: str) -> bool:
    # VULNERABLE: "does it start with the client's site?"
    return redirect_uri.startswith(CLIENTS[client_id]["site"])

def redirect_ok(client_id: str, redirect_uri: str) -> bool:
    # FIXED: exact string match against registered URIs (RFC 9700, 2.1)
    return redirect_uri in CLIENTS[client_id]["redirect_uris"]

for uri in ["https://photoprint.example/cb",
            "https://photoprint.example.evil.example/cb",
            "https://photoprint.example/logout?next=https://evil.example"]:
    print(urlsplit(uri).hostname, redirect_ok_bad("photoprint", uri),
          redirect_ok("photoprint", uri))
# photoprint.example True True
# photoprint.example.evil.example True False
# photoprint.example True False
```
*Prefix matching, a common home-grown check, accepts another host and any path on the client's host. Exact matching against the registered list rejects both. Run it to see the three results.*

Why would a same-host path matter? Because of **open redirectors**: endpoints like `/logout?next=...` that forward the browser anywhere. If the code lands on such a page, the browser carries it on, and the full URL, code included, can leak to the next site through the `Referer` header. RFC 9700 says clients and authorization servers must not expose open redirectors.

The second problem is the opposite direction: an attacker pushing *their* code into *your* browser. RFC 6749 calls this **CSRF against the redirect URI** (cross-site request forgery, from the web security model course: making a victim's browser send a request the victim did not intend).

**Animation: OAuth CSRF: linking the victim to the attacker's account**
1. The attacker starts a flow with their own account, approves it, and stops before their browser visits the callback. They now hold a valid code for the attacker's account.
2. They get the victim's browser to load the client's callback with that code, for example through a hidden image on a web page.
3. A client that does not check state redeems code A inside the victim's session. The victim is now connected to the attacker's account, and anything they save goes there.
4. With state: the client only accepts a callback whose state equals the random value it stored for this browser. The forged callback has none, so it is rejected.

**The defences, from RFC 9700.** The client must prevent CSRF at its redirect endpoint. Three accepted ways:

1. A one-time, unguessable **state** value bound to the user's browser session, checked on return.
2. **PKCE**, if the client has confirmed the authorization server enforces it: the attacker's code was issued against the attacker's challenge, so the victim's session holds the wrong verifier and the exchange fails.
3. In OpenID Connect, the **nonce** (lesson 10).

RFC 9700 also covers **mix-up attacks**, where a client that talks to several authorization servers is tricked into sending a code to the wrong one; the defence is the `iss` (issuer) parameter in the response, defined in RFC 9207, which tells the client who really answered.

> **warn:** Misconception: state is optional decoration. Without state, PKCE, or nonce, any OAuth client can be logged into an attacker's account. RFC 6749 and RFC 9700 both make CSRF protection a must.

> **tip:** Defender view: log redirect URI mismatches at the authorization server (someone probing for a lax match), and log state mismatches at the client. Both are rare in honest traffic. Review registered redirect URIs as part of any client onboarding, and remove wildcards.

**Quiz:** A client registered `https://app.example/callback`. Which redirect URI should the server accept?
A. Only `https://app.example/callback`, character for character
B. `https://app.example/callback?next=/home`
C. `https://app.example/callback/../logout`
D. Any URL starting with `https://app.example/`

*Answer:* A. Only `https://app.example/callback`, character for character. RFC 9700 requires exact string matching. Extra query parameters, path tricks or prefix matches each open a route for the code to reach somewhere the client did not intend.

**Quiz:** A client uses PKCE correctly against a server that enforces it, but sends no state. Is it exposed to the OAuth CSRF attack shown above?
A. Yes, state is the only defence
B. No: RFC 9700 allows relying on PKCE for CSRF protection, because the injected code was bound to the attacker's challenge and the victim's verifier will not match
C. Only on mobile
D. Yes, unless the code is a JWT

*Answer:* B. No: RFC 9700 allows relying on PKCE for CSRF protection, because the injected code was bound to the attacker's challenge and the victim's verifier will not match. When the server enforces PKCE, the attacker's code can only be redeemed with the attacker's verifier. The victim's session holds a different verifier, so the exchange fails. state is still useful for carrying application data.

## Lesson 8: Retired grants (implicit and password) and client credentials

RFC 6749 defined four grant types. Two are now retired, one remains for machines, and the authorization code grant you just learned is the main one.

**The implicit grant** (`response_type=token`) was RFC 6749's simplified flow for JavaScript apps in the browser. It skipped the code: the authorization server put the **access token itself** in the redirect URL's fragment (the part after `#`), for example `https://app.example/cb#access_token=...`. RFC 6749 explains the name: the grant is implicit because no intermediate credential, such as an authorization code, is issued. RFC 10017, the browser-based apps best practice, adds the history: before CORS was widespread, browser apps could not easily call a token endpoint on another domain, and only the fragment could be read and cleared by script without reloading the page.

**Animation: The implicit grant: the token travels through the browser**
1. The app asks for a token directly: response_type=token, no code, no back channel.
2. The access token comes back in the URL fragment. It now sits in the address bar and the browser history.
3. Any script on the page can read it, and RFC 9700 lists further leak paths: an open redirector forwarding the fragment, and Referer headers to third parties.
4. Worse, the client cannot tell a token it requested from one injected by an attacker, and there is no standard way to bind the token to the client.

RFC 9700 says clients **should not** use the implicit grant, or any response type that puts an access token in the authorization response, because of leakage and replay, and because there is no standard way to sender-constrain such tokens. Use the authorization code grant with PKCE instead. **OAuth 2.1**, an IETF draft that folds OAuth 2.0 and its security updates into one document, omits the implicit grant entirely.

**The resource owner password credentials grant** let a client collect the user's username and password and send them to the token endpoint. RFC 6749 mentions using it to migrate clients that stored users' passwords. RFC 9700 says it **must not** be used: it exposes credentials to the client, trains users to type passwords outside the authorization server (exactly what phishing relies on), and does not work with multi-step logins such as MFA or WebAuthn. OAuth 2.1 omits it too.

**The client credentials grant** stays. It is for a program acting *for itself*, with no user: a billing service calling the invoicing API overnight. The client authenticates to the token endpoint with its own credentials and gets a token for the resources under its control (RFC 6749, section 4.4). It is a confidential-client-only grant. One more grant you will meet, an extension to RFC 6749, is the **device authorization grant** (RFC 8628) for TVs and command-line tools, which are public clients with no secret: the device shows a short code that you type on another device; attackers abuse it in device code phishing.

The client credentials grant's risks are those of API keys: the client secret must stay on the server, be rotated, and be scoped narrowly. Stronger options than a shared secret are a signed JWT assertion made with the client's private key (RFC 7523) or mutual TLS (mTLS, where the client also presents a certificate during the TLS handshake, RFC 8705).

```
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
Authorization: Basic YmlsbGluZy1zdmM6c2VjcmV0LWZyb20tdmF1bHQ=

grant_type=client_credentials&scope=invoices:read

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"access_token": "eyJhbGciOiJSUzI1NiIs...", "token_type": "Bearer",
 "expires_in": 300, "scope": "invoices:read"}
```
*A client credentials request. The Basic header is base64 of client_id:client_secret (here billing-svc:secret-from-vault, an encoding, not encryption). No refresh token is needed: the service just asks again.*

> **key:** Modern OAuth in one line: authorization code with PKCE for anything with a user, client credentials for machine to machine, and nothing that puts tokens in URLs or passwords in clients.

> **tip:** Defender view: an authorization server can simply disable the implicit and password grants for every client and log any request that tries them. In an audit, a client still configured for `response_type=token` or `grant_type=password` is a finding.

**Quiz:** An old single-page app uses the implicit grant. What is the recommended migration?
A. Switch to the password grant so the app controls login
B. Keep implicit but shorten token lifetime to one day
C. Move tokens from the fragment to the query string
D. Use the authorization code grant with PKCE, or a backend that handles OAuth for the page

*Answer:* D. Use the authorization code grant with PKCE, or a backend that handles OAuth for the page. RFC 9700 and OAuth 2.1 point browser apps to code plus PKCE. The query string is even worse than the fragment, since it is sent to servers and logged; the password grant is forbidden.

**Quiz:** A nightly job with no user involved needs to read invoices from an internal API. Which grant fits?
A. Client credentials, with a secret or key kept on the server and a narrow scope
B. Implicit
C. Authorization code with PKCE and a fake user
D. Password grant with a service account's password

*Answer:* A. Client credentials, with a secret or key kept on the server and a narrow scope. No user means nothing to delegate. Client credentials gives the service a token in its own name; keep the credential in a secret store, scope it to invoices:read, and rotate it.

## Lesson 9: Scopes, consent phishing and refresh token rotation

**Scopes** are the user-visible half of least privilege. A client should ask for the smallest scopes it needs, and RFC 9700 says access tokens should be restricted to the minimum privileges, ideally to one resource server (its audience) and to specific actions.

The consent screen is also an attack surface. **Consent phishing** (Microsoft's term; also called an illicit consent grant) skips stealing passwords entirely. The attacker registers an ordinary OAuth app with a trustworthy-sounding name, sends a link, and the victim logs in on the *real* identity provider's page and clicks Accept. Microsoft's guidance notes that because a legitimate provider hosts the screen, users trust it. The app now holds tokens with whatever scopes were accepted, such as reading mail or files, and MFA does not stop it, because the user really did log in.

> **warn:** Changing the password does not reliably remove an app's granted consent. RFC 9700 only says servers *may* revoke refresh tokens on a password change, and the consent record itself stays. Response to consent phishing means finding and revoking the app's consent and tokens, not just resetting credentials.

**Refresh tokens.** Access tokens should be short-lived. A **refresh token** is a longer-lived credential the client sends to the token endpoint (`grant_type=refresh_token`) to get a new access token without bothering the user. RFC 9700 notes that refresh tokens are attractive targets because they represent the full scope granted to the client and are not tied to one resource server.

For public clients, which cannot authenticate when refreshing, RFC 9700 requires one of two protections:

- **Sender-constrained** refresh tokens, cryptographically bound to the client instance with mTLS (RFC 8705) or DPoP (Demonstrating Proof of Possession, RFC 9449, where the client signs each request with a private key it holds).
- **Refresh token rotation**: every refresh returns a new refresh token and invalidates the old one, while the server remembers the chain.

**Animation: Refresh token rotation catches a replayed token**
1. Malware copies the app's refresh token RT1. Both the app and the attacker now hold it.
2. The app refreshes first. The server issues a new access token and RT2, and marks RT1 as used, remembering that both belong to one family.
3. The attacker presents RT1. A used token coming back means two parties hold it. The server cannot tell which is honest, so it revokes the whole family.
4. The app's RT2 is now dead too. The user has to log in again, a small cost for stopping the theft. Had the attacker gone first, the app's later refresh would trip the same alarm.

```
import secrets

TOKENS = {}      # refresh token maps to {"family": id, "used": bool}
REVOKED = set()  # families that were cut off

def issue(family=None):
    rt = secrets.token_urlsafe(32)
    TOKENS[rt] = {"family": family or secrets.token_hex(4), "used": False}
    return rt

def refresh(rt):
    rec = TOKENS.get(rt)
    if rec is None or rec["family"] in REVOKED:
        return "invalid_grant", None
    if rec["used"]:                      # an already-spent token came back
        REVOKED.add(rec["family"])       # replay: revoke the whole family
        return "invalid_grant, reuse detected", None
    rec["used"] = True
    return "ok", issue(rec["family"])    # rotate: new refresh token each time

rt1 = issue()                  # user logs in
stolen = rt1                   # malware copies the refresh token
status, rt2 = refresh(rt1)     # app refreshes normally
print(status)                  # ok
status, _ = refresh(stolen)    # attacker replays the old one
print(status)                  # invalid_grant, reuse detected
status, _ = refresh(rt2)       # the app's current token is now dead too
print(status)                  # invalid_grant: user must log in again
```
*Rotation with reuse detection, the behaviour RFC 9700 section 4.14 describes. Running it prints ok, then reuse detected, then invalid_grant for the app's newer token.*

**Case: Salesloft Drift, August 2025.** Drift, a sales chat product from the company Salesloft, was connected through OAuth to many companies' Salesforce instances (Salesforce is a cloud customer relationship service). Google Threat Intelligence Group (GTIG, Google's threat research team) reported that from as early as 8 August to at least 18 August 2025, an actor it tracks as UNC6395 used **stolen OAuth access and refresh tokens** belonging to the Drift integration to export large volumes of data from many companies' Salesforce instances, then searched it for secrets such as Amazon Web Services (AWS) access keys (which start with `AKIA`), passwords and tokens for Snowflake, a cloud data platform.

No user was phished and no MFA was bypassed: the integration's tokens were the keys. On 20 August Salesloft and Salesforce revoked all active Drift access and refresh tokens. GTIG later found tokens for the Drift Email integration were also abused against a small number of Google Workspace accounts, and advised customers to treat every token connected to Drift as compromised.

> **tip:** Defender view: keep an inventory of third-party OAuth apps and their scopes; alert on new consents to high-privilege scopes, on an integration user running bulk exports or unusual queries, and on token use from Tor or new networks (GTIG listed Tor exit nodes and `python-requests` user agents among its indicators). Respond by revoking the app's grants and tokens, then rotating any secrets the data contained.

**Quiz:** A user fell for consent phishing yesterday and granted a fake app `Mail.Read`. IT resets the user's password and MFA. What is still true?
A. The app is certainly cut off, because tokens depend on the password
B. The app may still read mail with its existing tokens, and its consent remains, until the consent and tokens are revoked
C. The app can now read files too
D. Nothing changed, because MFA blocked the attack

*Answer:* B. The app may still read mail with its existing tokens, and its consent remains, until the consent and tokens are revoked. The grant is a separate object from the password; some providers revoke refresh tokens on a password change, but you cannot count on it and access tokens live until expiry. Revoke the consent and tokens, review the app's activity logs, and block it tenant-wide.

**Quiz:** Under refresh token rotation, the server sees an already-used refresh token presented again. What does RFC 9700 describe?
A. Accept it once more as a grace period
B. Ask the client to send its password
C. Revoke the active refresh token for that grant, since it cannot tell whether the attacker or the real client sent the old one
D. Ignore it and log nothing

*Answer:* C. Revoke the active refresh token for that grant, since it cannot tell whether the attacker or the real client sent the old one. Reuse means two parties hold the chain. Killing the active token stops the attacker at the cost of making the real user log in again.

## Lesson 10: OpenID Connect: logging users in with an ID token

OAuth tells an API that a client may act for someone. It does not tell the *client* who that someone is. **OpenID Connect** (OIDC), which its specification describes as a simple identity layer on top of OAuth 2.0, adds exactly that. The authentication course met it as one of the two SSO protocols; here are the mechanics.

In OIDC terms the authorization server is the **OpenID Provider** (OP, for example a company's identity provider or a big consumer account service) and the client is the **Relying Party** (RP: it relies on the provider's statement about the user). The client asks for the scope `openid`, runs the same authorization code flow with PKCE, and the token response now contains an extra token: the **ID token**.

The **ID token** is a signed JWT addressed to the client. The OIDC Core specification makes these claims required:

- `iss`: the provider's identifier, an https URL;
- `sub`: the subject, a user identifier that is unique within that issuer and never reassigned;
- `aud`: the audience, which must contain the client's own `client_id`;
- `exp` and `iat`: expiry and issue time, in seconds since 1970.

It also carries `nonce` when the client sent one: a random value the client puts in the authorization request and must find, unchanged, in the ID token. That binds the ID token to this login in this browser, stopping replay and injection.

**Animation: Two tokens, two audiences**
1. After the code exchange the provider returns two tokens to your app. They look alike (both are often JWTs) but are addressed to different parties.
2. The ID token is for your app: it validates iss, aud = its own client_id, exp and nonce, then logs the user in under the pair (iss, sub).
3. The access token is for the API. Your app just forwards it and should treat it as opaque. The API validates it with its own audience.
4. Swap them and things break: an API that accepts ID tokens, or an app that treats any access token as a login, accepts tokens meant for someone else.

**The classic mistake: an access token as proof of login.** Justin Richer, an editor of several OAuth standards such as RFC 7662, describes it in an article on oauth.net written with input from the OAuth community. A naive app implements "log in with provider X" by accepting *any* access token, calling the provider's user-info API with it, and logging in whoever comes back. But an access token is not addressed to the app, so a malicious app that legitimately received a user's access token (say, for a quiz game) can hand it to the naive app and be logged in as that user. Richer's point: the user never proved they were present, and never even authorized the naive app.

OIDC fixes this by giving the client an artifact addressed to it, the ID token with `aud` set to its `client_id`, delivered directly in the token response rather than fetched later.

**Animation: Logging in with someone else's access token**
1. The user signs in to a harmless-looking quiz with the provider. The quiz now holds a valid access token for this user.
2. The quiz's operator posts that token to the naive app's mobile login endpoint, which accepts access tokens as login.
3. The naive app asks the provider whose token it is. The provider truthfully answers: it belongs to the user.
4. The naive app logs the quiz operator in as the user. The fix: accept only an ID token whose aud is your own client_id, with a nonce you issued.

```
import hmac
import jwt  # PyJWT

ISSUER = "https://accounts.example.com"       # from the provider's discovery doc
CLIENT_ID = "photoprint-web"                   # our own client_id
jwks = jwt.PyJWKClient(ISSUER + "/jwks")      # jwks_uri from discovery

def login_from_id_token(id_token: str, expected_nonce: str):
    key = jwks.get_signing_key_from_jwt(id_token).key
    claims = jwt.decode(id_token, key, algorithms=["RS256"],
                        audience=CLIENT_ID,     # issued to US, not another app
                        issuer=ISSUER,
                        options={"require": ["exp", "iat", "iss", "aud", "sub"]})
    if not hmac.compare_digest(claims.get("nonce", ""), expected_nonce):
        raise ValueError("nonce mismatch: replayed or injected ID token")
    # Key the account on (iss, sub): sub is never reassigned by the issuer,
    # while an email address can change hands.
    return claims["iss"], claims["sub"]
```
*Validating an ID token with PyJWT (a Python JWT library; lessons 11 and 12 explain jwt.decode): pinned algorithm, issuer, audience equal to our client_id, required claims, and the nonce we stored for this login. Tested: a token for another app and a wrong or missing nonce are rejected.*

**Discovery and keys.** An OIDC provider publishes a JSON metadata document at `/.well-known/openid-configuration` under its issuer URL, listing its endpoints and a `jwks_uri`, where its public signing keys live as a **JWKS** (JSON Web Key Set, a JSON list of public keys, each with a `kid`, key ID). Clients and APIs fetch and cache these keys to verify signatures. RFC 8725 gives exactly this as one example of how to check that a key really belongs to the issuer, a check lesson 14 shows failing at Microsoft.

> **key:** ID token: for the client, proves a login happened (check aud = your client_id and nonce). Access token: for the API, grants access (the API checks aud = itself). Never accept one where the other is expected.

> **tip:** Key your user accounts on (iss, sub), not on email. OIDC guarantees sub is never reassigned within an issuer; an email address can change owners, and a second provider might assert the same email for a different person. Defender view: log the aud, azp and nonce result of every login; a token whose aud is another app is an attack.

**Quiz:** Your API receives a valid, correctly signed ID token from your company's provider, with `aud` equal to the web app's client_id. Should the API accept it as an access token?
A. Yes, it is signed by the trusted provider
B. Yes, if it has not expired
C. No: its audience is the web app, not the API; accepting it lets any app's ID tokens open the API
D. No, ID tokens are never signed

*Answer:* C. No: its audience is the web app, not the API; accepting it lets any app's ID tokens open the API. A valid signature only proves the provider issued it. The audience says for whom. RFC 8725 calls using a token at an unintended recipient a substitution attack; checking aud stops it.

**Quiz:** Why does the client compare the ID token's nonce with the value it stored?
A. To bind the ID token to the login this browser started, so a captured or injected ID token from another session is rejected
B. To decrypt the ID token
C. To measure network latency
D. To choose the signing algorithm

*Answer:* A. To bind the ID token to the login this browser started, so a captured or injected ID token from another session is rejected. The nonce travels in the authorization request and comes back inside the signed ID token. A token minted for a different request carries a different nonce, which is how OIDC prevents replay and injection.

## Lesson 11: JWT anatomy: header, payload, signature and base64url

A **JWT** (JSON Web Token, RFC 7519, whose authors suggest pronouncing it like the English word "jot") is a compact way to carry **claims**, statements such as "the subject is user-42" or "this expires at 02:28 UTC", in an HTTP header or URL. It belongs to the **JOSE** family (JSON Object Signing and Encryption): a signed JWT is a **JWS** (JSON Web Signature, RFC 7515), and an encrypted one is a JWE (JSON Web Encryption, RFC 7516).

A signed JWT is three parts joined by dots: `header.payload.signature`. Each part is **base64url** encoded.

**Base64** turns bytes into text using 64 safe characters: every 3 bytes (24 bits) become 4 characters of 6 bits each. Standard base64 uses `+` and `/` and pads with `=`, all of which mean something in URLs. **Base64url**, defined in RFC 4648 and used by JWS, swaps in `-` and `_` and drops the `=` padding. The bytes `FB FF` are `+/8=` in base64 but `-_8` in base64url.

That is also why so many JWTs start with `eyJ`: it is how base64 encodes an opening `{"` followed by a letter, as in `{"alg"`.

**Animation: How {"alg" becomes eyJhbGci**
1. The header starts with the six characters {"alg". As bytes they are 7B 22 61 6C 67 22: 48 bits.
2. The first 3 bytes (24 bits) are cut into four 6-bit numbers: 30, 50, 9, 33. Each indexes the 64-character alphabet (A-Z, a-z, 0-9, then - and _).
3. 30 is e, 50 is y, 9 is J, 33 is h: eyJh. Any JSON object starting with {" and a letter encodes to eyJ.
4. The next 3 bytes give 27, 6, 28, 34, which are bGci. Encoding is reversible by anyone: it hides nothing.

**The header** says how the token is protected: `alg` (algorithm, for example `HS256` or `RS256`), `typ` (type, often `JWT`, or `at+jwt` for access tokens under RFC 9068) and often `kid` (key ID, which of the issuer's keys signed it).

**The payload** holds the claims. RFC 7519 registers seven short names: `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiration time), `nbf` (not before), `iat` (issued at) and `jti` (JWT ID, a unique id for this token). Times are **NumericDate** values: seconds since 1970-01-01 UTC.

**The signature** covers the exact text `base64url(header) + "." + base64url(payload)`. The crypto course built both kinds: `HS256` is HMAC with SHA-256 (one shared secret both signs and verifies), and `RS256` is an RSA signature with SHA-256 (RFC 7518 names it RSASSA-PKCS1-v1_5: a private key signs, the public key verifies). `ES256` uses ECDSA on the P-256 curve.

```
import base64, hashlib, hmac, json

def b64url_decode(part: str) -> bytes:
    # base64url drops the trailing '=' padding; add it back first
    return base64.urlsafe_b64decode(part + "=" * (-len(part) % 4))

token = ("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"
 ".eyJpc3MiOiJodHRwczovL2F1dGguZXhhbXBsZS5jb20iLCJzdWIiOiJ1c2VyLTQyIiwi"
 "YXVkIjoiaHR0cHM6Ly9hcGkuZXhhbXBsZS5jb20iLCJpYXQiOjE3NjMwMDAwMDAsImV4cCI6"
 "MTc2MzAwMDkwMCwic2NvcGUiOiJvcmRlcnM6cmVhZCJ9"
 ".pIrMr2oPKTXjXsPhUc40E0-qpH1wj_11W2LBc6jB-EI")

h64, p64, s64 = token.split(".")
print(json.loads(b64url_decode(h64)))   # {'alg': 'HS256', 'typ': 'JWT'}
print(json.loads(b64url_decode(p64)))   # iss, sub, aud, iat, exp, scope
# Anyone can do the two lines above: signed is not encrypted.

# Checking the signature needs the key. HS256 = HMAC-SHA256 over "header.payload"
key = b"demo-secret-change-me-32-bytes-long!!"   # demo only; use 32 random bytes
signing_input = (h64 + "." + p64).encode("ascii")
expected = hmac.new(key, signing_input, hashlib.sha256).digest()
print(hmac.compare_digest(expected, b64url_decode(s64)))   # True

# Change one claim and the old signature no longer matches
forged = json.loads(b64url_decode(p64)) | {"sub": "admin"}
p64_new = base64.urlsafe_b64encode(json.dumps(forged).encode()).rstrip(b"=").decode()
new_input = (h64 + "." + p64_new).encode("ascii")
print(hmac.compare_digest(hmac.new(key, new_input, hashlib.sha256).digest(),
                          b64url_decode(s64)))                # False
```
*Decoding a real HS256 token by hand. The first two prints need no key at all. Verifying needs the key: HMAC over header.payload, compared in constant time. Changing sub to admin breaks the match. Tested output: the header, the claims (iss, sub user-42, aud, iat, exp 900 s later, scope), True, False.*

**Predict:** A colleague says: "Our JWTs are safe to hold the user's home address, because they are signed." What is wrong?

*Answer:* Signed is not encrypted. The payload is only base64url, which the code above reverses in one line, so anyone holding the token (the browser, a proxy log, a support screenshot) can read every claim. The signature only stops *changes*. Keep personal data out of JWTs, or use an encrypted JWE if a token truly must carry secrets.

> **warn:** With HS256, every service that can *verify* a token can also *mint* one, since it is the same secret. When many services verify, use an asymmetric algorithm (RS256, ES256) so only the issuer holds the signing key, and keep the algorithm configurable: NIST IR 8547 deprecates RSA and elliptic-curve signatures after 2030 and disallows them after 2035, so plan a post-quantum move. Never use a human-memorable password as an HS256 key: RFC 8725 notes such keys fall to offline guessing once an attacker has one token.

> **key:** A JWT is readable by anyone and trustworthy only after the signature and claims are checked by the receiver, using keys and rules the receiver chose. Everything in it, including the header, is attacker-controlled until then.

**Quiz:** A JWT header decodes to `{"alg":"RS256","kid":"k7"}`. What does the signature let a receiver confirm?
A. That the holder is the user named in sub
B. That header and payload were not changed since the holder of the private key for k7 signed them, once the receiver checks k7 is one of its trusted issuer's keys
C. That the payload is secret
D. That the token has not expired

*Answer:* B. That header and payload were not changed since the holder of the private key for k7 signed them, once the receiver checks k7 is one of its trusted issuer's keys. A signature proves origin and integrity of the signed bytes, nothing more. Possession is not identity (bearer token), expiry is a separate claim check, and secrecy needs encryption.

**Quiz:** Which change to a JWT needs no key at all?
A. Producing a valid HS256 signature over new claims
B. Producing a valid RS256 signature
C. Reading the claims
D. Making an expired token valid again

*Answer:* C. Reading the claims. Reading only needs base64url decoding. Every change that should be accepted needs the signing key, which is the whole point, unless the verifier is broken, as the next lessons show.

## Lesson 12: Validating a JWT correctly: algorithm, signature, iss, aud, exp, nbf

Receiving a JWT and "decoding" it is not validating it. A resource server must answer, in order:

1. **Algorithm**: is `alg` one I chose in advance? The receiver pins the allowed list; it never lets the token pick (RFC 8725, section 3.1).
2. **Key**: is the `kid` one of my *trusted issuer's* current keys, from a key set I fetched myself? Unknown `kid`, reject.
3. **Signature**: does it verify with that key and algorithm?
4. **Issuer**: is `iss` exactly my expected issuer, and does the key belong to it (RFC 8725, section 3.8)?
5. **Audience**: does `aud` include me? If an issuer serves several APIs, RFC 8725 says the token must have an audience and the receiver must reject a missing or foreign one.
6. **Time**: is now before `exp` and not before `nbf`, allowing a small **leeway** for clock skew (RFC 7519 suggests no more than a few minutes)?
7. **Type and purpose**: for access tokens under RFC 9068, `typ` is `at+jwt`, which stops an ID token being used as one.

Only then does authorization start: scopes, then the per-object checks from the access control course.

**Animation: Validation order, one rule at a time**
1. Token A: header alg RS256, kid k7. The algorithm is checked first, against the server's own list, before any cryptography runs.
2. The signature was verified with the issuer's key for k7 (the helper that did it is not shown). It holds.
3. Issuer matches exactly. String equality, not 'contains' or 'starts with'.
4. aud may be a string or a list; both are normalised to a list, and ours is in it.
5. exp is 1763000900, now is 1763000100, so 800 s remain. There is no nbf, so the default 0 passes. Token A is accepted.
6. Token B is identical but minted for https://billing.example.com. Signature and issuer are fine, so only the audience rule catches it.
7. Token A again, 850 s later (now 1763000950). exp plus 30 s of leeway is 1763000930, so it is rejected.
8. A token whose header says alg none never reaches the signature step.

In real code, use a maintained library rather than this sketch, and pass it every rule. With **PyJWT** (a widely used Python JWT library), `jwt.decode` refuses to run without an `algorithms` list. But several checks are only as strict as you ask: tested with PyJWT 2.x, a token with **no** `aud` claim is accepted when you pass no `audience`; a token with no `exp` is accepted unless you list `exp` under `options["require"]`; and `options={"verify_signature": False}` turns off the signature and with it every claim check.

```
import jwt  # PyJWT

# VULNERABLE: three different ways to "check" a token that check too little
def user_from_token_bad1(token):
    claims = jwt.decode(token, options={"verify_signature": False})
    return claims["sub"]          # anyone can write any sub

def user_from_token_bad2(token, key):
    alg = jwt.get_unverified_header(token)["alg"]
    claims = jwt.decode(token, key, algorithms=[alg])
    return claims["sub"]          # the token picks its own algorithm

def user_from_token_bad3(token, public_key):
    claims = jwt.decode(token, public_key, algorithms=["RS256"])
    return claims["sub"]          # no audience: a token minted for another
                                  # API (without aud) passes; no exp required
```
*Three vulnerable patterns. Tested: an alg none token passes bad1; a signed token without aud or exp passes bad3. bad2 lets the token pick its algorithm: current PyJWT happens to refuse the classic tricks (lesson 13), so the code relies on the library, not its own rule.*

```
import jwt  # PyJWT 2.x

ISSUER = "https://auth.example.com"
AUDIENCE = "https://api.example.com"
jwks = jwt.PyJWKClient(ISSUER + "/.well-known/jwks.json")  # issuer's public keys

def user_from_token(token: str) -> str:
    signing_key = jwks.get_signing_key_from_jwt(token)  # looked up by kid
    claims = jwt.decode(
        token,
        signing_key.key,
        algorithms=["RS256"],        # pinned: never read from the token
        audience=AUDIENCE,           # must be meant for this API
        issuer=ISSUER,               # must come from our issuer
        leeway=30,                   # seconds of clock skew allowed
        options={"require": ["exp", "iat", "iss", "aud", "sub"]},
    )
    return claims["sub"]             # exp and nbf were checked by decode
```
*The fix: keys from the issuer's JWKS, algorithm pinned, audience and issuer checked, required claims listed, small leeway. Tested with a local key: wrong audience, missing aud, wrong issuer, expired and alg none tokens are all rejected; the good token returns its sub.*

```
from functools import wraps
import jwt
from flask import Flask, abort, g, jsonify, request

ISSUER = "https://auth.example.com"
AUDIENCE = "https://api.example.com"
jwks = jwt.PyJWKClient(ISSUER + "/.well-known/jwks.json")

def require_scope(scope):
    def decorator(view):
        @wraps(view)
        def wrapper(*args, **kwargs):
            auth = request.headers.get("Authorization", "")
            if not auth.startswith("Bearer "):
                abort(401)
            token = auth.removeprefix("Bearer ")
            try:
                key = jwks.get_signing_key_from_jwt(token).key
                claims = jwt.decode(token, key, algorithms=["RS256"],
                                    audience=AUDIENCE, issuer=ISSUER, leeway=30,
                                    options={"require": ["exp", "iss", "aud", "sub"]})
            except jwt.PyJWTError:
                abort(401)                     # bad, expired or foreign token
            if scope not in claims.get("scope", "").split():
                abort(403)                     # valid token, not allowed this
            g.user = claims["sub"]
            return view(*args, **kwargs)
        return wrapper
    return decorator

app = Flask(__name__)

@app.get("/orders")
@require_scope("orders:read")
def orders():
    return jsonify(user=g.user, orders=[])  # then check each object's owner
```
*As Flask middleware: a decorator that turns any failure into 401 (who are you?) and a missing scope into 403 (not allowed). Tested with Flask's test client: no token 401, good token 200, wrong scope 403, wrong aud, iss, expired or alg none all 401.*

```
import express from "express";
import { createRemoteJWKSet, jwtVerify } from "jose";

const ISSUER = "https://auth.example.com";
const AUDIENCE = "https://api.example.com";
const JWKS = createRemoteJWKSet(new URL(ISSUER + "/.well-known/jwks.json"));

async function requireToken(req, res, next) {
  const [scheme, token] = (req.get("Authorization") || "").split(" ");
  if (scheme !== "Bearer" || !token) {
    return res.status(401).set("WWW-Authenticate", "Bearer").end();
  }
  try {
    const { payload } = await jwtVerify(token, JWKS, {
      issuer: ISSUER,              // iss must match exactly
      audience: AUDIENCE,          // aud must include this API
      algorithms: ["RS256"],       // pinned
      requiredClaims: ["exp", "sub"],
      clockTolerance: 30,          // seconds of skew for exp and nbf
    });
    req.user = payload.sub;
    req.scopes = String(payload.scope || "").split(" ");
    return next();
  } catch {
    return res.status(401)
      .set("WWW-Authenticate", 'Bearer error="invalid_token"').end();
  }
}

const app = express();
app.get("/orders", requireToken, (req, res) => {
  if (!req.scopes.includes("orders:read")) return res.status(403).end();
  res.json({ user: req.user, orders: [] });   // then per-object checks
});
```
*The same rules in Express with jose (a JavaScript JOSE library by Filip Skokan): jwtVerify checks signature, issuer, audience, algorithm, required claims and time. Tested: no token, wrong aud or iss, expired and unsigned tokens get 401; no orders:read scope gets 403.*

> **warn:** Misconception: "we validate the token at the API gateway, so services can just decode it." Then any path around the gateway, and any token for another audience the gateway also accepts, reaches services that trust it blindly. Each service should at least check the audience meant for it.

> **key:** Validation is a fixed checklist the receiver owns: pinned algorithm, trusted issuer's key, signature, iss, aud, exp and nbf with small leeway, type. A library helps only when you pass it every one of those rules.

**Quiz:** With PyJWT, `jwt.decode(token, key, algorithms=["RS256"])` is called with no `audience`. The issuer also mints tokens for your billing API, without an aud claim. What happens with a billing token?
A. It is rejected because aud is missing
B. It is accepted: with no audience given and no aud in the token, PyJWT checks nothing about audience
C. PyJWT raises because audience is required
D. It is accepted only if exp is missing

*Answer:* B. It is accepted: with no audience given and no aud in the token, PyJWT checks nothing about audience. We tested this. PyJWT rejects a token that has an aud when you pass none, but accepts a token without aud. The fix is to pass audience= and list aud under options require, and to have the issuer always set aud.

**Quiz:** Which is the most important reason to pin `algorithms=["RS256"]` instead of reading alg from the header?
A. RS256 is faster than HS256
B. PyJWT is slower with lists
C. Headers are encrypted
D. The header has not been verified when you read it, so taking alg from it lets the attacker choose how their own token is checked

*Answer:* D. The header has not been verified when you read it, so taking alg from it lets the attacker choose how their own token is checked. This is the root cause the security researcher Tim McLean described in 2015 (next lesson): the algorithm field is attacker-controlled input until the signature is checked, yet it decides how the signature is checked.

## Lesson 13: Classic JWT bugs: alg none, RS256 to HS256, kid and jku

In March 2015 Tim McLean, a security researcher, published "Critical vulnerabilities in JSON Web Token libraries" on Auth0's blog. Reviewing many JWT libraries, McLean found the same two flaws across languages, and the post's summary named node-jsonwebtoken, pyjwt, namshi/jose, php-jwt and jsjwt as affected when used with asymmetric keys. One of them is recorded as CVE-2015-9235: the jsonwebtoken Node.js module before 4.2.2 could be bypassed by sending a token signed with an HS algorithm where an RS or ES one was expected.

McLean's diagnosis is the lesson of this whole topic: to know how to verify a token you read its `alg`, but you have not verified the header yet, so the attacker chooses how their token is checked.

**Bug 1, `alg: none`.** JWS defines a `none` algorithm (RFC 7518 calls it an Unsecured JWS: no signature at all) for cases where integrity is protected some other way. Some libraries saw `none` in the header and returned the claims as verified. Anyone could write any claims, set `alg` to `none`, and leave the signature empty.

**Bug 2, RS256 to HS256 confusion.** Many libraries had one function, `verify(token, key)`. For an RS256 server, `key` is the RSA **public** key. If the token's header said `HS256`, the library ran HMAC using that key's bytes as the shared secret. The public key is public, so an attacker could compute a valid HMAC over any claims they liked. RFC 8725, the JWT Best Current Practices, lists both attacks in its first threat section.

**Animation: A 2015-style verifier, and the two tokens that walk through it**
1. A normal RS256 token: the header says RS256, so the RSA branch verifies the signature with the public key. All good so far.
2. Token 1 says alg none. The value comes straight from the unverified header.
3. The none branch checks nothing, and the claims are returned as if verified.
4. Token 2 says HS256. The function was handed the RSA public key in PEM form (text between BEGIN and END lines, named after Privacy-Enhanced Mail), and this branch feeds those same public bytes to HMAC as the secret.
5. Whoever made the token could compute that HMAC too, because the key is public. The compare passes.

```
import base64, hashlib, hmac, json
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding

def b64d(s): return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def verify_bad(token: str, public_pem: bytes) -> dict:
    h64, p64, s64 = token.split(".")
    alg = json.loads(b64d(h64))["alg"]      # chosen by whoever made the token
    data = (h64 + "." + p64).encode()
    if alg == "RS256":
        key = serialization.load_pem_public_key(public_pem)
        key.verify(b64d(s64), data, padding.PKCS1v15(), hashes.SHA256())
    elif alg == "HS256":                     # same bytes reused as an HMAC secret
        mac = hmac.new(public_pem, data, hashlib.sha256).digest()
        if not hmac.compare_digest(mac, b64d(s64)):
            raise ValueError("bad signature")
    elif alg == "none":
        pass                                 # no signature checked at all
    else:
        raise ValueError("unknown alg")
    return json.loads(b64d(p64))


def verify_good(token: str, public_pem: bytes) -> dict:
    h64, p64, s64 = token.split(".")
    if json.loads(b64d(h64)).get("alg") != "RS256":   # pinned by the server
        raise ValueError("unexpected alg")
    key = serialization.load_pem_public_key(public_pem)
    key.verify(b64d(s64), (h64 + "." + p64).encode(),
               padding.PKCS1v15(), hashes.SHA256())  # raises if forged
    return json.loads(b64d(p64))   # then check iss, aud, exp, nbf as usual
```
*Vulnerable and fixed side by side. The fix pins the one algorithm the server uses and ignores what the token asks for. Tested: verify_bad accepts both crafted tokens; verify_good rejects them with unexpected alg and still accepts real RS256 tokens.*

**Why the fix works.** The algorithm comes from server configuration, and each key is used with exactly one algorithm, which RFC 8725 section 3.1 requires of libraries. A key object typed as an RSA public key cannot be fed to HMAC. Modern libraries enforce this: PyJWT requires an `algorithms` list and, in our test, refuses to use a PEM public key as an HMAC secret.

**The header can attack in other ways** (RFC 8725, section 3.10, *Do not trust received claims*):

- `kid` is meant to pick a key from a list. If code uses it to build a file path or a database query, an attacker steers which "key" is used, or injects SQL. Treat `kid` as an opaque lookup key into a fixed map of trusted keys.
- `jku` and `x5u` carry a URL where the key supposedly lives. Following it lets the token supply its own key, and is a server-side request forgery path. Ignore them, or match them against an allowlist.

**More bugs from the same family.**

- **Weak HS256 secrets**: an HMAC key like `secret123` can be guessed offline from one captured token (RFC 8725, 2.2). Use 32 random bytes.
- **Missing audience**: a valid token for one service is replayed at another (RFC 8725 calls these substitution attacks).
- **Psychic Signatures (CVE-2022-21449)**, named after the blank psychic paper in the TV series Doctor Who that shows whatever the viewer expects: Neil Madden, a security researcher then at ForgeRock, found that Java 15 to 18 before the April 2022 update accepted an ECDSA signature whose two values r and s were both zero, a blank signature, for any message and key. ES256 JWTs, OIDC ID tokens and WebAuthn on those versions could be forged. Not a JWT library bug, but a reminder that the verifier's code is part of your trust.

> **tip:** Defender view: log the alg and kid of every rejected token. On an RS256-only API, any token arriving with none or HS256 is an attack, not a bug, so alert on it. Add these cases to your test suite (alg none, HS256 with your public key, unknown kid, missing aud, expired) so a library upgrade or refactor cannot silently reopen them.

> **key:** Every one of these bugs is the same mistake: letting data inside the unverified token decide how the token is verified. The receiver fixes the algorithm, the key set and the audience; the token only gets to say which of the receiver's keys it used.

**Quiz:** An API verifies RS256 tokens with code that calls `verify(token, public_key_pem)` and the library reads alg from the header. An attacker knows the public key (it is published). What can go wrong?
A. Nothing, because public keys cannot sign
B. The attacker can sign an HS256 token using the public key bytes as the HMAC secret, and the library may accept it
C. The attacker can recover the private key from the public key
D. Only denial of service

*Answer:* B. The attacker can sign an HS256 token using the public key bytes as the HMAC secret, and the library may accept it. This is the 2015 algorithm confusion. RSA public keys cannot make RSA signatures, but any bytes can serve as an HMAC key. Pinning RS256 and using typed key objects closes it.

**Quiz:** Code loads the verification key with `open('/keys/' + header['kid']).read()`. Which change is right?
A. Strip dots from kid first
B. Base64-decode kid first
C. Look kid up in a fixed dictionary of trusted keys (from your issuer's JWKS) and reject unknown values
D. Only allow kid values shorter than 20 characters

*Answer:* C. Look kid up in a fixed dictionary of trusted keys (from your issuer's JWKS) and reject unknown values. kid is unverified attacker input when you read it. Building paths or queries from it invites traversal or injection; filtering is fragile. A map lookup can only return keys you already trust.

## Lesson 14: Case: Storm-0558 and the forged Microsoft tokens (2023)

This case joins the last four lessons: a signing key, an issuer, an audience and a validation library. The account here follows the **Cyber Safety Review Board** (CSRB, a US board that reviews major cyber incidents) report of March 2024 and the CISA advisory AA23-193A (CISA is the US Cybersecurity and Infrastructure Security Agency).

**Storm-0558** is Microsoft's name (Storm plus a number marks an activity cluster Microsoft is still investigating) for a threat actor the CSRB says is assessed to be affiliated with the People's Republic of China, pursuing espionage. In May and June 2023 it read mailboxes in Exchange Online (Microsoft's cloud email service) at 22 organizations, including US government departments, plus 503 related personal accounts. It did not steal passwords. It **forged authentication tokens** that Microsoft's own mail service accepted.

Two failures combined, per the CSRB:

1. **A stolen signing key.** The tokens were signed with a Microsoft account (MSA) consumer signing key created in **2016**. It should only have signed consumer tokens, such as for consumer Outlook Web Access (OWA), and was due to retire in March 2021, but that was delayed. Consumer keys were not auto-rotated, manual rotation stopped in 2021 after an outage, and nothing alerted on key age. How it was stolen is unknown: Microsoft's March 2024 update says no crash dump holding it was found (its 2023 account), but its leading hypothesis is still a leak into a debugging environment via a compromised engineer account.

2. **A validation flaw.** At customers' request, Microsoft offered a common OpenID Connect endpoint listing active signing keys for *both* enterprise and consumer identity systems. The software development kits (SDKs) that applications used to validate tokens were not updated to tell the two kinds apart, so some applications, mail among them, accepted a token signed by *any* listed key. A consumer key could open enterprise mailboxes.

**Animation: How a consumer key opened enterprise mail**
1. Intended design: consumer keys sign consumer tokens and enterprise keys sign enterprise tokens. The 2016 consumer key should have been retired in 2021.
2. The actor obtains the 2016 key. The CSRB found Microsoft still could not say how; the key was still active and still listed.
3. With the private key the actor signs tokens for chosen victims. Cryptographically they are perfect: the signature is genuine.
4. The flaw: validation trusted every key on the mixed list, never asking whether this key belonged to the enterprise issuer. A consumer-signed token passed.
5. Mailboxes opened, from at least 15 May 2023. Every read still produced audit events, which is how the State Department noticed on 15 June.

**Detection.** The US State Department's security operations centre (SOC) spotted anomalies on 15 June 2023 and the next day saw alerts from a custom rule it called "Big Yellow Taxi", built on the **MailItemsAccessed** log, which records access to mailbox items. CISA's advisory gives the signal: MailItemsAccessed events with an **AppId** (application identifier) that did not normally access mailboxes in that environment. That log needed Microsoft's premium audit tier (E5 or G5 licences at the time), which, the CSRB notes, many victims did not have.

Microsoft had invalidated the stolen key on 24 June. On 26 June it realised the tokens were signed by a consumer key that should not have been signing at all, and by 27 June it had cleared caches so credentials derived from the key stopped working. It almost at once saw the actor switch to phishing. After the key was dead, any attempt to use it was itself a high-confidence detection.

Shir Tamari of Wiz, a cloud security company, reported in July 2023 that the acquired key's certificate was issued on 5 April 2016 and expired on 4 April 2021, yet the key was still trusted. Tamari argued that, under certain conditions, it could also have signed tokens for other applications that validate against Microsoft's common or consumer key lists, not only Outlook.

The CSRB found that the intrusion was preventable and should never have occurred, and that Microsoft's security culture was inadequate and required an overhaul. Its review is the best single primary source on the case.

```
from datetime import date
import jwt  # PyJWT

# One trusted issuer, one key set. A key is only good for the issuer it came from.
ISSUER = "https://login.example.com/enterprise"
AUDIENCE = "https://mail.example.com"
enterprise_keys = jwt.PyJWKClient(ISSUER + "/keys")   # NOT a mixed "common" list

def verify_mail_token(token: str) -> dict:
    key = enterprise_keys.get_signing_key_from_jwt(token).key
    return jwt.decode(token, key, algorithms=["RS256"],
                      issuer=ISSUER, audience=AUDIENCE,
                      options={"require": ["exp", "iss", "aud", "sub"]})

# Key hygiene: alert on any signing key still active past its rotation date
MAX_AGE_DAYS = 365
active_keys = [{"kid": "consumer-2016", "created": date(2016, 4, 5)},
               {"kid": "ent-2023-03", "created": date(2023, 3, 1)}]
today = date(2023, 6, 1)
for k in active_keys:
    age = (today - k["created"]).days
    if age > MAX_AGE_DAYS:
        print(f"ALERT {k['kid']} active for {age} days: rotate and revoke")
# ALERT consumer-2016 active for 2613 days: rotate and revoke
```
*The two lessons in code: keys fetched only from our own issuer, never a mixed list, with iss and aud checked; and an alert on any signing key active past its rotation date. Tested: a key outside the enterprise set fails the signature; a consumer issuer fails the iss check.*

> **key:** A valid signature is only as good as the question "is this key one that this issuer uses for this kind of token?" RFC 8725 says it plainly: check that the keys belong to the issuer. And signing keys are crown jewels: rotate them, retire them, alert on their age, and log every use.

> **tip:** What to log for your own tokens: the kid and iss of every accepted token, and the client or app id. A token signed by a retired kid, or an app id that never touched a resource before, are exactly the two signals that exposed Storm-0558.

**Quiz:** Storm-0558's forged tokens carried genuine signatures. Which check, done correctly, would have rejected them at Exchange Online?
A. Checking the token was not expired
B. Checking that the signing key belonged to the enterprise issuer the service trusts, instead of accepting any key on a mixed list
C. Checking that the token was base64url encoded
D. Checking the user's password

*Answer:* B. Checking that the signing key belonged to the enterprise issuer the service trusts, instead of accepting any key on a mixed list. The signature was valid for the consumer key, and the token was presented within its lifetime. The missing question was whether that key had any authority over enterprise mail. Binding keys to issuers (RFC 8725, section 3.8) is that question.

**Quiz:** How did the first victim detect the intrusion?
A. Microsoft's antivirus flagged the actor
B. A user reported a phishing email
C. A custom alert on the MailItemsAccessed audit log showed mailbox access by an application that did not normally access mail
D. The forged tokens failed signature checks and caused errors

*Answer:* C. A custom alert on the MailItemsAccessed audit log showed mailbox access by an application that did not normally access mail. The tokens worked perfectly, so there were no errors. The State Department's alert on an unusual AppId in MailItemsAccessed events was the signal, which CISA then described for other agencies in AA23-193A.

## Lesson 15: Storing tokens in browsers, short lifetimes and revocation

A token is only as safe as the place it is kept. For browser apps the threat that matters most is **malicious JavaScript running in your page**, from cross-site scripting (XSS, from the web security model course) or a compromised third-party script. RFC 10017, *OAuth 2.0 for Browser-Based Applications* (an IETF Best Current Practice published in August 2026), works through what such code can do. Its key observation: injected code can read tokens from storage, and it can also just ask for new tokens or send requests through the user's browser, exactly as your own code would.

**Animation: Where a browser app can keep tokens (1 = yes)**
1. Rows are storage options. Columns: JS reads (injected script can read it), Auto-sent (the browser attaches it to requests), Persists (survives a reload). A cell marked 1 means yes; each row is a tradeoff, not simply good or bad.
2. localStorage and sessionStorage: any script on the origin can read them. RFC 10017: they do not protect against malicious JavaScript. sessionStorage is per tab, slightly less exposed.
3. Memory only (a variable or closure): gone on reload. RFC 10017 notes closures are hard to secure because injected code can replace the functions they call.
4. A cookie written by JavaScript is the worst of both: readable by script and also sent automatically. RFC 10017 says this practice is NOT RECOMMENDED.
5. Backend for Frontend: tokens never reach the browser. It holds only a Secure, HttpOnly cookie for the BFF, so script cannot read it, but you need CSRF defences.

RFC 10017 presents three architectures in decreasing order of security:

1. **Backend for Frontend (BFF)**: a small server of your own is the OAuth client (a confidential one), keeps all tokens server-side, and gives the browser only a session cookie that it must mark `Secure` and `HttpOnly`, and should mark `SameSite=Strict`. The browser calls the BFF, which adds the access token and forwards to the API. Injected script can still make requests through the user's browser while the page is open, but it cannot steal tokens to use elsewhere.
2. **Token-mediating backend**: a backend gets tokens but hands access tokens to the browser.
3. **Browser-based OAuth client**: everything in JavaScript, with PKCE and in-memory or worker-isolated storage.

**Short lifetimes and revocation.** A self-contained access token cannot be recalled; it is valid until `exp`. RFC 6750 suggests bearer tokens of an hour or less. The shorter the lifetime, the shorter a thief's window, and the refresh token, which the authorization server *can* revoke, becomes the long-term control.

RFC 7009 defines a **revocation endpoint**: a client posts a token there (for example at logout) and the server invalidates it. For refresh tokens and opaque tokens that is immediate. For JWT access tokens it only helps if APIs check something, such as introspection or a small denylist of revoked token ids (`jti`) kept until those tokens would have expired.

**Animation: A stolen access token versus its lifetime**
1. 60-minute JWT access token issued at minute 0. Malware steals it at minute 10.
2. At minute 20 the theft is noticed and the refresh token is revoked. The attacker's copy of the JWT still works: nothing checks a revocation list.
3. Same story with 5-minute access tokens refreshed as needed. The stolen one dies at minute 15; after the revoke at 20 no new ones can be minted.

```
# A JWT cannot be "deleted", so an API that must cut one off early keeps a
# short denylist of revoked token ids (jti). Entries can be dropped once the
# token would have expired anyway, so the list stays small if lifetimes are short.
REVOKED = {}   # jti maps to the token's exp

def revoke(claims):
    REVOKED[claims["jti"]] = claims["exp"]

def is_revoked(claims, now):
    for jti, exp in list(REVOKED.items()):
        if exp <= now:
            del REVOKED[jti]              # expired: exp check rejects it anyway
    return claims.get("jti") in REVOKED

stolen = {"jti": "a1f3", "sub": "user-42", "exp": 1763000900}
other = {"jti": "9bc2", "sub": "user-7", "exp": 1763000900}
revoke(stolen)
print(is_revoked(stolen, now=1763000100))   # True: refuse it now
print(is_revoked(other, now=1763000100))    # False
print(is_revoked(stolen, now=1763001000), len(REVOKED))  # False 0 (expired)
```
*When a JWT must die early: a denylist of revoked jti values, pruned as tokens expire. With short lifetimes it stays tiny. Tested output: True, False, then False 0 once the token would have expired anyway.*

**Case: Facebook "View As", September 2018.** View As let you see your own profile as another person would. Facebook's engineers explained that three bugs combined: View As wrongly showed a video upload option in the birthday-post composer; a video uploader introduced in July 2017 wrongly generated an access token with the permissions of the Facebook mobile app; and inside View As it generated that token for the person being looked up, not the viewer. The token ended up in the page's HTML, where attackers read it.

Starting from accounts they controlled, the attackers moved friend to friend in an automated way, collecting tokens for about 400,000 people and then, using their friend lists, about 30 million. Facebook saw an unusual spike of activity from 14 September, identified the attack on 25 September, and fixed it within two days.

**The response was revocation at scale.** Facebook reset the access tokens of almost 50 million accounts it believed affected, plus another 40 million that had been subject to a View As look-up in the past year, as a precaution. About 90 million people had to log in again, both to Facebook and to apps using Facebook Login, and View As was switched off. In December 2024 Ireland's Data Protection Commission fined Meta (Facebook's parent company, renamed from Facebook in 2021) EUR 251 million over the breach, which it says affected about 29 million accounts.

The lessons for token design: a feature that *mints* tokens is security-critical code; a token should carry only the permissions its purpose needs; tokens never belong in page HTML; and you need the ability to revoke tokens in bulk, by user and by time window, before you need it.

> **warn:** Misconception: "HttpOnly cookies make XSS harmless." They stop script from stealing the cookie, but injected script can still send requests through the user's browser while the page is open. Storage choices limit theft; only preventing XSS stops abuse.

**Quiz:** Your single-page app (SPA) keeps its access and refresh tokens in localStorage. An XSS bug is found. What should you assume?
A. Nothing leaked, since localStorage is per origin
B. Only the access token leaked
C. Both tokens may have been read and sent elsewhere; revoke the refresh tokens, fix the XSS, and consider moving to a BFF
D. Only users on old browsers are affected

*Answer:* C. Both tokens may have been read and sent elsewhere; revoke the refresh tokens, fix the XSS, and consider moving to a BFF. Same-origin script can read localStorage in full. The refresh token is the valuable one, since it mints new access tokens; revoke them (all, if you cannot scope the exposure) and fix the injection.

**Quiz:** Why do short access token lifetimes matter more for JWTs than for opaque tokens?
A. JWTs are larger
B. A JWT is usually checked locally without asking the issuer, so revocation does not reach it; only exp ends it
C. Opaque tokens cannot expire
D. JWTs cannot carry exp

*Answer:* B. A JWT is usually checked locally without asking the issuer, so revocation does not reach it; only exp ends it. An opaque token is looked up on use, so deleting it works at once. A locally verified JWT has no such lookup unless you add a denylist or introspection, so its lifetime is the exposure window.

## Lesson 16: GraphQL risks: introspection, batching and query depth

GraphQL moves query design from the server to the client. That is convenient and also means the client decides how much work each request costs. Four GraphQL-specific risks follow, each of which maps onto the API Top 10.

**Introspection.** GraphQL can describe itself: querying the `__schema` field returns every type, field and argument. graphql.org notes that for APIs used only by your own apps it is typically not needed in production, and that disabling it there is common to reduce attack surface. It is not a security boundary, though: hiding the schema does not secure the fields in it.

**Batching and aliases.** One HTTP request can carry many operations: an array of queries, or one query that asks for the same field many times under different **aliases** (names the client gives to each copy of a field). OWASP's API2 example uses this to send hundreds of login guesses in one HTTP request, sailing past a limit of three requests per minute. Rate limits must count operations and expensive fields, not HTTP requests.

**Depth and amount.** Types often link back to each other (a user has friends, who are users with friends). OWASP's GraphQL Cheat Sheet notes that both nesting depth and the requested amount (`first: 99999999`) are unlimited by default, which can lead to denial of service.

**Animation: Objects a nested friends query can request**
1. Each level asks for friends(first: 100) of every user above it, so the count multiplies: 100, 10,000, then 1,000,000 at level 3. At level 6 one short query asks for 10^12 objects in a single HTTP request.
2. Capping page size helps but does not save you: with first: 10, six levels still ask for a million objects. You need depth and cost limits together.
3. Even first: 2 doubles at every level. Growth is exponential in depth, which is why the code below caps depth: MAX_DEPTH 5 counts every field level (user, friends, name), so it allows 3 friends levels.

```
from graphql import parse   # graphql-core, the Python port of graphql-js

MAX_DEPTH = 5

def depth(node, level=0):
    sel = getattr(node, "selection_set", None)
    if sel is None:
        return level
    return max(depth(child, level + 1) for child in sel.selections)

def check(query: str):
    d = max(depth(op) for op in parse(query).definitions)
    return f"reject: depth {d} > {MAX_DEPTH}" if d > MAX_DEPTH else f"ok: depth {d}"

print(check("{ me { name orders(first: 10) { id total } } }"))
print(check("""{ user(id: 1) { friends(first: 100) { friends(first: 100) {
               friends(first: 100) { friends(first: 100) { friends(first: 100)
               { name } } } } } } }"""))
# ok: depth 3
# reject: depth 7 > 5
# Simplified: real limiters also expand fragments and count aliases and list
# sizes (cost analysis), and run before any resolver executes.
```
*A depth limit using graphql-core (the Python port of the reference GraphQL implementation) to parse the query before any resolver runs. Tested: a normal query has depth 3; the nested friends query has depth 7 and is rejected.*

**Authorization in every resolver.** A **resolver** is the function that fetches one field. Because a client can reach the same object through many paths (`order.customer`, `user(id:)`, `search`), checking permissions only on the top-level query is not enough. Check per object and per field in the resolver or a shared data layer, the BOLA and property-level lessons of the access control course. Peloton's 2021 exposure, recalled from that course, included GraphQL endpoints.

**Defences, from OWASP and graphql.org:** depth and amount limits, query cost analysis, limits on aliases and batched operations, timeouts, pagination, introspection and the GraphiQL explorer (a browser-based IDE, integrated development environment, for GraphQL) off in production for private APIs, and, for first-party apps, **operation safelisting**: the server only runs queries registered in advance.

> **key:** In GraphQL one request can mean one operation or thousands. Price requests by the work they ask for, check authorization where each field is resolved, and let the server, not the client, decide what is too expensive.

> **tip:** Defender view: log the operation name, depth, computed cost, alias count and operations per HTTP request. Alert on introspection queries in production, on batches of login or OTP mutations, and on a client whose cost per minute jumps. These fields are invisible in a plain web server log, which only sees POST /graphql.

**Quiz:** Login is rate limited to 3 HTTP requests per minute. An attacker sends one POST /graphql containing 500 aliased login mutations. What went wrong?
A. Nothing; 1 request is under the limit
B. GraphQL is encrypted
C. Aliases are only for queries
D. The limit counts HTTP requests instead of login attempts, so batching multiplies the attacker's rate by 500

*Answer:* D. The limit counts HTTP requests instead of login attempts, so batching multiplies the attacker's rate by 500. This is the trick in OWASP's API2 scenario, which batches an array of login queries; aliases have the same effect. Count each login mutation (and failed attempts per account) against the limit, and cap aliases and batch size for sensitive operations.

**Quiz:** Introspection is disabled in production. Is the API's data now protected?
A. Yes, attackers cannot guess field names
B. Yes, if GraphiQL is also off
C. No: it removes a convenient map, but field names leak through the app's own code and traffic; authorization and cost limits are still required
D. No, introspection cannot be disabled

*Answer:* C. No: it removes a convenient map, but field names leak through the app's own code and traffic; authorization and cost limits are still required. graphql.org frames disabling introspection as attack surface reduction within a broader strategy. Your client app ships its queries, so anyone can read them. Security comes from checks on every field.

## Lesson 17: Detecting and responding to API and token attacks

Token attacks rarely trip the alarms built for password attacks: a stolen or forged token produces no failed logins, and the requests look normal. Detection has to come from the token and API layer itself. The cases in this course give the signals: Storm-0558 showed up as mailbox access by an unusual app id; Facebook's as an unusual spike of activity; Salesloft Drift's as an integration user running bulk exports from Tor exit nodes.

**What to log.** At the authorization server: every token issued (client id, user, scopes, grant type, PKCE used), refresh events and reuse detections, consents granted, redirect URI and state mismatches, and revocations. At every API: for each request, the token's `iss`, `sub`, `client_id` or `azp` (authorized party, the OIDC claim naming the client a token was issued to), `kid`, `jti` and scopes; for each rejected token, the reason (bad signature, wrong audience, expired, algorithm not allowed). Never log the token itself: a logged bearer token is a stolen bearer token.

Send both to your **SIEM** (security information and event management system, which collects logs from many sources and runs detection rules).

**Animation: Signals from the token layer**
1. Three log sources feed one place. None of them should contain raw tokens, only ids and claims.
2. Forgery and confusion: tokens with alg none or HS256 on an RS256 API, unknown or retired kid values, valid tokens for another audience.
3. Theft and replay: refresh token reuse, one jti seen from two networks, a token suddenly used from Tor or a new country.
4. Consent abuse: a new app granted mail or file scopes by many users in a short time, or an integration exporting far more than usual.
5. Abuse by volume: 429 spikes per key, enumeration of ids, GraphQL cost jumps. Every rule ends in a response playbook.

```
import json
from collections import Counter

RETIRED_KIDS = {"2016-consumer"}
ALWAYS_ALERT = {"alg_not_allowed", "refresh_reuse", "retired_kid"}

def alerts(lines, max_rejects=20):
    rejects = Counter()
    for line in lines:
        e = json.loads(line)
        if e.get("kid") in RETIRED_KIDS:
            e["result"] = "retired_kid"          # signed by a key that should be dead
        if e["result"] in ALWAYS_ALERT:
            yield f"ALERT {e['result']} client={e['client']} ip={e['ip']}"
        elif e["result"] != "ok":
            rejects[e["client"]] += 1
            if rejects[e["client"]] == max_rejects:
                yield f"ALERT {max_rejects} rejected tokens from client={e['client']}"

log = [
  '{"client":"web","ip":"203.0.113.9","kid":"k7","result":"ok"}',
  '{"client":"web","ip":"198.51.100.4","kid":null,"result":"alg_not_allowed"}',
  '{"client":"mobile","ip":"192.0.2.1","kid":"2016-consumer","result":"ok"}',
  '{"client":"cli","ip":"192.0.2.77","kid":"k7","result":"refresh_reuse"}',
] + ['{"client":"bot","ip":"192.0.2.5","kid":"k7","result":"bad_audience"}'] * 20
for a in alerts(log):
    print(a)
```
*A toy detector over token validation logs: retired keys, disallowed algorithms and refresh reuse alert at once; other rejections alert when one client crosses a threshold. Running it prints the four alerts shown in the code's data.*

**Responding**, by incident type:

1. **Stolen user tokens**: revoke that user's refresh tokens and sessions everywhere, then check what the tokens touched. For many users, do as Facebook did: bulk-reset tokens for everyone who could have been exposed.
2. **Malicious or compromised OAuth app**: revoke its consents and tokens across the tenant, block the app, then hunt through what it read (Salesloft Drift: rotate every secret the exported data contained).
3. **Signing key exposure**: publish a new key, remove the old one from the JWKS, make sure every verifier refreshes its cache, revoke sessions and refresh tokens issued while it was exposed, and watch for tokens still signed with the old kid, which are now attacks by definition (Storm-0558).
4. **Leaked API key**: revoke and reissue, then search logs for its use from unexpected networks.
5. Always fix the door: the validation bug, the missing scope check, the XSS that leaked tokens.

> **key:** Tokens move the security perimeter into data: who issued it, with which key, for which audience, for how long. Log those fields on every request, alert on the impossible ones, and rehearse revoking at scale.

**Practise legally.** Only test systems you own or have written permission to test. Free places to practise all of this:

- PortSwigger Web Security Academy labs on [API testing](https://portswigger.net/web-security/api-testing), [OAuth authentication](https://portswigger.net/web-security/oauth), [JWT attacks](https://portswigger.net/web-security/jwt) and [GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql).
- [OWASP crAPI](https://github.com/OWASP/crAPI) (completely ridiculous API), a deliberately vulnerable API you run locally, covering the API Top 10.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), which includes JWT and API challenges.

For reference, keep [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) (OAuth security) and [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html) (JWT best practices) close.

**Quiz:** Your API logs show a burst of tokens with `alg: HS256` arriving at an endpoint that only ever accepts RS256. They are all rejected. What is the right reading?
A. Someone is probing for algorithm confusion; alert, identify the source and client, and confirm every verifier pins its algorithm
B. Harmless noise from old clients
C. A clock skew problem
D. A sign the signing key should be made shorter

*Answer:* A. Someone is probing for algorithm confusion; alert, identify the source and client, and confirm every verifier pins its algorithm. Honest clients never change the algorithm. A burst like this is an attacker testing whether any verifier still trusts the header, so treat it as an attack in progress even though this endpoint held.

**Quiz:** You learn that an old signing key may have leaked. Which response is complete?
A. Rotate the key and wait for tokens to expire
B. Revoke all user passwords
C. Disable logging to avoid exposing the key further
D. Publish a new key, remove the old one from the JWKS, force verifiers to refresh their key cache, and alert on any token still signed with the old kid

*Answer:* D. Publish a new key, remove the old one from the JWKS, force verifiers to refresh their key cache, and alert on any token still signed with the old kid. Removing the key from the published set is what stops new forgeries being accepted, but cached keys must be refreshed too. Afterwards any token with the old kid is a forgery attempt and a valuable detection, as Microsoft found.

## Sources

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 10017: OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017.html)
- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html)
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519.html)
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [oauth.net: OAuth 2.1 summary of changes](https://oauth.net/2.1/)
- [oauth.net: End user authentication with OAuth 2.0 (Justin Richer)](https://oauth.net/articles/authentication/)
- [OWASP API Security Top 10, 2023 edition](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [graphql.org: Introspection](https://graphql.org/learn/introspection/)
- [Tim McLean: Critical vulnerabilities in JSON Web Token libraries (2015)](https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/)
- [PyJWT usage documentation](https://pyjwt.readthedocs.io/en/stable/usage.html)
- [CSRB: Review of the Summer 2023 Microsoft Exchange Online Intrusion](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- [CISA AA23-193A: Enhanced monitoring to detect APT activity targeting Outlook Online](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-193a)
- [Wiz: Compromised Microsoft key, more impactful than we thought (2023)](https://www.wiz.io/blog/storm-0558-compromised-microsoft-key-enables-authentication-of-countless-micr)
- [Facebook: Security update on View As (Sept 2018)](https://about.fb.com/news/2018/09/security-update/)
- [Facebook: An update on the security issue (Oct 2018)](https://about.fb.com/news/2018/10/update-on-security-issue/)
- [Irish DPC fines Meta EUR 251 million (2024)](https://www.dataprotection.ie/en/news-media/press-releases/irish-data-protection-commission-fines-meta-eu251-million)
- [Google GTIG: Data theft from Salesforce instances via Salesloft Drift (2025)](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)
- [Microsoft Learn: Protect against consent phishing](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/protect-against-consent-phishing)
- [Roy Fielding: Architectural Styles and the Design of Network-based Software Architectures (REST)](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)
