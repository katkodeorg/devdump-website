# BM25: saturating, length-normalized term weighting

How BM25 fixes TF-IDF with k1 and b, where its IDF comes from (the RSJ relevance weight), how Lucene implements it, BM25F, and what tuning, field handling and variants change on a real test collection.

Search and retrieval · Foundation · 9 lessons · about 112 minutes · https://devdump.katkode.com/courses/study-bm25

Why it matters: BM25 is a refined TF-IDF scoring over an inverted index.

Prerequisites: [Inverted indexes and TF-IDF: how keyword search works](https://devdump.katkode.com/courses/study-inverted-indexes-and-tf-idf.md)

## What you will learn

- Explain why raw TF-IDF rewards keyword stuffing and long documents
- Explain what k1 (saturation) and b (length normalization) control and predict the effect of changing them
- Compute a BM25 score by hand from f, document length, avgdl, N and n_t
- Explain why RSJ IDF goes negative and how Lucene's IDF avoids it
- Explain why BM25F pools evidence across fields before saturating
- Compute the full RSJ weight from relevance judgments and show that BM25's IDF is its no-judgment case
- Tune k1 and b on a dev split and judge whether a measured gain is larger than noise
- Explain which BM25 inputs Lucene fixes at index time, which it reads at query time, and what eager scoring trades

## Lesson 1: Why raw TF-IDF ranks a keyword-stuffed page first

You already know the inverted index: for each term it stores a postings list of the documents that contain it, with the term frequency $f_{t,d}$ (how often term $t$ occurs in document $d$). You also know TF-IDF: score a document by summing, over query terms, $f_{t,d}$ times $\log(N/n_t)$, where $N$ is the number of documents and $n_t$ is the document frequency (how many documents contain $t$). This course uses the natural log, $\ln$; the base does not change the ranking. That course also met two patches, sublinear $1 + \log f$ and cosine length normalization; BM25 replaces both with one principled term weight.

BM25 keeps that structure and fixes two things TF-IDF gets wrong. To see them, take one running example used through this whole course: a collection of $N = 1000$ documents whose average length is 20 tokens. The query is `cheap flights`. The term *cheap* appears in $n = 200$ documents and *flights* in $n = 50$, so *flights* is the rarer, more informative word.

Four candidate documents match at least one term:

- **A** (6 tokens): "cheap flights to paris from london". cheap 1, flights 1.
- **B** (12 tokens): a spam page repeating *cheap* 8 times. cheap 8, flights 0.
- **C** (60 tokens): a long travel guide. cheap 2, flights 3.
- **D** (20 tokens, exactly average): flights 2, cheap 0.

**Predict:** Using TF-IDF with natural logs ($\ln(1000/200) = 1.609$ for cheap, $\ln(1000/50) = 2.996$ for flights), which document ranks first?

*Answer:* **B, the spam page**, with $8 \times 1.609 = 12.88$. C is close behind at 12.21 because it is long and simply contains more words. A, the short page that is exactly about cheap flights, comes **last** at 4.61. Both failures come from the same root: TF-IDF trusts raw counts.

**Animation: TF-IDF scores for the query cheap flights**
1. TF-IDF totals (tf times ln(N/n), summed over the two query terms). The stuffed page B wins and the focused page A is last.
2. Score grows linearly with repetition: if B repeated cheap 16 times its score would double to 25.75. Every extra copy is worth as much as the first.
3. Long documents win too: C (60 tokens, 3x the average length) collects counts simply by having room for more words, and beats D.

Problem one is **linearity in term frequency**. The 8th occurrence of *cheap* adds as much evidence as the 1st, but once a page has clearly used the word, more copies say little more about whether it is about cheap things. Problem two is **document length**. A longer document has more chances to contain any word, so raw counts reward length rather than focus.

BM25 comes from Okapi, a research retrieval system built at City University London. Stephen Robertson, Steve Walker and the Okapi team published it at TREC-3 in 1994; TREC, the Text REtrieval Conference, is a yearly evaluation run by the US National Institute of Standards and Technology where search systems are compared on the same documents and queries. BM stands for best match, and 25 numbers it in the team's series of best-match weighting functions. It answers both with two knobs: $k_1$ controls how quickly term frequency **saturates**, and $b$ controls how strongly counts are **normalized by document length**. It also uses a slightly different IDF. The next three lessons take these one at a time.

> **key:** BM25 is still a sum over query terms of (IDF) x (a term-frequency factor). What changes is the term-frequency factor: it is bounded and length-aware instead of a raw count.

**Quiz:** In the TF-IDF ranking above, which change makes repeating cheap stop paying off, while still letting cheap count as evidence?
A. Use log base 10 instead of natural log for the IDF
B. Cap how much any one term can contribute, however often it repeats
C. Add 1 to every term count before multiplying by IDF
D. Multiply each score by the document length

*Answer:* B. Cap how much any one term can contribute, however often it repeats. Changing the log base rescales every score by the same factor, so each extra copy still adds the same amount. Adding 1 to every count keeps the score linear in the count. Multiplying by length makes copies in long pages worth even more. Capping a term's contribution (saturation) is exactly what BM25's $k_1$ factor does: extra copies add less and less, while one occurrence still counts.

**Quiz:** Why does the long document C score high under TF-IDF even though it is not more focused on the query?
A. Its IDF values are higher
B. TF-IDF divides by document length, which favors long documents
C. C contains both query terms, and TF-IDF only scores documents with all terms
D. Longer documents have more tokens, so their raw counts are larger for many terms

*Answer:* D. Longer documents have more tokens, so their raw counts are larger for many terms. IDF depends only on the term, not the document. TF-IDF as written does not divide by length at all, and it scores any document with at least one term (A, B and D are scored too). C wins because a 60-token document simply has room for more occurrences.

## Lesson 2: Term-frequency saturation: what k1 controls

Start with one term and ignore document length for now (assume every document is average length). BM25 replaces the raw count $f$ with a **saturating** function:

$$
w(f) = \frac{f}{f + k_1}
$$
*The term-frequency factor at average document length. It is 0 at f = 0, rises with f, and approaches 1 but never reaches it.*

$k_1 \geq 0$ is a tuning constant. When $f$ is small compared with $k_1$ the factor grows almost linearly; when $f$ is much larger than $k_1$ it flattens toward 1. The final term score is this factor times IDF, so a term can never contribute more than its IDF, however often it repeats. Stephen Robertson and Hugo Zaragoza, in their 2009 survey *The Probabilistic Relevance Framework: BM25 and Beyond* (the main source for this course, called the survey from here on), call this ceiling the **saturation point**.

**Animation: The factor f / (f + k1) for f = 0 to 10**
1. k1 = 1.2 (the Lucene and Elasticsearch default). The first occurrence gives 0.45, the second adds 0.17, the eighth adds only 0.02.
2. Doc B used cheap 8 times: 0.87 versus 0.45 for one occurrence. Eight times the count buys only about 1.9 times the weight.
3. k1 = 0.1: saturation is almost instant. Any presence gives about 0.9 or more, so BM25 behaves almost like a binary present or absent model.
4. k1 = 3: repetitions keep adding weight for longer. f = 10 reaches 0.77.
5. k1 = 10: nearly linear over this range (f = 10 only reaches 0.5). Large k1 moves BM25 back toward raw TF behavior.

**Animation: Saturation curve as k1 changes**
1. Default k1 = 1.2: the curve bends early and is already above 0.8 by f = 5.
2. k1 = 0.1: a step. Only presence matters.
3. k1 = 10: a slow ramp. Frequency keeps mattering far longer.

Why saturate at all? The survey grounds it in the **eliteness** model: a document either is or is not "about" a term (elite for it), and term counts are only indirect evidence of that hidden property. Once the evidence is strong, extra occurrences cannot make a document more than fully about the term, so the weight should approach a limit.

Where does the curve come from? The **Poisson distribution** describes how many times an event happens when it occurs independently at a fixed average rate, like a word turning up while an author writes. The **2-Poisson model** says a term's count follows one Poisson with a high average in elite documents and another with a low average in the rest. Working out the weight this implies for each count $f$ gives a curve that is 0 at $f = 0$, rises with $f$, and levels off at a maximum. That exact weight needs extra parameters that are hard to estimate from data, so Robertson and Walker approximated it with $f/(f+k_1)$, a simple curve with the same shape.

The figure below plots that exact weight for one made-up term, so you can compare shapes instead of taking the approximation on trust. Four numbers set it: the average count in elite documents ($\lambda_1$) and in the others ($\lambda_0$), and the share of relevant ($p_1$) and non-relevant ($p_0$) documents that are elite for the term. Here $p_1 = 0.5$ and $p_0 = 0.1$. Both curves are divided by their own maximum: the survey notes that only the relative increments matter, because the same function is applied to every term.

**Animation: Exact 2-Poisson weight vs the f / (f + k1) approximation**
1. Elite documents use the term 2 times on average, others 0.1 times. The exact weight is 0 at f = 0, 0.47 at f = 1, 0.94 at f = 2, then flat. f/(f + 0.45) shares the three properties: zero start, rise, ceiling.
2. Elite mean 5, non-elite 0.05: the exact curve starts slowly (0.21 at f = 1) and then jumps (0.95 at f = 2). The survey notes that some parameter combinations give such a slow start, which f/(f + k1) cannot copy.
3. Elite mean 3, non-elite 1: a slow S-shaped climb (0.52 at f = 3, 0.90 at f = 5). The best-fitting k1 is now about 1.7. The curve's speed depends on numbers we cannot estimate, which is why BM25 keeps one tunable k1.

Compare $1 + \ln f$, the common sublinear TF from TF-IDF variants. It also bends, but it has no maximum: it keeps growing forever. Robertson and Zaragoza point out that this asymptote is the significant difference between BM25's TF component and most others.

> **warn:** Saturation does not mean repeated terms are ignored. With k1 = 1.2, going from 1 to 2 occurrences still raises the factor from 0.45 to 0.62. It means each extra occurrence is worth less than the one before, with a hard ceiling.

> **tip:** Many textbooks write the factor as $(k_1+1)f/(f+k_1)$. The extra $(k_1+1)$ is the same for every term and document, so it never changes the ranking. It only makes one occurrence at average length score exactly 1 x IDF. Lucene removed it in version 8.0.

**Quiz:** With k1 = 1.2 and average-length documents, doc P contains a term 2 times and doc Q contains it 20 times. Roughly how much larger is Q's factor than P's?
A. About 1.5 times larger (0.94 vs 0.62)
B. 10 times larger
C. Exactly the same
D. About 3 times larger

*Answer:* A. About 1.5 times larger (0.94 vs 0.62). P: 2/(2+1.2) = 0.625. Q: 20/(21.2) = 0.943. The ratio is about 1.5, not 10. That is saturation: ten times the count gives about one and a half times the weight.

**Quiz:** A product search team sees titles like "usb cable usb-c usb charger usb" outranking clean titles for the query usb. Which change to k1 most directly reduces the benefit of repeating a word?
A. Increase k1 from 1.2 to 5
B. Set b to 0
C. Decrease k1 from 1.2 to about 0.5
D. Leave k1, since BM25 already ignores repeats

*Answer:* C. Decrease k1 from 1.2 to about 0.5. Lower k1 makes the factor saturate sooner, so the second and later copies add less. Raising k1 does the opposite. b controls length normalization, not repetition. BM25 does not ignore repeats; with k1 = 1.2 the fourth copy still adds weight.

## Lesson 3: Document length normalization: what b controls

Now let documents have different lengths. Why are some documents long? The survey offers two extreme explanations. **Verbosity**: some authors use more words to say the same thing, so counts should be divided by length. **Scope**: some documents cover more topics, like several documents concatenated, so their counts are honest and should not be divided. Real collections mix both, which argues for a **soft** normalization.

BM25 builds a length factor $B$ from the document length $|d|$ (number of tokens) and the collection average $\text{avgdl}$, then divides the count by it before saturating:

$$
B = (1 - b) + b\,\frac{|d|}{\text{avgdl}}, \qquad \frac{f/B}{k_1 + f/B} = \frac{f}{f + k_1 B}
$$
*In words: B equals (1 minus b) plus b times the document length over avgdl, and dividing f by B before saturating equals f over (f plus k1 times B). b = 1 is full normalization (the verbosity view), b = 0 turns it off (the scope view). Typical b = 0.75 sits in between.*

Do not confuse this length factor $B$ with document B of the running example. Read it as: the document's effective $k_1$ becomes $K = k_1 B$. A document of exactly average length has $B = 1$ and is unchanged. A long document has $B > 1$, so it needs more occurrences to reach the same factor. A short document has $B < 1$ and saturates sooner.

In the running example ($k_1 = 1.2$, $b = 0.75$, avgdl = 20): A (6 tokens) gets $B = 0.25 + 0.75 \times 0.3 = 0.475$ and $K = 0.57$. D (20 tokens) gets $B = 1$, $K = 1.2$. C (60 tokens) gets $B = 0.25 + 0.75 \times 3 = 2.5$ and $K = 3.0$.

**Animation: Factor for a fixed count as document length grows**
1. b = 0: length is ignored. A count of 2 gives 0.625 whether the document has 5 tokens or 100.
2. b = 0.75 (default): f = 2 gives 0.73 at half the average length, 0.625 at average, 0.49 at twice average, 0.34 at four times.
3. b = 1: full normalization, the steepest penalty. At four times average length, f = 2 gives only 0.29.
4. b = 0.75 with f = 10: a high count saturates at any length, so length matters less. Normalization bites hardest on low counts.

**Predict:** Keep k1 = 1.2 and switch b from 0.75 to 0 (no length normalization). Which document gains the most, and does the ranking change?

*Answer:* **C gains the most** (2.14 to 3.14), because it is the longest and was being penalized hardest. With $b = 0$, C moves **above** A (2.09) and takes first place. Short A loses the bonus it got for being concise. B and D barely move: D is exactly average length and B is close to it.

**Animation: BM25 totals as b changes (k1 = 1.2)**
1. b = 0.75 (default): A 2.93, C 2.14, D 1.87, B 1.46. The focused short page wins and the stuffed page is last.
2. b = 0: no length normalization. The long guide C jumps to 3.14 and overtakes A (2.09). D is unchanged at 1.87 since its length is already average.
3. b = 1: full normalization. A rises to 3.38 and C drops to 1.93. D stays at 1.87 because B = 1 for an average-length document at any b.

> **key:** Length normalization is relative to avgdl, so only a document's length compared with the average matters. An average-length document scores the same for every b.

> **warn:** b = 1 is not "more correct". It assumes every long document is just verbose. For collections where long documents genuinely cover more (manuals, books split into chapters), strong normalization buries them. The survey reports that values around 0.5 < b < 0.8 work well in many settings, with optimal values depending on the documents and queries.

**Quiz:** Your index holds tweets whose lengths all fall between 25 and 35 tokens, and nothing else. You move b from 0.75 to 0.3. What do you expect?
A. Large ranking changes, because tweets vary in length
B. All scores become zero
C. Scores become probabilities
D. Small changes, because lengths are all close to avgdl so B stays near 1 either way

*Answer:* D. Small changes, because lengths are all close to avgdl so B stays near 1 either way. B = (1 - b) + b x |d|/avgdl. When every |d|/avgdl is near 1, B is near 1 for any b, so b has little effect. b matters most when lengths vary a lot.

**Quiz:** Under b = 0.75, avgdl = 20, k1 = 1.2, what is K = k1 x B for a 40-token document?
A. 2.1
B. 1.2, the same as k1
C. 2.4, because the document is twice the average
D. 0.6, because long documents saturate sooner

*Answer:* A. 2.1. B = 0.25 + 0.75 x (40/20) = 1.75, so K = 1.2 x 1.75 = 2.1. It is not 2.4 because only the b share of B scales with length; the (1 - b) share stays fixed. A larger K means the long document needs more occurrences to reach the same factor, not fewer.

## Lesson 4: BM25's IDF and a full worked example

The last ingredient is the term weight. BM25 comes from the **probabilistic relevance framework**, which ranks documents by their estimated probability of being relevant to the query. In it, a term's weight compares how likely the term is to appear in a relevant document with how likely it is to appear in a non-relevant one. Stephen Robertson and Karen Sparck Jones derived this weight in 1976 from counts of documents people had judged relevant.

Without any judgments, assume a query term is as likely as not to appear in a relevant document, so its odds there are 1. Estimate its odds in non-relevant documents from the whole collection: $n_t$ documents contain it and $N - n_t$ do not, odds $n_t/(N - n_t)$. The weight is the log of the ratio of the two odds, $\ln((N - n_t)/n_t)$. Adding 0.5 to each count keeps the fraction finite when a term is in no document or in every document. The result is the **Robertson/Sparck Jones (RSJ) IDF**:

$$
\text{IDF}_{\text{RSJ}}(t) = \ln\frac{N - n_t + 0.5}{n_t + 0.5}
$$
*In words: the log of (documents without t, plus 0.5) over (documents with t, plus 0.5). The 0.5 terms are the smoothing correction from the derivation. For rare terms this is very close to the classic ln(N / n).*

**Predict:** With N = 1000, what is the RSJ IDF of a term that appears in 800 documents?

*Answer:* $\ln(200.5 / 800.5) = -1.38$, a **negative** weight. Any term in more than half the documents gets a negative IDF, so matching it *lowers* a document's score. Manning, Raghavan and Schutze's textbook *Introduction to Information Retrieval* (Manning et al. from here on) notes this and suggests a stop list (dropping very common words such as *the*) or flooring each summand at 0.

Lucene (and therefore Elasticsearch) avoids the negative region by adding 1 inside the log. The weight is then always positive and still close to RSJ for rare terms:

$$
\text{IDF}_{\text{Lucene}}(t) = \ln\left(1 + \frac{N - n_t + 0.5}{n_t + 0.5}\right)
$$
*From Lucene's BM25Similarity. N is the number of documents that have the field (docCount), n_t the number of those containing t.*

**Animation: Three IDF formulas against document frequency**
1. For rare terms (left side) all three agree closely: at n = 50 of 1000 they give 3.00, 2.94 and 2.99.
2. RSJ crosses zero at exactly half the collection and goes negative beyond it: at n = 800 it is -1.38.
3. Lucene's version stays positive everywhere (0.22 at n = 800) and tracks ln(N/n) closely across the whole range.

Putting the three pieces together gives the full score. The document score is the sum over query terms that appear in the document:

$$
\text{score}(q,d) = \sum_{t \in q} \text{IDF}(t) \cdot \frac{f_{t,d}}{f_{t,d} + k_1\left(1 - b + b\,\frac{|d|}{\text{avgdl}}\right)}
$$
*In words: for each query term in d, its IDF times f over (f plus k1 times B), where B is (1 minus b) plus b times the document length over avgdl. Terms absent from d contribute 0. As in Robertson and Zaragoza (eq. 3.15) and Lucene.*

Run it on the example with Lucene's IDF: cheap gets 1.608 and flights 2.987, with $k_1 = 1.2$ and $b = 0.75$. Each cell below is IDF x $f/(f + K)$, using the per-document $K$ from the previous lesson (A 0.57, B 0.84, C 3.0, D 1.2).

**Animation: BM25 contribution per query term and document**
1. Full table, k1 = 1.2, b = 0.75. Ranking: A 2.927, C 2.137, D 1.867, B 1.455. The order TF-IDF produced is almost reversed.
2. B's 8 copies of cheap earn 1.455, below the 1.608 IDF ceiling. Saturation means repetition cannot beat matching the rarer word flights, which alone gives D 1.867.
3. C has more of both words than A, yet scores less: K = 3.0 for a 60-token document versus 0.57 for a 6-token one.
4. The flights column dominates: its IDF is almost twice cheap's. Rare query terms carry most of the score.

**Animation: Scoring document C step by step**
1. Score doc C: 60 tokens, cheap 2, flights 3.
2. Length factor: B = 0.25 + 0.75 x 3 = 2.5, so K = 1.2 x 2.5 = 3.0.
3. First term, cheap, occurs twice.
4. IDF(cheap) = ln(1 + 800.5 / 200.5) = 1.608; factor 2 / 5 = 0.4; adds 0.643.
5. Second term, flights, occurs three times.
6. IDF(flights) = ln(1 + 950.5 / 50.5) = 2.987; factor 3 / 6 = 0.5; adds 1.493.
7. Return the sum. It matches row C of the table.

Now build it yourself. The engine below is the whole of BM25 over an inverted index: postings with term counts, one length per document, the collection's $N$ and avgdl, Lucene's IDF, and a loop that touches only documents that contain a query term (the postings walk from the inverted-index course, now with BM25 weights).

```
import math
from collections import Counter, defaultdict

class BM25:
    def __init__(self, docs, k1=1.2, b=0.75):
        self.k1, self.b = k1, b
        self.postings = defaultdict(list)          # term -> [(doc, tf)]
        self.dl = [len(d) for d in docs]
        for i, d in enumerate(docs):
            for t, f in Counter(d).items():
                self.postings[t].append((i, f))
        self.N = len(docs)
        self.avgdl = sum(self.dl) / self.N

    def idf(self, t):                              # Lucene's IDF
        n = len(self.postings.get(t, []))
        return math.log(1 + (self.N - n + 0.5) / (n + 0.5))

    def search(self, query, k=10):
        scores = defaultdict(float)                # doc -> score
        for t in query:
            w = self.idf(t)
            for d, f in self.postings.get(t, []):  # only docs with t
                K = self.k1 * (1 - self.b + self.b * self.dl[d] / self.avgdl)
                scores[d] += w * f / (f + K)
        return sorted(scores.items(), key=lambda x: -x[1])[:k]
```
*BM25 from scratch in about 25 lines of Python. Statistics are computed from the documents you index, nothing is hard-coded.*

```
# The running example as a real 1000-document collection
A = "cheap flights to paris from london".split()
B = ["cheap"] * 8 + ["deal"] * 4
C = ["cheap"] * 2 + ["flights"] * 3 + ["guide"] * 55
D = ["flights"] * 2 + ["news"] * 18
filler = []
for i in range(996):
    t = ["cheap"] if i < 197 else ["flights"] if i < 244 else []
    n = 19 if i < 18 else 20                       # 20000 tokens in all
    filler.append(t + ["w%d" % i] * (n - len(t)))
docs = [A, B, C, D] + filler
eng = BM25(docs)
for d, s in eng.search(["cheap", "flights"], k=4):
    print("ABCD"[d], round(s, 3))                 # A 2.927, C 2.137, D 1.867, B 1.455

import bm25s, rank_bm25                            # two Python libraries
r = bm25s.BM25(method="lucene", k1=1.2, b=0.75)
r.index(docs)
print(r.get_scores(["cheap", "flights"])[:4])      # 2.927 1.455 2.137 1.867
o = rank_bm25.BM25Okapi(docs, k1=1.2, b=0.75)
print(o.get_scores(["cheap", "flights"])[:4])      # 6.053 2.756 4.447 4.036
```
*Build the running example for real (4 documents plus 996 fillers so that N = 1000, n = 200 and 50, avgdl = 20), score it, and compare two libraries. The comments show the printed output from a run (bm25s 0.3.16, rank_bm25 0.2.2).*

Our engine reproduces the table exactly: A 2.927, C 2.137, D 1.867, B 1.455. The `bm25s` library in its `lucene` mode prints the same four numbers. `rank_bm25`'s `BM25Okapi` prints A 6.053, B 2.756, C 4.447, D 4.036: the same order, different numbers. It uses the RSJ IDF (1.384 for cheap, 2.935 for flights instead of 1.608 and 2.987), and multiplies by $(k_1 + 1)$; it would also replace negative IDFs with 0.25 times the average IDF (none occur here). Its default $k_1$ is 1.5, but this run passes 1.2, so the default is not why the numbers differ. Scores from different tools are not comparable; the last lesson of this course looks at the whole family of variants.

> **key:** BM25 = sum over query terms of IDF x f / (f + k1 x (1 - b + b x |d| / avgdl)). Three statistics per term and document: f, |d|, and n_t; two per collection: N and avgdl.

**Predict:** Set k1 = 0 (keep b = 0.75). What do the four scores become?

*Answer:* The factor becomes $f/f = 1$ whenever $f > 0$, so each matched term contributes exactly its IDF and $b$ no longer matters. A and C tie at 4.595 (both terms), D gets 2.987, B gets 1.608. Manning et al. note that $k_1 = 0$ is the **binary** model: only presence counts.

**Quiz:** A colleague's BM25 implementation returns negative scores for the query the cat. What is the most likely cause?
A. A bug in the length normalization
B. k1 is set too high
C. Using the RSJ IDF, which is negative for terms in more than half the documents, such as the
D. avgdl is computed over the wrong field

*Answer:* C. Using the RSJ IDF, which is negative for terms in more than half the documents, such as the. The term weight is the only factor that can be negative: the TF factor f/(f + K) is always between 0 and 1. With RSJ IDF, a term like the in over half the documents gets a negative weight. Fixes: floor at 0, use Lucene's ln(1 + ...) form, or drop stopwords.

**Quiz:** Doc X (average length) contains a query term with IDF 3.0 once. Doc Y (average length) contains a different query term with IDF 1.0 a hundred times. With k1 = 1.2, which contributes more?
A. Y, because 100 occurrences dominate
B. X, because Y's contribution can never exceed its IDF of 1.0
C. They are equal
D. Cannot tell without b

*Answer:* B. X, because Y's contribution can never exceed its IDF of 1.0. X: 3.0 x 1/2.2 = 1.36. Y: 1.0 x 100/101.2 = 0.99, below its ceiling of 1.0. b does not matter because both documents are average length (B = 1).

## Lesson 5: Relevance feedback: the full RSJ weight and query term counts

The previous lesson derived BM25's IDF by assuming we know nothing about which documents are relevant. Now suppose a user of the cheap flights search marks **4 documents as relevant**. Three of them contain *flights*, and only one contains *cheap*. That is real evidence: *flights* seems to matter more than its rarity suggests, and *cheap* less. The probabilistic framework has a weight that uses exactly this evidence, and BM25's IDF is its special case with no judgments.

Four counts go in. $N$ and $n_t$ are as before: documents in the collection, and documents containing $t$. $R$ is the number of documents judged relevant, and $r_t$ is how many of those contain $t$. The weight still compares how likely $t$ is in relevant documents ($r_t$ out of $R$) with how likely it is elsewhere. For "elsewhere" the survey recommends the **complement method**: treat every document not known to be relevant as non-relevant, because the few documents a user judged non-relevant are a small, untypical sample. Experiments, it reports, favor this over using only judged documents.

$$
w^{\text{RSJ}}_t = \ln\frac{(r_t + 0.5)\,(N - R - n_t + r_t + 0.5)}{(n_t - r_t + 0.5)\,(R - r_t + 0.5)}
$$
*The Robertson/Sparck Jones weight (survey eq. 3.2). Top: relevant docs with t, times non-relevant docs without t. Bottom: non-relevant docs with t, times relevant docs without t. Each count gets 0.5 added so no estimate is 0 or infinite.*

**Animation: The four counts behind one term weight**
1. Term flights, no judgments (R = 0). Columns: documents with the term, documents without it. All 50 documents with flights count as non-relevant. The weight is 2.935, the RSJ IDF from the previous lesson.
2. The user marks 4 relevant documents and 3 contain flights. Non-relevant now has 47 with and 949 without. Flights is in 75% of relevant documents but under 5% of the rest: the weight rises to 3.843.
3. Term cheap with the same 4 relevant documents: only 1 contains it (25%), while 199 of the other 996 do (20%). Barely better than chance, so the weight falls from 1.384 to 0.538.
4. If none of the 4 relevant documents had contained cheap, the weight would be -0.818: the term would count as evidence against relevance.

**Predict:** Set $R = r_t = 0$ in the full weight. What formula is left?

*Answer:* The relevant side becomes $0.5/0.5 = 1$ and drops out, leaving $\ln\frac{N - n_t + 0.5}{n_t + 0.5}$: exactly the RSJ IDF of the previous lesson. The survey says this is equivalent to assuming $P(t \mid \text{rel}) = 0.5$, the "as likely as not" assumption we made there. So BM25's IDF is not a separate idea: it is the relevance weight before anyone has judged anything.

Plug the new weights in place of IDF and rescore the four documents (same $k_1 = 1.2$, $b = 0.75$). The comparison below uses the RSJ form on both sides so only the judgments change; the no-judgment scores are slightly lower than the previous lesson's table, which used Lucene's $\ln(1 + \ldots)$ IDF.

**Animation: BM25 with RSJ weights, before and after feedback**
1. No judgments: A 2.75, C 2.02, D 1.83, B 1.25. Same order as the previous lesson.
2. With the 4 judgments: A 2.79, D 2.40, C 2.14, B 0.49. Flights now dominates, so D, which only has flights, overtakes C, and the cheap-stuffed page B sinks.

Reweighting is only half of feedback. Relevant documents also contain words the user never typed, and the survey ranks such candidate terms by an **offer weight**, $r_t \times w^{\text{RSJ}}_t$: a term must be both good evidence and present in many relevant documents. The usual recipe adds the top 10 or so. **Pseudo-relevance** (blind) **feedback** skips the user: run the query, assume the top 5 or 10 results are relevant, and apply the same procedure. The survey notes that it improves results on average but fails on some queries, especially hard ones whose first results are poor.

> **tip:** This course stops at the weight. Rocchio, the RM3 relevance model used as a standard BM25 + feedback baseline in Anserini, and their measured gains and failures are taught in *Query expansion: synonyms, feedback and LLM rewrites*.

> **warn:** Reweighting alone rarely helps much: the survey says term reweighting is not in general an effective way to improve search, and that expanding the query with new terms has to be considered as well. With only a handful of judgments the counts are also noisy; the 0.5 added to each count keeps one judgment from producing an infinite weight, not from being wrong.

One more input lives on the query side. The original Okapi formula had a factor for **query term frequency** $qtf$, how many times a term appears in the query, saturated like document counts but with its own constant $k_3$. The survey reports that this saturation turned out unimportant, so the factor became linear: a term repeated in the query is simply counted again.

$$
\frac{(k_3 + 1)\,qtf}{k_3 + qtf}
$$
*Query-side saturation. With qtf = 1 it is 1. With k3 = 7, two copies count 1.78 times and three copies 2.4 times; as k3 grows it becomes linear in qtf.*

Lucene follows the survey by default. Its `BM25Similarity` source in recent versions (the class that implements BM25 scoring; the next lesson explains similarities) has an optional `k3` parameter, disabled unless set (a negative value), in which case a duplicated query term's weight equals its count; the source comment gives 7 or 8 as common values when it is enabled.

**Quiz:** After feedback on the query cheap flights, which situation gives cheap a negative RSJ weight?
A. Cheap appears in more than half of the whole collection
B. Cheap appears in all of the relevant documents
C. Cheap appears in a smaller share of the relevant documents than of the other documents
D. Cheap appears in exactly one relevant document

*Answer:* C. Cheap appears in a smaller share of the relevant documents than of the other documents. The weight is the log of (odds of t among relevant) over (odds of t among the rest). It is negative when t is relatively rarer in relevant documents. Appearing in over half the collection drives the no-judgment IDF negative, but with judgments what matters is the comparison. One relevant document out of four (25%) against 20% elsewhere still gave +0.538.

**Quiz:** A pseudo-relevance feedback system expands every query from its top 10 results. For which query is it most likely to hurt?
A. An ambiguous query whose top 10 are mostly about the wrong meaning, so the added terms pull the search further off topic
B. A query whose top 10 are all relevant
C. A query with one very rare term
D. Any query, because blind feedback hurts on average

*Answer:* A. An ambiguous query whose top 10 are mostly about the wrong meaning, so the added terms pull the search further off topic. Blind feedback assumes the top results are relevant. When they are, it finds useful new terms; when they are off topic, it adds that topic's words and drifts further away. The survey reports that it helps on average but fails on some queries, especially those whose first results are poor.

**Quiz:** A user types visa visa requirements into a Lucene index with default BM25 settings. How much does the duplicated visa count compared with requirements, other things equal?
A. Once: duplicates are removed
B. 1.78 times
C. It is ignored as a stop word
D. Twice: with k3 disabled, the query term weight equals its count

*Answer:* D. Twice: with k3 disabled, the query term weight equals its count. By default Lucene's k3 is disabled and a duplicated term's weight is its query count, 2. With k3 = 7 enabled it would be 8 x 2 / 9 = 1.78. Lucene does not drop duplicates, and visa is not a stop word.

## Lesson 6: BM25 in Lucene and Elasticsearch: fields, tuning, limits

In Lucene, a **similarity** is the pluggable class that turns index statistics into a score. BM25 is the default similarity in Elasticsearch and in Lucene, with $k_1 = 1.2$ and $b = 0.75$. Both are configurable per field. At query time the engine never computes a score for documents with no query terms: it walks the postings lists of the query terms and scores only the documents it finds there. Both the documents and the query pass through an **analyzer**, the component that splits text into tokens and normalizes them, for example by lowercasing and stemming (cutting words to a common root, so flights also matches flight).

**Animation: Where each BM25 input comes from at query time**
1. The query text goes through the same analyzer used at index time, producing the terms cheap and flights.
2. Each term is looked up in the term dictionary, which yields its document frequency n_t (200 and 50) and a pointer to its postings list.
3. The postings lists supply, per matching document, the term count f. Only these 200 + 50 entries are visited, not all 1000 documents.
4. The scorer combines f with per-field statistics (N = 1000, avgdl = 20) and each document's stored length norm.
5. Scores feed a top-k collector; doc A (2.93) comes first. Simplified: real engines also skip postings that cannot reach the top k.

Some implementation details from Lucene's `BM25Similarity` that change numbers you may see:

- **No $(k_1+1)$ in the numerator** since Lucene 8.0 (LUCENE-8563, the change's number in Lucene's issue tracker). A **boost** is a multiplier you can put on a query clause or field to make it count more; it defaults to 1. Per-term scores are therefore at most IDF x boost.
- **avgdl** is `sumTotalTermFreq / docCount` for the field: the total number of tokens in that field across all documents, divided by the number of documents that have the field. N is the field's `docCount`, so statistics are per field. Elasticsearch splits each index into **shards**, each a separate Lucene index, so they are also per shard there.

- **Document length is stored lossily** in one byte per document. Lengths up to 40 decode exactly, but larger ones round down (Lucene keeps 4 significant bits of the length minus 24): a 100-token field is scored as 96, a 1,000-token field as 984. For 100: 100 minus 24 is 76, binary 1001100; keeping its top 4 bits gives 1001000, which is 72, and 72 plus 24 is 96.
- `discount_overlaps` (default true) excludes tokens at the same position, such as injected synonyms, from the length.

The ceiling has a second payoff: speed. Because no term can add more than IDF x boost, an engine collecting the top 10 can skip every document whose matching terms cannot add up to beat the current 10th best score. Elastic's engineers wrote that because BM25 scores are naturally bounded, Lucene could implement this skipping without first recording maximum scores in the index; it was later refined with block-max WAND (shipped in Lucene 8.0 and Elasticsearch 7.0), which uses a separate maximum for each block of postings. Lucene does not store that maximum score: per block it records pairs of term frequency and document length (impacts) and derives the maximum score from them. Two breaking changes came with it: scores may no longer be negative (Lucene's $\ln(1 + \ldots)$ IDF already never is), and the total hit count is only exact up to a limit (`track_total_hits`). The algorithms themselves, MaxScore and WAND, are taught in the lesson *Getting the top k fast: tiers, MaxScore and WAND* of *Inverted indexes and TF-IDF: how keyword search works*.

