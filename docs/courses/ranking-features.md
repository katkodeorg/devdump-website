# Feature engineering for ranking

Design the numbers a learning-to-rank model sees: per-field BM25, embedding and reranker scores, freshness, clicks, categorical and geo features, normalization, logging, and testing which features help.

Search and retrieval · Core · 8 lessons · about 115 minutes · https://devdump.katkode.com/courses/ranking-features

Why it matters: Ranking features feed ML models, BM25 being the classic one.

Prerequisites: [BM25: saturating, length-normalized term weighting](https://devdump.katkode.com/courses/study-bm25.md), [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Classify ranking signals as query, document or query-document features and explain why per-field BM25 beats one whole-document score
- Compute per-field BM25, match coverage and a minimum proximity window for a small collection
- Add embedding and cross-encoder scores as features and explain why a late-phase feature needs training on the same candidate depth
- Explain why heavy-tailed counts need a log or rank transform before z-score or min-max normalization
- Encode categorical, geographic and context features and explain why naive target encoding leaks the label
- Choose how to encode missing feature values and explain why query-only features need interactions
- Explain train/serve skew and design query-time feature logging, or a point-in-time backfill, that avoids it
- Judge a feature with ablation, paired tests, permutation importance and SHAP, and spot redundant or leaking features

## Lesson 1: What a ranker sees: one feature vector per query-document pair

In the BM25 course you scored documents with one formula. Real search engines combine hundreds of signals: how well the title matches, how well the body matches, how popular the page is, how fresh it is, how often people clicked it for this query. A **learning-to-rank** (LTR) model learns how to weigh those signals from labeled examples, the same way any supervised model learns weights by minimizing a loss.

The model never sees the query or the page. It sees a **feature vector**: a fixed list of numbers computed for one (query, document) pair. Everything the model can know has to be encoded in those numbers, so this course is about designing them.

Elasticsearch's LTR documentation sorts features into three families:

- **Document features** depend only on the document (its price, its PageRank, its age).
- **Query features** depend only on the query (for example, the number of words in it).
- **Query-document features** describe the document in the context of the query (for example, the BM25 score of the `title` field).

PageRank (Page, Brin and colleagues at Stanford, 1999) treats each link as a vote. Each page shares its score out along its outgoing links, so a page scores high when many pages, especially high-scoring ones, link to it. The scores are found by passing them along the links again and again until they settle.

In 2010 Yahoo ran a public contest, the Yahoo Learning to Rank Challenge, on data from its own search engine. Its overview paper (Chapelle and Chang, 2011) uses the same three-part split and adds finer categories: web graph, document statistics, document classifiers, query, text match, topical matching, click, external references and time.

**Animation: From a query and a document to a score**
1. Inputs: a query string and a stored document. The model cannot read either one directly.
2. Query features need only the query, document features need only the document, and query-document features need both.
3. All three families are concatenated into one fixed-length vector. Two public datasets introduced below fix the length: MSLR-WEB30K uses 136 numbers per pair; LETOR 4.0 uses 46.
4. The model maps the vector to a score, and documents are sorted by score.
5. The same vector is written to a log so training later uses exactly the numbers the model saw. Lesson 7 explains why this matters.

Public LTR datasets show what such vectors look like. **LETOR 4.0** (Qin and Liu; the name is short for learning to rank, a benchmark from Microsoft Research) gives 46 features per pair: TF (term frequency, how often the query terms occur), IDF, TF-IDF, document length, BM25 and three language-model scores, each computed on five *streams* (body, anchor, title, URL, whole document), plus PageRank, inlink and outlink counts, number of slashes in the URL, URL length and number of child pages. The anchor stream is the clickable text of links on other pages that point to this page.

A language-model score asks how likely the query would be if you drew words at random from the document's own word distribution. The three versions differ only in *smoothing*, the rule that gives words missing from the document a small nonzero probability so one absent word does not zero the score: absolute discounting, a Dirichlet prior, or Jelinek-Mercer mixing with the whole collection.

**MSLR-WEB30K** (Microsoft Learning to Rank, more than 30,000 queries labeled for Bing) has 136 features per pair: 125 text features (25 kinds, such as covered query terms, term-frequency statistics and BM25, each on the same five streams; BM25 is features 106 to 110) plus link, quality and click features such as PageRank, a quality-classifier score, query-URL click count, URL click count and URL dwell time (how long users stay on a page after clicking it). MSLR labels run from 0 (irrelevant) to 4 (perfectly relevant).

**Yahoo's data and its yardstick.** Set 1 of the Yahoo challenge comes from Yahoo's US search engine and has 519 features per pair. One of its strongest is **BM25F-SD**: BM25F, the field-pooling BM25 from the BM25 course, combined with the sequential dependence (SD) model of Metzler and Croft (2005), which also rewards query terms that appear next to each other.

Ranking quality is measured with **NDCG** (normalized discounted cumulative gain), which this course uses throughout; the challenge itself ranked entries by expected reciprocal rank (ERR) and reported NDCG alongside. Each result earns a *gain* from its label: 2 to the power of the label, minus 1, in the challenge, so a label 4 document is worth 15 and a label 1 document is worth 1. The gain is *discounted* by position: divided by the base 2 log of the position plus 1, so position 1 counts fully (log 2 of 2 is 1) and position 3 counts half (log 2 of 4 is 2). Adding them up (*cumulative*) over the top 10 gives DCG. Dividing by the DCG of the best possible ordering *normalizes* it, so 1 means a perfect ranking.

$$
\text{DCG} = \sum_{i=1}^{10} \frac{2^{\ell_i} - 1}{\log_2(i+1)} \qquad\qquad \text{NDCG} = \frac{\text{DCG}}{\text{DCG of the ideal ordering}}
$$
*NDCG as used in the Yahoo challenge: the label of the result at position i, turned into a gain and divided by log base 2 of i plus 1, summed over the top 10, then divided by the same sum for the perfect order.*

Two learned models are compared. A **GBDT** (gradient-boosted decision trees) model builds many small decision trees one after another, each fit to the errors the trees before it still make, and adds up their outputs; because trees split on thresholds, the result is nonlinear. **RankSVM** is a linear model (a weighted sum of the features) trained on pairs of documents for the same query, with the hinge loss of a support vector machine, which penalizes scoring the less relevant document of a pair too close to or above the more relevant one.

**Predict:** On the Set 1 test split, how much better in NDCG do you expect a gradient-boosted tree model using all 519 features to be than ranking by that single feature?

*Answer:* Clearly better, but not overwhelmingly: NDCG 0.790 for GBDT versus 0.732 for BM25F-SD alone, with a linear RankSVM in between at 0.759 (Chapelle and Chang, Table 5). The best single text feature already does most of the work; the other features and a nonlinear model buy the rest. Note also that the authors call BM25F-SD *one of the most predictive features*, so it is a feature in the model, not a competitor to it.

**Animation: Yahoo LTR Challenge Set 1 test NDCG (Chapelle and Chang 2011)**
1. A single well-engineered text-match feature reaches NDCG 0.732.
2. A linear model over all features: 0.759.
3. Gradient-boosted trees over all features: 0.790. The gains come from combining many signals, not from replacing text match.

Feature engineering is valuable enough that companies guard it. Yahoo released only anonymous feature values, explaining that feature engineering is a critical component of any learning-to-rank system and that releasing queries and URLs would risk reverse engineering of their features.

> **key:** A ranking model only knows what its feature vector tells it. If a signal that decides relevance (freshness for news, location for local search) is not encoded as a number for each query-document pair, no amount of model tuning can recover it.

**Quiz:** A food-delivery search ranks restaurants. Which of these is a query-document feature?
A. The restaurant's average rating
B. The number of words the user typed
C. BM25 of the query against the restaurant's menu text
D. The hour of the day the restaurant opened

*Answer:* C. BM25 of the query against the restaurant's menu text. Menu BM25 needs both the query and the restaurant, so it is query-document. Rating and opening hour describe only the restaurant (document features), and word count describes only the query (a query feature).

**Quiz:** Why do LETOR and MSLR compute BM25 separately on body, anchor, title and URL instead of once on the whole page?
A. A match in the title and a match in the body are different evidence, and separate features let the model learn a weight for each
B. BM25 cannot be computed on long documents
C. It makes the index smaller
D. Search engines are required to by the TREC rules

*Answer:* A. A match in the title and a match in the body are different evidence, and separate features let the model learn a weight for each. Per-field (per-stream) scores keep the evidence separate. A model can then learn that a title match is worth more than a body match for this collection, which a single whole-document score cannot express.

## Lesson 2: Query-document features: BM25 per field, coverage, proximity

Here is a toy collection for the query **fast json parser**. Each of five documents has a short title and a body:

- D1 title *fast json parser*; body: a fast json parser written in rust parses large files with a streaming parser.
- D2 title *json tools*; body: this parser is fast and handles json from many sources so json logs are easy.
- D3 title *fast csv reader*; body: reads csv files fast, there is no json support yet.
- D4 title *parser combinators*; body: build a parser for any grammar including json with small fast functions.
- D5 title *web server*; body: a fast web server with routing and middleware.

**BM25 per field.** Compute BM25 (Lucene form, $k_1 = 1.2$, $b = 0.75$) separately for each field, each with its own statistics: the number of documents containing the term *in that field*, and that field's average length. Titles average 2.4 words; bodies average 11.8.

$$
\text{BM25}_{\text{field}}(q,d) = \sum_{t \in q} \ln\!\left(1 + \frac{N - n_t + 0.5}{n_t + 0.5}\right) \cdot \frac{f_{t,d}}{f_{t,d} + k_1\left(1 - b + b\,\frac{|d|}{\text{avgdl}}\right)}
$$
*For each query term: Lucene's inverse document frequency times the saturating term-frequency factor, summed over the query. Here $n_t$, $|d|$ and avgdl are all measured within one field. The same term gets a different IDF in each field.*

Read it term by term. The inverse document frequency is ln of 1 plus (N minus $n_t$ plus 0.5) over ($n_t$ plus 0.5), where N is the number of documents and $n_t$ the number whose field contains term t: the rarer the term, the larger it is, and the 1 plus keeps it above zero. In the second factor, $f_{t,d}$ is how often t occurs in the field and $|d|$ is the field's length in words; the length part grows when the field is longer than the average avgdl, so a long field needs more repeats to score as high.

**Predict:** The word fast appears in every body but in only two titles. What happens to its IDF in each field?

*Answer:* In titles, fast occurs in 2 of 5 documents, so N is 5 and $n_t$ is 2, and its IDF is ln(1 + (5 - 2 + 0.5)/(2 + 0.5)) = ln(1 + 3.5/2.5) = ln 2.4 = 0.875. In bodies it occurs in all 5, so its IDF is ln(1 + (5 - 5 + 0.5)/(5 + 0.5)) = ln(1 + 0.5/5.5) = 0.087, ten times smaller. Per-field statistics let the same word be informative in titles and nearly worthless in bodies.

**Match coverage.** MSLR's first features are *covered query term number* and *covered query term ratio* per stream: how many of the query's terms appear at all. Vespa (an open-source search and ranking engine that began at Yahoo) exposes the same idea as `fieldMatch(name).queryCompleteness` (matched query terms divided by query terms) and `fieldCompleteness` (matched tokens divided by field length). Coverage catches what BM25 can blur: a document can score well by repeating one rare term while missing the others.

**Proximity.** Do the query terms appear close together? BM25 treats a document as a *bag of words*: it counts terms and ignores their order and positions, so it cannot see this. A simple version is the smallest window of body tokens that contains every query term. Yahoo's overview lists proximity features (terms closer together count as better evidence), and its BM25F-SD feature adds proximity to BM25F. Vespa provides `nativeProximity` and `fieldMatch(name).proximity`, which is close to 1 when matched terms are close and goes toward 0 as they spread apart.

**Animation: Smallest body window containing all three query terms**
1. Three bodies that contain all three terms (truncated to 6 characters per cell). Window = last position minus first position plus 1.
2. D1: fast, json, parser at positions 1 to 3. Window 3, the tightest possible.
3. D2: parser at 1, fast at 3, json at 6. Window 6. The terms are present but spread over a clause.
4. D4: parser at 2, json at 7, fast at 10. Window 9: these words are about different things in the sentence.
5. Body BM25 barely separates D2 (0.42) and D4 (0.41). The window (6 versus 9) does: proximity adds information BM25 throws away by treating text as a bag of words.

Put the features side by side. Proximity is encoded as 1 / window so that larger means better; D3 and D5 lack a query term in the body, so their window does not exist. They get 0 here, which is itself a design choice (lesson 6).

**Animation: Query-document features for the query fast json parser**
1. Six features per pair, all computed by the script for this toy collection.
2. Whole-document BM25 (title and body concatenated) ranks D4 (0.51) above D2 (0.46). Merged statistics wash out the title signal.
3. Per-field BM25 keeps them apart: D1 dominates the title column with 1.08, and D2 ties D4 on title (0.43) but they differ elsewhere.
4. Coverage: D3 matches only 2 of 3 terms in its body (0.67) and D5 only 1 (0.33). That is missing-term evidence that BM25 sums hide.
5. Proximity separates the near-tie between D2 and D4. A model can now learn how much each column matters from labels.

> **warn:** Per-field BM25 features are not BM25F. BM25F (the subject of Elasticsearch's `combined_fields` query) merges term frequencies across fields before saturating. Separate per-field features saturate each field on its own and let the model weigh them. Both are useful; they are different numbers.

> **tip:** Features are cheap to add and expensive to compute at scale. Engines therefore rank in phases: a cheap first phase over all matches (Vespa describes `nativeRank`, its built-in text-match score that blends term matching and proximity, as a good first-phase function, and `bm25` as cheaper still), then expensive features and the learned model on only the top results. The next lesson shows what this means for features that exist only in the later phases.

**Quiz:** Document X has the query terms in its body at positions 4, 5 and 6. Document Y has them at positions 2, 40 and 77. Their body BM25 scores are equal. Which feature tells them apart?
A. Body BM25 with a larger k1
B. Body coverage ratio
C. Body length
D. Minimum window (proximity)

*Answer:* D. Minimum window (proximity). Both contain all terms, so coverage is 1.0 for both, and BM25 ignores positions entirely. Only a positional feature such as the minimum covering window (3 versus 76) separates them.

**Quiz:** You compute title BM25 for one document using IDF from the body field because it is already cached. What goes wrong?
A. Nothing, IDF is a property of the term
B. Terms that are common in bodies but rare in titles get far too little weight in the title feature
C. The score becomes negative
D. Coverage stops working

*Answer:* B. Terms that are common in bodies but rare in titles get far too little weight in the title feature. IDF depends on the field's own document frequencies. In the toy, fast has IDF 0.875 in titles but 0.087 in bodies. Using body IDF would make a title match on fast look almost worthless.

## Lesson 3: Semantic features: embedding similarity and model scores in phases

Search the toy collection for **quick library to decode json**. Only *json* appears in any document, so BM25 sees one term. Title plus body BM25 gives D2 0.594, D1 0.482, D3 0.139, D4 0.130 and D5 0. D3 (a csv reader that says there is *no json support yet*) beats D4 (a parser builder that handles json), and nothing rewards D1 for being exactly a quick json decoder in other words.

Every feature so far is lexical (it counts matching words), link based or behavioral. This lesson adds the two signals modern search stacks lean on most: **embedding similarity** and **reranker scores**, and the feature-engineering problem they bring: an expensive score exists only for some candidates.

**Embedding similarity.** An *embedding model* is a neural network trained so that texts with similar meaning get nearby vectors (lists of a few hundred numbers). Used as a *bi-encoder*, it turns the query and each document into a vector separately. The feature is the **cosine similarity** of the two vectors: their dot product after scaling each to length 1, close to 1 for the same direction. Document vectors are computed once at index time; each query costs one encoder call plus one dot product per candidate, so cosine is cheap enough for every match. It is a query-document feature like BM25, just computed from meaning instead of shared words.

We use `all-MiniLM-L6-v2`, a small public sentence-transformers model that maps text to 384-dimensional vectors, on title plus body.

```
from sentence_transformers import SentenceTransformer, CrossEncoder

docs = [title + ". " + body for title, body in collection]   # D1..D5
bi = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
D = bi.encode(docs, normalize_embeddings=True)     # once, at index time
q = bi.encode(["quick library to decode json"],
              normalize_embeddings=True)[0]
print((D @ q).round(3))     # cosine = dot product of unit vectors
# [0.615 0.603 0.533 0.574 0.099]

ce = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2")
top = [0, 1, 3]             # first phase top 3 for fast json parser
print(ce.predict([("fast json parser", docs[i]) for i in top]).round(3))
# [9.833 6.857 4.826]
```
*Real run on CPU. The cosine feature for the paraphrase query, then a cross-encoder score for the three candidates that survive the first phase of the main query.*

**Animation: quick library to decode json: BM25, cosine, and both**
1. Title plus body BM25. Only json matches, so D3 (no json support) edges out D4 (0.139 versus 0.130).
2. MiniLM cosine. D1 is now first (0.615) and D4 (0.574) is above D3 (0.533): the model reads quick as fast and decode as parse.
3. A linear score BM25 + 0.5 x cosine (weights for illustration): D2 0.896, D1 0.790, D4 0.417, D3 0.406. One extra column fixes the D3 versus D4 order; a trained model would learn the weight from labels.

**Each model has its own scale.** For the main query **fast json parser**, MiniLM's cosines over the five documents run from 0.320 (D5) to 0.765 (D4). A second public model, `bge-small-en-v1.5` from BAAI (the Beijing Academy of Artificial Intelligence), gives 0.685 to 0.902 for the same pairs. A cosine of 0.76 is level with the best two documents for MiniLM and second from the bottom for bge. So treat each model's cosine as its own feature, normalize it with that model's own statistics (lesson 6), and treat a model upgrade as a new feature that needs retraining, never a drop-in replacement.

**Animation: Feature table for fast json parser with semantic columns**
1. The lexical features from lesson 2 plus two cosine columns and a cross-encoder column, all from the script. D3 and D5 have no cross-encoder score (masked).
2. MiniLM puts D4 (0.765) level with D1 (0.764): a parser builder that mentions json and fast looks as close as the real thing. Shown rounded.
3. bge squeezes all five into 0.69 to 0.90. Same pairs, different scale: the two columns cannot be compared or swapped.
4. The cross-encoder separates what cosine blurred: D1 9.83, D2 6.86, D4 4.83 (logits shown divided by 10). It only exists for the three candidates that reached it.

**Reranker scores.** A *cross-encoder* reads the query and the document together in one pass of a neural network and outputs a relevance score (see *Cross-encoder rerankers: scoring query and document together*). It is far more accurate than a cosine and far more expensive, because nothing can be precomputed: every (query, candidate) pair is a full forward pass. On a laptop CPU with 2 threads, `ms-marco-MiniLM-L6-v2` took 0.76 ms per short toy pair, scored in batches of 20, so 100 candidates cost about 76 ms, while encoding one query for cosine took about 2.7 ms, once per query rather than once per candidate. Scoring every match is out of the question.

So engines rank in **phases**, as *Multi-stage retrieval* covers in detail. In Vespa, a `first-phase` expression runs on every hit, a `second-phase` expression reranks the best hits on each content node (100 by default), and a `global-phase` reranks the best merged hits in the stateless container (100 by default), a natural place for a cross-encoder. Vespa's docs suggest finding a cheap first-phase function that correlates well with the expensive one. For features this means a cost ladder: field statistics and dot products early, model scores late.

**Animation: Where each feature can be computed**
1. Every match enters the first phase. Cosine is affordable here because document vectors were computed at index time and the query is encoded once (about 2.7 ms measured).
2. The second phase reranks the best hits per node with a learned model over the cheap features.
3. Only the top N reach the cross-encoder: at 0.76 ms per pair, 100 pairs cost about 76 ms on a laptop CPU.
4. The consequence for feature engineering: for every candidate below rank N the cross-encoder feature simply does not exist.

**Predict:** In the toy, the first phase is title BM25 plus body BM25 and only the top 3 reach the cross-encoder. Which documents get a cross-encoder score for fast json parser, and is the cut close?

*Answer:* D1 (1.561), D2 (0.850) and D4 (0.839) go through; D3 (0.543) and D5 (0.046) do not. D3 misses by 0.30, so a small change to the first phase would change which rows carry the feature. That is why the model that reads a late feature must be trained on candidates produced by exactly the first phase it will serve behind.

Three rules follow for a feature that exists only for the top N.

1. Train the model that uses it on the rows that reach it: rerun the earlier phases on the training queries and keep their top N, at the same N you will serve. Then the feature is never missing for that model. *Multi-stage retrieval* shows the full recipe, including out-of-fold candidate lists.
2. Do not compute it offline for every judged pair. Training rows from deep in the list (obvious non-matches with very low scores) teach the model about a region it will never see in serving.
3. If one model must score rows with and without the feature, encode the absence deliberately with a fill value and an is-missing flag (lesson 6), never a silent 0.

**Shaping a model score.** A cross-encoder outputs a *logit*, a raw score that a sigmoid turns into a probability. The sigmoid saturates: our three logits become 0.99995, 0.99895 and 0.99205, nearly identical, while the logits 9.83, 6.86 and 4.83 keep the gaps. Use the logit. Vespa's global phase also offers `normalize_linear`, which rescales an input to [0, 1] over the hits being reranked (here 1, 0.406 and 0), but that is per-query normalization and hides whether the best candidate is any good (lesson 6).

> **key:** Semantic features are query-document features like any other, with two extra duties: normalize each model's score on its own scale, and make sure training rows carry an expensive feature exactly when serving would, which means training on the same candidate depth.

**Quiz:** You add a cross-encoder score as a feature. For training, you compute it offline for every judged pair, including documents that the first phase ranks 500th. In serving, it is computed only for the top 50. What goes wrong?
A. Nothing, more training data with the feature is always better
B. The cross-encoder becomes slower at serving
C. Training and serving rows differ: the model learns from pairs and score ranges it never meets in serving, and serving rows below 50 lack the value it learned to rely on
D. The feature must be normalized with min-max before it can be used

*Answer:* C. Training and serving rows differ: the model learns from pairs and score ranges it never meets in serving, and serving rows below 50 lack the value it learned to rely on. This is train/serve skew created by phases. The model should be trained on the top 50 that the real first phase produces for each training query, so the feature's presence and range match serving. Normalization does not fix a mismatch in which rows exist.

**Quiz:** Your ranker was trained with an all-MiniLM-L6-v2 cosine feature. A colleague swaps in bge-small-en-v1.5 vectors because they are better, without retraining. What do you expect?
A. Ranking gets worse or erratic, because bge cosines sit in a different, narrower band (0.69 to 0.90 here) than the values the model learned thresholds on
B. Ranking improves, because the new embeddings are better
C. Nothing changes, since cosine is always between -1 and 1
D. Ranking is unchanged because trees ignore feature scale

*Answer:* A. Ranking gets worse or erratic, because bge cosines sit in a different, narrower band (0.69 to 0.90 here) than the values the model learned thresholds on. The trained splits or weights were fit to MiniLM's distribution. Even trees, which ignore monotone transforms of one fixed feature, cannot cope with a different model's scores mapped onto the same column. A new embedding model is a new feature: log it, then retrain.

## Lesson 4: Document and behavior signals: freshness, popularity, clicks

**Document features** are computed once per document and reused for every query: quality-classifier scores (MSLR feature 132), PageRank and inlinks (web graph), URL length and slash count (document statistics), popularity and age. Their raw values are often badly shaped for learning, so they are usually transformed before use.

**Freshness.** Raw age in seconds is not what you want: the difference between 1 and 8 days old matters for news, the difference between 300 and 307 days rarely does. Vespa's rank features show two shapes. Linear `freshness(name)` is $\max(1 - \text{age}/\text{maxAge}, 0)$, with maxAge defaulting to 90 days. `freshness(name).logscale` also goes from 1 to 0 but drops quickly at first; it is tuned so that age = halfResponse (default 7 days) gives exactly 0.5.

$$
\text{logscale}(a) = \frac{\ln(\text{maxAge}+s) - \ln(a+s)}{\ln(\text{maxAge}+s) - \ln s}, \qquad s = \frac{h^2}{\text{maxAge} - 2h}
$$
*Vespa's logscale freshness, written with h = halfResponse and a small shift s in days, derived below. With the defaults (90 days, 7 days), s = 49/76 = 0.645 days.*

Read the formula this way: take the log of age plus a small shift $s$, then rescale linearly so that age 0 maps to 1 and age maxAge maps to 0. The shift keeps the log finite at age 0 and sets how steep the early drop is. Asking that age $h$ give exactly 0.5 fixes $s$. Write M for maxAge. The condition says the log drop from age h to age M is half the drop from age 0 to age M: ln(M + s) minus ln(h + s) equals one half of ln(M + s) minus ln s. Doubling and undoing the logs gives (h + s) squared equals s times (M + s). Expanding, the s squared terms cancel, leaving h squared plus 2hs equals sM, so s equals h squared divided by (M minus 2h). With $M = 90$ and $h = 7$ days that is 49/76 = 0.645 days.

**Animation: Vespa freshness: linear versus logscale**
1. Defaults. At 7 days logscale is 0.5 while linear is still 0.922; at 30 days they are 0.219 versus 0.667. Logscale spends its range on the first week.
2. halfResponse = 1 day: a breaking-news profile where yesterday is already half as fresh.
3. maxAge = 180 days: linear freshness now separates documents up to six months old.

**Popularity.** Counts such as views, clicks or inlinks are heavy-tailed: a few documents have orders of magnitude more than the rest. Our five toy documents have views 12, 340, 95000, 50 and 2100. Taking $\ln(1 + v)$ turns them into 2.56, 5.83, 11.46, 3.93 and 7.65, so for counts well above 1 a ratio of 10 becomes a difference of about 2.3. Yahoo notes another standard fix: normalize counts by exposure, for example click-through rate (clicks divided by impressions, where an impression is one time the result was shown to a user) instead of raw clicks.

**Animation: Popularity feature: raw views versus ln(1 + views)**
1. Raw views. D3 has 95000 and everything else looks like zero next to it.
2. ln(1 + views): 2.56, 5.83, 11.46, 3.93, 7.65. The ordering is unchanged, but the gaps between ordinary documents are now visible.

**Click features** come from user behavior: click probability, first click, last click, long-dwell click, skip rate (shown but not clicked while a result below it was; Yahoo's list), and MSLR's query-URL click count and dwell time. They are among the strongest signals, but they are biased by position. In Joachims et al.'s 2005 eye-tracking study, users in the swapped condition saw Google's top two results in reversed order. When the second-shown abstract (the snippet of text under each result link) was judged *more* relevant, users still clicked only the first link 10 times versus only the second link 7 times. The authors call this **trust bias**: users click what is on top partly because it is on top.

**Animation: Swapped order, link 2 more relevant (Joachims et al. 2005, Table 3)**
1. 36 result pages where the second-shown abstract was judged more relevant than the first.
2. Users still clicked only the less relevant top link more often (10) than only the more relevant second link (7). A raw click-count feature inherits this position effect.

> **warn:** A raw click count rewards documents for having been ranked high in the past, which feeds back into ranking them high again. Correcting this is the subject of *Click models and unbiased learning to rank*, which teaches propensity weighting (Joachims, Swaminathan and Schnabel 2017): estimate how likely users are to look at each position at all and weight each click by 1 over that probability. At minimum, normalize clicks by impressions and record the position each impression was shown at.

> **key:** Shape raw signals before the model sees them: turn age into a decaying freshness, counts into logs, and clicks into rates per impression with the position recorded.

**Quiz:** A news ranker uses linear freshness with maxAge 90 days. Editors complain that a 2-hour-old story and a 2-day-old story look the same to the model. What change best fixes this?
A. Use a logscale freshness with a small halfResponse such as 1 day
B. Increase maxAge to 365 days
C. Drop freshness and rely on popularity
D. Use raw age in seconds without transformation

*Answer:* A. Use a logscale freshness with a small halfResponse such as 1 day. Linear freshness drops only 1/90 per day, so 2 hours and 2 days differ by about 0.02. A logscale curve with halfResponse 1 day spends most of its range in the first days. Raising maxAge makes the slope even flatter.

**Quiz:** Which feature is most likely to be inflated by position bias?
A. Title BM25
B. Query-URL click count
C. URL length
D. Document age

*Answer:* B. Query-URL click count. Click counts depend on where the document was shown: top results get examined and clicked more even when a lower result is more relevant, as the swapped-order experiment showed. The other three do not depend on past rankings.

## Lesson 5: Categorical, entity and context features

A user types **thai near me** into a food-delivery app at 8 pm. Text match barely helps: restaurant names rarely contain the word thai, and near me matches nothing. What decides the ranking is whether the restaurant *is* Thai, how far away it is, how good it is, and maybe whether this user usually orders Thai. None of these are text-match scores or simple counts. They are **categorical** (a value from a fixed set, such as a cuisine), **geographic** and **context** features, and each needs its own encoding.

**Category and entity match.** A *query classifier* (a model that maps the query text to a category) predicts that thai near me wants cuisine = thai. The feature is then a match between the query's category and the document's: 1 if equal, else 0, or the classifier's probability for the document's category. The same pattern covers **entity** matches: a brand in a product query, a city in a hotel query, a job title in a job search. Extracting the entity from the query is its own model; the ranking feature is whether, and how confidently, the document has it.

**Distance and closeness.** For local search, the raw feature is the distance between the user and the place. Vespa's `distance(name)` gives it in millionths of a degree and `distance(name).km` in kilometers. `closeness(name)` turns it into a larger-is-better score that falls linearly to 0 at a maxDistance, and `closeness(name).logscale` is the same logarithmic fall-off you met for freshness in lesson 4, tuned so that distance = halfResponse gives exactly 0.5.

$$
\text{closeness} = \max\!\left(1 - \frac{d}{d_{\max}},\, 0\right) \qquad \text{logscale} = \frac{\ln(d_{\max}+s) - \ln(d+s)}{\ln(d_{\max}+s) - \ln s}, \quad s = \frac{h^2}{d_{\max} - 2h}
$$
*Vespa's closeness and logscale closeness, with d the distance, d max the maxDistance and h the halfResponse. With d max = 10 km and h = 1 km (example values; Vespa's defaults are far larger): 0.5 km gives 0.95 linear and 0.634 logscale; 4 km gives 0.6 and 0.204.*

Airbnb's paper on moving its search ranking to a neural network (Haldar and colleagues, 2018) shows why the encoding matters. Raw latitude and longitude had lumpy distributions, so they used the listing's offset from the center of the map shown to the user, then took a log of the offset to get smooth features. They note the transform is lossy, and that this helps: many places share an offset, so the model learns from distance rather than memorizing specific spots. For counts that follow a power law they used log((1 + value) / (1 + median)); for roughly normal features, (value minus mean) / standard deviation.

**Query features** are things like the number of query terms (Vespa's `queryTermCount`), query frequency and query click-through rate. Yahoo also describes **result-set** features: averages of other features over the top documents, such as the average adult score of the results as a signal that the query itself is adult.

**Predict:** A ranking model scores each document as $w \cdot x$ (a linear model: $x$ is the feature vector, $w$ the learned weights). You add the feature query term count. Can this feature ever change the order of documents within one query?

*Answer:* No. Every document for the same query gets the same value, so the linear model adds the same constant $w \cdot c$ to all of them and the order is unchanged. A query feature helps only through **interactions**: a tree model can split on it first (short queries use one sub-ranker, long queries another), or you can cross it with a query-document feature by hand.

**Interaction features** combine signals explicitly: title coverage times a flag for single-word queries, freshness times a query is time-sensitive score, or a document's BM25 divided by the best BM25 in the result list. Trees learn some interactions on their own; linear models need them built by hand.

**User and context features** describe who is asking and when: device, hour of day, the user's past orders per cuisine (an *affinity*), their usual price range. Like query features, they are equal for every candidate of one request, so they matter through crosses: *user's Thai affinity x document is Thai*, *hour is late x restaurant is open*. A cross is a new feature formed from two others, as in the interactions above.

**Encoding a categorical value.** Three standard choices:

- **One-hot**: one 0/1 column per value. Fine for small vocabularies like 8 cuisines.
- **Hashing**: map each value (or a cross such as city x neighborhood) to one of a fixed number of columns with a hash function. scikit-learn's `FeatureHasher` uses signed 32-bit MurmurHash3; its docs warn that few columns cause collisions. Airbnb hashed query city x S2 cell (a map tile) into one integer and learned an embedding for it.
- **Target encoding**: replace each value with the average label of training rows that have it, such as a restaurant's click-through rate. One number per row, however many values exist, which makes it a common choice for high-cardinality ids and the most dangerous of the three.

Tree libraries add a fourth route: LightGBM (used below) can split directly on an integer-coded column declared with `categorical_feature`, searching for the best grouping of categories, which its docs say often beats one-hot.

$$
S_i = \lambda_i \frac{n_{iY}}{n_i} + (1 - \lambda_i)\frac{n_Y}{n}, \qquad \lambda_i = \frac{n_i}{m + n_i}
$$
*scikit-learn's binary target encoding: the category's own click rate (clicks n iY over impressions n i) shrunk toward the global rate n Y over n. With smooth='auto', m is the category's label variance over the global variance, an empirical Bayes estimate.*

**Predict:** A restaurant appears once in the training data, and that impression was clicked. Its encoding is computed from all training rows, including this one. What value does the model see for this row, and why is that a problem?

*Answer:* Exactly 1.0, the row's own click. With one row the variance of its clicks is 0, so the auto smoothing gives m = 0 and no shrinkage at all. In our simulation below, each pair has a graded relevance label from 0 to 3, which the ranker learns, and one logged click, which the CTR feature averages; clicks follow relevance closely. 797 training rows come from restaurants seen once, and for all 797 the naive encoding equals their click. So in training the feature hands the model a copy of part of the outcome it is predicting, a copy that new rows never carry.

The fix is **cross-fitting**: split the training rows into k folds and encode each fold with statistics learned from the other k - 1 folds only, so no row's encoding contains its own label. scikit-learn's `TargetEncoder.fit_transform` does this internally (5 folds by default) and its user guide discourages calling plain `fit` then `transform` on training data because it can leak; use `fit_transform` instead. Validation and serving rows use the encodings learned on all training data; categories never seen get the global mean.

```
import numpy as np, lightgbm as lgb
from sklearn.preprocessing import TargetEncoder
from sklearn.model_selection import KFold

ids_tr, ids_va = train[:, [1]], val[:, [1]]       # restaurant id column
clicks = train[:, 8]

naive = TargetEncoder(target_type="binary").fit(ids_tr, clicks)
te_naive = naive.transform(ids_tr)                  # leaks own click

cf = TargetEncoder(target_type="binary",
                   cv=KFold(5, shuffle=True, random_state=0))
te_cf = cf.fit_transform(ids_tr, clicks)            # out-of-fold
te_val = cf.transform(ids_va)                       # all-train encodings

ranker = lgb.LGBMRanker(n_estimators=200, learning_rate=0.05,
                        num_leaves=15, n_jobs=2)
ranker.fit(np.hstack([base_tr, te_cf]), train[:, 7], group=group_sizes)
# corr(encoding, click): naive 0.740, cross-fitted 0.223
```
*Simulated restaurant search, trained with LightGBM (an open-source GBDT library; LGBMRanker is its ranking model). 300 training and 200 validation queries, 20 candidates each, 3000 restaurants, most seen once or twice. Features: distance, cuisine match, name BM25, rating, log reviews.*

**Animation: NDCG@10 with a restaurant CTR feature (simulated, real run)**
1. Without any restaurant CTR: 0.910 on training queries, 0.849 on held-out validation queries.
2. Naive target encoding: training NDCG jumps to 0.941, but validation falls to 0.831, below having no CTR feature at all. The model trusted a feature that was its own label in training.
3. Cross-fitted encoding: 0.919 train, 0.857 validation, the best held-out result. The honest feature carries a little real signal about restaurant quality.

Airbnb hit the same wall with ids in another form. They fed each listing's id into an embedding and got large NDCG gains on the training set and none on the test set. Their explanation: a listing can be booked at most 365 times a year, so per-listing data is sparse, and the model memorized it. Whatever the encoding, a feature that is specific to one item needs many observations per item before it generalizes.

> **warn:** Any feature built from labels (CTR, conversion rate, average rating from the same events you train on) must be computed only from data the training row could not have seen: other folds, or strictly earlier time. Otherwise training NDCG goes up and online quality goes down.

**Quiz:** A restaurant-CTR feature (mean click rate per restaurant, computed over the whole training log) makes offline training NDCG nearly perfect. Online, the new model is no better than the old one. What is the most likely cause?
A. The feature needs a log transform
B. Target leakage: each training row's own click is inside its encoding, which is extreme for restaurants with few impressions
C. The online traffic has different cuisines
D. Gradient-boosted trees cannot use categorical features

*Answer:* B. Target leakage: each training row's own click is inside its encoding, which is extreme for restaurants with few impressions. Encoding with statistics that include the row's own label lets the model read the answer. Cross-fit the encoding (TargetEncoder.fit_transform) or compute it from an earlier time window, and judge it on held-out queries.

**Quiz:** A linear ranker gets the feature user's past Thai orders. Its weight is large, but rankings for Thai lovers did not change at all. Why?
A. The feature should be one-hot encoded
B. Affinity features need hashing
C. The weight is too small to matter
D. It has the same value for every candidate in one request, so it shifts all scores equally; cross it with document is Thai

*Answer:* D. It has the same value for every candidate in one request, so it shifts all scores equally; cross it with document is Thai. A user feature is constant within a request, exactly like a query feature, so a linear model adds the same amount to every candidate. The cross (affinity x document is Thai) differs across candidates and can reorder them.

**Quiz:** You need a feature for 2 million product brands. Which encoding is a reasonable first choice, and what is its main risk?
A. Cross-fitted target encoding; leakage if done naively and noise for rare brands
B. One-hot; it is always the most accurate
C. Raw brand id as an integer; trees will sort it out
D. Hashing into 8 columns; no risk

*Answer:* A. Cross-fitted target encoding; leakage if done naively and noise for rare brands. One-hot needs 2 million columns and a raw integer id read as a number imposes a meaningless order (declared as categorical, it avoids the order but still has little data per rare brand). Target encoding gives one column but must be cross-fitted and shrunk for rare brands. Hashing into only 8 columns makes most brands collide.

## Lesson 6: Normalization and missing values

Features live on wildly different scales: coverage is between 0 and 1, title BM25 here reaches 1.08, views reach 95000. **Normalization** maps each feature to a common range. The Elasticsearch LTR plugin supports two normalizers and says that some models, especially linear ones like SVMRank (Joachims's RankSVM program), rely on normalization to work correctly. Solr (Apache's open-source search server, built on Lucene like Elasticsearch) has an LTR module that offers the same pair (MinMaxNormalizer with min and max, StandardNormalizer with avg and std) plus an IdentityNormalizer.

$$
z = \frac{x - \mu}{\sigma} \qquad\qquad x_{\text{mm}} = \frac{x - \min}{\max - \min}
$$
*Standard (z-score) normalization, with mu the feature's mean and sigma its standard deviation: the mean maps to 0 and one standard deviation to plus or minus 1. Min-max: the minimum maps to 0 and the maximum to 1.*

**Predict:** Apply z-score normalization to raw views (12, 340, 95000, 50, 2100). Will the result make the four ordinary documents easy to tell apart?

*Answer:* No. The mean is 19500.4 and the population standard deviation is 37757.65, both driven by the single outlier. The z-scores are -0.52, -0.51, 2.00, -0.52, -0.46: four documents are squeezed within 0.06 of each other. Normalization rescales; it does not fix a skewed shape. Apply ln(1 + x) first and the z-scores become -1.20, -0.15, 1.67, -0.76, 0.44.

**Animation: Five ways to encode the same popularity values**
1. Raw views for D1 to D5.
2. z-score of raw values: -0.52, -0.51, 2.00, -0.52, -0.46. The outlier eats the scale.
3. Min-max of raw values: 0, 0.003, 1, 0.0004, 0.022 (shown rounded). Same problem, squeezed into [0, 1].
4. ln(1 + x), then z-score: -1.20, -0.15, 1.67, -0.76, 0.44. Ordinary documents now spread out.
5. ln(1 + x), then min-max: 0, 0.367, 1, 0.154, 0.572.
6. Rank transform (Yahoo's choice): the number of values strictly smaller, divided by n minus 1. Result: 0, 0.5, 1, 0.25, 0.75. Immune to outliers, but equal spacing hides how far apart values really are.

Yahoo normalized all 700 challenge features to [0, 1] with exactly that rank transform (an empirical cumulative distribution), computed jointly over the training, validation and test data. That is fine for a frozen benchmark, but in production fit any transform on training data only and ship its constants with the model (lesson 7). LETOR 4.0 instead ships a **QueryLevelNorm** version that normalizes each feature within the documents of a single query, which is why its sample rows are full of values like 0.000000 and 1.000000.

**Animation: Best title BM25 per query, raw versus query-level min-max**
1. Raw best title BM25 in the toy collection: 1.35 for web server, 1.08 for fast json parser, only 0.43 for json (no title is just json).
2. After per-query min-max, the best document for every query becomes 1.0. Scores are comparable across queries, but the model can no longer see that the best json match is weak.

Elasticsearch's built-in LTR runs tree ensembles such as **LambdaMART** (in Elastic's own rescorer, separate from the community LTR plugin used elsewhere in this course): gradient-boosted trees trained to optimize NDCG, the subject of *Learning to rank: from RankNet to LambdaMART*. Such models are often trained with **XGBoost** (extreme gradient boosting), an open-source boosting library.

> **tip:** Tree models such as LambdaMART split on thresholds, so any global monotone transform of a feature (one that keeps the order of values, such as log, z-score or min-max with fixed constants) leaves the learned splits equivalent. Per-query normalization is different: it changes which documents share a value, so it changes what even a tree can learn.

**Missing values.** Some features do not exist for some pairs: the proximity window when a term is absent, a language-model score when no query term matches, an attribute that was never set. Real systems handle this explicitly:

- LETOR 4.0's NULL version marks missing language-model features as NULL (they would be minus infinity); its MIN version replaces NULL with the feature's minimum within the same query.
- Yahoo sets a feature that is undefined for a dataset to 0.
- The Elasticsearch LTR plugin's `missing_as_zero` option logs 0 when a feature query does not match.
- Vespa's `attribute(name)` returns NaN if not set and warns that undefined values lead to undefined behavior in ranking expressions; check with `isNan()`.

> **warn:** Filling a missing value with 0 is safe only when 0 already means the worst value. For a feature like 1/window it does. For a z-scored feature, 0 means average, so a missing value silently becomes an average document. Use the worst observed value (LETOR's MIN approach) or add a separate is-missing flag. These fills are for models that need a number: tree libraries such as LightGBM and XGBoost accept NaN and learn which branch missing values take, so leaving the value missing keeps it apart from genuinely bad values.

**Quiz:** You fit min-max normalization on last month's training data (views max 95000). Today a document has 400000 views. What does the serving-time normalizer produce, and is that a problem?
A. Exactly 1.0, nothing to worry about
B. An error, because the value is out of range
C. 0, because unknown values default to zero
D. About 4.2, outside the range the model was trained on

*Answer:* D. About 4.2, outside the range the model was trained on. Min-max uses the stored constants: (400000 - 12) / (95000 - 12) is about 4.2. A linear model extrapolates past anything it saw; a tree treats it like the largest training value. Clipping, log transforms or rank-based encodings make this less surprising.

**Quiz:** A z-scored feature has missing values filled with 0. What does the model effectively believe about those documents?
A. That they are the worst on this feature
B. That they are exactly average on this feature
C. That the feature is unknown
D. Nothing, zeros are ignored

*Answer:* B. That they are exactly average on this feature. After z-scoring, 0 is the mean. Filling with 0 claims the document is average, which may be wildly optimistic (or pessimistic). Fill with a deliberate value and add an is-missing indicator if absence carries information.

**Quiz:** Which normalization lets the model compare match strength across queries, so it can tell that the best json match is weak?
A. A global transform with fixed constants, such as min-max fitted on the whole training set
B. Per-query min-max (LETOR QueryLevelNorm)
C. Both preserve it equally
D. Neither, BM25 cannot be compared across documents

*Answer:* A. A global transform with fixed constants, such as min-max fitted on the whole training set. A global transform applies the same constants to every query, so a raw 0.43 stays lower than a raw 1.08. Per-query min-max maps every query's best document to 1, erasing that difference.

## Lesson 7: Feature logging: train on exactly the numbers you serve

Training data for LTR is a **judgment list** (graded labels for query-document pairs, from editors or derived from clicks) joined with a feature vector for each pair. The tempting shortcut is to compute features later, offline, when you assemble training data. That breaks whenever the feature at training time differs from the feature the model will see at serving time. This mismatch is called **train/serve skew**.

The Elasticsearch LTR plugin's guidance is direct: you want the exact value of a feature at the precise time a user interaction happened. OpenSearch's LTR docs (OpenSearch is the open-source fork of Elasticsearch that Amazon started in 2021) say the same and note that a local copy of the index may be slightly out of sync with the live index.

**Building the judgment list.** Grades come from two places. *Editorial* grades come from trained raters who judge each pair on a fixed scale, such as MSLR's 0 to 4: accurate, but slow and expensive, so the lists stay small. *Click-derived* grades come from logged behavior: cheap and plentiful, but biased by position (lesson 4). Elastic's LTR docs note that judgment lists can be made by hand but are commonly populated from behavioral analytics, often with human moderation. Turning clicks into grades without inheriting position bias is the subject of *Click models and unbiased learning to rank*.

**No logs yet**? **Backfill at a point in time.** A team that never logged features can still approximate them. For each judged impression, recompute every feature *as it was at the impression time*: run the feature queries against an index snapshot from that date, and read counters such as views and clicks with a **point-in-time join**, which takes the latest value recorded at or before the impression's timestamp, never a later one. Feast, an open-source feature store, describes its join exactly this way (scan backward from each row's timestamp) and offers an opt-in `filter_by_created_timestamp` flag to keep values backfilled later from leaking into training data. Backfill is still an approximation: code and tokenizers may have changed since. Start logging at query time as soon as you can.

**Predict:** Our toy index grows by five documents titled json schema notes. Nothing about D1 or D2 changed. Recompute their title BM25 for fast json parser: what happens?

*Answer:* Both move. N goes from 5 to 10 and json now appears in 7 titles, so json's title IDF falls from 0.875 to 0.383 while fast and parser become relatively rarer (0.875 to 1.482). Average title length goes from 2.4 to 2.7. D1 rises from 1.08 to 1.45 and D2 falls from 0.43 to 0.19. If D2 was labeled from a click last week, the recomputed feature is not the one the user saw ranked.

**Animation: Title BM25 logged at query time versus recomputed after the index grew**
1. Logged when the user searched (5 documents in the index).
2. Recomputed a week later against 10 documents. The gap between D1 and D2 widened from 2.5x to 7.5x, though neither document changed.

Other common sources of skew:

- **Time-relative features.** Freshness computed at training time (weeks later) is much lower than it was when the user saw the result.
- **Counters that include the outcome.** A popularity feature recomputed after the fact already counts the very click you are trying to predict.
- **Two implementations.** An offline Python pipeline that tokenizes differently from the search engine produces different BM25 values for the same pair.

**Animation: Logging features at query time**
1. The query arrives. The service issues a search that runs the feature set (the plugin's sltr query, which runs a stored feature set or model) for the top results.
2. The engine returns results with each document's feature vector attached, exactly the values used for ranking.
3. The service logs the impression: query, document ids, positions shown and feature vectors.
4. Later the user's clicks are logged and joined to the impression by an id.
5. The trainer reads labels joined with the logged features. Nothing is recomputed, so training sees what serving saw.

In the Elasticsearch LTR plugin, a **feature set** is a named group of features used for logging and model evaluation; each feature is a query written in Mustache, a small template language where a placeholder such as `{{keywords}}` is replaced by the value passed in at search time (Elastic's own built-in LTR has no sltr query; it defines and logs features through its Python client, eland). To log, you add an `sltr` query with a `_name` and an `ltr_log` extension that points at that name; you place it in a bool filter clause so it does not change scores. A bool query combines several clauses, and clauses in its filter section only decide which documents match; they add nothing to the score. In production the same mechanism logs from the `sltr` query that runs the model. Solr's LTR module logs through the `[features]` document transformer (for example `fl=id,score,[features]`, where fl is the list of fields to return) and passes query-time inputs as external feature information, such as `efi.text`.

```
POST _ltr/_featureset/more_movie_features
{ "featureset": { "features": [
  { "name": "title_query", "params": ["keywords"],
    "template_language": "mustache",
    "template": { "match": { "title": "{{keywords}}" } } } ] } }

GET tmdb/_search
{ "query": { "bool": { "filter": [
    { "terms": { "_id": ["7555", "1370", "1369"] } },
    { "sltr": { "_name": "logged_featureset",
                "featureset": "more_movie_features",
                "params": { "keywords": "rambo" } } } ] } },
  "ext": { "ltr_log": { "log_specs": {
    "name": "log_entry1",
    "named_query": "logged_featureset" } } } }
```
*Elasticsearch LTR plugin: define a feature set with one templated feature, then log its values for chosen documents (adapted from the plugin documentation).*

> **key:** Features used for training must be produced by the same code, against the same index state and at the same moment as the features used for serving. Log the vector at query time; do not reconstruct it later.

> **tip:** Store normalization constants with the model, not in a separate preprocessing script. The Elasticsearch LTR plugin puts `feature_normalizers` (for example standard with mean 1970 and standard_deviation 30 for a release year) in the model definition, so serving applies the same transform training used.

**Quiz:** A team logs only document ids and query strings, then recomputes all features nightly for training. Which feature is most at risk of skew?
A. URL length
B. Number of query terms
C. Freshness computed from age relative to now
D. Whether the title contains a query term

*Answer:* C. Freshness computed from age relative to now. URL length, query term count and title containment are stable for a fixed document and query. Freshness relative to now is recomputed hours or days later, so every training example looks older than it was when the user saw it.

**Quiz:** Offline NDCG of the new model is excellent, but online it underperforms the old one. Features were computed by a Python script for training and by the search engine for serving. What is the first thing to check?
A. Whether the learning rate was too high
B. Whether NDCG is the right metric
C. Whether the model has too few trees
D. Whether the two pipelines produce identical feature values for the same query-document pairs

*Answer:* D. Whether the two pipelines produce identical feature values for the same query-document pairs. Train/serve skew is the prime suspect when offline and online disagree. Log the engine's feature vectors for a sample of pairs and diff them against the script's values. Fixing the model cannot help if its inputs differ.

## Lesson 8: Does this feature help? Ablation, importance and feature cost

You add a feature, retrain, and validation NDCG@10 moves from 0.855 to 0.857. Is the feature good, useless or harmful? Feature engineering is a loop of add, measure, keep or drop, and this lesson gives the measuring tools: **ablation** with a paired test, three kinds of **importance**, a check for **redundancy** and **leakage**, and a cost budget.

We reuse the simulated restaurant search from lesson 5 (300 training and 200 validation queries, 20 candidates each), with seven features: name BM25, a near-duplicate BM25 variant (0.9 times name BM25 plus small noise, standing in for the same score with a different k1; correlation 0.997), cuisine match, distance, rating, log reviews and the cross-fitted restaurant CTR.

```
import numpy as np, lightgbm as lgb
from sklearn.metrics import ndcg_score
from scipy.stats import ttest_rel

def train(cols):
    m = lgb.LGBMRanker(n_estimators=200, learning_rate=0.05,
                       num_leaves=15, n_jobs=2, random_state=0)
    return m.fit(X_tr[:, cols], y_tr, group=group_sizes)

def ndcg_per_query(scores):            # one NDCG@10 per val query
    return np.array([ndcg_score([2 ** y_va[m] - 1], [scores[m]], k=10)
                     for m in query_masks])

full = train(ALL)
base = ndcg_per_query(full.predict(X_va))
for name, cols in GROUPS.items():       # ablate one group at a time
    keep = [c for c in ALL if c not in cols]
    abl = ndcg_per_query(train(keep).predict(X_va[:, keep]))
    p = ttest_rel(base, abl).pvalue     # paired over the same queries
    print(f"{name:15s} {abl.mean():.3f}  p={p:.2g}")
```
*Ablation: retrain without one feature group and compare per-query NDCG@10 on the same validation queries with a paired t-test.*

**Ablation** means removing a feature (or a group of related features), retraining, and comparing. Compare per query, not just the averages: each query gets an NDCG with and without the feature, and a *paired* test asks whether the differences are consistently nonzero. A paired t-test divides the mean of the per-query differences by its standard error; a small p-value means a difference this consistent would be unlikely if the feature truly made no difference. We use SciPy's `ttest_rel`. All 200 validation queries have at least one relevant candidate.

**Animation: Validation NDCG@10 when one group is removed (simulated)**
1. All seven features: 0.855.
2. Removing distance costs 0.091 (to 0.764) and removing rating plus reviews costs 0.070 (to 0.785); both p below 1e-14. These features carry the ranking.
3. Cuisine match: -0.012 (p = 0.007), a real but small loss. Restaurant CTR: -0.008 (p = 0.052), borderline at 200 queries.
4. Removing both BM25 columns, or just the variant, changes nothing measurable (0.857, p = 0.48 and 0.46). Read on for why.

**Predict:** Name BM25 is the only text-match feature. Why might dropping it (and its variant) leave NDCG unchanged in this simulation?

*Answer:* Because another feature already carries its information. In the simulation, a restaurant's name matches the query mainly when its cuisine matches, so name BM25 is cuisine match plus noise. With cuisine match present, BM25 adds nothing. This is **redundancy**: an ablation measures what a feature adds *given all the others*, not whether it is informative on its own. Airbnb reported the same: dropping single features gave differences that looked like retraining noise, because the rest of their feature set made up for each one.

**Importance** scores rank features without retraining. LightGBM offers two through `importance_type`: **split** (the default), how many times a feature is used in a split, and **gain**, the total loss reduction of the splits that use it. Both are measured on the training data, inside the trees. **Permutation importance**, as scikit-learn defines it, shuffles one feature's values on held-out data and measures how much the score drops; we shuffled each column across all validation rows 5 times and recomputed NDCG@10. Lundberg, Erion and Lee (2018) showed that gain and split count are *inconsistent*: a model can come to rely more on a feature while its gain or split importance goes down. In their analysis only SHAP values and permutation are consistent.

**Animation: Four importance measures, as shares of each total (simulated)**
1. Split count: distance leads (25%), and the BM25 variant (14%) outranks cuisine match (4%). A 0/1 feature can only be split once per path; continuous ones get split again and again.
2. Gain: cuisine match jumps to 27%, close to distance (26%) and rating (31%). The two BM25 columns share a sliver (2% and 3%).
3. Permutation on validation queries: cuisine match, distance and rating each cost about 0.13 to 0.15 NDCG when shuffled; both BM25 columns about 0, since each can stand in for the other.
4. Mean absolute SHAP value: distance 30%, rating 26%, cuisine match 18%, CTR 12%. It agrees with permutation on which features matter.

Read the disagreements as lessons. Split count rewards features with many distinct values, which scikit-learn's docs also warn about for impurity-based importances (they favor high-cardinality features and can rank features that do not help on unseen data). Correlated features split the credit: the BM25 pair shares gain, and permuting either one alone costs nothing because the other is still there. scikit-learn's docs describe this effect and suggest clustering correlated features and keeping one per cluster. Airbnb also found permutation misleading when features are tied together (shuffling the number of rooms alone creates listings that cannot exist, given price and guest count).

**SHAP per prediction.** A SHAP value splits one prediction into a contribution per feature plus the model's average output, so the parts add up exactly to the score. Lundberg and colleagues' TreeSHAP computes them exactly for tree ensembles in $O(TLD^2)$ time (T trees, L leaves, D depth) instead of time exponential in the number of features; LightGBM exposes it as `predict(X, pred_contrib=True)`. For the top-scoring validation row (cuisine match 1, 0.53 km away, rating 4.8), the average output -1.605 plus distance 2.071, cuisine match 1.881, rating 1.699, CTR 0.517, name BM25 0.367, BM25 variant 0.089 and reviews 0.046 gives its raw score 5.065.

**Leakage check.** Add a feature that was logged *after* the impression: dwell seconds on the restaurant page, which is 0 without a click and grows with how much the user liked it. Alone it scores 0.918 validation NDCG@10, beating the honest seven-feature model (0.855); added to it, the total jumps to 0.960. A single feature that beats the whole model is almost always computing the outcome. At serving time it does not exist yet.

> **warn:** When one new feature gives a suspiciously large jump, ask when its value becomes known. Anything computed from the session after the results were shown (dwell, later clicks, purchase) is a label in disguise.

**Cost.** Each feature costs compute and latency every time a candidate is scored, plus code and data pipelines to maintain. Report gain per cost: a cross-encoder score at 0.76 ms per pair (lesson 3) costs about 76 ms per 100 candidates, so it must buy a significant NDCG gain to stay; a stored rating costs a lookup. Here the BM25 variant gives no measurable gain (p = 0.46) at nonzero cost, so it goes. Because data and traffic drift, the Elasticsearch LTR plugin's docs also advise monitoring the model and retraining as needed: rerun the ablations when you do. A feature that wins offline still needs an online test: an A/B test, or interleaving, which merges two rankers' results into one list, counts which ranker's results get clicked, and usually needs far less traffic. Offline labels derived from clicks also inherit the old ranker's position bias (lesson 4), so an offline gain can be inflated for a feature that mostly copies the old ranking.

> **key:** Keep a feature when removing it costs a statistically reliable drop on held-out queries and that drop is worth its latency. Use gain and split counts only as hints; trust permutation and SHAP on validation data, and ablate correlated features as a group.

**Quiz:** LightGBM's gain importance ranks feature X first. Permutation importance on validation queries says X is near zero. Which explanation fits?
A. Permutation importance is broken for ranking models
B. Gain is measured on validation data and permutation on training data
C. X earns its gain on training data, but held-out queries do not depend on it, because a correlated feature can stand in for it or because X only fit noise
D. X must be a binary feature

*Answer:* C. X earns its gain on training data, but held-out queries do not depend on it, because a correlated feature can stand in for it or because X only fit noise. Gain sums split improvements during training. Permutation measures held-out damage. A feature with a near-copy, or one the model overfit, can have large gain and no held-out importance. Check by ablating X together with its correlated partners.

**Quiz:** You drop feature A: no significant change. You drop feature B: no significant change. You drop both: NDCG falls by 0.05 with p below 0.001. What do you conclude?
A. Both are useless and both should be dropped
B. A and B are redundant with each other: each covers for the other, so keep one of them
C. The paired test is wrong
D. Only A matters

*Answer:* B. A and B are redundant with each other: each covers for the other, so keep one of them. One-at-a-time ablation measures what a feature adds given the rest. Two features carrying the same information each look worthless alone. Group ablation shows the information matters; keep the cheaper or more robust one.

**Quiz:** A new feature, a restaurant's clicks in the last hour, lifts offline NDCG@10 by 0.1. Before any online test, what do you check first?
A. Normalize it per query with min-max, then rerun the paired t-test on the same queries
B. Compare its gain and split importance to confirm that the model really relies on it heavily
C. Ablate it together with the restaurant click rate feature, since the two are correlated
D. Check that its hour ends before each impression and that serving computes it the same way

*Answer:* D. Check that its hour ends before each impression and that serving computes it the same way. A jump that large from one feature is the leakage pattern from this lesson: if the hour reaches past the impression, the feature counts the outcome it should predict. Lesson 7's rule covers the rest: serving must compute the same window from the same logs, or the offline gain does not carry over. Click counts also carry lesson 4's position bias, so even a clean version needs an online A/B test or interleaving.

## Sources

- [Qin and Liu, Introducing LETOR 4.0 Datasets (arXiv 1306.2597)](https://arxiv.org/abs/1306.2597)
- [Microsoft Research: MSLR-WEB30K and MSLR-WEB10K feature list](https://www.microsoft.com/en-us/research/project/mslr/)
- [Chapelle and Chang, Yahoo! Learning to Rank Challenge Overview (PMLR 14, 2011)](https://proceedings.mlr.press/v14/chapelle11a.html)
- [Elasticsearch docs: Learning To Rank](https://www.elastic.co/docs/solutions/search/ranking/learning-to-rank-ltr)
- [Elasticsearch LTR plugin: working with features](https://elasticsearch-learning-to-rank.readthedocs.io/en/latest/building-features.html)
- [Elasticsearch LTR plugin: logging feature scores](https://elasticsearch-learning-to-rank.readthedocs.io/en/latest/logging-features.html)
- [Elasticsearch LTR plugin: uploading a trained model (feature normalization)](https://elasticsearch-learning-to-rank.readthedocs.io/en/latest/training-models.html)
- [OpenSearch docs: LTR logging feature scores](https://docs.opensearch.org/latest/search-plugins/ltr/logging-features/)
- [Vespa rank features reference](https://docs.vespa.ai/en/reference/rank-features.html)
- [Apache Solr Reference Guide: Learning To Rank](https://solr.apache.org/guide/solr/latest/query-guide/learning-to-rank.html)
- [Joachims et al., Accurately Interpreting Clickthrough Data as Implicit Feedback (SIGIR 2005)](https://www.cs.cornell.edu/people/tj/publications/joachims_etal_05a.pdf)
- [Joachims, Swaminathan and Schnabel, Unbiased Learning-to-Rank with Biased Feedback (arXiv 1608.04468)](https://arxiv.org/abs/1608.04468)
- [Vespa docs: phased ranking](https://docs.vespa.ai/en/ranking/phased-ranking.html)
- [Sentence Transformers model card: all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [BAAI model card: bge-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [Model card: cross-encoder/ms-marco-MiniLM-L6-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [Haldar et al., Applying Deep Learning To Airbnb Search (arXiv 1810.09591)](https://arxiv.org/abs/1810.09591)
- [scikit-learn: TargetEncoder and the user guide on cross fitting](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)
- [scikit-learn: FeatureHasher](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.FeatureHasher.html)
- [Feast docs: point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)
- [LightGBM docs: LGBMRanker (importance_type, pred_contrib)](https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.LGBMRanker.html)
- [scikit-learn: permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [Lundberg, Erion and Lee, Consistent Individualized Feature Attribution for Tree Ensembles (arXiv 1802.03888)](https://arxiv.org/abs/1802.03888)
- [Elasticsearch LTR plugin: feature engineering](https://elasticsearch-learning-to-rank.readthedocs.io/en/latest/feature-engineering.html)
- [Chapelle, Joachims, Radlinski and Yue, Large-Scale Validation and Analysis of Interleaved Search Evaluation (ACM TOIS 2012)](https://doi.org/10.1145/2094072.2094078)
