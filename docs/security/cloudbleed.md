# Cloudbleed: Cloudflare's HTML parser leaked memory (2017)

A pointer in Cloudflare's edge HTML parser could step past the end of a buffer, and an equality check missed it. Pages with broken HTML then carried other customers' cookies, tokens and POST data, some of it cached by search engines.

## Affected

Cloudflare's edge servers, for sites using Email Obfuscation, Server-Side Excludes or Automatic HTTPS Rewrites. Data from any Cloudflare customer could leak into those pages, from 22 September 2016 to 18 February 2017.

## Story

Cloudflare sits in front of millions of websites as a reverse proxy: visitors connect to Cloudflare's edge servers, which fetch pages from the origin and can rewrite them on the way through, for example to obfuscate email addresses or rewrite `http://` links to `https://`. Ars Technica put the number of sites it served at more than 5.5 million.

In February 2017 Tavis Ormandy of Google Project Zero was working on a "corpus distillation" project when they kept finding pages with chunks of uninitialised memory mixed into them. Some of that memory looked like it came from a reverse proxy, and it turned out to be Cloudflare's. Cloudflare's timeline shows Ormandy asking on Twitter for a Cloudflare contact at 00:11 on 18 February and Cloudflare receiving the details at 00:32.

Cloudflare stopped the main leak by disabling the Email Obfuscation feature worldwide 47 minutes after receiving the report, and was finished globally in under seven hours. Then came the slower part: before going public, it worked with Google, Yahoo, Bing and others to find and purge cached pages that contained leaked memory. Its incident report, by CTO John Graham-Cumming, was published on 23 February 2017, and the bug was soon dubbed Cloudbleed; Ars Technica found it reminiscent of Heartbleed.

The root cause was not new code. It was a latent bug in an old parser, which a new parser's arrival exposed by changing how buffers were passed around.

## How it worked

Cloudflare's HTML rewriting features used a parser written with **Ragel**, a tool that turns a state-machine description into generated C code. That C code walks the page with a pointer `p`, and `pe` points just past the end of the current buffer. The generated end-of-buffer test was an **equality check**: after each step, `if (++p == pe)` stop.

Equality only works if the pointer lands exactly on `pe`. Cloudflare's report explains that in one error path, used when an attribute inside a `<script>` or `<img>` tag failed to parse, the rule that Cloudflare wrote jumped to the next state without `fhold`, Ragel's step back by one character. If the broken tag was at the very end of the last buffer, `p` was already at `pe`; the missing step back plus the next increment put it at `pe + 1`, the equality check never matched, and the parser kept reading the memory after the buffer as if it were HTML. That is a **buffer over-read**: nothing is written, but data that belongs to someone else is copied into the output.

The bug had been in the old parser for years without leaking, because that error path only ran on the last buffer of a page. When Cloudflare introduced its new parser, cf-html, alongside the old one, the old parser started seeing buffers flagged as last, and the dormant path became reachable. The report lists the conditions: the final buffer had to end with a malformed `script` or `img` tag, be under 4 KB, and the site had to use one of the three features.

The memory after the buffer belonged to the same NGINX-based HTTP process, which handled requests for **all customers**, so a broken page on one small site could leak a stranger's data.

## Timeline

- 2016-09-22: Automatic HTTP Rewrites moves to the new cf-html parser; the earliest date memory could have leaked.
- 2017-01-30: Server-Side Excludes is migrated to the new parser.
- 2017-02-13: Email Obfuscation is partly migrated, expanding the vulnerable sites from fewer than 180 to 6,457.
- 2017-02-17: Tavis Ormandy of Google Project Zero contacts Cloudflare ("last Friday" in its report) about corrupted pages served through its proxies.
- 2017-02-18: Cloudflare receives the details at 00:32, disables Email Obfuscation worldwide at 01:19 and deploys a parser kill switch by 07:22.
- 2017-02-21: The three features are re-enabled worldwide with the fix in place.
- 2017-02-23: Cloudflare publishes its incident report after search engine caches are purged.
- 2017-03-01: Cloudflare publishes "Quantifying the Impact of Cloudbleed" from its logs and analytics.

## Impact

Cloudflare estimated from its logs that the bug was triggered 1,242,071 times between 22 September 2016 and 18 February 2017, about half of them in the final five days. At the peak, about 1 in every 3,300,000 HTTP requests through Cloudflare could have leaked memory.

What leaked was whatever was in memory next to the page: HTTP headers, chunks of POST bodies, JSON for API calls, URI parameters, cookies, API keys and OAuth tokens, plus a key Cloudflare used for encryption between its own machines and a few internal secrets. Customers' TLS private keys were not exposed, because TLS was terminated in a separate, isolated process.

Search engines had cached some of it. With their help Cloudflare found and purged 770 unique cached URIs on 161 domains. Its later review of tens of thousands of pages of leaked data found many internal headers and customer cookies but no passwords, credit card numbers or health records, and its logs showed no evidence that anyone had exploited the bug before it was patched.

## Fix

Cloudflare's response had three layers:

- **Kill switches**: every Cloudflare feature has a "global kill" flag. Disabling Email Obfuscation 47 minutes after the report stopped almost all leaks; Automatic HTTPS Rewrites followed, and Server-Side Excludes, which predated the kill switch system, got one deployed within about three hours.
- **Bounds checks in generated code**: an explicit `p < pe` check on every pointer access, logging any attempt to read past the end. Each log line marked a request that could have leaked.
- **Cleanup**: purging leaked data from search engine caches before announcing, then hunting for older bugs by fuzzing the generated parser, building test cases from malformed pages found in the wild, and manually inspecting the generated code.

## Detection

No alert fired. The bug was found from the outside, by a researcher who noticed that pages collected for a corpus distillation project contained memory that clearly did not belong there. Data leaking into public responses can be invisible to the service itself.

After the fact, Cloudflare used three kinds of evidence to look for abuse. A 1 percent sample of requests from 8 to 18 February let it look for any IP address that hit a vulnerable page more than 1,000 times and downloaded more data than usual. Hourly analytics for every site let it compare requests per IP and bytes per request against each site's baseline for the earlier months. And the new bounds check turned every would-be leak into a log line.

The broader lesson is to fuzz and bounds-check the code that touches every customer's data, especially generated code nobody reads.

## Lessons

- Write end-of-buffer checks as p >= end, never p == end. A pointer that skips past the end must still be caught.
- Generated code is still your code. Fuzz it, review it and add bounds checks to it.
- Latent bugs wake up when the code around them changes: a new parser changed buffering and exposed an old one.
- Shared multi-tenant processes turn one customer's bug into every customer's leak. Isolate what you can, as TLS keys were.
- Feature kill switches are security tools: the main leak stopped 47 minutes after the report.
- Leaks into public responses can be cached by third parties. Plan for cleanup outside your own systems.

## Sources

- [Cloudflare (John Graham-Cumming): Incident report on memory leak caused by Cloudflare parser bug](https://blog.cloudflare.com/incident-report-on-memory-leak-caused-by-cloudflare-parser-bug/)
- [Cloudflare (Matthew Prince): Quantifying the Impact of Cloudbleed](https://blog.cloudflare.com/quantifying-the-impact-of-cloudbleed/)
- [Ars Technica: Serious Cloudflare bug exposed a potpourri of secret customer data](https://arstechnica.com/information-technology/2017/02/serious-cloudflare-bug-exposed-a-potpourri-of-secret-customer-data/)
