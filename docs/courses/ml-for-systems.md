# ML for systems: learned indexes, caching and scheduling

How learned models replace or steer hand-tuned systems policies: learned indexes, LRB caching built in a lab, RL scheduling with Decima, Bao's bandits, and honest evaluation.

Performance · Advanced · 9 lessons · about 126 minutes · https://devdump.katkode.com/courses/ml-for-systems

Why it matters: Learned caching replaces eviction policies with ML models.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md), [Buffer pools and page eviction: CLOCK, LRU-K, 2Q, ARC and S3-FIFO](https://devdump.katkode.com/courses/buffer-pool-eviction.md)

## What you will learn

- Compute the gap between LRU and Belady's MIN on a trace and explain why MIN is only a yardstick
- Build a tiny learned index by hand, derive its error window and explain how a recursive model index shrinks it
- Explain how LRB uses the Belady boundary, sampled candidates and a GBM to approximate relaxed Belady
- Build a trace-driven simulator, train a boosted-tree eviction policy and grade it against LRU, B-LRU and MIN
- Derive REINFORCE with a baseline, compute one update by hand, and explain Decima's embeddings, reward and training tricks
- Explain how bandits steer an existing system (Bao, Baleen) and why Thompson sampling explores efficiently
- Choose guardrails, inference budgets and retraining plans that keep a learned policy safe under drift
- Spot leakage, counterfactual gaps and weak baselines, and pick a design: hot-path model, bandit, tuned heuristic or generated code

## Lesson 1: Why hand-tuned policies leave a gap: LRU versus Belady's MIN

Every system is full of small decision policies: which page a buffer pool evicts, which job gets the next free executor, where in a sorted array a key probably lives. You met several of these in the buffer pool course (LRU, CLOCK, LRU-K, 2Q). Each one is a **heuristic**: a fixed rule, written by a person, tuned so it works acceptably on many workloads.

**ML for systems** replaces such a rule with a model trained on the workload the system actually sees. This course follows three landmark designs: learned indexes (Kraska et al., 2018), learned caching for content delivery networks (CDNs), the fleets of servers that keep copies of web and video content close to users, with LRB, short for Learning Relaxed Belady (Song et al., NSDI 2020) and learned cluster scheduling with Decima (Mao et al., SIGCOMM 2019). NSDI and SIGCOMM are two of the main research conferences on networked systems. Along the way you build a learned eviction policy, derive the RL behind Decima, and meet two other designs: steering a system with bandits, and what production actually ships.

To know how much a better policy could gain, we need a yardstick. For caching it is **Belady's MIN**, named after Laszlo Belady, who described it in 1966, and called MIN because it gives the minimum number of misses: on a miss with a full cache, evict the object whose next request is furthest in the future. With equal-sized objects it produces the fewest misses of any policy. It needs the future, so no real cache can run it. Real policies are **online**: they decide using only the requests seen so far. MIN is computed offline on a recorded trace and used as a yardstick for what is achievable.

**Predict:** A cache holds 3 objects. The request trace is A B C D A B E A B C D E (12 requests). How many hits does LRU get, and how many does MIN get?

*Answer:* LRU gets **2 hits** and MIN gets **5 hits** (10 versus 7 misses). The loop A B C D is one object larger than the cache, so LRU always evicts exactly the object that is about to come back. MIN looks ahead and sacrifices the object needed last. Step through the figure below to see every eviction.

**Animation: LRU versus Belady's MIN on a 3-slot cache**
1. After the first three requests both caches hold A, B, C (3 compulsory misses each: a first request always misses, whatever the policy). The LRU row is ordered from least to most recently used.
2. D misses. LRU evicts A, the oldest. MIN checks next uses: A in 1 request, B in 2, C in 6, so it evicts C.
3. A and B return. LRU just evicted A and then evicts B to make room: 2 more misses. MIN still holds both: 2 hits.
4. E misses for both. Both evict D here (MIN: A is needed in 1, B in 2, D in 4). Then A and B hit in both caches. Hits so far: LRU 2, MIN 4.
5. C, D, E. LRU misses all three. MIN evicts A then C (never requested again) and keeps E, which hits at the end. Final: LRU 2 hits, MIN 5 hits.

> **warn:** MIN is not a policy you can deploy, and it is not what learned caches try to predict exactly. It is a **yardstick**. Its value is telling you how big the gap is. On six production CDN traces with a 1 TB cache, the LRB authors measured a 25 to 40% gap in byte miss ratio (the fraction of requested bytes the cache could not serve) between MIN and the best online policies they tested. With objects of different sizes, farthest-next-use is no longer guaranteed optimal and the true optimum is NP-hard to compute, so papers use it as an approximate yardstick.

A heuristic is a guess about the future written down once. LRU guesses that recently used means soon used again. That guess fails on loops slightly larger than the cache, on scans, and on the many CDN objects that are requested only once. A model trained on the system's own history can learn which signals actually predict the future *for this workload*.

The catch is that a model makes mistakes, costs CPU time on a path that used to cost a few instructions, and was trained on yesterday's traffic. Every successful design in this course pairs the model with structure that bounds the damage.

**Animation: The pattern: a model inside a guarded decision point**
1. Today: a fixed rule (LRU, FIFO, a B-tree traversal) turns each request into an action. It is cheap and predictable but never adapts.
2. Learned version: describe the request with features, ask a trained model, act on its prediction.
3. The guard is what makes it safe: a bounded search window, a small sample of legal choices, or a fallback rule. A wrong prediction then costs time, not correctness.
4. Outcomes are logged and used to retrain, because the workload drifts. Training cost and data collection are part of the design, not an afterthought.

> **key:** In all three systems the model chooses among **correct** options: any position inside a verified error window, any cached object to evict, any runnable stage to schedule. A bad model can make the system slower, but the surrounding structure keeps it correct.

**Quiz:** A 3-slot cache holds X, Y and Z. Their next requests are: X in 7 requests, Y never, Z in 2 requests. A miss for W arrives. What does Belady's MIN evict?
A. Z, because it was used least recently
B. X, because it is needed later than Z
C. Y, because it is never requested again
D. W is not admitted, because MIN only evicts on hits

*Answer:* C. Y, because it is never requested again. MIN evicts the object whose next request is furthest away, and never counts as furthest of all. Recency (option A) is LRU's rule, not MIN's. X is a reasonable second choice but loses to Y.

**Quiz:** Why do learned-systems papers compare against Belady's MIN even though nobody can deploy it?
A. It shows how much room is left above current heuristics, so you know whether a better policy can pay off
B. It is the policy the model is trained to reproduce exactly, decision for decision
C. It is the fastest policy to compute online

*Answer:* A. It shows how much room is left above current heuristics, so you know whether a better policy can pay off. MIN needs future requests, so it is only computable offline. It bounds what any online policy can achieve, which turns 'LRU gets 2 hits' into 'LRU gets 2 of a possible 5'. As lesson 3 shows, LRB deliberately does not try to match MIN decision for decision.

## Lesson 2: Learned indexes: a model that predicts where a key lives

Take a read-only, in-memory array of records sorted by key. A B-tree over it maps a lookup key to a page, then you search inside that page. Kraska et al. point out that this *is* a model: it maps a key to a position with a **min error** of 0 and a **max error** of the page size, and it guarantees the key is inside that range if it exists.

So any function that maps key to position, plus a guaranteed error range, can do the B-tree's job. If the keys are 1,000,000 to 1,999,999, the model `position = key - 1000000` is perfect: one subtraction, no tree walk.

A position in a sorted array is just the number of keys smaller than the lookup key. That is the **cumulative distribution function** (CDF) of the keys, scaled by the number of keys $N$. The CDF of a value x is the fraction of keys less than or equal to x: it climbs from 0 to 1, steeply where keys are dense and slowly where they are sparse. Multiplying that fraction by $N$ turns it back into a count of keys, which is the position to within one slot. Learning an index therefore means learning the data distribution:

$$
p = F(\text{key}) \cdot N
$$
*F is the estimated CDF, P(X <= key), and N is the number of keys. A B-tree acts like a regression tree for F (a tree whose leaves each output a number for the inputs that reach them); a linear model learns it by least squares.*

Our running example has $N = 12$ sorted keys: 2, 3, 5, 6, 9, 12, 17, 25, 38, 52, 70, 95. They are dense at the start and sparse at the end, like many real key sets (timestamps with bursts, IDs with gaps). A least-squares line through (key, position) gives $p \approx 0.1085 \cdot \text{key} + 2.48$.

**Animation: 12 keys, one linear model, then a 2-stage model**
1. Dots are the true (key, position) pairs: the empirical CDF scaled by N. The single line follows the overall shape but misses the dense head and sparse tail.
2. Rounded to integers, the line's errors (true minus predicted) range from -3 (key 2) to +2 (keys 17 and 25). Those two numbers are all the index must store to guarantee correctness.
3. A 2-stage recursive model index: the top line only picks one of 3 leaf lines, each fit to its own slice of keys. The leaf errors shrink to the range 0 to +1.

A lookup runs the model, then searches only the window between prediction plus min error and prediction plus max error. These bounds are computed by running the model over every stored key after training, exactly as the paper describes.

**Animation: Looking up key 38: the error window decides the search cost**
1. Single model: 0.1085 times 38 plus 2.48 is 6.60, rounded to 7. With stored errors -3 to +2, the key must be in positions 4 to 9: a window of 6 instead of 12.
2. Binary search inside the window needs at most 3 probes (6 slots) instead of 4 for the whole array. Key 38 is at position 8, one past the prediction.
3. 2-stage model: the top line predicts 6.60, which routes to leaf 1 of 3 (floor of 3 times 6.60 over 12 is 1). Leaf 1 was fit only to keys 17, 25, 38 and predicts 8.06, rounded to 8.
4. Leaf 1 has zero error on its keys, so the window is the single slot 8: one comparison confirms the hit. Better models buy smaller windows, which buy fewer cache misses.

**Predict:** Why not just train one bigger model (say a neural net) to predict every position within plus or minus 1, instead of stacking small models?

*Answer:* The paper found that the overall shape of a CDF is easy to learn, but the last mile is hard: zoomed in, real key sets are irregular, and squeezing the error from thousands down to hundreds with one model costs a lot of space and CPU. Splitting the key space, like a B-tree does, lets each small leaf model learn a nearly straight piece. In the paper's 2-stage experiments simple linear models worked best for the leaves.

The **recursive model index** (RMI) is a hierarchy of models. Stage 0 sees the key and outputs a number used only to pick a model in stage 1, and so on until the last stage predicts the position. Each model is fit by least squares only to the keys routed to it. How RMIs are trained stage by stage and sized is taught in the learned-indexes course; here we only need the lookup path.

**Animation: RMI lookup for key 38, line by line**
1. Stage 0 is the single line from before. Its output is not used as a position, only for routing.
2. With M = 3 leaves and N = 12 keys, 3 times 6.603 divided by 12 is 1.65, so leaf 1 handles this key.
3. Leaf 1 stores its line and the worst under- and over-prediction it made on its own keys.
4. 0.0935 times 38 plus 4.507 is 8.06, rounded to 8.
5. The window is clamped to the array. Here it is one slot, so the final search is a single comparison.

Why can this beat a B-tree? The paper's back-of-envelope: a B-tree over 100M records with 100 keys per page needs $\log_{100} 10^8 = 4$ node visits, and binary search inside one page takes roughly 50 cycles. A CPU can do 8 to 16 SIMD (single instruction, multiple data) operations per cycle: one instruction does the same arithmetic on several numbers at once. So in the 50 cycles one page search costs, even at 8 per cycle, a model can do 50 x 8 = 400 arithmetic operations. Each page visit narrows the range 100-fold (one child out of 100), so a model wins if its 400 operations narrow the range by more than that. This assumes every page already sits in the CPU cache; each CPU cache miss the model avoids (the paper counts 50 to 100 extra cycles per miss, and a trip all the way to main memory often costs more; not to be confused with the object caches of lessons 1 and 3) buys even more room.

The abstract reports learned indexes up to 70% faster than cache-optimized B-trees while using an order of magnitude less memory on several real datasets; a later benchmark, SOSD (Marcus et al., VLDB 2021), found that tuned learned indexes can beat tuned traditional ones, for read-only, in-memory sorted arrays.

> **warn:** Model execution must be nearly free. The paper's first attempt ran a 2-layer, 32-neuron net through TensorFlow from Python: about 80,000 ns per prediction, versus about 300 ns for a whole B-tree traversal. Their Learning Index Framework instead extracts the trained weights and generates small C++ index code, never calling TensorFlow at lookup time.

Three details keep the index honest:

- **Hybrid fallback.** After training, any leaf whose max absolute error exceeds a threshold is replaced by a B-tree. The worst case is then roughly a B-tree, not a bad model.
- **Absent keys.** The stored bounds hold only for stored keys, so lookups of absent keys need a monotonic model or exponential search outward from the prediction (probe 1, 2, 4, 8 slots away until the key is bracketed).
- **Inserts.** The paper targets read-mostly data and suggests buffering inserts in a delta index, then merging and retraining.

Exponential search, the PGM-index (piecewise linear segments with a guaranteed maximum error) and updatable designs are covered in the learned-indexes course.

**Quiz:** A single-model learned index stores min error -3 and max error +2. What is the worst-case number of binary-search probes inside the window, compared with binary search over all 12 keys?
A. 1 probe versus 12
B. 3 probes versus 4
C. 6 probes versus 12
D. 2 probes versus 3

*Answer:* B. 3 probes versus 4. The window holds 2 + 3 + 1 = 6 slots. Binary search over n slots needs at most floor(log2 n) + 1 probes: 3 for 6 slots and 4 for 12. Probe counts scale with the log of the window, which is why shrinking error from thousands to tens matters more than shrinking it from 6 to 3.

**Quiz:** Spot the bug: to save build time, a team computes each leaf's min and max error on a 10% random sample of its keys, then searches only that window at lookup time.
A. Nothing breaks; sampling only makes the bounds slightly loose
B. Lookups get slower but always remain correct
C. Some stored keys can fall outside the window and lookups for them will wrongly report not found
D. The routing in stage 0 stops working

*Answer:* C. Some stored keys can fall outside the window and lookups for them will wrongly report not found. The guarantee comes from checking every stored key. A key outside the sample can have a larger error than any sampled key, so a search limited to the window misses it. Either compute bounds on all keys (one pass, cheap) or search outward with exponential search, which needs no bounds.

## Lesson 3: LRB: learning to evict like a relaxed Belady

A content delivery network (CDN) caches web and video objects close to users. Every miss is fetched across the wide-area network (WAN), and the CDN pays for those bytes, so the metric that matters is the **byte miss ratio**: the fraction of requested bytes not served from cache.

The LRB paper cites prior measurements that about 75% of CDN objects get no second request within two days (**one-hit wonders**). That is why major CDNs deploy **B-LRU**: LRU eviction plus a Bloom filter (a compact bit array that remembers, with rare false positives, which objects were seen before) so an object is admitted only on its second request, keeping one-hit wonders out. Even so, MIN beats it by 25 to 40% on their traces.

The obvious ML approach fails. To imitate MIN you would predict the next-request time of *every* cached object on every eviction (millions of predictions) and get the ranking of the very farthest one right. LRB changes the target instead.

**Relaxed Belady**: pick a threshold. On an eviction, split cached objects into set 1 (next request sooner than the threshold) and set 2 (at or beyond it). Evict any object from set 2, at random; only if set 2 is empty fall back to MIN within set 1. The **Belady boundary** is the threshold LRB uses: the smallest time-to-next-request among all objects MIN evicted during a warmup period.

**Animation: Belady boundary and good decisions on the 12-request trace**
1. Lesson 1's trace with a 3-slot cache. MIN made 4 evictions. The bottom row shows, for each evicted object, how many requests later it was needed again.
2. The Belady boundary is the smallest of those distances: min(6, 4, never, never) = 4 requests. MIN never evicted anything needed sooner than that.
3. Now grade LRU's 7 evictions against the boundary. An eviction is good if the object is not needed for at least 4 requests. Evicting A when D arrives is bad: A returns 1 request later.
4. All 7 graded: 4 good, 3 bad, a good decision ratio of 4/7 = 57%. MIN scores 4/4 by construction. Each decision is judged on its own, without rerunning the whole cache.

> **key:** The **good decision ratio** (good evictions divided by all evictions) grades each eviction individually. The LRB authors found it correlates strongly with the final byte miss ratio, so they used it to choose features, model, loss and sizes from one simulation pass instead of hours-long full simulations per design.

Relaxing costs something. On the Wikipedia trace, relaxed Belady with the boundary as threshold had 9 to 13% more misses than MIN across 64 GB to 1 TB caches, much smaller than the 25 to 40% gap to existing heuristics. In return, at a 64 GB cache about 19% of cached objects sat beyond the boundary, so a small random sample almost always contains a legal good eviction. Here is why. If a fraction $p$ of cached objects is in set 2, one random candidate misses set 2 with probability $1 - p$, so $k$ independent candidates all miss with probability $1 - p$ multiplied by itself $k$ times, $(1 - p)^k$, and at least one is in set 2 with probability 1 minus that, $1 - (1 - p)^k$. With $p = 0.19$ and $k = 4$ that is $1 - 0.81^4 = 1 - 0.43 = 0.57$.

**Animation: Chance that k random candidates include a set-2 object**
1. With p = 0.19 (Wikipedia, 64 GB), 4 random candidates contain a set-2 object with probability 0.570; 16 candidates, 0.966; 64 candidates, 0.9999986.
2. With p = 0.10, 64 candidates still give 0.9988. Simplified model: candidates are independent and the model must still recognize which one is beyond the boundary.
3. Even at p = 0.02, 64 candidates give 0.726. Sampling turns an impossible ranking problem (find the single farthest) into an easy one (find any far one among 64).

**Features.** LRB keeps, for each object requested within a sliding **memory window**:

- **Deltas**: $\Delta_1$ is the time since the last request, $\Delta_2$ the gap between the two before that, up to 32 deltas. LRU uses only $\Delta_1$; LRU-K effectively uses the sum of $\Delta_1$ to $\Delta_k$.
- **Exponentially decayed counters** (EDCs): 10 request counts that forget at different speeds.
- **Static features**: object size and type (for example a live video segment versus video on demand).

$$
C_i \leftarrow 1 + C_i \cdot 2^{-\Delta_1 / 2^{9+i}}, \qquad i = 1, \dots, 10
$$
*On each request, every counter C_i is multiplied by 2 to the power of minus Delta_1 divided by 2 to the power (9+i), then 1 is added. So C_i halves after 2 to the power (9+i) requests of idleness: 1,024 for C_1 and 524,288 for C_10. Time is counted in requests.*

**Animation: EDCs of one object requested at t = 0, 1000, 1500, 1600**
1. First request: every counter starts at 0 and becomes 1.
2. Second request after 1,000 idle requests. EDC 1 has decayed almost by half before adding 1 (1.508); EDC 10 barely decayed (1.999).
3. Third request, 500 later: 2.075, 2.918, 2.997.
4. Fourth, 100 later: 2.939, 3.905, 3.997. The slow counter approximates a plain count; the fast one weighs recent bursts. Together they describe popularity over several horizons.

**Model and labels.** LRB trains a **gradient boosting machine** (GBM): a sum of many small decision trees, built one at a time, where each new tree is fit to the errors that the trees before it still make. It uses LightGBM, an open-source GBM library from Microsoft, with L2 loss (squared error) to predict $\log$(time to next request). Lesson 4 builds boosting from a 6-object example and trains one on a trace. The log matters because only the side of the boundary matters: with a boundary of 1M requests, confusing 100K with 2M is far worse than confusing 2M with 3M.

Training data is sampled over **objects**, not requests, so popular objects do not drown out the cold ones the model must learn to evict. A sample is labeled when the object is requested again, or, if it leaves the memory window first, labeled 2 times the window size, which is safely beyond the boundary.

**Animation: LRB's online loop (after Figure 7 of the paper)**
1. Every request updates the object's deltas and EDCs inside the sliding memory window, whose length LRB tunes to approximate the Belady boundary.
2. In the background, objects are sampled and later labeled. Once 128K labeled examples exist, a new GBM is trained (about 300 ms in the paper) and replaces the old one.
3. On a miss that needs space, LRB draws 64 random cached objects and predicts all of them in one batch, which the paper measured at about 30 microseconds.
4. It evicts the candidate with the farthest predicted next request. A wrong prediction only evicts a slightly worse object; correctness never depends on the model.

**Results.** In simulation on 6 production CDN traces, LRB cut WAN traffic by 4 to 25% versus B-LRU. The prototype inside Apache Traffic Server (ATS), an open-source caching proxy that CDNs run on their servers, replaying the Wikipedia trace on a 1 TB cache, reduced average WAN bandwidth by 44% and 95th-percentile bandwidth (the level exceeded in only 5% of time intervals) by 43%. At peak load it served 11.72 Gbps versus 11.66 for ATS, with peak CPU 16% versus 9%. Replayed at the trace's original speed, the object miss ratio (the fraction of requests, rather than bytes, that miss) fell from 5.7% to 2.6%.

**Quiz:** LRB samples training examples uniformly over objects in the memory window rather than over requests. Why?
A. Sampling requests would be too slow to compute
B. Sampling requests over-represents popular objects, while the decisions LRB must learn are mostly about rarely requested objects it should evict
C. GBMs cannot train on duplicate objects
D. Objects that are never requested again would be sampled too often

*Answer:* B. Sampling requests over-represents popular objects, while the decisions LRB must learn are mostly about rarely requested objects it should evict. Per-request sampling picks a hot object once per request, so the dataset fills with objects that should obviously stay. The good evictions, objects beyond the boundary including those never requested again, would be rare. The paper samples over objects so both kinds are represented.

**Quiz:** The boundary is 1M requests. Which training target choice best fits what LRB needs to get right?
A. log(time to next request), so the error between 100K and 2M counts more than between 2M and 3M
B. Raw time to next request with L2 loss, so large values dominate the loss
C. A binary label, recently used or not
D. The number of past requests

*Answer:* A. log(time to next request), so the error between 100K and 2M counts more than between 2M and 3M. The model only has to decide which side of the boundary an object falls on and rank the candidates. On a log scale a 20x error near the boundary is large while a 1.5x error far beyond it is small. The paper tried raw time, binary classification and other targets; log time gave the highest good decision ratio.

## Lesson 4: Lab: build and grade a learned eviction policy on a trace

A **trace** is a recorded list of requests, one object ID per request, in order: `A B A C D A ...`. Replaying it through a simulated cache answers "how many misses would policy X have had?" without touching production. In this lab you write such a simulator, plug in LRU, B-LRU, Belady's MIN and a small LRB-style learned policy, and grade them the way the LRB authors did (the open-source simulator libCacheSim does the same on public traces and includes simple, strong baselines such as S3-FIFO and SIEVE).

Every number below comes from running the lab script once with seed 1 on a laptop CPU (2 threads, about 22 seconds). LRB's model is a gradient boosting machine, so we build that first.

**Decision trees for regression.** A regression tree asks yes or no questions about the features ("is $\Delta_1 \le 400$?") and each leaf outputs one number: the average target of the training points that reach it. Training picks, at each node, the feature and threshold whose split gives the smallest **sum of squared errors** (SSE): each point's squared distance from its leaf's average. A tree with a single question is a **stump**.

**Boosting** adds trees one at a time. Start with a constant prediction (the mean). Compute each point's **residual**, target minus current prediction. Fit the next small tree to the residuals, add it (times a **learning rate** $\eta$), and repeat. With squared error $\tfrac{1}{2}(y-F)^2$ the residual $y - F$ is exactly minus the gradient of the loss with respect to the prediction $F$, which is why this is called gradient boosting: each tree is one gradient descent step taken in prediction space.

$$
F_0 = \bar y, \qquad r_i = y_i - F_{m-1}(x_i), \qquad F_m(x) = F_{m-1}(x) + \eta\, h_m(x)
$$
*h_m is a small tree fit to the residuals r_i by least squares; eta is the learning rate. Library defaults are eta = 0.1 with 100 trees (scikit-learn and LightGBM); the worked example below uses eta = 1 so each step is easy to see.*

Six cached objects, two features each, and the target LRB uses, the log (base 10 here) of the number of requests until the object is requested again:

- A: $\Delta_1 = 2$, EDC1 = 3.0, target 1.0
- B: $\Delta_1 = 5$, EDC1 = 1.2, target 2.2
- C: $\Delta_1 = 8$, EDC1 = 2.5, target 1.2
- D: $\Delta_1 = 300$, EDC1 = 2.8, target 1.4
- E: $\Delta_1 = 500$, EDC1 = 1.0, target 3.5
- F: $\Delta_1 = 900$, EDC1 = 1.1, target 3.7

The mean target is 2.167, with SSE 7.013. Tree 1 tries every threshold on both features; the best is $\Delta_1 \le 400$, predicting 1.45 on the left and 3.6 on the right. SSE falls to 0.85.

**Animation: Two boosted stumps fit 6 objects (log10 of requests to next use)**
1. The targets. Recency alone (small d1) explains most of it, but B returns later than its recency suggests and D sooner.
2. Step 0: predict the mean, 2.167, for everyone. SSE 7.013.
3. Tree 1 (d1 <= 400) moves A to D down to 1.45 and E, F up to 3.6. SSE 0.85. Residuals left over: -0.45, 0.75, -0.25, -0.05, -0.1, 0.1.
4. Tree 2 is fit to those residuals and splits on EDC1 <= 1.85: +0.25 for B, E, F and -0.25 for A, C, D. SSE 0.475. The second tree used the feature the first one ignored.

**Predict:** After tree 1 the residuals are A -0.45, B +0.75, C -0.25, D -0.05, E -0.1, F +0.1. Which split will tree 2 choose, and why does that matter for caching?

*Answer:* It splits on **EDC1 <= 1.85**, which separates the objects with few recent requests (B, E, F) from the popular ones (A, C, D), and cuts SSE from 0.85 to 0.475. B was requested recently but rarely, so it comes back later than recency predicts. That is the signal LRU cannot see and a frequency counter can. Boosting found it because tree 2 only looks at what tree 1 got wrong. The learning-to-rank course uses the same machinery for LambdaMART.

**The trace.** 200,000 requests built with a fixed seed from three ingredients: a **Zipf** popularity law over 20,000 objects (the object of popularity rank $r$ is requested with probability proportional to $1/r^{0.9}$), one-hit wonders (new IDs never requested again) in 25% of the non-scan slots, about 22% of all requests, and a **scan** through the same 3,000 objects about every 23,000 requests. Sizes are lognormal, clipped to 1 to 500 KB. That gives 63,429 distinct objects and 2,018 MB of distinct bytes. Caches of 2%, 5% and 10% of that (40, 101 and 202 MB) are tested.

**The split.** The first 100,000 requests warm the caches and provide all training data; misses are counted only on the second 100,000. MIN needs each request's next use, computed with one backward pass over the trace.

```
import heapq, math
INF = math.inf

def next_use(trace):                  # one backward pass
    nxt, last = [INF] * len(trace), {}
    for t in range(len(trace) - 1, -1, -1):
        nxt[t] = last.get(trace[t], INF)
        last[trace[t]] = t
    return nxt

def run_min(trace, size, nxt, cap):   # Belady's MIN with variable sizes
    cache, used, heap, miss_bytes = {}, 0, [], 0
    for t, o in enumerate(trace):
        if o not in cache:
            miss_bytes += size[o]
            if nxt[t] == INF:
                continue                # never requested again: do not admit
            used += size[o]
        cache[o] = nxt[t]
        heapq.heappush(heap, (-nxt[t], o))
        while used > cap:               # evict the farthest next use
            neg, v = heapq.heappop(heap)
            if cache.get(v) != -neg:
                continue                # stale heap entry
            del cache[v]
            used -= size[v]
    return miss_bytes
```
*Simplified excerpt of the lab script, which counts misses only on the test half. LRU is an OrderedDict; B-LRU admits an object only on its second request (an exact set stands in for the Bloom filter). With variable sizes, farthest next use is not guaranteed optimal; it stays the yardstick.*

**The learned policy (simplified LRB).**

- **Features** per object: the last 4 deltas $\Delta_1$ to $\Delta_4$, 3 of LRB's 10 EDCs ($i$ = 1, 4, 7, half-lives 1,024, 8,192 and 65,536 requests, lesson 3's formula) and the size.
- **Labels**: pick 20,000 random times $t$ in the training half and, at each, one object chosen uniformly among those requested in the last $W$ = 20,000 requests. The label is $\log$ of the requests until its next use, or $\log 2W$ if none comes within $W$. Times are drawn so that $t + W$ stays inside the training half, so every label is known without looking at the test half.
- **Model**: scikit-learn's `GradientBoostingRegressor`, 50 trees of depth 4, learning rate 0.1.
- **Eviction**: sample 64 cached objects, predict all of them in one call, evict the largest predicted time to next use. During the training half it behaves like LRU, since no model exists yet.

