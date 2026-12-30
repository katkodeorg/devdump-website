# Query rewriting and decomposition

Turn vague, misspelled, conversational or multi-hop questions into queries a retriever can answer: noisy-channel correction, standalone rewrites and how to evaluate them, Self-Ask, IRCoT, and their latency bill.

Search and retrieval · Core · 8 lessons · about 112 minutes · https://devdump.katkode.com/courses/query-rewriting

Why it matters: Modern rewriting prompts an LLM for rewritten queries.

Prerequisites: [LLM prompting and structured output: from prompts to masked logits](https://devdump.katkode.com/courses/llm-prompting-structured-output.md)

## What you will learn

- Explain why a raw chat turn or multi-hop question retrieves the wrong documents, using BM25 scores on a toy corpus
- Compute a noisy-channel spelling correction and explain when a farther but more common word should win
- Write a rewriter prompt that turns a follow-up into a faithful standalone query
- Explain how Rewrite-Retrieve-Read trains a small rewriter with reader feedback and when it beats a prompted LLM
- Evaluate a rewriter with retrieval metrics and explain why matching human rewrites is not the right objective
- Decompose a multi-hop question into sequential sub-queries with Self-Ask or IRCoT and run independent ones in parallel
- Estimate the latency and cost of extra LLM calls and choose guardrails such as complexity routing, small models and fallbacks

## Lesson 1: Why the query the user typed is rarely the query to send

A **retriever** is the part of a search or chat system that finds documents for a query. Two kinds recur in this course: **BM25**, a keyword-matching score that lesson 3 computes step by step, and a **vector index**, which stores an embedding (a list of numbers that encodes meaning) for each document and returns the documents whose embeddings lie closest to the query's. In **retrieval-augmented generation** (RAG), the retrieved passages are pasted into the prompt of an LLM, called the **reader**, which writes the answer from them.

A retriever, whether BM25 or a vector index, sees exactly one thing: the query string you hand it. It cannot know that `it` means Raft (a consensus algorithm: the way a cluster of servers agrees on one shared log of updates by electing a leader), that `cheep flihgts` means cheap flights, or that a question secretly needs three facts from three different documents. If the right words are not in the query, and neither is the meaning that identifies the right document, index tuning can only partly make up for it.

**Query rewriting** transforms the raw input into a better query for the retriever. **Query decomposition** splits one request into several sub-queries that are retrieved (and often answered) separately. Both sit between the user and the retriever.

Search engines did query rewriting long before LLMs, under the name **query understanding**. Three classic steps:

- **Spelling correction**: map `carot` to `carrot`. Nearness is measured by **edit distance**; the usual one, Levenshtein distance (defined by Vladimir Levenshtein in 1965), counts the fewest single-character insertions, deletions and substitutions that turn one word into the other. It has no swap, so swapping two neighboring letters costs 2.
- **Segmentation**: group terms into units that belong together, such as `new york` as one place rather than two words.
- **Intent classification**: decide what kind of need the query expresses. The Manning, Raghavan and Schutze IR book describes web queries as *informational* (learn about a topic), *navigational* (reach one specific site) or *transactional* (buy, download, book).

**Animation: A classic query understanding pipeline on one query**
1. The user types a query with two typos. Sent as is, a keyword retriever looks for the literal tokens cheep and flihgts, which few documents contain.
2. Spelling correction picks, for each misspelled word, the nearest correctly spelled word. cheep to cheap is 1 edit; flihgts to flights is 2 (Levenshtein has no swap edit).
3. Segmentation groups terms: new york is one place, so a phrase match on it is better than matching new and york anywhere in a page.
4. Intent classification labels the query transactional (the user wants to book something), so the engine can favor pages with booking forms. Only now does the cleaned query reach the retriever.

Spelling correction shows the general shape of every rewriter: generate candidates, then choose. The IR book states two principles: among alternative correct spellings, choose the **nearest** one (for example by edit distance), and when candidates tie, choose the **more common** one, either by frequency in the collection or by how often other users typed it as a query. For `grnt`, both `grant` and `grunt` are 1 edit away, so frequency breaks the tie. Lesson 2 shows the probability model these two rules approximate, and when it overrides them.

**Animation: Candidates for the typo grnt**
1. Generate candidates from the dictionary and compute the Levenshtein distance from grnt to each one.
2. Principle 1, nearest wins: only grant and grunt are 1 edit away, so the rest drop out.
3. Principle 2, more common wins a tie. If query logs show grant typed far more often than grunt, the engine rewrites grnt to grant (or asks: did you mean grant?).

Isolated-term correction has a blind spot the IR book points out: in `flew form Heathrow` every word is spelled correctly, so a per-word checker changes nothing. Fixing it needs *context*: enumerate corrections of each word and keep combinations that are frequent as pairs, such as `flew from`. That need for context is exactly what rewriters built on LLMs supply: they read the whole query, and in a chat, the whole conversation.

Keep three related operations apart, because they fail differently:

- **Expansion** *adds* terms or text to the query (synonyms; RM3 (relevance model 3), which adds frequent terms from the top documents of a first search; query2doc, which appends a passage an LLM wrote about the query; HyDE, hypothetical document embeddings, which searches with the embedding of an answer an LLM made up). It is covered in the separate query expansion course.
- **Rewriting** *replaces* the query with a better one: fixes, resolves references, rephrases into the corpus vocabulary (the words the document collection, or corpus, actually uses).
- **Decomposition** *splits* the query into several sub-queries, each retrieved on its own.

Turning constraints such as a price or a date into structured filters is a separate job, taught in *LLM query parsing: natural language to structured filters*.

> **key:** The retriever only sees what you send it. Rewriting changes *which* query is sent; decomposition changes *how many* queries are sent and in what order. Both are bets that a better query beats a better index.

**Quiz:** A user searches `flew form Heathrow`. Your spelling corrector checks each word against a dictionary. What happens?
A. It rewrites form to from, because form is 2 edits from from
B. Nothing changes, because every word is a correctly spelled dictionary word
C. It rewrites Heathrow, because proper nouns are not in the dictionary
D. It asks did you mean, because the query returns zero results

*Answer:* B. Nothing changes, because every word is a correctly spelled dictionary word. An isolated-term corrector only fires on words that are not in the dictionary. form is a real word, so it is left alone. Catching it needs context-sensitive correction, which scores combinations such as flew from by how often they occur together.

**Quiz:** Which transformation is decomposition rather than rewriting or expansion?
A. Turning `how does it fail` into `how does Raft handle leader failure`
B. Appending `automobile` to a query that says `car`
C. Turning `compare Raft and Paxos leader election` into one query about Raft and one about Paxos
D. Correcting `recieve` to `receive`

*Answer:* C. Turning `compare Raft and Paxos leader election` into one query about Raft and one about Paxos. Decomposition produces several sub-queries that are retrieved separately. Resolving it to Raft and fixing a typo are rewrites (one query in, one query out); appending a synonym is expansion.

## Lesson 2: Rewriting from data: noisy-channel spelling and context

Lesson 1 corrected spelling with two rules: choose the nearest dictionary word, and break ties by frequency. Try them on `adres`. One edit away sit `acres` (the c became a d) and `adores` (the o was dropped); `address` is two edits away, because both doubled letters were dropped. The rules pick `acres`, yet someone typing `adres` into a shop or a mail form almost surely meant `address`. Peter Norvig uses this exact example to show where the rules fail.

What the rules miss is that some typing mistakes are far more likely than others. This lesson replaces the two rules with the probability model they approximate, then adds context, which is what fixes `flew form Heathrow`.

Kernighan, Church and Gale (AT&T Bell Laboratories, 1990) described spelling correction as a **noisy channel**. The typist knows the word they want, call it $c$ for correction; noise is added on the way to the keyboard, and we observe the typo $t$. To undo the noise, pick the $c$ that is most probable given what we saw. Bayes' rule says $P(c \mid t) = P(c)\,P(t \mid c) / P(t)$. The denominator $P(t)$ is the same for every candidate, so it can be dropped when we only want the best one.

$$
\hat{c} = \arg\max_{c \in C(t)} \; P(c)\,P(t \mid c)
$$
*Choose, among the candidate words C(t), the one with the largest product of P(c), how common the word is, and P(t given c), how likely a person who meant c is to type t.*

Norvig's essay *How to Write a Spelling Corrector* names the four parts:

- **Candidate model** $C(t)$: the words to consider. Norvig generates every string one edit away (for a word of length n that is n deletions, n minus 1 transpositions, 26n replacements and 26(n+1) insertions, 54n + 25 strings in all, a few of them duplicates, 241 for `grnt`) and keeps those that are real words, then does the same at two edits.
- **Language model** $P(c)$: how often the word occurs. Kernighan, Church and Gale estimated it as (freq(c) + 0.5)/N over N = 44 million words of 1988 AP newswire; a search engine uses how often users typed the word in queries.
- **Error model** $P(t \mid c)$: the probability of the typo given the intended word.
- **Selection**: take the argmax.

Norvig's first version uses what the essay calls a trivial, flawed error model: every known word one edit away beats every word two edits away, and $P(c)$ only ranks words at the same distance. That is exactly lesson 1's pair of rules. With a word list built from big.txt, about a million words of text with 32,192 distinct words, it corrected 75% of Norvig's development set and 68% of the final test set.

A better error model gives each kind of edit its own probability. Norvig suggests lower costs for doubling letters and for one vowel replacing another, and says it is better still to gather data. Kernighan, Church and Gale did that: they counted deletions, insertions, substitutions and reversals (swaps of two neighboring letters) for every pair of characters in four **confusion matrices** learned from typos in the AP newswire.

```
ROWS = ["qwertyuiop", "asdfghjkl", "zxcvbnm"]
KEY = {ch: (r, c + 0.5 * r) for r, row in enumerate(ROWS) for c, ch in enumerate(row)}
def near(a, b): return a != b and all(abs(u - v) <= 1 for u, v in zip(KEY[a], KEY[b]))

def p_del(c, prev):            # intended letter c was left out (made-up rates)
    return 0.02 if c == prev else 0.01 if c in "aeiou" else 0.0001
def p_sub(c, t): return 0.002 if near(c, t) else 0.0001
P_INS, P_SWAP = 0.0001, 0.005

def p_typed(t, c):             # P(t | c): most likely edit path from c to t
    P = [[0.0] * (len(t) + 1) for _ in range(len(c) + 1)]
    P[0][0] = 1.0
    for i in range(len(c) + 1):
        for j in range(len(t) + 1):
            best = P[i][j]
            if i and j:
                best = max(best, P[i-1][j-1] * (1 if c[i-1] == t[j-1] else p_sub(c[i-1], t[j-1])))
            if i: best = max(best, P[i-1][j] * p_del(c[i-1], c[i-2] if i > 1 else ""))
            if j: best = max(best, P[i][j-1] * P_INS)
            if i > 1 and j > 1 and c[i-1] == t[j-2] and c[i-2] == t[j-1]:
                best = max(best, P[i-2][j-2] * P_SWAP)
            P[i][j] = best
    return P[-1][-1]

COUNTS = {"grant": 50, "grunt": 5, "great": 800, "giant": 60, "grin": 10,
          "address": 400, "acres": 30, "adores": 2}   # made-up, per million
for t in ["grnt", "adres"]:
    score = {c: n * p_typed(t, c) for c, n in COUNTS.items()}
    top = sorted(score, key=score.get, reverse=True)[:3]
    print(t, [(c, f"{p_typed(t, c):.0e}", f"{score[c]:.2g}") for c in top])
```
*A noisy-channel corrector with made-up counts and error rates. p_typed finds the most likely edit path by dynamic programming, like edit distance but multiplying probabilities instead of adding costs, and it allows a swap edit, which plain Levenshtein lacks.*

Running it prints:

```
grnt [('grant', '1e-02', '0.5'), ('grunt', '1e-02', '0.05'), ('great', '1e-06', '0.0008')]
adres [('address', '4e-04', '0.16'), ('acres', '2e-03', '0.06'), ('adores', '1e-02', '0.02')]
```

Each tuple is the candidate, $P(t \mid c)$ and the product $P(c)\,P(t \mid c)$.

**Animation: Three error models deciding the typo adres**
1. Three candidates with made-up counts per million queries. address is by far the most common word, but it needs two edits; acres and adores need one.
2. Lesson 1's rules (Norvig's first version): any 1-edit word beats any 2-edit word, so address is out before frequency is consulted. Among the rest, acres is more common and wins.
3. A noisy channel with the same probability, 0.001, for every edit. Two edits cost 0.001 squared, so address scores 400 x 1e-6 = 0.0004 against 0.03 for acres. Being 13 times more common is not enough.
4. The weighted error model from the code: dropping a doubled letter costs 0.02, twice, so 4e-4; c to d is a neighboring-key slip, 0.002; dropping a vowel, 0.01. Now address scores 0.16 and wins over acres at 0.06.

