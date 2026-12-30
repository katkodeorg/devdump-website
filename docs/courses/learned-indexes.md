# Learned indexes: replacing B-tree search with a fitted model

How a model of the key CDF plus error bounds replaces B-tree search: the RMI, last-mile search, PGM, updatable ALEX and LIPP, learned hashing and Bloom filters, fair benchmarks, and a lab.

Storage, I/O and distributed · Advanced · 9 lessons · about 125 minutes · https://devdump.katkode.com/courses/learned-indexes

Why it matters: Learned indexes replace B-tree search with a fitted model.

Prerequisites: [B-trees vs LSM-trees and compaction](https://devdump.katkode.com/courses/btree-vs-lsm-compaction.md), [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Explain why a range index is a model of the key CDF and how min and max error bounds keep lookups exact
- Trace a lookup through a 2-stage Recursive Model Index and compute its leaf predictions, window and memory size
- Choose between bounded binary search and exponential search, and fix lookups broken by non-monotonic models
- Build epsilon-bounded PGM segments by hand and predict how segment count and depth change with epsilon
- Compare ALEX, the dynamic PGM-index and LIPP on lookup, insert and space cost, and trace ALEX's expand-or-split decision
- Decide when a learned index pays off, from read-only arrays to LSM files and Bigtable
- Predict when a learned hash cuts collisions and compute a learned or sandwiched Bloom filter's false positive rate
- Benchmark learned indexes against tuned baselines on your own runs, and spot data, string and poisoning pitfalls

## Lesson 1: An index is a model: predicting where a key sits

From the B-tree course you know the job of a range index: given a lookup key, find the first record whose key is equal to or greater than it, so that point lookups and range scans both work. That first position is called the key's **lower bound**, and it exists even when the key itself is not stored. This course looks at that job from a different angle, the one taken by Kraska, Beutel, Chi, Dean and Polyzotis in *The Case for Learned Index Structures* (SIGMOD 2018).

Their setting is deliberately simple: an in-memory, read-only array of records sorted by key, like the dense arrays that cache-optimized in-memory B-trees index. Many B-trees index only the first key of each page. Seen from outside, such a B-tree takes a key and returns a page, which is a **position** with an error between 0 and the page size. The key is guaranteed to be inside that range if it exists. In machine learning words, the B-tree is a **regression tree**, a model that predicts a number by sending the input through a series of comparisons and returning the value stored at the leaf it reaches. It maps a key to a position, with a known minimum and maximum error.

**Animation: Two ways to turn a key into a position**
1. Both paths end the same way: a short search inside a small range of the sorted array. They differ in how they produce that range.
2. A B-tree narrows the range with a chain of comparisons, one node per level, and ends at a page. The page is a position estimate whose error is at most the page size.
3. A learned index replaces the comparisons with arithmetic. A model predicts a position, and stored error bounds say how far off it can be.
4. Same contract, different machinery: both guarantee the key is inside the final range if it exists. Only the cost and size of producing the range change.

Why is predicting a position a learning problem at all? In a sorted array, the position of key $x$ is the number of keys smaller than $x$. Divide by the number of keys $N$ and you get the fraction of keys below $x$, which is the empirical **cumulative distribution function** (CDF) of the keys. So the paper writes the position estimate as:

$$
p = F(\text{key}) \cdot N
$$
*F is a model of the CDF. P(X <= key) is the chance that a randomly picked stored key X is at most key, the fraction of keys up to key. Multiplying by N, the number of keys, turns that fraction back into a count: the position. Learning an index means learning the distribution of the keys.*

If the keys are the integers from 1,000,000 to 1,999,999, a single line predicts every position exactly: one multiply and one add, no matter how many keys there are. A B-tree still pays one node per level. Real keys are not that regular, so a model will be wrong by a few positions. The trick is to measure *how* wrong over the stored keys and remember it.

Here is a tiny example. Ten sorted keys, and a straight line fitted by least squares to the points (key, position). Least squares picks the slope and intercept that make the sum of the squared vertical gaps between the line and the points as small as possible; for a line this has a closed-form answer computed in one pass over the data. The fitted line is $f(x) = 0.1525 \cdot x + 0.8403$, and the prediction is $f(x)$ rounded to the nearest position and clamped to the last position, 9 (key 58 gives 9.68, which would otherwise round past the end).

**Animation: Fitting one line to ten sorted keys**
1. The data: ten keys in a sorted array. The index above each cell is the true position, which is what the model must predict.
2. Evaluate the fitted line at every stored key. The values track the positions but drift: the keys bunch up near 3 to 9 and spread out after 26.
3. Round to the nearest position. Most predictions land exactly; a few are off by one.
4. Record the error true minus predicted for every key. Over all stored keys the worst under-prediction is -1 and the worst over-prediction is +1, so min_err = -1 and max_err = +1.
5. Lookup 26: f(26) = 4.80, so the prediction is 5. The window is positions 4 to 6, and a search of just three cells finds 26 at position 6.

> **key:** A learned range index is a model of the key CDF plus two stored numbers per model, min_err and max_err. The model makes a guess; the error bounds turn the guess into a guarantee for every stored key.

Two details from the paper matter later. First, the error bounds are computed over the stored keys only, which is also true of a B-tree: it, too, must be rebalanced (in ML terms, retrained) when data changes. Second, the bounds are only a convenience. Because the array is sorted, any prediction can be corrected by searching outward from it, which is how later designs drop the stored bounds entirely.

> **warn:** A learned index does not return approximate answers. It finds exactly the same record a B-tree would. Only the *path* to the record is approximate; the final local search makes the answer exact.

The CDF idea is older than learned indexes. **Interpolation search**, the way people search a phone book, already uses it. Instead of probing the middle of the range, it draws a straight line between the two end keys of the current range and probes where that line says the key should be. After each probe the range shrinks and the line is drawn again over what is left. In this course's words, it is a learned index whose model is one line, re-fitted at every step, and it stores nothing at all.

$$
p = lo + \left\lfloor \frac{(q - k_{lo})\,(hi - lo)}{k_{hi} - k_{lo}} \right\rfloor
$$
*q is the lookup key, lo and hi are the ends of the current range and k_lo, k_hi the keys stored there. The fraction is the line's estimate of how far along the range q lies.*

**Animation: Interpolation search for key 26 in the same ten keys**
1. Range 0 to 9 holds keys 3 to 58. The line puts 26 at 0 + (26 - 3) x 9 / 55 = 3.76, so probe position 3. It holds 9, which is smaller than 26.
2. Re-fit on range 4 to 9 (keys 21 to 58): 4 + (26 - 21) x 5 / 37 = 4.68, probe 4. It holds 21, still smaller. The sparse tail keeps pulling the line's guess to the left.
3. Range 5 to 9: 5 + (26 - 24) x 4 / 34 = 5.24, probe 5, which holds 24. The search is crawling one slot per probe.
4. Range 6 to 9: the line gives exactly 6.00 and position 6 holds 26. Four probes, the same as binary search on ten keys. For key 47 it takes two probes (7.20, then 8.00) against binary search's three.

On smooth, evenly spaced keys the first guess is nearly right, so interpolation search can finish in one or two probes, which the SOSD (Search on Sorted Data) benchmark paper by Kipf et al. describes as possibly a single cache miss for dense integer keys. On skewed keys, such as log-normal ones (e raised to a normally distributed number: mostly small keys with a long tail of huge ones), it can degrade toward a linear scan, as the crawl above shows in miniature. Measured numbers for both cases, and an improved variant, appear in lesson 8. What learned indexes add is a model fitted *once*, in advance, with stored error bounds, so that the irregular parts of the CDF are learned rather than rediscovered on every lookup.

**Quiz:** Using the same line and bounds (min_err = -1, max_err = +1), you look up key 30, which is not stored. f(30) = 5.41. Which positions do you search, and what lower_bound do you return?
A. Positions 4 to 6; the first key >= 30 is not there, so return not found
B. Positions 4 to 6; return position 6, the last slot in the window, which holds 26
C. Only position 5, because the error bound is for stored keys
D. Positions 4 to 6, then continue right: 41 at position 7 is the lower_bound

*Answer:* D. Positions 4 to 6, then continue right: 41 at position 7 is the lower_bound. The prediction rounds to 5, so the window is 4 to 6, holding 21, 24 and 26, all smaller than 30. The answer sits just past the window edge at position 7. Bounds are measured on stored keys, so an absent key's answer can sit one slot past the window: when the search ends at a window boundary you must extend it. This line is monotonic, so one slot is the most it can be off; lesson 3 shows a non-monotonic model can be off by much more. Kraska et al. describe exactly this fix.

**Quiz:** A B-tree with pages of 128 keys and a model with min_err = -40, max_err = +60 both index the same array. In terms of the final search, which statement is right?
A. The model is worse because its errors can be negative
B. Both leave a range of about 100 to 128 slots to search; they are the same kind of object
C. The B-tree is exact and the model is approximate, so only the model needs a final search
D. The model needs no final search if its average error is small

*Answer:* B. Both leave a range of about 100 to 128 slots to search; they are the same kind of object. A page is a position estimate with min error 0 and max error 127. The model's range is 101 slots. Both end with a bounded search. That equivalence is the core observation of the paper: a B-tree already is a model with error bounds.

**Quiz:** Which key set makes interpolation search take the fewest probes, compared with binary search?
A. Keys drawn from a log-normal distribution, because most keys are small
B. Keys with a few huge outliers at the end, because the line is anchored at both ends
C. Dense auto-increment ids such as 1,000,000 to 1,999,999 with few gaps
D. Random 64-bit keys, because every probe has the same expected error

*Answer:* C. Dense auto-increment ids such as 1,000,000 to 1,999,999 with few gaps. When keys are evenly spaced, the line between the two end keys is almost exactly the CDF, so the first probe lands on or next to the key. Log-normal keys and end outliers bend the CDF away from that line, which makes the search crawl. Random keys are close to a line globally, but their local wobble still costs extra probes.

## Lesson 2: The last mile and the Recursive Model Index

The paper's first attempt was a naive one: a two-layer fully connected network with 32 ReLU units per layer, trained in TensorFlow on 200M web-server log timestamps, called from Python. In a fully connected layer every unit computes a weighted sum of all the outputs of the layer before it; a ReLU (rectified linear unit) then passes that sum on if it is positive and outputs 0 otherwise. TensorFlow is Google's library for training such networks. The paper reports about 1,250 predictions per second and equates that with about 80,000 ns per prediction, *before* any search. The two figures disagree (1,250 per second is 800,000 ns), but either way the model alone was at least 250 times slower than the tree. A B-tree over the same data took about 300 ns, and binary search over the whole array about 900 ns.

**Predict:** Invocation overhead was one problem (TensorFlow is built for big models). But suppose you removed it entirely. Why might one neural network still be a poor index for 200M keys?

*Answer:* Because of the **last mile**. A CDF looks smooth from far away, so a small model easily narrows 200M positions down to a region of thousands. But zoomed in, the CDF of real keys is irregular at the level of single records. Driving the error from thousands down to hundreds with *one* model takes far more parameters and multiplications. B-trees are good at exactly this part: a few if-statements split the space finely and overfit the data cheaply.

How much arithmetic can a model afford? The paper's back-of-the-envelope: a B-tree over 100M records with 100 keys per page has $\log_{100} 10^8 = 4$ levels, and each node shrinks the search range by a factor of 100. The 4 comes from $100^4 = 10^8$: four divisions by 100 take 100M records down to one. Binary search inside one node costs roughly 50 cycles, and a CPU can issue 8 to 16 SIMD operations per cycle. SIMD stands for single instruction, multiple data: one instruction applies the same arithmetic to several numbers packed side by side in a wide register. So in the time one node takes, a CPU could run at least $50 \times 8 = 400$ arithmetic operations, and the node buys a precision gain of 1/100: the range left to search shrinks to a hundredth. A model wins if it achieves a precision gain better than 1/100 per 400 arithmetic operations, even with every B-tree node already in cache.

The **Recursive Model Index** (RMI) uses this budget well. It is a hierarchy of models in *stages*. Stage 0 is one model that sees every key. Its output does not need to be a good position: it only chooses which model in the next stage to ask. The last stage predicts the position. Each model in the last stage only has to fit a small slice of the keys, which is a much easier last-mile problem.

$$
L_0 = \sum_{(x,y)} \big(f_0(x) - y\big)^2 \qquad L_\ell = \sum_{(x,y)} \big(f_\ell^{(\lfloor M_\ell f_{\ell-1}(x)/N \rfloor)}(x) - y\big)^2
$$
*Stage-wise training from the paper: x is a key, y its position, M_l the number of models in stage l. The floor term picks which model of stage l sees key x. Each model is trained on squared error over only the keys routed to it.*

Training happens stage by stage, not end to end. Train stage 0 on all keys, run it to route each key to a stage-1 model, train each stage-1 model on its own keys, and so on. Finally, run the last stage on every stored key and store each leaf model's min_err and max_err. There is no search between stages: a model's output is directly turned into the index of the next model. The rule is the floor term in the formula: the predicted position divided by N is the fraction of keys below x, and multiplying that fraction by $M_\ell$ and rounding down picks the model that owns that slice of the keys.

Now a worked example with 16 skewed keys and a 2-stage RMI: one linear model on top, $M = 4$ linear leaf models below. All lines are least-squares fits; predictions round to the nearest position and are clamped to 0 to 15 (key 120 gives 18.21 under the single line), and leaf numbers are clamped to 0 to 3.

**Animation: One line versus a 2-stage RMI on 16 skewed keys**
1. Sixteen keys: dense at the low end (1 to 15), sparse at the high end (55 to 120). The CDF bends, so no single line fits it well.
2. One line, f0(x) = 0.1215 × x + 3.6272, fitted to all keys. Errors run from -4 to +2, so every lookup must search a 7-slot window.
3. Reuse that same line as stage 0, but only to route: leaf = floor(4 x f0(x) / 16). The slices are uneven (2, 9, 2 and 3 keys). Unlike a B-tree, an RMI does not balance its children.
4. Each leaf fits its own line to its own keys. The errors shrink to the range -1 to +1 (leaf L1) and 0 (the other three). The worst window drops from 7 slots to 3.

The leaf models and their stored bounds are: L0 $(a, b) = (1.0000, -1.0000)$, error 0; L1 $(0.2643, 2.1524)$, errors from -1 to +1; L2 $(0.0714, 8.0714)$, error 0; L3 $(0.0395, 10.3158)$, error 0. Step through a lookup of key 12 below.

**Animation: Looking up key 12 in the 2-stage RMI**
1. Stage 0 evaluates its line. 5.085 is a poor position estimate (key 12 is at position 6), but it only has to pick a leaf.
2. Route without searching: floor(4 x 5.085 / 16) = floor(1.271) = 1, so leaf L1 handles this key.
3. Leaf L1 predicts 0.2643 x 12 + 2.1524 = 5.324, which rounds to 5.
4. The stored bounds give a window of positions 4 to 6 (hi = 7 is exclusive). Only 3 of the 16 keys are candidates.
5. mid = 5 holds key 9, which is smaller than 12, so the answer is to the right: lo becomes 6.
6. mid = 6 holds key 12, not smaller than 12, so hi becomes 6. The loop ends and lookup returns position 6: two comparisons in total.

> **key:** An RMI separates model size from execution cost. A lookup evaluates exactly one model per stage, however many leaf models exist. Adding leaves makes each leaf's slice smaller and its error bounds tighter without adding work per lookup.

The paper also builds **hybrid indexes**: after training, any leaf whose maximum absolute error exceeds a threshold is replaced by a small B-tree over its keys. In the worst case, when no model fits, every leaf becomes a B-tree, which bounds the learned index's worst case by a B-tree's. In the reported experiments, small networks (0 to 2 hidden layers, the layers between input and output; with 0 the network is just a linear model) worked best on top and plain linear models at the bottom, since linear models are cheap and can be fitted optimally in one pass.

How big is an RMI? Each linear leaf stores a slope and an intercept, 16 bytes as two 8-byte doubles, plus its error bounds; the root is a handful of numbers. So the size depends on the number of leaves $M$, not on the number of keys $N$. For the paper's 200M-key datasets, 10,000 leaves at 16 bytes each is 160,000 bytes, 0.15 MiB, and 200,000 leaves is 3.05 MiB: exactly the sizes Kraska et al. report in their Figure 4, so those figures count the two parameters per leaf. The 128-key-per-page B-tree on the same data took 13.11 MB.

$$
\text{size} \approx M \cdot (16 + 2b) \text{ bytes}
$$
*M leaves, 16 bytes of slope and intercept each, and two error bounds of b bytes each. With 4-byte bounds, 200,000 leaves take 4.8 MB (4.58 MiB); with 8-byte bounds, 6.4 MB.*

How do you choose $M$ and the stage-0 model? Kraska et al. used a grid search over networks with zero to two hidden layers and 4 to 32 units per layer, and found simple linear leaves best. The SOSD study tuned its RMIs automatically with a tool called CDFShop, which can take several minutes per dataset, and the benchmark's RMI chooses among model types such as linear, linear spline and log-linear. The lab in lesson 9 shows why the choice matters: a least-squares line as stage 0 on a strongly curved CDF, such as that of log-normal keys, crowds most keys into a few leaves, and adding leaves does not shrink the widest of them.

> **warn:** Do not read stage-0 output as a position. In the example it predicts 3.75 for key 1, which is at position 0. Stage 0 is graded only on whether it routes keys to leaves that can fit them, not on its own accuracy.

**Quiz:** You double the number of leaf models in a 2-stage RMI from 10,000 to 20,000. What happens to the per-lookup work of evaluating models?
A. It stays the same: one stage-0 model and one leaf model per lookup
B. It roughly doubles, because the top model must compare against twice as many leaves
C. It grows by one level, like adding a level to a B-tree
D. It halves, because each leaf covers half as many keys

*Answer:* A. It stays the same: one stage-0 model and one leaf model per lookup. Routing is arithmetic: floor(M x f0(x) / N) jumps straight to a leaf, whatever M is. More leaves cost memory and can tighten error windows, which can shorten the final search, but model evaluation stays one model per stage.

**Quiz:** Leaf L1 in the example has 9 keys and errors from -1 to +1, while the other leaves have zero error. If you could afford one more leaf model, where should it go?
A. Split L0, because it has the fewest keys
B. Split L1, because it has the widest error window and covers the most keys
C. Add it on top as a stage-0 model, to improve routing accuracy
D. Nowhere: zero-error leaves prove the RMI is already optimal

*Answer:* B. Split L1, because it has the widest error window and covers the most keys. Lookups routed to L1 search 3 slots and everyone else searches 1. Splitting L1 into two narrower slices is where extra capacity reduces search work. This is the intuition behind adaptive designs like ALEX and the error-driven segmentation of the PGM-index.

**Quiz:** Look up key 50, which is not stored, in the same 2-stage RMI. Stage 0 gives 0.1215 x 50 + 3.6272 = 9.70. Which leaf handles it, and which position does the lookup return?
A. Leaf L1, like key 12; position 11, the slot of key 41
B. Leaf L2; no position, because 50 is not stored
C. Leaf L3; position 13, the slot of key 70
D. Leaf L2; position 12, the slot of key 55

*Answer:* D. Leaf L2; position 12, the slot of key 55. Routing: floor(4 x 9.70 / 16) = floor(2.43) = 2, so leaf L2. It predicts 0.0714 x 50 + 8.0714 = 11.64, which rounds to 12, and its error is 0, so the window is position 12 alone. Key 55 sits there, the first key that is at least 50, so the lookup returns 12, the lower bound of 50.

## Lesson 3: Error windows, exponential search and monotonic models

After the model predicts position $p$, the learned index still has to find the record. Kraska et al. store, for every leaf, the worst under- and over-prediction over its keys and search only the window from p + min_err to p + max_err. Inside that window they use **model-biased binary search**: an ordinary binary search whose first midpoint is $p$ itself, not the window center. For string keys, where each comparison is expensive, they also tested **biased quaternary search**, which probes $p - \sigma$, $p$ and $p + \sigma$ first ($\sigma$ is the leaf's standard error: the standard deviation of its prediction errors, the typical distance between a prediction and the true position) so that the CPU can prefetch all three. Prefetching means requesting all three memory locations at once, so their cache misses overlap instead of being paid one after another.

The cost of a bounded binary search depends on the *worst* error of the leaf, not on how far off this particular prediction was: a window of $W$ slots costs about $\log_2 W$ probes, whether the key is at $p$ or at the edge. ALEX (Ding et al., SIGMOD 2020) uses **exponential search** instead: probe $p \pm 1, p \pm 2, p \pm 4, \dots$ until the key is bracketed, then binary search inside the last bracket. Its cost grows with the *actual* error $d$ of this lookup, and it needs no stored bounds at all. The doubling steps pass the key after about $\log_2 d$ probes, and the last bracket is about $d$ slots wide, so binary search inside it takes about $\log_2 d$ more: about $2\log_2 d$ probes, plus one at $p$ itself. Exponential search therefore wins when $1 + 2\log_2 d < \log_2 W$, that is when $d^2 < W/2$, or $d < \sqrt{W/2}$, which is about 45 for a window of 4,096 slots.

**Animation: Probes needed: bounded binary versus exponential search**
1. Simplified probe-count model (real cost also depends on cache misses). A 4,096-slot window costs 12 probes for every key. Exponential search is cheaper when the actual error is below about 45, a bit under sqrt(4,096) = 64.
2. A badly fitting leaf with a 2^20-slot worst case: bounded search pays 20 probes on every lookup, even when most predictions are close. Exponential search pays only for the error it actually meets.
3. A tight leaf with a 16-slot window: bounded search costs 4 probes and exponential search loses as soon as the error exceeds a few slots. Neither strategy wins everywhere.

ALEX reports that, in its experiments, exponential search without bounds was faster than binary search with bounds, because good models put most keys very close to the prediction. The crossover in the figure is the inequality derived above: $1 + 2\log_2 d < \log_2 W$ exactly when $d < \sqrt{W/2}$, about 45 for a 4,096-slot window. A rougher rule of thumb, $d < \sqrt{W}$, drops the extra probe at $p$ and is off by a factor of about 1.4.

There is a subtle correctness issue too. The stored bounds come from running the model on the *stored* keys. A range query or an insert asks for the lower_bound of a key that may not be stored. If the model is **monotonic** (a larger key never gets a smaller prediction), an absent key's lower_bound is at most one slot past the window's right edge, so a search up to p + max_err + 1, clamped to the array, is exact. If it is not monotonic, which a neural network or an RMI with leaf boundaries can easily be, the true lower_bound of an absent key can lie outside the window.

**Predict:** A non-monotonic leaf predicts position 900 for stored key 5,000 and position 880 for an absent key 5,001. Its stored bounds are min_err = -10, max_err = +10. Where can the lower_bound of 5,001 be, and what goes wrong?

*Answer:* The lower_bound of 5,001 is the slot right after key 5,000, so it is near 901. The window for 5,001 is 870 to 890, which does not contain it. A plain bounded search returns the edge of the window, a **wrong** answer. The paper lists three fixes: force the model to be monotonic, or detect that the search ended on a window boundary and widen it, or use exponential search, which keeps going until it brackets the key.

> **warn:** Always handle the case where the search lands on the edge of the window. With stored min/max bounds, a hit on the boundary is the signal that a non-monotonic model may have pushed the true answer outside.

> **key:** Bounded search costs the leaf's worst-case error on every lookup. Exponential search costs the error of this lookup. Tight models favour bounded search; loose models with mostly good predictions favour exponential search.

**Quiz:** A leaf has min_err = -2,000 and max_err = +2,000, but 99% of its keys are predicted within 8 slots. Which search strategy is likely faster on average, and why?
A. Exponential search, because its cost follows the typical error (about 8) rather than the 4,001-slot worst case
B. Bounded binary search, because the window guarantees correctness
C. Neither: both cost log2 of the array size
D. Linear scan, because errors are small

*Answer:* A. Exponential search, because its cost follows the typical error (about 8) rather than the 4,001-slot worst case. Bounded binary search over 4,001 slots needs about 12 probes for every key. Exponential search with an error of 8 needs about 1 + 2 log2(8) = 7. Since nearly all keys are close, the exponential strategy wins on average, which is the effect ALEX measured.

**Quiz:** Spot the bug. A learned index answers range scans by computing p = round(f(lo_key)), then binary searching [p + min_err, p + max_err] and scanning forward from the result. f is a small neural net and the bounds were computed on stored keys. Range scans sometimes miss the first few rows. Why?
A. Binary search is the wrong algorithm; it should be linear
B. The error bounds should be computed on random keys, not stored keys
C. lo_key is usually absent, and a non-monotonic f can place its lower_bound outside the stored window
D. Rounding should be floor, not round

*Answer:* C. lo_key is usually absent, and a non-monotonic f can place its lower_bound outside the stored window. Bounds from stored keys only guarantee hits for stored keys. A range start is usually not a stored key, and a non-monotonic model can predict it far from its stored neighbours. Widen the search when it ends on a window edge, use exponential search, or use a monotonic model.

## Lesson 4: PGM-index: guaranteed error with optimal linear segments

The RMI fixes its shape first (stages, models per stage) and measures the errors afterwards, so its error is whatever the data gives. The **PGM-index** (Piecewise Geometric Model index, Ferragina and Vinciguerra, VLDB 2020) turns this around: you choose the maximum error $\varepsilon$ up front, and the structure is built to meet it.

Its building block is an $\varepsilon$-approximate **segment**: a triple (first key, slope, intercept) such that, for every key $k$ it covers, the line's prediction is within $\varepsilon$ of the key's true position. A segment takes constant space (two floats and one key) whether it covers 10 keys or 10 million. A **piecewise linear approximation** (PLA) is a sequence of such segments covering all keys.

$$
\big|\,\text{slope}\cdot k + \text{intercept} - \operatorname{rank}(k)\,\big| \le \varepsilon \quad \text{for every key } k \text{ in the segment}
$$
*rank(k) is the true position of k in the sorted array. A lookup then searches only 2 epsilon + 1 slots around the prediction.*

How many segments are needed? The paper uses a streaming algorithm from time-series compression (O'Rourke, 1981) that computes the **minimum** number of segments in linear time. It adds points (key, position) one at a time while some line still fits all of them within $\varepsilon$; geometrically, while the convex hull of the points (the smallest convex shape enclosing them, like a rubber band stretched around them) fits in a strip of height $2\varepsilon$. When the next point breaks this, it closes the segment and starts a new one.

How does the streaming algorithm know a line still fits? Turn each point (key, position) into a vertical bar from position minus $\varepsilon$ to position plus $\varepsilon$. A valid segment is any line that crosses every bar. The set of such lines is convex, and its slope range is set by two extreme lines: the steepest and the flattest line that still cross all bars, each touching the top of one bar and the bottom of another. A new bar that lies wholly below the flattest line or wholly above the steepest one ends the segment. Otherwise it can only cut the range: the steepest line is re-drawn through the new bar's top, the flattest through its bottom.

Which old point does the re-drawn line pivot on? Only points on the convex hull of the bar bottoms (for the steepest line) or of the bar tops (for the flattest) can ever be pivots, so the PGM library keeps those two hulls and drops points that can no longer matter. Each point enters and leaves a hull at most once, which makes the whole pass linear time. The **shrinking cone** of the FITing-tree (Galakatos et al., SIGMOD 2019, an earlier index built from error-bounded segments) is simpler: it pins every segment to pass exactly through its first point, so only the slope is free and each new point just intersects the slope interval with its own. Pinning the origin throws away valid lines, so the cone closes segments earlier.

**Animation: Feasible slopes for a first segment (epsilon 1): optimal versus cone**
1. These are the first 10 of the 24 keys used below. Slopes are in positions per key unit. After keys 2 and 3, any slope from -1 to 3 has some line crossing both bars. The cone, pinned at (2, 0), allows only 0 to 2.
2. Each new key narrows both ranges. After key 8 the optimal range is 0.333 to 1 while the cone is down to 0.5 to 0.833.
3. After key 14 the optimal range is 0.5 to 0.818 and the cone's is 0.6 to 0.75. The segment line given later in this lesson, slope 0.6629, lies in both.
4. From the first key, reaching key 40 at position 9 needs a slope of 0.21 to 0.26, far below the cone's minimum of 0.6, and the optimal range empties too. Both close the segment (s0 below); on the 24-key example below they agree, on real data they do not.

On a fresh draw of 400,000 log-normal keys ($\mu = 0, \sigma = 2$), a Python port of the optimal algorithm needed 1,489, 72 and 22 segments at $\varepsilon$ = 8, 64 and 512, and the shrinking cone needed 2,090, 91 and 26: 40%, 26% and 18% more. The PGM paper reports the same direction at scale, with the optimal algorithm using 20% to 75% fewer segments on synthetic datasets of a billion keys and 30% to 63% fewer on real ones.

Here is that process on 24 keys with $\varepsilon = 1$. The keys come in three regimes: a dense run, a second dense run starting at 40, and a sparse tail.

**Animation: Covering 24 keys with segments of error at most 1**
1. Twenty-four sorted keys, positions 0 to 23. We want the fewest lines such that every key's predicted position is within 1 of its true position.
2. Segment s0 grows from key 2 through key 14. Adding key 40 at position 9 would need a jump no line within error 1 can make, so s0 closes after 9 keys.
3. Segment s1 covers keys 40 to 50, and s2 covers the sparse tail 95 to 310. Three segments cover all 24 keys; the greedy procedure gives the minimum count.
4. Predictions from one valid line per segment, rounded. In the tail, keys 95, 160 and 200 are off by 1 after rounding; their unrounded errors (-0.62, +0.75, +0.74) stay inside the limit of 1.

The segment lines used here, as (first key, slope, intercept) with the line evaluated at key minus first key (which keeps the arithmetic precise for large 64-bit keys), are s0 = (2, 0.6629, 0.129), s1 = (40, 0.6771, 9.115) and s2 = (95, 0.0251, 17.622). A useful bound follows from the definition: any $2\varepsilon$ consecutive keys can be covered by the flat line through the middle of their positions, so every segment in the optimal PLA covers at least $2\varepsilon$ keys and the number of segments $m$ obeys:

$$
m \le \frac{n}{2\varepsilon}
$$
*Lemma 2 of the PGM paper. In practice, when the data is regular, m is far smaller than this worst-case bound.*

Now the recursion that makes it a *pure* learned index. Take the first key of every segment (here 2, 40 and 95), treat them as a new sorted array, and build an optimal PLA over them with the same $\varepsilon$. Repeat until one segment remains: that segment is the root. Because each level shrinks the count by a factor of at least $2\varepsilon$, there are $O(\log_{2\varepsilon} m)$ levels, and each level costs one multiply-add plus a binary search over $2\varepsilon + 1$ slots. No B-tree is needed anywhere, unlike the FITing-tree (which indexes its segments with a B+tree) or the RMI's hybrid fallback.

**Animation: A two-level PGM-index looking up key 44**
1. Each node is one segment. The root's segment indexes the first keys of the level below, exactly as a leaf segment indexes the data.
2. Root: 0.0218 x (44 - 2) - 0.138 = 0.78, rounded to 1. Search slots 0 to 2 of the level below for the last first-key <= 44: that is 40, so go to s1.
3. s1: 0.6771 x (44 - 40) + 9.115 = 11.82, rounded to 12. Binary search positions 11 to 13 (2 epsilon + 1 = 3 slots) and find 44 at position 12.

How small does this get on bigger data? Below are segment counts from the optimal algorithm on another draw of 400,000 synthetic 64-bit keys (so eps 8 gives 1,521 here against 1,489 above), one set drawn from a log-normal distribution ($\mu = 0, \sigma = 2$, the shape of the RMI paper's synthetic dataset) and one drawn uniformly at random. A log-normal key is $e$ raised to a normally distributed number; $\mu$ and $\sigma$ here are the mean and standard deviation of that normal number, not of the keys, and this $\sigma$ is unrelated to the search spread in lesson 3. Most such keys are small and a few are huge, a long right tail. The bound $n / 2\varepsilon$ would allow $400{,}000 / 128 = 3{,}125$ segments at $\varepsilon = 64$.

**Animation: Optimal segments for 400,000 keys as epsilon grows**
1. Log-normal keys: 1,521 segments at eps 8 but only 72 at eps 64. At 24 bytes per segment (8-byte key, slope and intercept), that is 1,728 bytes, about 29 times less than one 16-byte entry (key and pointer) per 128-key page: 3,125 pages, 50,000 bytes.
2. Uniform random keys: 1,488 segments at eps 8 even though the distribution is a straight line. Random gaps make positions wander by more than 8 slots at small scale. At eps 512 one segment suffices.

A close relative, **RadixSpline** (Kipf et al., 2020), is built the same bottom-up way in a single pass: an error-bounded spline over the data, which is a chain of chosen (key, position) points joined by straight lines, so interpolating between two neighbouring points predicts a position within the error bound. It adds a flat *radix table*, an array of $2^r$ entries indexed by the top $r$ bits of the key, that tells which spline points to binary search. It has just two parameters, the error bound and $r$.

> **key:** Pick epsilon, get a guarantee. The PGM-index fixes the last-mile search to 2 epsilon + 1 slots per level, uses the fewest segments that can meet that bound, and so its space adapts to how regular the data is.

> **tip:** Fewer levels is not automatically faster. The SOSD (Search on Sorted Data) benchmark study (Marcus et al., 2020) found cache misses were the single most explanatory performance counter, one of the event counts the CPU hardware keeps, such as cache misses, branch mispredictions and instructions run: each PGM level likely costs a cache miss, so a large RMI with a low error can beat a PGM-index of similar error, while an RMI that cannot get its error down loses that edge.

**Quiz:** You halve epsilon in a PGM-index over the same data. What do you expect?
A. Fewer segments and a faster last-mile search
B. More segments (more memory), a smaller search window per level, and possibly more levels
C. The same number of segments, because the optimal PLA does not depend on epsilon
D. Lookups become approximate

*Answer:* B. More segments (more memory), a smaller search window per level, and possibly more levels. A tighter error bound means each line covers fewer keys, so m grows (the bars show 72 segments at eps 64 versus 139 at eps 32 for log-normal keys). Each level's search window shrinks to 2 epsilon + 1, and the fan-out per level, at least 2 epsilon, shrinks too, so the tree can get deeper.

**Quiz:** Why can uniform random keys need about as many segments as log-normal keys at epsilon 8?
A. The greedy algorithm is not optimal for uniform data
B. Uniform keys have duplicates
C. Linear models cannot represent a uniform CDF
D. At small scale, random gaps make the positions deviate from any line by more than 8 slots, so the distribution's global shape barely matters

*Answer:* D. At small scale, random gaps make the positions deviate from any line by more than 8 slots, so the distribution's global shape barely matters. The uniform CDF is a straight line globally, but the actual positions of random keys wander around that line, and over 400,000 keys those excursions exceed 8 slots often. With a larger epsilon the wiggles fit inside the band and uniform data collapses to a single segment at eps 512. Model the data you have, not the distribution it came from.

## Lesson 5: Updatable learned indexes: ALEX, the dynamic PGM and LIPP

Everything so far assumed a read-only array. Inserting into a sorted dense array means shifting every later record, and new keys can shift the CDF so that stored error bounds stop holding; the original paper lists write-heavy workloads as an open problem. A B+tree, recall from the prerequisite course, absorbs inserts with free space at the end of each leaf and splits a leaf when it fills. This lesson covers three learned designs that absorb inserts in different ways: **ALEX** keeps gaps inside its leaves, the **dynamic PGM-index** rebuilds sorted runs the way an LSM tree does, and **LIPP** gives every key an exact slot and grows the tree on conflicts.

**ALEX** (Ding et al., SIGMOD 2020) keeps the free space inside its leaves. Its leaves, called data nodes, each hold a linear model and a **Gapped Array**: an array with free slots spread between keys instead of only at the end as in a B+tree leaf. Keys are placed by **model-based insertion**, at the slot the model predicts, so lookups usually land right on the key. Gaps absorb inserts without large shifts, and a bitmap records which slots hold keys so that scans skip gaps.

ALEX's inner nodes also hold a linear model, but it computes which child pointer to follow, so there is no search between levels. The model is not fitted to put equal numbers of keys in each child. Its job is to cut the key space into pieces whose CDF is nearly linear, so one part of the key space can be split finely and another coarsely. Every inner node has a power-of-two number of pointers, and several pointers may point to the same child, which lets a child split without retraining anything above it.

A worked example. A data node holds 6 keys at ALEX's default lower density limit $d_l = 0.6$, the density a node has right after an expansion (bulk load uses 0.7), so it has $6 / 0.6 = 10$ slots. The model is a least-squares line on (key, rank), scaled from 6 positions to 10 slots: slot $= \lfloor 0.1654k - 1.0696 \rfloor$. Each key goes to its predicted slot, or to the next free one to the right if that is taken.

**Animation: A Gapped Array absorbing two inserts**
1. Model-based placement: 12, 15 and 21 predict slots 0, 1 and 2; 40 predicts 5.54 (slot 5), 44 predicts 6.21 (slot 6) and 58 predicts 8.52 (slot 8). Gaps (_) are left where the model expects no keys. Density is 6/10.
2. Insert 50: the model predicts 7.20, slot 7. It is a gap between 44 and 58, so 50 drops in with no shifting. Density 7/10.
3. Insert 42: it predicts slot 5, held by 40, and 42 must sit between 40 and 44 with no gap there. ALEX shifts toward the nearest gap: 40 moves left to slot 4, and 42 takes slot 5. One move, not a shift of the whole tail.
4. Density is now 8/10 = 0.8, the default upper limit d_u. The next insert first expands the node to 8 / 0.6, about 13 slots, re-placing every key with a rescaled or retrained model. Meanwhile 40 sits one slot left of its prediction; exponential search finds it.

ALEX decides between growing and splitting a node with two statistics per data node: (a) the average number of exponential search iterations per operation, and (b) the average number of shifts per insert. When a node is created, it computes the *expected* values under the assumption that future keys follow the current ones: (a) as the average of $\log_2(|\text{predicted} - \text{actual}| + 1)$ over its keys, and (b) from the packed runs in the Gapped Array, since inserting into a run of $n$ keys with no gap shifts about $n/4$ keys on average. While the node is used, it counts the *empirical* values. The source code combines them into one cost:

$$
\text{cost} = 20 \cdot \text{iterations} + 0.5 \cdot \text{shifts} \cdot \text{insert fraction}
$$
*Weights from ALEX's source (alex_base.h). A full node expands with a scaled model unless its empirical cost exceeds both 1.5 times its expected cost and 20; then cost picks expand and retrain or a split, and a split goes sideways unless the parent is at maximum size.*

A second worked example, for the cost check, simulated in a simplified way (iterations taken as $\log_2$ of each insert's prediction error plus one, real shifts counted). A node holds the 40 keys 25, 50, ..., 1000 in 66 slots (density 0.6). Placement is exact, so the expected iterations are 0, and its few packed two-key runs give expected shifts of 0.35 per insert: an expected cost of 0.5 x 0.35 = 0.175. At density 0.8 the node is full, which takes 13 inserts. Run 1 inserts 13 random keys between 26 and 999. Run 2 inserts the 13 consecutive keys 501 to 513, a distribution the model never saw.

**Animation: ALEX cost check after 13 inserts (simulated)**
1. Inserts that follow the old distribution: iterations 0.54 and shifts 0.31 per insert give an empirical cost of about 11. That is more than 1.5 x 0.175 but below the floor of 20, so ALEX expands the node and only rescales its model.
2. Inserts 501 to 513 pile into one packed run: iterations 2.54 and 8.1 shifts per insert, an empirical cost of 54.8. It exceeds both thresholds, so the model is judged stale and ALEX weighs expand and retrain against a split.

For run 2 the simulation evaluates two options with the same expected-cost formula. Expanding to 88 slots with a retrained line still leaves the 13-key cluster badly predicted: expected cost 25.5. Splitting the key space in half gives a left node of 32 keys (cost 21.8, it holds the cluster) and a right node of 21 keys (cost 0.17, no cluster), 13.2 on average per key, so the split wins. **Splitting sideways** works like a B+tree split: the parent's redundant pointers are shared between the two new nodes, or the parent's pointer array is doubled, and the split can propagate to the root. **Splitting down** turns the data node into an inner node with two new data nodes below it, which a B+tree has no analogue for. On its benchmarks the paper reports up to 4.1 times the throughput of a B+tree across read-write workloads, never worse, with up to 2000 times smaller index size.

The **dynamic PGM-index** takes the rebuild route. It keeps a series of sets $S_0, S_1, \dots$, each either empty or holding exactly $2^i$ keys, with a static PGM-index on each. To insert a key, find the first empty set $S_i$, merge $S_0, \dots, S_{i-1}$ and the new key into it (there are exactly $2^i$ of them, since $1 + \sum_{j<i} 2^j = 2^i$), build a PGM over the merged sorted run, and empty the smaller sets. This is the classic logarithmic method for making a static structure dynamic, which the PGM paper adapts to learned indexes; it behaves like the sorted runs of an LSM tree, and deletes are tombstones there too.

**Animation: Eight inserts into a dynamic PGM-index**
1. Insert 17: S0 is empty, so 17 alone becomes S0. One key written.
2. Insert 4: S0 is full, S1 is empty. Merge 17 with 4 into S1 and rebuild its PGM. Two keys written; S0 is empty again.
3. Insert 29 goes to S0. Insert 11 finds S0 and S1 full and S2 empty, so 29, 4, 17 and 11 merge into S2: four keys written in one rebuild.
4. Inserts 8, 23 and 2 repeat the small pattern: 8 into S0, then 8 and 23 into S1, then 2 into S0. A lookup must now search three sets and keep the answer from the right one.
5. Insert 35 cascades: every set is full up to S2, so all eight keys merge into S3. Over the 8 inserts, 1+2+1+4+1+2+1+8 = 20 key writes, 2.5 per insert, and no key took part in more than 4 builds.

Each merge moves a key into a strictly larger set, so over $n$ inserts it takes part in at most about $\log_2 n$ builds, and each build is linear in its size: $O(\log n)$ amortized time per insert. The price is paid by reads: a lookup searches every non-empty set, $O(\log n\,(\log m + \log \varepsilon))$ in the paper's bound, and range queries merge results from all sets. The paper also gives a worst-case variant that spreads each rebuild over the next $2^i$ inserts. In its experiments, the simpler amortized version was 13% to 71% faster than a B+tree in most mixes of queries, inserts and deletes.

**LIPP** (Wu et al., VLDB 2021) removes the last-mile search altogether. Every node is an array of 16-byte entries of three types: NULL (an empty slot), DATA (one key and its payload) or NODE (a pointer to a child node), with a bit vector recording the types. A node's monotonic model predicts an exact entry. A lookup follows NODE entries down until it reaches a DATA or NULL entry: no binary search, no exponential search. An insert that lands on a NULL entry just fills it. One that lands on a DATA entry is a **conflict**: LIPP creates a child node holding both keys and turns the entry into a NODE.

**Animation: LIPP toy: precise slots and a child on every conflict**
1. Simplified model: slot = floor(key / 12.5) over keys 0 to 100. Each of the six keys has its own slot; _ marks NULL entries.
2. Insert 80: 80 / 12.5 = 6.4, slot 6, which is NULL. It becomes DATA. Nothing shifts, and no other entry changes.
3. Insert 41: 41 / 12.5 = 3.28, slot 3, already DATA (38). Conflict: slot 3 becomes NODE and a 4-slot child over keys 37.5 to 50 places 38 at slot 0 and 41 at slot 1.
4. Insert 39: root slot 3 is NODE; the child puts 39 at floor((39 - 37.5) / 3.125) = 0, where 38 sits. Another conflict, another level: the grandchild over 37.5 to 40.6 places 38 at 0 and 39 at 1.
5. Looking up 39 now takes three model evaluations, one per level, and zero searches. Clustered inserts deepen the tree, which is why LIPP needs the adjustment rule described next.

To keep depth bounded, LIPP builds each node's model to minimize its **conflict degree** (the most keys mapped to any one slot) and periodically rebuilds a subtree: when the subtree has received at least $\beta = 2$ times as many keys as it had at its last build, and conflicts make up at least $\alpha = 0.1$ of the inserts since then. Nodes with fewer than 64 keys never trigger a rebuild, and very large nodes (near 16 MB) are frozen. The paper proves $O(\log N)$ height and $O(\log^2 N)$ amortized insert cost. On its YCSB dataset (user ids from the Yahoo! Cloud Serving Benchmark) it reports lookups of 24 ns for LIPP, 69 ns for ALEX, 152 ns for the PGM-index and 238 ns for a B+tree, and inserts of 71, 205, 217 and 1,114 ns respectively.

**Animation: Average latency on YCSB, from the LIPP paper (Table 1)**
1. Lookups. LIPP's lookups cost only a walk down the tree; ALEX adds an exponential search in the leaf, and the dynamic PGM searches several sets. These are the authors' numbers.
2. Inserts. A B+tree insert shifts keys within a leaf and splits; LIPP fills a NULL entry or makes one child. Read these as one paper's ranking on one workload.

Side by side:

- **ALEX**: lookup is one model per level plus an exponential search in the leaf; insert usually fills a nearby gap; space is the gaps (density 0.6 to 0.8); distribution shift shows up as cost drift, which triggers retraining or splits.
- **Dynamic PGM**: lookup searches every non-empty set; insert is amortized $O(\log n)$ through merges; space stays close to the static PGM; shift only affects future rebuilds, never correctness.
- **LIPP**: lookup is one model per level and no search; insert fills a slot or creates a child; space is empty slots and small conflict nodes; shift deepens the tree until a subtree rebuild.

On concurrency, the LIPP paper suggests latch coupling as used for B+trees (the latch crabbing taught in btree-vs-lsm-compaction) and argues that precise positions cause fewer conflicts between operations, since an insert never shifts a neighbour.

All three designs are presented here single-threaded. Concurrent learned indexes are their own line of work: XIndex (Tang et al., PPoPP 2020) and FINEdex (Li et al., VLDB 2022) are good starting points.

> **key:** Updatable learned indexes trade the dense array for slack. ALEX spreads gaps so inserts rarely shift; the dynamic PGM keeps runs immutable and rebuilds them like an LSM; LIPP gives each key an exact slot and pays with depth on conflicts. Each one detects a stale model in its own way: cost drift, rebuilds, or conflict counts.

**Quiz:** A table's keys are inserted in an order whose distribution differs sharply from the keys already loaded. In ALEX, what is the main risk and the built-in response?
A. The model becomes inaccurate, leaving long runs with no gaps; ALEX detects the cost drift and splits or retrains nodes
B. Keys are lost because model-based insertion overwrites slots
C. Deletes slow down because they must shift keys
D. Nothing, because exponential search makes model accuracy irrelevant

*Answer:* A. The model becomes inaccurate, leaving long runs with no gaps; ALEX detects the cost drift and splits or retrains nodes. Model-based insertion depends on the model; if new keys do not follow it, they pile up and create long contiguous runs where every insert shifts many keys and searches go further. ALEX compares observed cost with the expected cost from its cost models and then expands with retraining or splits the node.

**Quiz:** A dynamic PGM-index has received 7 inserts and holds sets S0, S1 and S2 (1, 2 and 4 keys). What does the 8th insert cost, and why do lookups get cheaper afterwards?
A. It writes 1 key, because only S0 changes
B. It writes 8 keys into S3, and lookups then search 1 set instead of 3
C. It writes 4 keys, because S2 absorbs the new key
D. It rebuilds every set in place, so lookups are unchanged

*Answer:* B. It writes 8 keys into S3, and lookups then search 1 set instead of 3. S0, S1 and S2 are all full, so the first empty set is S3: all 7 old keys plus the new one, 8 keys, are merged and one PGM is built. The three smaller sets become empty, so a lookup now searches a single set. The expensive inserts are exactly the ones that make reads cheap again.

**Quiz:** Keys arrive in a tight cluster that all map to one LIPP root slot. What happens before the adjustment rule kicks in?
A. Lookups start doing longer binary searches in the leaf
B. Keys are shifted right to make room, as in a Gapped Array
C. The cluster is rejected until the root is retrained
D. Each new conflict adds a child node, so the path to those keys gets deeper

*Answer:* D. Each new conflict adds a child node, so the path to those keys gets deeper. LIPP never searches inside a node and never shifts; a key that lands on a DATA entry creates a child node. A cluster therefore makes a deep chain of small nodes. Once a subtree has doubled since its last build and at least 10% of its inserts were conflicts, LIPP rebuilds it with a better model.

## Lesson 6: Learned indexes on disk: LSM files, Bigtable and when they pay off

The previous lesson made the structure itself updatable. The other answer to writes is to avoid updating the index at all: rebuild it whenever the data is rewritten anyway, and keep it read-only in between. Storage engines that write immutable sorted files already work this way, which makes them the most natural home for a learned index.

This approach suits the LSM trees from your prerequisite course. Their SSTable files are immutable and written in sorted order during flushes and compactions, which is exactly when a one-pass learned index can be trained for almost no extra cost. The RadixSpline paper makes exactly this argument: the merge already produces sorted data, so training adds only a small constant overhead. Bourbon (Dai et al., OSDI 2020), a research LSM store, learns piecewise linear models for these files.

The clearest real-system story is Google's **Bigtable** (Abu-Libdeh et al., 2020). Bigtable's SSTables used a two-level block index; a cache miss on an index block costs an extra read from the distributed file system. The team trained a linear model on string keys (converted to integers with a per-character base: each character is treated as one digit of a number, the way the digits 4 and 2 form 42 in base 10) to predict *byte offset*, then **chose the block boundaries to match the model**: record $k$ goes to block $\lfloor f(k) / \tau \rfloor$, where $\tau$ is the target block size. Because the data layout follows the model, the predicted block is always right, and no keys are stored in the index.

**Animation: Bigtable SSTable lookup: block index versus learned index**
1. Default path: the in-memory level-0 index points to level-1 index blocks, which are loaded when needed. With a cold or crowded cache, a lookup can cost an index-block read before the data-block read.
2. Learned path: one multiply-add gives a block number and an array gives its disk location. The index is tiny, so it stays in memory and no index block has to be fetched.
3. Reported gains on 256M rows of 1 KB with random integer keys: mean latency down 36% for point lookups and 22% for scans; mean throughput up 55% and 28%. They come from fewer block reads, not from faster arithmetic.

> **key:** Bigtable's lesson: if you control the layout, make the data follow the model instead of making the model follow the data. Then the prediction is never wrong and there is no last-mile search across blocks.

When does a learned index pay off? The original paper's own numbers show how much depends on the data. It compared a 2-stage RMI to a read-optimized B-tree with 128 keys per page (its fastest setting, about 13 MB) on datasets of about 200M keys each:

**Animation: Lookup time (ns) from Kraska et al., Figure 4**
1. Maps (longitudes of about 200M map features), a fairly linear CDF: 98 ns with 10k leaves versus 265 ns for the B-tree, with a 0.15 MB index instead of 13.11 MB.
2. Weblogs (request timestamps shaped by class schedules, weekends and holidays), which the authors call almost a worst case: 10k leaves only reach 222 ns, and it takes 200k leaves (3.05 MB) to reach 126 ns.
3. Synthetic log-normal keys, a heavy tail: 178 ns at 10k leaves, improving to 146 ns at 200k. Every RMI here is still smaller than the B-tree.

> **warn:** Treat the headline speedups as conditional. They were measured on in-memory, read-only, sorted integer keys. String keys (only up to 1.12 times faster in the same paper), heavy insert traffic, adversarial key sets and distribution shift (new keys following a different distribution from the one the model was fitted to) all erode the gains, and a well-tuned traditional baseline matters: the SOSD benchmark was built to answer skepticism about comparisons against strong implementations.

**Quiz:** Your service stores immutable sorted files that are rewritten by background compaction, and lookups are read-heavy. Which learned index design fits most naturally?
A. An ALEX-style updatable index, because data changes over time
B. A one-pass, error-bounded index (RadixSpline or PGM-style) rebuilt during each compaction
C. A single deep neural network trained once and never retrained
D. None: learned indexes cannot be used with files on disk

*Answer:* B. A one-pass, error-bounded index (RadixSpline or PGM-style) rebuilt during each compaction. Each file is written once in sorted order and then never modified, so the model never goes stale for that file. A single-pass build during the merge costs little extra, which is exactly the argument the RadixSpline paper makes for LSM trees.

**Quiz:** In Bigtable's design a weak model makes some blocks much larger than the target size tau. What breaks?
A. Lookups return wrong rows
B. Range scans stop working because the model is not monotonic
C. Nothing is incorrect; block sizes just become uneven, which can cost some read efficiency
D. Every lookup must now search neighbouring blocks

*Answer:* C. Nothing is incorrect; block sizes just become uneven, which can cost some read efficiency. Records are assigned to block floor(f(k) / tau) by the model itself, so the predicted block is correct by construction. A monotonic f keeps keys sorted so scans still work. A poor fit only makes block sizes less uniform.

## Lesson 7: Beyond range lookups: learned hashing and learned Bloom filters

*The Case for Learned Index Structures* covers three kinds of index, not one. Besides range indexes it treats **point indexes** (hash maps, which only answer "where is exactly this key") and **existence indexes** (Bloom filters, which answer "could this key be present"). Both can use the same CDF idea, with very different results in practice.

A hash map sends each key through a hash function to one of $M$ slots. A random hash puts two keys in the same slot by chance (a **collision**), and the table must then chain them, probe neighbouring slots or move keys around, each of which costs time or memory. Kraska et al. propose the CDF itself as the hash function, scaled to the table size. If the model learned the CDF perfectly, every key would get its own slot. The paper's own caveat: on uniformly distributed keys the learned function can be no better than a good random hash.

$$
h(k) = \big\lfloor F(k) \cdot M \big\rfloor
$$
*F is a model of the key CDF, M the number of slots. Unlike a range index, the slot need not be exact or sorted, only rarely shared.*

A tiny example: 12 auto-increment ids with a few deletions, 100 to 115, into 12 slots. The random hash is MurmurHash3's 64-bit finalizer taken mod 12. The learned hash is a least-squares line on (key, rank), $0.7126k - 70.98$, rounded to the nearest slot.

**Animation: Twelve ids into twelve slots: random hash versus learned hash**
1. Twelve sorted ids with gaps where rows were deleted. A perfect hash would use all 12 slots exactly once.
2. The random hash: slots 6, 2 and 7 each get two keys (100 and 105, 102 and 111, 108 and 109). Six of the 12 keys share a slot, and three slots stay empty.
3. The learned hash: because the gaps between ids are nearly constant, the line maps the keys to slots 0 to 11 with no collision at all.

How many collisions should a random hash give? With $N$ keys and $N$ slots, a given key is alone when the other $N - 1$ keys all miss its slot, with probability $(1 - 1/N)^{N-1} \approx 1/e$. So about $1 - 1/e$, roughly 63%, of keys share a slot, and since about $N/e$ slots stay empty, about 37% of keys land on a slot that is already taken. Sabek et al. (PVLDB 2022) measured 0.63 to 0.65 of keys sharing a slot for every traditional hash function they tried; Kraska et al. report about 35% conflicts (keys landing on an occupied slot) for random hashing, and 7.9% to 25.9% with a 100,000-leaf RMI as the hash on their three integer datasets.

**Animation: Share of keys that collide: 1M keys into 1M slots**
1. MurmurHash3's finalizer, measured on four synthetic sets generated for this course: 0.632 or 0.633 everywhere, as the 1 - 1/e argument predicts. A random hash ignores the distribution.
2. A 2-stage RMI with 100,000 linear leaves as the hash. Ids with gaps of 1 to 3 drop to 0.243. Uniform, normal and log-normal stay near 0.6, and the normal set put 2,141 keys into one slot.

Sabek et al. explain why: for a piecewise linear model, collisions depend on the **gaps between consecutive sorted keys**. A line scales those gaps, so evenly spaced keys come out evenly spaced and rarely collide, while keys whose gaps vary a lot collide as often as with a random hash, or more. In their benchmark an RMI hash with bucket chaining gave the best probe throughput on four datasets (ids at intervals of 10 with 10% deleted, wiki timestamps, and their synthetic normal and lognormal sets, where it had the fewest collisions of all functions), about 1.4 times the next best function on average, but on fb, osm and book, whose gaps vary widely, learned functions were among the worst choices. With linear probing the gain shrank or vanished, and with cuckoo hashing learned functions lost everywhere except their two most regular datasets. A classic hash also computes at 90 to 100 million keys per second, which a model must match.

> **key:** A learned hash beats a random hash only when the gaps between sorted keys are regular, such as ids with occasional deletions or regular timestamps. On most other data it collides about as often and costs more to compute.

Now existence. A Bloom filter (see btree-vs-lsm-compaction for how it works) answers "definitely absent" or "maybe present", and with the best number of hash functions its false positive rate is about $0.6185^{b}$ at $b$ bits per key: 0.82% at 10 bits. A **learned Bloom filter** replaces most of it with a classifier $f$ that scores how likely a query is to be a key. Above a threshold $\tau$ the answer is "maybe present". Keys the model scores below $\tau$ are its false negatives, and they go into a small **backup Bloom filter**, so every stored key still answers "maybe present": no false negatives, just as before.

$$
\text{FPR} = \text{FPR}_\tau + (1 - \text{FPR}_\tau)\,\text{FPR}_B
$$
*A non-key is a false positive if the model scores it above tau, or, failing that, if the backup filter B lets it through. Kraska et al. split a target p evenly, setting both rates to p/2.*

The paper's test: 1.7M phishing URLs from Google's transparency report. A normal Bloom filter at 1% false positives needs 2.04 MB. A character-level recurrent network of 0.0259 MB, with $\tau$ set for 0.5% false positives on validation URLs, misses 55% of the keys, and those go into the backup filter: 1.31 MB in total, 36% smaller. At a 0.1% target the model misses 76% of keys and the saving drops to 15% (2.59 MB against 3.06 MB).

Mitzenmacher's analysis adds two cautions. First, the guarantee is different: a standard Bloom filter's false positive rate holds for any set of queries chosen in advance, while a learned one has a rate only over a **query distribution**, measured on a test set that must look like future queries. In the paper's example, narrowing the query range tenfold raised the false positive rate from 0.0004 to 0.0022. Second, the design can be improved by **sandwiching**: put a small ordinary Bloom filter *before* the model too. It removes many non-keys up front, so the backup filter after the model can stay small.

$$
\text{FPR}_{\text{sandwich}} = \alpha^{b_1}\big(F_p + (1 - F_p)\,\alpha^{b_2 / F_n}\big)
$$
*alpha = 0.6185; b1 and b2 are bits per stored key for the initial and backup filters; the model has false positive rate Fp and misses a fraction Fn of keys, so the backup holds only Fn of them. The best b2 is a constant; extra bits go to b1.*

**Animation: False positive rate (%) at a fixed bit budget per key**
1. Model with Fp = 1% and Fn = 50%, its own size ignored. At 6 bits per key the learned filter (1.31%) and the sandwich (1.11%) both beat a standard filter (5.60%).
2. At 10 bits: the standard filter reaches 0.82%, while the learned one is stuck just above the model's own 1%. The sandwich reaches 0.16%, because only about 4.8 backup bits per key are worth spending.
3. At 12 bits: 0.31% standard, 1.00% learned, 0.06% sandwiched. To hit 1% the standard filter needs 9.6 bits per key and the sandwich 6.2 plus the model, so the model must be smaller than about 3.4 bits per key.

Those numbers come from the formulas above with Mitzenmacher's example values (Fp = 0.01, Fn = 0.5, $\alpha$ = 0.6185); solving the paper's equation (2) for the best backup size gives $b_2 \approx 4.78$ bits per key (the paper's worked example rounds it to about 6, which is why it reports 0.19% rather than 0.16% at 10 bits), and the 3.36 bits per key break-even model size matches the paper. Why are learned hashes and filters rarer in production than learned range indexes? Both need a model cheaper than what it saves; the filter needs a representative sample of non-key queries and retraining when queries drift; inserts go to the backup filter and make it grow; and a deleted key cannot be removed, it just becomes a false positive. Kraska et al. see the strongest case for learned hashing where each collision is very expensive, such as a remote memory access over RDMA.

> **warn:** A learned Bloom filter's false positive rate is a property of the query distribution you tested on, not of the key set alone. If attackers or a new client send queries unlike the test set, the rate can rise sharply, while a standard Bloom filter's rate would not change.

**Quiz:** A learned Bloom filter's model has a 0.5% false positive rate on held-out non-keys, and its backup filter is sized for 0.5%. What overall false positive rate should you expect on queries like the test set?
A. 0.25%, because both filters must be fooled
B. About 1.0%: 0.005 + 0.995 x 0.005
C. 0.5%, because the backup filter only sees keys
D. It cannot be computed without the number of keys

*Answer:* B. About 1.0%: 0.005 + 0.995 x 0.005. A non-key passes if the model scores it above the threshold (0.5%), or else, in the remaining 99.5% of cases, if the backup filter lets it through (0.5%). That is 0.005 + 0.995 x 0.005 = 0.009975, just under the 1% target, which is exactly how Kraska et al. split their budget.

**Quiz:** For which key set would replacing MurmurHash with a CDF-model hash most likely cut collisions in a chained hash table?
A. Order ids issued in sequence with occasional cancelled ids
B. 64-bit random user ids
C. Log-normal file sizes in bytes
D. Normally distributed sensor readings

*Answer:* A. Order ids issued in sequence with occasional cancelled ids. Collisions of a linear-model hash follow the gaps between sorted keys. Sequential ids with a few holes have nearly constant gaps, so the model spreads them almost perfectly. Random, normal and log-normal keys have irregular gaps; in the measurements above they collided at 0.59 to 0.62 versus 0.63 for MurmurHash.

## Lesson 8: Benchmarking honestly: strong baselines, SOSD and adversarial keys

Early learned-index results drew criticism for three reasons, which Marcus et al. list in *Benchmarking Learned Indexes* (VLDB 2020): there was no efficient open implementation of the RMI, comparisons often used weak or untuned baselines, and synthetic datasets are often "surprisingly easy to learn", which gives learned structures an unfair advantage. The SOSD (Search on Sorted Data) benchmark (Kipf et al., 2019) was built to answer that: shared real datasets, tuned baselines and one harness for everyone.

SOSD groups the competitors by how much they know about the data:

- **On the fly**, nothing precomputed: binary search (BS), interpolation search (IS) from lesson 1, and TIP, a three-point interpolation search that fits curves (linear fractions) instead of lines so it copes better with skew.
- **Auxiliary index**: RadixBinarySearch (RBS), a flat table indexed by the top bits of the key that stores where each prefix starts, then a binary search inside that range.
- **CDF approximations**: RMI and RadixSpline.
- **Traditional structures** that reorganize the data: ART (adaptive radix tree, a trie that branches on one key byte per level), a B+tree (STX) and FAST (a cache-optimized binary search tree).

**Animation: SOSD lookup time (ns), 200M 64-bit keys (Kipf et al., Table 2)**
1. uden64, dense integers: interpolation search's line is exact, 43.4 ns, the fastest of all. RMI and RadixSpline are close behind at about 54 ns; the B-tree takes 592 ns.
2. amzn64, book popularity: interpolation search collapses to 4,736 ns. RMI (266 ns) and RadixSpline (288 ns) lead, and plain RBS (387 ns) beats the B-tree (601 ns).
3. wiki64, edit timestamps: interpolation search takes 7,846 ns, TIP 1,019 ns, while RadixSpline (218 ns) and RMI (222 ns) win again. Measured on an AWS c5.4xlarge with 90 ns DRAM latency.

The method matters as much as the result. Each SOSD dataset holds 200 million 64-bit keys: amzn (book sale popularity), face (upsampled Facebook user ids), logn and norm (synthetic), osmc (OpenStreetMap locations as S2 cell ids), uden (dense integers), uspr (uniform sparse integers) and wiki (Wikipedia edit timestamps). The harness runs 10 million lookups of keys drawn uniformly from the stored set, one at a time on one thread, and checks every result. Hash tables are excluded because they cannot answer lower-bound queries. On osmc even interpolation's improved cousin struggles: TIP takes 7,186 ns and plain interpolation 95,076 ns, against 402 ns for the RMI.

Marcus et al. then compare each structure across ten sizes and look for the **Pareto front**: the configurations for which nothing else is both smaller and faster. Some findings worth remembering:

- RBS is surprisingly strong, except on face, where about 100 huge outlier keys make its first 16 prefix bits nearly useless; ART handles such skew wherever it occurs.
- Tree structures got *slower* past a certain size, and very small indexes can lose to plain binary search.
- The PGM paper had found PGM beating RMI, but at the time, with each tuned by its authors, PGM was significantly slower on 3 of 4 datasets and slightly slower on the fourth; the earlier RMI lacked key optimizations.
- Hash tables were fastest for point lookups (CuckooMap 114.5 ns against 180.9 ns for the RMI on 32-bit amzn), but used over 1.5 GB against 48 MB.

> **tip:** Why some indexes win: as lesson 4 noted, in Marcus et al.'s regression over hardware counters cache misses were the single most explanatory variable, and branch misses did not explain the learned indexes' advantage, contrary to the original paper's claim. A miss to DRAM costs about 90 ns on the SOSD machine, the time of hundreds of instructions (the cache-hierarchy course, not a prerequisite, goes deeper).

**String keys** are where the gains shrink most. Kraska et al. turned a string into a vector of character codes, truncated to a maximum length $N$, so a linear model already costs $N$ multiplications and comparisons between strings are expensive too. On 10M string document ids, their best learned index was only 1.12 times faster than a B-tree, and only with quaternary search; Sabek et al. found that the learned string hash they tested (RadixStringSpline) had 28% fewer collisions than Murmur, but only at an extremely slow hashing speed. Bigtable's learned index (lesson 6) sidestepped the problem by mapping strings to integers and letting the model decide the block layout.

Finally, a learned index can be attacked. Kornaropoulos, Ren and Tamassia (SIGMOD 2022) consider an adversary who can contribute some keys before the index is trained, as when many sources contribute the indexed data, and who knows the legitimate keys. Poisoning a CDF is unusual: inserting one key shifts the rank of every larger key, so one key changes many training points at once. Their greedy attack adds one key at a time, choosing the one that most increases the model's squared error; candidates are only the ends of runs of unused keys, because within a run the loss was convex in every case they tried. With up to 20% poisoned keys they raised a single regression's error up to 100 times, and an RMI's up to 300 times.

**Animation: Greedy poisoning of one linear leaf (20 legitimate keys)**
1. Keys 10, 13, 17, ..., 76 are almost evenly spaced and the fitted line predicts every position exactly: a 1-slot window. The greedy attack picks 25, then 26, then 23 and 22.
2. Mean squared error of the line on all keys: 0.005 clean, 0.088, 0.320 and 1.131, over 200 times worse with 4 keys. A tight cluster bends the CDF, and every legitimate key above it shifts.

The window widths in the first scene are measured on the legitimate keys only, from -1 to +1 with one or two poisoned keys and -2 to +2 with four. An error-bounded design such as the PGM-index cannot be pushed past its $\varepsilon$, so poisoning costs it extra segments rather than wider windows; an RMI's windows simply grow. Before choosing a learned index, work through this checklist:

1. Is the data static, append-only or rewritten in bulk (as in LSM compaction)? Updatable designs cost more.
2. Are the keys integers or short fixed-width values? Strings shrink the gain.
3. What is the memory budget, and does a radix table or B+tree already fit in cache?
4. Is the baseline tuned (RBS, ART, a cache-aware B+tree), or a textbook one?
5. Can untrusted parties choose keys? Prefer error-bounded designs and watch per-leaf errors.

> **key:** A learned index result means something only next to a tuned baseline, on real datasets, with size and build time reported. Learned structures shine on large, static, integer keys with learnable CDFs; they shrink on strings, on erratic data like osmc, and under adversarial keys.

**Quiz:** In SOSD, interpolation search is the fastest method on uden64 (43.4 ns) but takes 95,076 ns on osmc64. What explains the gap?
A. osmc64 has more keys than uden64
B. Interpolation search caches results on dense data
C. Its one-line guess is exact for dense integers, while osmc's stepped CDF misleads every re-fit, so it creeps toward a linear scan
D. osmc64 keys are strings, which interpolation search cannot compare

*Answer:* C. Its one-line guess is exact for dense integers, while osmc's stepped CDF misleads every re-fit, so it creeps toward a linear scan. Both datasets have 200M 64-bit keys. On dense integers the line between the end keys is the CDF, so the first probe hits. On osmc the CDF is full of steps and plateaus, so each re-fitted line lands far from the key and the range shrinks slowly, the behaviour SOSD describes as degrading to a linear scan.

**Quiz:** A paper reports that its learned index is 3 times faster than a B-tree. Which detail should worry you most?
A. The B-tree is a textbook implementation with default page size, and the keys were drawn from a uniform distribution
B. Lookups were run one at a time on one thread
C. Every lookup result was verified against binary search
D. The index size was reported alongside lookup time

*Answer:* A. The B-tree is a textbook implementation with default page size, and the keys were drawn from a uniform distribution. An untuned baseline and synthetic data that is easy to learn are the two pitfalls Marcus et al. warn about. Single-threaded one-at-a-time lookups, result verification and reporting size are what SOSD itself does.

**Quiz:** An attacker can insert a few chosen keys before a learned index is trained. Which index keeps its per-lookup search window bounded no matter what they insert?
A. A 2-stage RMI with stored min and max error per leaf
B. A single least-squares line over all keys
C. An RMI with more leaves than keys
D. A PGM-index with a fixed epsilon

*Answer:* D. A PGM-index with a fixed epsilon. The PGM-index builds segments until every key is within epsilon, so poisoned keys can only force more segments and more memory. An RMI measures its error after fitting, so a bent CDF widens the stored window, and a single line suffers most.

## Lesson 9: Lab: build an RMI and a PGM-index and race them against binary search

Time to build the structures yourself. The plan: generate 10 million sorted 64-bit keys from three distributions (uniform, log-normal with $\mu = 0, \sigma = 2$ scaled by $10^9$, and sequential ids with random gaps of 1 to 3), build a 2-stage linear RMI with per-leaf error bounds in NumPy, measure its windows and correctness against `np.searchsorted`, then time one-at-a-time lookups in C for binary search, a static B+tree, the RMI, a PGM-index and RadixSpline. Every number below was measured single-threaded on a CPU with 128-byte cache lines; yours will differ, so interpret only your own runs.

```
import numpy as np, time, sys
rng = np.random.default_rng(0)
def make(dist, n=10_000_000):
    if dist == "uniform":   k = rng.integers(0, 2**63, int(n * 1.01), dtype=np.uint64)
    if dist == "lognormal": k = (rng.lognormal(0, 2, int(n * 1.05)) * 1e9).astype(np.uint64)
    if dist == "seqgaps":   return np.cumsum(rng.integers(1, 4, n)).astype(np.uint64)
    k = np.unique(k); return np.sort(rng.choice(k, n, replace=False))

def build_rmi(keys, M):
    n = len(keys); x = keys.astype(np.float64); y = np.arange(n, dtype=np.float64)
    a0, b0 = np.polyfit(x, y, 1)                       # stage 0: one line
    leaf = np.clip(np.floor((a0 * x + b0) * M / n), 0, M - 1).astype(np.int64)
    cnt = np.bincount(leaf, minlength=M)
    xm = np.bincount(leaf, x, M) / np.maximum(cnt, 1)
    ym = np.bincount(leaf, y, M) / np.maximum(cnt, 1)
    dx, dy = x - xm[leaf], y - ym[leaf]
    sxx = np.bincount(leaf, dx * dx, M)
    a = np.divide(np.bincount(leaf, dx * dy, M), sxx, out=np.zeros(M), where=sxx > 0)
    b = ym - a * xm                                    # stage 1: line per leaf
    err = y - np.rint(a[leaf] * x + b[leaf])
    lo = np.full(M, 0.0); hi = np.full(M, 0.0)
    np.minimum.at(lo, leaf, err); np.maximum.at(hi, leaf, err)
    return (a0, b0, a, b, lo.astype(np.int64), hi.astype(np.int64))
```
*lab.py, part 1: data and a 2-stage RMI built with grouped least squares (np.bincount sums per leaf) and per-leaf min and max error.*

```
def lookup_rmi(keys, rmi, q):                          # vectorized lower_bound
    a0, b0, a, b, lo, hi = rmi; n, M = len(keys), len(a)
    xq = q.astype(np.float64)
    j = np.clip(np.floor((a0 * xq + b0) * M / n), 0, M - 1).astype(np.int64)
    p = np.rint(a[j] * xq + b[j]).astype(np.int64)
    L = np.clip(p + lo[j], 0, n); R = np.clip(p + hi[j] + 1, 0, n)
    probes = int(np.ceil(np.log2(max(1, (R - L).max())))) + 1
    for _ in range(probes):                            # same step count for all
        mid = (L + R) // 2
        go = (L < R) & (keys[np.minimum(mid, n - 1)] < q)
        L = np.where(go, mid + 1, L); R = np.where(go | (L >= R), R, mid)
    return L, R - L
```
*lab.py, part 2: lower_bound for a whole batch of queries, each searching only its leaf's window. Every query runs the same number of halving steps.*

```
import time
from lab import *
for dist in ["uniform", "lognormal", "seqgaps"]:
    keys = make(dist); n = len(keys)
    qi = rng.integers(0, n, 1_000_000); q = keys[qi]
    t = time.perf_counter(); r0 = np.searchsorted(keys, q)
    ts = (time.perf_counter() - t) * 1e9 / len(q)
    for M in [1 << 10, 1 << 14, 1 << 18]:
        rmi = build_rmi(keys, M); a0, b0, a, b, lo, hi = rmi
        x = keys.astype(np.float64)
        j = np.clip(np.floor((a0 * x + b0) * M / n), 0, M - 1).astype(np.int64)
        w = (hi - lo + 1)[j]                        # window each stored key gets
        t = time.perf_counter(); r, _ = lookup_rmi(keys, rmi, q)
        tl = (time.perf_counter() - t) * 1e9 / len(q)
        assert (r == qi).all() and (r0 == qi).all()
        print(f"{dist:9s} M={M:<6d} window mean {w.mean():8.1f} max {w.max():6d}"
              f"  rmi {tl:5.1f} ns  searchsorted {ts:4.1f} ns  {M*32/1e6:.2f} MB")
```
*lab_run.py: windows over all stored keys, correctness against np.searchsorted, and batch timings.*

**Predict:** Before running it: with a least-squares line as stage 0, which distribution will give the RMI the widest windows, and will adding leaves fix it?

*Answer:* Log-normal, by far: a mean window of 377,815 slots with 1,024 leaves. The line through a long-tailed CDF predicts almost every key into the first few leaves, so those leaves cover huge, curved slices. More leaves help (196 slots at 262,144 leaves) but the worst leaf stays at 61,316 slots, because routing, not leaf capacity, is the problem. Uniform and sequential keys shrink about four times per 16 times more leaves, as expected for well-routed leaves.

```
$ python3 lab_run.py          # one thread
uniform   M=1024   window mean    116.4 max    227  rmi  64.0 ns  searchsorted 38.0 ns  0.03 MB
uniform   M=16384  window mean     29.1 max     62  rmi  50.5 ns  searchsorted 38.0 ns  0.52 MB
uniform   M=262144 window mean      7.0 max     39  rmi  46.9 ns  searchsorted 38.0 ns  8.39 MB
lognormal M=1024   window mean 377815.0 max 834691  rmi 131.6 ns  searchsorted 37.6 ns  0.03 MB
lognormal M=16384  window mean   5430.4 max  61316  rmi 102.9 ns  searchsorted 37.6 ns  0.52 MB
lognormal M=262144 window mean    196.3 max  61316  rmi 105.8 ns  searchsorted 37.6 ns  8.39 MB
seqgaps   M=1024   window mean     48.4 max     94  rmi  52.7 ns  searchsorted 37.1 ns  0.03 MB
seqgaps   M=16384  window mean     12.6 max     28  rmi  40.0 ns  searchsorted 37.1 ns  0.52 MB
seqgaps   M=262144 window mean      3.5 max     11  rmi  35.2 ns  searchsorted 37.1 ns  8.39 MB
```
*Real output. Every lookup matched np.searchsorted (the assert passed).*

**Animation: Mean RMI search window (slots) as leaves grow, NumPy lab**
1. Uniform keys: 116, 29 and 7 slots. Sixteen times more leaves shrink the window about four times (the square root of 16): random gaps add up like a random walk, so a leaf with n keys strays about the square root of n slots from its line.
2. Sequential ids with gaps: 48, 12.6 and 3.5 slots, the easiest set. A 262,144-leaf RMI is 8.4 MB here, 32 bytes per leaf for two doubles and two bounds.
3. Log-normal keys with a linear stage 0: 377,815 slots, then 5,430, then 196. The bars dwarf the others, and the worst leaf never drops below 61,316 slots.

Notice two things in the timings. The vectorized RMI barely beats `np.searchsorted` even in its best case (sequential keys with 262,144 leaves, 35.2 against 37.1 ns) and loses everywhere else, because every query in a batch runs as many halving steps as the *widest* window needs, and each step is a pass over million-element arrays; batch NumPy is the wrong tool for timing a pointer-chasing lookup. And the batch `np.searchsorted` numbers come from a different harness from the C loop below, so do not compare the two directly; this lab measured no hardware counters to explain them.

```
from lab import *                             # make() and rng from lab.py
def cone_segments(x, eps):                    # x: sorted keys as floats
    segs, i, n = [], 0, len(x)
    while i < n:
        k0, lo, hi, j = x[i], -np.inf, np.inf, i + 1
        while j < n:                          # shrink the slope interval
            l, h = (j - i - eps) / (x[j] - k0), (j - i + eps) / (x[j] - k0)
            if l > hi or h < lo: break        # no slope fits: close segment
            lo, hi, j = max(lo, l), min(hi, h), j + 1
        segs.append((k0, 0.0 if j == i + 1 else (lo + hi) / 2, i)); i = j
    return segs

def build_pgm(keys, eps):
    x, levels = keys.astype(np.float64).tolist(), []
    while not levels or len(levels[-1]) > 1:
        levels.append(cone_segments(x, eps))
        x = [s[0] for s in levels[-1]]        # first keys feed the next level
    levels.reverse()                          # root first
    return levels, [np.array([s[0] for s in L]) for L in levels[1:]] + [keys]

def lookup_pgm(pgm, q, eps):
    j = 0
    for d, (segs, arr) in enumerate(zip(*pgm)):
        k0, slope, start = segs[j]
        end = segs[j + 1][2] if j + 1 < len(segs) else len(arr)
        p = min(int(start + slope * (float(q) - k0)), end)   # no overshoot
        lo, hi = max(0, p - eps - 1), min(len(arr), p + eps + 2)
        if d == len(pgm[0]) - 1: return lo + int(np.searchsorted(arr[lo:hi], q))
        j = lo + int(np.searchsorted(arr[lo:hi], float(q), "right")) - 1
```
*lab_pgm.py, part 1: a recursive PGM-index in plain Python. It uses the shrinking cone from lesson 4 (each segment pinned at its first key) instead of the optimal PLA, so it makes somewhat more segments.*

```
for dist in ["uniform", "lognormal"]:
    keys = make(dist); qi = rng.integers(0, len(keys), 100_000)
    for eps in [16, 64]:
        pgm = build_pgm(keys, eps); segs = len(pgm[0][-1])
        ok = all(lookup_pgm(pgm, keys[i], eps) == i for i in qi)
        print(f"{dist:9s} eps {eps:2d}  levels {len(pgm[0])}  segments {segs:6d}"
              f"  {segs * 24 / 1e6:.3f} MB  all correct: {ok}")

$ python3 lab_pgm.py
uniform   eps 16  levels 3  segments  14019  0.336 MB  all correct: True
uniform   eps 64  levels 2  segments    922  0.022 MB  all correct: True
lognormal eps 16  levels 4  segments  14000  0.336 MB  all correct: True
lognormal eps 64  levels 3  segments    997  0.024 MB  all correct: True
```
*Real output (pure-Python lookups, so no timings). The cone needs about 35 to 40% more segments than the optimal PLA in the C harness below (10,109 and 684 on its own uniform draw), as lesson 4 predicts.*

```
// excerpt of bench.c: clang -O2 -march=native, one thread, 10M keys
static size_t lb(const K *a, size_t lo, size_t hi, K q) {  // branchless
  size_t n = hi - lo; if (n == 0) return lo; const K *b = a + lo;
  while (n > 1) { size_t h = n / 2; b = (b[h] < q) ? b + h : b; n -= h; }
  return (size_t)(b - a) + (*b < q);
}
static size_t rmi_lookup(K q) {
  long j = (long)floor(root_pos(q) * ML / N);         // stage 0 routes
  if (j < 0) j = 0; if (j >= (long)ML) j = ML - 1;
  Leaf *l = &LF[j];                                    // 32 bytes per leaf
  long p = lround(l->a * ((double)q - (double)l->k0) + l->b);
  long lo = p + l->lo, hi = p + l->hi + 1;             // stored bounds
  if (lo < 0) lo = 0; if (hi > (long)N) hi = N; if (lo > hi) lo = hi;
  size_t r = lb(D, lo, hi, q);
  if ((r == (size_t)lo && lo > 0 && D[lo - 1] >= q) ||  // edge: widen
      (r == (size_t)hi && hi < (long)N && D[hi] < q)) r = lb(D, 0, N, q);
  return r;
}
// timing: 2M lookups of stored keys in random order, each result checked
for (size_t i = 0; i < NQ; i++) { size_t r = fn(Q[i]); bad += (r != QI[i]); }
```
*The C harness ports the PGM library's optimal PLA for the PGM-index, builds RadixSpline with a greedy spline corridor and an 18-bit radix table, and adds a 256-knot spline as an alternative stage 0.*

```
$ ./bench uniform 10000000 2000000      # 128-byte cache lines
binary search          size      0.000 MB  build   0.000 s  lookup    83.7 ns  wrong 0
B+tree fanout 16       size      5.333 MB  build   0.004 s  lookup   103.5 ns  wrong 0
RMI linear 16384 leaves size      0.524 MB  build   0.034 s  lookup    30.4 ns  wrong 0
    avg window 29.2 slots  max window 69
RMI spline 16384 leaves size      0.528 MB  build   0.077 s  lookup    45.9 ns  wrong 0
    avg window 29.1 slots  max window 65
PGM eps 16             size      0.243 MB  build   0.073 s  lookup    58.9 ns  wrong 0
    levels 3 segments 10109
PGM eps 64             size      0.016 MB  build   0.053 s  lookup    66.6 ns  wrong 0
    levels 2 segments 684
RadixSpline eps 16 r18 size      1.557 MB  build   0.008 s  lookup    39.2 ns  wrong 0
    knots 31769
$ ./bench lognormal 10000000 2000000
binary search          size      0.000 MB  build   0.000 s  lookup    79.2 ns  wrong 0
RMI linear 16384 leaves size      0.524 MB  build   0.034 s  lookup    95.1 ns  wrong 0
    avg window 5687.1 slots  max window 49707
RMI spline 16384 leaves size      0.528 MB  build   0.067 s  lookup    45.2 ns  wrong 0
    avg window 74.7 slots  max window 13764
PGM eps 16             size      0.243 MB  build   0.073 s  lookup    65.3 ns  wrong 0
    levels 3 segments 10114
RadixSpline eps 16 r18 size      1.403 MB  build   0.008 s  lookup    54.7 ns  wrong 0
    knots 31819
```
*Selected real output (full runs also cover normal and sequential keys). No lookup returned a wrong position. Lookups are independent, so the CPU may overlap them: this is throughput, not single-lookup latency.*

**Animation: C lookup time (ns), 10M keys, one thread**
1. Uniform keys: the linear RMI (30.4 ns, 0.52 MB) is 2.8 times faster than prefetching binary search (83.7 ns). This simple B+tree, with a linear scan in each 128-byte node, is the slowest (103.5 ns).
2. Log-normal keys: the linear RMI falls to 95.1 ns, worse than binary search. The 256-knot spline root fixes routing (45.2 ns), and RadixSpline (54.7 ns) and PGM (65.3 ns) need no tuning at all.
3. Sequential ids with gaps: everything learned is fast, the linear RMI fastest at 25.1 ns. PGM at eps 64 is tiny (178 segments, 4 KB) but pays 64.9 ns for windows of about 2 x 64 + 1 slots.

The C harness draws its own 10 million keys with its own random generator, so its windows are close to the NumPy lab's but not equal (log-normal keys, 16,384 linear leaves: mean 5,687 and worst 49,707 slots in C, 5,430 and 61,316 in NumPy). Its "prefetching binary search" is the branchless `lb` above plus a prefetch of both possible next midpoints. What the C run shows: the best learned configuration shown for each dataset beats prefetching binary search by 1.75 to 3.6 times (the full log-normal run also has a log-linear root near 41 ns, about 2 times), but an RMI whose stage 0 does not suit the data can lose to it. A larger epsilon makes the PGM-index and RadixSpline smaller but slower, the size-latency trade-off SOSD plots. Build times differ too: RadixSpline built in about 0.008 s for 10M keys, the linear RMI in about 0.035 s, and the PGM-index in 0.04 to 0.08 s. The B+tree here is deliberately simple, which is lesson 8's warning in action: a tuned tree would do better, so do not quote this run as "learned beats B-trees".

Last, the poisoning experiment from lesson 8 at scale, in the NumPy lab (lab_poison.py reuses `make` and `build_rmi`). Take the uniform set, find the 16,384-leaf RMI leaf that holds the median key (616 keys, window 22 slots), and insert a run of consecutive integers just after that key, 1%, 5% and 10% of the leaf's size, then retrain. The leaf's window grows from 22 to 26, 40 and 67 slots, while the median leaf stays at 28. One percent hides inside normal variation; ten percent makes that leaf the worst in the index. Try spreading the same number of keys out instead, and compare. To go beyond this lab, the published code is open source: the PGM-index (C++, with the PyGM Python package), ALEX (C++, published by Microsoft), the RMI generator from the SOSD authors (written in Rust, it emits C++) and the SOSD benchmark itself. Mainstream open-source engines such as PostgreSQL, MySQL and RocksDB do not use a learned index by default, so trying one usually means building it into your own system.

> **warn:** Report what you measured and how: machine, compiler flags, key count, whether lookups were independent (throughput) or dependent (latency), and whether results were verified. The same structures timed in batch NumPy and in a C loop gave rankings that do not transfer between harnesses.

**Quiz:** In the lab, the linear-root RMI on log-normal keys has a 61,316-slot worst window at both 16,384 and 262,144 leaves. What is the most effective fix?
A. Use 4 million leaves
B. Replace the least-squares stage-0 line with a model that follows the CDF's shape, such as a spline root
C. Switch the leaf search from binary to linear
D. Store the error bounds as 8-byte integers

*Answer:* B. Replace the least-squares stage-0 line with a model that follows the CDF's shape, such as a spline root. The worst leaf is wide because stage 0 sends a huge, curved slice of keys to it; more leaves do not change that routing. A spline root (here 256 knots) routes by the real CDF: in the C harness the log-normal mean window fell from 5,687 to 75 slots at 16,384 leaves and the lookup from 95.1 to 45.2 ns.

**Quiz:** In the C harness, raising the PGM-index's epsilon from 16 to 64 on uniform keys cut its size from 0.243 MB to 0.016 MB and raised lookup time from 58.9 to 66.6 ns. Which statement explains both?
A. Larger epsilon means fewer, longer segments but a wider window to search at every level
B. Larger epsilon makes the model non-monotonic
C. Larger epsilon adds levels, which saves memory
D. Larger epsilon makes each segment store more parameters

*Answer:* A. Larger epsilon means fewer, longer segments but a wider window to search at every level. Each segment may now be off by up to 64 positions, so it covers more keys: 684 segments instead of 10,109, and 2 levels instead of 3. But each level searches about 2 x 64 + 1 slots instead of about 33, and that extra search outweighs the saved level here.

## Sources

- [Kraska et al., The Case for Learned Index Structures (SIGMOD 2018)](https://arxiv.org/abs/1712.01208)
- [Ding et al., ALEX: An Updatable Adaptive Learned Index (SIGMOD 2020)](https://arxiv.org/abs/1905.08898)
- [Ferragina and Vinciguerra, The PGM-index (VLDB 2020)](https://arxiv.org/abs/1910.06169)
- [PGM-index project page and complexity table](https://pgm.di.unipi.it/)
- [Kipf et al., RadixSpline: A Single-Pass Learned Index](https://arxiv.org/abs/2004.14541)
- [Kipf et al., SOSD: A Benchmark for Learned Indexes](https://arxiv.org/abs/1911.13014)
- [Marcus et al., Benchmarking Learned Indexes](https://arxiv.org/abs/2006.12804)
- [Abu-Libdeh et al., Learned Indexes for a Google-scale Disk-based Database](https://arxiv.org/abs/2012.12501)
- [ALEX source code (Microsoft)](https://github.com/microsoft/ALEX)
- [Ferragina and Vinciguerra, The PGM-index: a fully-dynamic compressed learned index (PVLDB 13(8))](https://www.vldb.org/pvldb/vol13/p1162-ferragina.pdf)
- [PGM-index source code (optimal piecewise linear model)](https://github.com/gvinciguerra/PGM-index)
- [Wu et al., Updatable Learned Index with Precise Positions (LIPP, VLDB 2021)](https://arxiv.org/abs/2104.05520)
- [Mitzenmacher, A Model for Learned Bloom Filters, and Optimizing by Sandwiching](https://arxiv.org/abs/1901.00902)
- [Sabek et al., Can Learned Models Replace Hash Functions? (PVLDB 16(3))](https://www.vldb.org/pvldb/vol16/p532-sabek.pdf)
- [Kornaropoulos, Ren and Tamassia, Poisoning Attacks on Learned Index Structures](https://arxiv.org/abs/2008.00297)
