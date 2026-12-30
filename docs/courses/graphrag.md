# GraphRAG: entity graphs, communities and graph-based retrieval

How GraphRAG builds an LLM-extracted entity graph and community reports, how global, local and DRIFT search use them, what it costs, cheaper variants, and when a graph beats vector RAG.

Applied AI · Advanced · 11 lessons · about 150 minutes · https://devdump.katkode.com/courses/graphrag

Why it matters: GraphRAG adds a knowledge graph to the RAG pipeline.

Prerequisites: [Retrieval-augmented generation: the pipeline and its failures](https://devdump.katkode.com/courses/rag.md)

## What you will learn

- Explain why top-k chunk retrieval fails on global sensemaking questions and how GraphRAG reframes them
- Trace LLM extraction, gleaning, merging and entity resolution on a toy corpus and read the output tables
- Compute modularity for a partition and explain what Leiden's refinement and the community hierarchy add
- Predict the context global, local and DRIFT search send to the LLM, and count their calls
- Explain how dynamic community selection and LazyGraphRAG cut cost, and pick one for a workload
- Compute Personalized PageRank by power iteration and compare HippoRAG, LightRAG and FastGraphRAG
- Use independent evaluations to decide when a graph beats vector RAG, including querying an existing KG

## Lesson 1: Why chunk retrieval cannot answer 'what are the main themes?'

In the RAG course you built the standard pipeline: split documents into chunks, embed them, retrieve the top k chunks closest to the question, and let the LLM answer from those. Edge et al. call this **vector RAG**. It works when the answer lives in a few chunks.

This course is about questions where it does not: **global questions** such as "What are the main risks facing this company?" or "What are the key themes in these podcasts?" The answer is spread across the whole corpus, and no single chunk is similar to the question.

The GraphRAG paper (Edge et al., Microsoft Research, arXiv 2404.16130) names this task **query-focused summarization (QFS)**: produce a summary of a whole corpus, shaped by a question. Classic QFS methods summarize all the text, which does not scale to the million-token corpora RAG targets. Vector RAG scales, but only ever sees k chunks.

GraphRAG combines the two: it spends LLM calls *at indexing time* to build a summarized structure of the corpus, so that a global question can be answered from those summaries instead of raw chunks.

Our running example is a corpus of 8 short chunks about a fictional startup, **Quillfern Labs**:

1. c1: Ada Moss founded Quillfern Labs and leads its Rover X2 delivery robot program.
2. c2: Every Rover X2 uses drive motors supplied by Kite Motors.
3. c3: In March a faulty Kite Motors batch triggered the Rover X2 recall.
4. c4: Ada Moss announced the recall and paused shipments from the Pune plant.
5. c5: The Pune plant assembles every Rover X2.
6. c6: Quillfern Labs closed a Series B round led by Northgate Capital.
7. c7: Quillfern CFO Ben Ortiz, formerly a Northgate Capital partner, negotiated the Series B.
8. c8: Northgate Capital also backs Corvid Drones, a rival delivery startup.

To keep the scores checkable, the next step uses the simplest retriever, **TF-IDF** (term frequency times inverse document frequency), in place of an embedding model. A word's weight in a chunk is how often it appears there, times one plus the log of the number of chunks divided by the number of chunks that contain it. So a rare word counts a lot and a word found nearly everywhere counts little. A chunk scores high when it shares heavily weighted words with the question. **Stop words**, very common words such as "the", "are" and "what", are removed first because they say nothing about the topic.

**Predict:** A user asks: "What are the main risks facing Quillfern Labs?" A retriever picks the top 2 chunks by similarity to the question. Which two chunks do you expect, and do they contain the risks?

*Answer:* With a TF-IDF word-overlap retriever (computed by script, stop words removed), only three chunks share any term with the question, through the words *Quillfern* and *Labs*: **c6** (score 0.410, the Series B), **c1** (0.370, the founding) and c7 (0.151, Quillfern only). Every other chunk scores 0.

Neither contains a risk. The real risks are in c3 and c4 (a supplier caused a recall) and c8 (the lead investor backs a rival). Nothing in the question points at those words. A dense embedder behaves differently in detail, but the problem stays: the query describes a *kind* of content, not specific content.

**Animation: Top-k retrieval for a global question**
1. Eight chunks, one global question: what are the main risks facing Quillfern Labs?
2. Scores against the question (simplified: a TF-IDF retriever stands in for embeddings). Only the chunks that name the company match at all.
3. Mark the chunks that actually describe a risk: c3 and c4 (recall caused by a supplier) and c8 (investor backs a rival). The top 2 contain none of them.
4. Raising k does not fix this at scale: at 1 million tokens, the risks could be scattered over hundreds of chunks, and the context window holds only a sample of them.

The paper's other baseline is to skip retrieval and summarize *everything*: shuffle all source chunks into context-sized batches, have the LLM answer the question from each batch (map), then combine the partial answers (reduce). They call this **TS** (text summarization). It reads the whole corpus on every query, which is correct but expensive.

GraphRAG keeps the map-reduce idea but runs it over **community summaries**: compact reports about groups of related entities, written once at indexing time. The next lessons build that index step by step.

**Animation: The GraphRAG pipeline at a glance**
1. Indexing, part 1: split the corpus and have an LLM read every chunk to extract entities and relationships. This is where most of the LLM cost goes.
2. Indexing, part 2: merge the per-chunk extractions into one graph, then partition it into communities of densely connected entities. This step needs no LLM.
3. Indexing, part 3: an LLM writes a report for every community. These reports are the index that global questions will read.
4. Query time: each batch of community reports produces a partial answer in parallel (map), and the best partial answers are combined into one global answer (reduce).

> **key:** GraphRAG moves work from query time to indexing time. It pays many LLM calls up front to turn the corpus into a graph and a set of pre-written community summaries, so that global questions can be answered by reading summaries instead of sampling chunks.

> **warn:** GraphRAG is not a better retriever for every question. For a specific fact ("Who supplies Rover X2 motors?") plain vector RAG already finds c2, and the paper itself shows vector RAG gives the most *direct* answers. GraphRAG's measured gains are on broad sensemaking questions, the ones that need an understanding of the whole corpus.

**Quiz:** Which question is the best fit for GraphRAG's global search rather than plain vector RAG?
A. What year was Quillfern Labs founded?
B. Across all 2,000 support tickets, what recurring complaint themes appear?
C. Which supplier makes the Rover X2 drive motors?
D. What is Ben Ortiz's job title?

*Answer:* B. Across all 2,000 support tickets, what recurring complaint themes appear?. The ticket-themes question needs a summary over the whole corpus, with no single chunk similar to the query. The other three are local fact lookups that top-k retrieval answers well and more cheaply.

**Quiz:** Why does increasing k (retrieving more chunks) not solve global questions on a 1-million-token corpus?
A. Because embeddings cannot represent questions
B. Because LLMs cannot read more than 10 chunks
C. Because chunks overlap by 100 tokens
D. Because the retrieved set is still ranked by similarity to the question and bounded by the context window, so it is a biased sample, not the whole corpus

*Answer:* D. Because the retrieved set is still ranked by similarity to the question and bounded by the context window, so it is a biased sample, not the whole corpus. Retrieval chooses what is similar to the question words, and the context window caps how much fits. For "main themes" the relevant evidence is everywhere, so any top-k set is a sample presented as if it were a global view.

## Lesson 2: From chunks to an entity graph with LLM extraction

The first indexing stage turns each chunk (GraphRAG calls it a **TextUnit**) into a small graph. An LLM reads the chunk and lists:

- **entities**: a name, a type, and a short description;
- **relationships**: a source entity, a target entity, a description of how they relate, and a numeric strength.

The entity types come from configuration. In the current microsoft/graphrag defaults (version 3.x) they are organization, person, geo (a place) and event. Our toy adds a product type so that Rover X2 is kept.

The default prompt asks for one delimited tuple per record, which the code then parses with plain string splitting. For chunk c3 the output would look like the block below (descriptions shortened). Names are upper-cased during parsing, which is the first step of merging.

```
("entity"<|>KITE MOTORS<|>ORGANIZATION<|>Supplier whose faulty March batch of motors triggered a recall)
##
("entity"<|>ROVER X2<|>PRODUCT<|>Delivery robot recalled after a faulty motor batch)
##
("entity"<|>RECALL<|>EVENT<|>March recall of Rover X2 robots)
##
("relationship"<|>KITE MOTORS<|>RECALL<|>Kite Motors' faulty batch caused the recall<|>8)
##
("relationship"<|>ROVER X2<|>RECALL<|>Rover X2 robots were recalled<|>9)
##
("relationship"<|>ROVER X2<|>KITE MOTORS<|>Kite Motors supplies Rover X2 motors<|>7)
<|COMPLETE|>
```
*Illustrative extraction for chunk c3 in GraphRAG's tuple format. The last field of a relationship is the LLM's strength score.*

**Chunk size is a cost and recall knob.** Fewer, larger chunks mean fewer LLM calls, but the paper reports that GPT-4 extracted almost twice as many entity references from 600-token chunks as from 2400-token chunks on a sample of HotpotQA, a public question-answering dataset of about 113,000 questions built from Wikipedia, where each answer needs facts from two articles. The current docs default to 1200-token chunks with 100 tokens of overlap.

To recover what large chunks miss, GraphRAG uses **gleaning**, a self-reflection step: after the first extraction it tells the model that "MANY entities and relationships were missed" and asks it to add them, then optionally asks a yes or no question about whether more remain. The loop below is a simplified copy of the repo's `GraphExtractor`.

**Animation: Counting LLM calls in the gleaning loop**
1. Default config: max_gleanings = 1. The first extraction is LLM call 1.
2. One continuation call asks for the missed entities and appends them. That is call 2.
3. With max_gleanings = 1, i = 0 is already the last round, so the loop breaks before the yes or no check. Default cost: 2 calls per chunk.
4. With max_gleanings = 2, round 0 does not break. The model is asked whether more entities remain (call 3) and answers Y.
5. Round 1 makes a second continuation call (call 4) and then breaks. Worst case for max_gleanings = g is 2g calls per chunk.

**Merging.** The per-chunk subgraphs are combined. In the current code, entities with the same title and type merge into one node that keeps a *list* of descriptions; relationships with the same source and target merge into one edge whose weight is the sum of the strength scores. The paper describes the same idea with weight equal to the number of duplicate extractions, which is what our toy uses for simplicity.

**Description summarization.** A node seen in several chunks now has several descriptions. An LLM call condenses each list into one description. Elements with a single description need no call.

**Animation: Eight chunks become one entity graph**
1. Chunk c1 yields three entities and three relationships. Each extraction is a small subgraph local to that chunk.
2. Chunks c2 and c3 add Kite Motors and the recall. ROVER X2 to KITE MOTORS is extracted in both chunks, so the two instances merge into one edge of weight 2.
3. Chunks c4 and c5 attach the Pune plant and link Ada Moss to the recall. Matching is by exact name, so every 'Rover X2' mention lands on the same node.
4. Chunks c6 to c8 add the funding story. The full graph has 10 nodes and 15 edges with total weight 16. Nothing in it says yet which nodes form a topic.

> **warn:** Entity matching is exact string matching (the paper says so explicitly). If one chunk says "Quillfern Labs" and another says "Quillfern", you get two nodes. The paper notes GraphRAG is fairly resilient because such duplicates usually end up in the same community, but in practice prompt tuning or an entity-resolution pass (a step that decides which differently written names mean the same thing and merges them) matters.

**Fixing duplicates before they spread.** Suppose c7 had been extracted as QUILLFERN (no "Labs"). The graph then has 11 nodes: QUILLFERN, linked only to Ben Ortiz, and QUILLFERN LABS, linked to Ada Moss, Rover X2 and the Series B. Recomputed with networkx, the best 2-way split now puts QUILLFERN LABS with the product side and QUILLFERN with funding, and modularity *rises* from 0.367 to 0.389. The company is now in two communities, so each report sees half of it, and the higher score did not catch the error.

The usual repair is an **entity resolution** pass before merging: normalize names (case, punctuation, legal suffixes such as Labs or Inc), propose merges from fuzzy string or embedding similarity, and let an LLM or a person confirm ambiguous pairs. Blocking, match weights and clustering of match pairs belong to the Entity normalization course; lesson 7 shows the GraphRAG levers (entity types and prompt tuning).

Counting our toy's description summaries: 8 of the 10 entities appear in 2 or more chunks (Rover X2 in 4; Quillfern Labs and Northgate Capital in 3; the rest except Ben Ortiz and Corvid Drones in 2), so they each need 1 summarization call. Only one relationship (Rover X2 to Kite Motors) was extracted twice, so 1 more call. That is 9 summarization calls on top of 16 extraction calls.

> **key:** The graph is an LLM's *abstractive summary* of the corpus (written in the model's own words, not copied sentences), not a parse of it. Every node and edge carries an LLM-written description, and those descriptions, not the raw text, are what later stages summarize.