**Predict:** With the same code and counts, `grnt` has candidates grant (50 per million), grunt (5) and great (800). great is 16 times more common than grant. Which one wins?

*Answer:* **grant**, with 50 x 0.01 = 0.5. grunt has the same error probability (a dropped vowel) but a tenth of the count, 0.05. great needs two unlikely edits (a dropped vowel and a substitution of n for e or a, keys that are not neighbors), so its error probability is 1e-6 and its score 0.0008. Frequency only wins when the error model says the mistake is plausible.

Real error models give surprising answers too. For the typo `acress`, Kernighan, Church and Gale's program proposed six words and normalized the scores into probabilities: acres 45% (reached by two different single edits, 21% and 23%), actress 37%, across 18%, and access, caress and cress at 0%. The sentence was about a "stellar and versatile acress whose combination of sass and glamour", so actress was probably right. The authors note that the program would need a much better prior model to handle this case: the word alone is not enough.

**Animation: Kernighan, Church and Gale's scores for the typo acress**
1. Normalized P(c) P(t given c) from the 1990 paper. The isolated-word model prefers acres; the surrounding sentence (an actress praised for sass and glamour) shows the second choice was correct.

Context enters the same formula through the prior: replace $P(c)$ with $P(c \mid \text{previous word})$, estimated from counts of word pairs (bigrams) in queries or text. This is the context-sensitive correction lesson 1 described for `flew form Heathrow`, where `form` is a real word, so it is a candidate for itself with $P(t \mid c)$ near 1 (the code above uses exactly 1, a simplification), while `from` is one swap away, 0.005.

With made-up counts per million queries of 300 for `form` and 5,000 for `from`, the word alone scores 300 x 1 = 300 for `form` and 5,000 x 0.005 = 25 for `from`: keep `form`. With pair counts of 1 for `flew form` and 2,000 for `flew from`, the scores become 1 and 10: rewrite to `from`.

**Animation: Should form become from? Word prior versus bigram prior**
1. Unigram prior: scores 300 and 25, normalized to 92.3% and 7.7%. The common word form, typed exactly, wins.
2. Bigram prior given flew: scores 1 and 10, normalized to 9.1% and 90.9%. One previous word flips the decision, which is why real correctors score whole phrases.

Query logs feed whole-query rewrites in the same way. Users who type one query and then reformulate it, or who click the same results for two different queries, reveal substitutions such as a misspelling and its fix or two names for one product. Teams mine these pairs offline, score them, and keep only those above a threshold; the course *Query expansion: synonyms, feedback and LLM rewrites* works through reformulation statistics and the click graph in its lesson on where synonym rules come from.

The serving cost is why these methods still handle most frequent queries: the table is computed ahead of time, so a rewrite is a lookup that adds almost nothing to latency, while lesson 8 shows an LLM rewrite costing about 0.5 s.

> **key:** "Nearest, then most common" is a special case of choosing argmax $P(c)\,P(t \mid c)$, with an error model that says one edit is always far likelier than two. Give each edit a realistic probability and condition $P(c)$ on context, and the same formula handles `adres` and `flew form`.

**Quiz:** In a noisy-channel corrector, when can a candidate two edits away beat one that is a single edit away?
A. Never: the candidate model only proposes words at the smallest available distance
B. Only when the two candidates are exactly equally common
C. Whenever the farther word is more common, regardless of the edits involved
D. When its higher P(c), multiplied by the probability of its two edits, exceeds the nearer word's product, for example two dropped double letters versus a rare substitution

*Answer:* D. When its higher P(c), multiplied by the probability of its two edits, exceeds the nearer word's product, for example two dropped double letters versus a rare substitution. The score is P(c) x P(t given c). Two likely edits (0.02 each) on a common word can beat one unlikely edit on a rare word. Frequency alone does not decide it: great is 16 times more common than grant yet loses because its edits are improbable. Norvig's first version, not the noisy channel itself, is what forbids farther candidates.

**Quiz:** Why does the corrector drop P(t), the probability of the typo itself, from Bayes' rule?
A. It is the same for every candidate correction, so it cannot change which one is largest
B. It is always equal to 1 because the typo was observed
C. It is folded into the error model P(t given c)
D. Search engines cannot estimate it from logs

*Answer:* A. It is the same for every candidate correction, so it cannot change which one is largest. P(c given t) = P(c) P(t given c) / P(t). All candidates share the same t, so dividing by P(t) scales every score equally and leaves the argmax unchanged. You need it only if you want calibrated probabilities, as Kernighan, Church and Gale got by normalizing the scores to sum to 1.

## Lesson 3: Conversational rewriting: turning a follow-up into a standalone query

In a chat, users speak the way people do: `What is the Raft consensus algorithm?`, then `How does it elect a leader?`, then `What happens when it fails?` The last turn is perfectly clear to a human who read the conversation and nearly useless to a retriever, which sees the turn alone. `it` could be a disk, a broker, or anything.

Paper citations in this course name the venue, such as EMNLP (Empirical Methods in Natural Language Processing), ACL (the Association for Computational Linguistics) or ICLR (the International Conference on Learning Representations), and often an arXiv number, the ID of the free preprint on arxiv.org. Elgohary, Peskov and Boyd-Graber (EMNLP 2019) named the task **question-in-context rewriting**: rewrite a context-dependent question into a self-contained question with the same answer. Their dataset, **CANARD**, has 40,527 questions built from the QuAC conversational QA dataset.