**Predict:** Top 10 is being collected and the 10th best score so far is 2.5. The query has two terms whose per-term ceilings (IDF x boost) are 0.9 and 1.4. Must the engine score a document that contains both terms but nothing else?

*Answer:* **No.** Its score is at most $0.9 + 1.4 = 2.3$, below 2.5, so it cannot enter the top 10 and can be skipped unscored. This argument only works because saturation caps each term's contribution; with raw TF-IDF a term repeated 100 times has no ceiling. It also assumes that matching more terms can only raise a score, which fails if some term can contribute a negative amount.

**Multiple fields.** Real documents have a title, a body, anchor text (the clickable words of links on other pages that point to this one). The naive approach scores each field with BM25 and adds the results. Robertson and Zaragoza argue this is wrong: a term's eliteness belongs to the document, so evidence should be combined across fields **first** and saturated **once**. That is **BM25F**: weight each field's length-normalized count, sum, then saturate.

$$
\tilde f_t = \sum_{s} v_s \frac{f_{t,s}}{B_s}, \qquad w_t = \text{IDF}(t)\cdot\frac{\tilde f_t}{k_1 + \tilde f_t}
$$
*BM25F (survey eq. 3.19 to 3.21). In words: for each field s, divide the term's count by that field's length factor B_s and multiply by the field weight v_s; add these into one pooled count, then saturate once with k1 and multiply by IDF.*