**Quiz:** A chunk is extracted with max_gleanings = 3 and the model always answers Y to the yes or no check. How many LLM calls does that chunk cost?
A. 4
B. 3
C. 6
D. 7

*Answer:* C. 6. One initial call, then 3 continuation calls, plus a yes or no check after rounds 0 and 1 (round 2 breaks before checking): 1 + 3 + 2 = 6, which is 2g for g = 3.

**Quiz:** After merging, the node QUILLFERN LABS has descriptions from 3 chunks and BEN ORTIZ has one. How many description-summarization LLM calls do these two nodes need?
A. 1
B. 2
C. 4
D. 0

*Answer:* A. 1. Only lists with more than one description are sent to the LLM. QUILLFERN LABS needs 1 call; BEN ORTIZ keeps its single description as is.

## Lesson 3: Finding communities: modularity and the Leiden algorithm

A graph of thousands of entities is still too big to summarize in one prompt. GraphRAG's key move is to **partition** it into **communities**: groups of nodes with many edges inside the group and few edges leaving it. Each community becomes the unit that one LLM call summarizes.

Finding communities needs no LLM. It is classic network science, and GraphRAG uses the **Leiden** algorithm (Traag, Waltman and van Eck, 2019), applied hierarchically.

How do we score a partition? **Modularity** compares the edges that fall inside communities with the number you would expect if edges were rewired at random while keeping every node's degree. For community $c$, let $L_c$ be the (weighted) number of edges inside it, $k_c$ the sum of degrees of its nodes, and $m$ the total edge weight of the graph. With weights, a node's degree is the total weight of its edges. The resolution $\gamma$ multiplies the chance term: it is usually 1, and raising it penalizes large communities more, so the best partition has more, smaller communities.

$$
Q = \sum_{c} \left[ \frac{L_c}{m} - \gamma \left( \frac{k_c}{2m} \right)^2 \right]
$$
*First term: the fraction of edge weight inside c. Second term: the fraction expected inside c by chance. Q is high when communities hold far more internal edges than chance predicts.*

**Where the chance term comes from.** Cut every edge into its two ends: the graph has $2m$ ends, and a node of weighted degree $k$ owns $k$ of them, so community $c$ owns $k_c$. Random rewiring joins ends at random. One end of an edge lands in $c$ with probability $k_c / 2m$, and on a large graph the other end does too, nearly independently, so the edge falls inside $c$ with probability $(k_c / 2m)^2$. Subtracting that expected share from the real share $L_c / m$ leaves what the community holds beyond chance. Summed over communities, that is $Q$.

Worked numbers for our toy graph (computed with networkx, a Python graph library, weighted, $\gamma = 1$). Total weight $m = 16$ (15 edges, one with weight 2).

- Community A = {Ada Moss, Rover X2, Kite Motors, Recall, Pune plant}: $L_A = 8$, $k_A = 18$, term $= 8/16 - (18/32)^2 = 0.5 - 0.3164 = 0.1836$.
- Community B = {Quillfern Labs, Series B, Northgate Capital, Ben Ortiz, Corvid Drones}: $L_B = 6$, $k_B = 14$, term $= 6/16 - (14/32)^2 = 0.375 - 0.1914 = 0.1836$.

So $Q = 0.367$. A brute-force search over every partition of the 10 nodes confirms nothing beats it, and Louvain (an older optimizer, compared below; networkx, seed 0) returns exactly this partition. Leiden was not run on the toy; it optimizes the same score, so at best it could only match 0.367.

**Predict:** Start from that best partition and move one node to the other community. Which single move do you think hurts modularity most: moving Quillfern Labs into A, or moving Rover X2 into B?

*Answer:* Moving **Rover X2** is far worse: Q drops from 0.367 to **0.094**. Rover X2 has 6 units of edge weight and 5 of them stay in A, so moving it turns most of A's internal edges into crossing edges.

Moving **Quillfern Labs** only drops Q to **0.305**, because it is a bridge with exactly two edges to each side. Bridges that connect topics are the nodes whose assignment is least certain.

**Animation: Modularity of different partitions of the toy graph**
1. Putting all nodes in one community gives Q = 0: everything is inside, but that is also exactly what chance predicts.
2. Every node alone gives a negative Q (-0.115): there are no internal edges, but the chance term is still subtracted.
3. The product and funding split reaches Q = 0.367, the maximum over all 2-way splits.
4. Single-node moves from the best split: moving the bridge Quillfern costs a little (0.305); moving the hub Rover X2 wrecks the structure (0.094).

**Animation: Communities that maximize modularity**
1. The same graph before clustering. Only 2 of the 15 edges (Ada Moss to Quillfern, Quillfern to Rover X2) will end up crossing between the two groups.
2. Louvain on the weighted graph (networkx, seed 0) returns two communities, the best partition by brute force: product and supply (blue) and funding (orange). Q = 0.367.
3. Surprise: Quillfern Labs, the company itself, lands in funding. It has 2 edges to each side; the tie breaks on the chance term, since A already holds degree 18. Structure, not meaning, decides.
4. Each community has 5 nodes, under the default max_cluster_size of 10, so hierarchical Leiden stops here: these two are leaf communities and get one report each.

**Why Leiden rather than Louvain?** Louvain, the older popular modularity optimizer, alternates two phases: move single nodes to the neighbouring community that most improves Q, then collapse each community into one node and repeat. Traag et al. showed this can produce communities that are badly connected (held together by only a few edges) or even internally disconnected (falling into pieces with no path between them inside the community); in their experiments up to 25% of communities were badly connected and up to 16% disconnected.

Leiden adds a **refinement** phase between moving and aggregating: inside each community it re-merges nodes starting from singletons, so only well-connected subsets are collapsed. It is proven to return connected communities, and the authors also found it faster than Louvain.

**Hierarchy.** The paper applies Leiden recursively: find communities, then detect sub-communities inside each, until leaves cannot be split further. Each level is a complete partition of the graph in the paper, labelled C0 (root, fewest communities) down to C3 in its experiments. In the current microsoft/graphrag code, clustering uses `hierarchical_leiden` from graspologic-native (the Rust core of graspologic, a Python graph-statistics library) with a `max_cluster_size` (default 10): a community larger than that is split again, while a smaller one is not, so deeper levels hold only the nodes of split communities. Our 5-node communities are already under the default, so with default settings the toy has a single level. The figure below lowers max_cluster_size to 4 to show what a second level looks like.

**Animation: A second hierarchy level (max_cluster_size lowered to 4)**
1. Level 0 is the partition from before: A (product and supply) and B (funding), 5 nodes each. With max_cluster_size = 4 both are too big, so each is clustered again on its own subgraph.
2. Inside B, the best split (brute force, Q = 0.111 on B alone) is B1 = the deal (Quillfern Labs, Series B, Ben Ortiz) and B2 = the investor portfolio (Northgate, Corvid Drones).
3. Inside A, Louvain returns A1 = supplier (Rover X2, Kite Motors) and A2 = recall response (Ada Moss, Recall, Pune plant). Here the split only ties with no split (both Q = 0 on A alone), so it is a fragile cut.
4. The result is a tree: level 0 has A and B, level 1 has A1, A2, B1, B2, and every level is a complete partition. Each community at each level gets its own report; lesson 4 shows how a level-0 report reuses the level-1 ones.

> **key:** Communities come from edge structure alone. Leiden never reads a description; it only sees nodes and weighted edges. That is why the extraction quality from lesson 2 decides the quality of the topics.

> **tip:** Modularity has a known resolution limit: on very large graphs it can merge small, genuine communities. Raising $\gamma$, as described with the formula, is one remedy; GraphRAG's recursive splitting is another way to get fine-grained groups.

**Quiz:** Community X has internal weight $L_X = 4$ and degree sum $k_X = 12$ in a graph with $m = 20$. What is its modularity term?
A. 0.20 - 0.09 = 0.11
B. 0.20 - 0.30 = -0.10
C. 0.40 - 0.09 = 0.31
D. 0.20 - 0.36 = -0.16

*Answer:* A. 0.20 - 0.09 = 0.11. $L_X/m = 4/20 = 0.20$ and $(k_X/2m)^2 = (12/40)^2 = 0.09$, so the term is 0.11. Dividing by $m$ rather than $2m$ in the second term is the common slip.

**Quiz:** Louvain returns a community whose nodes split into two parts with no path between them inside the community. What does Leiden change to prevent this?
A. It uses a higher resolution parameter
B. It runs Louvain several times and averages the result
C. It deletes low-weight edges before clustering
D. It refines each community from singletons before aggregation, so only well-connected subsets are collapsed into one node

*Answer:* D. It refines each community from singletons before aggregation, so only well-connected subsets are collapsed into one node. The refinement phase is Leiden's core addition. Aggregating the refined partition means a community that has become disconnected can still be split apart later.

## Lesson 4: Community summaries and map-reduce global search

Each community now gets a **community report** written by an LLM. The paper fills the prompt in priority order: for each edge in decreasing order of combined source and target degree, add the source node's description, the target node's description, the edge description and related claims, until the token limit is reached. **Claims** are optional extra records the extraction step can be asked for: important factual statements about entities, such as dates, events and interactions with other entities. Degree here is simply a node's number of edges. Prominent structure goes in first.

In community A the top edge is Rover X2 to Recall (degree 5 + 4 = 9), then Ada Moss to Rover X2 (3 + 5 = 8).

For **higher-level** communities, the raw element descriptions may not fit. The paper's rule: if they fit, summarize them directly; otherwise replace sub-communities' element descriptions with their (shorter) sub-community reports, largest first, until the context fits. That is how summaries roll up the hierarchy.

The repo's report prompt asks for JSON with a title, an executive summary, an impact severity rating from 0 to 10, a one-sentence rating explanation, and 5 to 10 findings with data references.

**The roll-up on the toy.** Take the two-level tree from lesson 3 and a toy report-context limit of 90 tokens (counting words as tokens). Community A's raw element descriptions (5 entities, 7 internal edges) come to 129 words: too many. Its sub-communities' element descriptions are 58 words (A2: Ada Moss, Recall, Pune plant) and 44 words (A1: Rover X2, Kite Motors); the 4 edges that cross between them add 27.

