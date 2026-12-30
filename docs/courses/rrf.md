# Reciprocal Rank Fusion (RRF)

Fuse ranked lists using only positions: how 1/(k + r) trades outliers for agreement, RRF versus CombSUM, Borda and Condorcet, windows, weights, when score fusion wins, and a tuning lab on SciFact.

Search and retrieval · Core · 7 lessons · about 100 minutes · https://devdump.katkode.com/courses/rrf

Why it matters: RRF is the usual way to fuse hybrid result lists.

Prerequisites: [Hybrid search: fusing BM25 and dense retrieval](https://devdump.katkode.com/courses/hybrid-search.md)

## What you will learn

- Compute RRF scores by hand for several ranked lists and explain why ranks avoid score calibration
- Explain how k trades one system's top hit against agreement between systems
- Compare RRF with CombSUM, CombMNZ, Borda count and Condorcet fusion on the same runs
- Predict how window size, missing documents, ties and per-list weights change a fused list
- Decide when a tuned convex score combination should replace RRF
- Tune k and weights on a train split with ranx, measure the window's cost, and judge results with paired tests on held-out queries

## Lesson 1: Why fuse ranks instead of scores

In hybrid search you send one query to two retrievers, BM25 and a dense embedding index, and get back two ranked lists. You now need **one** list. This lesson uses a toy query with six results per list. The BM25 scores are unbounded positive numbers; the dense scores are cosine similarities that sit in a narrow band below 1.

**Animation: Two result lists for the same query**
1. BM25 returns D1 to D6 with scores from 18.4 down to 5.0. The dense retriever returns D3, D7, D1, D8, D2, D9 with cosines from 0.86 to 0.70.
2. Three documents (D1, D2, D3) appear in both lists. These overlaps are what fusion can reward: two independent systems agree on them.
3. D4, D5, D6 only matched lexically; D7, D8, D9 only matched semantically. A fused list must decide how a one-list document compares with a two-list document.

**Predict:** Suppose you just add the raw scores (a document missing from a list adds 0). Where does D7, the dense retriever's second-best hit, end up among the 9 documents?

*Answer:* Seventh. Its fused score is 0.84, below every BM25 document (the lowest, D6, has 5.0). The raw sum is the BM25 order with tiny cosine nudges: the dense retriever is effectively ignored because its numbers are on a smaller scale.

**Animation: Score fusion attempts on the toy lists**
1. Raw sum. BM25 scores dwarf cosines, so the order is D1, D2, D3, D4, D5, D6 and only then the dense-only documents.
2. Min-max normalize each list to [0, 1] first, then add. Better: D1 1.812, D3 1.575, D7 0.875. But D6 and D9 get exactly 0, the same as a document that was never retrieved.

Min-max scaling maps each list's lowest score to 0 and highest to 1, so every normalized value depends on the extremes of **this** query's result list. A single outlier score compresses everything else, and the last retrieved document is indistinguishable from a missing one. Scores also mean different things across queries: a BM25 score of 12 can be the best hit for one query and a weak hit for another.

Cormack, Clarke and Buettcher (SIGIR 2009) went the other way: throw the scores away and keep only each document's **rank** (its 1-based position) in each list. They called the result **Reciprocal Rank Fusion** and found it beat the best single system and the established Condorcet fusion on TREC data (the Text REtrieval Conference, a yearly NIST evaluation where many teams run their systems on the same queries).

$$
\mathrm{RRF}(d) = \sum_{r \in R} \frac{1}{k + r(d)}
$$
*R is the set of input rankings, r(d) is the rank of document d in ranking r (1 for the top), and k is a constant. Cormack et al. fixed k = 60 in a pilot study.*

A document that a list did not return adds nothing for that list (the Elasticsearch pseudocode increments the score only `if d in result(q)`). Every appearance adds at most $1/61 \approx 0.0164$ with $k = 60$. Below, scores are shown multiplied by 1000 to keep the digits readable.

**Animation: Computing RRF (k = 60) for the toy lists, scores x 1000**
1. Start with each document's rank in BM25 (B) and in the dense list (D). A dash means the list did not return it.
2. BM25 contributions 1000/(60 + r): rank 1 gives 16.39, rank 6 gives 15.15. The whole top 6 spans only 1.2 points.
3. Dense contributions use the same formula on dense ranks. D3 is dense rank 1, so it gets 16.39 there.
4. Add them. D1 (ranks 1 and 3) and D3 (ranks 3 and 1) tie at 32.27; D2 (2 and 5) is next at 31.51. Every two-list document beats every one-list document here.

> **key:** RRF needs only positions. Scores on different scales, scores that drift between index versions, even systems that expose no scores at all can be fused, because $1/(k + r)$ is the same function of rank for every input.

> **warn:** An RRF score is not a relevance probability. Its size depends on k and on how many lists were fused (Azure AI Search notes each query contributes at most about $1/k$), so do not apply a fixed threshold to it across queries or configurations.

**Quiz:** A new BM25 build multiplies every BM25 score by 3 (same order). What happens to the RRF-fused list?
A. Nothing: ranks are unchanged, so every RRF score is unchanged
B. BM25 now dominates the fusion, like the raw sum
C. Dense-only documents rise because BM25 is now relatively noisier
D. The fused list changes only if k is smaller than 3

*Answer:* A. Nothing: ranks are unchanged, so every RRF score is unchanged. RRF reads only r(d). Any monotone transformation of one system's scores leaves its ranks, and therefore the fused list, identical. A raw score sum would change; min-max would not change in this case either, but would under a non-linear transform.

**Quiz:** Why do D1 and D3 tie exactly in the toy example?
A. Rounding to two decimals hides the difference
B. RRF gives every document that appears in two lists the same score
C. Their rank pairs (1, 3) and (3, 1) contain the same ranks, and RRF sums the same terms in a different order
D. Both have the same BM25 score

*Answer:* C. Their rank pairs (1, 3) and (3, 1) contain the same ranks, and RRF sums the same terms in a different order. RRF depends only on the multiset of a document's ranks: the ranks it received, counted with repeats, ignoring which list gave which. 1/61 + 1/63 equals 1/63 + 1/61. D2 is also in two lists but with ranks (2, 5), so it scores lower: two-list documents are not all equal.

## Lesson 2: How k shapes the curve 1/(k + r)

Each list turns a rank into a contribution $f(r) = 1/(k + r)$. Only the **relative** sizes of these contributions matter for the final order, so compare every rank with rank 1. That ratio says how much more the top hit is worth than a hit further down.

$$
\frac{f(1)}{f(r)} = \frac{k + r}{k + 1} \qquad \frac{f(r)}{f(1)} = \frac{k+1}{k+r}
$$
*Rank 1 is worth (k + r)/(k + 1) times rank r. With k = 0 rank 1 is worth 10 times rank 10. With k = 10 it is worth 1.82 times, with k = 60 only 1.15 times, with k = 100 about 1.09 times.*

**Animation: Weight of rank r relative to rank 1: (k + 1)/(k + r)**
1. k = 60, the common default. Rank 10 keeps 87% of rank 1's weight and rank 100 still keeps 38%. The curve is gentle.
2. k = 0 is plain 1/r (the curve hugs the left edge): rank 2 is worth half of rank 1 and rank 10 a tenth. A single list's top hit dominates.
3. k = 10: a middle ground. Rank 10 keeps 55% of rank 1's weight.
4. k = 500: nearly flat. Every retrieved rank is worth almost the same, so fusion mostly counts how many lists returned a document.

Cormack et al. explain the shape: highly ranked documents matter more, but lower ranks should not vanish "as it would were, say, an exponential function used", and the constant k "mitigates the impact of high rankings by outlier systems." The next example makes the outlier effect concrete.

Take two lists. Document X is rank 1 in list A and absent from list B (one enthusiastic system). Document Y is rank 4 in both (two lukewarm systems that agree). X scores $1/(k+1)$ and Y scores $2/(k+4)$. Y wins exactly when $2k + 2 > k + 4$, that is when $k > 2$.

**Animation: Outlier X (rank 1 in one list) versus consensus Y (rank 4 in two)**
1. At k = 0, X scores 1.0 and Y 0.5: the single system's favorite wins easily.
2. The curves cross at k = 2, where both score 1/3. For every larger k, agreement beats one strong opinion.

**Predict:** At k = 60, document Z is rank 1 in list A and rank 30 in list B. Document W is rank 8 in both. Which ranks higher? What about at k = 0?

*Answer:* At k = 60, W wins: $2/68 = 0.0294$ versus $1/61 + 1/90 = 0.0275$. At k = 0, Z wins by a mile: $1 + 1/30 = 1.033$ versus $2/8 = 0.25$. Small k trusts each system's top hits; large k trusts agreement among systems.

Push this further. With k = 60, one appearance is worth between $1/61$ (rank 1) and $1/(60+W)$ at the bottom of a window of W results. A document in $m+1$ lists, even at the worst rank W in each, beats a document in $m$ lists at rank 1 whenever the inequality below holds. The left side is the worst the first document can score, m + 1 votes each worth $1/(k+W)$; the right side is the best the second can score, m votes each worth $1/(k+1)$. Clear the fractions: m + 1 times (k + 1) must exceed m times (k + W). Expand both sides and the m times k terms cancel, leaving m + k + 1 greater than m times W. Divide by m and the window must stay below 1 + (k + 1)/m.

$$
\frac{m+1}{k+W} > \frac{m}{k+1} \iff W < 1 + \frac{k+1}{m}
$$
*In words: the window W must be below 1 plus (k + 1) divided by m. With k = 60: two-list documents always beat one-list documents if each list returns at most 61 results; three-list beats two-list if each returns at most 31.*

> **key:** At the default k = 60 with typical windows (tens of results), RRF behaves like a vote count first (how many lists returned the document) and uses ranks mainly to order documents with the same count. Smaller k gives ranks more say; larger k makes it closer to pure vote counting.

How good was k = 60? The 2009 paper scored fusion with **mean average precision** (MAP), the standard TREC measure. For one query, walk down the ranked list and, at each relevant document, note the precision so far (relevant documents seen divided by the rank); average those values over all of the query's relevant documents, counting any never retrieved as 0. If a query has two relevant documents at ranks 1 and 3, that is (1/1 + 2/3)/2 = 0.83. MAP is the mean of this over all queries, so it rewards placing relevant documents high, and 1.0 is perfect. Their pilot fused 30 **runs**; a run, in TREC terms, is one system's ranked results for every test query.

**Animation: Cormack et al. pilot: MAP of RRF fusing 30 runs, by k**
1. MAP rises from 0.2072 at k = 0 to a broad plateau of about 0.214 to 0.215 between k = 30 and k = 100, and falls back to 0.2098 at k = 500.
2. Every k shown beat the best single system in this pilot (MAP 0.2016). The authors concluded k = 60 was near-optimal "but that the choice was not critical."

That pilot fused 30 configurations of one search engine. Bruch, Gai and Ingber (TOIS 2023, the ACM journal Transactions on Information Systems) fused just two systems (BM25 and a dense model) and found NDCG, the rank-discounted quality score from the hybrid search course, "swings wildly" when they gave each list its own constant, so k can matter more in two-list hybrid search than the 2009 plateau suggests. Lesson 6 returns to this, and lesson 7 measures k on real SciFact runs, where one shared k turns out to sit on a flat plateau.

> **warn:** Do not confuse RRF's k with the k of k-nearest-neighbors. Azure AI Search's docs stress that the RRF constant is "entirely separate" from the k that sets how many neighbors a vector query returns. Elasticsearch calls them `rank_constant` and `rank_window_size`.

**Quiz:** You raise k from 60 to 600 on a two-list hybrid search. Which description of the new fused order is most accurate?
A. It approaches the BM25 order, because BM25 lists are longer
B. It approaches ordering by the number of lists that returned each document, with ranks only breaking near-ties
C. It approaches the order of whichever list has the higher-quality top hit
D. It is unchanged, because k is added to every rank equally

*Answer:* B. It approaches ordering by the number of lists that returned each document, with ranks only breaking near-ties. Large k flattens 1/(k + r): every appearance is worth nearly 1/k, so documents found by both lists rise above all others and rank differences matter less. Adding k to every rank is not order-preserving after the reciprocal and the sum.

**Quiz:** With k = 0 (plain reciprocal rank), what failure do you expect when one of three fused systems is poor?
A. Its rank-1 document gets a full 1.0 and can jump above documents the two good systems both rank 2nd to 3rd
B. Its documents are ignored because 1/r is too small
C. Nothing, k only matters for ties
D. The fused list becomes identical to the poor system's list

*Answer:* A. Its rank-1 document gets a full 1.0 and can jump above documents the two good systems both rank 2nd to 3rd. At k = 0, rank 1 gives 1.0 while ranks 2 and 3 in two lists give 0.5 + 0.33 = 0.83. A bad system's favorite can beat documents that two good systems agree on. That is exactly the outlier effect k was chosen to damp.

## Lesson 3: RRF next to CombSUM, CombMNZ, Borda and Condorcet

Fusing ranked lists is an old problem, called **data fusion** or **metasearch** in the 1990s TREC literature. Cormack et al. built RRF as a simple unsupervised baseline and compared it with Condorcet and CombMNZ; knowing all four methods shows what RRF keeps and what it drops. We add a third run to the toy: a dense search for an LLM rewrite of the query.

**Animation: Three runs to fuse (rank 1 on the left)**
1. Ten distinct documents across three runs. D1, D2, D3 appear in all three. D7 is dense rank 2 and rewrite rank 1, but BM25 never returned it.
2. D7 (purple) is a strong two-list document. D2 (orange) is in all three lists but low in both dense runs (ranks 5 and 6). Watch where each method puts them.

**Score-based (Fox and Shaw, TREC-2, 1994).** They combined similarity values with CombMAX, CombMIN, CombMED, CombSUM, CombANZ and CombMNZ. The suffix names the rule applied to a document's scores across runs: MAX, MIN and MED take the largest, the smallest or the median, SUM adds them, ANZ divides the sum by the number of nonzero scores (an average over nonzero), and MNZ multiplies the sum by that number (multiply by nonzero). So CombSUM adds a document's scores across runs, and CombMNZ multiplies that sum by the number of runs that returned the document with a nonzero score, explicitly rewarding agreement. Both need scores on comparable scales, so in the toy we min-max normalize each run first.

$$
\mathrm{CombSUM}(d) = \sum_{r} s_r(d) \qquad \mathrm{CombMNZ}(d) = |\{r : d \in r\}| \cdot \sum_{r} s_r(d)
$$
*s_r(d) is the (normalized) score of d in run r, 0 if r did not return it. Fox and Shaw count nonzero similarities; min-max gives each run's last document 0, so we count runs that returned d, as Cormack et al. define it.*

**Borda count (Aslam and Montague, SIGIR 2001).** Each run is a voter ranking c candidates. The top candidate gets c points, the next c - 1, and so on; candidates a voter left unranked split the remaining points evenly. Here c = 10, so each run's six documents get 10 down to 5 points and the four it missed get 2.5 each.

**Condorcet fusion (Montague and Aslam, CIKM 2002).** For a pair of documents, each run votes for the one it ranks higher (in this toy, an unretrieved document counts as ranked below every retrieved one); the majority wins the pair. Sorting with that comparator yields the fused list in $O(nk \log n)$ time, where n is the number of documents and k here counts the input runs (not RRF's constant): a sort makes about $n \log n$ comparisons and each one polls all k runs. Majorities can form a cycle: if three runs rank a over b over c, b over c over a, and c over a over b, then a beats b, b beats c and c beats a, each 2 to 1, so no order satisfies every majority. Documents caught in such cycles are treated as ties, as is any pair whose vote splits evenly.

**Predict:** D7 is rank 2 and 1 in the two dense runs but missing from BM25. D2 is in all three, at ranks 2, 5 and 6. Under RRF with k = 60, which of the two ranks higher? And under the other four methods?

*Answer:* RRF puts **D2 third and D7 fourth**: D2 collects three votes of about 1/62 to 1/66, worth 46.67 (x 1000), while D7 collects two, worth 32.52. CombSUM, CombMNZ and Borda all put D7 third and D2 fourth or fifth, and Condorcet even puts D7 second, because two of three runs prefer D7 over D1. This is the vote-counting behavior from lesson 2 in action.

**Animation: Fused scores for the three runs, method by method**
1. RRF, k = 60 (x 1000). Three-list documents D3, D1, D2 sit near 47 to 48; two-list D7 and D8 near 32; one-list documents near 15.
2. CombSUM on min-max scores. The rewrite run's normalized scores (not shown before) are D7 1, D3 0.84, D8 0.58, D1 0.47, D10 0.26, D2 0. D7 (1.875) beats D2 (0.816), whose dense scores sit near each list's minimum.
3. CombMNZ multiplies by the number of runs: D2 rises to 2.449 (x 3) and passes D8, but D7 (3.75) stays ahead of it.
4. Borda points. D7 gets 9 + 10 + 2.5 = 21.5, D2 gets 9 + 6 + 5 = 20. The 2.5 consolation points for being unranked keep D7 in the race.
5. Condorcet: number of pairwise majority contests each document wins. D3 beats all 9 others; D7 beats 8 (everyone but D3), including D1 by 2 runs to 1.

**Animation: Condorcet: who wins each pair, and by how many runs**
1. D7 versus D1, BM25 run. BM25 never returned D7, so its rank is infinity, while D1 is rank 1. BM25 votes for D1.
2. Dense run: D7 is rank 2 and D1 rank 3, so this run votes for D7. The margin (one place) counts the same as any other margin.
3. Rewrite run: D7 rank 1, D1 rank 4. D7 wins the pair 2 runs to 1, so the sort places D7 above D1.
4. D7 versus D2: BM25 prefers D2 (rank 2 against missing), but the dense runs prefer D7 (2 against 5, 1 against 6). D7 wins 2 to 1, even though D2 appears in all three runs.
5. D3 versus D7: BM25 (3 against missing) and dense (1 against 2) prefer D3; only the rewrite run prefers D7. D3 beats D7, and D7 beats everyone else, so Condorcet ranks D7 second.

The trace shows what Condorcet keeps and what it drops. It keeps only **which** of two documents a run prefers, not by how much and not whether the run returned the loser at all: D2's BM25 rank 2 against a missing D7 is one vote, exactly like a one-place difference. RRF instead adds one reciprocal-rank vote, 1/(k + r), for each list a document appears in, so D2's three appearances (46.67 x 1000) outweigh D7's two (32.52).

**Animation: Final fused orders (best on the left)**
1. All five methods agree that D3 is first. They disagree on D7 (purple) and D2 (orange): RRF is the only one that ranks the three-list D2 above the two-list D7.
2. Ties: Borda and RRF tie D5 with D10 and D6 with D9. In Condorcet, D9 and D10 split 1 to 1 with each of D4, D5 and D6, and a split vote counts as a tie both ways, so those five form one tied group. Tied documents are shown in document-number order.

Which is right? The toy has no relevance labels, so none of them. What the 2009 paper measured: fusing four sets of TREC submissions, RRF's mean average precision (MAP) beat Condorcet in all four and CombMNZ in three; excluding the first pilot (used to choose k), over the other three pilots and the four TREC sets RRF beat Condorcet 7 of 7 times and CombMNZ 6 of 7. On LETOR 3 (Microsoft Research's LEarning TO Rank benchmark, version 3.0), CombMNZ edged RRF (0.6107 versus 0.6051, p about 0.2: if the two methods were truly equal, a gap at least this large would still show up about one time in five, so it is not statistically significant).

**Animation: Cormack et al. Table 2: MAP when fusing TREC submissions**
1. TREC 2004 Robust: RRF 0.3686 beats the best submitted run (0.3586), Condorcet (0.3652) and CombMNZ (0.3575).
2. TREC 3: here CombMNZ (0.4381) edges RRF (0.4350). Both beat the best single run (0.4226).
3. TREC 5: RRF 0.3394 versus best run 0.3165, the largest gain in the table.
4. TREC 9: the best run (0.3519) used a human in the loop and beats every fusion. RRF (0.2830) still beats the best automatic run (0.2801).

> **tip:** Cormack et al. point out a practical advantage over Condorcet: RRF needs no voting algorithm or global information, and "ranks may be computed and summed one system at a time", so it streams. Their conjecture for why RRF beats Condorcet: one or two systems that rank a document highly can lift it, whereas "a simple majority of weak preferences may overrule substantially stronger ones."

**Quiz:** Which of these methods needs each system's scores, not just its ranks?
A. Condorcet fusion
B. RRF
C. Borda count
D. CombMNZ

*Answer:* D. CombMNZ. CombSUM and CombMNZ add similarity values (Fox and Shaw combined similarities, typically normalized). Borda, Condorcet and RRF use only the order of each list, which is why they work when scores are missing or incomparable.

**Quiz:** You replace every BM25 score by its square root before fusing (same order). Which fused list can change?
A. Borda
B. CombSUM on min-max normalized scores
C. Condorcet
D. RRF

*Answer:* B. CombSUM on min-max normalized scores. A square root preserves order, so all rank-based methods are unaffected. Min-max scaling is affine (a shift and a stretch), so after a non-linear transform the normalized values, and therefore the sums, change. Score fusion is sensitive to how scores are shaped, not only to their order.

## Lesson 4: Ties, missing documents and the window size

Production engines never fuse full rankings of the collection. Each retriever returns its top W results, the **window**: `rank_window_size` per child retriever in Elasticsearch, the `k` of a vector query (and `maxTextRecallSize`, default 1,000, for the text query) in Azure AI Search, the set of hits that global-phase reranks in Vespa (the global phase is Vespa's last ranking stage, run once over the best hits gathered from all content nodes). A document outside a list's window contributes nothing from that list, exactly as if the list had never matched it.

**Animation: Fused top results as the window W grows (RRF, k = 60, scores x 1000)**
1. W = 2. Each list contributes only two documents. D1 and D3 each get one vote (16.39), D2 and D7 one vote each (16.13).
2. W = 3. D1 (BM25 1, dense 3) and D3 (BM25 3, dense 1) now collect a second vote and jump to 32.27.
3. W = 4. D4 and D8 enter. D2 is still tied with D7 at 16.13 because D2's dense rank (5) is just outside the window.
4. W = 6. D2's dense rank 5 now counts: it nearly doubles to 31.51 and pulls clear of D7. One extra window slot changed a document's score by 95%.

Because a second appearance is worth about as much as the first, truncation is a cliff: a document at rank W + 1 in a list gets 0 from it, while rank W gets $1/(k+W)$, almost as much as rank 1. A larger window lets documents just below the cut collect their second vote, at the cost of retrieving and scoring more candidates per list. Elasticsearch requires `rank_window_size` to be at least the page `size`.

> **warn:** Pagination: in Elasticsearch, if `from + size` (results skipped plus the page length) exceeds `rank_window_size` you get 0 results, and pages are only consistent while `rank_window_size` stays fixed. Changing W re-ranks everything, as the animation shows, so never vary it between page requests.

**What should a missing document get?** Three conventions appear in the sources:

1. **Contribute zero** (the RRF formula as Elasticsearch implements it). Equivalent to treating the rank as infinity, the same convention lesson 3 used for the Condorcet toy.
2. **Compute the real rank.** Bruch et al. computed missing scores and ranked documents within the union of candidates. Vespa's global-phase normalizers compute each input for every hit being reranked, so every hit has a rank on every signal.
3. **Penalty rank**, such as W + 1. A shortcut some code uses; it is not in the original paper.

Computing the real rank costs extra work. You score each missing document with the retriever that did not return it: a lexical query restricted to those document ids (for example an `ids` query used as a filter), and a dot product between the query vector and each missing document's stored vector. Then you rank all candidates within the union. On SciFact (lesson 7) with W = 100, the two top-100 lists share only 29.5 abstracts per claim on average, so every claim needs about 70 extra BM25 scores and 70 extra vector scores over a union of about 170, plus a second round of requests after both lists return.

**Animation: Missing document as zero versus as rank W + 1 = 7 (scores x 1000)**
1. Zero convention: two-list documents (about 32) sit far above one-list documents (about 15 to 16).
2. Rank-7 convention: every one-list document gains 1/67 = 14.93 and the gap nearly closes. D7 (31.05) is now within 0.46 of D2 (31.51); with a few more lists, order flips become likely.

**Ties.** RRF ties are common because the score depends only on the multiset of ranks: D1 (1, 3) and D3 (3, 1) tie exactly, as do D4 and D8 (rank 4 in a single list). The pages we read for Elasticsearch, OpenSearch and Azure do not document a tie-break rule, so make yours explicit, for example by best single rank, then by document id, so that results are deterministic across pages and replicas. Floating-point addition is not associative, so also sum the lists in a fixed order.

```
def rrf(runs, k=60, window=None, weights=None):
    """runs: list of ranked doc-id lists, best first."""
    weights = weights or [1.0] * len(runs)
    score, best = {}, {}
    for w, run in zip(weights, runs):          # fixed list order
        for rank, doc in enumerate(run[:window], start=1):
            score[doc] = score.get(doc, 0.0) + w / (k + rank)
            best[doc] = min(best.get(doc, rank), rank)
    # missing docs contribute 0; ties broken by best rank, then id
    return sorted(score, key=lambda d: (-score[d], best[d], d))

bm25  = ["D1", "D2", "D3", "D4", "D5", "D6"]
dense = ["D3", "D7", "D1", "D8", "D2", "D9"]
print(rrf([bm25, dense], window=4))
# ['D1', 'D3', 'D2', 'D7', 'D4', 'D8']
```
*A complete RRF with window, weights and a deterministic tie-break. D1 and D3 tie on score and best rank (1), so the id decides.*

**Quiz:** A product team lowers the per-list window from 50 to 10 to cut latency. Which effect on the fused list should they expect?
A. None, because RRF only looks at the top ranks anyway
B. Documents ranked 11 to 50 in one list lose that vote entirely, so some documents that both lists liked moderately drop below documents only one list returned
C. All RRF scores shrink by the same factor, so the order is unchanged
D. Ties disappear

*Answer:* B. Documents ranked 11 to 50 in one list lose that vote entirely, so some documents that both lists liked moderately drop below documents only one list returned. Each appearance in a window is worth roughly the same at k = 60, so losing a vote is a big change. A document at ranks 3 and 20 had two votes with W = 50 but has one with W = 10.

**Quiz:** Your fused results flicker between two orders on repeated identical requests. Which fix addresses the most likely cause?
A. Increase k
B. Normalize scores with min-max before RRF
C. Add an explicit tie-break (best single rank, then document id) after sorting by RRF score
D. Switch to CombSUM

*Answer:* C. Add an explicit tie-break (best single rank, then document id) after sorting by RRF score. Exact RRF ties are frequent (any two documents with the same multiset of ranks). Without an explicit secondary key their order depends on hash or arrival order. Changing k changes which documents tie but does not remove ties.

## Lesson 5: Weighted RRF and multi-query fusion (RAG-Fusion)

Plain RRF trusts every list equally. When you know one retriever is better for your traffic, **weighted RRF** multiplies each list's contribution by a weight $w_r$. Search engines expose this directly.

$$
\mathrm{wRRF}(d) = \sum_{r \in R} \frac{w_r}{k + r(d)}
$$
*Only the ratios between weights matter: multiplying all weights by the same constant scales every score equally and leaves the order unchanged.*

- **Elasticsearch** `rrf` retriever: an optional per-child `weight` (default 1.0, non-negative) that multiplies that retriever's contribution; `rank_constant` defaults to 60.
- **OpenSearch** `score-ranker-processor`: `combination.parameters.weights`, one value in [0, 1] per query clause, summing to 1.0; `rank_constant` in [1, 10000], default 60.
- **Azure AI Search**: a vector query `weight` multiplies that query's reciprocal-rank score before summing (default 1.0).
- **Vespa**: `reciprocal_rank(f, k)` (k defaults to 60) is an ordinary ranking-expression term in global-phase, and `reciprocal_rank_fusion(a, b)` is shorthand for their sum, so weights are just multipliers you write.

**Animation: Weighted RRF on the two-list toy (k = 60, scores x 1000)**
1. Weights (1, 1): plain RRF. Two-list documents near 32, then one-list documents ordered by their single rank.
2. BM25 1, dense 1.5. D3 (dense rank 1) now leads D1. Dense-only D9 (rank 6, 22.73) passes BM25-only D4 (rank 4, 15.62).
3. BM25 2, dense 1. The mirror image: D1 leads and all BM25-only documents (about 30) beat all dense-only ones (about 15).
4. OpenSearch-style weights (0.7, 0.3). Same ratio as (2.33, 1), so the order matches a BM25-heavy weighting; only the score scale differs.

A weight acts on whole votes. Because every rank in a window is worth nearly $1/k$ at k = 60, a weight of 1.5 mostly decides **which list's single-list documents come first**, and only lightly reorders documents both lists returned. That is a blunter tool than tuning α, the weight that mixes two normalized scores (lesson 6), in a score combination.

Bruch et al. point out a second, hidden knob: give each list its own constant, $1/(k_{\text{lex}} + r) + 1/(k_{\text{sem}} + r)$, with lex for the lexical BM25 list and sem for the semantic dense list. A larger constant flattens (discounts) that list. On the toy, $(k_{\text{lex}}, k_{\text{sem}}) = (10, 4)$ makes the dense list steep: D3 leads D1 by 276.9 to 233.8 (x 1000) and dense-only D7 (166.7) jumps above all BM25-only documents. In their experiments, the (10, 4) setting tuned on the in-domain datasets (MS MARCO, NQ and Quora, which the dense model was trained on) raised NDCG@1000 on MS MARCO (the score computed over the top 1000 results only) from 0.425 to 0.451 but cut HotpotQA from 0.675 to 0.621. HotpotQA asks questions whose answers need facts from two Wikipedia articles, and the dense model never trained on it, so it is out-of-domain.

Read each constant as the steepness of its list: the **smaller** constant makes that list's top ranks count for more. With $k_{\text{sem}} = 4$, dense rank 1 earns $1/5 = 0.2$ and dense rank 10 earns $1/14 = 0.071$, a factor of 2.8. With $k_{\text{lex}} = 10$, BM25 rank 1 earns $1/11 = 0.091$ and rank 10 earns $1/20 = 0.05$, a factor of 1.8. So (10, 4) lets the dense model's favorites lead, while BM25 acts more like a vote. A weight cannot do this: $w/(k + r)$ scales a list's whole curve but keeps the ratio between its ranks.

Engines differ in whether you can express it. Elasticsearch's `rrf` retriever has one `rank_constant` for all children, plus per-child weights, so per-list constants are not available there. Vespa's `reciprocal_rank(input, k)` takes its own k on every call in global-phase, so `reciprocal_rank(bm25(text), 10) + reciprocal_rank(closeness(field, embedding), 4)` is a valid expression. Anywhere else, fetch both lists and fuse in application code: the `rrf` function from lesson 4 needs only a list of constants in place of its single k.

**Predict:** OpenSearch requires weights that sum to 1, such as (0.7, 0.3). Elasticsearch takes any non-negative weights. Does Elasticsearch with weights (7, 3) produce the same fused order as OpenSearch with (0.7, 0.3), given the same k and lists?

*Answer:* Yes. Every score is multiplied by 10, which preserves the order. Only the ratio $w_1 / w_2$ matters, so (0.7, 0.3), (7, 3) and (2.33, 1) are interchangeable for ranking. The absolute score values differ, which matters only if something downstream reads them.

**Multi-query fusion.** RRF is not limited to different retrievers. **RAG** (retrieval-augmented generation) retrieves documents and hands them to an LLM as context for its answer, so the answer can draw on text the model never saw in training. **RAG-Fusion**, popularized by Adrian Raudaschl, asks an LLM to rewrite the user's question into several queries, runs a search for each, fuses the result lists with RRF, and passes the fused documents to the LLM to answer. Rackauckas (2024) evaluated it in a product-information chatbot at Infineon, a German semiconductor maker.

**Animation: RAG-Fusion pipeline**
1. The user question goes to an LLM, which writes several related queries (the reference repo asks for 4).
2. Each query runs its own vector search and returns a ranked list.
3. RRF fuses the per-query lists into one ranking; documents that many rewrites retrieve rise to the top.
4. The fused documents, the original question and the generated queries go to the LLM for the answer. This second, larger LLM call dominated the extra latency in the Infineon study.

**Animation: Fusing four rewrite queries (RRF, k = 60)**
1. Four rewrites, five passages each. Query 4 drifted: its top hit P9 appears in no other list.
2. P2 (ranks 1, 3, 1, 2) and P1 (2, 1, 3, 4) appear in all four lists and score 64.79 and 64.02 (x 1000). Two-list passages P5, P6, P4, P3 follow at about 31 to 32.
3. P9 was rank 1 for query 4 but lands 7th with 16.39. A single drifting rewrite cannot push its favorite to the top; the flip side is that one uniquely good rewrite cannot either.

> **warn:** Multi-query fusion has costs. In the Infineon study RAG-Fusion averaged 34.62 s versus 19.52 s for plain RAG (1.77 times slower in that deployment), mostly from the larger answer call, and some answers strayed off topic when the generated queries were not relevant enough. If the rewrites are near-duplicates, fusion just re-counts the same list.

**Quiz:** In a hybrid setup the dense retriever is clearly better on your traffic. You set Elasticsearch weights BM25 = 1, dense = 3 with k = 60 and windows of 20 results. What is the main effect?
A. Dense-only documents move above BM25-only documents, while documents both lists return stay on top
B. BM25 is ignored completely
C. The fused order is unchanged because RRF ignores weights when k = 60
D. Documents both lists return drop below dense-only documents

*Answer:* A. Dense-only documents move above BM25-only documents, while documents both lists return stay on top. A two-list document gets about (1 + 3)/61 at best and (1 + 3)/(60 + W) at worst, while a dense-only document gets at most 3/61, so agreement still wins as long as each window holds at most 21 results (4/(60 + W) > 3/61). The weight mainly reorders single-list documents and nudges the order among two-list ones.

**Quiz:** Why does a single off-topic rewrite in RAG-Fusion usually do limited damage to the fused list?
A. RRF uses the cosine scores, which are lower for off-topic results
B. The LLM answer step re-sorts documents by relevance
C. Its documents get at most one vote of about 1/61, while documents shared by several rewrites collect several votes
D. RRF detects off-topic queries and drops them

*Answer:* C. Its documents get at most one vote of about 1/61, while documents shared by several rewrites collect several votes. RRF knows nothing about topicality. The protection is structural: a document returned by only one of four lists can reach about 1/61, while documents several lists agree on get two to four votes. The same mechanism also buries a uniquely good rewrite's finds.

## Lesson 6: When score fusion beats RRF

RRF's strength, ignoring scores, is also its weakness. Bruch, Gai and Ingber (ACM TOIS 2023) compared it with a **convex combination** (CC) of normalized scores on BM25 plus a dense model (all-MiniLM-L6-v2, a small sentence-embedding model with 6 transformer layers) across MS MARCO and eight BEIR datasets (BEIR is a benchmark of varied retrieval tasks, built to test models on data they were not trained on). That model was fine-tuned on over a billion text pairs from many datasets, including MS MARCO, Natural Questions and Quora, so the authors call those three datasets in-domain and the rest out-of-domain. Their CC score is α times the normalized dense score plus (1 minus α) times the normalized BM25 score. Their preferred normalization, theoretical min-max, maps a score x to (x minus floor) divided by (the list's max minus floor), where the floor is the lowest score the function can ever give. TM2C2 is the pairing: TM2 for T-M-M, theoretical min-max, and C2 for C-C, convex combination.

$$
f_{\text{CC}}(d) = \alpha \, \phi(f_{\text{sem}}(d)) + (1 - \alpha)\, \phi(f_{\text{lex}}(d)), \qquad \phi_{\text{tmm}}(x) = \frac{x - \inf f}{\max_{\text{list}} f - \inf f}
$$
*TM2C2 is CC with theoretical min-max scaling: the floor is the score's smallest possible value (0 for BM25, -1 for cosine), not the smallest score in this list.*

Consider a query where BM25 barely separates its hits (11.9, 11.7, 11.6, 11.4 for A, B, C, E) but the dense model has one clear winner: C at 0.91, then A 0.52, B 0.51, F 0.50. The ranks are BM25 (A, B, C, E) and dense (C, A, B, F).

**Predict:** Under RRF (k = 60), which document is first: A (ranks 1 and 2) or C (ranks 3 and 1)? And under CC with α = 0.8?

*Answer:* RRF puts **A** first: $1/61 + 1/62 = 0.03252$ versus $1/63 + 1/61 = 0.03227$. CC puts **C** first (0.995 versus 0.837), because C's dense lead (0.91 versus 0.52) is large while A's BM25 lead (11.9 versus 11.6) is tiny. RRF sees only that A beats C in one list and C beats A in the other.

**Animation: Same ranks, different score gaps**
1. RRF (x 1000). A 32.52 edges C 32.27: RRF cannot tell a 0.39 cosine gap (C over A) from a 0.01 gap (A over B).
2. CC with tmm scaling, α = 0.8. C gets 0.995, far ahead of A (0.837): the dense model's confidence carries through.
3. Now shrink C's cosine to 0.525, still rank 1. It becomes the dense max, so A's normalized cosine jumps: A 0.997 now edges C 0.995. RRF's scores are exactly the same as in the first scene, while one changed cosine flipped the convex combination's winner.

Simplified: in this toy a document missing from a list adds 0 on that side; Bruch et al. compute the real missing score instead. Their formal point is that RRF is not Lipschitz continuous in the scores. A function is Lipschitz continuous when its output can move by at most a fixed constant times how far its input moved. RRF breaks this: a tiny score change that swaps two ranks causes a jump, while a huge score change that keeps ranks does nothing. A smoothed RRF (SRRF) replaces each hard rank with a soft one: 0.5 plus, over the list's documents, a sigmoid of (their score minus this score), which adds near 1 for each document that scores clearly higher and near 0 for each that scores clearly lower. A parameter β sets how sharp the sigmoid is. SRRF scored higher than RRF on every dataset in their Table 4.

$$
\tilde{\pi}_o(d) = 0.5 + \sum_{d' \in R_o} \sigma\big(\beta\,(f_o(d') - f_o(d))\big), \quad \sigma(x) = \frac{1}{1 + e^{-x}}, \quad \mathrm{SRRF}(d) = \sum_o \frac{1}{k + \tilde{\pi}_o(d)}
$$
*Soft rank of d in list o: R_o is the list's documents, f_o their scores. The sum includes d, whose own term is sigmoid(0) = 0.5, so a clear winner gets about 1. As beta grows, each sigmoid becomes 0 or 1 and the soft rank becomes the hard rank, while the Lipschitz constant grows with beta.*

