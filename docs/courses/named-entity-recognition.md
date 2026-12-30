# Named entity recognition: tagging spans in text

Turn free text into typed spans: BIO and BIOES tag sets, entity-level micro F1 with exact match, CRF transitions and Viterbi by hand, BERT taggers with subword alignment, and weak supervision on logs.

Applied AI · Core · 6 lessons · about 78 minutes · https://devdump.katkode.com/courses/named-entity-recognition

Prerequisites: [Embeddings and representation learning: from IDs to vectors](https://devdump.katkode.com/courses/study-embeddings-and-representation-learning.md)

## What you will learn

- Explain why NER is per-token labelling plus a span decoder, and why a tag set needs a B marker at all.
- Compute entity-level micro precision, recall and F1 with exact span match, and say why one boundary error costs two.
- Run Viterbi by hand on a 3 token, 3 label table and explain what a CRF transition matrix adds over independent softmaxes.
- Align word-level labels to WordPiece tokens for a BERT tagger and evaluate back at the word level.
- Pick between gazetteers, weak supervision and fine-tuning when labels are scarce in a new domain such as logs.

## Lesson 1: The task: pull typed spans out of running text

Named entity recognition (NER) takes a piece of text and returns the typed spans inside it. Given the sentence `U.N. staff met Ekeus in Rome .` a tagger should return three entities: `U.N.` as an organisation, `Ekeus` as a person, `Rome` as a location.

This matters whenever the next step in a pipeline needs fields rather than prose. A log line such as `web-04 ERROR authd code=E503 db-7 timed out` carries a host, a component and an error code, and you cannot group, join or alert on any of them until something has marked where each one starts and ends.

The shared task that defined the modern setup is CoNLL-2003. CoNLL is the Conference on Computational Natural Language Learning, and a shared task is a contest in which every team trains on the same released data and is scored on the same held-back test set by the same script, so the numbers are comparable. Its English data is Reuters newswire with four entity types: person (PER), location (LOC), organisation (ORG) and a catch-all miscellaneous class (MISC) for things like `Italian` or `1000 Lakes Rally`.

The obvious first attempt is a dictionary. Collect every entity string you saw in training, then mark those strings wherever they appear again.

The CoNLL-2003 organisers ran exactly this as the official baseline: tag only phrases that had a single unambiguous class in the training data, preferring the longest match. On the English test set it scored precision 71.91 percent, recall 50.90 percent, F1 59.61 percent.

Two terms carry those numbers. **Precision** is the share of the entities the system predicted that are correct; **recall** is the share of the true entities that it found. **F1** folds them into one number, their harmonic mean $2PR / (P + R)$, which stays low unless both are high: 2 times 71.91 times 50.90, divided by 71.91 plus 50.90, gives 59.61. Lesson 3 builds the exact counting rules.

Look at the shape of that failure. Precision is mediocre and recall is terrible: the unambiguous phrases memorised from training match only about half of the entities in the test set. The training and development sets (the development set is held out for tuning) are news from August 1996 while the test set is news from December 1996, so the names are mostly different people, companies and places. Memorising names cannot work, because names are an open class. The model has to learn the *context* that signals an entity.

**Animation: F1 on the CoNLL-2003 English test set, 2003 to 2019**
1. The official baseline memorises unambiguous training phrases: 59.61 F1, with recall only 50.90 percent because test names are new.
2. The best of the sixteen 2003 entries, a classifier combination, reached 88.76 F1 using hand-built features and gazetteers, which are lists of known entity names.
3. A BiLSTM-CRF (a recurrent network reading both directions plus a label-transition layer, lesson 4) reached 90.94, and a fine-tuned BERT-large (a big pretrained transformer, lesson 5) 92.8. All four numbers are entity-level F1.

So how do you learn context? The trick that made NER tractable is to stop predicting spans directly and predict one label per token instead. That turns an unbounded structured output (any set of non-overlapping intervals with types) into a sequence of ordinary classification decisions, one per token, which any classifier, recurrent net or transformer can produce.

Spans come back out in a second step: a small deterministic decoder scans the label sequence and groups neighbouring tokens into entities.

Entities are sparse, which is why scoring them takes care. The CoNLL-2003 English training set has 14,987 sentences and 203,621 tokens holding 23,499 entities (7,140 LOC, 6,321 ORG, 6,600 PER, 3,438 MISC): about 1.57 entities per sentence, one entity per 8.7 tokens. Most tokens are outside everything.

**Animation: Per-token labels, then a span decoder**
1. The input is a tokenised sentence. Nothing yet says where entities begin or end.
2. The model emits one label per token. B-X opens an entity of type X, I-X continues one, O means outside any entity.
3. The decoder walks the labels left to right and emits three single-token spans. Every entity here is one token long, which is the common case in newswire.

> **key:** An NER system is three pieces that must agree with each other: a **tag set** that can represent any set of non-overlapping spans, a **model** that scores tag sequences, and a **decoder** that turns tags back into spans. Most NER bugs live in the seams between them, not in the model.

**Predict:** Suppose you label each token with just the type or nothing: LOC, ORG, PER, MISC, O. Now tag the sentence `New York Paris staff left .` where `New York` is one location and `Paris` is another. What does the decoder see?

*Answer:* It sees `LOC LOC LOC O O O` and cannot tell whether that is one three-token location, two locations, or three. The type-only tag set loses the entity boundaries, so the decoder has to guess, and any guess is wrong on some sentence.

This is precisely why the tag set carries a boundary marker. The next lesson builds the fix.

**Quiz:** A product-name dictionary built from 2024 reviews is run on 2026 reviews. Which metric drops most, and why?
A. Precision, because old product names start to mean other things
B. Recall, because new products bring names the dictionary never saw
C. Both drop equally, because the dictionary only matches whole phrases
D. Neither, because product names on one site form a closed set

*Answer:* B. Recall, because new products bring names the dictionary never saw. New reviews name products released after the dictionary was built, and a dictionary cannot find a name it never saw, so recall falls. When it does fire it is usually right, so precision holds up much better. The CoNLL-2003 memorisation baseline shows the same pattern: train and dev are August 1996 news, test is December 1996, and it reached 71.91 percent precision but only 50.90 percent recall.

**Quiz:** What does the reduction to per-token labelling buy you?
A. It removes the need for a decoder, since the labels are already the spans
B. It lets the model predict overlapping entities
C. It guarantees the predicted spans are always valid
D. It turns an unbounded structured output into one fixed-size classification per position, which any classifier can emit

*Answer:* D. It turns an unbounded structured output into one fixed-size classification per position, which any classifier can emit. One label per token is a fixed-size decision per position, which any classifier can emit. You still need a decoder, the output can still be an invalid tag sequence, and a single chain of labels cannot represent overlapping spans at all.

## Lesson 2: BIO, IOB1 and BIOES: tag sets that make spans decodable

The fix for the ambiguity you just saw comes from text chunking, not from NER. Ramshaw and Marcus introduced the chunk tag set {I, O, B} in 1995, where (quoting them) "words marked I are inside some baseNP, those marked O are outside, and the B tag is used to mark the left most item of a baseNP which immediately follows another baseNP".

**Chunking** splits a sentence into non-overlapping phrases, and a **baseNP** (base noun phrase) is a noun phrase with no other noun phrase nested inside it, such as `the big dog`. The three letters stand for Inside, Outside and Begin, which is where the name IOB comes from. Entities are chunks too, so the same tags transfer directly.

That is the scheme the CoNLL-2003 data files actually use, now usually called **IOB1**: entity tokens get I-X by default, and B-X appears only to split two adjacent entities of the same type. It is economical, because B is rare in the data.

Almost all modern code converts the data to **IOB2** (commonly just called BIO) first: every entity starts with B-X and continues with I-X, with no exceptions. The decoder then needs no lookahead and no special cases, and every tag is locally interpretable.

**Animation: Three tag sets on two adjacent locations**
1. Gold truth: New York is one location and Paris is another. A type-only tag set collapses them into one run of LOC labels and the boundary is lost.
2. IOB1, used by the CoNLL data files: I-LOC by default, and B-LOC only because a second location starts right after the first.
3. IOB2 marks every entity start with B. The tags are now locally readable: B always opens, I always continues the entity on its left.
4. BIOES adds E for the last token of a multi-token entity and S for a single-token entity, so the end of a span is predicted explicitly rather than inferred from the next tag.

BIOES (also written BILOU, with L for last and U for unit) costs you labels. With $n$ entity types, BIO needs $2n + 1$ labels and BIOES needs $4n + 1$: for the four CoNLL types that is 9 labels versus 17. The counts come from the tags each type needs: BIO gives every type its own B and I tag and all types share one O, so 2 per type plus 1; BIOES adds E and S per type, so 4 per type plus 1.

What you get back is a harder but more informative learning problem. The model must now commit to where a span ends, instead of leaving the end implicit in the following tag. Ratinov and Roth measured the difference with the same averaged-perceptron system on CoNLL-2003 English test: 89.15 F1 with BIO, 90.57 F1 with BILOU. A perceptron is a linear classifier trained one example at a time: after each mistake it adds the example's features to the right label's weights and subtracts them from the wrongly predicted label's; averaging the weights over every step makes the final model far less jumpy. They concluded that the encoding choice has a large effect on performance and used BILOU throughout their paper.

$$
|\mathcal{Y}_{\text{BIO}}| = 2n+1 = 9, \qquad |\mathcal{Y}_{\text{BIOES}}| = 4n+1 = 17 \quad (n = 4)
$$
*Label-set sizes for the four CoNLL-2003 entity types. Every extra label is another column in the output layer and another row and column in the label-to-label transition matrix of lesson 4.*

**Animation: The span decoder, including the invalid I-after-O case**
1. The input is a predicted tag sequence, not gold data, so it may be anything the model emitted.
2. B-LOC opens a span whose start and end are both 0.
3. I-LOC matches the open span's type, so the end moves to 1. This is the only place a span grows.
4. O closes the open span and flushes it to the output list.
5. I-PER with nothing open is invalid under IOB2. conlleval, the official CoNLL Perl scoring script, treats it as a span start anyway, and so does the default mode of seqeval, the usual Python scorer.
6. Two spans come out. The second one exists only because of a repair rule inside the decoder, which is a good reason to stop the model emitting such sequences in the first place.

> **warn:** The repair rule is not cosmetic: it changes your score. [seqeval](https://github.com/chakki-works/seqeval) documents that for gold `B-NP I-NP O` and prediction `I-NP I-NP O`, its default mode (which mimics the conlleval Perl script) gives precision, recall and F1 of 1.00, while `mode='strict'` with `scheme=IOB2` gives 0.00. Same predictions, two different papers' worth of difference. Always say which mode you used.

**Quiz:** In the CoNLL-2003 data files, when does a B-ORG tag appear?
A. Only when an organisation starts immediately after another organisation ends
B. At the start of every organisation entity
C. On every token of a multi-token organisation except the first
D. Only on single-token organisations

*Answer:* A. Only when an organisation starts immediately after another organisation ends. The files use IOB1, the Ramshaw and Marcus scheme: entity tokens are I-ORG by default, and B-ORG marks only the leftmost token of an organisation that immediately follows another organisation. The option saying every organisation entity starts with B-ORG describes IOB2, which is what most modern pipelines convert the files to.

**Quiz:** You switch a tagger from BIO to BIOES for 4 entity types and leave everything else alone. What definitely changes?
A. The number of entities in the gold data
B. The exact-match metric, because BIOES scores span ends separately
C. The output layer grows from 9 to 17 classes, and the model must now predict span ends explicitly
D. Nothing, since BIOES and BIO encode the same spans

*Answer:* C. The output layer grows from 9 to 17 classes, and the model must now predict span ends explicitly. The two schemes encode the same spans, so the gold entities and the metric are unchanged. What changes is the learning problem: 17 classes instead of 9, with the end of each span becoming an explicit prediction. Ratinov and Roth measured that as 89.15 against 90.57 F1.

## Lesson 3: The metric: entity-level micro F1 with exact span match

NER is scored on entities, not on tokens. The CoNLL-2003 rule is blunt: "A named entity is correct only if it is an exact match of the corresponding entity in the data file." Same start token, same end token, same type. There is no partial credit.

So you compare two sets of typed spans per sentence. A predicted span that is in the gold set is a true positive (TP), a predicted span that is not is a false positive (FP), and a gold span nobody predicted is a false negative (FN). Sum TP, FP and FN over the whole corpus first and divide once: that is the **micro** average, and it is what every CoNLL number in this course is.

$$
P = \frac{TP}{TP+FP}, \qquad R = \frac{TP}{TP+FN}, \qquad F_1 = \frac{2PR}{P+R}
$$
*Precision is TP over all predictions; recall, TP over all gold entities. F1 is their harmonic mean, 2 over (1/P plus 1/R), which equals 2PR over (P plus R) and leans to the smaller one. The CoNLL-2003 paper writes F beta, which counts recall beta times as much as precision; beta of 1 gives F1.*

**Animation: One sentence, two gold entities, three predicted ones**
1. Gold has two entities: LOC over tokens 1 to 2 and PER over tokens 5 to 6.
2. The model gets every type right and still breaks both entities: B-LOC twice splits San Jose in two, and the missing I-PER cuts Mary Smith short.
3. Exact match means the three predicted spans LOC(1,1), LOC(2,2), PER(5,5) are all wrong: 3 false positives, and both gold spans are missed, so 2 false negatives. Zero true positives on this sentence.

Score a tiny three-sentence corpus to see the whole metric at once. Besides the sentence above, take `U.N. staff met Ekeus in Rome .` (tagged perfectly, 3 true positives) and `Dutch police asked Repsol for data .` where gold is MISC on `Dutch` and ORG on `Repsol`, but the model predicts LOC on `Repsol` and invents ORG on `data`.

Totals over the three sentences: 7 gold entities, 8 predicted, TP 3, FP 5, FN 4.

- precision 3 / 8 = 37.50 percent
- recall 3 / 7 = 42.86 percent
- F1 = 40.00 percent

At the token level the same output is right on 17 of 22 tags, which is 77.3 percent. Two views of one output, 37 points apart.

**Predict:** Of the five errors, two are pure boundary slips: the split `San Jose` and the truncated `Mary Smith`. If you fix only those two tags and change nothing else, what happens to precision, recall and F1?

*Answer:* All three jump to 71.43 percent: TP rises from 3 to 5, FP falls from 5 to 2, FN falls from 4 to 2.

Two tags, two fewer false positives *and* two fewer false negatives. A boundary error is charged twice, because the span you emitted is wrong (FP) and the span you were meant to emit is missing (FN). Token accuracy over the same change moves only from 77.3 to 86.4 percent, which is why token accuracy hides the errors that matter most.

**Animation: Repairing the three-sentence corpus, one error class at a time**
1. Raw output: TP 3, FP 5, FN 4. Entity F1 is 40.0 percent while token tag accuracy is 77.3 percent.
2. Fix the two boundary tags only. TP 5, FP 2, FN 2, so all three entity metrics land on 71.43 percent. Token accuracy barely moves, to 86.4 percent.
3. Also correct the LOC-for-ORG type error and drop the invented entity: TP 6, FP 0, FN 1. Precision is now 100 percent, recall 85.71 percent, F1 92.31 percent. The one remaining miss is the MISC entity.

> **warn:** Never report token accuracy for NER. CoNLL-2003 English training data holds one entity per 8.7 tokens, so the great majority of tags are O and a tagger that predicts O everywhere scores high token accuracy with an entity F1 of exactly zero. Entity-level micro F1 is the metric; token accuracy is a training diagnostic at best.

Two averaging choices are worth keeping straight, because they answer different questions.

**Micro** pools TP, FP and FN across all types, so frequent types dominate. On the toy corpus micro F1 is 40.0 percent.

**Macro** scores each type and averages the per-type F1 values equally. Here LOC gets 33.3, ORG 50.0, PER 50.0 and MISC 0.0 (its single gold entity was missed and nothing MISC was ever predicted), so macro F1 is 33.33 percent. Macro is how you notice that a rare type is dead; micro is what the leaderboard reports. seqeval's `classification_report` prints both, plus the support count per type (the number of gold entities of that type).

**Quiz:** A tagger predicts `B-PER I-PER` over the three tokens `Mary Jane Smith` where gold is one PER spanning all three. What does this contribute to the entity-level counts?
A. 1 TP, since two of three tokens are inside the right entity
B. 1 TP and 1 FP, for getting the type right but the end wrong
C. 0.67 TP under partial credit
D. 1 FP and 1 FN, because the predicted span is not in the gold set and the gold span was not predicted

*Answer:* D. 1 FP and 1 FN, because the predicted span is not in the gold set and the gold span was not predicted. Exact match has no partial credit. PER(0,1) is not PER(0,2), so the prediction is a false positive and the gold entity is a false negative. One wrong boundary tag costs two errors, which is why boundary quality drives entity F1 much harder than token accuracy suggests.

**Quiz:** Your model scores 91 micro F1 but 68 macro F1 on a five-type corpus. What is the most likely explanation?
A. Micro and macro were computed with different span-matching rules
B. One or two rare types are performing badly, and micro hides them because frequent types dominate the pooled counts
C. The model overfits the frequent types, which always lowers micro
D. Macro is always lower than micro, so the gap means nothing

*Answer:* B. One or two rare types are performing badly, and micro hides them because frequent types dominate the pooled counts. Micro pools counts, so the types with most entities set the number. Macro weights every type equally, so one weak rare type drags it down. Reporting both, with per-type support, is how you find the type that needs more data.

## Lesson 4: Scoring whole sequences: transitions and Viterbi by hand

A tagger with an independent softmax per token has no idea what it predicted next door. Each position picks its own argmax, so nothing forbids `O` followed by `I-LOC`, and nothing prefers one two-token location over two one-token locations.

This is not a theoretical worry. The Hugging Face token-classification tutorial shows its own fine-tuned model's output on `The Golden State Warriors are an American professional basketball team based in San Francisco.`: it emits `B-location` for `san` and `B-location` again for `francisco`, which the decoder reads as two separate locations, and it splits `Golden State Warriors` into a location followed by a group.

The fix is to score the sequence, not the positions: add a learned score for every label-to-label move, and pick the best-scoring sequence overall.

**Animation: Independent per-token softmax over three labels**
1. Token `San`: the encoder is confident this starts a location. Its emission scores (the encoder's raw score for each label at this token) are 0.2, 2.4 and 0.6; softmax over them gives these percentages.
2. Token `Francisco`: nearly a coin flip between starting a new location (49.5 percent, score 1.9) and continuing the current one (40.5 percent, score 1.7). Independent argmax picks B-LOC and splits the entity.
3. Token `office`: clearly outside, 73.1 percent on O. Three local decisions, and the middle one is where the span breaks.

A linear-chain conditional random field (CRF) is exactly that extra structure. Lafferty, McCallum and Pereira introduced CRFs in 2001 as undirected models for segmenting and labelling sequences; Huang, Xu and Yu put one on top of a bidirectional LSTM in 2015, and Lample and colleagues made the BiLSTM-CRF the standard NER architecture in 2016.

The name says what it models. *Conditional*: it gives the probability of a whole label sequence given the words, instead of modelling how the words were generated. *Random field*: the labels are random variables joined by undirected links, here a simple chain tying each label to its neighbours. A long short-term memory (LSTM) network is a recurrent network, one that reads the tokens in order and updates a running state vector at each step, whose gated memory cell carries information along the sentence; a bidirectional LSTM (BiLSTM) runs one left to right and one right to left, so each token's vector sees both sides. BiLSTM-CRF is that encoder with a CRF on top.

The model keeps two things. The encoder produces an **emission** matrix $P$, where $P_{i,j}$ scores label $j$ for token $i$. A separate parameter matrix $A$ holds **transition** scores, where $A_{j,k}$ scores moving from label $j$ to label $k$, plus rows for a start and an end state. The score of a whole tag sequence is the sum of both.

$$
s(X, y) = \sum_{i=0}^{n} A_{y_i, y_{i+1}} + \sum_{i=1}^{n} P_{i, y_i}
$$
*The sequence score from Lample et al. 2016. In words: add the transition score of every adjacent label pair, from the start state (y zero) through to the end state (y n plus one), plus each token's emission score for its own label.*

Training turns that score into a probability the way softmax does, but over whole sequences: the probability of a tag sequence is e to its score divided by the sum of e to the score of every possible sequence. The loss is minus the log of that probability for the gold sequence, so one update pushes the right sequence up and all the others down, which is why a CRF is trained on whole sequences rather than per token. That huge sum is computed with the same neighbour-by-neighbour trick as Viterbi below, with a sum in place of the max.

**Animation: A transition matrix over O, B-LOC, I-LOC**
1. Illustrative transition scores (learned, not hand-set, in a real model). Positive is encouraged, negative is discouraged.
2. The one cell that encodes a hard rule: O then I-LOC is invalid under IOB2, and training drives that score strongly negative, here -5.0. No decoded sequence will take it unless the emissions overwhelm it. This assumes the files were converted to IOB2; in the raw IOB1 files, O then I-LOC is how most entities start.
3. The soft preferences matter just as much: continuing a location (B-LOC then I-LOC, +1.5) beats starting a second one (B-LOC then B-LOC, -0.6). That gap is what keeps San Francisco together.

Now the decoding problem changes. With $|\mathcal{Y}|$ labels and $n$ tokens, each token has $|\mathcal{Y}|$ choices, giving $|\mathcal{Y}|^{n}$ possible tag sequences, far too many to enumerate: a 20-token sentence with 9 BIO labels has about $1.2 \times 10^{19}$. But the score only couples neighbouring labels, so dynamic programming works. This is the Viterbi algorithm, named after Andrew Viterbi, who published it in 1967 for decoding error-correcting codes.

Define $\delta_i(j)$ as the best score of any tag prefix that ends at token $i$ with label $j$. Each step extends every prefix by one token and keeps only the best predecessor per label, remembering which one it was (the backpointer).

$$
\delta_1(j) = A_{\text{start}, j} + P_{1,j}, \qquad \delta_i(j) = P_{i,j} + \max_{k} \left( \delta_{i-1}(k) + A_{k,j} \right)
$$
*In words: the best score ending in label j at token i is its emission plus the best, over every previous label k, of k's best score plus the k-to-j transition. That is n x |Y| x |Y| work: 20 tokens and 9 labels cost 1,620 edge sums instead of 1.2e19.*

**Predict:** With the emissions from the bars figure (San: 0.2, 2.4, 0.6; Francisco: 0.3, 1.9, 1.7; office: 2.0, 0.4, 0.2) and the transition matrix above (start to O is 0, start to B-LOC 0.3, start to I-LOC -5.0, and all end transitions are 0 here), greedy per-token argmax gives `B-LOC B-LOC O`. What does Viterbi return, and how do the two sequence scores compare?

*Answer:* Viterbi returns `B-LOC I-LOC O` with score 8.4, against 6.4 for the greedy sequence.

Greedy wins the emission at token 2 by 0.2 (1.9 against 1.7) but loses the transition by 2.1 (B-LOC to B-LOC is -0.6, B-LOC to I-LOC is +1.5). Net loss 1.9, plus 0.1 from the following transition into O: 8.4 against 6.4. Under the CRF's own distribution over all 27 sequences, the Viterbi path has probability 0.53 and the greedy path 0.07.

**Animation: The Viterbi table, filled one token at a time**
1. Row 1 is the start transition plus the emission. B-LOC gets 0.3 + 2.4 = 2.7, and I-LOC is already dead at -5.0 + 0.6 = -4.4 because a sentence cannot open with I.
2. Row 2 cell by cell: for I-LOC, max(0.2 - 5.0, 2.7 + 1.5, -4.4 + 1.1) = 4.2, plus emission 1.7, gives 5.9. Every cell in this row has B-LOC as its best predecessor.
3. Row 3: for O, max(3.4 + 1.2, 4.0 + 0.4, 5.9 + 0.5) = 6.4, plus emission 2.0, gives 8.4. That is the largest value in the last row, so the best sequence ends in O.
4. Follow the backpointers from 8.4: O came from I-LOC, which came from B-LOC. The decoded path is B-LOC, I-LOC, O, one two-token location. Nine cells of work, not 27 sequences.

Three things are worth noticing in that table.

First, the invalid transition does its job without any hand-written rule: the illegal sequence `O I-LOC O` scores -0.6 against the winner's 8.4, so it never wins.

Second, the CRF layer earns its keep empirically. Huang and colleagues measured 85.17 F1 for a BiLSTM and 88.83 for the same BiLSTM with a CRF layer on CoNLL-2003 with the pretrained Senna word embeddings, the word vectors released with the SENNA tagger of Collobert and colleagues. Lample and colleagues report 89.15 for an LSTM tagger and 90.94 for LSTM-CRF, and attribute +1.79 F1 to the CRF layer in their ablation, an experiment that removes one component, retrains, and measures how far the score drops.

Third, do not oversell it. Ratinov and Roth found that in their second-order perceptron tagger, greedy decoding performed comparably to beam search and Viterbi while being over 100 times faster, because entities tend to be short chunks separated by several O tokens, which breaks the sentence into near-independent pieces anyway.

Two terms there. *Second-order* means each label decision looks at the previous two predicted labels, so exact Viterbi must track pairs of labels and does work proportional to the label count cubed per token, while greedy compares each label once. *Beam search* keeps only the k best partial sequences at each step; greedy is beam search with k equal to 1.

> **key:** A CRF changes two things at once. At **training** time the loss is over whole sequences, so the model learns which label follows which. At **decoding** time Viterbi returns the best-scoring sequence rather than the best label at each position, so invalid transitions are scored down during decoding instead of patched afterwards. With the forbidden moves fixed at minus infinity, the output is well-formed by construction.

**Quiz:** Why is the Viterbi table 3 tokens by 3 labels rather than a list of 27 sequence scores?
A. Because the emissions are independent of each other
B. Because the transition matrix is symmetric, so half the sequences are duplicates
C. Because the score only couples adjacent labels, so the best prefix ending in a given label can be reused by every extension of it
D. Because Viterbi is an approximation that prunes low-scoring sequences

*Answer:* C. Because the score only couples adjacent labels, so the best prefix ending in a given label can be reused by every extension of it. A linear-chain model has only bigram interactions (every score term involves at most two adjacent labels), so for each label at each position the single best prefix ending there is all you ever need. Viterbi is exact, not an approximation, and that reuse is what turns an exponential count into n x |Y| x |Y| work.

**Quiz:** Your BIO tagger has no CRF and sometimes emits `O I-ORG I-ORG`. Which response still leaves that sequence possible?
A. Add a CRF layer with the forbidden transitions fixed at minus infinity, so Viterbi cannot take an invalid one
B. Switch to BIOES so the output layer has 17 labels instead of 9
C. Keep the independent softmax but mask out transitions the scheme forbids during decoding
D. Decode with a beam that only extends well-formed BIO prefixes

*Answer:* B. Switch to BIOES so the output layer has 17 labels instead of 9. BIOES makes the tag set larger and the end of a span explicit, but with independent per-token softmaxes nothing rules out an impossible sequence: you can still emit O then I-ORG, now with 17 labels. The other three all rule the invalid path out in the decoder: the constrained CRF and the masked softmax forbid it outright, and the beam over valid sequences never considers it.

## Lesson 5: Transformer taggers and subword alignment

A transformer tagger is the same recipe with a better encoder. A transformer is a stack of layers in which each token's vector is recomputed by self-attention, a weighted mix of the vectors of all the tokens in the sentence. Run the sentence through the model, take each token's final hidden state (its vector after the last layer), and apply one shared linear layer to get $|\mathcal{Y}|$ scores per token.

**BERT** (Bidirectional Encoder Representations from Transformers, Google, 2018) is a transformer encoder pretrained on unlabelled text by hiding some words and predicting them from both sides. *Fine-tuning* then keeps training all its weights on the labelled task. BERT-base has 12 layers and about 110 million parameters, BERT-large 24 layers and about 340 million. Its tokenizer, **WordPiece**, keeps common words whole and splits rarer ones into pieces from a vocabulary of about 30,000, writing a piece that continues a word with two leading hash signs, `##`.

The BERT paper did exactly this on CoNLL-2003: a case-preserving WordPiece input with the maximal document context the data provides, formulated as a tagging task with, in their words, no CRF layer. Fine-tuned BERT-large scored 96.6 dev and 92.8 test F1 with that document context; BERT-base scored 96.4 and 92.4. For comparison, the best 2003 system scored 88.76 test F1 with hand-built features and gazetteers.

There is a catch that the earlier architectures did not have. Your labels are per word, but the model's inputs are subword pieces, and the two do not line up.

The BERT paper's answer is one line: "We use the representation of the first sub-token as the input to the token-level classifier over the NER label set."

In code, the tokenizer tells you which word each piece came from. The Hugging Face [token classification guide](https://huggingface.co/docs/transformers/en/tasks/token_classification) does the bookkeeping with three rules:

1. map every piece to its word with `word_ids()`,
2. give the special tokens that BERT adds, `[CLS]` (classification token) at the start and `[SEP]` (separator token) at the end, the label -100, which PyTorch's cross-entropy loss skips because -100 is the default value of its `ignore_index` argument,
3. label only the first piece of each word, and give the continuation pieces -100 too.

The guide's own example makes the mismatch concrete: the WNUT 17 word `ESB` (WNUT 17 is the 2017 Workshop on Noisy User-generated Text shared task on emerging and rare entities, built from social media posts), labelled `B-location`, becomes the two pieces `es` and `##b` (the guide's model is uncased, which is why the pieces are lowercase).

**Animation: Aligning word labels to WordPiece tokens**
1. Three words (`=`, `ESB`, `.`) become four pieces plus two special tokens. word_ids() reports None for the specials and 1 twice for ESB.
2. The word labels are O, B-LOC (the guide's B-location), O. Only the first piece of each word keeps its label; specials and continuation pieces get -100, so the loss ignores them.
3. At inference the tag predicted for the first piece becomes the word's tag and the rest are dropped, so the span decoder and the metric both run on the 3 words. Scoring the 6 pieces instead would compare against a different gold sequence. The Hugging Face pipeline applies the same rule with `aggregation_strategy="first"`; its default, `"none"`, returns one raw prediction per piece.

**Animation: The alignment loop, one piece at a time**
1. Three word tags go in, six piece labels come out.
2. [CLS] has no word, so it gets -100 and contributes nothing to the loss.
3. Word 0 is new, so its piece takes the word's tag O.
4. Word 1 is new at piece `es`, which therefore carries B-LOC. This is the sub-token the classifier is trained on.
5. The second piece of word 1, `##b`, repeats the word id, so it is masked out with -100. Labelling it I-LOC instead would teach the model to open spans mid-word.
6. The remaining word and the final special token finish the sequence: 6 labels, of which 3 are real.

> **warn:** Two alignment bugs cost real F1 and neither one crashes.
> 
> Labelling continuation pieces with `I-X` instead of -100 teaches the model that spans can start and continue inside a word, which leaks into the decoder.
> 
> Evaluating on pieces instead of words changes the number of gold entities, so your F1 is not comparable to anyone else's. Map back to words first, then score.

Does a transformer still need a CRF on top? The evidence in this course says the CRF gains were measured on BiLSTM encoders (Huang: 85.17 to 88.83; Lample: +1.79 F1), and that BERT reached 92.8 test F1, with document context, using a plain softmax and no CRF. A strong encoder already sees the whole sentence through self-attention, so much of what the transition matrix provided is available in the emissions.

What a CRF still gives you is a guarantee about the *shape* of the output. If downstream code assumes well-formed BIOES spans, a constrained Viterbi decoder (plain Viterbi, on top of a CRF or a softmax, with forbidden moves such as O to I-X scored minus infinity) is a cheap way to make that true by construction instead of patching tag sequences after the fact.

**Quiz:** You fine-tune a BERT tagger and score 94 F1 on your own eval but 89 when a colleague scores the same predictions. The only difference is that you evaluated on WordPiece tokens and they evaluated on words. Why can your number be higher?
A. WordPiece tokens are easier to classify than words
B. You scored a different gold sequence, since masked continuation pieces and specials change the entity set and the counts
C. Scoring on pieces double counts true positives but not false positives
D. The discrepancy means the alignment code is broken

*Answer:* B. You scored a different gold sequence, since masked continuation pieces and specials change the entity set and the counts. The metric counts spans over whatever unit you give it. Pieces and words are different sequences with different entity boundaries, so the two runs are measuring different problems. Only the word-level number is comparable to published results.

**Quiz:** In the Hugging Face recipe, why do continuation sub-pieces get -100 rather than the word's label?
A. Because -100 is a reserved label id for the O class
B. Because the loss would otherwise be dominated by long words
C. Because the tokenizer cannot tell which word a continuation piece belongs to
D. Because the classifier is trained and read out on the first piece of each word, so the other pieces must be excluded from the loss

*Answer:* D. Because the classifier is trained and read out on the first piece of each word, so the other pieces must be excluded from the loss. -100 is the ignore index of PyTorch's cross-entropy, not a class. The convention is one prediction per word, taken at the word's first piece, exactly as the BERT paper describes, so every other piece must be masked out of the loss.

## Lesson 6: Few labels, new domain, and the failure modes that remain

Now take a tagger trained on CoNLL-2003 and point it at your logs. It will do badly, for reasons that have nothing to do with model quality.

The **label set is wrong**. You want HOST, COMPONENT and ERROR_CODE; the model knows PER, LOC, ORG and MISC. There is no mapping, so even a perfect newswire tagger scores zero on your task.

The **features are wrong**. Most of the sixteen CoNLL-2003 entries used orthographic features, word-shape cues such as capitalisation and digits (12 of 16, by the paper's own feature table), because a capitalised word in newswire is a strong entity signal. In `web-04 ERROR authd code=E503 db-7 timed out` capitalisation marks the severity, not the entities.

And you have almost no labels. Hand-annotating 15,000 sentences is how CoNLL-2003's English training set was built (22,000 with dev and test); you have an afternoon. The practical route is **weak supervision**: write programs that label data, then train on their output.

**Animation: A weak-supervision pipeline for log entities**
1. Start from unlabelled logs and three labelling functions: a host-name regex, a gazetteer exported from the configuration management database (CMDB, the inventory of every host and service), and an error-code regex. Each is cheap, narrow and wrong sometimes.
2. Each function votes on each token, abstaining where it does not match. An aggregator estimates how accurate each one is and resolves disagreements; skweak does this with a generative model of how the votes arise from the true labels.
3. The aggregated votes become a large, noisy training set. A tagger trained on it generalises past the regexes, because it also sees the context around each match.
4. A small hand-labelled set does two jobs that weak supervision cannot: it fine-tunes the tagger at the end, and it is the only honest measurement of entity F1.

Run those three labelling functions over one tokenised line and watch what you get. The line is `web-04 ERROR authd code = E503 db-7 timed out` (9 tokens) and the gold entities are HOST on `web-04`, COMPONENT on `authd`, ERROR_CODE on `E503` and HOST on `db-7`.

- the host regex `[a-z]+-[0-9]+` (lowercase letters, a hyphen, then digits) fires on 2 of 9 tokens (22 percent coverage): `web-04`, `db-7`
- the CMDB gazetteer fires on 2 of 9 (22 percent): `authd`, `db-7`
- the error-code regex `E[0-9]{3}` (E then three digits) fires on 1 of 9 (11 percent): `E503`

Each function abstains on most tokens, which is normal: coverage comes from having many of them. One token, `db-7`, gets two different labels, and how you break that tie decides your score.

**Animation: Three labelling functions voting on one log line**
1. The tokenised line. In production these lines are unlabelled; the 4 gold entities are known here only so the merge can be scored in the last scene.
2. The host regex matches a lowercase word, a hyphen, then a digit group: 2 of 9 tokens.
3. The CMDB gazetteer adds `authd`, which the regex missed entirely, and also claims `db-7`. Two functions now disagree about one token.
4. The error-code regex covers the one token neither of the others touches.
5. Merging code first, then host, then gazetteer recovers all 4 gold entities: 100 percent precision and recall here. Preferring the gazetteer on `db-7` gives TP 3, FP 1, FN 1, or 75 percent. Simplified: one 9-token line.

**Animation: The tie-break on one token moves every metric**
1. Gazetteer wins `db-7`: TP 3, FP 1, FN 1 against the 4 gold entities, so 75 percent across the board.
2. Host regex wins `db-7`: TP 4, FP 0, FN 0. Nine tokens, so treat this as a demonstration of sensitivity, not as a measured result.

That is why aggregation is a model and not an if-statement. The [skweak](https://arxiv.org/abs/2104.09683) toolkit lets you write labelling functions (heuristics, gazetteers, regexes, even other models) and then aggregate them with a generative model that estimates each function's accuracy and confusions from their agreement pattern alone, with no gold labels. A generative model describes how the observed data is produced from unseen causes; here the unseen causes are the true labels and the data is the votes, so fitting the model to the votes recovers both the true labels and each function's reliability. Its main aggregator is a hidden Markov model: the true labels are hidden states, and each function's votes are noisy observations of them. Markov means each hidden label depends only on the one before it, the same neighbour-only chain as the CRF in lesson 4, so the same neighbour-by-neighbour dynamic programming computes the probability of each label. You keep the small hand-labelled set for fine-tuning and for evaluation, which is the one thing weak supervision cannot replace.

The practical order of work: label a few hundred lines by hand first, so you can measure anything at all; write labelling functions until coverage is decent; train a tagger on the aggregated output; fine-tune on the gold set; then iterate on the labelling functions by reading the errors. Two newer options fit into this workflow: a prompted large language model, or a zero-shot span model such as [GLiNER](https://arxiv.org/abs/2311.08526) (2023) that takes the entity type names as input. Either one can serve as one more labelling function in the aggregation. In a 2023 comparison, [Ma and colleagues](https://arxiv.org/abs/2303.08559) found that once a few hundred labelled examples were available, fine-tuned small models beat prompted large models at information extraction, with lower latency and cost. Whichever you try, the hand-labelled set is what tells you which one is better.

Three failure modes survive all of this, and it is better to know them than to be surprised.

**Nested entities.** A linear chain assigns one label per token, so it cannot say that `Bank of China` is an organisation containing the location `China`. CoNLL-2003 sidesteps this by annotating only the top-level entity, but the nesting is really there: Finkel and Manning report that roughly 17 percent of entities in the GENIA biomedical corpus are embedded in another entity, and nearly half in the Spanish and Catalan AnCora corpus. If your entities nest, you need a different output structure, not a better chain.

**Boundary errors.** The most common residual error, and the most expensive: one wrong edge costs a false positive and a false negative, as you computed in lesson 3.

**Label noise.** Your gold set is not gold. The 2019 CrossWeigh study found that about 5.38 percent of CoNLL-2003 test sentences contain label mistakes, sixteen years after publication. CrossWeigh is a method that trains several taggers, each on a different part of the training data, flags labels that the held-out taggers disagree with, and gives those sentences less weight in training. On a hastily annotated internal set, expect worse, and expect a few points of your F1 to be annotation disagreement rather than model error.

> **key:** When labels are scarce, spend them on **measurement** first and **training** second. A few hundred carefully labelled lines plus a pile of noisily labelled ones beats a thousand rushed labels with no held-out set, because without a trustworthy eval you cannot tell whether any change helped.

**Quiz:** Your log tagger scores 91 F1 on a weakly labelled held-out split and 62 F1 on 200 hand-labelled lines. What is the most likely cause?
A. The weakly labelled split shares the labelling functions' blind spots, so it rewards reproducing them rather than finding entities
B. The hand-labelled set is too small for the metric to be meaningful
C. The model overfitted the 200 hand-labelled lines
D. Entity F1 is not comparable across splits

*Answer:* A. The weakly labelled split shares the labelling functions' blind spots, so it rewards reproducing them rather than finding entities. A test set built by the same regexes and gazetteers as the training labels cannot reveal what those functions miss. The tagger gets credit for imitating them. Only human labels measure the task, which is why some of your annotation budget must be held out and never used for training.

**Quiz:** You have 200 hand-labelled log lines, an export of the host inventory and no budget for more labels. What do you do first?
A. Hold the 200 lines out as the eval set and weakly label the training data
B. Train the tagger on all 200 lines, then evaluate it on a weakly labelled split
C. Add the entities in the 200 lines to the gazetteer and skip training a tagger
D. Fine-tune a newswire tagger on the 200 lines and map its four types onto yours

*Answer:* A. Hold the 200 lines out as the eval set and weakly label the training data. With no budget for more labels, the 200 lines are the only honest measurement you will ever have, so they become the eval set first; the inventory becomes a gazetteer labelling function next to the regexes. Evaluating on weak labels only measures agreement with the labelling functions, a gazetteer alone misses every host it has not seen, and there is no mapping from PER, LOC, ORG and MISC to HOST or ERROR_CODE. Once the pipeline works, part of the gold set can also fine-tune the tagger.

## Sources

- [Tjong Kim Sang and De Meulder 2003, Introduction to the CoNLL-2003 Shared Task](https://aclanthology.org/W03-0419/)
- [Ramshaw and Marcus 1995, Text Chunking using Transformation-Based Learning (the I, O, B tag set)](https://arxiv.org/abs/cmp-lg/9505040)
- [Ratinov and Roth 2009, Design Challenges and Misconceptions in Named Entity Recognition](https://aclanthology.org/W09-1119/)
- [Lafferty, McCallum and Pereira 2001, Conditional Random Fields](https://repository.upenn.edu/cis_papers/159/)
- [Huang, Xu and Yu 2015, Bidirectional LSTM-CRF Models for Sequence Tagging](https://arxiv.org/abs/1508.01991)
- [Lample et al. 2016, Neural Architectures for Named Entity Recognition](https://arxiv.org/abs/1603.01360)
- [Devlin et al. 2019, BERT (section 5.3 and table 7 cover CoNLL-2003 NER)](https://arxiv.org/abs/1810.04805)
- [Hugging Face Transformers, Token classification task guide](https://huggingface.co/docs/transformers/en/tasks/token_classification)
- [seqeval, entity-level sequence labelling metrics (default and strict modes)](https://github.com/chakki-works/seqeval)
- [Finkel and Manning 2009, Nested Named Entity Recognition](https://aclanthology.org/D09-1015/)
- [Wang et al. 2019, CrossWeigh: Training NER Taggers from Imperfect Annotations](https://arxiv.org/abs/1909.01441)
- [Lison, Barnes and Hubin 2021, skweak: Weak Supervision Made Easy for NLP](https://arxiv.org/abs/2104.09683)
- [Zaratiana et al. 2023, GLiNER: Generalist Model for Named Entity Recognition using Bidirectional Transformer](https://arxiv.org/abs/2311.08526)
- [Ma et al. 2023, Large Language Model Is Not a Good Few-shot Information Extractor, but a Good Reranker for Hard Samples!](https://arxiv.org/abs/2303.08559)