QuAC (Question Answering in Context) pairs two crowd workers: a student who sees only a Wikipedia article's title, first paragraph and section heading asks questions, and a teacher who sees the section answers with excerpts from it. For CANARD, workers rewrote those questions one at a time so each could be understood without the conversation.

Here is a toy corpus of six one-sentence documents, scored with BM25. They are about systems that must survive failures: Raft and Paxos are both consensus algorithms, RAID (redundant array of independent disks) spreads data over several disks so one disk can fail without losing it, and a Kafka broker is one server in Kafka, a system that stores and streams messages. BM25 is a classic keyword ranking function: a document scores higher the more query words it contains, rare words, those with a high inverse document frequency (IDF), count more than common ones, and repeated words and long documents get diminishing credit. BM stands for best matching, and 25 numbers it in a series of best-match weighting schemes built for the Okapi search system at City University London. Before scoring, a stopword list removes very common words such as what, when and it, and with no stemming (cutting words to a root), fails and fail count as different words.

$$
\text{score}(q,d)=\sum_{t \in q} \text{IDF}(t)\cdot\frac{f_{t,d}\,(k_1+1)}{f_{t,d}+k_1\left(1-b+b\,\frac{|d|}{\text{avgdl}}\right)},\qquad \text{IDF}(t)=\ln\left(1+\frac{N-n_t+0.5}{n_t+0.5}\right)
$$
*BM25 adds one score per query word t. IDF is large when few of the N documents contain the word (n sub t of them). The fraction rewards the word's count f in the document, levels off as f grows, and shrinks for documents longer than average.*

Run it with this toy's numbers. N is 6 documents. Inside the IDF's log is a ratio: documents without the word (N minus n) over documents with it (n), each plus 0.5 so the ratio stays finite even for a word no document contains; adding 1 before taking the log keeps the IDF positive even for a word that appears in most documents (Lucene, the open-source search library, uses this form). `happens` is in 1 of them, so the ratio is (6 minus 1 plus 0.5) over (1 plus 0.5), which is 5.5/1.5, and its IDF is ln(1 + 5.5/1.5) = 1.54; `fails` is in 3, so ln(1 + 3.5/3.5) = ln 2 = 0.69. $k_1 = 1.2$ sets how fast repeats level off (the fraction can never pass $k_1 + 1 = 2.2$), and $b = 0.75$ sets how strongly longer-than-average documents are discounted; both are the usual defaults. For a word that appears once (f = 1) in a document of exactly average length, the length factor is 1 minus b plus b times 1, which is 1, so the fraction is 1 times 2.2 over 1 plus 1.2, which is exactly 1, and the score is just the IDF.

We try three ways to query it for the third turn:

1. **Raw turn**: `What happens when it fails?`
2. **Concatenate history**: all three turns glued together.
3. **Rewrite**: an LLM reads the history and outputs a standalone query; we score an ideal hand-written one, `What does Raft do when the leader fails?`

**Predict:** Before looking: with the raw turn, which document ranks first? After stopwords are removed, the query is just `happens fails`.

*Answer:* **d3, the RAID disk document**, with score 2.15. It is the only document containing both `happens` and `fails`. The Raft document that answers the question (d2) scores only 0.63, because the word that identifies the topic, Raft, is not in the query at all.

**Animation: BM25 scores for the third turn, three ways**
1. Raw turn `happens fails`: the disk document wins (2.15). The correct answer d2 gets 0.63 from the shared word fails, no more than the Kafka document (0.67).
2. Concatenating all turns adds raft, leader, consensus and elect, but keeps happens and fails. The disk document still wins (2.15) and Paxos jumps to second (1.77) on the word consensus from turn 1.
3. The rewrite `raft leader fails` keeps only what the current turn needs. d2 now ranks first (1.67), the only document containing all three terms.

Concatenation is the tempting shortcut and it fails in both directions. Old turns drag in stale topics (consensus pulls in Paxos), and the current turn's vague words still dominate. A rewrite does what a human does: it resolves pronouns such as `it` to the right entity, fills in ellipsis (words left out because the conversation supplies them, as in `And Paxos?`), drops what is no longer relevant, and keeps the current question's focus. Simplified: this is a six-document toy; dense retrievers (the vector-index kind from lesson 1, which compare embeddings instead of words) suffer the same way because the embedding of `What happens when it fails?` encodes no topic.

**Animation: Where the rewriter sits in a chat RAG turn**
1. The user sends turn 3. The app holds the chat history (turns 1 and 2 and the answers given).
2. The app sends the history plus the new turn to a rewriter. This is an extra LLM call that blocks everything after it.
3. Only the standalone query goes to the retriever. The retriever never needs to see the chat.
4. The reader gets the passages plus the conversation, so its answer can still refer back to earlier turns naturally.

```
SYSTEM: You rewrite the user's latest message into a standalone
search query. Resolve pronouns and ellipsis using the conversation.
Keep the user's intent; do not add facts or answer the question.
If the message is already standalone, return it unchanged.
Return JSON: {"query": string}

<history>
user: What is the Raft consensus algorithm?
assistant: Raft is a consensus algorithm for replicated logs ...
user: How does it elect a leader?
assistant: Followers that time out become candidates ...
</history>
<message>What happens when it fails?</message>
```
*A rewriter prompt. It uses the prerequisite course's tools: delimited inputs, an explicit rule set, and a schema so the app can parse the result.*

Run on a real model (qwen3:8b through Ollama, temperature 0, JSON output) with the same history, the prompt gives:

```
What happens when it fails?        {"query": "What happens when Raft fails?"}
How does Paxos reach consensus?    {"query": "How does Paxos reach consensus?"}
How do I rebuild a RAID array after a disk fails?
                                   {"query": "How do I rebuild a RAID array after a disk fails?"}
```

The follow-up is resolved, a turn that is already standalone comes back unchanged, and the topic switch to RAID is not dragged back to Raft. The size of the model matters: Qwen2.5-0.5B-Instruct given the same prompt never rewrote: it answered the Paxos turn and, for the other two, repeated a line of the history. This real rewrite differs from the one scored in the bars above: it keeps the word `happens`, and lesson 5 measures what that costs in retrieval.

How much does resolution matter? The first Conversational Assistance Track (CAsT 2019) of TREC, the Text Retrieval Conference that the US National Institute of Standards and Technology runs to compare search systems on shared tasks, gave 80 information-seeking dialogues over a corpus of about 38 million passages. Its overview reports that leading systems used generative query rewriting based on GPT-2, OpenAI's 2019 language model, and that runs (a run is one system's submitted rankings for every query) using *manually* resolved utterances (user turns) were 35% better (relative) than the best automatic system. Turning the turn into the right query is a large share of what makes conversational search hard.

> **warn:** Misconception: the rewriter should make the query richer. Its job is to make it *standalone and faithful*. A rewriter that adds guessed facts (say, "when the leader fails during a network partition") can steer retrieval toward documents the user never asked about. Instruct it not to answer, and to return the message unchanged when it is already standalone.

**Quiz:** Your chat RAG app concatenates the last five turns into the retrieval query. Users report that after they switch topic, answers keep citing documents about the old topic. What is the best fix?
A. Increase the number of retrieved passages so the new topic also appears
B. Rewrite the latest turn into a standalone query using the history, and retrieve with that alone
C. Concatenate only the last two turns instead of five
D. Embed each turn separately and average the vectors

*Answer:* B. Rewrite the latest turn into a standalone query using the history, and retrieve with that alone. Concatenation (with any window) and averaging both keep old-topic words in the query. A rewriter reads the history to resolve references but outputs only what the current turn needs, so a topic switch produces a query about the new topic.

**Quiz:** In the toy, why did concatenating all three turns still rank the RAID disk document first?
A. Because BM25 ignores words from earlier turns
B. Because the disk document is the longest
C. Because concatenation removes the word raft
D. Because the concatenated query still contains happens and fails, which together match only the disk document

*Answer:* D. Because the concatenated query still contains happens and fails, which together match only the disk document. Concatenation keeps every word of the current turn. happens appears only in d3, so it has a high IDF, and d3 matches both happens and fails. Adding raft and leader helps d2 but not enough to overtake it.

## Lesson 4: Rewrite-Retrieve-Read: training a rewriter on the reader's feedback

Ma et al. (EMNLP 2023, arXiv 2305.14283) generalized rewriting beyond chat. The standard RAG pipeline is **retrieve-then-read**: send the question to the retriever, then give the passages to a frozen LLM reader (frozen means its weights are never updated; you only call it). They add a step in front: **Rewrite-Retrieve-Read**. Their argument is that a gap exists between the input text and the knowledge that actually needs to be retrieved, so the question itself is often a poor search query.