Apply it to the A, B, C, E example with k = 60 (a missing document adds 0 on that side, as before). At $\beta = 10$, A's BM25 leads of 0.2 to 0.5 are only partly counted, so its soft BM25 rank is 1.17 instead of 1, while C's dense lead of 0.39 counts almost fully: C's soft dense rank is 1.05, and A's is 2.91 because A, B and F sit within 0.02 of each other. SRRF gives C 32.30 and A 32.24 (x 1000): score-aware, like the convex combination. At $\beta = 1000$ the soft ranks equal the hard ones and SRRF returns RRF's 32.52 for A and 32.27 for C.

**Animation: SRRF of A and C (x 1000) as the sigmoid sharpness beta grows**
1. beta = 1: every sigmoid is near 0.5, all soft ranks sit near 2.5 and the scores bunch together (C 32.06, A 32.04). Too smooth to rank well.
2. beta = 10: C 32.30 leads A 32.24. C's large dense gap counts; A's small BM25 gaps count only partly. This is the score-aware regime.
3. The curves cross near beta = 18.8. Beyond it, A's BM25 rank 1 counts more and more as a full rank.
4. beta = 1000: soft ranks are hard ranks, so SRRF equals RRF: A 32.52, C 32.27. Bruch et al. fixed beta by tuning (40 with k = 60 in their Table 4).