Substitute the largest first: A2's 58 words become its 13-word report, leaving 84 words, which fits. With a 60-word limit A1 is swapped too (15 words), leaving 55. Counted by script; the sub-reports are hand-written.

```
Report A  Rover X2 supply chain and recall
  summary: Quillfern's Rover X2 robot depends on a single motor supplier,
    Kite Motors. A faulty March batch triggered a recall announced by
    Ada Moss, and shipments from the Pune plant were paused.
  findings: single-supplier dependency; recall; paused production

Report B  Quillfern funding and Northgate Capital
  summary: Quillfern closed a Series B led by Northgate Capital. CFO Ben
    Ortiz, a former Northgate partner, negotiated it. Northgate also
    backs Corvid Drones, a rival delivery startup.
  findings: investor-rival overlap; CFO tied to lead investor
```
*Our two community reports, condensed and written by hand to show the shape. Real reports are longer and cite entity and relationship ids.*

**Global search** answers a question from the reports of one chosen hierarchy level, in map-reduce form:

1. **Prepare**: shuffle the reports and pack them into batches of a fixed token size. Shuffling spreads related material across batches so that no single context window holds (and might lose) all of it.
2. **Map**: for each batch in parallel, the LLM writes key points that answer the question, each with an **importance score from 0 to 100**. Points scored 0 are dropped.
3. **Reduce**: sort all surviving points by score, add them to one context until the token budget is full, and generate the final answer.

```
---Role---
You are a helpful assistant responding to questions about data in the tables provided.
---Goal---
Generate a response consisting of a list of key points that responds to the user's question ...
Each key point ... should have:
- Description: A comprehensive description of the point.
- Importance Score: An integer score between 0-100 ... An 'I don't know' type of response should have a score of 0.
---Data tables---
{context_data}

# map output for batch A (illustrative scores)
{"points": [
  {"description": "Rover X2 depends on one motor supplier, Kite Motors [Data: Reports (0)]", "score": 85},
  {"description": "A faulty batch caused a recall and paused Pune shipments [Data: Reports (0)]", "score": 70}]}
```
*Abridged from the repo's MAP_SYSTEM_PROMPT (the real one repeats the goal and asks for report-id citations, at most 5 ids each). Below it, the JSON a map call returns.*

**Reduce packing, as the repo does it.** All points from all batches are pooled, every point with score 0 is dropped, and the rest are sorted by score. Each point becomes a block like `----Analyst 1----`, then `Importance Score: 85`, then the text. Blocks are appended until the next one would exceed the reduce budget (`data_max_tokens`, 12,000 by default), and the reduce prompt receives them as its report data.

**The no-data path.** If every point scored 0, the reduce LLM is never called: global search returns the canned answer "I am sorry but I am unable to answer this question given the provided data." with 0 reduce calls, unless `allow_general_knowledge` is switched on (the docs warn that this may increase hallucinations).

**Animation: Global search over the two toy reports**
1. The question arrives. Simplified: with a toy budget of one report per batch, each report gets its own map call; real batches hold many reports.
2. Map calls run in parallel, one per batch. Each sees only its batch plus the question.
3. Each map call returns scored key points (illustrative scores). The supply-chain points score high; the CFO link is a weaker risk.
4. Reduce: points are sorted 85, 70, 55, 20 and packed into one context until the token budget is full (all 4 fit here), then the final answer is written.

Compare this with lesson 1: chunk retrieval returned c6 and c1, with no risk in them. Global search found the supplier risk and the investor overlap because **every** community was asked, and the communities were defined by the graph rather than by similarity to the question.

The cost: one map call per batch. The paper measured how many tokens each level needs per query on its **Podcast** corpus: public transcripts of the Behind the Tech podcast with Kevin Scott, cut into 1669 chunks of 600 tokens (about 1 million tokens). Its second dataset, **News**, is a benchmark set of news articles from September 2013 to December 2023, about 1.7 million tokens.

The figure also quotes a **win rate**. The paper had an LLM judge compare two answers to the same question; a method's win rate is the share of those comparisons its answer won. **Comprehensiveness** (how fully an answer covers the question) and **diversity** (how varied its perspectives are) are two of the criteria. Lesson 6 explains this evaluation.

**Animation: Context tokens per global query (Podcast corpus)**
1. Source-text map-reduce (TS) reads all 1669 chunks, about 1.01 million tokens, on every query.
2. Low-level reports (C3) need 746,100 tokens: 26 to 33% fewer than TS across the two datasets.
3. Root-level reports (C0) need only 26,657 tokens, 2.6% of TS. The paper reports C0 still beat vector RAG on comprehensiveness (72% win rate).

GraphRAG also offers other query modes over the same index (from the official docs). **Local search** starts from the entities most similar to the question and gathers their neighbourhood; **DRIFT search** (Dynamic Reasoning and Inference with Flexible Traversal) primes with the most relevant community reports and then runs local searches on follow-up questions; **basic search** is plain top-k vector RAG, for comparison. The next lesson works through local search and DRIFT on the toy.

> **warn:** Global search is not cheap per query. The docs call it resource-intensive: the map step makes one LLM call per batch of reports, so lower (more detailed) levels cost more calls. Picking the community level is a quality versus cost dial.

> **key:** Global search never retrieves by similarity. It asks every community at one level, lets the LLM score how useful each partial answer is, and keeps the best points. That is what makes it work for questions that look like nothing in the corpus.

**Quiz:** In the map step, one batch returns only points with importance score 0. What happens to them?
A. They are filtered out before the reduce step
B. They are kept but sorted last
C. They trigger a retry with a larger batch
D. They are replaced by raw text chunks

*Answer:* A. They are filtered out before the reduce step. Both the paper and the repo drop score-0 answers. If every map answer scores 0, the repo returns a canned "I do not know" unless general knowledge is explicitly allowed.

**Quiz:** You need to answer 200 broad questions a day over the same corpus and cost matters most. Based on the paper's Podcast results, which level is the best starting point?
A. C3, because it is most detailed
B. TS, because it reads the source text
C. C0, because it uses about 2.6% of TS's tokens while still beating vector RAG on comprehensiveness and diversity
D. Vector RAG, because it is cheapest

*Answer:* C. C0, because it uses about 2.6% of TS's tokens while still beating vector RAG on comprehensiveness and diversity. The paper recommends root-level summaries for repeated global queries: dramatically fewer tokens with a modest drop versus other global methods. Vector RAG is cheapest but loses on comprehensiveness and diversity for these questions.

**Quiz:** Global search maps a question over 6 report batches and every returned point scores 0. With default settings, how many LLM calls did the whole query make?
A. 7: 6 map calls plus 1 reduce call
B. 6: the map calls only, because the reduce call is skipped and a canned answer is returned
C. 0: global search checks relevance before mapping
D. 12: each batch is retried once

*Answer:* B. 6: the map calls only, because the reduce call is skipped and a canned answer is returned. The repo filters score-0 points before reduce; when nothing survives it returns NO_DATA_ANSWER without calling the LLM again. The 6 map calls were already spent, which is why a question the corpus cannot answer still costs a full map pass.

## Lesson 5: Local search and DRIFT on the toy graph

Global search asks every community, which is right for "what are the main risks?" but wasteful for a question about one thing, such as **"What happened with the Rover X2 recall?"** The answer sits in a small neighbourhood of the graph: the recall, the product, the supplier, the plant.

**Local search** answers from that neighbourhood. It finds the entities closest to the question, follows the graph out from them, and packs four kinds of evidence into one context window: community reports, entity rows, relationship rows and the raw text units (chunks) the entities came from. This lesson runs it on the toy step by step, then shows **DRIFT**, which adds a global first step.

**Step 1: map the question to entities.** At indexing time GraphRAG embeds each entity as the string `TITLE:description`. At query time it embeds the question and asks the vector store for the nearest entities. The code requests `top_k_entities` x 2 candidates (an oversampling factor of 2 that leaves room for excluded names), so 20 with the default of 10.

To keep the numbers checkable, the toy replaces the embedding model with **word-count cosine**: count each non-stop word, then take the cosine of the two count vectors (no IDF this time). The toy keeps the top 4 so that budgets matter.

**Animation: Question vs entity TITLE:description (word-count cosine)**
1. Query words after stop words: happened, rover, x2, recall. Each bar is the cosine with one entity string (simplified: word counts stand in for embeddings).
2. The toy keeps the top 4: RECALL, PUNE PLANT, ADA MOSS, KITE MOTORS. The funding entities share no word with the question and score 0.
3. Surprise: ROVER X2, the product the question names, is only 5th. Its description is long, which dilutes the cosine. The graph will bring it back in step 2.

**Step 2: gather candidates from the graph.** Read from the repo's `LocalSearchMixedContext`:

- **Community reports**: the communities the selected entities belong to, ranked by how many selected entities each contains, then by report rank. All four are in A, so report A comes first and B is not a candidate.
- **Relationships**: first edges *between* selected entities, ranked by combined degree (the sum of the two endpoint degrees); then edges to outside entities, ranked first by how many selected entities link to that outsider, then by combined degree. ROVER X2 is linked by all 4 selected entities, so its edges lead that list.
- **Text units**: every chunk a selected entity was extracted from, in entity order, ties broken by how many of that entity's relationships the chunk holds.

$$
B_{\text{reports}} = 0.15\,B, \qquad B_{\text{text units}} = 0.5\,B, \qquad B_{\text{entities+relationships}} = (1 - 0.15 - 0.5)\,B = 0.35\,B
$$
*The budget B (max_context_tokens, 12,000 by default) is split by community_prop = 0.15 and text_unit_prop = 0.5, the current local_search defaults. With B = 12,000 the shares are 1,800, 6,000 and 4,200 tokens.*

**Step 3: fill each share in rank order.** Reports and text units are added one at a time until the next one would overflow the share. The entity and relationship share is filled more cautiously: the entity table goes in first, then the code adds the selected entities one by one, rebuilds the relationship table for that set, and if the total overflows it *reverts to the previous set* and stops.

At 12,000 tokens the toy fits whole. To see the ranking bite, shrink the budget to B = 300 (counting words as tokens): shares of 45 for reports, 105 for entities and relationships, 150 for text units. Report A (37 words) fits. The entity table takes 58 words; RECALL's 4 edges (40 words) fit, but adding PUNE PLANT's edges overflows, so only RECALL's edges stay. All five candidate chunks (54 words) fit.

**Animation: What local search pulls in at a 300-token budget**
1. Step 1 picked RECALL, PUNE PLANT, ADA MOSS and KITE MOTORS (green). Everything else is a candidate only through the graph.
2. Outside entity ROVER X2 is linked by all 4 selected entities (links = 4), so its edges rank first among outgoing edges. QUILLFERN LABS is linked by only one.
3. At B = 300 only the first entity, RECALL, gets its edges in: 4 edges, 40 tokens. Adding PUNE PLANT would overflow the 105-token share, so the builder reverts.
4. Text units in order: c3 and c4 (from RECALL), c5 (PUNE PLANT), c1 (ADA MOSS), c2 (KITE MOTORS). The funding side contributes nothing.

