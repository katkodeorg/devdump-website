# Next.js middleware authorization bypass

Next.js used an internal request header to tell itself that middleware had already run. The server accepted that header from clients too, so one request header could skip any authorization check written in middleware.

## Affected

Self-hosted Next.js apps (next start, output standalone) using middleware for security checks, before 12.3.5, 13.5.9, 14.2.25 and 15.2.3. Vercel, Netlify, Cloudflare Workers and static exports were not affected.

## Story

Next.js is a React web framework. Its **middleware** runs before a request reaches a page or API route, and a common pattern is to check the session cookie there and redirect anyone who is not logged in. Researchers Rachid Allam (zhero) and Yasser Allam (inzo_) were reading old Next.js source and noticed that middleware could be told to step aside.

They reported it through GitHub on 27 February 2025, first describing only the 12.x line, then on 1 March explaining that all versions were affected. Vercel's postmortem is candid about what followed: the first report looked like an old-version issue, so it got lower priority; Vercel's security team began investigating on 5 March, and only on 14 March did it raise the report to the Next.js team, which confirmed it. A fix was merged on 17 March and shipped in 14.2.25 and 15.2.3, the advisory went public on 21 March, and backports to 13.5.9 and 12.3.5 followed on 22 and 23 March after community feedback.

The bug was simple to understand and to use, which made it a lesson in two things at once: never let clients set a header that your framework trusts, and do not make middleware the only place authorization happens. Vercel itself says it does not recommend middleware as the sole method of protecting routes.

## How it worked

Middleware in Next.js can make its own `fetch` calls back into the same app. Those calls would run the middleware again, so to avoid infinite recursion Next.js added an internal header, `x-middleware-subrequest`, listing the middleware that had already run for this chain. Before running middleware, the server read the header, split it on colons and counted how often the current middleware's name appeared. In 15.x, if the count reached `MAX_RECURSION_DEPTH` (5), the server skipped the middleware and let the request continue as if middleware had said "next".

The header was meant to be set only by Next.js itself, but the server never checked where it came from. Next.js already stripped a list of other internal headers from external requests; this one was not on the list. Because the values the server compared against were predictable, a client could forge the header so the request looked like a deep internal call, and the server would skip the middleware entirely: no session check, no redirect, no security headers set there.

The Next.js advisory states the impact plainly: authorization checks can be bypassed if they occur in middleware. GitHub, the CVE numbering authority, assigns CWE-285 (improper authorization) and scores it 9.1; NVD adds CWE-863 (incorrect authorization). Older versions had the same flaw with slightly different header logic, back to at least 11.1.4 according to the researchers.

## Timeline

- 2025-02-27: Rachid Allam and Yasser Allam report the bug through GitHub private reporting, describing it in Next.js 12.x.
- 2025-03-01: A second email extends the affected scope to recent versions; triage is delayed.
- 2025-03-14: Vercel's security team escalates the report and the Next.js team confirms it is valid.
- 2025-03-17: The fix (PR 77201) is merged and Next.js 14.2.25 ships; 15.2.3 follows early on 18 March UTC.
- 2025-03-21: CVE-2025-29927 and the GitHub advisory are made public.
- 2025-03-22: Next.js 13.5.9 is released as a backport, an exception to the new long-term support policy.
- 2025-03-23: Next.js 12.3.5 backport is released.
- 2025-03-25: Vercel publishes its postmortem and plans a partner mailing list and documented internal headers.

## Impact

Any self-hosted Next.js app that relied on middleware alone for authentication or authorization was exposed: protected pages and API routes could be reached without a valid session. The researchers also describe bypassing a content security policy set in middleware, and a cache-poisoning denial of service where skipping a locale rewrite made a CDN cache an error page.

Apps where middleware only did cosmetic work were not at risk, and apps that checked authorization again in the route or data layer were protected by that second check. Datadog Security Labs reported a relatively low number of in-the-wild scans in the days after disclosure, and found that most payloads it saw were normal activity rather than attacks. The disclosure itself became a case study: Vercel acknowledged it should have told other hosting providers and auth partners sooner.

## Fix

Upgrade to Next.js 15.2.3, 14.2.25, 13.5.9 or 12.3.5. The patch adds a random per-process id to genuine middleware subrequests and removes `x-middleware-subrequest` from any request that does not carry it.

If an upgrade is not possible, the advisory's workaround is to stop external requests that contain the `x-middleware-subrequest` header from reaching the Next.js server, for example in a reverse proxy, load balancer or WAF. The researchers note that Cloudflare offered a WAF rule for it, later made opt-in because of false positives. The lasting fix is architectural: Vercel recommends against middleware as the sole protection for routes, so check the session again in server components, route handlers or the data access layer.

## Detection

Exposure was a version check plus a design question: is the app self-hosted with a server runtime, and does middleware make security decisions that nothing later repeats? Static exports and platforms that run routing separately were not affected.

For attempts, look in proxy or WAF logs for external requests carrying `x-middleware-subrequest`. Datadog notes the header also appears in legitimate traffic, from hosting platform edge functions and from middleware's own recursive fetches with the Next.js middleware user agent, so the signal is the header arriving from outside clients with values that name middleware files. Successful bypass shows up as protected routes served with 200 to requests that have no valid session.

## Lessons

- Any header a client can send is input. Internal control headers must be stripped at the edge or authenticated, never trusted by name.
- If you keep an allow or deny list of internal headers, every new internal header needs to be added to it. Prefer a design that fails closed.
- Do not make one layer the only authorization check. Verify the session where data is read as well as in middleware.
- Triage by impact, not by the version in the first report: an old-version bug can turn out to affect current releases.

## Sources

- [GitHub advisory GHSA-f82v-jwr5-mffw: authorization bypass in Next.js middleware](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw)
- [NVD: CVE-2025-29927](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
- [Next.js fix commit: Update middleware request header (PR 77201)](https://github.com/vercel/next.js/commit/52a078da3884efe6501613c7834a3d02a91676d2)
- [Vercel (Ty Sbano): Postmortem on Next.js Middleware bypass](https://vercel.com/blog/postmortem-on-next-js-middleware-bypass)
- [Rachid Allam and Yasser Allam: Next.js and the corrupt middleware](https://zhero-web-sec.github.io/research-and-things/nextjs-and-the-corrupt-middleware)
- [Datadog Security Labs: Understanding CVE-2025-29927](https://securitylabs.datadoghq.com/articles/nextjs-middleware-auth-bypass/)