In their Table 4 (NDCG@1000, or @100 on SciFact), SRRF with k = 60 and $\beta = 40$ beat plain RRF(60) on every dataset, for example HotpotQA 0.695 versus 0.675 and SciFact 0.740 versus 0.730, though only some gains were significant (HotpotQA was, SciFact was not), and TM2C2 ($\alpha = 0.8$) still scored higher than SRRF(60, 40) on all nine. They read this as evidence that keeping some score information, a smaller Lipschitz constant, is what helps.

The table below reports NDCG@1000 for TM2C2, default RRF(60, 60), a lightly tuned RRF(5, 5) and the in-domain-tuned RRF(10, 4) on MS MARCO and NQ (Natural Questions: real Google search queries answered from Wikipedia), both in-domain, and on out-of-domain BEIR sets: HotpotQA, FEVER (Fact Extraction and VERification: claims to check against Wikipedia) and FiQA (financial question answering).

**Animation: Bruch et al. Table 3: NDCG@1000, TM2C2 (α = 0.8) versus RRF variants**
1. MS MARCO (in-domain for the dense model). TM2C2 0.454 beats RRF(60, 60) 0.425. RRF tuned to (10, 4) almost catches up at 0.451.
2. NQ (in-domain). TM2C2 0.542, RRF(60, 60) 0.514; the tuned (10, 4) reaches 0.528.
3. HotpotQA (out-of-domain). TM2C2 0.699, RRF(60, 60) 0.675, and the in-domain-tuned RRF(10, 4) collapses to 0.621.
4. FEVER (out-of-domain). Same pattern: TM2C2 0.744, RRF(60, 60) 0.721, RRF(5, 5) 0.727, and the tuned RRF(10, 4) 0.649.
5. FiQA (out-of-domain). TM2C2 0.496 versus RRF(60, 60) 0.464. TM2C2 beat default RRF on all nine datasets in the table.

