# Multi-query retrieval: many phrasings, one fused result

Generate several phrasings of a question with an LLM, retrieve each and merge by union or RRF. Design the rewrite strategies, weigh recall against latency and cost, and test on SciFact whether gains survive reranking.

Search and retrieval · Core · 7 lessons · about 90 minutes · https://devdump.katkode.com/courses/multi-query-retrieval

Why it matters: Multiple rewrites are retrieved and fused with RRF.

Prerequisites: [Query rewriting and decomposition](https://devdump.katkode.com/courses/query-rewriting.md), [Reciprocal Rank Fusion (RRF)](https://devdump.katkode.com/courses/rrf.md)

## What you will learn

- Explain why one phrasing of a query misses relevant documents and how multiple phrasings raise first-stage recall
- Trace the generate, parallel retrieve and merge stages, including LangChain and LlamaIndex defaults
- Compute fused RRF rankings and recall@k for a set of per-query lists, and choose union or RRF and a dedup key
- Design rewrites by strategy (paraphrase, keywords, pseudo-answer, core, step-back) with drift and redundancy guards
- Estimate how N affects recall, latency, retriever load and LLM cost, and when caching or a router pays off
- Recognize drift, redundant paraphrases and rerank budgets, and decide when to skip multi-query or decompose instead
- Run a multi-query ablation on BEIR SciFact and check whether first-stage gains survive a cross-encoder reranker

## Lesson 1: Why one phrasing of a question misses relevant documents

A retriever answers the query it is given, not the need behind it. Dense retrieval embeds the query string into one vector and returns its nearest neighbors; BM25 matches its exact terms. Change a few words and you land in a different neighborhood of the index, even though the person wants the same thing.

This is not a rare edge case. In the UQV100 collection, crowd workers were each given a short backstory for one of 100 TREC Web Track topics and asked to write the query they would type. They produced **10,835** queries for those 100 topics, still 4,175 distinct after stopword removal and stemming (as counted by Benham et al.). Penha, Camara and Hauff built a taxonomy of the rewrites seen in UQV100 (such as paraphrases, word order changes and more natural phrasing; they added misspellings because UQV100 had been spell-corrected), generated such variations automatically for queries from TREC-DL-2019 (the 2019 TREC Deep Learning track: web search queries over the MS MARCO collection) and ANTIQUE (non-factoid questions, which need an explanation rather than a short fact, taken from the Yahoo Answers site), and found retrieval pipelines lost about **20%** effectiveness on average under variations that keep the meaning.

The idea of using several phrasings is old. Benham et al. recount that Belkin and colleagues had experienced searchers write several Boolean queries for the same topics and combined their outputs by summing retrieval scores, and that fusing query variations has repeatedly been found to raise effectiveness. **Multi-query retrieval** is the LLM-era version: instead of asking several humans, ask a language model for several phrasings, retrieve with each, and merge the results.

We score retrieval with **recall@k**: of all the documents relevant to the question, the fraction that appear in the first k results. It answers "did we find them", not "how well are they ordered". A **reranker** is a second, slower model that reorders a short candidate list; the strongest common kind is a **cross-encoder**, which reads the query and one document together in a single transformer pass and outputs one relevance score.

**Animation: Toy corpus: one question, five relevant documents**
1. Our running example. The question has five relevant documents: d1, d3, d5, d7 and d8. Everything else in the index (d2, d4, d6, d9 to d15) is not relevant.
2. The user's own phrasing, q0, returns d1, d2, d4, d3, d6. Two of its five results are relevant, so recall@5 = 2/5 = 0.4.
3. d5, d7 and d8 are missing. They are relevant but written in words this phrasing does not reach, so no amount of reranking q0's list can surface them.

$$
\text{recall@}k = \frac{|\,\text{top-}k \cap \text{relevant}\,|}{|\,\text{relevant}\,|}
$$
*For q0 the overlap is d1 and d3: 2 of 5 relevant documents, so 0.4.*

**Predict:** Suppose you rerank q0's five results with a perfect cross-encoder that always puts relevant documents first. What is recall@5 afterwards?

*Answer:* Still **0.4**. A reranker only reorders the candidates it is given. d5, d7 and d8 were never retrieved, so they cannot come back. Recall is decided at the first stage, which is why techniques that widen the candidate set (hybrid search, query expansion, multi-query) exist at all.

**Animation: Recall@5 of four phrasings of the same need**
1. Only the original query, at 0.4.
2. Three LLM-generated phrasings retrieve their own top-5 lists. q1 and q2 each reach 0.6, beating the user's wording. q3 drifted to a different topic and scores 0.
3. No single phrasing is best for every relevant document, and one is useless. Multi-query retrieval bets that the union of several phrasings covers more than any one of them.

> **warn:** Multi-query is not a magic recall knob. In our toy no phrasing ever retrieves d8, so even the full union of all lists tops out at recall 0.8. Multi-query can only find documents that some phrasing ranks within the per-query depth, the number of results each phrasing returns (5 here).

> **key:** Retrieval quality depends on the exact words of the query. Multi-query retrieval treats the user's wording as one sample from many possible phrasings and retrieves with several samples instead of betting on one.

**Quiz:** A team adds a strong cross-encoder reranker on top of single-query dense retrieval (top-20), and recall@20 does not change. Why?
A. The reranker needs a larger k constant
B. A reranker reorders candidates but cannot add documents the first stage never returned
C. Cross-encoders ignore the query wording
D. Recall@20 always equals precision@20

*Answer:* B. A reranker reorders candidates but cannot add documents the first stage never returned. Recall@20 counts relevant documents among the 20 candidates. Reordering those 20 cannot change which documents are in the set. Raising first-stage recall needs a different candidate generator, such as more phrasings, BM25 or a larger depth. (Precision@20 is the share of the 20 results that are relevant, so it divides by 20, not by the number of relevant documents.)

## Lesson 2: The multi-query pipeline: generate, retrieve in parallel, merge

The pattern has three stages. **Generate**: one LLM call turns the question into N alternative phrasings (paraphrases or perspectives on the same need). **Retrieve**: run every phrasing against the same retriever, concurrently. **Merge**: combine the N ranked lists into one, removing duplicates, either as a plain union or with **reciprocal rank fusion** (RRF) from the prerequisite course, which gives a document $1/(k + r)$ from every list where it sits at rank r and sums those terms. That k is a fixed smoothing constant, usually 60, not the k of top-k: it shrinks the gap between rank 1 and rank 2, so agreement across lists counts for more than any single top spot. From the query-rewriting course you know how to prompt for rewrites; here the point is that we keep *several* rewrites and use them all.

**Animation: Multi-query retrieval as a pipeline**
1. Baseline RAG: the question goes straight to the retriever as a single query and its top-k list is the context.
2. Stage 1: one LLM call writes N alternative phrasings. This call is on the critical path: no generated query can be searched until it returns.
3. Stage 2: every query, often including the original, is searched independently. These calls do not depend on each other, so they can run at the same time.
4. Stage 3: the lists are merged. A deduplicated union keeps every distinct document; RRF also orders them by how strongly the lists agree. Then the result is cut to k.

Three widely used implementations differ in small but important defaults, all visible in their source:

- **LangChain `MultiQueryRetriever`**: the default prompt asks for 3 different versions of the question, parsed one per line; every non-empty line becomes a query, with no cap at 3. `include_original` defaults to `False`, so only the 3 rewrites are searched. The result is the **unique union** of all retrieved documents, with no fusion scoring.
- **LlamaIndex `QueryFusionRetriever`**: `num_queries=4` by default, and that count **includes** the original, so the LLM is asked for 3. `mode` selects the merge: `simple` (the default, keep each node's max score; a node is LlamaIndex's name for one retrieved chunk), `reciprocal_rerank` (RRF), `relative_score` or `dist_based_score`. The merged list is cut to `similarity_top_k`.
- **RAG-Fusion** (Raudaschl's reference repo): asks for 4 queries, searches them **plus** the original, and fuses with RRF using k = 60.

The two score-based LlamaIndex modes make raw similarity scores from different lists comparable before adding them. `relative_score` rescales each list to the range 0 to 1 by min-max (subtract the list's lowest score, divide by its highest minus its lowest), then sums each node's rescaled scores across lists. `dist_based_score` does the same, but takes the range as the list's mean plus or minus 3 standard deviations, so a single outlier score does not stretch the scale. RRF skips scores entirely and uses only ranks. The default `simple` mode does neither: it keeps each node's highest raw score from any list. Raw scores from different phrasings are not on one scale, so the phrasings that score high take the top slots whether or not their documents are better. In this course's SciFact run (last lesson), max-score merging filled 3,000 top-10 slots (10 for each of 300 claims): pseudo-answer lists supplied 880 and step-back lists 832, the user's own claim only 316.

```
from langchain_classic.retrievers.multi_query import MultiQueryRetriever

mq = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(search_kwargs={"k": 5}),
    llm=llm,
    include_original=True,   # default False: only the rewrites are searched
)
docs = mq.invoke("how do I stop my laptop overheating")
# docs = unique union of up to 4 x 5 documents, in query order, not ranked
```
*LangChain's retriever wraps any base retriever. The async path (ainvoke) searches all queries with asyncio.gather; the sync path loops over them one at a time.*

> **warn:** LangChain's synchronous `invoke` searches the generated queries **one after another** in a for loop; only the async `ainvoke` path runs them concurrently with `asyncio.gather`. LlamaIndex runs them concurrently when `use_async=True` (its default). If your multi-query latency grows linearly with N, check which path you are on.

Below is a minimal end-to-end version with the three stages written out: one LLM call, concurrent searches, then RRF over document ids. Step through it on our toy, where the LLM returns q1, q2, q3 and every search returns a top-5 list (all four lists are shown in full in the next lesson).

**Animation: A minimal multi-query retriever, traced on the toy**
1. One LLM call returns three phrasings. Nothing else can start until it finishes.
2. Normalize and drop empty or exact-duplicate rewrites (and any copy of the original), then put the original first. Cheap insurance against wasted searches.
3. All four searches are awaited together, so wall time is set by the slowest search, not the sum.
4. Each appearance adds 1/(k + rank). d3 appears in three lists (ranks 4, 1, 2), so it accumulates the most.
5. Sort by fused score, keep the top 5. The dictionary keyed by doc_id already removed duplicates.

> **tip:** Keep the original query in the set unless you have a reason not to. It is the only phrasing guaranteed not to drift, and it costs one extra search, not an extra LLM call. RAG-Fusion and LlamaIndex include it by default; LangChain makes it opt-in.

**Quiz:** You configure LlamaIndex `QueryFusionRetriever(num_queries=4, ...)` with one retriever. How many LLM-generated queries and how many searches does one call make?
A. 4 generated, 4 searches
B. 4 generated, 5 searches
C. 3 generated, 4 searches
D. 1 generated, 4 searches

*Answer:* C. 3 generated, 4 searches. num_queries counts the original. The prompt asks the LLM for num_queries - 1 = 3 queries, and the original plus those 3 are each searched once per retriever: 4 searches. Setting num_queries=1 disables generation.

**Quiz:** A LangChain `MultiQueryRetriever` with defaults is called through `invoke` over a base retriever with k = 5. What comes back?
A. The 5 highest RRF-scored documents
B. Up to 15 unique documents from the 3 rewrites, in the order they were retrieved
C. Exactly 20 documents including duplicates
D. Only the documents that appear in all 3 lists

*Answer:* B. Up to 15 unique documents from the 3 rewrites, in the order they were retrieved. With include_original=False, 3 rewrites are searched (sequentially on the sync path) and the unique union is returned, up to 3 x 5 = 15 documents, in query order. There is no rank fusion and no truncation to k.

## Lesson 3: Union versus RRF, and deduplicating by document id

Once you have N lists you must decide what the downstream step receives. A **deduplicated union** passes every distinct document. **Fusion** (here RRF, from the prereq course: each list adds $1/(k + r)$ for a document at rank r, with the fusion constant k = 60) produces one ranked list that can be cut to the same top-k depth as a single query. The two give very different context sizes and orders.

**Animation: Four top-5 lists for the same question**
1. Each query's top-5 list, relevant documents in green. 20 slots in total.
2. Duplicates: d3 appears in q0, q1 and q2; d1, d5, d2 and d9 each appear twice. A union removes 6 repeats and keeps 14 distinct documents.
3. Union recall: d1, d3, d5 and d7 are all somewhere in the 14 documents, so recall over the union is 4/5 = 0.8. The price is a context of 14 documents instead of 5, 10 of them not relevant.

RRF with k = 60 and ranks counted from 1 gives the scores below (computed by script). Documents found by several phrasings rise; a document found by only one phrasing, even at rank 1, scores at most $1/61 \approx 0.01639$. Note: LlamaIndex and the RAG-Fusion repo count ranks from 0, so their rank-1 term is $1/60$ and every score shifts slightly.

**Animation: RRF scores over q0 to q3 (k = 60)**
1. d3 is in three lists (ranks 4, 1, 2): 1/64 + 1/61 + 1/62 = 0.04815, a clear winner.
2. d1 (ranks 1, 3), d5 (2, 4), d2 (2, 5) and d9 (4, 3) each appear twice and land between 0.0315 and 0.0323.
3. d7 is rank 1 for q2 only: 0.01639, tied with d12, the rank-1 result of the drifted q3. Fused top-5 is d3, d1, d5, d2, d9: recall@5 = 3/5 = 0.6, up from 0.4.

**Predict:** Drop the drifted query q3 and fuse only q0, q1, q2. What happens to fused recall@5?

*Answer:* It rises to **0.8**. Without q3, d9 appears only once (rank 4 in q1, 0.01563), so it falls below d7 (0.01639). The fused top-5 becomes d3, d1, d5, d2, d7. One off-topic phrasing cost a relevant document, while using one fewer search. More queries is not automatically better.

**Animation: Recall@5 for each way of using the lists**
1. Single query: 0.4 with 5 documents.
2. Adding one good paraphrase lifts fused recall@5 to 0.6. All four lists also give 0.6.
3. Without the drifted query, 0.8 at the same 5-document budget. The union also covers 0.8 but needs 14 documents, so it is not comparable at k = 5.

**Deduplication** decides what counts as the same document, and the libraries differ. LangChain's `unique_union` keeps a document unless an *equal* `Document` object came before it, and `Document` equality compares all of its fields (text, metadata, id). LlamaIndex keys its fusion dictionaries by `node.hash`, which for a text node is a SHA-256 hash of its text plus metadata. Neither knows that two different chunks (the pieces a long page is split into before indexing, each embedded and retrieved on its own) come from the same source page.

For RRF the key choice changes the scores themselves. Keying by **chunk id** lets two chunks of one page each take a slot. Keying by **source document id** merges them, so the page collects every phrasing's vote, and you then pick which chunk to show. Choose the key on purpose, use a stable id from your index rather than object equality, and dedup *before* truncating to k, otherwise repeats waste context slots.

> **warn:** Union and RRF are not interchangeable. A union returns everything (N x k documents at worst) in retrieval order, so taking its first k usually just returns the first query's list. Pick RRF when the next stage has a fixed budget; pick union when a reranker will score all candidates anyway.

> **key:** RRF rewards agreement between phrasings. A relevant document that only one phrasing finds stays low, and a junk document that two phrasings share can outrank it. That is why the quality of the phrasings matters as much as their number.

**Quiz:** Your index stores 3 chunks per web page. Fusion is keyed by chunk id and the top-5 after RRF holds 3 chunks of the same page. What is the most direct fix?
A. Fuse by source document id (or collapse chunks of one page) before truncating to 5
B. Raise k from 60 to 600
C. Generate more paraphrases
D. Switch from RRF to an unranked union

*Answer:* A. Fuse by source document id (or collapse chunks of one page) before truncating to 5. The slots are being spent on near-duplicates of one source. Keying fusion or a post-fusion collapse by source id frees slots for other documents. Changing k or adding phrasings does not address what counts as a duplicate.

**Quiz:** In the toy, why does d2 (not relevant) outrank d7 (relevant) after fusing all four lists?
A. d2 has a higher cosine similarity
B. d2 appears in two lists while d7 appears in only one, and RRF sums contributions
C. RRF gives rank 1 a weight of zero
D. d7 was removed by deduplication

*Answer:* B. d2 appears in two lists while d7 appears in only one, and RRF sums contributions. RRF adds one term per list. d2 gets 1/62 + 1/65 = 0.03151; d7 gets only 1/61 = 0.01639 even though it was ranked first by q2. Agreement beats a single strong vote.

## Lesson 4: Designing the phrasings: strategies, filters and the original's weight

Ask an LLM for "3 different versions of the question" and you often get three near-copies: the same words shuffled, which retrieve the same list. A better request names *how* each phrasing should differ. Here is one structured call (qwen3:8b, run locally) for the SciFact claim "0-dimensional biomaterials show inductive properties.":

- **paraphrase**: Zero-dimensional biomaterials exhibit inductive capabilities.
- **keywords**: 0-dimensional biomaterials, inductive properties, biomaterials, zero-dimensional materials, biological induction, ...
- **pseudo-answer**: This study demonstrates that 0-dimensional biomaterials can effectively induce cellular differentiation through surface interactions.
- **core**: 0-dimensional biomaterials - inductive properties
- **step-back**: What are the fundamental mechanisms by which biomaterials influence cellular behavior?

Each line carries a different *amount of information*, which is the organizing idea of **DMQR-RAG** (Diverse Multi-Query Rewriting, Li et al. 2024). The authors observe that RAG-Fusion's rewrites tend to be nearly identical and propose four strategies at three information levels:

- **Equality**: General Query Rewriting (GQR) refines the query, keeping all relevant information and removing noise; Keyword Rewriting (KWR) extracts the keywords, especially nouns and subjects.
- **Expansion**: Pseudo-Answer Rewriting (PAR) has the LLM write a possible answer and searches with it. The answer may be wrong (above, "surface interactions" is invented), but it is phrased like the documents. This is the idea behind HyDE (Gao et al. 2022), which searches with an LLM-written hypothetical document.
- **Reduction**: Core Content Extraction (CCE) drops superfluous detail and keeps the essential information.

The original query always stays in DMQR-RAG's set, because some users do state their intent accurately. A fifth, deliberately **broader** phrasing is the step-back question of Zheng et al. (2023): ask about the general topic behind the question, so passages that cover it as background can surface. *Query rewriting and decomposition* covers step-back prompting in its lesson on IRCoT, Step-Back and multi-query; here it is one more strategy in the pool, and the one most likely to drift, by design.

**Animation: One call, five strategies, plus the original**
1. The original goes straight to the retriever. It is the only phrasing that cannot drift.
2. One LLM call returns every strategy at once, as fields of a JSON object. Equality strategies keep the information: a paraphrase and a keyword form.
3. Expansion adds information the user never typed: a pseudo-answer phrased like the documents. Reduction removes it: the core content only.
4. Step-back asks a broader question. It reaches background passages and is the likeliest to drift.
5. All six phrasings are searched, then filtered and fused. Adaptive selection would skip some strategies for a given query before any search runs.
6. Adaptive selection, sketched: for an exact identifier the selector might keep only the original and the keyword form, skipping four strategies and four searches.

```
import json, urllib.request

STRATS = ["paraphrase", "keywords", "pseudo_answer", "core", "step_back"]
SCHEMA = {"type": "object", "required": STRATS,
          "properties": {s: {"type": "string"} for s in STRATS}}
PROMPT = """You help a search engine over scientific paper abstracts find evidence for a claim.
Write one search query for each strategy below. Return JSON only.
- paraphrase: the same claim in different words
- keywords: 3 to 8 key terms and synonyms, no sentence
- pseudo_answer: one or two sentences an abstract supporting or refuting the claim might contain
- core: the central entities and relation only, shortest form
- step_back: a broader question about the general topic behind the claim
Claim: {q}"""

def rewrite(q):
    body = {"model": "qwen3:8b", "prompt": PROMPT.format(q=q), "format": SCHEMA,
            "think": False, "stream": False, "options": {"temperature": 0}}
    req = urllib.request.Request("http://127.0.0.1:11434/api/generate",
                                 data=json.dumps(body).encode())
    r = json.loads(urllib.request.urlopen(req).read())
    return json.loads(r["response"]), r["prompt_eval_count"], r["eval_count"]
```
*Abridged from the script that produced every rewrite in this course (Ollama's generate API; `format` takes a JSON schema and constrains the output to it). For claim 1 it returned the five lines above, with 132 prompt tokens and 117 output tokens.*

Why one call with a schema? The strategies share one prompt, so one call pays for the prompt once and returns everything together, instead of N calls each re-reading it. A schema with one named field per strategy replaces line parsing (LangChain's default parser splits the reply on newlines, so a chatty preamble line becomes a query) and tags every query with the strategy that made it, which you need later to measure which strategies help.

What it buys, in the authors' setup: Bing as the retriever, 10 results per query (50 in total with the original and four rewrites), a BGE cross-encoder reranker and GPT-4 answering from the top 5. With GPT-4 rewriting, the top-5 hit rate H@5 (share of questions with at least one relevant document in the top 5, relevance judged by GPT-4) on HotpotQA was 42.24 for the original query alone, 51.58 for RAG-Fusion and 54.18 for DMQR-RAG. Removing pseudo-answers cost the most precision (an average P@5 drop of 1.34 points, with Llama3-8B as rewriter), removing the general rewrite the least (0.60): it is often barely different from the original.

> **warn:** More strategies is not always better. In the same ablation, on FreshQA removing any one strategy *raised* H@5 (and, for two of them, accuracy): all four together pulled in more noise than relevant documents. DMQR-RAG's **adaptive selection** puts strategy descriptions and few-shot examples in a prompt and lets the LLM pick a subset per query: 2.482 rewrites on average with Llama3-8B and 2.455 with GPT-4 instead of 4 (nearly 40% fewer), with better retrieval and answers in their FreshQA test.

Two cheap **guards** catch bad phrasings, and *when* they run matters. A **pre-search** guard looks only at the text: drop a rewrite whose embedding cosine to the original is below a threshold (drifted) or above one (a near-copy), and that search is never run. A **post-search** guard looks at results: drop a list that shares no document with the original's list (likely drift), or one whose **Jaccard overlap** with it (shared documents divided by distinct documents across the two lists) is near 1 (redundant: no new documents, but double the votes). Post-search guards cannot save the search; they save fusion noise and downstream candidates.

**Animation: Post-search guards on the toy lists (top-5 each)**
1. The four toy lists from the union versus RRF lesson, plus q4, a reworded copy of q0 that retrieves exactly q0's list. Labels show each list's Jaccard overlap J with q0.
2. Drift guard: q3 shares no document with q0 (J = 0), so it is dropped. Note q3 does share d9 with q1, so a rule 'overlaps no list at all' would keep it: compare against the original.
3. Redundancy guard: q4 has J = 1 with q0. It adds no document and would only double q0's votes, so it is dropped too. q1 (0.43) and q2 (0.11) bring new documents and stay.
4. Fuse the survivors q0, q1, q2 with RRF: top 5 is d3, d1, d5, d2, d7, recall@5 0.8 against 0.6 with q3 kept. The q4 copy would not have changed the order, only cost a search.

A third knob is fusion **weight**. *Reciprocal Rank Fusion (RRF)* explains weighted RRF (each list's $1/(k + r)$ term multiplied by a weight $w$). Giving the original $w = 2$ is a common guard: every phrasing still votes, but the one that cannot drift votes twice. On the toy, with all four lists kept, d3 scores $2/64 + 1/61 + 1/62 = 0.06377$ and q0's other documents rise with it.

**Predict:** Keep all four toy lists (q3 included) but give q0 weight 2. Does fused recall@5 rise above the plain RRF value of 0.6?

*Answer:* **No, it stays 0.6.** The drifted list's d9 (0.0315) drops out of the top 5, as hoped. But q0's own non-relevant documents rise with it: d2 reaches 0.04764 and d4 0.03175, and d4 takes the freed slot. The top 5 is d3, d1, d2, d5, d4. Weighting the original protects against drift by amplifying the original, including its misses. Here dropping q3 (recall 0.8) is the better fix.

**Animation: Toy fused scores: plain, original weighted, drift filtered**
1. Plain RRF over q0 to q3. Top 5: d3, d1, d5, d2, d9. Relevant: d3, d1, d5 (and d7, tied for sixth with q3's d12).
2. q0 weight 2: d9 falls to sixth (0.0315), but q0's d2 (0.04764) and d4 (0.03175) climb. d5 edges d4 by 0.00001. Recall@5 still 0.6.
3. Weight 1, q3 dropped: d9 falls to 0.01563 and d7 (0.01639) takes fifth place. Recall@5 0.8.

> **key:** Design the generator, do not just set N. Name a strategy per phrasing (equality, expansion, reduction, broader), get them in one schema-constrained call, keep the original, and guard: cheap text checks before searching, overlap checks after. Then measure which strategies earn their search on your own queries.

**Quiz:** Your traffic is mostly part numbers and error codes, such as "E1047 after firmware 3.2.1". Which strategies would you keep?
A. All five: more phrasings always raise recall
B. Pseudo-answer and step-back, to add context
C. Only the paraphrase, since it keeps all information
D. The original plus a keyword form, and skip pseudo-answer and step-back

*Answer:* D. The original plus a keyword form, and skip pseudo-answer and step-back. Identifiers are precision problems: the original (ideally with BM25) already names the exact item. A keyword form can add the product name. A pseudo-answer invents plausible but wrong codes and versions, and a step-back question drops the identifier entirely. Both mostly add drift.

**Quiz:** You want a redundancy guard that saves search cost, not just fusion noise. Which check can do that?
A. Jaccard overlap of each rewrite's top-10 with the original's top-10
B. Recall@10 of each rewrite on judged queries
C. Embedding cosine between each rewrite and the original, before searching
D. RRF score of each rewrite's first result

*Answer:* C. Embedding cosine between each rewrite and the original, before searching. Only a pre-search check runs before the search it might cancel. Result-list overlap and recall need the search (and recall needs labels). Cosine near 1 flags a near-copy for free, since you embed the rewrite anyway for dense search.

## Lesson 5: How N trades recall against latency and cost

Each extra phrasing costs one more embedding and one more search, and adds candidates the next stage has to read. What it buys depends on how *different* the phrasing is. A paraphrase that retrieves the same list adds nothing; one that reaches a new region adds documents. Here is a simplified model to build intuition (not a measured law): the first query finds each relevant document with probability p, and each extra phrasing finds a still-missing one with probability $p \cdot (1-\rho)$, where $\rho$ is how correlated the phrasings are. A relevant document is still missing after N queries only if the first query misses it (probability $1-p$) and each of the $N-1$ extra phrasings misses it too (each with probability 1 minus its chance of finding it, $1-p \cdot (1-\rho)$). Recall is 1 minus the product of those misses.

$$
\text{recall}(N) = 1 - (1-p)\,\bigl(1 - p(1-\rho)\bigr)^{N-1}
$$
*Simplified model: recall is 1 minus the chance that every query misses. With p = 0.4: independent phrasings (rho = 0) give 0.64 at N = 2 and 0.87 at N = 4; highly correlated ones (rho = 0.8) give 0.448 and 0.533.*

What is $\rho$ in real data? The model assumes every relevant document is equally easy (one p for all), which real collections violate: in the toy, d8 is never found by any phrasing. Read $p(1-\rho)$ as the share of the first query's misses that an extra phrasing recovers. In the toy, q0 finds 2 of 5 (p = 0.4) and q1 recovers d5, one of the 3 misses, so $0.4(1-\rho) = 1/3$ and $\rho \approx 0.17$. That needs relevance labels; without them, the Jaccard list overlap of the design lesson is a label-free proxy: rewrites whose lists have Jaccard near 1 with the original behave like $\rho$ near 1.

**Animation: Union recall vs number of queries (simplified model)**
1. p = 0.4, rho = 0.5: recall rises from 0.4 to 0.69 at N = 4 and 0.80 at N = 6. Each extra query adds less than the one before.
2. rho = 0.8 models redundant paraphrases: 0.53 at N = 4. You pay four searches for a small gain.
3. rho = 0: truly different phrasings, 0.87 at N = 4. Diversity, not count, drives the curve. Real phrasings also drift, which this model ignores.

Latency has a different shape. The LLM call comes first and is usually the largest fixed cost. After it, if the searches run concurrently, the wait is set by the **slowest** of the N searches. Benham et al. describe exactly this for parallel fusion of query variations: each query's latency is dictated by the slowest-running variation, and the speed comes at a resource cost because every variation still consumes CPU.

**Animation: One request, under a stated latency model**
1. Assumed numbers, for illustration: embed 20 ms, search 40 ms. A single query finishes at 60 ms.
2. Multi-query, sequential: LLM 600 ms, batched embed 25 ms, then searches of 40, 45, 50 and 90 ms one after another, fuse 1 ms. Total 851 ms.
3. Parallel searches: the four start together and fusion waits for the slowest (90 ms). Total 716 ms. The LLM call is now 84% of the request.
4. A straggler: q3's search takes 300 ms (a cold cache, say). Everyone waits: 926 ms. More parallel calls means more chances that one of them is slow.
5. A 100 ms deadline on the search phase: q3 is abandoned and the three lists that returned are fused. Total 726 ms, at the cost of whatever q3 would have contributed.

How fast does the slowest-of-N grow? If each search time were exponentially distributed with mean m, the expected maximum of N of them is $m H_N$, where $H_N = 1 + 1/2 + \dots + 1/N$ is the harmonic number. With m = 40 ms that is 40, 60, 73 and 83 ms for N = 1 to 4. Sequential search grows as $mN$ instead: 40, 80, 120, 160 ms.

Where $H_N$ comes from: the first of N independent exponential searches finishes after $m/N$ on average, because the minimum of N exponential times is itself exponential with N times the rate. Exponential times are memoryless (time already spent waiting tells you nothing about the time left), so the $N-1$ searches still running act like fresh ones, and the next finishes $m/(N-1)$ later on average, then $m/(N-2)$, down to $m/1$ for the last. Adding the gaps gives $m(1/N + \dots + 1/1) = m H_N$: with m = 40 and N = 4, 10 + 13.3 + 20 + 40 = 83 ms. For larger N, $H_N \approx \ln N + 0.577 + 1/(2N)$, the standard approximation (0.577 is the Euler-Mascheroni constant), so the parallel wait grows only like log N.

**Animation: Retrieval phase time vs N (exponential search times)**
1. m = 40 ms. At N = 4 sequential needs 160 ms, parallel about 83 ms (the curve uses the standard approximation of H_N, within 3 ms of the exact value here).
2. m = 80 ms. The parallel curve still grows slowly with N, but each search also uses a CPU or GPU slot, so total retriever load grows as N, not log N.

Cost, per request: 1 LLM call (prompt plus N short outputs), N query embeddings, N searches, and a larger context if you pass a union to the generator. In Rackauckas's RAG-Fusion study at Infineon, ten back-to-back runs averaged 34.62 s against 19.52 s for plain RAG, 1.77 times slower. The author attributes most of the difference to the *final* answer call, which now reads more queries and documents; the query-generation call never took more than 5 s in those runs.

A computed example for the rewrite call. In the last lesson's run, generating five tagged rewrites took 140.7 prompt tokens and 141.4 output tokens per query on average. At assumed prices of USD 0.20 per million input tokens and USD 0.80 per million output tokens (placeholders: use your provider's), one query costs $140.7 \times 0.20 + 141.4 \times 0.80 = 141.3$ millionths of a dollar, about USD 0.14 per 1,000 queries or USD 141 per million. Output tokens are 80% of it, so asking for fewer or shorter rewrites cuts cost faster than trimming the prompt.

> **tip:** Cache rewrites. Key the cache by the normalized query (trimmed, lowercased, whitespace collapsed) plus the model and prompt version, so a prompt change invalidates old entries. A hit skips the LLM call entirely, so that query pays only retrieval latency. How much this saves depends on how often the same query repeats in your traffic: measure the repeat rate in your logs before counting on it.

> **tip:** Practical knobs: generate all phrasings in **one** LLM call, embed them in one batch, search concurrently with a deadline, and pass a fused top-k (not the raw union) to the generator. Rackauckas suggests generating fewer queries and lowering LLM latency as the main ways to cut time.

**Quiz:** Searches run in parallel and the LLM rewrite takes 600 ms. You raise N from 4 to 8. Which effect is largest, under the model in this lesson?
A. End-to-end latency roughly doubles
B. Latency and load both stay the same
C. Recall doubles
D. End-to-end latency rises a little, while retriever load and candidate count roughly double

*Answer:* D. End-to-end latency rises a little, while retriever load and candidate count roughly double. In parallel, the search phase grows with the slowest of N (about m H_N: 83 ms to 109 ms at m = 40), small next to 600 ms of LLM time. But every extra query is another search to serve and more candidates downstream, so load and context grow linearly. Recall gains shrink as N grows.

**Quiz:** Using the simplified model with p = 0.4, which change helps recall more at N = 4: making phrasings less similar (rho from 0.8 to 0.5) or adding four more similar phrasings (N = 8 at rho = 0.8)?
A. Adding four more similar phrasings
B. Both give exactly the same recall
C. Making phrasings less similar
D. Neither changes recall

*Answer:* C. Making phrasings less similar. At rho = 0.5, N = 4 gives 0.693. At rho = 0.8, N = 8 gives 0.665, with twice the searches. Diverse phrasings beat more of the same.

## Lesson 6: Drift, redundancy, reranker budgets, and when to skip it

**Query drift**: a generated phrasing that answers a different question. Rackauckas reports that RAG-Fusion answers were accurate and comprehensive, but some strayed off topic when the generated queries were not relevant enough to the original. An example from the paper: asking whether a microphone is good for an outdoor surveillance camera led the LLM to write queries treating the microphone as a camera itself, until the question was reworded. In our toy, q3 drifted and its rank-1 junk document tied the relevant d7.

**Redundant paraphrases**: phrasings that differ in words but retrieve the same list. They add searches and, under RRF, double-count the same opinion. If the LLM returns a phrasing whose top-5 equals q0's, fusing the two simply doubles every score: the order and recall (0.4) are unchanged, and you paid for a second search.

**Animation: Overlap (Jaccard) between the toy top-5 lists**
1. Jaccard overlap = shared documents / distinct documents across two lists. q0 and q1 share 3 of 7 (0.429): q1 adds two new documents, d5 and d9.
2. q2 barely overlaps q0 (0.111) and brings d7, a new relevant document. Low overlap with useful results is what you want.
3. q3 has zero overlap with q0 and q2. Zero overlap is also the signature of drift: low overlap alone cannot tell a new angle from a wrong topic.

> **warn:** Asking for diversity cuts both ways. Raudaschl's repo has a diverse mode whose prompt asks for synonyms, broader or narrower framings and related sub-topics, and to avoid minor rewordings. That reduces redundancy but pushes phrasings toward the edge of the topic, where drift lives. Inspect generated queries on real traffic before tuning N.

**Recall gains that do not survive the rest of the pipeline.** A 2026 study of fusion in an enterprise RAG deployment (115 synthetic support queries, retrieval depth fixed at 10, cross-encoder reranking and truncation) measured retrieval by KB (knowledge base) article, the curated support documents such as troubleshooting guides that the system retrieves from: a query counts as a hit if any chunk of a correct article lands in the final top k, and Hit@10 is the share of queries that are hits at k = 10. Multi-query fusion did raise raw recall, but after reranking and truncation the gains were largely neutralized: fusion did not beat the single-query baseline on this KB-level top-k accuracy, with Hit@10 falling from 0.51 to 0.48 in several configurations, while adding latency.

**Predict:** Why could higher first-stage recall fail to improve the final top-10 after a reranker?

*Answer:* The reranker sees a fixed budget of candidates and the generator a fixed context. If fusion adds relevant documents near the bottom of the pool, or crowds it with near-duplicates and off-topic hits, the reranker can still pick the same top 10 as before, or a worse one. The recall gain is real at depth N x k but does not reach the depth that matters.

**Not the same as decomposition.** Multi-query asks the *same* question several ways and runs the phrasings independently. Decomposition splits a *compound* question into different sub-questions. LlamaIndex's `SubQuestionQueryEngine` breaks a complex query into sub-questions for each relevant data source, answers each, then synthesizes a final answer. Self-Ask (Press et al.) has the model ask and answer follow-up questions before the final answer, so later steps can depend on earlier answers. Paraphrasing a two-hop question four times does not answer either hop.

**Animation: Should this query use multi-query retrieval?**
1. Identifiers, error codes and exact titles are precision problems. Paraphrasing them only adds noise; lexical or hybrid search on the original is the right tool.
2. Compound or multi-hop questions need different sub-questions, not more phrasings of the whole. Use decomposition.
3. Vague queries or vocabulary mismatch with the corpus are the target. If the extra LLM call breaks the latency budget, skip it; otherwise multi-query plus RRF.

```
import re

ID = re.compile(r"\b([A-Z]{1,4}-?\d{3,}|0x[0-9a-fA-F]+|v?\d+\.\d+\.\d+)\b")
PARTS = re.compile(r"\b(and|versus|vs|compare|each|both)\b", re.I)

async def route(q, search, multi_query, decompose, t_top=0.55, t_gap=0.02):
    if ID.search(q):                      # codes, versions, hex ids
        return await search(q, hybrid=True)
    if PARTS.search(q) and len(q.split()) > 12:
        return await decompose(q)         # compound: sub-questions
    hits = await search(q)                # cheap first pass, no LLM
    top, gap = hits[0].score, hits[0].score - hits[1].score
    if top >= t_top and gap >= t_gap:     # confident: stop here
        return hits
    return await multi_query(q, first=hits)   # reuse q's list in fusion
```
*A sketch of a router. The patterns and the thresholds t_top and t_gap are placeholders to tune on judged queries from your own traffic. The first-pass list is reused as the original's list in fusion, so a triggered query pays for no extra search of q0.*

What the gate saves, under the latency model of the lesson on N (search 40 ms after a 20 ms embed, LLM 600 ms, rewrite searches of 45, 50 and 90 ms in parallel). Always-on multi-query costs 716 ms. With the gate, a confident query stops after the first pass at 60 ms; a triggered one pays 60 + 600 + 25 (embed the 3 rewrites) + 90 (slowest rewrite search) + 1 (fuse) = 776 ms. At a 40% trigger rate the mean is $0.6 \times 60 + 0.4 \times 776 = 346$ ms, less than half of always-on. The p95 does not improve: as long as more than 5% of queries trigger, it stays at 776 ms.

> **key:** Use multi-query when recall is the bottleneck because users word things differently from the corpus, and the next stage can absorb more candidates. Skip it for precise lookups, compound questions (decompose instead), tight latency budgets, and pipelines where a fixed reranker budget already decides the outcome. Measure end to end, not just first-stage recall: the last lesson does it on SciFact.

**Quiz:** Users ask: "Which of our two vendors had more outages last quarter, and what did each change afterwards?" Retrieval misses half the evidence. What is the best fit?
A. Decompose into sub-questions (outages per vendor, changes per vendor) and retrieve for each
B. Multi-query with 6 paraphrases and RRF
C. Raise the RRF constant k
D. Use the unique union instead of RRF

*Answer:* A. Decompose into sub-questions (outages per vendor, changes per vendor) and retrieve for each. The question has several distinct parts. Paraphrases of the whole question keep mixing them; sub-questions target each needed fact, in the spirit of SubQuestionQueryEngine or Self-Ask.

**Quiz:** After enabling multi-query, recall@50 of the candidate pool rises from 0.62 to 0.78, but answer accuracy is flat. The reranker keeps the top 10. What should you check first?
A. Whether the newly found relevant documents make it into the reranker's top 10
B. Whether k = 60 is too small
C. Whether the LLM is generating exactly 3 queries
D. Whether the vector index uses cosine or dot product

*Answer:* A. Whether the newly found relevant documents make it into the reranker's top 10. This is the pattern the enterprise study reports: first-stage gains neutralized by a fixed rerank and truncation budget. Measure recall at the depth the generator actually sees before tuning anything upstream.

**Quiz:** The LLM sometimes returns phrasings that shift the question to a neighboring topic. Which change most directly limits the damage?
A. Raise N so the drifted phrasing is outvoted
B. Keep the original query in the set and inspect or filter generated queries that look off-topic
C. Replace RRF with an unranked union
D. Drop the original query to avoid bias

*Answer:* B. Keep the original query in the set and inspect or filter generated queries that look off-topic. The original query cannot drift and anchors fusion. Filtering clearly off-topic rewrites (or constraining the prompt) removes the junk list. Raising N adds cost and may add more drift; a union passes drifted results straight through.

## Lesson 7: Measure it end to end: a multi-query ablation on SciFact

Every lesson so far used a toy or someone else's numbers. Now run the whole pipeline on real data and ask the go or no-go question directly. The collection is BEIR's **SciFact** (5,183 scientific abstracts, 300 test claims with relevance judgments, about one relevant abstract per claim), the same one *Reciprocal Rank Fusion (RRF)* fuses in its last lesson. All numbers below come from running the scripts shown on a CPU with 2 threads (the BM25 and hybrid rows from a rerun with Porter stemming that reused the same rewrites and dense vectors): they describe this setup, not multi-query in general.

The parts:

- **Rewrites**: the lesson on designing phrasings showed the call. qwen3:8b, run locally through Ollama at temperature 0, wrote one JSON object per claim with five tagged strategies (paraphrase, keywords, pseudo-answer, core, step-back). Every one of the 300 calls returned all five.
- **Retrievers**: cosine search with all-MiniLM-L6-v2 (0.645 nDCG@10 on its own, as in the RRF course) and BM25 in the setup of *BM25: saturating, length-normalized term weighting* (Lucene variant, $k_1 = 1.2$, $b = 0.75$, Porter stemming), rebuilt with the bm25s library: 0.677, as in that course.
- **Reranker**: the cross-encoder ms-marco-MiniLM-L6-v2 rescores the top 50 of each fused list against the *original* claim, reading up to 512 tokens per pair (the library default). Other SciFact labs on this site rerank the top 100 or 20 at 256 tokens, so their reranked numbers differ.
- **Metrics**: ranx computes nDCG@10 and recall@100; a paired t-test over the 300 claims compares settings.

```
def fuse(q, strats, rets, mode="rrf", w0=1.0, depth=100):
    out = {}
    for s in strats:                       # "orig" plus rewrite strategies
        for r in rets:                     # "dense", "bm25" or both
            for rank, (d, sc) in enumerate(lists[((q, s), r)][:depth], 1):
                if mode == "rrf":
                    out[d] = out.get(d, 0) + (w0 if s == "orig" else 1) / (60 + rank)
                elif mode == "max":   out[d] = max(out.get(d, -9), sc)
                elif mode == "union": out.setdefault(d, -len(out))
    return out

for name, cfg in SETTINGS.items():
    first, rer = {}, {}
    for q in qids:                         # 300 SciFact test claims
        f = fuse(q, **cfg); first[q] = f
        cand = sorted(f, key=f.get, reverse=True)
        cand = cand if cfg.get("mode") == "union" else cand[:50]
        rer[q] = ce_scores(q, cand)        # cross-encoder, original claim
    print(name, evaluate(qrels, Run(first), ["ndcg@10", "recall@100"]),
          evaluate(qrels, Run(rer), "ndcg@10"))
```
*The core of the ablation, abridged from the script we ran. lists holds every phrasing's top 100 from each retriever; ce_scores caches cross-encoder scores per (claim, abstract) pair, so 15 settings needed 37,244 distinct pairs, not 15 x 300 x 50.*

**Animation: One setting traced: hybrid, original plus 5 rewrites**
1. Each claim brings its own text plus the five rewrites made earlier in one LLM call per claim.
2. Every phrasing goes to every retriever, as LlamaIndex's QueryFusionRetriever does with several retrievers: 6 phrasings x 2 retrievers = 12 lists of 100.
3. RRF over the 12 lists. On average 448 distinct abstracts per claim survive deduplication.
4. The reranker sees only the fused top 50, scored against the user's own claim, not the rewrites.
5. Three numbers per setting: first-stage quality, first-stage recall at depth, and quality after reranking. Here 0.729, 0.970 and 0.698.

**Animation: SciFact test (300 claims): setting by metric**
1. Rows: q0 is the original claim; +3 adds paraphrase, keywords and core; +5 adds all five; w=2 weights q0 twice in RRF; dense union is the union of each list's top 10 (24.8 abstracts on average); hybrid adds BM25 for every phrasing.
2. First stage: multi-query helps. Dense q0+5 gains 0.033 nDCG@10 (p = 0.011; 59 claims up, 40 down) and recall@100 rises from 0.925 to 0.950. Hybrid q0+5 is the best first stage: 0.729 and 0.970.
3. After reranking the column flattens: every setting in the table lands between 0.685 and 0.705. The first-stage spread of 0.08 shrinks to 0.02, and none of the RRF settings beats dense q0 reranked by more than 0.005.
4. Hybrid q0 without any reranker (0.714, ties left to ranx; BM25-first ties, as in the RRF course, give its 0.718) beats every reranked setting. This cross-encoder, trained on MS MARCO web queries, caps this pipeline.

**Predict:** Hybrid q0+5 puts 95.3% of the relevant abstracts into the 50 the reranker sees, against 89.2% for dense q0 alone. What happens to nDCG@10 after reranking?

*Answer:* **Almost nothing: 0.698 against 0.694**, with 15 claims better and 27 worse. The extra relevant abstracts reach the reranker, but the reranker does not put them in the top 10, and the larger, noisier pool gives it more distractors to promote. This is the pattern the enterprise RAG-Fusion study reported in the lesson on failure modes: recall gains neutralized after reranking and truncation.

**Animation: First stage versus after reranking (nDCG@10)**
1. First stage. Rewrites add 0.033 to dense and 0.015 to hybrid (the hybrid gain is not significant, p = 0.19).
2. After the cross-encoder on the top 50: 0.694, 0.697, 0.692, 0.698. The reranker lifts dense q0 by 0.049 but pulls hybrid down by 0.022 and 0.031.

Two settings did a little better after reranking, both by changing *which* documents the reranker sees rather than how many. Reranking the whole union of each phrasing's top 10 (24.8 abstracts, half the cross-encoder pairs) gave 0.705 (33 claims up, 6 down, p = 0.07), and max-score merging, whose top 50 holds more relevant abstracts than RRF's (recall@50 0.923 versus 0.902), gave 0.708 (p = 0.003). With 15 settings compared on one test set, treat these as leads to retest on new queries, not findings: the *RRF* course's tuning lesson shows a winner picked on train claims failing to hold on test.

**Animation: Original plus one strategy (dense, RRF)**
1. First-stage nDCG@10. Keywords help most (0.670); core dips slightly (0.641) and step-back hurts (0.594), since its broad question ranks background abstracts above the specific one.
2. Recall@100. The paraphrase adds nothing (0.925 equals q0 alone); pseudo-answer adds the most (0.940), and even step-back adds some (0.935).

The guard signals from the design lesson line up with these results. The paraphrase is the most redundant: median cosine 0.92 to the original and a top-10 Jaccard of 0.611 with the original's list, so it brings few new abstracts. Step-back is the most distant: median cosine 0.593 (5% of its rewrites are below 0.355) and Jaccard 0.274, which is both why it adds recall and why it pulls nDCG down. A cosine threshold around 0.6 would have dropped about half of the step-back rewrites and almost no others.

Cost and latency, measured. The rewrite call averaged 140.7 prompt tokens and 141.4 output tokens. Pure decoding took 3.3 s at the median, but wall time was 6.9 s at the median and 20.6 s at p95, because other jobs shared the same Ollama server: queueing is part of the real latency of a shared model. One dense search took about 6.4 ms (query embedding plus a matrix product over 5,183 vectors); six run one after another took 40.6 ms, against 7.8 ms for the slowest of the six. The cross-encoder needed 38 ms per pair on 2 CPU threads, about 1.9 s for 50 candidates, also measured while other jobs were running (a later rerun took 30 ms per pair). The LLM call dominates, then the reranker; the searches hardly register.

Gating does not change the picture here. Running multi-query only for the claims whose top dense cosine is in the lowest half (the router idea from the failure-modes lesson, trigger rate 50%) gave 0.698 after reranking, the same as always-on (0.697) at half the LLM calls, and within noise of never (0.694). On this data, the router's main benefit is the latency it saves.

> **key:** Decide with the full pipeline. On SciFact, multi-query raised first-stage nDCG and recall, but with this reranker the final top 10 barely moved while every request paid seconds of LLM time. This reranker is a small model trained on short web passages that reads at most 512 tokens per pair here (12% of these candidate pairs were cut; at the 256 used elsewhere, 81%). Better investments: a stronger reranker or hybrid retrieval alone. Rerun this grid on your own judged queries.

**Quiz:** Suppose pool recall@50 rises 10 points with multi-query, nDCG@10 after reranking is flat (+0.002, not significant), and p50 latency rises 700 ms. What is the decision?
A. Ship it: recall is what multi-query is for
B. Raise N to 10 so the recall gain becomes larger
C. Ship it, but only after switching from RRF to union
D. Do not ship as is: the gain never reaches the top 10, so improve or replace the reranker first, or gate multi-query to the queries that need it

*Answer:* D. Do not ship as is: the gain never reaches the top 10, so improve or replace the reranker first, or gate multi-query to the queries that need it. What users see is the reranked top 10. A recall gain that the reranker does not convert is pure cost. Fix the stage that throws the gain away (the reranker), or confine the extra latency to queries where first retrieval looks weak, then remeasure.

**Quiz:** In the SciFact run, adding the paraphrase to q0 left recall@100 at exactly 0.925, and its median cosine to the original was 0.92. What is the best use of this finding?
A. Generate more paraphrases, since one was not enough
B. Drop or pre-filter near-copy paraphrases with a cosine guard and spend the search on a more distant strategy
C. Weight the paraphrase list 2 in RRF
D. Replace RRF with max-score merging

*Answer:* B. Drop or pre-filter near-copy paraphrases with a cosine guard and spend the search on a more distant strategy. A near-copy retrieves almost the same list, so it adds a search and duplicate votes but no documents. The cosine is known before searching, so a guard can skip it; keywords and pseudo-answers, which overlap less, added recall here.

> **warn:** SciFact claims are well-formed single sentences written by experts; real user queries are often vaguer, which is where multi-query should help most. One LLM, one reranker, one collection and 300 claims: the method transfers, the numbers do not.

## Sources

- [LangChain: MultiQueryRetriever (API reference)](https://reference.langchain.com/python/langchain-classic/retrievers/multi_query/MultiQueryRetriever)
- [LangChain source: retrievers/multi_query.py](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/retrievers/multi_query.py)
- [LlamaIndex: Reciprocal Rerank Fusion Retriever example](https://developers.llamaindex.ai/python/examples/retrievers/reciprocal_rerank_fusion/)
- [LlamaIndex source: QueryFusionRetriever (fusion_retriever.py)](https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/retrievers/fusion_retriever.py)
- [LlamaIndex: Sub Question Query Engine](https://developers.llamaindex.ai/python/examples/query_engine/sub_question_query_engine/)
- [Rackauckas: RAG-Fusion, a New Take on Retrieval-Augmented Generation](https://arxiv.org/abs/2402.03367)
- [Raudaschl: rag-fusion reference repository](https://github.com/Raudaschl/rag-fusion)
- [Scaling Retrieval Augmented Generation with RAG Fusion: Lessons from an Industry Deployment](https://arxiv.org/abs/2603.02153)
- [Benham, Mackenzie, Moffat, Culpepper: Boosting Search Performance Using Query Variations](https://arxiv.org/abs/1811.06147)
- [Penha, Camara, Hauff: Evaluating the Robustness of Retrieval Pipelines with Query Variation Generators](https://arxiv.org/abs/2111.13057)
- [Press et al.: Measuring and Narrowing the Compositionality Gap in Language Models (Self-Ask)](https://arxiv.org/abs/2210.03350)
- [Cormack, Clarke, Buettcher: Reciprocal Rank Fusion (SIGIR 2009)](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)
- [Li et al.: DMQR-RAG, Diverse Multi-Query Rewriting for RAG](https://arxiv.org/abs/2411.13154)
- [Zheng et al.: Take a Step Back, Evoking Reasoning via Abstraction in Large Language Models](https://arxiv.org/abs/2310.06117)
- [BEIR benchmark repository (SciFact and other datasets)](https://github.com/beir-cellar/beir)
- [ranx: ranking evaluation and fusion library](https://github.com/AmenRa/ranx)
- [bm25s: fast BM25 in Python](https://github.com/xhluca/bm25s)
- [sentence-transformers/all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [cross-encoder/ms-marco-MiniLM-L6-v2 model card](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [Ollama docs: structured outputs](https://docs.ollama.com/capabilities/structured-outputs)
