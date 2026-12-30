# HyDE: retrieving with a hypothetical document

Why zero-shot dense retrieval is hard, how HyDE averages LLM-written fake answers to search real documents, a measured SciFact build, its costs and failures, and grounded or index-time fixes.

Search and retrieval · Core · 7 lessons · about 100 minutes · https://devdump.katkode.com/courses/hyde

Why it matters: HyDE embeds an LLM-written hypothetical answer.

Prerequisites: [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md), [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain why an unsupervised encoder ranks real answers better from a fake answer than from the raw query
- Compute a HyDE query vector from N hypothetical document embeddings plus the query, and the ranking it produces
- Estimate the latency and token cost of N generations, sequential or in parallel
- Recognize when HyDE hurts: ambiguous or unfamiliar queries, shared hallucinations, strong retrievers
- Compare HyDE with query2doc and pick where each fits in a production search stack
- Build HyDE on a BEIR dataset and measure N, the query weight and per-query wins and losses
- Choose between plain, corpus-grounded and index-time question generation for a latency and cost budget

## Lesson 1: Why a raw query is a poor probe for an unsupervised encoder

From the prerequisite course: a dense retriever embeds the query and every document into vectors and returns the documents with the highest inner product (another name for the dot product) or cosine. That only works if the encoders were trained so that *query* vectors land near the vectors of *relevant documents*. Training that usually needs relevance labels: many (query, relevant passage) pairs, for example the MS MARCO collection. MS MARCO (Microsoft MAchine Reading COmprehension) is built from real Bing search queries: about 8.8 million web passages and about 500 thousand training queries, each paired with a passage a human judged to answer it.

Gao, Ma, Lin and Callan (2022) ask what to do when no such labels exist: a new product, a new language, a private corpus. They also note that MS MARCO restricts commercial use, so it cannot always be borrowed. Their goal is **fully zero-shot dense retrieval**: no relevance labels, no training on the target corpus, works out of the box.

$$
\mathrm{sim}(q,d) = \langle \mathrm{enc}_q(q),\ \mathrm{enc}_d(d) \rangle
$$
*Equation 1 of the HyDE paper: the similarity of q and d is the inner product (angle brackets) of the query encoder's vector for q and the document encoder's vector for d. The hard part is learning two encoders whose inner product means relevance, which needs relevance judgments to fit.*

There is an encoder that needs no labels: **Contriever** (Izacard et al., 2021), trained with contrastive learning on unlabeled text. It makes its own training pairs: it cuts two random spans out of the same document and treats them as a positive pair, while spans from other documents, kept in a queue from earlier batches, are the negatives. The contrastive loss from the prerequisite course then pulls each positive pair together and pushes the negatives away. Contrastive pre-training teaches it *document-document* similarity: two pieces of text about the same thing get close vectors. A short question is not shaped like a document, so using Contriever directly for query-document matching is weak.

TREC DL19 is the 2019 Deep Learning track of TREC, the Text REtrieval Conference run by the US National Institute of Standards and Technology: 43 test queries searched over the 8.8 million MS MARCO passages, with each retrieved passage graded by human assessors from 0 (irrelevant) to 3 (perfectly relevant). The score used throughout this course is **nDCG@10**, normalized discounted cumulative gain over the top 10 results. Each result earns its grade as gain, divided by log base 2 of its rank plus 1: rank 1 counts in full, rank 3 counts half, lower ranks count less. Summing over the top 10 gives the DCG; dividing by the DCG of the best possible ordering normalizes it to between 0 and 1, and papers report it times 100. On TREC DL19 (web passages) Contriever scores nDCG@10 44.5, below plain BM25 at 50.6.

Here is a toy that makes the shape problem concrete. Each text gets a 4-number embedding with readable dimensions: *dental*, *duration* (states how long something takes), *question phrasing*, and *removal / how-to*. The query is the paper's own demo query: `how long does it take to remove wisdom tooth`. The corpus has five passages; D1 (an extraction takes 20 to 40 minutes) is the one we want.

**Animation: Toy embeddings: questions vs answers**
1. Six toy vectors, each scaled to length about 1. Simplified: real Contriever vectors have 768 dimensions with no readable meaning; the 4 named axes here only make the geometry visible.
2. The query's largest value is on the question axis (0.74), because it is phrased as a question. Real answers like D1 and D2 have 0 there: answers do not ask things.
3. D3 is an FAQ title about tree stumps. It shares the question phrasing and the removal wording with the query, but nothing dental.

**Predict:** Score each document by inner product with the query vector. Which passage comes out on top: D1 (extraction time) or D3 (tree stump FAQ)?

*Answer:* D3 wins, 0.91 against 0.60 for D1. The query vector is dominated by *how it is phrased*, and the FAQ shares that phrasing. An encoder trained only on document-document similarity has no reason to discount question form, because it never saw labeled question-answer pairs.

**Animation: Toy scores for the raw query (inner product)**
1. Query-only ranking: D3 0.91, D1 0.60, D2 0.55, D4 0.48, D5 0.48. The off-topic FAQ beats the real answer because it matches the question's form, not its content.

> **key:** Short queries and long documents look different. A label-free encoder knows what *documents* resemble each other, but nobody taught it what *answers a question*. HyDE's trick is to compare mostly answers with answers.

**Quiz:** Why does unsupervised Contriever score below BM25 on TREC DL19 (44.5 vs 50.6 nDCG@10), even though it is a neural model?
A. Its vectors have too few dimensions to separate passages
B. BM25 was tuned on the DL19 test queries
C. It learned document-document similarity without relevance labels, so query-to-document matching was never trained
D. Dense retrieval cannot work on web passages

*Answer:* C. It learned document-document similarity without relevance labels, so query-to-document matching was never trained. Contrastive pre-training on unlabeled text makes similar documents close, but nothing pushes a question toward its answers. Fine-tuned on MS MARCO, the same model (ContrieverFT) reaches 62.1, so capacity is not the problem.

**Quiz:** A team has a new internal wiki, no click logs and no labeled queries. Which statement about their options is accurate?
A. A supervised dense retriever cannot be trained on in-domain labels yet, which is exactly the setting HyDE targets
B. They must label at least MS MARCO scale data before any dense retrieval works
C. BM25 is guaranteed to beat every dense method here
D. Contriever alone will match a fine-tuned retriever

*Answer:* A. A supervised dense retriever cannot be trained on in-domain labels yet, which is exactly the setting HyDE targets. No relevance labels is the zero-shot setting of the HyDE paper. Contriever alone is usable but weak; BM25 is a strong baseline but not guaranteed best. The paper's answer is to move relevance modeling into a generative LLM.

## Lesson 2: The HyDE pipeline: generate, encode, average, search

**HyDE** (Hypothetical Document Embeddings) splits retrieval into two tasks that need no relevance labels:

1. A *generative* task: an instruction-following LLM is asked to write a passage that answers the query. This is the **hypothetical document**. It is not real and may contain false details. Instruction-following means the model was fine-tuned on many written requests paired with good responses, so a plain-language instruction is enough to tell it what to write.
2. A *document-document similarity* task: the unsupervised contrastive encoder (Contriever) embeds the hypothetical document, and the search finds real corpus documents near that vector.

The paper's phrase for the second step is that the encoder's **dense bottleneck** acts as a lossy compressor: a 768-number vector cannot keep every invented name or number, so the hope is that it keeps the relevance pattern (topic, answer shape) and drops the made-up specifics. Retrieval is then *grounded*: the user gets real documents, never the generated text.

**Animation: HyDE at query time**
1. The query is wrapped in an instruction such as Please write a passage to answer the question, and sent to the LLM.
2. The LLM samples N passages (temperature 0.7 in the paper). They read like answers, with possibly invented details.
3. The same Contriever that embedded the corpus embeds each hypothetical passage, and also the query itself.
4. The N+1 vectors are averaged into one query vector. No model is trained or fine-tuned anywhere in this pipeline.
5. A normal maximum inner product search over the existing index returns real documents. The index is the same one plain Contriever would use.

$$
\hat v_q = \frac{1}{N+1}\Big[\sum_{k=1}^{N} f(\hat d_k) + f(q)\Big], \qquad \hat d_k \sim g(q, \mathrm{INST})
$$
*Equation 8 of the paper, in words: the HyDE vector is the average of N plus 1 vectors, the contrastive encoder f applied to N documents sampled (the tilde) from the language model g given the query and the instruction INST, plus f of the query. Equation 7 drops the f(q) term.*

Why an average? The paper treats the hypothetical vector as a random variable and estimates its expectation $\mathbb{E}[f(g(q,\mathrm{INST}))]$ by sampling N documents. The expectation is the average vector over every passage the model might write; the mean of N samples estimates it, the way a poll of a few people estimates an average over everyone. It assumes this distribution has a single mode (one peak: the likely passages all share one reading of the query), which means the query is not ambiguous; ambiguous queries are explicitly left to future work. Adding $f(q)$ treats the query itself as one more hypothesis.

What goes wrong when there are two peaks? Take a query with two readings and a 2-number toy where reading A is the vector (1, 0) and reading B is (0, 1). Two samples take each reading, so the mean is (0.5, 0.5). A document squarely about A scores 0.5 against it, so does one about B, but a document that mixes both, (0.71, 0.71), scores 0.71 and comes first, above the documents that fully answer either one. The mean of a two-peaked sample sits in the valley between the peaks.

The more common real case is worse: every sample takes the same wrong reading, which lesson 5 shows with the query `What is Bel?`. Abe et al. (2025) also report that LLM expansion tends to favor the most popular reading of an ambiguous query and overlook the rarer ones.

The instruction changes per task, which is how HyDE adapts to new tasks with no training. From the paper's appendix and the released `promptor.py`:

- Web search: Please write a passage to answer the question
- SciFact: Please write a scientific paper passage to support/refute the claim
- ArguAna: Please write a counter argument for the passage
- FiQA: Please write a financial article passage to answer the question
- Mr.TyDi: Please write a passage in Swahili/Korean/Japanese/Bengali to answer the question in detail

The task names are retrieval benchmarks. SciFact checks scientific claims against paper abstracts. ArguAna asks for the best counterargument to an argument. FiQA answers financial opinion questions from finance forum posts. Mr.TyDi (multilingual retrieval built on the questions of TyDi QA, whose name is short for typologically diverse question answering: its languages were picked to differ widely in grammar and writing system) tests search in 11 languages.

**Animation: The encode step from the official repo, on the toy**
1. The official code puts the query first, then the hypothetical documents. Here N = 3 toy passages from the next lesson.
2. Each hypothetical passage goes through the same encoder that embedded the corpus.
3. After the loop the stack is 4 vectors of 4 numbers: query, H1, H2, H3.
4. Element-wise mean over the 4 rows. This is the HyDE query vector; note its length is about 0.91, not 1.
5. Reshaped to 1 x d and handed to the searcher, which runs inner product search over the corpus index.

In the released code, the generator samples `n=8` passages with `max_tokens=512` (at most 512 generated tokens), `temperature=0.7` and a stop sequence of three newlines (generation ends when it writes three line breaks in a row), and the DL19 notebook averages the 8 passages plus the query. The paper used `text-davinci-003`, a GPT-3 instruct-series model from the family OpenAI called InstructGPT (the paper's name for it; OpenAI shut it down on 4 January 2024, so the exact generator cannot be rerun and later work swaps in newer models), and ran retrieval with the Pyserini toolkit, a Python toolkit for reproducible search experiments from Jimmy Lin's group at the University of Waterloo.

> **warn:** Common misconception: HyDE shows the user the generated passage. It does not. The hypothetical document only becomes a vector; everything returned is a real document from the corpus. Hallucinations (fluent but false details) can still hurt, but by moving the vector, not by being displayed.

**Quiz:** In HyDE, which component is trained or fine-tuned for the target task?
A. The Contriever encoder is fine-tuned on the generated passages
B. Nothing: both the LLM and the encoder are used as-is, only the instruction changes per task
C. The LLM is fine-tuned to write passages for the corpus
D. A small adapter maps query vectors to document vectors

*Answer:* B. Nothing: both the LLM and the encoder are used as-is, only the instruction changes per task. The paper states that no model is trained in HyDE. The only supervision anywhere is the instruction tuning the LLM already received. Adapting to SciFact or FiQA means writing a different instruction.

**Quiz:** Your corpus index was built with Contriever. A colleague proposes embedding the hypothetical documents with a different, stronger embedding model to save effort. What goes wrong?
A. Nothing, any embedding model works with any index
B. Only latency increases
C. The LLM must then be retrained
D. The vector lands in a different embedding space, so inner products with the indexed Contriever vectors are meaningless

*Answer:* D. The vector lands in a different embedding space, so inner products with the indexed Contriever vectors are meaningless. HyDE relies on document-document similarity inside one space. The hypothetical passage must be encoded by the same encoder f that encoded the corpus, otherwise the averaged vector and the index vectors are not comparable.

## Lesson 3: Worked toy: how averaging fake answers changes the ranking

Back to the wisdom tooth query. Suppose the LLM samples N = 3 hypothetical passages, in the spirit of the paper's Figure 1:

- H1: It usually takes between 30 minutes and two hours to remove a wisdom tooth...
- H2: Removing a wisdom tooth is usually quick, often 20 to 45 minutes...
- H3: a passage with invented specifics (a named surgeon, three roots, a 45 minute slot) that drifts toward recovery details.

All three are shaped like answers, so their *question* value is near 0.

**Animation: Query, hypothetical documents, their average, and the corpus**
1. Hypothetical documents H1 to H3 put most weight on dental and duration, like the real answers D1 and D2, and almost none on question phrasing.
2. The HyDE vector is the mean of query, H1, H2, H3. The query's question value 0.74 is diluted to 0.20, because it is now one vote out of four.
3. Compare the mean with D1 and D3. It now points toward the real answer D1 rather than the FAQ D3.

**Predict:** H3 on its own ranks D2 (recovery) first, because its invented details lean toward recovery. After averaging H1, H2, H3 and the query, which document is first?

*Answer:* D1, with 0.89 against 0.87 for D2. H1 and H2 both rank D1 first, and their errors differ from H3's, so the average lands near what the samples agree on. This is the paper's expectation estimate at work: sampling several documents and averaging reduces the effect of any one sample's invented details.

**Animation: Toy scores per query vector (inner product)**
1. Raw query: FAQ D3 first (0.91), the true answer D1 second (0.60).
2. H1 alone: D1 0.99 first, D3 drops to last at 0.32. One fake answer already fixes the shape mismatch.
3. H3 alone (hallucinated specifics): D2 1.00 edges out D1 0.99. A single sample's invented details can reorder the top.
4. HyDE mean of H1, H2, H3 and the query: D1 0.89, D2 0.87, D5 0.82, D4 0.70, D3 0.47. The real answer is first and the FAQ is last.

Notice the mean vector has length about 0.91, and the official code does not renormalize it. That does not matter for ranking: multiplying the query vector by any positive constant multiplies every document's inner product by the same constant, so the order is unchanged. Scaling the toy mean by 2.5 gives D1 to D5 scores of 2.23, 2.17, 1.17, 1.75, 2.06: the same ranking as before.

$$
\langle c\,\hat v_q, v_d\rangle = c\,\langle \hat v_q, v_d\rangle \quad (c>0) \;\Rightarrow\; \text{same ranking}
$$
*In words: scaling the query vector v hat sub q by any c greater than 0 multiplies its inner product with every document vector v sub d by c, so the ranking stays the same. Normalizing is optional for ranking, but it changes raw scores you might threshold on.*

How many samples are enough? A simple model: each hypothetical embedding equals the ideal relevance direction $u$ (length 1), plus a shared bias $b$ that every sample repeats (for example a misreading of the query), plus independent noise whose total size is $s$ (in squared length). Averaging N samples shrinks the independent noise to $s/N$ but leaves the shared bias untouched. Why $s/N$: the mean is the sum divided by N. Independent noises add up in squared length, so N of them total $N s$, and dividing a vector by N divides its squared length by $N^2$, leaving $s/N$.

Now the cosine. The mean is $u$ plus $b$ plus noise of squared length $s/N$. The bias is assumed at right angles to $u$, and in high dimension random noise is almost at right angles to any fixed direction, so the inner product of the mean with $u$ is about 1. Squared lengths of parts at right angles add, as in Pythagoras, so the mean's squared length is $1 + b^2 + s/N$. Cosine is the inner product divided by both lengths, and $u$ has length 1, so the cosine is 1 over the square root of that sum. As N grows, $s/N$ goes to 0, but the $b^2$ term stays: the cosine can never pass $1/\sqrt{1+b^2}$.

$$
\cos(\bar v, u) \approx \frac{1}{\sqrt{1 + b^2 + s/N}}
$$
*Here v bar is the mean of the N samples. Bias orthogonal to u, noise isotropic (the same size in every direction). A Monte Carlo test (random trials) in 400 dimensions with s=1 and b=0.3 matched it: 0.693 vs 0.692 at N=1, 0.907 vs 0.907 at N=8.*

**Animation: Averaging N samples: noise shrinks, shared bias stays**
1. s = 1, b = 0.3: cosine rises from 0.69 at N=1 to 0.91 at N=8, and can never pass 0.96 however many samples you draw.
2. Noisier samples (s = 4) need many more draws: N=8 reaches only 0.79 with b = 0.3. Returns diminish like 1/N in the noise term.
3. A large shared bias (b = 0.8): the ceiling drops to 0.78. If the LLM misreads the query every time, more samples do not help.

> **key:** Averaging fixes errors that differ from sample to sample. It cannot fix an error every sample shares, such as the LLM misunderstanding an ambiguous or unfamiliar query. That is the root of HyDE's main failure mode in lesson 5.

**Quiz:** You normalize the HyDE mean vector to length 1 before searching an inner-product index. What happens to the top-10 results?
A. They stay the same; only the score values change
B. They change, because longer vectors favor longer documents
C. They improve, because cosine is always better than inner product
D. They get worse, because the query contribution is removed

*Answer:* A. They stay the same; only the score values change. Dividing the query vector by its positive length scales every document's score by the same factor, so the ordering is identical. Document vectors are untouched, so this is not the same as switching the whole index from inner product to cosine.

**Quiz:** In the simple model with s = 1 and b = 0.3, going from N = 8 to N = 16 samples moves the cosine from about 0.91 to about 0.93. What does this suggest?
A. Always use N = 16
B. Shared bias is the main error, so prompt changes cannot help
C. Most of the remaining gap is the shared bias, so doubling generation cost buys little
D. Averaging hurts beyond N = 8

*Answer:* C. Most of the remaining gap is the shared bias, so doubling generation cost buys little. The ceiling is 1 over the square root of 1.09, about 0.96. Past N = 8 the independent noise is already small, so extra samples cost tokens for a small gain. Reducing the shared bias (a clearer instruction, keeping the query in the average) is the better lever.

## Lesson 4: What HyDE achieves, and how query2doc differs

The paper compares HyDE with plain Contriever (same encoder, same index; only the query vector differs), with BM25, and, as references, with retrievers fine-tuned on MS MARCO relevance labels: DPR (dense passage retrieval, from the prerequisite course), ANCE and ContrieverFT (the paper calls ContrieverFT an empirical upper bound). TREC DL19 and DL20 are web search query sets over MS MARCO passages, so the fine-tuned models are in-domain there. ANCE (approximate nearest neighbor negative contrastive learning) trains with hard negatives: wrong passages the model itself currently ranks high, found by searching an approximate nearest neighbor index of the whole corpus. DL20 is the 2020 edition of the track, with 54 new judged queries. Besides nDCG@10 the paper reports **recall@1k**: of all the passages judged relevant for a query, the share that appear anywhere in the top 1000 results. It measures whether a first stage finds the right documents at all, before anything reorders them.

**Animation: TREC DL web search, HyDE paper Table 1**
1. DL19 nDCG@10. HyDE lifts Contriever from 44.5 to 61.3, past BM25 (50.6) and close to ContrieverFT (62.1), with no labels.
2. DL19 recall@1k. HyDE has the highest value of all six systems, 88.0, above every fine-tuned model.
3. DL20 nDCG@10. HyDE 57.9 against 42.1 for Contriever, but here it trails the fine-tuned models (63.2 to 65.3). Recall@1k is similar to ContrieverFT (84.4 vs 85.8).

Next come six low-resource tasks from BEIR, the zero-shot benchmark from the prerequisite course: SciFact, ArguAna and FiQA from lesson 2, plus TREC-COVID (COVID-19 questions over scientific papers), DBPedia (finding entities such as people or places in DBpedia, a database extracted from Wikipedia) and TREC-NEWS (finding background articles for a news story).

**Animation: BEIR low-resource tasks, nDCG@10 (HyDE paper Table 2)**
1. Plain Contriever. Note TREC-COVID at 27.3, less than half of BM25's 59.5.
2. BM25 for reference.
3. HyDE improves Contriever on all six and beats BM25 on all but TREC-COVID, where it trails by 0.2 (59.3 vs 59.5). ContrieverFT is still ahead on FiQA (32.9), DBPedia (41.3) and, narrowly, TREC-COVID (59.6).

**Multilingual.** Mr.TyDi is scored with MRR@100: each query earns 1 divided by the rank of its first relevant result in the top 100 (0 if none), and the mean of these reciprocal ranks over all queries, times 100, is the score. On Mr.TyDi, HyDE with multilingual mContriever and an instruction asking for a passage in Swahili, Korean, Japanese or Bengali improves mContriever in every language: Swahili 38.3 to 41.7, Korean 22.3 to 30.6, Japanese 19.5 to 30.7, Bengali 35.3 to 41.3. The gap to the fine-tuned mContrieverFT stays visible (Swahili 51.2), and on Bengali HyDE is slightly below BM25 (41.3 vs 41.8). The authors suggest these languages are under-trained in both the encoder and the LLM.

The paper's Table 4 swaps the generator while keeping the encoder fixed: Flan-T5 with 11 billion parameters, a 52-billion-parameter model from the company Cohere (experimental when the paper was written), and InstructGPT with 175 billion. T5 (Text-to-Text Transfer Transformer) is Google's 2019 model that treats every task as text in, text out; Flan-T5 is T5 further fine-tuned on a large collection of tasks written as instructions (Flan stands for Finetuned Language Net).

**Animation: Generator size matters (HyDE paper Table 4, DL19 nDCG@10)**
1. Every generator helps unsupervised Contriever, and larger ones help more: 48.9, 53.8, 61.3 against 44.5. The two fine-tuned bars fill in next.
2. With the fine-tuned encoder, HyDE using InstructGPT still adds 5.3 points on DL19 (62.1 to 67.4). The paper reports smaller LMs can slightly hurt a fine-tuned encoder (Flan-T5: 60.2).

**query2doc** (Wang, Yang and Wei, 2023) uses the same idea, an LLM writes a pseudo-document for the query, but combines it differently:

- It *concatenates text* rather than averaging vectors. For BM25 the query is repeated n = 5 times then joined to the pseudo-document, so the short query is not drowned out. For dense retrievers it is the query, a [SEP] token (the separator token that BERT-style encoders use to mark where one text segment ends and the next begins), then the pseudo-document, and the dense models are fine-tuned on that input.
- It uses few-shot prompting: 4 labeled (query, passage) examples from MS MARCO in the prompt, so it is not label-free in the strict HyDE sense.

On DL19, BM25 + query2doc reaches nDCG@10 66.2, against 51.2 for BM25 and 61.3 for HyDE (query2doc paper Table 1). Its ablation (rerunning with one part removed at a time) also shows why keeping the query matters: query only 51.2, pseudo-document only 48.7, both together 66.2. Using the generated text alone can be worse than not expanding at all.

> **tip:** Same ingredient, different plumbing. HyDE: vector space, averaging, unsupervised dense encoder, zero-shot instruction. query2doc: text space, concatenation with the query repeated, works with BM25 or fine-tuned dense models, few-shot prompt. Both pay one LLM generation per query.

**Other formats for the generated text.** HyDE and query2doc both ask for a passage. Jagerman et al. (2023) compared prompt formats for expanding BM25 queries with Google's instruction-tuned Flan models: a passage (Q2D), a list of keywords (Q2E), and a chain-of-thought prompt (CoT) that asks the model to give its rationale before answering. Each also came in a /PRF version (pseudo-relevance feedback: treat the top results of a first search as if they were relevant) with the top 3 retrieved documents in the prompt, and ZS marks a zero-shot version with no examples. With Flan-UL2 (20 billion parameters) on MS MARCO passage dev, CoT gave the best recall@1K and CoT/PRF the best nDCG@10. On BEIR the best average recall@1K was Q2D/PRF (75.23), with CoT a close second (75.08).

**Animation: Prompt formats for BM25 expansion (Jagerman et al. Table 1)**
1. MS MARCO passage dev, Flan-UL2, nDCG@10: CoT/PRF 26.89 and CoT 24.85 against 23.44 for BM25. The zero-shot passage prompt Q2D/ZS falls below BM25, to 19.54.
2. Recall@1K on the same run: CoT is highest at 90.61 against 87.82 for BM25. Adding retrieved documents (CoT/PRF) helps the top ranks more than recall.

The separate course *Query expansion: synonyms, feedback and LLM rewrites* (not a prerequisite here) covers these prompts and their model-size limits in full. What matters here is the plumbing. A generated passage can enter a search stack in two ways:

- **As text** (query2doc, Jagerman et al.): append it to the query string. Any retriever that reads text can use it: BM25 counts its words, a dense model embeds the joined string.
- **As vectors** (HyDE proper): embed each passage on its own and average with the query vector. This only exists inside a dense retriever.

A hybrid stack, which runs BM25 and a dense retriever and fuses their ranked lists (introduced in the prerequisite course's lesson on hybrid search and re-ranking, and covered in depth in the separate course *Hybrid search: fusing BM25 and dense retrieval*), can use the same passage both ways: expanded text on the BM25 side, an averaged vector on the dense side.

**Quiz:** Your hybrid stack runs BM25 and a dense encoder and fuses the two ranked lists. You can afford one generated passage per query. How should each side use it?
A. Send only the passage to both sides, since it is longer and richer than the query
B. BM25 gets the query repeated plus the passage as text; the dense side averages the passage vector with the query vector
C. Only the dense side can use it; BM25 cannot benefit from generated text
D. Average the BM25 scores of the query and of the passage, and skip the dense side

*Answer:* B. BM25 gets the query repeated plus the passage as text; the dense side averages the passage vector with the query vector. Text fusion is how query2doc helps BM25 (66.2 against 51.2 on DL19), and vector averaging is HyDE's form for a dense encoder. Dropping the query loses the user's exact words: query2doc's passage-only ablation scored 48.7, below plain BM25.

**Quiz:** On TREC DL19, HyDE has lower nDCG@10 than ANCE (61.3 vs 64.5) but higher recall@1k (88.0 vs 75.5). What is the most reasonable reading?
A. HyDE is broken on precision
B. HyDE finds more of the relevant documents somewhere in the top 1000, while ANCE orders its top 10 better; a reranker on HyDE's candidates could exploit that
C. Recall@1k is meaningless for web search
D. ANCE uses more labels, so its recall should be higher

*Answer:* B. HyDE finds more of the relevant documents somewhere in the top 1000, while ANCE orders its top 10 better; a reranker on HyDE's candidates could exploit that. The paper notes ANCE's better nDCG@10 but lower recall, suggesting bias toward a subset of queries or documents. High recall makes HyDE a good first-stage candidate generator; precision at the top can come from a reranker.

**Quiz:** You add query2doc-style expansion to BM25 but send only the generated passage as the query, dropping the original words. Based on the query2doc ablation, what do you expect on DL19?
A. About 66, the full gain
B. No change from BM25
C. A large gain, since the passage contains more terms
D. Roughly 48.7, slightly below plain BM25 at 51.2

*Answer:* D. Roughly 48.7, slightly below plain BM25 at 51.2. The ablation reports 48.7 with the pseudo-document only, 51.2 with the query only, and 66.2 with both. The query and the generated passage are complementary; the generated text alone loses the user's exact words.

## Lesson 5: Latency, cost, and when HyDE hurts

HyDE puts an LLM generation in front of every search. Plain dense retrieval is one short embedding plus an index lookup, typically milliseconds. Generation is autoregressive: one token at a time. Each new token needs a full pass through the model and depends on the tokens before it, so a 150-token passage is 150 passes in a row. The query2doc paper reports its LLM call at over 2000 ms per query (hard to measure precisely, it notes), against 16 ms for a plain BM25 index search; the longer expanded query also slowed the index search to 177 ms.

To reason about N, use a stated model (illustrative numbers, not measurements): time to first token (the wait before the first output token arrives: network, queueing and reading the prompt) 0.4 s, decoding 40 tokens per second per sequence, 150-token passages, 0.03 s to embed N+1 texts in one batch, 0.01 s for the index search. One passage then takes $0.4 + 150/40 = 4.15$ s: 0.4 s of waiting plus 150 tokens at 40 per second, which is 3.75 s of decoding.

**Animation: Where the time goes (simplified latency model)**
1. Plain dense retrieval: embed the query (0.02 s) and search (0.01 s). Total 0.03 s, too thin to see at this scale.
2. HyDE with N=1: the generation dominates. Total 4.19 s, over 100 times the plain path.
3. N=3 as three sequential calls: 12.49 s. Each extra sample adds a full generation.
4. N=3 sampled in parallel (one request with n=3, as the official generator does, or concurrent calls): back to 4.19 s of wall time, but still 3 times the generated tokens.

**Animation: Latency vs N under the simplified model**
1. Defaults: sequential N=8 takes 33.24 s, parallel 4.19 s. Output tokens, and so generation cost, grow as N x L either way: 1200 tokens at N=8.
2. A fast small model (200 tokens/s) shrinks one passage to 1.15 s. Shorter passages and faster decoding are the main latency levers.
3. The repo's max_tokens=512 at 40 tokens/s: one passage can take up to 13.20 s, and the sequential curve leaves the chart after N = 5 (N = 8 would take 105.64 s). Capping length is a real latency control.

Cost follows the same count. Each query writes N passages of L tokens, so N times L output tokens. A thousand queries write 1000 N L tokens, and at a price of p dollars per million tokens that costs 1000 N L p divided by one million, which simplifies to N L p over 1000.

$$
\text{output tokens per query} = N \times L, \qquad \text{cost per 1000 queries} = \frac{N L p}{1000}
$$
*p is the price in USD per million output tokens. With N=8, L=150 and p=2 that is USD 2.40 per 1000 queries before input tokens; N=1 is USD 0.30. Plug in your provider's current price.*

Measured numbers point the same way. Wang et al. (2024) ran HyDE with GPT-3.5-turbo-instruct over LLM-Embedder (a supervised embedding model from BAAI, the Beijing Academy of Artificial Intelligence, fine-tuned with labels to fetch documents for LLMs) on DL19: nDCG@10 went from 70.20 to 75.44 with one passage plus the query, and 75.12 with eight passages plus the query, while the reported per-query latency roughly doubled (7.21 to 14.15). Their full retrieval-augmented generation (RAG) pipeline, which retrieves documents and then has an LLM answer from them, averaged 11.58 s per query with HyDE retrieval against 1.44 s with plain retrieval.

**Failure 1: ambiguous or unfamiliar queries.** LlamaIndex, an open-source Python framework for connecting large language models to your own documents, has a HyDE example that indexes one essay by Paul Graham, a programmer and essayist, and asks `What is Bel?`. Without HyDE the answer is right: Bel is a Lisp (a member of the Lisp family of programming languages) that Graham wrote, using Arc, an earlier Lisp he designed with Robert Morris; the essay also covers Viaweb, the startup he co-founded with Morris. With HyDE (one passage plus the original query, the default) the LLM writes about Bel, an ancient Semitic god, and retrieval returns unrelated chunks. Every sample shares that misreading, so averaging cannot remove it. Lesson 7 shows two fixes that put corpus text in front of the LLM, and one that moves generation to index time.

**Animation: Toy: the Bel query (programming vs mythology)**
1. Raw query: the right chunk C1 wins with 0.84; the query vector leans on the name Bel and programming.
2. Hypothetical passage about a mythological god: it matches the culture/art chunk C3 (0.94), not C1 (0.20).
3. Mean of passage and query, as LlamaIndex does by default: C3 0.58 still beats C1 0.52. Keeping the query shrinks the gap from 0.74 to 0.06 but does not close it.

**Animation: How much weight must the raw query get?**
1. Equal weights give the query w = 1/(N+1). In the wisdom tooth toy HyDE helps for any w below 0.68; in the Bel toy the right chunk needs w above 0.54. More samples lower w and make the Bel case worse.

**Failure 2: biased open-ended queries.** The same LlamaIndex page shows `What would the author say about art vs. engineering?` drifting toward the stance the hypothetical passage took. Abe et al. (2025) study LLM query expansion generally (including query2doc-style answer generation) and find it can significantly degrade retrieval when the LLM lacks knowledge of the query, and that recall gains shrink for highly ambiguous queries.

**Failure 3: strong retrievers.** Weller et al. (2023) tested 11 expansion methods across 24 retrievers and 12 datasets and found a strong negative correlation between a retriever's base score and its gain from expansion. MonoT5-3B, the strongest model in the chart below, is a reranker: a cross-encoder built on Google's T5 model with 3 billion parameters that reads the query and one document together and scores their relevance (mono because it scores one document at a time). Their setting reranks BM25's top 100 with the generated text added to the query (gpt-3.5-turbo), not HyDE's vector averaging, but the lesson transfers: extra generated text adds noise that blurs the top ranks.

**Animation: HyDE-style expansion vs retriever strength (Weller et al. Tables 3, 4)**
1. TREC DL19 nDCG@10: weak DPR gains 18.8 (38.4 to 57.2), ContrieverFT gains 9.3, the strong MonoT5-3B reranker loses 4.0 (71.7 to 67.7).
2. FiQA (finance, domain shift): DPR +3.6, ContrieverFT -0.3, MonoT5-3B -14.7 (45.9 to 31.2).

This does not contradict lesson 4, where HyDE lifted the fine-tuned ContrieverFT from 62.1 to 67.4 on DL19. Weller et al. found the same direction for ContrieverFT on DL19 (+9.3 with text expansion). The rule is a correlation with base strength, not a switch: mid-strength bi-encoders around 62 still gain on in-domain web queries, while the losses show up for the strongest model (a cross-encoder reranker near 72) and under domain shift, where even ContrieverFT slipped on FiQA (29.6 to 29.3). The two settings also differ: HyDE averages vectors for a dense encoder, while Weller et al.'s chart adds text to the query a reranker reads.

**In frameworks.** LlamaIndex's `HyDEQueryTransform(include_original=True)` generates one passage (a code comment marks multiple passages as a TODO), keeps the original query string, and the retriever averages their embeddings with `mean_agg`. LangChain, another open-source framework for building large language model applications, offers `HypotheticalDocumentEmbedder.from_llm(llm, base_embeddings, prompt_key="web_search")`, which ships the paper's prompts, embeds the generated text with `embed_documents` and averages; it does not add the query embedding, so add it yourself if you want equation 8.

```
import numpy as np
from langchain_classic.chains.hyde.base import HypotheticalDocumentEmbedder

hyde = HypotheticalDocumentEmbedder.from_llm(llm, base_embeddings, prompt_key="web_search")

def hyde_query_vector(query, w):
    # w is the weight of the raw query vector.
    # Equation 8 with N passages is w = 1/(N+1); Equation 7 is w = 0.
    v_hyp = np.array(hyde.embed_query(query))           # mean of generated passages only (w = 0)
    v_q = np.array(base_embeddings.embed_query(query))  # the query itself
    return w * v_q + (1 - w) * v_hyp

# Pick w on a small labelled set: try w in 0, 0.1, ..., 1 and keep the best mean nDCG@10.
```
*Not run here: setting the query weight w yourself around LangChain's HyDE embedder. The weight formula is the same one the plot above sweeps.*

In formula form the knob is $v = w\,f(q) + (1-w)\,\frac{1}{N}\sum_k f(\hat d_k)$. LangChain's `embed_query` returns only the mean of the generated passages, so its default is $w = 0$. LlamaIndex has no weight parameter: `include_original=True` with its one passage gives $w = 1/2$, `include_original=False` gives $w = 0$, and any other weight means combining the embeddings yourself. Choose w on a small labelled set of your own queries, not by intuition; the next lesson sweeps it on a real benchmark.

> **key:** Use HyDE where its strength is real: no labels, a weak or unsupervised encoder, domain or format shift, and a latency budget of seconds. Keep the query in the average, cap passage length, sample in parallel, and route by query type. The paper itself suggests serving HyDE early, then shifting traffic to a supervised retriever as logs grow, keeping HyDE for rare and emerging queries.

**Quiz:** A support search box must answer in 300 ms at p99 (the 99th percentile: 99 of every 100 requests must finish within 300 ms). Which HyDE plan is realistic?
A. HyDE with N=8 sequential calls
B. HyDE with N=8 parallel samples
C. Do not run HyDE on the request path; use it offline or only for a slow fallback path, and serve plain or hybrid retrieval online
D. Keep HyDE but drop the embedding step

*Answer:* C. Do not run HyDE on the request path; use it offline or only for a slow fallback path, and serve plain or hybrid retrieval online. Even one generation is seconds in the measurements cited (over 2000 ms per LLM call in query2doc; HyDE pushed a full RAG pipeline from 1.44 s to 11.58 s per query). Parallel sampling bounds wall time to one generation, which still breaks 300 ms. HyDE fits batch or asynchronous paths, not this budget.

**Quiz:** Users of an internal tool type short product code names that the LLM has never seen. HyDE with N=8 is underperforming plain dense retrieval. What is the best first change?
A. Give the raw query far more weight, or skip HyDE for these queries: every sample shares the same misreading, so averaging cannot fix it
B. Raise N to 32 so the noise averages out
C. Raise the temperature for more diverse passages
D. Switch the encoder for the hypothetical passages only

*Answer:* A. Give the raw query far more weight, or skip HyDE for these queries: every sample shares the same misreading, so averaging cannot fix it. Unfamiliar names produce a shared bias, which more samples cannot remove (lesson 3), and N=8 even shrinks the query's weight to 1/9. Routing these queries to plain or lexical retrieval, or weighting the query up, addresses the cause. Switching encoders breaks the shared embedding space. Lesson 7 adds a better fix: show the LLM corpus text first.

**Quiz:** Your stack already uses a strong cross-encoder reranker that scores 72 nDCG@10 on your eval. A teammate wants to add generated passages to the reranker's query. Based on Weller et al., what should you expect and do?
A. A guaranteed gain, as on DPR
B. Likely no gain or a loss; measure on your own eval before shipping, and consider expansions only for the first stage or for shifted domains
C. No effect either way
D. A gain only if N is at least 8

*Answer:* B. Likely no gain or a loss; measure on your own eval before shipping, and consider expansions only for the first stage or for shifted domains. Weller et al. found strong models are generally harmed: MonoT5-3B lost 4.0 on DL19 and 14.7 on FiQA. Expansion tends to help weaker models or large format shifts, so it must be evaluated, not assumed.

## Lesson 6: Build HyDE and measure it on SciFact

Toys and paper tables only go so far. In this lesson we build HyDE end to end on SciFact and measure it, so every number below comes from our own run. SciFact (from lesson 2) has 5,183 paper abstracts and 300 test claims, each with the abstracts judged to support or refute it. The plan: embed the corpus with Contriever, write hypothetical abstracts for each claim, average, search, and score.

One substitution: the paper used InstructGPT through a paid API. We use **qwen3:8b**, an open 8-billion-parameter model run locally through Ollama (a local model server), with its step-by-step thinking mode turned off. The encoder is the same `facebook/contriever` checkpoint the paper used.

```
import json, numpy as np, torch
from transformers import AutoTokenizer, AutoModel
torch.set_num_threads(2)
tok = AutoTokenizer.from_pretrained("facebook/contriever")
model = AutoModel.from_pretrained("facebook/contriever").eval()

def encode(texts, bs=16):
    out = []
    with torch.inference_mode():
        for i in range(0, len(texts), bs):
            enc = tok(texts[i:i+bs], padding=True, truncation=True,
                      max_length=512, return_tensors="pt")
            h = model(**enc).last_hidden_state
            m = enc["attention_mask"].unsqueeze(-1).float()
            out.append(((h * m).sum(1) / m.sum(1)).numpy())   # mean pooling
    return np.concatenate(out)

docs = [json.loads(l) for l in open("scifact/corpus.jsonl")]
ids = [d["_id"] for d in docs]
E = encode([(d["title"] + " " + d["text"]).strip() for d in docs])  # (5183, 768)

def search(v, k=100):
    return [ids[j] for j in np.argsort(-(E @ v))[:k]]
```
*Step 1: embed the corpus with Contriever. Mean pooling (average the token vectors, ignoring padding) as the model card specifies; search is a plain inner product.*

On 2 CPU threads the corpus took 498 s to embed. Contriever alone, the query vector straight into the index, scores nDCG@10 **0.649** on the 300 test claims, matching the paper's 64.9, so the setup is right. Recall@100 (the share of relevant abstracts found in the top 100) is 0.926. For scale on the same 300 claims, BM25 with Porter stemming scores 0.677 and all-MiniLM-L6-v2 0.645, so Contriever alone sits between a small supervised model and lexical search.

```
import hashlib, json, urllib.request
INST = ("Please write a scientific paper passage to support/refute the claim.\n"
        "Claim: {}\nPassage:")
MODEL, TEMP, MAXTOK = "qwen3:8b", 0.7, 128
cache = {}   # in production: a key-value store with a TTL

def cache_key(query, k):
    norm = " ".join(query.lower().split())
    return hashlib.sha1(json.dumps([norm, INST, MODEL, k, TEMP, MAXTOK]).encode()).hexdigest()

def generate(query, k):
    key = cache_key(query, k)
    if key not in cache:
        body = {"model": MODEL, "prompt": INST.format(query), "think": False,
                "stream": False, "options": {"temperature": TEMP,
                "num_predict": MAXTOK, "seed": k}}
        req = urllib.request.Request("http://localhost:11434/api/generate",
              json.dumps(body).encode(), {"Content-Type": "application/json"})
        cache[key] = json.load(urllib.request.urlopen(req))["response"]
    return cache[key]
```
*Step 2: generate hypothetical passages with the paper's SciFact instruction, through a cache. Run against a local Ollama server.*

The cache key holds everything that changes the output: the normalized query (lowercased, spaces collapsed), the instruction, the model, the sample index k, the temperature and the length cap. Leave one out and a prompt or model change silently serves stale passages. Repeated queries then cost one lookup instead of a generation. We capped passages at 128 tokens (the official code allows 512) and drew **one** sample per claim at temperature 0.7. The official code draws 8; the 300 generations alone took about 45 minutes, so the N sweep is code for you to run, below.

**Animation: The grid loop: one HyDE vector per setting**
1. Embed the 300 claims once and the generated passages once. Every setting below reuses these vectors, so the grid costs searches, not generations. Our run has N = 1.
2. Two baselines: the raw query (Contriever alone) and the passage without the query, Equation 7.
3. Equation 8: the sum of n passage vectors plus the query, divided by n + 1. With N = 1 only n = 1 runs; generate 8 samples per claim and the same loop fills in 2, 4 and 8.
4. The weight sweep from lesson 5 made real: w is the query's share, the passages share the rest. With one passage, w = 0.5 is Equation 8.
5. Score each setting with nDCG@10 and recall@100. Searching 300 vectors against 5,183 takes well under a second; the generations were the slow part.

**Predict:** With one generated passage, does keeping the query in the average (Equation 8) beat using the passage alone (Equation 7) on SciFact, and do both beat Contriever alone?

*Answer:* Measured: Contriever alone 0.649, passage alone 0.634, passage plus query 0.679. The passage alone is slightly *worse* than no HyDE at all, while the same passage averaged with the query gains +0.030. A small local model writes passages that drift; the query vector anchors them. This is query2doc's ablation (passage only below plain BM25) again, in vector space.

**Animation: Our SciFact run: HyDE with qwen3:8b and Contriever**
1. nDCG@10 on 300 test claims. One passage plus the query: 0.679 against 0.649. In the paper, HyDE with InstructGPT (8 samples in the official code) lifted Contriever from 64.9 to 69.1.
2. Recall@100: 0.926 for Contriever, 0.959 with one passage plus the query. Recall is already high on SciFact, so most of the change is in how the top 10 are ordered.

**Animation: Query weight w with one passage (measured)**
1. nDCG@10 by query weight. The best here is w = 0.5 (0.6795), a near tie with w = 0.4 (0.6793); w = 0 (passage only, LangChain's default) gives 0.634 and w = 1 is Contriever alone. Picked on the test set itself, so treat the best w as optimistic.

A mean hides who pays. Against Contriever alone, one passage plus the query improved 61 claims, hurt 43 and left 196 unchanged. The mean difference is +0.030 with a standard error of 0.013 (the spread of the per-claim differences divided by the square root of 300), so it is 2.4 standard errors from zero.

The worst loss was claim 644, *Insulin increases risk of severe kidney failure.*: nDCG@10 fell from 1.00 to 0.00. The generated passage argued the opposite, that insulin may protect the kidneys, and drifted toward abstracts about protective effects. The biggest wins were claims where Contriever scored 0 and HyDE put the right abstract first, such as *Albendazole is used to treat lymphatic filariasis.*

> **warn:** Do not ship on the mean alone. Keep the per-query table, read the passages behind the biggest losses, and check whether they share a cause (a misread abbreviation, an invented mechanism). That is how the failure modes of lesson 5 show up in your own data.

What about more samples? We did not run N > 1, so we do not know what it buys here. Two other sources say: the noise-versus-bias model of lesson 3 predicts that each extra sample removes less error than the one before, and Wang et al. (2024), from lesson 5, measured N = 8 against N = 1 on DL19 and found no gain (75.12 against 75.44) at roughly twice the latency. Generate 8 samples per claim, rerun the loop, and look at both the mean and the per-claim differences before paying for them.

Cost in this run (the model on an integrated GPU shared with other jobs): each passage took 9.0 s on average and wrote 128 output tokens (every one of the 300 hit the 128-token cap), against milliseconds for the search. To score against labels in a library rather than by hand, BEIR's `EvaluateRetrieval` and ranx (a fast Python ranking-evaluation library) both compute nDCG@10 and recall@100 from a run (a dictionary of document scores per query) and the qrels (the relevance labels per query).

**Quiz:** On your own eval set, N=8 beats N=1 by 0.3 nDCG@10 points (0.003) at 8 times the generated tokens, with a standard error of the difference around 0.008. What do you ship?
A. N=8, since any gain is worth having
B. N=1 (or N=2), since the difference is well inside the noise and the tokens and latency cost 8 times as much
C. N=16, since the trend is upward
D. Neither; drop HyDE because the gain is small

*Answer:* B. N=1 (or N=2), since the difference is well inside the noise and the tokens and latency cost 8 times as much. 0.003 is under half a standard error: indistinguishable from zero on this set. The cost is certain, the gain is not. Dropping HyDE entirely ignores the N=1 versus no-HyDE comparison, which is the one that matters.

**Quiz:** A teammate builds the cache key from the raw query string only. Next week they change the instruction to ask for shorter passages. What happens?
A. Repeated queries keep returning passages written under the old instruction, so the new prompt only affects new queries and the eval mixes the two
B. Nothing; the cache keeps working correctly
C. The cache misses every query and becomes useless
D. The embedding model must be retrained

*Answer:* A. Repeated queries keep returning passages written under the old instruction, so the new prompt only affects new queries and the eval mixes the two. The instruction, model, temperature, length cap and sample index all change the output, so they belong in the key. Normalizing the query (case, whitespace) is what lets repeated queries hit.

## Lesson 7: Grounded HyDE: corpus text in the prompt, or questions at index time

Back to `What is Bel?` from lesson 5. The LLM did not see Paul Graham's essay in its prompt, so it wrote about a god, and every sample made the same mistake. Now change one thing: before asking the LLM, run a plain search and paste the top two chunks into the prompt. Both come from parts of the essay about Graham's programming work, so the model sees that in *this* corpus Bel is a Lisp, and writes about that.

That is the whole idea of **grounded** generation: the hypothetical document is steered by real corpus text. This lesson covers two published versions, then the opposite move, which takes the LLM off the query path entirely.

**Animation: Three places to put the LLM**
1. Plain HyDE: the query goes straight to the LLM, which knows only what it learned in training. One generation per query, no corpus in the prompt.
2. Retrieve, then generate (LameR, CSQE): a cheap first search fetches top chunks, which go into the prompt. The passages now imitate the corpus. Cost: one extra search and a longer prompt.
3. Index time (hypothetical questions, doc2query): the LLM runs once per chunk, offline. At query time there is only an embedding and a search, the same cost as plain dense retrieval.

**LameR** (Shen et al., 2023; the name is short for language model as retriever) first runs BM25 on the query and takes the top M = 10 candidates, each cut to 128 tokens. The prompt says: Give a question, its possible answering passages (most of these passages are wrong) enumerated as 1, 2, 3, and please write a correct answering passage. It samples N = 5 answers with gpt-3.5-turbo. The authors' argument is that the candidates help even when they are wrong: they show the model the corpus's genre, terms and answer format. If a right document is among them, the LLM acts like a reranker and summarizes it.

The final search is BM25 again, on text: the query is concatenated with each answer as q, a1, q, a2, and so on, so the query is repeated once per answer (the same balancing trick as query2doc's repetition). Their ablations: more candidates help until about M = 10; M = 1 did worse than M = 0, likely because a single wrong candidate misleads more than it informs; and 10 random passages from the whole collection still helped, since they carry the genre without hard negatives (wrong passages that look right).

**Animation: LameR vs HyDE, nDCG@10 (Shen et al. Tables 2 and 3)**
1. TREC DL19: LameR 69.1 against 61.3 for HyDE and 50.6 for BM25, with no labels. A version that feeds LameR's text to Contriever instead of BM25 reached 64.3.
2. SciFact: LameR 73.5 against 69.1 for HyDE. The largest gain in the table is TREC-COVID (75.8 against 59.3), not SciFact.
3. FiQA: LameR 25.8 trails HyDE's 27.3. The authors suspect a general LLM lacks financial knowledge; grounding is not a win everywhere (ArguAna also dropped, 46.6 to 40.2, which they blame on cutting long arguments to 128 tokens).

**Corpus-Steered Query Expansion** (CSQE; Lei et al., 2024) takes the same first step, BM25 top 10, but asks the LLM a different question: which of these documents are relevant, and which sentences make them relevant? Those sentences are meant to be copied from the corpus (in a preliminary check, 830 of 1,000 extracted sentences were identical to sentences in the retrieved documents), so they are much less prone to hallucination, though not immune: the other 170 were not exact copies. The final query concatenates the query, the extracted sentences and ordinary generated passages. If the LLM judges no document relevant, it extracts nothing.

CSQE's clearest result is on NovelEval, a test set of queries and passages published after GPT-4 was released, so the LLM cannot know the answers. Plain generated expansion hurt BM25 there (nDCG@10 68.4 down to 62.0), while CSQE raised it to 82.6. On DL19 CSQE also worked with unsupervised Contriever using HyDE's averaging, 65.6 against 61.3 for HyDE and 62.2 for plain generated expansion with the same GPT-3.5 model, so most of the gain comes from the corpus sentences, not the newer LLM.

**Predict:** Rework the Bel toy. A first pass with the raw query ranks C1 (Bel, a Lisp in Arc) and C4 (Viaweb) on top. Given both, the LLM writes a passage about Bel as a programming language. Average it with the query as before. Does C1 now beat the painting-class chunk C3, and by roughly how much?

*Answer:* Yes, by a wide margin: C1 0.91, C4 0.50, C2 0.34, C3 0.14. Before grounding, the same average ranked C3 first (0.58 to 0.52). The grounded passage alone scores C1 at 0.98 and C3 at 0.05, so the shared misreading is gone rather than diluted. Simplified: the toy assumes the first pass put the right chunk in the prompt, which LameR's oracle experiment shows matters a lot.

**Animation: Toy: the Bel query, plain vs grounded HyDE**
1. Plain HyDE (query plus the god passage), from lesson 5: C3 0.58 beats C1 0.52.
2. Grounded passage alone, written after seeing C1 and C4: C1 0.98, C4 0.69, C3 0.05.
3. Grounded passage averaged with the query: C1 0.91, C4 0.50, C2 0.34, C3 0.14. Drawn on the weight plot of lesson 5, its C1 minus C3 line (0.931 minus 0.308 w) would stay above 0 for every w.

The price is on the request path. Grounding adds one first-pass search before the LLM call (about 0.01 s in lesson 5's latency model, far smaller than generation) and a much longer prompt: LameR's 10 candidates of up to 128 tokens add up to about 1,280 input tokens per query. Input tokens are read in parallel, so they cost less time than output tokens, but they are billed.

We tried a grounded variant in the SciFact lab of the previous lesson, on every second test claim (150), with Contriever's own top 3 abstracts (90 words each) in the prompt instead of BM25's top 10. The grounded passage alone did better than the plain passage alone (0.704 against 0.668 nDCG@10), but once each was averaged with the query the two tied: 0.726 against 0.727 (a difference under 0.001, with a standard error of 0.016), both above Contriever alone at 0.678. The prompt grew from about 54 to 491 input tokens.

Why no gain here, when LameR gained 4.4 points on SciFact? A likely reason: our grounding came from the same encoder that does the final search, so it may add little the query vector did not already find; LameR grounds with BM25, a different view of the corpus, uses 10 candidates and 5 samples, and searches with BM25 on text. SciFact claims are also rarely ambiguous, so the shared-misreading failure grounding targets is uncommon. Grounding pays where the LLM misreads queries, which is what you should measure on your own traffic.

**Moving the LLM to index time.** The mirror image of HyDE writes hypothetical *questions* for each chunk once, offline, and indexes them, so a short query is matched against question-shaped text. LlamaIndex's `QuestionsAnsweredExtractor` asks an LLM for questions a chunk can answer (5 by default) and stores them as one metadata string on the chunk; its Recursive Retriever example embeds that string as a small node that points back to its parent chunk; LangChain's `MultiVectorRetriever` does the same bookkeeping, searching the small texts and returning the parent documents by a `doc_id` key. doc2query, which the prerequisite course used to write synthetic training queries, is the trained, lexical version: a sequence-to-sequence model writes queries that are appended to the document before BM25 indexing (the separate course *Query expansion: synonyms, feedback and LLM rewrites*, not a prerequisite of this one, measures it on SciFact).

Index-time generation hallucinates too. **Doc2Query--** (Gospodinov, MacAvaney and Macdonald, 2023) scores every generated query against its own passage with a relevance model and keeps only the top share. On MS MARCO with 80 queries per passage, keeping the top 30% by an ELECTRA cross-encoder (a reranker built on ELECTRA, a BERT-style encoder from Google) raised RR@10 (reciprocal rank of the first relevant result, cut at 10) on dev from 0.279 to 0.323, shrank the index from 1.41 to 0.95 GB and mean query time from 30 to 23 ms. Fewer, better questions beat more questions.

**Animation: Where the LLM tokens land (stated model, illustrative)**
1. Simplified model: 1 million chunks, about 350 input tokens per chunk prompt (chunk plus instruction), 5 questions of 20 tokens each per chunk, 1 million queries a day with 40-token prompts, 150-token passages, USD 2 per million output and USD 0.5 per million input tokens. Index time: 100M output and 350M input tokens, once.
2. Query-time HyDE pays every day: USD 320 for N=1, 1,220 for N=4. Grounding with 10 chunks of 128 tokens adds 1.28 billion input tokens a day (USD 960 in total). Index time costs about one day of N=1 traffic, then only new chunks.

Index time has its own costs. Storing a chunk vector plus 5 question vectors, one per question as a MultiVectorRetriever setup can do, makes the index 6 times larger (in the stated model, 18.4 GB instead of 3.1 GB of 768-dimensional float32 vectors); LlamaIndex's one-string-per-chunk node only doubles it. Every new or edited chunk needs its questions regenerated. And the questions are written without knowing the user's query, so an unusual query can still miss; query-time HyDE adapts to each query.

> **key:** Unfamiliar or ambiguous queries share one misreading, which averaging cannot fix. Grounding fixes it by showing the LLM the corpus (one extra search, longer prompts, still an LLM call per query). Index-time questions remove the per-query LLM call entirely, at the price of a bigger index and regeneration when chunks change.

**Quiz:** A documentation search has a fixed corpus that changes monthly, 2 million queries a day, and a 200 ms p99 latency budget. Users type short questions. Which variant fits?
A. Plain HyDE with N=1, sampled in parallel
B. LameR-style grounding, since it beats HyDE on DL19
C. Index-time hypothetical questions per chunk, filtered Doc2Query-- style, with plain dense or hybrid search at query time
D. HyDE with N=8 and a cache keyed by the query

*Answer:* C. Index-time hypothetical questions per chunk, filtered Doc2Query-- style, with plain dense or hybrid search at query time. Any per-query LLM call takes seconds in the measurements cited, so plain or grounded HyDE breaks 200 ms; a cache only helps repeated queries. A fixed corpus makes offline generation cheap to amortize, and the query path stays one embedding plus a search. Filtering the generated questions keeps the index smaller and the hits cleaner.

**Quiz:** In LameR's ablation, prompting with only the single top BM25 candidate (M = 1) did worse than giving no candidates at all (M = 0). What is the most plausible reason?
A. The prompt exceeded the model's context window
B. BM25 scores are not normalized, so one candidate gets too much weight
C. With M = 1 the query is no longer repeated in the final BM25 query
D. A single candidate is often wrong, and one wrong passage steers the LLM more than it informs; with 10, the model can compare them and still learn the corpus genre

*Answer:* D. A single candidate is often wrong, and one wrong passage steers the LLM more than it informs; with 10, the model can compare them and still learn the corpus genre. The authors attribute it to low top-1 recall and interference from wrong candidates. Ten candidates give contrast and corpus style; even 10 random passages from the collection helped. Context length is not an issue at 128 tokens per candidate.

## Sources

- [Gao, Ma, Lin and Callan (2022), Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE)](https://arxiv.org/abs/2212.10496)
- [texttron/hyde: official HyDE code (generator, promptor, encode)](https://github.com/texttron/hyde)
- [Izacard et al. (2021), Unsupervised Dense Information Retrieval with Contrastive Learning (Contriever)](https://arxiv.org/abs/2112.09118)
- [Wang, Yang and Wei (2023), Query2doc: Query Expansion with Large Language Models](https://arxiv.org/abs/2303.07678)
- [LlamaIndex docs: HyDE Query Transform example](https://developers.llamaindex.ai/python/examples/query_transformations/hydequerytransformdemo/)
- [LlamaIndex source: HyDEQueryTransform](https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/indices/query/query_transform/base.py)
- [LangChain source: HypotheticalDocumentEmbedder](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/chains/hyde/base.py)
- [Weller et al. (2023), When do Generative Query and Document Expansions Fail?](https://arxiv.org/abs/2309.08541)
- [Wang et al. (2024), Searching for Best Practices in Retrieval-Augmented Generation](https://arxiv.org/abs/2407.01219)
- [Abe et al. (2025), LLM-based Query Expansion Fails for Unfamiliar and Ambiguous Queries](https://arxiv.org/abs/2505.12694)
- [Jagerman et al. (2023), Query Expansion by Prompting Large Language Models](https://arxiv.org/abs/2305.03653)
- [Shen et al. (2023), Large Language Models are Strong Zero-Shot Retriever (LameR)](https://arxiv.org/abs/2304.14233)
- [Lei et al. (2024), Corpus-Steered Query Expansion with Large Language Models (CSQE)](https://arxiv.org/abs/2402.18031)
- [Gospodinov, MacAvaney and Macdonald (2023), Doc2Query--: When Less is More](https://arxiv.org/abs/2301.03266)
- [LlamaIndex docs: Recursive Retriever with node references (generated questions per chunk)](https://developers.llamaindex.ai/python/examples/retrievers/recursive_retriever_nodes/)
- [LlamaIndex source: QuestionsAnsweredExtractor (questions a chunk can answer)](https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/extractors/metadata_extractors.py)
- [LangChain source: MultiVectorRetriever](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/retrievers/multi_vector.py)
- [facebook/contriever model card (mean pooling usage)](https://huggingface.co/facebook/contriever)
- [BEIR benchmark code (SciFact data, EvaluateRetrieval)](https://github.com/beir-cellar/beir)
- [ranx: ranking evaluation library](https://github.com/AmenRa/ranx)
- [Ollama library: qwen3](https://ollama.com/library/qwen3)