```
-----Reports-----
id|title|content
A|Rover X2 supply chain and recall. Quillfern Rover X2 robot depends on a single motor supplier, Kite Motors. A faulty March batch triggered a recall announced by Ada Moss, and shipments from the Pune plant were paused.

-----Entities-----
entity|description|number of relationships
RECALL|March recall of Rover X2 robots after a faulty Kite Motors motor batch|4
PUNE PLANT|Plant that assembles every Rover X2; shipments paused during the recall|2
ADA MOSS|Founder of Quillfern Labs who leads the Rover X2 program and announced the recall|3
KITE MOTORS|Supplier of Rover X2 drive motors whose faulty March batch triggered the recall|2

-----Relationships-----
source|target|description
ROVER X2|RECALL|Rover X2 robots were recalled
ADA MOSS|RECALL|Ada Moss announced the recall
KITE MOTORS|RECALL|A faulty Kite Motors batch caused the recall
RECALL|PUNE PLANT|Shipments from the Pune plant were paused for the recall

-----Sources-----
id|text
c3|In March a faulty Kite Motors batch triggered the Rover X2 recall.
c4|Ada Moss announced the recall and paused shipments from the Pune plant.
c5|The Pune plant assembles every Rover X2.
c1|Ada Moss founded Quillfern Labs and leads its Rover X2 delivery robot program.
c2|Every Rover X2 uses drive motors supplied by Kite Motors.
```
*The context local search sends at B = 300, printed by script from the toy (word counts as tokens; the real tables also carry ids, and the relationship table a weight column).*

**Predict:** Lesson 1 retrieved chunks with TF-IDF. For "What happened with the Rover X2 recall?", which two chunks does that TF-IDF top 2 return, and which recall facts does it miss that local search includes?

*Answer:* TF-IDF (same scorer as lesson 1, by script) ranks **c3** (0.434) and **c5** (0.329, the Pune plant assembles every Rover X2, which says nothing about the recall). c4 is third (0.223) and c2 fourth (0.214).

So the top 2 miss **c4**, who announced the recall and that shipments were paused. Local search's Sources include c3, c4, c5, c1 and c2: c4 arrives through the RECALL entity and c2 through KITE MOTORS, by graph links rather than word overlap with the question.

> **warn:** The shares are fixed proportions, so a small budget can starve a whole section. At B = 200 the toy's report share is 30 tokens and report A (37) no longer fits, so the context has no report at all; the relationship share also loses RECALL's edges. When answers look shallow, check the context records, not just the answer.

