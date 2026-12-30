# Log parsing and log analytics: templates instead of regex

Mine log templates instead of hand-writing regexes: Drain's fixed-depth tree and simSeq, Spell's LCS, how accuracy is really measured on loghub, then counts, detectors and format drift.

Applied AI · Core · 6 lessons · about 80 minutes · https://devdump.katkode.com/courses/log-parsing-analytics

Prerequisites: [Anomaly and outlier detection](https://devdump.katkode.com/courses/anomaly-detection.md)

## What you will learn

- Explain why one regular expression per log format cannot keep up with log volume, authorship and release churn
- Run Drain by hand: mask variables, walk the fixed-depth tree, compute simSeq and update a template with wildcards
- Compute an LCS table the way Spell does and explain why LCS handles lines whose token count changes
- Read a log parsing benchmark correctly: group accuracy versus template-level FGA and FTA, and why averages hide variance
- Turn templates into counts and time series, alert on them, and keep template ids stable when a release changes the format

## Lesson 1: Why one regular expression per format does not scale

A log line is printed by a **logging statement** in source code: a format string plus some arguments. Spell, one of the two template miners this course studies, states the relationship precisely: the *message type* of a log entry is the string constant from the print statement that produced it. So the statement `printf("Temperature %s exceeds warning threshold", tmp)` produces the line `Temperature (41C) exceeds warning threshold`, whose message type is `Temperature * exceeds warning threshold` and whose parameter value is `41C`.

**Log parsing** is the inverse of printing. Given only the text, recover the pair (template, parameters). The template is the **constant part**, the tokens that describe the operation. The parameters are the **variable part**, the tokens that carry runtime values: ids, addresses, sizes, durations. The authors of Drain, the other miner this course studies, call the template a *log event*; Elasticsearch, a search and analytics engine, calls it a *category*; Grafana Loki, a log storage and query system, calls it a *pattern*. They are the same object.

**Animation: Two lines, one template, one parameter slot**
1. Two log lines, tokenized on whitespace. Four tokens each. Nothing is known yet about which tokens are constant.
2. Compare position by position. Positions 0, 1 and 3 agree (green); position 2 disagrees (red). That is the whole signal a template miner has.
3. Positions that disagree become a wildcard. The template is open file <*> ok, and a.txt and b.txt are the parameters of the two lines.

The traditional answer is a regular expression or similar pattern per format, written and maintained by hand (Grafana Loki's `pattern` parser and Elastic's grok patterns, which glue named regex pieces such as one for an IP address into a pattern for one whole line format, both work this way: you supply the shape, the parser fills the fields). The Drain paper gives three reasons that stops working at scale.

1. **Volume.** A large-scale service system can generate 50 GB of logs per hour, which is 120 to 200 million lines. That is 33,000 to 56,000 lines per second, about 14 MB/s, arriving forever.
2. **Authorship.** A system is assembled from components written by hundreds of developers globally. Whoever maintains the regexes usually did not write the logging statement and does not know its intent.
3. **Churn.** Logging statements change constantly. Keeping a regex set correct means re-reading every logging statement in the codebase on every release.

> **warn:** A common dodge: "I will write regexes only for the formats I care about and drop the rest." You cannot know in advance which format you will care about during the next incident, and the lines you dropped are exactly the rare error templates. Dropping them also silently biases every count you compute afterwards.

**Predict:** The Thunderbird supercomputer log in loghub, a public collection of real system logs that lesson 4 examines, has 16,601,745 annotated lines. Researchers hand-labelled a random 2,000-line sample of it and found 149 distinct templates. How many distinct templates does the full log contain?

*Answer:* **1,241.** The 2,000-line sample contains 149 of them, so **88 percent of the templates never appear in the sample** ($1 - 149/1241 = 0.880$).

The same table shows Spark (job logs from the Spark cluster computing framework) going from 36 templates in the sample to 236 in 16 million lines, and HDFS (the Hadoop Distributed File System) from 14 to 46. Across the 14 datasets labelled in full (the Loghub-2.0 release) the average rises from 81.9 to 249.1 templates, a factor of 3.04, while the line count rises by a factor of about 1,800.

The lesson for hand-written regexes: the set of formats you have seen is always a small, biased sample of the set that exists.

**Animation: Distinct templates: 2,000-line sample versus the full dataset**
1. Templates found in the 2,000-line loghub sample of each system: 14, 36, 50, 120 and 341.
2. Templates in the fully annotated logs (Loghub-2.0): 46, 236, 89, 320 and 626. Every system grows, and the growth factor is unpredictable: Spark 6.6x, Mac 1.8x.
3. Not shown because it would flatten the chart: Thunderbird goes from 149 to 1,241 templates. Writing one regex per template is a moving target with no fixed point.

So the template set has to be **learned from the log text itself**, with no source code and no human in the loop, unless you own the logging code: then log the format string and its arguments as separate fields, as structured loggers do, and the template is exact. Two families of methods exist.

- **Offline** parsers read the whole log, cluster the lines and then extract templates. They need the full dataset in memory and a training pass before any line can be parsed. LKE, an offline method from Microsoft Research, clusters lines by an edit distance computed between pairs of lines, so its work grows as $O(n^2)$ in the number of lines $n$, and it was too slow to finish four of the five datasets in the Drain evaluation.
- **Online** (streaming) parsers decide each line's template as it arrives, updating their model in place. This matches how logs actually reach you: a shipper on each node forwards lines to a central service.

The rest of the course is about two online parsers, Drain, which shipped tools such as Grafana Loki build on, and Spell, whose different design shows what Drain gives up, and about what you do with the templates once you have them.

**Quiz:** Your service emits 50 GB of logs per hour and you must assign a template to every line as it arrives. Which property of a parser matters most for that?
A. It must achieve the highest possible accuracy on a labelled benchmark, whatever the cost
B. It must be online: bounded work per line, no pass over the whole log before the first answer
C. It must store every raw line so templates can be recomputed later
D. It must know the number of distinct templates in advance to size its data structures

*Answer:* B. It must be online: bounded work per line, no pass over the whole log before the first answer. At 33,000 to 56,000 lines per second you need bounded per-line work and no training pass. Offline parsers such as LKE are quadratic in the line count and could not finish four of five datasets in the Drain evaluation. Template counts are not knowable in advance, which is the whole problem, and retaining raw lines is a storage decision, not a parsing one.

**Quiz:** Why is "88 percent of Thunderbird's templates are missing from a 2,000-line sample" a problem for a hand-written regex set, but not fatal for a template miner?
A. The miner has already seen all 1,241 templates during training
B. The miner stores raw lines, so it can re-derive templates on demand
C. The miner creates a new template group the first time it sees an unmatched line, so unseen formats cost nothing extra
D. Rare templates are noise and a miner correctly discards them

*Answer:* C. The miner creates a new template group the first time it sees an unmatched line, so unseen formats cost nothing extra. An online miner's whole job is to open a new group for a line that matches nothing. A regex set has to be edited by a person before the new format parses at all, and until then those lines fall into an unparsed bucket. Rare templates are usually the valuable ones: error-level messages are rare by construction.

## Lesson 2: Drain: a fixed-depth parse tree and a similarity threshold

Drain (He, Zhu, Zheng and Lyu, at ICWS 2017, the International Conference on Web Services) is an online parser. It comes from Michael Lyu's group at the Chinese University of Hong Kong, whose open-source project LogPAI (short for Log analytics Powered by AI) also maintains loghub and Drain3, the maintained Python version of Drain whose code this lesson shows. Its model is a set of **log groups**, each holding a template (the *log event*) and the ids of the messages that matched it. For each arriving line Drain must either pick a group or create one.

The naive version compares the line against every existing template. That is linear in the number of groups, and the number of groups keeps growing, so throughput keeps falling. Drain's contribution is to index the groups in a tree of **fixed depth** so that only a handful of candidates are ever compared. Five steps run per line:

1. mask known variables with regexes,
2. descend to the layer for the line's token count,
3. descend by the first few tokens,
4. score the candidate groups in that leaf with a similarity function and compare against a threshold,
5. update the chosen group's template, or create a new group and extend the tree.

**Step 1, masking.** Drain lets you supply a few simple regexes for variables you already know about: IP addresses, block ids, hex numbers, paths. The paper is explicit that these are cheap because they match *tokens*, not whole lines, and that its five datasets needed at most two regexes each. Drain3 calls this masking and replaces each match with a named token.

This is the one place where domain knowledge enters, and it pays off twice: it removes the highest-entropy tokens (those with the most distinct values, which make otherwise identical lines look different) before clustering, and it labels the parameters you extract later. Note what it does *not* do: it does not tell Drain the template.

```
# drain3.ini: two masking rules, from the Drain3 README
[MASKING]
masking = [
  {"regex_pattern": "((?<=[^A-Za-z0-9])|^)(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3})((?=[^A-Za-z0-9])|$)", "mask_with": "IP"},
  {"regex_pattern": "((?<=[^A-Za-z0-9])|^)([\\-\\+]?\\d+)((?=[^A-Za-z0-9])|$)", "mask_with": "NUM"}
]

[DRAIN]
sim_th   = 0.4   # similarity threshold st
depth    = 4     # fixed tree depth
max_children = 100  # maxChild

# connected to 10.0.0.1   ->  connected to <:IP:>
# read 512 bytes          ->  read <:NUM:> bytes
```
*Drain3's example configuration (the three Drain knobs are the library defaults). Masking runs before the tree; sim_th, depth and max_children are the three knobs of the algorithm itself. The worked examples below raise the threshold to st = 0.6 so that one short trace shows both a match and a miss.*

**Step 2, the token-count layer.** The children of the root are keyed by the number of tokens in the line. The assumption is that messages from one logging statement usually have the same token count. Remember this assumption, it is the one that fails later.

**Step 3, the preceding-token layers.** From there Drain descends by the literal tokens at the start of the line, on the assumption that early tokens are more likely to be constants. With tree depth $d$, the first $d-2$ tokens are encoded this way: of the $d$ layers below the root, one is the token-count layer and one is the leaf layer that holds the groups, which leaves $d-2$ layers for tokens. At depth 3, as in this tree, that is one token; Drain3 counts the root as a level too, so its default depth of 4 is this same tree. Two guards keep the tree from exploding:

- a token containing a digit does not get its own node; it goes to a special wildcard child instead. Without this rule a line like `120 bytes received` would create one node per possible byte count.
- a node may have at most `maxChild` children (100 in the paper's experiments and in Drain3). Once full, any non-matching token goes to the wildcard child.

**Animation: The parse tree growing over seven lines (depth 3)**
1. m1 open file a.txt ok. The tree is empty, so Drain creates the len 4 node, the open node and group C1 whose template is the line itself.
2. m2 open file b.txt ok reaches the same leaf. It matches C1 with simSeq 0.75, so position 2 becomes a wildcard: the template is now open file <*> ok.
3. m3 open file c.txt fail reaches the same leaf but scores only 0.50 against C1, below the threshold 0.6. A second group C2 is created inside the same leaf.
4. m4 close file a.txt ok has 4 tokens but a new first token, so Drain adds the close node and a new leaf under the existing len 4 node.
5. m5 and m6 are both read <NUM> bytes after masking, so they need a new token-count layer. They land in one group with simSeq 1.00: masking did the clustering for free.
6. m7 send <NUM> bytes to peer has 5 tokens. Seven messages have produced five templates, and the deepest path Drain ever walks is three nodes long whatever the group count.

**Step 4, token similarity.** The leaf holds a short list of candidate groups. Drain scores the line against each candidate template with `simSeq`: the fraction of positions where the two token sequences agree.

$$
\mathrm{simSeq}(\mathit{seq}_1, \mathit{seq}_2) = \frac{1}{n}\sum_{i=1}^{n} \mathrm{equ}\big(\mathit{seq}_1(i), \mathit{seq}_2(i)\big)
$$
*equ(t1, t2) is 1 when the tokens are equal and 0 otherwise, and n is the token count, which is the same for both sequences because of the token-count layer. Drain picks the candidate with the largest simSeq and accepts it only if simSeq is at least the threshold st.*

One detail that the formula hides and the Drain3 source makes explicit: a template position that already holds a wildcard is **skipped**, counted as a parameter rather than as a match, while the model is learning. So a template with many wildcards does not automatically beat a specific one. Among candidates that tie on `simSeq`, Drain3 breaks the tie toward the one with **more** wildcards, because it is the more general fit.

**Step 5, update.** On a match, Drain walks the two sequences and replaces every disagreeing position in the template with a wildcard. Templates therefore only ever lose tokens. On no match, it creates a group whose template is the line verbatim and adds the missing tree nodes along the path.

**Animation: simSeq against two candidates in one leaf, st = 0.6**
1. m8 open file d.txt fail has 4 tokens and starts with open, so it reaches the leaf that holds both C1 and C2. Both must be scored.
2. Against C1: positions 0 and 1 match, position 2 is a wildcard and is skipped as a parameter, position 3 disagrees (fail versus ok). simSeq = 2/4 = 0.50.
3. Against C2: positions 0, 1 and 3 match and only the file name disagrees. simSeq = 3/4 = 0.75, the best candidate and above st = 0.6.
4. C2 wins, so its template loses the disagreeing token: open file <*> fail. The ok path and the fail path stay separate templates, which is what you want for alerting.

**Predict:** Back at m3 open file c.txt fail, the only candidate was C1 open file <*> ok and simSeq was 0.50. We used st = 0.6 and got a second template. What template set do you get if you lower st to 0.5 instead?

*Answer:* `0.50` now clears the threshold, so m3 **joins** C1 and the update step wildcards the disagreeing position: `open file <*> ok` updated with `open file c.txt fail` gives `open file <*> <*>`.

One template now covers both success and failure. Every count built on it mixes them, and no alert can fire on the failure path, because that path no longer exists as a distinct event.

This is **under-partitioning**. Raise `st` and you over-partition instead: one logging statement splits into several templates and its counts scatter. The LogPAI industrial report names this exact case as an open problem, since parsers cannot tell a *state* variable such as ok versus error from an ordinary parameter.

> **warn:** Two failure modes follow from Drain's design, both named by its own authors after deploying it.
> 
> - **State variables.** `DB connection ok` and `DB connection error` differ in one token, exactly like a parameter does, so a low `st` merges them.
> - **Variable length.** One logging statement that prints a list emits lines with different token counts. Drain's first layer puts them in different subtrees, so one statement becomes many templates and no threshold repairs it.

> **key:** The one thing to remember: Drain bounds the work per line to a fixed tree walk plus a comparison against the few groups in one leaf, which makes its cost $O(n)$ in the number of lines as long as each leaf holds only a few groups. It buys that speed with two assumptions, that same-template lines share a token count and that early tokens are constants.

**Quiz:** A leaf holds the template `send <*> bytes to <*>`. A line `send 512 bytes to peer` arrives, with no masking configured. What is simSeq during learning, and does it match at the default sim_th of 0.4?
A. 0.60, because the two wildcard positions are skipped as parameters and 3 of the 5 positions match literally; it matches
B. 1.00, because wildcards match anything; it matches
C. 0.00, because the template contains wildcards that cannot equal a literal token; it does not match
D. 0.40, exactly at the threshold, so the behaviour is undefined

*Answer:* A. 0.60, because the two wildcard positions are skipped as parameters and 3 of the 5 positions match literally; it matches. The line has 5 tokens: send, 512, bytes, to, peer. The template has wildcards at positions 1 and 4, which are skipped and counted as parameters, and literal matches at send, bytes and to. simSeq = 3/5 = 0.60, above 0.4, so it matches. Wildcards do not count as matches while the model learns, which is why a very general template does not automatically swallow every line.

**Quiz:** Your service logs lines that begin with a request id, as in `7f3a9c GET /v1/users 200`. You run Drain with no masking. What goes wrong, and which guard limits the damage?
A. Nothing: the token-count layer separates the lines correctly
B. Each distinct id would create its own internal node, but tokens containing a digit go to the shared `*` child instead, and maxChild caps the rest
C. simSeq drops below any usable threshold, so Drain creates one group per line and no guard helps
D. The tree grows deeper on every new id until the fixed depth is exceeded and Drain fails

*Answer:* B. Each distinct id would create its own internal node, but tokens containing a digit go to the shared `*` child instead, and maxChild caps the rest. The prefix layers key on literal tokens, so a leading id would branch the tree once per id. Drain sends any token containing a digit to a special wildcard child, and caps a node at maxChild children (100), after which non-matching tokens also go to that wildcard child. Depth is fixed, so the tree never gets deeper. A masking rule for request ids is still the better fix.

## Lesson 3: Spell: templates from the longest common subsequence

Spell (Du and Li, at ICDM 2016, the IEEE International Conference on Data Mining) attacks the same problem from a different angle, and its name says how: *Streaming structured Parser for Event Logs using LCS*.

The observation is that in most logging statements the constant part is the **majority** of the tokens and the parameters are a small minority. So if two lines come from the same statement and differ only in their arguments, the **longest common subsequence** of the two token sequences is very likely to be exactly the constant part.

A subsequence keeps order but may skip positions, which is the key difference from Drain's position-by-position comparison. The LCS of the sequences $1,3,5,7,9$ and $1,5,7,10$ is $1,5,7$. Nothing requires the two sequences to have the same length, so Spell has no token-count assumption to violate.

Spell keeps a list called `LCSMap` of `LCSObject` entries. Each one holds an `LCSseq` (the current template) and the line ids that matched it. For a new line $s$ it computes $\ell_i = |\mathrm{LCS}(q_i, s)|$ against every template $q_i$, keeps the largest, and accepts it when it clears a threshold.

$$
\ell_j = \max_i \big|\mathrm{LCS}(q_i, s)\big| \;\ge\; \tau = \frac{|s|}{2}
$$
*Spell's default threshold tau is half the length of the arriving line. If the best template shares at least half of the new line's tokens in order, they are treated as the same message type; otherwise the line becomes a new LCSObject whose template is the line itself.*

The LCS length comes from the standard dynamic program. With sequences $a$ and $b$, fill a table where $T[i][j]$ is the LCS length of the first $i$ tokens of $a$ and the first $j$ of $b$:

- if $a_i = b_j$ then $T[i][j] = T[i-1][j-1] + 1$,
- otherwise $T[i][j] = \max(T[i-1][j],\, T[i][j-1])$.

With $m_1$ and $m_2$ the token counts of the two sequences, the table has $m_1 \times m_2$ cells and each takes constant work, so one comparison costs $O(m_1 m_2)$. Drain's `simSeq` walks both sequences once, which is $O(m_1 + m_2)$. This is precisely why Drain is faster: in the ICWS evaluation it cut Spell's running time by 51.85 to 81.47 percent across five datasets.

**Animation: LCS table for a 4-token template and a 3-token line**
1. Rows are the existing template q = open file a.txt ok, columns the arriving line s = open file ok. Note the lengths differ: 4 tokens against 3. The first row and column are the empty prefixes.
2. Cell (open, open): the tokens are equal, so the value is the diagonal neighbour plus one, 0 + 1 = 1.
3. Cell (a.txt, file): the tokens differ, so take the larger neighbour, max(T above = 2, T left = 1) = 2. The extra token in q costs nothing, it is simply skipped.
4. Cell (ok, ok): equal tokens again, so 2 + 1 = 3. The bottom right corner is the LCS length, 3. Since tau = |s|/2 = 1.5 and 3 is at least 1.5, the line matches this template.
5. Backtracking from the corner follows the matches (open, file, ok) and skips a.txt. Spell writes a wildcard where the sequences disagree, giving the template open file <*> ok.

Two rules complete the update.

**Wildcards from backtracking.** Spell writes a wildcard, the asterisk `*`, at the places where the two sequences disagree and merges consecutive wildcards into one. The paper's own example: with $q$ = `Command Failed on: node-235 node-236` (5 tokens) and $s$ = `Command Failed on: node-127` (4 tokens), the LCS has length 3, which clears $\tau = 2$, and the new template is `Command Failed on: *`, the three shared tokens followed by one wildcard. That wildcard absorbed one token on one side and two on the other, so this template matches lines of several lengths.

**Tie-break.** When several templates tie on LCS length, Spell takes the one with the **smallest** $|q_j|$, the shortest template, because it has the higher set similarity with the new line.

**Predict:** Spell's template `Command Failed on: *` now matches lines with 4 tokens and lines with 5. Drain would have put those lines in different subtrees. Which parser handles a logging statement that prints a variable-length list better, and what does the other one lose?

*Answer:* **Spell**, because the wildcard spans a variable number of tokens. Drain's first tree layer is keyed on the token count, so one such statement becomes several templates and the counts for that event split across them. The Drain authors list this as an open problem in their industrial report; the original Drain paper had suggested simple postprocessing as a repair.

There is a price. Because a Spell wildcard can swallow any number of tokens, two genuinely different statements can collapse into one template. The Drain paper says as much: Spell is accurate but its purely LCS-based strategy "can lead to under-partitioning".

Running the LCS dynamic program against all $m$ stored templates, for lines of about $n$ tokens, would be $O(m \cdot n^2)$ per line, so Spell adds a prefilter. Templates are indexed in a **prefix tree**, and for a new line $\sigma$ Spell looks for a stored template $str_i$ that is a *subsequence* of $\sigma$ whose length is at least half the length of the line, $|str_i| \ge |\sigma|/2$, the same half-length rule as $\tau$. Walking the tree while advancing a pointer through $\sigma$ costs $O(n)$, which is optimal because every token must be read once.

The prefix tree is not exact: it returns *a* qualifying template, not the longest one. The paper measures the cost of that on the Los Alamos high-performance computing (HPC) log (433,490 records): the template returned by the prefix tree, when one is found, is 100 percent identical to what the exhaustive loop returns. About 8 percent of lines miss the tree and are caught by a simple linear loop over the templates; fewer than 0.1 percent miss both, and for those Spell first screens candidates by Jaccard similarity over token sets (shared distinct tokens divided by all distinct tokens of the two lines) and runs the dynamic program only on templates sharing more than half their tokens.

**Animation: Prefix-tree prefilter: finding ABC inside ABPC**
1. Four stored templates indexed as a prefix tree: ABC, ACD, AD and EF. Each letter stands for one token. The arriving line is ABPC, where P is an unseen token.
2. First token of the line is A. The E branch cannot start with A, so the whole EF subtree is pruned without any LCS computation.
3. Second token is B, which matches the B child. The A to C and A to D branches are not explored: the walk descends into the first child that matches, which is what keeps it linear in the line length.
4. Third token is P, which matches no child of B. In a subsequence walk that is allowed: advance only the line pointer and mark P as a parameter.
5. Fourth token C reaches the end of ABC. |ABC| = 3 is at least |ABPC|/2 = 2, so the message type is ABC with P as its parameter, found in O(n) with no dynamic programming table at all.

**Quiz:** The prefix tree holds templates DA and ABC, and the line DAPBC arrives. The paper notes the prefix tree returns DA here rather than ABC. Why is that approximation acceptable in Spell?
A. DA is the correct answer: it is the longest template that is a subsequence of DAPBC
B. A subsequence match is unique, so DA must be the only candidate
C. Returning DA is a bug that Spell fixes by always falling back to the exhaustive loop
D. The walk is greedy from the root, so it takes the first matching path; that is almost always right because parameters sit near the end of a line, and the full loop runs when it finds nothing

*Answer:* D. The walk is greedy from the root, so it takes the first matching path; that is almost always right because parameters sit near the end of a line, and the full loop runs when it finds nothing. The prefix tree guarantees only that it returns some template that is a subsequence, not the longest. Spell accepts the approximation because parameters cluster near the end of log lines, and it measured a 100 percent agreement with the exhaustive loop on a 433,490-record HPC log. When neither the tree nor the simple loop finds a template, fewer than 0.1 percent of lines, the full search runs with a Jaccard screen first. Here DA is also shorter than half of DAPBC (2 tokens against 2.5), so the length check rejects it and the loop finds ABC.

**Quiz:** Which comparison between Drain and Spell matches what the benchmarks actually report?
A. Spell is both more accurate and faster, which is why Drain3 exists as a rewrite of Spell
B. simSeq is O(m1 + m2) against LCS at O(m1 x m2), so Drain cut running time by 51.85 to 81.47 percent on five datasets, and averaged 0.865 group accuracy to Spell's 0.751 over 16 datasets
C. Both parsers produce identical templates and differ only in implementation language
D. Spell cannot run online because the LCS table needs the whole log

*Answer:* B. simSeq is O(m1 + m2) against LCS at O(m1 x m2), so Drain cut running time by 51.85 to 81.47 percent on five datasets, and averaged 0.865 group accuracy to Spell's 0.751 over 16 datasets. Both are online. Drain is cheaper because a positional comparison is linear while LCS is quadratic in the token counts. Group accuracy, which lesson 4 defines, is the share of lines grouped exactly as hand labels group them, and Drain led on it in the logparser benchmark. Spell's edge is structural: its wildcards span variable token counts, which Drain's token-count layer cannot express.

## Lesson 4: How accurate is this really, and by which metric

Every parser's paper reports that it wins. To compare them you need one implementation suite, one set of labelled logs and one metric. The LogPAI group built all three:

- **logparser**, an open-source toolkit with 13 parsers behind a single input and output interface (about 11.7 thousand lines of Python at the time of the 2019 report),
- **loghub**, a collection of real logs from 16 systems (later 19), 440 million messages and 77 GB, spanning distributed systems, supercomputers, operating systems, mobile systems, server applications and standalone software,
- a labelled benchmark: 2,000 randomly sampled lines per dataset with hand-labelled ground-truth templates.

The 2019 benchmark paper calls its metric **parsing accuracy**, and defines it as the fraction of messages whose parsed template corresponds to the *same group of messages* as the ground truth. Later work renamed this **group accuracy (GA)** and credits it to that paper.

$$
\mathrm{GA} = \frac{\#\{\text{messages whose template groups them exactly as the ground truth does}\}}{\#\{\text{messages}\}}
$$
*Group accuracy. A partially correct template counts as wrong. The benchmark paper's own example: a sequence of three messages whose true events are E1, E2, E2 is parsed as E1, E4, E5; GA is 1/3, because the second and third are no longer grouped together.*

> **warn:** Vocabulary trap. "Parsing accuracy" in the 2019 benchmark means grouping, not token-level correctness. Modern papers reserve **PA**, short for parsing accuracy, for the stricter message-level metric where every static token *and* every parameter must be identified correctly, and use **GA** for grouping. A number quoted without its metric is worthless, so always ask: grouping or tokens, per message or per template?

This chart adds older parsers from the same benchmark; three of them are worth knowing. **IPLoM** (Iterative Partitioning Log Mining, 2009) splits lines by token count, then by the token position most likely to hold constants, then by mappings between columns. **AEL** (from the 2008 paper Abstracting Execution Logs to Execution Events) replaces likely variable values with placeholders using hand-written heuristics, then groups lines that become identical. **LogSig** (2011) turns each line into ordered word pairs and clusters the lines into a number of groups, k, that the user must choose in advance.

**Animation: Average group accuracy over 16 loghub datasets**
1. Averages from the logparser benchmark, parsers in ascending order. Drain leads at 0.865, then IPLoM 0.777, AEL 0.754 (not shown) and Spell 0.751. The weakest, LogSig, sits at 0.482.
2. The two highlighted bars are the parsers from this course. Drain also showed the smallest variance across datasets, which is why the paper recommends it and why its authors shipped it at Huawei.

That single average is the number people quote, and it is the most misleading number in the field. Look at one parser across datasets instead of one dataset across parsers.

**Animation: Drain's group accuracy, dataset by dataset**
1. Drain alone, one tuning procedure, seven of the sixteen datasets: 0.998, 0.997, 0.967, 0.963, 0.787, 0.690, 0.527. A spread of 0.471 between best and worst.
2. HDFS and Apache error logs have few, simple templates, so several parsers hit 1.000 on them. Mac has 341 templates in a 2,000-line sample and Linux 118: more templates and more structure means lower accuracy.
3. The benchmark's own conclusion: no parser performs well on all log data, so try several parsers on your own logs before choosing. Proxifier (logs from a proxy client) is the counterexample to every ranking, with LogSig the best parser there at 0.967.

There is a second, deeper problem: GA and PA count **messages**, so they are dominated by whichever templates are frequent. Suppose 95 percent of your messages come from 1 percent of your templates (heartbeats, request logs). A parser that gets only those right scores GA = 0.95 while mis-parsing 99 percent of your template set, including every error-level template you would actually page on.

So recent work measures per **template**. Khan and colleagues (ICSE 2022, the International Conference on Software Engineering) proposed template accuracy, which scores each template once whatever its frequency, and argued that earlier comparisons used inconsistent metrics, had incorrect ground-truth templates, and said nothing about *which* templates were wrong.

The ISSTA 2024 re-evaluation (ISSTA is the International Symposium on Software Testing and Analysis) scores both as **F1** scores; Khan and colleagues had already done this for templates, and the re-evaluation adds it for grouping. F1 combines a **precision** P, the fraction of the templates the parser produced that are correct, with a **recall** R, the fraction of the true templates it found, as their harmonic mean $2PR/(P+R)$. The harmonic mean is used instead of the plain average because it stays low when either side is low: precision 1.0 with recall 0.1 gives 0.18, not 0.55. Here a produced template is correct when it groups its messages exactly as the ground truth does; $N_c$ counts those, $N_p$ counts all produced templates and $N_g$ the ground-truth templates.

$$
\mathrm{PGA} = \frac{N_c}{N_p}, \qquad \mathrm{RGA} = \frac{N_c}{N_g}, \qquad \mathrm{FGA} = \frac{2 \cdot \mathrm{PGA} \cdot \mathrm{RGA}}{\mathrm{PGA} + \mathrm{RGA}}
$$
*PGA, precision of group accuracy, is N_c over N_p. RGA, recall of group accuracy, is N_c over N_g. FGA is their harmonic mean. FTA, the F1 of template accuracy, uses a stricter notion of correct: the template's tokens must match too.*

The re-evaluation also rebuilt the benchmark. **Loghub-2.0** has 14 fully annotated datasets averaging 3.6 million lines and 249 templates each, against 2,000 lines and 82 templates in the old samples. On that benchmark:

- FGA is almost always lower than GA, and the gap widens with imbalance. For AEL the gap grows from about 0.1 on the small samples to about 0.3 on the large ones.
- Drain, the best parser by FGA on the small samples, drops from about 0.75 to about 0.55.
- Variance across datasets rises for most parsers, on every metric.
- 9 of the 15 parsers could not finish all 14 datasets within a 12-hour budget. Accuracy you cannot compute at your log rate is not accuracy you have. Since that re-evaluation the highest Loghub-2.0 scores have come from parsers that use a large language model behind a cache of templates, so the model runs only on lines no cached template matches (LILAC, FSE 2024, is one), and Drain remains the fast baseline they are measured against.

**Quiz:** A vendor says their parser reaches 0.95 accuracy on your logs. Which single follow-up question is most likely to change your decision?
A. Which programming language is it written in?
B. Is that per message or per template, and does correct mean grouped correctly or every token identified correctly?
C. What similarity threshold did you use?
D. How many datasets did you average over?

*Answer:* B. Is that per message or per template, and does correct mean grouped correctly or every token identified correctly?. Message-level grouping metrics are dominated by frequent templates: 0.95 is reachable by parsing only the 1 percent of templates that carry 95 percent of the volume. Template-level FGA and the token-exact FTA are far stricter, and Drain's FGA falls from about 0.75 to 0.55 when moving from 2,000-line samples to fully annotated million-line logs. The threshold and the language matter much less than knowing what the number counts.

**Quiz:** You parse 2,000 lines. The ground truth has 40 templates. Your parser emits 60 templates, of which 30 group their messages exactly as the ground truth does. What are RGA and PGA?
A. RGA = 30/40 = 0.75 and PGA = 30/60 = 0.50, so FGA = 0.60
B. RGA = 30/60 = 0.50 and PGA = 30/40 = 0.75, so FGA = 0.60
C. RGA = PGA = 30/2000 = 0.015
D. RGA = 40/60 = 0.67 and PGA = 1.0, because every ground-truth template was covered

*Answer:* A. RGA = 30/40 = 0.75 and PGA = 30/60 = 0.50, so FGA = 0.60. Recall divides the correct templates by the ground-truth count (30/40 = 0.75) and precision divides by what the parser produced (30/60 = 0.50). Their harmonic mean is 2 x 0.75 x 0.50 / 1.25 = 0.60. Emitting too many templates, which is what over-partitioning does, is punished by precision; merging templates is punished by recall.

## Lesson 5: From templates to counts, time series and alerts

A parsed log line is a structured record: a timestamp, a **template id**, the ordered list of extracted **parameters**, and whatever header fields the format carried (level, component, host). That record is what makes analytics possible, because a template id is a low-cardinality categorical value (one of a few thousand, at most tens of thousands, of ids; cardinality is the number of distinct values) where the raw line was unique text.

Two ways to aggregate them, and both appear in the literature.

- **By identifier.** Some parameter identifies a unit of work: `block_id` in HDFS logs, `instance_id` in OpenStack, a cloud computing platform, a request id in a web service. Group the records by it and you get one sequence of events per unit of work, even though concurrent units interleaved in the file.
- **By time window.** Count each template per minute and you get one time series per template.

Grouping by identifier and counting gives the **event count matrix** that Xu and colleagues introduced and the Drain paper reuses: one row per unit of work, one column per template, each cell the number of times that template fired for that unit.

To score the rows, the Drain paper follows Xu and colleagues. First it reweights the columns with **TF-IDF**, term frequency times inverse document frequency, borrowed from text search: each count is multiplied by $\log(N/n_t)$, where $N$ is the number of rows and $n_t$ the number of rows in which template $t$ fires at all. A template that fires for every block gets $\log 1 = 0$ and drops out; a rare one gets a large weight.

Then it uses **PCA**, principal component analysis, which finds the few directions along which normal rows vary the most. Those directions span the *normal subspace*; each row is projected onto it, and a row whose leftover part (its distance from that subspace) is unusually large is flagged. Concretely, the directions are the top eigenvectors of the covariance matrix of the rows, the squared length of the leftover part is called the squared prediction error, and Xu and colleagues flag a row when it exceeds a threshold from a statistical test called the Q-statistic.

**Animation: Event count matrix: blocks by template**
1. A simplified five-block slice, with invented counts in the shape of the real HDFS task. Each row is one block id, each column one template, each cell a count. The text is gone; only structure is left.
2. Healthy blocks look alike: three replicas, so T1, T2 and T3 each fire three times and the exception template never fires. Column T1 is constant, so it carries no information about which block is broken.
3. Block D is the outlier: only one completion against three receipts, and two exceptions. No single cell is impossible; it is the row as a whole that is wrong, which is why this is a vector anomaly detection problem.
4. The pipeline from here is the one from your anomaly detection course, applied to these rows: reweight the columns (the Drain paper uses TF-IDF so common templates count for less), then score rows with PCA and flag the far ones.

The real version of that matrix in the Drain paper: an HDFS log recording operations on **575,061 blocks** with **29 template types**, of which **16,838 blocks** were hand-labelled anomalous. Those rows go through the TF-IDF weighting and PCA scoring described above.

The interesting part of their experiment is that they held the detector fixed and changed only the parser: Drain, Spell, IPLoM, or SHISO, another online parser, from a 2013 paper titled Incremental Mining of System Log Format. Parsing errors propagate straight into the alert queue.

**Animation: Same detector, different parser: HDFS anomaly detection**
1. True anomalies detected, in thousands, out of 16,838 labelled ones. All four parsers land within about 500 of the perfectly parsed baseline: recall sits near 0.64, and the gap to 1.0 is the detector's fault, not the parser's.
2. False alarms on the same axis look like nothing. Rescale to read them.
3. Rescaled: Drain, Spell, IPLoM and the correct parse all produce about 0.28 thousand false alarms. SHISO produces 1.907 thousand, nearly 7 times more, despite a respectable 0.93 parsing accuracy (the Drain paper's pairwise F-measure). Every one of those is an engineer reading a log by hand.

> **key:** Parsing accuracy is not the goal; downstream behaviour is. SHISO scored 0.93 on the Drain paper's accuracy metric, a pairwise F-measure, and still produced 7 times the false alarms, because the templates it got wrong were ones the detector was sensitive to. Always evaluate a parser change by re-running the task that consumes its output.

Grouping by time window instead gives one counter per template per minute. Now every tool you already own applies: thresholds, seasonal baselines, robust z-scores. Take the modified z-score from your anomaly detection course on a six-minute baseline: it uses the median $\tilde{x}$ and the median absolute deviation $\mathrm{MAD}$ (the median of each count's distance from the median), and scales each count's distance from the median by 0.6745 over MAD. The constant 0.6745 rescales MAD to standard deviation units: for normally distributed data the MAD is about 0.6745 standard deviations, because 0.6745 is the 75th percentile of the standard normal. Multiplying by 0.6745 and dividing by MAD is the same as dividing by MAD over 0.6745, about 1.4826 times MAD, which is an outlier-resistant estimate of the standard deviation. So the result reads like an ordinary z-score, a distance from the center measured in standard deviations, and the usual alert cut is 3.5, the cutoff Iglewicz and Hoaglin recommend for flagging potential outliers:

$$
z_i = \frac{0.6745\,(x_i - \tilde{x})}{\mathrm{MAD}}
$$
*Applied per template, to the per-minute count of that template. Three kinds of event are worth alerting on: a count that spikes, a count that collapses, and a template that has never been seen before.*

**Animation: Per-minute counts for three templates during an incident**
1. Minute 0. Receipts and completions run in step near 120 per minute; the exception template does not fire at all. Its count of zero is a fact about the system, not missing data.
2. Minutes 0 to 5 are the baseline. T1 has median 120.5 and MAD 1.5; T2 has median 120.0 and MAD 1.0. Both are quiet: no minute in the window exceeds a modified z of 2.1.
3. Minute 6. T2 collapses to 60, a modified z of -40.5, far past the usual cut of 3.5. T3 fires 14 times, its first appearance ever. Two independent signals in the same minute.
4. Minute 7. T2 falls to 12 (z = -72.8) while T3 climbs to 96. T1 never moves: receipts still arrive, they just stop completing. The template-level view localizes the fault to one code path.

> **warn:** T3's baseline is all zeros, so its MAD is 0 and the modified z-score divides by zero. Never let a never-fired template be scored this way: handle it with a separate **first-seen** rule that alerts the first time a template id appears, or when a template's lifetime count crosses a small bound. A miner that reports a new template id gives you that signal for free.

Counts throw away order. The sequence of templates per unit of work carries more: DeepLog (Du, Li, Zheng and Srikumar, at CCS 2017, the ACM Conference on Computer and Communications Security) treats the stream of template ids, which it calls log keys, as a language and trains an LSTM, a recurrent network that carries state along a sequence, on normal executions only. At detection time it feeds in the last $h$ keys and gets back a probability for each of the $n$ possible next keys, conditioned on those $h$:

$$
\Pr\big[m_t \mid m_{t-h}, \ldots, m_{t-1}\big] = \{k_1 : p_1,\; \ldots,\; k_n : p_n\}
$$
*A key is treated as normal when it is among the g most probable candidates, and abnormal otherwise. Raising g treats more next keys as normal, so fewer are flagged: it buys precision at the cost of recall, and g above 1 is needed because several continuations can be legitimate, for example waiting for a host and connecting to it.*

On the same HDFS log, trained on fewer than 1 percent of the normal entries, DeepLog reached an F-measure (the F1 score from lesson 4) of 96 percent, the best overall performance in its comparison against PCA, invariant mining and an N-gram baseline. Invariant mining learns linear rules among template counts, such as every open being matched by a close; the N-gram baseline predicts the next key from counts of the few keys before it. Its parser was Spell, and later studies temper the result: simple methods also reach high detection rates on HDFS (Landauer and colleagues, FSE 2024), and DeepLog-style models score much lower when training data is taken in time order instead of at random (Le and Zhang, ICSE 2022), so treat 96 percent as a best case.

Note the dependency chain. The LSTM's vocabulary *is* the template set. If the parser splits one template into two, the model sees a word it was never trained on; if it merges two, the model loses the ability to distinguish them. Everything in this lesson sits downstream of the previous three.

**Quiz:** Your per-template counters show T2 done collapsing while T1 recv holds steady, and a brand new template T3 exc appearing. What does the pair of signals tell you that a single total-log-volume alert could not?
A. Nothing extra: total volume would have dropped too
B. Only that something changed, since template counts cannot be attributed to code paths
C. That work is still arriving but stopped completing, and a previously unseen code path is now executing, which localizes the fault to one logging statement and its callers
D. That the parser is drifting and the templates should be recomputed

*Answer:* C. That work is still arriving but stopped completing, and a previously unseen code path is now executing, which localizes the fault to one logging statement and its callers. Total volume barely moves here: T1 is flat and T2's loss is partly replaced by T3's gain. Per-template series separate arrival from completion and surface the new error path. A new template id outside a deploy is one of the strongest signals in log analytics, which is why it deserves its own first-seen rule rather than a z-score.

**Quiz:** You switch parsers and your DeepLog-style sequence model's false positive rate explodes overnight, even though the new parser scores higher group accuracy on the benchmark. What is the most likely cause?
A. The new parser is slower, so events arrive out of order
B. The new parser assigns different template ids, so the model's vocabulary no longer matches the stream and it sees unfamiliar keys
C. Group accuracy is irrelevant to sequence models
D. The LSTM needs retraining on every release regardless of the parser

*Answer:* B. The new parser assigns different template ids, so the model's vocabulary no longer matches the stream and it sees unfamiliar keys. The model's vocabulary is the template set it was trained on. A different parser splits, merges and renumbers templates, so sequences that were normal now contain keys the model never saw. This is why template ids must be stable artifacts, and why a parser swap requires retraining every model downstream of it, whatever the benchmark says.

## Lesson 6: Drift when a release changes the format, and a pipeline that holds

A release lands. Someone changes `"open file %s ok"` to `"open file %s ok in %d ms"`. Nothing is broken, nothing is logged about it, and your log analytics quietly changes meaning.

Follow it through Drain. The new line has 7 tokens instead of 4, so it does not even reach the old group's leaf; a new group is created. The old template's count falls to zero and the new one's rises from zero. Any dashboard keyed on the old template id flatlines, any detector trained on it sees a dead feature, and the first-seen rule from the last lesson fires. That last part is the good news: **drift is detectable**, if your parser tells you when its model changes.

Drain3 exposes exactly that. Every `add_log_message` call returns a `change_type`, which is one of three values: `cluster_created` (a template id you have never seen), `cluster_template_changed` (an existing template lost a token to a wildcard) or `none`. The first two are the events worth routing to an alert, and they are cheap because they are already computed.

```
from drain3 import TemplateMiner
from drain3.template_miner_config import TemplateMinerConfig

cfg = TemplateMinerConfig()
cfg.load("drain3.ini")       # sim_th 0.4, depth 4, max_children 100, masking rules
miner = TemplateMiner(config=cfg)

for line in sys.stdin:
    r = miner.add_log_message(line.rstrip())
    if r["change_type"] != "none":
        emit_drift_event(r)      # cluster_created or cluster_template_changed
    record(ts=now(), template_id=r["cluster_id"],
           params=miner.extract_parameters(r["template_mined"], line))

# after a release that adds a duration to one message:
# {"change_type": "cluster_created", "cluster_id": 41, "cluster_size": 1,
#  "template_mined": "open file <*> ok in <:NUM:> ms", "cluster_count": 38}
```
*The learning path. Drain3 also offers miner.match(line), an inference-only call that matches against previously learned templates and returns None rather than creating anything, so a serving path can be frozen while a separate trainer learns.*

**Animation: What a release does to one template's lane**
1. Before the release. Template 7 open file <*> ok has fired steadily for as long as the model has existed, and nothing else is in play.
2. At minute 10 the new binary rolls out. The message now carries a duration, so it has 7 tokens instead of 4, lands in a different subtree and becomes template 41. Template 7 stops dead.
3. Two alerts fire within a minute of each other: cluster_created for template 41, and a count collapse on template 7. Both are correct and both are noise, because nothing is actually wrong.
4. The fix is operational, not algorithmic: correlate drift events with the deploy, record that 41 supersedes 7, and carry the old series forward. Treat an unexplained cluster_created at any other time as a real signal.

Drift is not an occasional event; it is the steady state. The Drain paper's motivation cites systems adding hundreds of new logging statements per month, and the loghub numbers say the same thing from the other direction: the longer you watch, the more templates you find. Thunderbird shows 149 templates in 2,000 lines and 1,241 in 16.6 million.

An unbounded template set is a memory leak, so Drain3 adds `max_clusters`. When the cap is reached, new templates evict old ones by **least recently used**, which keeps the model tracking the current shape of the stream. Two consequences to design around:

- an evicted template's id is never issued again, since ids come from a counter, but the format it described gets a **new** id the next time it appears. If your dashboards need stable ids, keep your own mapping from template text to a stable id, and update the text on `cluster_template_changed`, so a template that gains a wildcard keeps its id.
- state must be **persisted**. Drain3 snapshots its model to a file, Redis (an in-memory key-value store) or Kafka (a distributed, append-only message log) and reloads it at startup; without that, a restart renumbers every template and every downstream series breaks.

> **warn:** The misconception that costs the most: that a template id is a stable name for a logging statement. It is a name for a *cluster*, and clusters split, merge, get wildcarded and get evicted. Anything long-lived (a dashboard, an alert rule, a trained model) must key on a persisted id you control, updated on every template change and carried across releases by an explicit supersedes relation, not on whatever integer the miner handed out last Tuesday.

**Animation: The production pipeline, end to end**
1. Ingest. A shipper on each node forwards lines to a central service, which is why the parser must be online: there is no moment at which the whole log is available.
2. Mask, then parse, once per line on the hot path, and keep the raw line so you can re-parse when the model changes. This stage sets your ceiling: a system producing 50 GB per hour needs 33,000 to 56,000 lines per second from a fixed tree walk plus a few comparisons.
3. Two stores, wildly different sizes. Templates are thousands of rows and change rarely, so they are cheap to version and diff. Events are billions of rows and are append-only.
4. Counts are derived, so keep them derived. Aggregate events by template and minute, feed the series to the detector, and page from there rather than from raw text.
5. Queries go to both stores: find the template by its constant text, then fetch its events and parameters. This is the step the raw-text era could not do, because there was nothing to group by.

The LogPAI team reported what it took to run this at Huawei, on a product generating **terabytes of logs per day** with over **ten thousand templates**. Four changes, all of them outside the algorithm:

1. **Preprocessing.** Mask common parameters (IP, package name, number, file path) first. Some of the regexes were lifted straight from the existing rule base.
2. **Deduplication.** Many messages are pure constants, and masking creates even more duplicates. Collapsing them shrinks the input a lot.
3. **Partitioning.** Messages of different verbosity levels and components come from different logging statements, so split the stream by level and component and parse each part separately. One hard problem becomes many easy ones.
4. **Parallelization.** That partitioning is also the parallelization key; they ran Drain on Spark over it.

The result: Drain in production for over a year at over 90 percent accuracy.

Shipped products do the same thing under other names (Datadog's log patterns, Splunk's `cluster` command, the `pattern` command in CloudWatch Logs Insights, the Patterns tab in Grafana's Logs Drilldown), and their defaults are worth knowing because they are the same knobs; here are two in detail.

- **Grafana Loki** has an optional *pattern ingester* that receives data from the ingesters and "uses a drain algorithm to identify related logs that share the same pattern" and maintains their counts over time. It is disabled by default, patterns are ephemeral and mined from roughly the previous three hours, and you read them from `/loki/api/v1/patterns` with a stream selector, a label filter that picks which log streams to read.
- **Elasticsearch** has a `categorize_text` aggregation. Its `ml_standard` tokenizer behaves like a whitespace tokenizer but drops tokens that look like hexadecimal numbers, which is masking; `categorization_filters` are your domain regexes; and `similarity_threshold` is a close cousin of `st` (it weights tokens), defaulting to 70 out of 100, where higher means narrower categories and more memory. Each bucket returns the common tokens as its `key`, plus a `regex` and a `max_matching_length` so short categories do not swallow long messages.

> **key:** The whole course in one line: a log template is the cheapest useful abstraction over log text, and, for text you cannot restructure at the source, the only one that turns an unbounded stream of unique strings into a small set of countable events. Everything after it, counting, baselining, sequence models, dashboards, inherits both its power and its errors.

**Quiz:** You cap Drain3 at max_clusters = 5000 with LRU eviction, and persist nothing. You restart the service. What breaks?
A. Nothing: the tree is rebuilt from the stream within a few seconds
B. Only the counts for templates that had been evicted before the restart
C. Parsing accuracy, because the LRU cache warms up in a different order
D. Every template id is reassigned from scratch, so every stored series, dashboard and trained model keyed on those ids silently refers to the wrong template

*Answer:* D. Every template id is reassigned from scratch, so every stored series, dashboard and trained model keyed on those ids silently refers to the wrong template. Template ids are assigned by an incrementing counter as clusters are created. Without a persisted snapshot a restart renumbers everything in whatever order the stream happens to arrive, so id 7 now means something else. Drain3 exists partly to solve this: it snapshots state to a file, Redis or Kafka and reloads on startup. Accuracy itself recovers quickly; identity does not.

**Quiz:** Your log volume quadruples and the parser falls behind. Which of the Huawei deployment's four measures gives both a throughput win and an accuracy win?
A. Partitioning by verbosity level and component, since different levels and components come from different logging statements: fewer candidates per partition, and the partitions parse in parallel
B. Raising the similarity threshold so fewer comparisons are needed
C. Reducing the tree depth to shorten every walk
D. Sampling one line in four and extrapolating the counts

*Answer:* A. Partitioning by verbosity level and component, since different levels and components come from different logging statements: fewer candidates per partition, and the partitions parse in parallel. Partitioning narrows the search space, which speeds parsing, and it also removes the chance of merging templates across components, which helps accuracy. It is also the parallelization key they used with Spark. Threshold and depth are accuracy trade-offs, not free wins, and sampling destroys exactly the rare error templates you most want to count.

## Sources

- [He, Zhu, Zheng, Lyu: Drain, An Online Log Parsing Approach with Fixed Depth Tree (ICWS 2017)](https://jiemingzhu.github.io/pub/pjhe_icws2017.pdf)
- [Du, Li: Spell, Streaming Parsing of System Event Logs (ICDM 2016)](https://www.cs.utah.edu/~lifeifei/papers/spell.pdf)
- [Zhu et al.: Tools and Benchmarks for Automated Log Parsing (ICSE-SEIP 2019)](https://arxiv.org/abs/1811.03509)
- [Jiang et al.: A Large-Scale Evaluation for Log Parsing Techniques, How Far Are We? (Loghub-2.0, ISSTA 2024)](https://arxiv.org/abs/2308.10828)
- [Zhu et al.: Loghub, A Large Collection of System Log Datasets](https://arxiv.org/abs/2008.06448)
- [Khan, Shin, Bianculli, Briand: Guidelines for Assessing the Accuracy of Log Message Template Identification (ICSE 2022)](https://conf.researchr.org/details/icse-2022/icse-2022-papers/65/Guidelines-for-Assessing-the-Accuracy-of-Log-Message-Template-Identification-Techniqu)
- [logparser: 13 log parsers behind one interface (LogPAI)](https://github.com/logpai/logparser)
- [Drain3 source and configuration reference](https://github.com/logpai/Drain3)
- [Du, Li, Zheng, Srikumar: DeepLog, Anomaly Detection and Diagnosis from System Logs (CCS 2017)](https://www.cs.utah.edu/~lifeifei/papers/deeplog.pdf)
- [Elasticsearch categorize_text aggregation reference](https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-categorize-text-aggregation)
- [Grafana Loki components: the pattern ingester](https://grafana.com/docs/loki/latest/get-started/components/)
- [Grafana Logs Drilldown: log patterns](https://grafana.com/docs/grafana/latest/explore/simplified-exploration/logs/patterns/)
