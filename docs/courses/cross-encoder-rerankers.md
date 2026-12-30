# Cross-encoder rerankers: scoring query and document together

How a transformer reranker reads a query and passage together, handles long documents, turns logits into scores, is trained and fine-tuned with hard negatives, what it costs, and how to use its scores safely.

Search and retrieval · Core · 9 lessons · about 160 minutes · https://devdump.katkode.com/courses/cross-encoder-rerankers

Why it matters: Cross-encoders are transformer rerankers in the second stage.

Prerequisites: [Multi-stage retrieval: designing the retrieve-then-rerank cascade](https://devdump.katkode.com/courses/multi-stage-retrieval.md), [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md)

## What you will learn

- Explain why joint attention makes cross-encoders more accurate and why their scores cannot be precomputed
- Compute the document token budget for a query-passage pair under max_length 512 truncation
- Rank long documents with FirstP, MaxP or SumP passage scores and estimate the extra forward passes
- Convert reranker logits to sigmoid scores and explain why the ranking does not change
- Compare pointwise, pairwise and listwise losses and explain why hard negatives matter
- Fine-tune a reranker with mined hard negatives and test its gain with paired tests on held-out queries
- Estimate rerank latency for k candidates from throughput and explain Margin-MSE distillation
- Choose a reranker for a domain or language and cut its lists per query instead of with one global threshold

## Lesson 1: Why a reranker reads the query and the document together

The multi-stage retrieval course left you with a pipeline: a cheap first stage (BM25, dense, or hybrid) returns a few hundred candidates, and a slower second stage reorders them. This course is about the model that usually sits in that second stage: the **cross-encoder reranker**.

A **cross-encoder** is a transformer that takes the query and one candidate document as a single input sequence and outputs one number, a relevance score. It produces no embedding. To rank 100 candidates it runs 100 forward passes, one per (query, document) pair.

Compare that with the **bi-encoder** you met in dense retrieval. A bi-encoder encodes the query and each document *separately* into vectors and scores them with a dot product or cosine. Because a document vector never depends on the query, you can compute every document vector once, offline, and put them in an index.

That independence is also the bi-encoder's weakness: the whole document must be squeezed into one fixed vector before the model knows what will be asked about it.

**Animation: Bi-encoder versus cross-encoder**
1. Bi-encoder: query and document go through the encoder separately. The two only meet at the very end, in a single dot product.
2. The document path does not depend on the query, so it runs offline once per document and the vectors are stored in an index. At query time only the query is encoded.
3. Cross-encoder: the query and the document are packed into one sequence. Every layer lets query tokens and document tokens attend to each other.
4. The output is one score, not a vector. Nothing about the document can be reused for the next query, so the whole transformer runs once per pair.

Why is reading both together usually more accurate? In a cross-encoder, the representation of each document token is computed *while looking at the query*. The model can check whether the passage actually answers the question, whether a matching word is used in the same sense, and whether a negation flips the meaning. A bi-encoder can only compare two summaries.

The documentation of Sentence Transformers, the Python library most people use to run these models, states the trade-off directly: cross-encoders achieve better performance than bi-encoders but do not produce an embedding, so they cannot be indexed and are applied to a short candidate list instead.

The idea entered mainstream retrieval with **monoBERT** (Nogueira and Cho, 2019). **BERT** (Bidirectional Encoder Representations from Transformers, Google, 2018) is a transformer encoder pretrained on a large amount of unlabeled text by hiding some words and predicting them from the words on both sides, which is what bidirectional means. BERT-base has 12 layers and 768-number token vectors (110 million parameters); BERT-large has 24 layers and 1,024 (340 million).

**Fine-tuning** means continuing to train a pretrained model, plus a small new output layer, on a labeled task. Nogueira and Cho fine-tuned BERT-large as a binary relevance classifier and reranked the top 1,000 BM25 results on the MS MARCO passage task.

**MS MARCO passage ranking** is a dataset of about 8.8 million passages and real Bing queries, with on average one passage labeled relevant per query. The name is short for Microsoft MAchine Reading COmprehension, the purpose it was first built for. Its labeled queries are split into a train set, a **dev** (development) set whose labels are public and which most papers report on, and an **eval** set whose labels are hidden and scored only by the official leaderboard.

**MRR@10** is the mean, over queries, of the reciprocal rank (1 divided by the rank) of the first relevant result; the @10 means only the top 10 results count, and a query with none there scores 0. A query whose first relevant passage sits at rank 1 scores 1, at rank 3 it scores 1/3. Papers write it either as a fraction from 0 to 1 or multiplied by 100.

On the MS MARCO eval set, MRR@10 went from 16.5 for untuned BM25 to 35.8 with BERT-large reranking, the top of the leaderboard at the time.

> **key:** A bi-encoder pays the document cost once, offline. A cross-encoder pays the full transformer cost for every (query, document) pair at query time. That single fact explains both why it is usually more accurate and why it can only rerank a shortlist.

> **warn:** A cross-encoder is not a better embedding model. It has no vector output you could store in a vector database. If someone asks you to index a corpus with a reranker, the answer is that you cannot: the score exists only for a specific query.

**Quiz:** A team wants to replace their bi-encoder with a cross-encoder for first-stage retrieval over 20 million passages. What is the core problem?
A. Cross-encoders cannot handle passages longer than a sentence
B. Every query would need 20 million transformer forward passes, because no document computation can be done ahead of time
C. Cross-encoders need the documents to be pre-embedded with the same model first
D. Cross-encoders only work with BM25 candidates

*Answer:* B. Every query would need 20 million transformer forward passes, because no document computation can be done ahead of time. The cross-encoder's document token states depend on the query, so nothing can be precomputed. Scoring a full corpus means one forward pass per document per query, which is why it is used only on a shortlist from a first stage.

**Quiz:** Which statement about what a cross-encoder outputs is correct?
A. A query embedding and a document embedding that are compared with cosine
B. A ranked list of document ids from its own index
C. One relevance score per (query, document) pair
D. A probability distribution over the whole vocabulary for each document token

*Answer:* C. One relevance score per (query, document) pair. A reranker such as monoBERT or bge-reranker (an open reranker family from BAAI, the Beijing Academy of Artificial Intelligence) returns a single number per pair. Ranking comes from sorting candidates by that number; there is no embedding and no index inside the model.

## Lesson 2: Packing the pair: special tokens, segments and the 512-token limit

Before the transformer runs, the tokenizer turns the (query, document) pair into one sequence. For a BERT-style model the layout is `[CLS] query [SEP] document [SEP]`. The **[CLS]** token is a special first token whose final hidden state (the vector the last layer outputs at that position) will be used to produce the score. Each **[SEP]** (separator) token marks the end of a segment.

BERT also adds **segment ids** (in Hugging Face, `token_type_ids`): 0 for `[CLS]`, the query and the first `[SEP]`, and 1 for the document and the final `[SEP]`. These, added to the token and position embeddings, tell the model which side each token came from.

Our running example: the query `cheap flights to paris from new york in june` tokenizes to 9 **wordpieces** with the bert-base-uncased tokenizer, and a candidate article is 700 tokens long. WordPiece is BERT's subword vocabulary of about 30,000 pieces: a common word is one piece, and a rare word is split into several pieces, the later ones marked with a leading double hash sign. Uncased means the text is lowercased first.

The model was trained with **max_length** 512. BERT learns one position embedding vector per slot and adds it to each token's embedding so the model knows word order, and it learned only 512 of them: position embeddings exist only for 512 positions, so the packed sequence cannot be longer.

With three special tokens, the room left for the document is $512 - 9 - 3 = 500$ tokens. The last 200 document tokens are simply cut off.

**Animation: How a 700-token document is packed into 512 positions**
1. The raw pair would be 1 + 9 + 1 + 700 + 1 = 712 tokens. Cells are grouped: doc1 is document tokens 1 to 100, doc2 is 101 to 200, and so on.
2. Segment ids: 0 for the [CLS], query and first [SEP]; 1 for the document and the final [SEP]. Only BERT-style models use them; XLM-RoBERTa models, met below, do not.
3. max_length 512 leaves 500 document tokens. Truncation removes doc6 and doc7 (tokens 501 to 700); the final [SEP] is still added after the cut.
4. Anything relevant in the last 200 tokens is invisible to the reranker. It scores the first 500 document tokens only.

```
from transformers import AutoTokenizer

tok = AutoTokenizer.from_pretrained("bert-base-uncased")
enc = tok("cheap flights to paris from new york in june",  # sentence A
          long_article_text,       # sentence B: the document
          truncation="only_second",  # cut the document, never the query
          max_length=512)
print(len(enc["input_ids"]))       # 512
print(set(enc["token_type_ids"]))  # {0, 1}
```
*Passing the query and document as two arguments makes the tokenizer insert [CLS] and [SEP] and the segment ids for you. long_article_text is a placeholder for the 700-token text.*

Which side gets cut? The Hugging Face tokenizer's `truncation=True` means the **longest_first** strategy: it removes tokens one at a time from whichever sequence of the pair is currently longer. With a short query and a long passage that is the passage, so the result matches `only_second` here. `only_second` makes the intent explicit.

monoBERT went further and capped the query itself at 64 tokens, then truncated the passage so the full concatenation fit in 512. **XLM-RoBERTa** (Facebook's AI research lab, 2019) is RoBERTa, a BERT retrained longer on more data and without BERT's sentence-pair pretraining task, trained on text in 100 languages; XLM stands for cross-lingual language model. Several **BGE** rerankers (BGE is short for BAAI general embedding) are built on it. XLM-RoBERTa models pack a pair as `<s> A </s></s> B </s>`: four special tokens and no segment ids, so a 9-token query leaves 499 document tokens.

**Predict:** A support article has the answer in its last paragraph, around token 650. The same query is used with a reranker at max_length 512. What happens to that article's score?

*Answer:* The reranker never sees the answer. It scores only the first 500 document tokens, so the best document for this query can be ranked low.

The usual fix is to cut long documents into overlapping passages, score each passage and combine the scores. The next lesson, Long documents: FirstP, MaxP, SumP and learned passage aggregation, works through it with numbers.

> **warn:** A larger max_length is not free and not always possible. Position embeddings fix the hard limit at training time: 512 for BERT, 8,192 for bge-reranker-v2-m3, which inherits BGE-M3's long positions. Compute per pair grows with sequence length either way. For long documents, split into passages and aggregate their scores instead of hoping truncation keeps the right part; the next lesson shows how.

> **tip:** Check what fraction of your candidates actually exceed max_length. monoT5's authors note that with 512 input tokens none of the MS MARCO passages needed truncation, while Robust04's full news articles (about 460 words on average) had to be split into passages first.

**Quiz:** A query is 20 tokens and a passage is 600 tokens. Using a BERT tokenizer with max_length 512 and truncation=True, how many passage tokens remain?
A. 492
B. 489
C. 512
D. 580

*Answer:* B. 489. Three special tokens ([CLS] and two [SEP]) plus 20 query tokens use 23 positions, leaving 512 - 23 = 489 for the passage. longest_first trims the longer side, which is the passage.

**Quiz:** You switch from a BERT-based reranker to an XLM-RoBERTa-based one and keep the same max_length. Which detail changes in packing?
A. The query is now placed after the document
B. There are no special tokens at all
C. The model accepts 1,024 positions automatically
D. The pair uses four special tokens and no segment ids, so one fewer document token fits

*Answer:* D. The pair uses four special tokens and no segment ids, so one fewer document token fits. XLM-RoBERTa packs a pair as <s> A </s></s> B </s> and does not use token type ids. Order and the max_length you pass stay the same; the budget for the document shrinks by one token.

## Lesson 3: Long documents: FirstP, MaxP, SumP and learned passage aggregation

The packing lesson ended with a 700-token article that loses its last 200 tokens to the 512-token limit. The standard fix is to stop feeding the reranker whole documents. Cut each document into **passages**, short overlapping windows of text; score every (query, passage) pair with the same cross-encoder; then turn the passage scores into one document score.

A tiny example: a 1,000-token document with a **window** of 400 tokens and a **stride** of 200 (each window starts 200 tokens after the previous one) gives windows 0 to 400, 200 to 600, 400 to 800 and 600 to 1,000. Neighbouring windows overlap by half, so a short answer cut by one window boundary still sits whole inside a neighbouring window.

$$
n = 1 + \left\lceil \frac{L - W}{S} \right\rceil \quad (L > W), \qquad n = 1 \quad (L \le W)
$$
*Passages per document of length L for window W and stride S. The last window ends at the document's end and is shorter when L - W is not a multiple of S. For L = 1,000, W = 400, S = 200: n = 1 + 3 = 4.*

Our running example uses three candidate documents for one query: A has 300 tokens, B 900 and C 1,400, so with W = 400 and S = 200 they make 1, 4 and 6 passages. Only C contains the answer, at tokens 820 to 900. The passage scores below are illustrative relevance probabilities (the sigmoid of each passage's logit) chosen to show the mechanism; every aggregate was computed from them by a script.

**Animation: Sliding a 400-token window over document C**
1. Document C has 1,400 tokens, drawn as 14 blocks of 100; each cell shows where its block starts. The answer sentence sits at tokens 820 to 900, inside block 800.
2. Passage 1 covers tokens 0 to 400 and scores 0.119: nothing about the query here. FirstP would stop now and give C its lowest possible rank.
3. Passage 2, tokens 200 to 600, overlaps passage 1 by 200 tokens and scores 0.182.
4. Passage 3, tokens 400 to 800, is on the topic but stops just before the answer: 0.622.
5. Passage 4, tokens 600 to 1,000, contains the whole answer sentence and scores 0.998.
6. Passage 5, tokens 800 to 1,200, also contains it, thanks to the overlap: 0.993.
7. Passage 6, tokens 1,000 to 1,400, ends the document at 0.269. Six forward passes for one candidate instead of one.

Dai and Callan (2019) applied BERT to full documents this way. They cut documents into passages with a 150-word window and a stride of 75 words, scored each passage with a fine-tuned BERT-base, and tried three ways to get a document score: **FirstP** uses the first passage only, **MaxP** the best passage, and **SumP** the sum of all passage scores. With no passage-level labels, they trained by marking every passage of a relevant document as relevant. When a document had a title, they put it at the start of every passage so each window kept that context.

$$
\text{FirstP}(d) = s_1, \qquad \text{MaxP}(d) = \max_{i} s_i, \qquad \text{SumP}(d) = \sum_{i=1}^{n} s_i
$$
*s_i is the score of passage i of document d, in document order. The figure adds a fourth option, the mean of the s_i, for comparison.*

**Animation: One query, three documents, four ways to aggregate**
1. FirstP: A 0.953, B 0.731, C 0.119. C, the only document with the answer, drops to last because its answer is in passage 4.
2. MaxP: C 0.998 from passage 4, then A 0.953, then B 0.769. One strong passage decides, whatever the document length.
3. SumP: C 3.18, B 2.90, A 0.95. B's four lukewarm passages (0.73, 0.69, 0.77, 0.71) never answer, yet their sum beats A's single strong one: SumP rewards length.
4. Mean: A 0.953, B 0.725, C 0.531. Averaging dilutes C's answer with five weaker passages and puts it last again.

TREC is the Text REtrieval Conference, run by the US National Institute of Standards and Technology (NIST), and Robust04 is the collection from its 2004 Robust track: about 528,000 news and government articles with 250 test topics (249 are used in evaluation), full articles rather than passages. Reranking the top 100 documents on Robust04, Dai and Callan measured nDCG@20 (normalized discounted cumulative gain over the top 20, the graded ranking metric) of 0.491 for FirstP, 0.529 for MaxP and 0.524 for SumP with description queries, and 0.444, 0.469 and 0.467 with title queries. On ClueWeb09-B web pages FirstP did best with description queries (0.272 against 0.262 for MaxP), so no aggregate wins everywhere; measure on your own documents.

The same paper found that BERT gained most on **description queries**, full natural-language sentences, rather than **title queries** of a few keywords. On Robust04, BERT-MaxP with description queries scored 23 percent above the best title-query baseline, while most other rankers did the same or worse with the longer queries. Keep this in mind when your users type keywords: the reranker's advantage can shrink.

Yang, Zhang and Lin (2019), in work later developed into the Birch toolkit, went smaller: they scored every **sentence** of a Robust04 document (43 sentences of 27 tokens on average) and combined the best few sentence scores with the document's original first-stage retrieval score. Lacking sentence-level relevance labels, they fine-tuned BERT on other short-text data, tweets from the TREC Microblog track or question-answering pairs, and tuned only the combination weights on Robust04. Microblog training worked better, and a fourth sentence got weight zero, so the top three were enough.

$$
s(d) = a \cdot S_{\text{doc}} + (1 - a) \sum_{i=1}^{n} w_i \, S_i
$$
*S_doc is the first-stage document score and S_i the i-th best sentence score; w_1 is fixed at 1, and a and the other w_i were tuned by grid search in steps of 0.1 on training folds. The final lesson tries this interpolation idea on real scores.*

Score aggregation keeps one number per passage. **PARADE** (Li et al., 2020) aggregates *representations* instead: each passage's final [CLS] vector goes into an aggregator, either an element-wise max, an attention-weighted sum with a learned weight per passage, a small CNN, or a small transformer over the passage vectors, and the whole stack is trained end to end on document labels. Documents were cut into 225-token windows with stride 200, at most 16 passages (3,250 tokens by the paper's count); a longer document keeps its first and last passage and samples the rest uniformly. On Robust04 description queries, PARADE-Transformer reached nDCG@20 0.613 against 0.554 for score-level MaxP with the same ELECTRA encoder (a BERT-style model pretrained with a different objective).

**Animation: Aggregating scores versus aggregating representations**
1. Each passage is paired with the query and run through the same cross-encoder: one forward pass per passage.
2. Score aggregation (FirstP, MaxP, SumP, Birch): keep one number per passage and combine the numbers with a fixed rule.
3. Representation aggregation (PARADE): keep each passage's [CLS] vector and let a trained aggregator read them all, learned together with the encoder.

Every scheme multiplies the work. With our 400-token window and stride 200, a 1,400-token document is 6 passages, so reranking 100 such candidates is 600 forward passes instead of 100, each about 415 tokens long with a 12-token query and three special tokens. The serving lesson's latency model (time grows with the number of pairs) applies to passages, not documents. To bound the cost, cap the passages per document (PARADE kept at most 16) or rerank fewer candidates.

> **warn:** Passage training labels are guesses. Dai and Callan marked every passage of a relevant document as relevant, so the model also learned from passages that say nothing about the query.

> **key:** Long documents are scored as passages and then aggregated. MaxP is a robust default when one passage can answer the query; SumP and the mean let document length leak into the score; FirstP is cheapest and only safe when answers sit near the start. Cost is passages per document times candidates.

**Quiz:** Your support articles run from 200 to 5,000 tokens, and usually a single paragraph answers a question. Which passage aggregate should you start with?
A. SumP, because more passages mean more evidence
B. FirstP, because it is the cheapest to compute
C. MaxP, because one strong passage decides and article length does not inflate the score
D. The mean, because it normalizes away the length

*Answer:* C. MaxP, because one strong passage decides and article length does not inflate the score. One answering paragraph means the best passage carries the signal, which is what MaxP keeps. SumP ranks long articles up even when they never answer, the mean dilutes a single good paragraph in a long article, and FirstP misses answers after the first window.

**Quiz:** You rerank 50 candidates that average 2,000 tokens, with a 400-token window and stride 200. About how many cross-encoder forward passes does one query cost?
A. About 450
B. 50
C. About 250
D. About 800

*Answer:* A. About 450. n = 1 + ceil((2,000 - 400) / 200) = 1 + 8 = 9 passages per document, and 50 times 9 is 450, nine times the 50 passes of plain truncation.

## Lesson 4: Inside the forward pass: query and document attend to each other

Recall from the attention course: each token builds a query vector and a key vector, scores every other token by a scaled dot product, and softmaxes the scores into weights that sum to 1. In a cross-encoder the sequence contains both texts, so this happens over **all** query and document tokens together, in every layer.

To see what that buys, here is a toy single attention head over our packed pair `[CLS] cheap flights [SEP] low cost airfare paris [SEP]`.

Simplified model: each token gets a hand-made 4-dimensional vector (dimensions roughly meaning price, travel, place, special token) and we use it as both query and key, so the weight from token $i$ to token $j$ is $\mathrm{softmax}_j(e_i \cdot e_j / \sqrt{4})$. Dividing by the square root of the vector size (here 4) is the same scaling as in the attention course, which keeps dot products from growing with dimension. Real models learn separate query and key projections and have many heads and layers. The numbers below were computed with a script.

**Animation: Toy attention weights over the packed pair**
1. Full attention matrix. Row i shows how token i spreads its attention; each row sums to 1. Query tokens are the cheap and flights rows; document tokens are the low, cost, airfare and paris rows.
2. Query rows looking at document columns. cheap puts 0.21 on low and 0.17 on cost; flights puts 0.29 on airfare. About half of each query token's attention lands on the document.
3. It also runs the other way: the document token low puts 0.27 on cheap, more than on itself (0.20). Its next-layer state now carries information about this specific query.
4. Bi-encoder pattern: block the cross-segment cells and renormalize. Now low spreads 0.35, 0.30, 0.16 over document tokens only, and cheap mostly attends to itself (0.71).

The last scene is the key point. In the bi-encoder, the row for `low` is the same whatever the query is, so its output can be cached. In the cross-encoder, `low` attends to `cheap` with weight 0.27, so its hidden state after this layer depends on the query. Every later layer builds on those query-dependent states.

That is why cross-encoder scores **cannot be precomputed**: there is no query-independent intermediate result to store, except the token embeddings at the very input; PreTTR (MacAvaney et al., 2020) gets around this by joining query and document only in later layers, so the early document layers can be stored.

> **key:** Joint attention makes each document token's representation a function of the query. That is the source of the accuracy gain and the reason that, in a standard cross-encoder, nothing beyond tokenization can be reused across queries.

Now the cost. For a packed length $n = q + d$, each attention head in each layer forms an $n \times n$ score matrix, so the attention part grows as $O((q+d)^2)$. The rest of the layer (the query, key, value and output projections plus the feed-forward block) grows linearly in $n$.

Kaplan et al. (2020), OpenAI's scaling-laws paper, give a standard count for forward-pass compute per token in **FLOPs**, where one multiply or one add is one FLOP. A GFLOP is a billion of them, a TFLOP a trillion and an MFLOP (megaflop) a million. $N$ is the number of non-embedding parameters (every weight except the token and position embedding tables), and $n_{layer}$, $d_{model}$ are depth (number of layers) and width (numbers per token vector):

$$
C_{\text{forward}} \approx 2N + 2\, n_{layer}\, n\, d_{model} \quad\text{FLOPs per token}, \qquad N = 12\, n_{layer}\, d_{model}^2
$$
*Per token: 2N FLOPs for the linear layers plus 2 times n_layer times n times d_model for the attention term (the QK scores), with N = 12 n_layer d_model squared. Times n tokens for one pair gives the n squared part. Bidirectional QK plus value mixing is about twice that term.*

Where the terms come from. Multiplying a token's vector by a weight matrix costs one multiply and one add per weight, so every parameter costs 2 FLOPs per token: that is $2N$. Each layer has four $d_{model} \times d_{model}$ projections (query, key, value, output), $4\,d_{model}^2$ weights, and a feed-forward block that widens to $4\,d_{model}$ and back, $8\,d_{model}^2$ weights, so $12\,d_{model}^2$ per layer and $N = 12\,n_{layer}\,d_{model}^2$.

The attention term is the query-key dot products: in each layer a token compares its $d_{model}$-wide query with all $n$ keys, $n \cdot d_{model}$ multiply-adds, or $2\,n\,d_{model}$ FLOPs. Kaplan's table labels this row "Attention: Mask".

Plug in BERT-base: $n_{layer} = 12$, $d_{model} = 768$, so $N = 12 \times 12 \times 768^2 \approx 84.9$ million non-embedding parameters (BERT-base has 110M in total including embeddings).

**Predict:** You halve max_length from 512 to 256 for a BERT-base reranker on passages long enough to fill either limit. Roughly how much compute per pair do you save?

*Answer:* About half, not three quarters. The total drops from 91.8 to 44.7 GFLOP, a factor of 2.05. The $(q+d)^2$ attention term does shrink by 4x, but at these lengths it is only about 5 to 10 percent of the work, depending on how you count it; the linear layers dominate. The quadratic term matters more for much longer inputs or narrower models.

Per token that is $2N \approx 169.9$ MFLOP plus $2 \times 12 \times 512 \times 768 \approx 9.4$ MFLOP of attention; times 512 tokens, one pair at 512 tokens costs about 91.8 GFLOP, of which only 4.83 GFLOP (5.3 percent) is Kaplan's quadratic attention term. Counting both the score and the value-mixing products of bidirectional attention doubles it to about 9.7 GFLOP, roughly 10 percent: still a small share.

**Animation: Forward GFLOP for one pair, BERT-base**
1. Total forward compute per pair from the formula above: 5.5, 22.0, 44.7 and 91.8 GFLOP. Doubling n from 256 to 512 multiplies it by 2.05.
2. Only the attention term, which grows with n squared: 0.02, 0.3, 1.21 and 4.83 GFLOP. It quadruples per doubling but is still small at 512 for a model this wide.

> **warn:** The cost problem of cross-encoders is not mainly the quadratic attention. It is that the full model, linear layers included, runs for every pair at query time. A bi-encoder pays the same per-token cost too, but for the documents only once, offline.

**Quiz:** Why can a search engine cache document embeddings for a bi-encoder but not intermediate document states for a cross-encoder?
A. Cross-encoder hidden states are too large to store
B. In a cross-encoder every document token attends to the query tokens in every layer, so its states differ for each query
C. Cross-encoders use random dropout at inference time
D. Bi-encoders use a different tokenizer that is deterministic

*Answer:* B. In a cross-encoder every document token attends to the query tokens in every layer, so its states differ for each query. Attention mixes query tokens into each document token's representation from the first layer on. A cache keyed by document would be wrong for every new query. Size is a secondary issue; dropout (randomly zeroing some activations, used only as a training regularizer) is off at inference.

**Quiz:** Using the course's formula, one BERT-base pair at 256 tokens costs about 44.7 GFLOP. Roughly how much compute does reranking 100 such candidates take, compared with encoding a 32-token query once with a bi-encoder of the same size (5.45 GFLOP)?
A. About the same
B. About 10 times more
C. About 800 times more
D. About 100,000 times more

*Answer:* C. About 800 times more. 100 x 44.7 GFLOP is about 4.47 TFLOP, versus 5.45 GFLOP for the query encoding: a ratio of roughly 820. The 100 dot products against cached document vectors add only about 0.15 MFLOP.

## Lesson 5: From [CLS] to a score: logits, sigmoid and monoT5's true token

After the last layer, the model reads the final hidden state of `[CLS]`, a vector $h$ (768 numbers in BERT-base), and applies a small classification head (in monoBERT, a single linear layer). The result is one unnormalized number, the **logit** $z$. Applying the **sigmoid** $\sigma(z) = 1/(1+e^{-z})$ maps it into the range 0 to 1, which training treats as the probability that the passage is relevant. The name logit comes from log-odds: the sigmoid's inverse is $z = \ln(s/(1-s))$, so $z$ is the natural log of the odds that the passage is relevant, and $z = 0$ means even odds, $s = 0.5$.

monoBERT describes exactly this: the [CLS] vector feeds a single-layer network that outputs the probability of relevance, computed for each passage independently, and the candidates are sorted by it.

$$
z = w^\top h_{[CLS]} + b, \qquad s = \sigma(z) = \frac{1}{1 + e^{-z}}
$$
*In words: the logit z is the dot product of a learned weight vector w with the [CLS] vector, plus a learned bias b, and the score s is its sigmoid. In monoBERT, w and b are the only new parameters added on top of the pretrained transformer; everything is fine-tuned together.*

Real outputs from the documentation of two popular rerankers:

- Sentence Transformers' `cross-encoder/ms-marco-MiniLM-L6-v2` returns logits 8.607 for a Berlin population passage and -4.320 for a passage about Berlin museums. Sigmoid maps them to 0.9998 and 0.0131.
- The `BAAI/bge-reranker-v2-m3` model card shows a raw score of -5.652 for a toy pair and 0.0035 with `normalize=True`, which applies sigmoid.

MiniLM (Microsoft, 2020) is a family of small transformers compressed from larger ones by training them to imitate the larger model's attention; L6 means 6 layers. The bge-reranker-v2-m3 is BAAI's second-version reranker, built on its multilingual BGE-M3 model.

> **warn:** Sigmoid is monotonic (a larger logit always gives a larger score), so it never changes the order of candidates. The Sentence Transformers docs say so explicitly: MS MARCO models return logits, and adding a Sigmoid activation gives 0 to 1 scores without changing the ranking. Use sigmoid when you need a bounded score, not to improve ranking, and remember that scores are compared within one query's candidates; the final lesson measures how a fixed cutoff drifts across queries.

Here is a worked rerank. The first stage returned five candidates P1 to P5 in that order. The cross-encoder produced the logits below (illustrative values), and we convert and sort.

**Animation: Reranking five candidates**
1. The first stage hands over five candidates in its own order.
2. One forward pass per pair, batched together. Each returns a raw logit.
3. Sigmoid maps logits into 0 to 1. Notice 4.3 and 7.9 both look like near certainty after the squash.
4. Sort by score. P5, last in the first stage, becomes first. Sorting by logits would give the same order.
5. Return the top 3 to the user or to an LLM as context.

**Animation: Logit versus sigmoid score for the five candidates**
1. Raw logits. They are unbounded and can be negative; only the order and differences are meaningful.
2. After sigmoid. The order is identical, but the 3.6 logit gap between P5 and P2 shrinks to 0.013, which is why thresholds near 1 behave badly.

**monoT5** (Nogueira, Jiang and Lin, 2020) reaches the same kind of score with an encoder-decoder model. **T5** (Text-to-Text Transfer Transformer, Google, 2019) treats every task as reading text and generating text. The input is the text `Query: q Document: d Relevant:` and T5 is fine-tuned to generate the word `true` or `false`.

At inference it runs one decoding step and applies a softmax over only the two logits for `true` and `false`, then ranks by the probability of `true`; decoder-only rerankers such as Qwen3-Reranker score the same way, from the `yes` and `no` logits at the last position. The authors report that ranking by the raw `true` logit, or by a softmax over the whole vocabulary, gave metrics close to zero.

$$
p(\text{true}) = \frac{e^{z_{\text{true}}}}{e^{z_{\text{true}}} + e^{z_{\text{false}}}} = \sigma(z_{\text{true}} - z_{\text{false}})
$$
*A two-way softmax is a sigmoid of the logit difference: divide top and bottom by e to the z_true and you get 1 over 1 plus e to the minus (z_true minus z_false). With z_true = 3.1 and z_false = -1.4, p(true) = sigma(4.5) = 0.989.*

On the MS MARCO passage dev set, reranking BM25's top 1,000, monoT5 reported MRR@10 of 0.363 (T5-base), 0.383 (T5-large) and 0.382 (T5-3B) against 0.372 for BERT-large; the suffixes are model sizes (about 220 million, 770 million and 3 billion parameters), and the scores are the first lesson's MRR@10 written as a fraction instead of times 100. Its clearer advantage was data efficiency: trained on only 2,000 examples, T5-base reached 0.238 MRR@10 while BERT-base reached 0.127, below the BM25 baseline of 0.184.

**Quiz:** Your service returns reranker scores to a client that drops every result with score below 0.5. You switch from logits to sigmoid outputs. What changes?
A. The ranking order changes for many queries
B. Nothing at all
C. The order stays the same, but now the 0.5 threshold corresponds to logit 0, so the filter keeps different results than before
D. Sigmoid makes the scores calibrated probabilities across all queries

*Answer:* C. The order stays the same, but now the 0.5 threshold corresponds to logit 0, so the filter keeps different results than before. Sigmoid is monotonic, so order is unchanged, but a fixed threshold now cuts at logit 0 instead of at 0.5 logits. Sigmoid outputs are not automatically calibrated, and one cutoff keeps many results for some queries and none for others, because logits are only comparable within a query. The last lesson measures this on real data.

**Quiz:** In monoT5, why does ranking by the softmax over all vocabulary tokens work poorly compared with the two-token softmax?
A. Because the vocabulary softmax is too slow to compute
B. Because probability mass on thousands of unrelated tokens varies across inputs and swamps the true versus false comparison
C. Because T5 cannot output the word true
D. Because the vocabulary softmax is not differentiable

*Answer:* B. Because probability mass on thousands of unrelated tokens varies across inputs and swamps the true versus false comparison. The paper reports near-zero metrics for that variant. Restricting to the two target tokens turns the output into a clean binary decision, sigma(z_true minus z_false), that is comparable across candidates.

## Lesson 6: Training a reranker: pointwise, pairwise, listwise and hard negatives

Training data for a reranker is a set of queries, each with at least one relevant passage (a **positive**) and some non-relevant passages (**negatives**). How you turn those into a loss, and which negatives you pick, changes what the model learns.

Our worked group: one query with a positive scored $z = 2.0$, an **easy negative** (a random passage, $z = -4.0$) and two **hard negatives** ($z = 1.5$ and $0.5$). A hard negative is a passage that looks relevant, typically one ranked high by the first-stage retriever, but is not.

**Pointwise** loss treats each pair as an independent binary classification. monoBERT used exactly this **binary cross-entropy**, with negatives drawn from BM25's top 1,000. For each pair the loss is minus the log of the probability the model gave to the correct label, so a confident right answer costs almost 0 and a confident wrong one costs a lot:

$$
L_{\text{point}} = -\sum_{j \in J_{pos}} \log s_j \; - \sum_{j \in J_{neg}} \log(1 - s_j), \qquad s_j = \sigma(z_j)
$$
*Binary cross-entropy (BCE): minus log s for every positive and minus log of 1 minus s for every negative, small when positives score near 1 and negatives near 0. The gradient with respect to the logit is s_j minus the label.*

Where that gradient comes from: the sigmoid's derivative is $\sigma(z)(1-\sigma(z))$, so the derivative of minus log $\sigma(z)$ is $\sigma(z) - 1$ and the derivative of minus log of 1 minus $\sigma(z)$ is $\sigma(z)$. Both equal $s$ minus the label: the push on a logit is how far its probability is from the label. The easy negative at $z = -4$ has $s = 0.018$, so it barely moves the model.

The chart also previews the other two families. **RankNet** (Burges et al., 2005) is the classic pairwise loss: it models the probability that the positive outranks a negative as $\sigma(z_{pos} - z_{neg})$ and minimizes minus its log, which simplifies to log of 1 plus e to the power $z_{neg} - z_{pos}$. A **listwise** loss softmaxes all scores in the group and takes minus the log of the positive's probability.

**Animation: Loss per candidate under each objective**
1. Pointwise BCE per item: 0.127, 0.018, 1.701, 0.974 (mean 0.705). The easy negative contributes almost nothing; its gradient is only 0.018.
2. Pairwise (RankNet-style) loss per pair, log(1 + e^(z_neg - z_pos)), against the positive: 0.002, 0.474, 0.201 (mean 0.226). Only relative order matters now.
3. Listwise softmax over the whole group: probabilities 0.546, 0.001, 0.331, 0.122. The loss is -log 0.546 = 0.605, and the hard negatives take almost all the probability the positive lacks.

**Pairwise** losses compare a positive with a negative and penalize the model when the negative scores close to or above the positive, regardless of absolute values. Hofstatter et al. (2020) trained their BERT_CAT teachers (their name for a BERT cross-encoder: CAT for the concatenated query and passage) with this kind of RankNet loss.

**Listwise** losses look at a whole group at once. Gao, Dai and Callan's **Localized Contrastive Estimation (LCE)** softmaxes the scores of one positive and $n$ negatives from the same query, and the negatives are *localized*: sampled from the top $m$ results of the very retriever the reranker will sit behind.

$$
L_{\text{LCE}} = \frac{1}{|Q|} \sum_{q \in Q} -\log \frac{\exp(z(q, d_q^{+}))}{\sum_{d \in G_q} \exp(z(q, d))}
$$
*In words: for each query, minus the log of the positive's softmax probability within its group G_q (the positive plus its sampled negatives), averaged over the query set Q. z is the [CLS] projection score.*

**Predict:** Replace the two hard negatives in our group with two more random passages scored -3.5 and -5.0. What happens to the LCE loss, and what does that mean for learning?

*Answer:* It collapses from 0.605 to 0.0074. With only easy negatives the positive already wins by a huge margin, so the gradient is near zero and the model learns almost nothing. Rerankers only ever see the top of a retriever's list, where every candidate looks plausible, so training must contain negatives of that kind.

Gao et al. found that a reranker trained the vanilla way (pointwise BCE) did not fully benefit when the first stage got better, because better retrievers return harder false positives. With LCE and negatives sampled from the target retriever's top 100, MRR@100 on MS MARCO document dev (the document-ranking version of MS MARCO, about 3.2 million full web pages) rose in all four pipelines they tested, for example from 40.84 to 43.38 behind the HDCT retriever (a BM25-style index whose term weights BERT predicts).

Sentence Transformers ships these as ready-made losses. `BinaryCrossEntropyLoss` is the pointwise loss above, on logits. `MultipleNegativesRankingLoss` is a listwise softmax of the same form as LCE: minus the log of the positive's softmax probability against negatives. Unlike the raw-logit version you just computed, its defaults pass each logit through a sigmoid and multiply by 10 first, and the negatives include passages of other queries in the batch. Contrastive learning calls this form **InfoNCE** (NCE is short for noise-contrastive estimation). `mine_hard_negatives` collects hard negatives with an embedding model; the lab later in this course uses it.

Two more listwise losses come from **learning to rank**, the field of training models to order lists. **ListNet** (Cao et al., 2007) turns the labels into a distribution too and takes the cross-entropy between the label distribution and the score distribution. Sentence Transformers' `ListNetLoss` softmaxes the labels: 1, 0, 0, 0 becomes 0.475, 0.175, 0.175, 0.175. Against our four logits' softmax (0.546, 0.001, 0.331, 0.122) the loss is 2.00. It can never reach 0 here, because the target is itself spread out: its floor is the target's entropy, 1.27.

**LambdaLoss** (Wang et al., 2018) weights each pair of candidates by how much swapping them would change NDCG. The course Learning to rank: from RankNet to LambdaMART derives that weighting.

$$
L_{\text{ListNet}} = -\sum_{j} \mathrm{softmax}(y)_j \, \log \mathrm{softmax}(z)_j = -(0.475 \ln 0.546 + 0.175 \ln 0.0014 + 0.175 \ln 0.331 + 0.175 \ln 0.122) \approx 2.00
$$
*y are the labels and z the logits of one query's group. The easy negative still costs 0.175 times minus log 0.0014, about 1.16 of the 2.00, because a softmaxed 0 label asks for 17.5 percent probability on it.*

> **tip:** The Sentence Transformers loss overview still calls BinaryCrossEntropyLoss very hard to outperform for labeled pairs. The bigger lever is usually the negatives: mine them from the retriever you will deploy behind, and filter out ones scored almost as high as the positive, since some will be unlabeled positives.

> **warn:** Hard negative mining has a trap: MS MARCO labels about one relevant passage per query, so many top-ranked unlabeled passages are actually relevant. Training to push them down teaches the model wrong lessons. mine_hard_negatives offers margins and a max_score cap partly to skip such false negatives.

**Quiz:** A reranker trained with random negatives scores 0.95 on a held-out set of (positive, random negative) pairs but barely beats BM25 when deployed behind a strong dense retriever. What is the most likely cause?
A. The training negatives were easy, so the model never learned to separate the plausible near-misses it sees in deployment
B. The learning rate was too low
C. Sigmoid outputs should have been used instead of logits
D. max_length was set to 512 instead of 1,024

*Answer:* A. The training negatives were easy, so the model never learned to separate the plausible near-misses it sees in deployment. This is the failure LCE addresses. Random negatives are separable by surface cues, so the evaluation looks great while the deployed candidate lists contain only plausible passages. Mine negatives from the target retriever's top results.

**Quiz:** In the listwise softmax view, which candidate in our group receives the largest gradient pushing its score down?
A. The easy negative at -4.0
B. The positive at 2.0
C. The hard negative at 1.5
D. All negatives receive equal gradient

*Answer:* C. The hard negative at 1.5. For softmax cross-entropy the gradient on each negative's logit is its probability: 0.331 for z = 1.5, 0.122 for 0.5 and 0.001 for the easy one. The loss focuses on whichever negatives currently compete with the positive.

## Lesson 7: Fine-tune and evaluate a reranker on your own queries, end to end

Time to run the whole loop on real data. **SciFact** (part of BEIR) has 5,183 scientific abstracts and short scientific claims as queries; the task is to find the abstracts that support or refute a claim. Its labels are already split by query: 919 labeled (claim, abstract) pairs for training and 300 test claims. The first stage is the `all-MiniLM-L6-v2` bi-encoder from Text embeddings and semantic search, returning the top 100 (nDCG@10 0.645 on test). The reranker is `cross-encoder/ms-marco-MiniLM-L6-v2` with max_length 256.

Everything ran on a CPU with 2 threads, so read the timings as a CPU run, not as a GPU server.

**Animation: The lab's steps, timed on a 2-thread CPU**
1. Mining: encode the corpus and the training claims with the bi-encoder and pick hard negatives from each claim's top 100: 77 s.
2. One epoch of fine-tuning on 4,564 labeled pairs: 317 s, about 14.4 pairs per second forward and backward.
3. Scoring 300 test claims times 100 candidates, 30,000 pairs, took 427 s in this run (70 pairs/s); the identical pass for the second model took 245 s (123 pairs/s). Either way, scoring costs about as much as a training epoch.

```
import numpy as np, torch
from sentence_transformers import SentenceTransformer, CrossEncoder
torch.set_num_threads(2)

bi = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")
E = bi.encode(docs, normalize_embeddings=True)            # 5,183 x 384, once
ce = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu", max_length=256)

def first_stage(claim, k=100):
    s = E @ bi.encode(claim, normalize_embeddings=True)
    return list(np.argsort(-s)[:k])

def rerank(claim, cand):
    scores = ce.predict([(claim, docs[d]) for d in cand], batch_size=32)
    return [cand[i] for i in np.argsort(-scores)]

# the same in one call: ce.rank(claim, [docs[d] for d in cand], top_k=10)
```
*Steps 1 and 2: first stage, then zero-shot rerank of each claim's top 100. docs[d] is title plus abstract.*

```
from sentence_transformers.cross_encoder.evaluation import CrossEncoderRerankingEvaluator

samples = [{"query": claim, "positive": [docs[d] for d in rel],
            "documents": [docs[d] for d in first_stage(claim)]}
           for claim, rel in test_claims]
ev = CrossEncoderRerankingEvaluator(samples, at_k=10, always_rerank_positives=False)
print(ev(ce))

# Queries: 300  Positives: Min 1.0, Mean 1.1, Max 5.0  Negatives: Min 95.0, Mean 98.9, Max 100.0
# Base  -> Reranked
# MAP:     60.31 -> 64.07
# MRR@10:  60.47 -> 64.84
# NDCG@10: 64.51 -> 68.17

# with the default always_rerank_positives=True:
# Queries: 300  Positives: Min 1.0, Mean 1.1, Max 5.0  Negatives: Min 95.0, Mean 98.9, Max 100.0
# Base  -> Reranked
# MAP:     60.31 -> 64.88
# MRR@10:  60.47 -> 65.52
# NDCG@10: 64.51 -> 69.22
```
*Step 3: measure with the library's evaluator on held-out test claims; base is the first-stage order. Real output below.*

The flag matters. With the default `always_rerank_positives=True` the evaluator adds every labeled positive to the candidate list even when the first stage missed it, which the Hugging Face reranker guide calls a stronger but slightly unrealistic signal. With `False` it measures the real two-stage system. Here the first stage found a labeled relevant abstract in its top 100 for 278 of 300 claims (recall@100 0.925), so no reranker can fix the other 22; that is the recall ceiling from the multi-stage retrieval course.

```
from datasets import Dataset
from sentence_transformers.util import mine_hard_negatives

pairs = Dataset.from_dict({"query": train_claims, "positive": train_abstracts})
train = mine_hard_negatives(pairs, bi, corpus=docs,
    num_negatives=5,         # per (claim, positive)
    range_max=100,           # only from the top 100: what the reranker will see
    relative_margin=0.05,    # skip near-ties with the positive: likely unlabeled positives
    sampling_strategy="top", output_format="labeled-pair")

# Found 807 unique queries out of 919 total queries.
# Skipped 13,724 potential negatives (16.04%) due to the relative_margin of 0.05.
# Could not find enough negatives for 390 samples (7.87%). ...
# result: 4,564 labeled pairs, 916 positive and 3,648 negative
```
*Step 4: mine hard negatives for the 919 training pairs from the retriever the reranker will sit behind. Real log lines below.*

Why these settings. `range_max=100` takes negatives from the same top 100 the reranker will rerank, the localized negatives of the training lesson. `relative_margin=0.05` drops any candidate whose bi-encoder similarity is above 95 percent of the positive's (near-ties and anything scored above the positive), because SciFact, like MS MARCO, labels few abstracts per claim and a near-tie is often an unlabeled positive; here it skipped 16 percent of candidates. Claims that appear twice count all their positives as positives, so one claim's second relevant abstract never becomes its negative.

```
from sentence_transformers.cross_encoder import CrossEncoderTrainer, CrossEncoderTrainingArguments
from sentence_transformers.cross_encoder.losses import BinaryCrossEntropyLoss, LambdaLoss

model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu", max_length=256)
loss = BinaryCrossEntropyLoss(model, pos_weight=torch.tensor(5))   # 1 positive : 5 negatives
# listwise run: output_format="labeled-list" when mining, loss = LambdaLoss(model)
args = CrossEncoderTrainingArguments(output_dir="out", num_train_epochs=1,
    per_device_train_batch_size=48, learning_rate=2e-5, warmup_ratio=0.1,
    seed=12, use_cpu=True)
CrossEncoderTrainer(model=model, args=args, train_dataset=train, loss=loss).train()
# {'train_runtime': '317', 'train_samples_per_second': '14.4', 'train_loss': '1.18', 'epoch': '1'}
```
*Step 5: fine-tune the MS MARCO reranker on the mined pairs. One epoch, CPU only.*

$$
L = -\big[\, p \, y \log \sigma(z) + (1 - y) \log(1 - \sigma(z)) \,\big], \qquad p = \text{pos\_weight}
$$
*BCE for one pair with label y, as in torch's BCEWithLogitsLoss: pos_weight p multiplies only the positive term.*

Why `pos_weight=5`. Each claim brings 1 positive and up to 5 negatives, so with equal weights the negatives contribute about five times as many loss terms and the model is rewarded for scoring everything low. Weighting the positive term by the negatives-per-positive ratio, as the Hugging Face reranker guide recommends, balances the two sides. After mining the real ratio was 3,648 to 916, about 4, since some claims got fewer than 5 negatives; 5 follows the guide's num_hard_negatives. The listwise run instead groups each claim's 6 documents into one list for `LambdaLoss`, 8 lists per batch, so both runs see 48 pairs per step.

**Animation: SciFact test nDCG@10 (this run): first stage, zero-shot, fine-tuned**
1. Reranking the dense top 100 with the MS MARCO model, no training: 0.645 to 0.682, a gain of 0.037 (paired t-test p = 0.019).
2. Fine-tuned on the mined SciFact pairs for one epoch: BCE 0.684, LambdaLoss 0.705. Only the LambdaLoss gain over zero-shot is significant (next paragraph).

Paired tests on the same 300 claims (paired t-test, randomization test and bootstrap interval, as in the lab of Hybrid search: fusing BM25 and dense retrieval):

- Zero-shot over dense: +0.037, p = 0.019.
- BCE fine-tuned over zero-shot: +0.002, p = 0.73, 26 claims up and 29 down: **not significant**. One epoch on 916 positives did not measurably move an already-trained reranker.
- LambdaLoss fine-tuned over zero-shot: +0.023, p = 0.0001 (49 up, 16 down, 95 percent interval 0.012 to 0.036), and over BCE +0.021, p = 0.006.

Each is one run with one seed, and the two runs also group pairs differently, so treat the listwise win as a result to re-check on your own data, not a rule.

**Predict:** Recall@k keeps rising from k = 20 to k = 100 (0.837 to 0.925). Should nDCG@10 after reranking rise just as much when you rerank 100 instead of 20?

*Answer:* No. The extra relevant abstracts found between ranks 21 and 100 start far down the list, and the reranker has to lift each one past dozens of competitors into the top 10. For the zero-shot model, depth 100 against depth 20 is 0.682 against 0.680, a difference of about 0.001 before rounding, not significant (p = 0.88), with more claims down (35) than up (12). These are dense candidates: on RRF-fused candidates, Multi-stage retrieval's sweep of the same model fell instead (0.685 at 20, 0.677 at 100, not significant). The LambdaLoss model gained more from depth (0.691 to 0.705) but still not significantly (p = 0.058). Sweep k on your own data before paying five times the scoring cost.

**Animation: Rerank depth k: recall ceiling and nDCG@10**
1. First-stage recall@k, the ceiling: 0.783, 0.837, 0.892 and 0.925. Deeper lists contain more of the relevant abstracts.
2. nDCG@10 after the zero-shot reranker reorders only the dense top k: 0.677, 0.680, 0.683 and 0.682. Almost all the gain is already there at k = 10 to 20.
3. Fine-tuned with LambdaLoss: 0.685, 0.691, 0.703 and 0.705. Depth 100 against depth 20 is +0.014 here, p = 0.058: suggestive, not significant.

> **warn:** Split by query, never by pair. If pairs of the same claim land in both training and test, the model has already seen that claim's positive and the score is inflated. Mining negatives for test claims and then testing on them leaks the same way. SciFact's own split keeps train and test claims apart.

> **tip:** Report one number per system only after paired tests on the same queries, as in the lab of Hybrid search: fusing BM25 and dense retrieval. One training run with one seed is a single sample: rerun with another seed, and test again, before a small difference counts as a win.

**Quiz:** Why should the reranker's evaluation use claims whose hard negatives were never mined for training, instead of a random split of the mined (claim, document, label) rows?
A. Because mining changes the tokenizer
B. Because the evaluator cannot read labeled pairs
C. Because hard negatives make the loss too large
D. Because a random row split puts the same claim, and often its positive, on both sides, so the test measures memory of seen claims rather than ranking of new ones

*Answer:* D. Because a random row split puts the same claim, and often its positive, on both sides, so the test measures memory of seen claims rather than ranking of new ones. Deployed queries are new. Splitting by query (claim) keeps every row of a claim on one side, so the test asks the model to rank candidates for claims it never saw, which is what production asks.

**Quiz:** The evaluator reports a higher nDCG@10 with always_rerank_positives=True than with False on the same model. Which number describes the system your users will get?
A. The False one: it only reranks what the first stage actually returned, so it includes the recall ceiling
B. The True one, because it uses all the labels
C. Their average
D. Neither; only MRR@10 is meaningful

*Answer:* A. The False one: it only reranks what the first stage actually returned, so it includes the recall ceiling. True inserts positives the first stage missed, so it measures the reranker in isolation with a ceiling of 1. Users only ever see what the first stage retrieved, which False measures.

## Lesson 8: Serving it: latency for 100 candidates and distillation

Because every candidate costs a full forward pass, reranker latency is roughly linear in the number of candidates $k$. A simple model: if a GPU sustains a throughput of $T$ pairs per second at your passage length, scoring $k$ candidates takes $k / T$ seconds, about $1000\,k / T$ milliseconds, plus fixed overhead for tokenization and transfer.

The Sentence Transformers model card for the MS MARCO cross-encoders lists measured throughput on a V100 GPU (an NVIDIA data-center GPU from 2017): about 9,000 docs/sec for TinyBERT-L2-v2, 1,800 for MiniLM-L6-v2, 960 for MiniLM-L12-v2 and 100 for a BERT-large reranker. The L number in each name is the layer count: 2, 6 and 12 layers, against 24 for BERT-large.

**Animation: Rerank latency versus number of candidates**
1. MiniLM-L6-v2 at 1,800 pairs/s: 100 candidates take 1000 x 100 / 1800 = 55.6 ms, and 1,000 candidates 555.6 ms. Simplified: assumes throughput holds at every batch size.
2. MiniLM-L12-v2 at 960 pairs/s: 104.2 ms for 100 candidates. Its listed MRR@10 is 39.02 versus 39.01 for L6, so here the extra layers buy almost nothing.
3. TinyBERT-L2-v2 at 9,000 pairs/s: 11.1 ms for 100. Its listed MRR@10 drops to 32.56. Each throughput comes with its own accuracy.
4. A BERT-large reranker at 100 pairs/s needs 1,000 ms for 100 candidates. Deep rerank lists and large models do not fit an interactive budget on one GPU.

A second, independent measurement agrees on the order of magnitude. Hofstatter et al. timed 1 query against 1,000 passages on a TITAN RTX GPU (an NVIDIA card) and report a median of 950 ms for a DistilBERT cross-encoder (BERT_CAT), against 23 ms for a DistilBERT dot-product model with cached passage vectors. DistilBERT (Hugging Face, 2019) is a 6-layer BERT trained to imitate BERT-base. That is about 95 ms per 100 candidates.

**Animation: Where the time goes for one query**
1. Assumed: 8 ms first stage, 2 ms to tokenize, then MiniLM-L6-v2 at 1,800 pairs/s in batches of 32. 100 candidates finish at about 65.6 ms.
2. Split the 100 pairs across two GPUs (50 each). Model time halves and the query finishes at about 37.8 ms. Throughput, not the model, is what you scale.
3. Or rerank only the top 30: one batch, done at about 26.7 ms. The cost is recall: a relevant passage at first-stage rank 40 can no longer be promoted.

> **key:** Reranker latency is about k divided by throughput. You control it with three knobs: how many candidates you rerank, how large the model is, and how many pairs you can run in parallel. Each trades against accuracy or cost.

The Sentence Transformers efficiency guide lists the standard ways to raise throughput. On a GPU, **half precision** (`model_kwargs={"torch_dtype": "float16"}`, or bfloat16): its benchmark found it paying off 2 to 3 times on the larger rerankers. On a CPU, avoid it: fp16 and bf16 ran at roughly 0.17 times the fp32 speed there. Also on CPU, the **ONNX and OpenVINO backends** (`backend="onnx"` or `"openvino"`), optionally with **int8 quantization** through `export_dynamic_quantized_onnx_model` or `export_static_quantized_openvino_model`. The guide recommends OpenVINO int8 when a small quality loss is acceptable, otherwise OpenVINO on Intel CPUs and ONNX with O3 optimization elsewhere, and warns that these backends can even be slower than PyTorch, so measure. Finally, a **smaller distilled model**: the L6 against L12 row above.

One knob is free. A batch is padded to its longest pair, so a 60-token pair batched with a 256-token pair costs as much as another 256-token pair. `CrossEncoder.predict` already sorts all pairs by length before batching (the installed library's source does this) and restores the original order afterward. Measured on a CPU with 2 threads on 960 real SciFact pairs (median 345 tokens before truncation, 78 percent of them longer than 256). Absolute rates moved by almost 2 times between runs: the lab's two full scoring passes over the same 30,000 pairs ran at 70 and 123 pairs/s, and Multi-stage retrieval: designing the retrieve-then-rerank cascade measured about 123 pairs/s on fixed 256-token pairs. Compare ratios within one figure:

**Animation: Pairs per second on a 2-thread CPU, MiniLM-L6**
1. This run: length sorting gained 5 percent (131 against 125 pairs/s; a loaded rerun, 119 against 102, gained 17), batch size 1 cost 15 percent (about half in the rerun), and max_length 512 halved throughput in both runs.

The other way to use a cross-encoder's accuracy is **distillation**: train a fast bi-encoder to imitate it. Hofstatter et al. proposed **Margin-MSE**, a loss built on mean squared error, the average of squared differences. A trained cross-encoder teacher $M_t$ scores training triples (query, relevant passage, non-relevant passage) once, offline. The student $M_s$ is trained so that its *margin*, the score difference between the two passages, matches the teacher's margin.

$$
L(Q, P^{+}, P^{-}) = \mathrm{MSE}\big(M_s(Q,P^{+}) - M_s(Q,P^{-}),\; M_t(Q,P^{+}) - M_t(Q,P^{-})\big)
$$
*In words: the squared difference between the student's margin (its score for P+ minus its score for P-) and the teacher's margin. Only the difference is matched, so the student may use any score range.*

**Animation: Margin-MSE distillation from a cross-encoder**
1. Step 1, offline: the trained cross-encoder scores every triple once (illustrative scores 9.1 and 2.3). The scores are stored and reused.
2. Step 2: the bi-encoder student scores the same triple with dot products (31.2 and 27.0). Its scale is very different from the teacher's.
3. Only margins are compared: (4.2 - 6.8) squared = 6.76. Matching raw scores would give a meaningless 549.25 here because the scales differ.

Distillation lets the expensive model's judgments improve the cheap first stage, which then hands the reranker better candidates. Hofstatter et al. found Margin-MSE beat pointwise MSE and weighted RankNet as a distillation loss for each student architecture they tested, and an ensemble of teachers (combining the scores of several trained cross-encoders) helped further in most cases. Sentence Transformers ships `MarginMSELoss` for this setup.

> **tip:** Typical production shape: a hybrid or distilled bi-encoder first stage, a small cross-encoder over the top 50 to 200, and the final few results sent to the user or an LLM. Measure accuracy and p99 latency (the 99th-percentile time: 99 percent of queries finish faster) at several k values on your own queries before fixing k.

**Quiz:** Your budget for reranking is 60 ms per query on one GPU. With the model card's V100 numbers and the k / T model, which configuration fits?
A. MiniLM-L12-v2 over 100 candidates
B. MiniLM-L6-v2 over 100 candidates
C. BERT-large over 30 candidates
D. MiniLM-L6-v2 over 200 candidates

*Answer:* B. MiniLM-L6-v2 over 100 candidates. MiniLM-L6-v2 needs 100 / 1800 s = 55.6 ms for 100 pairs. L12 needs 104.2 ms, BERT-large needs 300 ms for 30, and L6 over 200 needs 111 ms. Real overheads (tokenization, transfer) also count, so leave headroom.

**Quiz:** Why does Margin-MSE train on the score difference instead of asking the student to reproduce the teacher's raw score?
A. Because the teacher's raw scores are not available after training
B. Because MSE cannot be computed on raw scores
C. Because the margin is always positive
D. Because different architectures produce scores on very different ranges, and ranking only depends on order and gaps

*Answer:* D. Because different architectures produce scores on very different ranges, and ranking only depends on order and gaps. The paper observed that cross-encoders, dot-product models and others have distinct score ranges. Matching margins lets the student keep its natural range while learning the teacher's preferences. The margin can even be negative when the teacher disagrees with the label.

**Quiz:** A colleague proposes caching cross-encoder scores for every (query, document) pair to remove reranking latency. When does this actually help?
A. Only for repeated exact queries (head queries) over an unchanged candidate set; the long tail of new queries still pays full cost
B. Always, because cross-encoder scores never change
C. Never, because the scores depend on batch size
D. Only if the model uses sigmoid outputs

*Answer:* A. Only for repeated exact queries (head queries) over an unchanged candidate set; the long tail of new queries still pays full cost. A score is a function of the exact query and document text. Caching works for frequent repeated queries, which Hofstatter et al. also note as the exception, but most queries in real traffic are unique and must be scored live.

## Lesson 9: Choosing a reranker and using its scores: domains, languages, cutoffs

Everything so far used rerankers trained on MS MARCO. Will one work on your data? **BEIR** (Thakur et al., 2021) tests retrieval models **zero-shot**, on 18 datasets they never trained on: science claims, finance questions, argument retrieval, duplicate questions and more. Its reranking system, BM25+CE, reranks BM25's top 100 with a 6-layer MiniLM cross-encoder trained on MS MARCO by distillation from three larger teachers. It beat BM25 on 16 of the 18 datasets and lost only on ArguAna and Touché-2020, two argument-retrieval tasks that the paper calls extremely different from MS MARCO; ArguAna's queries are whole arguments averaging 193 words.

**Animation: BEIR nDCG@10: lexical, dense and reranked**
1. Mean nDCG@10 over BEIR's 18 zero-shot datasets (our average of the paper's Table 2 columns): 0.423, 0.415 and 0.476. The paper summarizes BM25+CE as 11 percent above BM25 on average.
2. SciFact, the dataset of this course's lab: 0.665, 0.643 and 0.688. A modest gain of 0.023 over BM25.
3. ArguAna: 0.315, 0.429 and 0.311. The reranker, trained on short web questions, falls slightly below the BM25 list it reranks.
4. Touché-2020: 0.367, 0.162 and 0.271. Here reranking loses 0.096 to plain BM25. Zero-shot transfer is likely, not guaranteed.

The price shows in the same paper. On a 1-million-document sample of DBPedia, BM25+CE took about 450 ms per query on a V100 GPU and 6,100 ms on an 8-core CPU, against 14 ms (GPU) and 125 ms (CPU) for the TAS-B dense retriever.

When the zero-shot gain is small, fine-tune. The lab on SciFact showed what 919 in-domain pairs buy, and the Sentence Transformers team's GooAQ example reports a small reranker fine-tuned on in-domain data beating the 13 most used public rerankers on that data, including models 4 times its size; with no labels at all, InPars and Promptagator instead generate synthetic training queries for your own documents with a large language model.

Language is the next filter. `cross-encoder/ms-marco-MiniLM-L6-v2` was trained on English MS MARCO and has 22.7 million parameters. `BAAI/bge-reranker-v2-m3`, met in the logits lesson, is a multilingual reranker on an XLM-RoBERTa backbone with about 568 million parameters, 25 times as many.

A third option is a hosted rerank API. Cohere's Rerank endpoint takes a `model` name (required), a `query`, a list of `documents` and an optional `top_n`, and returns each kept document's `index` with a `relevance_score`; its current models are documented as multilingual across more than 100 languages. Hosting trades the GPU work for a network round trip on every query, a usage charge on every request, and sending your documents to a third party, which some data policies forbid.

Now the most common production mistake: treating scores as comparable across queries. A cross-encoder is trained to order candidates *for one query*. BCE does aim at absolute probabilities, but only on the data it was trained on, and listwise losses only see score differences inside a group, so on a new domain nothing ties a logit of 2 for one query to a logit of 2 for another.

On SciFact, with the zero-shot MiniLM reranker over the dense top 100 from the lab, the best candidate's logit ranges from -8.65 to 10.27 across the 300 test queries (median 3.11).

**Animation: Top-5 reranker logits for three SciFact queries**
1. Query 718: every logit is below 0, so a global threshold of 0 keeps nothing, yet the labeled relevant abstract is at rank 2.
2. Query 1368: one candidate clears 0 (logit 0.69). The labeled relevant abstract sits at rank 12 and is dropped either way.
3. Query 217: 33 of the 100 candidates clear 0. The relevant abstract is at rank 1, and threshold 0 sends 32 more along with it.

Across all 300 queries, a global threshold of logit 0 (sigmoid 0.5) keeps between 0 and 37 candidates, median 1. It keeps nothing for 64 queries, and 52 of those have a labeled relevant abstract in the top 100.

The sigmoid is not a probability on this domain either. Of the 30,000 scored pairs, those above 0.99 are 61 percent labeled relevant, those between 0.9 and 0.99 are 21 percent, and those between 0.5 and 0.9 are 9 percent. SciFact's labels are incomplete, so the true rates can only be higher, but nowhere near what the scores claim.

Rules that respect per-query scores:

1. **Top-n**: keep the n best per query, as Cohere's `top_n` and Sentence Transformers' `rank(..., top_k=n)` do. Predictable, but always returns n, relevant or not.
2. **Relative threshold**: keep candidates within g logits of that query's best. On SciFact, g = 2 keeps a median of 1 and at most 20, and never returns an empty list; g = 4 kept all 100 for three flat-scored queries, so add a cap.
3. **Calibrate on your labels**: score a few hundred labeled pairs from your domain, fit a mapping from logit to the observed relevance rate (Platt scaling fits a sigmoid, isotonic regression a monotone step function), and threshold that mapped value.

Second, do not throw the first stage away. Birch-style **interpolation** mixes the reranker score with the first-stage score. Birch tuned the weights on raw scores; here each score is first min-max normalized within one query's candidates, the same normalize-then-weight idea as the convex combination lesson of Hybrid search: fusing BM25 and dense retrieval.

$$
s(d) = \alpha \, \hat{s}_{\text{CE}}(d) + (1 - \alpha)\, \hat{s}_{\text{first}}(d), \qquad \hat{s} = \frac{s - \min s}{\max s - \min s}
$$
*Min and max are taken over one query's top 100. alpha = 1 is the reranker alone, alpha = 0 the first stage alone.*

**Animation: SciFact nDCG@10 as alpha moves from dense to reranker**
1. Start at the two ends: the dense first stage alone scores 0.645 and the zero-shot reranker alone 0.682 (all 300 test queries).
2. Every mix from 0.4 to 0.8 beats both ends, peaking at 0.708 for alpha 0.7. This curve is drawn on the test queries, so read it as a picture, not as a result. The sweep used 11 values in steps of 0.1; 8 are drawn.

The honest number comes from cross-fitting: choose alpha on a random half of the queries, evaluate on the other half, then swap. With one random split, the halves chose 0.5 and 0.7, and the cross-fitted nDCG@10 was 0.704 against 0.682 for the reranker alone: a gain of 0.022 (paired t-test p = 0.015, randomization test p = 0.015, 95 percent bootstrap interval 0.004 to 0.040; 53 queries up, 30 down). Four other random splits gave 0.702 to 0.705, each with p below 0.02. The paired tests are the ones from the lab of Hybrid search: fusing BM25 and dense retrieval. Both scores already exist, so the mix is nearly free.

Failure modes to test before you ship:

- **Keyword queries**: MS MARCO rerankers learned from natural questions, and Dai and Callan saw BERT gain far more on description queries than on title queries.
- **Length**: truncation hides late answers, and sum-style aggregation rewards long documents.
- **Near-duplicates**: pointwise scoring judges each candidate alone, so five copies of one page get five near-identical scores and crowd the top n. Deduplicate before or after reranking.
- **Task shift**: BEIR's ArguAna and Touché-2020 show a reranker losing to BM25 when the task is not question answering.

Where to go next. LLM rerankers are covered in LLM as reranker: pointwise, pairwise and listwise prompting. Token-level matching between bi- and cross-encoders is Late interaction: ColBERT, PLAID and ColPali. Cascade design, where the reranker is one stage among several, is Multi-stage retrieval: designing the retrieve-then-rerank cascade. Fusion is Hybrid search: fusing BM25 and dense retrieval, which also shows this same MiniLM reranker scoring below the fused SciFact list it was given.

> **key:** A cross-encoder score ranks candidates for one query. Cut lists with top-n, a per-query relative rule or a mapping calibrated on your own labels, and try interpolating with the first-stage score before trusting the reranker alone. Check zero-shot transfer on your own queries; fine-tune when it falls short.

**Quiz:** Your RAG system should drop irrelevant passages instead of always sending 5, and reranker logits span very different ranges from query to query. Which rule is the safest place to start?
A. Keep passages with sigmoid score above 0.5, for every query
B. Keep at most 5, and only those within a few logits of the query's best, with the gap checked on labeled examples from your domain
C. Always keep the top 5
D. Keep passages whose logit beats the average logit across all queries

*Answer:* B. Keep at most 5, and only those within a few logits of the query's best, with the gap checked on labeled examples from your domain. Logits are comparable within a query, so a relative gap to the query's best adapts to each query, the cap stops flat-scored queries from flooding the context, and checking the gap on labels ties it to your domain. A global 0.5 kept nothing for 64 of 300 SciFact queries; always sending 5 never drops anything.

**Quiz:** A teammate sweeps alpha from 0 to 1 on all 300 SciFact test queries and reports the best value, nDCG@10 0.708, as the interpolated system's score. What is wrong?
A. Nothing, because alpha is a single parameter
B. Interpolation must use raw logits, not min-max normalized scores
C. nDCG@10 cannot be used to choose alpha
D. The score was tuned on the same queries it is reported on, so it overstates what new queries will get; choose alpha on held-out queries or cross-fit

*Answer:* D. The score was tuned on the same queries it is reported on, so it overstates what new queries will get; choose alpha on held-out queries or cross-fit. Choosing the best of 11 settings on the test queries picks up their noise. Cross-fitting chose alpha on one half and scored the other, giving 0.704, a little lower than 0.708 and the number to report.

## Sources

- [Nogueira and Cho: Passage Re-ranking with BERT (2019)](https://arxiv.org/abs/1901.04085)
- [Nogueira, Jiang and Lin: Document Ranking with a Pretrained Sequence-to-Sequence Model (monoT5)](https://arxiv.org/abs/2003.06713)
- [Gao, Dai and Callan: Rethink Training of BERT Rerankers in Multi-Stage Retrieval Pipeline (LCE)](https://arxiv.org/abs/2101.08751)
- [Hofstatter et al.: Improving Efficient Neural Ranking Models with Cross-Architecture Knowledge Distillation (Margin-MSE)](https://arxiv.org/abs/2010.02666)
- [Devlin et al.: BERT](https://arxiv.org/abs/1810.04805)
- [Kaplan et al.: Scaling Laws for Neural Language Models (FLOP counting)](https://arxiv.org/abs/2001.08361)
- [Sentence Transformers: CrossEncoder usage](https://sbert.net/docs/cross_encoder/usage/usage.html)
- [Sentence Transformers: cross-encoders versus bi-encoders](https://sbert.net/examples/cross_encoder/applications/README.html)
- [Model card: cross-encoder/ms-marco-MiniLM-L6-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [Model card: BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- [Hugging Face Transformers: tokenizer truncation strategies](https://huggingface.co/docs/transformers/main_classes/tokenizer)
- [Dai and Callan: Deeper Text Understanding for IR with Contextual Neural Language Modeling (FirstP, MaxP, SumP)](https://arxiv.org/abs/1905.09217)
- [Yang, Zhang and Lin: Simple Applications of BERT for Ad Hoc Document Retrieval (Birch)](https://arxiv.org/abs/1903.10972)
- [Li et al.: PARADE: Passage Representation Aggregation for Document Reranking](https://arxiv.org/abs/2008.09093)
- [Lin, Nogueira and Yates: Pretrained Transformers for Text Ranking: BERT and Beyond](https://arxiv.org/abs/2010.06467)
- [Thakur et al.: BEIR: A Heterogenous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)
- [Sentence Transformers: Cross Encoder training overview](https://sbert.net/docs/cross_encoder/training_overview.html)
- [Hugging Face blog: Training and Finetuning Reranker Models with Sentence Transformers](https://huggingface.co/blog/train-reranker)
- [Sentence Transformers: CrossEncoderRerankingEvaluator](https://sbert.net/docs/package_reference/cross_encoder/evaluation.html)
- [Sentence Transformers: CrossEncoder losses reference](https://sbert.net/docs/package_reference/cross_encoder/losses.html)
- [Sentence Transformers: mine_hard_negatives](https://sbert.net/docs/package_reference/util/hard_negatives.html)
- [Sentence Transformers: speeding up Cross Encoder inference](https://sbert.net/docs/cross_encoder/usage/efficiency.html)
- [Cohere: Rerank overview](https://docs.cohere.com/docs/rerank-overview)
- [Cohere: Rerank API reference](https://docs.cohere.com/reference/rerank)
