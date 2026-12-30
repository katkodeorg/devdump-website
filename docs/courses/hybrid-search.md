# Hybrid search: fusing BM25 and dense retrieval

Why BM25 and dense retrieval miss different documents, how RRF and normalized convex combination merge them, a measured hybrid pipeline on SciFact, cross-encoder reranking, and when fusion hurts.

Search and retrieval · Core · 7 lessons · about 108 minutes · https://devdump.katkode.com/courses/hybrid-search

Why it matters: Hybrid search combines BM25 and dense retrieval.

Prerequisites: [BM25: saturating, length-normalized term weighting](https://devdump.katkode.com/courses/study-bm25.md), [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md)

## What you will learn

- Explain why BM25 and dense retrievers fail on different queries and why raw scores cannot be added
- Compute Reciprocal Rank Fusion scores and nDCG@5 by hand and predict how k changes the fused order
- Compute min-max and theoretical min-max convex combinations and predict how alpha changes the ranking
- Build a BM25 plus dense pipeline on SciFact, tune fusion on train, and test the gain with paired tests
- Explain how rerank depth and the union of candidate lists limit what a cross-encoder can recover
- Diagnose when fusion hurts (weak retriever, identifier tokenization) and design per-query weighting
- Choose between RRF and convex combination and size the windows where engines run fusion

## Lesson 1: Why BM25 and dense retrieval miss different documents

You already know two ways to search text. **BM25** scores a document by the query terms it contains, weighted by how rare each term is and saturated by term frequency. **Dense retrieval** embeds the query and every document as vectors and ranks by cosine similarity, so it can match meaning even when no word is shared.

**Hybrid search** runs both for the same query and fuses the two result lists into one ranking. This course shows exactly how that fusion works, with every number computed on one small example.

Our running example is a support search. The query is `reset router error 651`. The corpus has eight short documents (after dropping stopwords like *the* and *your*):

- **D1**: error 651 means the modem driver failed to open the broadband connection
- **D2**: how to restart your home internet box when the connection keeps dropping
- **D3**: router reset guide hold the reset button for ten seconds then wait
- **D4**: error code list 651 678 691 and what each error number means
- **D5**: windows cannot dial the broadband connection fix the pppoe miniport adapter
- **D6**: reset the admin password on your router web page
- **D7**: connection failed after the modem restart power cycle the box and reconnect
- **D8**: choosing a router bit for woodworking edges

We scored each document with BM25 ($k_1 = 1.2$, $b = 0.75$, Lucene-style IDF, classic $(k_1 + 1)$ numerator; average length 7.875 tokens, which is 63 tokens over 8 documents). Only five documents share a query term, so BM25 returns exactly five. For the dense side we assume an embedding model produced the cosine similarities shown below (illustrative values, not from a real model). Each retriever hands its **top 5** to the fusion step.

The documents a human would call relevant are **D1** and **D3** (highly relevant) and **D5** and **D7** (partly relevant).

**Animation: Two ranked lists for the same query**
1. Each retriever returns its own top 5. The two lists share only two documents (D3 and D1), and the scores live on completely different scales.
2. Green marks relevant documents. BM25 ranks D4, a generic error-code list, first because it contains error twice and 651 once. It also returns D6 (an admin password reset) and D8 (a woodworking router).
3. Dense retrieval finds D7 and D5, which never use the words reset, router, error or 651. BM25 cannot see them at all: their BM25 score is exactly 0.
4. But dense ranks D2 first: a generic restart article that is close in meaning yet says nothing about error 651. The exact code is a token BM25 weights heavily and an embedding blurs.
5. D3 and D1 appear in both lists. Agreement between two very different retrievers is strong evidence of relevance, and that is the signal fusion exploits.

Why does the generic list D4 beat D1, the page that actually explains error 651? Both are 9 tokens long and both contain *error* and *651*. Each of those terms appears in 2 of the 8 documents, so each has IDF $\ln(1 + (8 - 2 + 0.5)/(2 + 0.5)) = \ln 3.6 = 1.281$. Neither contains *reset* or *router*.

Length 9 against the average 7.875 gives the length factor $K = k_1(1 - b + b \cdot 9/7.875) = 1.329$. One occurrence earns $1.281 \times 2.2/(1 + 1.329) = 1.210$. D4 says *error* twice, which earns $1.281 \times 4.4/(2 + 1.329) = 1.693$. That 0.483 bonus for repeating a generic word is the whole gap: D4 2.903, D1 2.420.

**Animation: BM25 term by term: D1 versus D4**
1. IDF from document counts: reset, error and 651 each appear in 2 of the 8 documents (1.281), router in 3 (0.944). Rarer terms weigh more.
2. D1 (9 tokens) contains error and 651 once each: 1.210 + 1.210 = 2.420. It never says reset or router.
3. D4 (also 9 tokens) has error twice. Saturation gives 1.693, not double 1.210, but that still lifts D4 to 2.903, above D1 and D3.

This is not a quirk of the toy. The BEIR benchmark (Thakur et al., 2021) evaluated lexical, sparse, dense, late-interaction and re-ranking models zero-shot on 18 datasets. Zero-shot means no model was trained on the dataset it was tested on. Sparse here means learned sparse models that predict a weight per vocabulary word (lesson 6); late-interaction means ColBERT, which keeps one vector per token and compares query and document tokens at search time.

Most of the neural models were trained on **MS MARCO** (Microsoft MAchine Reading COmprehension): real Bing search queries, each with a web passage annotated as relevant, over 8.8 million passages. BEIR found BM25 remains a strong baseline, while dense retrievers trained on MS MARCO performed strongly on some datasets but significantly worse than BM25 on many others, especially under domain shift (BioASQ: biomedical questions answered from about 15 million PubMed articles, far from web text) or task shift (Touché-2020: retrieving arguments for debate questions, not answers). Lexical methods, in turn, suffer from the **lexical gap**: they only retrieve documents that contain the query's words.

> **key:** BM25 and dense retrieval fail on different documents. BM25 misses paraphrases; dense retrieval blurs exact identifiers, codes and rare names. Fusing the lists recovers documents either one would miss and promotes documents both agree on.

**Predict:** Could we just add the raw BM25 score and the cosine similarity for each document and sort?

*Answer:* Try it: D4 is outside the dense top 5, so suppose its cosine is 0.60. It gets 2.903 + 0.60 = 3.503 and lands first, while D7 gets only 0 + 0.80 = 0.80. BM25 scores here range up to about 3 and are unbounded in general, while cosine sits in $[-1, 1]$ and our top-5 values span only 0.71 to 0.82. The raw sum is almost exactly the BM25 order. Fusion needs either **ranks** (lesson 2) or **normalized scores** (lesson 3).

**Quiz:** A user searches a product catalog for the part number `XJ-47B`. Which retriever is most likely to put the exact part page first, and why?
A. BM25, because the rare exact token gets a high IDF weight and the embedding may map similar part numbers close together
B. Dense retrieval, because embeddings capture meaning better than words
C. Neither; part numbers must be handled by a separate database
D. Both equally, since both see the same query text

*Answer:* A. BM25, because the rare exact token gets a high IDF weight and the embedding may map similar part numbers close together. A rare identifier is what BM25's IDF rewards: few documents contain it, so a match scores high. An embedding has no reason to keep XJ-47B far from XJ-47C. This assumes the analyzer keeps the code matchable; lesson 7 shows a standard tokenizer splitting it at the hyphen and how to fix that.

**Quiz:** In BEIR's zero-shot evaluation, what was the overall finding about BM25 versus dense retrievers trained on MS MARCO?
A. Dense retrievers beat BM25 on every dataset
B. BM25 was the best model overall, including re-rankers
C. BM25 was a strong baseline, and dense retrievers fell well below it on many out-of-domain datasets
D. Dense and BM25 tied on all datasets

*Answer:* C. BM25 was a strong baseline, and dense retrievers fell well below it on many out-of-domain datasets. BEIR reports BM25 as a strong zero-shot baseline. Dense models did well on some datasets but significantly worse than BM25 on many others. The best average results came from re-ranking (BM25 plus a cross-encoder) and late-interaction models, at higher compute cost.

## Lesson 2: Reciprocal Rank Fusion: fusing by rank, not score

**Reciprocal Rank Fusion** (RRF) was proposed by Cormack, Clarke and Büttcher at SIGIR 2009 (the ACM Special Interest Group on Information Retrieval conference, the field's main venue). It throws away the raw scores and uses only each document's **rank** (its 1-based position) in each list. A document earns $1/(k + r)$ from every list it appears in, and the contributions are summed.

$$
\mathrm{RRF}(d) = \sum_{r \in R} \frac{1}{k + r(d)}
$$
*R is the set of rankings being fused and r(d) is the rank of document d in ranking r. A document missing from a list gets nothing from that list.*

The paper fixed $k = 60$ during a pilot study and never changed it; its pilot table showed 60 was near-optimal but that the choice was not critical. The authors chose a reciprocal because "while highly-ranked documents are more important, the importance of lower-ranked documents does not vanish", and they note that $k$ mitigates the impact of high rankings by outlier systems.

Here is what $k$ does. With $k = 0$ the score is plain $1/r$: rank 1 earns 1, rank 2 earns 0.5 and rank 10 earns 0.1, so one list's top pick counts as much as second place in two lists combined (0.5 plus 0.5). With $k = 60$, rank 1 earns 1/61 and rank 2 earns 1/62, under 2 percent apart, so a single system's first place cannot dominate.

They tested on TREC (the Text REtrieval Conference, NIST's yearly evaluation where many teams submit rankings for the same queries) and LETOR (LEarning TO Rank, a Microsoft Research benchmark for learned ranking). RRF beat Condorcet Fuse in every run and beat CombMNZ and the best single system in nearly every run. Condorcet Fuse orders documents by majority vote: d1 goes above d2 if more input rankings put it higher. CombMNZ adds up a document's scores from each list and multiplies the sum by the number of lists that returned it.

**Animation: RRF with k = 60 on the toy query**
1. Start from ranks only. A dash means the document is not in that retriever's top 5. The BM25 scores and cosines are no longer needed.
2. BM25 contributions: rank 1 earns 1/61 = 0.0164, rank 5 earns 1/65 = 0.0154. With k = 60 the gap between first and fifth place is small.
3. Dense contributions use the same formula on the dense ranks.
4. Summing: D3 (ranks 2 and 3) scores 0.0320 and D1 (ranks 4 and 4) scores 0.0312. Each is nearly double any single-list document, so both jump to the top.

**Animation: Fused RRF scores (x 1000) as k changes**
1. k = 60. Fused order: D3, D1, D2, D4, D7, D6, D5, D8. D2 and D4 tie at 16.39 because each is first in exactly one list. Only documents in both lists stand out.
2. k = 10. Same order, but gaps widen: a top rank is now worth 1/11 = 0.091 versus 1/15 = 0.067 for fifth.
3. k = 1. Rank 1 earns 0.5 while rank 4 earns 0.2. D2 and D4 (one first place each, 500) now beat D1 (400), which both retrievers placed fourth. Small k rewards a single strong vote.

**Predict:** Document X is first in one list and absent from the other. Document Y is fourth in both lists. For what values of k does Y beat X?

*Answer:* X scores $1/(k+1)$ and Y scores $2/(k+4)$. Y wins when $2(k+1) > k+4$, that is when $k > 2$. They tie at $k = 2$. So at the usual $k = 60$, consistent mid-list agreement beats a lone first place, while at $k = 1$ the lone first place wins. The plot below shows the crossover.

**Animation: One first place versus two fourth places**
1. Left of k = 2 the single first place wins. Right of it, agreement wins, and as k grows large every list position counts almost equally, so RRF approaches counting how many lists contain each document.

```
def rrf(rankings, k=60, weights=None):
    # rankings: list of ranked lists of doc ids, best first
    weights = weights or [1.0] * len(rankings)
    score = {}
    for w, ranked in zip(weights, rankings):
        for rank, doc in enumerate(ranked, start=1):
            score[doc] = score.get(doc, 0.0) + w / (k + rank)
    return sorted(score, key=score.get, reverse=True)

bm25  = ["D4", "D3", "D6", "D1", "D8"]
dense = ["D2", "D7", "D3", "D1", "D5"]
print(rrf([bm25, dense]))
# ['D3', 'D1', 'D4', 'D2', 'D7', 'D6', 'D8', 'D5'] (ties keep insertion order)
```
*RRF in a few lines. Python's stable sort breaks the D4/D2 and D8/D5 ties by first appearance, so tie order is implementation-defined.*

Engines expose the same formula. Their dense side is a **kNN** search (k nearest neighbors: the k document vectors closest to the query vector); that k counts results and is unrelated to RRF's k. Elasticsearch's `rrf` retriever takes child retrievers, `rank_constant` (default 60, must be at least 1) and `rank_window_size` (default 10: how many top hits from each child enter fusion); since 9.2 each child can carry a non-negative `weight` that multiplies its RRF contribution. Vespa's `reciprocal_rank(feature, k)` computes $1/(k + \mathrm{rank})$ with default $k = 60$ over the hits in its global phase, and `reciprocal_rank_fusion(a, b)` is shorthand for the sum.

To compare fused lists we need a quality score. Retrieval papers use **nDCG** (normalized discounted cumulative gain). Each result earns a **gain** from its relevance grade, $2^{\text{grade}} - 1$: grade 2 (highly relevant, D1 and D3) gains 3, grade 1 (partly relevant, D5 and D7) gains 1, everything else 0. Each gain is divided by a **discount**, $\log_2(\text{position} + 1)$, so lower positions count less, and the sum is **DCG**. Dividing by the DCG of the best possible order (the ideal, IDCG) gives a number from 0 to 1. nDCG@5 looks only at the top 5.

**Animation: nDCG@5 of the RRF list, position by position**
1. Gains from the labels: D3 and D1 are highly relevant (3), D7 partly relevant (1), D2 and D4 irrelevant (0).
2. Divide by the discount log2(position + 1): 1, 1.585, 2, 2.322, 2.585. Position 2 keeps 1.893 of its 3; position 5 keeps 0.387 of its 1.
3. Running sum: 3, 4.893, flat through the two misses, then 5.280. That is DCG@5.
4. The ideal order is D1, D3, D5, D7: IDCG = 3 + 1.893 + 0.5 + 0.431 = 5.823, so nDCG@5 = 5.280 / 5.823 = 0.907. D2 and D4 cost the most.

**Quiz:** In the RRF list D3, D1, D2, D4, D7, swap D2 (position 3) and D7 (position 5). What is the new nDCG@5?
A. 0.907: the same five documents are in the top 5, so nothing changes
B. 0.926: D7's gain of 1 is now divided by 2 instead of 2.585, so DCG rises to 5.393
C. 1.000: every relevant document in the list now sits above every irrelevant one
D. 0.893: moving an irrelevant document down costs as much as moving a relevant one up

*Answer:* B. 0.926: D7's gain of 1 is now divided by 2 instead of 2.585, so DCG rises to 5.393. DCG becomes 3 + 1.893 + 1/2 = 5.393 and IDCG is unchanged at 5.823, so nDCG@5 = 0.926. It is not 1.000 because D5, a relevant document, is still missing from the top 5. Moving zero-gain documents changes nothing by itself; only the relevant document's new discount matters.

> **warn:** RRF is not parameter-free. Bruch, Gai and Ingber (TOIS 2023, ACM Transactions on Information Systems) gave each retriever its own k and showed that nDCG swings noticeably when those constants are changed, and that constants tuned in-domain did not transfer reliably out of domain. Also, the window size is a hidden parameter: a document at rank 11 with a window of 10 contributes nothing at all.

**Quiz:** With k = 60, BM25 returns documents scoring 41.2 and 40.9 at ranks 1 and 2, and a second run with a different tokenizer returns 9.3 and 2.1 at ranks 1 and 2. How do the RRF contributions of these four positions compare?
A. The first run contributes far more because its scores are larger
B. Rank 1 gets 1/61 and rank 2 gets 1/62 in both runs; raw score gaps are ignored
C. The second run contributes more because its gap between ranks is bigger
D. They cannot be compared without normalizing first

*Answer:* B. Rank 1 gets 1/61 and rank 2 gets 1/62 in both runs; raw score gaps are ignored. RRF uses only positions. That makes it immune to score scales (good) but blind to the fact that the second run is much more confident about its top hit (information lost). Bruch et al. argue this loss of score information is one reason a tuned convex combination can beat RRF.

**Quiz:** Your Elasticsearch RRF query uses `rank_window_size: 10`, but the relevant document sits at rank 14 in the kNN results and rank 3 in BM25. What does fusion give it?
A. Contributions from both lists, since RRF considers every match
B. Nothing; documents must be in the window of every retriever
C. The kNN contribution is estimated as 1/(60+10)
D. Only the BM25 contribution 1/63; the kNN side contributes nothing because rank 14 is outside the window

*Answer:* D. Only the BM25 contribution 1/63; the kNN side contributes nothing because rank 14 is outside the window. Each child only passes its top rank_window_size hits to fusion. Anything below the window is invisible, exactly like a dash in our table. Raising the window improves recall of the fused list at the cost of more work per query.

## Lesson 3: Convex combination: normalize, then weight with alpha

The other family keeps the scores but puts them on a common scale first. Bruch et al. call it a **convex combination** (CC): normalize each retriever's scores with a monotone function $\phi$ (one that keeps the order, so a higher raw score never gets a lower normalized score), then mix them with one weight $\alpha$ between 0 and 1. It is called convex because the two weights, $\alpha$ and $1 - \alpha$, are never negative and sum to 1, so the fused score always lies between the two normalized scores.

$$
f_{\mathrm{CC}}(q,d) = \alpha\,\phi_{\mathrm{sem}}\big(f_{\mathrm{sem}}(q,d)\big) + (1-\alpha)\,\phi_{\mathrm{lex}}\big(f_{\mathrm{lex}}(q,d)\big)
$$
*The fused score is alpha times the normalized dense (semantic) score plus one minus alpha times the normalized BM25 (lexical) score. alpha = 1 is pure dense and alpha = 0 is pure lexical, matching Bruch et al. and Weaviate's convention.*

The most common $\phi$ is **min-max scaling** over the documents a retriever returned for this query: subtract the smallest score in the list and divide by the range, so the best document becomes 1 and the worst becomes 0.

OpenSearch's normalization processor does this per query clause, and replaces an exact 0 with 0.001 because a score of 0 means *no match* there. We follow that rule. A document a retriever did not return contributes 0 for that retriever, which is also how OpenSearch's `arithmetic_mean` combination treats it.

$$
\phi_{\mathrm{mm}}(s) = \frac{s - \min_{\text{list}} s}{\max_{\text{list}} s - \min_{\text{list}} s}
$$

**Animation: Min-max normalizing each list**
1. Raw scores from each top 5. BM25 spans 1.110 to 2.903; cosine spans 0.71 to 0.82. Adding these directly would let BM25 dominate.
2. BM25: subtract 1.110, divide by 1.793. D4 becomes 1, D8 would become 0 and is floored to 0.001. D3 lands at 0.823.
3. Dense: subtract 0.71, divide by 0.11. The tiny cosine range gets stretched to the full 0 to 1, so D1's 0.74 becomes only 0.273 and D5 is floored to 0.001.
4. Min-max erases the absolute level: the worst document in a list always gets about 0, even if it was a decent match (D5 is partly relevant). A missing document and the last returned one look almost the same.

Now each document's fused score is a straight line in $\alpha$: it starts at its BM25 value when $\alpha = 0$ and ends at its dense value when $\alpha = 1$. Rankings change wherever two lines cross. Drag the slider or step through the scenes.

**Animation: Fused score of each document as alpha varies**
1. alpha = 0.25: D3 0.776, D4 0.750, D1 0.616. Lexical evidence dominates and the generic error-code list D4 is still second.
2. alpha = 0.5: D3 0.730, then D1 0.5017 just above D2 and D4 at 0.5000. Same top order as RRF here, but D1's lead is a hair.
3. alpha = 0.75 (Weaviate's server default): D2 0.750 overtakes D3 0.683, and D7 rises to third. The best alpha depends on the data, so tune it.

**Animation: nDCG@5 of the fused list by alpha (toy labels)**
1. nDCG@5 is the measure from lesson 2: 1 means every relevant document sits as high as it can. alpha 0.25 and 0.5 beat both pure retrievers here, but alpha 0.75 (0.633) falls below pure dense (0.654).

Bruch, Gai and Ingber's *An Analysis of Fusion Functions for Hybrid Retrieval* (TOIS 2023) compared CC and RRF on MS MARCO and BEIR datasets. Their findings:

- CC is not very sensitive to the choice of normalization: switching min-max to z-score (subtract the list's mean, divide by its standard deviation) mostly shifts which $\alpha$ is best rather than how good the best is. They prefer a **theoretical min-max** that uses the score function's lower bound (0 for BM25, $-1$ for cosine) instead of the list minimum.
- A tuned CC outperformed RRF with $k = 60$ both in-domain and out-of-domain.
- CC is sample-efficient: a small set of labeled queries suffices to tune its single parameter.

Here is theoretical min-max on our toy. Instead of the list minimum, subtract the score function's lower bound: 0 for BM25, $-1$ for cosine. The maximum is still the list's best score, so BM25 scores are divided by 2.903 and cosines become $(c + 1)/(0.82 + 1)$.

**Animation: Theoretical min-max on the toy lists**
1. The min-max values from above, for comparison. D8 and D5, the last hits of their lists, were pushed to about 0.
2. BM25 divided by 2.903 (lower bound 0): D8 keeps 0.382 instead of 0.001, because a single matching term is real evidence.
3. Cosine shifted by 1 and divided by 1.82: the five cosines land between 0.940 and 1. Near-ties stay near-ties: D7 and D3 differ by 0.011, not 0.182.
4. A document now loses much more by being missing (0) than by being last (0.940). Agreement between the lists counts for more, so the alpha crossings move.

Recompute the crossing of D1 and D2: $0.956\alpha + 0.834(1 - \alpha) = \alpha$ gives $\alpha = 0.834/(1 + 0.834 - 0.956) = 0.950$, against 0.501 with min-max. D1 now stays above the dense-only D2 for almost every alpha. The bars show the effect on nDCG@5.

**Animation: Toy nDCG@5 by alpha: min-max versus theoretical min-max**
1. Min-max (list minimum): good only in a narrow band around 0.5, and below pure dense (0.654) at 0.75 and 0.9.
2. Theoretical min-max: 0.840, 0.907, then 0.981 at 0.75 and 0.9, where D5 enters the top 5. The good range is wider and sits at higher alpha.

One convention still hides inside both tables: a document a retriever did not return scores 0 on that side. Under theoretical min-max that 0 means BM25 = 0, which is exactly right for D2, D5 and D7 (none contains a query term), but it also means cosine = $-1$ for D4, D6 and D8, far below any cosine either list returned. Bruch et al. instead **compute the missing score** for every document in the union of the two lists before fusing. With an exact vector index that is one dot product per missing document.

**Animation: Missing side: assume 0, or compute the real score?**
1. Dense-only documents lack a BM25 score and BM25-only documents lack a cosine. With missing = 0, D4's dense side counts as the worst possible cosine.
2. Fill the BM25 side: D2, D5 and D7 contain no query term, so their true BM25 is exactly 0. Computing it changes nothing on the lexical side.
3. Fill the dense side: if D4's real cosine were 0.60 (assumed), its normalized score is 1.6/1.82 = 0.879, not 0. That is a large change for a document BM25 ranked first.

Which convention is right depends on the normalization: with list min-max a missing document and the last hit both sit near 0, so the guess matters less; with theoretical min-max the guess is a large error on the dense side. On SciFact (lesson 5), computing the true score of every document in the union instead of using 0 raised test nDCG@10 by about 0.006 with theoretical min-max. With list min-max it rose by about 0.007 only when the minimum was also taken over the union; true scores scaled by each list's own minimum added about 0.002. Either way, a small gain.

In engines: Weaviate's `alpha` uses the same direction (0 keyword only, 1 vector only, server default 0.75 when a request omits it). Its `relativeScoreFusion` min-max normalizes each result set and is the default since v1.24; the older `rankedFusion` is rank-based. OpenSearch's normalization processor offers `min_max` (default), `l2` (divide each score by the square root of the sum of the squared scores) and `z_score`, combined by `arithmetic_mean` (default), `geometric_mean` (multiply, then take the root, so a near-zero side drags the result down) or `harmonic_mean` (the reciprocal of the average reciprocal, pulled even harder toward the smaller score) with optional weights that sum to 1. Vespa's `normalize_linear(feature)` applies min-max over the hits in its global phase.

What do OpenSearch's combinations do to our toy? Take the min-max scores with the 0.001 floor and equal weights. D1 (0.731, 0.273): arithmetic 0.502, geometric $\sqrt{0.731 \times 0.273} = 0.446$, harmonic 0.397, so a weak side drags D1 down. D2 (missing, 1.000): arithmetic 0.500, because a missing clause counts as 0 in the average, but geometric and harmonic both 1.000. OpenSearch's source skips zero scores in those two (the log of 0 is undefined), so a one-sided document keeps its single score, and D2 and D4 (1.000) jump above D3 (0.724 geometric, 0.718 harmonic). Geometric and harmonic means punish a weak side, not a missing one.

With `l2`, BM25 scores are divided by 5.318 and cosines by 1.724, keeping ratios: the arithmetic mean gives D3 0.469, D1 0.442, D4 0.273, D2 0.238. OpenSearch can also take fixed `lower_bounds` for `min_max` (for example 0 for BM25), which is theoretical min-max at the low end.

> **warn:** Min-max uses only the documents returned for this query, so normalized scores depend on how many results each side returned and on outliers. One very high BM25 score squashes every other BM25 score toward 0. OpenSearch's docs give the case 10000, 9, 8: after min-max, 9 lands below the 0.001 floor that 8 receives, so the floor reorders them.

**Quiz:** After min-max normalization, a query whose dense results all have cosine 0.80 to 0.81 gets dense scores spread from 0 to 1. What is the risk?
A. None; normalization makes scores comparable by design
B. Cosine scores become negative
C. Tiny, possibly meaningless cosine differences are stretched to the full range and can outweigh real BM25 differences
D. BM25 scores are rescaled to match the cosine range

*Answer:* C. Tiny, possibly meaningless cosine differences are stretched to the full range and can outweigh real BM25 differences. Min-max always maps the list's min to 0 and max to 1, regardless of how close they were. Our toy shows a milder version: a 0.11 cosine range became 0 to 1. Theoretical min-max (dividing from the known lower bound, -1 for cosine) keeps such near-ties close.

**Quiz:** Using the toy normalized scores, D1 has BM25 0.731 and dense 0.273; D2 has BM25 0 and dense 1.0. Above which alpha does D2 outrank D1?
A. alpha above about 0.25
B. alpha above about 0.50
C. alpha above about 0.75
D. Never

*Answer:* B. alpha above about 0.50. D1 = 0.273a + 0.731(1 - a), D2 = a. They are equal when a = 0.731 / (1 + 0.731 - 0.273) = 0.501. That is why at alpha = 0.5 D1 leads by only 0.0017.

## Lesson 4: A cross-encoder reranks the fused shortlist

Both retrievers score query and document **independently**: BM25 counts terms, and a dense bi-encoder embeds each side separately so document vectors can be precomputed and indexed. That independence is what makes them fast over millions of documents, and also what limits them.

A **cross-encoder** feeds the query and one candidate document together through a transformer, so every query token can attend to every document token, and outputs a single relevance score. Nogueira and Cho (2019) fine-tuned BERT this way on MS MARCO, feeding `[CLS] query [SEP] passage` (`[CLS]` is the start token whose output vector summarizes the input, `[SEP]` the separator between the two texts) and reading a relevance probability from the `[CLS]` vector, to re-rank the top 1,000 BM25 passages.

**Animation: Retrieve, fuse, then rerank**
1. Two cheap first-stage retrievers run in parallel, each over its own index.
2. Fusion merges the two candidate lists into one ranking. It is cheap: a few arithmetic operations per candidate.
3. The expensive model runs only on the top N fused candidates: one transformer pass per (query, document) pair. Cost grows linearly with N, so N is a latency budget.

We give our fused list (RRF, $k = 60$) to a cross-encoder. Its scores below are **assumed** logits for illustration, chosen to reflect what the documents say: D3 explains the reset, D1 explains error 651, D7 and D5 help partly. A logit is the raw score before it is turned into a probability: the sigmoid $1/(1 + e^{-z})$ maps logit 0 to 0.5, so a negative logit (a probability below 0.5) means the model leans toward irrelevant.

**Animation: Cross-encoder relevance probability (assumed) for the fused candidates**
1. The fused order from lesson 2, shown left to right. Bar heights are the cross-encoder's relevance probabilities (the sigmoid of its logits); below 0.5 means judged irrelevant.
2. With N = 6, only D3, D1, D2, D4, D7, D6 are rescored. D5 (fused rank 7) never reaches the model, however good its cross-encoder score would be.

**Animation: Rerank depth decides what can be recovered**
1. Top 5 after fusion: nDCG@5 = 0.907. D2 and D4 still sit in positions 3 and 4.
2. Rerank the top 6: D7 moves up to third, D2 and D4 drop. nDCG@5 = 0.926, but D5 is still missing.
3. Rerank all 8: D5 enters at fourth and every relevant document is in the top 4. nDCG@5 = 1.000. A reranker can only reorder what the earlier stages hand it.

This matches BEIR: its BM25 plus cross-encoder setup re-ranks the top 100 BM25 hits and was the best system on average, beating BM25 on 16 of 18 datasets, but at a much higher compute cost than first-stage retrievers. Hybrid retrieval improves what lands in the shortlist; the cross-encoder usually improves its order. Usually, not always: the lab in the next lesson measures a case where it does not.

> **key:** Fusion is about **recall of the shortlist** (the share of relevant documents that make it in) first, though it often improves the order too; reranking is mostly about **precision at the top** (the share of the top few that are relevant). Fused-list quality caps what the reranker can achieve, and rerank depth N trades latency for the chance to rescue documents fused low.

**Quiz:** Your hybrid pipeline reranks the top 20 fused results. Offline analysis shows many relevant documents sit at fused ranks 25 to 60. Which change addresses this most directly?
A. Increase rerank depth N (and possibly each retriever's window) if latency allows
B. Switch the cross-encoder to a larger model
C. Lower RRF's k to 1
D. Remove the BM25 retriever

*Answer:* A. Increase rerank depth N (and possibly each retriever's window) if latency allows. A better reranker cannot score documents it never sees. Raising N (and the per-retriever windows feeding fusion) brings them into reach; the cost is one more cross-encoder pass per added candidate.

**Quiz:** Why not run the cross-encoder over the whole corpus instead of retrieving first?
A. Cross-encoders only accept documents found by BM25
B. Cross-encoders are less accurate than BM25 on long lists
C. It would require normalizing scores first
D. It needs one full transformer pass per (query, document) pair at query time, and nothing can be precomputed per document

*Answer:* D. It needs one full transformer pass per (query, document) pair at query time, and nothing can be precomputed per document. Because query and document are encoded jointly, there is no document vector to index ahead of time. Cost scales with the number of candidates, which is why it is used as a second stage over tens to hundreds of documents.

## Lesson 5: Lab: build and measure a hybrid pipeline on SciFact

Everything so far used one toy query. Now build the pipeline on labeled data and measure each stage. The collection is BEIR's **SciFact**: 5,183 scientific abstracts and claims as queries, split into 809 **train** claims, used here only to choose parameters, and 300 **test** claims, used only to report. Each claim has about one relevant abstract.

The two retrievers are exactly the ones from earlier courses, so their numbers line up: BM25 from *BM25: saturating, length-normalized term weighting* ($k_1 = 1.2$, $b = 0.75$, Porter stemming, `bm25s`' 33-word stop list, title and abstract as one field), and **all-MiniLM-L6-v2**, a 384-dimensional sentence embedding, from *Text embeddings and semantic search*. Every number in this lesson came from running these scripts on one CPU with two threads; rerun them rather than trusting copied figures.

```
import numpy as np, torch
from sentence_transformers import SentenceTransformer
torch.set_num_threads(2)

model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")
E = model.encode([d["title"] + " " + d["text"] for d in corpus],
                 batch_size=64, normalize_embeddings=True)   # 5183 x 384

def retrieve(query, W=100):
    lex = bm25(query)                                   # BM25 per document
    sem = E @ model.encode(query, normalize_embeddings=True)   # cosine per document
    lt = np.argsort(-lex, kind="stable")[:W]            # top W from each side
    st = np.argsort(-sem, kind="stable")[:W]
    return lex, sem, lt, st

def ndcg10(ranked, rel):                                # SciFact labels are binary
    dcg = sum(1 / np.log2(i + 2) for i, d in enumerate(ranked[:10]) if d in rel)
    return dcg / sum(1 / np.log2(i + 2) for i in range(min(len(rel), 10)))

def recall(ranked, rel, k=100):
    return len(set(ranked[:k]) & rel) / len(rel)
```
*Step 1: two retrievers, top 100 each. bm25(q) is the BM25 course's scorer and returns one score per document.*

First measure each retriever alone, then how different their lists are. On the 300 test claims BM25 scores nDCG@10 0.677 and MiniLM 0.645, the figures from the earlier courses. As a first stage they are close: **recall@100** (the share of relevant abstracts found in the top 100) is 0.919 for BM25 and 0.925 for MiniLM.

The lists are very different, though. On average only 29.5 documents appear in both top-100 lists, so their union holds about 170 abstracts, and the **recall of the union** is 0.962. That number is a ceiling: any fusion of these two windows, and any reranker after it, can only work with documents in the union.

**Animation: SciFact test: what each list can reach**
1. Recall@100: each list alone misses about 8 percent of the relevant abstracts. Together they miss under 4 percent, because they miss different ones.
2. RRF's own top 100 keeps most of that gain (0.948): fusion moves documents found by both lists up, and some found by only one list drop below rank 100.

```
def rrf(lt, st, k=60):
    s = {}
    for lst in (lt, st):
        for rank, d in enumerate(lst, 1):
            s[d] = s.get(d, 0) + 1 / (k + rank)
    return sorted(s, key=lambda d: -s[d])

def cc(lex, sem, lt, st, alpha):    # min-max over each top W, missing side = 0
    def mm(full, top):
        lo, hi = full[top].min(), full[top].max()
        return {d: (full[d] - lo) / (hi - lo) for d in top}
    L, S = mm(lex, lt), mm(sem, st)
    cand = list(dict.fromkeys([*lt, *st]))
    f = {d: alpha * S.get(d, 0) + (1 - alpha) * L.get(d, 0) for d in cand}
    return sorted(cand, key=lambda d: -f[d])

def mean_ndcg(split, fuse):
    return np.mean([ndcg10(fuse(*retrieve(q)), rel) for q, rel in qrels[split]])

alphas = [i / 10 for i in range(11)]
train = {a: mean_ndcg("train", lambda *r: cc(*r, a)) for a in alphas}
best = max(train, key=train.get)              # chosen on the 809 train claims
print(best, mean_ndcg("test", lambda *r: cc(*r, best)))
print("RRF", mean_ndcg("test", lambda lex, sem, lt, st: rrf(lt, st)))
```
*Step 2: fuse, tune alpha on train only, report test once.*

**Predict:** Train picks alpha = 0.5 for min-max convex combination (train nDCG@10 0.733). On test, will it beat RRF with k = 60, and will either beat BM25 by more than noise?

*Answer:* **Both beat BM25, and CC beats RRF by a small margin.** Test nDCG@10: BM25 0.677, MiniLM 0.645, RRF 0.718, CC at alpha 0.5 0.732. Against BM25, query by query, RRF gains 0.040 (standard error 0.012; 71 claims up, 27 down, 202 unchanged; paired t-test on the per-claim differences, and a randomization test that flips the sign of each claim's difference at random to see how often chance gives a gap this large: both p = 0.0006). CC gains 0.055 (standard error 0.011; 71 up, 24 down; both p below 0.0001). CC minus RRF is 0.015 (32 up, 24 down; p = 0.03; bootstrap 95 percent interval 0.002 to 0.028): significant at 5 percent in this run, but small.

**Animation: SciFact test nDCG@10 as alpha moves (min-max CC)**
1. Dots are test nDCG@10 at each alpha; train peaked at the same 0.5, so the choice transferred. In this run alpha 0.3 to 0.6 scores above RRF (only 0.5 was tested: p = 0.03); from 0.7 on, CC falls below it.
2. The train curve has the same shape (0.698 at alpha 0, 0.733 at 0.5, 0.660 at 1). A flat top means a few hundred labeled queries pin alpha down well enough.

Bruch et al. ran a similar comparison on SciFact with their own BM25 setup (the PISA search engine, $k_1 = 0.9$, $b = 0.4$), MiniLM, missing scores computed, and nDCG@100: lexical 0.698, MiniLM 0.681, RRF 0.730, theoretical min-max CC at alpha 0.8 0.753. Different metric and BM25, same ordering: tuned CC above RRF above either retriever alone.

How much does the normalization matter? Each variant below had its alpha chosen on train and was scored once on test, except the raw sum at alpha 0.5, shown for contrast. *True scores* and *over union* mean the missing side was computed for every document in the union of the two lists, as in lesson 3.

**Animation: SciFact test nDCG@10 by fusion variant**
1. In this run normalized variants score 0.732 to 0.743, above RRF (0.718); only the first was tested against RRF (p = 0.03). Train chose alpha 0.5, 0.6, 0.8 and 0.5. With missing = 0, theoretical min-max gives 0.730.
2. Raw BM25 plus cosine at alpha 0.5 is BM25 with a nudge (0.688). It only works at alpha 0.9, where the weight happens to offset the scale gap: a fragile accident, not a method.

```
from sentence_transformers import CrossEncoder
ce = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu", max_length=256)

def rerank(query, ranked, depth=100):
    head = list(ranked[:depth])
    scores = ce.predict([(query, docs[d]) for d in head], batch_size=32)  # docs[d]: title + abstract
    order = np.argsort(-scores, kind="stable")
    return [head[i] for i in order] + list(ranked[depth:])

# pointwise scores: score the union of all candidate lists once,
# then any depth or input list is just a re-sort
```
*Step 3: rerank the fused top 100 with a cross-encoder (the model and settings from the text embeddings course).*

Reranking the MiniLM top 100 reproduces the text embeddings course: 0.645 rises to 0.682. Reranking the RRF top 100 gives 0.677, and the BM25 top 100 0.679. But the fused lists get worse: query by query, reranking the RRF top 100 loses 0.041 against RRF itself (41 claims up, 72 down, p = 0.006). Every reranked list lands near 0.68 because the cross-encoder's own order replaces the input order, and this small model, trained on MS MARCO web questions, ranks scientific claims less well than the fused list does. BEIR's paper reports the same model reranking BM25's top 100 on SciFact at 0.688. Reranking only the fused top 20 keeps more of the fused order (0.685, though its edge over depth 100 is not significant, p = 0.17), still below RRF. Using the reranker as a third RRF vote, next to BM25 and MiniLM, gives 0.724: +0.007 over RRF and not significant (p = 0.27).

**Animation: SciFact test nDCG@10: first stage, then cross-encoder**
1. First stages alone: fusion adds 0.04 to 0.055 over BM25.
2. After reranking the top 100, every pipeline sits near 0.68: the reranker, not the first stage, now sets the order, and on SciFact it is the weaker judge. Measure the reranker like any other stage.

> **key:** Measure complementarity before fusing: each retriever's recall@100, their overlap and the recall of the union, which caps fusion and reranking. Tune on one split, report on another, test per-query differences, and measure every stage: in our SciFact run a small MS MARCO cross-encoder undid the fusion gain.

**Quiz:** On your data, MiniLM's recall@100 is 0.90 and the union of the BM25 and MiniLM top 100 reaches only 0.91. What does that predict?
A. Fusion will lift nDCG@10 by a large margin, because two retrievers always beat one
B. RRF will fail but a tuned convex combination will gain a lot
C. The reranker will compensate, since it sees more documents
D. Little room to gain: BM25 finds almost nothing MiniLM misses, so fusion can mostly only reorder documents MiniLM already found

*Answer:* D. Little room to gain: BM25 finds almost nothing MiniLM misses, so fusion can mostly only reorder documents MiniLM already found. The union's recall is the most any fusion of these windows can reach. A one-point gap means the lexical side contributes almost no new relevant documents, so any gain must come from better ordering at the top, which is usually small. The reranker is capped by the same union. On SciFact the gap was 0.925 to 0.962, which left room for a 0.04 to 0.055 gain.

**Quiz:** A teammate reports the best of the 11 alpha values measured on the test claims as the hybrid's score. What is wrong?
A. It selects alpha on the very queries it reports, so the number is optimistically biased; choose on train, report test once
B. Nothing, as long as alpha has only 11 values
C. Alpha should be tuned on the corpus documents, not on queries
D. Test scores must be averaged over all 11 alphas

*Answer:* A. It selects alpha on the very queries it reports, so the number is optimistically biased; choose on train, report test once. Choosing the best of several settings on the reported queries fits noise in those queries. With few parameters the bias is small but real, and it grows with every knob you tune. Here train happened to pick the same alpha as the test optimum, but you only know that after the fact.

## Lesson 6: Choosing a fusion method and running it at scale

Fusion needs to see each retriever's results for the **whole** index, not one shard. A large index is split into **shards**, each holding a slice of the documents on its own node, and a coordinator node fans each query out to them and merges the answers. RRF ranks and min-max bounds are properties of the global top list: a shard's local rank 1 may be global rank 7. So engines fuse after collecting results from all shards.

**Animation: Where fusion runs in a sharded engine (simplified)**
1. The coordinator sends both sub-queries (lexical and vector) to every shard.
2. Query phase: each shard returns ids and scores of its top hits for each sub-query separately, not a fused score.
3. With the merged per-sub-query lists, the coordinator normalizes and combines (or computes RRF). OpenSearch runs its normalization processor here, between the query and fetch phases.
4. Fetch phase: only the final top documents' content is loaded and returned. Simplified: real engines differ in exactly how they collect per-query results.

Vespa states the same constraint: `normalize_linear` and `reciprocal_rank` are only available in the **global phase**, which reranks the top hits (its `rerank-count`) after they have been merged from all content nodes.

```
GET /support/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        { "standard": { "query": { "match": { "text": "reset router error 651" } } } },
        { "knn": { "field": "text_vector", "query_vector": [0.12, -0.08, 0.33],
                   "k": 50, "num_candidates": 100 } }
      ],
      "rank_constant": 60,
      "rank_window_size": 50
    }
  }
}
```
*Elasticsearch RRF retriever over a lexical and a kNN child (vector shortened to 3 dims). rank_window_size must be at least the request size.*

Three sizes in that request interact. `k` is how many nearest neighbors the kNN child returns. `num_candidates` is how many candidates the approximate vector search (for example an HNSW graph) considers **per shard** before Elasticsearch merges the shard results into the top k; it must be at least k, at most 10,000, defaults to 1.5 times k, and raising it tends to improve the accuracy of the approximate top k, at the cost of more work per shard. `rank_window_size` is how many hits from each child enter fusion (default 10, at least the page `size`).

A kNN child cannot hand fusion more than k hits, so a k below `rank_window_size` silently shortens the dense list. Keep size, then `rank_window_size`, then `k`, then `num_candidates` non-decreasing, as in the request above (10, 50, 50, 100).

**Learned sparse retrieval** blurs the line between the two sides: models such as SPLADE (Formal, Piwowarski, Clinchant, 2021) learn one weight per vocabulary term, including expansion terms the text never uses, and serve those vectors from an inverted index like BM25. In a hybrid system such a model can replace BM25 or be fused as a third list.

**Animation: RRF with a third list (k = 60, scores x 1000)**
1. Two lists, as in lesson 2: D3 and D1 lead with two votes each; everything else has one vote worth 15.4 to 16.4. nDCG@5 0.907.
2. Add a learned sparse list, assumed for illustration: D1, D3, D4, D7, D5, as if it matched 651 exactly and expanded router towards modem.
3. Now D4, D7 and D5 have two votes each and pass the one-vote D2: fused top 5 is D3 48.1, D1 47.6, D4 32.3, D7 31.8, D5 30.8, nDCG@5 0.981.

Every added list is another vote. Here the sparse list helped, but it also gave D4, the generic error list, a second vote, because in this example the sparse model also rewards the exact match on 651. With RRF, a third list that shares one retriever's blind spot doubles down on it; give that list a smaller `weight`, which lesson 2 showed Elasticsearch's `rrf` retriever accepts per child.

**Animation: Toy nDCG@5 for each pipeline**
1. On our one query: fusing beats either list, and reranking deeper helps more. One query proves nothing; measure on your own labeled queries before choosing.

How to choose:

- **No labeled queries, or many retrievers to fuse:** RRF. It needs no score calibration and is robust; check the window size.
- **Some labeled queries:** tune $\alpha$ of a convex combination; Bruch et al. found it beat RRF and needed few samples, and in our SciFact run (lesson 5) it beat RRF by 0.015 nDCG@10 (p = 0.03). Prefer a bound-aware normalization.
- **Precision at the top matters most:** add a cross-encoder over the fused top N, sized to your latency budget.
- Always evaluate on queries that look like production: identifiers, paraphrases, typos, long questions. The next lesson shows where fusion hurts.

> **tip:** Log both sub-scores and both ranks for every result. When a ranking looks wrong, you can see at once whether it came from the lexical side, the dense side, or the fusion parameters, and you can replay fusion offline with a new k or alpha.

**Quiz:** A team builds hybrid search by computing min-max normalization independently on each shard and summing there. What goes wrong?
A. Nothing; min-max is a per-document operation
B. Shards cannot run kNN queries
C. Each shard uses its own min and max, so the same raw score maps to different normalized values on different shards and the merged ranking is inconsistent
D. It only breaks RRF, not min-max

*Answer:* C. Each shard uses its own min and max, so the same raw score maps to different normalized values on different shards and the merged ranking is inconsistent. Min-max depends on the list's min and max. A shard-local list has different bounds than the global list. That is why OpenSearch normalizes after the query phase and Vespa restricts these normalizers to the global phase.

**Quiz:** You have 300 labeled queries from your domain and two retrievers. Based on Bruch et al., which fusion is the better starting point?
A. A convex combination with alpha tuned on the labeled queries
B. RRF with k = 60, because it never needs tuning
C. Raw score sum, since labels make normalization unnecessary
D. Whichever retriever is better alone, without fusion

*Answer:* A. A convex combination with alpha tuned on the labeled queries. Their study found a tuned convex combination outperformed RRF in and out of domain, and that a small labeled set suffices to tune alpha. RRF remains a good zero-shot default when you have no labels.

## Lesson 7: When fusion hurts, and weighting per query

Fusion assumes both lists carry signal. Swap the lab's BM25 for a much weaker lexical retriever, BM25 over **titles only**, and fuse it with MiniLM using RRF. Titles average about 10 tokens after analysis against 147 for abstracts, so the title list misses a lot: in our run on test, title BM25 scores nDCG@10 0.464 and recall@100 0.754, against MiniLM's 0.645 and 0.925. RRF gives the weak list's votes the same weight as the strong one's.

**Animation: SciFact nDCG@10: fusing MiniLM with a weak lexical list**
1. Train, 809 claims: RRF with the weak list scores 0.582, well below MiniLM alone (0.660). Equal votes let title-only hits crowd the top 10.
2. Test, 300 claims: same pattern, 0.611 against 0.645 (p = 0.07 on this smaller set). A convex combination tuned to alpha 0.8 mostly ignores the weak side and beats MiniLM (0.678; +0.033, p below 0.001).

On the 809 train claims the drop is 0.078 (standard error 0.012; 159 claims up, 233 down; p below 0.0001), so it is not noise. Published results show the same shape at scale. Chen et al. (2022) fused BM25 with a dense retriever trained on MS MARCO using RRF. On MS MARCO passages, the dense model's own domain, recall@1000 rose slightly (97.95 to 98.31) but MAP (mean average precision, which rewards placing every relevant passage high) fell from 35.47 to 29.46: the strong dense ranking was diluted. Out of domain, where the dense model was weak (TREC-COVID: BM25 recall@1000 49.29, dense 37.58), RRF beat both (52.32). Hybrid helps most where the two sides are comparably good and fail differently.

> **warn:** Fusion is not free. Before fusing, measure each retriever alone on your queries. If one is far weaker, equal-weight RRF can lower early precision; down-weight it, tune alpha, or drop it.

A second failure is quieter: the lexical side cannot match an identifier it never indexed intact. Elasticsearch's `standard` tokenizer follows the Unicode word-break rules (UAX #29); its docs show `Brown-Foxes` becoming two tokens. The same rules split the part number `XJ-47B` into `xj` and `47b` (after lowercasing), keep `XJ47B` as one token `xj47b`, and leave `ERR_SSL_VERSION_INTERFERENCE` whole, because the underscore joins words. So a user who types the code without its hyphen matches nothing, and `XJ-47C` shares the token `xj` with every XJ part. We checked these splits with an implementation of the same Unicode rules; the Elasticsearch requests below were not run here.

**Animation: How the analyzer sees a part number**
1. Standard tokenizer: the hyphen is a word break, so the document is indexed as xj, 47b, fits, frame.
2. The query XJ47B (no hyphen) is one token, xj47b. It matches neither xj nor 47b, so BM25 scores the right page 0.
3. A subfield whose char filter deletes hyphens before tokenizing indexes xj47b. Both spellings now meet on one token, with the code's high IDF.

```
PUT parts
{
  "settings": { "analysis": {
    "char_filter": { "drop_hyphens": {
      "type": "pattern_replace", "pattern": "-", "replacement": "" } },
    "analyzer": { "codes": { "tokenizer": "standard",
      "char_filter": ["drop_hyphens"], "filter": ["lowercase"] } } } },
  "mappings": { "properties": { "text": { "type": "text",
    "fields": { "codes": { "type": "text", "analyzer": "codes" } } } } }
}

POST parts/_analyze
{ "analyzer": "standard", "text": "XJ-47B" }

POST parts/_analyze
{ "field": "text.codes", "text": "XJ-47B" }
```
*Not run here. A codes subfield with a pattern_replace char filter that deletes hyphens, and _analyze calls to check it. Query both fields, since XJ 47B with a space still splits.*

The third issue is that one global alpha is a compromise. Some queries want the lexical side (codes, quoted phrases, rare names), others the dense side (paraphrases, questions). The simplest fix is a **router**: a rule or a small classifier picks the fusion weights per query. Engines make this a per-request setting. Elasticsearch's `linear` retriever sums `weight` times the normalized score of each child retriever, with a per-child `normalizer` (`minmax`, `l2_norm` or `none`); weights must be at least 0 and default to 1. Weaviate takes `alpha` on every hybrid request.

**Animation: A rule-based router picks the weights per query**
1. The router inspects the query text before retrieval. A pattern such as letters, digits and a hyphen, or a quoted phrase, marks an identifier query.
2. Identifier queries get a high lexical weight and also search the codes subfield; everything else gets the alpha tuned on labeled queries.
3. Both paths end in the same fusion step with different weights. Simplified: a learned router replaces the regex with a classifier trained on labeled queries.

How much could per-query weighting gain? On SciFact test, an **oracle** that knows the labels and picks, for each claim, the better of BM25 and MiniLM scores 0.756; one that picks the best of the 11 alphas per claim scores 0.775. The fixed alpha scores 0.732. Oracles cheat, so 0.04 is an upper bound on what a router could add here, not a forecast.

**Animation: SciFact test nDCG@10: fixed weights versus per-query oracles**
1. Even with the labels, picking per query adds about 0.04. Per claim, RRF beat the better of the two retrievers on 28 claims and fell below it on 59.

Learned per-query weights try to approach that oracle. **DAT** (Dynamic Alpha Tuning; Hsu, Wang and Tzeng, 2025) asks an LLM to grade the top-1 document from BM25 and from dense retrieval on a 0 to 5 scale, then sets alpha from the two grades (rounded to one decimal) and fuses min-max scores with it. On a SQuAD (Stanford Question Answering Dataset) sample of 2,976 questions over 585 Wikipedia paragraphs, precision@1 (the share of questions whose top result is the right paragraph) rose from 0.846 with the best fixed alpha (0.6) to 0.868 with GPT-4o-mini and 0.874 with GPT-4o; on a Chinese set, DRCD, from 0.811 to 0.842 and 0.844. The cost is two LLM judgments per query before ranking, which the authors list as added latency and cost.

$$
\alpha(q) = \begin{cases} 0.5 & S_v = 0 \text{ and } S_b = 0 \\ 1 & S_v = 5,\ S_b \ne 5 \\ 0 & S_b = 5,\ S_v \ne 5 \\ \dfrac{S_v}{S_v + S_b} & \text{otherwise} \end{cases}
$$
*DAT's rule. S_v and S_b are the LLM's 0 to 5 grades of the dense and BM25 top-1 documents; alpha weights the dense side, as in this course.*

> **key:** Check what fusion is fusing: each retriever's quality alone, whether the analyzer keeps identifiers matchable, and whether one weight fits all queries. Equal-weight fusion of a weak list hurts; per-query weights help only as much as the router is right.

**Quiz:** Support search fuses BM25 (standard analyzer) and dense vectors with one alpha of 0.7 toward dense. Users typing part numbers like XJ47B, without the hyphen used in the catalog, get poor results. What fixes it?
A. Raise alpha to 1.0 so the embedding handles part numbers
B. Lower RRF's k so the top BM25 hit counts more
C. Index a codes subfield that removes hyphens before tokenizing, and route code-like queries to a lexical-heavy weight that includes that field
D. Switch to z-score normalization

*Answer:* C. Index a codes subfield that removes hyphens before tokenizing, and route code-like queries to a lexical-heavy weight that includes that field. Neither weight nor normalization helps while the lexical side cannot match: XJ47B is one token and the index holds xj and 47b. Fix the analysis so both spellings produce xj47b, then give identifier queries a lexical-heavy weight, since an embedding blurs nearby codes.

**Quiz:** Your dense model was fine-tuned on your own query logs and beats BM25 by a wide margin in nDCG@10. Equal-weight RRF with BM25 lowers nDCG@10 slightly. What is the best reading?
A. RRF is broken; use score fusion
B. In domain, the strong dense ranking is diluted by equal votes from a weaker list; keep BM25 for recall or code queries but weight it down, and keep it only if labeled queries show a gain
C. BM25 must have a bug, because hybrid always helps
D. Increase the rank window so BM25 contributes more

*Answer:* B. In domain, the strong dense ranking is diluted by equal votes from a weaker list; keep BM25 for recall or code queries but weight it down, and keep it only if labeled queries show a gain. This is Chen et al.'s in-domain pattern: on MS MARCO, RRF raised recall@1000 but lowered MAP against the dense model alone. Fusion helps most when the sides are comparable and fail differently. Weighting or routing keeps BM25's value for identifiers without letting it outvote the stronger model on every query.

## Sources

- [Cormack, Clarke, Buettcher: Reciprocal Rank Fusion (SIGIR 2009)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [Bruch, Gai, Ingber: An Analysis of Fusion Functions for Hybrid Retrieval](https://arxiv.org/abs/2210.11934)
- [Thakur et al.: BEIR benchmark](https://arxiv.org/abs/2104.08663)
- [Formal, Piwowarski, Clinchant: SPLADE](https://arxiv.org/abs/2107.05720)
- [Nogueira, Cho: Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085)
- [Elasticsearch: RRF retriever](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever)
- [Elasticsearch: Reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)
- [OpenSearch: normalization processor](https://docs.opensearch.org/latest/search-plugins/search-pipelines/normalization-processor/)
- [OpenSearch: hybrid query](https://docs.opensearch.org/latest/query-dsl/compound/hybrid/)
- [Weaviate: hybrid search concepts](https://docs.weaviate.io/weaviate/concepts/search/hybrid-search)
- [Vespa: hybrid search tutorial](https://docs.vespa.ai/en/learn/tutorials/hybrid-search.html)
- [Vespa: phased ranking (global-phase normalizers)](https://docs.vespa.ai/en/ranking/phased-ranking.html)
- [Chen et al.: Out-of-Domain Semantics to the Rescue! Zero-Shot Hybrid Retrieval Models](https://arxiv.org/abs/2201.10582)
- [Hsu, Wang, Tzeng: DAT: Dynamic Alpha Tuning for Hybrid Retrieval in RAG](https://arxiv.org/abs/2503.23013)
- [BEIR benchmark code and datasets](https://github.com/beir-cellar/beir)
- [BEIR SciFact dataset (Hugging Face)](https://huggingface.co/datasets/BeIR/scifact)
- [all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [cross-encoder/ms-marco-MiniLM-L6-v2 model card](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [Elasticsearch: linear retriever](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/linear-retriever)
- [Elasticsearch: kNN retriever (k, num_candidates)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/knn-retriever)
- [Elasticsearch: standard tokenizer](https://www.elastic.co/docs/reference/text-analysis/analysis-standard-tokenizer)
- [Elasticsearch: pattern replace character filter](https://www.elastic.co/docs/reference/text-analysis/analysis-pattern-replace-charfilter)
- [Unicode UAX #29: Unicode Text Segmentation](https://www.unicode.org/reports/tr29/)
- [OpenSearch neural-search: geometric mean combination source](https://github.com/opensearch-project/neural-search/blob/main/src/main/java/org/opensearch/neuralsearch/processor/combination/GeometricMeanScoreCombinationTechnique.java)
