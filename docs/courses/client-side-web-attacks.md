# XSS, CSRF and client-side attacks

Reflected, stored and DOM XSS traced from source to sink, encoding by context, sanitisers, CSP and Trusted Types, CSRF and its defences, open redirects, skimmers and extensions.

Security · Foundation · 14 lessons · about 170 minutes · https://devdump.katkode.com/courses/client-side-web-attacks

Why it matters: Cross-site scripting and request forgery explained from the browser's point of view, with the defences that end them.

Prerequisites: [The browser security model](https://devdump.katkode.com/courses/web-security-model.md)

## What you will learn

- Explain why script injected into a page gets that origin's full power despite the same-origin policy
- Trace reflected, stored and DOM-based XSS from source to sink and fix each at the right place
- Choose the right encoding for HTML body, attribute, JavaScript and URL contexts, and spot framework escape hatches
- Use DOMPurify, a strict CSP and Trusted Types as layered defences, and say what each cannot stop
- Explain how browsers attach cookies to forged requests and defend with SameSite, tokens and Fetch Metadata
- Validate redirect targets and explain clickjacking, third-party script and browser extension risk
- Use the Samy, TweetDeck, British Airways, polyfill.io and Cyberhaven cases to reason about prevention and detection
- Pick the sensor that detects each client-side attack and run a response for confirmed XSS

## Lesson 1: XSS: when your page runs someone else's code

Picture a shop with a search box. You search for `gift` and the page says **Results for gift**. The server built that page by pasting your words into its HTML. Now someone searches for `<script>alert(1)</script>` instead. If the server pastes those characters in unchanged, the browser reads a script tag, not a product name, and runs it. A pop-up appears. That pop-up is harmless, but it proves that text typed by a stranger became code in the shop's page.

That bug is **cross-site scripting**, XSS. As the prerequisite course noted, a small group of Microsoft engineers settled on the name in 2000, and it is written XSS because CSS already meant Cascading Style Sheets. OWASP (the Open Worldwide Application Security Project, a non-profit that publishes free security guidance) calls the name a misnomer: early attacks stole data *across sites*, but today it covers any untrusted content that a page ends up running.

Recall the same-origin policy from the prerequisite: a script from one origin cannot read pages from another. XSS does not break that rule. It walks around it. The injected script is delivered **by the shop's own server, inside the shop's own page**, so the browser files it under `https://shop.example` like every other script there. MDN puts it this way: the attacker tricks the site into running malicious code within its own context, as though it were same-origin.

From inside, the script can do anything the page's real code can. PortSwigger's Web Security Academy (free training from the company behind the Burp Suite testing tool) lists the impact: perform any action the user can, view any data the user can, change any data the user can, and start interactions with other users that look like they came from the victim.

**Animation: Injected script runs inside the victim's origin**
1. The attacker cannot read shop.example from their own site: the same-origin policy blocks evil.example's script from reading the shop's responses.
2. So the attacker hands text to the shop instead: a search term, a comment or a profile field. To the server it is just a string.
3. The shop pastes the string into HTML without encoding it. The browser receives one page from shop.example and parses the attacker's text as a script tag.
4. The injected script runs as shop.example. It can read the DOM, including forms and anti-forgery tokens, and localStorage. These are same-origin reads, so nothing blocks them.
5. It can call fetch() on shop.example. The browser attaches the victim's cookies as it would for any request from the shop's own code, then sends what it learns wherever the attacker likes.

> **warn:** An `HttpOnly` session cookie does not make XSS harmless. It stops script from *reading* the cookie, so the attacker cannot take the session home. But the injected script does not need the cookie value: it sends requests from the victim's own browser, and the browser attaches the cookie for it.

Security people describe every XSS bug with two words. A **source** is where attacker-controlled data enters: a URL parameter, a form field, a stored comment, a message from another window. A **sink** is the place where that data is interpreted: an HTML template, `innerHTML`, `eval()`. OWASP's cheat sheet explains the metaphor: if you pollute a river, it flows downstream somewhere. The bug is any path from a source to a sink that interprets the data as code.

The classic names describe how the data travels:

- **Reflected**: the payload is in the request, and the server copies it straight into its response (lesson 2).
- **Stored**: the server saves the payload and serves it to later visitors (lesson 3).
- **DOM-based**: the page's own JavaScript moves the payload from a source to a sink in the browser (lesson 4).

OWASP adds a useful second axis: *server-side* versus *client-side* says where data was handled unsafely. A stored payload can still end in a client-side sink.

```
// Server-side sink: Express pastes a query parameter into HTML.
app.get("/results", (req, res) => {
  const q = req.query.search;
  res.send("<h1>You searched for " + q + "</h1>");   // VULNERABLE
});

// Client-side sink: the page's own script pastes a URL parameter into HTML.
const user = new URLSearchParams(location.search).get("user");
document.querySelector("#welcome").innerHTML =
  "Welcome back, " + user;                          // VULNERABLE

// Both fixes treat the value as text, never as markup:
res.send("<h1>You searched for " + escapeHtml(q) + "</h1>");
document.querySelector("#welcome").textContent = "Welcome back, " + user;
```
*Two sinks from MDN's XSS guide, and the fix for each (escapeHtml is defined in lesson 2).*

**Defender view, in one line per stage.** *Prevent*: encode or sanitise every value at the point it enters HTML, using your framework's defaults, then add a strict CSP as backup (lessons 5 to 8). *Detect*: CSP violation reports, suspicious markup in request logs, and stored content that contains tags (lesson 14). *Respond*: fix the sink, remove stored payloads, and end sessions that may have been used.

Everything in this course is for understanding and defending. Only test systems you own or have written permission to test.

**Quiz:** A shop's product page has an XSS bug. Why can the injected script read the logged-in user's order history from `https://shop.example/api/orders`?
A. The script runs in the shop.example origin, so requests to the shop's own API are same-origin
B. The same-origin policy is switched off while a script tag is being parsed
C. XSS payloads always steal the session cookie first, then replay it
D. Browsers let any script read JSON responses, because JSON is not HTML

*Answer:* A. The script runs in the shop.example origin, so requests to the shop's own API are same-origin. The injected script was delivered inside the shop's page, so the browser treats it as shop.example code. Reading the shop's own API is a same-origin request, and the browser attaches the victim's cookies. No cookie theft and no policy failure is needed.

**Quiz:** The session cookie is `HttpOnly; Secure; SameSite=Lax`. An attacker finds stored XSS on the site. What can their script still do?
A. Nothing useful, since it cannot see the session cookie
B. Only read public pages, because HttpOnly strips cookies from script-initiated requests
C. Act as the user from inside their browser, such as changing their email, because the browser still attaches the cookie to the script's same-origin requests
D. Read the cookie by calling document.cookie inside an iframe

*Answer:* C. Act as the user from inside their browser, such as changing their email, because the browser still attaches the cookie to the script's same-origin requests. HttpOnly hides the cookie value from document.cookie, but requests made by fetch() still carry it. SameSite does not matter either, because the request is same-site. The attacker cannot carry the session to their machine, but they can use it right there.

## Lesson 2: Reflected XSS: the server echoes the attack back

**Reflected XSS** happens, in PortSwigger's words, when an application receives data in an HTTP request and includes that data within the immediate response in an unsafe way. *Reflected* because the payload comes straight back in the response to the same request: it is never stored.

Tiny example. `https://shop.example/search?q=gift` returns `<h1>Results for gift</h1>`. If the attacker can get a victim to open `https://shop.example/search?q=<script>alert(1)</script>`, the victim's browser receives `<h1>Results for <script>alert(1)</script></h1>` from the real shop, and runs it.

```
// VULNERABLE: the query parameter goes into HTML untouched.
app.get("/search", (req, res) => {
  const q = req.query.q ?? "";
  res.send(`<h1>Results for ${q}</h1>`);
});

// GET /search?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E   (the URL-encoded marker)
// Response body, as actually returned by this handler:
// <h1>Results for <script>alert(1)</script></h1>
```
*Run with Express 5 on Node 22. The marker only shows where the input lands; the fix is two blocks below.*

**Animation: A reflected XSS, from link to stolen data**
1. The attacker cannot inject into the shop directly, so they send the victim a link to the real shop with the payload in a query parameter, by email, chat or a post.
2. The victim clicks. Their browser sends the request to the genuine shop, with their session cookie attached.
3. The server copies q into the page without encoding. The response is real shop.example HTML with the attacker's script tag inside it.
4. The script makes same-origin requests as the victim. The browser attaches the cookie, so the API answers.
5. Sending data out is a write, which the same-origin policy allows. Without a CSP limiting destinations, nothing stops it.
6. With the fix, the same request returns the payload as harmless text: the browser displays the characters and runs nothing.

**Predict:** The victim clicks the attacker's link while logged out of the shop. What happens?

*Answer:* The script still runs, because the server still reflects it. But there is no session to abuse, so it can only do what an anonymous visitor could, unless it waits for the user to log in on that page. PortSwigger points out that this is why reflected XSS is generally less severe than stored XSS: it needs an outside delivery channel and lucky timing, while a stored payload waits inside the application for users who are already logged in.

```
// HTML-encode the five characters that can change HTML structure.
const escapeHtml = s => String(s).replace(/[&<>"']/g, c => ({
  "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#x27;"
}[c]));

// FIXED: encode at the moment the value enters HTML.
app.get("/search", (req, res) => {
  const q = String(req.query.q ?? "");
  res.send(`<h1>Results for ${escapeHtml(q)}</h1>`);
});

// Same request, response body now:
// <h1>Results for &lt;script&gt;alert(1)&lt;/script&gt;</h1>
```
*The entity table is OWASP's rule for HTML contexts. In real code, prefer your template engine's automatic escaping (lesson 6).*

**Why the fix works.** The browser's HTML parser starts a tag only when it sees a literal `<`. The entity `&lt;` is a *character reference*: the parser turns it into a visible `<` character inside a text node, after the point where it decides what is a tag. So the user sees exactly what they typed, and the structure of the page cannot change. Encoding `&` too matters, otherwise text that already looks like an entity would be decoded.

Note where the fix goes: **at output**, right where data enters HTML. Filtering input is a weaker idea. A filter that deletes the word `script` breaks legitimate searches and still misses the many other ways to start code, as MySpace learned (lesson 3). Validating input is still good hygiene (a quantity must be a number), but OWASP is explicit that it does not replace output encoding.

**Self-XSS** is a cousin worth knowing. The code path is the same, but the payload can only arrive if the victims paste it into the page themselves, for example after being told "paste this into your browser to unlock a feature". PortSwigger rates it low impact because it needs that social engineering.

**Defender view.** *Prevent*: auto-escaping templates (most, not all, escape by default) and no string-built HTML. *Detect*: a reflected payload travels in the request, so it shows up in web server access logs and is visible to a **WAF** (web application firewall: a filter in front of the app that inspects requests). The OWASP Core Rule Set, a widely used open-source WAF rule set, has a family of XSS rules (IDs 941xxx) that flag script tags, event-handler attributes and `javascript:` URLs in parameters. *Respond*: fix the template, search logs for other requests that hit the same parameter with markup, and if the page was sensitive, end the affected sessions.

**Quiz:** A developer fixes reflected XSS by deleting `<script>` and `</script>` from the q parameter before storing it in a variable. What is the main problem?
A. Deleting tags is slower than encoding them
B. It is correct, but should be done in the browser instead of on the server
C. It breaks HTTPS, because the request no longer matches its signature
D. Markup can run script without a script tag, for example through an event-handler attribute, so a deny-list of tags leaves the sink open

*Answer:* D. Markup can run script without a script tag, for example through an event-handler attribute, so a deny-list of tags leaves the sink open. A deny-list removes the one form the developer thought of. HTML has many places where script can start, such as event-handler attributes and javascript: URLs. Encoding at output closes them all at once, because no attacker character can start markup.

**Quiz:** Which log is most likely to contain evidence of a reflected XSS attempt?
A. The database's slow query log
B. The web server's access log, since the payload is part of the requested URL
C. The browser's localStorage
D. No log: reflected payloads never reach the server

*Answer:* B. The web server's access log, since the payload is part of the requested URL. Reflected XSS needs the server to echo the payload, so the payload must be in the request, usually the query string. Access logs and WAF logs record it. That is not true of DOM XSS through the URL fragment, which never leaves the browser (lesson 4).

## Lesson 3: Stored XSS and the worms it made: Samy and TweetDeck

**Stored XSS** (also called *persistent* or *second-order* XSS) is PortSwigger's term for an application that receives data from an untrusted source and includes it in its *later* HTTP responses in an unsafe way. The classic case is a comment: someone posts it once, the site saves it in a database, and every visitor to the page receives it.

Two things make this worse than reflected XSS. The attacker no longer needs to deliver a link to each victim: the application delivers the payload itself. And the victims are, by definition, people using the site, so they are usually logged in.

```
const comments = [];   // stands in for a database table

// Storing raw text is fine. The bug is how it is rendered.
app.post("/comments", (req, res) => {
  comments.push({ name: req.body.name, text: req.body.text });
  res.redirect("/post/3");
});

// VULNERABLE: every visitor gets every comment as raw HTML.
app.get("/post/3", (req, res) => {
  res.send(comments.map(c => `<p><b>${c.name}</b>: ${c.text}</p>`).join(""));
});

// FIXED: encode each stored value as it enters HTML, on every page that shows it.
app.get("/post/3", (req, res) => {
  res.send(comments.map(c =>
    `<p><b>${escapeHtml(c.name)}</b>: ${escapeHtml(c.text)}</p>`).join(""));
});
```
*Store data as it was typed and encode on output, so the right encoding can be chosen for each place it appears (HTML, email, JSON).*

**Animation: One stored payload, many victims**
1. The attacker submits a comment containing markup. To the server it is just text, and it is saved as-is.
2. Visitor A loads the post. The server reads the comment and pastes it into the page without encoding, so A's browser runs it as shop.example.
3. Visitors B and C load the same page and get the same script. Nobody had to click a strange link; they just read comments while logged in.
4. Worm step: the script uses each visitor's session to post a copy of itself. Now the database holds many payloads and each new page view spreads it further.
5. With output encoding, the same stored text reaches visitors as visible characters. The database still holds the attacker's text, but it never runs.

**Real case: the Samy worm (MySpace, October 2005).** MySpace was then the largest social network, and profiles allowed some HTML so people could decorate them. Samy Kamkar, then 19, released a profile containing hidden script around midnight on 4 October 2005.

Kamkar's technical write-up shows that MySpace defended with string filters: it allowed only a few tags (`<a>`, `<img>`, `<div>` and a few others), and a **deny-list** stripped `<script>` and event handlers and deleted words such as `javascript` and `innerHTML` wherever they appeared. Kamkar found that browsers of the time ran script from places the filter did not expect (some ran JavaScript inside CSS values), and that the deleted words could be rebuilt: some browsers read `java` plus a newline plus `script` as `javascript`, and `innerHTML` was assembled from two strings joined at run time with `eval()`. Each removal rule had a workaround because the filter guessed at how browsers parse, instead of encoding.

The script then did what any page code can do. It read the viewer's page to find their ID, requested their profile to read their list of "heroes", and made requests as the viewer to add Kamkar as a friend. MySpace protected that action with a random hash on a confirmation page, a form of anti-forgery token, but the script simply requested the confirmation page first, read the hash out of it (a same-origin read) and sent it back. Finally it wrote "but most of all, samy is my hero" and a copy of itself into the viewer's own profile, so everyone who viewed *that* profile was infected too.

The prerequisite course showed the one wrinkle: profiles were served from `profile.myspace.com` but the actions lived on `www.myspace.com`, so the script first reloaded the page on `www` to be same-origin.

**Animation: Samy worm: friend requests waiting, from Kamkar's own log**
1. 4 October 2005. One hour after release, one request. Each infected profile infects its own viewers, so growth compounds.
2. By 8:35 am, 221 requests. By 9:30 am, 480, and by 10:30 am, 561. On a linear scale these bars are still invisible next to what follows.
3. By 1:30 pm, 6,373 requests, and people were being re-infected as soon as they removed Kamkar, by viewing any infected profile.
4. By 6:20 pm, 917,084, and minutes later 1,005,831: over a million users in under 20 hours. Then MySpace took the site down to remove the worm.

Kamkar wrote that every request came from a unique, logged-in user. MySpace went offline that evening. According to a retrospective by [Vice Motherboard](https://www.vice.com/en/article/the-myspace-worm-that-changed-the-internet-forever/), Kamkar later pleaded guilty and was sentenced to three years of probation with almost no computer access.

**Real case: the TweetDeck worm (11 June 2014).** TweetDeck was Twitter's dashboard app. A 19-year-old in Austria who gave only the name Florian told Threatpost that a tweet containing a Unicode heart character was not HTML-escaped by TweetDeck (the heart was swapped for an image, and that path skipped escaping). Florian confirmed it with a `<strong>` tag and tweeted it publicly. Within hours someone wrote a tweet whose script made TweetDeck retweet it automatically; the Guardian, quoted by [NPR](https://www.npr.org/sections/thetwo-way/2014/06/11/321019050/tweetdeck-vulnerability-opens-user-accounts-to-hackers), reported it spread 38,000 times in two minutes. TweetDeck shipped a fix, then went offline for a while when it did not hold.

> **key:** Both worms are stored XSS that spread because the payload could use the victim's session to store itself again. Both trace back to a gap in **output encoding**: a filter that guessed at browser parsing (MySpace) and one rendering path that skipped escaping (TweetDeck). Encoding has to happen on every path, as the very last step before data enters HTML.

**Defender view.** *Prevent*: encode on output everywhere a stored value is shown, including obscure screens: PortSwigger's example is a display name that also appears in an audit log only some users can see. Uploaded files are stored content too: an SVG or HTML file served inline from your origin runs its script, so serve uploads from a separate domain with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`. *Detect*: a stored payload produces the same CSP violation report from many different users on the same page, which is a strong signal (lesson 14); a scheduled search of user-generated content for tags or `javascript:` finds planted payloads. *Respond*: as MySpace and TweetDeck did, disable the feature or take it offline, fix the rendering, remove every stored copy (worms leave thousands), and invalidate sessions, since each infected visitor's account may have been used.

**Quiz:** MySpace required a random hash from a confirmation page before adding a friend. Why did that not stop the Samy worm?
A. The hash was the same for every user, so it could be hard-coded
B. The worm guessed the hash by brute force
C. MySpace forgot to check the hash on the server
D. The worm's script ran inside MySpace's origin, so it could request the confirmation page, read the hash and submit it

*Answer:* D. The worm's script ran inside MySpace's origin, so it could request the confirmation page, read the hash and submit it. Anti-forgery tokens stop requests from other sites, which cannot read the token. Script injected into the site's own origin can read any same-origin page, so it reads the token like the real page would. OWASP's CSRF cheat sheet states it directly: XSS can defeat all CSRF mitigations.

**Quiz:** A site stores comments exactly as typed and encodes them when rendering the blog page. A new admin dashboard shows the latest comments using a different template that does not encode. What is the risk?
A. Stored XSS that runs in administrators' browsers, with administrator privileges
B. None, because the comments were safe on the blog page
C. Only the attacker sees the payload, so it is self-XSS
D. The database will reject the comment the second time it is read

*Answer:* A. Stored XSS that runs in administrators' browsers, with administrator privileges. Safety is a property of each output path, not of the stored data. The dashboard is a new sink, and its viewers have the most powerful sessions in the system, which makes this one of the worst places for stored XSS.

## Lesson 4: DOM-based XSS: when the bug lives in your JavaScript

In reflected and stored XSS the server writes the dangerous HTML. In **DOM-based XSS** the server may send a perfectly safe page, and the page's own JavaScript creates the bug. PortSwigger's definition: it arises when JavaScript takes data from an attacker-controllable source, such as the URL, and passes it to a sink that supports dynamic code execution, such as `eval()` or `innerHTML`. *DOM* is the Document Object Model, the live tree of the page that scripts edit (prerequisite course). The class was named by Amit Klein, a security researcher, in a July 2005 paper, as [OWASP's DOM XSS page](https://owasp.org/www-community/attacks/DOM_Based_XSS) records.

Common **sources**: `location.search` (the `?query`), `location.hash` (the `#fragment`), `document.referrer`, `window.name`, and data received through `postMessage`. Common **sinks**: `innerHTML`, `outerHTML`, `insertAdjacentHTML()`, `document.write()`, `eval()`, string arguments to `setTimeout()` and `setInterval()`, and navigation such as `location = value` or `href` attributes, which run `javascript:` URLs.

**Animation: One URL parameter, two versions of the same function**
1. The victim opens a link to the real site: /welcome?user= followed by an img tag with an onerror attribute. The page script starts reading the URL.
2. innerHTML hands the string to the HTML parser. It builds an img element with src=x and an onerror attribute, inside the heading.
3. Loading src=x fails, so the browser fires the error event and runs the onerror code as page script. The source reached a sink: DOM XSS.
4. The fixed function reads the same parameter. Nothing has changed yet: the data is still attacker-controlled.
5. textContent creates one text node and never invokes the HTML parser. The heading shows the characters literally and no element is created.

A detail that surprises people: a `<script>` element inserted through `innerHTML` does **not** run. PortSwigger notes this for all modern browsers, and a quick test in jsdom (a JavaScript implementation of the DOM) agrees. That is why the example uses an image with an `onerror` handler: event-handler attributes on inserted elements do fire. So "we block script tags" is not a defence for DOM sinks either.

`document.write()` is different: it does run script elements it writes. And `eval()`, `new Function()` and string `setTimeout()` need no HTML at all, because they run their argument as JavaScript directly.

> **warn:** The URL fragment (everything after `#`) is never sent to the server, as MDN's URL guide notes. A DOM XSS that reads `location.hash` leaves no trace in access logs and is invisible to a WAF. It has to be found in the JavaScript itself, by code review, by tests, or by browser-side tools such as DOM Invader, a tool preinstalled as an extension in Burp Suite's built-in browser that tracks sources reaching sinks.

```
// Safe sinks treat values as text or as a single attribute value.
el.textContent = value;
el.setAttribute("title", value);        // fixed, harmless attribute name
input.value = value;
el.append(document.createTextNode(value));

// Never pass strings to these:
eval(value);  setTimeout(value, 0);  new Function(value);

// URLs from data need a scheme check before they reach a navigation sink.
const u = new URL(value, location.origin);
if (u.protocol === "https:" || u.protocol === "http:") link.href = u.href;
```
*OWASP's DOM XSS rule: populate the DOM using safe JavaScript functions or properties.*

Libraries add their own sinks. PortSwigger's examples come from jQuery, a long-popular library that simplifies DOM scripting: its `$()` selector, which builds HTML when passed a string that looks like markup, and `.attr("href", ...)` with a URL taken from `location`, which can receive a `javascript:` URL. The rule is the same: know which functions parse HTML, run code or navigate, and never feed them unvalidated data.

**Defender view.** *Prevent*: text sinks by default; an HTML sanitiser where HTML is genuinely needed (lesson 7); Trusted Types to make the browser refuse strings at sinks (lesson 8); for `postMessage`, check `event.origin` against an exact allowlist and treat `event.data` as untrusted. *Detect*: server logs are blind to fragments, so rely on CSP and Trusted Types violation reports, which the browser sends from where the bug runs. *Respond*: ship the fixed script, and because cached copies of old JavaScript linger, consider versioned file names so every client gets the fix.

**Quiz:** A single-page app reads `location.hash`, decodes it and assigns it to `innerHTML` to show a help topic. The team's WAF has never logged an attack on it. Why is that weak evidence?
A. WAFs only inspect POST bodies
B. innerHTML payloads are encrypted by the browser
C. The fragment after # is never sent to the server, so the WAF never sees that input at all
D. WAFs ignore requests from logged-in users

*Answer:* C. The fragment after # is never sent to the server, so the WAF never sees that input at all. Browsers keep the fragment on the client. The server and anything in front of it see only the path and query. DOM XSS through the hash is invisible to network defences and must be prevented in the code.

**Quiz:** Which line contains a DOM XSS sink if `name` comes from the URL?
A. `el.textContent = name`
B. `el.insertAdjacentHTML("beforeend", name)`
C. `el.setAttribute("title", name)`
D. `document.createTextNode(name)`

*Answer:* B. `el.insertAdjacentHTML("beforeend", name)`. insertAdjacentHTML parses its argument as HTML, exactly like innerHTML. The other three create or set text and never run the HTML parser on the value.

## Lesson 5: Context decides the encoding: body, attribute, JavaScript, URL

"Escape the output" sounds like one rule. It is really four or five, because, as OWASP puts it, browsers parse HTML, JavaScript, URLs and CSS differently, and using the wrong encoding can leave a hole or break the page. The **context** is where in the response the value lands, and it decides which characters are dangerous.

Start with the one you have seen. In the **HTML body** (between tags such as `<p>` and `</p>`), the dangerous characters are the ones that start or end markup. The animation encodes a short attacker string with the `escapeHtml` function from lesson 2, character by character.

**Animation: HTML-encoding a string, one character at a time**
1. Input as typed. A quote, a closing bracket and an opening bracket are exactly what an attacker needs to leave an attribute and start a new tag.
2. Quote becomes &quot; and the angle brackets become &gt; and &lt;. Inside an element or a quoted attribute, these can no longer end or start anything.
3. Letters pass through unchanged. The ampersand becomes &amp; so text that merely looks like an entity is shown literally rather than decoded.
4. The browser decodes each reference back to one visible character inside a text node. The user sees exactly what was typed; the page structure is unchanged.

**Attribute context.** OWASP's rule: always quote attribute values, encode the value with an attribute encoder, and keep attribute *names* fixed. OWASP explains why quoting matters: in an unquoted attribute such as `<div class={{ c }}>` whitespace ends the value, so input such as `x onmouseover=...` adds a new attribute without needing a single special character. Event-handler attributes (`onclick` and friends) are a trap: the HTML parser decodes entities *before* the JavaScript runs, so HTML-encoding alone does not protect the JavaScript inside them. Attach handlers with `addEventListener()` instead.

**JavaScript context.** Putting data inside an inline `<script>` is the hardest case. PortSwigger explains that the browser runs the HTML parser first, to find where each script block ends, and only then runs the JavaScript parser. So a `</script>` *inside a JavaScript string* still ends the block. OWASP lists script blocks among its "dangerous contexts" and asks for an encoder made for both layers, or better, no untrusted data there at all.

```
// JSON.stringify escapes quotes, not the HTML parser's idea of "end of script".
JSON.stringify({ name: "</script><b>" })
// {"name":"</script><b>"}        <- would end an inline <script> block

// If you must embed JSON in a script block, escape "<" as well:
JSON.stringify({ name: "</script><b>" }).replace(/</g, "\\u003c")
// {"name":"\u003c/script>\u003cb>"}   <- same value once parsed as JSON

// Simpler: pass data through an HTML attribute and read it as text.
// Server:  <div id="cfg" data-user="<%= escapeHtml(user) %>"></div>
// Client:  const user = document.querySelector("#cfg").dataset.user;
```
*Outputs captured from Node 22. The dataset value comes back already decoded, as plain text.*

**URL context.** Two different problems hide here.

1. A value placed *inside* a URL, such as a query parameter: percent-encode it with `encodeURIComponent()`, which turns `a b&c=<d>` into `a%20b%26c%3D%3Cd%3E`, then HTML-attribute-encode the whole URL if it sits in an attribute (OWASP's "common mistake" section).
2. A whole URL from a user, such as a profile website link: no encoding helps, because `javascript:alert(1)` contains no special characters. You must parse it and allow only the schemes you expect, normally `https:` and `http:`.

**CSS context.** OWASP's advice is not to put untrusted data into CSS at all; when styling must depend on data, set one property through `element.style.setProperty()` with a value chosen from an allowlist.

**Animation: One value, four contexts, four different defences**
1. The same user-supplied value can land in different parts of a page. The browser applies a different parser to each, so each needs its own treatment.
2. Between tags: HTML entity encoding of & < > " ' is enough. This is what most template engines do by default, but check: Go's text/template and plain Jinja2 do not, and EJS's <%- and Handlebars' triple braces emit raw HTML.
3. Inside a quoted attribute such as title: attribute encoding with the quotes always present. Never inside on* handler attributes.
4. Inside a script block: the HTML parser can end the block early. Avoid it; pass data in a data- attribute or fetch it as JSON.
5. As a whole URL in href or src: encoding cannot stop a javascript: scheme. Parse and allow https: and http: only.

```
// Allow only web links; everything else becomes a harmless "#".
function safeHref(input) {
  let u;
  try { u = new URL(input, "https://shop.example"); } catch { return "#"; }
  return u.protocol === "https:" || u.protocol === "http:" ? u.href : "#";
}

safeHref("https://ok.example/p")   // "https://ok.example/p"
safeHref("/profile")               // "https://shop.example/profile"
safeHref("javascript:alert(1)")    // "#"
safeHref(" JavaScript:alert(1)")   // "#"   (URL parsing normalises case and spaces)
safeHref("data:text/html,hi")      // "#"
```
*Results from Node 22. Parse with the same URL rules the browser uses, never with a string prefix test.*

**Predict:** A template auto-escapes HTML and renders `<a href="{{ website }}">`. A user sets their website to `javascript:alert(1)`. Does the link run script when clicked?

*Answer:* Yes. HTML escaping changes only `& < > " '`, and this value contains none of them, so it is output unchanged and the browser treats it as a `javascript:` URL. The context here is *URL*, not HTML text, and the defence is a scheme allowlist like `safeHref` above. Vue's security guide calls out this exact case, and OWASP's summary lists "untrusted URL in a src or href attribute" as needing URL validation in addition to attribute encoding.

**Quiz:** A server template writes `<script>const name = <%- JSON.stringify(user.name) %>;</script>`. A user sets their name to a string containing `</script>`. What happens?
A. The HTML parser ends the script block at the `</script>` inside the string, and whatever follows is parsed as HTML
B. Nothing, because JSON.stringify escapes every special character
C. The JavaScript engine throws a syntax error, so no harm is done
D. The browser decodes the string twice and shows it in the page

*Answer:* A. The HTML parser ends the script block at the `</script>` inside the string, and whatever follows is parsed as HTML. The HTML parser decides where a script block ends before JavaScript parsing starts, and it does not understand JavaScript strings. JSON.stringify leaves `<` and `/` alone. Escape `<` as a Unicode escape, or keep untrusted data out of inline scripts.

**Quiz:** Why does OWASP say to quote every attribute value even after encoding?
A. Unquoted values cannot be encoded
B. Quotes make the attribute faster to parse
C. An unquoted value ends at whitespace, so input with a space can add new attributes such as event handlers without any special character
D. Browsers reject unquoted attributes in HTTPS pages

*Answer:* C. An unquoted value ends at whitespace, so input with a space can add new attributes such as event handlers without any special character. With no quotes, a space ends the value and the rest of the input is read as new attributes. Encoders often leave spaces alone, so quoting is what keeps the value in one piece.

## Lesson 6: Framework auto-escaping and its escape hatches

Writing `escapeHtml` by hand everywhere is how bugs like TweetDeck's happen. Modern frameworks (libraries that build the page's HTML for you; Django is a Python one for servers) invert the default. OWASP notes that apps built with modern frameworks have fewer XSS bugs because templating and auto-escaping steer developers the right way, and it recommends escaping every value by default rather than deciding which data is untrusted.

- **React** encodes values embedded in JSX (HTML-like markup written inside JavaScript). MDN's example: `<div>Hello, {props.name}!</div>` with a name containing an `img` tag renders the tag as visible text.
- **Vue** escapes `{{ }}` content and `:attr` bindings. Its guide notes this is done with native browser APIs such as `textContent` and `setAttribute`, so a hole would have to be a browser bug.
- **Angular** treats all values as untrusted by default, and when you bind to `[innerHTML]` it *sanitises* the value rather than inserting it raw.
- **Django** templates convert `< > ' " &` to entities automatically.

**Animation: The default path versus the escape hatch**
1. A comment string arrives in a React component. On the default path, JSX puts it in a text node: the HTML parser never sees it.
2. The escape hatch: dangerouslySetInnerHTML assigns the string to the element's innerHTML, which runs the HTML parser on it.
3. Any markup in the string becomes real elements, including event-handler attributes. Auto-escaping did not fail; the code opted out of it.
4. Opting out safely: run the string through a sanitiser first. Only an allowlisted subset of HTML reaches innerHTML.

Every framework also has an **escape hatch**, a way to insert raw HTML when you really need it, and that is where framework XSS lives. OWASP's list includes React's `dangerouslySetInnerHTML`, Angular's `bypassSecurityTrust...` functions and Lit's `unsafeHTML` (Lit is a small library for building web components); add Vue's `v-html`, Svelte's `{@html}`, and Django's `|safe` filter and `mark_safe()`. The names are deliberately alarming. React's documentation says that unless the markup comes from a completely trusted source, it is trivial to introduce an XSS vulnerability this way.

The other gap is **URLs**. Auto-escaping a value does not validate it, so `<a :href="userUrl">` or `<a href={user.site}>` can still carry `javascript:`. Vue's guide calls this out; OWASP notes that React 19 blocks `javascript:` URLs in `src` and `href` but that this does not replace your own URL validation. Vue also warns that user-controlled `:style` can be used to lay a transparent link over your login button, a clickjacking-style trick inside your own page.

```
import DOMPurify from "dompurify";

// VULNERABLE: raw user HTML, and an unchecked URL.
function Bio({ user }) {
  return (
    <>
      <div dangerouslySetInnerHTML={{ __html: user.bioHtml }} />
      <a href={user.website}>Website</a>
    </>
  );
}

// FIXED: sanitise HTML on the way in, and allow web URLs only.
function BioFixed({ user }) {
  const clean = DOMPurify.sanitize(user.bioHtml);
  return (
    <>
      <div dangerouslySetInnerHTML={{ __html: clean }} />
      <a href={safeHref(user.website)}>Website</a>
    </>
  );
}
```
*safeHref is the scheme allowlist from lesson 5. If you only need text, use {user.bio} and skip HTML entirely.*

> **warn:** "It comes from our own API" is not the same as "trusted". The value was typed by some user before your API stored it. React's own Markdown example is safe only because the rendered HTML is shown back to the same user who wrote it, and because the team trusts the Markdown parser to have no bugs.

**Defender view.** *Prevent*: make the escape hatches rare and reviewable. A simple search for `dangerouslySetInnerHTML`, `v-html`, `bypassSecurityTrust`, `|safe`, `innerHTML` and `insertAdjacentHTML` finds nearly all of them, and many teams make such a search (or a lint rule) a required review step. Every hit should either feed a sanitiser or carry a comment explaining why the data is safe. *Detect*: these sinks are client-side, so CSP and Trusted Types reports are the signal; since React 19.3, React passes a `TrustedHTML` object through `dangerouslySetInnerHTML` unchanged, so Trusted Types enforcement covers it (lesson 8); older versions turn it into a string first. *Respond*: patch the component, then check whether stored content already contains payloads.

**Quiz:** A Vue app renders a bio with `<p>{{ user.bio }}</p>` and a link with `<a :href="user.site">`. Which is the XSS risk?
A. The paragraph, because {{ }} inserts raw HTML
B. Neither, because Vue escapes both
C. Both, because Vue does no escaping in production builds
D. The link, because escaping does not stop a javascript: URL

*Answer:* D. The link, because escaping does not stop a javascript: URL. {{ }} uses textContent, so the bio is text. The :href binding is attribute-escaped, which stops breaking out of the attribute, but a value of javascript:... needs no special characters. Validate the scheme.

**Quiz:** An Angular developer calls `bypassSecurityTrustHtml(comment)` because the sanitiser was removing a `style` attribute users wanted. What changed?
A. Nothing, because Angular still sanitises behind the scenes
B. Angular now inserts the comment without sanitising it, so any markup in it, including event handlers, reaches the DOM
C. Only styles are now allowed through
D. The comment is now encoded twice

*Answer:* B. Angular now inserts the comment without sanitising it, so any markup in it, including event handlers, reaches the DOM. The bypass functions tell Angular a value is already safe, and Angular's docs say it then does not sanitise it. The fix for a missing feature is to configure a sanitiser to allow exactly what is needed, not to turn sanitisation off.

## Lesson 7: When users need HTML: sanitising with DOMPurify

Encoding turns everything into text. That is wrong for a rich-text editor, a comment box that allows bold and links, or Markdown rendered to HTML: encoding would show the user `<b>` instead of **bold**. OWASP's answer for these cases is **HTML sanitisation**: strip the dangerous parts of the HTML and keep the safe parts. MDN defines it as removing unsafe features from a string of HTML, such as script tags or inline event handlers.

The widely recommended tool is **DOMPurify**, an open-source sanitiser for HTML, SVG and MathML started in February 2014 and published by Cure53, a Berlin security testing firm, under its `cure53` organisation on GitHub. OWASP and MDN both recommend it. Usage is one call: `DOMPurify.sanitize(dirty)` returns a clean string (on a server it needs a DOM such as jsdom; Python projects usually use nh3, since bleach was deprecated in 2023).

**Animation: How an allowlist sanitiser cleans one comment**
1. The input string is parsed into a tree using the browser's own HTML parser, in an inert document where nothing loads or runs.
2. The sanitiser walks every element. div and img are on the allowlist of safe elements, so they stay.
3. script is not on the allowlist. The element and its contents are removed from the tree.
4. Attributes are checked too. src is allowed (and its URL checked); onerror is an event handler and is dropped.
5. What is left is serialised back to a string: <div><img src="x"></div>. That exact output came from DOMPurify 3.4.17 on this input.

```
import DOMPurify from "dompurify";

DOMPurify.sanitize(`<div><img src="x" onerror="alert('hello!')"><script>alert("hello!")</script></div>`);
// <div><img src="x"></div>

DOMPurify.sanitize(`<p>Hi <b>there</b> <a href="javascript:alert(1)">x</a> <a href="https://ok.example">y</a></p>`);
// <p>Hi <b>there</b> <a>x</a> <a href="https://ok.example">y</a></p>

DOMPurify.sanitize(`<p style="color:red" onclick="steal()">text</p>`);
// <p style="color:red">text</p>

// Then, and only then, insert it:
commentEl.innerHTML = DOMPurify.sanitize(userHtml);
```
*Outputs from DOMPurify 3.4.17 in Node 22 with jsdom. The javascript: link keeps its text but loses its href.*

**Why an allowlist, and why the browser's parser.** A sanitiser that searches the string with regular expressions has to predict how a browser will parse it, and Samy's worm showed how that goes: every deleted word had a parsing quirk that brought it back. DOMPurify lets the browser parse first, then inspects the real tree, keeping only known-safe elements and attributes. Its project keeps a public catalogue of the attack classes it defends against, such as *mutation XSS* (mXSS: markup that changes meaning when the sanitised result is parsed a second time) and *DOM clobbering* (allowed `id` and `name` attributes that overwrite variables the page's scripts read).

OWASP adds three pitfalls:

1. If you sanitise and then modify the result, you can void the protection.
2. If you pass sanitised HTML to a library that rewrites it, check that the library does not mutate it into something unsafe.
3. Keep the sanitiser patched: browsers change and bypasses are found.

> **warn:** Sanitise as the **last step before insertion**, in the context where it will be used. Sanitising on the server and then running the result through an emoji or link replacer in the browser re-opens the TweetDeck kind of bug: new HTML created after the check, never checked.

Browsers are now building this in. The **HTML Sanitizer API** adds `Element.setHTML()`, which MDN describes as an XSS-safe way to parse, sanitise and insert HTML: it always removes `script`, `frame`, `iframe`, `embed`, `object`, SVG `use` and event-handler attributes, even if a configuration allows them. DOMPurify's README says the project inspired the API. Check current browser support before relying on it, and keep a library fallback.

**Defender view.** *Prevent*: one shared, configured sanitiser for the whole app, with the narrowest allowlist that meets the feature (a comment box rarely needs `style` or `iframe`). *Detect*: when stored HTML differs a lot from its sanitised form, someone tried something; logging the size of what was removed is a cheap signal. *Respond*: after a sanitiser bypass is announced, upgrade, then re-sanitise or re-render stored content, because content saved under the old version may already carry the payload.

**Quiz:** A forum sanitises posts with DOMPurify, then replaces `:smile:` with `<img src="/e/smile.png" alt="` + the user's text after the colon + `">`. What is wrong?
A. Nothing, because the post was already sanitised
B. DOMPurify does not allow img elements
C. Emoji images are blocked by every CSP
D. The replacement builds new HTML from user text after sanitising, so that text is never checked

*Answer:* D. The replacement builds new HTML from user text after sanitising, so that text is never checked. OWASP warns that modifying sanitised content can void the protection. Here user-controlled text is pasted into an attribute after the sanitiser ran. Run the replacement first and sanitise the final HTML, or build the emoji element with DOM APIs.

**Quiz:** Why does DOMPurify parse the HTML with the browser's own parser instead of matching patterns in the string?
A. So that it inspects the same tree the browser will actually build, rather than guessing how the browser will read the string
B. Parsing is faster than regular expressions
C. Because regular expressions are not available in JavaScript
D. To convert the HTML to plain text

*Answer:* A. So that it inspects the same tree the browser will actually build, rather than guessing how the browser will read the string. Pattern filters fail when the browser parses the string differently from the filter's assumptions, as MySpace's did. Checking the real parsed tree removes that guesswork, which is why allowlist sanitisers built on the DOM are the recommended approach.

## Lesson 8: Second lines of defence: strict CSP and Trusted Types

Encoding and sanitising aim to keep attacker code out of the page. The prerequisite course taught the backup: a **strict Content Security Policy** based on a per-response nonce (or hashes) plus `'strict-dynamic'`, `object-src 'none'` and `base-uri 'none'`. The browser then runs only scripts the server vouched for in that response: the nonce is a random value, fresh on every response, that the server puts in both the policy header and each script tag it trusts, so an injected tag cannot know it (a nonce that is reused, or cached with the page, stops nothing). Here is what such a policy does to each kind of XSS from this course:

- **Reflected or stored `<script>` tag**: blocked, because it carries no valid nonce.
- **Injected event handler**, such as an `img` with `onerror` arriving through `innerHTML`: blocked, because strict policies refuse inline handlers.
- **`javascript:` URLs**: blocked.
- **DOM XSS into `eval()` or string `setTimeout()`**: blocked, unless the policy adds `'unsafe-eval'`.

And what it does not stop:

- **HTML injection that runs no script**: a fake login form, or injected markup that leaks page text (PortSwigger calls this *dangling markup injection*). CSP is about loading and running resources, not about what HTML says.
- **Your own trusted script passing attacker data to a script-loading sink.** `'strict-dynamic'` deliberately extends trust to scripts that a trusted script creates. If your code does `s.src = new URLSearchParams(location.search).get("plugin")`, the browser loads the attacker's URL as a trusted child.
- **A permissive policy.** With `'unsafe-inline'` and no nonce, most XSS runs.

So CSP narrows the attack surface a lot, but the DOM sinks of lesson 4 need their own guard. That guard is **Trusted Types**.

**Trusted Types** is a browser API, described on web.dev by Krzysztof Kotowicz, a Google engineer who edits the Trusted Types specification, that makes dangerous sinks refuse plain strings. MDN groups the sinks into three kinds, each with its own *trusted type*, an object that can only be made by code you approved:

- **HTML sinks** (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, iframe `srcdoc`, `DOMParser`) need a `TrustedHTML`.
- **JavaScript sinks** (`eval`, `new Function`, string `setTimeout`, script `text`) need a `TrustedScript`.
- **Script URL sinks** (`script.src`, `Worker()`, `importScripts`) need a `TrustedScriptURL`.

You create those objects through a **policy**: a named object with functions such as `createHTML(input)` that you write, typically wrapping DOMPurify. The CSP directive `require-trusted-types-for 'script'` turns enforcement on: after that, assigning a string to any of these sinks throws a `TypeError`. The API does not sanitise anything itself; it guarantees that your policy ran.

**Animation: Trusted Types: strings are refused at the sink**
1. Without enforcement, a string from the URL flows straight into innerHTML, and the HTML parser builds whatever it contains.
2. With require-trusted-types-for 'script', the same assignment throws a TypeError. Nothing is parsed, and the browser sends a violation report.
3. The approved path: code passes the string through a named policy whose createHTML runs DOMPurify. The result is a TrustedHTML object.
4. The sink accepts the TrustedHTML. Only sanitised markup reaches the DOM, and every such path goes through a policy you can review.
5. The trusted-types directive lists allowed policy names. A third-party script trying to create its own permissive policy gets an exception.

```
# Response headers: strict CSP plus Trusted Types, reporting to one endpoint.
Content-Security-Policy: script-src 'nonce-{RANDOM}' 'strict-dynamic';
  object-src 'none'; base-uri 'none';
  require-trusted-types-for 'script'; trusted-types app dompurify;
  report-to csp
Reporting-Endpoints: csp="https://shop.example/csp-reports"
```
*web.dev's strict CSP structure with the two Trusted Types directives added. Headers are one line in practice.*

```
// One reviewed policy for the whole app.
const appPolicy = trustedTypes.createPolicy("app", {
  createHTML: input => DOMPurify.sanitize(input),
  createScriptURL: input => {
    const u = new URL(input, location.origin);
    if (u.origin === location.origin && u.pathname.startsWith("/js/")) return u.href;
    throw new TypeError("script URL not allowed: " + input);
  },
});

el.innerHTML = location.hash.slice(1);                  // TypeError under enforcement
el.innerHTML = appPolicy.createHTML(location.hash.slice(1));  // sanitised, accepted
s.src = appPolicy.createScriptURL("/js/chart.js");      // allowed
```
*Based on MDN's Trusted Types examples. Run it in a browser that supports the API, with the header above.*

**Rolling it out.** web.dev's guide starts with `Content-Security-Policy-Report-Only: require-trusted-types-for 'script'; report-to csp` so the browser reports every string-to-sink assignment without breaking anything. You then refactor each one to use text sinks or a policy. MDN also describes a **default policy**: a policy literally named `default` is called automatically for any string reaching a sink, which helps during migration, but MDN recommends it only as a transition step. MDN lists Trusted Types as Baseline "newly available" since February 2026, meaning current versions of all major browsers support it.

**Defender view.** *Prevent*: strict CSP everywhere, Trusted Types on apps with heavy client-side rendering. *Detect*: both produce JSON violation reports; Trusted Types violations arrive with `effectiveDirective` set to `require-trusted-types-for`, which is what web.dev's `ReportingObserver` example filters on. *Respond*: a sudden cluster of reports from one page is an attack in progress or a regression, and either way it points to the exact line.

> **key:** Trusted Types changes the review question from "is any of our thousands of DOM writes unsafe?" to "are our two or three policies correct?". The browser enforces that nothing else reaches a sink.

**Quiz:** A page has a strict nonce CSP with 'strict-dynamic'. Its trusted app.js reads a `?widget=` URL parameter and does `s = document.createElement("script"); s.src = widget; document.body.append(s)`. Is the attacker's script blocked?
A. Yes, because it has no nonce
B. Yes, because 'strict-dynamic' blocks all dynamically created scripts
C. No, because 'strict-dynamic' trusts scripts created by an already-trusted script, so this needs Trusted Types or a code fix
D. No, because CSP never applies to script elements

*Answer:* C. No, because 'strict-dynamic' trusts scripts created by an already-trusted script, so this needs Trusted Types or a code fix. 'strict-dynamic' exists so trusted loaders can add scripts without listing every host. The cost is that a trusted script with a DOM XSS bug can load anything. A TrustedScriptURL policy, or simply not taking script URLs from user input, closes it.

**Quiz:** A team enables `require-trusted-types-for 'script'` and creates a policy whose createHTML returns its input unchanged. What protection do they have?
A. Full protection, since every sink now requires a TrustedHTML
B. Little: strings still reach innerHTML, just through a named function. Trusted Types guarantees the policy ran, not that it is safe
C. The browser sanitises TrustedHTML values automatically
D. None, because the policy will be rejected by the browser

*Answer:* B. Little: strings still reach innerHTML, just through a named function. Trusted Types guarantees the policy ran, not that it is safe. MDN is explicit that the API supplies no sanitiser. A pass-through policy adds visibility (one place to review) but no safety. The policy has to sanitise, typically with DOMPurify.

## Lesson 9: CSRF: making the victim's browser send the request

XSS puts attacker code *inside* your origin. **Cross-site request forgery** (CSRF) never gets inside at all. MDN's definition: an attacker tricks the user's browser into making an HTTP request to the target site from a malicious site; the request includes the user's credentials, and the server carries out a harmful action, thinking the user intended it. The name says it: a *request* that is *forged* (made without the user's intent), sent *cross-site* from the attacker's page. OWASP lists other names you will meet: XSRF, "Sea Surf", session riding, cross-site reference forgery, hostile linking, and Microsoft's term, one-click attack.

Tiny example: you are logged in to your bank. In another tab you open a page about kittens. That page contains a hidden form that posts `recipient=attacker&amount=1000` to your bank, and a line of script that submits it as soon as the page loads.

Why does this work? Recall two facts from the prerequisite course. The same-origin policy blocks *reading* cross-origin responses but generally allows *sending* requests, such as form posts. And the browser attaches cookies by destination: a request to `bank.example` carries `bank.example`'s cookies, whoever started it, unless `SameSite` says otherwise.

MDN lists the conditions for CSRF. The site:

1. uses HTTP requests to change state on the server (a **state-changing request**),
2. relies only on cookies to tell which user sent it, and
3. uses only request parameters an attacker can predict.

The attacker never sees the response, and does not need to: the money has already moved.

```
// VULNERABLE: the cookie is the only proof that the user meant this.
app.post("/account/email", (req, res) => {
  const s = sessions.get(req.cookies.sid);
  if (!s) return res.sendStatus(401);
  s.email = req.body.email;          // attacker-chosen address
  res.send("updated");
});
```
*A forged cross-site POST to this handler succeeded in a local test (HTTP 200). Changing the email lets the attacker reset the password next.*

```
<!-- On the attacker's page (MDN's textbook illustration) -->
<form action="https://app.example/account/email" method="POST">
  <input type="hidden" name="email" value="attacker@mail.example">
</form>
<script>document.forms[0].submit();</script>
```
*The form submits on page load. A hidden iframe can host it so the victim sees nothing change.*

**Animation: A forged request, then the same request against a defended site**
1. The victim logged in to app.example earlier, so their browser holds app.example's session cookie.
2. Later the victim opens an attacker's page. It returns the hidden form and the auto-submit script.
3. The form posts to app.example. The browser attaches app.example's cookie because that is where the request goes. The attacker's page never sees it.
4. The vulnerable handler sees a valid session and changes the email. The attacker cannot read this response, and does not need to.
5. Defended site: the session cookie is SameSite=Lax, so a cross-site POST goes out without it. Separately, the handler demands a token the attacker could not read.

```
// FIXED (details in the next lesson): refuse cross-site requests, and require
// a per-session secret that a cross-site page cannot read.
app.post("/account/email", sameOriginOnly, (req, res) => {
  const s = sessions.get(req.cookies["__Host-sid"]);
  if (!s) return res.sendStatus(401);
  const sent = Buffer.from(String(req.body.csrf ?? ""));
  const want = Buffer.from(s.csrf);
  if (sent.length !== want.length || !crypto.timingSafeEqual(sent, want))
    return res.status(403).send("bad token");
  s.email = req.body.email;
  res.send("updated");
});
// Set-Cookie: __Host-sid=...; Path=/; Secure; HttpOnly; SameSite=Lax
```
*In the local test the forged request got 403 (cross-site blocked), a same-origin request without the token got 403, and one with the token got 200.*

**Variants worth knowing.**

- **GET actions.** If a state change happens on GET, the attacker needs no form: MDN's example is an `<img>` whose `src` is the transfer URL. Loading the page fires the request.
- **"JSON" APIs that accept simple content types.** A cross-site form can only send `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`. OWASP warns that an API which also accepts `text/plain` and parses the body as JSON is open to CSRF.
- **Login CSRF.** OWASP describes forging a *login* request so the victim is signed in to the attacker's account; anything they then enter, such as card details, lands in the attacker's account. Login forms need protection too.
- **WebSocket handshakes.** The handshake is an ordinary GET that carries cookies, so if the server accepts it on cookies alone without checking `Origin` or a token, a cross-site page can open a socket as the victim and, unlike a form, read the replies. PortSwigger calls this cross-site WebSocket hijacking.

**Defender view.** *Prevent*: the next lesson. *Detect*: CSRF arrives as an ordinary authenticated request, so look at the headers the browser adds, which a page cannot forge: an `Origin` naming a site you do not own, `Sec-Fetch-Site: cross-site` on a state-changing endpoint, and a burst of the same action (email or password change) across many users soon after a link circulated. Log token failures as security events, as OWASP recommends. *Respond*: reverse the forged changes (for example, restore account emails and force password resets), and add the missing defence.

**Quiz:** A victim visits an attacker's page that auto-submits a form to `https://bank.example/transfer`. The same-origin policy is working normally. Why does the transfer happen?
A. The policy blocks reading cross-origin responses, not sending requests, and the browser attaches the bank's cookies to a request addressed to the bank
B. The same-origin policy does not apply to HTTPS sites
C. The attacker's page stole the cookie first
D. Forms are a type of CORS request that the bank approved

*Answer:* A. The policy blocks reading cross-origin responses, not sending requests, and the browser attaches the bank's cookies to a request addressed to the bank. Cross-origin form submission is a write, which the web has allowed since the beginning. Cookies follow the destination. The forged request looks exactly like a real one unless the server checks something the attacker cannot supply.

**Quiz:** Which endpoint is NOT a CSRF risk, even with cookie-only authentication?
A. POST /settings/email
B. GET /logout that ends the session
C. GET /api/search?q= that only reads and returns public results
D. POST /api/orders accepting text/plain bodies parsed as JSON

*Answer:* C. GET /api/search?q= that only reads and returns public results. CSRF lets an attacker cause an action; they cannot read the response. A read-only endpoint returning public data gives them nothing. GET /logout changes state (a nuisance-level CSRF), and the text/plain JSON API is OWASP's example of a simple-request CSRF hole.

## Lesson 10: Stopping CSRF: SameSite, tokens, Origin and Fetch Metadata

CSRF works because a cookie proves *who* is asking but not *where the request came from*. Every defence adds that second fact. OWASP's order of advice: use your framework's built-in protection if it has one (Django, Rails, Spring Security, ASP.NET Core and Laravel ship one; Express does not, and its old csurf package was deprecated in 2022); otherwise use **tokens** for state-changing requests; for modern browsers, **Fetch Metadata** headers are a strong primary check with an `Origin` fallback; and `SameSite` cookies add depth. Never change state on GET.

**SameSite**, recalled from the prerequisite: `Lax` keeps cookies off cross-site requests except top-level GET navigations; `Strict` keeps them off all cross-site requests. OWASP and MDN list its limits:

- `Lax` still sends the cookie on cross-site GET navigations, so any state-changing GET is exposed.
- SameSite is scoped to the **site**, not the origin: a request from a compromised `blog.example.com` counts as same-site for `app.example.com`.
- Browser defaults differ (Chrome and Edge treat a cookie with no SameSite attribute as `Lax`, with a two-minute exception for top-level POSTs right after it is set; Firefox and Safari do not), so set it explicitly.
- It does nothing against attacks from inside your own origin.

**Animation: Which defence stops which forgery? (1 = blocked, 0 = gets through)**
1. Rows are attacks, columns are single defences, each applied to the targeted endpoint. Read across a row to see what a given attack defeats.
2. A classic cross-site form POST is stopped by every defence on its own.
3. A state-changing GET reached by a top-level link: Lax sends the cookie on that navigation, and a Fetch Metadata policy that checks only unsafe methods, as OWASP's does, lets it through too. Strict and a token stop it.
4. A POST from a compromised sibling subdomain is same-site, so both SameSite values send the cookie. It is still cross-origin, so tokens and a Fetch Metadata check that also rejects same-site requests (stricter than OWASP's baseline) stop it.
5. Script running inside your origin (XSS) can read tokens and makes same-origin requests. No CSRF defence stops it, which is OWASP's warning in one row.

**Synchronizer tokens.** OWASP calls the *synchronizer token pattern* one of the most popular and recommended defences. The server generates a token per session (or per request), stores it in the session, and embeds it in each form as a hidden field or sends it for JavaScript to put in a custom header. Every state-changing request must return it, and the server compares. The token must be unique per session, secret and unpredictable (a large random value from a secure generator). It works because a cross-site page cannot read your pages, so it cannot learn the token. OWASP adds that the token should not travel in the URL, where it leaks into logs and `Referer` headers.

For stateless servers OWASP recommends a **signed double-submit cookie**: the token is an HMAC (hash-based message authentication code: a hash made with a server secret key) over a session-bound value, set in a cookie and also sent in a header or form field. The plain double-submit version without signing is discouraged, because an attacker who can write cookies on your domain can plant a matching pair.

```
import crypto from "node:crypto";

// At login: a fresh secret for this session.
session.csrf = crypto.randomBytes(32).toString("base64url");

// In every form the server renders:
// <input type="hidden" name="csrf" value="<%= session.csrf %>">

// Fetch Metadata check, with an Origin fallback for old browsers.
function sameOriginOnly(req, res, next) {
  const site = req.get("Sec-Fetch-Site");
  if (site) return site === "same-origin" ? next() : res.status(403).end();
  if (req.get("Origin") === "https://app.example") return next();
  return res.status(403).end();       // no usable header: fail closed
}

// Constant-time comparison of the submitted token.
function tokenOk(sent, want) {
  const a = Buffer.from(String(sent ?? "")), b = Buffer.from(want);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```
*Exercised against Express 5 in the previous lesson's test. timingSafeEqual avoids leaking the token through comparison time.*

**Origin and Fetch Metadata.** Browsers add headers that page script cannot set (they are on the Fetch standard's *forbidden header* list). `Origin` names the origin that started the request. `Sec-Fetch-Site` states the relationship directly: `same-origin`, `same-site`, `cross-site`, or `none` for user-typed navigations. OWASP notes `Sec-Fetch-*` has been supported in all major browsers since March 2023, recommends rejecting unsafe methods when the value is `cross-site`, and treating `same-site` with suspicion unless you trust every sibling subdomain. Go 1.25 ships this check in its standard library as `CrossOriginProtection`. Missing headers or `Origin: null` are not evidence of a same-origin request.

**APIs called by JavaScript** can rely on the fact that a custom header (such as `X-CSRF-Token`) or `Content-Type: application/json` makes the request non-simple, so a cross-origin page triggers a CORS preflight that your server will refuse. MDN notes the catch: a CORS policy that allows the attacker's origin with credentials re-opens CSRF.

> **warn:** Cross-site scripting defeats every CSRF defence, as the Samy worm showed by reading MySpace's token. CSRF defences assume the attacker is outside your origin. Fix XSS first; then CSRF defences mean something.

**Defender view.** *Prevent*: framework CSRF middleware on, `__Host-` session cookie with `SameSite=Lax` (or `Strict` for high-value actions), a Fetch Metadata check, and no state change on GET. Re-authenticate for the most sensitive actions (password, payout details), as OWASP suggests. *Detect*: count 403s from the token and Fetch Metadata checks by endpoint and by `Origin`; a rise naming one foreign site is an attack, a rise naming your own origin is a bug you just shipped. *Respond*: block the foreign origin at the edge while you review, and reverse any changes that slipped through before the defence was in place.

**Quiz:** A bank sets its session cookie to `SameSite=Lax` and does nothing else. Its old endpoint `GET /transfer?to=...&amount=...` moves money. Is it protected?
A. Yes, Lax blocks all cross-site requests
B. Yes, because GET requests cannot change state
C. No, because SameSite only works over HTTP/2
D. No, because Lax still sends the cookie on a cross-site top-level GET navigation, such as a link the victim clicks

*Answer:* D. No, because Lax still sends the cookie on a cross-site top-level GET navigation, such as a link the victim clicks. Lax was designed to keep links into your site working, so it sends cookies on top-level GET navigations. That makes state-changing GETs the most common way SameSite-only defences fail, according to OWASP.

**Quiz:** A server puts its CSRF token only in a cookie and checks that the cookie is present on each POST. Why does this not help?
A. Cookies are encrypted, so the server cannot read the token
B. The browser attaches the cookie to the forged request automatically, so its presence proves nothing about where the request came from
C. Tokens must be at least 512 bits long
D. The attacker can read the cookie through the same-origin policy

*Answer:* B. The browser attaches the cookie to the forged request automatically, so its presence proves nothing about where the request came from. A token only works when the request must carry it in a place the attacker cannot fill: a form field or header. OWASP says cookie-only validation is insecure for exactly this reason.

**Quiz:** app.example.com uses `SameSite=Strict` cookies. An attacker takes over the forgotten subdomain `promo.example.com`. What stops a forged POST from promo to app?
A. Strict already blocks it, because the hosts differ
B. HSTS on app.example.com
C. Nothing can stop it
D. A CSRF token or a Sec-Fetch-Site check that requires same-origin, because the request is same-site but cross-origin

*Answer:* D. A CSRF token or a Sec-Fetch-Site check that requires same-origin, because the request is same-site but cross-origin. SameSite compares sites, and both hosts share the site example.com, so the cookie is sent. The request is still cross-origin, so promo cannot read app's pages to learn a token, and the browser reports Sec-Fetch-Site: same-site, which a same-origin-only check rejects.

## Lesson 11: Open redirects, and clickjacking revisited

Many sites send you somewhere after an action: `/login?next=/orders` returns you to your orders after you sign in. If the site redirects to *any* value of `next`, it has an **open redirect**: an endpoint that will forward visitors to an address the attacker chooses. OWASP's cheat sheet calls these *unvalidated redirects and forwards*.

On its own it runs no script, so why care? Because the link starts on your real domain. PortSwigger notes that an authentic application URL with a valid TLS certificate lends credibility to a phishing attack, since users who check the domain see yours. Redirects also appear inside sign-in flows, where an open redirect on a domain allowed as an OAuth redirect address can pass the authorisation code or token on to the attacker.

```
// VULNERABLE: redirects wherever the parameter points.
app.get("/login/done", (req, res) => {
  res.redirect(req.query.next);
});
// https://shop.example/login/done?next=https://evil.example/login
//   302 Location: https://evil.example/login

// DOM-based version (PortSwigger's example): a script navigates to
// a URL taken from the fragment.
const m = /https?:\/\/.+/.exec(location.hash);
if (m) location = m[0];
```
*Both send the visitor to an attacker's page from a link that starts with the real domain.*

**Animation: Phishing through a trusted domain**
1. The attacker emails a link. The visible host is the real shop, and the certificate on the first hop will be valid.
2. The victim checks the domain, sees shop.example, and clicks. The real shop receives the request.
3. The shop answers with a redirect to whatever next says. The browser follows it without asking.
4. The look-alike login page collects the password. The user arrived through a link they had verified.
5. With safeNext, the shop only redirects within its own origin. The same link lands on the shop's home page.

**Animation: safeNext on five inputs**
1. A normal relative path resolves against the shop's origin. Same origin, so it is allowed.
2. A full URL to another host parses fine but has a different origin, so the visitor goes home instead.
3. Protocol-relative //evil.example looks like a path to a naive startsWith("/") check. The URL parser sees host evil.example.
4. A look-alike host that begins with the real name fails, because origins are compared whole, not by prefix.
5. A javascript: URL has an opaque origin, written as the string null, so it can never equal BASE.

**Why the fix works.** It does what OWASP asks: parse with a real URL parser, compare the parsed scheme, host and port (the origin) with an exact allowlist, and redirect to the parsed result rather than the raw string. Returning the absolute `u.href` matters: returning only the path could hand back `//evil.example` for an input like `https://shop.example//evil.example`, and a browser would read that as a link to another host. All five outputs above, plus that case, were checked in Node 22.

OWASP's other options are even safer when they fit: avoid redirects that take a URL at all, or accept a short ID (`?next=orders`) that the server maps to a fixed URL. If you must send users to other sites, show an interstitial page naming the destination. A DOM redirect needs the same check, and more urgently: PortSwigger notes that if the attacker controls the start of the URL, `location = value` with a `javascript:` URL is not a redirect but DOM XSS.

**Clickjacking, revisited.** The prerequisite course covered the mechanism in full: an attacker's page loads your page in a transparent frame and lines up your real button under their decoy, so the victim's click lands on your page. It acts as the victim only if the frame is logged in, which needs the session cookie sent to a cross-site frame (`SameSite=None`); `Lax` and `Strict` cookies are withheld there, as the prerequisite showed. The defence is a response header, `Content-Security-Policy: frame-ancestors 'none'` (or a short list of origins allowed to frame you), plus `X-Frame-Options: DENY` for older browsers.

Two points belong with this course. First, clickjacking is CSRF's cousin: both make the browser perform an authenticated action the user did not intend, but clickjacking uses a real click, so CSRF tokens do not help (the framed page includes its own valid token). Second, Vue's security guide shows a variant *inside* your own page: if users control a `style` binding, they can place a transparent link over your login button.

**Defender view.** *Prevent*: allowlist redirects as above; `frame-ancestors` on every HTML response; never bind user input to `style`. *Detect*: log every redirect decision where `next` was rejected; a run of rejections pointing to one foreign host means a phishing campaign is using your domain. Mail filters and user reports often flag the campaign first. *Respond*: the fix is a code change; also tell your security contact and abuse desk the attacker's domain so it can be reported for takedown.

**Quiz:** A developer validates `next` with `next.startsWith("/")`. Which input still sends users off-site?
A. //evil.example/login
B. /orders
C. /account/settings
D. /?ref=email

*Answer:* A. //evil.example/login. Two leading slashes form a protocol-relative URL: the browser keeps the current scheme and treats evil.example as the host. Parsing with new URL() and comparing the origin catches it, because the parser and the browser agree.

**Quiz:** Why do CSRF tokens not stop clickjacking?
A. Clickjacking only targets GET requests
B. Tokens are removed when a page is framed
C. The attacker frames the real page, which includes its own valid token, and the victim's real click submits it
D. Clickjacking uses the attacker's own cookies

*Answer:* C. The attacker frames the real page, which includes its own valid token, and the victim's real click submits it. In clickjacking the forged action is performed by your genuine page, inside a frame, with a genuine click. Everything it sends is legitimate, token included. Only refusing to be framed (frame-ancestors, X-Frame-Options) stops it.

## Lesson 12: Third-party scripts and Magecart: British Airways and polyfill.io

Every `<script src>` on your page runs with your origin's full power, whoever wrote it and wherever it is hosted (prerequisite, lesson 1). That makes a script supplier, or anyone who can change a script file you serve, as powerful as an XSS attacker, with no injection bug needed. RiskIQ, a threat-intelligence firm, counted around 20 scripts on British Airways' main page in 2018 and 30 on the booking page, many minified (whitespace and long names stripped to shrink the file, which also makes it hard to read) and thousands of lines long.

The best-known abuse is **Magecart**: criminals who insert code into checkout pages to copy card details as customers type them. Sansec, a firm that hunts these attacks, [explains the name](https://sansec.io/what-is-magecart) as a blend of *Magento* (an e-commerce platform that dominated online shops when the crime took off) and *shopping cart*. It is also called **web skimming** or **formjacking**, by analogy with card skimmers hidden in ATMs.

**Real case: British Airways (August to September 2018).** BA announced on 6 September 2018 that payments made through its website and app between 22:58 on 21 August and 21:45 on 5 September, BST (British Summer Time) had been compromised. RiskIQ researcher Yonathan Klijnsma reconstructed it from the firm's web crawls:

- The attackers modified a copy of the **Modernizr** library (a feature-detection script, version 2.6.2) served from BA's own site, appending code at the bottom so it kept working.
- The clean file's `Last-Modified` header dated from December 2012; the modified one matched the start of the breach.
- The added code was 22 lines. When a customer released the mouse or lifted a finger (`mouseup`, `touchend`) on the payment button, it copied the payment form and the payer's name and sent them as JSON to the look-alike `baways.com`.
- That server had a paid TLS certificate issued on 15 August, six days before the skimming began.
- BA's mobile app loaded parts of the website, including the same Modernizr file, so app users were hit too; the `touchend` handler covered them.

**Animation: British Airways 2018, in days from 15 August**
1. 15 August: a TLS certificate is issued for baways.com, the attackers' collection server. RiskIQ took this as a sign they had access before the reported start.
2. 21 August, 22:58 BST (day 6.96): the modified Modernizr starts skimming payment forms on the website and in the app.
3. The skimmer runs for 14.95 days, until 21:45 BST on 5 September (day 21.91). Every payment in that window is copied.
4. 6 September (day 22): BA announces the breach. 11 September (day 27): RiskIQ publishes how 22 lines of code did it, found by watching for a changed script.

**Animation: Where the card data went, and where a policy could have stopped it**
1. The customer types card details into BA's real payment form, on BA's real domain, over HTTPS. Nothing looks wrong.
2. Modernizr is a first-party file, loaded by BA's own page. The appended lines run with BA's origin and can read every field.
3. On mouseup or touchend, the form is serialised and sent as JSON to baways.com. Sending data cross-origin is a write; the same-origin policy allows it.
4. Simplified what-if: a CSP connect-src listing only BA's payment hosts would have refused the request to baways.com and sent a report, unless the attackers could also change BA's headers.

BA first put the number affected at around 380,000; the UK Information Commissioner's Office later fined it GBP 20 million for a breach affecting more than 400,000 customers ([BBC](https://www.bbc.com/news/technology-54568784)). The file was BA's own, so SRI on third-party tags would not have helped, and a CSP trusting `'self'` would have run it. What helps is knowing which scripts the payment page loads and noticing when one changes, which is how RiskIQ found it.

**Real case: polyfill.io (2024).** The prerequisite course told the outline: a company bought the `polyfill.io` domain and GitHub account in February 2024, and by June the CDN was injecting malicious code. Sansec's report adds detail: the code was generated per request from HTTP headers, ran only on certain mobile devices at certain hours, stayed quiet for admin users, and delayed itself when web analytics was present. It redirected some visitors to betting sites via a fake analytics domain. Sansec later tied the same actor to other script CDNs used since at least June 2023.

The response shows the ecosystem's levers. Cloudflare had mirrored the library on its cdnjs service in February out of concern about the sale, and in June began rewriting `polyfill.io` links to its mirror at its edge for sites it proxied. Google started blocking ads for e-commerce sites that used polyfill.io, and the domain's registrar, Namecheap, put the domain on hold. The original author's advice was to remove it: modern browsers no longer need it.

The lesson: a **domain's owner is part of your code**. When the owner changes, your code changes, with no commit in your repository.

```
import crypto from "node:crypto";

// Hash every script a page loads, compare with a reviewed baseline.
async function scriptHashes(pageUrl) {
  const html = await (await fetch(pageUrl)).text();
  const srcs = [...html.matchAll(/<script[^>]*\bsrc="([^"]+)"/g)]
    .map(m => new URL(m[1], pageUrl).href);
  const out = {};
  for (const src of srcs) {
    const body = Buffer.from(await (await fetch(src)).arrayBuffer());
    out[src] = crypto.createHash("sha256").update(body).digest("base64");
  }
  return out;
}

function diff(baseline, now) {
  const alerts = [];
  for (const [src, h] of Object.entries(now)) {
    if (!(src in baseline)) alerts.push("NEW script " + src);
    else if (baseline[src] !== h) alerts.push("CHANGED " + src);
  }
  return alerts;
}
// Local test: after appending lines to /js/modernizr.js,
// diff() returned [ "CHANGED http://127.0.0.1:.../js/modernizr.js" ]
```
*A toy version of RiskIQ's method. Real monitors render the page in a browser, because scripts also add scripts at runtime.*

**Defender view.** *Prevent*: keep payment and login pages nearly script-free; self-host and pin what you need, with SRI for anything static from a third party; strict CSP with a tight `connect-src` (and `form-action`) so data cannot leave for a new host; and consider taking card entry off your page entirely, into a payment provider's hosted field or page, so your scripts never see card numbers. *Detect*: CSP reports naming a new destination; external monitoring that loads the page as a customer would and alerts when any script's content or any outbound host changes; file-integrity monitoring on the web servers (PCI DSS v4.0 requirements 6.4.3 and 11.6.1, mandatory since 31 March 2025, make merchants inventory and justify every payment-page script and detect changes to those pages). *Respond*: remove or pin the script, find how the file was changed (BA's attackers had access to its servers), tell the card brands and affected customers, and meet breach-notification deadlines.

**Quiz:** Why would Subresource Integrity on BA's third-party tags not have stopped the 2018 skimmer?
A. SRI does not work on payment pages
B. The modified file was served by BA itself, by attackers who had access to BA's systems, so they could change both the file and any integrity value
C. SRI only checks stylesheets
D. Modernizr is too large to hash

*Answer:* B. The modified file was served by BA itself, by attackers who had access to BA's systems, so they could change both the file and any integrity value. SRI protects you from a change on someone else's server. Here the file was first-party and the attackers controlled what BA served. Change detection on the page, plus a connect-src policy limiting where data can go, target this case.

**Quiz:** polyfill.io's code was generated per request and changed by device and time. What does that imply for detection?
A. A single scan from a desktop office network might see a clean file, so monitoring has to vary devices and times, and CSP reports from real users matter
B. Any single fetch of the file will reveal the malware
C. SRI hashes would have caught it on every request
D. Server logs on the sites that embedded it show the injected code

*Answer:* A. A single scan from a desktop office network might see a clean file, so monitoring has to vary devices and times, and CSP reports from real users matter. Selective payloads are designed to evade the checks defenders usually run. Reports from real browsers (CSP violations when the redirect domain is not allowed) and monitoring that imitates real users are what see them. Sites embedding a third-party script never receive its body in their own logs.

## Lesson 13: Browser extensions: someone else's code in every page

A **browser extension** is a small program installed into the browser that adds features: a password manager, an ad blocker, a grammar checker. Many of them need to see the pages you visit, and that makes them the client side's biggest blind spot. You did not ship their code, your CSP and code review never saw it, and it may run on your site in your users' browsers.

Chrome's documentation describes the two pieces that matter. **Content scripts** are files that run in the context of web pages; using the standard DOM they can read details of the pages the browser visits and change them. They run in an **isolated world**, a private JavaScript environment, so their variables are separate from the page's, but they share the same DOM: every form field, every token in the HTML. **Host permissions** declare which sites an extension may touch, from one domain to every site.

```
// manifest.json of a narrowly scoped extension
{
  "manifest_version": 3,
  "name": "Order tracker",
  "permissions": ["storage"],
  "host_permissions": ["https://shop.example/orders/*"],
  "content_scripts": [{
    "matches": ["https://shop.example/orders/*"],
    "js": ["content.js"]
  }]
}

// A broad one: content.js runs on every page the user opens,
// with read access to each page's DOM.
//   "host_permissions": ["<all_urls>"],
//   "content_scripts": [{ "matches": ["<all_urls>"], "js": ["content.js"] }]
```
*Chrome's manifest format. Chrome warns users about host permissions at install, and changes to them can trigger new warnings.*

**Animation: How a trusted extension turned hostile overnight**
1. A legitimate extension is installed by many users, with permission to read pages. Its updates come from the developer's account on the store.
2. A phishing email gets a developer to approve a malicious OAuth app (OAuth: the standard that lets a user give an app limited access to an account without sharing the password). The attacker gets publishing rights.
3. The attacker uploads a modified version. It passes the store's review and browsers update to it automatically.
4. On matching sites, the content script reads the page and the session, and sends tokens and cookies to the attacker's command server.

**Real case: Cyberhaven (December 2024).** Cyberhaven, a data-security company, published its own analysis. On 24 December 2024 a phishing email reached the extension's public support address. Clicking it led into Google's standard authorisation flow for a malicious OAuth app named "Privacy Policy Extension", which gave the attacker the rights to publish. The attacker took a clean copy of the extension, added code, and uploaded it as version 24.10.4; it passed the Chrome Web Store's security review and replaced the real one for part of Cyberhaven's customers.

The added code fetched its configuration from a command server, then, when the user visited facebook.com while logged in, collected their Facebook access token, user ID, account, business and ad-account details, and cookies, and sent them out. Cyberhaven concluded it was part of a wider, non-targeted campaign against extension developers aimed at Facebook advertising accounts.

> **warn:** Nothing on facebook.com was vulnerable in that case. An extension with access to a site is effectively a trusted script on that site. For a site owner this risk sits outside your perimeter; for an organisation that manages its employees' browsers, it is squarely inside it.

**Defender view.** *Prevent*: for organisations, allow only reviewed extensions through browser management policy, prefer extensions that request narrow host permissions, and restrict and review which third-party OAuth apps may access developer and publisher accounts. Strong sign-in did not help: Cyberhaven says its employee had MFA (multi-factor authentication) and Google Advanced Protection (sign-in only with a passkey or security key), got no MFA prompt, and still consented. For site owners, `HttpOnly` hides cookies from page script but not from an extension with the `cookies` permission (this one took Facebook cookies), so keep sessions short and re-authenticate high-value actions. *Detect*: inventory installed extensions and their versions across the fleet; alert when a widely installed one changes permissions or publisher; watch for sessions suddenly used from new locations. *Respond*: remove or disable the extension version centrally, end sessions and rotate credentials for sites it could reach, and review account activity, such as ad spend, during the window.

**Quiz:** A user's banking session is used by an attacker. The bank finds no XSS, and its CSP is strict. A malicious browser extension with access to all sites is installed. Why did the bank's defences not help?
A. Extensions are exempt from HTTPS
B. CSP only applies to mobile browsers
C. The extension's content script runs in the user's browser with access to the page's DOM, outside anything the bank served or reviewed
D. The bank's cookies were not HttpOnly

*Answer:* C. The extension's content script runs in the user's browser with access to the page's DOM, outside anything the bank served or reviewed. Content scripts read and change the page through the shared DOM. The bank's policies govern code the bank delivers; an extension the user installed is a separate principal with its own permissions.

**Quiz:** In the Cyberhaven incident, what was the initial weakness the attacker used?
A. A buffer overflow in Chrome
B. A stolen password reused from another breach
C. An XSS bug in the Chrome Web Store
D. A phishing email that got a developer to approve a malicious OAuth application with publishing rights

*Answer:* D. A phishing email that got a developer to approve a malicious OAuth application with publishing rights. Cyberhaven's analysis describes a phishing email leading into Google's normal authorisation flow for an app called Privacy Policy Extension. Consent to a malicious app is enough; no password was needed. Reviewing and restricting OAuth grants is part of the defence.

## Lesson 14: Detecting and responding to client-side attacks

Client-side attacks are hard to see because they run in browsers you do not own. The trick is to know which sensor sees which attack:

- **CSP and Trusted Types violation reports** come from the browser itself, so they see what the page tried to run or load that the policy did not allow: reflected, stored and DOM XSS, unexpected third-party destinations, sink misuse.
- **Access logs and a WAF** see requests: reflected payloads in query strings and stored payloads on their way in. They never see URL fragments or what a third-party script does.
- **Application logs** see CSRF: `Origin` and `Sec-Fetch-Site` values on state-changing endpoints, token failures, bursts of the same account change.
- **External script monitoring** sees silent changes to what your pages load (the BA method).
- **Users and partners** report phishing pages and odd behaviour, often first.

**Animation: Which sensor sees which attack**
1. Five sensors around one web app. None of them sees every attack, so a team needs several.
2. Reflected XSS: the payload is in the URL, so the WAF and access logs see it; if the policy blocks it, CSP reports it from the browser.
3. DOM XSS through the fragment: the server never sees it. Only browser reports (CSP and Trusted Types) can.
4. CSRF: requests look normal to a WAF. Application logs of Origin, Sec-Fetch-Site and token failures carry the signal.
5. A tampered first-party or third-party script: monitoring sees the change and CSP reports a new destination. Users or banks may report fraud weeks later.

**Reading a CSP report.** With `report-to` and a `Reporting-Endpoints` header (prerequisite course), browsers POST JSON with `Content-Type: application/reports+json`. MDN's field list gives you what you need for triage: `documentURL` (the page), `effectiveDirective` (for example `script-src-elem` for a script element), `blockedURL` (a URL, or `inline` for an inline script), `disposition` (`enforce` or `report`) and, if your policy includes `'report-sample'`, a `sample` with the first 40 characters of the blocked inline code.

One report is noise; the same page, directive and sample from many different users is an attack. A new `blockedURL` host on your checkout page is a skimmer until proven otherwise.

```
import express from "express";
const app = express();
app.use(express.json({ type: "application/reports+json" }));

const seen = new Map();   // in production: a counter in your log pipeline
app.post("/csp-reports", (req, res) => {
  const reports = Array.isArray(req.body) ? req.body : [req.body];
  for (const r of reports) {
    if (r.type !== "csp-violation") continue;
    const b = r.body;
    // Group by page, directive and what was blocked.
    const key = [new URL(b.documentURL).pathname, b.effectiveDirective,
                 b.blockedURL, b.sample ?? ""].join(" | ");
    const n = (seen.get(key) ?? 0) + 1;
    seen.set(key, n);
    if (n === 1 || n === 50) console.log(`csp ${n}x: ${key}`);
  }
  res.sendStatus(204);
});
// Fed 50 copies of one report, it printed:
// csp 1x: /search | script-src-elem | inline | alert(1)
// csp 50x: /search | script-src-elem | inline | alert(1)
```
*Run on Express 5. Treat report bodies as untrusted input too: anyone can POST to this endpoint, so never render them as HTML in a dashboard.*

**WAF signals, honestly rated.** The OWASP Core Rule Set's XSS rules (IDs 941xxx) start with rule 941100, which uses libinjection (an open-source C library that tokenises input to detect SQL injection and XSS) to recognise markup in parameters, and then pattern rules whose names say what they catch: script tag, event handler, attribute and JavaScript URI vectors. That makes a WAF good at two things: logging attempts against reflected and stored entry points, and *virtual patching* (blocking one known payload shape on one parameter while the code fix ships). OWASP is equally clear about the limits: WAFs cannot reliably prevent all XSS or fix vulnerable code, and they may miss DOM XSS that happens entirely in the browser. Rule sets also produce false positives on fields that legitimately contain markup, such as rich-text editors.

**A response playbook for confirmed XSS.**

1. **Contain**: disable the vulnerable feature or ship the encoding fix; add or tighten the CSP if it was missing.
2. **Clean**: for stored XSS, find and remove every stored copy (worms leave thousands, as MySpace and TweetDeck found).
3. **Scope**: use CSP reports, access logs and the payload's own behaviour to decide which users ran it and what it could reach. Remember that XSS defeats CSRF tokens, so treat any action those users could take as possible.
4. **Recover**: end affected sessions, force re-authentication, reverse unauthorised changes, and rotate any secrets the page exposed to script.
5. **Learn**: find the class of bug, not just the instance (one escape hatch usually means others), and add a test or lint rule so it cannot return.

For skimming incidents add the legal track: card brands, regulators and customers, within deadlines.

> **key:** Prevention lives in code (encode, sanitise, safe sinks, tokens, allowlists). Detection lives mostly in the browser (CSP and Trusted Types reports) and in monitoring of what your pages load. A team that only watches server logs is blind to DOM XSS and skimmers.

**Practise legally.** Only test systems you own or have written permission to test; doing otherwise can be a crime under laws such as the US Computer Fraud and Abuse Act and the UK Computer Misuse Act. Free, legal places to practise this course:

- [PortSwigger Web Security Academy: cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) has labs on reflected, stored and DOM XSS, contexts and CSP, and its [CSRF topic](https://portswigger.net/web-security/csrf) covers tokens and SameSite.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) is a deliberately insecure shop you run locally, with XSS and CSRF challenges.
- On your own sites, run a `Content-Security-Policy-Report-Only` policy for a week and read what comes back: it is the fastest way to learn what your pages really run.

**Quiz:** Which sensor can detect a DOM XSS that reads `location.hash`?
A. The WAF in front of the site
B. CSP or Trusted Types violation reports sent by the victim's browser
C. The web server's access log
D. The database audit log

*Answer:* B. CSP or Trusted Types violation reports sent by the victim's browser. The fragment never reaches the server, so server-side sensors are blind. The browser enforces CSP and Trusted Types where the code runs and reports violations, which makes those reports the only signal your servers can see for this class.

**Quiz:** Your CSP report endpoint suddenly receives thousands of reports from many users, all for `/product/42`, directive `script-src-elem`, blockedURL `inline`, with the same sample. What is the most likely cause?
A. A browser update broke CSP
B. A CSRF attack against the product page
C. A single attacker refreshing the page
D. A stored XSS payload on that product page, for example in a review, being blocked in each visitor's browser

*Answer:* D. A stored XSS payload on that product page, for example in a review, being blocked in each visitor's browser. Identical inline samples on one page from many users is the signature of stored content that every visitor receives. CSP is blocking it, which buys time, but the payload must be found and removed and the rendering fixed.

**Quiz:** Why should a dashboard that displays CSP reports never insert report fields as HTML?
A. Anyone can POST fake reports, so fields like sample are attacker-controlled data, and rendering them raw would put stored XSS in the security team's own tool
B. Reports are too large for HTML
C. Browsers encrypt report fields
D. CSP reports are binary, not text

*Answer:* A. Anyone can POST fake reports, so fields like sample are attacker-controlled data, and rendering them raw would put stored XSS in the security team's own tool. The report endpoint is public by design. Treat every field as untrusted input and render it as text, or the monitoring tool becomes the next stored XSS victim, with the security team's sessions at stake.

## Sources

- [MDN: Cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- [PortSwigger Web Security Academy: Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [PortSwigger Web Security Academy: Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored)
- [PortSwigger Web Security Academy: DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
- [PortSwigger Web Security Academy: XSS contexts](https://portswigger.net/web-security/cross-site-scripting/contexts)
- [MDN: Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API)
- [web.dev: Prevent DOM-based XSS with Trusted Types (Krzysztof Kotowicz)](https://web.dev/articles/trusted-types)
- [web.dev: Mitigate XSS with a strict Content Security Policy](https://web.dev/articles/strict-csp)
- [DOMPurify (GitHub README)](https://github.com/cure53/DOMPurify)
- [React: common components, dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common)
- [Vue.js: Security best practices](https://vuejs.org/guide/best-practices/security.html)
- [Angular: Security](https://angular.dev/best-practices/security)
- [Samy Kamkar: MySpace worm technical explanation](https://samy.pl/myspace/tech.html)
- [Samy Kamkar: The MySpace worm (timeline)](https://samy.pl/myspace/)
- [Threatpost: A day to forget for teen at center of TweetDeck shutdown (2014)](https://threatpost.com/a-day-to-forget-for-teen-at-center-of-tweetdeck-shutdown/106613)
- [RiskIQ (archived): Inside the Magecart breach of British Airways](https://web.archive.org/web/20191221100523/https://www.riskiq.com/blog/labs/magecart-british-airways-breach/)
- [Sansec: Polyfill supply chain attack hits 100K+ sites](https://sansec.io/research/polyfill-supply-chain-attack)
- [Cyberhaven (archived): Preliminary analysis of the malicious Chrome extension](https://web.archive.org/web/20251225011612/https://www.cyberhaven.com/engineering-blog/cyberhavens-preliminary-analysis-of-the-recent-malicious-chrome-extension)
- [MDN: CSP report-to directive and violation report format](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-to)