Two more findings matter for practice. Tuning α is **sample-efficient**: with under 5% of each training set, often a small set of queries, TM2C2's α converged regardless of domain shift. And the choice of normalization (min-max, z-score, theoretical min-max) mattered little once α was tuned, but **some** normalization was essential: adding unnormalized BM25 to cosine scores badly hurt in-domain quality.

RRF still earns its place. Chen et al. (2022), whose zero-shot results (models tested on datasets they were never trained on) motivated Bruch's study, found RRF-fused hybrids strong zero-shot, although in domain RRF diluted their strong dense model (the hybrid search course shows the numbers). Use it when:

- you have no labeled queries to tune α, or traffic shifts too fast to keep it tuned;
- some inputs expose no scores, or scores whose scale drifts (remote engines, rerankers, LLM-generated lists);
- you fuse many lists, such as multi-query RAG, where per-list score calibration is impractical;
- you need a robust baseline that is easy to explain and stream.

Prefer a tuned score combination when scores are available and meaningful, a few dozen labeled queries exist, and one retriever's confidence (a large score gap) carries real signal.

> **key:** RRF trades information for robustness: it ignores how far apart scores are, so it cannot be fooled by scale, but it also cannot use a confident gap. With labels and comparable scores, a tuned convex combination usually wins; without them, RRF is the safe default.

