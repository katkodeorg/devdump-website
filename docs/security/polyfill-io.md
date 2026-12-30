# polyfill.io domain takeover

A company bought the polyfill.io domain and its GitHub account, and months later the CDN that more than 100,000 sites loaded scripts from began serving code that redirected some mobile visitors to scam and betting sites.

## Affected

Websites that embedded scripts from cdn.polyfill.io, which Sansec put at more than 100,000 (including JSTOR, Intuit and the World Economic Forum), and their visitors; the code targeted mobile devices.

## Story

Polyfills are small pieces of JavaScript that add modern browser features to older browsers. The polyfill.io service, created by Andrew Betts, generated a bundle for each visitor based on their browser and served it from `cdn.polyfill.io`, so sites only had to add one script tag. Snyk notes Betts reported in 2017 that 91 million browsers a day requested it.

In February 2024 the domain and the project's GitHub account were sold to Funnull, a CDN company unknown in the industry. Betts, who had never owned the domain and had no say in its sale, warned people to stop using polyfill.io, saying modern browsers no longer need it. Cloudflare and Fastly put up trusted mirrors, and Cloudflare warned that a sold domain serving third-party JavaScript was a supply chain risk.

The warning came true. On 25 June 2024 the e-commerce security firm Sansec reported that the domain was injecting malware on mobile devices through every site that embedded it, and that complaints posted to the GitHub repository had been quickly removed. Within days, Google began blocking ads for affected e-commerce sites, Cloudflare rewrote polyfill.io links on sites it proxies, and the registrar Namecheap put the domain on hold.

## How it worked

Nothing on the victim sites was hacked. The attack used the trust every site placed in a script tag.

A `<script src=...>` tag runs whatever the remote server sends, with the same rights as the site's own code: it can read the page, change it and send the visitor anywhere. Whoever controls the domain controls that code on every site that embeds it. When the domain changed hands, so did that control.

polyfill.io made the problem harder to see because its responses were **dynamically generated** from the request's HTTP headers, so different visitors legitimately got different code. Sansec noted this means many attack variants are possible. The sample Sansec decoded:

- only activated on specific mobile devices at specific hours;
- did not activate when it detected an admin user;
- delayed itself when it found a web analytics service on the page, presumably to stay out of the statistics;
- loaded further script from a domain made to look like Google Analytics and redirected visitors to a sports betting site.

Snyk points to Subresource Integrity (SRI), which pins a script tag to a hash of the expected file, as a defence for CDN-hosted libraries. SRI only works for a fixed file, and polyfill.io built its response per request, so sites using it this way had nothing stable to pin.

## Timeline

- 2014-10: The Polyfill project is created (c/side).
- 2024-02: The polyfill.io domain and GitHub account are sold to Funnull; the original author warns people to stop using the service.
- 2024-02-29: Cloudflare launches a polyfill mirror on cdnjs, citing the supply chain risk of the ownership change.
- 2024-06-25: Sansec reports cdn.polyfill.io injecting malware into more than 100,000 sites; Google starts blocking Google Ads for affected e-commerce sites.
- 2024-06-26: Cloudflare announces automatic rewriting of polyfill.io links to its mirror for proxied sites.
- 2024-06-27: Namecheap puts the polyfill.io domain on hold (Sansec update).
- 2024-06-28: Sansec flags further domains used by the same actor to spread malware since at least June 2023.

## Impact

Sansec counted more than 100,000 sites embedding `cdn.polyfill.io`, among them JSTOR, Intuit and the World Economic Forum. Cloudflare said the original author's concern was that abuse could affect several hundred thousand websites. Every visitor of those sites was exposed to whatever the domain chose to serve.

The observed payload redirected selected mobile visitors to betting and scam sites. Because the code was targeted and evasive, the public reports do not give a reliable count of affected visitors, so none is given here. Site owners took a second hit: Google blocked ads for e-commerce sites that loaded the script, and Sansec later flagged more domains (including `bootcss.com` and `staticfile.org`) used by the same actor since at least June 2023.

## Fix

**Remove it.** The original author's advice was that modern browsers no longer need polyfill.io, and Cloudflare told everyone to search their code for `polyfill.io` and remove or replace it, even sites protected by its automatic rewrite.

**If you need it**, swap the host for a trusted mirror: Cloudflare's `cdnjs.cloudflare.com/polyfill/` or Fastly's. Cloudflare described the swap as non-breaking.

**Ecosystem response:** Cloudflare rewrote links on the fly for sites it proxies (on by default for free plans), Namecheap put the domain on hold, and Google blocked ads for affected shops. These stopped the immediate harm but leave sites one domain change away from the same problem if the reference stays.

## Detection

The code was built to dodge the usual checks: it skipped admins, waited out analytics and ran only for some devices at some times, so a developer loading their own site would likely see nothing.

What works is watching what browsers actually load. Cloudflare said data from its client-side security product corroborated the reports, and Sansec recommended Content Security Policy (CSP) monitoring, where browsers report the script sources your pages actually load. For defenders the simplest detection is an inventory: search templates, CMS plugins and repositories for every third-party script host, and ask who owns each domain today.

## Lessons

- A third-party script tag gives the domain owner full control of your page. Domains can be sold.
- Treat an ownership change of a dependency, including a domain, as a security event.
- Self-host static third-party code, or pin it with Subresource Integrity and restrict sources with a Content Security Policy.
- A script generated per request has no stable content to review or pin. Avoid such services on sensitive pages.
- Remove compatibility code you no longer need. The safest dependency is the one you deleted.

## Sources

- [Sansec: Polyfill supply chain attack hits 100K+ sites](https://sansec.io/research/polyfill-supply-chain-attack)
- [Cloudflare: polyfill.io now available on cdnjs, reduce your supply chain risk](https://blog.cloudflare.com/polyfill-io-now-available-on-cdnjs-reduce-your-supply-chain-risk/)
- [Cloudflare: Automatically replacing polyfill.io links with Cloudflare's mirror](https://blog.cloudflare.com/automatically-replacing-polyfill-io-links-with-cloudflares-mirror-for-a-safer-internet/)
- [The Register: Remove Polyfill.io code from your website immediately](https://www.theregister.com/2024/06/25/polyfillio_china_crisis/)
- [Snyk: Polyfill supply chain attack embeds malware in JavaScript CDN assets](https://snyk.io/blog/polyfill-supply-chain-attack-js-cdn-assets/)
- [c/side: The Polyfill attack explained](https://cside.com/blog/the-polyfill-attack-explained)
