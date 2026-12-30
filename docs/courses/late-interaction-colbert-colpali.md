# Late interaction: ColBERT, PLAID, MUVERA and ColPali

How ColBERT keeps one vector per token and scores with MaxSim, how ColBERTv2, PLAID, MUVERA and XTR make that small and fast, a measured SciFact build, and how ColPali does the same over page images.

Search and retrieval · Advanced · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/late-interaction-colbert-colpali

Why it matters: Late interaction sits between bi-encoders and cross-encoders.

Prerequisites: [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md), [Cross-encoder rerankers: scoring query and document together](https://devdump.katkode.com/courses/cross-encoder-rerankers.md)

## What you will learn

- Explain why late interaction sits between bi-encoders and cross-encoders in cost and quality
- Compute a MaxSim score by hand from query and document token embeddings
- Estimate per-document storage for multi-vector indexes and the savings from 1- and 2-bit residual compression
- Trace PLAID's centroid interaction and pruning stages and explain why they are safe filters
- Build a MUVERA fixed dimensional encoding and explain how it and XTR replace per-token candidate search
- Index and evaluate a ColBERT retriever with PyLate against BM25 and a single-vector model, including size and latency
- Explain how ColPali scores page images patch by patch, how it is trained, and when it beats OCR pipelines
- Plan storage and a two-stage serving pipeline for page retrieval with pooling and binarization

## Lesson 1: Why one vector per document leaves accuracy behind

Recall the two neural rankers you already know. A **bi-encoder** (the semantic search model) turns the query into one vector and each document into one vector, and scores with a dot product. Document vectors are computed offline, so a query costs one encoder pass plus a vector search.

A **cross-encoder** (the reranker) feeds the query and one document *together* through a transformer, so every query word can attend to every document word. It is far more accurate, but nothing can be precomputed: ranking $k$ documents means $k$ full transformer passes at query time.

The ColBERT paper (Khattab and Zaharia, SIGIR 2020; the name is short for contextualized late interaction over BERT) put numbers on that gap for MS MARCO passage ranking, re-ranking the BM25 top 1000 per query on one V100 GPU:

- BM25 alone: MRR@10 of 16.7 (MRR@10 averages 1/rank of the first relevant passage in the top 10 over queries, shown x100).
- BERT-base cross-encoder: MRR@10 of 34.7, but **10,700 ms** and about 97 trillion FLOPs per query.

A search system cannot spend ten seconds per query. The question ColBERT asks: can we keep most of the word-level matching of the cross-encoder while precomputing document representations like a bi-encoder?

**Animation: Three ways to score a query against a document**
1. Bi-encoder: each side is squeezed into one vector, and the document side is computed offline. Cheap, but every detail of the document must survive in one vector.
2. Cross-encoder: query and document go through one transformer together. Every query token attends to every document token, but nothing can be cached, so cost grows with every candidate.
3. Late interaction (ColBERT): encode each side separately, but keep one vector per token. The only cross-talk is a cheap MaxSim step after encoding: each query vector takes its best match among the document vectors.
4. What happens at query time: one short encoder pass for the query, then MaxSim against stored document matrices. The document encoder never runs on the query path.

**Late interaction** means exactly that: the query and the document are encoded independently into *bags of contextual token vectors*, and their interaction is delayed until after encoding, where it is a cheap, parameter-free operation called **MaxSim**, short for maximum similarity: each query token vector finds its most similar document token vector, and those best similarities are added up (lesson 2 works through it). Documents are encoded once at indexing time. The query is encoded once per query, not once per candidate.

**Predict:** ColBERT (BERT-base encoders, 128-dimensional token vectors) re-ranked the same BM25 top 1000. Guess its latency and quality next to the BERT-base cross-encoder's 10,700 ms and MRR@10 of 34.7.

*Answer:* **61 ms and MRR@10 of 34.9** (ColBERT paper, Table 1), over 170x faster with about 7 billion FLOPs per query instead of 97 trillion.

The paper also trained a BERT-base cross-encoder with ColBERT's own loss, which reached 36.0, so late interaction does give up a little quality. Of the 61 ms, only 13 ms were query encoding plus MaxSim; the rest was gathering stored document vectors and copying them to the GPU.

**Animation: MS MARCO dev MRR@10 when re-ranking BM25's top 1000**
1. Pre-BERT neural rerankers (3 to 28 ms each) lift MRR@10 from 16.7 to 29.0. Numbers from the ColBERT paper, Table 1.
2. BERT cross-encoders reach 34.7 to 36.5, at 10,700 ms (base) and 32,900 ms (large) per query.
3. ColBERT: 34.9 at 61 ms. Close to the cross-encoders, at the latency of the older neural models.

> **warn:** ColBERT is not a cross-encoder with a trick. Query tokens never attend to document tokens inside the transformer. All query-document interaction happens in MaxSim, which has no trainable parameters. That is exactly why document vectors can be stored in advance.

> **key:** Late interaction = independent encoding (so documents are precomputed) + token-level matching at query time (so fine-grained evidence is not averaged away into one vector).

MS MARCO is the dataset ColBERT was trained on, so those numbers are *in-domain*. Much of the later interest in late interaction came from *out-of-domain* tests. BEIR (Thakur et al., 2021) evaluates retrievers zero-shot, without training on the target data, across 18 datasets such as scientific claims, financial questions and argument retrieval. Its summary: re-ranking and late-interaction models on average achieve the best zero-shot performances, at high computational costs. By average gain over BM25, ColBERT ranked second (+2.5%), behind BM25 plus a cross-encoder (+11%), and beat BM25 on 9 of the 18 datasets.

The cost showed too: on 1 million DBPedia documents the ColBERT index took 20 GB against 3 GB for a 768-dimension single-vector model and 0.4 GB for BM25, at about 350 ms per query on a GPU. In lesson 7 you measure both sides on a BEIR dataset yourself.

**Quiz:** In a ColBERT system, which computation runs once per (query, candidate document) pair at search time?
A. The BERT pass over the document
B. The BERT pass over the query
C. The MaxSim between the query matrix and the document matrix
D. Projecting document tokens to 128 dimensions

*Answer:* C. The MaxSim between the query matrix and the document matrix. Document encoding (including the projection) happens offline, and the query is encoded once per query. Only the MaxSim, a few small matrix products and max operations, runs per candidate. A cross-encoder instead runs the whole transformer per pair.

**Quiz:** The ColBERT paper reports that at re-ranking depth k = 10 the BERT-base cross-encoder needs about 180x more FLOPs than ColBERT, but at k = 1000 it needs 13,900x more. Why does the gap widen as k grows?
A. ColBERT skips most documents once k is large
B. The cross-encoder's cost grows with k (one transformer pass per document) while ColBERT's dominant cost, the single query encoding, does not
C. MaxSim becomes cheaper per document when k is large
D. BERT attention is quadratic in k

*Answer:* B. The cross-encoder's cost grows with k (one transformer pass per document) while ColBERT's dominant cost, the single query encoding, does not. The cross-encoder pays a full transformer pass over query plus document for each of the k candidates. ColBERT pays one query pass regardless of k, and the per-document MaxSim is tiny. Attention is quadratic in sequence length, not in k.

## Lesson 2: MaxSim: each query token finds its best document token

ColBERT normalizes every token vector to length 1, so a dot product is a cosine similarity between $-1$ and $1$. Given the query matrix $E_q$ (one row per query token) and the document matrix $E_d$ (one row per document token), the relevance score is:

$$
S_{q,d} = \sum_{i=1}^{|E_q|} \max_{j=1}^{|E_d|} \; E_{q_i} \cdot E_{d_j}^{T}
$$
*Equation 3 of the ColBERT paper. For each query vector, take its best similarity over all document vectors, then sum over query vectors.*

Let us run it on a toy. The query is *who founded pixar*. Real ColBERT vectors have 128 dimensions; ours have 4, and we hand-picked them so each axis has a meaning: Pixar-ness, founding, films and awards, and person.

- **Doc A**: *Pixar films won Oscars. It was started by Jobs.* We show 5 of its tokens: films, oscars, pixar, started, jobs.
- **Doc B**: *Pixar films won many Oscars.* Tokens: pixar, films, won, many, oscars.

Doc A answers the question. Doc B is on topic but does not. Note that neither document contains the word *founded*.

**Animation: Doc A: cosine of every query token with every doc token**
1. Step 1: the 3 x 5 similarity matrix $E_q E_d^T$. Each cell is one dot product of 4-number unit vectors (simplified toy; real vectors have 128 numbers).
2. Step 2, row *who*: its best match is *jobs* at 0.91, because *jobs* sits near the person axis. Every other cell in the row is ignored.
3. Row *founded*: best match *started* at 0.98. A synonym match with zero word overlap, something BM25 cannot score.
4. Row *pixar*: best match *pixar* at 0.98. Exact matches still score high, since contextual vectors of the same word stay close.
5. Step 3: sum the row maxima. 0.91 + 0.98 + 0.98 = 2.87. That is the MaxSim score of Doc A.

**Predict:** Doc B contains *pixar* too, plus four film and award tokens. Before looking: will its *founded* row find a good match, and roughly what total do you expect?

*Answer:* No good match exists for *founded*: its best cell is 0.32 (*won*). *who* is no better at 0.26. Only *pixar* matches well at 0.98. Total: **0.26 + 0.32 + 0.98 = 1.56**, far below Doc A's 2.87.

MaxSim rewards a document for covering *every* query token, which is how relevance usually works.

**Animation: Doc B: same query, an on-topic document that does not answer**
1. Doc B's matrix. Its film and award tokens match nothing in this query, so most cells are dim.
2. Row maxima: *who* 0.26 (many), *founded* 0.32 (won), *pixar* 0.98 (pixar). Sum 1.56.
3. Doc A beats Doc B by 2.87 to 1.56. The gap comes almost entirely from *who* and *founded*, the tokens Doc B cannot match.

**Animation: MaxSim is three lines of array code**
1. Call with the toy query (3 x 4) and Doc A (5 x 4).
2. One matrix product gives all 15 cosines at once, the matrix from the first figure.
3. Max over the document axis: one number per query token.
4. Sum over query tokens.

A few properties follow straight from the formula:

- Each query vector contributes at most 1 and at least -1, so the score lies between minus and plus the number of query vectors, $|E_q|$: between -3 and 3 for our 3-token query.
- It sums over **query** tokens, not document tokens. Adding document tokens can only keep or raise each row's maximum; there is no length normalization.
- It has no trainable parameters, so all learning happens in the encoders.
- Each row is a nearest-neighbor question (which stored vector is closest to this query vector?), so vector indexes can find candidate documents without scoring every document. Lesson 5 uses this.

> **warn:** Why max and not average? The ColBERT ablation (an experiment that swaps out one component, retrains, and measures what changes) replaced max with average similarity and MRR@10 dropped noticeably. In the toy, the *founded* row of Doc A averages (0.03 + 0.02 + 0.18 + 0.98 + 0.49) / 5 = 0.34, even though the document contains a near-perfect match. Averaging punishes documents for having other content.

**Quiz:** A query has 2 token vectors and a document has 3. The similarity matrix is [[0.2, 0.7, 0.4], [0.9, 0.1, 0.3]]. What is the MaxSim score?
A. 0.9
B. 2.6
C. 1.6
D. 0.43

*Answer:* C. 1.6. Row 1's best is 0.7 and row 2's best is 0.9, so 0.7 + 0.9 = 1.6. 2.6 sums every cell, 0.9 is the single largest cell, and 0.43 is the average.

**Quiz:** You append 50 unrelated tokens (a cookie banner) to Doc A and re-encode. Ignoring small context shifts in the old tokens, what happens to its MaxSim score for this query?
A. It drops, because the score is normalized by document length
B. It stays the same or rises, because each row keeps its old maximum and can only find a higher one
C. It drops, because the extra tokens lower the average similarity
D. It doubles, because the matrix has more columns

*Answer:* B. It stays the same or rises, because each row keeps its old maximum and can only find a higher one. Each query row takes a max over document tokens. New columns can only tie or beat the old best match. This is why very long or noisy documents are usually split into passages before indexing.

## Lesson 3: Inside the encoders: markers, [MASK] padding and training

ColBERT uses **one** BERT model for both sides and tells them apart with a marker token: `[Q]` for queries and `[D]` for documents, placed right after BERT's `[CLS]`. After BERT, a linear layer with no activation projects each 768-number output down to $m = 128$ numbers, and each vector is normalized to length 1.

The document side then drops the vectors of punctuation tokens, to store fewer vectors. The query side does something more surprising: it **pads the query with BERT's `[MASK]` token** up to a fixed length $N_q = 32$, and truncates longer queries.

**Animation: Building the query input (toy Nq = 12; ColBERT uses 32)**
1. WordPiece tokenization of *who founded pixar* (simplified: the exact split depends on the vocabulary).
2. Add `[CLS]` and the query marker `[Q]` in front and `[SEP]` after, as the official tokenizer does.
3. Pad with `[MASK]` up to the fixed query length (12 in this toy; ColBERT uses 32). These positions carry no words, but BERT still computes an output vector at each.
4. Every position becomes a 128-number unit vector, and all of them take part in MaxSim. The 5 mask vectors act as extra, learned query terms.

The paper calls this **query augmentation**: a soft, differentiable way for the model to *expand* the query with new terms or *re-weight* the terms that matter. Because the mask outputs are contextualized by the real query words, they learn to point toward related concepts. The ablation in the paper shows that removing it noticeably lowers MRR@10.

**Animation: Adding one [MASK] vector to the toy query**
1. Doc A without the mask row: 2.87, as in lesson 2. (Simplified: we hand-picked a mask vector that leans toward *founding* and *Pixar*; real ones are learned.)
2. With the mask row, Doc A gains its best match *started* at 0.87. New score 2.87 + 0.87 = 3.74. In effect the founding concept now counts almost twice.
3. Doc B (same query): the mask row's best match is *pixar* at 0.54, so Doc B moves from 1.56 to 2.10.
4. The gap between the documents grew from 2.87 - 1.56 = 1.31 to 3.74 - 2.10 = 1.64. The mask re-weighted the query toward the part Doc B cannot answer.

**Training (ColBERT v1).** The data are triples: a query $q$, a relevant passage $d^+$ and a non-relevant passage $d^-$ (sampled from BM25 results). ColBERT scores both passages separately with MaxSim and applies a pairwise softmax cross-entropy loss. BERT is fine-tuned, while the linear layer and the `[Q]` and `[D]` embeddings are trained from scratch.

$$
\mathcal{L} = -\log \frac{e^{S_{q,d^+}}}{e^{S_{q,d^+}} + e^{S_{q,d^-}}}
$$
*Pairwise softmax cross-entropy. A softmax over the two MaxSim scores gives the probability the model puts on the relevant passage; the loss is minus the log of that probability, so it falls toward 0 as the relevant passage's score pulls ahead of the negative's.*

**Denoised supervision (ColBERTv2).** MS MARCO labels are sparse: many unlabeled passages are actually relevant, and BM25 negatives are easy. ColBERTv2 instead:

1. Indexes the training passages with an existing ColBERT model and retrieves the top-$k$ for each training query.
2. Scores those pairs with a 22M-parameter MiniLM **cross-encoder**.
3. Trains on 64-way tuples (query, one highly ranked or labeled passage, lower-ranked ones) with a KL-divergence loss (explained next) that makes ColBERT's score distribution match the cross-encoder's, plus in-batch negatives (the other queries' passages in the same training batch, reused as extra negatives).
4. Repeats this once to refresh the negatives.

On MS MARCO dev, MRR@10 went from 36.0 (the original ColBERT in end-to-end retrieval, lesson 5) to 39.7 (ColBERTv2).

**KL divergence**, named after Solomon Kullback and Richard Leibler, who introduced it in 1951, measures how far one probability distribution is from another. ColBERTv2 first turns each model's 64 scores for a tuple into probabilities with a softmax: $p$ from the cross-encoder (the teacher) and $q$ from ColBERT (the student). The loss adds up, over the 64 passages, the teacher's probability times the log of the teacher's probability divided by the student's: $\sum_i p_i \log(p_i / q_i)$.

It is 0 exactly when the two distributions match, and it grows when ColBERT gives low probability to passages the teacher ranks high. With two passages, $p = (0.8, 0.2)$ and $q = (0.5, 0.5)$ give $0.8 \ln 1.6 + 0.2 \ln 0.4 \approx 0.376 - 0.183 = 0.19$. Matching distributions teaches ColBERT the teacher's whole ranking of the 64 passages, not just which one is labeled relevant.

> **tip:** This is the cross-encoder from the prerequisite course doing a new job: it is too slow to serve, but cheap enough to label a few million training pairs, and its knowledge is distilled into the fast late-interaction model.

**Quiz:** A user types the 3-word query *who founded pixar*. With the default query length of 32, how many query vectors take part in MaxSim?
A. 3, one per word
B. 4, one per WordPiece token
C. 7, the tokens plus [CLS], [Q] and [SEP]
D. 32, because the query is padded with [MASK] to 32 positions and every position yields a vector

*Answer:* D. 32, because the query is padded with [MASK] to 32 positions and every position yields a vector. ColBERT pads every query to N_q = 32 with [MASK] tokens, and every position's output vector is used in MaxSim. So the query matrix is always 32 x 128, and the mask vectors act as learned expansion terms.

**Quiz:** ColBERTv2 distills a cross-encoder with a KL-divergence loss over a 64-way score distribution instead of regressing the cross-encoder's raw scores with mean squared error. What is the reason the paper gives?
A. KL divergence is cheaper to compute than MSE
B. ColBERT's scores (sums of cosines) have a restricted scale that may not line up with the cross-encoder's output scale; KL compares the distributions over passages instead
C. MSE cannot be backpropagated through a max operation
D. The cross-encoder only outputs binary labels

*Answer:* B. ColBERT's scores (sums of cosines) have a restricted scale that may not line up with the cross-encoder's output scale; KL compares the distributions over passages instead. A sum of 32 cosines lives in a fixed range, while a cross-encoder's logits can be on any scale. Matching softmax distributions over the same 64 passages only asks ColBERT to rank them the same way, which is what retrieval needs.

## Lesson 4: Storage: why token vectors are heavy and how ColBERTv2 shrinks them

Late interaction stores one vector per document token. The raw size of a document's representation is simply:

$$
\text{bytes}(d) = |E_d| \times m \times b
$$
*|E_d| = number of stored token vectors, m = dimensions per vector, b = bytes per number (4 for float32, 2 for float16).*

**Predict:** Take a 100-token passage. A single-vector model stores one 768-number float32 vector. ColBERT stores 128-number float16 vectors, one per token. How many bytes each, and what is the ratio?

*Answer:* Single vector: 768 x 4 = **3,072 bytes**.

ColBERT: 100 x 128 x 2 = **25,600 bytes**, about 8.3x larger, even though each token vector is 6x shorter than the single vector. Multiply by every passage in the corpus and late interaction becomes a storage problem first.

**Animation: Bytes per document vs document length**
1. m = 128 (ColBERT's default). At 100 tokens: 25.6 KB in float16 versus 3.07 KB for one 768-d float32 vector. Storage grows linearly with length.
2. Shrinking m to 24 helps (4.8 KB at 100 tokens). ColBERT v1 found 24-d float16 vectors cost only about 1 point of MRR@10 on MS MARCO.
3. Back at m = 128, ColBERTv2's 2-bit residual encoding needs 36 bytes per token: 3.6 KB at 100 tokens, close to the single vector. The rest of this lesson builds it.

The ColBERT v1 paper measured the whole MS MARCO index (8.8M passages): 286 GiB at 128 dims in float32, 143 GiB in float16 (154 GiB for the end-to-end index), and, also in float16, 54 GiB at 48 dims and 27 GiB at 24 dims (MRR@10 33.9 versus 34.9). Shrinking dimensions works, but there is a better trick.

**The observation behind ColBERTv2.** Token vectors cluster tightly by meaning. The authors ran k-means (assign each vector to the nearest of k centers, move each center to the mean of its vectors, repeat) on about 600M MS MARCO token vectors and found that roughly 90% of clusters contain at most 16 distinct tokens (under 50% for random vectors), with clusters such as {photos, photo, pictures, photographs}. So a vector is well described by *which cluster it is in*, plus a small correction.

**Residual compression.** Store each vector $v$ as the id $t$ of its nearest centroid $C_t$ plus a coarsely quantized residual $\tilde r \approx v - C_t$ (the residual is what the centroid misses; quantized means each number is rounded to one of a few fixed levels), with each dimension of the residual stored in $b$ = 1 or 2 bits.

$$
\tilde v = C_t + \tilde r, \qquad \text{bits per vector} = \lceil \log_2 |C| \rceil + b \, m
$$
*C is the number of centroids, so the id needs log2 of C bits, rounded up, and the residual b bits for each of the m dimensions. In practice m = 128, a 4-byte integer holds the id, and the residual takes 16 bytes (1-bit) or 32 bytes (2-bit): 20 or 36 bytes per vector, versus 256 in float16.*

How the official code picks the 2-bit buckets: on a held-out sample of token vectors, it computes all residuals and pools their values across every dimension. The 3 bucket **cutoffs** are the 25th, 50th and 75th percentiles of those values, and each bucket's stored **value** is the 12.5th, 37.5th, 62.5th or 87.5th percentile, the middle of its bucket. Every dimension uses the same table. On decompression the code adds centroid and residual, then normalizes to length 1 again.

**Animation: Compressing one toy 8-d vector with 2 bits per dimension**
1. A unit-length 8-d token vector (toy: 4 centroids and 400 sample vectors generated by our script; ColBERTv2 uses 128 dims and hundreds of thousands of centroids).
2. Find the nearest centroid (cosine 0.959). Storing only its id already gives a rough version of v.
3. The residual is what the centroid misses. Its entries are small, between -0.16 and 0.14.
4. Bucket each residual entry with cutoffs -0.071, 0.002 and 0.074 (the sample's quartiles). Bucket 0 to 3 fits in 2 bits: 16 bits for the whole residual.
5. Decoding replaces each 2-bit code (00, 10, 11, 01, 00, 01, 10, 11) with its bucket value: -0.125, -0.030, 0.035 or 0.123 (shown rounded).
6. Add to the centroid and re-normalize. Cosine with the original: 0.998, up from 0.959 for the centroid alone. With 1 bit per dimension it is 0.989.

How many centroids? The indexer uses $|C| = 2^{\lfloor \log_2(16\sqrt{n}) \rfloor}$ for $n$ token vectors, fitted with k-means on a sample. For about 600M vectors, $16\sqrt{6 \times 10^8} \approx 391{,}918$, which rounds down to $2^{18} = 262{,}144$ centroids.

Why a square root? With $K$ centroids, a search first compares the query with all $K$ centroids, then scans the lists of the $p$ closest ones (each centroid keeps a list of the vectors assigned to it). With $n$ vectors spread evenly, each list holds about $n/K$ vectors, so the work is about $K + p\,n/K$ comparisons. The derivation below finds the best $K$. The factor 16 and the rounding down to a power of two are the code's own choices.

$$
\text{cost}(K) = K + \frac{p\,n}{K}, \qquad \frac{d\,\text{cost}}{dK} = 1 - \frac{p\,n}{K^2} = 0 \;\Rightarrow\; K^{*} = \sqrt{p\,n}, \quad \text{cost}(K^{*}) = 2\sqrt{p\,n}
$$
*Too few centroids and each list is long; too many and comparing with the centroids dominates. Scanning p lists instead of one multiplies the best K by the square root of p, so it still grows as the square root of n.*

**Animation: Search work vs number of centroids (n = 1 million vectors)**
1. p = 1: the total is lowest at K = 1,000, the square root of 1 million, where both terms cost 1,000 comparisons, 2,000 in all.
2. p = 4: the best K moves to 2,000 = sqrt(4 n) and the minimum doubles to 4,000. The optimum still scales with the square root of n.
3. p = 16: best K = 4,000 and minimum 8,000. Away from the minimum the curve rises on both sides: left of it list scanning dominates, right of it centroid comparisons do.

Those lists are the index's **inverted list**: for each centroid, the token vectors assigned to it and so their passages, which is how search jumps from a centroid to nearby documents.

**Animation: MS MARCO passage index size (GiB)**
1. Vanilla ColBERT at 16-bit precision: 154 GiB for the 8.8M passages.
2. Residual compression: 25 GiB (2-bit) and 16 GiB (1-bit), including a 4.5 GiB inverted list. That is 6x to 10x smaller.
3. For scale: one 768-d float32 vector per passage is 8,841,823 x 3,072 bytes = 25.3 GiB, before any ANN index overhead.

Does compression hurt quality? Applied to a vanilla ColBERT model with MRR@10 of 36.2 on MS MARCO, 2-bit compression kept MRR@10 at 36.2 (Recall@50, the share of relevant passages found in the top 50, went from 82.1 to 82.3), and 1-bit gave 35.5. Summing many per-token maxima averages out small per-vector errors.

> **warn:** Compression is lossy per vector, and the 1-bit setting does cost measurable quality. Treat 2-bit as the safe default and verify 1-bit on your own evaluation set before shipping it.

**Quiz:** A 200-token passage is stored with ColBERTv2 at 2 bits per dimension, 128 dimensions. How many bytes does it take, ignoring the inverted list?
A. 7,200 bytes
B. 6,400 bytes
C. 51,200 bytes
D. 800 bytes

*Answer:* A. 7,200 bytes. Each vector is a 4-byte centroid id plus 128 x 2 bits = 32 bytes of residual, 36 bytes total. 200 x 36 = 7,200. 6,400 forgets the centroid id, 51,200 is float16 (200 x 128 x 2), and 800 counts only the ids.

**Quiz:** Why does residual compression work so well on ColBERT vectors specifically?
A. ColBERT vectors are binary to begin with
B. MaxSim ignores all but the first few dimensions
C. Token vectors cluster tightly by word sense, so the residual from the nearest centroid is small and survives coarse quantization
D. The centroids are stored at 1 bit per dimension

*Answer:* C. Token vectors cluster tightly by word sense, so the residual from the nearest centroid is small and survives coarse quantization. The paper's cluster analysis shows contextual token vectors concentrate near centroids that each hold a few related tokens. Small residuals lose little when cut to 2 or 1 bits per dimension. Random vectors do not cluster like this, so they would compress worse.

## Lesson 5: Searching millions of passages: candidates, centroids, PLAID

So far we scored documents someone handed us. ColBERT can be used in two ways:

- **Re-ranking**: score the top 1000 from BM25 with MaxSim. Simple, but recall is capped by BM25.
- **End-to-end retrieval**: find candidates directly from the token vectors. ColBERT v1 put all document token vectors in a faiss IVFPQ index.

**faiss** (Facebook AI Similarity Search) is Meta's open-source vector search library, and IVFPQ is one of its index types. It combines two ideas.

**IVF** (inverted file index) runs k-means on the vectors, files each vector in the list of its nearest centroid, and at search time compares the query with the centroids and scans only the lists of the few nearest ones, the same centroid idea as lesson 4. ColBERT v1 used 2,000 lists and searched the 10 nearest to each query vector. The *Vector search and ANN* course covers IVF in depth (not a prerequisite).

**Animation: IVF: scan only the lists of the nearest centroids**
1. Offline: k-means finds the centroids and every stored vector goes into the list of its nearest centroid (simplified: 4 lists; ColBERT v1 used 2,000).
2. Query time: compare the query vector with every centroid. That is only K comparisons, not one per stored vector.
3. Keep the p nearest centroids (here p = 2: centroids 2 and 3). The other lists are never read, which is where the speed comes from, and also where recall can be lost.
4. Scan the vectors in lists 2 and 3 and return the closest ones. A true neighbor filed under centroid 1 would be missed; raising p trades speed for recall.

**PQ** (product quantization) shrinks the stored vectors. It cuts each vector into short sub-vectors and replaces each sub-vector by the id of its nearest entry in a small codebook learned with k-means for that slice. ColBERT v1 cut each 128-number vector into 16 sub-vectors of 8 numbers and stored each as one byte (an id among 256 codebook entries): 16 bytes per vector instead of 256 in float16. Distances are then computed from the codes, approximately. The *Product quantization (PQ)* course builds this step by step (not a prerequisite).

With this index, each of the 32 query vectors fetched its 1000 nearest document vectors, those were mapped to their passages, and only those passages were scored with exact MaxSim. On MS MARCO this gave MRR@10 36.0 and Recall@1000 (share of relevant passages found in the top 1000) 96.8, versus 85.7 for a tuned BM25, at 458 ms per query.

ColBERTv2 replaced faiss with its own centroids: for each query vector, find the nearest `nprobe` centroids, use an inverted list (centroid to token vectors) to collect nearby vectors, decompress them, and keep the best candidates for exact scoring. The PLAID paper (Performance-optimized Late Interaction Driver; Santhanam et al., CIKM 2022) measured that this vanilla pipeline spends most of its time on **index lookup and residual decompression**, often for 10k to 40k candidate passages.

PLAID's insight: the centroid ids are a fixed, discrete vocabulary. One matrix product scores every centroid against every query vector, and that matrix can be reused for every passage. A passage can then be scored approximately using **only its centroid ids**, replacing each token vector by its centroid, without touching any residual:

$$
S_{c,q} = C \, Q^{T}, \qquad \tilde S_{q,d} = \sum_{i=1}^{|Q|} \max_{t \in \text{cent}(d)} S_{c,q}[t, i]
$$
*Centroid interaction. C holds every centroid as a row and Q is the query matrix, so S_cq, C times Q transposed, holds each centroid's cosine with each query vector. MaxSim then runs with each document vector replaced by its nearest centroid; cent(d) is the set of centroid ids of a passage's tokens.*

**Animation: Query vs centroid scores (toy: 3 query vectors, 6 centroids)**
1. One 3 x 6 product $Q C^T$ per query (the transpose of $S_{c,q}$ above). C0 is Pixar-like, C1 founding, C2 films and awards, C3 person, C4 and C5 unrelated. Toy numbers from our script.
2. Centroid pruning: a centroid's best score over all query vectors is 0.99, 0.99, 0.43, 0.97, 0.30, 0.15. With threshold $t_{cs}$ = 0.5, C2, C4 and C5 are dropped from every passage.
3. Doc A's tokens map to {C2, C2, C0, C1, C3}. After pruning: {C0, C1, C3}. Row maxima 0.97 + 0.99 + 0.99 = 2.95 approximate score.
4. Doc B maps to {C0, C2, C2, C2, C2}. Only C0 survives pruning: 0.10 + 0.19 + 0.99 = 1.28. Its four film tokens were never looked at.

**Predict:** Centroid scores are approximations of the true token scores. Do you expect the approximate ranking of 4 documents (A, B and two more toy passages, C and D) to match the exact MaxSim ranking exactly?

*Answer:* Not exactly, and it does not need to. In our toy the approximate scores rank A, C, D, B while the exact scores rank A, B, C, D. The top document is the same, and the close calls in the middle are where the approximation errs.

That is why PLAID uses centroid scores only to **filter**, and runs exact MaxSim on the survivors. The PLAID paper measured that the top 10k passages by centroid-only scoring contain 99+% of vanilla ColBERTv2's top 1000.

**Animation: Toy scores for 4 passages: approximate vs exact**
1. Centroid interaction without pruning: A 2.95, B 1.28, C 1.65, D 1.48.
2. With pruning ($t_{cs}$ = 0.5): D loses its C4 match and falls to 1.28. A is untouched, since its maxima came from strong centroids.
3. Exact MaxSim on decompressed vectors: A 2.87, B 1.56, C 1.54, D 1.52. Same winner; the order of the close runners-up changed.

**Animation: The PLAID pipeline**
1. Stage 1: score Q against all centroids once, take each query vector's nearest nprobe centroids, and collect every passage with a token in them (the inverted list maps centroid to passage ids).
2. Stage 2: approximate scores using only centroid ids, skipping centroids below $t_{cs}$. Keep the top ndocs passages.
3. Stage 3: re-score the survivors with all their centroids (no pruning). Keep ndocs/4.
4. Stage 4: only now load and decompress residuals, for a small set, and compute exact MaxSim. Return the top k.

The ColBERT repo picks defaults by `k` (nprobe is called `ncells` in its config): for $k \le 10$, nprobe 1, $t_{cs}$ = 0.5, ndocs 256; for $k \le 100$, nprobe 2, $t_{cs}$ = 0.45, ndocs 1024; above that, nprobe 4, $t_{cs}$ = 0.4, ndocs $\max(4k, 4096)$. PLAID reports 2.5x to 7x lower latency than vanilla ColBERTv2 on a GPU and 9x to 45x on a CPU, with tens of milliseconds on a GPU even at 140M passages, while keeping retrieval quality.

> **key:** Cheap approximate scores filter, exact scores decide. PLAID is the same funnel as BM25 followed by a cross-encoder, built inside one model: centroid ids are the cheap representation and decompressed vectors are the precise one.

**Quiz:** What does PLAID's centroid pruning skip?
A. Query vectors whose norm is below the threshold
B. Passages shorter than ndocs tokens
C. The residuals of the final top k passages
D. Document tokens whose centroid scores below t_cs against every query vector, during the approximate stage

*Answer:* D. Document tokens whose centroid scores below t_cs against every query vector, during the approximate stage. Pruning drops centroids whose maximum score over all query vectors is below t_cs, so tokens assigned to them are ignored in stage 2. They come back in stage 3, and residuals are decompressed only in stage 4.

**Quiz:** Why can PLAID compute the query-to-centroid score matrix once and reuse it for every candidate passage?
A. Because every passage stores a copy of the centroids
B. Because centroids are a fixed shared vocabulary: each passage token is just a centroid id, so its approximate score is a lookup into the same matrix
C. Because the query has only one vector
D. Because residuals are all zero after compression

*Answer:* B. Because centroids are a fixed shared vocabulary: each passage token is just a centroid id, so its approximate score is a lookup into the same matrix. All passages draw their centroid ids from the same set C. Once $S_{c,q} = C\,Q^{T}$ is computed, approximating any passage's MaxSim is a gather and max over rows of that matrix, with no new dot products and no decompression.

## Lesson 6: Searching multi-vector indexes without PLAID: MUVERA and XTR

PLAID answers one question: which few thousand passages deserve an exact MaxSim score? It does so with ColBERT's own centroid index. Most search systems, though, already run a fast **single-vector** index, built for **maximum inner product search** (MIPS): given one query vector, find the stored vectors with the largest dot product. HNSW graphs, IVF (lesson 5) and DiskANN (a graph index from Microsoft built for billion-scale search on one machine) are such indexes.

MaxSim is not one dot product, so a MIPS index cannot rank documents by it directly. This lesson covers two answers published since PLAID: **MUVERA** changes the representation so that one dot product approximates MaxSim, and **XTR** changes training so that token retrieval alone is enough.

First, what PLAID and ColBERT v1 have in common. The MUVERA paper (Dhulipala et al., Google, 2024) calls it the **single-vector heuristic**: for each query vector, find the nearest document token vectors with MIPS, collect the documents they belong to, then rescore those with exact MaxSim.

Its weakness follows from the formula: a document with one token very close to one query token gets retrieved even if it matches nothing else, while a document that matches every query token fairly well may never be any single token's nearest neighbor. The heuristic also searches an index with one entry per document *token*, tens to hundreds of times larger than one entry per document.

**MUVERA** (multi-vector retrieval algorithm) turns each set of vectors into one long vector, a **fixed dimensional encoding** (FDE), so that the dot product of a query FDE with a document FDE approximates their MaxSim, which the paper calls Chamfer similarity.

Step 1 splits the vector space into regions with **SimHash**, a locality-sensitive hash (a hash under which nearby points tend to collide): draw $k_{sim}$ random Gaussian vectors $g_1, \dots, g_{k_{sim}}$ and give every vector one bit per $g$, 1 if its dot product with $g$ is positive. The bit string names one of $B = 2^{k_{sim}}$ partitions. Two vectors at a small angle are on the same side of most random hyperplanes, so a query token and its best document token usually share a partition.

$$
\vec q_{(k)} = \sum_{q \in Q,\; \varphi(q) = k} q, \qquad \vec p_{(k)} = \frac{1}{|\{p \in P : \varphi(p) = k\}|} \sum_{p \in P,\; \varphi(p) = k} p
$$
*Step 2, one block per partition k (phi is the SimHash partition). The query block sums its tokens in k; the document block averages its tokens in k. The FDE concatenates the B blocks.*

Why sum on one side and average on the other? If each query token's best match were the only document token in its partition, the block dot product would be exactly that token's MaxSim term. When several document tokens share the partition, *summing* them would add all their similarities and reward documents for having many tokens there; *averaging* keeps the block near one token's worth, at the price of blurring the best match with its neighbors.

Two more rules. If no document token lands in partition $k$, the document block is **filled** with the document token whose bit string differs from $k$ in the fewest bits, so a query token there still finds a nearby match. Queries are never filled, or a query token would count several times. Finally the process is repeated $R_{reps}$ times with fresh hyperplanes, each block optionally shrunk to $d_{proj}$ dimensions by a random matrix of +1 and -1 entries (divided by $\sqrt{d_{proj}}$), and the repetitions concatenated: $d_{FDE} = B \cdot d_{proj} \cdot R_{reps}$. The paper's main setting is 20 x 32 x 16 = 10,240 dimensions.

**Animation: Toy SimHash partitions with 2 hyperplanes (4 partitions)**
1. The lesson 2 toy: 4-d unit vectors (fitted by our script to reproduce lesson 2's cosines) hashed by 2 random Gaussian hyperplanes, one random draw (seed 0). Each row is one token; a 1 marks its partition, named by its 2 bits.
2. Query side: *who* and *founded* both land in 11, *pixar* in 10. Block 11 of the query FDE is therefore who + founded.
3. Doc A: *pixar* lands in 10 with the query's *pixar*, a clean match. *films*, *oscars* and *jobs* crowd into 11.
4. The miss: *started*, the best match of *founded* (cosine 0.98), sits in 01. Its dot product with the first hyperplane is -0.005, just across the boundary. Block 11 can only offer *founded* the average of films, oscars and jobs.

**Animation: The three toy FDEs: 4 blocks of 4 numbers**
1. Query FDE, blocks 00, 01, 10, 11 left to right. Blocks 00 and 01 are zero (no query token there), block 10 is *pixar*, block 11 is *who* + *founded*.
2. Doc A: block 10 is *pixar*, block 11 the average of films, oscars, jobs, block 01 is *started*. Block 00 was empty, so it is filled with *pixar* (1 bit away from 00; *started* ties and the first token wins).
3. Dot product, block by block: 0 + 0 + 0.98 (pixar with pixar) + 0.53 (who + founded against the average) = 1.51. *started* sits in block 01, where the query has zeros, so it contributes nothing.
4. Doc B: pixar in 10, its 4 film and award tokens averaged in 11, blocks 00 and 01 filled. Dot product 0.98 + 0.325 = 1.305.

**Predict:** Exact MaxSim gave Doc A 2.87 and Doc B 1.56. The FDE dot products are 1.51 and 1.305. Does this one FDE still rank A first, and what would make the estimate more reliable?

*Answer:* Yes, 1.51 against 1.305, but by a thin margin, and both scores are far below the exact ones because averaging blurs the best matches.

Over 10,000 random draws of the two hyperplanes (our script), A outscores B in 94% of draws. Concatenating 20 independent repetitions, as the paper does, fixes the order: A won in all 2,000 trials we ran, with mean scores 1.74 and 1.06 (divided by 20 to stay on the same scale). Repetitions average out unlucky boundaries like the one that split *founded* from *started*.

**Animation: Toy scores: exact MaxSim vs FDE dot products**
1. Exact MaxSim from lesson 2: 2.87 and 1.56.
2. One FDE (seed 0): 1.51 and 1.305. Same order, small gap; in 6% of random draws the order flips.
3. Mean over 20 repetitions, averaged across 2,000 trials: 1.74 and 1.06. Still an underestimate, but a stable ranking signal, which is all a first stage needs.

**Animation: MUVERA: one MIPS search, then one exact rerank**
1. Offline: each document's token vectors become one FDE, indexed like any single vector. The paper used a DiskANN graph index and compressed each 10,240-dimension FDE to 1,280 bytes with product quantization.
2. Query time: one query FDE, one MIPS search. No per-token searches and no deduplication of documents.
3. Exact MaxSim over the candidates' stored token vectors fixes the order the approximation got wrong. The paper also merges similar query vectors before this step (ball carving) to make it cheaper.

What the paper measured on ColBERTv2 embeddings: FDE retrieval reached the recall of the single-vector heuristic while retrieving 2 to 5 times fewer candidates. End to end against PLAID on six BEIR datasets, MUVERA averaged 10% higher recall with 90% lower latency, using the same 10,240-dimension FDEs everywhere, and the only knob tuned was the graph search beam width. On MS MARCO the two matched within 0.4% recall.

Because SimHash and the projections are random, not learned, FDEs are **data-oblivious**: new documents need no re-clustering, unlike PLAID's centroids.

We ran FDEs on real ColBERTv2 vectors: the SciFact index you build in the next lesson (5,183 abstracts, 300 test claims, exact MaxSim nDCG@10 0.692), brute-force dot products over the FDEs, then exact MaxSim on the FDE top 100.

- 1,280 dimensions (10 reps x 16 partitions x 8): FDE alone nDCG@10 0.355; reranked 0.596. The exact top-1 document was in the FDE top 100 for 85% of claims.
- 10,240 dimensions (20 x 32 x 16, the paper's setting): FDE alone 0.527; reranked **0.680**. The exact top-1 was in the FDE top 100 for 98% of claims, and 81% of the exact top 10.

So FDE scores alone rank poorly, but they find the right candidates once the dimension is large enough, and the rerank does the rest. One run, our numpy code, 2 CPU threads.

**XTR** (contextualized token retriever; Lee et al., Google DeepMind, NeurIPS 2023) attacks the other end. ColBERT's inference has three stages: token retrieval finds candidate documents, **gathering** loads *all* token vectors of every candidate, and scoring runs MaxSim. Training, however, only ever sees the scoring stage, so nothing teaches the model to make a relevant document's tokens win the token retrieval.

XTR simulates retrieval in training. For each query token, a document token counts only if it is in the top $k_{train}$ by similarity among *all* tokens of all documents in the mini-batch; the score sums those surviving maxima and divides by $Z$, the number of query tokens that retrieved at least one token of the document. If the positive document's tokens are outscored by a negative's, they are not retrieved, its score drops, and the loss pushes back.

$$
f_{\mathrm{XTR'}}(Q, \hat D) = \frac{1}{n} \sum_{i=1}^{n} \max_{j} \Big[ \hat A_{ij}\, q_i^{\top} d_j + (1 - \hat A_{ij})\, m_i \Big]
$$
*Inference score (Equation 4). A_ij is 1 if document token j was among query token i's top k' retrieved tokens. Retrieved similarities are reused from the search; for a query token that retrieved nothing from this document, the missing similarity m_i is imputed.*

The imputed value has a natural bound: a token that was not retrieved scored below every retrieved one, so $m_i$ is at most the similarity of query token $i$'s $k'$-th retrieved token, and XTR simply uses that value. No document vectors are loaded and no new dot products are computed. In the paper's MS MARCO setting, scoring drops from about $0.36 \times 10^9$ to $0.09 \times 10^6$ FLOPs per query, and XTR roughly doubles the chance that a gold token is retrieved. On BEIR it advanced the state of the art by 2.8 nDCG@10 without distillation. The catch: it is a training change, so it needs an XTR-trained model; the paper notes this imputation works well especially when the model is trained with the XTR objective.

**Choosing a retrieval path** for a late-interaction model:

- **PLAID** (the ColBERT library, PyLate's fast-plaid): compressed centroid index built for ColBERT; strong, but its own engine with several knobs.
- **MUVERA FDEs plus MaxSim rerank**: any single-vector ANN index serves the first stage; keep the token vectors for the rerank.
- **XTR**: token retrieval with no gathering, if you train or use an XTR model.
- **Engine multi-vector fields as a reranker**: Qdrant stores a multivector per point and scores it with the `max_sim` comparator; Vespa stores token tensors and computes MaxSim in a ranking expression over candidates retrieved by a cheaper first phase. Lesson 9 builds this for ColPali. Elasticsearch's `rank_vectors` field does the same with a `maxSimDotProduct` script for second-stage ranking, and Qdrant's FastEmbed library can compute MUVERA FDEs as a postprocessing step.

> **key:** MUVERA moves the multi-vector problem into the representation (one FDE per document, any MIPS index); XTR moves it into training (retrieved tokens are enough to score). Both keep MaxSim as the definition of relevance.

**Quiz:** MUVERA retrieves candidates with FDE dot products. Why does it still rerank them with exact MaxSim?
A. Because FDE dot products are only an approximation: averaging blurs best matches and random partitions can split a query token from its best document token, so the order among candidates is noisy
B. Because MIPS indexes cannot return more than 10 results
C. Because the FDE of the query is only computed after retrieval
D. Because FDEs are learned and need a second model to calibrate them

*Answer:* A. Because FDE dot products are only an approximation: averaging blurs best matches and random partitions can split a query token from its best document token, so the order among candidates is noisy. In the toy, one FDE scored Doc A 1.51 instead of 2.87 because *started* fell across a hyperplane boundary. FDEs are good enough to put the right documents in the candidate set, and exact MaxSim on a few hundred candidates restores the precise order. FDEs are random and data-oblivious, not learned.

**Quiz:** In XTR, query token 5 retrieved its top k' = 100 document tokens and none belongs to document D; its 100th retrieved token had similarity 0.42. What does XTR use as token 5's contribution for D?
A. 0, since nothing was retrieved
B. The exact MaxSim term, computed by loading D's token vectors
C. 0.42, the k'-th retrieved similarity, an upper bound on the missing value
D. The average similarity of all 100 retrieved tokens

*Answer:* C. 0.42, the k'-th retrieved similarity, an upper bound on the missing value. Any token of D scored below all 100 retrieved tokens, so its similarity is at most 0.42. XTR imputes that bound instead of gathering D's vectors, which is how it removes the gathering stage. Using 0 would punish documents for one missed token.

## Lesson 7: Build and evaluate a ColBERT retriever yourself

Time to run the real thing and check the claims of this course on data ColBERT never saw. The collection is BEIR's **SciFact**: 5,183 scientific abstracts, and 300 test claims as queries, each with about one relevant abstract. The baselines match the other search courses: BM25 ($k_1 = 1.2$, $b = 0.75$, Porter stemming, `bm25s`' English stop list, title and abstract as one field) scores nDCG@10 0.677, and the small single-vector model all-MiniLM-L6-v2 0.645.

The tool is **PyLate**, LightOn's library for training and serving late-interaction models, built on Sentence Transformers. The model is `colbert-ir/colbertv2.0`, the ColBERTv2 checkpoint of lessons 3 and 4. Everything ran on one CPU with 2 threads; rerun it rather than trusting copied figures.

```
import torch
from pylate import models
torch.set_num_threads(2)

model = models.ColBERT("colbert-ir/colbertv2.0", device="cpu",
                       document_length=300)       # BEIR setting; the default here is 180
texts = [d["title"] + " " + d["text"] for d in corpus]   # 5,183 abstracts
D = model.encode(texts, is_query=False, batch_size=16)   # list of (n_tokens, 128) arrays
Q = model.encode([queries[q] for q in qids], is_query=True)  # each (32, 128): [MASK]-padded
print(sum(len(d) for d in D) / len(D))           # 235.7 vectors per abstract
```
*Step 1: encode. Encoding the corpus took 229 s with 2 CPU threads (148 s at 180 tokens); a single query takes about 12.5 ms.*

Two things to check before any index. First the query matrix: always 32 x 128, the `[MASK]` padding of lesson 3. Second the document length. SciFact abstracts (title plus text) average 337 tokens, and this checkpoint's default cut is 180, which truncates 91% of them; 55% are still cut at 300. At 180 tokens our full pipeline scored **0.646**, below BM25; at 300, the length the ColBERTv2 paper used on BEIR, it scored **0.692**, matching the paper's 69.3 for SciFact. At 180 tokens, the end of almost every abstract was simply never indexed.

At 300 tokens the corpus becomes 1,221,388 token vectors, 235.7 per abstract. Stored as float16 that is 313 MB, against 8 MB for MiniLM's one 384-number float32 vector per abstract: the storage problem of lesson 4, measured.

```
from pylate import indexes

index = indexes.PLAID(index_folder="idx", index_name="scifact",
                      override=True, nbits=2)     # 2-bit residuals, as in ColBERTv2
doc_ids = [d["_id"] for d in corpus]              # SciFact ids, the keys of qrels
index.add_documents(documents_ids=doc_ids,
                    documents_embeddings=D)       # k-means, codes, residuals, inverted lists

results = index(Q, k=100)                         # per query: [{"id": ..., "score": ...}, ...]
runs = [[r["id"] for r in res] for res in results]
print(sum(ndcg10(r, qrels[q]) for r, q in zip(runs, qids)) / len(qids))
```
*Step 2: a PLAID index with PyLate's fast-plaid backend, then top-100 retrieval and nDCG@10 (ndcg10 as in the Hybrid search lab). Building took 147 s here.*

**Animation: SciFact test, 300 claims: nDCG@10 (one run)**
1. Baselines: BM25 0.677, MiniLM 0.645. SciFact is a domain where BM25 is strong.
2. ColBERT with documents cut at 180 tokens: 0.646. At 300 tokens, brute-force exact MaxSim over every abstract: 0.692.
3. PLAID with 2-bit residuals, top 100: 0.688, within 0.004 of exact. Compression and centroid pruning cost almost nothing here (4-bit: 0.690).
4. Rerank mode, no ColBERT index at all: MaxSim over BM25's top 100 gives 0.695, the best number in this run.

Are those gains real? Test them per claim (paired randomization test and bootstrap, as in the lab of *Hybrid search: fusing BM25 and dense retrieval*). Exact ColBERT against MiniLM: **+0.047**, 71 claims up and 46 down, p = 0.005, a real gain over a small single-vector model (6 layers against ColBERT's 12; all-MiniLM-L6-v2 was trained on over 1 billion sentence pairs from many sources, not on MS MARCO alone), so the comparison is not size-matched. Against BM25: +0.015, 61 up and 52 down, p = 0.36, 95% interval -0.016 to +0.046, not distinguishable from noise. Reranking BM25's top 100: +0.018 over BM25, p = 0.22. PLAID's loss against exact search (-0.004, p = 0.40) is not significant either.

That is the BEIR picture of lesson 1 in miniature: late interaction clearly beats a small single-vector model here, but a strong lexical baseline on a term-heavy scientific dataset is hard to beat.

**Animation: What is stored for 5,183 abstracts (MB)**
1. One 384-d float32 vector per abstract: 8.0 MB. 1.22 million float16 token vectors: 313 MB, 39x more.
2. fast-plaid's 2-bit index: 39.1 MB of residuals (32 bytes per vector), 9.8 MB of centroid ids (8 bytes each), 4.2 MB for 16,384 float16 centroids and 5.1 MB of inverted lists, about 58 MB in all: 7x MiniLM.
3. The folder holds 107 MB because fast-plaid also keeps merged copies of codes and residuals; with 4 bits per dimension it is 185 MB. Measure the folder, not the formula. 16,384 centroids is exactly lesson 4's rule: 2 to the floor of log2 of 16 x sqrt(1.22M).

**Animation: Per-query time with 2 CPU threads (median, ms)**
1. Every path starts with one query encoding, about 12.5 ms.
2. Candidates and scoring: BM25 0.08 ms plus MaxSim over 100 in-memory candidates 0.66 ms; brute-force MaxSim over all 5,183 abstracts 17 ms; fast-plaid's search 269 ms (it includes its own setup per call).

> **warn:** At 5,000 documents an index is slower than brute force: fast-plaid's per-query overhead dwarfs scoring everything. PLAID, MUVERA and HNSW pay off at millions of passages, where brute force means reading gigabytes per query. Benchmark at your real corpus size, and on the hardware you will serve from.

**Rerank mode** needs no late-interaction index: keep the token vectors in a store keyed by document id, take the top 100 from whatever first stage you already run, and score them with MaxSim. Its recall is capped by the first stage (BM25's Recall@100 here is 0.919), but it is the quickest way to add ColBERT to an existing system, and the cheapest to evaluate.

```
import numpy as np

def maxsim(Q, D):                      # lesson 2, unchanged
    return (Q @ D.T).max(axis=1).sum()

reranked = []
for qi, cands in enumerate(bm25_top100):           # 100 doc indices per claim from BM25
    s = np.array([maxsim(Q[qi], D[d]) for d in cands])
    reranked.append([cands[j] for j in np.argsort(-s)])
```
*Step 3: rerank BM25's top 100 with exact MaxSim. 0.66 ms per claim here, with all vectors in RAM.*

```
from ragatouille import RAGPretrainedModel

RAG = RAGPretrainedModel.from_pretrained("colbert-ir/colbertv2.0")
RAG.index(index_name="my_index", collection=my_documents)
results = RAG.search("who founded pixar", k=10)
```
*RAGatouille, a Python library, wraps the ColBERT library: indexing (with compression) and search in three calls. It has had no release since May 2025, so for new projects PyLate, the library we just used, is the maintained path.*

**Token pooling** at indexing time attacks the other factor of storage, the number of vectors. Clavié et al. (2024) cluster each document's token vectors with hierarchical (Ward) clustering and replace each cluster by its mean; a pool factor of 2 halves the vectors, and their BEIR runs lost nearly nothing at 2 and under 3% at 3. PyLate exposes it as `model.encode(texts, is_query=False, pool_factor=2)`. On our SciFact vectors, factor 2 kept 611,980 vectors (50.1%) at nDCG@10 0.689, factor 3 kept 408,872 (33.5%) at 0.690, against 0.692 unpooled; neither difference is significant.

**Fine-tuning** uses the losses of lesson 3. PyLate's `Contrastive` loss scores each query against every document in the batch with MaxSim and applies cross-entropy with a temperature, the in-batch version of ColBERT v1's training. Its `Distillation` loss takes a teacher's scores for several passages per query and minimizes the KL divergence between the softmaxed teacher and student scores, ColBERTv2's recipe. `colbert-ir/colbertv2.0` dates from 2021, and PyLate's docs now start from newer checkpoints such as `lightonai/GTE-ModernColBERT-v1`, so try the lab with one. The snippet below follows the PyLate docs; we did not run it here (it wants a GPU and a training set).

```
from pylate import losses, models, utils
from sentence_transformers import SentenceTransformerTrainer, SentenceTransformerTrainingArguments

model = models.ColBERT("colbert-ir/colbertv2.0")
# triples (query, positive, negative): in-batch contrastive, like ColBERT v1's loss
loss = losses.Contrastive(model=model, temperature=0.02)
# or teacher scores over n passages per query: KL distillation, like ColBERTv2
# loss = losses.Distillation(model=model)

trainer = SentenceTransformerTrainer(
    model=model, train_dataset=train_triples, loss=loss,
    args=SentenceTransformerTrainingArguments(output_dir="out", num_train_epochs=1,
                                              per_device_train_batch_size=32),
    data_collator=utils.ColBERTCollator(model.tokenize))
trainer.train()
```
*Fine-tuning sketch from the PyLate documentation, not run here. train_triples has query, positive and negative columns.*

**Quiz:** Your ColBERT index ends up about 7 times the size of your single-vector index. Which two knobs from this course shrink it the most without retraining?
A. Lower the query length from 32 to 8, and use fewer k-means iterations
B. Residual compression with fewer bits per dimension (ColBERTv2 / PLAID nbits), and token pooling at indexing time
C. Switch MaxSim to an average over document tokens, and drop the inverted list
D. Increase nprobe and ndocs

*Answer:* B. Residual compression with fewer bits per dimension (ColBERTv2 / PLAID nbits), and token pooling at indexing time. Size is vectors x bytes per vector. Residual compression cuts the bytes (2-bit: 32 bytes of residual instead of 256 in float16), token pooling cuts the vectors (factor 2 halves them; 0.689 vs 0.692 here). Query length does not touch the index, averaging changes the model's scores, and nprobe and ndocs are search-time knobs.

**Quiz:** Rerank mode (BM25 top 100 + MaxSim) scored 0.695 and full PLAID retrieval 0.688 on SciFact. When would full retrieval still be worth building?
A. Never, since rerank mode scored higher
B. When the corpus has fewer than 10,000 documents
C. When queries are longer than 32 tokens
D. When relevant documents often share few words with the query, so BM25's top 100 misses them and a reranker cannot recover them

*Answer:* D. When relevant documents often share few words with the query, so BM25's top 100 misses them and a reranker cannot recover them. A reranker can only reorder what the first stage found. On SciFact, BM25's Recall@100 (0.919) is close to ColBERT's (0.925), so rerank mode loses little. On corpora with heavy vocabulary mismatch, end-to-end late-interaction retrieval (or a dense first stage) raises the ceiling. The difference here is also not significant.

## Lesson 8: ColPali: late interaction over page images

Retrieval over PDFs usually starts with an ingestion pipeline: a PDF parser or OCR to get text, a layout model to find titles, tables and figures, chunking, and sometimes a vision model to caption figures. The ColPali paper (Faysse et al., ICLR 2025) measured this on an NVIDIA L4: with OCR and captioning it took **7.22 s per page** to index (ColPali itself: about 0.39 s per page on the same GPU), and charts, tables and layout still lose much of their meaning once flattened to text.

ColPali skips the pipeline and embeds the **page image** directly.

**Architecture.** ColPali starts from PaliGemma-3B, Google's open vision-language model (it reads images and text together) with about 3 billion parameters; the name ColPali joins ColBERT-style late interaction to PaliGemma. Inside PaliGemma, a SigLIP vision encoder cuts the image into patches and embeds each one. SigLIP is a CLIP-style image encoder, trained to match images with their captions using a sigmoid loss, which is what its name abbreviates (sigmoid loss for language-image pre-training). The patch embeddings are fed into the Gemma-2B language model, the 2-billion-parameter member of Google's open Gemma family, alongside text tokens. ColPali keeps the language model's output vector at **every image patch** and projects each to 128 dimensions, as ColBERT does with tokens. A query is text, encoded by the same language model into one 128-d vector per token. The *Vision-language models for reading images* course explains this patch-to-token bridge in depth (not a prerequisite).

**Animation: How a page image becomes 1030 vectors in ColPali**
1. SigLIP cuts the 448 x 448 page into a 32 x 32 grid of 14-pixel patches and embeds each one: 1024 patch embeddings.
2. PaliGemma's linear projector maps each patch embedding into the language model's input space, so patches enter Gemma like extra tokens, next to the 6 text tokens of the prompt.
3. Gemma attends over patches and prompt together. ColPali keeps the output at every position and projects it to 128 dimensions: a 1030 x 128 matrix per page, stored offline.
4. At query time the text query runs through the same language model and head, giving one 128-d vector per token. MaxSim compares those with the stored patch vectors.

Because the language model maps patches into the same space as text, a query token like *revenue* can be compared directly with the patch showing a revenue chart. The score is plain MaxSim. The model card shows a page becoming **1030 vectors**; the paper explains them as 1024 patches (a 32 x 32 grid of 14-pixel patches over a 448 x 448 input) plus 6 tokens of the text prompt *Describe the image*.

**Animation: Toy page, 6 x 6 patches: similarity of each patch to a query token**
1. Query token *revenue* against all 36 patches (toy: 5-d vectors, 36 patches instead of 1024). Left block is a revenue chart, right block a table, row 1 the title.
2. Its MaxSim is the single best patch: 0.899 on the patch where the revenue curve is drawn. Blank patches score near 0.
3. Query token *2023*: now the table header cell holding the year lights up, 0.922. The chart patch that won for *revenue* is dim.
4. Page score = 0.899 + 0.922 = 1.821. A prose-only page in our toy scores 0.356 + 0.236 = 0.592, since no patch strongly matches either token.

This also makes ColPali interpretable: for each query token you can overlay its patch similarities on the page and see which region it matched, as the paper's Figure 3 does.

The paper also built a benchmark for this task, **ViDoRe** (Visual Document Retrieval benchmark), and scores it with **nDCG@5**, normalized discounted cumulative gain over the top 5. Each relevant page found earns a gain of 1 divided by log2 of its rank plus 1 (1 at rank 1, 0.63 at rank 2, 0.5 at rank 3), so a hit counts less the lower it sits. The gains are summed and divided by the best sum any ordering could reach, so 1, shown as 100, is a perfect top 5.

**Animation: ViDoRe average nDCG@5 (ColPali paper, Table 2)**
1. Text pipelines on ViDoRe (10 tasks, English and French): the Unstructured PDF parser with OCR and BM25, 65.5; with figure captions and the text embedder BGE-M3, 67.0.
2. Single-vector image models: SigLIP 51.4, fine-tuned 58.6. Feeding patches through the language model and averaging them into one vector (BiPali): 58.8.
3. Same model as BiPali, but keeping one vector per patch and scoring with MaxSim: 81.3. Late interaction is the step that beats the text pipelines.

> **key:** ColBERT and ColPali are the same idea at different granularities: keep one vector per token or patch, precompute the document side, and let each query token pick its best match.

**Quiz:** BiPali and ColPali use the same PaliGemma backbone and training data, yet score 58.8 and 81.3 on ViDoRe. What is the difference between them?
A. ColPali runs OCR on the page first
B. BiPali averages the patch vectors into one vector per page; ColPali keeps one vector per patch and scores with MaxSim
C. ColPali uses a larger language model
D. BiPali only sees the page title

*Answer:* B. BiPali averages the patch vectors into one vector per page; ColPali keeps one vector per patch and scores with MaxSim. The paper builds the model step by step. BiPali mean-pools the language model's patch outputs into a single dense vector. ColPali keeps every patch vector and uses late interaction, which is the 22.5-point jump.

**Quiz:** Which corpus is the strongest fit for ColPali over an OCR plus text-embedding pipeline?
A. 50,000 pages of financial reports full of charts and tables, where indexing speed matters
B. 100 million short plain-text chat messages
C. A code search index over source files
D. A product catalog searched only by exact SKU

*Answer:* A. 50,000 pages of financial reports full of charts and tables, where indexing speed matters. ColPali's gains are largest on visually rich pages (infographics, figures, tables) and it skips slow OCR and captioning. Plain text at huge scale gains little from page images and pays heavily in storage; exact-match lookups need no neural retriever.

## Lesson 9: Training ColPali, its successors, and serving page images in practice

How is a page retriever trained? With the same ingredient as ColBERT: pairs of a query and the item that answers it. ColPali's training set has **118,695 query-page pairs**, all English. 63% come from the training splits of academic datasets (DocVQA scanned documents, InfoVQA infographics, TAT-DQA financial reports, arXivQA figures). The other 37% are pages of PDFs crawled from the web, for which a vision-language model (VLM; here Claude 3 Sonnet) generated pseudo-questions. The authors made sure no PDF appears in both training data and ViDoRe.

Each batch holds $b$ pairs, so every query has one positive page and $b - 1$ other pages that answer other queries, the **in-batch negatives**.

$$
s_k^{+} = \mathrm{LI}(q_k, d_k), \quad s_k^{-} = \max_{l \ne k} \mathrm{LI}(q_k, d_l), \quad \mathcal{L} = \frac{1}{b} \sum_{k=1}^{b} \log\big(1 + e^{\,s_k^{-} - s_k^{+}}\big)
$$
*Equation 2 of the ColPali paper. LI is the late-interaction (MaxSim) score. Each query is compared with its own page and with the highest-scoring other page in the batch; the loss is ColBERT's pairwise softmax cross-entropy from lesson 3, written with softplus for numerical stability.*

So the negative is not sampled from BM25 as in ColBERT v1: it is the *hardest* in-batch page, chosen fresh in each batch. The paper's ablation found that a loss over all in-batch negatives instead scored 1.6 nDCG@5 lower on ViDoRe.

The rest of the recipe: one epoch, batch size 32 on 8 GPUs, learning rate 5e-5, **LoRA** adapters (small trainable low-rank matrices added to frozen weights, rank 32) on the language model's transformer layers, and training for the new, randomly initialized 128-dim projection too. The vision encoder stays frozen; unfreezing it cost 0.7 nDCG@5. Like ColBERT's `[MASK]` padding, 5 `<unused0>` tokens are appended to each query as query augmentation; removing them made no significant difference on the English tasks, and the French tasks actually improved without them.

**Successors.** PaliGemma reads every page at a fixed 448 x 448, so a tall receipt and a wide slide are both squeezed into 1024 patches. **ColQwen2** swaps the backbone for Qwen2-VL-2B, which takes images at their own aspect ratio and resolution (*dynamic resolution*, covered in the *Vision-language models for reading images* course). The model card caps a page at 768 image patches, so the number of vectors now **varies per page**: the card's example page gives 755.

The paper's ablation trained this backbone with the same data and recipe and gained 5.3 nDCG@5 over ColPali, with fewer patches. Later checkpoints in the vidore family were also trained longer with a larger effective batch (256). The repository's table of ViDoRe scores (nDCG@5, the benchmark of lesson 8):

**Animation: ViDoRe nDCG@5 of vidore checkpoints (colpali repository table)**
1. The paper's ColPali scores 81.3. colpali-v1.3, same PaliGemma backbone trained with a larger effective batch of 256 for 3 epochs: 84.8.
2. Backbone swaps: colqwen2-v1.0 on Qwen2-VL-2B with dynamic resolution, 89.3; colqwen2.5-v0.2 on Qwen2.5-VL-3B, 89.4.
3. Going small: colSmol-256M, built on a 256M-parameter SmolVLM, scores 80.1, close to the original 3B ColPali. The table keeps growing, and with top scores near 90 this benchmark is close to saturated (a harder ViDoRe V2 now exists); check it rather than this snapshot.

**Predict:** Estimate ColPali's raw storage per page: 1030 vectors of 128 dimensions in float16. How does it compare with the paper's 8.60 KB per page for the dense vectors of BGE-M3, an open text embedding model from BAAI (the Beijing Academy of Artificial Intelligence)?

*Answer:* 1030 x 128 x 2 = **263,680 bytes = 257.5 KiB** per page, the figure the paper reports. That is about 30x the BGE-M3 size.

For 1M pages: 263.68 GB raw. This is the same storage problem as lesson 4, at roughly 10x more vectors per item.

The mitigations are the ones you already know:

- **Binarization**: Vespa, an open-source search engine, has a ColBERT embedder that can store each token vector as 1 bit per value, `tensor<int8>(token{}, x[16])` for 128 dims, which it describes as 32x smaller than float: the 128 bits are packed 8 per byte into 16 int8 numbers, 16 bytes instead of 128 x 4 = 512. A ColPali page would drop to 1030 x 16 = 16,480 bytes.
- **Token pooling**: clustering groups a page's similar patch vectors and replaces each group by its average, so a pool factor of 3 leaves a third as many vectors. The ColPali paper reports that a pool factor of 3 removes 66.7% of vectors while keeping 97.8% of performance, though text-dense pages degrade more.
- **Two-stage search**: Vespa's docs position ColBERT tensors for *ranking*, with candidates retrieved by a document-level vector or lexical match first.

Worked example: **100,000 pages** with ColPali at 1030 vectors of 128 dimensions.

- float16: 1030 x 128 x 2 = 263,680 bytes per page, **26.4 GB** in all.
- Hierarchical token pooling with factor 3, which allows at most 1030 // 3 = 343 vectors per page in colpali-engine's pooler: 343 x 256 = 87,808 bytes, **8.8 GB**.
- Binarization, 1 bit per value as in Vespa: 1030 x 16 = 16,480 bytes, **1.65 GB**.
- Both: 343 x 16 = 5,488 bytes, **0.55 GB**, 48x smaller than float16.

Each step has a quality price, measured separately: pooling factor 3 kept 97.8% of ViDoRe performance in the ColPali paper, and the Vespa measurements below show what binarization costs.

**Animation: Vector storage for 100,000 ColPali pages (GB)**
1. Raw float16: 26.4 GB here; at a million pages it would be 264 GB, beyond one machine's RAM for many deployments.
2. Pooling cuts the number of vectors (343 per page): 8.8 GB. Binarization cuts the bytes per vector (16): 1.65 GB.
3. Combined: 0.55 GB. The two knobs multiply because one counts vectors and the other bytes per vector.

How much does binarization cost? Vespa measured ColPali on the DocVQA test set (nDCG@5): float query and float page vectors **52.4**; both sides binarized and scored by Hamming distance, the number of differing bits, inverted to a similarity as $1/(1 + \text{hamming})$, **49.5**; binary retrieval followed by a re-ranking phase that uses the float query against the unpacked page bits, **51.7**. In their single-core test the Hamming MaxSim ran about 3.5x faster than the float version (1,000 pages, 20 query vectors, 1030 vectors per page).

The pattern is the same as everywhere in this course: a cheap approximate score to filter, a more precise one to decide.

Brute force works for small corpora: the paper reports about 30 ms to encode a query and roughly 1 ms per 1000 pages for MaxSim. Beyond that you need candidate generation, and indexing every patch vector is expensive: Qdrant's tutorial estimates at least 700 x 700 x 100 = 49 million vector comparisons to insert one ColQwen2 page (about 700 vectors, HNSW ef_construct 100) into an HNSW graph over patch vectors.

Their remedy: index a **reduced** representation and rerank with the full one. Mean-pooling ColPali's 32 x 32 patch grid by rows gives 32 vectors per page; in their test that made indexing an order of magnitude faster with comparable retrieval quality. Vespa's version keeps binarized patch vectors in a multi-vector HNSW index with Hamming distance, runs one nearest-neighbor search per query token, and computes MaxSim inside its ranking phase so page vectors never cross the network.

**Animation: A common serving pipeline for page retrieval**
1. Encode the query once with the same model that embedded the pages.
2. First stage on a cheap representation: in Qdrant's tutorial, each page's 32 x 32 patch grid mean-pooled by rows and by columns (32 vectors each) in an HNSW index, prefetching 100 pages. OCR text with BM25 is another option.
3. Second stage: MaxSim with the full multivectors, stored without an HNSW index (m = 0 in Qdrant) because they are only ever read for candidates.

```
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")
mv = models.MultiVectorConfig(comparator=models.MultiVectorComparator.MAX_SIM)
client.create_collection(
    collection_name="pages",
    vectors_config={                     # three named multivector fields per page
        "original": models.VectorParams(
            size=128, distance=models.Distance.COSINE, multivector_config=mv,
            hnsw_config=models.HnswConfigDiff(m=0)),   # rerank only: no HNSW graph
        "mean_pooling_rows": models.VectorParams(
            size=128, distance=models.Distance.COSINE, multivector_config=mv),
        "mean_pooling_columns": models.VectorParams(
            size=128, distance=models.Distance.COSINE, multivector_config=mv),
    },
)
# each point stores a list of 128-d vectors per name (patches, row means, column means)
```
*Qdrant, an open-source vector database: a collection with three named multivector fields scored with MaxSim, laid out as in Qdrant's PDF-retrieval-at-scale tutorial.*

```
response = client.query_points(
    collection_name="pages",
    query=query_embedding,            # list of 128-d query token vectors
    prefetch=[
        models.Prefetch(query=query_embedding, limit=100, using="mean_pooling_columns"),
        models.Prefetch(query=query_embedding, limit=100, using="mean_pooling_rows"),
    ],
    limit=10,
    using="original",                 # full multivector, HNSW disabled with m=0
)
```
*Two-stage query from Qdrant's PDF-retrieval-at-scale tutorial: prefetch candidates with the pooled multivectors, then score them with the original ones. Each name is one of the MAX_SIM multivector fields created above.*

**When an OCR pipeline still wins.** ColPali returns page images, not text. If the application must quote exact text (a clause, an account number) or feed text to an LLM that cannot read images, you need OCR or the PDF's text layer anyway; the *OCR and document understanding* course covers those pipelines (not a prerequisite). Exact-match lookups suit BM25 over that text. Text-dense pages are also where visual retrievers compress worst: in the ColPali paper the most text-dense dataset, Shift, was the clear outlier under token pooling.

Many systems therefore keep both: OCR text for lexical search and answer generation, page embeddings for visually rich pages and fuzzy questions, fused or cascaded.

> **warn:** Late interaction is not free accuracy. You pay in index size, in memory bandwidth at query time, and in engine support. For large text corpora a common design is a cheap first stage (BM25 or a single-vector index) with ColBERT or ColPali scoring a few hundred candidates.

**Quiz:** You index 1 million PDF pages with ColPali at float16 and 1030 vectors per page. Roughly how much raw vector storage do you need?
A. About 264 MB
B. About 2.6 GB
C. About 264 GB
D. About 2.6 TB

*Answer:* C. About 264 GB. 263,680 bytes per page x 1,000,000 pages = 263.68 GB. This is why binarization (about 16.5 GB here) or pooling matters at scale.

**Quiz:** You index 2 million scanned contracts. Users ask questions like *which contracts let the supplier terminate on 30 days notice?*, and the answer must quote the exact clause. What design fits?
A. ColPali alone: it beats OCR pipelines on ViDoRe, so no text is needed
B. A single mean-pooled vector per page, to save storage
C. Float16 ColPali vectors in an HNSW index over every patch vector
D. OCR text with BM25 or a text embedder as one retriever, plus page embeddings (pooled or binarized) reranked with MaxSim, and the OCR text of the chosen pages passed to the answer step

*Answer:* D. OCR text with BM25 or a text embedder as one retriever, plus page embeddings (pooled or binarized) reranked with MaxSim, and the OCR text of the chosen pages passed to the answer step. The quote requires extractable text, so OCR is needed regardless, and it also gives a strong lexical retriever for exact clause wording. Page embeddings add recall for paraphrased questions; at 2 million pages they need pooling or binarization and a cheap first stage. Indexing every float16 patch vector in HNSW is the costly path Qdrant warns against, and one vector per page loses ColPali's advantage (BiPali).

## Sources

- [Khattab and Zaharia, ColBERT (SIGIR 2020)](https://arxiv.org/abs/2004.12832)
- [Santhanam et al., ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction](https://arxiv.org/abs/2112.01488)
- [Santhanam et al., PLAID: An Efficient Engine for Late Interaction Retrieval](https://arxiv.org/abs/2205.09707)
- [Faysse et al., ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449)
- [stanford-futuredata/ColBERT repository](https://github.com/stanford-futuredata/ColBERT)
- [ColBERT residual codec source (residual.py)](https://github.com/stanford-futuredata/ColBERT/blob/main/colbert/indexing/codecs/residual.py)
- [ColBERT indexer source (bucket quantiles, centroid count)](https://github.com/stanford-futuredata/ColBERT/blob/main/colbert/indexing/collection_indexer.py)
- [ColBERT searcher source (PLAID defaults)](https://github.com/stanford-futuredata/ColBERT/blob/main/colbert/searcher.py)
- [vidore/colpali model card](https://huggingface.co/vidore/colpali)
- [RAGatouille](https://github.com/AnswerDotAI/RAGatouille)
- [Qdrant docs: multivectors](https://qdrant.tech/documentation/concepts/vectors/)
- [Vespa docs: ColBERT embedder](https://docs.vespa.ai/en/rag/embedding.html)
- [Thakur et al., BEIR: A Heterogenous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)
- [Dhulipala et al., MUVERA: Multi-Vector Retrieval via Fixed Dimensional Encodings](https://arxiv.org/abs/2405.19504)
- [MUVERA fixed dimensional encoding source (google/graph-mining)](https://github.com/google/graph-mining/blob/main/sketching/point_cloud/fixed_dimensional_encoding.cc)
- [Lee et al., XTR: Rethinking the Role of Token Retrieval in Multi-Vector Retrieval](https://arxiv.org/abs/2304.01982)
- [Clavié et al., Reducing the Footprint of Multi-Vector Retrieval with Minimal Performance Impact via Token Pooling](https://arxiv.org/abs/2409.14683)
- [PyLate documentation](https://lightonai.github.io/pylate/)
- [PyLate repository](https://github.com/lightonai/pylate)
- [illuin-tech/colpali repository (model table, token pooling)](https://github.com/illuin-tech/colpali)
- [vidore/colqwen2-v1.0 model card](https://huggingface.co/vidore/colqwen2-v1.0)
- [Vespa blog: Scaling ColPali to billions of PDFs](https://blog.vespa.ai/scaling-colpali-to-billions/)
- [Qdrant tutorial: PDF retrieval at scale](https://qdrant.tech/documentation/tutorials-search-engineering/pdf-retrieval-at-scale/)
- [BEIR SciFact dataset](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/scifact.zip)