**Animation: Summing per-field BM25 vs BM25F**
1. Setup: query cheap flights, both IDFs set to 1, k1 = 1.2, title weight 2, all fields at average length. X matches only cheap (title and body). Y matches both terms once in the body.
2. Per-field sum: X gets 2 x 0.455 + 0.455 = 1.36 and beats Y (0.91). The same word is saturated twice, so repeating it across fields pays like a new term.
3. BM25F: X's evidence is pooled (2 x 1 + 1 = 3) then saturated once: 3 / 4.2 = 0.71. Y keeps 0.91 and correctly wins for matching both terms.

Elasticsearch's `combined_fields` query implements this idea: it scores several text fields as if they were one combined field, using the simple BM25F formula, with field boosts acting as if terms were repeated. It requires the fields to share a search analyzer. By contrast, `multi_match`, the general query that runs one query string against several fields, with the default `best_fields` type uses the score of the single best-matching field (plus a `tie_breaker` share of the others if set).

> **warn:** BM25 only matches the terms you typed, after analysis. A document saying "low-cost airfare" scores 0 for cheap flights. Synonyms, stemming, query expansion (adding related terms to the query) or a dense retriever (a neural network maps query and documents to vectors, ranked by vector similarity) are needed for vocabulary mismatch. See *Query expansion: synonyms, feedback and LLM rewrites* and *Hybrid search: fusing BM25 and dense retrieval*.

