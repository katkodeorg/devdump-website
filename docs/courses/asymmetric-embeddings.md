# Asymmetric embeddings: query vs document input types

Why a question and the passage that answers it should be embedded in different roles, how models learn and mark roles, query-side instructions and cheap query encoders, and how to test it.

Search and retrieval · Core · 7 lessons · about 94 minutes · https://devdump.katkode.com/courses/asymmetric-embeddings

Why it matters: Query vs document modes refine text embeddings.

Prerequisites: [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md)

## What you will learn

- Explain why short queries and long passages come from different distributions and why similar is not the same as relevant
- Compare the ways systems mark the role: two encoders, role prefixes, task instructions and API input types
- Compute, on a toy example, how using one input type on both sides flips the top result from answer to duplicate
- Explain how contrastive training with hard negatives teaches roles, and choose between shared and separate towers
- Write and test query-side instructions for LLM embedders, and place compute asymmetrically between queries and documents
- Diagnose input-type bugs in indexing and query paths, including mixed indexes, symmetric tasks and truncation
- Run a grid of query and document settings on a benchmark or your own data and read it with a paired significance test

## Lesson 1: Why a question is not a short version of its answer

From the prerequisite course you know the **bi-encoder**: one encoder turns each text into a vector on its own, and search ranks passages by cosine similarity to the query vector. Contrastive training made cosine meaningful by pulling paired texts together.

This course is about a detail that bi-encoder hides. The encoder sees one string at a time, so unless you tell it, it cannot know whether that string is a **query** (something a user typed to find information) or a **document** (something stored in the index to be found).

The two sides of a search system are different kinds of text:

- **Length.** Queries are a few words or one question. Passages are paragraphs, often filled up to the model's input limit.
- **Form.** Queries are questions or keyword lists. Passages are declarative statements.
- **Content.** A query states a need and lacks the facts. A passage carries facts, most of which have nothing to do with any one query.
- **Relation.** A good passage *answers* the query. It does not *mean the same thing* as the query.

In statistical terms, queries and passages are samples from two different distributions of text, and relevance is a relation between the two, not similarity within one.

The Sentence Transformers docs name the two cases. In **symmetric** search, query and corpus entries have about the same length and content, such as finding "How to learn Python on the web?" for the query "How to learn Python online?". In **asymmetric** search, a short query such as "What is Python" should find a longer paragraph that answers it. The most common asymmetric task today is **retrieval-augmented generation** (RAG): a system retrieves passages for a user's question and pastes them into a language model's prompt, so the model answers from those passages instead of from memory alone.

Their test is useful: in a symmetric task you could swap the query and the corpus entry and nothing would change. In an asymmetric task, flipping them usually makes no sense.

**Predict:** The paper on Nomic Embed, an open model released by the company Nomic in 2024, uses this example. Query: "What is the capital of France?" Candidate 1: "What is the name of the capital city of France?" Candidate 2: "Paris is the capital of France." Which candidate should be closer to the query?

*Answer:* It depends on the task, which is exactly the problem. The paper says a semantic similarity task would consider the first candidate closest, while a question answering task would consider the second closest. A model trained on both kinds of pairs without being told which task it is doing receives a **conflicting training signal**. Nomic's fix is the one E5, Microsoft's 2022 embedding model family from the prerequisite course, also uses: a task prefix on every input. A prefix is a short fixed string, such as `search_query: `, written before the text, so the model can learn both behaviors and you pick one at inference.

**Animation: Toy: cosine with the query "What is the capital of France?"**
1. One encoder, no roles (a hand-built toy, lesson 3 shows the math). The duplicate question D1 scores 0.99 because it matches the query's topic and its question form. The passage that answers it, D2, gets 0.57.
2. Same texts, but the query is encoded in query mode and the corpus in document mode. Now the answer D2 wins, 0.97 against 0.83. The topic still matters; the role decides which kind of match counts.

This is not a contrived corner case. Real corpora are full of question-shaped text: FAQ pages, forum thread titles, support tickets, quiz banks. The E5 authors report that their asymmetric design "turns out to be important for some retrieval tasks where there exist paraphrases of the query in the target corpus." An encoder used without roles ranks those paraphrases above the passage that holds the answer, because surface form is part of what it learned to match.

> **warn:** Misconception: *a text's embedding is a fixed property of the text.* In a role-aware model the same string gets one vector as a query and a different vector as a document, by design. Which vector you get depends on how you called the model.

> **key:** Search is asymmetric. Queries and documents differ in length, form and role, and relevance means *answers*, not *looks like*. Tell the model which side each text is on.

**Quiz:** Which of these is a symmetric task in the Sentence Transformers sense?
A. Retrieving help-center paragraphs for a user's question in a RAG app
B. Finding forum questions that duplicate a newly posted question
C. Matching a two-word product search to full product descriptions
D. Finding code snippets that implement a natural-language request

*Answer:* B. Finding forum questions that duplicate a newly posted question. Duplicate detection compares texts of the same kind: you could swap the new question and the stored one and the task would not change. The other three pair a short need with a longer text that satisfies it, so flipping them makes no sense.

**Quiz:** Your corpus is a support site where every article starts with the question it answers, followed by the answer. Why does that make role-aware encoding more important, not less?
A. Long articles get truncated, so the role is lost
B. Role prefixes only work on corpora without questions
C. Question-shaped text in the corpus is exactly where a symmetric encoder prefers paraphrases over answers
D. Cosine similarity cannot compare questions with articles

*Answer:* C. Question-shaped text in the corpus is exactly where a symmetric encoder prefers paraphrases over answers. E5 found the asymmetric design matters for retrieval tasks where the corpus contains paraphrases of the query. Here every article opens with one, so form-matching can pull in articles that merely ask a similar question, and the role signal is what makes answer content count.

## Lesson 2: Four ways to tell the model which side a text is on

There are two ways to make an encoder role-aware: give each role its own weights, or keep one set of weights and mark the role in the input. Products and libraries wrap these in a few different interfaces. This lesson walks through each, from the original research to the API parameter you set today.

The names are model families and services. DPR, E5, Nomic Embed, INSTRUCTOR and BGE (BAAI General Embedding, from the Beijing Academy of Artificial Intelligence) are open models you can download. Cohere, Voyage and Google's Gemini sell embeddings through hosted APIs.

$$
\mathrm{sim}(q, p) = E_Q(q)^{\top} E_P(p)
$$
*DPR (Dense Passage Retrieval): question q goes through encoder E_Q, passage p through encoder E_P, and the score is the dot product of the two vectors. Both were BERT-base networks (12 layers, 768 numbers per vector), using the [CLS] output, so d = 768.*

**1. Two encoders (DPR).** Karpukhin et al. (2020) trained a question encoder and a passage encoder as two independent BERT networks. Each side can specialize: one learns to read short questions, the other long passages. The cost is two sets of weights, and the training objective only ever compared a question vector with a passage vector. On open-domain QA (answering factual questions from all of Wikipedia, with no passage given), this dual encoder beat a strong BM25 system (BM25 is the classic keyword-matching ranker, here run in the Lucene library) by 9 to 19 points absolute in top-20 passage retrieval accuracy (share of questions with an answer-bearing passage in the top 20).

