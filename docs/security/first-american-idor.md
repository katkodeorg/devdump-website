# First American Financial document exposure (2019)

First American's document-sharing site served any record to anyone with a link, and document numbers were sequential. Changing one digit showed someone else's mortgage papers: about 885 million files back to 2003, with no login.

## Affected

First American Title Insurance Company's EaglePro document-sharing application (firstam.com), holding title and settlement documents from 2003 to 2019.

## Story

First American Financial is a large US title insurance and settlement company. Buyers, sellers and agents in a property deal receive links to documents through its EaglePro application. In May 2019, real estate developer Ben Shoval noticed that by changing a single digit in the link to a document of their own they could see other people's documents, and after getting little response from the company, Shoval contacted Brian Krebs.

KrebsOnSecurity confirmed it and published on 24 May 2019: the site exposed approximately 885 million files, the earliest from 2003, including bank account numbers and statements, mortgage and tax records, Social Security numbers, wire transaction receipts and driver's licence images. No authentication was required. First American disabled the site that afternoon and called it a design defect in an application.

The regulatory findings made it a governance case as well as a coding one. New York's Department of Financial Services (DFS) found the flaw was introduced in a software update in May 2014 and that First American's own penetration test had found it in December 2018, yet it stayed open for six more months. The SEC found that security staff had known for months while senior executives were unaware. The case brought DFS's first cybersecurity enforcement action, a USD 487,616 SEC penalty in 2021 and a USD 1 million DFS penalty in 2023.

## How it worked

This is an **insecure direct object reference (IDOR)**, which OWASP now calls **broken object level authorization**: the server uses an identifier supplied by the client to pick a record, and never checks that the requester is allowed to see that record.

EaglePro gave each document a number, and the link sent to a customer contained it. Krebs found the numbers were nine digits and appeared to be issued sequentially: the earliest available referenced a 2003 transaction, and stepping the number up or down from a recent link returned other customers' records from around the same date and time. DFS's 2023 announcement describes the core failure: anyone in possession of the link could access the application without authentication and view not only their own documents but those of unrelated transactions.

Two design choices combined. The link itself was treated as the credential, so there was no login and no per-document permission check. And the identifier was predictable, so one valid link revealed how to find every other document. OWASP's guidance addresses both: check authorization for every request that uses a client-supplied ID to fetch a record, and prefer random, unpredictable IDs. Unpredictable IDs alone are not authorization, but they stop one link from unlocking the whole set.

## Timeline

- 2014-05: The vulnerability is introduced during an application software update, according to DFS.
- 2018-12: First American's own penetration test finds the flaw; DFS later finds it was not remedied promptly.
- 2019-05-24: KrebsOnSecurity reports about 885 million exposed records; First American disables the site the same afternoon.
- 2019-08: First American says a third-party investigation found 32 consumers whose data was likely accessed without authorization.
- 2020-07-22: New York DFS files its first cybersecurity enforcement action, charging violations of six provisions of its Cybersecurity Regulation.
- 2021-06-15: The SEC settles charges over disclosure controls failures; First American pays USD 487,616 without admitting or denying.
- 2023-11-28: DFS announces a USD 1 million penalty and remedial measures under 23 NYCRR Part 500.

## Impact

The exposed files covered 16 years of real estate deals: bank account numbers and statements, mortgage and tax records, Social Security numbers, wire transaction receipts and driver's licence images. DFS said hundreds of millions of documents were exposed, millions of which held consumers' sensitive personal information.

How many were actually taken is uncertain. First American said a third-party review found 32 consumers whose data was likely accessed without authorization. DFS found the company's forensic review relied only on web logs from June 2018 onward, and that in those 11 months more than 350,000 documents were accessed by bots or scrapers. Krebs warned that such data is ideal material for business email compromise scams that impersonate closing agents to divert wire transfers. First American's stock fell more than 6 percent the day after the story.

## Fix

First American shut down external access to the application on the day of the report. The durable fix for this bug class is an authorization check on every object request: confirm that the authenticated user is entitled to that specific document, not just that they hold a valid link. OWASP also recommends random, unpredictable record IDs and tests that fail the build if object-level authorization breaks.

The regulators focused on process. DFS found the vulnerability was known from an internal penetration test in December 2018 but not remedied, that the company reviewed only 10 of the millions of exposed documents when assessing it, and later cited failures in governance and classification, access controls, identity management and risk assessment. The SEC found that information about the vulnerability never reached the executives responsible for disclosure.

## Detection

The bug was found three times: by First American's own penetration test in December 2018, by a customer who edited a link in May 2019, and by the journalist who confirmed it. It is easy to test for: request an object you do not own, using an ID taken from your own session, and see if the server returns it.

Operationally, BOLA abuse looks like one client or a few addresses fetching many sequential or adjacent IDs, or fetching objects unrelated to their own account. DFS's finding that more than 350,000 documents were pulled by bots shows that this pattern was present in the logs. Log retention matters too: First American could not determine access before June 2018 because older web logs were not available.

## Lessons

- Authorize every object, every time: check that this user may access this record, not just that they reached the endpoint.
- A link is not a credential. If links grant access, they must be unguessable, scoped and expiring, and backed by a real check.
- Sequential IDs turn one leak into all of them. Use random identifiers, but never as a substitute for authorization.
- A finding from your own penetration test is a known vulnerability. Track it to closure and escalate it to the people who own disclosure.
- Keep access logs long enough to answer "who downloaded what" after the fact.

## Sources

- [KrebsOnSecurity: First American Financial Corp. leaked hundreds of millions of title insurance records](https://krebsonsecurity.com/2019/05/first-american-financial-corp-leaked-hundreds-of-millions-of-title-insurance-records/)
- [KrebsOnSecurity: NY charges First American Financial for massive data leak](https://krebsonsecurity.com/2020/07/ny-charges-first-american-financial-for-massive-data-leak/)
- [NY DFS: Statement of charges against First American Title Insurance Company (July 2020)](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202007221)
- [NY DFS: USD 1 million penalty against First American Title Insurance Company (November 2023)](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr202311281)
- [SEC: First American charged over disclosure controls failures (June 2021)](https://www.sec.gov/newsroom/press-releases/2021-102)
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