> **warn:** Tuning RRF is not free robustness. Bruch et al. found that per-list constants tuned in-domain generalized poorly on most out-of-domain sets (HotpotQA fell from 0.675 to 0.621 and FEVER from 0.721 to 0.649; FiQA was the exception), while a convex combination's single α transferred well. If you tune, validate on traffic that looks like production. Lesson 7 tunes on a train split and checks on held-out SciFact claims.

**Quiz:** An internal search fuses BM25 with a dense model. You have 300 labeled queries from real traffic, and both retrievers expose stable scores. What does the evidence suggest?
A. Tune a convex combination of normalized scores (one α) and compare it against RRF on held-out queries
B. Use CombMAX, since it keeps the best score
C. Tune separate RRF constants per list, since that has more parameters
D. Keep RRF with k = 60; tuning anything overfits

*Answer:* A. Tune a convex combination of normalized scores (one α) and compare it against RRF on held-out queries. Bruch et al. found a convex combination with one tuned α beat RRF in and out of domain and converged with few labeled queries. Per-list RRF constants helped in-domain but mostly generalized poorly out-of-domain. Always confirm on held-out data.

**Quiz:** Which situation most favors RRF over score fusion?
A. Both systems return calibrated probabilities of relevance
B. One input is a third-party search API that returns only an ordered list of URLs
C. The dense model often has one very confident top hit far above the rest
D. You have thousands of labeled queries and a stable index

