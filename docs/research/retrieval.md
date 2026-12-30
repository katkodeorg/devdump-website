# Retrieval: dense, late interaction, learned sparse and fast vector search

How search went from counting words to comparing learned vectors, why one vector per document is not enough, and how graphs and bit tricks made billion-vector search cheap enough to sit under RAG and agent memory.

## Finding the right passage among a billion

Every retrieval system answers the same question: given a query, which few items out of a huge collection are relevant? For decades the default answer was **BM25**, a scoring formula over word counts that rewards documents containing the query's rare words. It is fast because it runs on an *inverted index* (a map from each word to the documents containing it), but it only matches words, not meaning. A question about "heart attack" will miss a passage about "myocardial infarction".

The obvious fix is to let a neural network read both query and document and judge relevance. That works, but it is far too slow to run against millions of documents per query. So the field split the problem into a cheap first stage that narrows millions of candidates to a few hundred, and an expensive second stage that reranks them.

This thread is about that first stage, and it has three moving parts. What to store per document (one vector, many vectors, or a sparse bag of weighted words). How to find the nearest stored vectors fast (approximate nearest neighbor search, or **ANN**, which trades a little recall for orders of magnitude of speed). And how to shrink the vectors so billions fit in memory. Once retrieval worked, it also became the memory of LLM systems: RAG, GraphRAG and agent memory are all retrieval with a generator on top.

## From word counts to learned vectors, and why one vector is not enough

