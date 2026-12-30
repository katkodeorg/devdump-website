# Constraint satisfaction: hard filters, then soft scoring

Split a search into must-haves as non-scoring filters and preferences as weighted decay scores, put text relevance on the same scale, relax when results run out, and enforce list-wide rules by re-ranking.

Search and retrieval · Core · 8 lessons · about 125 minutes · https://devdump.katkode.com/courses/constraint-ranking

Why it matters: Soft scoring is built from ranking features.

Prerequisites: [Feature engineering for ranking](https://devdump.katkode.com/courses/ranking-features.md)

## What you will learn

- Explain why must-haves belong in filters and preferences in a score, using the CSP split of hard and preference constraints
- Predict how Elasticsearch bool clauses (filter, must, should, must_not) affect matching, scoring and caching
- Trace how filters intersect and get cached, and choose post_filter for facets and pre-filtering for vector search
- Compute gauss, exp and linear decay scores from origin, offset, scale and decay, and spot the missing-field trap
- Build a weighted function_score ranking and explain how phased ranking in Vespa and LinkedIn Recruiter applies it
- Combine unbounded BM25 with bounded preferences using saturation, script_score or a learned model
- Design a relaxation ladder for too few results and compare it with dominant weights
- Apply list-wide rules: caps with collapse, diversity with MMR and minimum representation with DetGreedy

## Lesson 1: Must-haves and nice-to-haves need different machinery

A recruiter is hiring a senior backend engineer for a hybrid role at a New York office. Some requirements are **must-haves**: the candidate must be authorized to work in the US, and must know Go. Others are **nice-to-haves**: living close to the office, having been active on the platform recently, knowing Kubernetes, and having 8 or more years of experience. In this course the must-haves are called **hard constraints** and the nice-to-haves **soft constraints**.

The search engine has to return a ranked list. The question of this course is how to turn these two kinds of requirement into one query that behaves the way the recruiter expects.

Here is a toy pool of 10 candidates that we will use in every lesson. Each row is one fact about each candidate (1 means yes, 0 means no). Distances are kilometers from the office; activity is days since the candidate was last active.

The numbers are invented for teaching, but every score computed from them later in the course is computed exactly with the formulas of Elasticsearch, a widely used search engine. It stores records called **documents** (here, one per candidate profile) and returns the ones that match a query, ranked by a score.

**Animation: The toy candidate pool and its two hard constraints**
1. Ten candidates. Ines has no location on their profile (shown as ?). Hold on to that: missing values will matter in lesson 4.
2. Check the first hard constraint. Chen and Jon are not authorized to work in the US, so no amount of other strengths can make them a valid answer.
3. Check the second hard constraint. Dara and Hugo do not know Go. Dara is otherwise a superb match: close, active, Kubernetes, 10 years.
4. Six candidates survive both checks: Ana, Ben, Eli, Femi, Gita and Ines. This is the feasible set. Ranking only ever happens inside it.

There are two tempting shortcuts, and both fail.

1. **Score everything.** Give each requirement a weight and add the points, including the must-haves. Then a candidate who is strong on many preferences can outscore a candidate who meets every requirement.
2. **Filter everything.** Treat every requirement as a yes or no test. Then the list is either empty (nobody satisfies all of them) or unordered, because a yes or no test gives every survivor the same standing.

**Predict:** Score everything: suppose work authorization and Go each add 2 points, and the preferences add up to at most 7.5 points (the weighted soft score you will build in lesson 5). Ana scores 11.5. Who do you expect in places 2 and 3?

*Answer:* Chen and Dara, tied at 9.5. Chen is not authorized to work in the US and Dara does not know Go, but each is perfect on every preference (7.5 points) and gets 2 points from the one hard requirement they do meet. Ines, the best *feasible* candidate after Ana, sits at 8.99. A weighted sum cannot express "never": it only says "usually worse".

**Animation: Scoring everything lets infeasible candidates rise**
1. One weighted sum over all requirements, with 2 points each for work authorization and Go. Scores are the lesson 5 soft score plus 2 points for each must-have the candidate meets.
2. Red bars break a must-have. Chen and Dara take places 2 and 3. Hugo and Jon land last only because their preference scores happen to be low.

Constraint satisfaction gives the right vocabulary. A **constraint satisfaction problem** (CSP) has variables, a domain of values for each, and constraints; a solution is an assignment that satisfies *every* constraint ([CS188 notes on CSPs](https://inst.eecs.berkeley.edu/~cs188/textbook/csp/csps.html), from Berkeley's introductory AI course). Russell and Norvig's textbook *Artificial Intelligence: A Modern Approach* adds **preference constraints**: rules that say which valid solutions are better, without making any solution invalid. A CSP with preferences becomes a **constraint optimization problem** (COP): the goal is no longer any assignment that satisfies the hard constraints, but the one among them that best satisfies the preferences (a weighted CSP gives each soft constraint a cost and minimizes the total; constraint hierarchies instead rank constraints by strength, and a stronger level always takes priority).

Search maps onto this directly. **Hard constraints** decide membership in the feasible set. **Soft constraints** (preferences) become a score that orders the feasible set.

$$
\text{results} = \operatorname{sort}_{\downarrow s}\{\, d : h_1(d) \wedge \dots \wedge h_m(d) \,\},\quad s(d) = \sum_j w_j\, f_j(d)
$$
*In words: the results are the documents d that pass every hard test h_1 to h_m, sorted by soft score s(d), highest first. Each soft feature f_j is scaled to a comparable range, multiplied by its weight w_j, and summed only for the survivors.*

> **key:** Hard constraints decide **who is in**; soft constraints decide **the order**. Never let a preference buy its way past a requirement, and never let a preference silently remove someone.

**Animation: The shape of a constrained ranking pipeline**
1. The query and the index meet at the hard filters, which output the feasible set: 6 of our 10 candidates.
2. Only the feasible set is scored by soft preferences (lessons 4 to 6).
3. Some rules apply to the list as a whole, such as a representation requirement in the top results. They run after scoring (lesson 8).
4. If the filters leave too few candidates, the system relaxes a constraint and asks again, and says so to the user (lesson 7).

**Quiz:** A product team wants "must be authorized to work in the US" to be strongly preferred, so they give it a weight of 50 in a weighted sum where other features add at most 7.5. What is still wrong?
A. Nothing: a weight of 50 is equivalent to a filter
B. Unauthorized candidates still appear in the list whenever there are not enough authorized ones above them to push them off the page
C. The weight is too small; it must be infinite to be correct
D. Weighted sums cannot handle boolean features

*Answer:* B. Unauthorized candidates still appear in the list whenever there are not enough authorized ones above them to push them off the page. A large weight makes the ordering lexicographic: sorted by authorization first, and by everything else only within each group, like dictionary order. Every authorized candidate outranks every unauthorized one, but it does not remove anyone. With few authorized matches, unauthorized candidates fill the remaining slots. That is exactly the right behavior for a relaxable preference (lesson 7) and exactly the wrong one for a legal requirement.

**Quiz:** Which requirement is the best candidate for a soft constraint rather than a hard filter?
A. Candidate has the security clearance the contract legally requires
B. Candidate has not opted out of being contacted by recruiters
C. Candidate profile is in the recruiter's licensed country
D. Candidate lives within commuting distance of the office

*Answer:* D. Candidate lives within commuting distance of the office. Distance is a matter of degree: 12 km is a bit worse than 3 km, not a disqualification. Legal, contractual and consent rules are binary and must never be traded for other strengths, so they belong in hard filters.

## Lesson 2: Elasticsearch bool: filter context versus query context

Elasticsearch (and OpenSearch, the fork that Amazon Web Services made of it in 2021 after a license change) expresses this split with the `bool` query, which has four clause types ([Elasticsearch bool docs](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-bool-query)):

- `must`: the document must match, and the clause **adds to the score**.
- `filter`: the document must match, but the clause's score **is ignored**.
- `should`: optional matches that **add to the score**.
- `must_not`: the document must not match; scoring is ignored.

The docs say the bool query takes a "more-matches-is-better" approach: the scores of every matching `must` and `should` clause are added together to form `_score`, the relevance score attached to each hit, which results are sorted by.

`filter` and `must_not` run in **filter context**. A filter answers a yes or no question, does no score calculation, and Elasticsearch automatically caches frequently used filters, so they run faster and use less CPU than scored queries ([query and filter context](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-filter-context)). The docs recommend filters for structured fields: keywords (exact strings such as a skill tag, matched whole rather than as free text), numbers, dates, booleans and geo points (latitude and longitude pairs). Search interfaces expose such fields as **facets**: lists of values (location, skill, industry) that the user clicks to narrow the results. `must` and `should` run in **query context** and their results are not cached. Lesson 3 shows what the cache stores and why filters are cheap.

That makes `filter` the natural home for hard constraints and `should` the natural home for preferences; Solr draws the same line between its scored `q` parameter and its `fq` filter queries, which do not affect the score and are cached separately.

```
GET candidates/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "work_auth": "US" } },
        { "term": { "skills": "go" } }
      ],
      "should": [
        { "constant_score": {
            "filter": { "term": { "skills": "kubernetes" } },
            "boost": 1.5 } },
        { "constant_score": {
            "filter": { "range": { "years": { "gte": 8 } } },
            "boost": 1.0 } }
      ]
    }
  }
}
```
*Hard constraints in filter, preferences in should. A constant_score clause wraps a filter and gives every match the same score, its boost (1.0 if none is set), so a matching preference adds exactly that many points.*

Two details from the docs decide how this query behaves:

1. **minimum_should_match default.** If the bool query has at least one `should` clause and no `must` or `filter` clause, the default is 1. Otherwise it is 0. Our query has filters, so the should clauses are purely optional: they reorder, they never exclude.
2. **Filter-only scores are zero.** A bool query with only `filter` clauses returns every match with `_score` 0. Adding `must: match_all` (a query that matches every document) or wrapping the filter in `constant_score` gives every match 1.0 instead.

**Animation: What each clause contributes to _score**
1. The filter clauses admit the six feasible candidates. With only filters, every hit gets _score 0: the list has no meaningful order.
2. Add the Kubernetes should clause (boost 1.5). Ana, Eli and Gita gain 1.5 points each. Nobody is removed.
3. Add the 8+ years clause (boost 1.0). Scores of matching should clauses are summed: Ana now has 2.5 and Femi 1.0.
4. The result has ties: Eli and Gita at 1.5, Ines and Ben at 0. Yes or no preferences cannot tell a 3 km commute from an 18 km one. Lesson 4 fixes that.

> **warn:** A `should` clause is not an OR filter when the query also has a `filter` or `must` clause, because minimum_should_match then defaults to 0. Putting a hard requirement in `should` silently turns it into a mere preference. Set `minimum_should_match` explicitly if you need at least one of several options to match.

OpenSearch documents the same semantics: `filter` is a logical AND that does not affect the score and whose results are generally cached, `must_not` is excluded from scoring, and the minimum_should_match default is 0 when a `must` or `filter` clause is present ([OpenSearch bool docs](https://docs.opensearch.org/latest/query-dsl/compound/bool/)).

**Quiz:** An engineer writes `bool: { filter: [work_auth US], should: [skills go, skills rust] }` meaning "authorized AND (Go OR Rust)". What does the query actually return?
A. Authorized candidates who know Go or Rust
B. Authorized candidates, with Go and Rust only raising the score; candidates with neither are still returned
C. Nothing, because should requires all clauses to match
D. Candidates who know Go or Rust, whether authorized or not

*Answer:* B. Authorized candidates, with Go and Rust only raising the score; candidates with neither are still returned. Because a filter clause is present, minimum_should_match defaults to 0 and the should clauses are optional. Fix it with "minimum_should_match": 1, or move a nested bool with the two should clauses into the filter list.

**Quiz:** A recruiter types the free-text phrase `distributed systems` and also selects the facet location = New York. Where should each go?
A. Both in filter, for caching
B. Both in must, so both affect the score
C. The phrase in must (its text relevance should rank results), the location facet in filter
D. The phrase in filter, the location in should

*Answer:* C. The phrase in must (its text relevance should rank results), the location facet in filter. Text relevance is graded, so the phrase belongs in query context, where BM25 (the text relevance score from the ranking features course, built from how often the query terms occur, how rare they are, and field length) contributes to the score. A selected facet is a yes or no requirement on a structured field: filter context and no scoring work (a term filter is already a fast postings iterator, lesson 3).

## Lesson 3: How hard filters execute: caching, facets and filtered vector search

Lesson 2 claimed that filters are cheap and cached. This lesson shows why, and where filters go wrong.

Start tiny. The recruiter clicks the facet skills = kubernetes, so the query now has three hard filters: US work authorization, Go and Kubernetes. Number the ten candidates in table order, Ana 0 to Jon 9. For each filter the engine can list the matching numbers in increasing order: authorization matches 0, 1, 3, 4, 5, 6, 7, 8; Go matches 0, 1, 2, 4, 5, 6, 8, 9; Kubernetes matches 0, 3, 4, 6. The answer is the numbers that appear in all three lists.

Those numbers are **doc IDs**. Elasticsearch stores each index in Lucene, the search library underneath it, as a set of **segments**: immutable mini-indexes, each numbering its own documents from 0. For every term in every field a segment keeps a **postings list**, the sorted doc IDs that contain the term. A term filter is just an iterator over one postings list.

Lucene intersects several iterators in `ConjunctionDISI` ([source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/ConjunctionDISI.java)). It sorts them by **cost**, an estimate of how many documents each will return, so the sparsest one leads. The lead proposes a doc ID; every other iterator is asked to `advance` to the first doc ID at or after it. If one jumps past, the lead advances to that new ID and the round restarts. This back-and-forth skipping is often called a leapfrog intersection.

**Animation: Intersecting three filters by leapfrogging doc IDs**
1. Three sorted doc-ID lists. Kubernetes has the fewest entries (cost 4 against 8 and 8), so it leads and the other two only ever skip forward to where it points.
2. The lead proposes 0 (Ana). Authorization and Go both advance to 0: all three agree, so doc 0 is a match.
3. The lead proposes 3 (Dara). Authorization has 3, but Go has no 3 and its advance lands on 4. Go jumped past, so the lead must advance to at least 4.
4. The lead lands on 4 (Eli). Authorization advances to 4, Go is already there: match. Docs 1 and 2 were never examined by the lead at all.
5. The lead proposes 6 (Gita): both others reach 6, match. The lead is exhausted, so the search stops; docs 7 to 9 are skipped entirely. Result: Ana, Eli, Gita.

> **key:** The cost of a conjunction is driven by its **most selective** clause, not by the size of the index. Adding a selective hard filter usually makes a query faster, because the lead has fewer doc IDs to propose.

Caching works one level up. A filter's result for one segment is just a set of doc IDs, independent of any score, so it can be stored and reused by the next query that contains the same filter. Lucene's `LRUQueryCache` stores the set as a bitset (one bit per document in the segment) when at least 1% of the segment matches, and as a compressed `RoaringDocIdSet` when the set is sparser ([source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/LRUQueryCache.java)). A cached set is then intersected with the rest of the query like any other iterator.

Scored clauses are not cached this way: Lucene only consults the query cache when no scores are needed, because a scoring clause must also produce a score for each document, computed from term statistics, not just membership.

Not every filter is cached. The [Elasticsearch node query cache docs](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/node-query-cache-settings) say only filter-context results are cached, per segment, and only in segments with at least 10,000 documents that also hold at least 3% of the shard's documents. Term queries are never cached. Lucene's `UsageTrackingQueryCachingPolicy` explains why: they are "already plenty fast", since a postings list is already a doc-ID iterator ([source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/UsageTrackingQueryCachingPolicy.java)). It tracks the last 256 filters and caches a costly one, such as a Lucene point range query on a number or date, after 2 uses, a bool after 4 and other filters after 5. The cache is LRU (least recently used results are evicted first), defaults to 10% of the heap, and merging segments invalidates cached entries.

So the two term filters in our query are never cached, and need not be. A `years >= 8` range filter, if it were hard, is the kind that would be.

Facets add a second twist. A facet panel shows a count next to every value, computed with an aggregation over the matching documents. If the recruiter's kubernetes click goes into the bool `filter`, the aggregation only sees Kubernetes users: no count can grow, and here postgres, java and react drop to 0 and vanish from the panel, so the recruiter cannot see what switching would give.

`post_filter` fixes this. The [filter search results docs](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/filter-search-results) say the hits are filtered after the aggregations are calculated, and that a post filter has no impact on the aggregation results. Hard constraints that should shape the counts (authorization, Go) stay in the query; the facet the user is clicking moves to `post_filter`.

```
GET candidates/_search
{
  "query": { "bool": { "filter": [
      { "term": { "work_auth": "US" } },
      { "term": { "skills": "go" } } ] } },
  "aggs": { "skills": { "terms": { "field": "skills" } } },
  "post_filter": { "term": { "skills": "kubernetes" } }
}
```
*The aggregation counts skills over the six feasible candidates; only the hits are narrowed to Kubernetes users.*

**Animation: Skill facet counts: kubernetes in filter versus post_filter**
1. No facet selected: skill counts over the six feasible candidates (invented: Ana and Eli have go, kubernetes, kafka; Gita go, kubernetes, terraform; Ines go, postgres; Femi go, postgres, java; Ben go, react).
2. kubernetes in the bool filter: the aggregation only sees Ana, Eli and Gita. postgres, java and react drop to 0, so the panel can no longer offer them.
3. kubernetes as post_filter: the hits are still Ana, Eli and Gita, but the counts are computed before the post filter, so every value keeps its full count.

The place filters most often go wrong today is **filtered vector search**: nearest-neighbor retrieval over embeddings plus a metadata condition. An approximate nearest-neighbor index, such as an HNSW graph that the search walks greedily toward the query vector, returns a fixed number of nearest candidates, so the order of filtering matters.

In Elasticsearch's [knn query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-knn-query), the `filter` parameter is a pre-filter: it is applied *during* the approximate search, so the search keeps looking until it finds k matching documents (each shard gathers `num_candidates` matching candidates and keeps the best). All other filters in the query, such as a bool `filter` wrapped around the knn clause, are post-filters: they remove hits after the approximate search has already picked its candidates, so fewer than k can come back.

**Predict:** An index holds 1,000 vectors. A filter keeps 2% of them, unrelated to similarity. You take the 10 nearest neighbors and then apply the filter. About how many hits do you expect?

*Answer:* About 0.2: each of the 10 passes with probability 0.02, so the expected count is 10 x 0.02. A simulation over 500 random queries averaged 0.206 hits, and 406 of the 500 queries (81%) returned **nothing**, even though about 20 matching vectors exist on average (24 in the query below). Pre-filtering returns 10.

**Animation: One query from the simulation: post-filter versus pre-filter**
1. The approximate search returns its 10 nearest vectors out of 1,000. In this query 24 vectors pass the filter.
2. Post-filter: only #921 passes. The page that should hold 10 results holds 1.
3. Pre-filter: the search only accepts passing vectors, so it returns 10. Their overall similarity ranks are 9, 115, 122, 138, 232, 234, 249, 336, 375 and 448.

Engines also choose the strategy by **selectivity**, the fraction of documents that pass: Lucene, under Elasticsearch, switches to an exact scan of the matching documents when the filter is very selective, or when the graph walk visits more vectors than pass the filter. Vespa pre-filters by default, and when its estimate of the filter's hit ratio falls below `approximateThreshold` (default 0.02) it abandons the graph and runs an exact nearest-neighbor search over the matches ([Vespa nearest neighbor guide](https://docs.vespa.ai/en/querying/nearest-neighbor-search-guide.html)). Very selective filters also break graph search itself, which is what ACORN, a predicate-agnostic filtered HNSW by [Patel, Kraft, Guestrin and Zaharia](https://arxiv.org/abs/2403.04871) (2024), addresses.

This course stops here. The *Pre-filtering vs post-filtering with metadata* course works through the math and the planners, and *Filtered ANN (ACORN)* builds ACORN.

**Quiz:** A shop's facet panel shows brand counts. A user selects brand = Acme, and the panel then lists only Acme with its count. What should the brand facet's own filter do?
A. Move into must, so it adds to the score
B. Stay in the bool filter, because cached filters make the counts correct
C. Be dropped: facets should never filter hits
D. Be applied as a post_filter, so the brand aggregation counts are computed without it while the hits are still narrowed

*Answer:* D. Be applied as a post_filter, so the brand aggregation counts are computed without it while the hits are still narrowed. A facet's counts answer "what would I get if I picked this value instead", so they must ignore that facet's own selection. post_filter narrows the hits after aggregations run. The other hard constraints still belong in the query, because they should shape every count.

**Quiz:** A query has three filters matching 40%, 30% and 0.1% of a segment's documents. Roughly what bounds the number of doc IDs the conjunction's lead proposes?
A. The 0.1% filter, because the iterators are sorted by cost and the sparsest one leads
B. The 40% filter, because the widest filter is always scanned in full
C. The total number of documents, because every document is checked
D. The sum of the three match counts

*Answer:* A. The 0.1% filter, because the iterators are sorted by cost and the sparsest one leads. ConjunctionDISI sorts iterators by cost so the cheapest leads. Every candidate starts as a doc ID from the lead, and the other iterators only advance to it. A selective filter therefore makes the whole conjunction cheap.

## Lesson 4: Decay functions turn distance and recency into smooth scores

Preferences such as "close to the office" and "recently active" are about *how far* a value is from an ideal. A range filter draws a box: 24.9 km passes, 25.1 km fails. The Elasticsearch docs describe decay functions as "similar to a range query, but with smooth edges instead of boxes" ([function_score docs](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-function-score-query)).

A decay function works on a numeric, date or geo point field and takes four parameters:

- `origin`: the ideal value (the office location, or `now` for dates, which is the default for date fields).
- `offset`: a distance around the origin that still scores a full 1.0. Default 0.
- `scale`: the distance beyond the offset at which the score has fallen to `decay`.
- `decay`: the score at distance `scale`. Default 0.5.

Write $d = \max(0, |v - \text{origin}| - \text{offset})$ for how far a value $v$ is outside the full-score zone (this $d$ is a distance, not the document $d$ of lesson 1). Elasticsearch offers three shapes: **gauss** (a Gaussian, the bell curve of the normal distribution, whose width is set by $\sigma$), **exp** (exponential) and **linear**. The formulas are copied from the docs; each one picks its constant so that the score equals `decay` when $d$ equals `scale`.

$$
\text{gauss: } e^{-d^2/(2\sigma^2)},\ \sigma^2=\frac{-\text{scale}^2}{2\ln \text{decay}} \qquad \text{exp: } e^{\lambda d},\ \lambda=\frac{\ln \text{decay}}{\text{scale}} \qquad \text{linear: } \max\!\left(\frac{s-d}{s},0\right),\ s=\frac{\text{scale}}{1-\text{decay}}
$$
*Elasticsearch decay functions, from the function_score reference. Gauss is e to the minus d squared over 2 sigma squared; exp is e to the lambda d; linear is s minus d over s, floored at 0. The constants sigma squared, lambda and s are set from scale and decay.*

Each constant comes from solving that one requirement. For gauss, set $e^{-\text{scale}^2/(2\sigma^2)}$ equal to decay, take the natural log of both sides and solve: $\sigma^2 = -\text{scale}^2 / (2\ln \text{decay})$. Decay is below 1, so its log is negative and $\sigma^2$ comes out positive. For exp, $e^{\lambda \cdot \text{scale}} = \text{decay}$ gives $\lambda = \ln(\text{decay})/\text{scale}$, a negative rate. For linear, $1 - \text{scale}/s = \text{decay}$ gives $s = \text{scale}/(1-\text{decay})$, the distance at which the line reaches 0.

Substituting the constants gives forms that are easier to compute by hand. For gauss, plugging in $\sigma^2$ turns the exponent $-d^2/(2\sigma^2)$ into $(d/\text{scale})^2$ times $\ln(\text{decay})$, and $e$ raised to a number times $\ln(\text{decay})$ is decay raised to that number. For exp, $\lambda d$ is $d/\text{scale}$ times $\ln(\text{decay})$, so the same step gives decay raised to $d/\text{scale}$. For linear, $(s-d)/s$ is $1 - d/s$, and $1/s$ is $(1-\text{decay})/\text{scale}$. Put $d$ equal to scale into any of them and the score is exactly decay.

- gauss: $\text{decay}^{(d/\text{scale})^2}$
- exp: $\text{decay}^{d/\text{scale}}$
- linear: $\max(0,\ 1 - d \cdot (1-\text{decay})/\text{scale})$

Our distance preference uses gauss with origin at the office, offset 5 km, scale 20 km, decay 0.5. Ben lives 18 km away: $d = 13$, so Ben's score is $0.5^{(13/20)^2} = 0.5^{0.4225} = 0.746$.

**Animation: Three decay shapes with origin 0, offset 5 km, scale 20 km**
1. Gauss alone: flat at 1.0 up to the 5 km offset, a gentle shoulder, then a fast fall. At offset + scale = 25 km it reaches exactly 0.5.
2. All three cross 0.5 at 25 km, because each is calibrated to hit decay at distance scale. They differ in the tails: exp keeps a long tail, linear hits zero.
3. Linear reaches 0 at d = scale / (1 - decay). With decay 0.5 that is twice the scale: 40 km beyond the offset, so 45 km from the office.
4. Raise the offset to 15 km: everyone within 15 km now scores 1.0. Offset is how you say "anything under this is equally good".
5. Lower decay to 0.25 with the original offset: the score at 25 km is now 0.25, so the same scale expresses a stricter preference.

**Animation: Decay scores for the six feasible candidates**
1. Distance: gauss with offset 5 km, scale 20 km, decay 0.5. Ana (3 km) is inside the offset and scores 1. Gita at 60 km scores 0.005.
2. Ines has no location. The docs say that if the field is missing, the decay function returns 1, so Ines gets a perfect distance score.
3. Recency: gauss on the last-active date with origin now, offset 7 days, scale 30 days, decay 0.5. Ben (40 days) drops to 0.432.
4. Femi was last active 120 days ago: d = 113 days, so gauss gives 0.5 raised to (113/30) squared, about 0.00005. Rounded, zero.

> **warn:** A missing field scores **1**, the best possible decay value, in both Elasticsearch and OpenSearch. Profiles with no location beat everyone who lives a few kilometers away. Decide explicitly: require the field with an `exists` filter (it keeps only documents that have a value in that field), index a default value, or accept the behavior on purpose.

**Predict:** Femi is 113 days past the recency offset (scale 30, decay 0.5). Estimate the gauss, exp and linear scores. Which shape keeps an old-but-strong candidate in contention?

*Answer:* Gauss: $0.5^{(113/30)^2} \approx 0.00005$. Exp: $0.5^{113/30} \approx 0.073$. Linear: $1 - 113 \cdot 0.5/30 < 0$, clamped to 0. Only **exp** keeps a long tail. Gauss is gentle near the origin but almost a cliff far away; linear is a hard cutoff in disguise.

**Quiz:** With gauss on distance, offset 5 km, scale 20 km, decay 0.5: what does a candidate 25 km away score, and what does one 4 km away score?
A. 0.5 and 1.0
B. 0.25 and 0.8
C. 0.5 and 0.96
D. 0.0 and 1.0

*Answer:* A. 0.5 and 1.0. At 25 km, d = 25 - 5 = 20 = scale, so the score equals decay, 0.5. At 4 km the candidate is inside the offset, d = 0, so the score is 1.0.

**Quiz:** A job board wants postings older than 60 days to stop getting any freshness credit, with a smooth decline before that. Which decay setup does that directly? (Elasticsearch writes durations such as 30 days as 30d.)
A. gauss with scale 60d
B. exp with scale 30d, decay 0.5
C. linear with origin now, scale 30d, decay 0.5
D. gauss with offset 60d

*Answer:* C. linear with origin now, scale 30d, decay 0.5. Linear reaches exactly zero at d = scale / (1 - decay) = 30 / 0.5 = 60 days. Gauss and exp approach zero but never reach it, and an offset of 60 days would give full credit up to 60 days instead of none after it.

## Lesson 5: Weighting soft scores with function_score and phased ranking

Elasticsearch combines several soft signals with `function_score`. It wraps a query (here, our filters) and applies a list of functions. Each function can have its own `filter`, so it applies only to matching documents, and a `weight` that multiplies its output. If `weight` is given with no other function, it simply returns the weight: that is how a yes or no preference becomes a fixed bonus.

Two settings combine the pieces ([function_score docs](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-function-score-query)):

- `score_mode`: how function outputs combine: `multiply` (the default), `sum`, `avg`, `first`, `max` or `min`.
- `boost_mode`: how that result combines with the query score: `multiply` (default), `replace`, `sum`, `avg`, `max` or `min`.

```
GET candidates/_search
{
  "query": {
    "function_score": {
      "query": { "bool": { "filter": [
        { "term": { "work_auth": "US" } },
        { "term": { "skills": "go" } } ] } },
      "functions": [
        { "gauss": { "location": { "origin": "40.75,-73.99",
            "offset": "5km", "scale": "20km", "decay": 0.5 } },
          "weight": 3 },
        { "gauss": { "last_active": { "origin": "now",
            "offset": "7d", "scale": "30d", "decay": 0.5 } },
          "weight": 2 },
        { "filter": { "term": { "skills": "kubernetes" } },
          "weight": 1.5 },
        { "filter": { "range": { "years": { "gte": 8 } } },
          "weight": 1 }
      ],
      "score_mode": "sum",
      "boost_mode": "replace"
    }
  }
}
```
*Hard constraints as non-scoring filters; four weighted soft functions summed. Our toy pool uses precomputed distances in place of geo math.*

$$
s(d) = 3\,g_{\text{dist}}(d) + 2\,g_{\text{recency}}(d) + 1.5\,[\text{kubernetes}] + 1\,[\text{years} \ge 8]
$$
*Candidate d's soft score: 3 times the gauss distance score, plus 2 times the gauss recency score, plus 1.5 if they know Kubernetes, plus 1 if they have 8+ years. Decay scores lie in [0, 1], so each weight is the most that preference can add: 7.5 in total.*

**Animation: Weighted contribution of each soft feature**
1. Each cell is weight times feature score from lesson 4. Ana is perfect on everything: 7.5, the maximum.
2. Ines is second only because the missing location scored 1, worth the full 3 distance points.
3. Eli and Gita lose distance points (35 km and 60 km) but Kubernetes and recent activity keep them in the middle.
4. Femi is close and senior but inactive for 120 days, so recency contributes nothing. Ben is mediocre on everything and ranks last.

**Animation: Final soft scores, before and after fixing the missing location**
1. Ranking by the sum: Ana 7.5, Ines 4.99, Eli 4.12, Femi 3.95, Gita 3.52, Ben 3.10. Unlike lesson 2, there are no ties.
2. If an unknown location should count as far rather than perfect, Ines loses all 3 distance points and drops from second to last at 1.99.

**Predict:** Suppose we switch `score_mode` from `sum` to `multiply` and drop the two yes or no bonuses. Which candidate collapses most, and why does that matter?

*Answer:* Femi: the recency score is about 0.00005, and a product with a near-zero factor is near zero, however close and senior Femi is. Gita is next (distance factor 0.005). With `multiply`, any one bad feature acts like a veto, which quietly turns soft preferences back into near-hard constraints. `sum` keeps preferences compensatory: strength on one can make up for weakness on another.

Weights are product decisions in this toy. In production they are usually learned: the soft features become inputs to a learning-to-rank model, a model that learns how much each feature should count from labeled examples of good and bad results, as in the previous course on ranking features. The split stays the same.

LinkedIn Recruiter, as described by [Ramanath et al.](https://arxiv.org/abs/1809.06473) (CIKM 2018; CIKM is the ACM Conference on Information and Knowledge Management), first retrieves a candidate set of a few thousand members out of hundreds of millions, using the hard filters from the query and the selected facets (skill, title, industry), on LinkedIn's Galene search platform. A first-pass model scores those, then a second-pass service re-scores them with a gradient boosted tree model (many small decision trees added one after another, each fit to the errors of the ones before, as in the ranking features course) or a deep model and returns the top results.

Here is the smallest version of learning them. Suppose recruiters on earlier searches contacted (label 1) or skipped (label 0) five candidates, each described by the same four soft features. **Logistic regression** models the chance of a contact as $\sigma(w \cdot x + b)$, where $\sigma(z) = 1/(1 + e^{-z})$ squashes any number into (0, 1), and fits the weights $w$ to the labels. Ranking by $w \cdot x$ gives the same order as ranking by the probability, because $\sigma$ only ever increases. The fit below uses scikit-learn's [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) with its defaults, which include an L2 penalty that shrinks weights toward 0.

```
import numpy as np
from sklearn.linear_model import LogisticRegression
# features: distance, recency, kubernetes, 8+ years
X = np.array([[0.95, 0.90, 1, 1], [0.90, 0.10, 0, 1],
              [0.10, 0.95, 1, 0], [0.85, 0.80, 0, 0],
              [0.20, 0.30, 0, 0]])
y = np.array([1, 1, 0, 1, 0])   # 1 = recruiter contacted
m = LogisticRegression().fit(X, y)   # default C=1.0 (L2)
print("weights", m.coef_[0].round(2))
pool = {"Ana": [1, 1, 1, 1], "Ines": [1, .997, 0, 0],
        "Eli": [.21, .993, 1, 0], "Femi": [.985, 0, 0, 1],
        "Gita": [.005, 1, 1, 0], "Ben": [.746, .432, 0, 0]}
s = {n: float(np.dot(x, m.coef_[0])) for n, x in pool.items()}
print(sorted(s, key=s.get, reverse=True))

# output:
# weights [ 0.7   0.02 -0.16  0.55]
# ['Femi', 'Ana', 'Ines', 'Ben', 'Eli', 'Gita']
```
*Five invented labeled candidates, fit with scikit-learn 1.9; the output lines are from an actual run. The six feasible candidates are then ranked by the learned weights.*

Compare the learned weights 0.70, 0.02, -0.16, 0.55 with the hand weights 3, 2, 1.5, 1. They are in log-odds units, so only their ratios matter for ranking. The labels taught that distance and seniority predict a contact. Recency got almost nothing, because one contacted candidate had been inactive. Kubernetes came out slightly negative only because the one Kubernetes user who was far away and junior was skipped. Femi now ranks first and Ana second.

Five labels teach as much noise as signal; real systems fit thousands, usually with pairwise or listwise losses that learn the order directly (the *Learning to rank* course). The split does not change: the model only orders the feasible set.

Vespa (an open-source search and ranking engine that began at Yahoo) makes the same separation explicit. The `where` clause of YQL, Vespa's SQL-like query language, selects documents, and ranking features are computed only for the documents that match it. A **rank profile**, a named set of ranking expressions, then defines a **first-phase** expression, evaluated for every retrieved hit, so it must be cheap (lesson 6 writes one), and an optional **second-phase** expression that re-ranks the best hits: by default the top 100 per content node (a machine that stores one slice of the documents), set with `rerank-count` per node or `total-rerank-count` across nodes ([Vespa phased ranking](https://docs.vespa.ai/en/ranking/phased-ranking.html)). `rank-score-drop-limit` can drop first-phase hits below a score threshold. Vespa's ranking intro builds a recency decay by hand as `pow(decay_const, doc_age_seconds / 3600)` ([ranking intro](https://docs.vespa.ai/en/ranking/ranking-intro.html)): dividing the age in seconds by 3600 gives hours, so each hour multiplies the score by `decay_const`.

**Animation: Filters first, cheap score next, expensive score last**
1. Filters cut the corpus to the feasible set. No scoring work is spent on documents that can never be shown.
2. The first phase scores every match with a cheap expression, such as our weighted decay sum.
3. Only the best N go to the expensive model: Vespa's default is 100 per content node. More work per document as the set shrinks.

**Quiz:** In our function_score query, what is the effect of `"boost_mode": "replace"`?
A. The final score is the combined function score; the wrapped query's score is ignored
B. The filters are replaced by the functions
C. Each function's weight replaces its own output
D. Missing fields are replaced by the origin

*Answer:* A. The final score is the combined function score; the wrapped query's score is ignored. boost_mode decides how the function result combines with the query score; replace uses only the function score. Here the wrapped query is filter-only and scores 0, so the default multiply would make every final score 0.

**Quiz:** Which change keeps the ranking from depending on how many kilometers apart two candidates within 5 km are?
A. Increase the distance weight
B. Use exp instead of gauss
C. It already does not: inside the 5 km offset every candidate scores 1.0
D. Set decay to 0.99

*Answer:* C. It already does not: inside the 5 km offset every candidate scores 1.0. The offset defines a zone around the origin with full score. Ana at 3 km and anyone at 1 km both get 1.0 for distance, which is what "anything within 5 km is fine" means.

**Quiz:** In the fit above, the Kubernetes weight came out at -0.16. What is the most reasonable reading?
A. Recruiters dislike Kubernetes users
B. Logistic regression cannot learn positive weights for 0 or 1 features
C. The L2 penalty flips small weights negative
D. With five labels, the one skipped candidate who had Kubernetes but was far away and junior pulled the weight below 0; it is noise until many more labels confirm it

*Answer:* D. With five labels, the one skipped candidate who had Kubernetes but was far away and junior pulled the weight below 0; it is noise until many more labels confirm it. Kubernetes appears in two training rows, one contacted and one skipped, and the skipped one is also far away and junior. Tiny data cannot separate the features' effects. The L2 penalty here only shrinks the weights: with almost no penalty the Kubernetes weight is still negative.

## Lesson 6: Putting text relevance and preferences on one scale

So far the soft score has ignored what the recruiter typed. Lesson 2's last quiz put a free-text phrase such as `distributed systems` in `must`, where BM25 scores it. Now that score meets the 0 to 7.5 preference score, and the two have to be combined.

Give each candidate an invented one-line headline. Ben's is "distributed systems and distributed payments", Eli's "distributed systems engineer working on distributed storage", Ana's "go engineer for search infrastructure and systems". A `must` match is also a hard requirement: a candidate whose headline has neither word would drop out. All six feasible candidates contain at least one, so the feasible set is unchanged.

BM25 needs collection statistics, which a 10-profile toy cannot supply sensibly. So assume the real index has 100,000 profiles, 2,000 headlines contain *distributed*, 8,000 contain *systems*, and the average headline is 6 words. Scores below use Lucene's BM25 with $k_1 = 1.2$ and $b = 0.75$, ignoring Lucene's lossy one-byte length encoding (the *BM25* course covers both). Per matching term:

$$
\text{idf}(t)\cdot\frac{f}{f + k_1\,(1 - b + b\,\frac{\text{dl}}{\text{avgdl}})},\qquad \text{idf}(t) = \ln\!\Big(1 + \frac{N - n_t + 0.5}{n_t + 0.5}\Big)
$$
*f is how often term t occurs in the headline, dl the headline's length, avgdl the average length, N the number of profiles and n_t how many contain t. The fraction is below 1 (Lucene drops the textbook's k1 + 1 factor, which only rescales every score), so a term adds at most its idf: 3.91 for distributed, 2.53 for systems.*

The two scores live on different scales. The soft score is bounded: at most 7.5 for every query. BM25 has no fixed bound. For this two-word query it is at most 3.91 + 2.53 = 6.44, but each extra query term adds its own idf to the ceiling, and rarer terms have larger idf. Our six candidates score Ben 3.80, Eli 3.41, Ines 2.24, Femi 1.58, Gita 1.23 and Ana 1.07: Ana, the best on every preference, has the weakest headline.

Recall `boost_mode` from lesson 5: it combines the query score with the function score. The default is `multiply`.

**Predict:** Keep the lesson 5 functions but change boost_mode from replace to the default multiply, so the final score is BM25 times the soft score. Ana has soft 7.5 and BM25 1.07; Eli has 4.12 and 3.41. Who ranks higher?

*Answer:* Eli: 3.41 x 4.12 = 14.05 against Ana's 1.07 x 7.5 = 8.06. Under multiply the order is Eli, Ben, Ines, Ana, Femi, Gita, so Ana falls from first to fourth. A product rewards ratios: a headline that is 3 times weaker cancels preferences that are 1.8 times stronger. With `sum` Ana stays first at 8.57, because the soft scores spread over 4.4 points (3.10 to 7.50) and BM25 only over 2.7.

**Animation: One query, five ways to combine text and preferences**
1. BM25 for distributed systems alone. Ben and Eli lead on text; Ana is last.
2. The soft score alone (lesson 5): Ana 7.5 leads. This is boost_mode replace, which ignores the text entirely.
3. boost_mode multiply: Eli 14.05, Ben 11.77, Ines 11.15, Ana 8.06. Ana's weak headline acts almost like a veto.
4. boost_mode sum: Ana 8.57, Eli 7.53, Ines 7.23, Ben 6.90. Whichever score has the wider spread decides, and for this query that is the soft score.
5. Saturated sum, 4 x BM25 / (BM25 + 2) plus the soft score: text is worth at most 4 points on every query. Ana 8.90, Ines 7.10, Eli 6.64, Ben 5.72, Femi 5.71.

The fix is to give text an explicit, bounded weight, the same way each preference has one. **Saturation** maps any non-negative score $x$ to $x / (x + \text{pivot})$: 0 at 0, exactly 0.5 when $x$ equals the pivot, and approaching but never reaching 1. Multiply by a weight and text can add at most that weight.

Elasticsearch offers it in two places. The [script_score query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-script-score-query) runs a script over every matching document, can read the query's `_score`, and ships helper functions including `saturation(value, k)`, `sigmoid(value, k, a)` and decay functions such as `decayGeoGauss`. Final scores from it cannot be negative.

**Animation: Raw BM25 against weighted saturation**
1. Under sum, BM25 adds itself: one point per point, with a ceiling that moves with the query. Two terms top out at 6.44; adding engineer, kafka and go raises it to 14.65.
2. Saturation with weight 4 and pivot 2: a BM25 of 2 adds 2 points, and no query can add more than 4, however many terms it has.
3. A smaller pivot saturates sooner: with pivot 0.5 almost any match earns nearly the full weight, so text separates candidates less.
4. A larger pivot keeps the curve nearly linear over typical scores. Pick the pivot near a typical BM25 for your queries; drag both sliders.

```
GET candidates/_search
{
  "query": { "script_score": {
    "query": { "bool": {
      "must": [ { "match": { "headline": "distributed systems" } } ],
      "filter": [ { "term": { "work_auth": "US" } },
                  { "term": { "skills": "go" } } ] } },
    "script": {
      "params": { "office": "40.75,-73.99", "today": "2026-11-29T00:00:00Z" },
      "source": """
        double t = 4 * saturation(_score, 2);
        double g = doc['location'].size() == 0 ? 1.0
          : decayGeoGauss(params.office, '20km', '5km', 0.5,
                          doc['location'].value);
        double r = doc['last_active'].size() == 0 ? 0.0
          : decayDateGauss(params.today, '30d', '7d', 0.5,
                           doc['last_active'].value);
        return t + 3 * g + 2 * r
          + (doc['skills'].contains('kubernetes') ? 1.5 : 0)
          + (doc['years'].value >= 8 ? 1 : 0);
      """
    } } }
}
```
*The whole score as one explicit formula. Note the argument order: the script helpers take origin, scale, offset, decay, value, unlike function_score's origin, offset, scale. The missing-location rule is now written out instead of inherited, and a missing last-active date scores 0 instead of failing the query.*

The second tool is for numeric signals stored on the document rather than the query's text score. A `rank_feature` field holds a positive number such as a profile-quality score, and the [rank_feature query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-rank-feature-query) turns it into a score with `saturation` ($S/(S + \text{pivot})$, always in (0, 1)), `sigmoid` ($S^a/(S^a + \text{pivot}^a)$, also bounded), `log` (unbounded) or `linear`. For saturation with no pivot given, Elasticsearch uses the approximate geometric mean of the field's values in the index. It is meant to sit in a bool `should` next to the text clause, and it can skip non-competitive hits when `track_total_hits` is not true, which plain scripts cannot.

A third option is **per-query min-max normalization**: rescale BM25 so the best hit gets 1 and the worst 0, then weight it. It always fills the full range, which is also its flaw. On our query Ana's 1.07 becomes 0 and Ben's 3.80 becomes 1, so a weight of 7.5 puts Ben (10.60) and Eli (10.55) above Ana (7.50), even though every headline matched. If every hit matches weakly, the best weak match still earns full credit. The *Hybrid search* course covers normalization choices in depth, including reciprocal rank fusion, which combines ranks instead of scores.

The last option drops hand weights altogether: BM25, the decay scores and the booleans all become features of a learned model, like lesson 5's logistic regression or a LambdaMART ranker (the *Learning to rank* course). The model learns the scale from labels.

Lesson 5 said Vespa's first phase scores every retrieved hit with a cheap expression but never wrote one. Here it is for our query. Vespa's [rank features](https://docs.vespa.ai/en/reference/ranking/rank-features.html) include `bm25(field)` (the field needs the `enable-bm25` index flag), `attribute(name)` and `now`, the query time in seconds since 1970, and ranking expressions have `pow` and `max`, so the same decays and saturation can be written directly.

```
rank-profile recruiter {
  function text() {
    expression: 4 * bm25(headline) / (bm25(headline) + 2)
  }
  function dist() {
    expression: pow(0.5, pow(max(0, attribute(km) - 5) / 20, 2))
  }
  function rec() {
    expression: pow(0.5, pow(max(0, (now - attribute(last_active)) / 86400 - 7) / 30, 2))
  }
  first-phase {
    expression: text() + 3 * dist() + 2 * rec() + 1.5 * attribute(k8s) + attribute(senior)
  }
}
```
*A first-phase expression combining saturated text match with the lesson 4 decays. Simplified: km is a precomputed distance attribute as in our toy, and a missing km needs an explicit rule here too.*

> **key:** Before combining scores, know each one's range. Bounded preferences plus an unbounded text score means the query, not your design, decides which one matters. Bound the text score (saturation), or normalize it knowingly, or learn the weights.

**Quiz:** A team adds raw BM25 to a 0 to 7.5 preference score with weight 1. Users complain that preferences matter on short queries but are ignored on long ones. Why?
A. BM25 is normalized by query length, so long queries score lower
B. Raw BM25 adds one term score per query term, so its ceiling and typical values grow with query length while the preference range stays fixed
C. Preferences are skipped for long queries to save time
D. Decay functions only apply to one-word queries

*Answer:* B. Raw BM25 adds one term score per query term, so its ceiling and typical values grow with query length while the preference range stays fixed. Our two-term query can reach 6.44, and adding three more terms raises the ceiling to 14.65. Against a fixed 7.5 of preferences, text gains weight as queries get longer. A bounded transform such as w x saturation, or a learned model with query-length features, keeps the balance stable.

**Quiz:** Which combination makes a candidate with a strong headline but one near-zero preference feature fall to the bottom?
A. boost_mode sum with score_mode sum
B. A saturated text term added to the weighted soft sum
C. Per-query min-max normalization of BM25
D. A rank_feature saturation clause in should
E. boost_mode multiply with score_mode multiply

*Answer:* E. boost_mode multiply with score_mode multiply. With both modes multiplying, the final score is BM25 times the product of every function output, so one factor near 0 (like Femi's recency, 0.00005) zeroes the whole score. Sums stay compensatory.

## Lesson 7: Too few results: relaxation ladders and dominant weights

Now the recruiter tightens the search: within 10 km, active in the last 30 days, and 8+ years, all as hard filters, on top of work authorization and Go. Over-constrained queries are common, and an empty or one-item result page is a failure from the user's point of view.

A **relaxation ladder** is an ordered list of hard constraints that the system may downgrade to soft preferences, one rung at a time, until enough results come back. Elasticsearch has no built-in ladder; the application runs the query, checks `hits.total` (the number of documents that matched), and re-issues it with fewer filters.

**Animation: Results left at each rung of the relaxation ladder**
1. With all five hard filters, only Ana survives. One result.
2. Downgrade recency to a soft preference (it already has a decay function). Femi comes back: 2 results.
3. Downgrade distance. Still 2: among feasible candidates only Ana and Femi have 8+ years, so distance was not the binding constraint, the one actually keeping people out.
4. Downgrade 8+ years. All six feasible candidates return, ordered by the lesson 5 soft score. Authorization and Go never moved.

Rules that make a ladder trustworthy:

1. **Some constraints never relax.** Legal, consent and contractual rules stay hard on every rung.
2. **The order is a product decision**, ideally the user's own priority order. The distance rung above added nobody, which shows that order matters and that the binding constraint is not always the obvious one.
3. **Relaxed constraints become soft, not deleted.** Candidates who meet them still rank higher.
4. **Tell the user** which constraint was relaxed, so a short list is never silently padded.

```
LADDER = [  # relaxed in this order; auth and Go never relax
    ("active_30d", {"range": {"last_active": {"gte": "now-30d"}}}),
    ("within_10km", {"geo_distance": {"distance": "10km",
                     "location": "40.75,-73.99"}}),
    ("years_8", {"range": {"years": {"gte": 8}}}),
]
MIN_HITS = 5

def search_with_relaxation(es, base_filters, soft_functions):
    relaxed = []
    for step in range(len(LADDER) + 1):
        hard = [f for name, f in LADDER[step:]]
        query = {"function_score": {
            "query": {"bool": {"filter": base_filters + hard}},
            "functions": soft_functions,
            "score_mode": "sum", "boost_mode": "replace"}}
        resp = es.search(index="candidates", query=query)
        if resp["hits"]["total"]["value"] >= MIN_HITS:
            break
        if step < len(LADDER):
            relaxed.append(LADDER[step][0])
    return resp, relaxed   # show relaxed to the user
```
*An application-side ladder. Each rung removes one filter from the hard set; the soft functions still reward candidates who meet it.*

A single-query alternative is to move the relaxable constraints into soft functions with a **dominant weight**: larger than everything else the soft score can add. Our soft score is at most 7.5, so a weight of 10 per relaxable constraint makes the ordering lexicographic: candidates who satisfy more relaxable constraints always come first, and the decay sum breaks ties within each level. Equal weights rank by how many relaxable constraints a candidate meets; to mirror a ladder's priority order instead, make each weight exceed everything below it, for example 10, 20 and 40. This always returns results, at the cost of one more expensive query instead of a ladder of cheap ones.

**Predict:** Give each of the three relaxable constraints (active 30 days, within 10 km, 8+ years) weight 10 on top of the soft score. Predict the new order of the six feasible candidates.

*Answer:* Ana 37.5 (meets all three), Femi 23.95 (within 10 km and 8+ years), then Ines 14.99, Eli 14.12, Gita 13.52 (each meets only the recency constraint), and Ben 3.10 (meets none). Femi jumps from fourth to second because Femi satisfies two of the recruiter's stated requirements; within the one-constraint level, the old soft score still decides.

The order of the ladder can come from data instead of guesswork. Log, for every query that reached the ladder, which rung first returned enough results and how many hits each rung added. Rungs that rarely add anyone (like the distance rung above) are not binding for typical queries; rungs that often end the ladder are the ones users' requests most often collide with. Track the **zero-result rate** and the share of queries that end at each rung, before and after changing the order. Combine that with the user's stated priorities: data says which constraint binds, only the user can say which one they care least about.

The two approaches cost different things. A ladder sends up to one query per rung plus the first: our example took 4 queries, which matched 1, 2, 2 and 6 candidates. Each is cheap, because the hard filters are selective and may be cached, and most queries stop at the first rung. Its worst case is latency: 4 sequential round trips.

Dominant weights always take one query, but that query matches everyone who passes only the never-relaxed filters, here all 6, and runs the scoring functions for the relaxable constraints on each of them. On a large index that set can be orders of magnitude bigger than any rung of the ladder. The ladder also tells the user exactly what was relaxed; with dominant weights you read it off the score levels.

**Quiz:** A ladder relaxes `within 10 km` before `8+ years`, and the first rung adds no results. What does that tell you?
A. Distance was not the binding constraint for this query; the remaining hard filters exclude the same people anyway
B. The ladder is broken and should be reversed automatically
C. The index is missing location data
D. Relaxation should stop because results cannot grow

*Answer:* A. Distance was not the binding constraint for this query; the remaining hard filters exclude the same people anyway. Relaxing one constraint only helps if it was the one excluding candidates. Here everyone the relaxed rung would let back in also fails 8+ years, so the next rung is where the count changes. Logging which rung added hits helps tune the order.

**Quiz:** An index has 50 million profiles. The never-relaxed filters match 4 million, and 95% of queries return enough results with all filters on. Which strategy fits best?
A. Dominant weights, because one query is always cheaper than several
B. Neither: remove the relaxable constraints
C. A ladder: most queries finish on the first cheap filtered query, and only the rest pay for extra rungs
D. Dominant weights, because cached filters do not work with function_score

*Answer:* C. A ladder: most queries finish on the first cheap filtered query, and only the rest pay for extra rungs. With dominant weights, every query would score all 4 million documents that pass the fixed filters. The ladder pays only for selective filtered queries, and the extra rungs only for the 5% that come back short.

## Lesson 8: List-wide constraints: caps, diversity and fair re-ranking

Some rules are about the **whole list**, not about any one document: "no more than one candidate from the same company", "don't show five near-identical profiles in a row", "each group gets a fair share of the top results". No filter can express them, because whether a document belongs at position 3 depends on what sits at positions 1 and 2.

Give the six feasible candidates an invented current employer: Ana and Eli work at Acme, Ines and Gita at Bolt, Femi at Corex and Ben at Dyno. The recruiter's rule is at most one result per company.

**Animation: A cap of one per company: collapse versus a greedy pass**
1. The soft-score order from lesson 5. Positions 3 and 5 repeat a company already shown above them.
2. Collapse on company keeps only the top document per company: Ana, Ines, Femi, Ben. Eli and Gita leave the hit list (they can be fetched as inner hits).
3. A greedy cap pass instead walks the score order, takes each candidate whose company is not yet shown, and appends the skipped ones after: Eli and Gita move to 5 and 6.

Elasticsearch implements the strict version as **field collapsing** ([collapse docs](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/collapse-search-results)): it selects only the top sorted document per collapse key. The field must be a single-valued keyword or numeric field with doc values. The total hit count still counts documents before collapsing, `inner_hits` can expand each group at the price of an extra query per group, `search_after` works only when sorting and collapsing on the same field, and collapse cannot be combined with scroll.

Because collapse runs inside the search, `from` and `size` page through the already collapsed list. An application-side pass can only re-rank the window it fetched, so it must fetch enough extra results per page and keep later pages consistent with earlier ones itself.

```
GET candidates/_search
{
  "query": { "bool": { "filter": [
      { "term": { "work_auth": "US" } },
      { "term": { "skills": "go" } } ] } },
  "collapse": {
    "field": "company",
    "inner_hits": { "name": "same_company", "size": 2 }
  },
  "from": 0, "size": 10
}
```
*Collapse on a keyword field: one hit per company, and inner_hits returns the top two documents of each company, the shown hit included. Shown with the filter-only query for brevity; the lesson 5 function_score goes in its place.*

A cap is a hard list rule. **Diversity** is usually a soft one: near-duplicates are allowed but should cost something. The classic method is **maximal marginal relevance** (MMR) from Carbonell and Goldstein ([SIGIR 1998](https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf)). It builds the list one pick at a time. Each step takes the unselected document with the best mix of relevance to the query and novelty, where novelty is measured against its most similar already selected document.

$$
\text{MMR} = \arg\max_{D_i \in R \setminus S}\Big[\lambda\,\text{Sim}_1(D_i, Q) - (1-\lambda)\max_{D_j \in S}\text{Sim}_2(D_i, D_j)\Big]
$$
*R is the retrieved list, S the documents already selected, R minus S the rest. Sim_1 is relevance to the query Q, Sim_2 similarity between documents. With lambda 1 this is the plain relevance order; with lambda 0 it ranks for diversity alone.*

On our pool, let relevance be the soft score divided by its 7.5 maximum (Ana 1.0, Ines 0.665, Eli 0.549, Femi 0.527, Gita 0.469, Ben 0.413). Let similarity be the **Jaccard** overlap of invented skill lists: shared skills divided by distinct skills across both. Everyone has Go; Ana and Eli both list Go, Kubernetes and Kafka, so their similarity is 1. Ines (Go, Postgres) and Femi (Go, Postgres, Java) share 2 of 3, 0.67. Gita has Go, Kubernetes and Terraform; Ben has Go and React.

**Animation: MMR picks at two values of lambda**
1. lambda 1 is the plain score order. Eli at position 3 is a skill clone of Ana at position 1.
2. lambda 0.9. The first pick has nothing to compare with, so relevance wins: Ana (0.9). Then Ines: 0.9 x 0.665 - 0.1 x 0.25 = 0.574.
3. Step 3: Eli scores 0.9 x 0.549 - 0.1 x 1 = 0.394, Femi 0.9 x 0.527 - 0.1 x 0.67 = 0.407. Femi wins by 0.013 despite lower relevance.
4. lambda 0.9 finishes Ana, Ines, Femi, Eli, Gita, Ben: one swap. A light penalty only breaks near ties.
5. lambda 0.5, step 3: Ben 0.5 x 0.413 - 0.5 x 0.33 = 0.04 beats Femi at -0.07 (too close to Ines) and Eli at -0.225.
6. lambda 0.5 finishes Ana, Ines, Ben, Gita, Femi, Eli. Ana's clone sinks to last, and the least relevant candidate rises to 3.

The paper describes $\lambda = 1$ as the standard relevance-ranked list and $\lambda = 0$ as a maximal diversity ranking, and suggests a small $\lambda$ (such as 0.3) to explore a topic and a larger one (such as 0.7) to focus on it. On this toy, 0.7 and 0.3 both give the lambda 0.5 list, because the gaps are coarse; the right value depends on how relevance and similarity are scaled, so tune it on your own data. MMR needs both terms on comparable scales, which is why relevance was divided by 7.5 first.

The third kind is **minimum representation**: each group must get a fair share of every prefix of the list. Fairness-aware re-ranking is the best documented example. [Geyik, Ambler and Kenthapadi](https://arxiv.org/abs/1905.01989) (KDD 2019; KDD is the conference of SIGKDD, the ACM special interest group on knowledge discovery and data mining) require that for every prefix of length $k$ (the top $k$ results), each attribute value $a_i$ (such as a gender) appears at least $p_{a_i}$ times $k$ rounded down and at most $p_{a_i}$ times $k$ rounded up, where $p_{a_i}$ is the desired proportion. $p_{a_i}$ times $k$ is how many of the top $k$ would carry $a_i$ if the prefix matched the desired proportion exactly. It is usually not a whole number, so the minimum rounds it down (the floor) and the maximum rounds it up (the ceiling): with $p$ equal to 1/3 and $k$ equal to 4, $p k$ is 4/3, so the group needs at least 1 and at most 2 of the top 4.

$$
\forall k,\ \forall a_i:\quad \lfloor p_{a_i}\, k \rfloor \;\le\; \text{count}_k(a_i) \;\le\; \lceil p_{a_i}\, k \rceil
$$
*The same bound as a formula, required for every prefix length k and every attribute value. The lower bound (minimum representation) is the one the paper calls more important for fairness.*

Their **DetGreedy** (deterministic greedy) algorithm builds the list position by position. It is greedy because it fills each position with the best allowed candidate and never revisits earlier positions (the paper's DetCons and DetRelaxed variants instead favor the group closest to falling below its minimum, since with four or more groups DetGreedy can reach a point where no choice meets every minimum). If some attribute value is below its minimum, it takes the best remaining candidate among those values. Otherwise it takes the best remaining candidate among values that are still below their maximum. Below, our six feasible candidates carry an abstract group label X or Y; 2 of 6 are in X, so the desired proportions are 1/3 and 2/3, mirroring the paper's choice of the qualified pool's distribution.

**Animation: DetGreedy re-ranks the soft-score order with p(X) = 1/3**
1. Score order puts both X candidates at positions 4 and 6. At k = 3 the minimum for X is floor(3/3) = 1, but the top 3 contain none.
2. k = 1 and k = 2: no group is below its minimum (floor(1/3) and floor(2/3) are 0 for X), so DetGreedy takes the best scores: Ana, then Ines.
3. k = 3: X is below its minimum of 1, so DetGreedy takes the best remaining X candidate, Femi (3.95), ahead of Eli (4.12).
4. k = 4 and 5: both groups are at or above their minimum and below their maximum, so the best scores win again: Eli, then Gita.
5. k = 6: X needs floor(6/3) = 2 and has 1, so Ben is taken. One swap was enough; every other position follows the score.

LinkedIn deployed DetGreedy in Recruiter, setting the desired gender distribution for each search to the distribution among candidates who qualify for that search's criteria. In a three-week A/B test in 2018 (Recruiter users split at random between the old ranking and the re-ranked one), the share of queries with representative results rose from 33% to 95%, with no statistically significant change in InMails (LinkedIn messages that recruiters send to members) sent or accepted, and the re-ranker was ramped to 100% of Recruiter users. The authors chose post-processing partly because it is agnostic to the ranking model (it works on top of any scorer) and fits where other business rules are already applied before display; which groups and proportions to use, and whether the attribute may be used at all, are legal and policy decisions for your legal and policy owners, not for the ranking code.

The three rules mirror the course's first split, one level up. Caps and minimum representation are **hard list rules**: measure them by the **violation rate**, the share of queries with any prefix that breaks the rule (LinkedIn's 33% to 95% figure is this kind of measurement). MMR is a **soft list objective**: measure it by **intra-list diversity**, for example the average dissimilarity (1 minus Jaccard) over pairs in the top 3. Score order gives 0.50 there, because Ana and Eli are identical; MMR at lambda 0.9 gives 0.63 and at lambda 0.5 gives 0.72. Report it next to a relevance metric, because diversity bought with irrelevant results is no gain.

> **key:** Three layers, three tools: per-document requirements are **filters**, per-document preferences are a **weighted score**, and requirements on the list as a whole are a **re-ranking pass**. When filters starve the list, relax in a declared order, keep the non-negotiables hard, and say what you relaxed.

**Quiz:** A marketplace must show at most one listing per seller, and users page through 50 pages of results. Why prefer collapse over an application-side greedy cap?
A. Collapse runs inside the search, so every page is cut from the same collapsed list; an application pass only sees the window it fetched and must fetch extra and track earlier pages itself
B. Collapse also diversifies by text similarity
C. A greedy cap cannot enforce at most one per seller
D. Collapse makes total hit counts exact per seller

*Answer:* A. Collapse runs inside the search, so every page is cut from the same collapsed list; an application pass only sees the window it fetched and must fetch extra and track earlier pages itself. Both can enforce the cap, but collapse applies it to the ranked results inside the engine, so from and size page through a consistent list. The docs also note that total hits count documents before collapsing and the number of distinct groups is unknown.

**Quiz:** With lambda 0.9 on our pool, why does Femi (relevance 0.527) beat Eli (0.549) for position 3?
A. Femi has a higher soft score
B. MMR always alternates groups
C. Femi is closer to the office
D. Eli's most similar selected candidate is Ana with similarity 1, a 0.1 penalty, while Femi's worst overlap is Ines at 0.67, a 0.067 penalty; the 0.033 penalty gap outweighs a 0.02 relevance gap

*Answer:* D. Eli's most similar selected candidate is Ana with similarity 1, a 0.1 penalty, while Femi's worst overlap is Ines at 0.67, a 0.067 penalty; the 0.033 penalty gap outweighs a 0.02 relevance gap. 0.9 x 0.549 - 0.1 x 1 = 0.394 and 0.9 x 0.527 - 0.1 x 0.667 = 0.407. MMR compares each candidate with its single most similar selected document, so an exact clone pays the full penalty.

**Quiz:** In the DetGreedy example, suppose Femi's score were 4.50 instead of 3.95. What would change?
A. Femi would move to position 1
B. Nothing in the DetGreedy list: Femi is still placed at position 3, now with no score loss since Femi already outscores Eli
C. Ben would be placed at position 3
D. The list would violate the minimum for Y

*Answer:* B. Nothing in the DetGreedy list: Femi is still placed at position 3, now with no score loss since Femi already outscores Eli. At k = 1 and 2 both groups are below their maximum, so the best scores win: Ana 7.5, Ines 4.99. Femi 4.50 then ranks ahead of Eli on score alone at k = 3, so the minimum for X is met without any forced swap.

**Quiz:** Why can't a minimum-representation rule be written as a bool filter?
A. Filters cannot test keyword fields
B. Filters are cached, so they cannot change per query
C. It can: put the protected attribute in must_not
D. It is a property of the ranked list prefixes, not of any single document, so whether a document belongs at position k depends on the documents above it

*Answer:* D. It is a property of the ranked list prefixes, not of any single document, so whether a document belongs at position k depends on the documents above it. A filter decides each document independently. The rule "at least floor(p k) of group X in the top k" depends on positions and on the other documents, so it needs a pass over the scored list.

## Sources

- [Elasticsearch: Boolean query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-bool-query)
- [Elasticsearch: Query and filter context](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-filter-context)
- [Elasticsearch: Function score query (decay functions)](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-function-score-query)
- [OpenSearch: Boolean query](https://docs.opensearch.org/latest/query-dsl/compound/bool/)
- [OpenSearch: Function score query](https://docs.opensearch.org/latest/query-dsl/compound/function-score/)
- [Vespa: Phased ranking](https://docs.vespa.ai/en/ranking/phased-ranking.html)
- [Vespa: Ranking introduction](https://docs.vespa.ai/en/ranking/ranking-intro.html)
- [Ramanath et al. 2018: Towards Deep and Representation Learning for Talent Search at LinkedIn](https://arxiv.org/abs/1809.06473)
- [Geyik, Ambler, Kenthapadi 2019: Fairness-Aware Ranking in Search and Recommendation Systems](https://arxiv.org/abs/1905.01989)
- [Berkeley CS188 notes: Constraint satisfaction problems](https://inst.eecs.berkeley.edu/~cs188/textbook/csp/csps.html)
- [Russell and Norvig: Artificial Intelligence, A Modern Approach (CSP chapter)](https://aima.cs.berkeley.edu/)
- [Elasticsearch: Filter search results (post_filter)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/filter-search-results)
- [Elasticsearch: Node query cache settings](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/node-query-cache-settings)
- [Lucene source: ConjunctionDISI](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/ConjunctionDISI.java)
- [Lucene source: LRUQueryCache](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/LRUQueryCache.java)
- [Lucene source: UsageTrackingQueryCachingPolicy](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/UsageTrackingQueryCachingPolicy.java)
- [Elasticsearch: knn query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-knn-query)
- [Vespa: Nearest neighbor search guide](https://docs.vespa.ai/en/querying/nearest-neighbor-search-guide.html)
- [Patel et al. 2024: ACORN, Performant and Predicate-Agnostic Search Over Vector Embeddings and Structured Data](https://arxiv.org/abs/2403.04871)
- [Elasticsearch: Rank feature query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-rank-feature-query)
- [Elasticsearch: Script score query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-script-score-query)
- [Vespa: Rank features reference](https://docs.vespa.ai/en/reference/ranking/rank-features.html)
- [Elasticsearch: Collapse search results](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/collapse-search-results)
- [Carbonell and Goldstein 1998: The Use of MMR, Diversity-Based Reranking for Reordering Documents and Producing Summaries](https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf)