*Answer:* B. One input is a third-party search API that returns only an ordered list of URLs. With no scores at all, rank fusion is the natural option. Calibrated probabilities, confident score gaps and plenty of labels are all cases where score information helps and a convex combination tends to do better.

## Lesson 7: Fuse, tune and test RRF on real SciFact runs

Every number so far came from a toy or a paper. Now fuse real runs. The collection is BEIR's **SciFact**: 5,183 scientific abstracts, 809 training claims with judgments (used only for tuning) and 300 test claims (used once, for reporting). The inputs are the two systems the earlier courses measured: BM25 with the setup from *BM25: saturating, length-normalized term weighting* (0.677 nDCG@10 on test) and cosine search with the small embedding model all-MiniLM-L6-v2 (0.645). Each list is cut to its top 100 per claim, so W = 100. All results below are from one run, on a laptop CPU, of the scripts shown plus a longer version of them (for TM2C2, the third list and the per-claim paired tests): they are this run's numbers, not general facts about RRF.

The tool is **ranx**, a Python library for ranking evaluation and fusion. A `Run` maps each query id to {document id: score} and `Qrels` holds the judgments. `fuse` normalizes and fuses (`rrf`, `sum` for CombSUM, `mnz` for CombMNZ, `wsum` for a weighted sum); `optimize_fusion` grid-searches a method's parameters on labelled queries; `compare` scores several runs and runs a paired test between every pair: the two-sided paired t-test here, or Fisher's randomization test. The lesson *Lab: build and measure a hybrid pipeline on SciFact* in *Hybrid search: fusing BM25 and dense retrieval* uses these same runs to measure overlap and tune the convex combination's alpha; this lesson tunes RRF's own knobs.