**2. One encoder, a role prefix (E5, Nomic Embed).** E5 "use[s] a shared encoder for all input texts and break[s] the symmetry by adding two prefix identifiers": every query starts with `query: ` and every passage with `passage: `. For pairs where neither side is clearly the query, such as citation pairs, they picked one at random. Nomic Embed uses `search_query: ` and `search_document: ` the same way.

Why is a coin flip safe for pairs with no natural direction? Either orientation of a citation pair is still a correct positive, so the loss is never trained on a wrong label. The side effect is that `query: ` also lands on texts that are not questions, such as one side of a citation pair, so the prefix does not strictly mean "short question". The paper gives no reason beyond "for simplicity". For symmetric tasks the E5 card advises `query: ` on both sides, as lesson 5 shows.

**Dot product or cosine?** DPR scores with a raw dot product, so a vector's length is part of its score. The rest of this course uses cosine on unit-length vectors, where length is divided out, and the two can disagree. Take a query $q = [1, 0]$ and two passages $d_1 = [2, 1]$ and $d_2 = [0.9, 0.1]$. The dot product ranks $d_1$ first (2.0 against 0.9); cosine ranks $d_2$ first (0.994 against 0.894), because $d_1$ is longer but points less directly at the query.

So score with the similarity the model was trained with. The DPR authors tried cosine and found it worse than dot product for their model. The model card says which one to use, and in Sentence Transformers the saved `similarity_fn_name` (cosine, dot, euclidean or manhattan) is what `model.similarity` applies. If nothing is saved, the library falls back to cosine, so a dot-product model loaded without that setting is silently scored by cosine, which can change its rankings.

**Animation: Where the role enters the model**
1. DPR: two separate networks. The role is baked into the weights, so the query never touches the passage encoder.
2. E5 and Nomic: one shared encoder. A literal text prefix marks the role, so the encoder sees different tokens and produces a different vector for the same sentence.
3. INSTRUCTOR: the marker is a full task instruction naming the text type, domain and goal. Asymmetric tasks get two different instructions; symmetric tasks use the same one on both sides.
4. BGE: an instruction on the query side only. Passages go in as plain text. Adding the instruction to passages would be the bug here.
5. Hosted APIs: you pass a parameter and the provider applies the role inside its service. Voyage documents that it prepends a prompt; for other providers the mechanism is not public.

**3. Task instructions (INSTRUCTOR, BGE).** INSTRUCTOR (Su et al.) embeds every text together with an instruction describing the task and domain, for example "Represent the Wikipedia question for retrieving supporting documents: " on queries and "Represent the Wikipedia document for retrieval: " on documents. The authors wrote instructions for 330 training tasks. For symmetric tasks the two sides get the same instruction; for asymmetric ones they differ.

BGE (introduced in C-Pack, the 2023 paper in which BAAI released it together with Chinese training data and a Chinese benchmark) attaches an instruction to the **query side only**. Its English v1.5 model card (the documentation page published with the model) gives "Represent this sentence for searching relevant passages: " for short-query-to-passage retrieval and says that no instruction needs to be added to passages. That card also calls the instruction optional for v1.5, reporting only "a slight degradation in retrieval performance" without it.

**4. API parameters.** Hosted embedding APIs expose the role as a field:

- **Cohere** `input_type`: `search_document` for texts stored in a vector database, `search_query` for queries run against it, plus `classification`, `clustering` and `image`. The API reference marks it required for v3 and later embedding models.
- **Voyage** `input_type`: `None` (default), `query` or `document`. The docs say it prepends "Represent the query for retrieving supporting documents: " or "Represent the document for retrieval: ".
- **Gemini API** `task_type`: `RETRIEVAL_QUERY` and `RETRIEVAL_DOCUMENT`, plus `SEMANTIC_SIMILARITY`, `CLASSIFICATION`, `CLUSTERING` and query-side variants (`QUESTION_ANSWERING`, `FACT_VERIFICATION`, `CODE_RETRIEVAL_QUERY`) that pair with `RETRIEVAL_DOCUMENT` on the corpus.

These interfaces change between model generations: the Gemini docs say a newer model does not accept `task_type` and wants the task written into the text instead. Check the docs for the exact model you use.

```
from sentence_transformers import SentenceTransformer

# Prompts can come from the model's saved config, or be given here.
model = SentenceTransformer(MODEL_ID,
    prompts={"query": "query: ", "document": "passage: "})

q = model.encode_query(["how do I reset my password"])
d = model.encode_document(["To reset your password, open Settings, then Security."])
print(model.similarity(q, d))
```
*Sentence Transformers: encode_query applies the "query" prompt; encode_document applies the first of "document", "passage" or "corpus". MODEL_ID is a placeholder: use the prompts its model card specifies.*

In Sentence Transformers, `encode_query` and `encode_document` differ from plain `encode` in two ways: they pick the saved query or document prompt, and they set the task to query or document. A **Router** module uses that task to send each side through different submodules, which covers the DPR case too, for example a cheap static embedding for queries (one trained vector per token, looked up and averaged, with no transformer) and a transformer for documents. The docs add a warning worth remembering: if a model has no saved prompts or task routes, all three methods return **identical** embeddings.

> **tip:** Prefixes are literal strings, trailing space included. Copy them from the model card exactly; a near miss such as `Query:` instead of `query: ` is a different input from the one the model was trained on.

> **key:** All four designs encode the same idea: one shared vector space, two roles. Use the exact pair (prefixes, instructions or input types) that the model was trained with, on the side it was trained for.

**Quiz:** You use a BGE-style model whose card says to prepend an instruction to short queries. A teammate prepends the same instruction to every passage at indexing time "for consistency". What is wrong?
A. Nothing; using the same instruction on both sides is how asymmetric models are meant to work
B. The model was trained with the instruction on queries only, so passages now look like queries and lose their document representation
C. Instructions are ignored at indexing time, so it only wastes tokens
D. It makes cosine scores negative

*Answer:* B. The model was trained with the instruction on queries only, so passages now look like queries and lose their document representation. BGE attaches the instruction to the query side only, and its card says no instruction is added to passages. Instructed passages are encoded as if they were queries, which is the "everything as query" mismatch you will see in the toy next lesson.

**Quiz:** You call encode_query and encode_document on a model and get exactly the same vectors for the same text. What is the most likely explanation?
A. encode_query always normalizes and encode_document never does
B. The model is a dual encoder like DPR
C. The vectors are cached from the first call
D. The model has no saved query or document prompts or routes, so both calls fall back to plain encode

*Answer:* D. The model has no saved query or document prompts or routes, so both calls fall back to plain encode. The Sentence Transformers docs say that if a model was not trained with predefined prompts or task types, encode, encode_query and encode_document return identical embeddings. Either the model is genuinely symmetric, or you need to pass the prompts from its model card yourself.

## Lesson 3: A toy run: how the input type flips the top result

Now build the effect from scratch with numbers you can check. This is a **hand-built toy**, simplified to 4 dimensions so each one has a meaning. Real models learn these behaviors spread across hundreds of dimensions, but the arithmetic is the same: encode, normalize, take dot products.

Each text gets four raw features: about France ($f$), about Germany ($g$), question form ($s$), and contains an answer, here a named capital city ($a$).

The texts and their raw features $[f, g, s, a]$:

- **Q1** "What is the capital of France?" $[0.8, 0, 0.6, 0]$
- **Q2** "Which city is Germany's capital?" $[0, 0.8, 0.6, 0]$
- **D1** "What is the name of the capital city of France?" $[0.7, 0, 0.7, 0]$
- **D2** "Paris is the capital and largest city of France." $[0.7, 0, 0, 0.7]$
- **D3** "What is the name of the capital city of Germany?" $[0, 0.7, 0.7, 0]$
- **D4** "Berlin is the capital of Germany." $[0, 0.7, 0, 0.7]$

D1 and D3 are paraphrases of the kind found on FAQ pages; D2 and D4 are the answers. The correct result for Q1 is D2 and for Q2 is D4.

$$
\begin{aligned} v_{\text{none}} &= \mathrm{norm}([f,\ g,\ s,\ a]) \\ v_{\text{query}} &= \mathrm{norm}([f,\ g,\ 0.2s,\ 0.9s]) \\ v_{\text{doc}} &= \mathrm{norm}([f,\ g,\ 0.2s,\ a]) \end{aligned}
$$
*Three toy modes. No roles keeps [f, g, s, a]. Query mode keeps f and g, shrinks s to 0.2 s, and writes 0.9 s into the answer slot. Document mode keeps f, g and a and shrinks s to 0.2 s. The 0.2 and 0.9 are hand-picked. norm divides by the length.*

Read the modes as what role training teaches. Without roles, form counts fully, so questions match questions. In **query mode** the model learns that a question predicts its answer's content: question form is written into the answer slot. In **document mode** the model records whether the text contains answer content. Cosine of two unit vectors is just their dot product.

Check one by hand. In query mode Q1 becomes $[0.8, 0, 0.12, 0.54]$ (0.2 times 0.6 and 0.9 times 0.6). Its length is the square root of $0.64 + 0.0144 + 0.2916 = 0.946$, which is 0.973, so dividing gives $[0.823, 0, 0.123, 0.555]$. In document mode D2 is $[0.707, 0, 0, 0.707]$. Dot product: $0.823 \times 0.707 + 0.555 \times 0.707 = 0.974$.

**Predict:** Suppose a single helper embeds everything in **document** mode, queries included. Using the formulas above, which document comes out on top for Q1, and roughly by how much?

*Answer:* **D1, the duplicate question**, at 0.999 against 0.699 for the answer D2. In document mode Q1 becomes $[0.989, 0, 0.148, 0]$: almost pure France, with no answer feature, because only query mode turns question form into answer expectation. D1 in document mode is also almost pure France, so they align. D2's answer feature is weight the query vector cannot match, which costs it 0.3.

**Animation: Toy cosines: rows are queries, columns are documents**
1. No roles: both sides encoded the same plain way. Each query's top hit (highlighted) is its duplicate question at 0.99; the answers get 0.57.
2. Everything in document mode. Duplicates win harder: 1.00 against 0.70. The queries carry no answer expectation, so the answers' strongest feature goes unmatched.
3. Everything in query mode. Documents encoded as queries: the duplicates gain the answer-expectation feature too (0.99), and the true answers lose their answer feature (0.82). Duplicates still win.
4. Correct roles: queries in query mode, documents in document mode. The answers win, 0.97 against 0.83 for the duplicates. Recall@1 (queries whose top hit is the answer) goes from 0 of 2 to 2 of 2.

Three lessons hide in that matrix.

1. **Same type on both sides fails in every variant.** No roles, all document, all query: each one matches like with like, and the duplicate wins.
2. **Roles reweight; they do not erase topic.** Under correct roles D1 still scores 0.83, because it really is about France's capital. The margin that flips the ranking is 0.14.
3. **Role features can leak across topics.** Q1 scores 0.39 against D4, the Berlin answer, because "expects an answer" matches "contains an answer" regardless of country. Real models have far more topic dimensions, but this is why an off-topic passage that is shaped like an answer can sneak into the candidates.

```
import math
F = {"Q1": [0.8, 0, 0.6, 0], "D1": [0.7, 0, 0.7, 0], "D2": [0.7, 0, 0, 0.7]}

def enc(t, mode):
    f, g, s, a = F[t]
    v = {"none": [f, g, s, a],
         "query": [f, g, 0.2 * s, 0.9 * s],
         "document": [f, g, 0.2 * s, a]}[mode]
    n = math.sqrt(sum(x * x for x in v))
    return [x / n for x in v]

cos = lambda u, v: sum(x * y for x, y in zip(u, v))
for qm, dm in [("none", "none"), ("query", "document")]:
    print(qm, dm, [round(cos(enc("Q1", qm), enc(d, dm)), 3) for d in ("D1", "D2")])
# none none [0.99, 0.566]
# query document [0.831, 0.974]
```
*The script behind the figures, trimmed to Q1, D1 and D2. Every number in this lesson came from it.*

> **warn:** Simplified: real embeddings are not interpretable feature lists, and the size of the effect varies by model and corpus. The toy shows the direction of the failure, not its typical magnitude. Lesson 7 measures the magnitude on a real benchmark and shows how to measure it on your data.

**Quiz:** In the toy, which configuration does a codebase have if one embed() helper hard-codes the query input type and is used both to build the index and to search it?
A. Everything in query mode
B. No roles
C. Everything in document mode
D. Correct roles

*Answer:* A. Everything in query mode. Both sides go through query mode, so the stored documents are encoded as if they were queries. In the toy that ranks the duplicate questions first (0.99) and drops the answers to 0.82.

**Quiz:** Under correct roles, why does the duplicate question D1 still score 0.83 with Q1?
A. Because query mode is applied to D1 by mistake
B. Because cosine similarity of any two questions is at least 0.8
C. Because the role changes how form and answer content are weighted but the shared France topic still aligns the vectors
D. Because D1 is longer than Q1

*Answer:* C. Because the role changes how form and answer content are weighted but the shared France topic still aligns the vectors. Role encoding reweights features; it does not remove topic. D1 really is about the capital of France, so it stays a strong candidate. What changes is that the answer passage now scores higher, by a margin of 0.14 in this toy.

## Lesson 4: How role-aware encoders are trained: shared versus separate towers

The previous lesson showed what a role does to the vectors. This lesson shows where that behavior comes from, and how to choose between one encoder with role markers and two separate encoders.

Recall from the prerequisite course: contrastive training scores each query in a batch against every passage in the batch, and a softmax cross-entropy loss pushes the query's own passage to the top. The role enters only through the text. E5 builds each training pair as (`query: ` + q, `passage: ` + p), and the loss is computed from queries to passages: each row of the score matrix is one query, each column one passage. So the two prefixes are trained to play different parts, one side asks and the other side is found.

$$
L = -\frac{1}{n}\sum_{i=1}^{n} \log \frac{e^{s(q_i,p_i)/\tau}}{e^{s(q_i,p_i)/\tau} + \sum_{j} e^{s(q_i,p^-_{ij})/\tau}}, \qquad s(q,p) = \cos(E_q, E_p)
$$
*The InfoNCE loss as written in the E5 paper. p_i is the paired passage; the p^- are negatives (other passages in the batch, plus mined hard negatives). E5 sets tau to 0.01; Sentence Transformers' MultipleNegativesRankingLoss multiplies cosine by 20 by default, that is tau = 0.05.*