> **tip:** Tune k1 and b only with judged queries (results labeled for relevance by people) and a metric such as nDCG, which rewards relevant results more the higher they rank (1 is a perfect ranking). The survey reports 1.2 < k1 < 2 and 0.5 < b < 0.8 as reasonable in many collections, but the best values depend on documents and queries. The lesson *Tuning k1 and b on a real test collection* runs such a sweep.

Two more limits. BM25 scores are only meaningful for ranking documents **within one query**: they are not probabilities, and a 5.0 for one query is not comparable to a 5.0 for another. And BM25 ignores word order and proximity: cheap flights and flights cheap score the same, which is why engines add phrase or proximity queries on top.

**Quiz:** An Elasticsearch index has 5 shards and a rare term that happens to be concentrated in one shard. Why might the same document get a slightly different BM25 score than in a single-shard index?
A. IDF and avgdl are computed from per-shard statistics by default
B. BM25 uses random tie-breaking
C. k1 is divided by the number of shards
D. Norms are only stored on the primary shard

*Answer:* A. IDF and avgdl are computed from per-shard statistics by default. Lucene computes N, n_t and avgdl from the index it searches. In Elasticsearch each shard is a separate Lucene index, and the default query_then_fetch search type scores with local, per-shard term and document frequencies. Skewed terms then get different IDFs per shard. The dfs_query_then_fetch search type gathers global frequencies first, at extra cost.

