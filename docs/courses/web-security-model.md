# The browser security model

How a browser decides what a page may do. The course covers origins and sites, the same-origin policy, cookies and their attributes, CORS, CSP, framing, postMessage, HTTPS and HSTS, SRI and site isolation.

Security · Foundation · 14 lessons · about 160 minutes · https://devdump.katkode.com/courses/web-security-model

Why it matters: Origins, cookies, CORS and CSP decide what a web page may do; every web bug class is a way around them.

Prerequisites: [How networks work, seen by an attacker and a defender](https://devdump.katkode.com/courses/networking-for-security.md)

## What you will learn

- Decide whether two URLs are same-origin and same-site, and name the browser rules that use each unit
- Explain what the same-origin policy blocks (reads) and allows (writes, embedding), and why XSS bypasses it
- Choose cookie attributes and prefixes for a session cookie, and predict when SameSite sends it
- Trace simple and preflighted CORS requests, and spot reflected-origin, null and suffix-match misconfigurations
- Write a strict nonce-based CSP with frame-ancestors, and explain what it stops and what it does not stop
- Explain how HTTPS, Secure cookies and HSTS together defeat Firesheep-style session hijacking
- Use Subresource Integrity correctly, and explain its limits with the polyfill.io and British Airways cases
- Map each web bug class to the browser rule that it gets around and to the defence that works

## Lesson 1: How a page loads: HTML, subresources, JavaScript and the DOM

Every rule in this course answers one question: **when code from one place runs in your browser, what is it allowed to touch?** To answer it, you first need to know what a web page is made of.

When you type `https://shop.example.com`, the browser sends one HTTP GET request. (You met requests, responses and headers in the networking course.) The browser gets back one document written in **HTML** (HyperText Markup Language).

*Hypertext* is text that contains links to other text. In 1989 and 1990, Tim Berners-Lee proposed the Web with hypertext as its basis. Tim Berners-Lee was a computer scientist at CERN (the European particle physics laboratory). *Markup* means that tags such as `<h1>...</h1>` wrap the content and describe its structure.

```
<!doctype html>
<html>
  <head>
    <title>Shop</title>
    <link rel="stylesheet" href="/style.css">
    <script src="https://cdn.example.net/lib.js"></script>
  </head>
  <body>
    <h1 id="greet">Hello</h1>
    <img src="https://img.example.net/logo.png" alt="logo">
    <script>
      document.getElementById("greet").textContent = "Hello, Ana";
    </script>
  </body>
</html>
```
*A tiny page that https://shop.example.com serves. Three of its lines point at other files. Two of those files are on other servers.*

A tag with its content is an **element**. Some elements point at other files that the page needs. We call these files **subresources**: the stylesheet in `<link>`, the scripts in `<script src>` and the image in `<img>`. The browser makes a separate HTTP request for each one. Nothing stops those requests from going to servers other than the one that sent the page.

The browser reads (parses) the HTML from top to bottom. The browser pauses parsing when it meets a `<script>` without the `async` or `defer` attribute. It fetches the script and runs it, then it continues parsing. The browser fetches images and stylesheets while parsing continues.

**Animation: One page, four requests to three servers**
1. The navigation: one GET for the page itself. The response body is the HTML above.
2. Parsing reaches the stylesheet link and asks the same server for it.
3. The script tag points at a different server. Parsing pauses until lib.js arrives and has run.
4. The image comes from a third server. The page now depends on three operators, and the shop controls only one of them.

**JavaScript** (JS) is the programming language that browsers run inside pages. Brendan Eich created it in 1995. Eich was a programmer at Netscape (the company behind the Netscape Navigator browser). JavaScript first shipped in September 1995 in a Navigator 2.0 beta, under the name LiveScript. The name changed to JavaScript for the release that December. Despite the name, JavaScript is a different language from Java.

Scripts do not edit the HTML text. The browser turns the parsed HTML into the **DOM** (Document Object Model). The DOM is the page as a tree of objects, one per element, that scripts can read and change. *Document* means that the DOM models the page. *Object model* means that each part is an object with properties and methods. When a script changes the DOM, the screen changes.

**Animation: What the inline script does to the DOM**
1. getElementById finds the h1 element in the DOM tree. h is now a reference to that object, not a copy of the text.
2. Reading a property of the DOM object gives the current text.
3. Assigning the property changes the tree, and the browser repaints the heading. No request to the server happened.
4. document.cookie returns the cookies the page may see as one string. Assume the site earlier set a non-HttpOnly cookie theme=dark (cookies are lesson 4).
5. fetch() asks the browser to send an HTTP request from script. The browser attaches cookies for shop.example.com and hands the response back.

> **key:** A script runs with the authority of **the page that includes it**, not the server it came from. `lib.js` from `cdn.example.net` runs as if `shop.example.com` had written it. It can read and change the shop's DOM. It can read the shop's visible cookies. It can send requests to the shop with the user's cookies. When you include a script, you give it your keys.

That one fact explains most of web security. Pages mix content from many origins. So the browser needs rules for who may read what. The rest of the course builds these rules one at a time:

- **Origins** name the owner of each piece (lesson 2).
- The **same-origin policy** keeps owners apart (lesson 3).
- Cookies, CORS (Cross-Origin Resource Sharing), CSP (Content Security Policy), framing rules, HTTPS (encrypted HTTP) and process isolation each tighten or loosen that wall. Each one gets its own lesson.

**Predict:** A month later, someone compromises the company that runs cdn.example.net and replaces lib.js. The shop's own server is untouched. What can the new lib.js do on shop pages?

*Answer:* The new lib.js can do everything that the shop's own code can do. It can read what the user types into the shop's forms and rewrite prices. It can send requests to the shop with the user's cookies attached. The browser does not know that the file changed, because it runs whatever arrives at that URL. This is exactly how the polyfill.io takeover in 2024 reached more than 100,000 sites. Lesson 12 shows the defences (Subresource Integrity, self-hosting, CSP).

**Quiz:** A page has, in order: `<script src=a.js>`, `<img src=b.png>`, `<script src=c.js async>`. Which one pauses HTML parsing until the browser fetches and runs it?
A. a.js, because a plain script tag blocks parsing
B. Only b.png, because images are large
C. c.js, because async means the parser waits for it
D. None of them, because browsers never pause parsing

*Answer:* A. a.js, because a plain script tag blocks parsing. A script tag without async or defer stops the parser until the browser fetches and runs the script. The browser fetches images in parallel. Async scripts run whenever they arrive, and they do not block the parser.

**Quiz:** A page includes a script from a third-party CDN (content delivery network: a company that serves files for other sites). Why can that script read the page's cookies, unless the cookies carry HttpOnly (a flag that hides cookies from scripts)?
A. Because browsers trust CDNs by default
B. Because the CDN also sets the cookies
C. It cannot, because scripts can only read cookies of the server they came from
D. Because an included script runs in the including page's context, with that page's origin

*Answer:* D. Because an included script runs in the including page's context, with that page's origin. The browser judges a script by the page it runs in, not by where its bytes came from. An included script is part of the page. So the script gets the page's DOM and its non-HttpOnly cookies through document.cookie. It can also send requests as the page.

## Lesson 2: Origins and sites: how the browser names who owns a page

The browser needs a name for "who owns this page", so that it can keep different owners apart. That name is the **origin**. An origin has three parts:

- the **scheme**: the protocol, `http` or `https`
- the **host**: the domain name or IP address
- the **port**: the TCP port, 80 by default for http and 443 for https

MDN Web Docs is Mozilla's reference site for web developers. This course uses MDN as a main source. MDN calls the origin the scheme/host/port *tuple*. A tuple is an ordered group of values that together form one thing.

Two URLs are **same-origin** only if all three parts match exactly. The path, query string and fragment do not matter.

**Animation: Comparing a URL with the page's origin**
1. Only the path differs. Scheme, host and port all match, so the two URLs are same-origin and same-site.
2. http instead of https. The scheme differs (and so does the default port), so it is cross-origin. Since 2019 a site includes the scheme too, so it is also cross-site.
3. An explicit port 8443. Ports differ, so it is cross-origin. A site ignores ports, so it is still same-site.
4. A sibling subdomain. Hosts differ, so cross-origin. Both share the registrable domain example.com, so same-site.
5. A look-alike host. It starts with shop.example.com but its registrable domain is evil.net: cross-origin and cross-site. String prefix checks get this wrong (lesson 7).

```
// The URL API computes origins the same way the browser does.
new URL("https://shop.example.com/cart?id=7").origin
// "https://shop.example.com"      (default port 443 is left out)
new URL("https://shop.example.com:443/").origin
// "https://shop.example.com"      (same origin as above)
new URL("https://shop.example.com:8443/").origin
// "https://shop.example.com:8443" (different origin)
new URL("http://shop.example.com/").origin
// "http://shop.example.com"       (different origin)
```
*Paste these lines into a browser console. The browser serializes an origin as scheme://host. It adds :port only when the port is not the default.*

Some rules use a coarser unit, the **site**. A site is the scheme plus the **registrable domain**. The registrable domain is the public suffix plus one more label. A **public suffix** is a name under which anyone can register their own domain, such as `com`, `co.uk` or `github.io`. People also call public suffixes eTLDs (effective top-level domains), because they behave like a TLD (top-level domain, the last label such as `com`). In the same way, the registrable domain is called eTLD+1.

You cannot find the public suffix from the name alone. So browsers use the [Public Suffix List](https://publicsuffix.org/). Mozilla started this list, and it is maintained as a community resource. Under the list, `alice.github.io` and `bob.github.io` are **different sites**, because `github.io` is a public suffix. But `www.example.com` and `login.example.com` are the **same site**, `https://example.com`.

> **warn:** Same-site is not same-origin. `login.example.com` and `blog.example.com` are same-site but cross-origin. A weak subdomain is "same-site" with your login page. Examples are an old blog or a marketing page that a vendor runs. Cookie rules and SameSite (lesson 5) treat that weak subdomain as a friend.

Which unit applies where:

- **Origin**: the same-origin policy, CORS, `postMessage` checks, storage such as `localStorage` (a key-value store a page can keep in the browser), and CSP's `'self'` keyword.
- **Site**: the `SameSite` cookie attribute and Chrome's Site Isolation (lesson 13).
- **Domain (no scheme or port)**: cookie scoping with `Domain`, and HSTS (HTTP Strict Transport Security, lesson 11). HSTS identifies a host by name only.

Keep these three units apart. Then you can answer many "why did the browser allow that?" questions later.

**Quiz:** Is `https://app.example.com:8443` same-origin with `https://app.example.com`, and is it same-site?
A. Same-origin but cross-site
B. Cross-origin and cross-site
C. Same-origin and same-site
D. Cross-origin but same-site

*Answer:* D. Cross-origin but same-site. The ports differ (8443 vs the default 443), so the origins differ. A site is the scheme plus the registrable domain, and a site ignores ports. So both URLs are the site https://example.com.

**Quiz:** Why are `alice.github.io` and `bob.github.io` cross-site, while `www.example.com` and `login.example.com` are same-site?
A. GitHub sends a special header that splits sites
B. Any domain with more than two labels is always cross-site
C. Because their IP addresses differ
D. github.io is on the Public Suffix List, so each user's subdomain is its own registrable domain

*Answer:* D. github.io is on the Public Suffix List, so each user's subdomain is its own registrable domain. The Public Suffix List marks github.io as a suffix under which anyone can register a name. So the registrable domains are alice.github.io and bob.github.io. example.com is not a public suffix. So both of its subdomains share the registrable domain example.com.

**Predict:** Before late 2019, `http://www.example.com` and `https://www.example.com` counted as the same site. What changed, and why does it matter?

*Answer:* The definition of site now includes the scheme, a rule called "schemeful same-site" that the HTML standard added in November 2019. So an http page and an https page of the same domain are cross-site. Chrome has applied the rule to SameSite cookies since version 91. Firefox and Safari did not yet do so by default at the time of writing. The change matters because anyone on the network can tamper with plain http traffic. If the http version counted as same-site, an attacker who injects content into it would get the trust that SameSite cookies give to same-site requests.

## Lesson 3: The same-origin policy: what it blocks and what it lets through

You are logged in to your webmail in one tab. In another tab, you open a page from `evil.example`. Its JavaScript calls `fetch("https://mail.example/inbox")`. Suppose the browser handed the response to that script. Then any page you visit could read your email.

The **same-origin policy** (SOP) is the browser rule that stops this attack. Under SOP, a document or script from one origin has only very limited access to resources and documents from another origin. SOP does not stop everything that crosses origins. The exceptions are where most web attacks live.

MDN sorts cross-origin interactions into three kinds:

1. **Writes are typically allowed.** Links, redirects and form submissions to other origins go through. The other server receives the request and may act on it.
2. **Embedding is typically allowed.** Some elements can load cross-origin content and use it: `<script src>`, stylesheets, `<img>`, `<video>`, fonts and `<iframe>`. An `<iframe>` is an element that shows another page inside this one (lesson 9).
3. **Reads are typically blocked.** A script cannot read the body of a cross-origin response or the inside of a cross-origin document. The exception is when the other server opts in (CORS, lessons 6 and 7).

Embedding leaks a little. A page can learn an embedded image's size, or whether a resource loaded at all.

**Animation: The policy blocks reading, not sending**
1. Script on evil.example asks the browser to fetch the victim's inbox from another origin.
2. The request really is sent, with an Origin header naming the caller. By default a cross-origin fetch carries no cookies, but the server still sees the request.
3. The server answers. The response contains no CORS header granting evil.example access.
4. The browser withholds the body. The script gets a TypeError and the console logs a CORS error. This is the read that SOP blocks.
5. Now the page submits a hidden HTML form to mail.example. Forms are cross-origin writes, which SOP allows. Whether cookies ride along depends on SameSite (lesson 5).
6. If the server trusts the cookie alone, the change goes through. SOP never promised to stop this; it is cross-site request forgery (CSRF: another site forges a request your browser sends), covered in the next courses.

```
// Running on https://evil.example
try {
  const r = await fetch("https://mail.example/inbox");
  console.log(await r.text());          // never reached
} catch (e) {
  console.log(e.name);                  // "TypeError"
  // The console separately shows: "blocked by CORS policy:
  // No 'Access-Control-Allow-Origin' header is present"
}

// Running on https://mail.example (same origin): works
const r = await fetch("/inbox");
console.log((await r.text()).length);
```
*The script learns only that something failed. For security, the browser sends the details of a CORS failure to the developer console, not to JavaScript.*

> **key:** The same-origin policy limits what a page can **read** from other origins. It does not stop a page from **sending** requests to them. It also does nothing at all to code that already runs inside your origin. State-changing endpoints need their own protection on the server.

The same split applies to windows. A page can hold references to other windows, such as an iframe's `contentWindow` or a popup from `window.open()`. Across origins, only a few things work through those references:

- `postMessage()` (lesson 10)
- `close()` and `focus()`
- reading `closed` and `length`
- writing `location` to navigate the window

Almost everything else throws an error, including access to the other window's DOM. Scripts can also read a few navigation properties, such as `parent`, `top` and `opener`.

Browser storage is also split by origin. Each origin gets its own `localStorage` and IndexedDB (a larger in-browser database for structured data). Cookies are the exception. They follow older, looser domain rules, which is why they get two lessons of their own.

Older pages set `document.domain` to a parent domain to relax the check. MDN marks this setter as deprecated because it undermines the policy. Since Chrome 115, the setter has no effect unless the page sends an `Origin-Agent-Cluster: ?0` header. (?0 means false: no per-origin isolation.)

**Real case: the Samy worm (October 2005).** Samy Kamkar was then a 19-year-old developer. Kamkar found a way to put script into a profile on MySpace, the largest social network of the time. The script added the viewer as a friend and copied itself into the viewer's profile.

Kamkar's own write-up shows SOP at work. MySpace showed profiles on `profile.myspace.com`. But the add-friend request had to go to `www.myspace.com`, a different host and so a different origin. The script's request there was refused. The worm's answer was to reload the page on `www.myspace.com`, after which every request was same-origin. The script then read the page that contained MySpace's random anti-forgery token, and used the token.

Over a million users had run the worm within 20 hours of its release on 4 October 2005. The lesson: SOP protects origins from **each other**. Script injected *into* an origin gets all of that origin's power. We call this injection cross-site scripting, or XSS (X for "cross", because CSS already meant Cascading Style Sheets). XSS is the subject of the client-side attacks course.

**Defender view.** You do not need to enable SOP, and you cannot disable it for your users. You have three jobs:

- Avoid weakening SOP. Careless CORS headers, `document.domain` and `postMessage` listeners that trust anyone all weaken it.
- Protect cross-origin writes on the server with SameSite cookies and anti-forgery tokens. An anti-forgery token is a secret random value that a site puts in its own forms and checks on submission. A request forged elsewhere lacks the token.
- Keep attacker script out of your origin.

Server logs are useful here. Some requests to state-changing endpoints have an `Origin` header that names a site you do not own. Such requests are a signal worth alerting on.

**Quiz:** A page on evil.example contains `<img src="https://bank.example/logo.png">`. It also runs `fetch("https://bank.example/balance")`. With no CORS headers from bank.example, what happens?
A. Both are blocked, and nothing is sent to bank.example
B. The image is blocked but the fetch succeeds
C. Both succeed, because GET requests are always readable
D. The image displays, and the fetch is sent but the script cannot read the balance

*Answer:* D. The image displays, and the fetch is sent but the script cannot read the balance. The browser allows a cross-origin image embed, so the logo shows. The browser sends the fetch too, because SOP does not stop sending. But the response has no Access-Control-Allow-Origin header that names evil.example. So the browser withholds the response body from the script.

**Quiz:** Which statement about the same-origin policy is true?
A. It applies only to https pages
B. It stops script injected into your own pages from reading your cookies
C. It keeps localStorage separate per origin
D. It prevents other sites from sending POST requests to your server

*Answer:* C. It keeps localStorage separate per origin. The browser partitions storage such as localStorage and IndexedDB by origin. SOP does not stop cross-origin writes such as form POSTs. SOP does nothing against script that runs inside your origin (XSS). And SOP applies to http and https alike.

## Lesson 4: Cookies, sessions, and how Firesheep hijacked them in 2010

HTTP is stateless: each request stands alone. So the server needs a way to recognise you on the next click. The answer is the **cookie**: a small `name=value` pair that the server asks the browser to store. The server sets it with the `Set-Cookie` response header. The name comes from the Unix programmers' "magic cookie", a token that a program receives and hands back unchanged. The browser sends the cookie back on later requests to that server in the `Cookie` request header, automatically, without any script asking.

Most sites store a **session identifier** in that cookie. A session identifier is a long random value that is the key to a record on the server. An example record is "this session belongs to Ana, logged in at 09:14". RFC 6265bis is the IETF (Internet Engineering Task Force) draft that defines cookies. (RFC means Request for Comments, the IETF's numbered document series; "bis" marks a revision.) RFC 6265bis recommends exactly this pattern, because the cookie then reveals nothing by itself.

```
POST /login HTTP/1.1
Host: social.example
Content-Type: application/x-www-form-urlencoded

user=ana&password=correct-horse

HTTP/1.1 302 Found
Location: /home
Set-Cookie: sid=7f3a9c41e2b8; Path=/

GET /home HTTP/1.1
Host: social.example
Cookie: sid=7f3a9c41e2b8
```
*Log in once. After that, every request carries the session cookie. The server looks up sid in its session store to know who you are.*

> **key:** A session cookie is a **bearer token**: the server treats whoever bears (holds) it as the logged-in user. Nobody needs a password to use it. So the session ID needs as much protection as the password, for as long as the session is valid.

**Real case: Firesheep (October 2010).** On 24 October 2010, software developer Eric Butler released Firesheep, a Firefox extension, at the ToorCon 12 security conference. Butler's announcement explains the gap that Firesheep exposed. Sites commonly encrypted the login form, so the password was safe. But the sites then served every later page over plain HTTP, so the session cookie crossed the network unencrypted on each request.

On an open Wi-Fi network, anyone nearby can capture that traffic. Firesheep did this capture with one button. It listened, and it showed the name and photo of each person it saw using a supported site. A double-click logged you in as that person. The EFF (Electronic Frontier Foundation) listed Facebook, Twitter, Yelp and Flickr among the affected sites. Butler called the attack HTTP session hijacking, also known as sidejacking.

**Animation: Firesheep: an encrypted login, then a cookie sent in clear**
1. Ana logs in over HTTPS. The password is encrypted, and the session cookie comes back encrypted too.
2. The site then redirects to plain HTTP pages. Every request now carries Cookie: sid=7f3a in clear text over the shared Wi-Fi.
3. The same radio frames reach every device on the network. Firesheep on the nearby laptop reads the Cookie header.
4. The laptop replays the cookie. The server cannot tell the two browsers apart and answers as if it were Ana.
5. The fix: every page over HTTPS and the cookie marked Secure, so it is never sent over HTTP. The overheard frames are ciphertext.

Butler's conclusion was blunt: the only effective fix is full end-to-end encryption. That means HTTPS (HTTP over TLS, Transport Layer Security) on every page, not just the login. The EFF used the moment to push for sitewide HTTPS. The EFF quoted Google's report on Gmail. Turning on HTTPS for all Gmail users needed no extra machines. TLS accounted for less than 1% of CPU load on Google's front ends.

Two more pieces close the gap completely. Both come later in this course:

- The `Secure` cookie attribute (lesson 5). It keeps a cookie off plain HTTP, even if some page or an attacker's injected link uses `http://`.
- HSTS (lesson 11). It makes the browser refuse plain HTTP for the whole site.

```
# Vulnerable (2010 pattern): HTTPS only for the login form
Set-Cookie: sid=7f3a9c41e2b8; Path=/
# ...later pages served over http://social.example/

# Fixed: HTTPS everywhere, cookie never sent over HTTP,
# hidden from page scripts, browser told to refuse HTTP
Set-Cookie: __Host-sid=7f3a9c41e2b8; Secure; HttpOnly; SameSite=Lax; Path=/
Strict-Transport-Security: max-age=63072000; includeSubDomains
```
*The next lesson explains each attribute in the fixed line. Lesson 11 explains HSTS.*

**Defender view.**

- *Prevent*: use HTTPS on every page, `Secure` on every session cookie, and HSTS. Issue a fresh session ID at login, so that an ID planted before login is useless.
- *Detect*: look for the classic hijack signal in authentication and web server logs. The signal is one session ID used from two IP addresses or two different user agents at the same time. A session ID that jumps between distant locations is the same signal.
- *Respond*: revoke the session on the server, then force re-login. When you delete the session record, the stolen cookie becomes worthless.

RFC 6265bis also warns that an encrypted or signed cookie value does not help here. An attacker can still transplant the whole cookie to another browser and replay it.

**Quiz:** Why did Firesheep work against sites that already used HTTPS for their login page?
A. The sites stored the passwords without hashing
B. The session cookie was sent over plain HTTP on the pages after login
C. Firesheep could decrypt HTTPS traffic on open Wi-Fi
D. Their HTTPS certificates were invalid

*Answer:* B. The session cookie was sent over plain HTTP on the pages after login. Only the login was encrypted. Every later request went over plain HTTP with the session cookie in the Cookie header. On a shared network, anyone could read and replay that cookie. Firesheep never needed the password or any decryption.

**Quiz:** A developer proposes a fix for sidejacking: encrypt the session cookie's value with a server key. Why is that fix not enough?
A. The attacker can still copy the whole encrypted cookie and replay it, and the server will accept it
B. Encryption makes the cookie too long for browsers
C. Browsers reject encrypted cookies
D. It is enough, because nobody else can use an encrypted cookie

*Answer:* A. The attacker can still copy the whole encrypted cookie and replay it, and the server will accept it. The server only checks that the cookie it receives is valid. A stolen encrypted cookie is still valid. The fix is to keep the cookie off the network in clear text (HTTPS everywhere plus Secure). Also revoke sessions on suspicion.

## Lesson 5: Cookie attributes: Secure, HttpOnly, SameSite, Domain, Path, prefixes

A bare `Set-Cookie: sid=abc` goes to the setting host on every request, over HTTP or HTTPS. Any script on the page can read it. Attributes, added after semicolons, narrow that down. Each attribute answers a different question:

- **Secure**: only send over HTTPS (localhost is exempt). Pages served over `http:` cannot set it.
- **HttpOnly**: hide the cookie from JavaScript (`document.cookie`). The browser still sends it with requests, including those made by `fetch()`.
- **SameSite**: whether to send it on requests that come from another site.
- **Domain** and **Path**: which hosts and URL paths receive it.
- **Expires** or **Max-Age**: when it dies. Without either, it is a *session cookie* in the browser's sense. Such a cookie lasts only for the browser session. The browser deletes it when the browser closes (though session restore can keep it alive). Do not confuse this kind of cookie with a cookie that holds a session ID.

```
# Weak: readable by any script, sent over HTTP, sent cross-site in
# browsers without Chrome-style default Lax,
# shared with every subdomain, lives for a year
Set-Cookie: sid=7f3a9c41e2b8; Domain=example.com; Max-Age=31536000

# Strong: host-only, HTTPS-only, invisible to scripts,
# not sent on cross-site subrequests, ends with the browser session
Set-Cookie: __Host-sid=7f3a9c41e2b8; Secure; HttpOnly; SameSite=Lax; Path=/
```
*Max-Age is in seconds: 31536000 is 365 days. The strong version has no Max-Age, so it is a session cookie.*

**Domain and Path.** Without `Domain`, a cookie is *host-only*: the browser sends it only to the exact host that set it. With `Domain=example.com`, it goes to `example.com` and **every** subdomain. A host can only name itself or a parent domain, never a public suffix such as `com` or `co.uk`. The browser ignores cookies that break this rule.

`Path=/docs` limits sending to URLs under `/docs`, but MDN and RFC 6265bis both warn that Path is not a security boundary. A page on another path of the same origin can still reach the cookie through script.

RFC 6265bis describes two more weaknesses. First, cookies are not isolated by port. A service on port 8080 sees the cookies of the service on port 443 of the same host. Second, cookies have **weak integrity**. `foo.example.com` can set a cookie with `Domain=example.com`. `bar.example.com` will receive that cookie and cannot distinguish it from its own.

**SameSite** uses the *site* from lesson 2.

- `Strict`: sent only when the request comes from the same site. Even when you follow a link from another site to yours, the request arrives without it.
- `Lax`: also sent on cross-site requests that are a **top-level navigation** (the address bar changes) **and** use a safe method such as GET. Not sent on cross-site `fetch()`, images, scripts, iframe loads or form POSTs.
- `None`: sent on every request, but the browser accepts it only together with `Secure`.

Since Chrome 80, Chrome treats a cookie with no SameSite attribute as Lax. Chrome has one temporary relaxation for such a default-Lax cookie. Chrome still sends it on a cross-site top-level POST if the cookie was set within the last two minutes. Other browsers differ, so set the attribute explicitly.

**Animation: Is the cookie sent? (1 = yes, 0 = no)**
1. Every mode sends the cookie on requests from your own site. The differences are all about requests started by other sites.
2. A user clicks a link on another site to yours. Lax sends the cookie, so they arrive logged in. Strict does not.
3. A hidden form on an attacker's site POSTs to yours. Only None sends the cookie. This is why SameSite is a strong CSRF defence. (Chrome's default-Lax still sends it within two minutes of the cookie being set.)
4. Subresources, script fetches and framed pages started by another site get the cookie only under None. Framed pages therefore look logged out, which also blunts clickjacking (lesson 9).
5. None is for cookies that must work when embedded elsewhere (widgets, cross-site sign-in). Even then, browser and user settings that block third-party cookies may drop them.

**Cookie prefixes** turn the weak-integrity problem around. The browser enforces rules based on the cookie's *name*:

- The browser accepts `__Secure-` names only with `Secure`, from an HTTPS page.
- `__Host-` names must also have `Path=/` and **no** `Domain`. So the browser locks a `__Host-` cookie to the exact host that set it. A sibling subdomain cannot plant or overwrite it.

Chrome 140 and Firefox 143 support the newer prefixes `__Http-` and `__Host-Http-`. These prefixes also require that an HTTP header set the cookie with HttpOnly, never a script. A browser that does not understand prefixes accepts the cookie anyway. So prefixes are a hardening step on top of correct attributes, not a replacement.

```
// On https://shop.example.com with these response headers:
//   Set-Cookie: theme=dark; Path=/
//   Set-Cookie: __Host-sid=7f3a9c41e2b8; Secure; HttpOnly; SameSite=Lax; Path=/
console.log(document.cookie);   // "theme=dark"   (sid is hidden)

// Script can still USE the session: the browser attaches it.
await fetch("/api/orders", { method: "POST", body: "..." });

// Rejected by the browser (from MDN's examples):
//   Set-Cookie: __Host-id=1; Secure                         (no Path=/)
//   Set-Cookie: __Host-id=1; Secure; Path=/; Domain=example.com
//   Set-Cookie: __Secure-id=1                               (no Secure)
```
*HttpOnly stops an injected script from stealing the cookie value, but not from sending requests with it.*

> **warn:** HttpOnly is often oversold. It stops cookie **theft** by script, so an attacker cannot carry the session to their own machine. It does not stop script in your page from **using** the session right there. The Samy worm used the session in that way. You still need to prevent XSS at its source.

**Defender view.** Audit every `Set-Cookie` that your applications send. Browser developer tools list each cookie with its attributes. Session and auth cookies should be `__Host-` prefixed, `Secure`, `HttpOnly`, and `SameSite=Lax` or `Strict`. A `Domain=` attribute on a session cookie means that every subdomain receives the cookie, including the forgotten ones. Treat that attribute as a finding.

**Quiz:** https://shop.example.com sends these Set-Cookie headers. Which one will a supporting browser reject?
A. `__Secure-sid=1; Secure; Domain=example.com`
B. `__Host-sid=1; Secure; Path=/; Domain=example.com`
C. `__Host-sid=1; Secure; Path=/`
D. `sid=1; Secure; HttpOnly`

*Answer:* B. `__Host-sid=1; Secure; Path=/; Domain=example.com`. A __Host- cookie must have Secure, Path=/ and no Domain attribute. The __Host- header with Domain=example.com breaks this rule, so the browser rejects it. __Secure- only requires Secure from an HTTPS page, so Domain is allowed there.

**Quiz:** A session cookie has `SameSite=Lax; Secure; HttpOnly`. An attacker's page auto-submits a hidden form that POSTs to your /transfer endpoint. Does the cookie go with the request?
A. Yes, because form submissions are top-level navigations
B. Yes, because HttpOnly cookies are always sent
C. No: Lax only sends on cross-site top-level navigations with a safe method, and POST is not safe
D. No, because Secure blocks all cross-site requests

*Answer:* C. No: Lax only sends on cross-site top-level navigations with a safe method, and POST is not safe. Lax requires both a top-level navigation and a safe method like GET. A cross-site POST fails the second test, so the browser does not send an explicitly Lax cookie. (Chrome's default-Lax for cookies without the attribute has a two-minute exception. That exception is another reason to set the attribute explicitly.)

## Lesson 6: CORS: how a server opts in to cross-origin reads

The same-origin policy (SOP) blocks cross-origin reads, but real applications need some of them. The front end at `https://app.example.com` must read JSON from `https://api.example.com`, a different origin. **CORS** (Cross-Origin Resource Sharing) is the opt-in. The server adds response headers that say which other origins may read the response. The browser enforces those headers.

The WHATWG Fetch standard explains why CORS must be opt-in. (The Fetch standard is the specification that defines how browsers fetch anything. The Web Hypertext Application Technology Working Group writes it.) Without the opt-in, pages could read responses from servers behind a firewall, such as company intranets. Pages could also read responses fetched with the user's cookies.

```
GET /items HTTP/1.1
Host: api.example.com
Origin: https://app.example.com

HTTP/1.1 200 OK
Content-Type: application/json
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin

[{"id": 7, "name": "lamp"}]
```
*The browser adds Origin. The script sees the body only if the server's Access-Control-Allow-Origin (ACAO) equals that origin exactly, or is *.*

`Access-Control-Allow-Origin` takes exactly one value: a single origin, `null`, or `*`. The `*` value means any origin. The browser accepts `*` only for requests without credentials (such as cookies). The header cannot hold a list. A server that trusts several origins must check the request's `Origin` against its own list. Then the server echoes back the one that matched.

Important: in this exchange, the request reached the server, and the server did its work **before** the browser checked the header. For simple reads, that order is harmless. For requests that could change data, the browser asks first.

**Simple requests** need no advance check. MDN uses this term, which comes from the old CORS spec. A request is simple if all of these are true:

- It uses GET, HEAD or POST.
- It sets only a few safelisted headers: `Accept`, `Accept-Language`, `Content-Language`, `Content-Type`, and a single-range `Range`.
- Any `Content-Type` is one of `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`.

The reason: an HTML `<form>` could always send exactly these requests to any origin. So servers already had to handle them.

Any other request triggers a **preflight**. Examples are PUT or DELETE, a JSON body, or a header outside the safelist, such as `Authorization`. A preflight is an automatic `OPTIONS` request that the browser sends first. (OPTIONS is the HTTP method for asking what a resource supports.) The browser sends the real request only if the server's answer allows it.

**Animation: A simple request, a preflighted one, and a refused one**
1. A plain GET is simple: the browser sends it immediately with an Origin header.
2. The response names app.example in ACAO, so the browser releases the body to the script.
3. A PUT with a JSON body is not simple. Before sending it, the browser sends OPTIONS with Access-Control-Request-Method: PUT and Access-Control-Request-Headers: content-type.
4. The server answers 204 with Allow-Methods: PUT, Allow-Headers: Content-Type and ACAO: app. Only now is the real PUT sent.
5. A DELETE the server does not list. The preflight answer does not allow it, so the browser never sends the DELETE at all and the script gets a TypeError.

```
// Simple: GET with no custom headers. No preflight.
fetch("https://api.example.com/items");

// Simple: POST with a form content type. No preflight,
// and the server receives it whatever its CORS headers say.
fetch("https://api.example.com/search", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: "q=lamp",
});

// Preflighted: JSON content type is not on the safelist.
fetch("https://api.example.com/items/7", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "desk lamp" }),
});
```
*The browser decides simple versus preflighted from the method, headers and content type. The page cannot skip the preflight.*

The browser can cache the preflight answer. `Access-Control-Max-Age: 86400` lets the browser reuse the answer for up to 86,400 seconds (24 hours). Each browser caps this value, though. Without the header, the default is 5 seconds. Preflight requests never carry cookies.

When a response depends on the `Origin` header, the server must also send `Vary: Origin`. The Fetch standard requires this header. It stops a shared cache from storing the answer for one origin and replaying that answer to another origin.

> **warn:** **Browsers** enforce CORS, and CORS is about **reading**. It is not access control on your server. `curl`, or a script outside a browser, ignores CORS completely. Also, a simple request reaches your server even when the browser will later hide the response. The server still has to do authentication and authorization for every request.

**Predict:** A page on https://app.example.com calls `fetch` with method POST and header `Content-Type: application/json` to https://api.example.com. Will the browser send a preflight?

*Answer:* Yes. POST is a safelisted method, but `application/json` is not one of the three safelisted content types. So the request is not simple. The browser sends `OPTIONS` with `Access-Control-Request-Method: POST` and `Access-Control-Request-Headers: content-type`. It sends the POST only if the reply allows both.

Many JSON APIs rely on this as a side benefit. An attacker's page cannot send them a cross-origin `application/json` POST without the server's permission. That benefit only helps if the server rejects bodies sent with other content types. A `text/plain` POST that holds JSON is still a simple request.

**Quiz:** A preflight response includes `Access-Control-Max-Age: 600`. What does that do?
A. The browser may reuse this preflight's answer for up to 600 seconds instead of sending a new OPTIONS request
B. The server will reject requests older than 600 seconds
C. The browser may cache the real response for 600 seconds
D. The cookie set by the response expires after 600 seconds

*Answer:* A. The browser may reuse this preflight's answer for up to 600 seconds instead of sending a new OPTIONS request. Access-Control-Max-Age controls only how long the browser may cache the result of the preflight (the allowed methods and headers). Each browser's own maximum still applies. The header does not affect caching of the real response or any cookie.

**Quiz:** A cross-origin fetch fails. Why can the page's JavaScript not find out whether the cause was a missing ACAO header or a server error?
A. Browsers deliberately report CORS failures to script only as a generic error; details go to the developer console
B. Because fetch() does not support error handling
C. Because the Origin header was stripped
D. Because the server never received the request

*Answer:* A. Browsers deliberately report CORS failures to script only as a generic error; details go to the developer console. If scripts learned the exact reason, a page could probe other origins and learn about them. So the script sees only a TypeError. The developer console shows the detailed reason for whoever is debugging.

## Lesson 7: CORS with credentials, and the misconfigurations that leak data

By default, a cross-origin `fetch()` sends **no cookies**. To send them, the page must ask with `credentials: "include"` (or `withCredentials = true` on the older XMLHttpRequest API). The browser then releases the response only if the server answers with **both** of these headers:

- `Access-Control-Allow-Credentials: true`.
- `Access-Control-Allow-Origin` set to the **exact** requesting origin. The browser does not accept the wildcard `*` with credentials. It blocks the response if it sees one.

This pairing is where the danger is. A credentialed response (the answer to a request sent with cookies) is personal data. The browser fetched it with the victim's own session.

```
GET /api/me HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Cookie: __Host-sid=7f3a9c41e2b8

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Vary: Origin
Content-Type: application/json

{"email": "ana@example.com", "apiKey": "k_51c..."}
```
*The code is correct when you genuinely trust app.example.com. Every origin you echo here can read this user's data with their cookie.*

A list of trusted origins takes effort to maintain, so code takes shortcuts. PortSwigger's Web Security Academy lists the common shortcuts. (The Academy is free training from the makers of Burp Suite, a widely used web testing proxy.)

1. **Reflecting any origin**: the server copies the request's `Origin` into ACAO with credentials allowed. Any website can then read the user's data.
2. **Broken matching**: the check tests that the origin *ends with* `example.com`, so `https://hackersexample.com` passes. Or it tests that the origin *starts with* `https://example.com`, so `https://example.com.evil-user.net` passes.
3. **Trusting `null`**: browsers send `Origin: null` from sandboxed iframes, `data:` and `file:` documents and some redirects. An attacker can produce those on purpose.
4. **Trusting an `http://` subdomain**: a network attacker can inject script into that plain-HTTP origin. The attacker then reads the HTTPS API through it.
5. **Trusting a subdomain with XSS**: the trust extends to whoever can run script there.

**Animation: Why string matching on origins fails**
1. A genuine origin. The suffix check passes as intended.
2. Anyone can register hackersexample.com. Its origin also ends with example.com, so the suffix check grants it access.
3. The prefix check fails in the other direction: example.com.evil-user.net is an ordinary subdomain of evil-user.net that starts with the trusted string.
4. Exact comparison against a fixed set: both attacker origins are rejected and the genuine one passes. No parsing, no regex.

```
// VULNERABLE: trusts every origin, with cookies.
app.use((req, res, next) => {
  res.set("Access-Control-Allow-Origin", req.get("Origin"));
  res.set("Access-Control-Allow-Credentials", "true");
  next();
});

// FIXED: exact allowlist, credentials only for listed origins,
// and Vary so caches keep per-origin answers apart.
const ALLOWED = new Set(["https://app.example.com", "https://admin.example.com"]);
app.use((req, res, next) => {
  const origin = req.get("Origin");
  if (origin && ALLOWED.has(origin)) {
    res.set("Access-Control-Allow-Origin", origin);
    res.set("Access-Control-Allow-Credentials", "true");
  }
  res.append("Vary", "Origin");
  next();
});
```
*The code is middleware for Express (a Node.js web framework). The fix never echoes an origin that it has not matched exactly, and it never trusts null. A real API also answers preflight OPTIONS requests with Allow-Methods and Allow-Headers.*

**Why the fix works.** The browser releases a credentialed response only to the origin named in ACAO. Suppose that name comes from a fixed list of origins you control, served over HTTPS and free of XSS. Then only those pages can read the data. The `Vary: Origin` line stops a cache from serving one origin's permissive answer to another origin.

PortSwigger adds two more points:

- Internal sites often answer `Access-Control-Allow-Origin: *` without credentials, because they assume the network keeps outsiders away. But a public page opened by an employee can use that employee's browser to reach them. Chrome (since version 142) and Firefox (since 153) now ask the user for local network permission before a public site may do this. But users click Allow, and other browsers do not ask. So avoid wildcards on intranets.
- Remember the previous lesson's warning: CORS says who may *read*. So the server must still check that this user may see this data.

**Defender view.**

- *Prevent*: use one central, exact allowlist. Do not trust `null`, and use no wildcards on internal services. Set `SameSite=Lax` on session cookies too. That setting also keeps the cookies off cross-site `fetch()` calls, which removes much of the harm from a CORS mistake.
- *Detect*: probe your own APIs with requests that carry made-up `Origin` values. Scanners such as Burp Suite do this automatically. Alert if any response reflects those values with `Access-Control-Allow-Credentials: true`. In access logs, check credentialed API requests whose `Origin` is not one of your own front ends.
- *Respond*: fix the policy, then rotate any secrets (API keys, tokens) that those endpoints returned.

**Quiz:** A browser makes a cross-origin `fetch` with `credentials: "include"`. The response has `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Credentials: true`. What happens?
A. The browser blocks the script from reading the response
B. The script reads the response, since * allows everyone
C. The browser retries without cookies
D. The server has to resend with the exact origin

*Answer:* A. The browser blocks the script from reading the response. With credentials, the wildcard is not acceptable: the server must name the exact origin. The browser sees * and withholds the response. It reports a CORS error in the console. This rule exists to stop accidental exposure of personal data to every site.

**Quiz:** An API trusts any origin that fully matches the regular expression `https://.*example\.com`. Which origin would it wrongly trust?
A. https://app.example.com
B. http://app.example.com
C. https://hackersexample.com
D. https://example.com

*Answer:* C. https://hackersexample.com. The .* before example.com matches any characters, including none and including no dot. So hackersexample.com matches. The http origin fails because the pattern requires https. Exact comparison against a list avoids both mistakes.

**Quiz:** Why is trusting `Access-Control-Allow-Origin: null` dangerous?
A. Attackers can make a browser send Origin: null, for example from a sandboxed iframe or a data: URL
B. It is not dangerous; null means no origin can read
C. null disables the same-origin policy entirely
D. null is the origin of every localhost page

*Answer:* A. Attackers can make a browser send Origin: null, for example from a sandboxed iframe or a data: URL. Browsers send Origin: null from several unusual contexts, and an attacker controls some of them. One example is a sandboxed iframe on the attacker's own page. So trusting null trusts the attacker. PortSwigger recommends never allowlisting it.

## Lesson 8: Content Security Policy: telling the browser which scripts to trust

Lesson 1 showed that any script in your page runs with your origin's full power. **Cross-site scripting** (XSS) is a bug in which attacker-supplied text appears in your page in a form that the browser runs as code. The text can be a comment, a name or a URL parameter. [A small group of Microsoft security engineers settled on the name](https://learn.microsoft.com/en-us/archive/blogs/dross/happy-10th-birthday-cross-site-scripting) in January 2000, and the usual abbreviation is XSS. The real fix is to encode or sanitize data where it enters the page. The client-side attacks course covers that fix.

**Content Security Policy** (CSP) is the second layer. CSP is a response header in which the site tells the browser which scripts and other resources the page may load and run. If an injection still gets into the page, the browser refuses to run code that the policy did not approve.

A policy is a list of **directives**, separated by semicolons. **Fetch directives** say where each kind of resource may come from. `script-src` covers JavaScript, `style-src` covers CSS, `img-src` covers images, and `connect-src` covers `fetch()` targets. `default-src` is the fallback for any fetch directive that the policy does not list. Values include:

- `'self'`: the page's own origin. `'none'`: nothing.
- Hosts or schemes, such as `https://cdn.example.net` or `https:`.
- `'nonce-R4nd0m'`: allow only `<script>` elements that carry `nonce="R4nd0m"`. A **nonce** is a value used only once. It is random and fresh for every response, so an attacker cannot know it in advance. MDN glosses the word as "number used once", though the word is older English, from "for the nonce", meaning for this one occasion.
- `'sha256-...'`: allow only a script whose content has exactly this hash.

Once `script-src` or `default-src` is set, the browser blocks several kinds of inline code unless you explicitly allow them:

- inline `<script>` blocks
- inline event handlers such as `onerror="..."`
- `javascript:` URLs
- `eval()` (which runs a string as code)

```
# Weak: unsafe-inline lets any injected inline script run,
# and an allowlisted CDN may host files an attacker can use.
Content-Security-Policy: script-src 'self' 'unsafe-inline' https://cdn.example.net

# Strict (nonce-based), MDN's recommended policy plus strict-dynamic and reporting:
# (one header line; split here only for reading)
Content-Security-Policy: script-src 'nonce-R4nd0mV4lue' 'strict-dynamic'; object-src 'none'; base-uri 'none'; report-to csp-endpoint
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
```
*object-src 'none' blocks plugin content. base-uri 'none' stops an injected <base> tag from redirecting relative script URLs. report-to sends violations to your endpoint.*

**Animation: The browser's decision for each script under a nonce policy**
1. The server's own script tag carries nonce=R4nd0mV4lue, matching the header for this response. It runs.
2. An attacker's comment injected an inline script. It has no nonce (they could not know this response's value), so it is blocked and reported.
3. An injected img tag with an onerror handler. Inline event handlers are blocked under any script-src without 'unsafe-inline'.
4. An injected script tag pointing at an attacker's server. No nonce, so blocked, whatever the host.
5. app.js (trusted by nonce) creates a new script element. With 'strict-dynamic', trust passes to scripts that trusted scripts load, so it runs. Without it, it would be blocked.

```
const crypto = require("node:crypto");

app.get("/", (req, res) => {
  // New, unpredictable nonce for every response.
  const nonce = crypto.randomBytes(16).toString("base64");
  res.set("Content-Security-Policy",
    "script-src 'nonce-" + nonce + "' 'strict-dynamic'; " +
    "object-src 'none'; base-uri 'none'");
  // The template puts the nonce only on the server's own script tags,
  // never on anything built from user input.
  res.render("home", { nonce: nonce, comments: loadComments() });
});
```
*Nonces need a server that renders each response. For static pages, use script hashes instead, because hashes do not change between responses.*

Why not list allowed hosts? MDN explains that **allowlist policies** are hard to get right. They often include domains that host files an attacker can abuse. They also grow huge: MDN cites a case where integrating Google Analytics asked for 187 Google domains.

A **strict** policy uses nonces or hashes. A strict policy does not care where a script is hosted, only whether the server vouched for the script in this response.

Also note: if a directive contains a nonce or hash, browsers ignore `'unsafe-inline'` in that directive. The [strict CSP guide](https://web.dev/articles/strict-csp) on web.dev uses this rule to stay compatible with very old browsers. Those old browsers fall back to `'unsafe-inline'`, and modern ones ignore it.

**Real cases.** The Samy worm (lesson 3) ran its code through a `javascript:` URL hidden inside CSS. Some browsers of 2005 executed such URLs. The worm also used `eval()` to assemble blocked words such as `innerHTML`. A modern CSP refuses both of these by default.

The British Airways breach of 2018 is a harder test, and lesson 12 covers it. Attackers modified a script that BA itself served. So a policy that trusted the site's own files would have run it. Directives such as `connect-src` (which limits where scripts may send data), plus violation reports, give defenders a chance to notice data heading somewhere new.

**Deploying and detecting.** Start with the `Content-Security-Policy-Report-Only` header. With this header, the browser enforces nothing but reports every violation. So you can fix your own inline scripts first. When both headers are present, the browser applies the enforced policy, and the report-only policy only reports.

Violations arrive as JSON (type `csp-violation`) at the endpoint named in `Reporting-Endpoints`. In production, watch for a burst of reports with the same blocked URL or the same injected inline code across many users. Such a burst is a strong sign that someone found an injection point.

> **warn:** CSP is defence in depth (an extra layer behind the main fix), not a fix. A permissive policy with `'unsafe-inline'` stops almost nothing. Even a strict policy cannot help if your own trusted script takes attacker text and passes it to `eval()`. The same is true if your trusted script builds script elements from that text. Encode output and validate input first. Then add CSP.

**Quiz:** A page sends `Content-Security-Policy: script-src 'nonce-abc123' 'unsafe-inline'`. An attacker injects `<script>steal()</script>` with no nonce. What happens?
A. It runs only in report-only mode
B. The browser blocks it, because browsers ignore 'unsafe-inline' when the directive contains a nonce
C. The browser treats the whole policy as invalid and ignores it
D. It runs, because 'unsafe-inline' allows inline scripts

*Answer:* B. The browser blocks it, because browsers ignore 'unsafe-inline' when the directive contains a nonce. When a nonce or hash is present in the directive, supporting browsers ignore 'unsafe-inline'. The injected script lacks the nonce, so the browser blocks it. Old browsers that do not understand nonces fall back to 'unsafe-inline'. That fallback is why sites sometimes list both.

**Quiz:** Why must a CSP nonce be different on every response?
A. An attacker can learn a fixed nonce once and copy it into injected script tags, which defeats the policy
B. Nonces expire after 60 seconds
C. HTTP/2 requires unique header values
D. Browsers cache nonces and refuse repeats

*Answer:* A. An attacker can learn a fixed nonce once and copy it into injected script tags, which defeats the policy. The nonce works only because the attacker cannot predict it. Suppose the nonce is the same on every response. Then an attacker reads it from any page view and adds nonce="..." to the injected tag. The browser will then run that tag.

## Lesson 9: Frames and clickjacking: X-Frame-Options and frame-ancestors

An **iframe** (inline frame) is an element that shows a whole other page inside the current one. The framed page is a nested browsing context (a page view inside another page view). Maps, video players and payment forms are usually iframes. When the framed page is cross-origin, SOP stops the parent from reading or changing its DOM. The framed page also keeps its own origin, cookies and scripts.

The embedding page can also restrict a frame with the `sandbox` attribute. A sandboxed frame gets no scripts, forms or popups unless the parent allows them again. But the parent still controls *where* the frame sits and *how it looks*: its size, its position, and its opacity, including fully invisible.

**Clickjacking** uses exactly that control. The name blends *click* and *hijacking*. Security researchers Jeremiah Grossman and Robert Hansen coined it in 2008. PortSwigger defines it as an interface-based attack. The user clicks some content on a decoy website, and that click tricks them into clicking actionable content on a hidden website.

For example, the attacker's page shows "Claim your prize". Directly over the button, in an invisible iframe, sits your bank's "Confirm transfer" button. The click lands on the bank's page, in the user's logged-in session.

Anti-forgery tokens (secret values that a site puts in its own forms) do not help. The click happens on the real bank page, which includes its own valid token. So the defence has to come from the framed site, which must say who may frame it.

**Animation: How a hidden frame steals a click**
1. The user sees an ordinary page with a button and decides to click it.
2. The page also loads bank.example in an iframe. If the user is logged in and the session cookie is sent to framed loads, it shows their real account.
3. CSS makes the iframe fully transparent and places the bank's button exactly over the prize button. Shown side by side here for clarity.
4. The click goes to the topmost element: the bank's button. The bank receives a genuine request with a valid token from its own page.
5. With frame-ancestors 'none' on the bank's response, the browser refuses to render it in the frame. The overlay is empty and the click hits only the decoy.

Two response headers let a page refuse to be framed:

- **`X-Frame-Options`** (XFO, the older header). `DENY` means never in any frame. `SAMEORIGIN` means only when **every** ancestor frame has the page's own origin. The old `ALLOW-FROM` value is obsolete. Modern browsers that see it ignore the whole header, which leaves the page frameable.
- **CSP `frame-ancestors`** (the modern, more flexible replacement). `'none'` means never. `'self'` and a list of origins or schemes allow those parents. The browser checks each ancestor in a chain of nested frames.

Both rules work **only as HTTP headers**. In a `<meta>` tag, XFO has no effect, and browsers do not support `frame-ancestors` there. Also, `frame-ancestors` does **not** fall back to `default-src`. A policy of `default-src 'none'` alone still lets anyone frame the page.

```
# Vulnerable: no framing headers at all, so any site may frame the page.
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'

# Vulnerable: obsolete value; modern browsers ignore the whole header.
X-Frame-Options: ALLOW-FROM https://partner.example

# Fixed: nobody may frame it (XFO kept for very old browsers).
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
X-Frame-Options: DENY

# Fixed, when one partner must embed you:
Content-Security-Policy: frame-ancestors 'self' https://partner.example
```
*The first response looks strict but sets no framing rule. The reason: frame-ancestors has no default-src fallback.*

**Animation: The framed site's header decides**
1. The user opens the decoy page. Its HTML contains an iframe pointing at bank.example/transfer.
2. The browser requests the framed page. Under SameSite=Lax or Strict the session cookie is not sent on this cross-site iframe load, so the page would show logged out anyway.
3. The bank answers with frame-ancestors 'none'. The browser checks the parent's origin against it and renders nothing in the frame.

**Defender view.**

- *Prevent*: send `frame-ancestors 'none'` (or a tight list) on every HTML response, especially on pages that change state. Add `X-Frame-Options: DENY` for old browsers. Keep session cookies `SameSite=Lax` or `Strict`, so framed pages load logged out.
- *Detect*: CSP violation reports include framing refusals, which show who is trying to frame you. For a quick check, load your page inside an iframe on a test page that you own.
- *Respond*: add the header at the web server or CDN layer, so that no route misses it. Then review state-changing actions that were reachable in one click.

**Quiz:** A page sends only `Content-Security-Policy: default-src 'none'`. Can an attacker's site frame it?
A. Only if the attacker's site is same-site
B. No, 'none' blocks everything including framing
C. No, because browsers block framing by default
D. Yes, because frame-ancestors does not fall back to default-src

*Answer:* D. Yes, because frame-ancestors does not fall back to default-src. frame-ancestors is a navigation directive with no default-src fallback. Without frame-ancestors or X-Frame-Options, any site may embed the page. That is also the browser default.

**Quiz:** A developer adds `<meta http-equiv="X-Frame-Options" content="deny">` to the page HTML. Is the page now protected from clickjacking?
A. No, because DENY must be uppercase
B. No; browsers honour X-Frame-Options only as an HTTP response header
C. Yes, but only in Chrome
D. Yes, meta tags are equivalent to headers

*Answer:* B. No; browsers honour X-Frame-Options only as an HTTP response header. MDN states that setting X-Frame-Options in a meta element has no effect. The same goes for frame-ancestors: browsers do not support it in meta. The site must send both as real response headers.

## Lesson 10: postMessage: talking across origins on purpose, and safely

Sometimes two origins *want* to talk. A shop at `https://shop.example` embeds a payment form from `https://pay.example` in an iframe. The shop needs to know when payment finished. SOP forbids each page from touching the other's DOM.

`window.postMessage()` is the approved channel. One window sends a message to another window that it has a reference to. The reference can be an iframe's `contentWindow`, a popup from `window.open()`, or `window.opener` / `window.parent`.

- **Sending**: `otherWindow.postMessage(message, targetOrigin)`. The browser copies the message with the *structured clone* algorithm, so you can send objects without converting them to strings. `targetOrigin` names the origin that the receiving window must have. Otherwise the browser does not deliver the message.
- **Receiving**: listen for the `message` event. `event.data` is the message. `event.origin` is the sender's origin at the time it sent. `event.source` is the sender's window, for replies.

**Animation: Messages between a shop, its payment frame and an intruder**
1. The shop sends the order to its payment iframe, naming https://pay.example as targetOrigin. If the frame had been navigated elsewhere, the message would not be delivered.
2. The payment frame replies to the parent, again naming the exact target origin.
3. evil.example opened the shop in a popup, so it holds a window reference. Any window with a reference can post a message to it.
4. A listener that checks event.origin sees https://evil.example and ignores the message. A listener that does not check marks order 42 as paid.
5. Sending with targetOrigin '*' is the mirror bug: if the frame was navigated to an attacker's page, the secret is delivered to it.

```
// VULNERABLE receiver on shop.example
window.addEventListener("message", (event) => {
  if (event.data.paid) markOrderPaid(event.data.order);
  document.getElementById("status").innerHTML = event.data.note;
});

// VULNERABLE sender
frame.contentWindow.postMessage({ token: sessionToken }, "*");

// FIXED receiver: check who sent it, then check what was sent
window.addEventListener("message", (event) => {
  if (event.origin !== "https://pay.example") return;
  const msg = event.data;
  if (!msg || typeof msg !== "object" || typeof msg.order !== "number") return;
  if (msg.paid === true) confirmWithServer(msg.order); // server decides
  document.getElementById("status").textContent = String(msg.note);
});

// FIXED sender: deliver only if the frame still has this origin
frame.contentWindow.postMessage({ order: 42 }, "https://pay.example");
```
*The vulnerable receiver accepts messages from anyone and writes their text into the page as HTML. So a stray message turns into XSS.*

**Why the fix works.** The browser fills in `event.origin`, not the sender, so a page cannot fake it. A `!==` comparison against one exact origin rejects everyone else. A check on the shape of `event.data` protects you if an attacker ever compromises the trusted sender itself. `textContent` shows the text and never parses it as HTML, unlike `innerHTML`. And a message is only a claim, so the shop confirms the payment with its own server instead of trusting `paid: true`.

On the sending side, an exact `targetOrigin` helps if the frame or popup navigated to another origin without your knowledge. In that case, the browser drops the message instead of delivering it. MDN's advice for receivers is even simpler. If you do not expect messages from other sites, do not add a `message` listener at all.

**Animation: The fixed listener handling three messages**
1. A message from the real payment frame. The origin matches exactly.
2. The shape is valid, so the shop asks its own server whether order 42 is paid, rather than believing the message.
3. A message from the attacker's tab. The browser set event.origin, so it cannot be forged. The listener returns at line 2.
4. A look-alike origin. An indexOf or startsWith check would accept it; the exact comparison does not.

**Defender view.**

- *Prevent*: search your code and third-party widgets for `addEventListener("message"` and for `postMessage(` with `"*"`. Every listener needs an exact origin check and input validation. A listener should never pass message data to `innerHTML`, `eval()` or a URL used for navigation.
- *Detect*: these bugs live entirely in the browser, so server logs see little. Your signals are code review, static analysis rules for message listeners, and CSP violation reports (if a message triggers blocked script).
- *Respond*: fix the listener. Treat any data that the listener could have changed (orders, settings) as untrusted until the server checks it.

**Quiz:** A widget's listener checks `if (event.origin.indexOf("pay.example") !== -1)`. Which sender can get past it?
A. https://pay.example.attacker.net
B. Only same-origin pages
C. Only https://pay.example
D. No one, because event.origin cannot be faked

*Answer:* A. https://pay.example.attacker.net. The browser does set event.origin, but the check only asks whether the string contains pay.example anywhere. An attacker who controls pay.example.attacker.net passes the check. Compare the whole origin exactly.

**Quiz:** Why is `popup.postMessage(secret, "*")` risky even though you opened the popup yourself?
A. The popup may have navigated to another origin, and * delivers the message to whatever origin it has now
B. Because * encrypts the message with a weak key
C. It is not risky if your own code opened the popup
D. Because * sends the message to every open tab

*Answer:* A. The popup may have navigated to another origin, and * delivers the message to whatever origin it has now. MDN warns that a malicious site can change a window's location without your knowledge. With a specific targetOrigin, the browser drops the message if the window is no longer on that origin. With *, the browser delivers the secret to whoever is there now.

## Lesson 11: HTTPS, mixed content and HSTS: keeping the network out

Every rule so far assumed that the bytes from `https://bank.example` came from the bank. On plain HTTP, that assumption is false. Anyone on the network path (the café Wi-Fi, a compromised router) can read and rewrite the traffic. MDN calls this a **manipulator in the middle** (MitM) attack.

**HTTPS** is HTTP sent over **TLS** (Transport Layer Security, the successor of SSL, Secure Sockets Layer). TLS encrypts the traffic and checks the server's certificate. So a MitM can neither read the traffic nor silently change it.

Origins include the scheme for exactly this reason. `http://bank.example` and `https://bank.example` are different origins. On a hostile network, you must assume that an attacker controls the http one.

**Mixed content** is an HTTPS page that loads subresources over HTTP. An attacker can read or modify those resources in transit. A modified script controls the whole page. Browsers now handle mixed content in two classes:

- **Upgradable**: `<img>`, `<audio>`, `<video>` and `<source>` loaded through `src`, and CSS images such as `background-image`. The browser rewrites `http` to `https` and fetches the new URL. If the server has no HTTPS copy, the request fails. If the host is an IP address, the browser blocks the request instead.
- **Blockable**: everything else. This class includes `<script>`, stylesheets, `<iframe>`, `fetch()` and XMLHttpRequest, fonts, and images loaded through `srcset` or `<picture>`. The browser blocks these requests outright.

```
<!-- On https://shop.example.com -->
<img src="http://img.example.net/logo.png">     <!-- upgraded to https -->
<img src="http://93.184.215.14/logo.png">       <!-- blocked (IP host) -->
<script src="http://cdn.example.net/lib.js"></script>  <!-- blocked -->

# Header that upgrades every insecure subresource URL on the page,
# useful while old content still contains http:// links:
Content-Security-Policy: upgrade-insecure-requests
```
*The developer console warns for each upgraded or blocked request. upgrade-insecure-requests does not upgrade links to other origins. So it does not replace HSTS.*

The *page* itself must also arrive over HTTPS. Suppose a user follows an old `http://` link. The first request may go out over plain HTTP. The site then answers with a redirect to HTTPS. (Chrome and Safari now try HTTPS first. But they can still fall back to HTTP, and an attacker can make HTTPS fail.)

That first plain request is open to attack. The attacks that hstspreload.org lists include:

- a *protocol downgrade*, where an on-path attacker rewrites the redirect to keep the browser on plain HTTP;
- cookie injection into the redirect response.

**HSTS** (HTTP Strict Transport Security) closes that gap after the first visit. The site sends `Strict-Transport-Security: max-age=31536000; includeSubDomains` over HTTPS. The browser stores the host name. Then, for `max-age` seconds (here 365 days), the browser does three things:

- It rewrites any `http://` URL for that host to `https://` **before** it sends anything. It also changes port 80 to 443.
- It offers **no way to click through** certificate errors for that host.
- With `includeSubDomains`, it gives all subdomains the same treatment.

**Animation: HSTS in action: learn once, refuse plain HTTP later**
1. First visit, at home. The user follows an old http:// link to example.com. The browser has no HSTS entry for it, so this first request is plain HTTP.
2. The server redirects permanently to HTTPS. The redirect itself must not carry the HSTS header, because browsers ignore it over HTTP.
3. Over HTTPS the response carries the HSTS header. The browser records example.com and its subdomains as HTTPS-only for a year.
4. Weeks later, at an airport, the user joins a rogue access point and opens http://login.example.com. The browser upgrades it to https before any byte leaves.
5. The attacker answers with a fake certificate. Because the host is HSTS, the error page has no Continue button. The password is never typed into the fake site.

HSTS still trusts the first visit. The **HSTS preload list** removes that trust: it ships your domain name inside the browser. Google runs the list at hstspreload.org, and all major browsers use it. The requirements include a valid certificate and HTTPS on every subdomain. They also include a header with a `max-age` of at least 31536000, `includeSubDomains` and `preload`.

Be careful: hstspreload.org itself now recommends HSTS but does not recommend preloading. Many browsers already upgrade navigations to HTTPS. Also, removal from the list is slow and painful.

Other details from MDN: HSTS identifies a host by name only (an IP address cannot be an HSTS host). HSTS applies to all ports of the host. Each new header pushes the expiry forward. A `max-age=0` header sent over HTTPS turns HSTS off.

```
# hstspreload.org's suggested ramp-up (first three stages): increase max-age
# in stages, watching for broken subdomains, waiting a full max-age each time.
# The last line is the long-term value from its example header.
Strict-Transport-Security: max-age=300; includeSubDomains       # 5 minutes
Strict-Transport-Security: max-age=604800; includeSubDomains    # 1 week
Strict-Transport-Security: max-age=2592000; includeSubDomains   # 1 month
Strict-Transport-Security: max-age=63072000; includeSubDomains  # 2 years
```
*Increase max-age slowly. Once a browser stores a long max-age, a subdomain that cannot serve HTTPS becomes unreachable for those users.*

> **key:** Firesheep's full fix has three layers:
> 
> - **HTTPS on every page**: nothing worth stealing travels in clear text.
> - **`Secure` cookies**: the session never rides a plain request, even one that an attacker tricks the browser into making.
> - **HSTS**: the browser refuses plain HTTP and certificate click-through for the whole site.

**Defender view.**

*Prevent*:

- Serve everything over HTTPS.
- Redirect port 80 with a 301.
- Send HSTS on every HTTPS response. Include each subdomain, because a browser may visit a subdomain first.
- Fix mixed content. Do not rely on upgrades.

*Detect*: Browser console warnings and CSP reports list mixed content. External scanners show which hosts lack HSTS. Certificate errors that users on a network report are a MitM signal.

*Respond*: An expired or broken certificate on an HSTS host locks users out completely. So treat certificate renewal as a monitored job that sends alerts.

**Quiz:** A site sends `Strict-Transport-Security: max-age=31536000` in a response over plain HTTP. What does the browser do?
A. Upgrades this one response to HTTPS
B. Stores it but only for the current session
C. Ignores the header, because browsers accept HSTS only over HTTPS
D. Stores the host as HSTS for a year

*Answer:* C. Ignores the header, because browsers accept HSTS only over HTTPS. Browsers ignore HSTS sent over HTTP. Otherwise a MitM could inject a header for a site that does not support HTTPS, and lock users out. A MitM could also strip the header and replace it. The header counts only when it arrives over a secure connection.

**Quiz:** An HTTPS page contains `<img src="http://img.example.net/a.png">` and `<script src="http://cdn.example.net/b.js"></script>`. What do current browsers do?
A. Upgrade the image to HTTPS and block the script
B. Block both
C. Load both over HTTP and show a warning
D. Block the image and upgrade the script

*Answer:* A. Upgrade the image to HTTPS and block the script. Images loaded through src are upgradable content: the browser tries the https URL instead. Scripts are blockable content, because a modified script would control the page. So the browser does not make the insecure request at all.

## Lesson 12: Subresource Integrity and the trust you hand to third-party scripts

Lesson 1 ended with a warning. A `<script src>` from someone else's server runs with your origin's power. You trust whoever controls that server, today and in the future.

Many sites load libraries from a **CDN** (content delivery network). A CDN is a set of servers in many locations that serve copies of files from near the user. If an attacker compromises the CDN or the file, the attacker also controls every page that includes the file. This kind of attack is a **supply chain attack**.

**Subresource Integrity** (SRI) lets the page pin the exact file that it expects. You add an `integrity` attribute that holds a cryptographic hash of the file.

A cryptographic hash is a short fingerprint computed from the file's bytes with an algorithm such as SHA-384. (SHA is Secure Hash Algorithm, and 384 is the output size in bits.) Any change to the file gives a completely different value.

The browser hashes the bytes that actually arrived. It refuses to run the file unless the hashes match.

```
# Compute the SRI value for a file you have reviewed:
openssl dgst -sha384 -binary lib.js | openssl base64 -A
# For a lib.js containing exactly:  console.log("hi");  plus a newline
# tdnWtBkj5+038HkeFOzlN0GdBuwDpXaWFs1Dhs560d67HmXunuEg4R3e+iEGk0Ho

<script
  src="https://cdn.example.net/lib.js"
  integrity="sha384-tdnWtBkj5+038HkeFOzlN0GdBuwDpXaWFs1Dhs560d67HmXunuEg4R3e+iEGk0Ho"
  crossorigin="anonymous"></script>
```
*Allowed algorithms are sha256, sha384 and sha512. The command uses OpenSSL, an open-source cryptography toolkit. The value is the algorithm name, a dash, and the digest in base64 (a way to write binary bytes as text).*

MDN describes how the browser checks the file:

1. The browser fetches the file **with CORS**. So the tag needs `crossorigin="anonymous"`, and the CDN must send `Access-Control-Allow-Origin` (usually `*`). A plain script tag uses *no-cors* mode, where the page can use a response but not read it. Browsers refuse integrity checks in no-cors mode. Otherwise a page could probe other sites' private files: it could guess hashes and watch which loads succeed.
2. The attribute can list several hashes. The browser then uses only the hashes made with the **strongest** algorithm present (SHA-512 over SHA-384 over SHA-256). It accepts the file if any of those hashes match.
3. On a mismatch, the browser does not run the file and reports a network error.

**Animation: The SRI check, with the real hashes of two tiny files**
1. The CDN returns the reviewed file, console.log("hi"); with a newline. Its SHA-384 starts tdnWtBkj, matching the attribute, so it runs.
2. Someone changes one character on the CDN: console.log("hi!");. The digest becomes GiiObSaY..., nothing like the old one. The browser refuses to execute it.
3. The CDN stops sending Access-Control-Allow-Origin. A CORS-mode fetch fails before any hashing, so integrity checks also fail closed.

**Real case: polyfill.io (2024).** A *polyfill* is code that adds modern browser features to older browsers. (Remy Sharp, a web developer, named it after Polyfilla, a filler paste for cracks in walls.) Over 100,000 sites loaded a polyfill from `cdn.polyfill.io`.

Sansec, a security firm, investigated the case. According to Sansec, a company bought the domain and the project's GitHub account in February 2024. When Sansec reported in June 2024, people had caught the CDN injecting malware into pages on mobile devices. The malware redirected some visitors to a sports betting site through a fake Google Analytics domain. The code avoided admins and ran only on certain devices at certain hours, so it was hard to spot.

SRI was of little use here. Sansec notes that the CDN generated the polyfill file dynamically from the request's headers. So there was no single file whose hash a page could pin. There were two fixes:

- Remove the polyfill. The original author said that modern browsers no longer need it.
- Switch to trustworthy mirrors that Cloudflare and Fastly created. Cloudflare also rewrote references at its edge.

**Real case: British Airways (2018).** Attackers modified a JavaScript file that BA's own website served. The changed file also sent the card details that customers typed on the payment page to an attacker-run domain, `baways.com`. RiskIQ, a security firm, traced the attack to a tampered copy of the Modernizr library. RiskIQ attributed it to Magecart, a name for card-skimming crews active since 2015, as [The Register reported](https://www.theregister.com/security/2018/09/11/british-airways-hack-infosec-experts-finger-third-party-scripts-on-payment-pages/442752).

The UK Information Commissioner's Office later fined BA GBP 20 million for the breach. The breach affected more than 400,000 customers ([BBC](https://www.bbc.com/news/technology-54568784)).

Here the file was first-party, and the attackers had access to BA's systems. So they could have changed an `integrity` attribute too. SRI protects you from **someone else's** server. For your own server, you need change monitoring on what you serve.

> **warn:** SRI works only for files that never change between requests. It cannot pin a script that the server generates per request, or a library loaded as "latest". Pin exact versions and self-host what you can. Keep the list of third-party scripts on sensitive pages (login, payment) as short as possible.

**Defender view.**

*Prevent*:

- Use SRI on every third-party script and stylesheet.
- Self-host where practical.
- Use a strict CSP, so a new script source cannot appear silently.
- Send an `Integrity-Policy` header to block scripts that lack integrity metadata. Chrome, Firefox and Safari support it for scripts; stylesheet support is still experimental. An `Integrity-Policy-Report-Only` version allows a trial run.

*Detect*: Read CSP and integrity violation reports. Run monitoring that fetches your payment pages from outside. The monitoring alerts when the content of any script or any outbound data destination changes. Researchers rebuilt the BA timeline in this way, from scans over time.

*Respond*: Remove the script and rotate anything that it could read. Notify affected users and regulators as the law requires.

**Quiz:** A script tag has `integrity="sha256-AAA... sha384-BBB..."`. The file's SHA-256 matches AAA but its SHA-384 does not match BBB. What does the browser do?
A. Refuses it: the browser checks only the strongest algorithm listed (SHA-384), and it does not match
B. Runs it with a console warning
C. Asks the user
D. Runs it, because one hash matched

*Answer:* A. Refuses it: the browser checks only the strongest algorithm listed (SHA-384), and it does not match. MDN: the browser selects the hashes made with the strongest function present and ignores weaker ones. So the browser compares only sha384-BBB. That check fails, and the browser does not execute the script.

**Quiz:** Why does an SRI-protected cross-origin script need `crossorigin="anonymous"` and an `Access-Control-Allow-Origin` header?
A. To send the user's cookies to the CDN
B. To encrypt the file in transit
C. Browsers allow integrity checks only on CORS fetches; in no-cors mode, checks would let pages probe the content of other sites' private files
D. Because SHA-384 requires a CORS header

*Answer:* C. Browsers allow integrity checks only on CORS fetches; in no-cors mode, checks would let pages probe the content of other sites' private files. Suppose integrity worked in no-cors mode. An attacker's page could request a private resource with a guessed hash. Success or failure would tell the attacker whether the guess was right. The CORS requirement means that the server has already agreed that the page may read the content anyway.

## Lesson 13: Site isolation: separate processes as a second wall

The browser enforces SOP with checks inside its own code. That code has bugs. Chrome splits the browser into two kinds of process:

- The **browser process** is the trusted part. It handles the network, cookies, files and the window.
- **Renderer processes** parse HTML and run a page's JavaScript.

Renderers run in a **sandbox**: an operating-system jail that stops them from touching files and devices directly.

In the past, one renderer could hold pages from many sites, for example a news page and the ad iframe inside it. Suppose anything let one page read memory that belongs to another page in the same process. Then that page bypassed SOP's checks.

The Chromium project names three threats that do exactly that:

1. **A compromised renderer**: a memory bug in the renderer lets attacker script run arbitrary code inside that process. Chromium counted between 5 and 15 such potentially exploitable renderer bugs per release in releases M69 to M73. (These are Chrome milestones 69 to 73, from 2018 and 2019.)
2. **UXSS** (universal cross-site scripting): a browser bug, not a site bug. A UXSS bug lets a page bypass SOP and run script in other sites' pages.
3. **Side channels such as Spectre**: Spectre is a 2018 class of CPU flaw, named after its root cause, speculative execution. In *speculative execution*, the processor runs instructions ahead of time in case the program needs them. Speculative execution leaves traces that let code infer memory that it should not read. Script could read any memory in its own process, with no browser bug at all.

**Animation: From shared renderers to one process per site**
1. Before isolation: the news page and its cross-site ad iframe can share one renderer process. SOP checks inside that process keep them apart.
2. A malicious ad uses a Spectre-style side channel or a renderer bug. Everything in the same process, including the news page's data, is now readable. SOP checks are simply bypassed.
3. With Site Isolation, cross-site documents always get different processes, even an iframe inside a page (an out-of-process iframe). The ad lives alone in its own renderer.
4. The ad's renderer asks for bank.example JSON. Cross-site HTML, XML, JSON and PDF are not delivered into its process unless the server allows it via CORS (Opaque Response Blocking), so even a full process compromise cannot read them.
5. The browser process also checks what each renderer asks for, and on desktop it can terminate a renderer that requests another site's data.

Chrome turned on **Site Isolation** for all sites on desktop in Chrome 67 (2018), in response to Spectre. From Chrome 77, Site Isolation also defends against fully compromised renderers and UXSS on desktop. On Android, memory is tighter. There, Site Isolation covers sites that users log in to, on devices with at least 2 GB of RAM. Firefox's equivalent, Project Fission, shipped to desktop Firefox in version 95.

Note the unit: **site**, not origin. Chromium explains that it uses sites to stay compatible with pages that set `document.domain` to talk across subdomains. So `login.example.com` and `blog.example.com` may share a process. That shared process is one more reason why a weak subdomain is a risk to the whole site.

```
# Opt this page into "cross-origin isolation": COOP keeps
# cross-origin windows out of its window group, and COEP lets it
# embed only resources that explicitly allow it.
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp

// In the page: powerful, timing-sensitive features are only
// available when isolation is confirmed.
if (crossOriginIsolated) {
  const shared = new SharedArrayBuffer(16);
} else {
  // fall back to a plain ArrayBuffer
}
```
*COOP (Cross-Origin-Opener-Policy) and COEP (Cross-Origin-Embedder-Policy). Browsers make SharedArrayBuffer (memory shared between threads) available only when the response sets both headers.*

> **key:** Site isolation is **defence in depth** for the browser itself: a second layer of protection behind the first. Site isolation does not change what web pages may do. So it will not stop XSS, CSRF or a bad CORS policy. It limits the damage when the browser's own enforcement fails.

**Defender view.** For most teams, the job is small but real:

- Keep browsers updated. Browser vendors patch renderer bugs constantly, and enterprise policies should not disable site isolation.
- Serve sensitive data with correct `Content-Type` headers plus `X-Content-Type-Options: nosniff`, which tells the browser not to guess the type. Do not send permissive CORS headers for that data. Then the browser knows to keep the data out of other sites' processes.
- Use COOP on sensitive pages, so attacker-opened windows cannot share their browsing context.

Browser crash reporting shows renderer processes that the browser terminated for security violations. These terminations can be a sign of probing.

**Quiz:** Why does Chrome's Site Isolation put processes per site rather than per origin?
A. Origins are too hard to compute
B. Because cookies are scoped per site
C. To stay compatible with pages that use document.domain to communicate across subdomains of one site
D. Per-origin processes are impossible on Windows

*Answer:* C. To stay compatible with pages that use document.domain to communicate across subdomains of one site. Chromium's documentation says that it uses sites instead of origins to avoid breaking existing pages. Those pages change document.domain to talk across subdomains. The cost is that same-site subdomains may share a process.

**Quiz:** Which threat does Site Isolation address that the same-origin policy alone cannot?
A. A CSRF attack using a hidden form
B. A session cookie sent over HTTP
C. A malicious page reading another site's data from shared process memory through Spectre
D. A stored XSS bug in your own site

*Answer:* C. A malicious page reading another site's data from shared process memory through Spectre. Spectre lets script read memory in its own process without any software bug. So SOP checks never get a chance to refuse. With each site in its own process, the other site's memory is not there to read. XSS, CSRF and cookie leaks are web-level bugs that site isolation does not change.

## Lesson 14: The map: which bug class gets around which rule

You now have every piece of the model:

- Pages from different **origins** share one browser.
- The **same-origin policy** stops them from reading each other.
- **Cookies** carry identity, and their attributes limit where that identity travels.
- **CORS** is the server's deliberate exception for reads.
- **CSP**, **SRI** and **framing headers** let a site restrict what runs in or around its pages.
- **HTTPS** and **HSTS** keep the network out.
- **Site isolation** adds a second layer behind the browser's own enforcement.

Every web bug class in the courses that follow is a way around one of these rules. When you know *which* rule a bug defeats, you know which defence actually works against it.

**Animation: Which control defends against which bug class (2 main, 1 helps)**
1. Rows are attacks, columns are the rules from this course. Notice the SOP column is empty: every attack here works by going around it, not through it.
2. XSS runs inside your origin, so SOP does not apply. CSP is the browser-side backstop; HttpOnly only stops cookie theft. The real fix is output encoding (next courses).
3. CSRF abuses allowed cross-origin writes plus automatic cookies. SameSite is the main browser control; preflights protect JSON APIs. Anti-forgery tokens complete it.
4. Clickjacking abuses allowed embedding. frame-ancestors and X-Frame-Options stop it; SameSite makes framed pages load logged out.
5. CORS misconfiguration is the server switching SOP off for the wrong origins. The fix is in the CORS rules; SameSite keeps session cookies off cross-site fetches.
6. Session hijacking on the network (Firesheep) is beaten by HTTPS everywhere, HSTS and the Secure attribute.
7. Malicious third-party script (polyfill.io, Magecart) is trusted code by design. SRI pins static files; CSP limits sources and destinations; monitoring catches the rest.
8. postMessage bugs are pure code mistakes: no header fixes them. Only exact origin checks and validation do, with CSP softening any XSS that results.
9. When the browser itself fails (renderer bugs, UXSS, Spectre), site isolation is the layer that still holds.

Each class has a later course that teaches it in depth, with the vulnerable code next to the fix:

- **XSS** (reflected, stored, DOM-based), **CSRF** and **clickjacking**: the client-side attacks course. Its worked cases are the Samy worm (2005) and the British Airways Magecart skimmer (2018).
- **Injection** (SQL, command, template): the injection course. These are server bugs. But a stored injection often ends as XSS in someone's browser.
- **Broken access control**: the access control course. Remember the warning from the CORS lessons. Browser rules decide who may *read* a response in a browser. Only the server decides who may *have* the data.
- **Supply chain**: the supply chain security course. That course covers polyfill.io-style takeovers and dependency risk.

```
# A response-header baseline for an HTML page that shows user data.
# Each line maps to a lesson in this course.
Strict-Transport-Security: max-age=63072000; includeSubDomains        # L11
# CSP for L8 and L9 (one header line in a real response):
Content-Security-Policy: script-src 'nonce-R4nd0mV4lue' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; report-to csp-endpoint
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
X-Frame-Options: DENY                                                  # L9
Cross-Origin-Opener-Policy: same-origin                                # L13
Set-Cookie: __Host-sid=7f3a9c41e2b8; Secure; HttpOnly; SameSite=Lax; Path=/   # L4, L5
# No Access-Control-Allow-* headers unless a known origin must read it  # L6, L7
```
*A starting point, not a complete defence: none of these headers fixes an injection bug or a missing authorization check on the server.*

> **key:** Ask two questions about every web bug:
> 
> 1. **Whose origin is the attacker's code running in?**
> 2. **Which browser rule was supposed to stop that code?**
> 
> If the code runs inside your origin (XSS, malicious third-party script), the browser's cross-origin rules cannot help. You need CSP, SRI and clean output encoding. If the code runs in the attacker's origin, ask which allowance the attacker abused: writes, embedding, CORS or messages.

**Practise legally.** Only test systems that you own or have written permission to test. Testing anything else can be a crime. Examples of such laws are the US Computer Fraud and Abuse Act and the UK Computer Misuse Act. Here are good free, legal places to practise this course's material:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free labs on [CORS misconfigurations](https://portswigger.net/web-security/cors), [clickjacking](https://portswigger.net/web-security/clickjacking) and [CSP](https://portswigger.net/web-security/cross-site-scripting/content-security-policy).
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): a deliberately insecure web shop that you run locally. It comes from OWASP (the Open Worldwide Application Security Project, a nonprofit).
- Your own browser: open the developer tools on any site you use. Read its `Set-Cookie`, CSP, HSTS and CORS headers with this course's checklist.

**Quiz:** An attacker finds that a profile page renders bio text as raw HTML, and plants a script there. Which of these defences helps most in the browser?
A. Access-Control-Allow-Origin set to the site's own origin
B. X-Frame-Options: DENY
C. Same-origin policy
D. A strict, nonce-based Content Security Policy

*Answer:* D. A strict, nonce-based Content Security Policy. The planted script runs inside the site's own origin, so SOP and CORS have nothing to say. Framing headers are unrelated. A strict CSP refuses to run script that the server did not mark with this response's nonce. The root fix is still to encode the bio on output.

**Quiz:** A forum lets users post images. An attacker posts an image URL that points at `https://bank.example/transfer?to=attacker&amount=500`. The bank changes money on a GET. Which rule would have stopped the browser from attaching the user's bank cookie?
A. Same-origin policy
B. HSTS
C. SameSite=Lax or Strict on the bank's session cookie
D. Subresource Integrity

*Answer:* C. SameSite=Lax or Strict on the bank's session cookie. The image request is cross-origin embedding, which SOP allows. Here, that request triggers a state change on the server. Under Lax or Strict, the browser does not send the cookie on a cross-site image request. So the bank sees an anonymous request. The deeper bug is the state change on GET, which the CSRF material covers.

**Quiz:** Which pairing of bug class and the rule it gets around is correct?
A. Clickjacking gets around CSP script-src
B. postMessage bugs are fixed by HSTS
C. Firesheep got around Site Isolation
D. CORS misconfiguration is a server telling the browser to relax the same-origin policy for the wrong origin

*Answer:* D. CORS misconfiguration is a server telling the browser to relax the same-origin policy for the wrong origin. A CORS misconfiguration is the site itself switching off SOP's read protection for origins that it should not trust. Clickjacking abuses embedding, which framing headers fix. Firesheep abused unencrypted transport, which HTTPS, Secure and HSTS fix. postMessage bugs need code fixes.

## Sources

- [MDN: How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work)
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)
- [web.dev: Same-site and same-origin (Eiji Kitamura)](https://web.dev/articles/same-site-same-origin)
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [IETF draft-ietf-httpbis-rfc6265bis: Cookies, HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)
- [web.dev: SameSite cookies explained](https://web.dev/articles/samesite-cookies-explained)
- [MDN: Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [WHATWG Fetch Standard (CORS protocol)](https://fetch.spec.whatwg.org/)
- [PortSwigger Web Security Academy: CORS](https://portswigger.net/web-security/cors)
- [MDN: Content Security Policy guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [MDN: X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options)
- [MDN: CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
- [PortSwigger Web Security Academy: Clickjacking](https://portswigger.net/web-security/clickjacking)
- [MDN: Window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
- [MDN: Mixed content](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Mixed_content)
- [MDN: Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- [HSTS Preload List Submission (hstspreload.org)](https://hstspreload.org/)
- [MDN: Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)
- [The Chromium Projects: Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)
- [MozillaWiki: Project Fission](https://wiki.mozilla.org/Project_Fission)
- [Eric Butler: Firesheep (2010)](https://codebutler.com/2010/10/24/firesheep/)
- [EFF: The message of Firesheep (2010)](https://www.eff.org/deeplinks/2010/10/message-firesheep-baaaad-websites-implement)
- [Samy Kamkar: MySpace worm technical explanation](https://samy.pl/myspace/tech.html)
- [Sansec: Polyfill supply chain attack hits 100K+ sites](https://sansec.io/research/polyfill-supply-chain-attack)