**DRIFT search** (from the docs and the repo's `drift_search` code) runs local search many times, steered by community reports:

1. **Expand the question**: one LLM call writes a hypothetical answer shaped like a randomly chosen community report (the HyDE idea, Hypothetical Document Embeddings: embed a made-up answer rather than the question), and that text is embedded.
2. **Pick reports**: the top `drift_k_followups` reports (20 by default) by cosine similarity to that embedding.
3. **Primer**: the reports are split into `primer_folds` (5) groups; one LLM call per group returns an intermediate answer, a 0 to 100 score and at least five follow-up questions.
4. **Follow-ups**: for `n_depth` (3) rounds, take up to 20 unanswered follow-ups and run a local search on each (DRIFT's own local settings give text units 0.9 and reports 0.1 of the budget). Each returns an answer, a score and new follow-ups. The current code shuffles the queue when no scorer is passed.
5. **Reduce**: one call merges all answers.

$$
\text{calls}_{\max} = \underbrace{1}_{\text{expand}} + \underbrace{5}_{\text{primer folds}} + \underbrace{3 \times 20}_{\text{local searches}} + \underbrace{1}_{\text{reduce}} = 67
$$
*Worst-case LLM calls for one DRIFT query at the default settings; it stops earlier if the queue of follow-ups runs dry. Local search alone makes 1 call.*

**Animation: DRIFT on the toy (illustrative answers)**
1. Toy settings: 2 reports, 1 fold, 2 follow-ups per round, 1 round. The question asks about risk from one event, so it needs both the event and its context.
2. Call 1 writes a hypothetical answer in report format and embeds it; the 2 most similar reports (A, then B) go to the primer.
3. The primer drafts an answer from the reports and proposes follow-up questions, each a local-search seed. Answers here are written by hand to show the shape.
4. Round 1 runs local search on 2 follow-ups (calls 3 and 4). One stays in the product neighbourhood, the other reaches the funding side that a single local search from RECALL would never touch.
5. Call 5 reduces the primer draft and the follow-up answers into one response. Toy total: 5 LLM calls, against 1 for local search and 3 for toy global search.

**Choosing a mode.**

- **Global**: whole-corpus themes ("main risks", "top themes"). Cost: one map call per report batch at the chosen level.
- **Local**: questions about one entity and its neighbourhood ("What happened with the recall?"). Cost: 1 call.
- **DRIFT**: entity questions that also benefit from community context, or that need several hops of exploration. Cost: up to 67 calls at defaults.
- **Basic**: plain top-k vector RAG over text units, the baseline; chunking and retrieval evaluation belong to the RAG course.

> **key:** Local search is graph-shaped retrieval: the question only picks the entry points, and the graph decides the rest of the context. That is why it can include a chunk such as c4 that shares little with the question, and why entity descriptions, degrees and the budget split decide what the LLM sees.

**Quiz:** Which mode fits best: "Who is Ben Ortiz and why might their role be a conflict of interest?"
A. Global search, because conflicts of interest are a corpus-wide theme
B. Basic search, because c7 names Ben Ortiz
C. DRIFT, always, because it reads the most context
D. Local search: BEN ORTIZ is the entry point, and their edge to Northgate plus their community's report (Northgate backs Corvid Drones) carry the conflict

*Answer:* D. Local search: BEN ORTIZ is the entry point, and their edge to Northgate plus their community's report (Northgate backs Corvid Drones) carry the conflict. The question is anchored on one entity, so local search is the cheap fit (1 call): Ben Ortiz's relationships and community report B mention Northgate backing a rival. Basic search finds c7 but not c8, which never names them. DRIFT would also work at up to 67 calls; global search pays for every community.

**Quiz:** With max_context_tokens = 12,000 and the default text_unit_prop and community_prop, how many tokens are left for the entity and relationship tables?
A. 1,800
B. 6,000
C. 4,200
D. 12,000, because entities are added first

*Answer:* C. 4,200. Reports get 0.15 x 12,000 = 1,800, text units 0.5 x 12,000 = 6,000, and entities plus relationships get the rest: (1 - 0.15 - 0.5) x 12,000 = 4,200. The code raises an error if the two proportions sum to more than 1.

## Lesson 6: What GraphRAG costs and how its gains were measured

Let us count LLM calls for the toy under a simplified model of the standard pipeline: default max_gleanings = 1, claim extraction off (it is off by default), one call per summarized description, one call per community report.

- Extraction: 8 chunks x 2 calls = **16**
- Entity description summaries: **8**
- Relationship description summaries: **1**
- Community reports: **2**

Total: **27 LLM calls** to index 8 short chunks. Naive vector RAG makes **0** LLM calls at indexing; it only embeds the 8 chunks. GraphRAG also embeds, by default, the 8 text units, the 10 entity descriptions and the 2 reports: 20 vectors.

**Animation: Indexing LLM calls for the 8-chunk toy**
1. Extraction dominates: 2 calls for each of 8 chunks. The repo docs estimate graph extraction at roughly 75% of indexing cost.
2. Description summaries add 9 calls, one per entity or edge with more than one description.
3. Two community reports bring the total to 27. Naive RAG needs no LLM call to index.

Query time flips the picture only partly: naive RAG makes 1 LLM call per question; toy global search made 3 (2 map, 1 reduce). At real scale, global search makes one map call per batch of reports at the chosen level.

How does indexing scale? Extraction calls grow linearly with corpus size: about $T / (s - o)$ chunks for $T$ tokens, chunk size $s$ and overlap $o$, times calls per chunk. The formula comes from the overlap: each chunk repeats the last $o$ tokens of the one before, so each new chunk moves only $s - o$ fresh tokens forward. With the docs defaults, $s = 1200$ and $o = 100$, each chunk moves 1,100 fresh tokens forward, so a 1,000,000-token corpus needs 1,000,000 divided by 1,100, about 909 chunks. The plot starts from those defaults; move the sliders.

**Animation: Extraction calls versus corpus size (stated model)**
1. Defaults: a 1-million-token corpus is about 909 chunks and about 1,818 extraction calls, before summaries and reports. Simplified: overlap fixed at 100 tokens.
2. The paper's setup used 600-token chunks: about 2,000 chunks per million tokens. Smaller chunks raise recall but double the calls.
3. Turning gleaning off halves the calls but loses the entities the first pass missed; the paper used gleaning to make larger chunks viable.

> **warn:** Do not estimate GraphRAG cost from the number of documents alone. Cost scales with total tokens, chunk size, gleaning rounds, the number of entities and relationships that need summaries, and the number of communities, and the bill is those token totals times your provider's input and output prices. The official docs open with a warning that GraphRAG can consume a lot of LLM resources and suggest starting small.

**How was the quality gain measured?** Global questions have no ground-truth answers, so the paper used **LLM-as-a-judge** head-to-head comparisons, which produce the win rates you met in lesson 4. An LLM generated personas, tasks and questions from a short description of each corpus: 5 users x 5 tasks x 5 questions = 125 questions per dataset. A judge LLM then compared two answers on four criteria:

- **comprehensiveness**: covers all aspects;
- **diversity**: varied perspectives;
- **empowerment**: helps the reader judge;
- **directness**: a *control* criterion that should favour short, focused answers.

**Animation: Head-to-head win rates, Podcast corpus (row beats column, %)**
1. Comprehensiveness. Each cell is how often the row condition beat the column condition over 125 questions, 5 runs each. SS (semantic search, the paper's label) is vector RAG.
2. Read the SS column: every global method beats vector RAG, 72% (C0) to 83% (TS).
3. Among global methods it is close to 50%: C2 beats TS 57% of the time, C0 ties TS at 50%. The graph's win over plain map-reduce is small.
4. Directness (the control). Now SS wins: 65% against C0 and 60% against C1 to C3. Vector RAG gives the most focused answers, as expected.

A second experiment checked the judge with a non-LLM-preference measure: extract factual claims from each answer, count them (comprehensiveness) and cluster them (diversity). All global conditions produced more claims than vector RAG (for News, about 31.6 to 34.2 per answer versus 25.2), significant at p < .05: a significance test says a gap at least that large would appear less than 5% of the time if the two conditions were really equally good. Among the global conditions, including TS, differences were not significant.

Empowerment was mixed: the judge valued specific examples, quotes and citations, which community summaries tend to compress away.

> **key:** The headline result is GraphRAG versus vector RAG on global sensemaking questions: 72 to 83% comprehensiveness win rates on Podcast. Against map-reduce over raw text, the advantage is small; the bigger win there is token cost at query time.

**Quiz:** A team reports "GraphRAG wins 80% of the time" using an LLM judge on comprehensiveness only. What is the best follow-up check, following the paper's design?
A. Nothing, 80% is decisive
B. Switch the judge to a smaller model
C. Remove the questions where GraphRAG lost
D. Also report a control criterion like directness, and validate with a judge-independent measure such as claim counts

*Answer:* D. Also report a control criterion like directness, and validate with a judge-independent measure such as claim counts. The paper adds directness as a control (vector RAG should win it, and does) and validates comprehensiveness and diversity with claim extraction. LLM judges have biases, so a sanity check matters.

**Quiz:** Your corpus doubles from 1M to 2M tokens with the same settings. Roughly what happens to extraction LLM calls?
A. They stay the same because the graph is reused
B. They roughly double, because extraction runs once per chunk
C. They grow quadratically with the number of entity pairs
D. They halve because chunks get larger

*Answer:* B. They roughly double, because extraction runs once per chunk. Extraction is one prompt (plus gleaning) per chunk, so it scales linearly with the number of chunks. Summaries and reports depend on graph size, which also tends to grow.

## Lesson 7: Build it: index the toy corpus and read the output tables

The toy so far was computed by hand. This lesson runs the pipeline for real and compares. With the library the workflow is three commands: `graphrag init` creates `settings.yaml`, a `.env` holding `GRAPHRAG_API_KEY`, and an `input` folder for text files; `graphrag index` builds the index into `output/` as parquet files; `graphrag query` answers with `--method` global (the default), local, drift or basic.

The library calls models through LiteLLM (hosted APIs by default, though LiteLLM can also reach local servers), and to make every step inspectable this lesson runs the same stages as a small script instead, so the commands below are the ones you would run with the library. That script uses GraphRAG's own prompts and a local model, and the tables in this lesson are real output from that run.

```
# needs a model API key in .env
python -m pip install graphrag
graphrag init                 # settings.yaml, .env, input/
cp chunks/*.txt input/
graphrag index                # writes output/*.parquet
graphrag query "What are the main risks facing Quillfern Labs?"
graphrag query "What happened with the Rover X2 recall?" --method local

# settings.yaml keys this course uses (values are the code defaults)
chunking:       {size: 1200, overlap: 100}
extract_graph:  {entity_types: [organization, person, geo, event], max_gleanings: 1}
cluster_graph:  {max_cluster_size: 10}
local_search:   {text_unit_prop: 0.5, community_prop: 0.15, top_k_entities: 10, max_context_tokens: 12000}
global_search:  {dynamic_search_threshold: 1, dynamic_search_max_level: 2}
drift_search:   {drift_k_followups: 20, primer_folds: 5, n_depth: 3}
```
*Commands from the getting-started docs and defaults read from graphrag/config/defaults.py. The yaml lines are a condensed view, not the generated file.*

**The output tables** (from the outputs docs), each a parquet file you can open with `pandas.read_parquet`:

- **entities**: title, type, description (the LLM summary), text_unit_ids, frequency (number of text units), degree.
- **relationships**: source, target, description, weight (the *sum* of the LLM strength scores), combined_degree (sum of endpoint degrees, which local search ranks by), text_unit_ids.
- **communities**: community id, level, parent, children, entity_ids, relationship_ids.
- **community_reports**: title, summary, full_content, rank, findings, and full_content_json.
- **text_units** and **documents**: the chunks and the files they came from.

**The local run.** Same 8 chunks, one chunk per call (the 1,200-token default chunk is far larger than any toy chunk). Prompts: the repo's extraction, continue, summarize, community-report, map, reduce, local and basic prompts, copied verbatim. Model: qwen3:8b (8.2B parameters, Q4_K_M) through Ollama 0.40.9, temperature 0, thinking off, one request at a time; embeddings bge-m3. One gleaning round (the default). Communities: networkx Louvain with weights, seed 0, in place of the graspologic Leiden that GraphRAG uses (both optimize modularity; [Blondel et al.](https://arxiv.org/abs/0803.0476) describe Louvain).

Two runs: the default entity types, and the same plus `product`, the lever that prompt tuning automates.

```
title|type|text_unit_ids
ADA MOSS|PERSON|c1,c4
QUILLFERN LABS|ORGANIZATION|c1,c1,c6
ROVER X2|PRODUCT|c1,c1,c2,c3,c3,c5,c5
KITE MOTORS|ORGANIZATION|c2,c2,c3
FAULTY KITE MOTORS BATCH|EVENT|c3,c3
PUNE PLANT|ORGANIZATION|c4,c4
PUNE|GEO|c5
NORTHGATE CAPITAL|ORGANIZATION|c6,c7,c8
QUILLFERN|ORGANIZATION|c7
BEN ORTIZ|PERSON|c7
SERIES B|EVENT|c7
CORVID DRONES|ORGANIZATION|c8,c8

source|target|weight|text_unit_ids
ADA MOSS|QUILLFERN LABS|18|c1,c1
ADA MOSS|ROVER X2|18|c1,c1
QUILLFERN LABS|ROVER X2|10|c1,c1
KITE MOTORS|ROVER X2|18|c3,c3
KITE MOTORS|FAULTY KITE MOTORS BATCH|18|c3,c3
ROVER X2|FAULTY KITE MOTORS BATCH|10|c3,c3
BEN ORTIZ|QUILLFERN|1|c7
BEN ORTIZ|NORTHGATE CAPITAL|1|c7
QUILLFERN|SERIES B|2|c7,c7
NORTHGATE CAPITAL|BEN ORTIZ|1|c7
SERIES B|NORTHGATE CAPITAL|1|c7
SERIES B|BEN ORTIZ|1|c7
```
*Real output, run 2 (with product): the full entity table, and the relationship rows from chunks c1, c3 and c7. A chunk id repeats when gleaning re-emitted the same record.*

**Animation: Extraction vs the hand-labelled toy graph (10 entities, 15 edges)**
1. Run 1, default types, exact title matching: all 10 gold entities appear, plus 2 extra titles (QUILLFERN and PUNE). Only 9 of 15 gold edges match, with 7 extra pairs.
2. Run 2, product type added: ROVER X2 is now typed PRODUCT, but RECALL disappears (the model extracted FAULTY KITE MOTORS BATCH instead), so 9 of 10 entities and still 9 of 15 edges.
3. Run 2 after a simple resolution pass (QUILLFERN to QUILLFERN LABS, PUNE to PUNE PLANT): 11 of 15 gold edges, 4 extra. All 4 missed edges touch the missing RECALL node.

**Checking the toy's predictions against the real run.**

- **Duplicates, as lesson 2 warned**: both runs produced QUILLFERN from c7 and QUILLFERN LABS from c1 and c6, plus PUNE (a place) next to PUNE PLANT. In run 2 Louvain then put QUILLFERN LABS in Ada Moss's community and QUILLFERN with funding, the kind of split lesson 2 computed.
- **Types matter**: in run 1 ROVER X2 was typed ORGANIZATION in two chunks and EVENT in two, and since entities merge on title *and* type it became two entity rows.
- **Weights**: the model often closed a record with ">" instead of ")" (16 records in run 2, 13 in run 1), so `float()` failed and our parser fell back to weight 1 for 16 of 30 relationship records in each run; GraphRAG's, which also leaves `<|COMPLETE|>` on each last record, would fail 22 of 30. Gleaning also re-emitted records already found, which doubled some weights (18 = 9 + 9).
- **Hallucination**: one c3 extraction says Kite Motors "produced the Rover X2", and the merged KITE MOTORS summary repeats it.
- **Communities**: 3, not 2, with modularity 0.277 in run 2.

**Animation: Indexing LLM calls: lesson 6 model vs the real run**
1. Lesson 6's model for the toy: 16 + 8 + 1 + 2 = 27 calls.
2. Measured, run 2: extraction matches (16), but re-emitted records gave 11 edges more than one description, and Louvain found 3 communities: 38 calls.

**Tokens** (Ollama's prompt_eval_count and eval_count, run 2): 40,713 prompt tokens and 4,672 output tokens for 8 one-sentence chunks, about 160 seconds of local generation. Extraction and gleaning took 30,175 of the prompt tokens, 74%; the docs estimate graph extraction at roughly 75% of indexing cost. Most of each extraction prompt is the fixed instructions and few-shot examples, which is one reason real deployments use much larger chunks.

**Prompt auto-tuning** automates what run 2 did by hand. `graphrag prompt-tune` loads your inputs, chunks them (with the indexing chunk size, 1,200 tokens, by default in the current CLI; the auto-tuning page still says 200), samples text units (`--selection-method random`, `--limit 15` by default), and uses LLM calls to infer a domain, a persona and entity types (`--discover-entity-types` is on by default) and to write few-shot examples from your own data. It writes new extraction, description-summary and community-report prompts that you point `settings.yaml` at.

**Two more operations worth knowing.** `graphrag update` indexes new documents incrementally and writes the result to a separate `update_output` folder, so the original index is preserved. To **bring your own graph**, put `entities.parquet` and `relationships.parquet` (with weights, which Leiden needs) in the output folder and run only the `create_communities` and `create_community_reports` workflows; that is enough for global search, and adding text units and `generate_text_embeddings` enables the other modes ([docs](https://microsoft.github.io/graphrag/index/byog/)).

**Querying the index.** Five questions with hand-written gold facts (11 in all): main risks (Q1, global), the recall (Q2, local), the motor supplier (Q3, single fact), Ben Ortiz to the Rover X2 (Q4, multi-hop) and the Northgate conflict (Q5). Four methods, all answered by the same local model with the repo's prompts: **BM25** top 2 chunks (plain Python, k1 = 1.2, b = 0.75, no stemming) and **vector** top 2 chunks (bge-m3) with the basic-search prompt, **local search** (top 4 entities, the context builder from lesson 5) and **global search** (one map call per report, then reduce). Each answer was labelled by hand against the gold facts.

**Animation: Gold coverage per question (hand-labelled)**
1. Retrieval: gold chunks that reached the context. For Q1 both baselines fetch c6 and c1 (they name the company) and no risk chunk. Global search reads reports, not chunks, so it has no count here.
2. Answers: gold facts stated correctly. Totals out of 11: BM25 5, vector 5, local 9, global 9. Global wins Q1 and Q2; local wins the multi-hop Q4 and Q5.
3. Calls per query: 1 for BM25, vector and local; 4 for global (3 maps, 1 reduce). Global also made the worst errors, below.

**What the answers got wrong.** On Q1 both baselines answered that the data held no information about risks, the failure lesson 1 predicted. Global search got all three risks but cited report ids 3 to 6 and 8, which do not exist (there are 3 reports, ids 0 to 2). On Q3 it added a false caveat that Quillfern Labs "may also be involved in supplying the motors". Local and global answers repeated a distortion from the community report, that the Pune plant was "the source" of the recall. On Q4 global search missed the Rover X2 link because the QUILLFERN duplicate cut the bridge between the funding report and the product reports: two of its map calls scored 0.

> **warn:** Five questions, one 8-chunk corpus, one 8B model and one labeller: this is a worked example, not a benchmark. Its value is in the failure modes it makes visible (duplicates, lost weights, inherited summary errors, invented citations), which you should look for when you index your own data; lesson 11 summarizes what controlled comparisons found.

**Quiz:** Your entity table has both QUILLFERN and QUILLFERN LABS, as in this run. Which two levers from this lesson and lesson 2 address it?
A. Prompt tuning on your own data (domain-specific few-shot examples that name entities consistently), and an entity-resolution pass that normalizes names before merging
B. Raise max_gleanings and lower max_cluster_size
C. Switch from Leiden to Louvain and add the product entity type
D. Increase community_prop so both nodes' reports reach the context

*Answer:* A. Prompt tuning on your own data (domain-specific few-shot examples that name entities consistently), and an entity-resolution pass that normalizes names before merging. The duplicate is created at extraction and fixed at merge time: tuned prompts and examples make the model name entities consistently, and normalization (stripping suffixes such as Labs) plus confirmed merges collapses the variants. More gleaning tends to add records, and clustering settings only decide which community each duplicate lands in.

**Quiz:** In run 2, 16 of 30 relationship records ended in ">" instead of ")". What happened to their strength scores, and why does it matter later?
A. They were dropped, so those edges vanished from the graph
B. They were retried with a gleaning call
C. The parser's float() failed and each fell back to weight 1, so edge weights, and therefore Leiden or Louvain and local search ranking, no longer reflect the model's strengths
D. They were kept as text, so the weight became a string

*Answer:* C. The parser's float() failed and each fell back to weight 1, so edge weights, and therefore Leiden or Louvain and local search ranking, no longer reflect the model's strengths. GraphRAG's parser wraps float(record_attributes[-1]) in a try and uses 1.0 on failure, and our copy does the same. Weights feed community detection, and combined degree and weight order local search's relationship table, so silent format slips change downstream results.

## Lesson 8: Cutting the cost: dynamic community selection and LazyGraphRAG

Lesson 6 left GraphRAG with two bills: a large one at indexing (27 calls for 8 tiny chunks) and a recurring one per global query (one map call per report batch). In November 2024 Microsoft Research published a fix for each. **Dynamic community selection** makes global search skip reports that cannot help. **LazyGraphRAG** removes the LLM from indexing altogether and spends a tunable budget at query time instead.

**Dynamic community selection** (blog post and the repo's `DynamicCommunitySelection`): start at the root level of the community tree and ask an LLM to rate each report's relevance to the question on a 0 to 5 scale. A report rated at or above `dynamic_search_threshold` (default 1) is kept and its children are queued for rating; a report rated below it is dropped *with its whole subtree*, which is never rated. With `dynamic_search_keep_parent` off (the default), a parent is removed once one of its children is kept, so only the most specific relevant reports survive. `dynamic_search_num_repeats` (default 1) rates each report several times and takes the majority. If nothing at one level is relevant, the next level is rated in full, down to `dynamic_search_max_level` (default 2). The survivors go to the usual map-reduce.

**Animation: Dynamic selection over a 13-report tree (ratings given)**
1. A 3-level tree of 13 reports for the question "main risks for Quillfern?". Static search at the leaf level would map all 8 leaves: R5, R7, R8 to R13.
2. Level 0: 3 rating calls. R1 = 4 and R2 = 3 pass the threshold of 1; R3 = 0 is pruned, so R8 and R9 are never rated.
3. Level 1: 4 calls. R4 = 5, R5 = 1 and R6 = 3 pass, so their parents R1 and R2 are dropped from the selection (keep_parent off). R7 = 0 is pruned.
4. Level 2: 4 calls. R10 = 4 and R12 = 2 pass and replace R4 and R6; R11 and R13 score 0. Selected: R5, R10, R12. Total: 11 rating calls, then 3 map calls.

**Counting the toy** (by script, one report per map batch): dynamic search makes 11 rating calls, 3 map calls and 1 reduce call, 15 in all. Static search over the 8 leaves makes 8 map calls and 1 reduce, 9 in all. So on this tiny tree dynamic selection makes *more* calls. It wins on cost only when a rating call is much cheaper than a map call (the blog rates with the small GPT-4o-mini model, which it found rated about as well as GPT-4o) and when whole irrelevant subtrees are pruned.

The blog's numbers, on an AP News dataset with 50 global questions: static search at level 1 maps about 1,500 reports; dynamic search selects 470 on average and costs 77% less, with no statistically significant quality difference. Dynamic search at level 3 cost 34% more on average than static level 1, and won 58% (comprehensiveness) and 60% (empowerment) of comparisons against it, on the 29 questions where it used more reports than the static baseline.

**Predict:** Raise dynamic_search_threshold from 1 to 3 on the same tree and ratings. Which reports are selected, and how many rating calls are made?

*Answer:* Still **11 rating calls**: R1 (4) and R2 (3) pass at level 0, so all 4 of their children are rated, and R4 and R6 pass, so all 4 grandchildren are rated too.

The selection changes to **R6 and R10**. R5 (rated 1) no longer passes. R12 (rated 2) fails, so R6 is never replaced by a child and stays. A higher threshold trims the map step here, not the rating step.

**LazyGraphRAG** (blog post, Nov 2024) defers all LLM use to query time. Indexing uses NLP noun-phrase extraction for concepts and their co-occurrences (the same idea as FastGraphRAG, a graphrag indexing method that builds its graph from noun phrases instead of LLM extraction; lesson 9 covers it), then graph statistics to build a hierarchical community structure over that concept graph. No descriptions, no summaries, no reports. The blog reports indexing costs identical to vector RAG and **0.1% of full GraphRAG**.

At query time:

1. an LLM identifies subqueries and recombines them into one expanded query;
2. text chunks are ranked by embedding similarity, using chunk-to-community links to group them;
3. an LLM **relevance test** rates the top untested chunks of communities in rank order; after z communities in a row yield no relevant chunk it recurses into relevant sub-communities, and it stops when no relevant communities remain or the budget is spent;
4. an LLM extracts subquery-relevant claims from the relevant chunks, and the answer is written from those claims.

> **key:** LazyGraphRAG has one main dial, the **relevance test budget**: the number of chunk relevance tests a query may spend. It sets the cost and quality of every query, which makes the graph a cheap index that you pay for only when someone asks.

The blog evaluated on 5,590 AP news articles with 100 synthetic queries (50 local, 50 global), judged head to head by an LLM on comprehensiveness, diversity and empowerment, against eight conditions including GraphRAG global, local and DRIFT search, vector RAG with 8k and 64k token contexts, and RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval, which clusters and summarizes chunks into a tree). With a 100-test budget and a low-cost model, LazyGraphRAG significantly beat every condition on both query types except GraphRAG global search on global queries, where it was comparable at more than 700 times lower query cost. With 500 tests and a more advanced model it beat all of them on both types at 4% of the query cost of GraphRAG global search at level C2.

**Animation: Index plus query LLM cost vs number of queries (illustrative)**
1. Illustrative model: indexing costs r static queries (slider). The ratios from the two blog posts are applied as if to one baseline: dynamic queries 77% cheaper, Lazy index 0.1% of full, Lazy query 4% of a C2 query.
2. For a handful of queries the index dominates: full GraphRAG pays r before the first answer, LazyGraphRAG almost nothing.
3. With many queries the per-query slope dominates and dynamic selection pulls the full pipeline down. A more expensive index (r = 1000) shifts the break-even points right.

> **warn:** These are the authors' own results, on one licensed news dataset, judged by an LLM, and the plot's ratios mix different community levels. Treat them as reasons to run your own comparison, not as a cost model; lesson 11 shows what independent evaluations found.

**Quiz:** A corpus of internal reports changes every day, and the team asks about 20 global questions a week. Which design fits best?
A. Full GraphRAG with static global search at C3
B. Full GraphRAG with dynamic community selection
C. TS map-reduce over all raw text for every question
D. LazyGraphRAG, because indexing is as cheap as vector RAG and the spend happens only for the few queries actually asked

*Answer:* D. LazyGraphRAG, because indexing is as cheap as vector RAG and the spend happens only for the few queries actually asked. Daily changes mean frequent re-indexing; with full GraphRAG every update re-runs LLM extraction and reports, which the few weekly queries cannot amortize. LazyGraphRAG pays almost nothing per index and a tunable budget per query. Dynamic selection cuts only the query side.

**Quiz:** Why can dynamic community selection cost more than static global search, as it did on the toy tree and at level 3 in the blog?
A. Because every relevant report at each level costs a rating call before its children can be rated, and many reports may survive to the map step
B. Because it rates every report in the tree
C. Because rating calls must use the same large model as map calls
D. Because it always maps the root reports too

*Answer:* A. Because every relevant report at each level costs a rating call before its children can be rated, and many reports may survive to the map step. Rating walks down every relevant branch, one call per child, and pruned subtrees are the only savings. If most branches are relevant, the extra rating calls outweigh the skipped map calls. The default keep_parent off also means the root reports are not mapped once a child survives.

## Lesson 9: Lighter graph RAG: FastGraphRAG and LightRAG

Full GraphRAG indexing is expensive, so several lighter designs keep the graph but drop parts of the LLM work.

**FastGraphRAG** (an indexing method in the microsoft/graphrag repo) replaces LLM extraction with classic natural language processing (NLP): entities are noun phrases (a noun with its modifiers, such as "faulty Kite Motors batch") found by the Python libraries NLTK or spaCy, relationships are co-occurrence (an edge joins two noun phrases that appear in the same text unit), and there are no descriptions to summarize. The LLM is used only for community reports, written from the raw text units. The docs say it is much cheaper but noisier, and recommend it mainly when global summary questions are the goal, with smaller chunks (50 to 100 tokens) for a better co-occurrence graph.

**LightRAG** (Guo et al., arXiv 2410.05779) also extracts entities and relations with an LLM, but drops communities. At query time an LLM call extracts two kinds of keywords: **low-level** keys (specific entities) matched against entity vectors, and **high-level** keys (themes) matched against relation vectors; one-hop neighbours are then added. The authors report under 100 tokens and one API call for retrieval, versus GraphRAG reading 610 level-2 reports of about 1,000 tokens each in their legal dataset.

LightRAG also updates incrementally by taking the union of new nodes and edges. Its paper argues GraphRAG must regenerate community reports when data changes; the GraphRAG docs now also describe an incremental update mode, so check the current behaviour before relying on either claim.

**Animation: LightRAG dual-level retrieval on the toy**
1. Question: "What supply risks does the Rover X2 face?" One LLM call returns low-level keywords [Rover X2] and high-level keywords [supply risk, supplier dependency] (illustrative output).
2. Low level: entity keys are just names, so "Rover X2" matches ROVER X2 exactly (word-count cosine 1.0, standing in for the vector search).
3. High level: relation keys hold themes written at indexing. "supply risk, supplier dependency" best matches ROVER X2 to KITE MOTORS (0.612), then KITE MOTORS to RECALL (0.408).
4. One-hop expansion adds the neighbours of the retrieved nodes and edges: ADA MOSS, PUNE PLANT and QUILLFERN LABS. The funding side never enters the context.

**What the toy shows.** The relation keys used above are hand-written stand-ins for what LightRAG's extraction prompt produces: it summarizes each relationship with high-level keywords, so a theme such as "supply risk" can be found even though no entity is called that. The context sent to the answer call is the values (descriptions) of the 6 entities and their edges plus their source chunks.

**Calls.** At query time LightRAG makes 2 LLM calls (keywords, then the answer), against 3 for the toy's global search and up to 67 for DRIFT. At indexing, in a simplified model with lesson 6's extraction and description-summary counts, it skips the 2 community reports: 25 calls instead of 27. Its saving is on the query side and on updates, not on extraction.

**Animation: Choosing a design by question type**
1. Start from the question mix your users actually ask, not from the architecture.
2. Local facts: vector RAG is cheapest and most direct. No graph needed.
3. Multi-hop entity questions: graph traversal from query entities (GraphRAG local search, LightRAG's keyword matching, or the PPR of the next lesson) links passages that share no words.
4. Global sensemaking: pre-summarized communities and map-reduce. FastGraphRAG trades graph quality for much lower indexing cost here.

> **warn:** Failure modes to watch in any LLM-built graph: missed entities in large chunks, duplicate nodes from name variants, hallucinated relationships stated with confidence, summaries that drop the specific quotes users need, and prompt injection: an instruction planted in one source document can be copied into descriptions and community reports that later prompts read. Every later stage inherits these errors, and global answers rarely show the raw evidence.

> **key:** Graph RAG variants differ in where they spend LLM calls: GraphRAG spends heavily at indexing (extraction, summaries, reports) and on map calls per global query; FastGraphRAG cuts extraction; LightRAG drops communities; HippoRAG (next lesson) drops summaries and lets PageRank do the multi-hop work.

**Quiz:** Your corpus changes every hour and users mostly ask multi-hop entity questions. Which design fits best?
A. Full GraphRAG with global search at C3
B. TS map-reduce over all source text
C. A graph with incremental node and edge updates and entity-seeded retrieval, such as LightRAG
D. Re-run Leiden every query

*Answer:* C. A graph with incremental node and edge updates and entity-seeded retrieval, such as LightRAG. Frequent updates favour designs without expensive community reports to rebuild, and multi-hop entity questions are what entity-seeded graph retrieval targets. Global search over communities is aimed at whole-corpus themes.

**Quiz:** FastGraphRAG builds relationships from co-occurrence instead of LLM extraction. What do you lose?
A. Community detection, which then cannot run
B. Relationship and entity descriptions; edges only say that two noun phrases appeared in the same text unit, so the graph is noisier
C. The ability to answer global questions at all
D. All embeddings

*Answer:* B. Relationship and entity descriptions; edges only say that two noun phrases appeared in the same text unit, so the graph is noisier. The docs say FastGraphRAG has no entity or relationship descriptions and a noisier graph. Leiden and community reports still run, which is why it remains useful for global summary questions.

## Lesson 10: HippoRAG: Personalized PageRank for multi-hop retrieval

Ask the toy corpus: **"What connects Ben Ortiz to the Rover X2?"** No chunk names both. c7 says Ben Ortiz is the Quillfern CFO; c1 says Quillfern builds the Rover X2. A retriever has to find both passages, and the link between them (Quillfern) is in neither the question nor the answer.

This is a **multi-hop** question. GraphRAG's local search and LightRAG reach the bridge by following edges from the entities they matched. HippoRAG does it with one classic graph algorithm, Personalized PageRank, which this lesson computes by hand.

**HippoRAG** (Gutiérrez et al., arXiv 2405.14831) targets multi-hop *retrieval*, not global summaries: finding passages for questions whose answer needs facts chained across two or more passages. It builds its knowledge graph with LLM **open information extraction** (OpenIE), which pulls (subject, relation, object) triples out of each passage with no fixed list of entity or relation types; that is why the graph is called schemaless. It adds synonym edges between phrases whose embeddings are close, and at query time:

1. extracts named entities from the question and maps each to its closest graph node;
2. runs **Personalized PageRank (PPR)**, explained just below, with those nodes as the restart set, so probability spreads mostly through their joint neighbourhood;
3. scores each passage by summing the PPR mass of the nodes extracted from it.

The paper uses a damping setting of 0.5, which it describes as the probability of restarting the walk from the query nodes.

**How Personalized PageRank works.** PageRank, the link-analysis score behind early Google search, imagines a random walker on the graph. At each step the walker follows an edge to a neighbour (chosen in proportion to edge weight), and now and then it jumps to a random node anywhere. A node's PageRank is the long-run fraction of time the walker spends on it, so nodes many paths lead to score high.

*Personalized* PageRank changes one thing: every jump goes back to the restart set, here the query nodes. With HippoRAG's 0.5, the walker restarts at a query node half the time and steps to a neighbour the other half, so it rarely gets more than a few hops away, and a node close to several seeds collects the most time. In the formula below, $G$ is the graph, $\vec{n}$ holds the restart probabilities, $n'_i$ is node $i$'s PPR score, and a passage $p$ scores the sum of $n'_i$ over the nodes extracted from it.

$$
\vec{n}' = \text{PPR}(G, \vec{n}), \qquad \text{score}(p) = \sum_{i \in \text{nodes}(p)} n'_i
$$
*The personalization vector puts equal probability on each query node and zero elsewhere. Passage scores aggregate node probabilities (simplified: HippoRAG also weights query nodes by node specificity, 1 over the number of passages containing them).*

**The update rule.** Let $W$ be the graph's column-normalized weight matrix: $W_{ij}$ is the weight of the edge between $i$ and $j$ divided by $j$'s weighted degree, so column $j$ is where a walker standing on $j$ goes next. Let $\vec{e}$ be the restart vector (equal mass on the seeds) and $d$ the probability of following an edge rather than restarting. Start from $\vec{n}_0 = \vec{e}$ and repeat the update below until the vector stops changing; the fixed point is the PPR vector. networkx calls $d$ `alpha`. HippoRAG states its 0.5 as the restart probability, which at 0.5 is the same number.

$$
\vec{n}_{t+1} = (1-d)\,\vec{e} + d\,W\vec{n}_t
$$
*Each step: with probability 1 - d jump back to a seed, with probability d move one edge. Mass that keeps flowing between the seeds piles up on the nodes that join them.*

**Three iterations by hand** on a 4-node piece of the toy: Ben Ortiz, Quillfern Labs, Series B, Rover X2, with edges Ben to Quillfern, Ben to Series B, Quillfern to Series B and Quillfern to Rover X2 (weights 1). Seeds Ben and Rover, so $\vec{e} = (0.5, 0, 0, 0.5)$, and $d = 0.5$.

Iteration 1: Ben sends 0.5 split over 2 edges, so 0.25 to Quillfern and 0.25 to Series B; Rover has one edge and sends all 0.5 to Quillfern. That gives $W\vec{n}_0 = (0, 0.75, 0.25, 0)$ and $\vec{n}_1 = 0.5\,\vec{e} + 0.5\,W\vec{n}_0 = (0.25, 0.375, 0.125, 0.25)$. Quillfern, which no one asked about, already holds the most mass.

**Animation: Power iteration on the 4-node subgraph (d = 0.5)**
1. Start: all mass on the two seeds, 0.5 each.
2. Iteration 1: half the mass restarts at the seeds, half moves one edge. Quillfern gets 0.375 because both seeds feed it.
3. Iteration 2: Quillfern passes mass back to both seeds, so the seeds rise again (0.344, 0.313) and Quillfern dips to 0.219.
4. Iteration 3: the swings shrink (0.318, 0.273, 0.122, 0.286). Each step halves the influence of the previous one.
5. Converged (networkx): 0.324, 0.259, 0.124, 0.293. The bridge Quillfern ends far above Series B, which hangs off only one seed.

On the full 10-node toy graph the same rule, run by networkx with edge weights, gives the values below; the passage scores that follow are sums of these.

**Animation: Personalized PageRank on the toy graph**
1. Question: "What connects Ben Ortiz to the Rover X2?" Seeds are BEN ORTIZ and ROVER X2 with equal restart probability; walks continue with probability 0.5 (networkx, weighted).
2. The top non-seed node is Quillfern Labs (0.091): it sits between the two seeds. Series B and Northgate follow (0.069, 0.064). The bridge emerges without any LLM reasoning.

Summing node scores per passage ranks **c7** first (0.508: Ben Ortiz, Series B, Northgate, Quillfern) and **c1** second (0.435: Ada Moss, Quillfern, Rover X2). Together they answer the question: Ben Ortiz is CFO of Quillfern Labs, which builds the Rover X2. One PPR pass found both hops. Iterative retrieval methods such as IRCoT (Interleaving Retrieval with Chain-of-Thought) need several rounds instead: the model writes one reasoning step, retrieves again with it, and repeats until it reaches an answer. HippoRAG reports single-step retrieval comparable to or better than IRCoT and 6 to 13 times faster. The cost figure depends on where you read it: the abstract on the arXiv listing page and the paper's introduction and results say 10 to 30 times cheaper, while the abstract printed in the PDF says 10 to 20 times. Iterative retrieval and question decomposition are taught in the Query rewriting course.

**Node specificity.** HippoRAG weights each seed by $s_i = 1/|P_i|$, where $P_i$ is the set of passages node $i$ was extracted from, a local stand-in for IDF. Ben Ortiz appears in 1 passage ($s = 1$) and Rover X2 in 4 ($s = 0.25$), so the restart mass becomes 0.8 on Ben and 0.2 on Rover.

Recomputed with networkx: c7 rises to 0.761, but c6 (0.313, the Series B) now overtakes c1 (0.268), so the Rover X2 half of the answer drops to third. Specificity rewards the rarer seed, which usually helps, and here it pulls the walk toward Ben's side. The paper's ablation found considerable gains from it on MuSiQue and HotpotQA and almost no change on 2WikiMultiHopQA.

**Animation: Passage scores with and without node specificity**
1. Equal seed weights: c7 (0.508) and c1 (0.435) lead, the two passages that answer the question.
2. Seeds weighted by specificity (Ben 0.8, Rover 0.2): c7 jumps to 0.761 and c6 (0.313) passes c1 (0.268).

**Synonym edges.** HippoRAG also links two phrase nodes when their embeddings have cosine similarity above a threshold, tuned to 0.8 on 100 MuSiQue training questions. Return to lesson 2's duplicate: if c7 had produced QUILLFERN while c1 and c6 produced QUILLFERN LABS, the bridge is cut in two. Recomputed: c7 0.480, c3 (the recall) 0.398, c1 0.375, so c1 falls to third. Adding a synonym edge between the two Quillfern nodes lifts c1 only to 0.388, still behind c3. Merging the nodes restores c1 to 0.435 and second place. Synonym edges are a partial repair; the paper found they matter most on 2WikiMultiHopQA.

**HippoRAG 2** (Gutiérrez et al., 2025) starts from a finding: graph-augmented RAG methods gain on multi-hop and sense-making questions but drop below standard RAG on simple factual ones. It changes three things:

- **Passage nodes**: every passage becomes a node, joined by "contains" edges to its phrases, so passages take part in the walk instead of being scored afterwards.
- **Query to triple**: the whole query is matched to (subject, relation, object) triples by embedding, rather than extracted entities to nodes; this raised Recall@5 by 12.5 percentage points on average over entity-to-node linking in their ablation.
- **Recognition memory**: an LLM filters the top 5 retrieved triples, and the surviving triples' phrases seed PPR, together with all passage nodes weighted by embedding similarity. If no triple survives, it falls back to dense retrieval.

The abstract reports a 7% gain on associative (multi-hop) memory tasks over a state-of-the-art embedding model without losing factual or sense-making ability.

> **key:** PPR does multi-hop retrieval in one pass: mass restarts at the question's entities and accumulates on nodes reachable from several of them, so bridge passages surface without an extra LLM round. Its weak spots are the graph itself: split entities, missing edges and seed weights all move the ranking.

**Quiz:** In HippoRAG's PPR step, why does Quillfern Labs score high for the question about Ben Ortiz and Rover X2, even though the question never mentions it?
A. Because random walks restarting at both seeds pass through it, so it collects probability from both sides
B. Because it has the longest description
C. Because the LLM ranked it first
D. Because it is in the largest community

*Answer:* A. Because random walks restarting at both seeds pass through it, so it collects probability from both sides. PPR mass flows outward from the seed nodes. A node adjacent to both seeds receives probability from each, which is how the bridge in a multi-hop chain surfaces without an extra retrieval round.

**Quiz:** Rerun the full-graph PPR with seeds ROVER X2 and KITE MOTORS only (equal weights, d = 0.5). Which passage scores highest, and why?
A. c2, because it is the only chunk that says Kite Motors supplies the Rover X2
B. c1, because Rover X2 has the highest degree
C. c7, because Quillfern Labs is the bridge
D. c3, because it holds both seeds plus RECALL, a node adjacent to both seeds that collects mass from each

*Answer:* D. c3, because it holds both seeds plus RECALL, a node adjacent to both seeds that collects mass from each. By script: c3 scores 0.839 (Kite Motors 0.330 + Rover X2 0.400 + Recall 0.109) and c2 0.730 (the two seeds only). RECALL neighbours both seeds, so it gathers mass from both, and c3 is the passage that contains it. The question never mentions a recall.

## Lesson 11: When does a graph help? Independent evaluations and existing KGs

So far the evidence for GraphRAG has mostly come from its authors: Edge et al.'s LLM-judged win rates and Microsoft's blog posts. Two later studies compared graph and plain RAG under one protocol, and they answer the practical question: for *your* questions, is the graph worth building?

**RAG vs. GraphRAG** (Han et al., 2025) runs RAG and several graph methods with standardized preprocessing, retrieval and generation, on single-hop QA (Natural Questions), multi-hop QA (HotPotQA, MultiHop-RAG) and query-based summarization. Findings: RAG does better on single-hop and detail-oriented questions; GraphRAG methods such as HippoRAG 2 and GraphRAG local search do best on multi-hop ones. KG-based variants that answer only from extracted triples underperform, because only about 65.8% (HotPotQA) and 65.5% (NQ) of answer entities appear in the extracted graph.

Combining helps: routing each query to RAG or GraphRAG by type (**Selection**) and feeding both contexts to the generator (**Integration**) improved the best baseline on MultiHop-RAG with Llama 3.1-70B by 1.1% and 6.4%; Integration costs both pipelines on every query.

**GraphRAG-Bench** (Xiang et al., "When to use Graphs in RAG", 2025) builds tasks of increasing difficulty: fact retrieval, complex reasoning, contextual summarization and creative generation. Basic RAG is comparable to or better than graph methods on simple fact retrieval, and graph methods show a clear advantage on the three harder tasks. On retrieval, RAG with reranking reaches 83.2% evidence recall on level-1 questions of its novel dataset (61.4% without reranking), while HippoRAG reaches 87.9 to 90.9% on levels 2 and 3.

The graph also costs prompt tokens. The paper's Obs. 8 and 9 say Microsoft GraphRAG's global search reaches about 40,000 prompt tokens, growing from 7,800 to 40,000 as tasks get harder; LightRAG prompts are around 10,000 tokens and HippoRAG 2 around 1,000.

**Animation: Prompt tokens per query in GraphRAG-Bench (Obs. 8 and 9)**
1. Global search on the easiest task type already sends about 7,800 prompt tokens per query.
2. On the hardest tasks it sends about 40,000, five times more, because more community content is relevant and packed.
3. LightRAG around 10,000 and HippoRAG 2 around 1,000, as the text of Obs. 8 says. The paper's own token tables report far larger averages (global 331,375, LightRAG 100,832), so treat these as rough.

**The judge caveat.** Edge et al. judged pairs of answers with an LLM. Han et al. repeated pairwise judging of summaries with the presentation order swapped and found strong **position bias**: reversing which summary came first changed the verdicts substantially, in some cases to the opposite. Across both orders, RAG was preferred over GraphRAG global search on comprehensiveness while GraphRAG global was favored for diversity, which differs from the original paper's comprehensiveness result. The MT-Bench paper (Zheng et al., 2023) gives the conservative fix: judge each pair twice in both orders and count a win only when both agree, otherwise a tie; Microsoft's BenchmarkQED toolkit automates pairwise judging with counterbalanced order and repeated trials. Judge biases in general are taught in the LLM-as-judge course.

**Predict:** A pairwise LLM judge always sees the GraphRAG answer first and reports a 70% GraphRAG win rate. Before trusting it, what single change to the protocol would you make, and what result would make you doubt the 70%?

*Answer:* Run every comparison twice with the order swapped, and count a win only if the same answer wins in both orders (MT-Bench's conservative rule), calling it a tie otherwise.

If many verdicts flip when the order flips, the 70% was partly measuring position, not quality. Han et al. saw exactly this on summarization, where some RAG vs GraphRAG verdicts reversed under swapping.

**The other branch: querying an existing knowledge graph.** Everything so far *built* a graph from text. Often a curated one already exists: a product catalog, an org chart, Wikidata. The survey by Peng et al. (2024) maps graph RAG as three stages: **graph-based indexing** (find or build the graph and index it), **graph-guided retrieval** (pull nodes, triples, paths or subgraphs for the query) and **graph-enhanced generation** (turn them into an answer). Its retrieval sources include open knowledge graphs as well as graphs built from your corpus, which libraries such as neo4j-graphrag, LlamaIndex's PropertyGraphIndex and LangChain's LLMGraphTransformer extract from text.

The direct route is **text-to-query**: an LLM writes a graph query, such as Cypher for a property graph or SPARQL for an RDF store like Wikidata, and the database runs it. Systems in the survey do both (UniOQA generates Cypher; others use SPARQL to fetch entity aliases from Wikidata). Treat a generated query like untrusted code: parse it, check it against the schema and run it read-only with limits.

**Think-on-Graph** (Sun et al., 2023) lets the LLM explore instead. It finds the question's topic entities, then iterates: **relation exploration** lists the relations of the current frontier entities and the LLM prunes them to the top N; **entity exploration** follows those relations and the LLM prunes the reached entities to the top N; then the LLM judges whether the paths found so far answer the question, and stops or goes one level deeper. This is a beam search of width N; the paper defaults to depth 3 and width 3, notes that each pruning step needs at most N LLM calls, and that cost grows linearly with depth.

**Animation: Think-on-Graph on the toy as a curated KG (beam width 1)**
1. Question: "Which rival startup does Quillfern's lead investor also back?" Topic entity: QUILLFERN LABS. Simplified to beam width N = 1; relation names are illustrative.
2. Depth 1: candidate relations of Quillfern are founded by, builds, has CFO, closed. The LLM keeps "closed", reaching SERIES B. The answer check says not yet.
3. Depth 2: from SERIES B the relations are led by and negotiated by. The LLM keeps "led by" and reaches NORTHGATE CAPITAL.
4. Depth 3: from Northgate, "backs" reaches CORVID DRONES and the check says the path answers it. About 3 calls per depth with N = 1 (two prunes, one check), plus the answer.

**Animation: Choosing a graph RAG design**
1. Start from the questions users actually ask, and from what data already exists. This extends the figure in lesson 9.
2. A curated graph already exists: query it directly (text-to-Cypher or SPARQL, or Think-on-Graph exploration) instead of extracting a new one from text.
3. Mostly single facts: both independent studies find plain RAG as good or better. Improve it with hybrid search and reranking (mapped in the RAG course) before adding a graph.
4. Multi-hop chains across passages: this is where graph retrieval wins in both studies. PPR-based HippoRAG 2 keeps prompts small.
5. Corpus-wide themes: a frequently changing corpus or few queries favors LazyGraphRAG; a stable corpus with many global queries can amortize full GraphRAG, with dynamic selection.

Two decisions this course leaves to its prerequisite: whether you need retrieval at all versus a long-context model, and the standard retrieval upgrades (hybrid search, rerankers, query rewriting). The RAG course covers the first and maps each upgrade to the course that owns it. A mixed workload can also route per query, as Han et al.'s Selection strategy does.

> **key:** A graph helps when questions need connections across passages or a view of the whole corpus, and it costs indexing calls and longer prompts. Measure on your own question mix, with judge order swapped, before committing; route single-fact questions to plain RAG.

**Quiz:** A team's questions are 90% single-fact lookups ("Who supplies part X?") and 10% multi-hop. What do the independent evaluations predict if they switch everything to full GraphRAG?
A. A large accuracy gain on all questions, because the graph has more structure
B. Little or no gain, or a loss, on the 90% single-fact questions, a gain on the multi-hop 10%, and higher indexing cost and longer prompts throughout; routing by question type is the better design
C. No change, because both methods read the same chunks
D. A gain only if they use global search at C0

*Answer:* B. Little or no gain, or a loss, on the 90% single-fact questions, a gain on the multi-hop 10%, and higher indexing cost and longer prompts throughout; routing by question type is the better design. Han et al. and GraphRAG-Bench both find plain RAG as good or better on simple fact retrieval and graph methods better on multi-hop. Selection (routing by query type) keeps RAG's cost for the majority and uses the graph where it helps.

**Quiz:** Why did KG-based GraphRAG, which answers only from extracted triples, underperform in Han et al.'s QA experiments?
A. Because Leiden split the graph badly
B. Because the LLM judge was biased
C. Because extraction is incomplete: about a third of answer entities never made it into the graph, so retrieval over the graph cannot find them
D. Because triples are too long for the context window

*Answer:* C. Because extraction is incomplete: about a third of answer entities never made it into the graph, so retrieval over the graph cannot find them. They report that only about 65.8% (HotPotQA) and 65.5% (NQ) of answer entities appear in the constructed KG. Methods that keep the source text alongside the graph, such as local search and HippoRAG 2, do not have this ceiling.

## Sources

- [Edge et al., From Local to Global: A GraphRAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)
- [microsoft/graphrag repository](https://github.com/microsoft/graphrag)
- [GraphRAG docs: indexing dataflow](https://microsoft.github.io/graphrag/index/default_dataflow/)
- [GraphRAG docs: indexing methods (Standard vs FastGraphRAG)](https://microsoft.github.io/graphrag/index/methods/)
- [GraphRAG docs: global search](https://microsoft.github.io/graphrag/query/global_search/)
- [GraphRAG docs: local search](https://microsoft.github.io/graphrag/query/local_search/)
- [GraphRAG docs: DRIFT search](https://microsoft.github.io/graphrag/query/drift_search/)
- [Traag, Waltman, van Eck, From Louvain to Leiden: guaranteeing well-connected communities](https://arxiv.org/abs/1810.08473)
- [NetworkX modularity documentation](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.community.quality.modularity.html)
- [Guo et al., LightRAG: Simple and Fast Retrieval-Augmented Generation](https://arxiv.org/abs/2410.05779)
- [Gutiérrez et al., HippoRAG: Neurobiologically Inspired Long-Term Memory for LLMs](https://arxiv.org/abs/2405.14831)
- [GraphRAG docs: getting started](https://microsoft.github.io/graphrag/get_started/)
- [GraphRAG docs: detailed configuration](https://microsoft.github.io/graphrag/config/yaml/)
- [GraphRAG docs: output tables](https://microsoft.github.io/graphrag/index/outputs/)
- [GraphRAG docs: auto prompt tuning](https://microsoft.github.io/graphrag/prompt_tuning/auto_prompt_tuning/)
- [Microsoft Research blog: GraphRAG, improving global search via dynamic community selection](https://www.microsoft.com/en-us/research/blog/graphrag-improving-global-search-via-dynamic-community-selection/)
- [Microsoft Research blog: LazyGraphRAG, setting a new standard for quality and cost](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)
- [NetworkX pagerank documentation](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html)
- [Gutiérrez et al., From RAG to Memory: Non-Parametric Continual Learning for Large Language Models (HippoRAG 2)](https://arxiv.org/abs/2502.14802)
- [Han et al., RAG vs. GraphRAG: A Systematic Evaluation and Key Insights](https://arxiv.org/abs/2502.11371)
- [Xiang et al., When to use Graphs in RAG: A Comprehensive Analysis for Graph Retrieval-Augmented Generation (GraphRAG-Bench)](https://arxiv.org/abs/2506.05690)
- [Peng et al., Graph Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2408.08921)
- [Sun et al., Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph](https://arxiv.org/abs/2307.07697)
- [Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