**Worked example.** Take the toy texts from the previous lesson and build one training batch: two pairs, (Q1, D2 Paris) and (Q2, D4 Berlin), plus the two duplicate questions D1 and D3 as **hard negatives** (negatives chosen because they look like a match). Score every query against all four passages with scale 20 and apply the loss twice: once with no roles on either side, once with queries in query mode and passages in document mode.

**Animation: One training batch: rows are queries, columns are passages**
1. No roles, cosines. Each query's positive (marked +) scores 0.566, but its duplicate question scores 0.990. The loss wants the positive on top, so this batch is a large error signal.
2. No roles, softmax of 20 x cosine per row. The positive gets probability 0.0002 and the duplicate 0.9998. Loss per query: minus log 0.00021, about 8.49.
3. Correct roles, cosines. The positive now scores 0.974 and the duplicate 0.831; the other country's answer gets 0.393.
4. Correct roles, softmax. The positive gets 0.946 and the duplicate 0.054. Loss per query falls to 0.055. Training lowers the loss by moving the model toward this role-aware geometry.

**Predict:** Now drop the hard negatives: the batch holds only the two positives, so Q1's only negative is D4, the Berlin answer. What is the loss without roles, and with roles?

*Answer:* About 0.00001 in **both** settings. Without roles Q1 scores 0.566 with D2 and 0 with D4; with roles 0.974 against 0.393. Either way the positive already wins by a wide margin at scale 20, so the loss gives almost no gradient and nothing pushes the model to learn roles. In this toy, the role signal comes only from negatives that *look like the query*. In real training, very large batches full of question-shaped text supply them (E5 uses 32k pairs in pre-training); the 7 mined hard negatives per example E5 adds in fine-tuning are mostly wrong passages on the same topic.

**Shared weights or two towers?** A **dual encoder** encodes each side separately and compares the vectors. Dong et al. (2022) name the two extremes. A **Siamese dual encoder (SDE)** shares every parameter between the question side and the answer side; a role prefix, if any, is the only difference. An **asymmetric dual encoder (ADE)** has two separately parameterized towers, as DPR does. They also tested ADEs that share only some parts: the token embedder (STE), a frozen token embedder (FTE), or the final **projection layer** (SPL), the linear layer that maps the pooled transformer output to the embedding.

**Animation: SDE, ADE and ADE with a shared projection**
1. SDE: one encoder and one projection for both sides. Both vectors are produced by the same function, so they live in the same space by construction.
2. ADE: two towers with nothing shared. Each side can specialize, but nothing forces the two output spaces to line up except the loss.
3. ADE-SPL: separate encoders, one shared projection. In Dong et al. this single shared layer was enough to bring the ADE back level with the SDE.

Their results (T5 encoders fine-tuned with in-batch softmax and cosine): the SDE beat the ADE on five of six question-answering retrieval sets, for example SQuAD precision@1 of 70.13 against 60.39. SearchQA was the exception (ADE 39.48, SDE 36.40). Sharing the token embedder helped a little; sharing the projection layer closed most of the gap (SQuAD 69.39).

Their explanation comes from **t-SNE**, a method that draws high-dimensional points in 2D while keeping near neighbors near. For the ADE, STE and FTE variants, question and answer embeddings formed two *disjoint* clusters: the towers had drifted into two different spaces. With a shared projection, as with the SDE, the two sets were not separable.

**Animation: Dong et al., Open-domain NQ dev, top-k retrieval accuracy (%)**
1. Top-20 accuracy (share of questions with an answer passage in the top 20), T5 base size: SDE 77.0, plain ADE 73.2. Sharing or freezing token embeddings barely moves it.
2. Top-100: the gap narrows (84.6 against 82.7), but the order holds. ADE-SPL reaches 84.4.

**A small run you can repeat on a laptop.** We fine-tuned `all-MiniLM-L6-v2` (a 22.7M-parameter general-purpose Sentence Transformers model, trained on over a billion mixed sentence pairs with no query or passage prefixes) on the 919 claim to abstract pairs of SciFact's training split, then scored nDCG@10 on its 300 test claims. Same data, loss (MultipleNegativesRankingLoss, batch 32), 2 epochs, learning rate 3e-5 and seed for every variant, CPU only, documents cut at 256 tokens.

- No fine-tuning: 0.645
- SDE, no prefixes: 0.672
- SDE with `query: ` and `passage: `: 0.677
- ADE, two towers copied from the same checkpoint: 0.683
- ADE with the document tower frozen: 0.663

How to read it. We compared variants query by query with a **paired randomization test**: randomly flip the sign of each query's score difference many times and count how often the shuffled mean is as large as the real one (the p-value). Fine-tuning clearly helped: +0.027, p = 0.002. Among the fine-tuned variants, nothing beat the plain SDE by a margin the test can trust: prefixes about +0.005 (p = 0.42), two towers +0.011 (p = 0.09) with twice the parameters.

This does not contradict Dong et al. Our towers started as copies of one checkpoint, with no new projection layer, and trained for 58 steps, so they had little room to drift apart. Their projection layers were randomly initialized and trained for 20,000 steps. Freezing the document tower kept every stored vector valid and still gained about 0.018 (p = 0.03), about two thirds of the shared model's gain. For scale, BM25 scores 0.677 on the same test set (the figure the prerequisite course quotes).

```
from sentence_transformers import SentenceTransformer, SentenceTransformerTrainer, SentenceTransformerTrainingArguments
from sentence_transformers.sentence_transformer.losses import MultipleNegativesRankingLoss
from sentence_transformers.base.modules import Router
import copy

base = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
# train: a Dataset with columns "query" (claim) and "answer" (title + abstract)

# SDE with role prefixes: one model, prefixes per column
args = SentenceTransformerTrainingArguments(output_dir="sde", num_train_epochs=2,
    per_device_train_batch_size=32, learning_rate=3e-5,
    prompts={"query": "query: ", "answer": "passage: "})

# ADE: a Router with two copies of the encoder and pooling
mods = list(base.children())  # Transformer, Pooling, Normalize
router = Router.for_query_document(
    query_modules=[copy.deepcopy(m) for m in mods[:2]],
    document_modules=[copy.deepcopy(m) for m in mods[:2]])
ade = SentenceTransformer(modules=[router, mods[2]])
args_ade = SentenceTransformerTrainingArguments(output_dir="ade", num_train_epochs=2,
    per_device_train_batch_size=32, learning_rate=3e-5,
    router_mapping={"query": "query", "answer": "document"})

model, a = ade, args_ade   # or base, args
SentenceTransformerTrainer(model=model, args=a, train_dataset=train,
    loss=MultipleNegativesRankingLoss(model)).train()
```
*Trimmed from the script behind the numbers above (Sentence Transformers 6.3). prompts maps dataset columns to prefixes; router_mapping maps columns to Router routes. At search time use encode_query and encode_document, and the same prefixes.*

> **warn:** Misconception: *two towers means more capacity, so it must be better.* Each tower sees only half the inputs, nothing ties the two output spaces together except the loss, and the published comparison found the shared encoder ahead. Choose separate towers for a concrete reason: a cheaper query side, different input types, or a document side you must not retrain.

> **key:** Roles are learned from the loss, and the loss teaches them most when the batch contains negatives that look like the query. The default design is one shared encoder with role prefixes. If you need two towers, share the projection layer.

