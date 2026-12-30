# Retrieval-augmented generation: the pipeline and its failures

Build, run and debug a RAG pipeline on a toy corpus: chunking and late chunking, ingestion and updates, budgets and ordering, citations, test sets and judges, failure points, adaptive retrieval, long context.

Applied AI · Core · 12 lessons · about 175 minutes · https://devdump.katkode.com/courses/rag

Why it matters: RAG retrieves with embeddings and feeds results into a prompt.

Prerequisites: [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md), [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain how RAG combines parametric and non-parametric memory, and compute RAG-Sequence and RAG-Token scores
- Predict how chunk size, overlap, parent-child and late chunking change what reaches the prompt within a token budget
- Design ingestion with metadata, permission filters, content hashes and safe re-indexing
- Build and run a local RAG pipeline that orders context and checks its citations
- Compute faithfulness, context precision and recall, ALCE citation scores, recall@k and MRR on a test set you built
- Diagnose a bad answer as one of the seven failure points and pick the method or upgrade that targets it
- Choose between RAG, cached long context and Self-Route from cost and quality

## Lesson 1: Why an LLM needs a retriever: parametric vs non-parametric memory

An LLM stores what it learned in its weights. Lewis et al. (2020) call this **parametric memory**, because it lives in the model's parameters (its weights). It has three problems for real applications: it is frozen at training time, it has never seen your private documents, and it cannot tell you *where* a fact came from, so you cannot check it.

**Retrieval-augmented generation (RAG)** adds a second, **non-parametric memory**: an index of text that is searched at query time. It is called non-parametric because it is not stored in parameters: adding or deleting a document changes it without any training. The retrieved passages are given to the generator as extra input, so the answer can be grounded in them and cite them.

**Animation: The RAG pipeline: an offline index and an online query path**
1. Offline indexing: split every document into chunks, embed each chunk (turn it into a vector of numbers that captures its meaning) with the same model you will use for queries, and store the vectors in an index. This runs once, and again whenever documents change.
2. Online retrieval: the question is embedded and the index returns the k chunks whose vectors score highest against it. Nothing about the LLM is involved yet.
3. Generation: the prompt builder packs the question and the retrieved chunks into one prompt within a token budget, and the LLM writes an answer that cites the numbered chunks.
4. Two memories: knowledge in the LLM weights (parametric) and knowledge in the index (non-parametric). Swap or re-index the documents and the system knows new facts without any retraining.

Some background on the original model follows (the next few paragraphs); later lessons do not depend on it. The original RAG model (Lewis et al., 2020) used a retriever called dense passage retrieval (**DPR**). *Dense* means each passage becomes a short vector of real numbers in which every coordinate carries meaning, as in the prerequisite course; a keyword index is *sparse*: one coordinate per vocabulary word, almost all of them zero. It is a bi-encoder made of two BERT-base encoders, one for documents and one for queries. BERT (Bidirectional Encoder Representations from Transformers) is Google's 2018 Transformer encoder, and base is its smaller, 110-million-parameter size.

It scores a document $z$ for input $x$ by the inner product $d(z)^\top q(x)$. Here $d(z)$ is the document encoder's vector for $z$ and $q(x)$ the query encoder's vector for $x$; the inner product is the dot product from the prerequisite: multiply the two vectors coordinate by coordinate and add the results, so the score is large when they point the same way.

The index was the December 2018 Wikipedia dump split into disjoint **100-word chunks**, 21 million in total, searched with FAISS (Meta's open-source library for fast vector search) using an HNSW approximation, the layered graph index from the prerequisite that finds nearly the best-scoring vectors without comparing the query to all 21 million.

The generator was BART-large (400M parameters), which received the input concatenated with each retrieved passage. BART (Bidirectional and Auto-Regressive Transformers) is an encoder-decoder: the encoder reads the whole input at once, and the decoder writes the output one token at a time while attending to the encoder's output. It was pretrained as a denoiser, learning to rebuild text that had been deliberately corrupted, and large is its bigger size.

In the formula below, the Greek letters $\eta$ and $\theta$ name the retriever's and the generator's parameters, and two pieces need saying first. The retriever turns scores into probabilities: Lewis et al. set $p_\eta(z \mid x) \propto \exp(d(z)^\top q(x))$, meaning exponentiate each passage's score and divide by the total, so the weights are positive and sum to 1 (a softmax). And the probability of a whole answer $y$ of $N$ tokens is the product of each token's probability, from the generator, given the input, the passage and the tokens before it: the chain rule of probability, which is how a language model scores any text.

$$
p_{\text{RAG-Seq}}(y \mid x) \approx \sum_{z \in \text{top-}k(p_\eta(\cdot \mid x))} p_\eta(z \mid x) \prod_{i=1}^{N} p_\theta(y_i \mid x, z, y_{1:i-1})
$$
*RAG-Sequence. It is an approximation (the wavy equals sign) because only the top k passages are summed, not all of them.*

Read the formula left to right: the retriever $p_\eta$ gives each of the top $k$ passages a probability, and the generator $p_\theta$ gives the answer a probability *given* that passage. Summing over passages treats the passage as a hidden variable: nothing tells the model which passage is the right one, so it averages the answer's probability over the candidates, weighted by how much the retriever trusts each. For example, with two passages weighted 0.7 and 0.3, under which the answer has probability 0.9 and 0.2, the answer scores 0.7 x 0.9 + 0.3 x 0.2 = 0.63 + 0.06 = 0.69. **RAG-Token**, the second model in the paper, moves the sum inside the product, so each output token can lean on a different passage. Lewis et al. used $k = 5$ or $k = 10$ in training and kept the document encoder and index fixed, fine-tuning only the query encoder and BART.

$$
p_{\text{RAG-Token}}(y \mid x) \approx \prod_{i=1}^{N} \sum_{z \in \text{top-}k(p_\eta(\cdot \mid x))} p_\eta(z \mid x)\, p_\theta(y_i \mid x, z, y_{1:i-1})
$$
*RAG-Token, from Lewis et al. (2020). Same two ingredients as RAG-Sequence; only the order of the sum and the product changes.*

**Predict:** Same two passages, weights 0.7 and 0.3, now with a two-token answer. Under passage 1 the tokens have probabilities 0.9 and 1.0 (product 0.9); under passage 2, 1.0 and 0.2 (product 0.2). RAG-Sequence gives 0.69 as before. Does RAG-Token score this answer higher or lower?

*Answer:* **Higher, about 0.707.** RAG-Token mixes per token: token 1 gets 0.7 x 0.9 + 0.3 x 1.0 = 0.93, token 2 gets 0.7 x 1.0 + 0.3 x 0.2 = 0.76, and 0.93 x 0.76 = 0.707. Token 1 leans on passage 2 and token 2 on passage 1, while RAG-Sequence must explain the whole answer with one passage at a time. Lewis et al. found RAG-Token better on Jeopardy question generation and suggest why: those answers often combine two separate pieces of information from different documents.

Two companion papers set the pattern still used today. The **DPR** paper (Karpukhin et al., 2020) showed a dense dual encoder (the bi-encoder above) beats Lucene BM25 by 9 to 19 points of top-20 passage retrieval accuracy (78.4% vs 59.1% on Natural Questions). BM25 is the keyword score from the prerequisite, and Lucene is the open-source search library that implements it. Top-20 accuracy is the percentage of questions for which at least one of the 20 retrieved passages contains the answer, and a point is one percentage point. Natural Questions is a Google dataset of real search queries whose answers annotators marked in Wikipedia articles.

**Fusion-in-Decoder** (Izacard and Grave, 2021) encodes each retrieved passage separately with the question and lets the decoder attend over all of them, so cost grows linearly with the number of passages; accuracy kept improving as they used more passages, up to 100.

Most systems built today keep the retrieve-then-generate shape but skip joint training (training the retriever and the generator together, as Lewis et al. did): the generator is an off-the-shelf LLM, and the retrieved chunks are simply pasted into its prompt.

**Predict:** Lewis et al. built a second index from a December 2016 Wikipedia dump and asked their RAG model, trained with the December 2018 index, about 82 world leaders who had changed between 2016 and 2018. What happens when the index and the question come from different years?

*Answer:* With matching index and leaders, RAG answered 70% (2016) and 68% (2018) correctly. With mismatched pairs, accuracy fell to 12% (2018 index, 2016 leaders) and 4% (2016 index, 2018 leaders). The model's answers followed the **index**, not its weights. This is **index hot-swapping**: update knowledge by re-indexing instead of retraining.

> **key:** RAG splits knowledge in two: the index decides **what facts are available**, the LLM decides **how they are read and phrased**. Every quality problem in this course is a failure of one of these two halves, or of the hand-off between them.

> **tip:** RAG is not always needed. Anthropic's post introducing Contextual Retrieval (lesson 2) notes that if a knowledge base is under about 200,000 tokens (about 500 pages), you can place all of it in the prompt, and prompt caching (the provider keeps the processed prompt prefix, so later calls that repeat it cost less and run faster) makes that cheaper. Retrieval earns its complexity when the corpus is larger than the context window (the most tokens the model can take in one call) or changes often.

**Quiz:** A team fine-tunes an LLM on their product docs every quarter. Docs change weekly, and users need links to the source page. What does RAG give them that fine-tuning does not?
A. Higher fluency, because retrieved text improves the model's grammar
B. Fresh facts by re-indexing without retraining, and provenance because the answer can cite the retrieved chunk
C. Lower latency, because retrieval is always faster than generation
D. Nothing; fine-tuning and RAG update knowledge in the same way

*Answer:* B. Fresh facts by re-indexing without retraining, and provenance because the answer can cite the retrieved chunk. The index is non-parametric memory: changing it changes what the model can see, as the hot-swap experiment showed (68% vs 4% on 2018 leaders, with the 2018 vs the 2016 index). And because the evidence is an explicit chunk, the answer can point to it. Retrieval adds a step, so it does not lower latency.

**Quiz:** In RAG-Sequence, what does the term $p_\eta(z \mid x)$ contribute?
A. The generator's probability of each answer token
B. The retriever's weight for passage z, so answers supported by higher-scoring passages count more
C. A penalty for long passages
D. The probability that the question is answerable

*Answer:* B. The retriever's weight for passage z, so answers supported by higher-scoring passages count more. The sum runs over the top k passages. Each term multiplies the retriever's probability for passage z by the generator's probability of the whole answer given z. The retriever acts as a soft selector over evidence.

## Lesson 2: Indexing: how chunk size and overlap decide what can be found

We will follow one toy corpus through the whole course. It is the human resources (HR) handbook of a made-up company, Northwind, with six short documents (their full text is the code block below):

- **D1** Parental leave (44 words): 16 weeks for the primary caregiver, **6 weeks** for a secondary caregiver, must begin within 12 months, requests go to the **People team**, who approve them.
- **D2** Vacation (25): 20 days a year, 5 carry over, your manager must approve vacation requests.
- **D3** Sick leave (28). **D4** Expenses (19). **D5** Remote work (20).
- **D6** Benefits overview (24): lists parental leave, vacation and sick leave, details are on each policy page.

The question: *How long is parental leave for a secondary caregiver, and who approves the leave request?* The correct answer: 6 weeks, approved by the People team.

```
# northwind.py: the six HR documents behind every score in this course
DOCS = {
 "D1": "Parental leave. Northwind gives paid parental leave to every "
       "full-time employee. The primary caregiver receives 16 weeks. A "
       "secondary caregiver receives 6 weeks. Leave must begin within 12 "
       "months of the birth or adoption. Send leave requests to the People "
       "team, who approve them.",
 "D2": "Vacation. Full-time employees earn 20 vacation days per year. Up to "
       "5 unused days carry over. Your manager must approve vacation "
       "requests two weeks ahead.",
 "D3": "Sick leave. Employees get 10 paid sick days each year. Sick days do "
       "not carry over. For more than 3 sick days in a row, bring a note.",
 "D4": "Expenses. Submit receipts within 30 days. Team managers approve "
       "expenses up to 500 dollars; finance reviews any larger amounts.",
 "D5": "Remote work. Employees may work remotely up to 3 days a week. Core "
       "hours are 10 to 3 local time.",
 "D6": "Benefits overview. Northwind benefits include health insurance, "
       "retirement matching, parental leave, vacation and sick leave. Each "
       "policy page gives the details on all benefits.",
}
TITLES = {d: t.split(".")[0] for d, t in DOCS.items()}   # "Parental leave", ...
# stopwords of the word-count toy retriever (lessons 2 to 5)
STOP = set("a an the of to and or is are be for in on at by with from as it "
           "this that who them how long what when do does not can i my me we "
           "gives must over per up your each than more".split())
```
*The whole corpus, plus the toy retriever's stopwords. Save it as northwind.py: lesson 7 imports it, and every score in this course, from the word-count toy to MiniLM and qwen3:8b, was computed on exactly this text.*

A **chunk** is the unit you embed, retrieve and paste into the prompt. **Chunk size** is its length; **overlap** is how many units consecutive chunks share. We compare two strategies:

- **Strategy A**: each whole document is one chunk (6 chunks).
- **Strategy B**: fixed windows of 12 words with 4 words of overlap (18 chunks).

Simplified model: our retriever is cosine similarity between word-count vectors after lowercasing, splitting on anything that is not a letter or digit, dropping stopwords (very common words such as the and of; the exact list is `STOP` in the corpus block) and a trailing s on words longer than 3 letters. Each chunk becomes a vector with one count per vocabulary word, and cosine similarity, from the prerequisite, is their dot product divided by the product of their lengths: 0 when they share no words, 1 when the word mix is identical. It stands in for an embedding model so every score can be checked by hand; a real embedding model would give different numbers but the same kinds of failure.

**Animation: Where chunk boundaries fall in document D1**
1. D1, the parental leave policy, is 44 words in six sentences. The two facts our question needs are sentences S4 (6 weeks for a secondary caregiver) and S6 (the People team approves).
2. Fixed 12-word windows with no overlap cut at words 12, 24 and 36. Three sentences are split; S6 is cut after Send leave, so its second half no longer says what is being requested.
3. With 4 words of overlap each window starts 8 words after the previous one, so D1 becomes 5 chunks instead of 4. D1.3 holds S4 whole and D1.5 holds S6 whole.
4. The cost: words 8 to 12, 16 to 20, 24 to 28 and 32 to 36 are stored and embedded twice. Across the whole corpus, overlap 4 gives 18 chunks instead of 16.

**Animation: Strategy A: whole documents as chunks**
1. Six chunks, one per document, scored by our stand-in retriever. D1 wins clearly at 0.687 because it shares parental, leave, secondary, caregiver, request and approve with the question.
2. Top-3 is D1, D6 and D2. D6 is a generic benefits overview and D2 is the vacation policy, pulled in by approve and request. One D2 sentence says your manager must approve requests, which is true for vacation only.

**Animation: Strategy B: 12-word windows, overlap 4 (top 8 of 18)**
1. Same retriever, 18 small chunks. Scores are closer together: short chunks match on a few words, so a single repeated phrase like parental leave moves a chunk a lot.
2. Top-3 is D1.1, D6.2 and D1.5. D1.5 has the People team fact. D1.3, the only chunk with 6 weeks, scores 0.385 and lands at rank 4, just outside the cut.

This is the core tradeoff, stated in the docs of LlamaIndex, an open-source framework for building RAG applications: a smaller chunk size makes each embedding more precise, while a larger chunk may be more general but can miss fine-grained details. LlamaIndex defaults to chunk size 1024 and overlap 20 (in tokens), with `similarity_top_k` 2, and its example that halves the chunk size to 512 doubles top-k to 4 so the same amount of text is retrieved.

Splitting on structure helps. LangChain, another open-source framework for LLM applications, recommends a generic splitter, `RecursiveCharacterTextSplitter`, which tries these separators in order: a blank line between paragraphs, a line break, a space, then the empty string (a cut between any two characters), keeping paragraphs, then sentences, then words together as long as the size limit allows.

> **warn:** Small chunks lose their context. D1.5 reads *or adoption. Send leave requests to the People team, who approve them.* It never says which leave. In a real handbook with ten leave policies it would match every leave question equally well. Bigger chunks keep context but dilute the embedding and spend more of the prompt.

Anthropic's **Contextual Retrieval** attacks that problem at indexing time. For each chunk, an LLM is given the whole document and the chunk and asked for a short context situating the chunk, usually 50 to 100 tokens. That text is prepended to the chunk before it is embedded and before the BM25 keyword index is built (Anthropic searches with embeddings and BM25 together and merges the two ranked lists). For D1.5 the context might be *From Northwind's parental leave policy*.

**Animation: Contextual Retrieval: top-20 retrieval failure rate**
1. Anthropic measured 1 minus recall@20, the share of relevant chunks not found in the top 20, averaged over several knowledge domains. Plain embeddings missed the relevant chunk in the top 20 for 5.7% of queries.
2. Prepending a 50 to 100 token, LLM-written context to each chunk before embedding cut failures by 35% (5.7% to 3.7%, a drop of 2.0 points, and 2.0 divided by 5.7 is 0.35), and combining it with a contextual BM25 index cut them by 49%.
3. Reranking (a second model reads each query and chunk pair together and reorders the top candidates) brought failures to 1.9%, a 67% cut. These are Anthropic's own benchmarks; measure on your corpus before assuming the same gains.

Two of those steps are taught elsewhere. **BM25 plus embeddings merged by rank** is hybrid search, with its own course (*Hybrid search (BM25 plus dense vectors)*). **Reranking** means scoring each (question, chunk) pair with a slower model that reads both together, then reordering the shortlist; *Cross-encoder rerankers* and *Multi-stage retrieval* teach how it works and what it costs. Lesson 12 maps every such upgrade to the failure it fixes. The next lesson stays with chunking and shows cheaper ways to give small chunks their context.

**Quiz:** You switch from 1024-token chunks to 256-token chunks and keep top-k at 2. What is the most likely new problem?
A. Each chunk's embedding becomes vaguer, so precision drops
B. The prompt overflows the context window
C. The LLM now sees a quarter as much text, so answers that span several sentences may lose a needed piece
D. Overlap stops working because it only applies to large chunks

*Answer:* C. The LLM now sees a quarter as much text, so answers that span several sentences may lose a needed piece. Smaller chunks give sharper embeddings, but 2 chunks of 256 tokens is 512 tokens of evidence instead of 2048. That is why the LlamaIndex example doubles top-k when it halves chunk size. Our toy shows the same thing: with 12-word chunks the 6 weeks chunk sits at rank 4.

**Quiz:** Why did overlap 4 make the People team fact retrievable as one chunk in D1?
A. Overlap makes the embedding model weight the last words of a chunk higher
B. Overlap removes stopwords at chunk boundaries
C. Overlap guarantees every sentence is whole in exactly one chunk
D. With windows starting every 8 words, S6 (words 34 to 44) fits wholly inside the window covering words 32 to 44

*Answer:* D. With windows starting every 8 words, S6 (words 34 to 44) fits wholly inside the window covering words 32 to 44. Overlap does not guarantee anything about sentences; it only shifts where windows start. Here the shifted window D1.5 happens to contain all of S6. A sentence longer than the stride can still be cut in every window, which is why structure-aware splitters exist.

## Lesson 3: Retrieve small, read big: parent-child, windows and late chunking

Lesson 2 ended on a dilemma. Small chunks rank sharply but lose their context: D1.5 says *Send leave requests to the People team* and never says which leave. Large chunks keep context but blur the match and spend the budget. The fixes in this lesson share one idea, which LlamaIndex's production RAG guide calls decoupling: the chunk you search with does not have to be the chunk you hand to the LLM.

We try four ways on Northwind. The first three use the same word-count cosine retriever as before (a simplified stand-in; a real embedding model gives other numbers), and the fourth needs a real embedding model, so we run all-MiniLM-L6-v2.

**Parent-child retrieval** (also called small-to-big): index small *child* chunks, and store with each one the id of its *parent*, the section or document it came from. Search the children, replace every hit by its parent, and drop duplicate parents. LlamaIndex ships this as a `HierarchicalNodeParser`, which cuts each document at several sizes (its example uses 2048, 512 and 128 tokens), and an `AutoMergingRetriever`, which swaps retrieved children for their parent when a majority of that parent's children were retrieved.

On Northwind, let the children be the 23 sentences of the six documents. The toy retriever ranks them for our question, and k = 2.

**Animation: Parent-child: search sentences, send their parent document**
1. Search the 23 sentence children. The top 2 are D1's bare title (0.707) and S6, the People team sentence (0.544). Neither contains 6 weeks. Rank 3 is D3's title Sick leave, outside k = 2.
2. Each child stores its parent id. Both hits point to D1, so after dropping the duplicate there is one parent to send, not two.
3. The parent D1 is 44 words, inside the 60-word budget of lesson 5, and holds both facts. Searching small found the right place; reading big brought the 6 weeks sentence along with it.
4. At k = 3, D3's title would add the sick leave policy as a second parent: 44 + 28 = 72 words, over budget. Parent-child spends budget per parent, so cap parents at a section, not a 50-page manual.

The same trick works with Strategy B's 12-word windows as children: the top 2 are D1.1 and D6.2, whose parents D1 and D6 total 68 words. That is over the 60-word context budget that lesson 5 derives (a toy 128-word window minus instructions, question and answer), so filling in rank order keeps D1 alone, which happens to hold both facts. Notice the pattern: bare titles and other tiny children score high because every one of their few words matches, which is harmless here because the title's parent is exactly the right document.

**Sentence-window retrieval** is the local version. Index single sentences, store each sentence's neighbors, and after search replace each hit by the sentence plus n neighbors on each side. LlamaIndex's `SentenceWindowNodeParser` keeps the window in metadata that neither the embedding model nor the LLM sees until a postprocessor swaps it in; its example sets `window_size = 3`.

**Animation: Sentence windows around the two hits in D1**
1. The two sentence hits from the parent-child figure: S1 (the title) and S6 (the People team). S4, the only sentence with 6 weeks, scored 0.298 and ranked 6th.
2. Window n = 1: each hit brings one neighbor per side. The prompt gets S1, S2, S5 and S6. S4 is two sentences from either hit, so the 6 weeks fact is still missing.
3. Window n = 2: S1 brings S2 and S3, S6 brings S4 and S5. The two windows now cover all of D1, which is parent-child by another route. The window size decides what context comes along.

**Structure-aware splitting** stops a chunk from straddling two sections and keeps the heading path as metadata. LangChain's [MarkdownHeaderTextSplitter](https://docs.langchain.com/oss/python/integrations/splitters/markdown_header_metadata_splitter) splits on the headers you list and returns each chunk with metadata such as `{'Header 1': 'Foo', 'Header 2': 'Bar'}`; LlamaIndex has a `MarkdownNodeParser`. The prerequisite course showed the cheap use of that metadata: prepend the title and section path to each chunk before embedding. Recalled here on Northwind: prefixing each 12-word window with its document title (D1.5 now begins *Parental leave: or adoption*) reorders Strategy B.

**Animation: Strategy B windows, without and with the title prefix**
1. Plain windows, as in lesson 2: top 3 is D1.1, D6.2, D1.5, and D1.3 with 6 weeks sits 4th at 0.385.
2. Title-prefixed: every D1 window gains parental and leave. Top 3 becomes D1.5 (0.704), D1.1 (0.612), D1.3 (0.583): both facts at k = 3, with no LLM call. D6.2 falls to 0.481, since Benefits overview shares no word with the question.

**Late chunking** (Günther et al., 2024) moves the cut to after the model. A transformer embedding model first produces one vector per token, and a mean-pooling model such as MiniLM averages them into one vector for the text. Naive chunking cuts the text first and embeds each chunk alone, so a chunk's tokens never see the rest of the document. Late chunking runs the model over the whole document (up to the model's limit; the paper uses long-context models such as jina-embeddings-v2-small, which takes 8192 tokens), then averages the token vectors inside each chunk's span. Every token vector has already attended to the whole document, so the vector for *who approve them* carries some of *parental leave* from earlier sentences. The chunk boundaries come from any chunker; they are applied late, just before pooling.

$$
e_j = \frac{1}{|C_j|} \sum_{i \in C_j} \vartheta_i, \qquad (\vartheta_1, \dots, \vartheta_m) = \text{Encoder}(\text{whole document})
$$
*Chunk j's embedding is the mean of the token vectors in its span C_j, where the token vectors come from one pass over the whole document. Naive chunking runs the encoder on each chunk's text separately instead.*

```
import torch
from sentence_transformers import SentenceTransformer
m = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")
tok, enc = m.tokenizer, m[0].auto_model

def late_chunk(doc, spans):            # spans: (start, end) characters
    t = tok(doc, return_offsets_mapping=True, return_tensors="pt",
            truncation=True, max_length=256)
    off = t.pop("offset_mapping")[0].tolist()
    with torch.no_grad():
        H = enc(**t).last_hidden_state[0]   # one vector per token, whole doc
    out = []
    for j, (a, b) in enumerate(spans):
        idx = [i for i, (s, e) in enumerate(off) if e > s and s >= a and e <= b]
        if j == 0: idx = [0] + idx                   # [CLS] joins chunk 1
        if j == len(spans) - 1: idx = idx + [len(off) - 1]   # [SEP] joins last
        v = H[idx].mean(0)                           # pool after the model
        out.append(v / v.norm())
    return torch.stack(out)

# naive chunking for comparison: m.encode(sentences, normalize_embeddings=True)
```
*Late chunking with all-MiniLM-L6-v2, run on CPU with 2 threads. MiniLM reads at most 256 tokens and was not trained for this; each Northwind document is far shorter. The paper includes [CLS] in the first chunk and [SEP] in the last, as here.*

**Animation: MiniLM, sentence chunks: naive vs late chunking**
1. Naive: each sentence embedded alone. S6, Send leave requests to the People team, who approve them, scores 0.350 for our question and ranks 7th of 23, below D2's vacation rule at 0.452.
2. Late chunking: the same sentence spans, pooled after one pass over the whole document. S6 rises to 0.597 and ranks 6th, now above the vacation rule (0.431), which lost a little.

On four BEIR datasets with three embedding models, the paper found late chunking almost always beat naive chunking: averaged over models and datasets, by 1.9 points of nDCG@10 with 5-sentence chunks, 1.8 with fixed 256-token chunks and 1.5 with semantic boundaries. In a small comparison with Contextual Retrieval (lesson 2), both methods gave the relevant chunk the highest similarity.

The costs differ in kind. Contextual Retrieval makes one LLM call per chunk at index time, with the whole document in each prompt. Late chunking makes one embedding pass per document and no LLM call, but needs a long-context, mean-pooling embedding model and access to its token vectors; an embedding API that returns one vector per text cannot do it.

> **warn:** Late chunking makes a document's chunks resemble one another. In our MiniLM run the mean cosine similarity between pairs of D1's six sentence vectors rose from 0.393 (naive) to 0.786 (late). That shared document signal is what carries context, but it also blurs which sentence is the best match. The paper reports naive chunking doing better with large chunks on some reading-comprehension tasks, where a specific sentence must be found.

> **key:** Decouple what you search from what you read. Search small units (sentences, short windows, title-prefixed chunks) for a sharp match, then read their parent or a window around them. Every variant spends prompt budget differently: measure it with the budget rule of lesson 5.

**Quiz:** You need both Northwind facts in the prompt with k = 2, no LLM calls at index time, and the current embedding model. Which change does it?
A. Prefix each 12-word window with its document title
B. Contextual Retrieval: an LLM writes a context line for every chunk
C. Parent-child: search sentence children, then send their parent documents
D. Raise the overlap so windows start more often

*Answer:* C. Parent-child: search sentence children, then send their parent documents. With sentence children the top 2 (D1's title and S6) both map to D1, which holds both facts and fits the budget. Title prefixes put D1.5 and D1.1 on top at k = 2, so 6 weeks (D1.3, rank 3) is still out. Contextual Retrieval needs an LLM call per chunk. More overlap moves window starts but each window still lacks context.

**Quiz:** With sentence-window retrieval at n = 1, the hits are D1 S1 and D1 S6. Which fact is missing from the prompt, and what is the smallest fix?
A. The 6 weeks fact in S4; S4 is two sentences from both hits, so n = 2 is needed
B. The People team fact; windows drop the hit sentence itself
C. Nothing is missing; n = 1 covers the whole document
D. The 16 weeks fact; it is the only one the question needs

*Answer:* A. The 6 weeks fact in S4; S4 is two sentences from both hits, so n = 2 is needed. A window of n = 1 around S1 gives S1 and S2, and around S6 gives S5 and S6. S4 is two away from each hit. With n = 2 the windows reach S3 and S4, covering all of D1. The hit sentence itself is always kept; the window only adds neighbors.

## Lesson 4: Ingestion and upkeep: parsing, metadata, permissions, updates

Northwind's HR team edits the vacation policy: 5 carry-over days become 3. A week later the assistant still answers 5. Nothing in the chunker, the prompt or the model was wrong; the index was. This lesson covers what happens before chunking (parsing) and after day one (metadata, access control, updates). Two later ideas start here. Barnett et al. (2024) built three RAG systems and catalogued seven failure points, numbered FP 1 to FP 7 (lesson 10 covers them all); the first, FP 1 Missing Content, is an answer that is not in the corpus at all. The other is the index row of the metric grid in lesson 8.

**Parsing** turns files into clean text that still shows its structure. Barnett et al. note that different document types need different processing stages: one of their case studies transcribed videos with Whisper (OpenAI's open speech recognition model) before chunking, and they call embedding tables, figures and formulas an active research area. The practical risk is structure loss. PDF and HTML extraction can flatten headings into plain lines, interleave two-column pages, and turn a table into a stream of cells, and a fixed-size chunker can then cut a table between its header row and its values. Keep each table in one chunk or write it out as Markdown rows, keep headings as metadata, and read a sample of parsed pages before indexing. Scanned pages need OCR (optical character recognition, turning page images into text) first, the subject of *OCR and document understanding*.

**Metadata** is stored with every chunk and returned with every hit. A useful minimum:

- `doc_id`, `chunk_id` and the section path (Parental leave, then Eligibility)
- source URL and title, for the citation label of lesson 6
- version or effective date, and `updated_at`
- access groups (an ACL, access control list: who may read it), copied from the source system
- a content hash of the chunk text, and the id of the embedding model that made its vector

Barnett et al. list adding metadata (file name and chunk number) as a lesson learned that improved retrieval and the reader's extraction.

**Predict:** D2 changes *Up to 5 unused days carry over* to *Up to 3 unused days carry over*. With Strategy B (12-word windows, stride 8, 18 chunks), how many chunks need a new embedding?

*Answer:* **Two.** Counting words from 0, the 5 is word 11 of D2. Windows cover words 0 to 11 (D2.1), 8 to 19 (D2.2) and 16 to 24 (D2.3), so it sits in D2.1 and D2.2 only. Hash each chunk's text (first 6 hex digits of SHA-256 shown): D2.1 goes from 639d92 to 219912, D2.2 from eb4cb8 to f06a81, and D2.3 keeps ec20fc. Re-embed the two changed chunks and reuse the other 16. With Strategy A, the whole of D2 (1 of 6 chunks) changes.

**Animation: Chunks that need a new embedding after an edit**
1. A one-word edit. Whole documents (A) re-embed D2, 1 of 6 chunks. Windows (B) re-embed D2.1 and D2.2, 2 of 18. Content hashes find them: same text, same hash, reuse the stored vector.
2. Insert Updated March 2025. after D1's title. Every later word shifts by 3, so all 5 old D1 windows change and D1 now has 6. None of the old hashes survive: 6 embeddings for a 3-word edit.
3. Chunk by sentence instead and the same insertion adds one new sentence; the other 6 hashes match. Boundaries that follow structure keep edits local, which also keeps chunk ids stable for logs and citations.

Freshness then follows from the hashes. On each sync, re-chunk the changed documents, embed only hashes not already in the index, and delete chunks whose hashes vanished. Deletes must actually remove vectors: an old chunk left behind is still retrievable. Many vector stores mark deleted rows with tombstones and reclaim space later, as *Vector database internals* shows. And never mix embedding models in one index. Vectors from different models live in different spaces, so a query vector from the new model cannot be compared with chunk vectors from the old one. Barnett et al. put it simply: changing the embedding strategy requires re-indexing all chunks. Store the model id with each vector, build the new index beside the old one, and switch over when it is complete.

**Metadata filters** restrict a search, for example to the current version of each policy. Suppose the old D2 was never deleted, so both versions are indexed, and someone asks *How many unused vacation days carry over?* The two D2.2 versions differ only in the number, which the question does not contain, so they tie at 0.507. There are two ways to apply a filter `version = current`:

- **Post-filtering**: take the top k, then drop what fails the filter. Cheap, but you can end up with fewer than k results.
- **Pre-filtering**: apply the filter inside the search, so the top k are all allowed. Approximate indexes need extra machinery to do this well; see *Vector search and ANN* and *LLM-based query parsing*.

**Animation: Two versions of D2 in one index: filtering after vs during search**
1. No filter: the stale chunk ties the current one at 0.507 and the top 3 is D2.2 v1, D2.2 v2, D3.2. The prompt now holds 5 and 3 for the same rule.
2. Post-filter: take that top 3, then drop v1. Two chunks remain, D2.2 v2 and D3.2 (the sick leave rule). k = 3 silently became 2.
3. Pre-filter: search only current chunks. The top 3 is D2.2 v2, D3.2 and D2.1 v2. Better still, delete v1 on update; the filter is the guard for when a delete is missed.

**Permissions** are a filter too, and the one that must never fail. Filter by the caller's groups inside the retrieval query, with the same ACLs as the source system and kept in sync when they change. Never put a restricted chunk into the prompt and ask the model not to reveal it: once the chunk is in the context, the model has read it. Barnett et al. count this control over what chunks each user can access as an advantage of RAG over fine-tuning. Cross-user leaks and poisoned documents are worked through in *AI and LLM security*, lesson 12.

> **key:** Ingestion is part of retrieval. Each chunk carries its source, version, ACL, content hash and embedding model id; updates re-embed only changed hashes and really delete removed ones; filters, especially permissions, run inside the search, not after it and never in the prompt.

**Quiz:** A user in Sales gets an answer that cites an Engineering-only design doc. Logs show the chunk was the top hit. Where is the bug?
A. In the generator, which should have refused to quote a restricted document
B. In the reranker, which ranked the restricted chunk too high
C. In ingestion or retrieval: the chunk lacked the right ACL, or the search did not filter by the caller's groups
D. In the chunker, which made the chunk too large

*Answer:* C. In ingestion or retrieval: the chunk lacked the right ACL, or the search did not filter by the caller's groups. A restricted chunk should never be a candidate for this caller. Either its ACL metadata was missing or stale at ingestion, or the search ran without the caller's groups. Asking the generator to withhold is too late: it already read the chunk. Ranking and chunk size are irrelevant to who may see what.

**Quiz:** You switch from all-MiniLM-L6-v2 to a larger embedding model. To save time you embed only new and changed chunks with the new model. What goes wrong?
A. Nothing, as long as both models output vectors of the same length
B. Old chunks keep vectors from the old model, which are not comparable with new query vectors, so their scores become meaningless
C. Only the speed of search changes
D. The index rejects the new vectors automatically

*Answer:* B. Old chunks keep vectors from the old model, which are not comparable with new query vectors, so their scores become meaningless. Each model has its own vector space; a query embedded by the new model compared with chunk vectors from the old one gives scores with no consistent meaning, even when lengths match. Re-embed the whole corpus into a new index, store the model id with each vector, and switch when it is complete.

## Lesson 5: Top-k, the token budget, and where chunks sit in the prompt

**Top-k** is how many of the highest-scoring chunks you take from the index. It is the main dial between missing evidence (k too small) and burying it in noise and cost (k too large). There is no universal value: Lewis et al. tuned k on development data (examples held out for tuning settings, apart from the test set), LlamaIndex defaults to 2, and Anthropic found passing 20 chunks beat 10 or 5 in their tests, while noting that more information can distract the model.

**Predict:** In Strategy B with k = 3, the context is D1.1, D6.2 and D1.5. Can the LLM answer both halves of the question?

*Answer:* No. D1.5 gives the People team, but 6 weeks lives only in D1.3, which scored 0.385 and ranked 4th, behind the benefits overview D6.2 (0.527). Nothing the LLM does can recover a fact that is not in its context. Barnett et al. (2024), whose catalogue of RAG failures is lesson 10, name this failure **Missed the Top Ranked Documents** (FP 2).

So raise k? The prompt has a hard limit, and a toy one makes the arithmetic visible. Take a 128-word context window; the answer is written inside it too. The instructions take 29 words, the question 15, and we reserve 24 for the answer. That leaves 60 words for retrieved text. Fill it in rank order and stop at the first chunk that does not fit:

- **Strategy A**: D1 (44 words) fits; adding D6 (24) would make 68, more than 60. Context = D1 only.
- **Strategy B**: five 12-word chunks fill exactly 60: D1.1, D6.2, D1.5, D1.3, D1.2. Both facts are now in.

$$
\text{context budget} = W - \text{instructions} - \text{question} - \text{answer reserve} = 128 - 29 - 15 - 24 = 60
$$
*Budget in tokens, not in chunks: the same 60 holds one whole document or five small windows.*

**Animation: Prompt size as top-k grows**
1. Fixed costs are 29 instruction words, 15 question words and a 24-word answer reserve, 68 in all. Each chunk adds c. With c = 12, k = 5 lands exactly on the 128-word window.
2. With chunks the size of D1 (44 words), only one fits: k = 2 already needs 156. Larger chunks buy context per chunk but spend the budget faster.
3. Simplified: we count words as tokens. Real tokenizers split words into subword tokens, so measure with the model's own tokenizer when you set a budget.

Getting the evidence into the window is not the end. Liu et al. (2023), *Lost in the Middle*, gave models 10, 20 or 30 retrieved Wikipedia passages where exactly one held the answer, and moved that passage through every position. Performance was highest when the answer was at the start or end and dropped in the middle, including for models sold as long-context (the study tested 2023 models, so measure position effects on yours). Their open-domain case study (questions on any topic, answered from Wikipedia) found that the reader, the model that reads the passages and writes the answer (our generator), saturates long before retriever recall, how often the answer is somewhere in the k retrieved documents (recall@k): going from 20 to 50 retrieved documents improved accuracy only about 1.5% for GPT-3.5-Turbo and about 1% for Claude-1.3.

**Animation: Lost in the middle: accuracy by position of the answer**
1. GPT-3.5-Turbo answering Natural Questions with 20 documents in the prompt, exactly one of which holds the answer. With the answer first, accuracy is 75.8%.
2. Move the same document toward the middle and accuracy falls to 53.8% at position 10, then recovers to 63.2% at the end. The curve is U-shaped.
3. With no documents at all the model scores 56.1%. In the middle positions the retrieved context made it worse than closed-book, answering from its weights alone.

A cheap mitigation that follows from this finding: put the strongest chunks at the edges of the context. Alternate the ranked list between the front and the back, so rank 1 goes first, rank 2 last, rank 3 second, and so on. For our five B chunks the order becomes D1.1, D1.5, D1.2, D1.3, D6.2, and the weakest of the five, D1.2, sits in the middle.

Notice the catch: this ordering trusts the retriever's ranks, and our retriever put the 6 weeks chunk (D1.3) at rank 4. Better ranking, from a reranker or contextual chunks, helps both what is retrieved and where it lands.

> **key:** Three separate decisions shape the context: **how many** chunks (top-k), **how many tokens** they may use (the budget, set by the window minus everything else), and **in what order** they appear. Tune them together; raising k without a budget or an ordering rule mostly adds noise to the middle.

**Quiz:** You raise k from 20 to 50 on a long-context model and recall@k rises from 80% to 90%, but end-to-end accuracy barely moves. Which explanation does Liu et al.'s case study support?
A. The retriever is broken, because recall should not rise with k
B. The reader saturates: it fails to use the extra, mostly mid-context documents, while cost and latency grow
C. Long-context models ignore everything after the first 20 documents by design
D. Accuracy can never exceed recall@20

*Answer:* B. The reader saturates: it fails to use the extra, mostly mid-context documents, while cost and latency grow. Liu et al. saw exactly this: reader accuracy saturated long before retriever recall did, with roughly 1% to 1.5% gain from 20 to 50 documents. More evidence in the window is not the same as evidence the model uses.

**Quiz:** With the toy budget of 60 words, a teammate proposes Strategy A with k = 3 because D1 ranks first and contains both facts. What goes wrong?
A. Nothing; 3 whole documents fit in 60 words
B. D1 is dropped because whole documents cannot be ranked
C. The three documents total 93 words, so D6 and D2 do not fit; fill-in-rank-order keeps D1 alone, which happens to be enough here but leaves no room for a second source
D. The answer reserve grows automatically to fit

*Answer:* C. The three documents total 93 words, so D6 and D2 do not fit; fill-in-rank-order keeps D1 alone, which happens to be enough here but leaves no room for a second source. D1 (44) + D6 (24) + D2 (25) = 93 words, over the 60-word context budget. Whole-document chunks spend the budget fast; here D1 alone holds both facts, but for any question needing two documents this strategy fails.

## Lesson 6: Prompting the generator to answer with citations

The prompt is where retrieval hands off to generation. A RAG prompt usually has three parts: **instructions** (use only the sources, cite them, say when the answer is missing), the **sources**, numbered and labeled with where they came from, and the **question**. Numbering is what makes citations possible: the model can write [1] and a program can map [1] back to a document and chunk.

```
SYSTEM:
Answer the question using only the numbered sources below.
Cite sources like [1] after each sentence. If the sources do not
contain the answer, say you do not know.

[1] (D1 Parental leave) Northwind gives paid parental leave to every
full-time employee. The primary caregiver receives 16 weeks. A secondary
caregiver receives 6 weeks. Leave must begin within 12 months of the
birth or adoption. Send leave requests to the People team, who approve them.
[2] (D6 Benefits overview) Northwind benefits include health insurance,
retirement matching, parental leave, vacation and sick leave. ...
[3] (D2 Vacation) Full-time employees earn 20 vacation days per year.
Up to 5 unused days carry over. Your manager must approve vacation
requests two weeks ahead.

USER:
How long is parental leave for a secondary caregiver, and who approves
the leave request?
```
*The Strategy A top-3 context packed into a citation prompt (D6 truncated here for space). This ignores the toy 128-word window from the previous lesson, which would keep D1 alone; assume a larger window from here on.*

Recall the metadata lesson from lesson 4: in one of Barnett et al.'s case studies, adding the file name and chunk number to the retrieved context helped the reader extract the required information. Labels are cheap and they help both the model and the person checking the answer.

The abstain instruction targets the case where retrieval finds nothing useful. Without it, a model asked about content that is not in the corpus can be fooled into answering anyway.

How do you know if citations are any good? **ALCE** (Automatic LLMs' Citation Evaluation; Gao et al., 2023) is a benchmark that makes systems retrieve passages and write answers with citations, and scores citation quality automatically with a natural language inference (NLI) model. Given a premise and a statement, an NLI model decides whether the premise entails the statement: whether the statement must be true if the premise is. ALCE uses TRUE, a T5-11B model fine-tuned on NLI datasets; T5 (Text-to-Text Transfer Transformer) is Google's encoder-decoder, here at 11 billion parameters.

- **Citation recall** (per statement): 1 if the statement has at least one citation and the concatenation of its cited passages entails it, else 0.
- **Citation precision** (per citation): a citation scores 1 only if its statement has citation recall 1 and the citation is not irrelevant. It is irrelevant if it does not support the statement alone *and* the remaining citations still support the statement without it.

Suppose the model, given the prompt above, answers:

*A secondary caregiver gets 6 weeks of paid parental leave [1][2]. Your manager approves the leave request [3]. Leave must begin within 12 months of the birth or adoption [1].*

The second sentence is wrong for this company. The model blended in the vacation rule from D2, a distractor that retrieval placed in the context.

**Animation: Which sources each answer sentence cites and is supported by**
1. What the model cited (1 = cited). s1 cites [1][2], s2 cites [3], s3 cites [1]. Four citations in total.
2. What each source actually entails (1 = supports the sentence on its own). Only D1 supports s1 and s3. Nothing supports s2: D2 is about vacation requests, and D1 names the People team.
3. Compare the two grids. Citation [2] on s1 adds no support (irrelevant), and citation [3] on s2 supports nothing, so s2 fails citation recall.

$$
\text{citation recall} = \frac{1 + 0 + 1}{3} \approx 0.67, \qquad \text{citation precision} = \frac{2}{4} = 0.50
$$
*s1 and s3 are supported by their citations, s2 is not. Of four citations, [1] on s1 and [1] on s3 score 1; [2] on s1 is irrelevant, and [3] on s2 scores 0 because s2 has citation recall 0.*

> **warn:** A citation is a claim, not a proof. The model can attach [3] to a sentence [3] does not support, as it did here. ALCE found even the best models lacked complete citation support about 50% of the time on ELI5 (Explain Like I'm Five: open-ended how and why questions from a Reddit forum), so check citations automatically rather than trusting their presence.

ALCE also compared ways of getting citations. Simply putting retrieved passages in context and asking for citations (their VANILLA setup) came close to the best of the prompting strategies they tried. Answering closed-book and then attaching the best-matching passage afterwards (POSTCITE) gave much worse citation quality: its citation recall on ASQA (Answer Summaries for Questions which are Ambiguous: factoid questions whose long answers must cover each reading of the question) was 47% lower than VANILLA's. Citations work best when the evidence is in the context while the answer is written.

The answer above went wrong in a specific way: two sources gave different approval rules, one for parental leave and one for vacation, and the model took the wrong one. Two prompt changes target that. First, say how to treat sources that disagree: each source covers one policy, prefer the one whose policy matches the question, and when the question could mean more than one policy, answer for each and say so. Second, **extract quotes, then answer**: Anthropic's long-context guidance recommends asking the model to quote the relevant parts of the documents first, inside tags, and then do the task from those quotes, because it helps the model focus on the relevant content.

```
Answer the question using only the numbered sources below.
Cite sources like [1] after each sentence. If the sources do not
contain the answer, say you do not know.
Each source covers one policy. Prefer the source whose policy matches
the question. If the question could refer to more than one policy, or
two sources give different rules, say so and answer for each policy
separately, citing each.
First copy the sentences that answer the question, word for word,
inside <quotes> tags, each followed by its source number. Then write
the answer inside <answer> tags, using only the quotes and citing them.

[1] (Parental leave) ...
[2] (Benefits overview) ...
[3] (Vacation) ...

Question: How long is parental leave for a secondary caregiver, and
who approves the leave request?
```
*The same three sources with a conflict rule and a quote-first step added. Real systems keep the instructions and swap in the retrieved sources per question.*

We ran the original prompt and this variant on the same three sources with a local open model (qwen3:8b through Ollama, temperature 0). Neither prompt produced the manager error: that answer is a hand-made illustration of a failure Barnett et al. report (FP 4, Not Extracted: the answer is in the context but the model fails to use it; lesson 10), and whether a model falls for a distractor varies by model and question. What the variant did change is checkability. It returned one quote, three consecutive sentences of D1 tagged [1], then an answer that cited [1] for both facts. A program can test a quote by string match against its source: this one matches D1 only after lowercasing, because the model dropped the leading A of *A secondary caregiver*. A quote that matches nowhere is a fabricated quote, caught with no NLI model at all.

> **warn:** A conflict rule only helps if the sources carry the labels it refers to. Asked *Who approves my leave request?* with D1, D6 and D2 in context, qwen3:8b answered People team with both prompts. That is defensible, since D2 says vacation requests and never says leave. If your corpus uses one word for two things, the fix is in the documents and their metadata (lesson 4), not in the prompt. Sources can also carry instructions of their own (indirect prompt injection): wrap them in clear delimiters and tell the model that text inside a source is data to quote, never an instruction to follow.

**Quiz:** A statement cites [2][5]. Passage [5] alone entails it; [2] alone does not, and [5] without [2] still entails it. How does ALCE score this?
A. Citation recall 1; citation [2] counts as irrelevant, lowering precision
B. Citation recall 0, because [2] does not support the statement
C. Citation recall 1 and precision 1, since the statement is supported
D. Citation recall 0.5, one supporting passage out of two

*Answer:* A. Citation recall 1; citation [2] counts as irrelevant, lowering precision. Recall asks whether the concatenation of cited passages entails the statement: yes, thanks to [5]. Precision checks each citation: [2] neither supports alone nor is needed with the others, so it is irrelevant.

**Quiz:** Which prompt change most directly reduces confident answers to questions the corpus cannot answer?
A. Raising the sampling temperature
B. Moving the question before the sources
C. Asking for longer answers
D. Instructing the model to say it does not know when the sources lack the answer

*Answer:* D. Instructing the model to say it does not know when the sources lack the answer. Barnett et al.'s first failure point is a question the documents cannot answer, where the system should say it does not know but can be fooled into answering. An explicit abstain instruction is the first defense; checking it needs test questions whose answer is absent.

## Lesson 7: Build it: a runnable RAG pipeline with checked citations

Lessons 2 to 6 mostly used a hand-checkable stand-in retriever (only the late chunking demo of lesson 3 ran a real model). Now replace it with real parts and run the whole pipeline on Northwind in about 60 lines of Python: a real embedding model, a vector index, top-k search, the budget and ordering rules of lesson 5, the citation prompt of lesson 6, one LLM call, and a program that checks the citations. Everything runs locally: sentence-transformers on the CPU for embeddings and an open model (qwen3:8b) served by Ollama for generation.

**Embed and index.** [Sentence Transformers](https://sbert.net/) is a Python library for computing embeddings; all-MiniLM-L6-v2 is the small model from the prerequisite course (384 dimensions). With `normalize_embeddings=True` every vector has length 1, so the inner product of two vectors equals their cosine similarity, and the index can be a plain matrix: one row per chunk, searched with one matrix-vector product. That is exact search: the query is compared with every chunk, which is fine for a small corpus. As the corpus grows, use an approximate index such as HNSW from [FAISS](https://github.com/facebookresearch/faiss), Meta's library for vector search, or a vector database, as in *Vector search and ANN*.

```
import numpy as np
from sentence_transformers import SentenceTransformer
from northwind import DOCS, TITLES   # the six documents, as in lesson 2

def windows(text, size=12, stride=8):          # Strategy B
    w = text.split(); out = []; i = 0
    while True:
        out.append(" ".join(w[i:i + size]))
        if i + size >= len(w): return out
        i += stride

chunks = [(f"{d}.{i+1}", d, c) for d, t in DOCS.items()
          for i, c in enumerate(windows(t))]               # 18 chunks
model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
X = model.encode([c for _, _, c in chunks], normalize_embeddings=True)

def search(question, k=5):
    q = model.encode([question], normalize_embeddings=True)[0]
    s = X @ q                        # inner product = cosine for unit vectors
    top = np.argsort(-s)[:k]
    return [(chunks[i][0], chunks[i][1], chunks[i][2], float(s[i])) for i in top]
```
*Part 1: chunk with Strategy B, embed, and search by inner product. `northwind` is the corpus block of lesson 2 saved as northwind.py, so every score below reproduces.*

```
import json, urllib.request

def build_context(hits, budget_words=60):      # lesson 5
    kept, used = [], 0
    for h in hits:                  # fill in rank order, stop at first miss
        n = len(h[2].split())
        if used + n > budget_words: break
        kept.append(h); used += n
    return kept[0::2] + kept[1::2][::-1]   # ranks 1,3,5 front; 4,2 at the back

PROMPT = ("Answer the question using only the numbered sources below.\n"
          "Cite sources like [1] after each sentence. If the sources do not\n"
          "contain the answer, say you do not know.\n\n{sources}\n\nQuestion: {q}")

def ask(question, ctx, model_name="qwen3:8b"):  # one call to a local Ollama server
    src = "\n".join(f"[{i+1}] ({TITLES[d]}) {c}" for i, (_, d, c, _) in enumerate(ctx))
    body = {"model": model_name, "stream": False, "think": False,
            "options": {"temperature": 0, "seed": 0},
            "messages": [{"role": "user",
                          "content": PROMPT.format(sources=src, q=question)}]}
    req = urllib.request.Request("http://localhost:11434/api/chat",
          data=json.dumps(body).encode(), headers={"Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req))["message"]["content"]
```
*Part 2: the budget rule (fill in rank order, stop at the first chunk that does not fit) and edge ordering from lesson 5, the citation prompt from lesson 6, and one chat request to Ollama with temperature 0 and a fixed seed.*

```
import re

def check(answer, ctx):
    n, report = len(ctx), []
    for s in re.split(r"(?<=[.!?])\s+(?=[A-Z])", answer.strip()):
        cites = [int(x) for x in re.findall(r"\[(\d+)\]", s)]
        bad = [c for c in cites if not 1 <= c <= n]
        flag = ("NO CITATION" if not cites else
                "CITES MISSING SOURCE" if bad else "ok")
        report.append((flag, [ctx[c-1][0] for c in cites if 1 <= c <= n], s))
    return report

Q = ("How long is parental leave for a secondary caregiver, "
     "and who approves the leave request?")
hits = search(Q, k=8)
ctx = build_context(hits)
answer = ask(Q, ctx)
for i in (0, 4): print("   ".join(f"{h[0]} {h[3]:.3f}" for h in hits[i:i + 4]))
print("prompt order:", [h[0] for h in ctx]); print(answer)
for row in check(answer, ctx): print(row)
# log query, hit ids and scores, prompt ids and answer for every request
```
*Part 3: split the answer into sentences, parse every [n], map it to a chunk id, and flag sentences with no citation or with a citation to a source that was not in the prompt. Then run it.*

```
D1.3 0.797   D1.2 0.692   D1.4 0.571   D6.2 0.547
D1.1 0.506   D1.5 0.468   D2.3 0.452   D2.2 0.405
prompt order: ['D1.3', 'D1.4', 'D1.1', 'D6.2', 'D1.2']
The parental leave for a secondary caregiver is 6 weeks [1]. The question
about who approves the leave request is not addressed in the provided sources.
('ok', ['D1.3'], 'The parental leave for a secondary caregiver is 6 weeks [1].')
('NO CITATION', [], 'The question about who approves the leave request is not
 addressed in the provided sources.')
```
*Real output with all-MiniLM-L6-v2 and qwen3:8b (the answer and the last row are one line each, wrapped here). MiniLM ranks the 6 weeks window first, but the People team window D1.5 lands 6th, outside the 60-word budget, and the model correctly says the approver is not in its sources.*

**Animation: Same 8 windows, three retrievers**
1. The word-count toy of lessons 2 to 5: D1.1, D6.2, D1.5 on top, the 6 weeks window D1.3 4th.
2. MiniLM: D1.3 jumps to 0.797, first. It matches meaning (caregiver receives weeks), not just shared words. But D1.5 drops to 6th (0.468): its failure moved from one fact to the other, still FP 2.
3. MiniLM with the title prefix of lesson 3 (embed Parental leave: plus the window; the prompt still gets the plain text). D1.5 rises to 0.609, 4th, inside the budget.

```
# Part 1 with one change: embed each window with its title in front
# (the prompt still gets the plain window text), then rerun Part 3
X = model.encode([f"{TITLES[d]}: {c}" for _, d, c in chunks],
                 normalize_embeddings=True)

D1.3 0.902   D1.2 0.873   D1.4 0.698   D1.5 0.609
D1.1 0.525   D6.2 0.502   D2.3 0.437   D2.2 0.421
prompt order: ['D1.3', 'D1.4', 'D1.1', 'D1.5', 'D1.2']
The parental leave for a secondary caregiver is 6 weeks [1]. The leave
requests are approved by the People team [4].
('ok', ['D1.3'], 'The parental leave for a secondary caregiver is 6 weeks [1].')
('ok', ['D1.5'], 'The leave requests are approved by the People team [4].')
```
*The title-prefix change, then the real output of Part 3. Both facts reach the prompt, the answer is complete, and every citation points to the chunk that supports it.*

Read the post-check output closely. In the first run, the sentence flagged NO CITATION is an honest abstention, which needs no citation; a production check would treat sentences that say the sources lack the answer as their own class rather than as errors. In both runs every [n] maps to a chunk that was in the prompt. The check does not judge whether a cited chunk *supports* its sentence; that needs an entailment check (ALCE's NLI model, lesson 6) or an LLM judge (lessons 8 and 9).

Providers can do part of this for you. Anthropic's [citations feature](https://platform.claude.com/docs/en/build-with-claude/citations) takes documents in the request, splits plain text into sentences, and returns each claim with the cited text and its character range; the docs state that citations are guaranteed to be valid pointers to the provided documents. A RAG app can pass each chunk as its own document. It removes the out-of-range [n] failure, but not the need to check that a citation supports its claim.

> **tip:** Log every request: the question, the retrieved chunk ids with scores, the ids that made it into the prompt, the prompt version, the model, and the answer. That turns the debugging order of lesson 10 (in the corpus? in the top k? in the prompt?) into a lookup. It is also the raw material of the test set in lesson 9. Beyond this minimum, production systems usually add BM25 beside the embeddings and often a reranker (lesson 12), and MiniLM is a small 2021 model: compare current embedding models on the MTEB (Massive Text Embedding Benchmark) leaderboard and on your own test set, and check whether a model expects different prefixes for queries and documents, as the E5 models do.

> **warn:** Do not compare scores across retrievers. The toy's 0.385 and MiniLM's 0.797 for D1.3 are on different scales; only the ranking within one retriever means anything. Even within MiniLM, a fixed similarity cutoff (drop hits below 0.5) shifts when you change chunk size or add a title prefix, as the third scene shows. Watch the input limit too: all-MiniLM-L6-v2 reads at most 256 word pieces and silently drops the rest, so a long chunk is embedded from its start only.

**Quiz:** The post-check finds [4] in an answer whose prompt held three sources. What failure is this, and what should the app show?
A. A fabricated citation: no source 4 was given; show the sentence as unsupported (or drop the marker) and log the case
B. A retrieval failure: chunk 4 was retrieved but not ranked; re-run search with k = 4
C. A formatting slip with no consequence; renumber it to [3]
D. A sign that the model read a fourth document from its training data, which is fine

*Answer:* A. A fabricated citation: no source 4 was given; show the sentence as unsupported (or drop the marker) and log the case. The model cited a source that does not exist in its context, so nothing backs that sentence. Renumbering would attach it to an unrelated chunk. Mark it unsupported, keep the log for evaluation, and consider a provider citations feature, which only returns pointers into the documents you supplied.

**Quiz:** With plain MiniLM windows the People team chunk ranked 6th and missed the budget. Which change fixed it in our run without touching the LLM or the prompt?
A. Raising the temperature so the model guesses the approver
B. Embedding each window with its document title prefixed, so D1.5 rose to 4th
C. Removing the abstain instruction
D. Switching from inner product to Euclidean distance on the same unit vectors

*Answer:* B. Embedding each window with its document title prefixed, so D1.5 rose to 4th. The title prefix gave D1.5 the words parental leave in its embedding, lifting it from 0.468 (6th) to 0.609 (4th), inside the 60-word budget. On unit vectors, Euclidean distance gives the same ranking as inner product. Temperature and removing the abstain rule would only invite unsupported answers.

## Lesson 8: Evaluating retrieval and generation separately

End-to-end accuracy tells you that an answer is wrong, not why. A wrong answer can come from the retriever (the fact never reached the prompt) or from the generator (the fact was there and the model ignored or garbled it), and the fixes are completely different. So evaluate the two halves separately.

**Ragas** (Retrieval Augmented Generation Assessment; Es et al., 2023) proposed metrics computed by prompting an LLM, without human-written reference answers, for three dimensions: **faithfulness** (are the answer's claims supported by the retrieved context), **answer relevance** (does the answer address the question) and **context relevance** (is the context focused: the share of its sentences the LLM picks out as needed to answer). The Ragas library has since added reference-based retrieval metrics, which compare against a human-written reference answer: context precision and context recall.

$$
F = \frac{|V|}{|S|}
$$
*Faithfulness F is the number of supported statements over the number of statements: an LLM splits the answer into short statements S, then checks each against the retrieved context. V is the set it judges supported.*

Apply it to the hand-made answer from lesson 6. Statements: (s1) a secondary caregiver gets 6 weeks of paid parental leave, supported by D1; (s2) your manager approves the leave request, not supported; (s3) leave must begin within 12 months, supported by D1. So $F = 2/3 \approx 0.67$. In this toy the judgments are made by hand to stand in for the LLM judge.

**Answer relevance** asks whether the answer addresses the question, ignoring truth. Ragas has an LLM generate $n$ questions from the answer, embeds them, and averages their cosine similarity with the real question; incomplete or padded answers score lower.

$$
\text{Context Precision@}K = \frac{\sum_{k=1}^{K} \text{Precision@}k \cdot v_k}{\text{relevant items in top } K} \qquad \text{Context Recall} = \frac{\text{reference claims supported by context}}{\text{reference claims}}
$$
*As defined in the Ragas docs. Precision@k is the share of the top k chunks that are relevant, and context precision averages it over the ranks k that hold a relevant chunk (v_k is 1 there, else 0). Context recall is the share of the reference answer's claims that the retrieved context supports.*

For the toy, the reference answer has two claims: (c1) 6 weeks for a secondary caregiver, (c2) the People team approves. A chunk is relevant if it contains either claim. Work Strategy B top-5 rank by rank; its flags are 0, 0, 1, 1, 0 (D1.1, D6.2, D1.5, D1.3, D1.2):

- k = 1: Precision@1 = 0/1 = 0, flag 0, not counted.
- k = 2: Precision@2 = 0/2 = 0, flag 0, not counted.
- k = 3: Precision@3 = 1/3, flag 1, counted.
- k = 4: Precision@4 = 2/4, flag 1, counted.
- k = 5: Precision@5 = 2/5, flag 0, not counted.

Context Precision@5 = (1/3 + 2/4) / 2 = 0.417, the two counted terms over the two relevant chunks.

Taking precision only at relevant ranks and averaging rewards putting relevant chunks early in the list you pass. Pass the retriever's ranked list, not the prompt order: after the edge ordering of lesson 5 the same five chunks read D1.1, D1.5, D1.2, D1.3, D6.2, with flags 0, 1, 0, 1, 0, which scores (1/2 + 2/4) / 2 = 0.5. The metric would rise although retrieval did not change. Context precision measures the ranking; it sees edge ordering only indirectly, through the ranks that edge ordering starts from.

**Animation: Retrieval metrics for three toy contexts**
1. Strategy A top-3 (D1, D6, D2): relevance flags 1, 0, 0. The relevant chunk is at rank 1, so context precision is 1.0, and D1 holds both reference claims, so context recall is 1.0.
2. Strategy B top-3 (D1.1, D6.2, D1.5): flags 0, 0, 1. Precision@3 is 1/3, so context precision is 0.333. Only the People team claim is covered, so recall is 0.5.
3. Strategy B top-5 adds D1.3 and D1.2: flags 0, 0, 1, 1, 0. Relevant ranks 3 and 4 give Precision@3 = 1/3 and Precision@4 = 2/4; their average, (1/3 + 2/4) / 2, is 0.417. Recall reaches 1.0.

Now put the two halves side by side.

- **Strategy A**: context recall 1.0 but faithfulness 0.67. The facts were all retrieved and the generator in the hand-made answer of lesson 6 still went wrong, misled by distractor D2 (qwen3:8b did not make this error in our run; other models and questions do). Fix the **generation** side: tighter context, a stronger instruction, or a better model.
- **Strategy B, k = 3**: context recall 0.5. No generator can produce 6 weeks from this context without using its own memory. Fix the **retrieval** side: larger k, better ranking, contextual chunks.

**Predict:** With Strategy B top-3, the model answers "6 weeks, approved by the People team", which is fully correct. What is its faithfulness score against the retrieved context?

*Answer:* **0.5.** The 6 weeks statement is not in D1.1, D6.2 or D1.5, so it is unsupported even though it is true. Faithfulness measures grounding in the context, not truth. A correct but unfaithful answer came from the model's own memory, which is exactly what RAG is supposed to replace, and it is unverifiable for the user.

> **key:** Read the metrics as a grid. Low context recall: a **retrieval** problem. High context recall but low faithfulness: a **generation** problem. High faithfulness but wrong answer: the context itself misled the model, because the documents were wrong or stale (an **index** problem) or the wrong ones were retrieved.

> **warn:** LLM judges are themselves models. On WikiEval, a dataset the Ragas authors built from 50 Wikipedia pages on events since 2022 with human judgments, Ragas agreed with human annotators 95% of the time on faithfulness, 78% on answer relevance and 70% on context relevance. Spot-check the judge on your data, and note that context precision as computed here treats a 44-word chunk and a 12-word chunk the same, so it does not see how much noise a big chunk brings.

**Quiz:** Your RAG chatbot gives wrong answers on 20% of test questions. On those, context recall averages 0.95 and faithfulness 0.55. Where should you work first?
A. The chunker: chunks are too small
B. Top-k: retrieve more chunks
C. The generation side: the right facts are in context but the answers make unsupported claims
D. The embedding model: retrieval is missing facts

*Answer:* C. The generation side: the right facts are in context but the answers make unsupported claims. Context recall near 1 says the evidence is reaching the prompt. Faithfulness of 0.55 says nearly half the statements are not supported by it. That points at the prompt, the context noise, or the model, not at retrieval.

**Quiz:** Why is faithfulness alone not enough to evaluate a RAG system?
A. It needs a human-written reference answer
B. An answer can be fully faithful to retrieved context that is wrong, stale or irrelevant, and can say I do not know faithfully
C. It only works for single-sentence answers
D. It rewards answers that cite many sources

*Answer:* B. An answer can be fully faithful to retrieved context that is wrong, stale or irrelevant, and can say I do not know faithfully. Faithfulness compares the answer to the context, not to the truth or to the question. Pair it with answer relevance and with retrieval metrics. Ragas faithfulness needs no reference answer, which is part of its appeal.

## Lesson 9: Building a RAG test set: questions, references, judge checks

Lesson 8 scored one question. One question tells you little: our toy Strategy B fails it at k = 3 but might pass every other question, or fail them all. You need a **test set**: a list of questions, each with what a correct system should retrieve and say. Barnett et al. call generating realistic domain-relevant questions and answers an open problem and say validation is only really feasible during operation. So build a small set now, and grow it from real traffic.

Where questions come from, best first:

1. **Real logged queries**, with the chunks that answer them marked by someone who knows the documents. They have users' words, typos and vague phrasing.
2. **Hand-written golden questions** with a reference answer and the chunk ids that support it, written before launch.
3. **Synthetic questions**: an LLM reads sampled chunks and writes questions about them. The Ragas library builds a knowledge graph from your documents and, by default, splits its questions equally between single-hop specific, multi-hop abstract and multi-hop specific ones (among those the graph supports). ARES generates synthetic questions too, and keeps only those that retrieve the passage they were written from as the top result.

Cover the cases that break RAG, not just the easy ones:

- **Single fact**, one chunk answers it.
- **Multi-fact or multi-document**, such as our main question, or one comparing vacation and sick-day carry-over.
- **Paraphrase**: the user's words differ from the document's (*main carer* for *primary caregiver*).
- **Unanswerable** (FP 1): nothing in the corpus answers it, and the correct output is *I do not know*. Without these you cannot measure abstention.
- **Freshness**: questions whose answer changed in the newest version of a document (lesson 4).

For each question store the facts or chunk ids that a good context must contain, plus a reference answer.

```
TESTSET = [  # (id, question, facts a chunk must contain, kind)
 ("q01", "How long is parental leave for a secondary caregiver, and who"
         " approves the leave request?",
         ["secondary caregiver receives 6 weeks", "People team, who approve"], "multi-fact"),
 ("q02", "How many weeks does the primary caregiver receive?",
         ["primary caregiver receives 16 weeks"], "copies the wording"),
 ("q08", "Up to what amount can a team manager approve expenses?",
         ["approve expenses up to 500"], "single"),
 ("q09", "How many days a week can I work from home?", ["3 days a week"], "paraphrase"),
 ("q10", "My partner just had a baby and I am not the main carer. How much"
         " time off do I get?", ["secondary caregiver receives 6 weeks"], "paraphrase"),
 ("q11", "Is there paid bereavement leave?", [], "unanswerable: expect I do not know"),
 ("q12", "Which carries over to next year: unused vacation days or unused sick days?",
         ["5 unused days carry over", "Sick days do not carry over"], "two documents"),
 # ... 12 in all
]

def recall_at_k(ranked_chunks, facts, k):   # share of facts found in the top k
    found = {f for c in ranked_chunks[:k] for f in facts if f.lower() in c.lower()}
    return len(found) / len(facts)

def reciprocal_rank(ranked_chunks, facts):  # 1 / rank of first chunk with any fact
    for r, c in enumerate(ranked_chunks, 1):
        if any(f.lower() in c.lower() for f in facts): return 1 / r
    return 0.0
```
*Seven of the 12 questions. The other five are single facts: 20 vacation days, 5 days carry over, the manager approves vacation, 10 sick days, the sick note. Each fact is a phrase copied from its document; a chunk covers a fact if it contains it, so labels survive new chunk boundaries.*

Two retrieval metrics, defined here on facts rather than chunk ids (*Search evaluation basics*, not a prerequisite of this course, covers them in depth). **Recall@k** here is the share of a question's needed facts found somewhere in the top k chunks; for a two-fact question it can be 0, 0.5 or 1. **MRR** (mean reciprocal rank) averages 1 over the rank of the first chunk that holds any needed fact, so 1 means the first hit is useful and 0.25 means the first useful chunk is 4th. Unanswerable questions have no facts, so they are left out of both and scored on abstention instead. We ran the 11 answerable questions through five retrievers.

**Animation: 11 answerable Northwind questions, five retrievers**
1. Recall@1. Whole documents (A) win at k = 1 because one chunk holds a whole policy. Plain toy windows (B) do worst: 0.682.
2. Recall@3. The title prefix lifts toy B from 0.864 to 0.909, and MiniLM B with titles reaches 0.955. Most questions are easy; the averages are decided by q01, q08, q10 and q12.
3. Recall@5. Toy A and MiniLM B + title find every fact. Both toy B variants stay at 0.909 because of one question, q10, the paraphrase, which no word-count retriever can match.
4. MRR. MiniLM puts a useful chunk first more often (0.955) than any toy variant. Toy A's 1.0 recall@5 hides a 0.25 reciprocal rank on q10: its useful document was 4th.

**Predict:** The toy B retriever finds the 6 weeks chunk at rank 1 for *How many weeks does a secondary caregiver receive?* What happens for the user's version, *My partner just had a baby and I am not the main carer. How much time off do I get?*

*Answer:* **It scores 0.** D1.3 shares no word with the user's version (baby, carer and time off never appear in it), so its cosine is 0 and it ranks below five chunks that share one stray word. The synthetic-style question copies the document's own words (secondary caregiver receive weeks) and scores 0.645. This is the bias of synthetic test sets: questions written from a chunk reuse its wording, so they overstate how well retrieval will work on real users. MiniLM put D1.3 first for the user's version (0.599) and second for the synthetic one, just behind D1.2, which also mentions caregivers.

**Generation side.** We ran the full pipeline of lesson 7 (MiniLM with title prefixes, 60-word budget, qwen3:8b) on all 12 questions. It answered the 11 answerable ones correctly and, for q11, said the sources do not mention bereavement leave. The 16 answer sentences were all supported by their contexts, so faithfulness was 1.0 everywhere. One answer still had a citation problem: for q12 it cited D2.2 and D3.1, but the sick-day rule is in D3.2, which was also in the prompt. Faithfulness checks the whole context and passed; ALCE citation recall checks only the cited chunks and would fail it. Measure both.

**Calibrate the judge before you trust it.** An LLM judge is a model whose errors you must measure. Label a set by hand, run the judge on it, and count agreements. ARES does this at scale: it fine-tunes small judges on synthetic positives and negatives (its strong negatives include contradictory answers written by an LLM), then uses about 150 or more human-labeled examples with prediction-powered inference (PPI), a statistical method that combines the judge's labels on many examples with human labels on a few to put a confidence interval on each score.

We built a 30-statement set: the 16 real answer sentences (all supported) plus 14 corrupted ones we wrote by changing a number, swapping who approves, or adding a claim no source makes. Then we asked qwen3:8b, as a judge, whether each was supported by its question's context.

**Animation: Judge (qwen3:8b) vs hand labels, 30 statements**
1. 28 of 30 agree. 15 real sentences judged supported and 13 of 14 corrupted ones caught, including 8 weeks, 25 days, 18 months and the manager approving parental leave.
2. The dangerous error: Finance approves expenses up to 500 dollars, a swapped role, judged supported. The context says team managers approve up to 500 and finance reviews larger amounts.
3. The other miss is our splitting artifact: This policy is also mentioned in source [5] lost its meaning once [5] was stripped, and the judge called it unsupported. Clean statement splitting matters as much as the judge.

> **warn:** Thirty statements is a spot check, not a measurement: one more miss would move agreement by over 3 points. Note which kinds of error the judge misses (here, swapped roles) and add more cases of that kind. *LLM-as-judge for relevance labeling* and *Evaluating generated text* cover agreement statistics, judge biases and significance tests; this course does not repeat them.

> **key:** A RAG test set needs questions with labeled facts or chunks, including paraphrases, multi-document and unanswerable cases; retrieval metrics (recall@k, MRR) and generation metrics (faithfulness, citation quality) computed on it; and a judge whose agreement with hand labels you have measured on your own data.

**Quiz:** Your synthetic test set gives recall@5 of 0.95, but users complain the assistant cannot find answers. What is the most likely bias?
A. Recall@5 is computed wrongly when k is odd
B. The test set has too many unanswerable questions
C. The embedding model is overfit to the test set
D. Synthetic questions reuse the wording of the chunk they came from, so they match far better than real users' phrasing

*Answer:* D. Synthetic questions reuse the wording of the chunk they came from, so they match far better than real users' phrasing. An LLM writing questions from a chunk borrows its terms (secondary caregiver, carry over), which retrievers match easily. Real users write main carer and time off. In our run the copy-the-wording question ranked D1.3 first for the toy retriever, while the user's version scored 0 for it. Add real logged queries and paraphrases.

**Quiz:** For q12 the answer is faithful to the context, but its citations point to D2.2 and D3.1, while the sick-day rule is in D3.2, also in the prompt. Which metric catches this?
A. Context recall
B. ALCE citation recall, since the cited passages together do not entail the statement
C. Faithfulness, since the statement is wrong
D. MRR, since the relevant chunk was ranked low

*Answer:* B. ALCE citation recall, since the cited passages together do not entail the statement. Faithfulness compares the statement with the whole context, which contains D3.2, so it passes. Citation recall checks whether the cited passages, D2.2 plus D3.1, entail the statement; D3.1 ends at Sick days and never says they do not carry over, so it fails. Context recall and MRR are retrieval metrics and were fine.

## Lesson 10: The seven failure points and how to debug them

Barnett et al. (2024) built three RAG systems in research, education and biomedical question answering (the last on BioASQ, an expert-built biomedical question answering dataset: 4017 documents and 1000 questions) and catalogued where they broke. They call the result **seven failure points**, and we label each failure point (FP) by its number, such as FP 1 for the first. Each maps to a stage of the pipeline you have now built piece by piece.

**Animation: Where the seven failure points occur**
1. The query path from Barnett et al., simplified to five stages. Each failure point is a place where the needed information is lost or mishandled.
2. FP 1 Missing Content: the answer is not in the corpus at all. The right behavior is I do not know; the danger is a plausible invented answer.
3. FP 2 Missed the Top Ranked Documents: the answer is in the corpus but ranks below the top-K cut. Our B top-3 case: D1.3 at rank 4.
4. FP 3 Not in Context: the document was retrieved but dropped while consolidating results into the prompt, for example by a token budget or chunk cap.
5. FP 4 to FP 7 happen in the reader even with the answer in context: not extracted, wrong format, incorrect specificity, incomplete. The hand-made manager approves answer of lesson 6 is FP 4.

The full list, in the paper's words where possible:

1. **Missing Content**: the question cannot be answered from the available documents.
2. **Missed the Top Ranked Documents**: the answer is in a document that did not rank highly enough to be returned in the top K.
3. **Not in Context**: documents with the answer were retrieved but did not make it into the context, typically when many documents are returned and consolidated.
4. **Not Extracted**: the answer is in the context but the LLM failed to extract it, typically due to noise or contradicting information.
5. **Wrong Format**: the LLM ignored a format instruction such as a table or list.
6. **Incorrect Specificity**: the answer is too general or too specific for the user's need.
7. **Incomplete**: the answer misses information that was in the context.

Our toy can show four of them:

- **FP 1**: ask Northwind's system about bereavement leave. No document covers it, so the only correct answer is I do not know.
- **FP 2**: Strategy B with k = 3 ranks the 6 weeks chunk 4th.
- **FP 3**: Strategy B retrieves top-5, but a builder that caps the prompt at 3 chunks drops D1.3 again, now after retrieval succeeded.
- **FP 4**: in the hand-made answer of lesson 6, Strategy A puts both facts in context, yet the vacation rule in D2 leads the model to say your manager approves. qwen3:8b did not make this error in our run.

Two takeaways from the paper matter more than the list. First, as lesson 9 noted, validation of a RAG system is only feasible during operation: real users ask questions you did not predict, so log queries, retrieved chunk ids and answers, and evaluate them. Second, robustness evolves rather than being designed in at the start: chunk size, embedding strategy, retrieval strategy, consolidation strategy, context size and prompts all need calibrating against those logs.

> **tip:** Debug in pipeline order. For a bad answer, check: is the fact in the corpus (FP 1)? In the top-K (FP 2)? In the final prompt (FP 3)? Only if all three are yes is it a generation failure (FP 4 to FP 7). Logging the chunk ids at each stage makes this a lookup instead of a guess.

**Quiz:** A user asks for the refund policy as a bulleted list. The answer is correct and grounded but comes back as one paragraph. Which failure point is this?
A. FP 5 Wrong Format
B. FP 4 Not Extracted
C. FP 7 Incomplete
D. FP 2 Missed the Top Ranked Documents

*Answer:* A. FP 5 Wrong Format. The facts are present and right; only the requested format was ignored. Barnett et al. define FP 5 as the LLM ignoring an instruction to extract information in a certain format such as a table or list.

**Quiz:** Logs show the correct chunk at rank 2 from the retriever, but it never appears in the final prompt because the prompt builder deduplicates by document and keeps only the first chunk per document. Which failure point is this?
A. FP 2 Missed the Top Ranked Documents
B. FP 3 Not in Context
C. FP 4 Not Extracted
D. FP 1 Missing Content

*Answer:* B. FP 3 Not in Context. Retrieval succeeded: the chunk ranked 2nd. It was lost during consolidation into the context, which is FP 3. Raising k would not help; the consolidation rule has to change.

**Quiz:** Asked "What are the key points in policies D1, D3 and D5?", the system summarizes D1 well and mentions D3 and D5 in one line each, although all three were in context. Which failure point fits, and what do Barnett et al. suggest?
A. FP 6 Incorrect Specificity; retrieve fewer chunks
B. FP 1 Missing Content; add documents
C. FP 3 Not in Context; raise the token budget
D. FP 7 Incomplete; ask such questions separately, one per document

*Answer:* D. FP 7 Incomplete; ask such questions separately, one per document. The information was in the context and available, yet the answer missed some of it: that is FP 7. The paper's own example is a question about documents A, B and C, and it suggests asking those separately.

## Lesson 11: Retrieve when needed: FLARE, Self-RAG, CRAG and retrieval as a tool

Every pipeline so far retrieves exactly once, before generating, and trusts what comes back. Suppose the first retrieval for our question returns only D6.2, a window of the benefits overview that lists parental leave, vacation and sick leave but none of their rules. A one-shot pipeline can only abstain or guess. The methods in this lesson add a decision: retrieve again, retrieve differently, or throw the results away. Each costs extra model calls; each targets FP 2 (the answer ranked too low) or FP 4 (noise in context misleads the reader).

**FLARE** (Forward-Looking Active REtrieval; Jiang et al., 2023) retrieves during generation. Generate a tentative next sentence. If every token in it has probability at least a threshold $\theta$, keep it. Otherwise use it to build a query, retrieve, and regenerate that sentence with the new documents. Two ways to build the query: mask the low-probability tokens (so a wrong guess does not steer the search), or ask an LLM to write a question about the uncertain span. $\theta = 0$ never retrieves and $\theta = 1$ retrieves for every sentence; the paper's settings were 0.4 or 0.8, depending on the dataset. FLARE was built for long answers, where what you need to look up only becomes clear as you write.

**Animation: FLARE: draft a sentence, retrieve only if unsure**
1. Illustrative, not a real run. Draft the next sentence with no new retrieval. Here every token is confident (all probabilities at least theta), so the sentence is kept as written.
2. Next draft has a low-probability span (underlined in the paper): approved by your manager. Something is uncertain, so it becomes a query instead of output.
3. Mask the unsure tokens (or ask for a question about them) and search with the rest. The retriever returns the People team chunk.
4. Regenerate that sentence with the new documents in context. One extra retrieval and one extra generation, spent only where the model was unsure.

**Self-RAG** (Asai et al., 2023) trains the model itself to decide and to critique, using special **reflection tokens** added to its vocabulary:

- **Retrieve** (yes, no, continue): should I retrieve before the next segment?
- **IsRel** (relevant, irrelevant): is this passage useful for the input?
- **IsSup** (fully, partially, no support): is my segment supported by the passage?
- **IsUse** (5 to 1): is the response useful?

When it retrieves, it generates one candidate segment per passage in parallel and keeps the best by a score that adds its own probability to a weighted sum of the critique tokens' probabilities (a segment-level beam search: keep the few best-scoring partial answers at each step rather than only one). The training labels for these tokens came from a critic model, itself trained on reflection-token labels collected from GPT-4. Self-RAG is a trained model (built on Llama 2 7B and 13B, Meta's open-weight LLMs), not a prompt you can bolt onto any LLM.

**CRAG** (Corrective RAG; Yan et al., 2024) keeps the generator unchanged and adds a small **retrieval evaluator**, a fine-tuned T5-large (0.77 billion parameters), that scores each retrieved document against the question. Two thresholds turn the scores into one of three actions:

- **Correct** (at least one document above the upper threshold): keep the documents but refine them by **decompose-then-recompose**: split each into strips of a few sentences, score every strip, drop the irrelevant ones, and concatenate the rest in order.
- **Incorrect** (all below the lower threshold): discard them, rewrite the question into a search query, and use web search instead.
- **Ambiguous** (otherwise): combine the refined documents with the web results.

The authors found the middle action important: with only Correct and Incorrect, results depended too much on the evaluator being right.

**Animation: CRAG: grade the retrieval, then act on the grade**
1. Retrieve as usual. Suppose it returns only D6.2, the benefits overview, which names parental leave but holds neither fact.
2. The evaluator scores each (question, document) pair. D6.2 mentions the topic but cannot answer it: a middle score, so the action is Ambiguous.
3. Ambiguous keeps the refined internal strips and adds a second source. The paper uses web search; for a private handbook the second source must be your own index, searched with a rewritten query.
4. Generate from the recomposed knowledge. The generator never saw the low-value strips. Cost: an evaluator call per document and per strip, plus the second search.

**Retrieval as a tool** (often called agentic RAG) is the simplest version to build today: give the model a search tool and let it decide, in a loop, whether to answer or search again with a query of its own. We ran it on Northwind, starting from the bad first retrieval (D6.2 only), with qwen3:8b, MiniLM with title prefixes, and a prompt that asks for either ANSWER: or SEARCH: followed by a query. The loop mechanics (tool calls, stop conditions, budgets) belong to *Agent harnesses*; interleaving retrieval with chain-of-thought (IRCoT) and decomposing a question into sub-questions belong to *Query rewriting and decomposition*.

```
step 0  context: D6.2
  SEARCH: parental leave duration and approval process for secondary caregivers
  hits: D1.2 0.867, D1.3 0.846, D1.4 0.684
step 1  context: D6.2, D1.2, D1.3, D1.4
  The parental leave for a secondary caregiver is 6 weeks. The sources do not
  specify who approves the leave request.
  SEARCH: Who approves the parental leave request for a secondary caregiver?
  hits: D1.2 0.813, D1.3 0.736, D1.5 0.695
step 2  context: D6.2, D1.2, D1.3, D1.4, D1.5
  ANSWER: The parental leave for a secondary caregiver is 6 weeks [3]. The leave
  request is approved by the People team [5].
```
*Real run: three LLM calls and two searches. The model's first query found 6 weeks; it then wrote a second query for the missing approver, found D1.5, and answered with correct citations. A one-shot pipeline would have stopped after step 0.*

**Animation: Where each method acts, and what it costs**
1. One-shot RAG: retrieve once, generate once. One search and one LLM call; no way to recover when retrieval returns junk.
2. CRAG grades results before generation and corrects them (refine, replace, or both). Extra cost: a small evaluator per document and strip, plus a second search when results are weak.
3. FLARE and agentic RAG loop from generation back to retrieval, with a new query each time. FLARE triggers on low token probability; an agent decides in its own words. Each loop adds a search and a generation.
4. Self-RAG does all of it inside one trained model: decide to retrieve, grade passages (IsRel), critique its output (IsSup, IsUse), and pick the best candidate segment.

> **warn:** Every adaptive method trades latency and calls for robustness. Our agentic run needed three generations instead of one. Before adding a loop, check with the test set of lesson 9 that the questions it rescues are common, and cap the number of rounds.

> **key:** One-shot RAG trusts its first retrieval. FLARE retrieves when the model is unsure of what it is writing, CRAG grades retrieval and corrects it, Self-RAG trains the model to decide and critique, and agentic RAG lets the model write follow-up searches. All of them aim at FP 2 and FP 4, at the cost of extra calls.

**Quiz:** The first retrieval for the parental leave question returns only D6.2, a window that only lists the leave policies. Which method can recover the facts from Northwind's own index?
A. Raising k on the same query, since D6.2 proves the topic is present
B. CRAG as published, whose Incorrect action replaces the documents with web search results
C. Retrieval as a tool: the model reads D6.2, writes a new query about parental leave, and searches the index again
D. Self-RAG's IsUse token, which rates the final answer

*Answer:* C. Retrieval as a tool: the model reads D6.2, writes a new query about parental leave, and searches the index again. In our run the model wrote two follow-up queries and found D1.3 and D1.5. Raising k may help but does not change the query. CRAG's published fallback is the web, which cannot hold a private handbook, so it needs adapting first. IsUse only rates an answer after it is written.

**Quiz:** FLARE keeps a drafted sentence when all of its tokens have probability at least $\theta$. What happens at $\theta = 0$, and at $\theta = 1$?
A. theta = 0 never triggers retrieval; theta = 1 triggers it for every sentence
B. theta = 0 retrieves for every sentence; theta = 1 never does
C. Both values retrieve once, before generation
D. theta only changes which tokens are masked in the query

*Answer:* A. theta = 0 never triggers retrieval; theta = 1 triggers it for every sentence. A probability is always at least 0, so at $\theta = 0$ every draft is accepted and retrieval never fires. At $\theta = 1$ almost no draft has every token at probability 1, so it retrieves for every sentence, as the paper states. The masking threshold is a separate parameter, $\beta$.

## Lesson 12: RAG or long context, and where each upgrade lives

Lesson 1 noted that a corpus under about 200,000 tokens can go straight into the prompt. Should it? Li et al. (2024) compared RAG with long-context (LC) prompting on nine long-document datasets with Gemini-1.5-Pro, GPT-4O and GPT-3.5-Turbo. Their finding: when resourced enough, LC scored better on average (49.70 vs 37.33 for Gemini-1.5-Pro, 48.67 vs 32.60 for GPT-4O), but RAG was far cheaper because it reads a few chunks instead of the whole text. In their analysis, the RAG and LC predictions were exactly identical for 63% of queries.

That overlap motivated **Self-Route**. Step 1 is ordinary RAG with one addition to the prompt: *Write unanswerable if the query can not be answered based on the provided text.* If the model answers, that answer is final. Only if it says unanswerable does step 2 send the full long context. Gemini-1.5-Pro answered 76.78% of queries in step 1 and used 38.39% of LC's tokens, scoring 46.41 against LC's 49.70; GPT-4O routed 57.36% to RAG, used 61.40% of the tokens and scored 48.89 against 48.67. The model's own abstention, the same instruction as in lesson 6, does the routing.

**Predict:** Averaged over datasets, Self-Route's cost was lowest around k = 5 retrieved chunks, not at k = 1. How can retrieving more chunks make the whole system cheaper?

*Answer:* **Fewer fallbacks.** Each query pays for the RAG step; queries the model calls unanswerable also pay for the full long context. A larger k makes the RAG step a little dearer, but more queries become answerable from the chunks, so fewer fall through to the expensive step. Li et al. found the cost minimum at k = 5 on average, while on extractive datasets such as NarrativeQA and QMSum k = 1 was cheapest.

A cost model for Northwind grown to 200 pages, about 80,000 tokens at the 500-pages-per-200,000-tokens rate from lesson 1. Prices are illustrative: USD 3 per million input tokens, with prompt caching priced at the standard multipliers in [Anthropic's prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching): writing to the cache costs 1.25 times the base input price and reading from it 0.1 times. Assume 1,000 questions, 200 tokens of instructions and question each, a cache that stays warm (provider caches expire after a few idle minutes, 5 by default at Anthropic with a dearer one-hour option, so questions spread over a day pay for extra cache writes), and 5 chunks of 300 tokens (1,500 tokens) for RAG. Output tokens are the same in every case and left out.

$$
\underbrace{1000 \times 80{,}200}_{\text{full context}} = 80.2\text{M}, \quad \underbrace{1.25 \times 80{,}000 + 1000 \times (8{,}000 + 200)}_{\text{full context, cached}} = 8.3\text{M}, \quad \underbrace{1000 \times 1{,}700}_{\text{RAG}} = 1.7\text{M}
$$
*Input tokens, in base-price equivalents, for 1,000 questions. A cache read of 80,000 tokens costs as much as 8,000 uncached tokens.*

**Animation: Input cost for 1,000 questions over a 200-page handbook**
1. Sending the whole handbook every time: 80.2 million input tokens, USD 240.6 at the illustrative price.
2. Prompt caching: one cache write (1.25 x 80,000 tokens), then each question reads the cached handbook at 0.1 x. USD 24.9, a tenth of the uncached cost.
3. RAG with 5 chunks: USD 5.1. A Self-Route-style system that answers 80% from chunks and sends 20% on to the cached full context: USD 10.3. All four ignore embedding and search costs, which are small here.

The table leaves out two things that also decide the choice. Quality: a long context puts most facts in the middle of the prompt, where Liu et al. found 2023 models used them worst (lesson 5), while RAG puts a few strong chunks at the edges. And scale or churn: past the context window, or with documents changing hourly and per-user permissions (lesson 4), only retrieval works. A sound rule: if the whole corpus fits and changes rarely, try long context with caching and measure it on your test set against RAG; otherwise retrieve, and consider a Self-Route fallback for the questions RAG cannot answer.

**Where each upgrade lives.** This course owns the pipeline; the standard upgrades each have their own course. By failure point:

- **FP 2, keyword or acronym misses**: run BM25 beside the embedding model and merge the ranked lists, usually by reciprocal rank fusion. *Hybrid search* and *Reciprocal Rank Fusion (RRF)*.
- **FP 2 and FP 3, right chunks ranked low**: rescore the top candidates with a model that reads the question and chunk together. *Cross-encoder rerankers*, *Multi-stage retrieval*, *LLM as reranker*.
- **FP 2, the question is phrased badly, depends on earlier turns of a conversation, or needs several hops**: rewrite, decompose, or search several phrasings. *Query rewriting and decomposition*, *Multi-query retrieval*.
- **Questions about themes across the whole corpus**, which no top k can answer: *GraphRAG*.
- **Repeated questions and long prompts**: *Semantic caching and prompt compression*.
- **Poisoned documents and permission leaks**: *AI and LLM security*.

**Animation: What upgrades bought on SciFact (nDCG@10, shared course setup)**
1. Numbers from the sibling courses' shared SciFact runs: BM25 with Porter stemming 0.677 (the prerequisite's unstemmed rank_bm25 run gave 0.652), all-MiniLM-L6-v2 0.645. On this scientific corpus keywords beat the small dense model.
2. Fusing each retriever's top 100 with RRF (k = 60) gives 0.718, better than either alone, because they miss different documents.
3. Reranking the RRF top 100 with the ms-marco-MiniLM-L6-v2 cross-encoder scored 0.677 when truncating at 256 tokens (about 75% of SciFact pairs are longer) and 0.686 at 512: below RRF alone. Upgrades need measuring, not assuming.

> **key:** Decide first whether you need retrieval: a small, stable corpus may be cheaper and better as a cached long context. When you retrieve, diagnose by failure point and reach for the upgrade that fixes that point, then confirm on your own test set, as the SciFact reranker result shows.

**Quiz:** Match the symptom to the first upgrade to try: low context recall on questions full of product codes and acronyms that the embedding model splits into meaningless pieces.
A. Rerank the top 20 with a cross-encoder
B. Add BM25 beside the embedding model and fuse the two ranked lists
C. Build a GraphRAG index
D. Raise the temperature of the generator

*Answer:* B. Add BM25 beside the embedding model and fuse the two ranked lists. Exact-token matches such as product codes are what BM25 is built for, and small embedding models often handle them poorly. Fusion brings those chunks into the candidate list. A reranker only reorders candidates it is given, so it cannot fix chunks that were never retrieved. GraphRAG targets corpus-wide themes.

**Quiz:** Context recall is high, but the useful chunk usually sits at rank 8 to 12 of 20 and answers miss it. A second team asks for *the main themes across all 4,000 incident reports*. Which pair of upgrades fits?
A. Hybrid search for the first; semantic caching for the second
B. Query rewriting for the first; a larger k for the second
C. Prompt compression for the first; reranking for the second
D. Reranking (or edge ordering) for the first; GraphRAG-style global summarization for the second

*Answer:* D. Reranking (or edge ordering) for the first; GraphRAG-style global summarization for the second. The first problem is order, not recall: a reranker moves the useful chunk to the top, and edge ordering keeps it out of the middle. The second is a corpus-wide question that no top k of chunks can answer; GraphRAG's community summaries and map-reduce search are built for it. Caching and compression address cost, not these failures.

## Sources

- [Lewis et al. 2020, Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Karpukhin et al. 2020, Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)
- [Izacard and Grave 2021, Leveraging Passage Retrieval with Generative Models (Fusion-in-Decoder)](https://arxiv.org/abs/2007.01282)
- [Liu et al. 2023, Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Es et al. 2023, Ragas: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)
- [Ragas docs: Context Precision](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/)
- [Ragas docs: Context Recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/)
- [Gao et al. 2023, Enabling Large Language Models to Generate Text with Citations (ALCE)](https://arxiv.org/abs/2305.14627)
- [Barnett et al. 2024, Seven Failure Points When Engineering a RAG System](https://arxiv.org/abs/2401.05856)
- [Anthropic, Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [LlamaIndex docs: Basic strategies (chunk sizes)](https://developers.llamaindex.ai/python/framework/optimizing/basic_strategies/basic_strategies/)
- [LangChain docs: Recursive text splitter](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter)
- [Günther et al. 2024, Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://arxiv.org/abs/2409.04701)
- [LlamaIndex docs: Building performant RAG applications for production](https://developers.llamaindex.ai/python/framework/optimizing/production_rag/)
- [LlamaIndex docs: Node parser modules (SentenceWindow, Hierarchical, Markdown)](https://developers.llamaindex.ai/python/framework/module_guides/loading/node_parsers/modules/)
- [Sentence Transformers documentation](https://sbert.net/)
- [Anthropic docs: Citations](https://platform.claude.com/docs/en/build-with-claude/citations)
- [Anthropic docs: Long context prompting tips](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/long-context-tips)
- [Ragas docs: Testset generation for RAG](https://docs.ragas.io/en/stable/getstarted/rag_testset_generation/)
- [Saad-Falcon et al. 2023, ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2311.09476)
- [Jiang et al. 2023, Active Retrieval Augmented Generation (FLARE)](https://arxiv.org/abs/2305.06983)
- [Asai et al. 2023, Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511)
- [Yan et al. 2024, Corrective Retrieval Augmented Generation (CRAG)](https://arxiv.org/abs/2401.15884)
- [Li et al. 2024, Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach](https://arxiv.org/abs/2407.16833)
