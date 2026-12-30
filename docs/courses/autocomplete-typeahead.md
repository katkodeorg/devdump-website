# Autocomplete and typeahead: tries, FSTs, ranking and fuzzy prefixes

How search boxes answer every keystroke in microseconds: tries, radix trees, best-first top-k, minimal automata and weighted FSTs, suggestion ranking from query logs, evaluation, typo-tolerant prefixes and serving.

Search and retrieval · Core · 16 lessons · about 192 minutes · https://devdump.katkode.com/courses/autocomplete-typeahead

Why it matters: Search boxes answer every keystroke in a few milliseconds; that needs compact prefix structures and their own ranking.

Prerequisites: [Inverted indexes and TF-IDF: how keyword search works](https://devdump.katkode.com/courses/study-inverted-indexes-and-tf-idf.md)

## What you will learn

- Explain why top-k completion needs both a prefix structure and a score bound, and trace best-first search on a trie
- Build a minimal acyclic automaton and an FST with pushed outputs, and compute a key's value from its arcs
- Trace Lucene-style top-n search over a weighted FST and explain why a 0-output path leads to the best completion
- Choose between the completion suggester, edge n-grams and search_as_you_type for a given search box
- Rank suggestions by popularity, freshness and session context, and evaluate them with MRR, SR@K and keystrokes saved
- Compute prefix edit distance on a trie and update active nodes per keystroke for typo-tolerant completion
- Design the client and server path: debouncing, cancelling stale requests and caching prefix results

## Lesson 1: Every keystroke is a query: the job and its time budget

Type `c` into a search box and a list drops down: *car*, *cat*, *card*. Type `a` and it updates. Each keystroke sends the text typed so far, the **prefix**, and gets back a short ranked list of **completions**: stored strings that start with that prefix.

Take a tiny query log, the past searches with how often each was typed: car 50, card 35, care 20, cargo 8, cart 12, cat 40, catalog 6, cats 15, dog 30, door 10. For the prefix `ca` there are 8 matches. The box shows the best 3 by count: car, cat, card. This course reuses this 10-query log in most lessons.

Hsu and Ottaviano state the core problem precisely ([Space-Efficient Data Structures for Top-k Completion](https://archives.iw3c2.org/www2013/proceedings/p583.pdf), WWW 2013). A **scored string set** is a set of pairs (string, integer score). A **top-k completion** query takes a prefix $p$ and returns the $k$ highest-scored strings that start with $p$, or all of them if fewer than $k$ match.

Two things make it hard. It must be fast: the paper notes that each keystroke triggers a request, so the system handles many requests per typed query. And it must be big: web search engines index hundreds of millions of distinct queries to get reasonable coverage, and phones have little memory.

How fast is fast? Jakob Nielsen's [response-time limits](https://www.nngroup.com/articles/response-times-3-important-limits/), based on work going back to Miller in 1968, put about 0.1 second as the limit for a user to feel the system is reacting instantaneously. Network round trips and page rendering already eat into that, so the lookup itself has to take a tiny slice of it.

Why bother? Google reports that autocomplete [reduces typing by about 25 percent](https://blog.google/products/search/how-google-autocomplete-works-search/) on average.

The naive answer scans every stored query, keeps those that start with the prefix and sorts them by count. That is linear in the number of stored queries, on every keystroke. With hundreds of millions of queries it is far too slow.

A better first idea: keep the queries **sorted**. All strings that start with `ca` are then contiguous, because sorting groups shared prefixes. Two binary searches find the start and end of that block in $O(\log n)$ comparisons. You may recall from *Inverted indexes and TF-IDF* that a term dictionary kept as a search tree answers prefix queries like `depl*` by the same ordering idea.

**Animation: Prefix ranges in a sorted query list**
1. The 10 queries sorted, with their counts underneath. Every query that starts with the same prefix sits in one contiguous block.
2. Prefix ca: binary search finds lo = 0 (first string not less than ca) and hi = 8 (first string past every ca extension). All 8 matches lie in between.
3. The range is only half the job: we still have to pick the top 3 counts inside it (car 50, cat 40, card 35), which means looking at all 8.
4. Prefix cat narrows the block to positions 5 to 7: cat, catalog, cats. Longer prefixes give smaller ranges.
5. Prefix do: positions 8 and 9. A prefix with no matches, such as x, gives lo = hi = 10, an empty range.

```
import bisect

log = {"car": 50, "card": 35, "care": 20, "cargo": 8, "cart": 12,
       "cat": 40, "catalog": 6, "cats": 15, "dog": 30, "door": 10}
keys = sorted(log)

def suggest(prefix, k=3):
    lo = bisect.bisect_left(keys, prefix)
    hi = bisect.bisect_left(keys, prefix + "\uffff")  # past every extension
    matches = keys[lo:hi]
    return (lo, hi), sorted(matches, key=lambda q: -log[q])[:k]

for p in ["ca", "cat", "do", "x"]:
    print(p, *suggest(p))

# output:
ca (0, 8) ['car', 'cat', 'card']
cat (5, 8) ['cat', 'cats', 'catalog']
do (8, 10) ['dog', 'door']
x (10, 10) []
```
*Prefix range by binary search with Python's bisect module, then the top 3 by count. The string with a very high code point appended sorts after every extension of the prefix.*

**Predict:** In a log of 100 million distinct queries, how many strings does the sorted-array method have to look at to answer the one-letter prefix `s`?

*Answer:* The binary searches are cheap (about 27 comparisons each, since $2^{27}$ is about 134 million), but the range for `s` holds every query starting with s: millions of strings. Picking the top 3 means reading all of them.

Short prefixes are exactly the ones typed most often, since every query starts with one. So the hard case is the common case. Lesson 4 fixes it by storing scores so the best completions can be found without reading the whole range.

> **key:** Typeahead is two problems glued together: **find** the strings with this prefix, and **rank** them so the best $k$ come out without touching the rest. Lessons 2 to 9 build the structures for both. Lessons 10 to 12 cover where the scores come from and how to measure them, 13 and 14 add typo tolerance, and 15 and 16 cover serving and an end-to-end build.

**Quiz:** A sorted array answers the prefix `ca` with two binary searches. What is the main cost that remains for short prefixes?
A. The binary searches themselves, which are linear in the number of strings
B. Finding the top k scores inside the range, which can contain millions of strings
C. Sorting the array again after every keystroke
D. Decoding the strings, because sorted arrays must be compressed

*Answer:* B. Finding the top k scores inside the range, which can contain millions of strings. Binary search costs O(log n) comparisons. The range for a short prefix can be huge, and without extra structure the top k by score can only be found by reading every entry in it. The array stays sorted between keystrokes; it is built once.

## Lesson 2: Tries: one node per prefix

A **trie** (also called a prefix tree) stores a set of strings as a tree in which every node stands for one prefix. The root is the empty prefix. Each edge carries one character, and a node's children are the prefixes one character longer. A node is marked when a stored string ends there, and that mark can carry the string's score.

Insert *car*, *card* and *cat*. They share the path root, c, ca. At ca the path splits: r leads to car, t leads to cat, and card hangs one more step below car. Shared prefixes are stored once.

**Animation: A trie for seven queries**
1. Seven of our queries (car, card, care, cart, cat, cats, dog). Each node is a prefix; edges add one character. Badges show counts on nodes where a query ends.
2. Typing c, a, t walks three edges from the root. The node reached is the locus node: the node whose prefix equals what was typed.
3. Every completion of cat lives in the locus node's subtree: cat itself (it ends there) and cats. No other part of the tree is touched.
4. Typing cow: c exists, but c has no child o. The lookup stops after two steps and reports no completions, without comparing against any stored string.

The cost of finding the locus node depends on the length of the prefix, not on how many strings are stored: one step per typed character. A miss can be even cheaper, since it ends at the first missing character. Sedgewick and Wayne's [Algorithms lecture on tries](https://algs4.cs.princeton.edu/lectures/keynote/52Tries.pdf) sums it up as a fast search hit and an even faster search miss.

Enumerating completions is then a walk of the locus node's subtree. The code builds the trie for all 10 queries.

```
class Node:
    def __init__(self):
        self.kids = {}       # next character -> child node
        self.count = None    # set when a query ends at this node

def insert(root, query, count):
    n = root
    for ch in query:
        n = n.kids.setdefault(ch, Node())
    n.count = count

def locus(root, prefix):           # walk one node per typed character
    n = root
    for ch in prefix:
        n = n.kids.get(ch)
        if n is None:
            return None
    return n

def below(n, s):                   # every query in this subtree
    if n.count is not None:
        yield s, n.count
    for ch in sorted(n.kids):
        yield from below(n.kids[ch], s + ch)

def size(n):
    return 1 + sum(size(k) for k in n.kids.values())

log = {"car": 50, "card": 35, "care": 20, "cargo": 8, "cart": 12,
       "cat": 40, "catalog": 6, "cats": 15, "dog": 30, "door": 10}
root = Node()
for q, c in log.items():
    insert(root, q, c)
print("nodes:", size(root), "| characters in log:", sum(map(len, log)))
print(list(below(locus(root, "cat"), "cat")))
print(locus(root, "cow"))

# output:
nodes: 20 | characters in log: 41
[('cat', 40), ('catalog', 6), ('cats', 15)]
None
```
*A dictionary-of-children trie. The 10 queries hold 41 characters and become 20 nodes (including the root), because shared prefixes are stored once.*

How a node stores its children decides the memory cost. The textbook **R-way trie** gives each node an array of $R$ child links, one per possible character, so a child is found by indexing the array with the character. The lecture lists its space as $(R+1)N$ references for $N$ nodes and notes the catch: most links are null. Our 20-node trie over 26 letters would have 520 links, of which 19 point anywhere (every node but the root has exactly one parent), so about 3.7% are used.

Alternatives trade speed for space: a hash map or a sorted list of (character, child) pairs per node, or a **ternary search tree** (TST), where each node holds one character and three links (less, equal, greater). In the lecture's example over a small word list, the 26-way trie has 1035 null links and the TST 155.

> **warn:** A trie is not automatically smaller than the strings. Our 41 characters became 20 nodes, but each node holds pointers (8 bytes each on a 64-bit machine) and bookkeeping, so the pointer-based trie is many times larger than the raw text. Tries win on lookup time; lessons 3, 5 and 6 are about winning back the space.

**Quiz:** A trie holds 50 million queries. Roughly how many node steps does finding the locus node for the prefix `weath` take?
A. About 26, the binary logarithm of 50 million
B. 5, one per typed character
C. One step per stored query that starts with w
D. It depends on how many completions weath has

*Answer:* B. 5, one per typed character. Locus lookup follows one edge per character of the prefix, independent of the number of stored strings. Binary search over a sorted array would take about log2(50 million), roughly 26 comparisons. The number of completions matters only for the next step, picking the best of them.

**Quiz:** Why do most links in an R-way trie node with R = 26 stay null?
A. Because the trie is built in sorted order
B. Because each node can have at most one child
C. Because only a few of the 26 possible next letters actually follow any given prefix
D. Because leaves are stored in a separate array

*Answer:* C. Because only a few of the 26 possible next letters actually follow any given prefix. Each node reserves a slot for every letter, but real prefixes are followed by only a few letters (after ca, only r and t in our log). Every node except the root has exactly one parent link pointing at it, so N nodes use N - 1 of the 26N slots.

## Lesson 3: Compressing the trie: radix trees and adaptive nodes

Look at *catalog* in our trie: after cat come the nodes cata, catal and catalo, each with exactly one child and no query ending at it, and then the leaf catalog. Three nodes and four pointers spell out one tail with no branching.

**Path compression** removes such chains: any run of single-child nodes with no stored string is merged into one edge labeled with several characters. The result is called a **compacted trie** or **radix tree** (the **Patricia trie** is a close relative); Hsu and Ottaviano define it as a trie in which no node has a single child (except possibly the root).

**Animation: Path compression on five queries**
1. A plain trie for car, cart, cat, catalog and dog: 13 nodes. Badges mark where a query ends.
2. Red nodes have one child and no query ending there: c, d, o, and the chain a, l, o inside catalog. They only spell characters.
3. Merge each chain into one node with a multi-character label: ca, dog, alog. The radix tree has 7 nodes instead of 13 and the same answers.
4. Lookup now compares several characters per node: typing cata enters ca, then t, then matches the first character of alog. A prefix can end in the middle of an edge label.

On the full 10-query log, compression takes the trie from 20 nodes to 13 (counted by script: the root plus nodes labeled ca, r, d, e, go, t, t, alog, s, do, g and or). The saving grows with long, rarely shared tails, which is exactly what real queries have: many share a first word, few share the rest of the sentence.

Path compression does not fix the other problem from lesson 2, the null links inside fat nodes. That needs nodes whose size fits their actual number of children.

The **Adaptive Radix Tree** (ART) by Leis, Kemper and Neumann ([ICDE 2013](https://db.in.tum.de/~leis/papers/ART.pdf)) handles it with four node types sized by child count, with keys taken one byte at a time:

- **Node4**: up to 4 children; a sorted array of 4 key bytes next to 4 pointers, searched with a simple loop.
- **Node16**: 5 to 16 children; same layout, searched with SIMD parallel comparisons (or binary search).
- **Node48**: 17 to 48 children; a 256-entry byte array indexed by the key byte points into an array of 48 pointers.
- **Node256**: 49 to 256 children; a plain array of 256 pointers, one lookup.

A node is replaced by the next larger type when it fills up, and by a smaller one after deletions.

**Animation: ART node sizes in bytes (16-byte header, 64-bit pointers)**
1. Sizes from the ART paper's Table I. A node pays for its actual child count range, not for all 256 possible bytes.
2. A node with 3 children costs 52 bytes as a Node4, versus 2064 bytes if every node were a 256-pointer array. Most trie nodes have few children, so this is where the space goes.

ART also uses **lazy expansion** (a path leading to a single leaf is not built out node by node; the leaf is stored higher up) and path compression. Together they bound the worst-case space: the paper's Table II gives at most 52 bytes per key for arbitrarily long keys, against unbounded worst cases for radix trees without path compression.

ART was designed as a database index for exact and range lookups, not for ranked completion. But it shows the general recipe for a fast in-memory trie: few nodes (path compression) and node layouts that match the fan-out.

> **tip:** When someone says *trie* in a design review, ask which one: R-way, hash-map children, TST, radix tree, ART, or a serialized compact trie. Their space use differs by orders of magnitude while the lookup logic is the same walk from the root.

**Quiz:** An ART inner node currently has 20 children. Which node type holds it, and how does it find a child?
A. Node16, by SIMD comparison of 16 keys
B. Node256, by indexing a 256-pointer array
C. Node4, by a short loop
D. Node48, by a 256-entry index array that points into 48 child slots

*Answer:* D. Node48, by a 256-entry index array that points into 48 child slots. 17 to 48 children use Node48: the key byte indexes a 256-byte array whose entry says which of the 48 pointer slots holds the child. Node16 tops out at 16 children, and Node256 is used from 49.

## Lesson 4: Top-k without reading the whole subtree

The trie finds the locus node in a few steps, but the subtree under `c` holds 8 of our 10 queries, and in a real log millions. Enumerating them all and sorting by count is the same problem the sorted array had. Hsu and Ottaviano call this approach prohibitive for large sets where short prefixes match millions of strings.

One fix is to **precompute** the top $k$ completions at every node. Lookup is then just the locus walk plus reading a list. The paper's objection: it needs $k$ fixed in advance, and the space grows with $k$ times the number of nodes.

The paper's **Completion Trie** takes another route: store at every node the **maximum score in its subtree**. A query ending at a node contributes its own score, and an inner node's value is simply the largest among its children.

That number is an exact upper bound on anything you can find below the node. So a **best-first search** works: put the locus node in a priority queue keyed by that maximum; repeatedly pop the node with the largest value; if it is a finished query, output it; otherwise push its children. Because a node's value equals the best query beneath it, queries come out in exactly descending score order, and the search stops after $k$ outputs.

**Animation: Best-first top-3 for prefix ca (max-heap of subtree maxima)**
1. Start: the locus node ca goes in the queue with value 50, the best count anywhere below it.
2. Pop ca. Push its children with their subtree maxima: car (50) and cat (40).
3. Pop car (50). The query car ends here, so push a finished entry for car (50), plus children card 35, care 20, cargo's branch 8 and cart 12.
4. Pop the finished entry for car: a finished query with the highest value left, so it is the best completion. Output car.
5. Pop cat (40). Push the finished entry for cat (40), cats 15 and catalog's branch 6. Then pop the finished cat and output it.
6. Pop card (35), push the finished entry for card, pop it: output card. Three answers after 7 pops; care, cart, cargo, cats and catalog were never expanded.

```
import heapq, itertools

log = {"car": 50, "card": 35, "care": 20, "cargo": 8, "cart": 12,
       "cat": 40, "catalog": 6, "cats": 15, "dog": 30, "door": 10}
root = {"kids": {}, "best": 0, "count": None}
for q, c in log.items():
    n = root
    n["best"] = max(n["best"], c)
    for ch in q:
        n = n["kids"].setdefault(ch, {"kids": {}, "best": 0, "count": None})
        n["best"] = max(n["best"], c)       # max score in the subtree
    n["count"] = c

def top_k(prefix, k):
    n = root
    for ch in prefix:
        n = n["kids"].get(ch)
        if n is None:
            return [], 0
    tie = itertools.count()
    heap = [(-n["best"], next(tie), prefix, n, False)]
    out, pops = [], 0
    while heap and len(out) < k:
        neg, _, s, node, done = heapq.heappop(heap)
        pops += 1
        if done:                              # a whole query: emit it
            out.append((s, -neg))
            continue
        if node["count"] is not None:         # a query ends here
            heapq.heappush(heap, (-node["count"], next(tie), s, node, True))
        for ch, kid in node["kids"].items():
            heapq.heappush(heap, (-kid["best"], next(tie), s + ch, kid, False))
    return out, pops

for p, k in [("ca", 3), ("c", 1), ("do", 5)]:
    print(p, k, top_k(p, k))

# output: (results, heap pops)
ca 3 ([('car', 50), ('cat', 40), ('card', 35)], 7)
c 1 ([('car', 50)], 4)
do 5 ([('dog', 30), ('door', 10)], 6)
```
*Best-first top-k over a trie with subtree maxima. The counter breaks ties so the heap never compares two nodes.*

Hsu and Ottaviano add one more trick: **sort each node's children by decreasing maximum**. Then the first child always carries the parent's value, and instead of pushing all children you push only the first child and, when you pop a node, its next sibling. Each expansion adds at most 2 queue entries. Their bound for top-$k$ is $O(|\Sigma||p| + kl\log kl)$, with $|\Sigma|$ the alphabet size, $|p|$ the prefix length and $l$ the completion length.

They also lay nodes out in depth-first order, so following first children to a leaf usually costs one cache miss per completion, and delta-encode scores against the previous sibling. On 10 million unique AOL queries, the Completion Trie took 120 bits per query (scores included) and 3.7 microseconds for a top-10 completion. Their Score-Decomposed Trie reached 62 bits per query at 8.0 microseconds.

A third design keeps the sorted array of lesson 1 and adds a **range maximum query** (RMQ) structure over the scores, which returns the position of the largest value in any index range in constant time. The paper's **RMQ Trie** maps strings to consecutive integers in sorted order (so a prefix is an index range), takes the maximum of the range, then splits the range around it and keeps the pieces in a priority queue. Each pop yields the next best completion. It reached 65 bits per query but 33.9 microseconds, because each result needs a separate, cache-unfriendly string lookup.

**Animation: Top-3 by range maximum queries on the sorted array**
1. Scores in sorted order. Prefix ca covers indexes 0 to 7.
2. RMQ(0, 7) = index 0 (car, 50). Output it and split the range into [1, 7].
3. RMQ(1, 7) = index 5 (cat, 40). Output it; the range splits into [1, 4] and [6, 7].
4. RMQ(1, 4) = index 1 (card, 35) beats RMQ(6, 7) = index 7 (cats, 15). Output card. Same answer as the trie search.

> **key:** Store a bound with each subtree (the best score below it) and best-first search touches only what it outputs, plus their siblings. This turns top-k completion from 'read the whole subtree' into 'about k root-to-leaf walks'. The weighted FST in lesson 7 is the same idea expressed as arc outputs.

**Quiz:** In the Completion Trie, why can best-first search output a finished query the moment it is popped, without checking the rest of the queue?
A. Because every entry still in the queue has a value no higher than the popped one, and each value is an upper bound on everything below it
B. Because the trie stores the top k completions at every node
C. Because children are visited in alphabetical order
D. Because a finished query always has the highest count in the log

*Answer:* A. Because every entry still in the queue has a value no higher than the popped one, and each value is an upper bound on everything below it. Each queue entry's value is the maximum score anywhere in its subtree. The heap pops the largest value first, so when a finished query is popped, nothing still waiting can lead to a higher score. No precomputed lists or alphabetical order are needed.

## Lesson 5: Sharing suffixes: minimal acyclic automata

A trie shares prefixes but repeats every suffix. Store *mon*, *thurs* and *tues*: thurs and tues both end in s, yet the trie keeps two separate s-edges leading to two separate end nodes. In a real word list, endings such as *-ing*, *-tion* and *-s* repeat thousands of times.

A **deterministic finite automaton** (DFA) reads a string one character at a time, moving between states, and accepts or rejects it at the end. A trie is already a DFA whose states form a tree: each node is a state, and nodes where a word ends are **final** (accepting) states. A DFA for a finite set of words has no cycles, so it is called **acyclic**.

Daciuk, Mihov, Watson and Watson ([Incremental Construction of Minimal Acyclic Finite-State Automata](https://aclanthology.org/J00-1002.pdf), Computational Linguistics 2000) start from the Myhill-Nerode theorem: among all DFAs accepting the same language there is one with the fewest states, unique up to renaming the states: the **minimal DFA**. In word-game and lexicon circles it is often called a **DAWG** (directed acyclic word graph).

The rule for merging is local. Two states are equivalent when both are final or both are not, and they have the same outgoing labels leading to equivalent states. In an acyclic automaton you can check this bottom-up: decide the deepest states first, then their parents.

**Animation: From a trie to the minimal automaton for mon, thurs, tues**
1. The trie: 12 states. Badges mark the three final states, one per word.
2. Bottom-up, the deepest states first: mon, thurs and tues are all final with no outgoing arcs, so they are equivalent. Keep one.
3. Next level: thur and tue are both non-final with a single arc labeled s into that one final state, so they merge too. mo is not equivalent to them: its arc is labeled n.
4. The minimal automaton: 9 states. It accepts exactly the same three words; mon reaches the shared final state through n, and both t-words share the s ending.

```
def trie(words):
    root = {}
    for w in words:
        n = root
        for ch in w:
            n = n.setdefault(ch, {})
        n["$"] = {}                       # mark: a word ends here
    return root

def minimize(root):
    # Two states are equivalent if they are both final or both not and
    # have the same labels leading to equivalent states. Number each
    # distinct signature once, bottom-up (children before parents).
    register = {}
    def visit(n):
        sig = tuple(sorted((ch, visit(kid)) for ch, kid in n.items()))
        return register.setdefault(sig, len(register))
    visit(root)
    return len(register) - 1              # minus the "$" leaf

def count(n):
    return 1 + sum(count(k) for ch, k in n.items() if ch != "$")

for words in (["mon", "thurs", "tues"], ["mon", "thurs", "tues", "zon"]):
    t = trie(words)
    print(words, "trie:", count(t), "minimal:", minimize(t))

import sys
sys.setrecursionlimit(10000)
words = sorted(set(open("/usr/share/dict/words").read().split()))
t = trie(words)
print(len(words), "words | trie:", count(t), "minimal:", minimize(t))

# output:
['mon', 'thurs', 'tues'] trie: 12 minimal: 9
['mon', 'thurs', 'tues', 'zon'] trie: 15 minimal: 9
235976 words | trie: 793015 minimal: 131208
```
*Minimize by registering each distinct state signature once, children first. On macOS's /usr/share/dict/words the minimal automaton has 6 times fewer states than the trie.*

Building the whole trie first and minimizing afterwards needs memory for the full trie, 793,015 states in the example above. Daciuk and colleagues give an algorithm that builds the minimal automaton directly, one word at a time. Their specialized version requires the words to arrive in **sorted order**, and that is what makes it cheap.

Andrew Gallant's write-up [Index 1,600,000,000 Keys with Automata and Rust](https://blog.burntsushi.net/transducers/) explains the trick with mon, thurs and tues. When thurs arrives after mon, no future word can start with mon (every later word sorts after thurs), so the mon path can never change. It is **frozen**: minimized against a register of finished states and never touched again. Only the path of the most recent word stays open, so memory stays near the size of the minimal automaton.

> **warn:** A minimal automaton answers 'is this word in the set?' and 'which words start with this prefix?', but merged states are shared by many words. The shared final state above belongs to mon, thurs and tues at once, so you cannot hang a per-word score on it. Storing a value per key needs outputs on the arcs, which is lesson 6.

**Quiz:** Adding zon to {mon, thurs, tues} grows the trie from 12 to 15 states but leaves the minimal automaton at 9. Why?
A. Minimal automata ignore words added after construction
B. zon is rejected because it shares no prefix with the other words
C. The state after z accepts exactly what the state after m accepts (o, then n), so both are one state and the start just gains a z arc into it
D. zon adds a state for z, and the final state of mon is deleted to compensate

*Answer:* C. The state after z accepts exactly what the state after m accepts (o, then n), so both are one state and the start just gains a z arc into it. Equivalence looks at what a state accepts from there on. After m and after z, the only accepted suffix is on, so the two states merge, and so do the states after mo and zo. zon costs one extra arc from the start and no new states. Minimization is about suffixes, so sharing a prefix is not required.

## Lesson 6: FSTs: a value for every key, written on the arcs

A **finite state transducer** (FST) is an automaton whose arcs also carry an **output**. Looking up a key walks its arcs as before and adds up the outputs along the way; the sum is the key's value. The automaton becomes a sorted map from strings to values instead of a set.

Michael McCandless's [post introducing FSTs in Lucene](https://blog.mikemccandless.com/2010/12/using-finite-state-transducers-in.html) uses a tiny example: the sorted words mop, moth, pop, star, stop and top mapped to their positions 0 to 5. In the post's words, *stop* "hits 3 on the s and 1 on the o", so its output is 4.

**Animation: A minimal FST mapping six words to 0 to 5**
1. Ten states (numbered for reference) and arcs labeled character/output. Arcs from the start carry most of the value; pop and top share their whole o, p tail.
2. Look up stop: s/3, t/0, o/1, p/0. Sum 4, its position in the sorted list.
3. Look up star: s/3, t/0, a/0, r/0 gives 3. It shares the s and t arcs with stop, so the shared part of their values (3) sits on the shared arcs.
4. Look up top: t/5 into state 4, the same state pop enters with p/2. The tail o/0, p/0 is shared, which works because the different values were paid on the first arc.
5. Look up moth: m/0, o/0, t/1, h/0 gives 1, while mop on the same path takes p/0 for 0.

Where do the outputs go? The construction pushes them **as close to the start as possible**. For a group of keys sharing a prefix, the shared arcs carry the part of the value they all share, and each key pays the rest after its path splits off. Gallant's post states the rule for general outputs: they need addition, subtraction and a *common prefix* operation. For nonnegative integers the common prefix of two values is their minimum.

So for integers: give each node the smallest value of any key below it. An arc's output is the child's minimum minus the parent's minimum. Below the s arc, star (3) and stop (4) have minimum 3, so s carries 3; at the split, a carries 0 and o carries 1.

```
def build(pairs):                      # pairs: (key, nonnegative int)
    root = {"kids": {}, "val": None}
    for key, v in pairs:
        n = root
        for ch in key:
            n = n["kids"].setdefault(ch, {"kids": {}, "val": None})
        n["val"] = v
    def push(n):                       # low = smallest value below n
        vals = [push(c) for c in n["kids"].values()]
        if n["val"] is not None:
            vals.append(n["val"])
        n["low"] = min(vals)
        return n["low"]
    push(root)
    return root

def arcs(root, key):                   # output written on each arc
    n, out = root, []
    for ch in key:
        c = n["kids"][ch]
        out.append(f"{ch}/{c['low'] - n['low']}")
        n = c
    return out, n["val"] - n["low"]    # final output (0 here)

def states(root):                      # minimize with outputs in the signature
    reg = {}
    def visit(n):
        fin = None if n["val"] is None else n["val"] - n["low"]
        sig = (fin, tuple(sorted((ch, c["low"] - n["low"], visit(c))
                                 for ch, c in n["kids"].items())))
        return reg.setdefault(sig, len(reg))
    visit(root)
    return len(reg)

if __name__ == "__main__":
    words = ["mop", "moth", "pop", "star", "stop", "top"]
    root = build((w, i) for i, w in enumerate(words))
    for w in words:
        out, fin = arcs(root, w)
        total = sum(int(a.split("/")[1]) for a in out) + fin
        print(f"{w:5s} {' '.join(out):22s} sum = {total}")
    print("states:", states(root))
```
*Push outputs toward the start (each arc carries child minimum minus parent minimum), then minimize with the arc outputs included in each state's signature.*

```
# output:
mop   m/0 o/0 p/0            sum = 0
moth  m/0 o/0 t/1 h/0        sum = 1
pop   p/2 o/0 p/0            sum = 2
star  s/3 t/0 a/0 r/0        sum = 3
stop  s/3 t/0 o/1 p/0        sum = 4
top   t/5 o/0 p/0            sum = 5
states: 10
```
*Output of the script above: the arc outputs per word, and the size of the minimal FST.*

**Predict:** Why must the outputs be pushed toward the start before minimizing? What would happen if every key's value sat on its last arc?

*Answer:* Tails could no longer be shared. pop and top end with the same o, p path, but pop is worth 2 and top 5. If the values sat on the final p arcs, the two tails would differ (p/2 versus p/5) and stay separate states.

Pushing moves the difference to where the paths already differ, the first arc (p/2 versus t/5), and leaves identical tails with identical outputs (all 0), so they merge. Minimization then works exactly as for plain automata, with the outputs treated as part of each arc's label.

Lucene's [FSTCompiler](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/fst/FSTCompiler.java) builds a minimal FST from **pre-sorted** keys with outputs, writing the result straight into a compact byte array; its javadoc describes it that way. McCandless reported building an FST for the 9.8 million unique terms of a Wikipedia index in about 8 seconds with under 256 MB of heap, giving a 69 MB FST. The post also notes that with numeric outputs this construction is not guaranteed to be truly minimal, and expects that not to matter in practice.

For years Lucene used an FST as its terms index. Lucene's default codec has since replaced it with a specialized trie ([apache/lucene PR 14333](https://github.com/apache/lucene/pull/14333)), because for that index lookup speed mattered more than the space saved by sharing outputs (on the PR's benchmark the trie also came out about 14% smaller). The suggesters in lessons 7 and 8 still use weighted FSTs.

> **key:** An FST is a minimal automaton plus a value per key, with values spread over arcs so that shared prefixes carry shared value and shared suffixes carry none. It stores a huge sorted map in little memory, at the cost of slower lookups than a hash table.

**Quiz:** Keys tab = 7 and tap = 9 are the only keys in an FST with integer outputs pushed toward the start. What are the outputs on the arcs t, a, b and p?
A. t/7, a/0, b/0, p/2
B. t/0, a/0, b/7, p/9
C. t/9, a/0, b/0, p/0
D. t/8, a/0, b/1, p/1

*Answer:* A. t/7, a/0, b/0, p/2. The shared prefix ta carries the minimum of the two values, 7: all of it on the first arc t, 0 on a. After the split, b adds 0 (tab = 7) and p adds 2 (tap = 9). Putting the full values on b and p would block suffix sharing, and t/9 would make tab too large.

## Lesson 7: Ranked completion over a weighted FST

Now put the query's weight in the output. A lookup of a full key returns its weight, but autocomplete needs something else: given a prefix, the $n$ keys below it with the **highest** weights.

Lucene's suggesters turn that into a shortest-path problem. [WFSTCompletionLookup](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/fst/WFSTCompletionLookup.java) stores each weight as a **cost**, `Integer.MAX_VALUE - weight`, and the newer [NRTSuggester](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/document/NRTSuggester.java) encodes weights the same way. High weight means low cost, so the best completions are the cheapest paths.

Pushing outputs toward the start (lesson 6) now pays off a second time. At every state, the outputs leaving it are differences from the cheapest key below it, so **at least one choice leaving each state has output 0**, and repeatedly taking a 0-output choice walks straight to the cheapest completion. Ending at the current state also counts as a choice, with the final output as its cost.

Lucene's `Util.TopNSearcher` in [Util.java](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/fst/Util.java) is built on this, as its comments describe: pop the cheapest partial path from a priority queue, then follow the first arc with no output until the path is complete. Every other arc met on the way goes into the queue with its accumulated cost. Each pop produces one result.

**Animation: Top-3 for prefix ca (cost = 100 minus weight)**
1. Weights become costs, 100 minus weight here for readable numbers (Lucene subtracts from 2^31 - 1). Outputs are pushed toward the start. Simplified: chains are drawn as one arc (go, alog), and the dog and door branch from the start is not drawn.
2. Walk the prefix c, a and add its outputs: 50 + 0 = 50. That is already the cost of the best completion below ca.
3. Pop ca (50). Follow 0-outputs: r/0, then end at car (final output 0). Result car, cost 50, weight 50. Alternatives are parked with their costs: cat 60, card 65, care 80, cart 88, cargo 92.
4. Pop cat (60). Its 0-output choice is to end here: result cat, weight 40. Park cats 85 and catalog 94.
5. Pop card (65): result card, weight 35. Three results from three pops; nothing below care, cart, cargo, cats or catalog was ever read.

```
import heapq, itertools
from s6 import build                   # the pushed-output builder above

log = {"car": 50, "card": 35, "care": 20, "cargo": 8, "cart": 12,
       "cat": 40, "catalog": 6, "cats": 15, "dog": 30, "door": 10}
MAX = 100                              # Lucene uses Integer.MAX_VALUE
root = build((q, MAX - w) for q, w in log.items())   # cost = MAX - weight
END = {"kids": {}, "val": 0, "low": 0}  # stands for "the query ends here"

def top_n(prefix, n):
    node, cost = root, root["low"]
    for ch in prefix:                  # pay the arc outputs along the prefix
        kid = node["kids"][ch]
        cost += kid["low"] - node["low"]
        node = kid
    tie = itertools.count()
    queue, out = [(cost, next(tie), prefix, node)], []
    while queue and len(out) < n:
        cost, _, s, node = heapq.heappop(queue)
        while node is not END:         # follow the 0-output choice
            choices = [(c["low"] - node["low"], s + ch, c)
                       for ch, c in node["kids"].items()]
            if node["val"] is not None:
                choices.append((node["val"] - node["low"], s, END))
            choices.sort(key=lambda x: x[0])
            for extra, s2, c in choices[1:]:   # park the alternatives
                heapq.heappush(queue, (cost + extra, next(tie), s2, c))
            _, s, node = choices[0]            # its output is always 0
        out.append((s, MAX - cost))
    return out

print(top_n("ca", 3))
print(top_n("d", 2))

# output:
[('car', 50), ('cat', 40), ('card', 35)]
[('dog', 30), ('door', 10)]
```
*Top-n by cost over the pushed-output trie. Save lesson 6's builder script as s6.py next to this one so the import works. On the minimized FST the search is identical; states are just shared.*

This is the Completion Trie of lesson 4 in another form. There, every node stored the best score below it. Here, the same information is spread over the arcs as differences, so the best path needs no stored maximum at all: it is the path of zeros. Suffix sharing comes for free because those differences are what minimization compares.

In NRTSuggester the FST output is a pair: the weight, and a byte sequence holding the original text (the **surface form**) followed by the document ID. Its javadoc warns of a subtlety. Deleted documents and filters are checked only when a completed path is about to be collected, so if many paths are rejected the bounded queue can be pruned too hard and miss results. The code therefore enlarges the queue, and multiplies $n$ by the number of prefix paths matched, so that suggestions reachable through several paths are still found.

> **warn:** Top-n search over a weighted FST is exact only when every completed path is acceptable. Filtering by user, category or deletion after the fact can starve the queue. Lucene compensates with a larger queue, and Elasticsearch's context suggester (lesson 8) indexes contexts into the paths instead of filtering afterwards.

**Quiz:** In a weighted FST with costs pushed toward the start, you are at a state with arcs x/0, y/7 and z/3. What does the cheapest completion below this state cost, relative to the cost so far?
A. 7, the largest arc output
B. 3, the smallest nonzero output
C. 0: it is reached through x and further 0-output choices
D. 10, the sum of the outputs

*Answer:* C. 0: it is reached through x and further 0-output choices. Pushing makes each state's outgoing outputs differences from the cheapest key below it, so the cheapest completion adds nothing: x/0, then 0-output choices down to a final state. The y and z subtrees cost at least 7 and 3 more, which is why the searcher parks them in the queue with those extra costs.

## Lesson 8: The completion suggester in Elasticsearch and Lucene

Elasticsearch packages the weighted FST as the **completion suggester** ([docs](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters)). The docs call it a navigational feature that guides users to results as they type, optimized for speed with data structures that are fast to search but costly to build and stored in memory. They also say what it is not: spelling correction and *did you mean* belong to the term and phrase suggesters, which *Fuzzy matching and string similarity* covers.

You map a field of type `completion` and index **inputs** (the strings to match) with an optional integer **weight**. A query sends a prefix and gets back the best-weighted inputs, with the weight returned as the score.

```
PUT music
{ "mappings": { "properties": { "suggest": { "type": "completion" } } } }

PUT music/_doc/1?refresh
{ "suggest": [ { "input": "Nevermind", "weight": 10 },
               { "input": "Nirvana",   "weight": 3 } ] }

POST music/_search
{ "suggest": { "song-suggest": {
    "prefix": "nir",
    "completion": { "field": "suggest", "size": 5, "skip_duplicates": true }
} } }
```
*Adapted from the docs' music example: one document with two inputs and different weights, and a prefix query. Without skip_duplicates, the same text indexed in several documents would come back once per document.*

Matching starts at the **beginning of an input**. A suggestion for *The Beatles* is not found by typing `bea`. The docs suggest indexing both *Beatles* and *The Beatles* as inputs; turning off `preserve_position_increments` together with a stopword analyzer is the other option they give.

Defaults worth knowing from the docs: the index analyzer is `simple`; `preserve_separators` is true (set it false and `foof` can find *Foo Fighters*); `max_input_length` limits each input to 50 UTF-16 code points; `size` returns 5 suggestions. Suggestions are near real-time: new ones appear after a refresh, and deleted documents are never shown.

**Animation: Where a completion request goes**
1. Indexing: each document's inputs pass through the index analyzer and land in a weighted FST that maps analyzed form to weight, surface form and document ID.
2. Lucene stores one FST per suggest field in each segment's .lkp file (CompletionPostingsFormat), so every segment has its own.
3. Query: the prefix becomes an automaton (or a Levenshtein automaton for fuzzy, lesson 13). It is intersected with each FST to find the states where the prefix ends.
4. From those states, top-n search runs as in lesson 7. The best hits are combined, and for queries spanning several shards a second phase fetches the documents.

Operational notes from the docs:

- **Shards.** A completion query over several shards runs in two phases, the second fetching documents, so a single-shard index is faster. If the shard's heap use gets too high, the docs still recommend splitting into shards.
- **Memory.** The docs describe the completion index as entirely heap resident, and you can monitor its size in the index statistics.
- **Contexts.** To filter or boost suggestions by category or location, add context mappings (types `category` and `geo`, at most 10 per field). Contexts are required at index and query time and make the completion index larger.
- **Duplicates.** `skip_duplicates: true` drops repeated suggestion texts but can slow the search, because more paths must be visited to find the top n.

> **tip:** Keep suggestion documents small or filter `_source`: the docs note that suggestions return the full source by default, and its size costs disk fetches and network transfer on every keystroke.

**Quiz:** Users type `beat` and expect *The Beatles*, but the completion suggester returns nothing. What fix do the docs suggest?
A. Raise max_input_length above 50
B. Set preserve_separators to false
C. Switch the analyzer to standard
D. Index Beatles as an additional input of the same document

*Answer:* D. Index Beatles as an additional input of the same document. Completion inputs match from their start, so an input must begin with what users type. The docs suggest enriching the data with both The Beatles and Beatles as inputs (or disabling position increments with a stopword analyzer). preserve_separators concerns spaces inside the input, and max_input_length only truncates long inputs.

## Lesson 9: Prefixes at index time: edge n-grams and search_as_you_type

There is a way to autocomplete without any special structure: put the prefixes themselves into the inverted index. Recall from *Inverted indexes and TF-IDF* that a term lookup is one dictionary hit followed by a postings list. If `qui` is indexed as a term for every document containing *quick*, a prefix query becomes an ordinary term query.

Elasticsearch's [edge_ngram tokenizer](https://www.elastic.co/docs/reference/text-analysis/analysis-edgengram-tokenizer) does this. It splits text into words, then emits n-grams anchored at the start of each word. With `min_gram` 2, `max_gram` 10 and letters and digits as token characters, the docs show *2 Quick Foxes.* becoming Qu, Qui, Quic, Quick, Fo, Fox, Foxe, Foxes.

Three details from the docs matter:

- The defaults, `min_gram` 1 and `max_gram` 2, are called "almost entirely useless". Configure them.
- Use the edge n-gram analyzer at **index time only**. At search time, search the words as typed; running edge n-grams on the query would match `q` against everything starting with q.
- `max_gram` caps the indexed prefixes: with `max_gram` 3, a search for *apple* does not match the indexed term *app*. Truncating search terms fixes that but can return irrelevant matches such as *apply*.

**Animation: Index cost of edge n-grams (1 to 10) on a word list**
1. 234,456 distinct lowercased words from macOS's /usr/share/dict/words. Indexed as whole words, that is one term and one posting each.
2. With edge n-grams of length 1 to 10, every word emits up to 10 tokens: 2,021,127 postings, 8.62 per word.
3. Distinct terms grow less, to 564,324, because words share prefixes. The dictionary grows about 2.4 times; the postings about 8.6 times.

```
def edge_ngrams(word, min_gram=2, max_gram=10):
    return [word[:n] for n in range(min_gram, min(len(word), max_gram) + 1)]

print(edge_ngrams("quick"), edge_ngrams("foxes"))

words = sorted(set(open("/usr/share/dict/words").read().lower().split()))
grams = [g for w in words for g in edge_ngrams(w, 1, 10)]
print(len(words), "words")
print(len(grams), "edge n-gram tokens,", len(set(grams)), "distinct terms")
print("tokens per word:", round(len(grams) / len(words), 2))

# output:
['qu', 'qui', 'quic', 'quick'] ['fo', 'fox', 'foxe', 'foxes']
234456 words
2021127 edge n-gram tokens, 564324 distinct terms
tokens per word: 8.62
```
*Counting what an edge n-gram analyzer would add to an index.*

The [search_as_you_type field](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/search-as-you-type) automates a richer version. One mapping creates several subfields: the root field, `._2gram` and `._3gram` (word **shingles**, overlapping runs of 2 and 3 consecutive words), and `._index_prefix`, which applies an edge n-gram filter to the 3-word shingles. The shingle size is set by `max_shingle_size` (default 3, allowed 2 to 4).

The recommended query is a `multi_match` of type `bool_prefix` over the root and shingle fields. It matches the typed terms in any order, treating the last one as a prefix (see [match_bool_prefix](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-match-bool-prefix-query)), and scores documents higher when the terms appear in order. The docs say it supports both prefix completion (terms at the start of the text) and infix completion (terms anywhere).

```
GET my-index-000001/_search
{ "query": { "multi_match": {
    "query": "brown f",
    "type": "bool_prefix",
    "fields": [ "my_field", "my_field._2gram", "my_field._3gram" ]
} } }
```
*The docs' query for the text 'brown f': matches 'quick brown fox jump lazy dog' through the brown term and the f prefix.*

So which one? The edge n-gram docs answer directly: for text with a widely known order, such as movie or song titles, the completion suggester is much more efficient than edge n-grams. Edge n-grams win when the words can appear in any order.

The index-time approach has other strengths. A suggestion request is an ordinary search, so it gets BM25 ranking (see *BM25: saturating, length-normalized term weighting*), filters on any field and full documents back, and it updates like the rest of the index. It pays in index size, and its ranking is relevance to the typed words rather than a precomputed popularity weight.

> **key:** Completion suggester: in-memory weighted FST, starts-with matching on each input, ranked by weight, fastest. Edge n-grams or search_as_you_type: bigger index, any word order and infix matches, ranked like search. Many sites run both: query suggestions from the first, matching items from the second.

**Quiz:** A store wants typing `blue sh` to find the product *Shirt, blue, cotton*. Which approach fits?
A. A completion suggester with the product name as the only input
B. search_as_you_type with a bool_prefix multi_match query
C. An edge_ngram analyzer applied at search time only
D. A completion suggester with max_input_length raised to 200

*Answer:* B. search_as_you_type with a bool_prefix multi_match query. The typed words appear in a different order and not at the start of the name. search_as_you_type with bool_prefix matches terms in any order and treats the last term as a prefix. A completion suggester matches only from the start of an input, and edge n-grams belong at index time, not search time.

## Lesson 10: Where suggestions come from: query logs, popularity and freshness

The structures so far assumed someone handed us a list of queries with weights. Where does the list come from? For web search, mostly from the query log. Cai and de Rijke's [survey of query auto completion](https://irlab.science.uva.nl/wp-content/papercite-data/pdf/cai-survey-2016.pdf) notes that, to the authors' knowledge, commercial web engines only suggest queries that people have submitted before, and Google describes its predictions as drawn from real searches.

The baseline ranking is **MostPopularCompletion** (MPC), named by Bar-Yossef and Kraus (WWW 2011): among the logged queries that extend the prefix, rank by how often each was submitted.

$$
\mathrm{MPC}(p) = \arg\max_{q \in C(p)} w(q), \qquad w(q) = \frac{f(q)}{\sum_{q_i \in Q} f(q_i)}
$$
*C(p) is the set of logged queries starting with p, f(q) the number of times q appears in the log Q. The denominator is the same for every candidate, so ranking by w is ranking by raw count.*

Before counting, queries are **normalized** so that variants of the same query add up: case, repeated whitespace and similar surface noise. Lesson 16 does this with a lowercase and a whitespace collapse.

MPC assumes the future looks like the past. The survey shows why it often does not: on Google Trends, *MH17* bursts right after the crash on July 17, 2014, *New year* peaks yearly and *Movie* weekly. It also cites that 15% of daily queries to one industrial engine had never been seen before. Popularity summed over a long window ranks the old favorite above the new event, and the effect is worst for one- and two-character prefixes, where many candidates compete.

**Time-sensitive** completion ranks by the expected count in the near future instead. Shokouhi and Radinsky (SIGIR 2012) forecast each query's frequency with time-series models, and the survey reports that such methods consistently beat rankings from aggregated counts. The simplest forecaster is **single exponential smoothing**: the new estimate mixes today's count with yesterday's estimate.

$$
\hat{y}_{t+1} = \bar{y}_t = \lambda\, y_t + (1-\lambda)\, \bar{y}_{t-1}
$$
*y_t is the observed count on day t, the smoothed value is the forecast for day t+1, and lambda between 0 and 1 sets how fast old days fade. Double and triple smoothing add a trend and a seasonal term.*

**Animation: How much a day still counts after k days (exponential smoothing)**
1. Unrolled, a count from k days ago contributes lambda (1 - lambda)^k. With lambda = 0.3 the weight halves about every 1.9 days.
2. lambda = 0.5: the weight halves every day. Yesterday counts half as much as today.
3. lambda = 0.8: almost only the last day or two matter. Fast to catch a burst, but noisy for steady queries.

```
daily = {                              # searches per day, oldest first
    "weather":   [120] * 10,
    "wordle":    [400, 360, 320, 280, 240, 200, 160, 120, 90, 60],
    "world cup": [10, 10, 10, 10, 10, 20, 60, 150, 300, 420],
}

def smoothed(xs, lam):                 # single exponential smoothing
    s = xs[0]
    for x in xs[1:]:
        s = lam * x + (1 - lam) * s
    return s

for q, xs in daily.items():
    print(f"{q:9s} total {sum(xs):5d}   forecast(0.5) {smoothed(xs, 0.5):6.1f}")
print("MPC order:     ", sorted(daily, key=lambda q: -sum(daily[q])))
print("forecast order:", sorted(daily, key=lambda q: -smoothed(daily[q], 0.5)))

# output:
weather   total  1200   forecast(0.5)  120.0
wordle    total  2230   forecast(0.5)   92.4
world cup total  1000   forecast(0.5)  308.4
MPC order:      ['wordle', 'weather', 'world cup']
forecast order: ['world cup', 'weather', 'wordle']
```
*Three made-up queries for the prefix w over 10 days: a steady one, a fading one and a burst. MPC and the smoothed forecast rank them in opposite orders.*

**Animation: Ten-day total versus smoothed forecast (lambda = 0.5)**
1. Ranked by 10-day total (MPC), the fading query wins with 2230 and the burst comes last with 1000.
2. Ranked by tomorrow's forecast, the burst leads with 308.4, weather keeps 120 and the fading query drops to 92.4. Bars here are forecasts per day, not totals.

Popularity is not the only filter. Google's post [How Google autocomplete works](https://blog.google/products/search/how-google-autocomplete-works-search/) calls its output *predictions*, not suggestions: they are meant to finish the search a person was already typing. It lists the policies under which predictions are removed: sexually explicit (outside medical, scientific or sex-education topics), hateful, violent, and dangerous or harmful predictions, plus spam, predictions closely tied to piracy, and valid legal requests. Its guiding principle is that autocomplete should not shock users with unexpected or unwanted predictions.

> **warn:** A suggestion list is shown to millions of people who did not ask for it, so a raw popularity ranking is not neutral output: it needs normalization, freshness and a removal policy before it ships. Build the blocklist and the takedown path together with the index.

**Quiz:** A suggester ranks by 90-day counts. A new product launches today and is searched heavily. What happens at the prefix of its first two letters, and what fixes it?
A. It appears at once, because counts update immediately
B. It is hidden for 90 days by design
C. It ranks first, because new queries get a novelty boost under MPC
D. It stays buried under queries with 90 days of history; rank by a short-window or smoothed forecast instead

*Answer:* D. It stays buried under queries with 90 days of history; rank by a short-window or smoothed forecast instead. Under MPC a day of heavy searching is small next to months of accumulated counts, and short prefixes have the strongest old competitors. Forecasting from recent counts (exponential smoothing or the time-series models in the survey) lets a burst rise within a day. MPC has no novelty boost.

## Lesson 11: Ranking with context, and candidates for unseen prefixes

Two people type `ja`. One just searched *python list comprehension*, the other *used cars near me*. MPC shows both the same list. **Context-sensitive** completion uses what the person did just before.

The survey summarizes Bar-Yossef and Kraus's approach. **NearestCompletion** ranks the completions of the prefix by cosine similarity between a vector for each completion and a vector for the recent queries in the session. When the context is unrelated it does badly, so **HybridCompletion** blends it with popularity.

$$
\mathrm{hybscore}(q_c) = \alpha \cdot \mathrm{NormSim}(q_c) + (1-\alpha)\cdot \mathrm{NormMPC}(q_c)
$$
*Both scores are normalized to a common scale before mixing; alpha between 0 and 1 sets how much the session context counts.*

```
# prefix "ja", previous query in the session: "python list comprehension"
mpc = {"jaguar": 900, "java": 600, "jacket": 500, "javascript": 400}
sim = {"jaguar": 0.05, "java": 0.62, "jacket": 0.02, "javascript": 0.55}

def minmax(d):
    lo, hi = min(d.values()), max(d.values())
    return {k: (v - lo) / (hi - lo) for k, v in d.items()}

nm, ns = minmax(mpc), minmax(sim)
for alpha in (0.0, 0.5, 1.0):
    score = {q: alpha * ns[q] + (1 - alpha) * nm[q] for q in mpc}
    ranked = sorted(score, key=lambda q: -score[q])
    print(alpha, [(q, round(score[q], 2)) for q in ranked])

# output:
0.0 [('jaguar', 1.0), ('java', 0.4), ('jacket', 0.2), ('javascript', 0.0)]
0.5 [('java', 0.7), ('jaguar', 0.53), ('javascript', 0.44), ('jacket', 0.1)]
1.0 [('java', 1.0), ('javascript', 0.88), ('jaguar', 0.05), ('jacket', 0.0)]
```
*A worked example with assumed similarity values (as if from an embedding of the session) and min-max normalization, one simple choice of normalization.*

**Animation: Hybrid scores for prefix ja after a Python query**
1. alpha = 0: popularity only. jaguar leads, javascript is last.
2. alpha = 0.5: java (0.7) overtakes jaguar (0.53), and javascript (0.44) passes jacket.
3. alpha = 1: context only. java and javascript lead, and the popular jaguar nearly vanishes. Too much context hurts when the session is unrelated.

Hand-tuned blends give way to **learning to rank** once there are many signals. The survey describes the setup: one training row per (prefix, candidate) pair with features such as the candidate's popularity, time-series features, similarity to the session and to the user's history, and a label saying whether the user submitted that candidate. Most features can be computed offline and stored with the candidate, so scoring at keystroke time is cheap. The models are the ones in *Learning to rank (LambdaMART)*; what is specific to autocomplete is that the query is a fragment and the label comes from what was finally submitted.

Every method so far needs the full query to exist in the log. Long, specific queries are typed rarely, so their prefixes often have no logged completions at all. Mitra and Craswell (*Query Auto-Completion for Rare Prefixes*, CIKM 2015) generate **synthetic candidates** from popular query endings:

1. From every logged query take all word n-grams that end it: *bank of america* gives *america*, *of america* and *bank of america*. Count them across the log.
2. Take the **end-term** of the typed prefix, the last, possibly partial word: `cheap flights fro` gives `fro`.
3. Append each popular suffix starting with the end-term: *from seattle* makes *cheap flights from seattle*, a query that may never have been logged.

A supervised ranker then orders synthetic and logged candidates together, using n-gram frequency features and the similarity between prefix and suffix from a convolutional neural model (CLSM) trained on queries split at word boundaries.

**Animation: Suffix-based candidates for a rare prefix**
1. Offline: split every logged query into its trailing n-grams and count them.
2. Online: the prefix cheap flights fro has no logged completions. Its end-term is fro.
3. Suffixes starting with fro, such as from seattle, are appended to the prefix: synthetic candidates.
4. Synthetic and logged candidates are ranked together by a learned model.

**Predict:** The typed prefix is `cheapest flight from ` (ending in a space). What is the end-term, and which suffixes can be appended?

*Answer:* Mitra and Craswell's examples include exactly this case: the end-term is the completed word `from` followed by the space. Only suffixes that start with the whole word *from* qualify, such as *from seattle*. With `cheapest flight from n`, the end-term is the partial word `n`, and suffixes starting with n are appended.

Their model also gets a feature saying whether the prefix ends with a space, because a trailing space means the last word is finished.

**Quiz:** Why does HybridCompletion mix popularity back in instead of ranking by session similarity alone?
A. Similarity scores cannot be normalized
B. Popularity is cheaper to compute, and accuracy is the same
C. When the session context is unrelated to what the user types next, similarity alone ranks poorly
D. Bar-Yossef and Kraus found that popularity is always more accurate

*Answer:* C. When the session context is unrelated to what the user types next, similarity alone ranks poorly. Context helps only when the recent queries relate to the next one. When they do not, NearestCompletion promotes completions that resemble the old topic. Blending with popularity keeps a sensible default; alpha decides how much to trust the context.

## Lesson 12: Measuring a suggester: MRR, success rate and keystrokes saved

Offline evaluation replays the log. Take each query a user finally submitted, take each prefix of it, ask the suggester for its list at that prefix, and record where the submitted query appears. The **reciprocal rank** is 1 over the position of the first correct answer, and 0 if it is missing (*Search evaluation basics* covers it and related metrics in depth).

The survey lists the standard measures. **MRR** averages reciprocal rank over all tested prefixes. **Success rate at K** (SR@K) is the fraction of prefixes whose submitted query appears in the top K. The survey notes SR@K is used partly because reciprocal ranks are not on a ratio scale, so averaging them is questionable (an issue raised by Hofmann and colleagues).

$$
\mathrm{RR}(p) = \begin{cases} \dfrac{1}{\mathrm{rank}(q', p)} & q' \text{ in the list for } p \\ 0 & \text{otherwise} \end{cases}
$$
*q' is the query the user finally submitted after typing a prefix p of it.*

**Animation: Ranks at each proper prefix of four submitted queries (top 3)**
1. Each column is one prefix of a submitted query: cart, cats, door, dog. The rank row says where the submitted query sits in the top-3 list; 0 means absent.
2. cart is never in the top 3 before it is fully typed: car, cat and card outrank it at c and ca, and car, card and care at car. Three prefixes score 0.
3. cats appears at rank 2 after cat. door is at rank 2 for d and do, then 1 at doo. dog is first from d onward.
4. MRR = (0.5 x 3 + 1 x 3) / 11 = 0.409. SR@1 = 3/11, SR@3 = 6/11. Note how one long-tail query (cart) drags the average down.

```
from log import LOG

def suggest(p, k=3):
    hits = [q for q in LOG if q.startswith(p)]
    return sorted(hits, key=lambda q: (-LOG[q], q))[:k]

def evaluate(targets, k=3):
    rrs, typed = [], 0
    for t in targets:
        mks = len(t)                      # worst case: type it all
        for i in range(1, len(t)):        # proper prefixes only
            s = suggest(t[:i], k)
            rank = s.index(t) + 1 if t in s else 0
            rrs.append(1 / rank if rank else 0.0)
            if rank == 1 and mks == len(t):
                mks = i                   # first time it is on top
        typed += mks
    n = len(rrs)
    total = sum(map(len, targets))
    return {"prefixes": n,
            "MRR": round(sum(rrs) / n, 3),
            "SR@1": round(sum(r == 1 for r in rrs) / n, 3),
            "SR@3": round(sum(r > 0 for r in rrs) / n, 3),
            "keys typed": typed, "keys in targets": total,
            "saved": round(1 - typed / total, 3)}

print(evaluate(["cart", "cats", "door", "dog"]))

# output:
{'prefixes': 11, 'MRR': 0.409, 'SR@1': 0.273, 'SR@3': 0.545, 'keys typed': 12, 'keys in targets': 15, 'saved': 0.2}
```
*MRR, success rates and keystrokes saved over proper prefixes. log.py holds lesson 1's 10-query log as a dict named LOG. The user is modeled as accepting the query as soon as it is ranked first.*

MRR counts every prefix equally, yet completing `c` is much harder than completing `z`, because many more queries start with c. Bar-Yossef and Kraus therefore weighted reciprocal ranks by how many completions the prefix has.

Users care about effort, so effort-based measures exist too. **Minimal keystrokes** (MKS), in its simplest version, counts how many characters a user must type before the target is ranked first, assuming they then click it; above, the four queries need 12 of their 15 characters, a saving of 20%. Kharitonov and colleagues proposed **pSaved**, the probability that a user submits the query through a suggestion, and **eSaved**, the expected fraction of keypresses saved, both computed from a model of user behavior fitted to logs.

> **key:** Evaluate at every prefix, not only at the full query, and report effort (keystrokes saved) next to MRR. A suggester can raise MRR on easy long prefixes while doing nothing for the short prefixes where users actually look.

> **warn:** Offline replay only sees what the old system made people type. Suggestions change behavior: people accept a good-enough suggestion and stop typing. Changes that matter should also be tested live, as in *A/B testing and online experiments*.

**Quiz:** A user submits `door`. At prefix `d` the suggester shows [dog, door, dot]; at `do` it shows [door, dog, dot]; at `doo` [door]. What are the reciprocal ranks at d, do and doo?
A. 0.5, 1, 1
B. 1, 1, 1
C. 0.5, 0.5, 1
D. 0, 1, 1

*Answer:* A. 0.5, 1, 1. door is second at d (RR = 1/2), first at do (RR = 1) and first at doo (RR = 1). MRR over these three prefixes is 2.5 / 3 = 0.83. Under the minimal-keystrokes model the user clicks at do, typing 2 of 4 characters.

## Lesson 13: Fuzzy prefixes: completing through a typo

On a phone, `s` sits next to `a`. A user aiming for *cat* types `cst`, and an exact-prefix suggester shows nothing, at the moment the user most needs help. Hsu and Ottaviano note that practical autocompletion must handle inexact matches from casing, accents and spelling. Casing and accents can be normalized away; typos need edit distance.

**Edit distance** (Levenshtein distance) is the fewest single-character insertions, deletions and substitutions turning one string into another, computed with a dynamic-programming table filled row by row. Autocomplete needs a variant, because the typed text is a prefix: `cst` should match *catalog* without paying for the 4 missing letters.

The **prefix edit distance** from the typed text $q$ to a stored string $s$ is the smallest edit distance from $q$ to any prefix of $s$. Ji, Li, Li and Feng ([Efficient Interactive Fuzzy Keyword Search](https://dmice.ohsu.edu/bedricks/courses/cs655/pdf/readings/2009_Ji.pdf), WWW 2009) define fuzzy prefix search this way: a stored keyword is a match if some prefix of it is within a threshold $\delta$ of what was typed.

$$
\mathrm{PED}(q, s) = \min_{0 \le i \le |s|} \mathrm{ED}(q,\ s[1..i])
$$
*For q = cst: PED to catalog is 1 (the prefix cat needs one substitution), PED to car is 2.*

A trie computes this for all stored strings at once. Give each trie node the edit-distance row for its string against $q$: entry $j$ is the edit distance between the node's string and the first $j$ typed characters. A child's row follows from its parent's row and one character, in $O(|q|)$ time, so siblings share all the work above them.

Two rules make the walk short. If the last entry is at most $k$, the node's string is within $k$ of the whole typed text, so **every string below it is a match**. If every entry exceeds $k$, no continuation can bring the distance back down, so **the subtree is pruned**.

**Animation: Edit-distance rows on the trie path c, a, t, s for the typed text cst**
1. Row 'start' is the root: the distance from the empty string to each prefix of cst is 0, 1, 2, 3.
2. Each row is computed from the row above and one new character. Row c: the c's match, so c versus c costs 0.
3. Row cat ends in 1: cat is one substitution (a for s) away from cst. With k = 1, cat and everything below it (cats, catalog) are completions.
4. Row cats ends in 2, but it inherits the match from cat: the prefix edit distance is the minimum over prefixes, here 1.

```
from log import LOG

def build(log):
    root = {}
    for q in log:
        n = root
        for ch in q:
            n = n.setdefault(ch, {})
        n["$"] = q
    return root

def fuzzy_prefix(root, q, k):
    found, visited = {}, 0
    def go(n, row, best):
        nonlocal visited
        visited += 1
        best = min(best, row[-1])     # best ED of q to any prefix so far
        if "$" in n and best <= k:
            found[n["$"]] = best
        if min(row) > k and best > k:
            return                    # nothing below can match
        for ch, kid in n.items():
            if ch == "$":
                continue
            new = [row[0] + 1]
            for j in range(1, len(q) + 1):
                new.append(min(new[j - 1] + 1,       # insert
                               row[j] + 1,           # delete
                               row[j - 1] + (q[j - 1] != ch)))  # match/sub
            go(kid, new, best)
    go(root, list(range(len(q) + 1)), 99)
    ranked = sorted(found, key=lambda s: (found[s], -LOG[s]))
    return [(s, found[s], LOG[s]) for s in ranked], visited

root = build(LOG)
for q in ["cst", "cat", "dor", "crd"]:
    print(q, fuzzy_prefix(root, q, 1))

# output: ([(completion, PED, count)], nodes visited)
cst ([('cat', 1, 40), ('cats', 1, 15), ('catalog', 1, 6)], 12)
cat ([('cat', 0, 40), ('cats', 0, 15), ('catalog', 0, 6), ('car', 1, 50), ('card', 1, 35), ('care', 1, 20), ('cart', 1, 12), ('cargo', 1, 8)], 17)
dor ([('dog', 1, 30), ('door', 1, 10)], 8)
crd ([('card', 1, 35)], 11)
```
*Fuzzy prefix search with k = 1 over the 20-node trie (log.py holds lesson 1's query log as a dict named LOG). For cst only 12 nodes are visited: the d branch dies at do, whose row is [2, 2, 2, 3].*

Lucene builds the same answer from automata. [FuzzyCompletionQuery](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/document/FuzzyCompletionQuery.java) turns the analyzed prefix into a Levenshtein automaton (an automaton that accepts every string within the edit budget of the prefix), keeping the first characters exact. A helper then intersects it with the FST and collects every FST state where the automaton accepts: each is a prefix within the edit budget, and top-n search runs from all of them. Its defaults: at most 1 edit, the first character exact, no edits for prefixes shorter than 3, and a transposition counting as one edit.

Elasticsearch's `fuzzy` option exposes these with its own defaults: `fuzziness` AUTO, `transpositions` true, `min_length` 3, `prefix_length` 1 and `unicode_aware` false (edits are counted in bytes unless it is true).

Ranking needs care, because a fuzzy match should usually lose to an exact one. Lucene's FuzzyCompletionQuery boosts each match by the length of the longest exact common prefix between the typed text and the matched path, and scores a suggestion as weight times boost. Elasticsearch's docs put it as: suggestions that share the longest prefix with the query prefix score higher.

The older `FuzzySuggester` javadoc admits the gap directly: it does not boost suggestions that needed no edits over those that did, a known limitation.

> **warn:** Fuzzy prefixes explode on short input: with 1 edit, a 1-character prefix matches almost everything. That is why both Lucene and Elasticsearch default to no edits below 3 characters and keep the first character exact. Raising the edit budget on short prefixes floods the list with noise.

**Quiz:** With k = 1, why is car not suggested for the typed text cst, while catalog is?
A. car is more popular, so it is filtered
B. No prefix of car is within 1 edit of cst (the best is 2), while the prefix cat of catalog is 1 edit away
C. Fuzzy search only matches strings longer than the typed text
D. The first character of car differs from cst

*Answer:* B. No prefix of car is within 1 edit of cst (the best is 2), while the prefix cat of catalog is 1 edit away. Prefixes of car are c, ca and car, at edit distances 2, 2 and 2 from cst. catalog has the prefix cat, one substitution from cst, so its prefix edit distance is 1. Popularity plays no part in matching, and both start with c.

## Lesson 14: Fuzzy per keystroke: reuse the previous answer

Lesson 13 recomputed everything from the root for each prefix. But typing is incremental: `cst` arrives as `c`, then `cs`, then `cst`, and each request differs from the previous one by a single character. Ji and colleagues cache the previous result and update it.

They keep the set of **active nodes**: trie nodes whose string is within the threshold $\delta$ of the text typed so far, each with its distance $\xi$. The completions are the stored strings below active nodes. Before anything is typed, the active nodes are those within $\delta$ of the empty string: the root (distance 0) and, for $\delta = 1$, its children (distance 1).

When a character $c$ is typed, each active node $n$ at distance $\xi$ proposes candidates for the new set:

1. **Delete** $c$ from the query: $n$ itself, at $\xi + 1$.
2. **Substitute**: each child of $n$ labeled with a different character, at $\xi + 1$.
3. **Match**: the child labeled $c$, at distance $\xi$, plus its descendants up to $\delta - \xi$ levels deeper, one more each level (those are insertions).

Keep a candidate only if its distance is at most $\delta$, and keep the smallest distance when a node is proposed twice. The paper proves the result is exactly the active set of the new prefix: nothing wrong is added and nothing is missed.

**Animation: Active nodes (node:distance) while typing cst with threshold 1**
1. Nothing typed: the root (shown as root) at 0, and c and d at 1 (one insertion away from the empty string).
2. Typed c. The child c matches at 0; ca is c plus one insertion; root survives by deleting the typed c; d survives by substituting d for c.
3. Typed cs. root and d would need a second edit, so they drop out. c (delete s) and ca (substitute a for s) stay at 1.
4. Typed cst. From ca, the child t matches: cat at 1. c would need 2 edits. One active node remains, and the completions are below it: cat, cats, catalog.

```
from log import LOG
def ed(a, b):
    row = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        new = [i]
        for j, cb in enumerate(b, 1):
            new.append(min(new[j-1] + 1, row[j] + 1, row[j-1] + (ca != cb)))
        row = new
    return row[-1]
prefixes = sorted({q[:i] for q in LOG for i in range(len(q) + 1)})  # trie nodes ('' = root)

def brute(p, d):
    return {n: ed(p, n) for n in prefixes if ed(p, n) <= d}

kids = {n: [m for m in prefixes if len(m) == len(n) + 1 and m.startswith(n)] for n in prefixes}
def incremental(prev, ch, d):
    # Ji, Li, Li, Feng (WWW 2009): build the active set of p+ch from that of p
    nxt = {}
    def add(n, x):
        if x <= d and x < nxt.get(n, 99):
            nxt[n] = x
    for n, x in prev.items():
        add(n, x + 1)                         # delete ch from the query
        for c in kids[n]:
            if c[-1] == ch:                   # match, then insertions below it
                frontier = [(c, x)]
                while frontier:
                    m, y = frontier.pop()
                    add(m, y)
                    if y + 1 <= d:
                        frontier += [(g, y + 1) for g in kids[m]]
            else:
                add(c, x + 1)                 # substitute
    return nxt

d = 1
act = {n: len(n) for n in prefixes if len(n) <= d}
print("init", act)
for i, ch in enumerate("cst", 1):
    act = incremental(act, ch, d)
    b = brute("cst"[:i], d)
    print("cst"[:i], dict(sorted(act.items())), "matches brute:", act == b)
```
*The incremental update from Ji et al. (LOG comes from log.py, lesson 1's query log), checked against the definition (every trie node whose string is within 1 edit) after each keystroke.*

```
# output:
init {'': 0, 'c': 1, 'd': 1}
c {'': 1, 'c': 0, 'ca': 1, 'd': 1} matches brute: True
cs {'c': 1, 'ca': 1} matches brute: True
cst {'cat': 1} matches brute: True
```
*Output: the active set after each keystroke, equal to the brute-force set every time.*

The active set is largest for short prefixes and shrinks as more is typed, the same shape as the exact case. The survey notes that the efficiency of these methods depends on how many active nodes there are, and cites IncNGTrie (Xiao and colleagues, 2013), a neighborhood-generation method that maintains only a small set of active nodes and reports up to two orders of magnitude speedup over earlier methods.

A different line treats typos probabilistically. Hsu and Ottaviano sketch the fuzzy completion of Duan and Hsu: a best-first search from the root that adds a penalty, from a weighted model of likely transformations, whenever a trie edge does not match the typed character. A completion is returned once a path reaches a leaf and has explained all typed characters. It needs only basic trie steps plus the best score below each node, so it runs on the compressed tries from lesson 4.

> **tip:** Server-side caching of the active set needs the same server (or a shared cache keyed by session) to see consecutive keystrokes. If requests are load-balanced at random, each server must recompute from the root, which is still fine for k = 1 and prefixes of 3 or more characters.

**Quiz:** The active set after typing `ca` (threshold 1) holds `c` at distance 1. The user types `t`. Which candidate does `c` contribute through the match rule?
A. c itself at distance 2
B. cat at distance 1
C. None: c has no child labeled t, so the match rule adds nothing from c
D. ca at distance 1

*Answer:* C. None: c has no child labeled t, so the match rule adds nothing from c. The match rule follows a child labeled with the typed character. c's only child is ca (label a), so matching t adds nothing. Deleting t would put c at 2 and substituting would put ca at 2, both over the threshold. cat comes from ca (at distance 0 after typing ca) through its child t, at distance 0.

## Lesson 15: Serving typeahead: debouncing, stale responses and caching

The structures answer in microseconds, but a typeahead box is a distributed system: a browser sending a request per keystroke over a network with variable delay. Three client-side problems come up every time.

**Too many requests.** A request per keystroke is the most responsive option and the most expensive. **Debouncing** waits until typing pauses for some time $w$ before sending. Fast typists then send fewer requests, but every suggestion appears at least $w$ later, and Nielsen's 0.1 second limit for feeling instantaneous leaves little room.

**Animation: Requests for typing catalog, without and with a 150 ms debounce**
1. Keystrokes for catalog with realistic gaps (120, 90, 250, 110, 400 and 100 ms).
2. No debounce: 7 requests, one per keystroke, each sent immediately.
3. 150 ms debounce: a request fires only after a 150 ms pause. 3 requests (cat, catal, catalog), but each answer arrives at least 150 ms later.

```
text = "catalog"
gaps = [0, 120, 90, 250, 110, 400, 100]      # ms between keystrokes
times, t = [], 0
for g in gaps:
    t += g; times.append(t)
print("key times", list(zip(text, times)))

def debounce(times, wait):
    fires = []
    for i, t in enumerate(times):
        nxt = times[i + 1] if i + 1 < len(times) else None
        if nxt is None or nxt - t >= wait:
            fires.append((text[:i + 1], t + wait))
    return fires

for wait in (0, 100, 150, 300):
    f = debounce(times, wait)
    print(f"wait {wait:3d} ms: {len(f)} requests {f}")

# output:
key times [('c', 0), ('a', 120), ('t', 210), ('a', 460), ('l', 570), ('o', 970), ('g', 1070)]
wait   0 ms: 7 requests [('c', 0), ('ca', 120), ('cat', 210), ('cata', 460), ('catal', 570), ('catalo', 970), ('catalog', 1070)]
wait 100 ms: 6 requests [('c', 100), ('cat', 310), ('cata', 560), ('catal', 670), ('catalo', 1070), ('catalog', 1170)]
wait 150 ms: 3 requests [('cat', 360), ('catal', 720), ('catalog', 1220)]
wait 300 ms: 2 requests [('catal', 870), ('catalog', 1370)]
```
*Counting debounced requests for one typing pattern. Longer waits save requests but delay the last answer: with 300 ms it appears at 1370 ms.*

**Stale responses.** Responses can arrive out of order. If the request for `ca` is slow and the one for `cat` is fast, the `ca` list arrives last and overwrites the right one. The fix is to make sure only the newest request may update the screen: cancel older requests with an [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) (its `abort()` signals the fetch to stop), or tag each request with a sequence number and drop any response older than the newest one shown.

**Animation: Out-of-order responses**
1. The user types ca; the browser sends a request.
2. Before it returns, the user types t and a second request goes out.
3. The cat request happens to be faster. The correct list is shown.
4. Then the slow ca response lands and replaces it with car, cat, card: a list for text the user no longer has.
5. With cancellation, the browser aborts the ca request when cat is sent, so its late response is never rendered.

```
let timer = null, controller = null;

input.addEventListener("input", () => {
  clearTimeout(timer);                       // debounce: restart the wait
  timer = setTimeout(async () => {
    controller?.abort();                     // cancel the previous request
    controller = new AbortController();
    try {
      const res = await fetch("/suggest?q=" + encodeURIComponent(input.value),
                              { signal: controller.signal });
      render(await res.json());              // only the newest request gets here
    } catch (err) {
      if (err.name !== "AbortError") throw err;
    }
  }, 150);
});
```
*A debounced, cancelling client (sketch, not run here). Aborting rejects the old fetch with an AbortError, which is ignored.*

**Caching.** A non-personalized result depends only on the normalized prefix, and short prefixes are shared by huge numbers of users, so prefix responses cache well in the browser, a CDN or the server. Personalization and context (lesson 11) shrink what can be shared; one way to keep most of the benefit is to cache the shared candidate list and apply a light per-user rerank on top.

On the server, the survey cites Kastrinakis and Tzitzikas, who partition one large trie into several subtries by starting characters so completions can be served by a forest of tries. For Elasticsearch, recall from lesson 8 that the docs prefer a single shard for completion speed.

**The widget.** The [WAI-ARIA combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) describes accessible autocomplete: an editable combobox with a popup list, with variants for manual selection, automatic selection of the first suggestion, and inline completion where the untyped rest of the suggestion appears selected after the cursor. Down Arrow moves into the popup, Escape dismisses it, and focus can stay in the text box while `aria-activedescendant` tells assistive technology which option is highlighted.

> **key:** Budget end to end: debounce wait, network round trip, server lookup and rendering all count against roughly 0.1 s. The lookup is the smallest term when built with lessons 2 to 7; the client logic (cancel stale requests, cache prefixes) decides whether the box feels instant.

**Quiz:** A team sets a 400 ms debounce to cut server load. What is the cost?
A. Suggestions can arrive out of order
B. The server must keep an active-node cache per user
C. Caching by prefix stops working
D. Every suggestion appears at least 400 ms after typing pauses, far past the 0.1 s limit for feeling instantaneous

*Answer:* D. Every suggestion appears at least 400 ms after typing pauses, far past the 0.1 s limit for feeling instantaneous. Debouncing trades requests for latency: nothing is sent until the pause has lasted the full wait. Out-of-order responses are a separate problem solved by cancellation or sequence numbers, and prefix caching is unaffected.

## Lesson 16: Build it: a small typeahead service end to end

Time to assemble the pieces into one small suggester, in plain Python so every step is visible:

1. **Normalize** queries (lowercase, collapse whitespace) so variants count together (lesson 10).
2. **Count** them and drop queries below a minimum count, which removes one-off typos (to drop anything only one person typed, count distinct users rather than submissions).
3. Build a **trie with subtree maxima** (lessons 2 and 4).
4. Answer with **best-first top-k** (lesson 4).
5. If the exact list is short and at least 3 characters were typed, **fill it with fuzzy-prefix matches** within 1 edit, ranked after the exact ones (lessons 13 and 14).

**Animation: The pipeline we build**
1. Offline: raw log lines are normalized and counted; rare queries are dropped; the rest go into a trie that stores the best count below each node.
2. Online: the typed prefix is normalized the same way and walked to its locus node; best-first search returns the top k.
3. If fewer than k exact completions exist and the prefix has 3 or more characters, fuzzy matches within 1 edit fill the remaining slots.

```
import heapq, re
from collections import Counter

def normalize(q):
    return re.sub(r"\s+", " ", q.strip().lower())

def build_index(log_lines, min_count=2):
    counts = Counter(normalize(q) for q in log_lines)
    root = {"kids": {}, "best": 0, "q": None}
    for q, c in counts.items():
        if c < min_count:               # drop rare (often private) queries
            continue
        path, n = [root], root
        for ch in q:
            n = n["kids"].setdefault(ch, {"kids": {}, "best": 0, "q": None})
            path.append(n)
        n["q"], n["count"] = q, c
        for m in path:                  # max count below each node
            m["best"] = max(m["best"], c)
    return root

def top_k(root, prefix, k=3):
    n = root
    for ch in normalize(prefix):
        n = n["kids"].get(ch)
        if n is None:
            return []
    heap, out, tie = [(-n["best"], 0, n, False)], [], 1
    while heap and len(out) < k:
        neg, _, node, leaf = heapq.heappop(heap)
        if leaf:
            out.append((node["q"], -neg))
            continue
        if node["q"]:
            heapq.heappush(heap, (-node["count"], tie, node, True)); tie += 1
        for kid in node["kids"].values():
            heapq.heappush(heap, (-kid["best"], tie, kid, False)); tie += 1
    return out
```
*suggest_index.py: normalization, counting with a minimum count, a trie with subtree maxima, and best-first top-k.*

```
from suggest_index import normalize, build_index, top_k

def fuzzy(root, prefix, k_edits=1, limit=3):
    q, found = normalize(prefix), {}
    def go(n, row, best):
        best = min(best, row[-1])
        if n["q"] and best <= k_edits:
            found[n["q"]] = (best, n["count"])
        if min(row) > k_edits and best > k_edits:
            return
        for ch, kid in n["kids"].items():
            new = [row[0] + 1]
            for j in range(1, len(q) + 1):
                new.append(min(new[j-1] + 1, row[j] + 1,
                               row[j-1] + (q[j-1] != ch)))
            go(kid, new, best)
    go(root, list(range(len(q) + 1)), 99)
    ranked = sorted(found.items(), key=lambda x: (x[1][0], -x[1][1]))
    return [(s, c) for s, (d, c) in ranked[:limit]]

def suggest(root, prefix, k=3):
    exact = top_k(root, prefix, k)
    if len(exact) == k or len(normalize(prefix)) < 3:
        return exact
    seen = {s for s, _ in exact}
    extra = [x for x in fuzzy(root, prefix) if x[0] not in seen]
    return exact + extra[:k - len(exact)]

log = (["Weather"] * 6 + ["weather  radar"] * 3 + ["web mail"] * 4 +
       ["webcam"] * 2 + ["wedding dress"] * 2 + ["weather tomorow"])
root = build_index(log)
for p in ["we", "wea", "weath", "waeth", "web", "wx"]:
    print(repr(p), suggest(root, p))

# output:
'we' [('weather', 6), ('web mail', 4), ('weather radar', 3)]
'wea' [('weather', 6), ('weather radar', 3), ('web mail', 4)]
'weath' [('weather', 6), ('weather radar', 3)]
'waeth' []
'web' [('web mail', 4), ('webcam', 2), ('weather', 6)]
'wx' []
```
*Fuzzy fill and a test log. 'Weather' and 'weather  radar' are merged by normalization; 'weather tomorow' occurs once and is dropped.*

Read the output against the lessons:

- `we` returns the three most frequent completions by count, as MPC prescribes.
- `wea` has only two exact completions, so the third slot is filled by *web mail*: its prefix `web` is one substitution from `wea`. Fuzzy results come after exact ones regardless of count.
- `web` fills its third slot with *weather* for the same reason in reverse.
- `wx` has no completion and is shorter than 3 characters, so no fuzzy search runs.

**Predict:** The user types `waeth`, swapping two letters of *weath*. Why does the suggester return nothing, and what one change in the matching rule would fix it?

*Answer:* In plain Levenshtein distance a swap of adjacent letters costs 2 edits (two substitutions), and the budget is 1, so no prefix of *weather* is within reach. Counting an adjacent **transposition** as one edit (the restricted Damerau variant, optimal string alignment) fixes it. The recurrence needs one extra case: when the last two typed characters are the last two trie characters swapped, a cell may also take the value two rows and two columns back, plus 1 (on the trie, keep the grandparent's row). *Fuzzy matching and string similarity* covers this variant in depth.

That is why Lucene's FuzzyCompletionQuery and Elasticsearch's completion `fuzzy` option default to `transpositions: true`.

What would change on the way to production, lesson by lesson:

- Replace the dictionary trie with a weighted FST or a compact Completion Trie (lessons 4 to 7), or use the Elasticsearch completion suggester (lesson 8).
- Replace raw counts with smoothed recent counts and apply a removal policy (lesson 10).
- Add context features and a learned ranker once there is traffic to learn from (lesson 11).
- Measure MRR, success rate and keystrokes saved on held-out log days before shipping (lesson 12).
- Debounce lightly, cancel stale requests and cache prefix results (lesson 15).

> **tip:** Exercise: add transpositions to the fuzzy fill, then replay 1,000 logged queries through `evaluate` from lesson 12 with and without the fuzzy fill. Fuzzy results only enter when the exact list is short, so expect them to matter most for long-tail queries.

**Quiz:** In this design, why is the fuzzy fill skipped for prefixes shorter than 3 characters?
A. The edit-distance row would be empty
B. With 1 edit, a 1- or 2-character prefix is within reach of a large share of all queries, so fuzzy matches would be mostly noise
C. Short prefixes always have k exact completions
D. Edit distance is undefined for strings shorter than 3

*Answer:* B. With 1 edit, a 1- or 2-character prefix is within reach of a large share of all queries, so fuzzy matches would be mostly noise. One edit on a 1-character prefix matches nearly any string, and on 2 characters still a large fraction. That is why Lucene and Elasticsearch default to min_length 3 (and an exact first character). Short prefixes do not always have k exact completions, as wx shows.

## Sources

- [Hsu and Ottaviano, Space-Efficient Data Structures for Top-k Completion (WWW 2013)](https://archives.iw3c2.org/www2013/proceedings/p583.pdf)
- [Daciuk, Mihov, Watson and Watson, Incremental Construction of Minimal Acyclic Finite-State Automata (2000)](https://aclanthology.org/J00-1002.pdf)
- [Leis, Kemper and Neumann, The Adaptive Radix Tree (ICDE 2013)](https://db.in.tum.de/~leis/papers/ART.pdf)
- [Sedgewick and Wayne, Algorithms: Tries (lecture slides)](https://algs4.cs.princeton.edu/lectures/keynote/52Tries.pdf)
- [Andrew Gallant, Index 1,600,000,000 Keys with Automata and Rust](https://blog.burntsushi.net/transducers/)
- [Michael McCandless, Using Finite State Transducers in Lucene](https://blog.mikemccandless.com/2010/12/using-finite-state-transducers-in.html)
- [Lucene source: FSTCompiler.java](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/fst/FSTCompiler.java)
- [Lucene source: Util.java (TopNSearcher)](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/fst/Util.java)
- [Lucene source: NRTSuggester.java](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/document/NRTSuggester.java)
- [Lucene source: WFSTCompletionLookup.java](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/fst/WFSTCompletionLookup.java)
- [Lucene source: FuzzyCompletionQuery.java](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/document/FuzzyCompletionQuery.java)
- [Lucene source: CompletionPostingsFormat.java](https://github.com/apache/lucene/blob/main/lucene/suggest/src/java/org/apache/lucene/search/suggest/document/CompletionPostingsFormat.java)
- [apache/lucene PR 14333: a specialized trie for the block tree index](https://github.com/apache/lucene/pull/14333)
- [Elasticsearch docs: suggesters (completion suggester)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters)
- [Elasticsearch docs: search_as_you_type field](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/search-as-you-type)
- [Elasticsearch docs: edge n-gram tokenizer](https://www.elastic.co/docs/reference/text-analysis/analysis-edgengram-tokenizer)
- [Cai and de Rijke, A Survey of Query Auto Completion in Information Retrieval (2016)](https://irlab.science.uva.nl/wp-content/papercite-data/pdf/cai-survey-2016.pdf)
- [Ji, Li, Li and Feng, Efficient Interactive Fuzzy Keyword Search (WWW 2009)](https://dmice.ohsu.edu/bedricks/courses/cs655/pdf/readings/2009_Ji.pdf)
- [Google, How Google autocomplete works in Search](https://blog.google/products/search/how-google-autocomplete-works-search/)
- [Nielsen, Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/)
- [W3C WAI-ARIA Authoring Practices: Combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [Python docs: bisect](https://docs.python.org/3/library/bisect.html)