```
from ranx import Qrels, Run, fuse, optimize_fusion, compare

def load(path, W=100):                    # TREC run file, keep top W per query
    d = {}
    for line in open(path):
        qid, _, doc, rank, score, _ = line.split()
        if int(rank) <= W: d.setdefault(qid, {})[doc] = float(score)
    return Run(d)

q = {s: Qrels.from_file(f"qrels.{s}.txt", kind="trec") for s in ("train", "test")}
tr = [load(f"{n}.train.run") for n in ("bm25", "minilm")]
te = [load(f"{n}.test.run") for n in ("bm25", "minilm")]

best = optimize_fusion(q["train"], tr, norm=None, method="rrf",
                       metric="ndcg@10", show_progress=False)
print(best)                               # ranx tries k = 10, 20, ..., 100

runs = te + [fuse(te, norm=None, method="rrf", params={"k": 60}),
             fuse(te, norm=None, method="rrf", params=best),
             fuse(te, norm="min-max", method="sum"),
             fuse(te, norm="min-max", method="mnz")]
for r, n in zip(runs, ["BM25", "MiniLM", "RRF k60", "RRF k10", "CombSUM", "CombMNZ"]):
    r.name = n
print(compare(q["test"], runs, metrics=["ndcg@10", "recall@100"],
              stat_test="student", max_p=0.05))
```
*Condensed output:
{'k': 10}
BM25 0.677 / 0.919, MiniLM 0.645 / 0.925, RRF k60 0.718 (a b) / 0.948 (a b), RRF k10 0.720 (a b) / 0.948 (a b), CombSUM 0.732 (a b c d) / 0.948 (a b), CombMNZ 0.736 (a b c d) / 0.948 (a b). Each pair is nDCG@10 / recall@100; letters mark runs it beats at p < 0.05.*