**Quiz:** You have 5,000 labeled question to answer pairs and want role-aware retrieval. Which design does the evidence in this lesson favor?
A. Two separate towers, so each side can specialize
B. One shared encoder without prefixes, since prefixes only matter in pre-training
C. Two towers with separate projection layers, to keep the spaces independent
D. One shared encoder with query and passage prefixes, trained with in-batch and hard negatives

*Answer:* D. One shared encoder with query and passage prefixes, trained with in-batch and hard negatives. Separate towers can drift into two spaces, which Dong et al. saw with t-SNE, and their shared encoder came out ahead. The laptop run could not separate the designs, so the simpler shared model stays the default. A shared encoder keeps one space, and the prefix gives it the role. In their t-SNE plots every variant with separate projection layers split into two clusters; sharing the projection kept one space.

**Quiz:** Your 50-million-passage index cannot be re-embedded this quarter, but you want to adapt retrieval to a new kind of user query. Which variant from the laptop run matches that constraint?
A. SDE fine-tuning with new prefixes
B. Retraining from scratch with two towers
C. An ADE with the document tower frozen: only the query encoder trains, so stored vectors stay valid
D. Normalizing the stored vectors again

*Answer:* C. An ADE with the document tower frozen: only the query encoder trains, so stored vectors stay valid. Freezing the document tower means every stored passage vector is still exactly what the document side produces, so the index stays valid and only the query path changes. In the laptop run that kept about two thirds of the gain of full fine-tuning. Any change to shared weights, or to the passage prefix, changes the document vectors and forces a full re-embed.

## Lesson 5: Input-type bugs in real pipelines

In a real system, indexing and querying are separate code paths, often written months apart. The input type is set in each one, and **nothing fails if they disagree**: the vectors have the same dimension, the index accepts them, and search returns plausible neighbors. The only symptom is worse ranking, which nobody notices without an evaluation set. That makes input-type bugs silent quality bugs.

**Animation: Two embedding call sites, one shared index**
1. Correct: the indexing path uses the document type, the query path uses the query type, both with the same model.
2. Bug: a shared helper defaults to the query type and the indexer never overrides it. Every stored vector is a query-mode vector, so question-shaped chunks win.
3. Bug: a prefix model (E5 style) where the query path sends raw text. The E5 card says to expect degraded performance without the prefixes.
4. Bug: a partial backfill, where only part of the stored corpus was re-embedded after adding the input type. Old vectors were embedded without an input type, new ones with it. Two populations now compete in one ranking, and one may score systematically higher.
5. Bug: the model was upgraded on the query path only. Vectors from different models are not comparable even at the same dimension; the Gemini docs say re-embed when upgrading.

```
def embed(texts, input_type="search_query"):
    return client.embed(texts=texts, model=MODEL, input_type=input_type)

def index_chunks(ids, chunks):
    store.upsert(zip(ids, embed(chunks)))

def search(question, k=10):
    return store.query(embed([question])[0], k=k)
```
*A pattern that ships the bug in scene 2. The client call is illustrative, not a specific SDK.*

**Quiz:** What is the bug in the code above, and what is the smallest correct fix?
A. search() should pass input_type="search_document"
B. embed() should be called once per text instead of in a batch
C. There is no bug, because the same model is used on both paths
D. index_chunks() relies on the query default; pass input_type="search_document" there, and better, remove the default so every call site must choose

*Answer:* D. index_chunks() relies on the query default; pass input_type="search_document" there, and better, remove the default so every call site must choose. The indexer silently inherits the query type, so the whole corpus is stored as queries. Passing the document type fixes it; removing the default turns the next forgotten argument into an immediate error instead of a silent ranking loss.

**Symmetric tasks need the same type on both sides.** When both texts play the same role, giving them different roles is the mistake:

- E5's card says to use `query: ` for symmetric tasks such as semantic similarity and paraphrase retrieval, and also when using embeddings as features (inputs to another model, such as a linear classifier or clustering). BEIR, the 18-dataset retrieval benchmark from the prerequisite course, includes a Quora task: find questions on the Quora question-and-answer site that duplicate a given question. There the paper put `query: ` on every question.
- Nomic uses one prefix on both sides for symmetric tasks: `classification` for rephrasals like those in semantic textual similarity (STS) benchmarks, `clustering` for grouping.
- INSTRUCTOR uses the same instruction on both sides of a symmetric task.
- Cohere offers `classification` and `clustering`; the Gemini API offers `SEMANTIC_SIMILARITY`, `CLASSIFICATION` and `CLUSTERING`.

So the right question is not "query or document?" but "what role does this text play in this task?". The same FAQ entry can be a document in RAG and a query-side text in duplicate detection.

**Mixing is a per-provider question.** Voyage's docs state that embeddings made with and without `input_type` are compatible. That is a guarantee about Voyage's models, not a general law. For open models trained with prefixes, treat each combination of model and input type as its own vector format: do not mix formats in one index unless you have measured that it is safe.

**Prefixes cost input length.** A prefix or instruction is ordinary text, so it uses part of the model's maximum input, and truncation cuts from the end. Take a 512-token BERT-style model, a 30-token instruction and a 500-token chunk. The tokenizer adds two special tokens (`[CLS]` at the start, `[SEP]` at the end), leaving 510 positions; the instruction takes 30, so 480 remain and the last 20 tokens of the chunk are silently dropped.

On real data: SciFact's 5,183 abstracts (title plus text) average 335 tokens with the E5 tokenizer, where `passage: ` costs 2 tokens. With no prefix, 455 abstracts exceed the limit; with `passage: `, 466; with a 30-token instruction, 615 (11.9%). Set the chunk size to the model limit minus the special tokens minus the prefix tokens.

```
from transformers import AutoTokenizer
tk = AutoTokenizer.from_pretrained("intfloat/e5-small-v2")
MAX = 512
specials = len(tk("x")["input_ids"]) - len(tk("x", add_special_tokens=False)["input_ids"])  # 2
prefix = len(tk("passage: ", add_special_tokens=False)["input_ids"])                         # 2
chunk_budget = MAX - specials - prefix                                                     # 508

for pre in (0, 2, 30):
    cap = MAX - specials - pre
    print(pre, sum(n > cap for n in doc_lengths))
# 0 455
# 2 466
# 30 615
```
*Counting what truncation will drop before you index. doc_lengths are the abstracts' token counts without special tokens; outputs are from our run on SciFact.*

> **key:** Record the model id and the input type (or exact prefix string) alongside the index, and check them at query time. When either changes, build a new index and switch over, rather than re-embedding part of the old one in place.

**Quiz:** You want to cluster 50,000 support tickets by topic with an API that offers search_query, search_document, classification and clustering types. Which setup matches the docs?
A. search_query for half the tickets and search_document for the other half
B. The clustering type for every ticket
C. search_document for all tickets, since they are stored documents
D. No input type, because clustering does not use cosine

*Answer:* B. The clustering type for every ticket. Clustering compares tickets with each other, a symmetric task, so every text gets the same role. Cohere documents a clustering type for exactly this, and Nomic uses a clustering prefix on both sides. Splitting the tickets across query and document types would make the halves systematically different.