**Quiz:** You index product records with a 5-word title and a 300-word description, and you want a match in the title to count more without letting a word repeated in both fields dominate. Which approach fits BM25F's reasoning?
A. Score each field with BM25 and sum, with title boost 2
B. Set k1 = 0 on both fields
C. Set b = 1 on the description so long descriptions are ignored
D. Pool weighted counts across fields, then saturate once, for example with combined_fields

*Answer:* D. Pool weighted counts across fields, then saturate once, for example with combined_fields. Summing per-field scores saturates each field separately, so the same word repeated across fields keeps adding nearly full weight. BM25F pools the evidence for a term first, then applies one saturation, while field weights still let the title count more.

## Lesson 7: Tuning k1 and b on a real test collection

Lucene and Elasticsearch default to $k_1 = 1.2$, $b = 0.75$. Anserini, the Lucene-based research toolkit from the University of Waterloo, defaults to $k_1 = 0.9$, $b = 0.4$. Which is right for your documents? Neither the model nor the survey can say: the survey notes the framework gives no guidance on setting them, which is also an opportunity to optimize them against judged queries. So we measure.

The collection is **SciFact** from BEIR, a public benchmark of 18 retrieval datasets. It has 5,183 scientific abstracts (with titles), and its queries are scientific claims such as "0-dimensional biomaterials lack inductive properties". Judgments come in a training split (809 queries) and a test split (300 queries). We use training as the **dev set** for choosing parameters and touch test once. The metric is nDCG@10: each relevant document in the top 10 earns its relevance label divided by $\log_2$(rank + 1), and the sum is divided by the best possible sum, so 1 is a perfect ranking (more in *Search evaluation basics: precision, recall, MAP, MRR and nDCG*). Analysis: lowercase, keep runs of two or more word characters (the `bm25s` default token pattern), drop Elasticsearch's 33-word English stop list (as bundled with `bm25s`), Porter-stem; title and abstract form one field. One CPU process, about 5 seconds for the whole grid.