How to read the report: each run gets a letter, and a letter after a score means "significantly better than that run" at the chosen `max_p`. RRF with k = 60 beats both inputs: +0.040 over BM25 (paired t-test p = 0.0006; 71 claims improve, 27 get worse, 202 are unchanged), and recall@100 rises from 0.919 and 0.925 to 0.948 because the fused top 100 draws on both lists (the hybrid lab's 0.962 is the recall of the whole union of about 170 abstracts, before the cut to 100). ranx's tuned k = 10 (it tries 10, 20, ..., 100) scores about 0.003 higher than k = 60, which is not significant. The pick itself is a near-tie: on train k = 10 beat k = 20 by only 0.0003 (0.7252 versus 0.7249). CombSUM on min-max scores is the hybrid lab's convex combination at alpha 0.5 (equal weights, scaled by 2), and it reproduces that lab's 0.732 (its min-max, missing 0 bar), +0.015 over RRF k60 (p = 0.03). CombMNZ gains 0.018 (p = 0.001).

**Animation: SciFact test nDCG@10 by fusion method (300 claims, W = 100)**
1. Both inputs alone, then RRF with the default k = 60: 0.718, significantly above BM25 (0.677) and MiniLM (0.645).
2. Tuned RRF. k = 10 (ranx's grid) gives 0.720 and k = 1, the best of a wider grid on train, 0.716. Neither differs significantly from k = 60 (p = 0.55 and 0.79).
3. Score fusion. CombSUM 0.732 (p = 0.031 versus RRF k60) and CombMNZ 0.736 (p = 0.001) win here; TM2C2 with alpha tuned on train to 0.8 reaches 0.730 (p = 0.053, not significant).

The direction matches lesson 6. Bruch et al. report SciFact at NDCG@100 with a different BM25 (PISA, $k_1 = 0.9$, $b = 0.4$) and missing scores computed: TM2C2 0.753 versus RRF(60) 0.730. Our runs give 0.747 versus 0.740 at NDCG@100, a smaller gap than theirs (at nDCG@10 our TM2C2 gain is not significant, p = 0.053), with min-max CombSUM at 0.754. Our TM2C2 scores a document missing from a list as 0 on that side; the hybrid search lab's *theoretical, true scores* bar computes the missing side for every document in the union instead, which raises it by about 0.006, to 0.736 nDCG@10; its caption gives the same 0.730 for missing = 0. A small gain. Score fusion is available in engines too: Elasticsearch's `linear` retriever sums per-child weights times normalized scores, with a `minmax` normalizer.

**Predict:** On the 809 training claims, k = 1 is the best of 14 values from 1 to 500: 0.7304 nDCG@10, 0.012 above k = 60 (paired p = 0.02). What do you expect on the 300 test claims?

*Answer:* **No gain: 0.7156 against 0.7176 for k = 60**, a difference well within noise (p = 0.79; 24 claims up, 33 down). On train, nDCG@10 falls steadily as k grows; on test the whole range k = 1 to 500 spans only 0.7156 to 0.7231, with no clear trend. A train-split gain, even a significant one, is a hypothesis about new queries, and here it did not hold.

**Animation: nDCG@10 versus k, train (809 claims) and test (300 claims)**
1. Train: a steady slope from k = 1 (0.7304) down to k = 500 (0.7145). Tuning on train picks k = 1.
2. Test: k = 1 is now the worst cell (0.7156) and the best is k = 20 (0.7231). Every value from 1 to 500 lies within 0.008, a plateau like Cormack et al.'s.
3. k = 60 sits mid-plateau on test (0.7176). Both rows use the same top-100 windows; only k changes.

Could you report k = 20? A paired test even says it beats k = 60 on test (+0.0055, p = 0.03, with 17 claims up and 7 down). But k = 20 was found by looking at the test claims after trying 14 values, which is exactly what the train split exists to prevent: with 14 tries, one reaching p = 0.03 by chance is unsurprising. The `compare` report has the same issue in a milder form: it tests every pair (15 pairs for 6 runs) without correcting for the number of tests, so treat a lone p near 0.05 with care.

```
from ranx import Qrels, Run, evaluate
# load(), q, tr, te as in the previous block

def rrf(runs, ks, ws=None, W=100):        # per-list k and weight, top-W window
    ws, out = ws or [1.0] * len(runs), {}
    for run, k, w in zip(runs, ks, ws):
        for qid, docs in run.to_dict().items():
            ranked = sorted(docs, key=docs.get, reverse=True)[:W]
            for r, doc in enumerate(ranked, 1):
                o = out.setdefault(qid, {}); o[doc] = o.get(doc, 0) + w / (k + r)
    return Run(out)

nd = lambda s, run: round(evaluate(q[s], run, "ndcg@10"), 4)
for k in (1, 10, 20, 60, 500):
    print("k", k, nd("train", rrf(tr, [k, k])), nd("test", rrf(te, [k, k])))
grid = [1, 2, 5, 10, 20, 40, 60, 100, 200]
print("per-list", max((nd("train", rrf(tr, [a, b])), a, b) for a in grid for b in grid))
print("weights", max((nd("train", rrf(tr, [60, 60], [w, 1 - w])), w) for w in (.3, .4, .5, .6, .7)))
for W in (10, 20, 50, 100):
    run = rrf(te, [60, 60], W=W)
    print("W", W, nd("test", run), round(evaluate(q["test"], run, "recall@100"), 3))
```
*Abridged from the script we ran. Output (train, test): k 1 0.7304 0.7156; k 10 0.7252 0.7202; k 20 0.7249 0.7231; k 60 0.7186 0.7176; k 500 0.7145 0.7167. Per-list best (1, 1), 0.7304; weight best 0.5, 0.7186. W 10 to 100: nDCG@10 0.7122 to 0.7176, recall@100 0.870 to 0.948.*

The other knobs find nothing either. A grid of 81 per-list constant pairs on train picks (1, 1), the same as a single k = 1, and BM25 weights from 0.3 to 0.7 (dense gets 1 minus that) pick 0.5, plain RRF, with 0.7 a near-tie behind it (0.7183 versus 0.7186). Lesson 5 explained why weights are blunt at k = 60; on this pair of runs they add nothing measurable.

**Animation: RRF (k = 60) on SciFact test as the window W grows**
1. Recall@100 of the fused list: 0.870, 0.921, 0.944, 0.948. At W = 10 the fused list holds at most 20 abstracts (16.6 on average), so relevant ones below the cut are simply gone.
2. nDCG@10 barely moves: 0.712, 0.714, 0.715, 0.718. W = 10 versus 100 is not significant (p = 0.41), and on train W = 10 was even 0.004 higher.

So on this collection lesson 4's cliff shows up in **recall** at depth, while nDCG@10 changed for only 44 of 300 claims, in both directions (the top 10 itself differed for 293 claims, but for most of them no relevant abstract moved). Choose W for whatever consumes the fused list, such as a reranker's depth or the documents passed to an LLM, and measure recall at that depth.

Adding a third list helps only if it carries new signal. A second embedding model, bge-small-en-v1.5 (queries prefixed with its retrieval instruction), scores 0.713 alone on test. Three-list RRF reaches 0.730, +0.017 over bge alone but not significant (p = 0.10); on train it was 0.001 below bge alone. A clearly weaker list can even pull RRF below its best input, as the hybrid search lesson *When fusion hurts, and weighting per query* shows with a title-only BM25.

> **key:** Fusion tuning workflow: fix W for the next stage, choose parameters on a train split only, evaluate the chosen setting on held-out queries once, and report the difference with a paired test. In this SciFact run, RRF's default k = 60 was within noise of every tuned variant, while min-max CombSUM and CombMNZ beat it on both train and test (test p = 0.03 and 0.001).

> **warn:** One collection, two retrievers and 300 test claims prove little about your traffic. SciFact has about one relevant abstract per claim, so most claims do not move at all between configurations (202 of 300 for RRF versus BM25). Rerun this on your own judged queries before changing a production default.

**Quiz:** Tuning per-list RRF constants on train gave +0.012 nDCG@10 over RRF(60) (p = 0.02). On the held-out test claims the tuned setting is 0.002 lower (p = 0.79). Ship it?
A. Yes: the train gain was significant, and train has more queries than test
B. Yes, but only after re-tuning the constants on the test claims
C. No: switch to k = 500, since large k is safest
D. No: the gain did not transfer to held-out queries, so keep k = 60 (or test a score fusion, which held up in this run)

*Answer:* D. No: the gain did not transfer to held-out queries, so keep k = 60 (or test a score fusion, which held up in this run). A train-split gain is only a hypothesis; the held-out test is the check, and it found nothing. Re-tuning on test leaks the test set into the choice. k = 500 is not safer, just another untested choice. In this SciFact run, min-max CombSUM and CombMNZ beat RRF(60) on both train and test, so a score fusion is the better thing to test next.

**Quiz:** Your RRF window drops from W = 100 to W = 10 to save latency. On SciFact, which measurement shows the cost most clearly?
A. nDCG@10, which falls by about 0.2
B. Nothing changes, since RRF only looks at ranks
C. Recall@100 of the fused list, which falls from 0.948 to 0.870
D. The RRF k that ranx selects

*Answer:* C. Recall@100 of the fused list, which falls from 0.948 to 0.870. With W = 10 the fused list holds at most 20 documents, so relevant abstracts beyond them are lost, and recall at depth shows it. nDCG@10 moved only 0.005 and not significantly: nDCG@10 changed for just 44 of 300 claims, some up and some down.

## Sources

- [Cormack, Clarke, Buettcher: Reciprocal Rank Fusion outperforms Condorcet and individual rank learning methods (SIGIR 2009)](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)
- [Fox and Shaw: Combination of Multiple Searches (TREC-2, 1994)](https://trec.nist.gov/pubs/trec2/papers/txt/23.txt)
- [Aslam and Montague: Models for Metasearch, Borda-fuse (SIGIR 2001)](https://www.ccs.neu.edu/home/jaa/CSG339.06F/resources/borda_metas.pdf)
- [Montague and Aslam: Condorcet Fusion for Improved Retrieval (CIKM 2002)](https://www.ccs.neu.edu/home/jaa/CSG339.06F/resources/condorcet.pdf)
- [Bruch, Gai, Ingber: An Analysis of Fusion Functions for Hybrid Retrieval (TOIS 2023)](https://arxiv.org/abs/2210.11934)
- [Chen et al.: Out-of-Domain Semantics to the Rescue! Zero-Shot Hybrid Retrieval Models](https://arxiv.org/abs/2201.10582)
- [Elasticsearch: Reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)
- [Elasticsearch: rrf retriever (rank_constant, rank_window_size, weight)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever)
- [OpenSearch: Score ranker processor](https://docs.opensearch.org/latest/search-plugins/search-pipelines/score-ranker-processor/)
- [Vespa: Phased ranking (reciprocal_rank, reciprocal_rank_fusion)](https://docs.vespa.ai/en/ranking/phased-ranking.html)
- [Azure AI Search: Hybrid search scoring (RRF)](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)
- [Rackauckas: RAG-Fusion, a New Take on Retrieval-Augmented Generation](https://arxiv.org/abs/2402.03367)
- [ranx: ranking evaluation, comparison and fusion library (GitHub)](https://github.com/AmenRa/ranx)
- [ranx docs: Fusion (fuse, optimize_fusion, supported methods)](https://amenra.github.io/ranx/fusion/)
- [ranx docs: Statistical tests (paired t-test, Fisher randomization)](https://amenra.github.io/ranx/stat_tests/)
- [BEIR benchmark repository (SciFact and other datasets)](https://github.com/beir-cellar/beir)
- [Thakur et al.: BEIR, A Heterogenous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)
- [Elasticsearch: linear retriever (weighted sum with minmax normalization)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/linear-retriever)
- [sentence-transformers/all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [BAAI/bge-small-en-v1.5 model card](https://huggingface.co/BAAI/bge-small-en-v1.5)