**Quiz:** After a partial backfill, half your index was embedded with the document type and half without any type, on a prefix-trained open model. What symptom should you look for first?
A. Results skew toward one population: one half ranks systematically higher regardless of relevance
B. Queries fail with a dimension mismatch error
C. Search latency doubles
D. Nothing; the two halves are interchangeable for all models

*Answer:* A. Results skew toward one population: one half ranks systematically higher regardless of relevance. Both halves have the same dimension, so nothing errors. But they are different vector formats, so cosine scores against a query are not on the same footing. Check what fraction of top results comes from each half compared with its share of the corpus.

## Lesson 6: Instruction-tuned LLM embedders and asymmetric compute

Suppose one index of help-center articles must serve three features: answer search for a chatbot, "find the policy that covers this case", and "find articles that contradict this one". Re-embedding the whole corpus once per feature is expensive. The current generation of open embedders avoids it: the **instruction goes on the query side only**, and documents are embedded as plain text.

As the prerequisite course showed, these models are built from **decoder LLMs**, the next-token language models behind chat assistants, rather than BERT-style encoders. E5-mistral (Wang et al., 2024, built on Mistral-7B) appends an end-of-sequence token to each input and uses the last layer's vector at that token as the embedding. Its queries take the form `Instruct: {task_definition}`, a newline, then `Query: {q}`. The paper says: "We do not modify the document side with any instruction prefix. In this way, the document index can be prebuilt, and we can customize the task to perform by changing only the query side."

Later models keep the idea. **NV-Embed** (NVIDIA) uses the same query template, adds no instruction to documents, removes the causal attention mask during contrastive training so every token can see every other, and excludes the instruction tokens from pooling, although they still shape the output through attention. **Qwen3-Embedding** (0.6B, 4B and 8B parameters) also takes the last-layer vector at the end token and puts the instruction on queries only. Its model card gives the template as `Instruct: {task}`, a newline, then `Query:{query}` with no space after the colon, says that for most downstream tasks an instruction typically gains 1% to 5% over none, and recommends writing instructions in English.

How much the instruction is worth was measured in E5-mistral's ablation: a model trained without instructions averaged 60.3 on MTEB against 64.5 with natural-language instructions, and 48.2 against 52.2 on the retrieval tasks.

**Animation: Query and document paths in three designs**
1. Symmetric: both sides run the same model on plain text. Simple, but the model cannot tell an asking text from an answering one.
2. Instruction on the query side (E5-mistral, NV-Embed, Qwen3-Embedding): documents stay plain, so the index is built once. Each task changes only the instruction in front of the query.
3. Cheap query side: the query goes through a small model, a static embedding table, or only a tokenizer, while documents get the expensive model offline. Query latency drops; the two sides must be trained to share one space.

**Writing an instruction for your domain.** An instruction is one sentence that names the query type, the document type and the relation you want. E5-mistral's evaluation instructions show the pattern: for MS MARCO "Given a web search query, retrieve relevant passages that answer the query"; for SciFact "Given a scientific claim, retrieve documents that support or refute the claim"; for Quora "Given a question, retrieve questions that are semantically equivalent to the given question". Then test it, because a plausible instruction can still be worse than the default.

```
from sentence_transformers import SentenceTransformer
import torch
m = SentenceTransformer("Qwen/Qwen3-Embedding-0.6B", device="cpu",
    model_kwargs={"dtype": torch.float32})   # bfloat16 was 5x slower on CPU in our run
m.max_seq_length = 512

C = m.encode_document(docs, normalize_embeddings=True)   # once, no instruction

INST = {
  "none": None,
  "default (web search)": "Given a web search query, retrieve relevant passages that answer the query",
  "domain (SciFact)": "Given a scientific claim, retrieve documents that support or refute the claim",
  "wrong task (duplicates)": "Given a question, retrieve questions that are semantically equivalent to the given question",
}
for name, inst in INST.items():
    texts = claims if inst is None else [f"Instruct: {inst}\nQuery:{q}" for q in claims]
    Q = m.encode(texts, normalize_embeddings=True)
    print(name, ndcg_at_10(Q @ C.T, doc_ids, qrels))
```
*Trimmed from the script we ran on CPU. The documents are encoded once; only the query strings change between rows of the grid.*

We ran that grid on all of SciFact (5,183 abstracts, 300 test claims, inputs cut at 512 tokens). Encoding the corpus once took about 40 minutes on 2 CPU threads; each instruction then cost only a pass over 300 short claims. Results from this one run, with a paired randomization test against no instruction:

- No instruction: 0.683
- Default (web search): 0.700, +0.018, p = 0.03
- Domain (SciFact): 0.700, +0.018, p = 0.05, borderline
- Wrong task (duplicates): 0.668, minus 0.015, p = 0.05, borderline

Both retrieval instructions gained about 2.6%, inside the 1% to 5% the card reports, though with three instructions tested, even the default's p = 0.03 is only suggestive. The hand-written domain instruction tied the default (p = 0.98) and raised recall@10 from 0.821 to 0.842 in this run. The wrong-task instruction was clearly below the default, by 0.032 (p = 0.0001): the instruction really steers the query vector.

**Animation: Qwen3-Embedding-0.6B, SciFact nDCG@10 by instruction (one run)**
1. One document index, four query instructions. Retrieval instructions lift the score from 0.683 to about 0.700; a duplicate-question instruction drops it to 0.668. BM25 scores 0.677 and e5-small-v2 0.688 on the same test set.

> **warn:** Copy the template character for character from the model card: the word Instruct, the newline, and Query with or without a space. Instructions are input tokens too: SciFact's instruction plus template is 19 Qwen tokens, about as long as the average claim (19.8), so it roughly doubles what the query encoder processes. Never put the instruction on the documents of a model trained without it there.

**Asymmetric compute.** Documents are embedded once, offline, in batches; queries are embedded online while a user waits. So the word *asymmetric* now also describes systems that spend very different compute on the two sides. Median time to embed one SciFact claim on 2 CPU threads (batch of 1, 100 claims). These come from one run on a busy laptop and a rerun moved them by up to tenfold for the fastest model, so read the orders of magnitude, not the exact values:

**Animation: Query encode latency on CPU, median ms per query (one run)**
1. One run on a busy laptop. The static table: under 1 ms (0.8 here, 0.09 in a rerun). The two 33M-parameter BERT-style encoders: around 10 ms (6.6 and 11.4 here, 7.2 and 7.4 in a rerun; same architecture, so their gap is noise).
2. The 0.6B LLM embedder with its instruction: around 100 ms (146 here, 77 in a rerun), roughly 10 to 20 times the small encoders. In its default bfloat16 it took several hundred ms (783, then 462): check the dtype.

Two ways to make the query side cheap:

- **A static or small query encoder.** A static embedding model looks up one trained vector per token and averages them. Hugging Face reports its static models run 100x to 400x faster on CPU than common transformer embedders while reaching at least 85% of their quality. On SciFact we measured `static-retrieval-mrl-en-v1` at 0.594 nDCG@10, against 0.688 for e5-small-v2. The Sentence Transformers Router can pair a static query route with a transformer document route, but its own docs note that such a pair "requires more training to align the vector spaces": two different models do not share a space by default.
- **An inference-free sparse query side.** Learned sparse retrievers can run the model on documents only and turn the query into its tokens; the SPLADE course, which is not a prerequisite here, covers this doc-only mode. Geng et al. (Amazon, 2024) report 72.9 nDCG@10 on SciFact for their inference-free model and a client-side P99 latency in OpenSearch about 1.1 times that of BM25.