In 2020, Karpukhin and colleagues at Facebook AI showed with [DPR](https://arxiv.org/abs/2004.04906) that retrieval could run on dense vectors alone. Two BERT encoders, one for questions and one for passages, are trained so that relevant pairs have a high dot product. Passages are embedded offline and indexed with FAISS. The paper reports that DPR beats a strong Lucene BM25 system by 9 to 19 points of top-20 passage accuracy across open-domain QA datasets.

A single vector per passage is a bottleneck, though: everything the passage says must be squeezed into one point. In the same month Omar Khattab and Matei Zaharia proposed [ColBERT](https://arxiv.org/abs/2004.12832), which keeps one vector per token. A query is scored against a document with **late interaction**: for each query token, take its maximum similarity to any document token (*MaxSim*), then sum. Documents are still encoded offline, so this is far cheaper than a cross-encoder, but it stores roughly one vector per token. [ColBERTv2](https://arxiv.org/abs/2112.01488) (2021) attacked that cost with residual compression and better supervision, cutting the space footprint 6 to 10 times.

A third path kept the inverted index. [SPLADE](https://arxiv.org/abs/2107.05720) (Formal, Piwowarski and Clinchant, Naver Labs, 2021) uses a BERT model to predict a weight for every vocabulary word, including words that are not in the text (*expansion*), with a regularizer that forces most weights to zero. The output is a sparse vector that classic search engines can serve, but with learned term importance.

Late interaction then jumped to images. [ColPali](https://arxiv.org/abs/2407.01449) (2024) skips OCR and layout parsing entirely: a vision-language model embeds patches of the page image into many vectors and scores them with ColBERT-style MaxSim. Google's [MUVERA](https://arxiv.org/abs/2405.19504) (2024) went the other way and compressed a multi-vector set into one *fixed dimensional encoding* whose inner product approximates MaxSim, so ordinary single-vector indexes can serve multi-vector models.

## Graphs, disks, GPUs and bits: making nearest-neighbor search fast

Exact search compares the query to every stored vector: hopeless at a billion. Two ANN families dominate. *Partition and compress* methods cluster the vectors and store each one as a short code; product quantization (PQ, Jegou, Douze and Schmid, 2011) splits a vector into chunks and replaces each chunk by the id of its nearest centroid. FAISS ([Johnson, Douze and Jegou, 2017](https://arxiv.org/abs/1702.08734)) brought these methods to GPUs at billion scale.

*Graph* methods connect each vector to near neighbors and answer a query by greedy walking. [HNSW](https://arxiv.org/abs/1603.09320) (Malkov and Yashunin, 2016) stacks graphs in layers like a skip list: each element's top layer is drawn with exponentially decaying probability, so search makes long hops on a sparse top layer, then refines downward, scaling roughly logarithmically. HNSW became a vector-database default, but wants everything in RAM.

[DiskANN](https://papers.nips.cc/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html) (Microsoft Research and collaborators, 2019) moved the graph to SSD. Its Vamana graph keeps long-range edges so few disk reads are needed, and only PQ-compressed vectors are cached in memory. The paper reports a billion-point index on a workstation with 64GB RAM serving over 5,000 queries per second at under 3 ms mean latency and 95%+ 1-recall@1. NVIDIA's [CAGRA](https://arxiv.org/abs/2308.15136) (2023) built a GPU-native graph and reports 33 to 77 times the large-batch throughput of HNSW at 90 to 95% recall.

Compression got theory with [RaBitQ](https://arxiv.org/abs/2405.12497) (Gao and Long, NTU, 2024). It snaps each vector to a randomly rotated hypercube codebook, one bit per dimension, and estimates distances with bit operations. Unlike PQ it comes with a provable error bound, and the authors note PQ variants can fail badly on some real datasets. Real applications also add filters ("only 2024 documents"). [ACORN](https://arxiv.org/abs/2403.04871) (Stanford, 2024) extends HNSW with a denser graph and *predicate subgraph traversal*, searching only through nodes that pass the filter, and reports 2 to 1,000 times higher throughput than prior methods at fixed recall.

## Retrieval becomes memory: RAG, GraphRAG and agents

[RAG](https://arxiv.org/abs/2005.11401) (Lewis et al., Facebook AI, 2020) attached a DPR retriever over a dense Wikipedia index to a BART generator and trained them together, treating retrieved passages as latent variables. The model looks facts up instead of storing them all in weights. Today "RAG" mostly means the simpler pipeline: chunk documents, embed, retrieve top-k, paste into the prompt.

That pipeline fails on questions about a whole corpus, such as "what are the main themes?", because no single chunk holds the answer. Microsoft's [GraphRAG](https://arxiv.org/abs/2404.16130) (2024) has an LLM extract an entity graph, group related entities into communities, and pre-write a summary per community. A global question is answered map-reduce style over those summaries. The authors report better comprehensiveness and diversity than plain RAG on sensemaking questions over corpora around 1 million tokens.

Agents need memory that is also written to. [MemGPT](https://arxiv.org/abs/2310.08560) (UC Berkeley, 2023) borrowed the operating system's memory hierarchy: a small main context and larger external stores, with the model itself calling functions to page information in and out. Later systems such as [Mem0](https://arxiv.org/abs/2504.19413) (2025) extract, consolidate and update discrete facts from conversations, optionally as a graph; the authors report a 26% relative gain over OpenAI's memory on an LLM-as-judge metric on the LOCOMO benchmark.

## Where it is now: one-vector limits, cheaper multi-vector, memory as workload

Four trends dominate the last eighteen months.

**Single vectors have a ceiling.** Google DeepMind's [LIMIT paper](https://arxiv.org/abs/2508.21038) (2025) connects a learning-theory result to retrieval: the number of distinct top-k document sets an embedding can return is bounded by its dimension. Even embeddings optimized directly on the test set hit it, and strong models fail their simple LIMIT dataset. That strengthens the case for multi-vector and sparse models.

**Multi-vector is getting cheap.** A late-interaction page can carry around 1,000 vectors. [EigenLI](https://arxiv.org/abs/2609.07561) (2026) finds that a document's token vectors lie near a low-dimensional subspace and keeps only its main eigendirections. With 32 or fewer vectors it beats clustering-based pooling on two of the three text models tested, and its single-vector form beats MUVERA. [GLIE](https://arxiv.org/abs/2609.11808) (2026) observes that visual-document vectors sit on the unit sphere near a manifold of dimension five to six; it indexes 4 learned vectors per page and regenerates the full set only for top candidates; the authors report keeping nearly 80% of uncompressed nDCG@5 on ViDoRe v1.

**Indexes and engines.** [QuIVer](https://arxiv.org/abs/2605.02171) (2026) builds the graph itself in a 2-bit space and maps where that works: well on cosine contrastive embeddings, poorly on Euclidean-native data. On the multimodal side, Google's [Gemini Embedding 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2/) (preview, 2026) maps text, images, video, audio and PDFs into one single-vector space. A [filtered-search study](https://arxiv.org/abs/2602.11443) (2026) of FAISS, Milvus and pgvector finds engine behavior often outweighs the index, for example pgvector's planner choosing approximate scans when exact ones would give perfect recall at similar latency.

**Memory as a systems workload.** A [2026 characterization](https://arxiv.org/abs/2606.06448) of ten agent memory systems splits cost into construction, retrieval and generation and finds design choices shift cost between write and read paths.

## How it is used in production

A typical modern stack is hybrid. A sparse retriever (BM25 or SPLADE-style) and a dense one run in parallel, their candidate lists are merged, and a cross-encoder or LLM reranks the top few dozen. The dense side lives in an HNSW or DiskANN-style index, usually with compressed vectors (PQ or binary codes) for the first pass and full-precision vectors for a final rescoring.

For visually rich documents (slides, scanned reports, tables) ColPali-style models remove the brittle OCR pipeline, and the cost question becomes how many vectors per page to keep. For agents, retrieval is wrapped in write policies: what to extract, when to merge or forget, and when to rebuild summaries. Those choices, not the ANN index, now drive most of the latency and cost.