```
EDC_I = (1, 4, 7)       # half-lives 2**(9+i): 1,024, 8,192, 65,536 requests

def touch(m, t):        # update one object's metadata on each request
    if m.times:
        d1 = t - m.times[-1]
        m.edc = [1 + e * 2 ** (-d1 / 2 ** (9 + i)) for e, i in zip(m.edc, EDC_I)]
    else:
        m.edc = [1.0, 1.0, 1.0]
    m.times = (m.times + [t])[-5:]

def feats(m, t, size):
    ts = m.times
    d = [t - ts[-1]] + [ts[-k] - ts[-k - 1] if len(ts) > k else 2 * W
                        for k in (1, 2, 3)]
    return d + m.edc + [size]

model = GradientBoostingRegressor(n_estimators=50, max_depth=4,
                                  learning_rate=0.1).fit(X, y)

def evict(cached, meta, t, k=64):
    cand = [cached[j] for j in rng.integers(len(cached), size=k)]
    X = np.array([feats(meta[v], t, size[v]) for v in cand])
    pred = model.predict(X)        # log(requests to next use)
    return cand[int(np.argmax(pred))]
```
*Features, model and eviction step, simplified from the lab script (X and y are the 20,000 labeled training samples).*

**Animation: Byte miss ratio on the test half (lower is better)**
1. 40 MB cache: LRU 0.736, B-LRU 0.700, learned 0.633, MIN 0.572. Miss ratios are high because about a fifth of requests are one-hit wonders that no policy can hit.
2. 101 MB: 0.675, 0.640, 0.559, 0.473. The learned policy closes 48.5% of the gap between B-LRU and MIN.
3. 202 MB: 0.617, 0.582, 0.445, 0.340. The larger the cache, the more the frequency features help: 23.5% fewer missed bytes than B-LRU. Simplified: one synthetic trace, one seed, and no frequency-aware baseline such as GDSF, so treat these gains as an upper estimate.

