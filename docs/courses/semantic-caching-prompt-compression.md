# Semantic caching and prompt compression

Cut LLM cost by reusing answers to similar prompts and shrinking long prompts: thresholds and false hits, replay on real traffic, scoping, prompt versus answer caching, LLMLingua and other compressors.

Inference and serving · Core · 9 lessons · about 130 minutes · https://devdump.katkode.com/courses/semantic-caching-prompt-compression

Why it matters: Cuts LLM cost by reusing answers to similar prompts and shrinking long prompts.

Prerequisites: [Calling LLM APIs at scale: concurrency, rate limits, retries, caching](https://devdump.katkode.com/courses/async-batching-caching.md), [Text embeddings and semantic search](https://devdump.katkode.com/courses/study-text-embeddings-and-semantic-search.md), [PagedAttention and prefix caching](https://devdump.katkode.com/courses/paged-attention-prefix-caching.md)

## What you will learn

- Explain how a semantic cache embeds a prompt, searches for a neighbor and applies a similarity threshold
- Compute hit rate, false-hit rate and expected cost at different thresholds, and pick one from labeled pairs
- Design cache scoping, context handling and invalidation so cached answers stay correct and private
- Contrast provider prompt caching (prefix KV reuse) with semantic caching (answer reuse) and estimate savings of each
- Replay logged prompts to measure hits and false hits, and add per-entry thresholds or a verifier before serving
- Explain how Selective Context, LLMLingua, LongLLMLingua and LLMLingua-2 decide which tokens to drop
- Run LLMLingua and LLMLingua-2 with the llmlingua library and measure the tokens saved
- Choose between token deletion, extractive or abstractive compressors and soft compression for an API-only model

## Lesson 1: Why exact-match caches miss, and how a semantic cache matches meaning

The prerequisite course built a **response cache**: hash a normalized request, and if the key exists, return the stored answer without calling the model. It only hits when two requests are identical after normalization.

Users rarely type the same thing twice. "what's github", "can you explain what GitHub is" and "what is the purpose of GitHub" (the example questions in the README of GPTCache, an open-source semantic cache library from Zilliz, the company behind the Milvus vector database) all want the same answer and all produce different keys. GPTCache's README puts it directly: exact matching is less effective for LLM caches because of the variability of queries, which gives a low hit rate.

A **semantic cache** keys on meaning instead of bytes:

1. Embed the incoming prompt with an embedding model (the prerequisite course on text embeddings covers why similar texts land near each other).
2. Search a vector index for the nearest cached prompt.
3. If its similarity clears a **threshold**, return the answer stored with it: a **hit**.
4. Otherwise call the LLM, return its answer, and store the new prompt's embedding with that answer: a **miss**.

GPTCache splits this into modules: an LLM adapter, an embedding generator (OpenAI embeddings, an ONNX paraphrase model, SentenceTransformers and others), cache storage for answers (SQLite and others), a vector store that holds the embeddings and finds nearest neighbors (Milvus, FAISS, or Zilliz Cloud, the hosted version of Milvus), a cache manager for eviction, and a similarity evaluator that makes the final hit or miss call. ONNX, short for Open Neural Network Exchange, is a portable file format for trained models.

**Animation: A semantic cache in front of an LLM**
1. Every request pays for one embedding and one nearest-neighbor search, hit or miss. Only misses pay for the LLM.
2. "can you explain what GitHub is" lands next to the cached "what's github" with similarity 0.93 (illustrative). Above the threshold: the stored answer comes back in milliseconds.
3. "what is GitLab" is nearest to the same entry but only at 0.78. Below the threshold: the LLM answers, and the new prompt and answer are stored so the next paraphrase can hit.

Libraries express the threshold in different units. Recall from the embeddings course that **cosine similarity** is the dot product of two vectors divided by the product of their lengths: the cosine of the angle between them. It is 1 when they point the same way, 0 when they are unrelated (at right angles) and -1 when they point in opposite directions; real embedding models rarely score unrelated text near 0.

RedisVL (Redis Vector Library, the Python library from Redis for vector search on a Redis server) has a `SemanticCache` that uses Redis cosine **distance** instead, and defaults `distance_threshold` to 0.1, where lower is stricter. Cosine distance is one minus cosine similarity, so it runs from 1 - 1 = 0 (same direction) to 1 - (-1) = 2 (opposite):

$$
d(u, v) = 1 - \frac{u \cdot v}{\lVert u \rVert\,\lVert v \rVert}, \qquad d \le 0.1 \iff \cos(u, v) \ge 0.9
$$
*A distance threshold of 0.1 is the same rule as a similarity threshold of 0.9. Always check which convention your library uses before copying a number.*

```
from redisvl.extensions.cache.llm import SemanticCache

cache = SemanticCache(
    name="llmcache",
    redis_url="redis://localhost:6379",
    distance_threshold=0.1,   # cosine distance, 0 to 2; lower is stricter
)

cache.store(prompt="What is the capital of France?", response="Paris")

prompt = "What actually is the capital of France?"
hits = cache.check(prompt=prompt)
if hits:
    answer = hits[0]["response"]      # "Paris", no LLM call
else:
    answer = call_llm(prompt)
    cache.store(prompt=prompt, response=answer)
```
*The store and check pattern from the RedisVL docs. call_llm is your own function. check returns a list of matches, each with the stored response.*

> **key:** A semantic cache trades exactness for hit rate. An exact cache never returns an answer to a different question; a semantic cache does so by design whenever two questions are close enough. The rest of this course is about where "close enough" goes wrong.

**Quiz:** Your exact-match cache lowercases text and collapses whitespace. A user asks "what's github", and later another user asks "can you explain what GitHub is". What happens on the second request?
A. Hit, because normalization makes both lowercase
B. Hit, because both contain the word github
C. Miss: the normalized strings differ, so the hash keys differ
D. It depends on the embedding model

*Answer:* C. Miss: the normalized strings differ, so the hash keys differ. Normalization only removes differences you list explicitly (case, spaces). Different wording gives a different string and a different hash. An embedding model plays no part in an exact-match cache, which is why paraphrases need a semantic cache.

**Quiz:** A colleague sets RedisVL's distance_threshold to 0.2, thinking it is stricter than the default 0.1. What did they actually do?
A. Made it stricter: hits now need similarity of at least 0.98
B. Made it looser: hits now need only cosine similarity of at least 0.8
C. Nothing, because the threshold is ignored for short prompts
D. Switched from cosine to Euclidean distance

*Answer:* B. Made it looser: hits now need only cosine similarity of at least 0.8. It is a distance, so a larger value accepts neighbors that are farther away. d at most 0.2 means similarity at least 0.8. More hits, and more chances to return the answer to a different question.

## Lesson 2: Choosing the threshold: hit rate against false hits

Every lookup ends in one of four outcomes. A **true hit** returns a cached answer that is correct for the new prompt. A **false hit** (a false positive) returns an answer that is wrong for it. A **true miss** calls the LLM because nothing suitable was cached. A **false miss** calls the LLM even though a correct answer was cached.

GPTCache's README names these false positives and false negatives and suggests tracking three metrics: **hit ratio**, **latency**, and **recall** (the share of queries that should have been served from cache and were). Hit ratio alone hides the false hits, and a false hit is worse than a miss: the user gets a confident, wrong answer at cache speed.

A worked example. The cache holds answers to four questions: "How do I reset my password?", "How do I cancel my order?", "What are your opening hours?" and "Do you ship to Canada?". Twelve new questions arrive. For each, the nearest cached question has the similarity below (illustrative values, not from a specific embedding model), and we know whether its stored answer would be correct:

1. how do i reset my password (0.99, correct)
2. I forgot my password, how can I change it? (0.91, correct)
3. Steps to reset my password on the mobile app (0.87, correct)
4. How do I reset my router? (0.84, wrong)
5. How can I cancel my order? (0.97, correct)
6. How do I cancel my subscription? (0.92, wrong)
7. When are you open? (0.88, correct)
8. What are your opening hours on holidays? (0.93, wrong)
9. Do you ship to Canada? (1.00, correct)
10. Do you ship to Mexico? (0.94, wrong)
11. Can I get delivery in Canada? (0.86, correct)
12. What is your return policy? (0.62, wrong)

**Animation: Twelve lookups as the similarity threshold drops**
1. Threshold 0.95: only 1, 5 and 9 hit, all correct. Hit rate 25%, no false hits, but four correct answers sitting in the cache are missed (recall 3 of 7).
2. Threshold 0.90: 7 hits, but 3 are false: subscription (6), holidays (8) and Mexico (10). Their similarities (0.92 to 0.94) are higher than some true paraphrases.
3. Threshold 0.85: 10 hits, every correct answer is now reused (recall 7 of 7), and false hits stay at 3. Moving from 0.90 to 0.85 gained three good hits and no new errors.
4. Threshold 0.80: "reset my router" now gets the password-reset answer. 11 hits, 4 false. Only the return-policy question still reaches the LLM.

**Animation: Hit rate and false-hit rate per threshold (toy set)**
1. Hit rate (share of all 12 queries answered from cache) rises from 25% to 91.7% as the threshold drops.
2. False hits per query: 0%, 25%, 25%, 33.3%. They are not a smooth function of the threshold; they sit wherever the near-miss questions happen to land.

To choose, put both on one scale. Let an LLM call cost 1 unit, a hit cost about 0, and a false hit cost $\lambda$ units: the damage of a wrong answer (a support ticket, a refund, lost trust) measured in LLM calls. With hit rate $h$ and false-hit rate $f$ per query:

$$
\text{cost per query} \approx (1 - h) \cdot 1 + \lambda f
$$
*In words: the share of queries that miss pays one LLM call each, and the share that are false hits pays lambda each. Simplified: ignores the embedding and lookup cost, which every request pays, and treats all false hits as equally bad.*

**Predict:** With lambda = 5 (a wrong answer is as bad as five LLM calls), which threshold is cheapest on the toy set: 0.95, 0.90, 0.85 or 0.80?

*Answer:* 0.95 wins. Costs per query: 0.95 gives (1 - 0.25) + 0 = 0.75; 0.90 gives 0.417 + 5 x 0.25 = 1.667; 0.85 gives 0.167 + 1.25 = 1.417; 0.80 gives 0.083 + 5 x 0.333 = 1.75.

If wrong answers cost nothing (lambda = 0), 0.80 is cheapest at 0.083. The right threshold depends on what a wrong answer costs you, not on the embedding model alone.

Look at which questions caused trouble: subscription versus order, holidays versus regular hours, Mexico versus Canada. Each changes one word that changes the answer while keeping the sentence almost identical, so its similarity can be higher than a genuine paraphrase like "When are you open?". No single global threshold separates them.

The vCache paper (Schroeder et al., 2025) makes this point formally: a static threshold shared by all requests gives no correctness guarantee and unpredictable error rates. vCache instead learns a separate threshold for each cached prompt online, meaning it keeps updating that threshold from the requests it sees while serving instead of fixing it in advance, targeting an error rate you choose, and reports up to 12.5x higher hit rate and 26x lower error rate than static-threshold baselines.

The signal is cheap to state: whenever vCache calls the LLM anyway, it records how similar the new prompt was to its nearest cached prompt and whether the cached answer would have been right. Lesson 5 fits a threshold from such records for one entry.

GPTCache's other answer is a second-stage evaluator: besides raw vector distance it offers a model-based similarity check (an ALBERT model, short for A Lite BERT, a smaller version of the BERT text encoder, fine-tuned to judge whether two questions are duplicates) to re-judge the top candidates.

> **warn:** Do not copy a threshold from a tutorial or a library default. Collect a few hundred real pairs from your traffic, label whether the cached answer would be correct, and pick the threshold from that data and your cost of a wrong answer (lesson 5 does this on a public dataset). Re-check whenever you change the embedding model, since similarity scales differ between models.

**Quiz:** On the toy set, raising the threshold from 0.85 to 0.90 changed what?
A. It removed all false hits
B. It removed three correct hits and no false hits
C. It removed one false hit and two correct hits
D. It increased the hit rate

*Answer:* B. It removed three correct hits and no false hits. At 0.85 the hits were 1, 2, 3, 5, 6, 7, 8, 9, 10 and 11. At 0.90, questions 3 (0.87), 7 (0.88) and 11 (0.86) became misses, and all three had correct cached answers. The false hits 6, 8 and 10 sit at 0.92 to 0.94, above both thresholds.

**Quiz:** Which pair is most likely to produce a false hit with a plain embedding similarity threshold?
A. "Do you ship to Canada?" and "Do you ship to Mexico?"
B. "Do you ship to Canada?" and "Can I get delivery in Canada?"
C. "How do I reset my password?" and "What is your return policy?"
D. "What are your opening hours?" and "When are you open?"

*Answer:* A. "Do you ship to Canada?" and "Do you ship to Mexico?". Swapping one entity keeps the sentence nearly identical, so the embeddings stay very close while the correct answer changes. The second and fourth pairs are true paraphrases, and the third pair is far apart and will simply miss.

## Lesson 3: What is safe to cache: scoping, context and invalidation

A cached answer was produced by much more than the user's sentence: the model and its version, the system prompt, any retrieved documents or tool results, the user's identity and permissions, earlier turns of the conversation, the time it was asked, and the sampling settings. A semantic cache compares only the embedding of the user's text. Every other input that changed since the answer was stored is a way to return a wrong answer with a perfect similarity score.

So the design question is: which of those inputs must match exactly before similarity is even considered?

The usual answer is to **scope** the lookup. RedisVL computes each entry's id as a SHA-256 hash of the prompt plus its filters, so the same prompt stored under different filters becomes separate entries. Its `filterable_fields` and the `filter_expression` argument of `check` restrict the search to entries with matching tags; the docs present this as access control for multi-user scenarios.

Put everything that must match exactly in those tags: model id, prompt-template version, tenant (one customer organization sharing your deployment with others), and any permission level that changes the answer. Similarity then decides only among answers that were produced under the same conditions.

**Animation: A scoped cache lookup (sketch)**
1. Request: "How do I reset my password?" from a user of tenant acme, first turn of the conversation.
2. Not a follow-up and no account data, so the cache may be used.
3. The vector search runs only over entries with the same model, template version and tenant. An answer written for another tenant, or by an older prompt template, cannot match at any similarity.
4. A match within the scope: return it. Filter syntax here follows RedisVL's tag filters; check your library's exact API.
5. A second request, "What is my current balance?", mentions account data and returns None before the cache is touched. Any cached balance belongs to someone else.

**Conversation context.** "And for the kids' version?" means nothing without the previous turn. Embedding only the last message makes it look similar to unrelated follow-ups. The MeanCache paper (Gill et al.) addresses this by encoding a **context chain** with each cached query so the cache can tell contextual queries from standalone ones; the simple version, used in the sketch above, is to skip the cache for follow-up turns.

**Sampling.** A cached answer freezes one sample. Recall that **temperature** sets how random the model's sampling is: at 0 it always picks the most likely next token, and higher values flatten the probabilities so repeated calls give varied answers. GPTCache exposes this through its temperature handling. Its `temperature_softmax` post-processing, used when several cached answers match, divides their similarity scores by the temperature, turns them into probabilities with a softmax and picks one at random. The adapter reuses the same function to decide whether to search the cache at all: it gives skip a score of 0 and search a score of 1, and dividing both by a larger temperature shrinks the gap between them. So a higher temperature means a higher chance of skipping the cache, temperature 0 always searches the cache, and temperature 2 always calls the model.

**Invalidation.** Cached answers go stale when the world changes. Common tools:

- **TTL** (time to live): entries expire after a fixed time. RedisVL's default is no TTL, so entries persist forever. If you set one at initialization, the docs say it is applied on store and **refreshed on every check hit**, so a popular entry can live indefinitely.
- **Version tags**: bump the template or model version in the scope when either changes; old entries become unreachable and can be cleaned up later.
- **Delete on source change**: for answers derived from documents (policies, prices), store the source document ids as metadata and delete matching entries when a document changes.
- **Eviction for size**: GPTCache's in-memory eviction counts entries, which its README notes can misjudge memory use; it supports Redis for distributed caching across replicas.

> **warn:** Never let the cache cross users for answers that depend on who is asking: balances, orders, permissions, anything personal. A false hit there is not a quality bug; it is a data leak. Scope by user or tenant, or bypass the cache for those requests entirely. A shared cache can also be attacked: a crafted near-duplicate can plant an answer for others, and hit-versus-miss latency can reveal what others asked, so store only answers that passed your output filters and give sensitive tenants their own cache.

> **tip:** Good candidates for semantic caching: stable, public, frequently repeated questions (FAQ-style support, documentation lookups) answered at low temperature. Poor candidates: personal data, time-sensitive facts, long multi-turn reasoning, and creative tasks where users expect variety.

**Quiz:** Your support bot caches answers for 24 hours with a TTL that refreshes on every hit, as RedisVL does when a TTL is set. The refund policy changes today. What happens to the popular cached answer "Refunds are accepted within 30 days"?
A. It expires within 24 hours of the change
B. It may never expire, because every hit resets its TTL; you must delete it or bump a version tag
C. Redis detects that the source changed and evicts it
D. It expires at midnight

*Answer:* B. It may never expire, because every hit resets its TTL; you must delete it or bump a version tag. A TTL that refreshes on access measures time since last use, not time since creation. A frequently asked question keeps getting hit and never expires. Policy-dependent answers need explicit invalidation: delete by source id or change the scope version.

**Quiz:** Two tenants (customer organizations) of your SaaS (software as a service) product use different system prompts that define different product names. Both ask "How do I export my data?". Which design prevents one tenant from receiving the other's answer?
A. Lower the similarity threshold
B. Include the tenant id and template version as exact-match filters in the cache lookup
C. Normalize prompts to lowercase
D. Use a larger embedding model

*Answer:* B. Include the tenant id and template version as exact-match filters in the cache lookup. The user text is identical, so no threshold or embedding model can tell the two apart. The difference lives in inputs the embedding never sees, so it must be part of the cache scope.

## Lesson 4: Provider prompt caching is a different thing from semantic caching

The names are confusingly close. **Provider prompt caching** is the prefix caching you met in the PagedAttention course, offered as an API feature: if a new request begins with exactly the same tokens as a recent one, the provider reuses the computed attention state (the KV cache) for that prefix instead of recomputing it. The model still reads your new suffix and **generates a new answer**.

A **semantic cache** runs in your own code, before any API call, and returns an **old answer** to a new question. One reuses computation; the other reuses output.

What the providers document:

- Anthropic: opt in with `cache_control` (automatically, or with explicit breakpoints: a marker on a block of the request that says cache everything up to and including this block), with a 5-minute default lifetime or a 1-hour option. Cache writes cost 1.25x the base input price for the 5-minute TTL (2x for 1 hour) and cache reads 0.1x on most older models (0.05x or less on the newest ones). Content must be identical up to the breakpoint, and caches are isolated between organizations (and between workspaces on the Claude API).
- OpenAI: caching is on by default for requests that share a prompt prefix above a minimum length (1,024 tokens for GPT-5.6 and later). From GPT-5.6 you can also place cache breakpoints explicitly instead of letting OpenAI choose them.

OpenAI's docs also state that prompt caching does not change how output tokens are generated, so "identical requests are not guaranteed to produce identical outputs", and that caches are not shared across organizations.

Prices, lifetimes and minimum lengths change; read the current pages before you model costs.

**Animation: What each cache reuses**
1. Request 1: a system prompt, some reference documents, a question and a generated answer. Everything is computed; with prompt caching the prefix is also written to the cache.
2. Prompt caching, request 2 with a different question: the identical prefix is read from cache (green), the new question is processed and a fresh answer is generated. Correct by construction.
3. Prompt caching when request 2 starts with a timestamp: the first token differs, so nothing matches and everything is recomputed. Prefix matching is exact and positional.
4. Semantic cache, request 2 is a paraphrase of Q1: no API call at all. The stored answer is returned as is. Nothing was computed, and nothing checks that ans1 is right for this question.

Side by side:

- **Match rule**: prompt caching needs an exact token prefix; a semantic cache needs the nearest prompt above a similarity threshold.
- **What is reused**: prefix computation (input tokens and prefill time) versus the entire final answer (input, output and all latency).
- **Correctness risk**: none for prompt caching (the answer is still generated for this request) versus false hits for a semantic cache.
- **Who runs it**: the provider versus you, with your embedding model, index and invalidation rules.
- **Best for**: long shared prefixes (system prompts, documents, tool definitions, conversation history) versus repeated questions.

A worked cost model. 10,000 requests share a 6,000-token prefix (system prompt plus documents), each adds a 200-token question and gets a 300-token answer. Use example prices of USD 3 per million input and USD 15 per million output tokens, Anthropic's standard multipliers (write 1.25x, read 0.1x), and assume the prefix is written once and never expires (simplified). For the semantic cache assume a 30% hit rate and ignore embedding costs.

**Animation: Cost of 10,000 requests under each strategy (worked model)**
1. No caching: 10,000 x (6,200 x 3 + 300 x 15) / 1,000,000 = USD 231.00. Input is 80.5% of the bill.
2. Semantic cache with 30% hits: only 7,000 requests reach the LLM, USD 161.70. It saves the same 30% of every cost component.
3. Prompt caching: one write of 6,000 tokens at 1.25x, then 9,999 reads at 0.1x, plus full price for questions and answers: USD 69.02. It attacks the largest part of this bill.
4. Both: the semantic cache answers 30%, and the 7,000 misses still reuse the prefix. USD 48.32, about 21% of the original.

**Predict:** Change the workload: prompts are 300 tokens with no shared prefix, answers are 800 tokens, and 30% of questions are repeats. Which cache helps more now?

*Answer:* The semantic cache. Prompt caching needs a long shared prefix, and there is none, so it saves nothing. Output now dominates the cost (800 x 15 versus 300 x 3 per request), and only a semantic hit avoids generating output at all, cutting the bill by close to 30%. Which tool wins depends on where the tokens are.

**Reuse beyond exact prefixes.** A prefix hit needs identical tokens from the first one on. A RAG prompt (retrieval-augmented generation: retrieved documents pasted into the prompt) that brings back the same chunks in a different order, system then chunk C then chunk A after system then chunk A then chunk C, shares only the system prompt.

If you run your own inference server, CacheBlend (Yao et al.) reuses each chunk's precomputed KV cache wherever the chunk lands and recomputes the KV of a small subset of tokens to restore the attention between chunks that separate precomputation missed. The KV cache offloading course (optional, not a prerequisite) works through it (lesson 7, "Fewer bytes, more hits"). Hosted prompt caching matches exact prefixes only, so there the advice stays: stable content first.

> **key:** They stack. Check the semantic cache first; on a miss, send a request whose stable content comes first so the provider's prefix cache can reuse it. Prompt caching never changes the answer, but pay for cache writes only where the prefix is actually reused; a semantic cache needs the threshold and scoping work from the previous lessons.

**Quiz:** Which of the two can return an answer that is wrong for the current question even though the model would have answered correctly?
A. Provider prompt caching
B. Neither, since both check the full prompt
C. Semantic caching
D. Both equally

*Answer:* C. Semantic caching. Prompt caching only skips recomputing an identical prefix; the answer is still generated for the full current prompt. A semantic cache returns an answer generated for a different prompt, and a false hit is exactly that failure.

**Quiz:** You add the user's name and the current time to the very top of the system prompt to personalize replies. What happens to the two caches?
A. Prompt caching stops working because the prefix now differs per request; the semantic cache is unaffected if it embeds only the user's question
B. Both stop working
C. Neither is affected
D. The semantic cache stops working; prompt caching is unaffected

*Answer:* A. Prompt caching stops working because the prefix now differs per request; the semantic cache is unaffected if it embeds only the user's question. Prefix matching is exact from the first token, so a per-request value at the top breaks every reuse. Put stable content first and variable content last. A semantic cache keyed on the user's question does not see the system prompt, which is exactly why it needs scoping when the system prompt matters.

**Quiz:** Your self-hosted RAG service retrieves the same popular chunks for many questions, but in a different order each time. The server's prefix cache hits only on the system prompt. What can reuse the chunks' computed state?
A. A longer prefix-cache lifetime
B. A semantic cache keyed on the user's question
C. A higher similarity threshold
D. Non-prefix KV reuse in the style of CacheBlend, which recomputes a few tokens of each reused chunk

*Answer:* D. Non-prefix KV reuse in the style of CacheBlend, which recomputes a few tokens of each reused chunk. A longer lifetime does not change the exact-prefix rule, and the semantic cache reuses whole answers, not chunk computation, so it does nothing for new questions. CacheBlend reuses each chunk's KV cache in any position and recomputes the small set of tokens whose KV deviates most, restoring the attention between chunks.

## Lesson 5: Build, measure and run a semantic cache on your own traffic

Lesson 2 chose a threshold from 12 hand-labeled questions. Real traffic gives you thousands of logged prompts and no labels. Tiny example: your log holds "how do I learn python" at 09:00 and "best way to learn Python fast" at 09:05. A cache can only serve the second from the first, because the first arrived earlier and was stored on its miss.

So the measurement is a **replay**: feed the log through a simulated cache in arrival order and count what would have happened at each threshold. Then label a sample of the would-be hits, turn the counts into cost with lesson 2's formula, and only then serve real hits.

A replay on public data. **QQP** (Quora Question Pairs, part of the GLUE benchmark) holds question pairs labeled 1 when the two questions mean the same thing and 0 otherwise; GLUE reports the classes as unbalanced, 63% negative. We sample 3,000 pairs from its validation split (1,100 are duplicates) and treat all 6,000 questions as requests in random order. The embedding model is all-MiniLM-L6-v2, which maps text to 384-dimensional vectors, and the nearest-neighbor search is a plain numpy scan.

QQP's labels are human judgments and some are plainly wrong: this sample marks "What is the biggest achievement of your life?" and "What is the biggest achievement in your life?" as different questions. Every count below is this run's estimate on noisy labels, not ground truth.

```
import numpy as np, pandas as pd
from sentence_transformers import SentenceTransformer
df = pd.read_parquet("qqp_validation.parquet").sample(3000, random_state=0)
qs = df.question1.tolist() + df.question2.tolist()          # 6,000 requests
n = len(df)
label = {}                                                  # QQP labels for the known pairs
for i, l in enumerate(df.label):
    label[(i, i + n)] = label[(i + n, i)] = l
m = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
V = m.encode(qs, normalize_embeddings=True)                 # unit vectors: dot = cosine
order = np.random.default_rng(0).permutation(len(qs))       # arrival order

for t in [0.70, 0.75, 0.80, 0.85, 0.90, 0.95]:
    cache, hits, good, bad = [], 0, 0, 0
    for j in order:
        if cache:
            s = V[cache] @ V[j]                             # brute-force nearest neighbor
            k = int(s.argmax())
            if s[k] >= t:                                   # hit: serve the cached answer
                hits += 1
                l = label.get((j, cache[k]))
                good += l == 1
                bad += l == 0
                continue
        cache.append(j)                                     # miss: call the LLM, store it
    print(f"t={t:.2f} hit rate {hits/len(qs):5.1%}  known-correct {good:3d}"
          f"  known-wrong {bad:3d}  unlabeled {hits-good-bad:3d}")
```
*Arrival-order replay. Ran on CPU with 2 threads; the parquet file is QQP's validation split from Hugging Face (nyu-mll/glue, qqp). A hit is labeled only when the matched pair happens to be a QQP pair.*

```
t=0.70 hit rate 34.9%  known-correct 823  known-wrong 636  unlabeled 637
t=0.75 hit rate 30.1%  known-correct 809  known-wrong 505  unlabeled 490
t=0.80 hit rate 24.6%  known-correct 747  known-wrong 373  unlabeled 359
t=0.85 hit rate 18.6%  known-correct 632  known-wrong 237  unlabeled 250
t=0.90 hit rate 12.5%  known-correct 455  known-wrong 125  unlabeled 171
t=0.95 hit rate  5.9%  known-correct 229  known-wrong  40  unlabeled  85
```
*Output. Known-correct and known-wrong use QQP's labels; unlabeled hits matched a question from a different pair.*

**Animation: Replay of 6,000 QQP questions (all-MiniLM-L6-v2)**
1. Hit rate falls from 34.9% at 0.70 to 5.9% at 0.95. The cache also grows: at 0.95 it ends with 5,646 entries, because almost every request missed and was stored.
2. Share of labeled hits that were wrong: 43.6% at 0.70 down to 14.9% at 0.95. Even at 0.95 about one labeled hit in seven answers a different question.
3. Estimated false hits per request after a judge labels the unlabeled hits (next block): 15.5%, 11.2%, 7.7%, 4.6%, 2.3%, 0.7%.
4. Cost per request with lambda = 5, as a percentage of no caching: 142.5, 125.9, 113.8, 104.2, 98.9, 97.4. Only 0.90 and 0.95 beat having no cache at all.

**Labeling false hits.** Real logs have no QQP labels, so you sample would-be hits from each similarity bucket (say 0.85 to 0.90, 0.90 to 0.95, above 0.95) and label them, with people or with a **judge model** that reads both prompts, or both answers, and says whether one can stand in for the other. Here the judge is a cross-encoder (a model that reads the two questions together and outputs one score) trained on Quora duplicate questions, applied to the unlabeled hits.

At 0.85 that gives 237 known-wrong plus 37 judged-wrong of 6,000 requests: a false-hit rate $f$ of 4.6% against a hit rate $h$ of 18.6%.

**Predict:** Plug the replay into lesson 2's cost, $(1 - h) + \lambda f$, with $\lambda = 5$. At 0.85, is this cache cheaper than calling the LLM for everything (cost 1)?

*Answer:* No. $(1 - 0.1865) + 5 \times 0.0457 = 1.042$, worse than no cache. Only 0.90 (0.989) and 0.95 (0.974) come out ahead, and barely. With $\lambda = 1$ the ranking flips: the loosest thresholds win, 0.70 (0.806) and 0.75 (0.811) in a near tie that another sample could reverse.

Two cautions about this data: many QQP non-duplicates are very close ("impressions of Week Six of the 2012-13 NFL season" against "Week 13" scored 0.979), and the judge was trained on Quora data that likely overlaps these pairs. Your traffic will differ; the method carries over, the numbers do not.

Close pairs are the rule, not the exception, in some traffic. **PAWS** (Paraphrase Adversaries from Word Scrambling) builds pairs by swapping words, like "flights from New York to Florida" and "flights from Florida to New York". On 1,000 PAWS test pairs sampled in this run, all-MiniLM-L6-v2 gave a mean similarity of 0.974 to true paraphrases and 0.959 to non-paraphrases, and 91.0% of the non-paraphrases scored 0.90 or more. No threshold separates those; lesson 2's Canada and Mexico pair is the same failure.

**vCache, step by step.** For every cached prompt, vCache keeps a list of observations $(s, c)$: the similarity $s$ of a later prompt whose nearest neighbor was this entry, and $c = 1$ if the cached answer matched the LLM's answer for that prompt (string match for short answers, an LLM judge for longer ones, run off the critical path). It fits a sigmoid, an S-shaped curve from 0 to 1, by maximum likelihood: the threshold $t$ is where the curve crosses one half and $\gamma$ sets how steep it is.

To serve a request with similarity $s$, it computes a pessimistic lower bound $\alpha$ on the probability of a correct hit, using a confidence band around $t$, and explores (calls the LLM, which also produces a new observation) with probability $\tau$. Otherwise it serves the hit.

$$
P(c = 1 \mid s) = \frac{1}{1 + e^{-\gamma (s - t)}}, \qquad \tau = 1 - \frac{\delta}{1 - \alpha}
$$
*In words: the chance a hit is correct rises along a sigmoid in the similarity. Exploring with probability tau keeps the error rate at or below the bound delta, because explored requests are always correct. vCache takes the smallest tau over a grid of confidence levels.*

```
import numpy as np
from math import sqrt
from statistics import NormalDist

def fit(s, c):                       # Newton's method for logistic regression with intercept
    X = np.c_[np.ones_like(s), s]; b = np.zeros(2)
    for _ in range(100):
        p = 1 / (1 + np.exp(-X @ b)); W = p * (1 - p)
        H = X.T @ (W[:, None] * X); b += np.linalg.solve(H, X.T @ (c - p))
    p = 1 / (1 + np.exp(-X @ b)); H = X.T @ ((p * (1 - p))[:, None] * X)
    icpt, g = b; t = -icpt / g
    grad = np.array([-1 / g, icpt / g**2])
    return t, g, float(grad @ np.linalg.inv(H) @ grad)

def tau(s, t, g, var, delta):
    eps = np.linspace(1e-6, 1 - 1e-6, 50)
    tp = np.clip(t + np.array([NormalDist().inv_cdf(1 - e) for e in eps]) * sqrt(var), 0, 1)
    alpha = (1 - eps) / (1 + np.exp(-g * (s - tp)))       # lower bound on P(correct)
    return float(np.min(1 - delta / (1 - alpha)))

# (similarity to this entry, was the cached answer correct?): made-up
obs = [(0.97, 1), (0.86, 0), (0.93, 1), (0.92, 0), (0.95, 1), (0.91, 1), (0.89, 0), (0.96, 1),
       (0.88, 0), (0.94, 1), (0.90, 0), (0.93, 1), (0.95, 1), (0.91, 0), (0.98, 1), (0.94, 1)]
delta = 0.05
for n in [6, 10, 16]:
    s = np.array([o[0] for o in obs[:n]]); c = np.array([o[1] for o in obs[:n]], float)
    t, g, var = fit(s, c)
    row = ", ".join(f"s={q:.2f}: {max(0, tau(q, t, g, var, delta)):.2f}" for q in [0.92, 0.95, 0.98])
    print(f"n={n:2d}  t_hat={t:.3f}  gamma={g:5.1f}  sd(t)={sqrt(var):.3f}  explore prob {row}")
```
*One entry's threshold, following vCache's verified policy (vcache_policy/strategies/verified.py): unpenalized logistic fit, delta-method variance of t, pessimistic t prime. The real policy also explores until an entry has 6 observations and handles perfectly separated data differently.*

```
n= 6  t_hat=0.909  gamma= 76.1  sd(t)=0.019  explore prob s=0.92: 0.92, s=0.95: 0.83, s=0.98: 0.44
n=10  t_hat=0.913  gamma=114.3  sd(t)=0.011  explore prob s=0.92: 0.92, s=0.95: 0.65, s=0.98: 0.00
n=16  t_hat=0.916  gamma=164.0  sd(t)=0.006  explore prob s=0.92: 0.92, s=0.95: 0.06, s=0.98: 0.00
```
*Output, with a target error bound delta = 0.05.*

**Animation: One entry's fitted curve and exploration probability**
1. After 6 observations: t = 0.909, gamma = 76.1. Using the fitted curve itself, s = 0.95 needs no exploration (P(correct) 0.958). The pessimistic bound in the script still explores 83% of the time, because t is uncertain (sd 0.019).
2. After 16 observations: t = 0.916, gamma = 164. The curve is steeper and the band narrower (sd 0.006), so the script's exploration at s = 0.95 drops to 6%: the entry has earned its threshold.
3. Tighten delta to 0.01 and every similarity near the threshold needs more exploration. A stricter error bound is paid for in LLM calls, not in wrong answers.

**Second-stage verification.** Instead of trusting the similarity alone, re-check the top candidate with a stronger pair model, as GPTCache's ALBERT evaluator does. Running the Quora cross-encoder over every hit of the 0.85 replay and keeping those it scores at 0.5 or more kept 587 of 632 known-correct hits and let through 55 of 237 known-wrong ones (optimistic, for the training-overlap reason above). On 2 CPU threads it cost 10.3 ms per pair, against 3.4 ms to embed the query and 0.05 ms to scan 6,000 vectors. The text embeddings prerequisite introduced cross-encoders.

**Animation: Where the time goes per request (measured on CPU, LLM not to scale)**
1. A plain hit: 3.4 ms to embed the query with all-MiniLM-L6-v2, then a 0.05 ms scan (too thin to see), then the stored answer goes back.
2. A verified hit adds 10.3 ms of cross-encoder time: about 14 ms in total, still tiny next to generating an answer.
3. A miss pays embed and scan and then the full LLM call, which runs off this chart (typically seconds). The cache overhead on a miss is a few milliseconds.

**Sizing.** Each entry stores its vector, the answer and the scope tags. A 384-dimension float32 vector is 384 x 4 = 1,536 bytes, so a million entries hold about 1.5 GB of vectors before index overhead and answers. A brute-force scan grows linearly with the cache; past a few hundred thousand entries an approximate nearest-neighbor index such as HNSW keeps lookups fast (the text embeddings prerequisite introduced it).

**Eviction.** GPTCache offers LRU (least recently used), FIFO, LFU (least frequently used) and random replacement, and its README notes that it counts entries rather than bytes. RedisVL offers an optional TTL (none by default), refreshed on every hit, as lesson 3 showed.

> **tip:** Roll out in shadow mode first: run the lookup on live traffic but always call the LLM, and log the would-be hit, its similarity and both answers. That log is your labeled replay. Serve hits only once its false-hit estimate at your chosen threshold, priced with your lambda, beats no cache.

**Quiz:** Why replay the log in arrival order with a growing cache, instead of computing the similarity of every pair of logged prompts?
A. A request can only hit an entry stored by an earlier miss, so all-pairs similarity overstates both hits and false hits
B. All-pairs similarity cannot be computed with cosine similarity
C. Arrival order makes the embedding model more accurate
D. It is only faster; both give the same hit rate

*Answer:* A. A request can only hit an entry stored by an earlier miss, so all-pairs similarity overstates both hits and false hits. In a live cache a prompt hits only what was stored before it, and only misses are stored. All-pairs counts would let a prompt match later prompts, or prompts that were themselves served from cache and never stored, so the numbers would not describe the cache you would actually run.

**Quiz:** In the replay, raising the threshold from 0.85 to 0.95 cut the hit rate from 18.6% to 5.9%, yet with lambda = 5 the cost fell from 1.042 to 0.974. What explains it?
A. The cache got smaller
B. Embedding costs fell
C. False hits fell from 4.6% to 0.7% of requests, and each costs 5 LLM calls
D. The judge model changed its labels

*Answer:* C. False hits fell from 4.6% to 0.7% of requests, and each costs 5 LLM calls. Cost is (1 - h) + lambda f. Losing 12.7 points of hit rate adds 0.127; removing 3.9 points of false hits saves 5 x 0.039 = 0.195. When a wrong answer is expensive, fewer false hits beat more hits.

## Lesson 6: Prompt compression: self-information, perplexity and Selective Context

Caching helps when work repeats. When every prompt is new but long, such as 20 retrieved passages or eight worked examples, the remaining lever is to send fewer tokens. The FrugalGPT paper (Chen, Zaharia and Zou, 2023), a study of cutting LLM API cost, calls this **prompt adaptation**: shrinking the prompt, for example by keeping only a few of its worked examples. **Prompt compression** goes further: delete the tokens the target LLM does not need, using a much smaller language model to decide which ones those are.

The intuition is from information theory. A token the small model predicts easily ("to" after "moved") carries little information, and the large model could also infer it. A token it cannot predict ("Friday") carries a lot.

**Selective Context** (Li et al., 2023) turns this into a rule. A small **causal** language model (one that predicts each token only from the tokens before it, like GPT) computes each token's **self-information**, the negative log probability of the token given everything before it. With log base 2 it is measured in bits: a token the model gave probability 0.5 carries 1 bit, one it gave 0.02 carries about 5.64.

Self-information adds up: the probability of a phrase is the product of its tokens' probabilities, each given the ones before, and the log of a product is a sum of logs, so a phrase's score is the sum of its tokens' scores. Tokens are optionally merged into units (noun phrases via spaCy, or sentences via NLTK, two Python text-processing libraries), the units are ranked, and only units at or above the $p$-th percentile of scores are kept.

$$
I(x_i) = -\log_2 P(x_i \mid x_0, \ldots, x_{i-1}), \qquad I(u) = \sum_{x_i \in u} I(x_i), \qquad \text{keep } u \text{ if } I(u) \ge \text{percentile}_p
$$
*In words: a token's score is minus log base 2 of its probability given the tokens before it, a unit's score is the sum over its tokens, and a unit is kept if its score is at or above the p-th percentile. This keeps a fixed fraction of units rather than one fixed cutoff.*

**Animation: Self-information filtering on one sentence (made-up probabilities)**
1. Assumed small-LM probabilities give each token's surprise: Friday (p = 0.02) carries 5.64 bits, pm after 3 (p = 0.80) only 0.32. These probabilities are made up for illustration.
2. Token level, keep the top half (p = 50, cutoff 2.82 bits): demo moved Friday 3 room B. Six of twelve tokens survive, but pm was dropped because it was predictable given 3.
3. Token level, p = 75 (cutoff 4.40 bits): Friday 3 B. Now even the reader cannot tell what happens on Friday. High ratios on single tokens destroy meaning.
4. Phrase level, p = 50: units such as "The demo" (6.64), "3 pm" (5.38) and "room B" (7.97) are scored as wholes. The cutoff is 3.64 and the result is: The demo moved Friday 3 pm room B.

Real probabilities look different from the made-up ones. The script below scores the same sentence with GPT-2 (124M parameters), a small causal LM that runs fine on a laptop CPU.

```
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
torch.set_num_threads(2)
tok = AutoTokenizer.from_pretrained("gpt2")
lm = AutoModelForCausalLM.from_pretrained("gpt2").eval()

def self_info(text):
    ids = tok(tok.bos_token + text, return_tensors="pt").input_ids   # BOS so the first word is scored too
    with torch.no_grad():
        logp = lm(ids).logits.log_softmax(-1)
    out = []
    for i in range(1, ids.shape[1]):
        lp = logp[0, i - 1, ids[0, i]].item()                    # log P(token i | tokens before it)
        out.append((tok.decode(ids[0, i]), -lp / math.log(2)))   # bits
    return out

sent = "The demo is moved to Friday at 3 pm in room B."
scores = self_info(sent)
for t, b in scores:
    print(f"{t!r:10} {b:5.2f} bits")
bits = sorted(b for _, b in scores)
cut = bits[len(bits) // 2]          # keep the top half
print("kept:", "".join(t for t, b in scores if b >= cut))
avg = sum(b for _, b in scores) / len(scores)
print(f"mean {avg:.2f} bits/token, perplexity {2 ** avg:.1f}")
```
*Self-information per token with GPT-2 via Hugging Face transformers, then token-level filtering at p = 50. A BOS (beginning of sequence) token is prepended so the first word is scored too.*

```
'The'       4.73 bits
' demo'    15.00 bits
' is'       2.98 bits
' moved'   14.24 bits
' to'       0.73 bits
' Friday'  13.24 bits
' at'       5.33 bits
' 3'        5.01 bits
' pm'       3.97 bits
' in'       6.89 bits
' room'    10.47 bits
' B'        5.80 bits
'.'         3.95 bits
kept:  demo moved Friday at in room B
mean 7.10 bits/token, perplexity 137.4
```
*Output. Each line is a GPT-2 token (a leading space is part of the token) and its surprise in bits.*

GPT-2 agrees on the big picture: "demo", "moved", "Friday" and "room" are the surprising words. But it keeps "at" (5.33 bits) and "in" (6.89) and drops "3" (5.01), because to GPT-2 a number after "at" is not that surprising. The time survives only as "Friday at". Token-level scores from a small model do not line up with what a reader needs, which is why the methods below add coarser units and better scoring.

The Selective Context paper reports that removing 50% of the context cut inference memory by 36% and inference time by 32%, with a drop of 0.023 in BERTScore and 0.038 in faithfulness across its tasks (summarization, question answering and response generation on arXiv papers, news and conversations).

Both metrics compare against the answer the LLM gave with the full context. **BERTScore** matches each token of the new answer to its most similar token in the reference answer using BERT's contextual embeddings and averages those similarities, so 1 means the same meaning. **Faithfulness** was checked by hand: the paper extracts the facts stated in each answer and counts the share that the full-context answer does not support, which was 0.038 at 50% compression.

The next methods rank text by **perplexity**, the standard measure of how predictable a text is to a language model. Take the average self-information per token in bits and raise 2 to that power. If a passage averages 3 bits per token, its perplexity is 2 to the 3, which is 8: the model is as unsure as if it were choosing among 8 equally likely tokens at each step. Papers usually compute it with natural logs and e to the power, which gives the same number. Low perplexity means predictable, so it is safer to delete. On the sentence above, GPT-2 averages 7.10 bits per token, a perplexity of 2 to the 7.10, about 137.

The next three lessons build on this: LLMLingua adds budgets and conditioning (lesson 7), LongLLMLingua and LLMLingua-2 make the scores question-aware or learned (lesson 8), and lesson 9 covers compressors that do not delete tokens at all.

> **warn:** Compression has costs of its own. The compressor runs on the critical path of every request. The compressed text is hard for humans to read, which makes debugging and audits harder. Exact strings (code, JSON, numbers, IDs) can be damaged by token deletion. And question-aware compression produces a different context for every question, so that context can no longer be served from the provider's prefix cache.

> **key:** Evaluate compression like a model change: measure your task metric at several ratios on your own data, and measure end-to-end latency including the compressor. The published gains were measured on specific benchmarks with specific target models.

**Quiz:** In the token-level example, keeping the top half of tokens dropped "pm" from "3 pm". Which change best fixes this?
A. Use a larger percentile so fewer tokens are kept
B. Score and filter phrase-level units, so "3 pm" is kept or dropped as a whole
C. Use a bigger target LLM
D. Drop the most surprising tokens instead

*Answer:* B. Score and filter phrase-level units, so "3 pm" is kept or dropped as a whole. "pm" is predictable once you have seen "3", so it has little self-information on its own, yet the unit "3 pm" carries the meaning. Selective Context merges tokens into phrases or sentences for this reason, and LLMLingua's budget controller (lesson 7) likewise works at coarser levels first.

**Quiz:** In the GPT-2 run, token-level filtering kept "at" and "in" but dropped "3". What does this show?
A. A small LM's surprise measures predictability to that LM, which is not the same as importance to the reader or the target LLM
B. GPT-2 has a bug with numbers
C. Self-information should be computed in nats, not bits
D. Function words always carry more information than numbers

*Answer:* A. A small LM's surprise measures predictability to that LM, which is not the same as importance to the reader or the target LLM. Self-information is the small model's view: after "at", a number is fairly expected, while "in" at that position surprised GPT-2. Neither says what matters for the task, so later methods add units, budgets, question-aware scores, alignment with the target LLM, or a classifier trained for the job.

## Lesson 7: LLMLingua step by step: budgets, iterative compression and alignment

A concrete prompt: an instruction (18 tokens), four solved problems from GSM8K (grade-school math word problems, described at the end of this lesson) as demonstrations (90, 90, 143 and 160 tokens) and a new GSM8K question (67 tokens), 568 tokens in all with OpenAI's cl100k tokenizer. Suppose you want a quarter of that.

Selective Context would cut every part at the same rate: the question loses words it needs, and each demonstration becomes a shred. LLMLingua instead decides how much each part may lose, removes whole demonstrations first, and only then deletes tokens.

**LLMLingua** (Jiang et al., 2023) builds on it with three additions:

1. A **budget controller** gives different compression rates to the instruction, the demonstrations (the worked examples placed in the prompt) and the question (the paper's experiments keep 85% of the instruction and 90% of the question), and first drops whole demonstrations, ranked by perplexity, so high ratios do not shred every sentence.
2. **Iterative token-level compression** works on segments of 100 tokens and computes each segment's probabilities conditioned on the already-compressed earlier segments, instead of assuming tokens are independent.
3. **Distribution alignment** instruction-tunes the small model (Alpaca-7B, Stanford's instruction-tuned LLaMA 7B, or GPT2-Alpaca in the paper), that is, fine-tunes it on prompts paired with responses, here responses generated by the target LLM, so their notions of predictable agree.

**The budget controller.** Write $\tau$ for the fraction of tokens to keep. With target $\tau = 0.25$, $L = 568$ tokens, and the paper's preset rates for the instruction (0.85) and question (0.9), Eq. 2 gives the demonstrations what is left:

$$
\tau_{\text{dems}} = \frac{\tau L - (\tau_{\text{ins}} L_{\text{ins}} + \tau_{\text{que}} L_{\text{que}})}{L_{\text{dems}}} = \frac{142 - (15.3 + 60.3)}{483} = 0.137
$$
*In words: the overall budget minus what the instruction and question keep, divided by the demonstration tokens. The demonstrations keep under 14%, while the question keeps 90%.*

Then it ranks the demonstrations by perplexity under the small model, highest first, and adds them while the running total is at most $k \tau_{\text{dems}} L_{\text{dems}}$, with granular control coefficient $k = 2$: here 2 x 0.1375 x 483 = 132.8 tokens. In the paper's Algorithm 1 the check happens before each addition, so the last one may overshoot (the paper's prose instead stops before the budget is exceeded). Eq. 3 then moves the difference between that budget and what was kept onto the instruction and question rates. The paper's ablation found that choosing demonstrations at random instead of by perplexity did worse.

**Animation: Demonstration-level selection (GPT-2 perplexities, k = 2)**
1. Four demonstrations with their GPT-2 perplexities (from the library run below) and token counts. The budget is 132.8 tokens.
2. Highest perplexity first: demo 1 (28.9). The running total is 0, under 132.8, so it is added: 90 tokens.
3. Next, demo 0 (24.8). The total is 90, still under 132.8, so it is added: 180 tokens, an overshoot the check allows.
4. Next would be demo 2, but the total of 180 now exceeds 132.8, so selection stops. Demos 2 and 3 are dropped whole; token-level compression then works on what is left.

**Iterative token-level compression.** Selective Context scores each token given the *original* text before it, then deletes many tokens at once. The score of a kept token silently assumes its neighbors survive; if they are deleted, that score is stale. The paper calls this the independence assumption: it approximates the probability of the compressed text by probabilities computed on the uncompressed one.

LLMLingua splits the prompt into segments (100 tokens in the paper). It compresses segment 1, then scores segment 2 conditioned on the *compressed* segment 1, and so on. Each segment gets a threshold from its rate, and its tokens with perplexity above the threshold are kept.

**Predict:** Segment 1 is "The demo is moved to Friday at 3 pm in room B.", which GPT-2 compressed to "demo moved Friday at in room B" in lesson 6. Segment 2 is "Bring your laptop to room B at 3 pm." Does "3" in segment 2 become more or less surprising when scored after the compressed segment 1?

*Answer:* More: 4.47 bits after the original, 6.58 after the compressed version, and "pm" goes from 1.88 to 4.68. The first "3 pm" was deleted, so the second copy is news again. Scored against the original, both copies look predictable (the second "pm" at 1.88 bits), so a high rate could cut both and lose the time entirely.

```
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
torch.set_num_threads(2)
tok = AutoTokenizer.from_pretrained("gpt2")
lm = AutoModelForCausalLM.from_pretrained("gpt2").eval()

def bits_of(prefix, seg):
    """Self-information (bits) of each token of seg, given prefix."""
    p = tok(tok.bos_token + prefix).input_ids
    s = tok(seg).input_ids
    ids = torch.tensor([p + s])
    with torch.no_grad():
        logp = lm(ids).logits.log_softmax(-1)[0]
    return [(tok.decode(t), -logp[len(p) + i - 1, t].item() / math.log(2))
            for i, t in enumerate(s)]

seg1 = "The demo is moved to Friday at 3 pm in room B."
seg1_compressed = " demo moved Friday at in room B"   # GPT-2's top half from the last script
seg2 = " Bring your laptop to room B at 3 pm."
a = bits_of(seg1, seg2)
b = bits_of(seg1_compressed, seg2)
print(f"{'token':10} {'after original':>15} {'after compressed':>17}")
for (t, x), (_, y) in zip(a, b):
    print(f"{t!r:10} {x:15.2f} {y:17.2f}")
```
*Scores segment 2 twice with GPT-2: after the original segment 1 and after its compressed form.*

```
token       after original  after compressed
' Bring'             10.63             18.30
' your'               0.73              2.56
' laptop'             3.91              6.88
' to'                 3.84              2.12
' room'               8.86              6.43
' B'                  2.03              2.36
' at'                 6.79              7.15
' 3'                  4.47              6.58
' pm'                 1.88              4.68
'.'                   1.77              3.18
```
*Output, in bits per token.*

**Animation: Segment 2 surprise: conditioned on original vs compressed segment 1**
1. Conditioned on the original segment 1, the repeated "3 pm" is predictable: 4.47 and 1.88 bits. A cutoff around 4 bits would drop "pm".
2. Conditioned on the compressed segment 1, "3" rises to 6.58 and "pm" to 4.68: both now clear the same cutoff. "room" falls (8.86 to 6.43) because "room B" survived compression.

**Distribution alignment.** The small model decides what the target LLM can do without, so their notions of predictable should agree. LLMLingua instruction-tunes the small model on the Alpaca dataset, minimizing its loss on instruction and LLM-generated response pairs (Eq. 8). An unaligned GPT-2, as used below, judges predictability by its own training text, not by what the target LLM would infer.

```
import json, torch
torch.set_num_threads(2)
from llmlingua import PromptCompressor
p = json.load(open("prompt.json"))   # 4 GSM8K train demos + 1 test question, built earlier
demos, instruction, question = p["demos"], p["instruction"], p["question"]

llm_lingua = PromptCompressor(model_name="gpt2", device_map="cpu")
tk = llm_lingua.oai_tokenizer
print("tokens: instruction", len(tk.encode(instruction)), "question", len(tk.encode(question)),
      "demos", [len(tk.encode(d)) for d in demos])
# perplexity of each demonstration under GPT-2 (mean natural-log loss, then exp)
for i, d in enumerate(demos):
    print(f"demo {i}: perplexity {float(torch.exp(llm_lingua.get_ppl(d))):.1f}")
res = llm_lingua.compress_prompt(demos, instruction=instruction, question=question, target_token=100, iterative_size=100)
print("demos ranked by perplexity:", llm_lingua.context_idxs[-1])
for k in ["origin_tokens", "compressed_tokens", "ratio", "rate"]:
    print(k, res[k])
print("----")
print(res["compressed_prompt"])
mid = res["compressed_prompt"][len(instruction) + 2: -(len(question) + 2)]
print("compressed demonstrations:", len(tk.encode(mid)), "tokens")
```
*The llmlingua library (0.2.2, run with transformers 4.44.2; with transformers 5 its GPT-2 path fails) with GPT-2 on CPU as the small model. prompt.json holds the instruction, GSM8K train demonstrations 0 to 3 and test question 0. iterative_size=100 matches the paper's segment size.*

```
tokens: instruction 18 question 67 demos [90, 90, 143, 160]
demo 0: perplexity 24.8
demo 1: perplexity 28.9
demo 2: perplexity 23.2
demo 3: perplexity 19.0
demos ranked by perplexity: [1, 0, 2, 3]
origin_tokens 568
compressed_tokens 178
ratio 3.2x
rate 31.3%
----
Solve the math word problem. Think step by step, then give the final answer.

Question:alia sold to 48 in sold half. sell
 sold 48/2 = <<2=>>. 48+= clips. The is
: Weng12 for. she just did 50. she
:eng earns/ $=.>>2. earned2 x2 The is
: is new wallet only. Her parents her grandparents. does
 100 $ her 1515=5>>5 more. The answer is 5.

Question: Janet’s ducks lay 16 eggs per day. She eats three for breakfast every morning and bakes muffins for her friends every day with four. She sells the remainder at the farmers' market daily for $2 per fresh duck egg. How much in dollars does she make every day at the farmers' market?
Answer:
compressed demonstrations: 93 tokens
```
*Output. Token counts use the gpt-3.5-turbo tokenizer that the library reports with.*

What `compress_prompt` returns: `compressed_prompt`, `origin_tokens`, `compressed_tokens`, `ratio` and `rate` as strings, and a `saving` string priced at a hard-coded USD 0.06 per thousand GPT-4 tokens. In this version (0.2.2) the instruction and question are passed through untouched: `target_token` (or `rate`) budgets the context, and the context filter keeps demonstrations in perplexity order until `target_token` + 100 tokens are used, which kept demos 1, 0 and 2 (the paper's Eq. 2 rule above, at a 4x target, kept only 1 and 0). With the default `iterative_size=200`, the last part of this prompt shorter than one window came out uncompressed in our run; 100 compressed all of it.

The result is 3.2x smaller and unreadable to people. Whether the target LLM still solves the problem is the only test that counts.

**Animation: Tokens per part, before and after (GPT-2 run above)**
1. Before: 18 + 483 + 67 = 568 tokens (the separators add none with this tokenizer).
2. After: the instruction and question are untouched, and the demonstrations shrink from 483 to 93 tokens (one dropped whole, three cut token by token). Total 178.

How it was measured: **GSM8K** is a set of about 8,500 grade-school math word problems, scored by **exact match**, the share of problems whose final answer equals the reference. The prompt is **few-shot chain-of-thought**: several solved examples, each showing its reasoning step by step, before the new problem. A compression ratio such as 20x means the original token count divided by the compressed count: the 2,366-token prompt cut to 117 tokens is 2,366 / 117, about 20x.

**Animation: GSM8K exact match with GPT-3.5-Turbo (LLMLingua paper, Table 2)**
1. The uncompressed few-shot chain-of-thought prompt scores 78.85. LLMLingua keeps 79.08 at 5x, 77.41 at 14x and 77.33 at 20x (117 tokens).
2. Baselines at similar ratios: Selective-Context falls to 44.20 at 15x, and asking GPT-4 to rewrite the prompt shorter gives 56.33 at 20x. The paper also reports a notable drop beyond 25x.

**Quiz:** Why does LLMLingua's budget controller give demonstrations a much lower keep rate than the question?
A. Demonstrations are always shorter
B. The target LLM ignores demonstrations
C. Perplexity cannot be computed on questions
D. The question holds the facts the answer depends on, while several demonstrations often carry overlapping information

*Answer:* D. The question holds the facts the answer depends on, while several demonstrations often carry overlapping information. The paper's reasoning: instruction and question directly determine the answer, while multiple demonstrations are often redundant. Cutting the question by 90% would remove numbers the model must use; cutting one of four similar worked examples costs much less.

**Quiz:** In the GPT-2 run with iterative_size=200, the end of the prompt came out uncompressed while the start was cut hard. What would you check first?
A. Whether GPT-2 can read numbers
B. Whether the tail is shorter than one compression window, which our run left untouched, and try a smaller iterative_size
C. Whether the target LLM supports long prompts
D. Whether the tokenizer is cl100k

*Answer:* B. Whether the tail is shorter than one compression window, which our run left untouched, and try a smaller iterative_size. The library compresses window by window; in this run the last part, shorter than a 200-token window, was not compressed. Using 100, the paper's segment size, compressed it. Always inspect the compressed output, not only the ratio.

## Lesson 8: Question-aware and learned compression: LongLLMLingua and LLMLingua-2

A retrieval step returns five short documents for "Where is the Tulip Festival held each April?". One holds the answer; one is about tulips in general, one about another festival, two are off topic. Perplexity alone treats them alike: a surprising sentence about bus routes looks as valuable as the answer.

The fix is to make the score depend on the question. **LongLLMLingua** (Jiang et al., 2023) targets long contexts such as retrieval results, where most text is irrelevant to the question. It makes compression **question-aware**: each document is scored by how well it predicts the question (the perplexity of the question, plus the sentence "We can get the answer to this question in the given documents", conditioned on the document), and tokens by **contrastive perplexity**, how much their surprise changes when the question is present.

```
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2")
lm = AutoModelForCausalLM.from_pretrained("gpt2").eval()
def bits(prefix, text):                     # bits per token of text
    p, t = tok(tok.bos_token + prefix).input_ids, tok(text).input_ids
    with torch.no_grad():
        lp = lm(torch.tensor([p + t])).logits.log_softmax(-1)[0]
    return [-lp[len(p) + i - 1, x].item() / math.log(2) for i, x in enumerate(t)]
docs = [
  "Tulips were brought to the Netherlands in the 16th century from the Ottoman Empire.",
  "The Cherry Blossom Festival takes place in Washington, D.C. every spring.",
  "The Tulip Festival is held every April in the Skagit Valley, north of Seattle.",
  "Seattle's public transit includes buses, light rail and ferries across Puget Sound.",
  "Plant bulbs in autumn, about 15 centimeters deep, in well-drained soil."]
q = "Question: Where is the Tulip Festival held each April?"
restrict = " We can get the answer to this question in the given documents."
r = []
for k, d in enumerate(docs):                # mean bits of question+restrict after doc k
    b = bits(d + "\n", q + restrict)
    r.append(sum(b) / len(b))
    print(f"doc {k+1}: {r[-1]:.3f}")
order = sorted(range(5), key=lambda k: r[k])          # lower = question more predictable
tau_doc, delta = 0.3, 0.3
for rank, k in enumerate(order):                      # LongLLMLingua Eq. 5
    keep = max(min((1 - 2 * rank / 5) * delta + tau_doc, 1), 0)
    print(f"position {rank+1}: doc {k+1}, keep rate {keep:.2f}")
```
*Toy LongLLMLingua coarse stage with GPT-2: rank documents by how predictable the question becomes after each, then assign Eq. 5 keep rates. The ranking direction follows the llmlingua library, which sorts by this loss in ascending order.*

```
doc 1: 5.466
doc 2: 5.994
doc 3: 5.048
doc 4: 6.794
doc 5: 6.278
position 1: doc 3, keep rate 0.60
position 2: doc 1, keep rate 0.48
position 3: doc 2, keep rate 0.36
position 4: doc 5, keep rate 0.24
position 5: doc 4, keep rate 0.12
```
*Output. Scores are mean bits per token of the question plus the restrictive sentence.*

**Animation: Question-aware ranking, reordering and per-document budgets**
1. Retrieval order. The answer (doc 3, Skagit Valley) sits in the middle, a position LLMs often use poorly.
2. Each score is how surprised GPT-2 is by the question after reading that document. Lowest wins: doc 3 at 5.05 bits, then the general tulip document at 5.47.
3. Reordered by score, most relevant first: docs 3, 1, 2, 5, 4. The answer moves to the start of the context.
4. Eq. 5 budgets with base rate 0.3 and delta tau 0.3: the top document keeps 60% of its tokens, the last only 12%. As printed, the schedule is not centred on the base rate: the five rates average 0.36, not 0.3.

It also reorders documents by importance to reduce position bias (LLMs use information at the start of a long prompt better than information in the middle, so the most relevant documents go first), sets compression ratios per document dynamically, and recovers original entity spellings in the response. It reports up to 21.4% higher accuracy on NaturalQuestions (real search-engine questions, here each given 20 retrieved documents of which one holds the answer) with about 4x fewer tokens on GPT-3.5-Turbo, and 1.4x to 2.6x lower end-to-end latency when compressing prompts of about 10K tokens by 2x to 6x.

$$
\tau_k = \max\Big(\min\Big(\big(1 - \tfrac{2 I(r_k)}{K'}\big)\,\delta\tau + \tau_{\text{doc}},\ 1\Big),\ 0\Big)
$$
*LongLLMLingua Eq. 5: document k at rank I(r_k) (0 for the best) among K' kept documents gets keep rate tau_k, a linear schedule that starts at tau_doc + delta tau for the best document and drops by 2 delta tau / K' per rank; tau_doc is the initial document budget.*

**Contrastive perplexity** scores tokens inside the kept documents. For each token it subtracts its surprise with the question in front from its surprise without it: $s_i = \text{ppl}(x_i \mid x_{<i}) - \text{ppl}(x_i \mid x_{\text{que}}, x_{<i})$. A token the question makes predictable is about what was asked. The paper shows this is a conditional pointwise mutual information, and the library computes it as a difference of per-token losses.

```
import math, torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2")
lm = AutoModelForCausalLM.from_pretrained("gpt2").eval()
def bits(prefix, text):                     # (token, surprise in bits) for text, given prefix
    p, t = tok(tok.bos_token + prefix).input_ids, tok(text).input_ids
    with torch.no_grad():
        lp = lm(torch.tensor([p + t])).logits.log_softmax(-1)[0]
    return [(tok.decode(x), -lp[len(p) + i - 1, x].item() / math.log(2)) for i, x in enumerate(t)]
q = "Question: Where is the Tulip Festival held each April?"
d = "The Tulip Festival is held every April in the Skagit Valley, north of Seattle."
for (t, a), (_, c) in zip(bits("", d), bits(q + "\n", d)):
    print(f"{t!r:11} without q {a:5.2f}  with q {c:5.2f}  contrast {a - c:6.2f}")
```
*Contrastive scores on the answer document with GPT-2, in bits.*

```
'The'       without q  4.73  with q 11.09  contrast  -6.36
' Tul'      without q 15.85  with q  0.56  contrast  15.29
'ip'        without q  1.82  with q  0.00  contrast   1.82
' Festival' without q  8.47  with q  0.14  contrast   8.33
' is'       without q  2.18  with q  0.87  contrast   1.31
' held'     without q  5.72  with q  1.56  contrast   4.15
' every'    without q  1.72  with q  2.36  contrast  -0.64
' April'    without q  5.07  with q  1.35  contrast   3.72
' in'       without q  2.62  with q  2.61  contrast   0.01
' the'      without q  2.93  with q  2.35  contrast   0.58
' Sk'       without q 15.32  with q 15.37  contrast  -0.05
'ag'        without q  3.89  with q  3.83  contrast   0.07
'it'        without q  0.07  with q  0.05  contrast   0.02
' Valley'   without q  0.70  with q  0.81  contrast  -0.12
','         without q  2.44  with q  2.77  contrast  -0.33
' north'    without q  8.19  with q  8.03  contrast   0.16
' of'       without q  0.13  with q  0.18  contrast  -0.05
' Seattle'  without q  5.15  with q  5.97  contrast  -0.82
'.'         without q  0.58  with q  0.67  contrast  -0.09
```
*Output.*

The words that echo the question score high ("Tul" 15.29, "Festival" 8.33, "held" 4.15, "April" 3.72), which is the paper's point: high contrastive scores cluster in the relevant document. But the answer itself, "Skagit", scores about 0, since the question does not make it any more predictable. Even the 60% budget this document earned does not save it: keeping about 11 of its 19 tokens by contrast, "Sk" ranks 12th and "Valley" 15th, so the answer is among the tokens cut. This is GPT-2, which is not aligned with any target LLM; the paper uses LLaMA-2-7B-Chat as its small model. The paper's gains quoted above are averages over benchmarks, not a per-token guarantee.

**LLMLingua-2** (Pan et al., 2024) changes the approach. Rather than scoring with a causal LM's perplexity, which sees only the left context and is not trained for compression, it treats compression as **token classification**: a bidirectional encoder, a BERT-style model that reads the words on both sides of each token (XLM-RoBERTa-large or mBERT, multilingual versions of RoBERTa and BERT), predicts for each token the probability of *preserve*, and the top $\tau N$ words are kept. Here $N$ is the number of words in the original prompt and $\tau$ is the target compression rate, the fraction of words to keep: with $\tau = 0.25$, a 400-word prompt keeps its 100 most likely words.

**Animation: LLMLingua-2 preserve probabilities on 20 words (keep top 50%)**
1. Real output of microsoft/llmlingua-2-bert-base-multilingual-cased-meetingbank, word probabilities averaged over subword tokens. Function words like "the" and the second "to" get near 0, though "to" in "5 to 2" gets 0.84.
2. Keep the top tau N words with tau = 0.5 and N = 20: the cutoff is the 10th highest, 0.99. Kept: board voted 5 2 fund bike lane Oak Lee Diaz.
3. What was lost: "Item 7" (0.94 and 0.52) and "said no" (0.81 and 0.48). The compressed text no longer says which item, or that Lee and Diaz voted against.

Training labels are distilled from GPT-4, meaning the stronger model produces the labels and the small model learns to copy them. GPT-4 was instructed to compress transcripts from MeetingBank, a meeting-summarization dataset, by deleting words only, never rewriting. The paper reports 3x to 6x faster compression than earlier methods and 1.6x to 2.9x lower end-to-end latency at 2x to 5x compression, with good results on out-of-domain sets, meaning text unlike the meetings it was trained on: LongBench and ZeroSCROLLS (long-document benchmarks), GSM8K, and BBH (BIG-Bench Hard, a set of hard reasoning tasks).

```
import json, time, torch
torch.set_num_threads(2)
from llmlingua import PromptCompressor
p = json.load(open("prompt.json"))
comp = PromptCompressor(model_name="microsoft/llmlingua-2-bert-base-multilingual-cased-meetingbank",
                        use_llmlingua2=True, device_map="cpu")
ctx = "\n\n".join(p["demos"])
t = time.perf_counter()
res = comp.compress_prompt(ctx, rate=0.33, force_tokens=["\n", "?"])
dt = time.perf_counter() - t
for k in ["origin_tokens", "compressed_tokens", "ratio", "rate"]:
    print(k, res[k])
print(f"compress time {dt:.2f} s on 2 CPU threads")
print("----")
print(res["compressed_prompt"])

# Output:
origin_tokens 483
compressed_tokens 191
ratio 2.5x
rate 39.5%
compress time 0.55 s on 2 CPU threads
----
Natalia sold clips to 48 April half May April May?
 sold 48 / 2 24 24 clips May sold 48 + 72 72 clips April May

 Weng earns $ 12 hour babysitting 50 minutes babysitting?
 Weng earns 12 / 60 = $ 0. 2 per minute earned 0. 2 x 50 = $ 10

 Betty saving money new wallet costs $ 100 Betty half money parents $ 15 grandparents twice more money Betty?
 100 / 2 = $ 50 grandparents gave 15 * 2 = $ 30 30 needs 100 - -

 Julie reading 120 - page book 12 pages twice yesterday half?
 12 x 2 24 24 pages total 12 + 36 120 - 84 84 pages left half 84 / 2 = 42 42answer 42
```
*LLMLingua-2 through the library on the four GSM8K demonstrations. force_tokens keeps every newline and question mark; force_reserve_digit=True would also keep every token containing a digit. The rate is a target, and the result kept 39.5%.*

**Which one when.** LongLLMLingua needs the question and a causal LM pass over every document, so it fits RAG with many retrieved documents and one question. LLMLingua-2 is task-agnostic: one encoder pass labels every word, which is where the speedup quoted above comes from, and suits general prompts, transcripts and logs. For both, protect strings that must survive verbatim (IDs, numbers, code) with `force_tokens` or by leaving them out of the compressed context.

**Quiz:** Why can LLMLingua-2's encoder judge a word better than a causal LM scoring left to right?
A. It sees the words on both sides, so it can tell whether a word is needed by what comes after it
B. It is larger than any causal LM
C. It reads the target LLM's answer first
D. It computes perplexity in bits

*Answer:* A. It sees the words on both sides, so it can tell whether a word is needed by what comes after it. A causal LM only knows the left context: "no" at the end of "Lee and Diaz said no" is scored without knowing it is the decision. A bidirectional encoder, trained on GPT-4's keep or drop labels, uses both sides of each word.

**Quiz:** Your requests have a stable 3,000-token system prompt (served from the provider's prompt cache) followed by 30,000 tokens of retrieved documents that change per question. Where should question-aware compression go?
A. On the whole prompt, system prompt included
B. On the system prompt only, because it is sent on every request
C. Only on the model's output
D. On the retrieved documents only, leaving the cached system prompt untouched

*Answer:* D. On the retrieved documents only, leaving the cached system prompt untouched. The retrieved text is long, mostly irrelevant to any one question, and differs per request anyway, which is what LongLLMLingua targets. Compressing the system prompt per question would change the prefix and lose the discounted cache reads while saving little.

**Quiz:** What is the main design difference between LLMLingua-2 and the original LLMLingua?
A. LLMLingua-2 uses GPT-4 at inference time to rewrite each prompt
B. LLMLingua-2 caches compressed prompts across users
C. LLMLingua-2 classifies each token as preserve or discard with a bidirectional encoder trained on GPT-4-distilled labels, instead of using a causal LM's perplexity
D. LLMLingua-2 only drops whole documents

*Answer:* C. LLMLingua-2 classifies each token as preserve or discard with a bidirectional encoder trained on GPT-4-distilled labels, instead of using a causal LM's perplexity. GPT-4 is used offline to create training labels, not at inference. The small encoder sees context on both sides of each token and is trained directly for the compression objective, which the paper credits for its speed and faithfulness.

## Lesson 9: Other ways to shrink context: RAG compressors and soft compression

Three retrieved passages, 95 tokens, and one question: "In which month is the Larkfield Tulip Festival held?". There are four ways to send less:

1. Delete tokens, as in lessons 6 to 8.
2. **Extract**: keep only the sentences that help.
3. **Abstract**: write a short summary.
4. **Soft compression**: replace the text with a few learned vectors the model reads instead of tokens.

The first three produce text any LLM API accepts. The fourth does not.

**RECOMP** (Xu, Shi and Choi, 2023) trains both text compressors for retrieval-augmented LMs. The extractive one is a dual encoder (two texts embedded separately, scored by inner product), initialized from Contriever and 110M parameters in size. It scores each sentence of the retrieved documents against the input and keeps the top ones, with training labels that mark sentences whose presence makes the target LM produce the right output.

```
# Extractive compression in the style of RECOMP: score each sentence against the question with a
# dual encoder and keep the top ones. Stand-in scorer: all-MiniLM-L6-v2 (RECOMP trains its own,
# initialized from Contriever). Token counts use OpenAI's cl100k_base tokenizer.
import torch, tiktoken
torch.set_num_threads(2)
from sentence_transformers import SentenceTransformer
enc = tiktoken.get_encoding("cl100k_base")
m = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2", device="cpu")
q = "In which month is the Larkfield Tulip Festival held?"
passages = [
    "The Larkfield Tulip Festival is held every April. It started as a weekend event for local growers. Today it draws visitors from across the region.",
    "Tulips need a cold period of several weeks before they bloom. Growers plant the bulbs in autumn. Most varieties flower for one to two weeks.",
    "Larkfield is a small farming town on the river delta. Its main crops are potatoes, berries and flower bulbs. The town hall dates from 1910.",
]
sents = [(i, s.strip() + ".") for i, p in enumerate(passages) for s in p.split(".") if s.strip()]
qv = m.encode([q], normalize_embeddings=True)
sv = m.encode([s for _, s in sents], normalize_embeddings=True)
scores = (sv @ qv.T).ravel()
for (i, s), sc in sorted(zip(sents, scores), key=lambda x: -x[1]):
    print(f"{sc:.3f}  P{i+1}  {s}")
full = "\n".join(passages)
top1 = sents[int(scores.argmax())][1]
print("tokens: question", len(enc.encode(q)), "| all passages", len(enc.encode(full)),
      "| top sentence", len(enc.encode(top1)))
```
*Extractive compression with a stand-in scorer. The passages and town are invented for the example.*

```
0.935  P1  The Larkfield Tulip Festival is held every April.
0.532  P3  Larkfield is a small farming town on the river delta.
0.443  P2  Tulips need a cold period of several weeks before they bloom.
0.289  P1  It started as a weekend event for local growers.
0.281  P2  Most varieties flower for one to two weeks.
0.242  P2  Growers plant the bulbs in autumn.
0.210  P3  Its main crops are potatoes, berries and flower bulbs.
0.194  P1  Today it draws visitors from across the region.
0.073  P3  The town hall dates from 1910.
tokens: question 13 | all passages 95 | top sentence 12
```
*Output: similarity, source passage, sentence.*

The top sentence alone answers the question: 95 tokens of passages become 12, about 13%. The runner-up (0.532) is about the town, not the festival, a reminder that a generic embedding model is not RECOMP's trained scorer.

RECOMP's abstractive compressor is a T5-large encoder-decoder (775M parameters) distilled from query-focused summaries written by GPT-3.5, filtered by whether they help the target LM. It can output an empty string when the documents do not help, which the paper calls **selective augmentation**: in its language-modeling experiments the compressor prepended summaries to only 33% of examples.

**Animation: RECOMP on Natural Questions with Flan-UL2 20B (Table 2)**
1. Evidence tokens in the prompt: 660 for five full documents, 37 for the extractive compressor (one sentence), 36 for the abstractive one, 0 without retrieval.
2. Exact match: 39.39 with all five documents, 36.57 extractive, 37.04 abstractive, 21.99 with no retrieval. About 5% of the tokens for a loss of 2 to 3 points.

**Gist tokens** (Mu, Li and Goodman, 2023) compress an instruction into the activations of a few special tokens. During instruction fine-tuning, $k$ copies of a new gist token are inserted after the prompt and the attention mask is changed so that later tokens cannot attend to the prompt, only to the gist tokens. The model must therefore pack the prompt into them. On LLaMA-7B and FLAN-T5-XXL the paper reports up to 26x prompt compression and up to 40% fewer FLOPs, and the gist activations can be cached and reused.

The **In-context Autoencoder** (ICAE; Ge et al., 2024) compresses a long context into a few **memory slots**. A LoRA-adapted copy of the LLM reads the context plus memory tokens and outputs slot vectors; the unchanged LLM then conditions on the slots instead of the text. It is pretrained to reconstruct the original text from the slots and to continue it, then fine-tuned on instructions, adding about 1% parameters and reaching 4x compression on Llama.

**Animation: Four ways to shrink a context**
1. All four start from the same long context: retrieved documents, demonstrations or a long instruction.
2. Deleting tokens and extracting sentences both keep the original words, so the output is checkable against the source, and any API accepts it.
3. An abstractive summary is new text: compact and readable, but it can drop or invent facts, so faithfulness must be checked.
4. Soft compression outputs vectors, not tokens. Only a model trained to read them, with weights you control, can use them; a closed API cannot accept them.

Choosing, by what you need:

- **API-only target model**: token deletion, extraction or abstraction. Soft compression needs the weights; RECOMP's authors list this transfer to other LMs as an advantage of textual summaries over soft prompts.
- **Readable for audits**: extraction (original sentences), then abstraction. Deleted-token text is hard to read.
- **Exact strings (IDs, code, numbers)**: extraction keeps whole sentences intact; deletion and summaries can corrupt them unless protected.
- **Prefix-cache friendly**: none of these is, if it runs per question. Compress the per-request part, after the stable prefix, as lesson 8's quiz showed.

> **warn:** A summary can be wrong in ways deletion cannot: it may state something no document says. RECOMP's hand check found its own summaries less faithful than GPT-3.5's (80% versus 90% fully faithful on 30 sampled NQ summaries), and the paper notes LLMs hallucinate more when synthesizing several documents. If answers must be traceable to sources, prefer extraction.

**Quiz:** You only have API access to the target model. Which compression families can you use?
A. Only soft compression, since it gives the highest ratio
B. None; compression requires the target model's weights
C. Gist tokens, if you send them as text
D. Token deletion, extractive and abstractive compressors, because they all output text

*Answer:* D. Token deletion, extractive and abstractive compressors, because they all output text. Deletion, extraction and summaries produce ordinary text, scored or written by a separate small model you run yourself. Gist tokens and ICAE memory slots are vectors inside a specific model, so they need its weights and fine-tuning.

**Quiz:** RECOMP's abstractive compressor sometimes returns an empty string. When is that the right output?
A. When the prompt is longer than 512 tokens
B. When the retrieved documents do not help the target LM answer, so adding them would only cost tokens or mislead
C. When the question has no numbers
D. Never; it is a failure mode

*Answer:* B. When the retrieved documents do not help the target LM answer, so adding them would only cost tokens or mislead. Selective augmentation: training targets were empty when no summary improved the target LM's output, so the compressor learns to add nothing when retrieval is unhelpful. That saves all evidence tokens and avoids distracting the model.

## Sources

- [GPTCache (zilliztech/GPTCache) README](https://github.com/zilliztech/GPTCache)
- [RedisVL docs: Cache LLM Responses (SemanticCache)](https://docs.redisvl.com/en/latest/user_guide/03_llmcache.html)
- [vCache: Verified Semantic Prompt Caching (arXiv 2502.03771)](https://arxiv.org/abs/2502.03771)
- [MeanCache: User-Centric Semantic Caching for LLM Web Services (arXiv 2403.02694)](https://arxiv.org/abs/2403.02694)
- [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI: Prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Li et al.: Compressing Context to Enhance Inference Efficiency of LLMs (Selective Context, arXiv 2310.06201)](https://arxiv.org/abs/2310.06201)
- [Jiang et al.: LLMLingua (arXiv 2310.05736)](https://arxiv.org/abs/2310.05736)
- [Jiang et al.: LongLLMLingua (arXiv 2310.06839)](https://arxiv.org/abs/2310.06839)
- [Pan et al.: LLMLingua-2 (arXiv 2403.12968)](https://arxiv.org/abs/2403.12968)
- [Chen, Zaharia, Zou: FrugalGPT (arXiv 2305.05176)](https://arxiv.org/abs/2305.05176)
- [vCache implementation (vcache-project/vCache)](https://github.com/vcache-project/vCache)
- [Wang et al.: GLUE benchmark, including QQP (arXiv 1804.07461)](https://arxiv.org/abs/1804.07461)
- [GLUE on Hugging Face (nyu-mll/glue, qqp split)](https://huggingface.co/datasets/nyu-mll/glue)
- [Zhang, Baldridge, He: PAWS (arXiv 1904.01130)](https://arxiv.org/abs/1904.01130)
- [sentence-transformers/all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [cross-encoder/quora-distilroberta-base model card](https://huggingface.co/cross-encoder/quora-distilroberta-base)
- [Yao et al.: CacheBlend (arXiv 2405.16444)](https://arxiv.org/abs/2405.16444)
- [microsoft/LLMLingua repository (llmlingua library)](https://github.com/microsoft/LLMLingua)
- [LLMLingua-2 BERT-base MeetingBank model card](https://huggingface.co/microsoft/llmlingua-2-bert-base-multilingual-cased-meetingbank)
- [Xu, Shi, Choi: RECOMP (arXiv 2310.04408)](https://arxiv.org/abs/2310.04408)
- [Mu, Li, Goodman: Learning to Compress Prompts with Gist Tokens (arXiv 2304.08467)](https://arxiv.org/abs/2304.08467)
- [Ge et al.: In-context Autoencoder (arXiv 2307.06945)](https://arxiv.org/abs/2307.06945)