```
# docs: analyzed title + abstract per SciFact document
# M: term x doc matrix of counts (CSR), dl: document lengths
def bm25_scores(q, k1, b):
    s = np.zeros(N)
    for t in q:
        j = vocab.get(t)
        if j is None: continue
        lo, hi = M.indptr[j], M.indptr[j + 1]
        d, f = M.indices[lo:hi], M.data[lo:hi]    # postings of t
        n = hi - lo
        idf = np.log(1 + (N - n + 0.5) / (n + 0.5))
        s[d] += idf * f / (f + k1 * (1 - b + b * dl[d] / avgdl))
    return s

def mean_ndcg10(split, k1, b):
    return np.mean([ndcg_at_10(bm25_scores(queries[q], k1, b), rels)
                    for q, rels in qrels[split].items()])

grid = {(k1, b): mean_ndcg10("train", k1, b)
        for k1 in [0.5, 0.75, 0.9, 1.2, 1.5, 2.0]
        for b in [0.3, 0.4, 0.5, 0.6, 0.75, 0.9, 1.0]}
best = max(grid, key=grid.get)        # choose on train only
print(best, mean_ndcg10("test", *best))
```
*The sweep, abridged from the script we ran (numpy, scipy CSR postings). ndcg_at_10 sorts the scores, takes the top 10 and applies the standard formula with the judged relevance labels.*

**Animation: SciFact nDCG@10 over k1 (rows) and b (columns)**
1. Dev (809 training queries). Every one of the 42 settings lands between 0.686 and 0.698: the surface is flat, about one point from worst to best.
2. Best on dev: k1 = 1.2 with b = 0.5 or 0.75, tied at 0.698 (in our run they differ by 0.00001). Lucene's default (1.2, 0.75) ties for the dev optimum here.
3. Anserini's default (0.9, 0.4) scores 0.695 on dev, 0.003 lower. Small k1 is worst: at 0.5 every b is below 0.691.
4. The same grid on the 300 test queries. Default (1.2, 0.75) gets 0.677. The test optimum is elsewhere: (1.5, 0.9) at 0.689.

**Predict:** Dev ties (1.2, 0.5) and (1.2, 0.75) at 0.698; you keep the default (1.2, 0.75), which scores 0.677 on test. The test grid's best cell, (1.5, 0.9), scores 0.689. Which number should you report as your tuned BM25?

*Answer:* **The test score of the setting you chose on dev: 0.677 for the default** (0.674 had you taken the other tied cell, (1.2, 0.5), which is what `max` in the sweep above returns in our run). Picking the best cell on the test queries is fitting the parameters to the very queries you report on, so 0.689 overstates what a new query would see. Compared query by query (a paired comparison: the standard error of the mean per-query difference, roughly how much the gap would wobble on a different set of queries), the 0.011 gap has a standard error of 0.004, and it comes from only 34 of the 300 queries changing at all (26 up, 8 down); the other 266 have identical nDCG@10. With so few queries moving, which cell wins on test is partly luck. And the best test cell was chosen as the best of 42 on these same queries, so its lead is inflated; the standard error assumes you picked the cell in advance.

Why did most queries not move? SciFact has about one relevant abstract per query, and nDCG@10 only changes when a relevant document crosses a rank inside the top 10. Changing $k_1$ or $b$ reshuffles scores, but for most queries the relevant abstract is either far ahead or far behind its neighbors. This is typical: small parameter changes act on a minority of queries, so you need many judged queries to see them.

Our default run scores 0.677, but BEIR's paper reports 0.665 for BM25 on SciFact. It used Anserini with $k_1 = 0.9$, $b = 0.4$ and indexed title and text as separate fields; our $(0.9, 0.4)$ cell gives 0.671 on test. The remaining gap most likely comes from analysis and field handling (Lucene's tokenizer and stemmer, separate title and text fields), not from the formula. "BM25 on SciFact" is not one number until you state the analyzer, fields and parameters.

> **warn:** Never tune on the queries you report. Use a dev split or cross-validation, and treat a flat surface as a sign that the defaults are fine: a 0.002 dev gain over the default is within noise for a few hundred queries.

Why does a 1994 formula remain the default first stage? BEIR tested neural retrievers on 18 datasets, almost all of them ones the models were not trained on (called **zero-shot**). Most were trained on MS MARCO (a large set of web questions and passages); DPR was trained on four open-domain question-answering sets instead. On MS MARCO itself, the models trained on it beat BM25 by 7 to 18 points, but across the zero-shot sets most did worse on average: DPR 47.7% below BM25, ANCE 7.4% below, TAS-B 2.8% below. The ones that beat it on average were docT5query (which appends model-generated queries to each document, 1.6% above), ColBERT (which compares query and document token by token, 2.5% above) and reranking BM25's top 100 with a cross-encoder (a model that reads query and document together, 11% above). The authors conclude that BM25 remains a strong baseline for zero-shot retrieval. These are 2021 results; today BM25 is mostly used as the sparse half of hybrid retrieval and as the baseline every learned retriever must beat.

**Animation: BEIR SciFact nDCG@10 by system (from the BEIR paper)**
1. On SciFact, BM25 (0.665) beats the three dense retrievers: DPR 0.318 (trained on question-answering sets), ANCE 0.507 and TAS-B 0.643 (trained on MS MARCO).
2. Late interaction (ColBERT, 0.671) and reranking BM25's top 100 with a cross-encoder (0.688) edge past it. Both are reported in the 2021 paper; newer models have moved these numbers.

> **tip:** Combining BM25 with dense retrieval and reranking its candidates are their own topics: *Hybrid search: fusing BM25 and dense retrieval* and *Multi-stage retrieval: designing the retrieve-then-rerank cascade*.

**Quiz:** Your dev grid's best cell beats the default by 0.002 nDCG@10 over 400 queries, and the surface is flat. What is the sensible choice?
A. Ship the best cell, since any gain is a gain
B. Keep the default (or either setting), because the difference is within noise, and check the test set once
C. Pick the setting that is best on the test set instead
D. Raise k1 to 10 to make the surface less flat

*Answer:* B. Keep the default (or either setting), because the difference is within noise, and check the test set once. On a flat surface, a 0.002 dev difference is smaller than the query-to-query noise, so it does not predict a real gain. Choosing on test leaks the test set into tuning. k1 = 10 makes BM25 nearly linear in tf, which is outside the useful range.

**Quiz:** Switching SciFact from (1.2, 0.75) to (1.5, 0.9) left 266 of 300 queries with identical nDCG@10. Why?
A. k1 and b do not affect the score of documents with only one query term
B. nDCG@10 ignores scores and only uses document ids
C. The analyzer removed most query terms
D. With about one relevant abstract per query, nDCG@10 changes only if that abstract crosses a rank in the top 10, and most score reshuffles do not move it