**Animation: Rewrite-Retrieve-Read with a trainable rewriter**
1. Inference: a rewriter turns the question into a search query, Bing returns snippets, and a frozen reader (ChatGPT, or Vicuna-13B, an open chat model with 13 billion parameters fine-tuned from Meta's LLaMA model) answers from them.
2. Simplest variant: the rewriter is just a prompted frozen LLM. The paper's prompt asks it to think step by step and provide search engine queries for the knowledge it needs.
3. Trainable variant, step 1 (warm-up): a frozen LLM rewrites the training questions; rewrites that led the reader to the correct answer become supervised data for a small T5-large rewriter (770M parameters; T5 is Google's Text-to-Text Transfer Transformer).
4. Step 2 (reinforcement learning): the reader's answer is scored against the gold (stored reference) answer, and that reward updates the rewriter with PPO (a standard RL policy-gradient algorithm). Retriever and reader stay frozen; only the rewriter learns.

Some reinforcement learning (RL) vocabulary for that last step. The **policy** is the model being trained to act, here the rewriter; its action is the query it writes, and the **reward** is a number scoring the outcome. A policy-gradient method nudges the weights so that queries which earned above-average reward become more likely and the rest less likely. **Proximal policy optimization (PPO)**, from Schulman et al. (2017), is the common version: proximal means nearby, because it clips each update so the new policy cannot move far from the one that produced the samples, which keeps training stable.

The task is open-domain question answering: questions about anything, with the evidence found in a large collection rather than handed over. The reward compares the reader's answer with the **gold answer** stored with each training question. **Exact match** (EM) is 1 if the two strings are identical after light normalization (lowercase, no punctuation or articles), else 0. **F1** gives partial credit for word overlap: precision P is the share of the answer's words found in the gold answer, recall R the share of gold words found in the answer, and F1 = 2PR/(P+R). If the gold answer is Port Avery and the reader says Avery, P = 1, R = 0.5, F1 = 0.67 and EM = 0.

$$
R_{lm} = EM + \lambda_f F_1 + \lambda_h \, Hit, \qquad Hit = \begin{cases} 1 & \text{answer in retrieved text} \\ -1 & \text{otherwise} \end{cases}
$$
*The reward is exact match, plus lambda f times F1, plus lambda h times Hit, where Hit is +1 if the retrieved text contains the answer and -1 otherwise; the lambdas are weights. A KL penalty keeps the policy close to the warm-up model.*

The KL penalty uses the Kullback-Leibler divergence, a measure of how different two probability distributions are: $\text{KL}(p\|q)=\sum_x p(x)\log\frac{p(x)}{q(x)}$, which is 0 when they match and grows as p puts probability where q puts little. Here p is the rewriter's distribution over next tokens and q is the warm-up model's. Subtracting a multiple of it from the reward stops the rewriter from drifting into odd queries that game the reward.

Why train a rewriter at all when an LLM can rewrite? Because the best query for *this* retriever and *this* reader is not obvious, even to a strong model. The reward measures what you actually care about (did the reader answer correctly?) rather than what looks like a good query. The `Hit` term also gives a signal even when the reader fumbles a good passage.

**Predict:** On HotpotQA (a Wikipedia question answering dataset whose multi-hop questions each need facts from two articles), the paper compares answering with no retrieval at all (Direct) against standard retrieve-then-read. Which scores higher?

*Answer:* **Direct wins: 32.36 EM versus 30.47.** Searching with the raw multi-hop question pulled in snippets that distracted the reader more than they helped. Rewriting the query recovers and passes Direct: 32.80 with a prompted LLM rewriter, 34.38 with the trained T5 rewriter.

**Animation: Exact match (%) from Table 2 of Ma et al.**
1. HotpotQA EM with ChatGPT as reader. Plain retrieval hurts; both rewriters beat no retrieval, and the small rewriter trained with reinforcement learning is best.
2. AmbigNQ EM (ambiguous Natural Questions: questions from real Google searches, many with more than one valid reading). Here plain retrieval already helps, and rewriting adds more: 45.80 to 47.80 with the trained rewriter.
3. PopQA EM (14,000 questions about entities whose popularity is measured by Wikipedia page views, many little known). Rewriting helps again, but the trained rewriter (45.72) is slightly below the prompted LLM rewriter (46.00). Training is not a guaranteed win.

> **tip:** A practical reading of the paper: start with a prompted LLM rewriter (no training needed). Consider a small trained rewriter when the extra call's cost or latency matters and you have question and answer pairs to compute a reward from.

**Quiz:** In Rewrite-Retrieve-Read with RL, which components receive gradient updates?
A. The retriever and the rewriter
B. Only the reader
C. Only the small rewriter; the retriever and reader are frozen
D. All three, end to end

*Answer:* C. Only the small rewriter; the retriever and reader are frozen. The retriever (web search) and the reader (a frozen LLM, used as a black box) are frozen. The design point is that a small trainable module in front adapts the query to them, using the reader's answer quality as the reward.

**Quiz:** Why does the reward include a Hit term (+1 if the answer string appears in the retrieved text, -1 otherwise) besides EM and F1?
A. It directly rewards retrieving useful evidence, even when the reader fails to use it
B. It replaces the KL penalty
C. It makes the reward differentiable
D. It penalizes long queries

*Answer:* A. It directly rewards retrieving useful evidence, even when the reader fails to use it. EM and F1 depend on the reader as well as the query. Hit isolates the rewriter's own job, getting the answer into the retrieved context, so a good query is rewarded even if the frozen reader misreads the passage.

## Lesson 5: Measuring and training a conversational rewriter

Lesson 3 reported a sobering number: at TREC CAsT 2019, runs using manually resolved turns were 35% better than the best automatic system. To close that gap you first need to measure your own rewriter, and there are two ways.

- **Intrinsic** evaluation compares the rewrite's text with a human rewrite of the same turn, for example with BLEU on CANARD. It needs no retriever, only reference rewrites.
- **Extrinsic** evaluation sends the rewrite to the retriever and scores the ranking against relevance labels, for example with recall@k or NDCG@3. It measures what you actually care about, but needs judged documents.

Two metrics in one line each. **BLEU** counts the 1- to 4-word sequences of a candidate that also occur in the reference, combines the four precisions with a geometric mean, and multiplies by a brevity penalty for candidates shorter than the reference; it is scaled 0 to 100. A single sentence needs smoothing, here add one to both the matched and the total 2- to 4-gram counts, or one missing 4-gram makes the score 0. The course *Evaluating generated text: metrics, LLM judges and human preference* covers BLEU fully.

**NDCG@3** rewards relevant documents in the top 3, discounting rank r by $1/\log_2(r+1)$ and dividing by the best possible score; with one relevant document it is 1 at rank 1, 0.63 at rank 2, 0.5 at rank 3. The CAsT 2019 overview used mean NDCG@3 as its main metric. **Recall@k** is the share of relevant documents found in the top k, and **MRR** (mean reciprocal rank) averages 1/rank of the first relevant document. *Ranking metrics: precision@k, recall@k, NDCG, MRR* derives them.

Lesson 3's rewriter prompt, run on a real model, rewrote `What happens when it fails?` to `What happens when Raft fails?`. That is exactly the style CANARD asks of people: Lin et al. (2020) describe the annotators as keeping the question's sentence structure, copying phrases from the conversation and making as few edits as possible. So take it as the human reference, and score three candidate rewrites of the same turn against it and against the six BM25 documents of lesson 3, where only d2 (the Raft leader fails) is relevant.

- A: `What happens when Raft fails?`
- B: `What happens when the Raft leader fails?`
- C: `What does Raft do when the leader fails?`

**Predict:** C shares the fewest words with the reference, so it has the lowest BLEU. Which candidate puts the relevant document d2 highest?

*Answer:* **C**, the one with the lowest BLEU. A and B both keep the word `happens`, which only the RAID disk document d3 contains, so d3 ranks first (2.15) and d2 second. C drops `happens`, keeps raft, leader and fails, and puts d2 first (1.67). Scores, computed by script: A has BLEU 100 and NDCG@3 0.63, B has 37.8 and 0.63, C has 19.6 and 1.00.

**Animation: BLEU against the human rewrite versus NDCG@3 on the toy corpus**
1. Intrinsic: sentence BLEU (add-one smoothed) against the reference What happens when Raft fails? A matches it word for word; C rephrases and scores 19.6.
2. Extrinsic: NDCG@3 x 100 with d2 as the only relevant document. A and B rank d2 second (63); C ranks it first (100). The ordering is reversed.

BLEU rewards copying the user's words, including `happens`, the one word that, in this six-document toy, steers BM25 to the wrong document. Nothing is wrong with the human rewrite as a question for a person; it is simply not the best query for this retriever. Two consequences: a rewriter trained to imitate human rewrites inherits their blind spots, and intrinsic scores can rank rewriters in the opposite order from retrieval. Lin et al. report that on CAsT the raw, unrewritten questions already score 60.41 BLEU against the organizers' rewrites, because a minimal-edit rewrite shares most of its words with the original.

**Animation: Three ways to get a conversational rewriter**
1. Supervised (T5QR, Lin et al. 2020): fine-tune T5 to output the human rewrite, token by token, with a cross-entropy loss. Cheap and strong, but it can only learn what annotators wrote.
2. Retrieval reward (CONQRR, Wu et al. 2022): sample rewrites, retrieve with each, and reward those that rank the right passage first. The reward itself needs no human rewrite, though the main runs start from a supervised model.
3. Prompted aggregation (LLM4CS, Mao et al. 2023): an LLM writes several rewrites and hypothetical answers, a dense encoder embeds them all, and the average vector is the query. No training at all.

**Supervised.** Lin, Yang, Nogueira, Tsai, Wang and Lin (arXiv 2004.01909) concatenate the history and the current question with separator tokens and fine-tune sequence-to-sequence models on CANARD's 31,538 training examples, with the human rewrite as the target. T5-base (220 million parameters) was best: 58.08 BLEU on the CANARD test set, against 59.92 for human performance as measured by the CANARD authors, on par with humans when decoding with a beam of 10, and 75.07 BLEU on CAsT without any CAsT training. Later papers call this model **T5QR** and use it as the standard baseline.

**Retrieval reward.** CONQRR (Wu et al., EMNLP 2022, arXiv 2112.08558) starts from the observation that humans are told to make a question unambiguous to a reader outside the conversation, which does not necessarily match what a retriever needs. It trains a T5-base rewriter with **self-critical sequence training**, a policy-gradient method (lesson 4 introduced these) whose baseline is the model's own greedy output: sample several rewrites, and reward each by how much better it retrieves than the greedy rewrite. Running full retrieval at every step is too slow, so the score is 1 if the retriever ranks the right passage first among the passages of the current training batch, else 0. The right passage is found weakly: the one with the highest word-overlap F1 with the answer given in the next turn.

$$
r(q_s,\bar q)=\text{score}(q_s)-\text{score}(\bar q),\qquad \text{score}(q)=\mathbb{1}\big[R(q,P_X,1)=p\big]
$$
*q s is a sampled rewrite and q bar the greedy one. score is 1 when retriever R, searching only the in-batch passages P X, returns the weak gold passage p at rank 1. Samples better than greedy get a positive reward.*

On QReCC, a conversational QA dataset, CONQRR beat T5QR by over 12% with BM25 and 14% with a dense dual-encoder retriever (one that embeds the query and each passage separately and ranks passages by vector similarity), averaged over MRR, recall@10 and recall@100. With the dual encoder its pure-RL version reached MRR 0.418 against 0.361 for T5QR and 0.422 for the human rewrites, and recall@100 of 84.7 against 84.0 for humans.

The paper also shows where human rewrites lose. When the relevant passage comes from a document already used earlier in the conversation, simply searching with the concatenated history beat the human rewrite by 22% (BM25) and 17% (dense). After a topic switch the human rewrite won by 52% and 61%. In 50 cases where CONQRR beat the human rewrite, 70% of its rewrites carried extra correct context from the dialogue.

**Prompted aggregation.** LLM4CS (Mao et al., Findings of EMNLP 2023, arXiv 2303.06573) trains nothing. It prompts gpt-3.5-turbo-16k (temperature 0.7) to write five rewrites, each with a **hypothetical response**, an answer the model imagines, which works like the query2doc and HyDE expansion of the query expansion course. A dense retriever, ANCE (Xiong et al. 2021, a dual encoder trained with hard negatives found by approximate nearest-neighbor search), embeds all ten texts and the query vector is their mean. The paper also tested taking only the most probable rewrite, and taking the rewrite closest to the average (self-consistency); the reported system pairs the mean with a chain-of-thought step, which the authors found the most effective combination, though self-consistency was slightly ahead on CAsT-20 without it. On CAsT-19 it reached NDCG@3 0.515, above the human rewrites (0.461) and T5QR (0.417), with the same ANCE retriever for all three.

**Animation: CAsT-19 retrieval with the same ANCE retriever (Mao et al., Table 2)**
1. NDCG@3. Averaging several LLM rewrites and imagined answers beats searching with the human rewrite.
2. MRR shows the same order: 0.701, 0.740, 0.776. The paper reports LLM4CS above human rewrites on most metrics across CAsT-19 to 21, but not all.

Optimizing for retrieval has a price: the rewrite can drift from what the user asked, the risk lesson 8 warns about. In CONQRR's error analysis of 50 cases where it lost to the human rewrite, 34% of its rewrites added information that misread the request. A cheap automatic check flags rewrites that bring in words the conversation never used; a stronger one asks an LLM judge whether the rewrite has the same meaning as the turn in context (judge design is in *Evaluating generated text*).

```
import math, re   # toy.py: lesson 3's corpus and BM25
STOP = set("a an the is it its what when how does do to of and in on for by with from if after can are be that this which who i".split())
DOCS = {
 "d1": "Raft leader election: candidates request votes after timeouts.",
 "d2": "If the Raft leader fails, followers miss heartbeats and start a new election.",
 "d3": "What happens when a disk fails: RAID rebuilds lost data from parity.",
 "d4": "When a Kafka broker fails, a new partition leader is chosen from replicas.",
 "d5": "Paxos reaches consensus with proposers and acceptors.",
 "d6": "The Raft leader replicates log entries to all followers.",
}
def toks(s): return [w for w in re.findall(r"[a-z0-9]+", s.lower()) if w not in STOP]
D = {k: toks(v) for k, v in DOCS.items()}
AVG = sum(map(len, D.values())) / len(D)
def idf(t):
    n = sum(t in d for d in D.values()); return math.log(1 + (len(D) - n + 0.5) / (n + 0.5))
def rank(q, k1=1.2, b=0.75):
    s = {k: sum(idf(t) * d.count(t) * (k1 + 1) / (d.count(t) + k1 * (1 - b + b * len(d) / AVG))
            for t in set(toks(q)) if t in d) for k, d in D.items()}
    return sorted(s, key=lambda k: (-s[k], k))
def unsupported(rw, hist, turn):   # words the chat lacks
    seen = set(toks(" ".join(hist + [turn])))
    return [w for w in toks(rw) if w not in seen]
if __name__ == "__main__":
    h = ["What is the Raft consensus algorithm?", "How does it elect a leader?"]
    for x in ["", " during a network partition"]:
        print(unsupported(f"What does Raft do when the leader fails{x}?", h, "What happens when it fails?"))

```
*Save as toy.py: lesson 3's six documents, stopword list and BM25 scorer, plus a faithfulness check. Run directly, it prints [] for the faithful rewrite and ['during', 'network', 'partition'] for the one that guessed a partition. Synonyms also trip the check, so route flags to a fallback or a judge.*

```
from toy import rank   # BM25 over the six toy documents

# Labeled set: history, current turn, a rewrite, relevant doc ids
TESTS = [
  (["What is the Raft consensus algorithm?", "How does it elect a leader?"],
   "What happens when it fails?", "What does Raft do when the leader fails?", {"d2"}),
  (["What is the Raft consensus algorithm?"],
   "How does it copy the log to followers?", "How does Raft copy the log to followers?", {"d6"}),
  (["What happens when a Kafka broker fails?"],
   "And in Raft?", "What does Raft do when the leader fails?", {"d2"}),
  (["How does Paxos reach consensus?"],
   "Who proposes values in it?", "Who proposes values in Paxos?", {"d5"}),
]

def recall_at(k, ranked, rel): return len(set(ranked[:k]) & rel) / len(rel)
def mrr(ranked, rel): return next((1 / (i + 1) for i, d in enumerate(ranked) if d in rel), 0)

STRATEGIES = {
  "raw":     lambda hist, turn, rw: turn,
  "concat":  lambda hist, turn, rw: " ".join(hist + [turn]),
  "rewrite": lambda hist, turn, rw: rw,
}
for name, make_query in STRATEGIES.items():
    r1 = r3 = m = 0
    for hist, turn, rw, rel in TESTS:
        ranked = rank(make_query(hist, turn, rw))
        r1 += recall_at(1, ranked, rel); r3 += recall_at(3, ranked, rel); m += mrr(ranked, rel)
    n = len(TESTS)
    print(f"{name:8s} recall@1 {r1/n:.2f}  recall@3 {r3/n:.2f}  MRR {m/n:.2f}")
```
*A minimal extrinsic harness over lesson 3's six documents. Output: raw recall@1 0.25, recall@3 0.75, MRR 0.47; concat 0.50, 1.00, 0.67; rewrite 1.00, 1.00, 1.00. The third test case's rewrite adds leader, a word that conversation never used, so the check would flag it: even a hand-written label can guess. A real set needs hundreds of judged turns.*

> **warn:** Misconception: the best rewriter is the one closest to the human rewrites. Human rewrites are written for a human reader, and BLEU against them rewards copying. Select and train rewriters on retrieval metrics over judged turns, and use text similarity only as a sanity check.

**Quiz:** A team picks the rewriter with the highest BLEU against CANARD-style human rewrites. Why can this choose a worse system for retrieval?
A. BLEU cannot be computed for questions shorter than four words
B. Human rewrites keep the user's vague words with minimal edits, so BLEU rewards copying words such as happens that can mislead the retriever, while a rewrite that rephrases may retrieve better
C. BLEU penalizes any rewrite that mentions an entity from the history
D. Human rewrites are always worse queries than the raw turn

*Answer:* B. Human rewrites keep the user's vague words with minimal edits, so BLEU rewards copying words such as happens that can mislead the retriever, while a rewrite that rephrases may retrieve better. BLEU measures overlap with one reference written for a human reader. In the toy, the exact copy scored BLEU 100 but ranked the relevant document second, while the lowest-BLEU rewrite ranked it first. CONQRR found the same at scale: human rewrites are good but not optimal for retrieval.

**Quiz:** In CONQRR's reward, why is each sampled rewrite scored relative to the model's own greedy rewrite?
A. So that the reward is never negative
B. Because greedy decoding is used for retrieval during training
C. So that only samples that retrieve better than what the model would output at inference get pushed up, and worse ones pushed down
D. Because the retriever cannot score sampled rewrites

*Answer:* C. So that only samples that retrieve better than what the model would output at inference get pushed up, and worse ones pushed down. Self-critical training uses the greedy output, which is what the model produces at inference, as the baseline. A sample that ranks the gold passage first when greedy does not gets reward +1; the reverse gets -1; ties get 0. The reward can be negative, and retrieval is run for both.

## Lesson 6: Decomposition: Self-Ask, least-to-most and sub-query evidence

Some questions cannot be answered by any single document. The question "In which city is the university where the creator of the Orion database studied?" needs three facts: who created Orion, where that person studied, and where that university is. A **multi-hop** question like this chains facts, and the bridge entities (the creator's name, the university) are not in the question at all, so no rewrite of the whole question can mention them unless the model already recalls them from memory.

Toy corpus for this lesson (the facts are invented): d1 says Mira Patel created the Orion database; d2 says Mira Patel earned a degree at Lakeside University; d3 says Lakeside University is in Port Avery. Distractors: d4 is about an *Orion University* in Northgate that offers a database course, d5 describes the Orion database's file format, d6 says Port Avery hosts a database conference. Same BM25 as before, top 3 retrieved.

**Animation: One query versus three sub-queries (BM25 scores, top 3 kept)**
1. Single query: the distractor d4 ranks first (2.77) because it shares city, university, orion and database. The top 3 are d4, d3, d1; the bridge fact d2 (rank 5) is missing.
2. A reader given d4, d3 and d1 sees no link from Mira Patel to any university, and an Orion University in Northgate. Northgate is a plausible wrong answer.
3. Sub-query Q1 `Who created the Orion database?` puts d1 first (2.76). Its answer, Mira Patel, is the bridge entity the next hop needs.
4. Q2 `Which university did Mira Patel attend?` can only be written after Q1 is answered. It puts d2 first (2.67).
5. Q3 `Which city is Lakeside University in?` puts d3 first (2.84): Port Avery. Each hop retrieved its evidence at rank 1, and the chain is complete.

Notice two separate wins. The sub-queries contain **bridge entities** (Mira Patel, Lakeside) that only become known mid-way. And each sub-query is short and focused, so a distractor that overlaps on many generic words (d4) no longer dominates. The cost is sequential: Q2 cannot be written until Q1 is answered.

**Self-Ask** (Press et al., 2022, arXiv 2210.03350) makes this a prompting pattern. Few-shot examples show the model a fixed scaffold: "Are follow up questions needed here: Yes.", then repeated `Follow up:` and `Intermediate answer:` lines, then `So the final answer is:`. Because the scaffold marks exactly where each sub-question ends, a program can stop generation at `Intermediate answer:`, send the follow-up to a search engine, paste the result back in, and let the model continue.

**Animation: The Self-Ask plus search loop on the toy question**
1. The prompt is the few-shot examples plus the new question. Generation stops as soon as the model would write Intermediate answer, so it never answers its own follow-up from memory.
2. The follow-up goes to search, not to the model. The retrieved answer is pasted in as the intermediate answer.
3. Second hop: with Mira Patel now in the prompt, the model can write a follow-up that names Mira Patel.
4. Third hop resolves the city.
5. The model now writes the final line and the loop ends. Total: 4 LLM calls and 3 searches, all strictly sequential.

Does it help? On Bamboogle, 125 two-hop questions the authors wrote by hand so the answers could not be found by pasting the question into a search engine, GPT-3 (davinci-002) scored 17.6% with direct prompting, 46.4% with chain of thought, 57.6% with Self-Ask and 60.0% with Self-Ask plus search. The same paper defines the **compositionality gap**: among questions whose sub-questions the model answers correctly, the fraction it still gets wrong overall. It stayed around 40% across GPT-3 model sizes.

**Animation: Bamboogle accuracy by prompting method**
1. Bamboogle accuracy (%) with davinci-002, judged manually by the authors (Table 1 of Press et al.). Making the sub-questions explicit helps even without search; search adds a little more.

**Least-to-most prompting** (Zhou et al., ICLR 2023) uses the same idea for reasoning in general, in two stages: first prompt the model to *decompose* the problem into simpler subproblems, then *solve them in order*, each answer appended to the context for the next. With 14 exemplars it solved the SCAN compositional generalization benchmark with at least 99% accuracy on every split, versus 16% for chain of thought. SCAN (Lake and Baroni, 2018) asks a model to turn commands such as `jump twice` into action sequences such as `JUMP JUMP`. Its splits hold out combinations, for example the length split tests on commands longer than any seen in training, so it measures compositional generalization: handling new combinations of known parts.

> **tip:** Not every decomposition is sequential. `Compare Raft and Paxos leader election` splits into two *independent* sub-queries that can be retrieved in parallel. Chains (A's answer is needed to ask B) must run in order. Ask the decomposer for the dependency, for example a JSON list where each sub-query names the earlier sub-queries it needs, as below.

A decomposer prompt makes the plan explicit. Asked to return `{"steps": [{"id", "query", "depends_on"}]}` and to write `{q1}` where an earlier answer belongs, qwen3:8b (temperature 0) produced these plans:

```
Compare Raft and Paxos leader election, and who designed Raft?
  q1 What is Raft leader election?
  q2 What is Paxos leader election?   depends_on [q1]
  q3 Who designed Raft?               depends_on [q1]

In which city is the university where the creator of the Orion database studied?
  q1 Who is the creator of the Orion database?   depends_on []
  q2 Where did {q1} study?                       depends_on [q1]
  q3 In which city is the university where {q2} studied?   depends_on [q2]
```

Both plans have real flaws. In the first, q2 and q3 claim to need q1 though neither uses its answer. In the second, q3 puts the university into a slot written for a person.

```
import asyncio, re, time
SLOT = re.compile(r"\{(\w+)\}")

async def run_plan(steps, search, read):
    # Trust the placeholders, not the model's depends_on list.
    todo = {s["id"]: {**s, "deps": set(SLOT.findall(s["query"]))} for s in steps}
    answers, wave, t0 = {}, 0, time.perf_counter()
    while todo:
        ready = [s for s in todo.values() if s["deps"] <= answers.keys()]
        if not ready:
            raise ValueError("cycle or unknown step id")
        wave += 1

        async def one(s):
            q = SLOT.sub(lambda m: answers[m.group(1)], s["query"])
            docs = await search(q)
            return s["id"], q, docs, await read(q, docs)

        for sid, q, docs, ans in await asyncio.gather(*(one(s) for s in ready)):
            answers[sid] = ans
            del todo[sid]
            print(f"wave {wave}  {sid}: {q} -> {docs[0]}: {ans}")
    print(f"{wave} waves, {time.perf_counter() - t0:.1f} s")
    return answers
```
*An executor for such plans. It derives each step's dependencies from the {id} placeholders and ignores the model's depends_on list, runs every ready step concurrently with asyncio.gather, then substitutes the answers into the steps that wait on them.*

Run with stub search and reader calls that each sleep 0.5 s over toy evidence (the Orion facts, lightly reworded, plus three short Raft and Paxos passages), the executor prints:

```
# Raft vs Paxos (the model's plan)
wave 1  q1: What is Raft leader election? -> d7: randomized timeouts
wave 1  q2: What is Paxos leader election? -> d8: one server becomes the distinguished proposer
wave 1  q3: Who designed Raft? -> d9: Diego Ongaro and John Ousterhout
1 waves, 1.0 s
# Orion (this lesson's hand-written sub-queries)
wave 1  q1: Who created the Orion database? -> d1: Mira Patel
wave 2  q2: Which university did Mira Patel attend? -> d2: Lakeside University
wave 3  q3: Which city is Lakeside University in? -> d3: Port Avery
3 waves, 3.0 s
```

Trusting the model's spurious dependencies would have run the Raft plan in 2 waves, 2.0 s. A wrong slot, like the Orion plan's q3, cannot be repaired mechanically: check each slot's answer type, or retry the decomposer.

**Quiz:** Why can no single rewrite of the Orion question reliably retrieve d2 (Mira Patel earned a degree at Lakeside University)?
A. Because BM25 cannot handle long queries
B. Because d2 is too short
C. Because the words that identify d2, Mira Patel, are a bridge entity known only after the first hop
D. Because d2 has the same score as d4

*Answer:* C. Because the words that identify d2, Mira Patel, are a bridge entity known only after the first hop. d2 is about Mira Patel, and the question never mentions Patel. Only after Q1 retrieves d1 does the name exist to put in a query. This is why multi-hop retrieval needs sequential decomposition, not a better single query, when the bridge fact is not in the model's memory.

**Quiz:** Self-Ask stops generation at `Intermediate answer:` before calling search. What would go wrong if it let the model keep generating?
A. The model would write its own intermediate answer from memory, which can be a hallucination the search was meant to replace
B. The prompt would exceed the context window immediately
C. The search engine would receive the final answer instead of the question
D. Nothing; stopping only saves tokens

*Answer:* A. The model would write its own intermediate answer from memory, which can be a hallucination the search was meant to replace. Stopping right before the answer slot is what makes room for retrieved evidence. Without the stop, the model fills the slot itself, and the search result, if added later, conflicts with text the model already conditioned on.

## Lesson 7: Interleave, step back, or fan out: IRCoT, Step-Back and multi-query

Self-Ask decomposes with explicit sub-questions. Three other patterns change the query differently:

- **IRCoT** (interleaving retrieval with chain-of-thought reasoning) retrieves after every reasoning sentence, using the sentence itself as the next query.
- **Step-Back** first asks a more *general* question, then retrieves for both.
- **Multi-query** asks an LLM for several paraphrases and retrieves for all of them in parallel.

**IRCoT** (Trivedi et al., ACL 2023, arXiv 2212.10509) starts from the observation that in multi-step QA, *what to retrieve depends on what has already been derived*. The loop: retrieve K paragraphs with the question; then repeat a reason step (the LLM writes the next chain-of-thought sentence from the question, the paragraphs so far and the previous sentences, and only the first new sentence is kept) and a retrieve step (that sentence is the query for K more paragraphs). It stops when the reasoning contains `answer is:` or after 8 steps, with at most 15 paragraphs collected; a separate reader then answers.

**Animation: IRCoT: each reasoning sentence becomes the next query**
1. Step 0: retrieve with the question itself. On the Orion toy this would bring d4, d3 and d1.
2. Reason: from those paragraphs the model writes one sentence, e.g. The Orion database was created by Mira Patel. Only this first sentence is kept.
3. Retrieve: that sentence is the next query. It contains the bridge entity, so it can pull in d2 about where Mira Patel studied.
4. The loop continues until a sentence contains answer is: (or 8 steps). All collected paragraphs, capped at 15, go to the reader. Unlike Self-Ask, no explicit sub-question is written: the reasoning text is the query.

With GPT-3, IRCoT improved retrieval by up to 21 points and downstream QA by up to 15 points over one-step retrieval on four multi-hop question answering datasets (HotpotQA, 2WikiMultihopQA, MuSiQue and IIRC), and also worked with much smaller Flan-T5 models (T5 fine-tuned on many instruction-following tasks) without extra training.

**Step-Back prompting** (Zheng et al., ICLR 2024, arXiv 2310.06117) goes the other way: instead of narrowing, it abstracts. For "Estella Leopold went to which school between Aug 1954 and Nov 1954?", the step-back question is "What was Estella Leopold's education history?". A broad question retrieves the biography passage that a narrow, date-specific question may miss. In Step-Back plus RAG, passages are retrieved for both the original and the step-back question and both go to the reader. The paper measures this on TimeQA, questions whose answers depend on a time period, using PaLM-2L, the large version of Google's PaLM 2 model.

**Animation: Step-Back on TimeQA**
1. TimeQA accuracy (%) for PaLM-2L in the Step-Back paper. Plain RAG alone lifts 41.5 to 57.4; adding the step-back question to retrieval reaches 68.7, so abstraction adds 11.3 points on top of retrieval.

**Multi-query retrieval** is the simplest fan-out. LangChain (an open-source Python framework for building LLM applications) has a `MultiQueryRetriever` that asks an LLM to generate 3 different versions of the question (its default prompt says the goal is to help overcome the limitations of distance-based similarity search), retrieves for each (concurrently through the async `ainvoke`; the sync `invoke` runs them one after another), and returns the **unique union** of the documents. An `include_original` flag also adds the user's own query. RAG-Fusion (Rackauckas, 2024), whose name joins retrieval-augmented generation with the fusion of result lists, does the same but merges the lists with reciprocal rank fusion, explained next; its evaluation noted that answers sometimes drifted off topic when generated queries were not closely related to the original.

**Reciprocal rank fusion** (Cormack, Clarke and Buettcher, 2009) gives each document the sum of 1/(k + rank) over the lists it appears in, with k = 60 in the original paper. The k keeps first place from counting overwhelmingly more than the places just below it: with k = 0, rank 1 scores 1 and rank 2 only 0.5, while with k = 60 they score 1/61 and 1/62, almost the same, so one outlier list cannot decide the merge alone. The authors fixed 60 in pilot experiments and found it near-optimal, but the choice was not critical. A document ranked 1st in one list and 3rd in another scores 1/61 + 1/63 = 0.032, beating one ranked 1st in a single list (1/61 = 0.016). It uses only ranks, so lists need no comparable scores. Fusion details belong to the RRF and multi-query courses.

```
from langchain_classic.retrievers.multi_query import MultiQueryRetriever

retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(),
    llm=llm,
    include_original=True,   # also search with the user's own words
)
docs = await retriever.ainvoke("how does raft survive leader crashes")
# 1 LLM call makes 3 variants; ainvoke runs the 4 searches
# concurrently (sync invoke runs them one after another);
# the result is the unique union of all returned documents
```
*Multi-query in LangChain (the class lives in the langchain_classic package in current releases). Keeping the original query is a cheap guard against drift.*

> **key:** Pick the pattern by the question's shape: a vague or context-dependent question needs one **rewrite**; a chain of facts needs **sequential decomposition** (Self-Ask, IRCoT); an over-specific question benefits from a **step-back**; a question that could be phrased many ways benefits from **multi-query** fan-out.

**Quiz:** A support bot gets "What did the Pro plan cost after the March 2024 price change?" and the knowledge base has a general Pro plan history article. Which pattern fits best?
A. Step-Back: also retrieve for a broader question such as the Pro plan's pricing history
B. Multi-query with 3 paraphrases of the same narrow question
C. Spelling correction
D. Least-to-most on SCAN

*Answer:* A. Step-Back: also retrieve for a broader question such as the Pro plan's pricing history. The question is narrow and time-specific, while the evidence lives in a general history document. Step-Back adds a broad query that retrieves it, and the reader picks the March 2024 change from it. Paraphrases of the narrow question share its narrowness.

**Quiz:** What is the key difference between IRCoT and Self-Ask?
A. IRCoT trains the retriever; Self-Ask does not
B. IRCoT uses each generated reasoning sentence as the next retrieval query, while Self-Ask writes explicit follow-up questions and inserts search answers
C. Self-Ask retrieves once; IRCoT retrieves once per document
D. They are the same algorithm with different names

*Answer:* B. IRCoT uses each generated reasoning sentence as the next retrieval query, while Self-Ask writes explicit follow-up questions and inserts search answers. Both interleave retrieval with generation and both are prompting-only. Self-Ask sends explicit sub-questions to search and pastes back short answers; IRCoT sends its chain-of-thought sentences to a paragraph retriever and accumulates up to 15 paragraphs for a final reader.

## Lesson 8: Paying for it: latency, cost and when not to rewrite

Every pattern in this course adds LLM calls before the answer can start. The cost model is simple: an LLM call takes roughly a **time to first token (TTFT)**, which is prefill plus queueing, plus **output tokens divided by decoding speed**. **Prefill** is the model reading the whole input prompt in one parallel pass before it can emit anything; queueing is time waiting for the server to start the request. Decoding then produces output tokens one at a time, each needing another pass through the model, which is why output length is divided by a speed. Retrieval is usually fast in comparison. What matters most is how many LLM calls sit *in sequence* on the critical path.

$$
t_{\text{call}} = \text{TTFT} + \frac{n_{\text{out}}}{\text{tokens per second}}
$$
*Simplified model for one LLM call, where n out is the number of output tokens. Assumed here: TTFT 0.3 s, 100 output tokens per second, retrieval 0.05 s, reader answer 150 tokens.*

Plugging in: the reader takes $0.3 + 150/100 = 1.8$ s. A rewrite of about 20 tokens takes $0.3 + 0.2 = 0.5$ s. Generating 3 query variants (about 60 tokens) takes $0.9$ s. One Self-Ask hop (a 25-token follow-up) takes $0.55$ s plus a 0.05 s search. These are illustrative numbers, not benchmarks; measure your own model and serving stack.

**Animation: Time to answer for four pipelines (simplified model)**
1. Baseline: retrieve (0.05 s), then the reader (1.8 s). Total 1.85 s.
2. One rewrite adds a 0.5 s call in front: 2.35 s, 27% slower. It is on the critical path, so nothing can overlap it.
3. Multi-query: one 0.9 s call makes 3 variants; the 3 searches run in parallel, so they cost one retrieval time. Total 2.75 s (+49%). The reader also gets more passages, which raises its input cost.
4. Self-Ask with 3 hops: each hop is an LLM call then a search, and each depends on the last. Total 3.6 s, almost double the baseline. Sequential hops are the expensive shape.

**Animation: Latency grows linearly with sequential hops**
1. Default model: each hop adds TTFT t, plus 25 tokens divided by speed s, plus a 0.05 s search: 0.6 s. Three hops reach 3.6 s versus 1.85 s for baseline RAG.
2. A slow-to-start model (TTFT 0.8 s): every hop pays the TTFT again, so the slope roughly doubles. Sequential decomposition is most sensitive to TTFT.
3. A fast small model for the rewriter or hops (TTFT 0.1 s, 200 tokens/s) makes each hop cost 0.275 s. This is the case for using a small model for rewriting, as Rewrite-Retrieve-Read did with T5.

Cost follows the same shape, but counts tokens instead of seconds. With hypothetical prices of USD 1 per million input tokens and USD 4 per million output tokens, a baseline request (2,000 input tokens of passages and question, 150 output) costs USD 0.0026. A rewrite call with 500 tokens of history and instructions and 20 output tokens adds USD 0.00058, about 22%. Three Self-Ask hops re-send a growing prompt (650, 750 and 850 tokens) and write 75 tokens in total, adding USD 0.00255, nearly doubling the cost, because every hop re-reads everything before it.

> **warn:** Misconception: rewriting is free accuracy. Besides latency and cost, a rewriter can **drift** from the user's intent (RAG-Fusion's evaluation saw off-topic answers from unrelated generated queries) and it is a new failure point (timeouts, malformed output). Keep the original query as a fallback or as one of the queries, and log every rewrite next to the original so you can audit drift.

Guardrails that real systems use:

- **Gate the call.** Skip rewriting for the first turn of a chat, or when the turn has no pronouns or ellipsis; a small classifier can decide whether retrieval or decomposition is needed (Adaptive-RAG, below).
- **Use a small model** for rewriting, and a hop budget (IRCoT capped at 8 steps and 15 paragraphs).
- **Parallelize** independent sub-queries; only true chains must be sequential.
- **Cache** rewrites for repeated queries, and stream the reader's answer so users see tokens early.
- **Evaluate** with and without the rewriter on your own questions, with a harness like lesson 5's: Ma et al. saw plain retrieval *hurt* on HotpotQA, and a trained rewriter lose to a prompted one on PopQA.

**Adaptive-RAG** (Jeong et al., NAACL 2024, arXiv 2403.14403) turns gating into a model. A T5-Large classifier reads the query and predicts one of three labels: A, answer with the LLM alone; B, retrieve once; C, run the multi-step method (IRCoT). Nobody labels queries by hand. A query gets the label of the simplest strategy that answered it correctly, and queries that every strategy failed get B if they come from a single-hop dataset and C if from a multi-hop one. The classifier is far from perfect, 54.52% accurate over the three labels, yet routing still pays.

Apply this lesson's model with a routing mix of 30% no retrieval (reader only, 1.8 s), 60% single-step (1.85 s) and 10% three-hop decomposition (3.6 s), plus an assumed 0.02 s classifier call. The expected time is $0.02 + 0.3 \times 1.8 + 0.6 \times 1.85 + 0.1 \times 3.6 = 2.03$ s, 44% less than running every query through three hops and only 10% more than always retrieving once.

The paper's measurements show the same shape. With FLAN-T5-XL (3B) as the LLM, Adaptive-RAG reached F1 46.94 at 3.60 times the single-step time, against 48.85 at 8.81 times for always multi-step. With GPT-3.5 it matched multi-step accuracy (F1 50.91 versus 50.87) at 1.46 times instead of 3.33.

**Animation: Expected seconds per query: fixed strategy versus routed**
1. This lesson's simplified model. Always decomposing costs 3.6 s per query even though most queries need one retrieval or none.
2. Routing 30% to no retrieval, 60% to one retrieval and 10% to three hops, plus a 0.02 s classifier: 2.03 s on average, while the hard 10% still get full decomposition.

**Quiz:** With the default model (TTFT 0.3 s, 100 tokens/s), you can either run 3 independent sub-queries generated by one call, or a 3-hop Self-Ask chain. Why is the chain slower?
A. The chain retrieves more documents
B. Each hop needs the previous hop's answer, so its LLM calls (each paying TTFT) run one after another instead of being merged into one call
C. Self-Ask uses a larger model by definition
D. Parallel queries skip the reader

*Answer:* B. Each hop needs the previous hop's answer, so its LLM calls (each paying TTFT) run one after another instead of being merged into one call. Independent sub-queries come out of a single generation call and are searched in parallel, so the critical path has one extra call. A chain has one call per hop on the critical path, and every call pays TTFT plus decoding again.

**Quiz:** Your rewriter makes 30% of first-turn queries slightly worse and adds 0.5 s to every request. Which change most directly addresses both problems?
A. Use a larger rewriter model
B. Generate 5 rewrites instead of 1
C. Concatenate the history instead of rewriting
D. Skip rewriting when the turn is already standalone (first turn, no unresolved references) and keep the original query otherwise as a fallback

*Answer:* D. Skip rewriting when the turn is already standalone (first turn, no unresolved references) and keep the original query otherwise as a fallback. Gating removes the call where it adds no value (cutting latency) and avoids the drift it introduces on queries that were already fine. A larger model costs more time; more rewrites multiply drift; concatenation reintroduces stale-topic problems.

**Quiz:** Adaptive-RAG's classifier is only about 55% accurate over its three labels. Why can routing with it still beat always running the multi-step method?
A. Because a wrong label is always corrected by a second classifier
B. Because the multi-step method is less accurate than single-step retrieval on every dataset
C. Because most queries are simple, so sending them to cheap strategies saves far more time than the occasional misroute costs in accuracy
D. Because the classifier runs in parallel with the reader

*Answer:* C. Because most queries are simple, so sending them to cheap strategies saves far more time than the occasional misroute costs in accuracy. Expected cost is a weighted average over the routing mix. With GPT-3.5 the paper reports F1 50.91 for Adaptive-RAG against 50.87 for always multi-step at under half the time. Misroutes cost some accuracy (with FLAN-T5-XL, 46.94 versus 48.85), but the time saved on the many simple queries dominates.

## Sources

- [Ma et al., Query Rewriting for Retrieval-Augmented Large Language Models (arXiv 2305.14283)](https://arxiv.org/abs/2305.14283)
- [Elgohary et al., Can You Unpack That? Learning to Rewrite Questions-in-Context (CANARD, EMNLP 2019)](https://aclanthology.org/D19-1605/)
- [Dalton et al., TREC CAsT 2019: The Conversational Assistance Track Overview (arXiv 2003.13624)](https://arxiv.org/abs/2003.13624)
- [Press et al., Measuring and Narrowing the Compositionality Gap in Language Models (Self-Ask, arXiv 2210.03350)](https://arxiv.org/abs/2210.03350)
- [Self-Ask code and prompts (GitHub)](https://github.com/ofirpress/self-ask)
- [Zhou et al., Least-to-Most Prompting Enables Complex Reasoning in Large Language Models (arXiv 2205.10625)](https://arxiv.org/abs/2205.10625)
- [Trivedi et al., Interleaving Retrieval with Chain-of-Thought Reasoning (IRCoT, arXiv 2212.10509)](https://arxiv.org/abs/2212.10509)
- [Zheng et al., Take a Step Back: Evoking Reasoning via Abstraction in LLMs (arXiv 2310.06117)](https://arxiv.org/abs/2310.06117)
- [LangChain MultiQueryRetriever source](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/retrievers/multi_query.py)
- [Rackauckas, RAG-Fusion: a New Take on Retrieval-Augmented Generation (arXiv 2402.03367)](https://arxiv.org/abs/2402.03367)
- [Manning, Raghavan, Schutze, Introduction to IR: implementing spelling correction](https://web.archive.org/web/20260918110707/https://nlp.stanford.edu/IR-book/html/htmledition/implementing-spelling-correction-1.html)
- [Manning, Raghavan, Schutze, Introduction to IR: user query needs](https://web.archive.org/web/20260311120330/https://nlp.stanford.edu/IR-book/html/htmledition/user-query-needs-1.html)
- [Norvig, How to Write a Spelling Corrector](https://norvig.com/spell-correct.html)
- [Kernighan, Church and Gale, A Spelling Correction Program Based on a Noisy Channel Model (COLING 1990)](https://aclanthology.org/C90-2036/)
- [Lin et al., Conversational Question Reformulation via Sequence-to-Sequence Architectures and Pretrained Language Models (arXiv 2004.01909)](https://arxiv.org/abs/2004.01909)
- [Wu et al., CONQRR: Conversational Query Rewriting for Retrieval with Reinforcement Learning (arXiv 2112.08558)](https://arxiv.org/abs/2112.08558)
- [Mao et al., Large Language Models Know Your Contextual Search Intent: A Prompting Framework for Conversational Search (LLM4CS, arXiv 2303.06573)](https://arxiv.org/abs/2303.06573)
- [Jeong et al., Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity (arXiv 2403.14403)](https://arxiv.org/abs/2403.14403)
- [Ongaro and Ousterhout, In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf)
- [Lamport, Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