> **key:** Query-side instructions turn one document index into many tasks: change the instruction, keep the vectors. Put compute where it is cheap: heavy models on documents offline, light ones on queries online, trained or distilled into one shared space (distillation: train the small model to reproduce the large model's embeddings with a mean squared error loss, then measure it against the stored index).

**Quiz:** Your support-ticket index was built with a query-instruction model (documents plain, retrieval instruction on queries) for a RAG bot. You now need "find duplicate tickets". What is the right first step?
A. Re-embed every ticket with a duplicate-detection instruction
B. Write a duplicate-detection instruction for the query side, keep the existing ticket vectors, and measure it on labeled duplicate pairs
C. Switch to a separate symmetric model and build a second index immediately
D. Reuse the RAG instruction unchanged, since instructions only matter during training

*Answer:* B. Write a duplicate-detection instruction for the query side, keep the existing ticket vectors, and measure it on labeled duplicate pairs. These models leave documents uninstructed precisely so the index can be reused: E5-mistral evaluated duplicate-question retrieval (Quora) with a task instruction on the query side only. Write the instruction, then check it on labeled pairs, because a wrong-task instruction can cost accuracy, as the grid showed. This differs from lesson 5 because these models never instruct the stored side: the instruction on the query names the relation. Prefix-pair models and typed services still want one type on both sides of a symmetric task.

**Quiz:** A search API has a 20 ms budget for the whole query path on CPU. Which design fits, given the latencies measured above?
A. A 33M-parameter encoder or a static query model, with the heavy model only on documents if the spaces are trained to match
B. Qwen3-Embedding-0.6B on queries with a domain instruction
C. Any model, because document encoding dominates latency
D. Remove the query encoder and compare raw query text to vectors

*Answer:* A. A 33M-parameter encoder or a static query model, with the heavy model only on documents if the spaces are trained to match. Documents are encoded offline, so they do not count toward query latency. On 2 CPU threads the 0.6B model needed roughly 80 to 150 ms per query across two runs; the small encoders took around 10 ms and the static model under 1 ms. Mixing models across sides only works if they were trained into one space.

## Lesson 7: Testing input types on your own data

Published numbers tell you the average effect, which is often modest. An **ablation** is an experiment that removes one part of a system, trains or runs it again, and compares the scores, so the change shows what that part contributed. In the C-Pack ablation (Table 3, evaluated on C-MTEB, the Chinese Massive Text Embedding Benchmark built like MTEB), removing the query instruction from BGE fine-tuning lowered the retrieval score from 71.53 to 70.55.

The standard ranking metric is **nDCG@10**, normalized discounted cumulative gain over the top 10, and its name lists the steps of the computation. The **gain** of a result is its relevance grade, a label such as 1 for relevant and 0 for not, or a scale such as 0 to 3 when annotators rate how relevant a result is. **Discounted** means each gain is divided by the base-2 logarithm of one more than its rank, $\log_2(\text{rank} + 1)$, because a reader is less likely to look at lower ranks: a hit at rank 1 counts fully and one at rank 3 counts half. **Cumulative** means the discounted gains are added up over the top 10. **Normalized** is the last step: the sum is divided by the best possible sum, the one you get by sorting the relevant results by grade, so a perfect ranking scores one and a worse ranking scores less. The Sentence Transformers prompt-training guide reports relative nDCG@10 gains under 1% from training with prompts in its runs.

Averages hide what matters to you: how many of *your* queries flip, and whether your corpus has the question-shaped documents where symmetric encoding fails. And mismatches (indexing as queries, mixed indexes) have no published bound. So measure on your own data.

**Animation: C-Pack ablation: with vs without the query instruction (C-MTEB)**
1. Retrieval average on C-MTEB: 71.53 with the instruction, 70.55 without it. A real but small average gain.
2. Semantic textual similarity (STS) in the same table: 54.98 with, 53.00 without. Not every category gains: clustering scored 50.01 without and 48.39 with. These are averages; individual queries can still flip.

A test plan that catches both the modest average effect and the silent bugs:

1. **Build a labeled set.** Real queries from logs, each with the documents that answer it. Include question-shaped documents (FAQ titles, forum posts) if your corpus has them, since E5 found that is where the asymmetric design matters.
2. **Embed the corpus once per document-side setting** you want to compare, and the queries once per query-side setting.
3. **Run the grid.** At least (query, document), (document, document), (query, query) and (none, none). Score each with recall@k (share of a query's relevant documents in the top k) and nDCG@10, which also rewards putting relevant documents higher in the top 10. nDCG@10 is the main retrieval metric in MTEB, which reuses BEIR's datasets and evaluation.
4. **Read the flips.** For queries whose top result changed between settings, look at both results. That is where you learn what the role is doing on your data.
5. **Compare like with like.** When you check a model against its published benchmark score, use the prefixes its authors used in evaluation.

**The grid on a real benchmark.** We ran it on BEIR SciFact (5,183 abstracts, 300 test claims) with `e5-small-v2`, encoding the corpus once per document setting (`passage: `, `query: `, none) and the claims once per query setting, then scoring all nine pairs. The documented pairing, `query: ` on claims and `passage: ` on abstracts, scored 0.688 nDCG@10, matching the 0.689 on the model card, and above the 0.677 for BM25 quoted in the prerequisite course.

SciFact's queries are **claims**, declarative sentences such as "0-dimensional biomaterials lack inductive properties", so they look much like sentences in the abstracts. That makes this task closer to symmetric than question answering, and it shows in the grid.

```
import numpy as np
from sentence_transformers import SentenceTransformer
m = SentenceTransformer("intfloat/e5-small-v2", device="cpu")
P = {"none": "", "query": "query: ", "passage": "passage: "}

# encode the corpus once per document setting, the queries once per query setting
C = {k: m.encode([p + d for d in docs], normalize_embeddings=True) for k, p in P.items()}
Q = {k: m.encode([p + q for q in queries], normalize_embeddings=True) for k, p in P.items()}

# sanity check: the role must change the vector
print(float(Q["query"][0] @ m.encode("passage: " + queries[0], normalize_embeddings=True)))

for qk in P:
    for dk in P:
        ranked = np.argsort(-(Q[qk] @ C[dk].T), axis=1)[:, :100]
        print(qk, dk, ndcg_at_10(ranked, qrels), recall_at(ranked, qrels, 10))
```
*The harness behind the grid (ndcg_at_10 and recall_at are 10-line helpers over the qrels). Each corpus pass took about 2.5 to 3.5 minutes on 2 CPU threads. Run it on your own labeled set; do not copy our numbers.*

**Animation: e5-small-v2, SciFact nDCG@10: query prefix (rows) by doc prefix**
1. The documented pairing (top left) scores 0.688. Dropping both prefixes gives 0.680, and `query: ` on both sides 0.690. On these claims the corpus-side prefix hardly matters.
2. The one clear failure: `passage: ` on the claims. With passages on both sides the score falls to 0.636, a drop of 0.051 that a paired randomization test puts at p < 0.001 (82 claims worse, 34 better).
3. All other cells are within noise of the documented pairing (p 0.41 to 0.98), even the best-looking (0.697). Yet in most of them about a third of the 300 claims changed score: averages hide per-query flips.

Two lessons from the run. First, the side that matters most is the query: on this claim-shaped task, encoding the claims with `passage: ` against a `passage: ` or unprefixed corpus is the only setting that costs a measurable amount (against `query: ` abstracts it scores 0.683, within noise), while the documents barely care. Second, **check the published advice against your task**. With `bge-small-en-v1.5`, whose card recommends the query instruction for retrieval, SciFact scored 0.713 with the instruction and 0.720 without; the difference is within noise (p = 0.28), so on claims the instruction buys nothing. On question-answer data it may. That is why you run the grid instead of assuming.

**Animation: A tiny input-type test on the toy corpus**
1. The sanity check runs first, on the four-feature toy. The same text in query mode and document mode has cosine 0.832 (a real model stays much closer to 1), so the role changes the vector. A value of exactly 1 would mean the wrapper drops the parameter or the model has no roles.
2. Correct roles, first query. Scores for Q1: D1 0.831, D2 0.974, D3 0.024, D4 0.393. The top is D2, the gold answer.
3. Q2 also hits its answer D4 (0.974 against 0.831 for D3). Recall@1 is 2 of 2.
4. Both sides in document mode: Q1 picks D1 (0.999) and Q2 picks D3. Recall@1 drops to 0.
5. Both sides in query mode: duplicates win again (0.99 against 0.82). The grid makes the bug visible in one line of output each.

Turn the sanity check into permanent tests, because input-type bugs come back with every refactor:

- **Role is applied:** cosine between query-mode and document-mode embeddings of the same text is below 0.999 for a model that has roles.
- **Call sites are right:** in unit tests, mock the embedding client and assert the indexer passes the document type and the search path passes the query type.
- **Index metadata matches:** the model id and input type stored with the index equal what the query path is about to use.
- **Regression gate:** rerun the labeled-set recall after any change to the embedding code, model or prompts.

> **key:** Never assume the input type is right because results look plausible. Measure the grid of query and document settings on your own labeled queries, and keep tests that fail loudly when a call site or the index metadata drifts.

**Quiz:** Your sanity check prints a cosine of exactly 1.000 between the query-mode and document-mode embeddings of the same sentence. What should you conclude?
A. Roles are working perfectly
B. The two modes are compatible, so you can mix them freely
C. The role is not being applied: the wrapper drops the parameter, or the model has no prompts or routes, so check the model card and pass its prefixes
D. Cosine similarity is broken for normalized vectors

*Answer:* C. The role is not being applied: the wrapper drops the parameter, or the model has no prompts or routes, so check the model card and pass its prefixes. Role-aware encoding should give a different vector per role. Identical vectors mean the role never reached the model. Sentence Transformers returns identical embeddings from encode_query and encode_document when the model has no saved prompts or routes.

**Quiz:** On your labeled set, (document, document) scores the same recall@10 as (query, document). What is the best next step?
A. Switch to (document, document) everywhere because it is simpler
B. Keep the documented pairing, check whether your set includes question-shaped documents and hard cases, and compare per-query flips and nDCG@10 before deciding
C. Conclude that the model is symmetric
D. Drop recall and use only cosine thresholds

*Answer:* B. Keep the documented pairing, check whether your set includes question-shaped documents and hard cases, and compare per-query flips and nDCG@10 before deciding. A tie on one metric over one set is weak evidence. The failure shows up when the corpus contains paraphrases of queries, and recall@10 can hide reordering inside the top 10. The documented pairing is what the model was trained with, so departing from it needs a measured reason.

**Quiz:** On SciFact, e5-small-v2 scores 0.688 with the documented pairing, 0.697 with no query prefix and `query: ` on abstracts, and 0.636 with `passage: ` on both sides. What should you ship?
A. No query prefix with query: on abstracts, because it scored highest
B. passage: on both sides, since SciFact claims look like abstract sentences
C. No prefixes at all, since prefixes made no difference
D. The documented pairing, noting that only passage: on the claims, against passage: or unprefixed abstracts, is measurably worse here

*Answer:* D. The documented pairing, noting that only passage: on the claims, against passage: or unprefixed abstracts, is measurably worse here. 0.697 against 0.688 is within noise (p = 0.42 in a paired test), so choosing it would be fitting to noise on 300 queries. The only significant effect is the drop with passage: on queries. Keep what the model was trained with unless a difference survives a significance test on your own data.

## Sources

- [Wang et al. (2022), Text Embeddings by Weakly-Supervised Contrastive Pre-training (E5)](https://arxiv.org/abs/2212.03533)
- [E5 model card: query and passage prefix FAQ](https://huggingface.co/intfloat/e5-base-v2)
- [Karpukhin et al. (2020), Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)
- [Su et al. (2022), One Embedder, Any Task: Instruction-Finetuned Text Embeddings (INSTRUCTOR)](https://arxiv.org/abs/2212.09741)
- [Xiao et al. (2023), C-Pack: Packed Resources For General Chinese Embeddings (BGE)](https://arxiv.org/abs/2309.07597)
- [Nussbaum et al., Nomic Embed: Training a Reproducible Long Context Text Embedder](https://arxiv.org/abs/2402.01613)
- [Cohere: Embed API reference (input_type)](https://docs.cohere.com/reference/embed)
- [Voyage AI: text embeddings (input_type)](https://docs.voyageai.com/docs/embeddings)
- [Gemini API: embeddings and task types](https://ai.google.dev/gemini-api/docs/embeddings)
- [Sentence Transformers: semantic search, symmetric vs asymmetric](https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html)
- [Sentence Transformers: SentenceTransformer API (encode_query, encode_document)](https://sbert.net/docs/package_reference/sentence_transformer/SentenceTransformer.html)
- [Muennighoff et al. (2022), MTEB: Massive Text Embedding Benchmark](https://arxiv.org/abs/2210.07316)
- [Dong et al. (2022), Exploring Dual Encoder Architectures for Question Answering](https://arxiv.org/abs/2204.07120)
- [Wang et al. (2024), Improving Text Embeddings with Large Language Models (E5-mistral)](https://arxiv.org/abs/2401.00368)
- [Lee et al. (2024), NV-Embed: Improved Techniques for Training LLMs as Generalist Embedding Models](https://arxiv.org/abs/2405.17428)
- [Zhang et al. (2025), Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models](https://arxiv.org/abs/2506.05176)
- [Qwen3-Embedding-0.6B model card (instruction template)](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B)
- [Geng et al. (2024), Towards Competitive Search Relevance For Inference-Free Learned Sparse Retrievers](https://arxiv.org/abs/2411.04403)
- [Sentence Transformers: Training with Prompts](https://sbert.net/examples/sentence_transformer/training/prompts/README.html)
- [Sentence Transformers: base modules (Router)](https://sbert.net/docs/package_reference/base/modules.html)
- [Hugging Face blog: Train 400x faster Static Embedding Models](https://huggingface.co/blog/static-embeddings)
- [BGE small en v1.5 model card (query instruction)](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [e5-small-v2 model card (prefixes, MTEB SciFact score)](https://huggingface.co/intfloat/e5-small-v2)
- [all-MiniLM-L6-v2 model card (training data)](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
