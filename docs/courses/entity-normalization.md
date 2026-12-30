# Entity normalization: job titles, schools and companies

Map many spellings of one company, school or title to one ID: clean, block, score with Fellegi-Sunter, estimate it by EM, compare learned matchers, cluster, evaluate, and link to registries and O*NET.

Search and retrieval · Core · 10 lessons · about 150 minutes · https://devdump.katkode.com/courses/entity-normalization

Why it matters: Normalization maps variants to entities using string similarity.

Prerequisites: [Fuzzy matching and string similarity](https://devdump.katkode.com/courses/fuzzy-matching.md)

## What you will learn

- Build a cleaning step with NFKC, case folding and suffix stripping, and explain what each one removes.
- Compute reduction ratio and pairs completeness for blocking rules and sorted neighbourhood.
- Compute Fellegi-Sunter weights, estimate m, u and lambda by random sampling and EM, and apply term-frequency adjustments.
- Choose between a Fellegi-Sunter model, an actively learned classifier, a fine-tuned transformer and an LLM matcher.
- Explain how thresholds, connected components and centroid linkage cause missed or false merges, and keep IDs stable.
- Evaluate clusters with pairwise and B-cubed metrics and explain when they disagree.
- Link companies and schools to a knowledge base with aliases, hierarchies, renames and ambiguous acronyms.
- Map job titles to O*NET-SOC codes with aliases, a seniority parser and embeddings, and know where each fails.

## Lesson 1: Why raw strings break filters and joins

A recruiter types the filter **company = Quantix**. Three profiles in the index really did work at Quantix, but their members typed the company as `Quantix, Inc.`, `QAUNTIX` and `Ｑｕａｎｔｉｘ Inc` (in full-width letters). An exact string filter matches none of them. The ranking can be perfect and the result is still wrong, because the right candidates never reach it.

**Entity normalization** fixes this by mapping every surface form of a real-world thing (a company, a school, a job title) to one **canonical ID**, and filtering, joining and counting on that ID. The same problem appears under many names: statisticians say **record linkage**, database people say **entity resolution** or **deduplication**, and Peter Christen's survey of indexing techniques for record linkage, a main source for this course, lists more (merge/purge, data matching, reference reconciliation).

Two flavors share the same machinery:

1. **Linking to a reference list.** A catalog of canonical entities already exists (a company registry, a list of schools, the occupation codes of O*NET) and each raw string must be mapped to one entry. That catalog, the Occupational Information Network, is the US Department of Labor's database of occupations; its codes extend the government's Standard Occupational Classification (SOC), so the combined codes are named after both.
2. **Deduplication.** No catalog exists. You must decide which records refer to the same entity and invent an ID per group.

This course walks one toy dataset of 8 company records through the full pipeline: clean, block, compare, score, cluster, then shows how the model's parameters are estimated, how learned matchers compare and how to measure the result. The last two lessons link companies and schools to public registries and job titles to a taxonomy.

**Animation: The record linkage pipeline**
1. Raw records arrive with case, punctuation, Unicode and suffix variation. Every later step is cheaper and more accurate if these are standardized first.
2. Comparing every record with every other is quadratic. Blocking keeps only pairs that share a cheap key, such as the first letters of the cleaned name.
3. Each candidate pair is compared field by field (name, city, domain). The result is a comparison vector: which fields agree exactly, roughly, or not at all.
4. A scoring model turns the comparison vector into a match weight. High scores become links, low scores are dropped, and the uncertain middle can go to a human reviewer.
5. Links are pairwise. Clustering turns them into groups, and each group gets one canonical ID that filters and joins use from then on.

Our toy data, used in every lesson (fictional companies):

- r1 `Brightline Labs LLC`, Austin, brightline.io
- r2 `brightline labs`, Austin, TX, brightline.io
- r3 `Brightline Labs, Inc.`, Austin, no domain
- r4 `Brightline Media Inc.`, Austin, no domain
- r5 `Quantix, Inc.`, Denver, quantix.com
- r6 `QAUNTIX`, Denver, quantix.com
- r7 `Ｑｕａｎｔｉｘ Inc`, Denver, no domain
- r8 `Quanta Health`, Boulder, quantahealth.com

The truth: r1, r2, r3 are one company; r5, r6, r7 are another; r4 and r8 are distinct companies that merely look similar.

**Predict:** Before any normalization, how many of the 3 true Quantix records does a filter find if it compares the raw name to `quantix` case-insensitively?

*Answer:* **Zero.** Lowercasing `Quantix, Inc.` gives `quantix, inc.`, which still carries the suffix and comma. `QAUNTIX` has a typo. The full-width `Ｑｕａｎｔｉｘ` lowercases to full-width letters, which are different code points from ASCII. Case-insensitivity alone fixes almost nothing here.

**Animation: Quantix records found by the filter (3 exist)**
1. Exact and case-insensitive equality both find 0 of 3. Recall (the share of the true records a search finds) on this hard filter is zero.
2. The cleaning pipeline of lesson 2 (NFKC, a Unicode rule that maps compatibility characters such as full-width letters to their plain forms, then case folding, punctuation and legal-suffix removal) turns r5 and r7 into exactly `quantix`: 2 of 3.
3. The typo in r6 survives cleaning. Fuzzy comparison plus a second signal (the shared domain quantix.com) links it in the blocking, scoring and clustering lessons (3, 4 and 7): 3 of 3.

> **key:** Normalize to an ID, filter on the ID, and keep the raw string for display and debugging. Run the **same** normalizer on queries and on profiles, or the two sides drift apart and matches silently disappear.

**Quiz:** A team stores only the canonical company ID and discards the raw string to save space. What goes wrong first?
A. Nothing: the canonical ID carries all the information that was in the raw string
B. Filters become slower because IDs are longer than names
C. When the matcher makes a mistake or the taxonomy changes, there is no way to audit or re-run normalization on the original input
D. Fuzzy matching stops working because IDs cannot be compared with edit distance

*Answer:* C. When the matcher makes a mistake or the taxonomy changes, there is no way to audit or re-run normalization on the original input. Normalization is a lossy, model-driven step that will be wrong sometimes and will be improved over time. Keeping the raw string lets you show members what they typed, debug bad merges and re-normalize everything when the alias table or model changes.

**Quiz:** Which situation is deduplication rather than linking to a reference list?
A. Mapping job titles to O*NET-SOC occupation codes
B. Grouping company names scraped from resumes when no company registry is available
C. Mapping school names to a fixed list of accredited universities

*Answer:* B. Grouping company names scraped from resumes when no company registry is available. With a reference list, each string is matched to an existing entry. Without one, you must discover the groups themselves and mint IDs for them, which is deduplication. Both use cleaning, blocking and pairwise scoring.

## Lesson 2: Cleaning: Unicode, case, punctuation and legal suffixes

Cleaning (Christen calls it *cleaning and standardisation*) converts raw input into one consistent form before anything is compared. It is deterministic, cheap and runs on every record and every query. It does not decide whether two records match; it removes differences that are never meaningful so that the later, expensive steps only see real differences.

**Unicode normalization first.** The same visible text can be stored as different code points. Unicode Standard Annex #15 defines four normalization forms. Their names are short codes: NF stands for normalization form, D stands for decomposed (a character split into a base letter plus combining marks), C for composed (recombined into single code points where possible), and K means compatibility mappings are applied too. NFD and NFC handle *canonical* equivalence (for example `é` as one code point versus `e` plus a combining accent). NFKD and NFKC also apply *compatibility* mappings, which remove formatting distinctions: the `ﬁ` ligature becomes `f` and `i`, full-width letters become ASCII letters, and the Roman numeral `Ⅳ` becomes `IV`. For matching keys, NFKC is the usual choice, but it leaves cross-script look-alikes alone (a Cyrillic `а` stays Cyrillic), so names in other scripts need a separate step: the confusable skeleton of Unicode UTS #39, or transliteration such as ICU's Any-Latin.

**Case folding second.** Python's `str.casefold()` is like `lower()` but more aggressive, because it is meant for caseless matching: the docs' example is German `ß`, which `lower()` leaves alone and `casefold()` turns into `ss`. So `Müller Straße GmbH` and `MÜLLER STRASSE GMBH` only compare equal after casefolding.

**Animation: Tracing clean_name on two toy records**
1. Record r7 arrives in full-width letters. NFKC maps each full-width letter to its ASCII compatibility equivalent. The string is still 11 characters, but now plain ASCII.
2. Case folding removes case distinctions. For ASCII it is the same as lowercasing.
3. Punctuation becomes spaces and runs of whitespace collapse. Nothing to do for r7.
4. Legal-form tokens are dropped. r7 is now exactly `quantix`, identical to cleaned r5.
5. Record r3: NFKC changes nothing (it is already ASCII), casefold lowercases it.
6. The comma and the period become spaces, then whitespace collapses: `brightline labs inc`.
7. Dropping `inc` gives `brightline labs`, identical to cleaned r1 (`Brightline Labs LLC`) and r2.

After cleaning, our 8 names become: r1, r2, r3 `brightline labs`; r4 `brightline media`; r5, r7 `quantix`; r6 `qauntix`; r8 `quanta health`. Cities get the same treatment plus a small alias table (`Austin, TX` becomes `austin`; a table entry maps `sf` to `san francisco`).

**Predict:** Cleaning made r5 and r7 identical. What does it do for r6, `QAUNTIX`?

*Answer:* It becomes `qauntix`, which still differs from `quantix` by a transposition. Cleaning only removes differences that are **never** meaningful; it cannot know that `qauntix` is a typo rather than another company. That judgment needs fuzzy comparison and other fields, which is what the scoring lessons add. (With the Jaro-Winkler formula from the prerequisite course, `quantix` and `qauntix` score 0.957.)

**Alias tables** carry the knowledge that rules cannot derive: abbreviations (`sr` to `senior`, `swe` to `software engineer`), known nicknames and former names, and city aliases. They are simple dictionaries applied token by token or to the whole string, and they are often the highest-precision part of the system (precision is the share of the matches it makes that are correct) because a human wrote each entry.

> **warn:** Stripping is lossy. NFKC turns the superscript in `i⁹` into a plain `9`, and a stopword list (words deleted from every key because they seem uninformative) that drops `group`, `bank` or `the` can merge different companies. Strip only tokens that never distinguish entities in your data, apply cleaning to the matching key, and keep the original string.

> **tip:** Version the normalizer. If a new suffix rule changes the key for 2% of records, every index built with the old key must be rebuilt, or queries and profiles stop matching.

**Quiz:** Which single step makes `Ｑｕａｎｔｉｘ` (full-width) equal to `Quantix`?
A. Case folding with casefold()
B. Unicode NFC normalization
C. Unicode NFKC normalization
D. Removing punctuation

*Answer:* C. Unicode NFKC normalization. Full-width letters are compatibility characters. Only the K forms (NFKD, NFKC) apply compatibility mappings; NFC handles canonical equivalence only and leaves them unchanged. Case folding does not map full-width letters to ASCII.

**Quiz:** Profiles are cleaned with NFKC, casefold and suffix stripping before indexing. The query parser lowercases the recruiter's text but does nothing else. A recruiter searches `Brightline Labs, Inc.`. What happens?
A. It matches, because lowercasing is enough
B. It misses: the query key is `brightline labs, inc.` while the indexed key is `brightline labs`
C. It matches only r3, which was typed the same way

*Answer:* B. It misses: the query key is `brightline labs, inc.` while the indexed key is `brightline labs`. The index stores cleaned keys, so a raw query string with a comma and suffix never equals them. The fix is to run the exact same normalizer on the query side.

## Lesson 3: Blocking: compare only pairs that could match

Deduplicating $n$ records means up to $n(n-1)/2$ pairs: each of the $n$ records can pair with $n-1$ others, and that counts every pair twice (A with B and B with A), so we halve it. Two open-source Python libraries are references throughout: dedupe (from DataMade) and Splink (from the UK Ministry of Justice). The dedupe docs work the numbers: 1,000 records give 499,500 pairs, and 100,000 records give 4,999,950,000. Splink's docs note that 1 million records produce about 500 billion comparisons (our script: 499,999,500,000). Detailed field comparison is the bottleneck, so comparing every pair is out of the question beyond small data.

**Blocking** (Christen's survey calls the general step *indexing*) puts records into blocks by a cheap **blocking key** and compares only pairs inside a block. Christen points out the core asymmetry: comparisons grow quadratically with data size while true matches grow only linearly, so the vast majority of all pairs are non-matches that should never be compared. To estimate the saving, split $n$ records into $b$ equal blocks: each block holds $n/b$ records and so has $(n/b)(n/b-1)/2$ pairs, and multiplying by the $b$ blocks gives $(n/2)(n/b-1)$.

$$
\underbrace{\frac{n(n-1)}{2}}_{\text{all pairs}} \quad\text{vs}\quad \underbrace{\frac{n}{2}\left(\frac{n}{b}-1\right)}_{b\ \text{equal blocks}}
$$
*Christen's estimate for deduplication with b uniformly sized blocks. With n = 1,000,000 and b = 10,000 blocks: 49,500,000 pairs instead of about 500 billion. Real key values are skewed (many 'Smith'), so the largest blocks dominate.*

**Animation: Candidate pairs with and without blocking**
1. Without blocking, pairs grow with n squared: 1 million records give about 5 x 10^11 pairs.
2. With 1,000 equal blocks, 1 million records need about 5 x 10^8 pairs, a 1,000x cut (simplified: assumes uniform block sizes).
3. More, smaller blocks cut work further, but each extra split raises the chance that two true duplicates land in different blocks and are never compared.

On our 8 records ($28$ possible pairs) we use two blocking rules on the *cleaned* fields, and keep a pair if **either** rule fires, as Splink does with a list of rules:

- **B1:** same first 3 characters of the cleaned name.
- **B2:** same website domain (missing domains never match).

**Animation: Two blocking rules on the toy records**
1. 8 cleaned records, 28 possible pairs. Before cleaning, the prefixes would be `Bri`, `bri`, `Qua`, `QAU` and full-width `Ｑｕａ`, splitting true duplicates: clean before you block.
2. B1 (name prefix) makes blocks `bri` = {r1, r2, r3, r4}, `qua` = {r5, r7, r8} and `qau` = {r6}: 6 + 3 = 9 pairs. The typo puts r6 in a block by itself.
3. B2 (same domain) gives pairs r1-r2 and r5-r6. The second one is new: the domain rescues the typo record r6.
4. The union has 10 candidate pairs instead of 28: reduction ratio (the share of pairs skipped) 1 - 10/28 = 0.643. Five of the 10 are true matches (pairs quality, the share of candidates that are true, 0.5).
5. One true pair, r6-r7, shares no key: r6 has the typo and r7 has no domain. Pairs completeness (the share of true pairs kept) is 5/6 = 0.833. Lesson 7 shows clustering can still recover it through r5.

Christen defines three measures for the blocking step, with $s_M$ and $s_N$ the true matches and non-matches among candidate pairs, and $n_M$, $n_N$ the totals among all possible pairs:

- **Reduction ratio** $RR = 1 - (s_M + s_N)/(n_M + n_N)$: how much work was cut. Toy: 0.643.
- **Pairs completeness** $PC = s_M / n_M$: recall of true pairs. Toy: 5/6 = 0.833.
- **Pairs quality** $PQ = s_M/(s_M + s_N)$: precision of candidates. Toy: 5/10 = 0.5.

> **key:** A pair that blocking drops is classified as a non-match without ever being looked at. No scoring model can recover it. Use several strict rules joined by OR (Splink's advice: a longer list of strict rules beats a short list of loose ones), so a typo in one field is caught by a rule on another.

Libraries automate this. The dedupe library offers **predicates**, rules that compute blocking keys from a field, such as *first 3 characters*, *token field* (records sharing any whole word) and *common 4-gram* (records sharing any run of 4 consecutive characters). It learns which combination to use with Chvatal's greedy set-cover algorithm, according to its docs (the current code runs a branch-and-bound search toward the same goal). Set cover means choosing a small set of rules whose blocks together contain every labeled duplicate pair; greedy means adding rules one at a time, each time the one that covers the most still-uncovered pairs for its cost, here the comparisons it adds.

Christen's survey compares six indexing families: traditional blocking (exact key values, as above); sorted neighbourhood (sort records by a key and compare only records inside a small sliding window); q-gram indexing (keys built from sub-lists of a key's q-grams, its runs of q characters, so keys that differ by a typo can still share a block); canopy clustering (a cheap similarity puts records into overlapping groups); string-map (strings become points in a space that keeps their distances, and nearby points are grouped); and suffix-array indexing (records whose keys share a long enough suffix land together).

**Sorted neighbourhood on the toy.** Sort the records by a key (here the cleaned name, ties broken by record id) and slide a window of $w$ records down the sorted list, comparing every pair inside the window. Records whose keys differ only near the end of the string still sort next to each other, which is exactly what a prefix block cannot do for `qauntix`: in sort order it falls between `brightline media` and `quanta health`, two places away from the first `quantix`.

**Animation: Sorted neighbourhood, window 3, on the 8 cleaned names**
1. The 8 records sorted by cleaned name (only the first 6 letters fit in a cell). `qauntix` sorts before `quanta health` because a comes before u in the second letter.
2. The window covers positions 0 to 2: pairs r1-r2, r1-r3, r2-r3, all true matches. Then it slides down one position at a time.
3. Window at positions 4 to 6 holds r6, r8 and r5. The typo record r6 now meets r5 by name alone, with no help from the domain rule.
4. Last window, positions 5 to 7: r8, r5, r7 gives the true pair r5-r7. r6 and r7 are 3 places apart, so r6-r7 is never compared. Totals: 13 pairs, RR 0.536, PC 5/6 = 0.833, PQ 0.385.
5. Break every tie the other way (descending record id, so r7 before r5) and r6 meets r7 instead of r5: same counts, different pair. With window 4 all 6 true pairs are found, at 18 pairs (RR 0.357).

Our script's numbers for the toy, side by side (RR reduction ratio, PC pairs completeness, PQ pairs quality):

- B1 name prefix alone: 9 pairs, RR 0.679, PC 4/6 = 0.667, PQ 0.444.
- B2 same domain alone: 2 pairs, RR 0.929, PC 2/6 = 0.333, PQ 1.0.
- B1 or B2: 10 pairs, RR 0.643, PC 5/6 = 0.833, PQ 0.5.
- Sorted neighbourhood, window 3: 13 pairs, RR 0.536, PC 5/6 = 0.833, PQ 0.385.

Sorted neighbourhood reaches the same completeness as the two-rule union using one field only, at the cost of 3 more pairs. Which true pair it finds depends on window size and tie order, so production systems run several passes with different sort keys, and many add passes that block with MinHash locality-sensitive hashing on character shingles of the name, or take each record's nearest neighbours in an embedding index (lesson 10).

**Quiz:** You block company records on the first 3 letters of the raw (uncleaned) name. Which true duplicate pair is most likely to be lost?
A. `Quantix, Inc.` and `Ｑｕａｎｔｉｘ Inc`
B. `Quantix, Inc.` and `Quantix Inc`
C. `Brightline Labs LLC` and `Brightline Labs, Inc.`

*Answer:* A. `Quantix, Inc.` and `Ｑｕａｎｔｉｘ Inc`. Full-width letters are different code points, so the raw prefixes differ even though the text looks identical. The other two pairs share the raw prefix `Qua` or `Bri`. Blocking keys must be computed from cleaned values.

**Quiz:** Adding a third rule, *same city*, to our toy blocking would do what?
A. Raise pairs completeness to 1.0 and keep the candidate count at 10
B. Recover r6-r7 (both Denver) but add many more pairs, lowering the reduction ratio
C. Have no effect, because city is not a name field

*Answer:* B. Recover r6-r7 (both Denver) but add many more pairs, lowering the reduction ratio. City is low-cardinality (it has few distinct values): everyone in Austin would be paired with everyone else in Austin. It recovers r6-r7 but at a large cost in comparisons on real data. A stricter combined key (city plus name prefix of 2 letters, say) is the usual compromise.

## Lesson 4: Scoring pairs with Fellegi-Sunter match weights

For each candidate pair we compare fields and record a **comparison vector** $\gamma$: for example name *exact*, city *exact*, domain *missing*. Splink calls each field's test a *comparison* with ordered **comparison levels**, checked like an if/elif chain (its docs example: exact match, Jaro-Winkler above 0.95, above 0.8, everything else). We use three: name (exact, Jaro-Winkler at least 0.88, else), city (exact, else) and domain (exact, else, or no evidence if missing).

Fellegi and Sunter (1969) framed linkage as hypothesis testing: for every pair, decide between two hypotheses, the records match or they do not, from the evidence in its comparison vector. Each level has two probabilities:

- $m$ is the probability of seeing this level when the records truly match. It measures data quality: true duplicates agree on city most of the time, but typos and moves happen.
- $u$ is the probability of seeing this level when the records do not match. It measures coincidence: two unrelated companies share a city far more often than a website domain.

$$
w = \log_2 \frac{m}{u}, \qquad M = \log_2\frac{\lambda}{1-\lambda} + \sum_i \log_2 \frac{m_i}{u_i}, \qquad P(\text{match}) = \frac{2^{M}}{1+2^{M}}
$$
*Splink's form, in words: each field adds its weight w, log2 of m over u; the total M is the prior's weight plus every field's weight; P(match) is 2 to the M over 1 plus 2 to the M. The prior lambda is the probability that two random records match.*

Where the formula comes from: Bayes' rule written with **odds**, $P/(1-P)$. Before looking at any field, the odds of a match are $\lambda/(1-\lambda)$. Seeing a level multiplies those odds by $m/u$, how much more likely that level is among matches than among non-matches: an exact city match has $0.90/0.05 = 18$, so it makes a match 18 times likelier. If fields are independent given match status, the multipliers of all fields simply multiply. Taking $\log_2$ turns that product into a sum, so each field adds $w = \log_2(m/u)$ (for city, $\log_2 18 = 4.17$) and every +1 of weight doubles the odds. Converting the final odds, 2 to the power M, back into a probability gives 2 to the M over 1 plus 2 to the M, the formula above.

Assumed parameters for the toy (illustrative values of the kind Splink estimates; the next lesson shows how: $u$ from random record pairs, which are almost all non-matches, and $m$ by expectation maximisation, worked by hand on these 10 pairs):

- name: exact $m$=0.70, $u$=0.002 (w = 8.45); fuzzy 0.25, 0.01 (w = 4.64); else 0.05, 0.988 (w = -4.30)
- city: exact 0.90, 0.05 (w = 4.17); else 0.10, 0.95 (w = -3.25)
- domain: exact 0.85, 0.001 (w = 9.73); else 0.15, 0.999 (w = -2.74); missing: w = 0
- prior $\lambda$ = 0.001, so the prior weight is $\log_2(0.001/0.999) = -9.96$

**Predict:** r1 and r3 have the same cleaned name and city, but r3 has no domain. Using the weights above, is the match probability above or below 0.95?

*Answer:* **Below: 0.863.** The weight is -9.96 + 8.45 + 4.17 + 0 = 2.66, and $2^{2.66}/(1+2^{2.66}) = 0.863$. Agreement on name and city is strong evidence, but it must overcome a prior of 1 in 1,000. Without the domain there is not enough evidence to be 95% sure.

**Animation: Match weight, one field at a time**
1. r1-r2: every field agrees exactly. Total 12.39, probability 0.9998. (Bars show size; the number shows the sign.)
2. r1-r3: same name and city, domain missing, so it adds 0. Total 2.66, probability 0.863: likely but not certain.
3. r5-r6: the typo drops name to the fuzzy level (4.64 instead of 8.45), but the shared domain adds 9.73. Total 8.58, probability 0.997.
4. r1-r4 (labs vs media, Jaro-Winkler 0.91): fuzzy name plus same city, no domain. Total -1.15, probability 0.311. Different companies, but the evidence is thin.
5. r5-r8: name, city and domain all disagree. Total -20.25, probability about 0.0000008.

**Animation: Weights for all 10 candidate pairs**
1. Per-field weights for each candidate pair (total includes the -9.96 prior). Red-blue scale: positive is evidence for a match.
2. Seven pairs have a missing domain, so that column contributes 0 and they lean entirely on name and city.
3. Totals: r1-r2 (12.39) and r5-r6 (8.58) are clear links; r5-r8 and r7-r8 are clear non-links; the 2.66 and -1.15 rows are the uncertain middle.

Fellegi and Sunter's decision rule has **three** outcomes, not two: *link*, *non-link* and *possible link*. Sort pairs by weight, choose an upper threshold for an acceptable false-link rate and a lower threshold for an acceptable missed-link rate, and send everything in between to clerical review, where a person checks them. Their theorem shows this rule minimizes the number of possible links (human work) for the chosen error levels.

**Animation: From summed evidence to match probability**
1. With prior -9.96, the evidence must sum to 14.2 to reach P = 0.95. Only r1-r2 and r5-r6 clear the accept line.
2. r1-r3, r2-r3, r5-r7 (0.863) and r1-r4, r2-r4, r3-r4 (0.311) sit between the lines: 6 of 10 pairs go to review, mostly because the domain is missing.
3. Raise the prior to -6.63 (lambda = 0.01) and the curve shifts left. The plotted points do not move with the slider: they were computed at lambda = 0.001. The prior encodes how rare matches are in the data.

> **warn:** The independence assumption double-counts correlated fields. Company name and website domain usually agree or disagree together, so adding both full weights overstates the evidence. Merge strongly correlated fields into one comparison, or check calibration on labeled pairs: whether pairs scored 0.9 really match about 90% of the time.

> **key:** Each field adds $\log_2(m/u)$. Agreement on a rare value (a domain) is worth far more than agreement on a common one (a city), and a missing field adds nothing instead of counting as a disagreement.

**Quiz:** City has m = 0.90 and u = 0.05 for exact agreement. A new data source has many members who typed their home city instead of the company's HQ city, so true duplicates agree on city only 45% of the time. What happens to the exact-city weight?
A. It stays 4.17 because u did not change
B. It drops to log2(0.45/0.05) = 3.17
C. It becomes negative
D. It doubles, because more disagreement means more information

*Answer:* B. It drops to log2(0.45/0.05) = 3.17. m measures how often true matches agree. Halving m from 0.90 to 0.45 subtracts exactly 1 from log2(m/u). Disagreement also becomes less damning: the else weight rises from log2(0.10/0.95) = -3.25 to log2(0.55/0.95) = -0.79.

**Quiz:** Why is a missing domain scored as weight 0 rather than with the disagree weight -2.74?
A. Missing data carries no evidence either way; scoring it as disagreement would push true duplicates like r1-r3 toward non-match
B. Because log2 of zero is undefined
C. Because Fellegi-Sunter only allows agreement levels

*Answer:* A. Missing data carries no evidence either way; scoring it as disagreement would push true duplicates like r1-r3 toward non-match. A missing value is neither agreement nor disagreement. Treating it as disagreement subtracts 2.74 and would drop r1-r3 from 0.863 to about 0.49, punishing incomplete records rather than conflicting ones.

## Lesson 5: Estimating m and u: random sampling, EM and term frequencies

The scoring lesson assumed every $m$ and $u$. Real data has no labels, so they must be estimated from the records themselves. Splink's training guide recommends three steps in this order: estimate the prior $\lambda$ directly, estimate $u$ from random record pairs, then estimate $m$ by expectation maximisation (EM). Its stated reason is empirical: direct estimates of $\lambda$ and $u$ gave better parameters and fewer convergence problems than learning everything with EM.

**$\lambda$ first.** You write a few strict deterministic rules you believe only true matches satisfy (same first name, surname and date of birth, say) plus a guess of their recall, the share of all matches they catch. Splink counts the rule hits and scales by the recall. The guess can be rough: if the true recall is 80% and the true prior weight is -14, guessing 60% or 95% scales $\lambda$ by 0.8/0.6 or 0.8/0.95, so the weight moves only to about -13.58 or -14.25 (the docs' own example quotes -13.75 and -14.42).

**$u$ from random pairs.** Two records drawn at random are almost never the same entity, so the share of random pairs that agree on a field estimates $u$, the agreement rate among non-matches. We test this on FEBRL1, a public synthetic dataset from Christen's Febrl record-linkage package, shipped with the Python `recordlinkage` library (the code below runs Splink on DuckDB, an in-process SQL database engine): 1,000 person records, 500 originals plus exactly one corrupted duplicate each. That is 499,500 pairs, of which 500 match, so the true $\lambda$ is 0.001.

```
import recordlinkage.datasets as rds
import splink.comparison_library as cl
from splink import DuckDBAPI, Linker, SettingsCreator, block_on

df, true_links = rds.load_febrl1(return_links=True)
df = df.reset_index().rename(columns={"rec_id": "unique_id"})
settings = SettingsCreator(link_type="dedupe_only", comparisons=[
    cl.JaroWinklerAtThresholds("given_name", [0.9]),
    cl.JaroWinklerAtThresholds("surname", [0.9]),
    cl.ExactMatch("date_of_birth"), cl.ExactMatch("suburb"),
    cl.ExactMatch("postcode")],
  blocking_rules_to_generate_predictions=[block_on("surname"),
    block_on("date_of_birth"), block_on("postcode")])
linker = Linker(DuckDBAPI().register(df), settings)
t = linker.training
t.estimate_probability_two_random_records_match(
    [block_on("given_name", "surname", "date_of_birth")], recall=0.7)
t.estimate_u_using_random_sampling(max_pairs=1e6, seed=1)
t.estimate_parameters_using_expectation_maximisation(block_on("date_of_birth"))
t.estimate_parameters_using_expectation_maximisation(block_on("surname"))

# printed from linker.misc.save_model_to_json():
# lambda 0.000578
# date_of_birth exact  m=0.935 u=0.00095
# postcode exact       m=0.834 u=0.0017
# suburb exact         m=0.708 u=0.0013
```
*Splink 5.0 with DuckDB, run on a laptop CPU in a few seconds (abridged; the real output also lists the name levels). 1e6 exceeds the 499,500 possible pairs, but Splink stops counting once every level has 100 observations (min_count_per_level=100), so each u comes from only part of the pairs.*

**Animation: FEBRL1: EM's m estimates vs the truth from labels**
1. m for an exact match on each field. EM never saw a label, yet lands within 0.013 of the true rate computed from the 500 labelled duplicates.

**Predict:** Random sampling gave $u$ = 0.00095 for an exact date-of-birth match (0.00099 over all 459,361 pairs where both dates are present). Counting only true non-matches with the labels gives 14 agreeing pairs out of 458,889, a $u$ of 0.000031. Why is the estimate 30 times too high?

*Answer:* **The sample contains the matches.** 500 of 499,500 pairs are matches (0.1%), and 93.6% of those agree on date of birth, which adds about 0.001 x 0.936 = 0.00094 to the agreement rate. Splink's guide calls this a small error from occasionally sampling matches that rarely matters; it matters here because the dataset is tiny (with one duplicate per record, $\lambda$ shrinks like 1/n) and date of birth is so selective. The cost: the field's weight is $\log_2(0.935/0.00095)$ = 9.94 instead of about 14.9.

**EM for $m$.** EM solves a chicken-and-egg problem: if we knew which pairs match we could count $m$, and if we knew $m$ we could score which pairs match. So it alternates. The **E-step** scores every blocked pair with the current $m$, $u$ and $\lambda$ (the Bayes formula from the scoring lesson). The **M-step** re-estimates each $m$ as a weighted count, every pair counting by its current match probability, and $\lambda$ as the average match probability. Splink keeps $u$ fixed by default (`fix_u_probabilities=True`). EM is run on blocked pairs because random pairs hold almost no matches: Splink's docstring wants roughly 1% to 99% matches among them.

$$
m_{f,\ell} = \frac{\sum_{p} P_p\,[\gamma_p^f = \ell]}{\sum_{p} P_p}, \qquad \lambda_{\text{blocked}} = \frac{1}{N}\sum_{p=1}^{N} P_p
$$
*M-step. P_p is pair p's match probability from the E-step; the bracket is 1 when field f of pair p is at level l. Pairs where field f is missing are left out of that field's sums.*

**By hand on our 10 toy pairs.** Keep the toy's $u$ values, start from rough guesses ($m$ name exact 0.4, fuzzy 0.3, else 0.3; city exact 0.6; domain exact 0.6; $\lambda$ = 0.3) and score r1-r4: prior odds 0.3/0.7 = 0.429, times 0.3/0.01 = 30 for the fuzzy name, times 0.6/0.05 = 12 for the city, gives odds 154 and $P$ = 0.994. For r5-r8 the three disagreements multiply the odds down to 0.022, $P$ = 0.021. The M-step then sums the 10 probabilities (8.05), so $\lambda$ = 0.805, and $m$ for name exact = 4.00/8.05 = 0.496.

**Animation: E-step match probabilities on the 10 candidate pairs**
1. Ground truth for reference: five true matches (green) and five non-matches. EM never sees these colours.
2. Iteration 1 E-step from the rough guesses. Every same-city pair scores above 0.99, including the three Brightline Media pairs (r1-r4, r2-r4, r3-r4).
3. Iteration 2 and every later one: 8 pairs at 1.0, 2 at 0.0. EM has settled on 'same city means same company', which is wrong for 3 of the 10 pairs.

**Animation: Toy parameters per EM iteration**
1. Iteration 0: the rough starting guesses.
2. After iteration 1: m city exact jumps to 0.991 and lambda to 0.805, because 8 of 10 pairs now count as matches.
3. Iterations 2 to 20 (our script ran 30): fixed at 0.5, 0.5, 1.0, 1.0 and 0.8. The true share of matches among these pairs is 0.5.

> **warn:** EM finds whatever split best explains the comparison vectors, which need not be the split you want. On these 10 pairs the cleanest split is same city versus different city. Even from the true split EM drifts there: with $u$ fixed, the true pair r5-r6 makes fuzzy name plus same city look like a match (r1-r4: 0.998). Fixing $\lambda$ at the true 0.5 did not help (we ran it). Splink warns EM reaches only a local optimum; anchor it with direct estimates of $\lambda$ and $u$, and use enough pairs.

**Round robin.** If EM runs on pairs blocked on date of birth, every pair agrees on date of birth, so its $m$ cannot be learned from them (it would come out as 1). Splink therefore skips the blocking rule's fields and runs a second pass blocked on other fields, then averages the estimates: in the FEBRL code, the date-of-birth pass learns the name and address fields and the surname pass learns date of birth. Similar estimates across passes are a health check.

**Term-frequency adjustment.** Agreeing on a rare value is stronger evidence than agreeing on a common one, but a single $u$ per level averages them. Splink's toy: 20 records with first names Sam (11), Ross (7) and Alice (2). Of the 190 pairs, 77 share a first name, so $u$ = 77/190 = 0.405. For a specific value $X$ with term frequency $T_X$ (its share of records), the docs derive $m_X = m\,T_X$ and $u_X \approx T_X^2$, so the weight gains an extra term that needs no EM.

$$
w_X = \log_2\frac{m}{u} + \log_2\frac{u}{T_X}
$$
*Splink's term-frequency adjusted weight. Sam (T = 0.55): log2(0.405/0.55) = -0.44. Ross (T = 0.35): +0.21. Alice (T = 0.10): +2.02.*

**Animation: First-name match weight with and without TF adjustment**
1. Without TF: every exact first-name match gets log2(m/u). With an illustrative m = 0.9 and u = 0.405 that is 1.15 for all three names.
2. With TF: Sam (the commonest name) drops to 0.71, Ross rises to 1.36 and the rare Alice to 3.17. Same m, same u; only the value's frequency changed.

Fuzzy levels are trickier, because the two sides have different values. Splink assumes one side is the correct spelling and uses the **greater** of the two term frequencies (the docs' example: more `Smith` than `Smith` with a stray trailing space), which errs toward a lower score. Two knobs limit the effect: `tf_adjustment_weight` scales the adjustment (0.5 halves it) and `tf_minimum_u_value` floors the frequency, so a handful of identical misspellings cannot look like a very rare, very informative name. For companies, the same logic means agreeing on a big city is weaker evidence than agreeing on a small town.

> **key:** Estimate $\lambda$ from strict rules, $u$ from random pairs and $m$ by EM on blocked pairs, round robin over blocking fields. Check the estimates against a few labels: on small data, matches inflate $u$; on badly blocked data, EM can converge to the wrong split.

**Quiz:** You train Splink's EM with the blocking rule `block_on("postcode")`. Why can it not estimate $m$ for the postcode comparison in that pass?
A. Every pair in that pass agrees on postcode, so the data says nothing about how often true matches disagree on it
B. Postcode is a numeric field, and EM only handles string comparisons
C. u for postcode was already fixed by random sampling, which freezes m as well
D. EM can estimate only one comparison per pass

*Answer:* A. Every pair in that pass agrees on postcode, so the data says nothing about how often true matches disagree on it. Blocking on postcode forces agreement on it for all compared pairs, so its m would come out as 1 regardless of the truth. Splink excludes the blocking fields and gets their m from another pass blocked on different fields.

**Quiz:** With TF adjustments on, which exact-match pair gets the larger name weight, all else equal?
A. Two records both named Sam, the commonest name
B. Two records both named Alice, the rarest name
C. Both get the same weight, because m and u are the same for the level

*Answer:* B. Two records both named Alice, the rarest name. The adjustment adds log2(u / T_X), which is larger when the value's frequency T_X is small: +2.02 for Alice versus -0.44 for Sam in Splink's toy. A coincidental agreement on a rare value is less likely, so the agreement is stronger evidence.

## Lesson 6: Learned matchers: active learning, classifiers and language models

Fellegi-Sunter, as we fitted it, is unsupervised: it never needs a labelled pair. If people can label some pairs as *same* or *different*, a supervised model can learn the decision directly. Three families are in use, and all of them score candidate pairs produced by blocking, never all pairs:

1. A **classifier on comparison features**, trained with active learning (the dedupe library).
2. A **fine-tuned pretrained transformer** that reads both records as text (Ditto): a neural network already trained on large amounts of text, then *fine-tuned*, meaning trained a little further on labelled pairs.
3. A **prompted large language model** (LLM: a very large text-generating model such as GPT-4, used without task training) asked whether two records are the same entity (Peeters, Steiner and Bizer).

**Animation: Three matchers consuming the same candidate pair**
1. One candidate pair from blocking. Each matcher turns it into a decision; they differ in what they need: labels, compute, or money per call.
2. dedupe: compute a distance per field, then a logistic regression trained on labelled pairs turns the vector into a probability. Learns from a modest number of labels; cheap to run on CPUs.
3. Ditto: write both records as one token sequence and fine-tune a pretrained language model to classify the pair. Needs thousands of labels and substantial compute to train.
4. LLM matcher: put the serialized pair in a prompt and ask for Yes or No. Needs no or few labels, but costs an API call or a large local model per pair.

**dedupe.** Its docs describe the recipe: compare records field by field with a string distance (affine gap distance by default, a variant of edit distance in which opening a gap costs more than extending it, so one missing word costs less than scattered typos), then let **regularized logistic regression** learn how much each field's distance matters from labelled pairs. Logistic regression outputs $\sigma(w \cdot x + b)$, where $\sigma(z) = 1/(1+e^{-z})$ squashes any score into a probability; *regularized* means a penalty on large weights so a few labels cannot produce extreme ones. In the source, the active-learning loop uses scikit-learn's `LogisticRegression()` with default settings (an L2 penalty, C = 1); the final classifier picks C by a cross-validated grid search on F1.

**Active learning** chooses which pairs a person labels. dedupe keeps two learners, the classifier and its learned blocking rules, and looks for pairs where they **disagree**: the classifier says *match* but no blocking rule covers the pair. It picks one of those at random, weighted by the classifier's match probability. If there are none, it picks a pair the rules do cover, spreading picks across the classifier's confidence range. A person labels it, both learners are refit, and the loop repeats.

A small session on our toy (computed with the same scikit-learn class; the features are simplified stand-ins for dedupe's): name exact (1 or 0), Jaro-Winkler of the cleaned names, same city (1 or 0) and domain (+1 agree, -1 disagree, 0 missing). The person labels, in order: r1-r2 *same*, r5-r8 *different*, r1-r4 *different*, r5-r6 *same*, r7-r8 *different*, r1-r3 *same*. After each label the model is refit and every unlabelled pair re-scored.

**Animation: P(match) for unlabelled pairs as labels arrive**
1. After 2 labels: everything sits between 0.50 and 0.58. Two examples cannot say which features matter; regularization keeps the weights small.
2. After 4 labels (r1-r4 different, r5-r6 same): the r4 pairs fall to 0.436, but so does r6-r7, and the true pairs sit at 0.51. The boundary is moving.
3. After 6 labels: at a 0.5 cut the classifier gets four of these five right (0.613 vs 0.457). It would miss r6-r7 (0.459; not a blocked pair, scored only for comparison): nearly the same features as r1-r4, the ceiling Fellegi-Sunter hit.

> **warn:** Labels from active learning are chosen to be informative, not representative, so do not read a threshold off them. dedupe's docs say so directly and instead estimate expected precision and recall from the predicted probabilities on a random sample of blocked pairs. Note also how uncalibrated the probabilities are after 6 labels: the ranking is right well before the numbers mean anything.

**Ditto** (Li et al., 2020) casts matching as sequence-pair classification. Each record is serialized as `[COL] attr [VAL] value` repeated over its attributes, the two records are joined, and a pretrained language model (a transformer network such as BERT, DistilBERT or RoBERTa, already trained on large amounts of text to predict hidden words) is fine-tuned, meaning trained a little further on labelled pairs, to output *match* or *no match*. Three optimizations sit on top: **domain knowledge** injection (marking spans such as product ids or numbers so the model attends to them), **summarization** of long values with TF-IDF, keeping the most informative tokens so the pair fits the model's input length, and **data augmentation** (MixDA) that creates harder training pairs.

```
[COL] name [VAL] Quantix, Inc. [COL] city [VAL] Denver [COL] domain [VAL] quantix.com
[COL] name [VAL] QAUNTIX [COL] city [VAL] Denver [COL] domain [VAL] quantix.com
```
*Ditto-style serialization of the toy pair r5-r6 (illustration; the model sees both lines as one sequence-pair input).*

Ditto's reported results: up to 29% higher F1 than the previous best (DeepMatcher and follow-ups) on standard benchmarks, for example 62.8 to 89.33 F1 on the textual Abt-Buy product benchmark, the previous best results with at most half the labelled data, and 96.5% F1 matching two real company datasets of 789K and 412K records. F1 is the harmonic mean of precision and recall.

**LLM matchers** (Peeters, Steiner and Bizer) prompt a generative model with a pair and a question such as *Do the two entity descriptions refer to the same real-world entity?*, optionally adding *Answer with 'Yes' if they do and 'No' if they do not*. On Abt-Buy, zero-shot GPT-4 reached 95.78 F1 with no task-specific training data, above Ditto fine-tuned on that benchmark's labelled data (5,743 training pairs plus a validation set): 91.31 (Abt-Buy has been public for years and may be in GPT-4's training data, so treat such scores as an upper bound until checked on your own data). Two cautions from the same paper: the best prompt differs by model and dataset (GPT-mini, the paper's name for OpenAI's gpt-4o-mini, on the WDC Products benchmark of web shop offers, ranged from 16.85 to 81.15 F1 across 10 prompts), and fine-tuned matchers collapse on unseen entities.

**Animation: F1 from one paper (Peeters et al., Table 4)**
1. Abt-Buy test set. Fine-tuned models trained on Abt-Buy: 91.21 and 91.31. Best zero-shot prompt (no examples in the prompt) per LLM: 89.84, 91.93 and 95.78. Llama 3.1 is Meta's open 70B model, run locally.
2. WDC Products test set, unseen by the fine-tuned models (they were trained on Abt-Buy): 55.52 and 48.74. The LLMs, with no training, score 83.67, 81.15 and 89.61.

**Cost per pair decides where each one runs.** At the paper's August 2024 prices, its best zero-shot prompt cost 0.006 US cents per pair with GPT-mini and 0.474 cents with GPT-4. Our arithmetic: 1 million candidate pairs cost about USD 60 with GPT-mini and USD 4,740 with GPT-4, at the paper's measured 1.54 s and 2.19 s per request (Table 9). On a CPU, a fitted scikit-learn logistic regression scored 1 million feature vectors in 0.013 s, and RapidFuzz computed 1 million Jaro-Winkler similarities in 0.16 s. So LLMs sit after blocking and usually after a cheap model, on the uncertain band only. Prices change; recompute before you plan, and check that your data-processing terms allow sending member profiles, which are personal data, to a hosted model, one reason teams run a local model instead.

> **key:** Few labels and few uncertain pairs: an LLM on the uncertain band. A modest number of labels and huge volume: a classifier on comparison features with active learning. Thousands of labels from a stable domain: a fine-tuned transformer, re-tested whenever the entities change.

**Quiz:** You have 50 labelled pairs and 10 million candidate pairs after blocking, and must score them all nightly on CPUs. Which matcher fits best?
A. A zero-shot LLM on every candidate pair
B. Ditto fine-tuned on the 50 labels
C. A regularized logistic regression on field-comparison features, with active learning to spend new labels well, and an LLM only for the uncertain band
D. Exact string equality, because it needs no labels

*Answer:* C. A regularized logistic regression on field-comparison features, with active learning to spend new labels well, and an LLM only for the uncertain band. At about USD 60 per million pairs even the cheapest LLM in the paper costs about USD 600 per night for 10 million pairs, and its requests take over a second each. Ditto needs thousands of labels. A classifier on comparison features learns from few labels and scores millions of pairs in seconds on a CPU; the LLM can still judge the few hundred pairs it is unsure about.

**Quiz:** A Ditto model trained on one product benchmark scores 91 F1 there but 49 F1 on a new catalog of products it never saw. What does this show?
A. The new catalog is mislabelled
B. F1 always drops by about half on a test set
C. Ditto cannot handle products
D. Fine-tuned pair classifiers learn patterns of the training entities and transfer poorly to unseen ones; re-label and re-train, or use a matcher that needs no task training

*Answer:* D. Fine-tuned pair classifiers learn patterns of the training entities and transfer poorly to unseen ones; re-label and re-train, or use a matcher that needs no task training. Peeters et al. measured exactly this: Ditto trained on Abt-Buy and applied to WDC Products fell to 48.74 F1, while zero-shot LLMs scored 81 to 90 there. Training data must cover the entities the model will see.

## Lesson 7: From pairwise links to entities: clustering

Scores are about **pairs**, but we need **groups**: one canonical ID per real company. The simplest method, used by Splink's function for clustering pairwise predictions at a threshold, is **connected components**: keep every pair with probability at or above a threshold as an edge, and each connected group of records becomes one cluster.

Connected components are transitive by construction: if r5 links to r6 and r5 links to r7, then r6 and r7 end up together even if they were never compared. That rescues pairs that blocking missed, and it is also the main danger, because a single wrong edge merges two whole clusters. To grade clusters against the truth, list the pairs each cluster implies (every two records it puts together). **Pairwise precision** is the share of implied pairs that are true matches; **pairwise recall** is the share of the 6 true pairs (3 inside each real 3-record company) that are implied.

**Animation: Clusters at three thresholds**
1. Edge labels show each candidate pair's match probability from lesson 4. r6-r7 (dashed) was never compared, so it has no score.
2. Threshold 0.95 keeps only r1-r2 and r5-r6. Six clusters: r3 and r7 are left alone. Pairwise precision 1.0, recall 2/6 = 0.33.
3. Threshold 0.8 adds the three 0.863 edges. Four clusters, exactly the truth. r6 and r7 join through r5 although they were never compared: precision 1.0, recall 1.0.
4. Threshold 0.3 also accepts the 0.311 edges to r4. Brightline Media is merged into Brightline Labs: the cluster implies 6 pairs, 3 of them wrong. Precision 6/9 = 0.67.

**Animation: Pairwise precision and recall of the clusters**
1. Threshold 0.95: every implied pair is right, but only 2 of 6 true pairs are found.
2. Threshold 0.8: all 6 true pairs found and no false ones on this toy data.
3. Threshold 0.3: recall stays 1.0 but 3 of the 9 implied pairs are false.

**Predict:** r6-r7 has the same comparison vector as r1-r4: fuzzy name, same city, no domain, probability 0.311. One is a true match, the other is not. What does this tell you?

*Answer:* The model cannot tell them apart: **identical evidence gives identical scores**. On these three fields, a typo of the same company and a different company with a similar name look the same. Only more evidence (another field, a labeled example, a reviewer) or transitivity through a third record can separate them. Here r6-r7 is rescued by r5; r1-r4 should stay out.

The dedupe docs give the classic warning: if A-B and B-C each have a 60% match probability, A-C gets only about 36% support from that chain (0.6 times 0.6), so pairwise probabilities are not transitive. dedupe therefore uses hierarchical clustering with centroid linkage instead of plain connected components. In its source, each scored pair becomes a distance $1 - P(\text{match})$, every unscored pair inside a connected group gets distance 1, SciPy's centroid linkage merges the closest groups first (the distance from a merged group to another record is computed from the distances to its members, roughly the distance to the group's middle point), and the tree is cut at distance $1 - \text{threshold}$.

Worked on r5 to r8 at threshold 0.5 (cut at distance 0.5): r5-r6 merge first at distance 0.003. The distance from {r5, r6} to r7 combines r5-r7 (0.137) with r6-r7, which was never scored and so counts as 1: SciPy's centroid formula gives $\sqrt{(0.137^2 + 1^2)/2 - 0.003^2/4}$ = 0.714. That is above the cut, so r7 stays alone, while connected components at 0.5 put r7 with r5 and r6. Centroid linkage only joins r7 at thresholds below 0.286. It is conservative where evidence is missing, which protects against chaining but loses the rescue that transitivity gave us. Whatever the method, evaluate the clusters against labels (the evaluation lesson shows how).

Once clusters exist, each gets a stable **canonical ID** and a display name. A common choice is the most frequent cleaned name or the most complete record in the cluster. New records are then linked to existing clusters (the reference-list case) instead of re-clustering everything, so IDs used in filters and analytics do not churn.

**Keeping IDs stable across reruns.** Each cluster needs an ID that filters and analytics can rely on, but reruns move records between clusters. A common rule: match each new cluster to the old ID it shares the most records with, keep that ID, mint a new ID when no unclaimed old ID overlaps, and when two old clusters merge, keep the ID of the larger overlap and record a redirect from the other one, so stored filters and links still resolve.

**Animation: Cluster IDs across three runs**
1. Run 1: {r1, r2, r3} gets ID A and {r5, r6, r7} gets B. Record r9 (`Brightline Labs`, Austin) has not arrived yet.
2. Run 2: new record r9 joins r1 and r2, and a model change splits r3 off. {r1, r2, r9} overlaps A on 2 records and keeps A; {r3} overlaps only A, already taken, so it gets a new ID C.
3. Run 3: r3 merges back. The merged cluster overlaps A on 3 records and C on 1, so A survives and C becomes a redirect to A. Saved filters on C keep working.

> **warn:** Watch cluster sizes. One low-threshold edge between two big clusters creates a giant cluster that silently merges thousands of records. Alert on clusters that grow suddenly, and require stronger evidence for edges that would join two large clusters.

> **key:** Blocking decides which pairs are compared, scoring decides which pairs are linked, and clustering decides which records share an ID. Tune the threshold on labeled data, because it trades false merges against missed merges.

**Quiz:** Using our scores, which threshold gives perfect clusters on the toy data?
A. 0.95
B. 0.3
C. Any threshold between 0.311 and 0.863, such as 0.8
D. No threshold, because r6-r7 was never compared

*Answer:* C. Any threshold between 0.311 and 0.863, such as 0.8. Any threshold above 0.311 and at most 0.863 accepts the five true edges and rejects the r4 edges. r6-r7 is not needed as a direct edge: connected components join r6 and r7 through r5.

**Quiz:** In a rerun, old cluster X (40 records) and old cluster Y (3 records) merge into one cluster that contains all 43. Under the largest-overlap rule, what happens to the IDs?
A. Both IDs are deleted and a new one is minted
B. Y survives because it is the newer cluster
C. X survives; Y is kept as a redirect to X so links stored with Y still resolve
D. Both IDs survive and point to the same cluster forever, with no redirect needed

*Answer:* C. X survives; Y is kept as a redirect to X so links stored with Y still resolve. The new cluster shares 40 records with X and 3 with Y, so X keeps its ID: the fewest stored references change. Y must not simply vanish, because profiles, saved searches and analytics tables may still hold it, so it becomes a redirect.

**Quiz:** Your entity graph has a cluster of 40,000 company records that should be about 30 companies. What is the most likely cause?
A. Blocking was too strict
B. A few false links between large clusters, chained by transitive connected components
C. The prior lambda was set too low

*Answer:* B. A few false links between large clusters, chained by transitive connected components. Strict blocking and a low prior both cause missed links, which make clusters too small. Giant clusters come from false edges: connected components chains them, so one bad edge between two big clusters merges both.

## Lesson 8: Evaluating entity resolution: labels, pairwise and cluster metrics

Every threshold so far was judged against a truth we wrote down for 8 records. On real data you need labels, and the obvious way to get them fails: label random pairs. In FEBRL1, 500 of 499,500 pairs match, about 1 in 1,000, so labelling 1,000 random pairs finds about one duplicate. Two ways that work: sample **candidate** pairs stratified by score band (some from each probability range, so the uncertain middle is well covered), and label **whole clusters**, checking each predicted cluster and its nearest neighbours, which yields many pair labels per decision.

**Pairwise metrics** treat each pair of records placed together as one prediction. With $R$ the predicted clusters and $S$ the true ones, pairwise precision is the share of predicted pairs that are true and pairwise recall the share of true pairs that are predicted. Matt Barnes's practitioner's guide to evaluating entity resolution (2015) points out that non-matching pairs are deliberately left out: there are $O(n^2)$ of them, so any metric that counts them (a false-positive rate, say) looks better and better as the database grows.

$$
P_{B^3} = \frac{1}{n}\sum_{x} \frac{|R(x) \cap S(x)|}{|R(x)|}, \qquad R_{B^3} = \frac{1}{n}\sum_{x} \frac{|R(x) \cap S(x)|}{|S(x)|}
$$
*B-cubed: R(x) is the predicted cluster containing record x and S(x) its true cluster. Score every record, then average over the n records.*

**B-cubed** (Bagga and Baldwin, 1998) scores each record instead of each pair. For record $x$, precision is the share of its predicted cluster that truly belongs with it, and recall is the share of its true cluster that ended up with it. Because every record counts once, a 100-record cluster weighs 100, not the 4,950 pairs it implies, so B-cubed is not dominated by the biggest entities.

**Animation: Per-record B-cubed scores on the toy**
1. Threshold 0.3 from lesson 7: clusters {r1, r2, r3, r4}, {r5, r6, r7}, {r8}. r1's predicted cluster has 4 records, 3 truly its own: precision 0.75. r4 is wrong in a cluster of 4: 0.25.
2. Averages: B3 precision 6.5/8 = 0.812, recall 1.0, F1 0.897. Pairwise on the same clusters: precision 0.667, recall 1.0, F1 0.8.
3. Threshold 0.95: six clusters, all pure, so precision is 1 everywhere. r3 and r7 hold only 1 of their 3 true records: recall 0.33. Average B3 recall 0.667 (pairwise recall 0.333).

**Predict:** Truth: one company with 100 records and 20 companies with 2 records each. System A splits 10 records off the big company, gets every small one right. System B keeps the big company whole but splits all 20 small ones into singletons. Which has the higher pairwise F1, and which the higher B-cubed F1?

*Answer:* **They disagree.** Pairwise F1: A 0.900, B 0.998, because A loses 900 of the 4,970 true pairs while B loses only 20. B-cubed F1: A 0.931, B 0.923, because B leaves 40 records (in 20 real companies) without their partner, while A hurts only the 10 split-off records badly. If each small company is a customer, B is the worse system, and pairwise metrics hide it.

**Animation: Pairwise vs B-cubed F1 on four clusterings**
1. Pairwise F1: 0.5, 0.8, 0.9 and 0.998. By this measure, splitting 20 small companies is nearly perfect.
2. B-cubed F1: 0.8, 0.897, 0.931 and 0.923. The last two swap order: a change from the third clustering to the fourth raises pairwise F1 and lowers B-cubed F1.

This is not a corner case. Menestrina, Whang and Garcia-Molina (VLDB 2010) found that common ER measures rank the same results differently, and Barnes's guide notes that mismatching two singletons barely moves pairwise metrics while splitting or joining two large clusters dominates them. Report pairwise precision and recall, which are easy to explain, next to a cluster measure such as B-cubed.

**Measured on a public benchmark.** We clustered the Splink model's FEBRL1 predictions from lesson 5 with connected components at several thresholds and scored them against the 500 true duplicate pairs (every true cluster has exactly 2 records, so the two metric families agree in direction here):

- 0.01: pairwise P 0.969, R 0.986; B3 P 0.992, R 0.993
- 0.5: pairwise P 1.0, R 0.974; B3 P 1.0, R 0.987
- 0.99: pairwise P 1.0, R 0.934; B3 P 1.0, R 0.967
- 0.999: pairwise P 1.0, R 0.876; B3 P 1.0, R 0.938

Recall stays below 1.0: 3 true pairs share none of the three blocking keys, and 4 more score below even 0.01.

**Animation: FEBRL1, Splink + connected components, by threshold**
1. Threshold 0.01: 503 clusters for 500 true entities. A few false links appear (pairwise precision 0.969).
2. Threshold 0.5: no false links left; 13 true pairs missed.
3. Threshold 0.99: precision still 1.0; recall falls to 0.934 as typo-heavy duplicates drop out.
4. Threshold 0.999: 562 clusters. Pairwise recall 0.876: raising the bar past the point where precision is already perfect only costs recall.

**Choosing thresholds.** dedupe's docs frame it as choosing an F-score that weights precision against recall for your use, then picking the threshold that maximizes it on labelled data, with the caveat that actively learned labels are not representative. A two-threshold Fellegi-Sunter setup also needs the review band to fit **review capacity**: count the pairs between the lower and upper thresholds and compare with how many a reviewer clears per day. On FEBRL1, 25 pairs fall between 0.1 and 0.99, an afternoon's work; on 100 million records the same band could be far too wide.

**Drift.** Data changes: a new source, a new form field, a change to the cleaning code. Keep a fixed labelled sample and re-score it after every model or normalizer change, label a fresh stratified sample periodically, and watch the cluster-size distribution, since a sudden giant cluster (the clustering lesson's warning) shows up there before anyone files a bug.

> **warn:** Pairwise metrics are dominated by large clusters: a 100-record entity implies 4,950 pairs, a 2-record entity one pair. On skewed data, a model can improve pairwise F1 while breaking many small entities. Always pair it with a per-record or per-cluster metric.

> **key:** Label candidate pairs stratified by score, or whole clusters, never random pairs. Report pairwise precision and recall plus B-cubed, pick the threshold for your precision-recall priorities, and size the review band to the people who will review it.

**Quiz:** A model change raises pairwise F1 from 0.90 to 0.99 but lowers B-cubed F1 from 0.93 to 0.92. What most likely happened?
A. The labels were corrupted
B. Precision improved and recall stayed the same
C. Pairwise F1 and B-cubed always move in opposite directions
D. It merged or repaired a few large clusters (many pairs) while breaking many small entities (few pairs each)

*Answer:* D. It merged or repaired a few large clusters (many pairs) while breaking many small entities (few pairs each). Pairwise metrics weigh an entity by its number of pairs, which grows with the square of its size; B-cubed weighs every record once. Gains on a few big entities can outweigh losses on many small ones only in the pairwise view, exactly as in the 90 + 10 versus 20-pairs example.

**Quiz:** Why is labelling 1,000 uniformly random record pairs a poor way to evaluate a deduplication system?
A. Almost all random pairs are non-matches (about 1 in 1,000 match in FEBRL1), so you learn almost nothing about recall or about the uncertain pairs
B. Random pairs are too hard for people to label
C. Random sampling is biased toward large clusters
D. Labels must come from the same blocks as training

*Answer:* A. Almost all random pairs are non-matches (about 1 in 1,000 match in FEBRL1), so you learn almost nothing about recall or about the uncertain pairs. Matches are a tiny fraction of all pairs, so a random sample is nearly all easy non-matches. Stratify candidate pairs by score band, or label whole clusters, to put the labelling effort where errors happen.

## Lesson 9: Companies and schools: registries, hierarchies, renames and acronyms

So far we deduplicated strings with no catalog. For companies and schools, public reference lists exist, so the main job becomes **linking** each string to an entry in a **knowledge base (KB)**: a list of entities, each with an ID, names, aliases and relations. A tiny example of why this is still hard: the string `UCL` is an alias of University College London and of UCLouvain in Belgium. The same pipeline applies (clean, generate candidates, score, decide), plus three problems specific to organizations: hierarchies, renames and ambiguous acronyms.

**Company registries.** The Legal Entity Identifier (LEI) is a 20-character alphanumeric code defined by ISO 17442 and administered by GLEIF. Its 'Level 1' data answers *who is who* (official name, registered address); its [Level 2 data](https://www.gleif.org/en/lei-data/access-and-use-lei-data/level-2-data-who-owns-whom) answers *who owns whom*: entities report their direct and ultimate accounting consolidating parent, collected since May 2017. LEIs exist only for entities that obtained one, so many small employers have none; national registers fill part of the gap (UK Companies House company numbers, the SEC's Central Index Key for US filers), and OpenCorporates aggregates many of them.

**Wikidata** is a free, editable KB. Each item has an ID (Q followed by a number), a label, a description and any number of aliases, and statements link items through properties (P followed by a number), such as *parent organization* (P749), *owned by* (P127), *country* (P17) and *official name* (P1448), which can carry start and end dates. It covers well-known companies and schools in many languages, but anyone can edit it, so pin a snapshot and re-check what you depend on.

**Legal forms vary by jurisdiction.** GLEIF's [ISO 20275 Entity Legal Forms list](https://www.gleif.org/en/about-lei/code-lists/iso-20275-entity-legal-forms-code-list) catalogs more than 3,600 legal forms with their local abbreviations. Counting active entries in its February 2026 file (our script): the abbreviation SA belongs to legal forms in 31 countries, Ltd in 27, SRL in 16, GmbH in 5 and Pvt Ltd in 3. Build the suffix-stripping table of the cleaning lesson from this list, keyed by country, and strip only at the end of a name.

**Animation: A company hierarchy in Wikidata and a filter on Google**
1. Wikidata (fetched November 2026): Google's current parent organization is XXVI Holdings, a holding company whose parent is Alphabet (the direct Alphabet statement ended in 2017). DeepMind has two P749 statements: Google from 2014 to 2015, and Alphabet since 2015 (preferred rank).
2. YouTube has no parent-organization statement at all; it reaches Google through a different property, owned by. A walker that follows only P749 never finds it.
3. Profiles store their entity ID plus its ancestor list. A Google filter matches profiles whose list includes Q95: YouTube if the walker follows P127; DeepMind's list holds only Alphabet unless the walker also follows the ended 2014 to 2015 edge.
4. A filter on Alphabet expands to the whole subtree. Whether a Google filter should include YouTube is a product decision; the data must make both answers possible.

Store each profile's entity ID **and** its list of ancestors, and filter by subtree with a simple membership test on that list. When the hierarchy changes (an acquisition, a spin-off), recompute the ancestor lists of the affected subtree. Keep the relation types you followed, so that *owned by* and *parent organization* can be included or excluded per use.

**Renames are not new entities.** Wikidata item Q380 (Meta Platforms) records three official names with dates: TheFacebook, Inc. from 29 July 2004, Facebook, Inc. from 2005 until 28 October 2021, and Meta Platforms, Inc. since 28 October 2021. One ID, a dated name history, and every name in the alias table. An acquisition is different: the acquired company keeps its own ID and gains a parent edge with a start date, so a filter can ask 'worked there after it was acquired'.

**Animation: One company ID, three official names (years since 2004)**
1. Q380's official names from Wikidata. The first switch is dated only to the year 2005.
2. A member typed `Facebook` for a job held from 2013 to 2016. Linked to Q380, it matches a filter on Meta, and it can still display the name the company had then.

**Schools.** In the US, IPEDS (the Integrated Postsecondary Education Data System) surveys every college, university and technical school that takes part in federal student aid each year, a natural reference list; worldwide, the open Research Organization Registry (ROR) gives universities and research institutes IDs with aliases, acronyms, labels in several languages and parent and child relations. Globally, Wikidata again helps, with the same problems as companies: **systems versus campuses** (University of California, Q184478, lists campuses such as UC Berkeley, UCLA and UCSF as subsidiaries), **ambiguous acronyms** (UCL), and **many scripts** (UC Berkeley has over 20 Chinese aliases).

**Worked example against a small public KB.** We fetched 6 Wikidata items on 23 November 2026 (MIT, University College London, UCLouvain, UC Berkeley, UCLA, the University of California system) with their English, French, Chinese and multilingual labels and aliases plus *short name* (P1813): 94 distinct cleaned alias strings. Pipeline: the cleaning lesson's NFKC and casefold, dots deleted (`M.I.T.` to `mit`), other punctuation to spaces, `univ` and `u` to `university`, `inst` to `institute`, `&` to `and`, and the words `the` and `at` dropped. Candidate generation is an exact alias lookup; if it fails, the nearest alias by Jaro-Winkler (from the fuzzy-matching course), accepted at 0.92 or above. An alias shared by two entities is reported as **ambiguous**, not guessed.

```
'MIT'                              exact      MIT          OK
'Massachusetts Inst. of Technology' exact     MIT          OK
'M.I.T.'                           exact      MIT          OK
'UC Berkeley'                      exact      UC Berkeley  OK
'Univ. of California, Berkeley'    exact      UC Berkeley  OK
'Berkley'                          fuzzy 0.946 UC Berkeley OK
'加州大学伯克利分校'                  exact      UC Berkeley  OK
'UCLA'                             exact      UCLA         OK
'University of California'         ambiguous  UC Berkeley, UC system
'UCL'                              ambiguous  UCL London, UCLouvain
'Université catholique de Louvain' exact      UCLouvain    OK
'UC Davis'                         nil (best 0.809)         OK
linked 9, correct 9: precision 1.000, recall 0.818 (of 11 strings with a KB entity)
```
*Output of our linking script over 12 hand-labelled strings, columns abridged (UC Davis is not in the 6-entity KB, so 'nil' is the right answer).*

**Animation: Best Jaro-Winkler score of each string against each entity's aliases**
1. After cleaning and abbreviation expansion, the MIT variants hit an alias exactly (1.0) and the typo Berkley scores 0.95 against `berkeley`.
2. Two rows score 1.0 twice: `University of California` is the system's label and also an alias of UC Berkeley; `UCL` is an alias of both universities. A score cannot break these ties.
3. Near misses: `ucl` scores 0.94 against `ucla`, and `uc davis` 0.81 against `uc louvain`. Short strings get high Jaro-Winkler scores from shared prefixes.

Ties need evidence beyond the string. Two rules fixed both ambiguous rows in our script: a **label beats an alias** (`University of California` goes to the system, whose label it is), and a **second field** from the profile picks among candidates: with a UK location, `UCL` resolves to University College London (country Q145); with a Belgian one, to UCLouvain (Q31). Without context it stays ambiguous and goes to review or back to the member.

**Predict:** We lower the fuzzy acceptance threshold from 0.92 to 0.80 to catch more typos. What happens to `UC Davis`?

*Answer:* **It is linked to UCLouvain** (0.809 against the alias `uc louvain`), a confident wrong answer where the correct output was *not in the KB*. Lowering a fuzzy threshold trades missing links for false ones, and the false ones are invisible unless you measure precision on strings whose answer is nil. Keep nil cases in every evaluation set.

**Fix it on the query side too.** An entity typeahead (autocomplete over the KB's labels and aliases) lets the recruiter pick an ID while typing: `UCL` shows both universities with their cities. Filters then run on IDs, not on text, and the same KB and cleaning serve the profile side, as the first lesson required.

> **warn:** Never fuzzy-match short acronyms. Jaro-Winkler rewards shared prefixes, so `ucl` scores 0.94 against `ucla`. Match acronyms exactly against an alias table, and treat any acronym with more than one entity as ambiguous until another field decides.

> **key:** Link to a KB with IDs, aliases and relations. Store entity ID plus ancestors for subtree filters, keep dated name histories so renames share one ID, and resolve acronyms with a second field or the user, never by string score alone.

**Quiz:** A recruiter filters on Meta. Should a profile listing `Facebook` for a job from 2015 match, and what data decides it?
A. No: the profile says Facebook, not Meta
B. Yes, but only if a fuzzy match between the two names is high enough
C. Yes: both names belong to one legal entity (Q380), so the alias table plus a dated name history map the 2015 string to the same ID
D. Only if the member edits the profile

*Answer:* C. Yes: both names belong to one legal entity (Q380), so the alias table plus a dated name history map the 2015 string to the same ID. Facebook, Inc. was renamed Meta Platforms, Inc. on 28 October 2021; it is the same entity. The link comes from the alias table and name history, not from string similarity, which between `facebook` and `meta` is near zero.

**Quiz:** A filter on Google misses every YouTube profile, although YouTube is part of Google. The ancestor lists were built by following parent organization (P749) edges. What is the cause?
A. In Wikidata, YouTube reaches Google only through owned by (P127), which the walker did not follow
B. YouTube profiles were never linked
C. Subtree filters cannot work on more than two levels
D. Google's ID changed

*Answer:* A. In Wikidata, YouTube reaches Google only through owned by (P127), which the walker did not follow. Relations in a KB are not uniform: the same business relationship can be stated with different properties. Follow every property you consider part of the hierarchy, and test subtree filters on known children.

## Lesson 10: Job titles: taxonomies, seniority and embeddings

The last lesson linked companies and schools to registries and knowledge bases. **Job titles** are linked to a reference **taxonomy**, a hierarchy of occupations, because titles that differ in every word can mean the same job. Two public taxonomies are common:

- O*NET-SOC 2019 (US Department of Labor): 1,016 occupations, coded by the SOC hierarchy (the US government's occupation codes, from lesson 1) plus a two-digit extension: in 15-1252.00, the first part, 15-1252, is the SOC code for Software Developers, and the 00 after the dot is the extension. Its [Alternate Titles](https://www.onetcenter.org/dictionary/30.1/mssql/alternate_titles.html) file (56,505 rows in release 30.1) maps titles people use to codes.
- **ESCO** (European Skills, Competences, Qualifications and Occupations, from the European Commission): takes its top four levels from ISCO-08 (the International Labour Organization's International Standard Classification of Occupations, 2008 edition), maps each occupation to exactly one ISCO-08 code, and stores preferred and non-preferred terms across its 28 languages.

**Animation: From a typed title to an O*NET-SOC code**
1. The member typed `Sr. SWE II`. No taxonomy lists that string.
2. An abbreviation table expands `sr` and `swe`; seniority tokens (`senior`, `II`) go to a separate field. What is left is the core title `software engineer`.
3. O*NET lists Software Engineer among the reported titles for 15-1252.00 Software Developers, so an alias lookup assigns that code.
4. The code sits in a hierarchy (shown: major group, broad group 15-1250 Software and Web Developers, Programmers, and Testers, detailed occupation; minor group 15-1200 omitted), so filters can widen from one occupation to a whole family.

Keeping seniority separate matters for search: a filter for *software developers* should match `Staff Software Engineer` and `Junior Developer`, while a separate seniority filter handles level. LinkedIn's engineering blog describes the same shape at scale: a title taxonomy (24K titles in 19 languages when the post was written) where similar titles roll up into a *supertitle* and supertitles into a *function* such as Engineering. Synonym phrases were found by clustering word2vec vectors (word2vec, from Google in 2013, learns a vector per word by training it to predict nearby words, so words used in similar contexts get similar vectors) and then validated by human taxonomists.

Seniority parsing needs an explicit rule table and its exceptions. Level words (junior, senior, staff, principal, lead, partner) and trailing numerals (I to IV) are stripped, with two guards: `Director of`, `Head of` and `VP of` name a role, not a level, so they are kept (`O*NET` lists Engineering Director under Architectural and Engineering Managers, 11-9041.00); and if stripping would leave nothing, the level word *is* the title, as for a school principal (`O*NET` lists Elementary Principal under 11-9032.00, Education Administrators, Kindergarten through Secondary). The trace runs 6 titles through such a parser.

**Animation: A rule-table seniority parser on 6 titles**
1. `Sr. SWE II`: punctuation goes, `swe` expands, the numeral `ii` becomes level 2 and `sr` becomes senior. Core title: software engineer.
2. `Director of Engineering` starts with a role prefix and is returned whole: here the level word is the job, which maps to engineering managers, not to engineers.
3. `Staff Nurse`: `staff` is stripped as a level, leaving nurse. The core is right, but O*NET lists Staff Nurse among the Registered Nurse titles: in nursing, staff does not mark the senior grade it marks in software.
4. `Principal, Lincoln High School`: the text after the comma is dropped, then stripping `principal` leaves nothing, so the guard keeps it as the title.
5. `Partner, Litigation`: the same guard keeps partner as the title. Whether that is a lawyer or a consultant depends on the employer, a field the parser never sees.
6. `Lead Generation Specialist`: `lead` is stripped as a level, leaving `generation specialist` with level lead. Wrong: here lead is part of the occupation (finding sales prospects).

When no alias matches, **sentence embeddings** help. A sentence embedding is a fixed-length vector computed from a whole piece of text, trained so that texts with similar meaning point in similar directions. **Cosine similarity** measures that: the dot product of two vectors divided by the product of their lengths, which is 1 for the same direction and near 0 for unrelated ones.

Sentence-BERT builds on BERT (Bidirectional Encoder Representations from Transformers, Google's 2018 pretrained text model). Used as a cross-encoder, BERT reads both sentences together and outputs a score, so every pair needs its own run: 10,000 sentences make about 50 million pairs, which the Sentence-BERT paper puts at about 65 hours. Sentence-BERT instead trains a siamese network, one network with shared weights applied to each sentence separately, so each sentence is embedded once and pairs are compared with cheap cosine similarity: about 5 seconds for the same search. You embed every taxonomy label and alternate title once, then embed each incoming title and take the nearest label (or use the top few as candidates, a form of blocking).

What the model was trained to do decides what its cosine scores mean. Sentence-BERT was fine-tuned on SNLI and MultiNLI, about 570,000 and 430,000 sentence pairs labelled entailment, contradiction or neutral, with a classifier on the two sentence vectors. The all-MiniLM-L6-v2 model used below was fine-tuned on over 1 billion sentence pairs with a **contrastive** objective, per its [model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2): given one sentence of a pair, pick its true partner from the other sentences in the batch by cosine similarity, with a cross-entropy loss. It learned to pull paraphrase-like pairs together, not what an occupation is; title-specific options start closer to the task, such as JobBERT (Decorte et al., 2021), which learns job titles from the skills in vacancies, the published ESCO to O*NET crosswalk, and commercial title taxonomies.

**Animation: Cosine similarity of titles to O*NET occupations**
1. Raw titles vs occupation names (computed with all-MiniLM-L6-v2, a small public embedding model). Most abbreviations score near noise: `Sr. SWE II` peaks at 0.25. `Software Eng. in Test` picks Software Developers (0.53) over the testers occupation (0.50): wrong.
2. After abbreviation expansion and seniority stripping, `software engineer` scores 0.82 and `registered nurse` 0.96. The test-engineer rows still lean the wrong way (0.68 and 0.65 vs 0.60).
3. Compare against each occupation's name plus O*NET reported titles and take the best. Both test rows now pick the testers occupation (0.92 and 0.96, via Software Test Engineer). Every row is right.

Read the last scene carefully. `Sales Engineer` scores 0.69 against `Software Engineer`, and `software engineer` scores 0.83 against `Software Test Engineer`: the gap between right and wrong is often 0.1 to 0.2. Embeddings rank candidates well but are poor at saying *no*. Production systems therefore combine them: aliases and rules first, embeddings to propose the top few codes, then a threshold on the margin (the gap between the best and second-best score) or a classifier (or an LLM restricted to a fixed list of IDs) to decide.

> **warn:** General-purpose embedding models do not know your abbreviations (`SWE` software engineer, `SDET` software development engineer in test, `RN` registered nurse) and blur words that share context (`sales engineer` vs `software engineer`). Expand abbreviations before embedding, match against many alternate titles rather than one label, and keep an *unknown* outcome instead of forcing the nearest code.

> **tip:** The same pattern serves schools and companies (lesson 9): an alias table for known variants (`MIT`), Fellegi-Sunter or a trained classifier for record pairs, embeddings to generate candidates, and a review queue for the uncertain middle.

**Quiz:** A raw title `Sr SDET` must map to an O*NET code. Which pipeline gets it right in the computed example?
A. Embed the raw string and take the nearest occupation name
B. Lowercase, then exact lookup in the occupation names
C. Expand abbreviations, strip seniority, then match against occupation names plus alternate titles
D. Strip seniority only, then embed and take the nearest occupation name

*Answer:* C. Expand abbreviations, strip seniority, then match against occupation names plus alternate titles. Raw abbreviations score near noise (`SDET` peaks at 0.25), and an exact lookup never finds `sr sdet`. Even after expansion, the occupation name alone picks Software Developers (0.68 vs 0.60). Matching against reported titles such as Software Test Engineer gives the testers occupation at 0.92.

**Quiz:** The parser turns `Lead Generation Specialist` into core `generation specialist` with level lead. What is the most robust fix?
A. Remove `lead` from the level table
B. Strip level words only from the end of the title
C. Lowercase the title before parsing
D. Before stripping, look up the full title (and multi-word phrases inside it) in the alias table of known titles, and strip level words only when the remainder is itself a known title

*Answer:* D. Before stripping, look up the full title (and multi-word phrases inside it) in the alias table of known titles, and strip level words only when the remainder is itself a known title. Removing `lead` breaks `Lead Nurse` and `Lead Engineer`. Checking known titles first keeps `lead generation specialist` intact, and requiring the remainder to be a known title stops stripping from producing nonsense like `generation specialist`.

**Quiz:** Why store seniority in a separate field instead of making `Senior Software Engineer` its own taxonomy entry?
A. Taxonomies cannot store adjectives
B. So that an occupation filter matches every level, and level can be filtered independently, without multiplying entries per occupation
C. Because embeddings cannot encode seniority

*Answer:* B. So that an occupation filter matches every level, and level can be filtered independently, without multiplying entries per occupation. Combining occupation and level multiplies entries and splits recall: a filter for software developers would have to enumerate every level. Two fields keep both filters simple and avoid one taxonomy entry per occupation and level.

## Sources

- [Fellegi and Sunter (1969), A Theory for Record Linkage, JASA](https://cs.cornell.edu/~shmat/courses/cs6434/fellegi-sunter.pdf)
- [Christen, A Survey of Indexing Techniques for Scalable Record Linkage and Deduplication (IEEE TKDE)](https://users.cecs.anu.edu.au/~Peter.Christen/publications/christen2011indexing.pdf)
- [Splink docs: the Fellegi-Sunter model](https://moj-analytical-services.github.io/splink/topic_guides/theory/fellegi_sunter.html)
- [Splink docs: blocking rules](https://moj-analytical-services.github.io/splink/topic_guides/blocking/blocking_rules.html)
- [dedupe docs: making smart comparisons](https://docs.dedupe.io/en/latest/how-it-works/Making-smart-comparisons.html)
- [dedupe docs: grouping duplicates](https://docs.dedupe.io/en/latest/how-it-works/Grouping-duplicates.html)
- [Unicode Standard Annex #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
- [Python docs: str.casefold and built-in string methods](https://docs.python.org/3/library/stdtypes.html)
- [O*NET-SOC 2019 taxonomy structure](https://www.onetcenter.org/taxonomy/2019/structure.html)
- [ESCO occupations pillar](https://esco.ec.europa.eu/en/classification/occupation_main)
- [LinkedIn Engineering: Building the LinkedIn Knowledge Graph](https://www.linkedin.com/blog/engineering/knowledge/building-the-linkedin-knowledge-graph)
- [Reimers and Gurevych (2019), Sentence-BERT](https://arxiv.org/abs/1908.10084)
- [Splink docs: training rationale (lambda, u by random sampling, m by EM)](https://moj-analytical-services.github.io/splink/topic_guides/training/training_rationale.html)
- [Splink docs: term-frequency adjustments](https://moj-analytical-services.github.io/splink/topic_guides/comparisons/term-frequency.html)
- [recordlinkage docs: datasets (FEBRL)](https://recordlinkage.readthedocs.io/en/latest/ref-datasets.html)
- [dedupe docs: matching records (logistic regression, active learning)](https://docs.dedupe.io/en/latest/how-it-works/Matching-records.html)
- [dedupe docs: choosing a good threshold](https://docs.dedupe.io/en/latest/how-it-works/Choosing-a-good-threshold.html)
- [Li et al. (2020), Deep Entity Matching with Pre-Trained Language Models (Ditto)](https://arxiv.org/abs/2004.00584)
- [Peeters, Steiner and Bizer, Entity Matching using Large Language Models](https://arxiv.org/abs/2310.11244)
- [Barnes (2015), A Practitioner's Guide to Evaluating Entity Resolution Results](https://arxiv.org/abs/1509.04238)
- [Bagga and Baldwin (1998), Entity-Based Cross-Document Coreferencing Using the Vector Space Model (B-cubed)](https://aclanthology.org/P98-1012/)
- [GLEIF: introducing the Legal Entity Identifier](https://www.gleif.org/en/about-lei/introducing-the-legal-entity-identifier-lei)
- [Wikidata: introduction to items, properties and aliases](https://www.wikidata.org/wiki/Wikidata:Introduction)
- [NCES: Integrated Postsecondary Education Data System (IPEDS)](https://nces.ed.gov/ipeds/)