**Animation: One eviction: 8 of the 64 sampled candidates (40 MB cache)**
1. Request 100,002 misses and space is needed. Shown are 8 of the 64 random candidates: Zipf popularity rank (#1 is the hottest) or a one-hit wonder (new). The model predicts requests until each one's next use.
2. The largest prediction, 34,433, belongs to the one-hit wonder, so it is evicted. Predictions top out near 34,000 because labels were capped at 2W = 40,000 and the model averages logs.
3. The truth, read offline from the trace. The second most popular object (#2) returns in 89 requests, and the model guessed 25. The evicted object is never requested again.
4. Graded against the Belady boundary for this cache (10,439 requests): 3 of the 8 were good victims. The model ranked #360 low although it is not needed for 21,590 requests, but it only had to find one good victim.

**Grading like LRB.** The Belady boundary is computed from MIN's evictions on the training half only: 10,439, 17,123 and 32,262 requests for the three cache sizes. The learned policy's **good decision ratio** on the test half is 0.922, 0.915 and 0.858.

**Inference cost.** One `predict` call on 64 rows took a median of about 82 microseconds (scikit-learn from Python, measured with `time.perf_counter`). Lesson 8 returns to this budget; for now, at 10,000 evictions per second it would use 10,000 x 82 microseconds = 0.82 core-seconds per second, most of a core. LRB's C++ prototype measured about 30 microseconds per batch. Prototype language and library are part of the budget.

**Predict:** Ablation: retrain the same model with only one feature, $\Delta_1$ (time since last request). What happens to the byte miss ratio compared with LRU?

*Answer:* It collapses to LRU or slightly worse: 0.747, 0.684 and 0.628 at the three sizes, against LRU's 0.736, 0.675 and 0.617. The good decision ratio drops to 0.798, 0.763 and 0.610. With only $\Delta_1$ the model can only learn "longer idle means longer until the next request", so it evicts the least recently used of 64 random candidates: a sampled approximation of LRU, which is a little worse than exact LRU. The gain came from the deltas and EDCs, the history LRU throws away.

> **key:** Trace-driven evaluation is cheap and exact for caches: split the trace by time, train only on the earlier part, count misses only on the later part, and compare against both the strongest heuristic and the offline MIN. Then measure what the model costs per decision.

**Quiz:** A teammate builds training samples from the whole trace, test half included, and reports a lower miss ratio. What is wrong?
A. Nothing, more training data always gives a fairer estimate
B. GBMs cannot train on more than 100,000 samples
C. Byte miss ratio cannot be measured on a trace that was used for training
D. The labels are times to the next request, so samples from the test half encode the test half's future; the score no longer measures predicting traffic the model has not seen

*Answer:* D. The labels are times to the next request, so samples from the test half encode the test half's future; the score no longer measures predicting traffic the model has not seen. Labels like time to next request are computed from the future. Training on them for the test window lets the model learn the answers it is graded on, which is label leakage. Splitting by time, as the lab does, mirrors deployment: the model only ever knows the past. The ML fundamentals course covers leakage in general.

**Quiz:** Rerun the lab on a pure Zipf trace (no scans, no one-hit wonders). At the smallest cache the byte miss ratios are LRU 0.668, B-LRU 0.663, learned 0.542, MIN 0.458. Why does the learned policy still beat LRU here, and why does B-LRU barely help?
A. The learned policy cheats by looking ahead
B. With independent Zipf requests, frequency predicts the next request better than recency, and the EDCs carry frequency. B-LRU only filters one-hit wonders, which this trace lacks
C. LRU is broken on Zipf traces
D. B-LRU needs a Bloom filter to work

*Answer:* B. With independent Zipf requests, frequency predicts the next request better than recency, and the EDCs carry frequency. B-LRU only filters one-hit wonders, which this trace lacks. Each request is an independent draw, so popularity (frequency) is the true predictor, and the EDCs measure it at several horizons. LRU sees only recency. B-LRU's second-hit admission targets one-hit wonders, which this trace lacks. The learned gain is not tied to one trace pattern: it comes from whatever history predicts the future of that workload.

## Lesson 5: Reinforcement learning from zero: policy gradient on a toy scheduler

Three jobs wait for 2 executors: A needs 1 time unit, B and C need 3 each. Which two start first? If A and B start, A finishes at 1, C starts in A's slot and finishes at 4, B at 3: the job completion times (JCTs) add to 8. Start B and C first and A waits until 3, finishing at 4: total 10.

Nobody hands the scheduler a label saying "pick A". It can only try orders and see the total. Learning from the outcomes of your own choices is **reinforcement learning** (RL). This lesson builds the one RL method Decima uses, on a scheduler small enough to compute by hand.

**The vocabulary.** The **agent** (the scheduler) sees a **state** (waiting jobs, busy executors), takes an **action** (which waiting job runs next), and gets a **reward**, a number. A **policy** maps states to actions, here as probabilities. One run from start until all jobs finish is an **episode**; the sum of its rewards is the **return**. When the next state depends only on the current state and action, the problem is a **Markov decision process** (MDP).

**Our toy.** Time moves in steps. Each step 0, 1 or 2 jobs arrive (probabilities 0.4, 0.3, 0.3), each needing 1 to 3 steps on one executor, with 2 executors. When an executor is free and jobs wait, the policy picks one. The reward for each step is minus the number of jobs in the system. Summed over an episode that is minus the sum of all JCTs, the same reward Decima uses (lesson 6 connects it to Little's law). DeepRM used this reward for completion time too.

**The policy.** Each waiting job $a$ gets a feature vector $\phi(a)$ = (work it needs, steps it has waited) and a score $\theta \cdot \phi(a)$. A softmax, from the ML fundamentals course, turns scores into probabilities. With $\theta = (0, 0)$ every job is equally likely. A very negative weight on work means "shortest job first" (SJF); a large positive weight on waiting time means FIFO. Learning picks $\theta$.

$$
\pi_\theta(a \mid s) = \frac{e^{\theta \cdot \phi(a)}}{\sum_{b} e^{\theta \cdot \phi(b)}}, \qquad \nabla_\theta \log \pi_\theta(a \mid s) = \phi(a) - \sum_b \pi_\theta(b \mid s)\, \phi(b)
$$
*The sums run over the jobs waiting in state s. The gradient of the log-probability is the chosen job's features minus the policy's average features (Sutton and Barto, equation 13.9).*

**Deriving REINFORCE.** We want to maximize $J(\theta) = E[G]$, the expected return. The simulator is not differentiable, but the probability of an episode is a product of policy terms and environment terms (arrivals), and only the policy terms depend on $\theta$. The **log-derivative trick**, $\nabla p = p \nabla \log p$, moves the gradient inside the expectation:

$\nabla J = \sum_\tau G(\tau) \nabla P(\tau) = E[G \nabla \log P(\tau)] = E[G \sum_k \nabla \log \pi_\theta(a_k \mid s_k)]$

because the log of the product is a sum and the environment terms have zero gradient. So: run episodes, and push up the log-probability of every action taken, in proportion to the return. Only $\log \pi$ must be differentiable.

$$
\nabla_\theta J \approx \frac{1}{N} \sum_{i=1}^{N} \sum_{k} \nabla_\theta \log \pi_\theta(a_k^i \mid s_k^i)\,\big(G_k^i - b_k\big)
$$
*N episodes. G_k is the reward-to-go from step k (rewards before step k are dropped), b_k a baseline. Neither change alters the expected gradient; both lower its variance.*

Two refinements make the estimate usable. **Reward-to-go**: an action cannot change rewards that came before it, so those terms only add noise and are dropped. **Baseline**: subtract any $b$ that does not depend on the action. Its expected contribution is zero, because $\sum_a \pi(a) \nabla \log \pi(a) = \sum_a \nabla \pi(a) = \nabla 1 = 0$. But it changes each sample a lot: with a good baseline, $G - b$ says "better or worse than usual" instead of "how big the number is". Our toy uses DeepRM's baseline: the average reward-to-go at the same step over episodes that share one arrival sequence.

**Animation: One REINFORCE update by hand: jobs A (1), B (3), C (3), 2 executors**
1. Three episodes from theta = 0, where every job is equally likely. Picking A in the first two gives total JCT 8; otherwise 10. Waiting times are all 0 at time 0, so only the work weight can move.
2. Episode 1 picked A (work 1 vs average 2.333: -1.333), then B from {B, C} (3 vs 3: 0). Its return beats the baseline by 1.333, so it adds -1.333 x 1.333 = -1.778.
3. Episode 2 picked B (+0.667), then C from {A, C} (3 vs 2: +1), so g = 1.667. Its return is worse than the baseline: 1.667 x -0.667 = -1.111.
4. Episode 3 picked C then B: the same g, 1.667, and the same return, -10. Another -1.111. The third job is forced (one choice), so its log-probability gradient is 0.
5. Average -1.333; step 0.3 gives theta = (-0.4, 0). Short jobs now score higher: the chance of picking A first rises from 0.333 to 0.527.

**Predict:** Drop the baseline from the same three episodes and use the raw returns. Then add 10 to every return. What gradient estimates do you get, and which is right?

*Answer:* Without a baseline: **-7.556**. With every return shifted by +10: **-0.889**. With the baseline: -1.333. Enumerating all 6 orders exactly, the true expected gradient is **-1.111** in all three cases. The shift changes nothing in expectation (the baseline argument) but a lot per sample: three episodes give estimates spread from -0.9 to -7.6. Bad scaling of returns means noisy, slow learning, which is why every system in this course subtracts a baseline.

```
import numpy as np

def grad_log_pi(phi, k, p):       # softmax with linear scores
    return phi[k] - p @ phi       # chosen features minus policy average

theta, lr, n_ep = np.zeros(2), 0.01, 8   # weights for (work, waited)
for it in range(400):
    arrivals = gen_arrivals(rng)  # one random arrival sequence
    eps = [run_episode(arrivals, theta, rng) for _ in range(n_ep)]
    L = max(len(r) for r, _ in eps)
    rtg = np.zeros((n_ep, L))     # reward-to-go, 0 after an episode ends
    for i, (r, _) in enumerate(eps):
        rtg[i, :len(r)] = np.cumsum(r[::-1])[::-1]
    base = rtg.mean(0)            # same arrivals, same step: the baseline
    grad = np.zeros(2)
    for i, (_, decisions) in enumerate(eps):
        for step, ds in enumerate(decisions):
            for phi, k, p in ds:  # every choice made at this step
                grad += grad_log_pi(phi, k, p) * (rtg[i, step] - base[step])
    theta += lr * grad / n_ep
```
*The training loop, simplified from this lesson's script. run_episode samples actions from the softmax and returns the per-step rewards and, per step, the (features, chosen index, probabilities) of each decision.*

**Animation: Learning curve: average JCT on 200 held-out arrival sequences**
1. The random starting policy (theta = 0) averages 3.372 steps, about as bad as FIFO at 3.391.
2. Within 50 iterations the policy is close to SJF (3.068); after 400 it reaches 3.072. All points are evaluated on the same 200 held-out arrival sequences.

The final weights are $\theta \approx (-3.35, -0.18)$: a strong preference for short jobs and a slight one for recent arrivals. REINFORCE rediscovered SJF from rewards alone, in under a minute of CPU time. It did not beat SJF: with only work and waiting time as features, an SJF-like rule is about all this policy can express. Richer features buy better policies, which is why the next lesson, on Decima, is mostly about features: a graph neural network over job DAGs.

**Where this came from in systems.** DeepRM (Mao et al., HotNets 2016) trained this exact recipe, REINFORCE with a per-step baseline averaged over episodes with the same job set, on a simulated multi-resource cluster, and performed comparably to or better than SJF and a Tetris-inspired packing heuristic. Device placement (Mirhoseini et al., 2017) used REINFORCE with a moving-average baseline to decide which GPU or CPU runs each TensorFlow operation, rewarded by measured step time, and found placements up to 20% faster than human experts' for real models. PPO, the method most used in practice today, builds on this same gradient with a clipped update and a learned value baseline; it and GRPO are taught for language models in the grpo-rlvr course and are not needed here.

> **warn:** Misconception: RL needs a differentiable simulator. It does not. REINFORCE only differentiates $\log \pi_\theta$; the simulator (or the real cluster) is a black box that returns rewards. The price is variance: it needs many episodes, which is why systems RL trains in simulators.

**Quiz:** A teammate adds 100 to every episode's return in the toy scheduler (no baseline). What happens to the expected gradient and to training?
A. The expected gradient is unchanged, but each estimate gets much noisier, so learning slows down
B. The policy learns to keep jobs waiting, because rewards are now positive
C. Nothing changes at all, in expectation or in variance
D. The gradient becomes zero

*Answer:* A. The expected gradient is unchanged, but each estimate gets much noisier, so learning slows down. Adding a constant to every return adds a term whose expectation is zero (the baseline argument), so the direction of improvement is the same on average. But each sample is multiplied by much larger numbers, so the estimates swing widely. A baseline removes exactly this kind of offset. A constant per step is different: it grows with episode length, which the policy can change, so it does shift the expected gradient.

**Quiz:** Why is the toy's reward minus the jobs in the system per step, rather than +1 for each job that completes?
A. Completed-job rewards are not allowed in REINFORCE
B. Negative rewards train faster
C. Every job eventually completes, so +1 per completion gives every finite episode the same total and ignores how long jobs waited; minus jobs in system sums to minus total JCT, the actual objective
D. It makes the softmax numerically stable

*Answer:* C. Every job eventually completes, so +1 per completion gives every finite episode the same total and ignores how long jobs waited; minus jobs in system sums to minus total JCT, the actual objective. The return must rank schedules the way the objective does. Counting completions gives the same total for every episode that finishes its jobs. Summing minus jobs in system over time is minus the area under the jobs-in-system curve, which equals minus the sum of completion times. Decima and DeepRM both use it.

## Lesson 6: Decima: learning a cluster scheduler with reinforcement learning

Apache Spark is an open-source engine that runs data-processing jobs across a cluster of machines. A Spark job is a **DAG** (directed acyclic graph) of **stages**. Each stage runs the same code over many data shards, one **task** per shard, and becomes runnable once all its parent stages finish. Tasks run on **executors** (worker slots). The scheduler repeatedly decides which runnable stage gets a free executor and how many executors each job may hold (its **parallelism**).

Common policies are simple: FIFO (first come, first served), shortest job first (SJF) and fair sharing (every job gets an equal share of the executors). They ignore the DAG's shape and how well each job scales, both of which a scheduler could exploit.

The objective in Decima's main experiments is **average job completion time** (JCT): the mean over jobs of finish time minus arrival time. A tiny example shows how much the order alone matters: 3 jobs arrive at time 0 with 6, 2 and 4 one-second tasks, and there are 2 executors.

**Animation: Same 12 tasks, three policies, 2 executors**
1. FIFO runs J1, J2, J3 in arrival order. Finish times 3, 4 and 6 s: average JCT 13/3 = 4.33 s.
2. SJF runs the job with the least remaining work first: J2 finishes at 1, J3 at 3, J1 at 6. Average JCT 10/3 = 3.33 s, with the same total work and makespan (time until the last job finishes).
3. Round-robin fair sharing interleaves jobs: J2 at 3, J3 at 5, J1 at 6. Average 14/3 = 4.67 s, worst of the three here. Simplified: equal 1 s tasks, no DAGs, perfect scaling.

In this toy SJF is optimal. Real jobs break that: stages depend on each other, tasks differ in length, and a job given 50 executors may not run much faster than with 20. On a 50-slot Spark cluster running 10 random TPC-H queries (TPC-H is a standard database benchmark from the Transaction Processing Performance Council: 22 business-analytics SQL queries over generated sales data), Decima's paper shows SJF losing to fair sharing because it piles every slot onto one job past the point where extra parallelism helps.

**Animation: Average JCT of 10 TPC-H jobs on 50 task slots (paper, Figure 3)**
1. Heuristics: FIFO 111.4 s, SJF 81.7 s, fair 74.9 s.
2. Decima 61.1 s: 45% lower than FIFO and about 18% lower than fair (the paper reports 19%). It finishes short jobs early but keeps each job near its parallelism sweet spot.

**The RL setup, recalled.** Decima is trained with the recipe of lesson 5: the scheduler is the agent, the state is the set of jobs and free executors, an action picks a stage, and a softmax policy is improved with REINFORCE. What is new is the state: arbitrary job DAGs. The next blocks give Decima's state, actions, reward and training tricks, in that order.

**State: a graph neural network.** A policy network needs a fixed-size input, but jobs are DAGs of any shape. A **graph neural network** (GNN) solves this by computing one vector per node from the node's own features and the vectors of its children, reusing the same two small networks $f$ and $g$ at every node, so it works for any graph size. Each stage $v$ has a feature vector $x_v$ (for example remaining tasks and expected task duration). Each child's vector passes through $f$ to become a **message**; the messages are summed, passed through $g$, and added to $x_v$. Starting at the leaves and moving up, this gives every stage a vector $e_v$, its **embedding**: a learned summary of the stage and all the stages that depend on it.

$$
e_v = g\Big(\sum_{u \in \xi(v)} f(e_u)\Big) + x_v
$$
*xi(v) is the set of v's children. The paper found the outer non-linearity g critical: without it the network cannot express a max over children, which quantities like the critical path (the longest chain of remaining work) need.*

**Animation: Message passing computes a critical-path-like summary**
1. A 4-stage job: S1 runs first, then S2 and S3, then S4. Arrows point the way messages travel, from children back to parents. Work is total task-seconds per stage.
2. Step 1: leaf S4 has no children, so its summary is its own work. As a critical path (longest remaining chain), cp(S4) = 3.
3. Step 2: S2 and S3 receive S4's message. cp(S2) = 2 + 3 = 5 and cp(S3) = 6 + 3 = 9.
4. Step 3: S1 takes the max over its children: cp(S1) = 4 + max(5, 9) = 13. A sum (f and g as identity) would give a different, less useful number, which is why g matters.
5. Decima also adds a summary node per job and one global summary, computed with the same kind of update. The learned embeddings are vectors, not hand-defined values like cp; this example only shows what they can express.

**Animation: A GNN forward pass with scalar f and g on the 4-stage job**
1. Same job as the figure above. A leaf has no children, so it keeps just its own feature: e(S4) = 3.
2. Identity f and g: e(S2) = 3 + 2 = 5 and e(S3) = 3 + 6 = 9, then e(S1) = 5 + 9 + 4 = 18. That is neither the total work (15) nor the critical path (13): S4 is counted once per path.
3. f = exp and g = log make the sum a smooth max: log(e^5 + e^9) = 9.018, so e(S1) = 13.018, almost exactly the critical path 13. A non-linear g is what lets the embedding express a max.

**Actions.** At each scheduling event (a stage runs out of tasks, a stage completes, or a job arrives), a policy network scores every runnable stage from its node, job and global embeddings and samples one through a softmax, as the toy policy of lesson 5 did. It also picks a **parallelism limit** for that stage's job; executors are assigned up to that limit, and the agent is called again while free executors remain. Splitting the decision this way keeps the action space (the set of choices at each step) small without needing very long action sequences.

**Reward.** After action $k$ at time $t_k$, the agent receives $r_k = -(t_k - t_{k-1}) J_k$: minus the time since the previous action, multiplied by $J_k$, the number of jobs in the system during that interval. Summed over an episode this is minus the area under the jobs-in-system curve, and by Little's law (average jobs in system equals arrival rate times average time each job spends there) minimizing the time-average number of jobs minimizes average JCT.

**Predict:** In the SJF schedule above, the jobs-in-system count is 3 during [0, 1), 2 during [1, 3) and 1 during [3, 6). What is the total reward?

*Answer:* $-(1 \cdot 3) - (2 \cdot 2) - (3 \cdot 1) = -10$, exactly minus the sum of the three JCTs (1 + 3 + 6). FIFO earns -13 and fair earns -14, so the reward ranks the schedules the same way average JCT does.

**Training.** Decima learns in a simulator with REINFORCE, the update derived and computed by hand in lesson 5: raise the log-probability of each action in proportion to its reward-to-go minus a baseline $b_k$.

Two problems are specific to scheduling with continuous random job arrivals:

- **Random arrivals add noise.** A burst of big jobs makes every action look bad, though the action did not cause it. Decima replays the same arrival sequence in several episodes and computes the baseline $b_k$ only over episodes with that same sequence (an input-dependent baseline: the same per-step average over shared arrival sequences that the toy scheduler of lesson 5 used).
- **Early policies are terrible**, and queues explode in long episodes. Episodes are cut short early in training and lengthened gradually (a curriculum). The cutoff time is random and memoryless: drawn from an exponential distribution, so the chance that the episode ends in the next moment does not depend on how long it has already run; with a fixed cutoff the agent learns to delay large jobs until the episode ends.

**Results.** In batch experiments (20 unseen TPC-H jobs) Decima cut average JCT by 21% versus the best tuned heuristic, a weighted fair policy (each job gets a share of the executors proportional to its total work raised to a power, with the power tuned for the workload). With continuous arrivals it was 29% lower, and about 2 times faster during the busiest hours. Scheduling decisions took under 15 ms on average, while events typically arrived seconds apart.

> **warn:** A learned policy optimizes exactly the setting it was trained in. Decima trained on batched arrivals learned to defer large jobs, which minimizes the sum of JCTs for a fixed batch. Under continuous arrivals that starves large jobs, and it fell behind the tuned weighted fair heuristic at cluster loads above 65%.

**Quiz:** Why does Decima end training episodes at a random, memoryless time instead of a fixed horizon?
A. Random cutoffs make the simulator faster
B. With a fixed horizon, the agent can learn to postpone large jobs until just before the episode ends, a strategy that fails in a real cluster that never stops
C. REINFORCE requires episodes of random length to converge
D. Fixed horizons cause the graph neural network to overflow

*Answer:* B. With a fixed horizon, the agent can learn to postpone large jobs until just before the episode ends, a strategy that fails in a real cluster that never stops. If the end is predictable, delaying large jobs past it hides their cost from the reward. A memoryless cutoff gives no time at which deferring work becomes free, so the agent has to schedule as if the cluster runs forever.

**Quiz:** Two training episodes use the same policy and the same actions early on, but in one a burst of 50 large jobs arrives at minute 5. What problem does this cause for policy gradient, and what fixes it?
A. The policy network runs out of memory; batch smaller
B. The reward becomes positive; clip it
C. The GNN cannot handle 50 DAGs; cap the number of jobs
D. Rewards differ for reasons unrelated to the action, inflating gradient variance; compare each episode against a baseline computed from episodes with the same arrival sequence

*Answer:* D. Rewards differ for reasons unrelated to the action, inflating gradient variance; compare each episode against a baseline computed from episodes with the same arrival sequence. The burst lowers every later reward regardless of what the agent did, so the advantage term blames or credits actions for luck. Decima's input-dependent baseline averages only over episodes that saw the same job arrivals, removing that noise from the comparison.

## Lesson 7: Steering instead of replacing: bandits, Bao and learned admission

PostgreSQL lets you switch off a join method for a query. On query 16b of the Join Order Benchmark (JOB, a standard set of 113 multi-join queries over the IMDb movie database), disabling loop joins makes it about 3 times faster (60.2 s to 21.2 s). On query 24b the same switch makes it almost 50 times slower (0.4 s to 19.7 s). No single setting is right for every query, yet each setting produces a correct plan.

That suggests a different design from lessons 2 to 6: keep the classic system, and let a model choose, per decision, among a few configurations the system already supports. Choosing among options by trying them and learning from the outcomes is a **multi-armed bandit** problem.

**Bandits.** Each round you pull one **arm** (choose one configuration), see a reward for that arm only, and balance exploiting the best-looking arm against exploring uncertain ones. **Thompson sampling** keeps a probability distribution over each arm's reward, draws one plausible value per arm, and plays the arm with the best draw. For a 0 or 1 reward the usual distribution is a Beta: start from Beta(1, 1), uniform on 0 to 1, and after S successes and F failures the arm's updated distribution, its **posterior** (the belief after seeing the data), is Beta(1 + S, 1 + F). LinUCB, the Beta-Bernoulli derivation and replay evaluation are taught in the recommender-systems course (its exploration lesson); here we use them on systems knobs: optimizer hints, scheduler weights, cache and index settings, kernel configurations.

The yardstick is **regret**: the reward lost against always playing the best arm.

$$
R_T = \sum_{t=1}^{T} \big(\mu^{*} - \mu_{a_t}\big)
$$
*mu_a is arm a's expected reward, mu* the best arm's, a_t the arm played in round t. Bao uses the squared latency difference to the best hint set's plan as its per-query regret.*

**A worked example.** Three hint sets; the reward is 1 if a query meets its latency target. The true probabilities, unknown to the algorithms, are 0.50, 0.60 and 0.75. Compare three strategies over 1,000 queries, averaged over 300 runs (seeds 0 to 299):

- **greedy**: try each arm once, then always play the best average so far;
- **epsilon-greedy**: the same, but with probability 0.1 play a random arm;
- **Thompson sampling** with Beta(1, 1) priors.

**Animation: Cumulative regret (mean of 300 runs, lower is better)**
1. After 50 queries all three have lost about 4 target hits against always playing the best arm: 3.85, 3.69, 3.93. Early on, everyone pays to learn.
2. After 200: 13.28, 9.44, 9.16. Greedy keeps losing: in 103 of the 300 runs it gave the best arm fewer than half of the 1,000 pulls.
3. After 1,000: 61.77, 24.35, 14.70. Epsilon-greedy pays about 13 per 1,000 queries forever for its fixed exploration; Thompson explores only while an arm might still be best.

Thompson sampling spends its exploration where it is cheap: an arm stops being tried once its posterior says it is very unlikely to be best. That matters in systems, where an exploratory pull is a slow query or a missed service-level objective (SLO, a latency or availability target) for a real user. In 300 runs it ended with the best arm getting under half the pulls only twice; epsilon-greedy 11 times, greedy 103 times.

Simplified: real systems use context (the query itself), so the arm's reward is a prediction from a model, not a single number per arm.

**Bao** (Marcus et al., SIGMOD 2021) turns this into a query optimizer. Its arms are 48 hint sets, each allowing some subset of the join operators {hash, merge, loop} and scan operators {sequential, index, index-only}. Its context is the plan the optimizer produces under each hint set. A tree convolutional neural network (it slides small learned filters over each plan node together with its children, the way an image network slides filters over neighbouring pixels) predicts each plan's latency, and Bao runs the plan with the best prediction.

Thompson sampling needs to sample a model from its posterior. Bao's shortcut: train the network on a **bootstrap** of its experience, as many draws with replacement as there are experiences. Each bootstrap gives a slightly different plausible model.

**Animation: Bao's loop: the optimizer proposes, the model picks**
1. A query arrives. The unchanged PostgreSQL optimizer plans it once per hint set, such as "no loop joins" or "no index scans": up to 48 candidate plans, all of them valid.
2. A tree convolutional network reads each plan tree and predicts its latency. Bao runs the plan with the best prediction. Planning took at most 210 ms in the paper, against 140 ms for PostgreSQL alone.
3. The observed latency joins the experience. Only the executed plan gets a measurement: the other 47 stay unknown.
4. Thompson sampling without a closed-form posterior: every 100 queries the network is retrained on a bootstrap sample (2,000 draws with replacement from the last 2,000). Each retrain is one plausible model; acting on it explores where data is thin.

**Why steering deploys more easily.** Every hint set makes the optimizer produce a correct plan, so Bao cannot return wrong results, only slower ones; this is the guarded decision point of lesson 1. It keeps the optimizer's cardinality estimates (predicted row counts for each step of a plan) and cost model (the formula that turns those counts into an estimated cost), so it starts from decades of engineering instead of from scratch. From a cold start the paper reports Bao matching PostgreSQL within an hour of training and beating it within two (the commercial system took up to 90 minutes to match and 3 hours to beat); on one cloud VM size the 99th-percentile query latency fell from 130 s to under 20 s. Bao's comparison table credits Neo (Marcus et al., VLDB 2019), which learned the whole optimizer, with about 24 hours to converge and no support for schema changes, while Microsoft later tested the steering approach on production workloads of its SCOPE big-data system (Negi et al., SIGMOD 2021).

**Predict:** The Bao authors added a hint set "CJ" that always produces cross-join plans about 100 times slower than optimal. How often do you expect Bao to choose it over two hours?

*Answer:* **Once.** Bao predicts from the plan tree itself, so once it has measured one plan full of cross joins it learns to avoid plans with cross joins, and every CJ plan looks like that. It is not that every bootstrap holds that one measurement: a bootstrap of n experiences leaves out any given one with probability $(1 - 1/n)^n$, about 37%. A second test hint set, "Temp", produced the optimal plan for an hour and cross joins afterwards: Bao used it over 95% of the time in the first hour, then quickly stopped. Feedback on its own choices is what makes it adapt.

**Learned admission instead of eviction.** Baleen (Wong et al., FAST 2024, with Meta) applies the steering idea to flash caches in front of hard disks. Flash wears out with writes, so the key decision is **admission**: which items are worth writing at all. Baleen trains ML admission and ML prefetching to imitate OPT, an approximation of optimal admission built on "episodes", the stretch of accesses an item would serve if admitted. It optimizes **Disk-head Time**, the seek plus transfer time the backing disks spend, rather than hit rate. On traces from 7 Meta storage clusters it cut peak Disk-head Time by 12% over the best baseline at a fixed flash write rate, and estimated total cost of ownership by 17% when also choosing the write rate.

> **warn:** Baleen's "painful lessons": early prototypes raised the IO hit rate but made Disk-head Time worse, by spending disk bandwidth on the wrong items. Choosing the training target is the design, as with LRB's relaxed Belady in lesson 3. Baleen also found a GBM beat a Transformer and an MLP for its tabular features.

> **key:** Steering keeps the classic system as the guard: the model only picks among configurations the system already knows are valid (hint sets, admit or not, a parameter range). Correctness is inherited, the default stays available, and a bad model costs time, not results.

**Quiz:** A hint set was slow the one time Bao tried it on a query shape, yet Bao occasionally tries it again on similar queries. Why is this sensible?
A. It is a bug: a bandit should never repeat a bad arm
B. Bao retries every hint set on a fixed schedule
C. One measurement leaves the model uncertain about similar plans, so some bootstrap models still predict it to be fast; as evidence accumulates, those samples disappear
D. PostgreSQL forces Bao to rotate hint sets

*Answer:* C. One measurement leaves the model uncertain about similar plans, so some bootstrap models still predict it to be fast; as evidence accumulates, those samples disappear. Thompson sampling explores in proportion to the chance that an option is best. A single observation leaves a wide posterior, especially for plans that differ from the one measured. More data narrows it and the retries stop, unlike epsilon-greedy, which keeps exploring at a fixed rate.

**Quiz:** Why was steering PostgreSQL with hints easier to deploy than replacing its optimizer with a learned one like Neo?
A. Every hint set still yields a valid plan from the existing optimizer, which keeps its estimates and cost model, so Bao learns in about an hour and cannot produce wrong results
B. Hints make queries run on the GPU
C. A learned optimizer cannot be trained on SQL
D. Bao needs no training data at all

*Answer:* A. Every hint set still yields a valid plan from the existing optimizer, which keeps its estimates and cost model, so Bao learns in about an hour and cannot produce wrong results. Bao inherits correctness and most of the classic optimizer's robustness, and its model only ranks a few candidates. A full replacement must relearn what the optimizer already knows, which Bao's comparison puts at about 24 hours of training for Neo, and it breaks on schema changes.

**Quiz:** A flash cache team trains an admission model that raises the cache's IO hit rate by 5%, but the backend needs more disks. Following Baleen, what went wrong?
A. The model overfit; use a bigger model
B. Hit rate was the wrong target: admitting and prefetching the wrong items can raise hits while costing more disk-head time, the resource that actually sets the disk count
C. Flash caches should never use admission
D. IO hit rate cannot be measured on flash

*Answer:* B. Hit rate was the wrong target: admitting and prefetching the wrong items can raise hits while costing more disk-head time, the resource that actually sets the disk count. Baleen's lesson is to optimize the end-to-end cost (Disk-head Time, and from it TCO). A policy can increase hits while consuming more seeks and bandwidth. The training target must be the metric that drives cost, just as LRB grades by byte miss ratio rather than object hits.

## Lesson 8: Deploying learned policies: inference budgets, drift and guardrails

Learned indexes, LRB and Decima teach the same engineering lessons. A learned component must fit an **inference budget** on the decision path, must be **retrained** as the workload moves, and must **fail soft** when its predictions are wrong. Each paper pays these costs in a different way.

**Inference budget.** Compare the cost of one decision with how often decisions happen:

- Learned index: a lookup must beat a roughly 300 ns B-tree traversal, so the model is a few multiply-adds in generated C++, not a framework call (80,000 ns in the paper's naive version).
- LRB: one batch prediction over 64 candidates takes about 30 microseconds, paid only on evictions, which the prototype made asynchronous through a lock-free admission queue (a queue that threads add to and take from without waiting on a lock, so serving requests never blocks on the model).
- Decima: under 15 ms per decision on average, against events that typically arrive seconds apart.

**Predict:** A cache server evicts 10,000 objects per second and each eviction runs a 30 microsecond model. What fraction of one CPU core goes to inference?

*Answer:* 10,000 times 30 microseconds is 0.3 core-seconds every second, so **30% of one core**. That is why LRB samples only 64 candidates instead of scoring the whole cache, and why its authors first checked that their CDN servers had spare CPU (Wikipedia's CDN peaked below 30% CPU load in their measurements). The lab's scikit-learn model, called from Python, took about 82 microseconds per batch: 82% of a core at this rate.

**Animation: Where each system puts its guardrail**
1. Learned index: the search is limited to the stored error window, and leaves with too large an error become B-trees. A bad model costs extra probes, never a wrong answer for a stored key.
2. LRB: the model only ranks a random sample of cached objects. Any eviction is legal, and with about 19% of objects beyond the boundary, most samples hold a good choice.
3. Decima: the policy chooses only among runnable stages, and each action must add at least one executor, so every action sequence ends and yields a valid schedule.
4. Common shape: the model decides inside a space the system already knows is safe. Quality depends on the model; correctness does not.

Guardrails can also be proven. **Learning-augmented algorithms** treat the model as an untrusted oracle: a source of predictions whose accuracy is not guaranteed. Lykouris and Vassilvitskii show for caching that naively following an oracle's eviction advice can perform very poorly even when its average error is low. The classic Marker algorithm for caching works in phases: every requested object is marked, a miss evicts a random unmarked object, and when every cached object is marked, all marks are cleared and a new phase begins. Their modified Marker uses the predictions to choose which unmarked object to evict. It has a competitive ratio (the worst-case ratio of its misses to those of the offline optimum, Belady's MIN) that shrinks as the oracle's error shrinks, yet is always capped at $O(\log k)$ for a cache of size $k$, the guarantee a randomized algorithm achieves with no oracle at all.

> **key:** Before trusting a learned policy, write down what happens when the model is completely wrong. If the answer is "still correct and no worse than a classic algorithm by a bounded factor", you can ship it and let the model only add upside.

**Drift.** Workloads change. LRB retrains continuously: each time 128K new labeled examples accumulate it trains a fresh model and swaps it in, so the model tracks recent traffic. Decima trains offline, so it depends on how closely training workloads match the real one. The paper tests this by training on different job interarrival times (the gap between one job's arrival and the next) and testing on a 45-second interarrival workload.

**Animation: Decima under workload shift: average JCT (paper, Table 2)**
1. Baseline: the tuned weighted fair heuristic averages 91.2 s. Decima trained on the same 45 s interarrival time (IAT) as the test workload: 65.4 s.
2. Trained on a mismatched 75 s IAT, Decima averages 104.8 s, 15% worse than the heuristic. The learned policy encoded the wrong arrival pattern.
3. Training on a mix of IATs recovers a 10% gain (82.3 s); also feeding the IAT as an input feature gives 16% (76.6 s). Diverse training data and features that describe the workload buy robustness.

A practical checklist for applying ML to a systems policy:

1. **A measurable objective** and an offline yardstick (MIN, the best tuned heuristic) to know the headroom.
2. **Decisions that are frequent and individually cheap to get wrong**, with logged outcomes to learn from.
3. **A model that fits the budget**: linear models and GBMs on CPUs are often the right size; LRB found GBMs beat a small neural net for its tabular features.
4. **A guard** that keeps every decision legal, plus a fallback when the model is missing, stale or slow. One way to know when to fall back is a shadow policy: classic LRU simulated on the same requests using metadata only, so the system can see whether the model is still beating it.
5. **A retraining plan** and a test against shifted workloads before trusting the gains. Logged outcomes come from the policy that was running, so they cannot simply score a different one; lesson 9 explains why.

> **warn:** Reported speedups are relative to specific baselines on specific traces: B-LRU on six CDN traces, a tuned weighted fair scheduler on TPC-H mixes, a read-optimized B-tree on read-only integer keys. A different workload, or a stronger baseline, can shrink the gain to zero.

**Quiz:** A team adds a learned eviction model to a key-value cache. In testing it cuts misses by 20%, but after a product launch shifts the traffic, misses are 30% above LRU. Which design change most directly limits this kind of damage?
A. Use a larger neural network so it generalizes better
B. Retrain on recent traffic continuously and track the miss ratio of a shadow LRU, switching back when the model loses
C. Score every object in the cache instead of a sample
D. Stop logging outcomes to save memory

*Answer:* B. Retrain on recent traffic continuously and track the miss ratio of a shadow LRU, switching back when the model loses. The failure is drift. Continuous retraining (as LRB does every 128K examples) tracks the new traffic, and comparing against a cheap shadow heuristic gives a fallback with a bounded loss. A bigger model trained on the old data still encodes the old workload.

**Quiz:** Which statement about learned indexes, LRB and Decima is correct?
A. All three need the model to be correct to return correct results
B. None of them needs retraining once deployed
C. In all three, the model chooses among options the system already guarantees are valid, so mistakes cost performance rather than correctness
D. All three use deep neural networks at decision time

*Answer:* C. In all three, the model chooses among options the system already guarantees are valid, so mistakes cost performance rather than correctness. The index searches a verified window (or a B-tree leaf), LRB evicts some cached object, and Decima only schedules runnable stages. Model quality changes speed or miss ratio. LRB uses GBMs and the index uses mostly linear leaves, and both indexes and caches need retraining as data changes.

**Quiz:** Using Lykouris and Vassilvitskii's result, what happens to their predictor-augmented Marker algorithm if the oracle's predictions become arbitrarily bad?
A. It stays within O(log k) of optimal, the same bound as classic Marker without predictions
B. Its competitive ratio grows without bound
C. It becomes exactly as good as Belady's MIN
D. It refuses to evict

*Answer:* A. It stays within O(log k) of optimal, the same bound as classic Marker without predictions. The point of the construction is robustness: the ratio improves as prediction error falls, but it is always capped by O(log k), which a randomized algorithm achieves with no oracle at all. Blindly following the oracle has no such cap.

## Lesson 9: Evaluating learned policies honestly, and what production ships

A team replaces a cache's admission rule with a model and wants to test it before deploying. They replay last week's cache logs, which record what was admitted and the hits it served: for every item the old rule admitted, they check whether the new model would admit it too. Something is missing. For the items the old rule rejected, those logs never show whether they would have been hit later, because they were never cached. (A full request trace would let a simulator answer that, as in the lab; logs of a policy's own outcomes cannot.)

Learned systems policies fail evaluation in a few recurring ways. This lesson names them, then looks at the forms of ML for systems that production fleets run.

**Pitfall 1: one window for training and testing.** Workloads drift by hour and by day. Train on an earlier stretch and test on a later one, as the lab did, so the score predicts deployment.

**Pitfall 2: label leakage.** Systems labels are usually the future: time to next request, a query's latency, a job's completion. Features must be computed only from what was known at decision time, and training windows must end before test windows begin. (The ML fundamentals course's data pitfalls lesson covers leakage in general.)

**Pitfall 3: the simulator is not the system.** Decima trains offline in a Spark simulator that models effects such as slow first waves of tasks, and its authors validated it against real Spark runs before trusting it; its industrial-trace results are simulation only. LRB reports simulations on 6 traces against B-LRU, and separately a prototype in Apache Traffic Server on one trace against unmodified ATS; the two kinds of numbers answer different questions and are not interchangeable.

**Pitfall 4: feedback loops.** Once deployed, the policy shapes the data it later learns from and is judged on. Logs record outcomes only for the actions that were taken, so they cannot directly score a policy that would have acted differently. Estimating that anyway is **counterfactual** (off-policy) evaluation. The standard tool, **inverse propensity scoring**, reweights each logged outcome by one over the probability that the logging policy chose that action. It only works if the logging policy sometimes tried every action at random, and actions it never took cannot be evaluated at all. The recommender-systems course derives replay evaluation and names this weighting; Bao gets around it by exploring on live queries.

**Animation: The deployment feedback loop and its blind spot**
1. The policy acts and the system records what happened: a hit or miss, a query latency, an admitted item's later hits.
2. Every alternative it did not choose produces nothing: the latency of the 47 plans Bao did not run, the hits a rejected item would have had.
3. The logs train or evaluate the next policy, which then generates the next logs. The data always reflects the policy that collected it.
4. Caches are the lucky case when the full request trace is kept: every request arrives whatever the policy did, so eviction and admission can both be replayed in a simulator. A plan Bao did not run has no latency anywhere.

**Baselines.** A gain is only as meaningful as the baseline it is measured against: tune the heuristic first and report against the strongest one. Decima compared against a weighted fair scheduler with its exponent tuned per workload; LRB against B-LRU, the policy CDNs deploy. Our own lab shows how much the choice moves the headline at 101 MB: the learned policy has 17.2% fewer missed bytes than LRU but 12.7% fewer than B-LRU. A third framing, how much of the gap to MIN it closes, is 48.5%. All three are true; only the strongest-baseline one is honest as a headline. Even B-LRU evicts by recency alone; a frequency-aware heuristic such as GDSF is a stronger baseline this lab leaves out, so these gains are an upper estimate. When a policy changes latency, also measure the tail without coordinated omission (a load tester that waits for each slow reply before sending the next request undercounts slow requests), as the tail-latency-coordinated-omission course explains.

**Animation: One learned policy, three headlines (lab, byte miss ratio)**
1. 40 MB cache: 14.1% against LRU, 9.5% against B-LRU, 52.1% of the B-LRU to MIN gap closed.
2. 101 MB: 17.2%, 12.7%, 48.5%. Switching the baseline from LRU to B-LRU removes about a quarter of the claimed gain.
3. 202 MB: 27.8%, 23.5%, 56.5%. Report the strongest baseline, the cache sizes and the trace; a single percentage without them says little.

**What production often ships: Autopilot.** Google's Autopilot (Rzadca et al., EuroSys 2020) sets jobs' CPU and memory limits and their task counts, because people who set limits by hand over-provision to avoid being throttled or killed for running out of memory (OOM). It applies ML algorithms to historical usage of prior executions, plus finely tuned heuristics. Autopiloted jobs have a **slack** (limit minus actual usage) of 23%, against 46% for manually managed jobs, and 10 times fewer jobs severely affected by OOMs. Adoption took work: showing recommendations to teams that had not opted in, migrating some job categories automatically, and supporting custom recommenders. Its decisions are periodic limits, not per-request choices, so inference cost barely matters.

**Animation: Autopilot: slack (limit minus usage), from the paper's abstract**
1. People setting their own limits leave 46% of the reserved resources unused, as insurance against throttling and OOM kills.
2. Autopilot's recommendations halve the slack to 23% while cutting severe OOM incidents tenfold. At the time of writing, Autopiloted jobs used over 48% of Google's fleet-wide resources.

**Or no model at all on the decision path: AlphaEvolve.** Google DeepMind's AlphaEvolve (2025) has language models propose programs, automated evaluators score them, and an evolutionary loop keeps the best. One result is a heuristic for Borg, Google's cluster manager, in production for over a year, which DeepMind reports recovers on average 0.7% of Google's worldwide compute. The output is human-readable code, which DeepMind credits with interpretability, debuggability, predictability and ease of deployment. There is no inference budget and no model to drift: the guard is the evaluator (for Borg, a simulator replaying historical snapshots of Google's workloads and capacity, then checked on recent workloads it had not seen), code review and tests.

**Choosing a design.**

- **Learned model on the hot path** (learned index, LRB): decisions are frequent and individually cheap to get wrong, features are cheap, a structure guarantees legal choices, and the model fits the per-decision budget, as in LinnOS (OSDI 2020), a light neural network inside the Linux kernel that predicts whether each SSD I/O will be fast or slow.
- **Bandit over existing configurations** (Bao, Baleen-style admission): a few valid options, an outcome for each decision, and a workload that shifts too fast for a fixed choice.
- **Offline-learned settings for a heuristic** (Autopilot's limits, a tuned weighted fair exponent): decisions are periodic and slow-changing, and humans want to see the recommendation.
- **Search-generated code** (AlphaEvolve): a trustworthy evaluator or simulator exists, auditability matters, and no per-decision inference is acceptable.

> **key:** Before believing a learned-policy result, ask four questions: was it tested on a later window than it trained on, could any feature see the future, would the logs have recorded the outcome of the choices it changes, and is the baseline the strongest tuned heuristic?

**Quiz:** A team evaluates a new cache admission policy by replaying the cache's outcome logs (what was admitted and the hits it served) collected under the old policy. What can they not measure from those logs?
A. The byte size of each request
B. Whether the old policy's admitted items were later hit
C. What would have happened to items the old policy rejected but the new one would admit: they were never cached, so their later hits were never observed
D. The request arrival times

*Answer:* C. What would have happened to items the old policy rejected but the new one would admit: they were never cached, so their later hits were never observed. Logs contain outcomes only for actions taken. Rejected items produced no cache-hit history, so the counterfactual is missing. Options are a randomized logging slice with inverse propensity weights, a full trace replay in a simulator (possible for caches because the request trace itself is policy-independent), or a careful live experiment.

**Quiz:** Which design avoids per-decision inference cost entirely?
A. A GBM ranking 64 sampled eviction candidates
B. A Thompson-sampling bandit over hint sets
C. An RL scheduler with a GNN policy
D. A heuristic written as code by a search process such as AlphaEvolve, then reviewed and deployed like any other code

*Answer:* D. A heuristic written as code by a search process such as AlphaEvolve, then reviewed and deployed like any other code. The search runs offline and the result is ordinary code, so each decision costs what a hand-written heuristic costs. The other three call a model for every decision: about 30 microseconds per batch for LRB, a network forward pass per query for Bao, under 15 ms per event for Decima.

**Quiz:** A paper reports that its learned scheduler cuts average JCT by 40% versus FIFO. What is the first question to ask?
A. How did it do against the strongest tuned heuristic, such as SJF or a tuned weighted fair policy, on held-out workloads?
B. Which deep learning framework was used
C. How many GPUs trained it
D. Whether FIFO was implemented in C++

*Answer:* A. How did it do against the strongest tuned heuristic, such as SJF or a tuned weighted fair policy, on held-out workloads?. FIFO is a weak baseline: in Decima's TPC-H example plain fair sharing already beats it by about a third (74.9 s versus 111.4 s). The meaningful number is the gain over the best tuned heuristic on workloads the model did not train on. Lesson 6's Decima numbers are reported that way.

## Sources

- [Kraska et al., The Case for Learned Index Structures (arXiv)](https://arxiv.org/abs/1712.01208)
- [Song et al., Learning Relaxed Belady for CDN Caching (NSDI 2020, PDF)](https://www.usenix.org/system/files/nsdi20-paper-song.pdf)
- [LRB source code (GitHub)](https://github.com/sunnyszy/lrb)
- [Mao et al., Learning Scheduling Algorithms for Data Processing Clusters (Decima, arXiv)](https://arxiv.org/abs/1810.01963)
- [Decima simulator source (GitHub)](https://github.com/hongzimao/decima-sim)
- [Lykouris and Vassilvitskii, Competitive caching with machine learned advice (arXiv)](https://arxiv.org/abs/1802.05399)
- [Ferragina and Vinciguerra, The PGM-index (arXiv)](https://arxiv.org/abs/1910.06169)
- [OSTEP, Beyond Physical Memory: Policies (optimal replacement)](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf)
- [Sutton and Barto, Reinforcement Learning: An Introduction (2nd ed.), ch. 13](http://incompleteideas.net/book/the-book-2nd.html)
- [Mao et al., Resource Management with Deep Reinforcement Learning (DeepRM, HotNets 2016)](https://people.csail.mit.edu/alizadeh/papers/deeprm-hotnets16.pdf)
- [Mirhoseini et al., Device Placement Optimization with Reinforcement Learning (arXiv)](https://arxiv.org/abs/1706.04972)
- [Marcus et al., Bao: Learning to Steer Query Optimizers (arXiv)](https://arxiv.org/abs/2004.03814)
- [Marcus et al., Neo: A Learned Query Optimizer (arXiv)](https://arxiv.org/abs/1904.03711)
- [Wong et al., Baleen: ML Admission and Prefetching for Flash Caches (FAST 2024)](https://www.usenix.org/conference/fast24/presentation/wong)
- [Rzadca et al., Autopilot: workload autoscaling at Google scale (EuroSys 2020)](https://research.google/pubs/autopilot-workload-autoscaling-at-google-scale/)
- [Google DeepMind, AlphaEvolve: a Gemini-powered coding agent for designing advanced algorithms](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [scikit-learn GradientBoostingRegressor documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingRegressor.html)
- [LightGBM parameters (defaults)](https://lightgbm.readthedocs.io/en/latest/Parameters.html)