*Answer:* D. With about one relevant abstract per query, nDCG@10 changes only if that abstract crosses a rank in the top 10, and most score reshuffles do not move it. Scores do change for almost every document, but the metric only sees the rank of the relevant documents within the top 10. When the relevant abstract is well separated from its neighbors, small parameter changes leave its rank alone.

## Lesson 8: Fields measured, and what is fixed at index time

The lesson on Lucene and Elasticsearch argued for BM25F with a two-document toy. Here is the same question on SciFact, whose documents have a short **title** (10.1 tokens on average after analysis) and a long **abstract** (146.6 tokens). Same pipeline as the tuning lesson, $k_1 = 1.2$, $b = 0.75$ for every field, nDCG@10, choices made on the 809 dev queries and reported on the 300 test queries.

Five ways to combine the two fields:

1. **One field**: concatenate title and abstract and index them together.
2. **Sum per field**: score each field with its own BM25 (own $n_t$, own avgdl) and add, with a weight on the title; this is the idea of `multi_match` type `most_fields`, which combines the score from each field.
3. **Max per field**: keep only the better field's score, as `best_fields` does without a tie breaker.
4. **BM25F**: per-field length factors $B_s$, weighted counts pooled, saturated once (the formula from the Lucene lesson, survey eq. 3.19 to 3.21).
5. **Simple BM25F**: weight the counts and the lengths, then use one length factor for the pooled document (survey eq. 3.18). Elasticsearch's `combined_fields` query is based on this simple version.

**Predict:** Start every method with title weight 1, then raise the title weight to 3. Which methods get better and which get worse?

*Answer:* **Sum and max collapse** (0.664 to 0.596, and 0.671 to 0.520), while **both BM25F versions improve** (0.680 to 0.689, and 0.677 to 0.684). In the sum, a title weight multiplies a separately saturated score that already has its own IDF, so a word in a 10-token title earns nearly full weight a second time and swamps the abstract. BM25F only adds the title's counts to the pool before one saturation, so extra weight cannot exceed the term's ceiling.

**Animation: SciFact test nDCG@10 by field strategy**
1. Title weight 1. Simple BM25F with equal weights is exactly the one-field run (0.677 both): pooling counts and lengths is indexing one combined field, as the survey notes.
2. Title weight 3. Sum drops to 0.596 and max to 0.520; BM25F rises to 0.689 and simple BM25F to 0.684.
3. Weights chosen on dev, scored on test: BM25F with title weight 2 gets 0.686, simple BM25F with 3 gets 0.684, +0.7 to +0.9 points over one field. Sum and max are best at weight 1 and still trail.

The gain is real but modest (under one point on 300 queries), and the large effect is the damage done by the per-field sum. The BM25F weights the survey reports for the 2003 TREC web tasks used a body weight of 1 with title weights of 13.5 and 38.4 and anchor weights of 11.5 and 35; our per-field sum shows how badly such weights would behave if each field were saturated on its own.

Now, which parts of all this are decided when documents are indexed, and which when a query runs? In Lucene the index stores the postings (term counts) and, per document and field, a **norm**: the length in one byte, written by the similarity's `computeNorm`, where `discount_overlaps` is applied. Everything else is read at query time: $N$, $n_t$ and avgdl from the index statistics, and $k_1$ and $b$ from the similarity, which builds a 256-entry table of $1/(k_1(1 - b + b \cdot L/\text{avgdl}))$, one per possible stored length.

**Animation: What Lucene fixes at index time and reads at query time**
1. Index time: analysis produces postings with tf and a one-byte length per document and field. Changing the analyzer or how length is counted means reindexing.
2. Query time: statistics and the similarity's k1 and b feed the scorer. Lucene's docs say its supplied similarities can be changed at runtime without reindexing, because they share the same norm.
3. Eager alternative: compute each posting's full score while indexing and store it. Queries just add stored numbers, but k1, b, N, n_t and avgdl are frozen into them.

The one-byte norm is lossy, as the Lucene lesson showed. How much does it cost? On SciFact, 89% of documents have their length rounded (by at most 10%), yet test nDCG@10 moves from 0.677 to 0.676 (paired standard error 0.002). Kamphuis and colleagues found the same on three TREC news collections: no meaningful difference between Lucene's default and an exact-length variant, and negligible time difference. They point out the real cost is flexibility: exact lengths would let the ranking function be swapped at query time, since nothing would be discarded at indexing. (*Inverted indexes and TF-IDF: how keyword search works* checks a Python BM25 against Lucene itself, which needed exactly this one-byte length detail.)

The opposite design moves work to index time. The `bm25s` library computes every posting's complete BM25 contribution during indexing and stores the results in a sparse matrix; a query only adds up the stored values for its terms. We measured both on SciFact in one run (numpy, one process, best of 5 passes over the 300 test queries): computing scores at query time took 0.065 ms per query, adding stored impacts 0.019 ms, with identical results (largest difference 2.4e-6, float32 rounding).

```
# Eager scoring: store each posting's full BM25 contribution at index time
idf = np.log(1 + (N - df + 0.5) / (df + 0.5))     # per term
term_of = np.repeat(np.arange(V), df)              # term id of each posting
K = k1 * (1 - b + b * dl[M.indices] / avgdl)       # per posting
impact = (idf[term_of] * M.data / (M.data + K)).astype(np.float32)
E = sp.csr_matrix((impact, M.indices, M.indptr), shape=M.shape)

def eager_query(q):                                # query time: only additions
    s = np.zeros(N, np.float32)
    for t in q:
        j = vocab.get(t)
        if j is None: continue
        lo, hi = E.indptr[j], E.indptr[j + 1]
        s[E.indices[lo:hi]] += E.data[lo:hi]
    return s
```
*Eager BM25 as we ran it. M is the term-by-document count matrix in CSR form, df the postings length per term. Rebuilding the impacts for new k1 or b took about 2 ms in the same run for SciFact's 497,839 postings.*

> **key:** Index time fixes what is expensive to change: analysis, stored lengths and, in eager or impact-stored designs, the scores themselves. Lucene keeps k1, b and the statistics at query time, so tuning needs no reindex. Eager scoring is faster per query but must be rebuilt when k1, b or the collection statistics change. Learned sparse models store impacts the same way; see *Learned sparse retrieval with SPLADE*.

**Quiz:** A team runs Lucene's built-in BM25 and wants to try b = 0.5 instead of 0.75 on a live index. What does it take?
A. Only a similarity setting change: k1 and b are applied at query time and the stored norms do not depend on them
B. A full reindex, because b is baked into every posting
C. Rebuilding the analyzer
D. Nothing; b cannot be changed in Lucene

*Answer:* A. Only a similarity setting change: k1 and b are applied at query time and the stored norms do not depend on them. Lucene's BM25 stores term counts and a one-byte length; the scorer builds its table from k1, b and avgdl for each query. Lucene's documentation says its supplied similarities can be swapped at runtime without reindexing. In Elasticsearch the similarity lives in the index settings; its docs say that changing the similarity settings on an existing index means closing the index, updating the settings and reopening it, still with no reindex.

**Quiz:** An eager-scoring index (stored BM25 impacts) receives 20% more documents, mostly about a new topic. What goes stale in the stored scores of the old documents?
A. Nothing, because each stored score only depends on its own document
B. Only the term counts
C. N, the document frequencies and avgdl, so every stored IDF and length factor is now slightly off
D. Only the scores of documents longer than avgdl

*Answer:* C. N, the document frequencies and avgdl, so every stored IDF and length factor is now slightly off. A stored impact bakes in IDF (from N and n_t) and the length factor (from avgdl). New documents change all three, so old impacts drift until they are recomputed. A query-time scorer reads fresh statistics on every query.

## Lesson 9: Which BM25? Variants, library differences and what they change

Run the cheap flights example through two Python libraries and you get A 2.927 from one and A 6.053 from the other. Both call it BM25. Chris Kamphuis, Arjen de Vries, Leonid Boytsov and Jimmy Lin, in *Which BM25 Do You Mean?* (ECIR 2020), point out that researchers rarely say which variant they used, or even which $k_1$ and $b$, while practitioners mostly mean Lucene's. This lesson lists the family, then measures whether the choice matters.

