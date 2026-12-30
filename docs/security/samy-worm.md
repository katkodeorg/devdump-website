# Samy worm

A stored cross-site scripting bug in MySpace profiles let one user's script run in every visitor's browser, add its author as a friend and copy itself into the visitor's profile. It reached over a million profiles in under a day.

## Affected

MySpace user profiles in October 2005, viewed in browsers such as Internet Explorer that ran script placed inside CSS. MySpace allowed limited HTML in profiles and relied on a filter to strip anything dangerous.

## Story

MySpace was the most popular social network of 2005, and it let users decorate their profile pages with their own HTML. Samy Kamkar, then 19, found ways past the site's limits: first a longer headline and a thirteenth photo, then the ability to run JavaScript on their own profile page.

Over about a week Kamkar wrote a script that made anyone viewing the profile add Kamkar as a friend and add the line "but most of all, samy is my hero" to their own list of heroes. Because a script that only touched direct visitors would reach few people, it also copied itself into each visitor's profile. That made it a worm: every infected profile infected its own visitors.

Kamkar released it around midnight on 4 October 2005. Kamkar's own log shows 221 friend requests by 8:35 am, 6,373 by 1:30 pm, and over 1,000,000 by the evening, under 20 hours after release. MySpace then took the site offline to remove the worm; by 9:30 pm it was back, with the self-propagating code gone but the hero lines still in place.

The payload was harmless, but as web security researcher Jeremiah Grossman told Motherboard, the author "had the ability to do whatever he wanted". The Los Angeles District Attorney brought computer crime charges; Kamkar pleaded guilty and was sentenced to three years of probation with almost no computer access. Kamkar published a full technical explanation once MySpace had fixed the hole.

## How it worked

**Cross-site scripting (XSS)** happens when a site includes text from one user in a page it serves to another, and the browser treats that text as code. OWASP calls the persistent form **stored XSS**: the script is saved on the server, here inside a profile, and runs in the browser of everyone who views it, with that viewer's cookies and session.

MySpace did allow some HTML in profiles. Its defence was a **blocklist filter**: it stripped tags such as `<script>`, event handlers such as `onclick`, and the word `javascript` anywhere it found it. Kamkar's write-up lists the gaps. Some browsers, Internet Explorer among them, would run JavaScript referenced from a CSS `style` attribute, which the filter allowed. Blocked keywords could be rebuilt at run time by joining smaller strings, and browsers accepted variants of the keyword that the filter did not recognise. A blocklist has to anticipate every way a browser might parse input, and it lost.

Once running, the script acted as the viewer. It used `XMLHttpRequest` (Ajax) calls on the same site, so the viewer's cookies went along automatically. MySpace protected the add-friend form with a random token on a confirmation page, but the script simply fetched that page first and read the token, since it was running inside the site's own origin. It then posted the friend request, and posted its own source code into the viewer's profile. The token stopped forged requests from other sites; it could not stop code already running on the page.

## Timeline

- 2005-09: About a week before release, Kamkar starts writing the script after finding ways around MySpace's profile limits.
- 2005-10-04: The worm is released around midnight Los Angeles time; by 8:35 am Kamkar's profile has 221 friend requests.
- 2005-10-04: By 1:30 pm the count is 6,373 requests; by the evening it passes 1,000,000 and MySpace takes the site offline.
- 2005-10-04: By 9:30 pm MySpace is back up with the self-propagating code removed; the hero lines remain on many profiles.
- 2006: About six months later the Secret Service and the LAPD Electronic Crimes Task Force search Kamkar's home and office.
- 2008: A court lifts Kamkar's probation early.

## Impact

Over a million MySpace profiles were changed in under a day, and MySpace had to take the whole site offline to clean up. Nobody's data was stolen and the payload only added a friend and a line of text, but the worm proved what XSS could do at scale.

Grossman told Motherboard that at the time 80 to 90 percent of websites were vulnerable to similar attacks and that the bug class was badly underappreciated until Samy showed what it could do. OWASP started the AntiSamy project, a library for letting users submit HTML without exposing a site to XSS, and named it after the worm. Kunal Anand, who became MySpace's director of security soon after, said the company had almost no security team at the time.

## Fix

MySpace removed the worm from profiles and closed the holes; Kamkar's write-up notes that none of the tricks worked once MySpace had fixed them. Kamkar's page notes that at the same time Kamkar's replacement account was removed, embedded media (`<embed>` tags) also disappeared from profiles.

The lasting fix is a change of approach. Instead of stripping known-bad strings, encode user text for the context it lands in (HTML body, attribute, URL or CSS), so the browser never parses it as markup. Where users really may submit HTML, parse it and keep only an allowlist of safe tags and attributes, which is what libraries such as AntiSamy do. Browsers have since added defences in depth, such as the Content Security Policy header, which lets a site forbid inline script altogether.

## Detection

MySpace noticed because the site itself was overwhelmed: Kamkar's profile accumulated friend requests far faster than any real user could, and users complained that they kept getting re-infected after removing Kamkar. Kamkar says they also emailed MySpace anonymously about the worm and how to stop it, with no reply.

For defenders the general signals are a sudden spike in identical writes from many accounts (the same profile text, the same friend added) and stored user content containing script-like constructs. Scanning stored content for those patterns is a useful backstop, but output encoding is what removes the bug.

## Lessons

- Blocklists lose: browsers parse input in more ways than a filter can predict. Encode output, or allow only a known-safe subset.
- Stored XSS runs as the victim, with their session. Anything the user can do on the site, the script can do.
- Anti-forgery tokens stop requests from other sites, not script already running on your own page.
- A bug that writes itself into content other users view is wormable. Treat user-generated pages as the highest-risk output.
- A harmless payload is still a full compromise. Judge a bug by what it allows, not by what one attacker chose to do.

## Sources

- [Samy Kamkar: Technical explanation of The MySpace Worm](https://samy.pl/myspace/tech.html)
- [Samy Kamkar: The MySpace Worm (the story and timeline)](https://samy.pl/myspace/)
- [Motherboard (Vice): The MySpace Worm that Changed the Internet Forever](https://www.vice.com/en/article/the-myspace-worm-that-changed-the-internet-forever/)
- [OWASP: Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/)
- [Darknet Diaries episode 61: Samy](https://darknetdiaries.com/episode/61/)