The variants they compared, in plain terms:

- **Robertson et al.**: the original, with the RSJ IDF that can go negative.
- **Lucene (default)**: IDF $\ln(1 + \ldots)$ and the one-byte lossy length. **Lucene (accurate)**: the same with exact lengths.
- **ATIRE**: IDF $\ln(N/n_t)$ and the $(k_1 + 1)$ factor, which does not change the ranking.
- **BM25L**: aimed at over-penalized long documents; it adds a constant $\delta$ (0.5 reported best) to the length-normalized count before saturating.
- **BM25+**: adds a lower-bound bonus $\delta$ whenever the term appears at least once.
- **BM25-adpt**: picks a separate $k_1$ for each term (Kamphuis et al. found it undefined for about 90% of terms).
- **TF$_{l \circ \delta \circ p}$ x IDF**: a double-log term frequency plus $\delta$.

$$
\text{BM25+}: \sum_{t \in q \cap d} \ln\frac{N + 1}{n_t}\left(\frac{(k_1 + 1) f}{k_1 B + f} + \delta\right)
$$
*As tabulated by Kamphuis et al., with yet another IDF form and the bonus applied to terms present in the document. B is the usual length factor. Without delta, a match in a very long document is worth almost nothing; with it, any match earns at least delta x IDF.*

**Animation: One match in a long document: BM25 vs BM25+**
1. k1 = 1.2, b = 0.75, one occurrence. This chart uses the textbook form with the extra (k1 + 1), as Kamphuis et al. tabulate it, so at average length the BM25 factor is 1.0 (0.45 without it); at 20 times average it is 0.11, and at 50 times 0.05: almost the same as not matching at all.
2. BM25+ with delta = 1: the same match never drops below 1.0, so a long document that does contain the term keeps a clear edge over one that does not.
3. With b = 0.3 the penalty is gentler to begin with, so the lower bound matters less. The variants differ most for collections with very long documents.

Does any of this change results? We implemented six variants in the SciFact pipeline (same analysis, same postings) and checked three against `bm25s`: Robertson, Lucene and ATIRE scores agreed to within about 1e-5 (float32 rounding; `bm25s` sets negative IDF values to 0 by default, and no test query here has a term with negative IDF). Test nDCG@10 at $k_1 = 1.2$, $b = 0.75$: Robertson 0.681, Lucene 0.677, Lucene with one-byte lengths 0.676, ATIRE 0.679, BM25L 0.677, BM25+ 0.680. Every difference from Lucene is within about 1.4 paired standard errors (the errors range from 0.001 to 0.005). At $k_1 = 0.9$, $b = 0.4$ the spread is 0.669 to 0.673.

**Animation: SciFact test nDCG@10 by BM25 variant**
1. k1 = 1.2, b = 0.75: all six between 0.676 and 0.681. On a full-height axis the bars are indistinguishable, which is the finding.
2. k1 = 0.9, b = 0.4 (Anserini's default): 0.669 to 0.673. Changing the parameters moves each variant by 0.004 to 0.010 in our run, about as much as or more than switching variants (a spread of 0.005).

Kamphuis et al. found the same at scale: on Robust04, Core17 and Core18 (TREC news collections), ANOVA and Tukey's test showed no significant differences between any of the eight variants, and they note that more mundane settings, such as the stop-word list, often matter more. Robertson's negative IDF rarely fires after stop-word removal: on SciFact only one analyzed term (*we*) appears in more than half the abstracts.

Libraries add their own differences. Defaults: Lucene and Elasticsearch $k_1 = 1.2$, $b = 0.75$; Anserini 0.9 and 0.4; `rank_bm25` and `bm25s` 1.5 and 0.75. `rank_bm25`'s `BM25Okapi` replaces negative IDFs with 0.25 times the average IDF. And the name BM25+ does not guarantee the bonus: in the versions we tested (`rank_bm25` 0.2.2, `bm25s` 0.3.16) $\delta$ x IDF is added for every query term to every document, matching or not. That shifts all scores by the same amount, so the ranking is identical to having no $\delta$ at all; we confirmed it on all 300 SciFact test queries. The `bm25s` paper describes this as a "nonoccurrence" score.

> **warn:** When you compare against a published BM25 number, match the variant, k1 and b, the analyzer (tokenizer, stop words, stemmer) and the field setup. The variant is usually the least important of these; the analyzer and parameters are usually the most.

> **key:** BM25 is a family: IDF form, (k1 + 1) scaling, length encoding and lower bounds vary. Measured differences between variants are small; parameter and analysis choices dominate. State all of them when you report a BM25 baseline.

**Quiz:** A paper reports BM25 nDCG@10 = 0.665 on SciFact; your BM25 gets 0.677. What is the most likely reason?
A. Your implementation has a bug, since BM25 is deterministic
B. SciFact's judgments changed between runs
C. Different k1, b, analyzer or field setup, which shift BM25 results more than the choice of variant
D. Your run used a dense retriever by mistake

*Answer:* C. Different k1, b, analyzer or field setup, which shift BM25 results more than the choice of variant. BM25 is deterministic for a fixed configuration, but configurations differ. BEIR used Anserini with k1 = 0.9, b = 0.4 and separate title and text fields; our pipeline gave 0.671 at those parameters and 0.677 at the Lucene defaults. Variant changes moved SciFact by under 0.005.

**Quiz:** Why does BM25+ add a lower bound delta only when the term occurs in the document?
A. To make IDF positive
B. So that a match in a very long document still earns clearly more than no match, instead of being normalized to almost nothing
C. To reward documents that repeat the term many times
D. To speed up query processing

*Answer:* B. So that a match in a very long document still earns clearly more than no match, instead of being normalized to almost nothing. With b = 0.75, a single match in a document 50 times the average length gets a factor of about 0.05 in the textbook form, close to the 0 of a non-matching document. Adding delta to matches only keeps that gap. Adding delta to every document, matching or not, would shift all scores equally and change nothing.

> **tip:** Where to go next: expanding queries with feedback, *Query expansion: synonyms, feedback and LLM rewrites*; learned term weights on the same index, *Learned sparse retrieval with SPLADE*; fusing BM25 with dense vectors, *Hybrid search: fusing BM25 and dense retrieval*; and measuring any of it, *Search evaluation basics: precision, recall, MAP, MRR and nDCG*.

## Sources

- [Robertson and Zaragoza (2009), The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- [Manning, Raghavan and Schutze, Introduction to Information Retrieval, 11.4.3 Okapi BM25](https://nlp.stanford.edu/IR-book/html/htmledition/okapi-bm25-a-non-binary-model-1.html)
- [Lucene BM25Similarity API docs](https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/similarities/BM25Similarity.html)
- [Lucene BM25Similarity source](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/similarities/BM25Similarity.java)
- [LUCENE-8563: Remove k1+1 from the numerator of BM25Similarity](https://issues.apache.org/jira/browse/LUCENE-8563)
- [Elasticsearch docs: similarity module (BM25 defaults)](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html)
- [Elasticsearch docs: multi_match query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html)
- [Elasticsearch docs: search API (search_type and shard statistics)](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html)
- [Elasticsearch docs: combined_fields query (BM25F)](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-combined-fields-query.html)
- [Kamphuis, de Vries, Boytsov and Lin (2020), Which BM25 Do You Mean? A Large-Scale Reproducibility Study of Scoring Variants](https://cs.uwaterloo.ca/~jimmylin/publications/Kamphuis_etal_ECIR2020_preprint.pdf)
- [Thakur et al. (2021), BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)
- [BEIR SciFact corpus, queries and qrels (Hugging Face)](https://huggingface.co/datasets/BeIR/scifact)
- [Lu (2024), BM25S: Orders of magnitude faster lexical search via eager sparse scoring](https://arxiv.org/abs/2407.03618)
- [rank_bm25 source](https://github.com/dorianbrown/rank_bm25)
- [Lucene Similarity source (index-time norms, runtime similarity changes)](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/search/similarities/Similarity.java)
- [Elastic blog: Faster retrieval of top hits in Elasticsearch with block-max WAND](https://www.elastic.co/blog/faster-retrieval-of-top-hits-in-elasticsearch-with-block-max-wand)
